ji# SQLite 源码深度解析课程：如何构建一个 SQLite 风格的数据库

## 课程概述

本课程将带你深入学习 SQLite 的底层实现，理解如何从零开始构建一个类似 SQLite 的数据库引擎。通过分析 SQLite 源码，你将掌握数据库系统的核心概念和实现技巧。

## 学习目标

- 理解数据库系统的分层架构
- 掌握 B+树的实现原理
- 学习页面缓存和事务管理
- 理解虚拟机(VDBE)的设计
- 掌握查询规划和优化技术
- 实现一个简化版的数据库引擎

---

# 第一周：存储引擎基础

## 第1天：数据库架构概览

### 学习目标
理解 SQLite 的整体架构和各组件之间的关系

### 核心概念

SQLite 采用分层架构，各层职责清晰：

```
┌─────────────────────────────────────┐
│   SQL Parser (解析器)              │  parse.y, tokenize.c
├─────────────────────────────────────┤
│   Query Planner (查询规划器)        │  where.c, whereInt.h
├─────────────────────────────────────┤
│   VDBE (虚拟机)                    │  vdbe.c, vdbeInt.h
├─────────────────────────────────────┤
│   B-Tree (B树存储)                 │  btree.c, btreeInt.h
├─────────────────────────────────────┤
│   Pager (页面缓存/事务)            │  pager.c, pager.h
├─────────────────────────────────────┤
│   VFS (虚拟文件系统)               │  os_unix.c, os_win.c
└─────────────────────────────────────┘
```

### 数据流

```
SQL 输入
  ↓
分词 (tokenize.c:273)
  ↓
解析 (parse.y)
  ↓
查询规划 (where.c)
  ↓
VDBE 程序生成
  ↓
执行 (vdbe.c:929)
  ↓
B-Tree 操作
  ↓
页面缓存
  ↓
文件I/O
```

### 关键源码位置

| 组件 | 文件 | 关键函数 |
|------|------|----------|
| 解析器 | src/parse.y | sqlite3RunParser() |
| 分词器 | src/tokenize.c | sqlite3GetToken() |
| VDBE | src/vdbe.c | sqlite3VdbeExec() |
| B-Tree | src/btree.c | sqlite3BtreeInsert() |
| Pager | src/pager.c | sqlite3PagerGet() |
| VFS | src/os_unix.c | unixRead()/unixWrite() |

### 实践练习

1. 编译 SQLite 并使用 `EXPLAIN` 查看简单查询的 VDBE 程序
2. 使用 GDB 跟踪 `SELECT * FROM table` 的执行流程
3. 阅读第一个源文件 `src/vdbe.c:929` 的主执行循环

### 参考资料

- `src/sqliteInt.h` - 内部接口定义
- `src/sqlite.h.in` - 公共API
- https://sqlite.org/arch.html - SQLite 架构文档

---

## 第2天：虚拟文件系统(VFS)层

### 学习目标
实现一个简化的文件系统抽象层，理解 SQLite 如何跨平台

### 核心概念

VFS (Virtual File System) 是 SQLite 的操作系统抽象层，它定义了统一的文件操作接口。

### VFS 接口结构

```c
// src/os_unix.c:8469
struct sqlite3_vfs {
    int iVersion;              // 接口版本
    int szOsFile;             // 子类 sqlite3_file 的大小
    int mxPathname;           // 最大路径长度
    const char *zName;        // VFS 名称
    void *pAppData;           // 应用数据

    // 核心操作函数
    int (*xOpen)(sqlite3_vfs*, const char*, sqlite3_file**, int flags, int *pOutFlags);
    int (*xDelete)(sqlite3_vfs*, const char *zName, int syncDir);
    int (*xAccess)(sqlite3_vfs*, const char *zName, int flags, int *pResOut);
    int (*xFullPathname)(sqlite3_vfs*, const char *zName, int nOut, char *zOut);
    void *(*xDlOpen)(sqlite3_vfs*, const char *zFilename);
    void (*xDlError)(sqlite3_vfs*, int nByte, char *zErrMsg);
    void (*(*xDlSym)(sqlite3_vfs*,void*, const char *zSymbol))(void);
    void (*xDlClose)(sqlite3_vfs*, void*);
    int (*xRandomness)(sqlite3_vfs*, int nByte, char *zOut);
    int (*xSleep)(sqlite3_vfs*, int microseconds);
    int (*xCurrentTime)(sqlite3_vfs*, double*);
    int (*xGetLastError)(sqlite3_vfs*, int, char*);
    int (*xCurrentTimeInt64)(sqlite3_vfs*, sqlite3_int64*);
};
```

### 文件操作接口

```c
// src/os_unix.c:5854
struct sqlite3_io_methods {
    int iVersion;
    int (*xClose)(sqlite3_file*);
    int (*xRead)(sqlite3_file*, void*, int iAmt, sqlite3_int64 iOfst);
    int (*xWrite)(sqlite3_file*, const void*, int iAmt, sqlite3_int64 iOfst);
    int (*xTruncate)(sqlite3_file*, sqlite3_int64 size);
    int (*xSync)(sqlite3_file*, int flags);
    int (*xFileSize)(sqlite3_file*, sqlite3_int64 *pSize);
    int (*xLock)(sqlite3_file*, int);
    int (*xUnlock)(sqlite3_file*, int);
    int (*xCheckReservedLock)(sqlite3_file*, int *pResOut);
    int (*xFileControl)(sqlite3_file*, int op, void *pArg);
    int (*xSectorSize)(sqlite3_file*);
    int (*xDeviceCharacteristics)(sqlite3_file*);
};
```

### 锁机制

SQLite 支持多种锁策略：

```c
// src/btreeInt.h:321
#define READ_LOCK     1
#define WRITE_LOCK    2

// 锁层级
// UNLOCKED -> SHARED -> RESERVED -> PENDING -> EXCLUSIVE
```

### 实现示例：简化版 VFS

```c
// simple_vfs.h
typedef struct SimpleFile {
    const sqlite3_io_methods *pMethods;
    FILE *fp;
    char *zPath;
    int lockState;
} SimpleFile;

int simple_open(sqlite3_vfs *pVfs, const char *zName, sqlite3_file **ppFile,
                int flags, int *pOutFlags) {
    SimpleFile *pFile = malloc(sizeof(SimpleFile));
    pFile->fp = fopen(zName, "rb+");
    pFile->pMethods = &simple_io_methods;
    pFile->lockState = 0;
    *ppFile = (sqlite3_file *)pFile;
    return SQLITE_OK;
}

int simple_read(sqlite3_file *pFile, void *pBuf, int iAmt, sqlite3_int64 iOfst) {
    SimpleFile *p = (SimpleFile *)pFile;
    fseek(p->fp, iOfst, SEEK_SET);
    int rc = fread(pBuf, 1, iAmt, p->fp);
    return (rc == iAmt) ? SQLITE_OK : SQLITE_IOERR;
}
```

### 实践练习

1. 实现 `xOpen`, `xRead`, `xWrite`, `xFileSize` 四个基本函数
2. 实现简单的文件锁机制
3. 测试读写操作的正确性

### 参考资料

- `src/os_unix.c` - Unix 平台 VFS 实现
- `src/os_win.c` - Windows 平台 VFS 实现

---

## 第3天：页面格式与 B-Tree 结构

### 学习目标
理解 SQLite 的页面格式和 B-Tree 数据结构

### 数据库文件结构

```
┌─────────────────────────────────────────────────────┐
│ 页面 1: 数据库头部 (100 字节) + 系统表             │
├─────────────────────────────────────────────────────┤
│ 页面 2: 用户表/索引根页面                           │
├─────────────────────────────────────────────────────┤
│ 页面 3: ...                                         │
├─────────────────────────────────────────────────────┤
│ 页面 N: ...                                         │
└─────────────────────────────────────────────────────┘
```

### 页面格式详解

```c
// src/btreeInt.h:273
struct MemPage {
    u8 isInit;           // 是否已初始化 (必须是第一个字段!)
    u8 intKey;           // 是否为表B树 (整数键)
    u8 intKeyLeaf;       // 表B树的叶子页
    Pgno pgno;           // 页面编号

    // 页面类型标志
    u8 leaf;             // 是否为叶子页
    u8 hdrOffset;        // 页面1为100，其他为0
    u8 childPtrSize;     // 叶子页为0，内部页为4
    u8 max1bytePayload;  // min(maxLocal,127)
    u8 nOverflow;        // 溢出单元格数量

    // 空间管理
    u16 maxLocal;        // 最大本地负载
    u16 minLocal;        // 最小本地负载
    u16 cellOffset;      // 第一个单元格指针的偏移
    int nFree;           // 空闲字节数
    u16 nCell;           // 单元格数量

    // B-Tree 关联
    BtShared *pBt;       // 所属的BtShared
    u8 *aData;           // 页面数据指针
    u8 *aDataEnd;        // 页面末尾 (防溢出)
    u8 *aCellIdx;        // 单元格索引区
    u8 *aDataOfst;       // 数据偏移

    DbPage *pDbPage;     // Pager页面句柄

    // 函数指针
    u16 (*xCellSize)(MemPage*,u8*);
    void (*xParseCell)(MemPage*,u8*,CellInfo*);
};
```

### 页面内存布局

```
┌─────────────────────────────────────────────────────┐
│ 页面头部 (8-12 字节)                                 │
│  - 页面类型标志                                      │
│  - 空闲块偏移                                       │
│  - 单元格数量                                        │
│  - 单元格内容区起始位置                              │
├─────────────────────────────────────────────────────┤
│ 单元格指针数组 (从底部向下增长)                       │
│  - 每个指针2字节，指向单元格内容位置                  │
├─────────────────────────────────────────────────────┤
│ 空闲空间                                             │
├─────────────────────────────────────────────────────┤
│ 单元格内容区 (从顶部向上增长)                        │
│  - 变长数据结构                                      │
└─────────────────────────────────────────────────────┘
```

### 单元格格式

**表单元格 (intKey):**
```
┌─────────────────────────────────────────────┐
│ payload长度 (变长)                          │
├─────────────────────────────────────────────┤
│ rowid (整数, 定长)                          │
├─────────────────────────────────────────────┤
│ payload内容: 头部 + 列数据                  │
│  - 头部: 列类型信息                         │
│  - 数据: 各列的实际值                        │
└─────────────────────────────────────────────┘
```

**索引单元格:**
```
┌─────────────────────────────────────────────┐
│ key长度 (变长)                              │
├─────────────────────────────────────────────┤
│ key内容                                     │
├─────────────────────────────────────────────┤
│ rowid (整数)                                │
└─────────────────────────────────────────────┘
```

### B-Tree 结构

```
              根页面
              ┌─────┐
              │  R  │
              └─┬─┬─┘
                │ │
        ┌───────┘ └───────┐
        ▼                 ▼
     ┌─────┐           ┌─────┐
     │  A  │           │  B  │
     └─┬─┬─┘           └─┬─┬─┘
       │ │               │ │
    ┌──┘ └──┐         ┌──┘ └──┐
    ▼       ▼         ▼       ▼
  ┌─────┐ ┌─────┐   ┌─────┐ ┌─────┐
  │  1  │ │  2  │   │  3  │ │  4  │
  └─────┘ └─────┘   └─────┘ └─────┘
```

### 关键函数

```c
// src/btree.c:860 - B树搜索
int btreeMoveto(BtCursor *pCur, const void *pKey, i64 nKey, int bias, int *pRes);

// 插入记录
int sqlite3BtreeInsert(BtCursor *pCur, const void *pKey, i64 nKey,
                       const void *pData, int nData, int nZero,
                       int bias, int seekResult);

// 删除记录
int sqlite3BtreeDelete(BtCursor *pCur, int flags);

// 创建游标
int sqlite3BtreeCursor(Btree *pBtree, int iTable, int wrFlag,
                       struct KeyInfo *pKeyInfo, BtCursor *pCur);
```

### 实践练习

1. 编写函数解析页面头部信息
2. 实现单元格的序列化和反序列化
3. 实现简单的页面空闲空间管理

### 参考资料

- `src/btree.c` - B-Tree 实现
- `src/btreeInt.h` - 内部数据结构

---

## 第4天：Pager - 页面缓存与事务

### 学习目标
实现页面缓存机制和基础的事务支持

### Pager 核心结构

```c
// src/pager.c:619
struct Pager {
    sqlite3_vfs *pVfs;           // VFS 指针
    sqlite3_file *pFd;           // 数据库文件
    DbPager *pPCache;            // 页面缓存子系统

    // 事务状态
    eState eState;               // PAGER_OPEN, PAGER_READER, etc.
    u8 eLock;                    // 锁级别

    // 页面管理
    Pgno dbSize;                 // 数据库大小（页数）
    Pgno dbOrigSize;             // 事务开始时的大小
    Pgno dbFileSize;             // 文件大小

    // 脏页跟踪
    int nRef;                    // 引用计数
    Bitvec *pInJournal;          // 已记录在日志中的页面

    // 恢复相关
    u8 journalOpen;              // 日志是否已打开
    u8 journalMode;              // 日志模式

    // 性能统计
    int nMiss;                   // 缓存未命中
    int nHit;                    // 缓存命中
};
```

### 页面获取流程

```
请求页面 N
    ↓
检查内存缓存
    ↓
   命中? ──否──→ 从磁盘读取
    ↓是的          ↓
返回页面    写入缓存 → 返回页面
```

### 关键函数

```c
// 获取页面 (从缓存或磁盘)
int sqlite3PagerGet(Pager *pPager, Pgno pgno, DbPage **ppPage, int flags);

// 标记页面为脏页
int sqlite3PagerWrite(DbPage *pDbPage);

// 释放页面引用
void sqlite3PagerUnref(DbPage *pDbPage);

// 提交事务
int sqlite3PagerCommitPhaseOne(Pager *pPager, const char *zMaster, int noSync);
int sqlite3PagerCommitPhaseTwo(Pager *pPager);

// 回滚事务
int sqlite3PagerRollback(Pager *pPager);

// 刷新脏页到磁盘
int sqlite3PagerFlush(Pager *pPager);
```

### 事务状态机

```
         ┌─────────┐
         │  None   │
         └────┬────┘
              │ sqlite3PagerBegin()
              ▼
         ┌─────────┐
         │  Read   │
         └────┬────┘
              │ 首次写操作
              ▼
         ┌─────────┐
         │  Write  │
         └────┬────┘
         ┌────┴────┐
         │         │
     Commit    Rollback
         │         │
         ▼         ▼
         ┌─────────┐
         │  None   │
         └─────────┘
```

### 简化版 Pager 实现

```c
typedef struct {
    Pager *pPager;      // 所属的 Pager
    Pgno pgno;          // 页面编号
    void *pData;        // 页面数据
    int flags;          // 页面标志 (PGHDR_DIRTY 等)
    int nRef;           // 引用计数
} DbPage;

struct PagerCache {
    DbPage **pages;     // 页面数组
    int capacity;       // 缓存容量
    int count;          // 当前页数
};

int pager_get_page(Pager *pPager, Pgno pgno, DbPage **ppPage) {
    // 1. 检查缓存
    DbPage *pPage = cache_lookup(pPager->pCache, pgno);
    if (pPage) {
        pPage->nRef++;
        *ppPage = pPage;
        pPager->nHit++;
        return SQLITE_OK;
    }

    // 2. 从磁盘加载
    pPage = cache_alloc_page(pPager->pCache, pgno);
    vfs_read(pPager->pFd, pPage->pData, pPager->pageSize, pgno * pPager->pageSize);
    pPage->nRef = 1;
    *ppPage = pPage;
    pPager->nMiss++;
    return SQLITE_OK;
}
```

### 日志格式 (Rollback Journal)

```
┌─────────────────────────────────────────────────────┐
│ 日志头部 (28 字节)                                   │
│  - 魔数                                              │
│  - 数据库页面大小                                    │
│  - 数据库文件大小                                    │
│  - 随机盐值                                          │
├─────────────────────────────────────────────────────┤
│ 页面记录 (重复)                                      │
│  - 页面编号 (4 字节)                                │
│  - 原始页面数据 (页面大小)                          │
├─────────────────────────────────────────────────────┤
│ 提交记录                                             │
│  - 0xD9D9D9D9 (提交标记)                           │
│  - 数据库页面大小                                    │
└─────────────────────────────────────────────────────┘
```

### 实践练习

1. 实现一个简单的 LRU 页面缓存
2. 实现基本的读写事务
3. 测试崩溃恢复：在事务过程中模拟崩溃，重启后验证

### 参考资料

- `src/pager.c` - Pager 实现
- `src/pager.h` - Pager 接口
- `src/wal.c` - WAL 模式实现

---

## 第5天：B-Tree 操作实现

### 学习目标
实现 B-Tree 的搜索、插入和删除操作

### B-Tree 搜索

```c
// src/btree.c 中的搜索实现
int btreeMoveto(BtCursor *pCur, const void *pKey, i64 nKey,
                int bias, int *pRes) {
    int rc;
    MemPage *pPage;

    // 从根页面开始
    pCur->pgnoRoot = pCur->pBtree->pBt->pPage1->aRoot[0];
    rc = getAndInitPage(pCur->pBtree->pBt, pCur->pgnoRoot, &pPage);
    if (rc != SQLITE_OK) return rc;

    while (!pPage->leaf) {
        // 二分查找页面
        int lower = 0;
        int upper = pPage->nCell - 1;

        while (lower <= upper) {
            int idx = (lower + upper) / 2;
            int cmp = compareKeys(pKey, nKey, pPage, idx);

            if (cmp < 0) {
                upper = idx - 1;
            } else if (cmp > 0) {
                lower = idx + 1;
            } else {
                // 找到精确匹配
                pCur->idx = idx;
                pCur->pPage = pPage;
                *pRes = 0;
                return SQLITE_OK;
            }
        }

        // 转到子页面
        int idx = (upper >= 0) ? upper + 1 : 0;
        Pgno childPgno = getChildPageNo(pPage, idx);
        releasePage(pPage);
        rc = getAndInitPage(pCur->pBtree->pBt, childPgno, &pPage);
        if (rc != SQLITE_OK) return rc;
    }

    // 叶子页，定位最终位置
    pCur->pPage = pPage;
    *pRes = 1; // 未找到
    return SQLITE_OK;
}
```

### B-Tree 插入流程

```
定位插入位置
    ↓
页面有空间?
    ├──是──→ 插入单元格
    └──否──→
        页面可分裂?
        ├──是──→ 分裂页面 → 插入 → 可能递归向上分裂
        └──否──→
            重新平衡 → 插入
```

### 页面分裂

```c
int balance_page(MemPage *pPage) {
    // 1. 收集所有单元格
    CellArray cells;
    collect_cells(pPage, &cells);

    // 2. 分配新页面
    MemPage *pNewPage;
    allocate_page(pPage->pBt, &pNewPage);

    // 3. 分割单元格到两个页面
    int mid = cells.n / 2;
    move_cells_to_page(&cells, 0, mid, pPage);
    move_cells_to_page(&cells, mid, cells.n, pNewPage);

    // 4. 更新父页面
    if (pPage->isRoot) {
        // 根页面分裂，创建新根
        create_new_root(pPage->pBt, pPage, pNewPage);
    } else {
        update_parent_pointer(pPage, pNewPage);
    }

    return SQLITE_OK;
}
```

### 单元格插入

```c
int insert_cell(MemPage *pPage, int idx, u8 *pCell, int szCell) {
    // 1. 检查空间
    if (pPage->nFree < szCell + 2) {
        return balance_page(pPage);
    }

    // 2. 在单元格内容区分配空间
    u8 *pIns = pPage->aData + pPage->nCell;
    memmove(pPage->aCellIdx + 2, pPage->aCellIdx, idx * 2);

    // 3. 在指针数组中插入偏移
    u16 offset = pPage->cellOffset - szCell;
    put2byte(pPage->aCellIdx + idx * 2, offset);

    // 4. 写入单元格数据
    memcpy(pPage->aData + offset, pCell, szCell);

    // 5. 更新页面状态
    pPage->nCell++;
    pPage->nFree -= szCell + 2;

    return SQLITE_OK;
}
```

### B-Tree 删除流程

```
定位要删除的记录
    ↓
从页面中移除
    ↓
页面空闲?
    ├──否──→ 尝试从兄弟页面借用记录
    └──是──→
        页面下溢
        ├──是──→ 与兄弟合并 → 可能递归向上合并
        └──否──→ 完成
```

### 游标操作

```c
// 移动到下一记录
int sqlite3BtreeNext(BtCursor *pCur, int *pRes) {
    MemPage *pPage = pCur->pPage;

    if (pCur->idx < pPage->nCell - 1) {
        // 同一页面内移动
        pCur->idx++;
        *pRes = 0;
    } else if (pPage->leaf) {
        // 叶子页，移动到下一个叶子页
        int rc = moveToNextLeaf(pCur);
        *pRes = rc ? rc : (pCur->idx == pCur->pPage->nCell);
    } else {
        // 内部页，向下到最左叶子
        int rc = moveToRightmostChild(pCur);
        *pRes = rc ? rc : 0;
    }

    return SQLITE_OK;
}
```

### 实践练习

1. 实现 `btree_search` 函数：在给定的 B-Tree 中查找键
2. 实现 `btree_insert` 函数：插入记录，处理页面分裂
3. 实现 `btree_delete` 函数：删除记录，处理页面合并
4. 编写测试验证插入、查找、删除的正确性

### 参考资料

- `src/btree.c` - 完整的 B-Tree 实现

---

## 第6天：WAL (Write-Ahead Logging) 模式

### 学习目标
理解 WAL 模式的工作原理和实现

### WAL 模式 vs 回滚日志

```
回滚日志模式:
┌─────────────────────────────────────────────────────┐
│ 写操作:                                             │
│   1. 写入原始数据到日志文件                         │
│   2. 修改数据库文件                                 │
│   3. fsync 确保日志写入磁盘                        │
│   4. 删除日志                                      │
├─────────────────────────────────────────────────────┤
│ 读操作: 直接读取数据库文件                          │
└─────────────────────────────────────────────────────┘

WAL 模式:
┌─────────────────────────────────────────────────────┐
│ 写操作:                                             │
│   1. 将修改追加到 WAL 文件                         │
│   2. 写入提交标记                                   │
│   3. fsync WAL 文件                                │
│   4. 完成提交                                      │
├─────────────────────────────────────────────────────┤
│ 读操作: 首先检查 WAL，读取最新版本                 │
└─────────────────────────────────────────────────────┘
```

### WAL 文件格式

```c
// src/wal.c:34 - WAL 头部 (32 字节)
struct WalHeader {
    u32 iMagic;              // 魔数: 0x377f0682 或 0x377f0683
    u32 iVersion;           // 文件格式版本
    u32 iPageSize;           // 数据库页面大小
    u32 iCheckpoint;         // 检查点序列号
    u32 iSalt1;             // 随机盐值1
    u32 iSalt2;             // 随机盐值2
    u32 iCksum1;            // 校验和1
    u32 iCksum2;            // 校验和2
};

// src/wal.c:49 - 帧头部 (24 字节)
struct WalFrameHeader {
    u32 iPage;              // 页面编号
    u32 nDbSize;            // 提交后的数据库大小
    u32 iSalt1;             // 复制自 WAL 头部
    u32 iSalt2;             // 复制自 WAL 头部
    u32 iCksum1;            // 校验和1
    u32 iCksum2;            // 校验和2
};
```

### WAL 文件结构

```
┌─────────────────────────────────────────────────────┐
│ WAL 头部 (32 字节)                                   │
├─────────────────────────────────────────────────────┤
│ 帧 0 (24 字节头部 + 页面数据)                       │
│   - 页面 N 的修改后内容                             │
├─────────────────────────────────────────────────────┤
│ 帧 1                                                 │
│   - 页面 M 的修改后内容                             │
├─────────────────────────────────────────────────────┤
│ ...                                                 │
├─────────────────────────────────────────────────────┤
│ 帧包含提交标记                                       │
├─────────────────────────────────────────────────────┤
│ 更多事务的帧...                                     │
└─────────────────────────────────────────────────────┘
```

### 读操作算法

```
读页面 P:
    1. 打开 -wal 文件
    2. 查找帧映射 (read-mark)
       - 检查是否分配了 read-mark
       - 获取当前有效的帧范围
    3. 在 WAL 中查找页面 P 的最新帧
    4. 找到? ──是──→ 从 WAL 读取
       └──否──→ 从主数据库文件读取
```

### 写操作流程

```
写页面 P:
    1. 获取写锁
    2. 在 WAL 中追加新帧
       - 写入帧头部
       - 写入页面数据
       - 更新校验和
    3. fsync WAL 文件
    4. 释放写锁
```

### 检查点 (Checkpoint)

```
检查点流程:
    1. 获取检查点锁
    2. 确定有效帧范围
       - 使用 salt 值验证帧有效性
       - 查找最后一个提交标记
    3. 将 WAL 内容复制到主数据库
       - 对于每个有效帧
         - 获取页面编号
         - 写入页面到数据库文件
    4. fsync 数据库文件
    5. 更新 salt 值，使旧帧失效
    6. 清理 WAL 文件 (可选)
```

### 简化版 WAL 实现

```c
typedef struct {
    int fd;                    // WAL 文件描述符
    WalHeader hdr;            // WAL 头部
    u32 iFrame;               // 当前帧索引
    u32 iMaxFrame;            // 最大有效帧
} Wal;

int wal_write_frame(Wal *pWal, Pgno pgno, u8 *pData, int isCommit) {
    WalFrameHeader frame;
    memset(&frame, 0, sizeof(frame));

    frame.iPage = pgno;
    frame.nDbSize = isCommit ? pWal->hdr.iDbSize : 0;
    frame.iSalt1 = pWal->hdr.iSalt1;
    frame.iSalt2 = pWal->hdr.iSalt2;

    // 计算校验和
    compute_checksum(pWal, &frame, pData);

    // 写入帧头部
    pwrite(pWal->fd, &frame, sizeof(frame),
           sizeof(WalHeader) + pWal->iFrame * (sizeof(frame) + pWal->hdr.iPageSize));

    // 写入页面数据
    pwrite(pWal->fd, pData, pWal->hdr.iPageSize,
           sizeof(WalHeader) + pWal->iFrame * (sizeof(frame) + pWal->hdr.iPageSize) + sizeof(frame));

    pWal->iFrame++;

    if (isCommit) {
        fsync(pWal->fd);
    }

    return SQLITE_OK;
}

int wal_read_page(Wal *pWal, Pgno pgno, u8 *pData) {
    // 从后向前查找最新帧
    for (int i = pWal->iMaxFrame - 1; i >= 0; i--) {
        WalFrameHeader frame;
        pread(pWal->fd, &frame, sizeof(frame),
              sizeof(WalHeader) + i * (sizeof(frame) + pWal->hdr.iPageSize));

        if (frame.iPage == pgno) {
            // 读取页面数据
            pread(pWal->fd, pData, pWal->hdr.iPageSize,
                  sizeof(WalHeader) + i * (sizeof(frame) + pWal->hdr.iPageSize) + sizeof(frame));
            return SQLITE_OK;
        }
    }

    return SQLITE_NOTFOUND;
}
```

### 实践练习

1. 实现 WAL 头部写入和读取
2. 实现单帧写入
3. 实现 WAL 页面读取逻辑
4. 测试崩溃恢复：检查 WAL 有效性

### 参考资料

- `src/wal.c` - 完整的 WAL 实现
- https://sqlite.org/wal.html - WAL 模式文档

---

## 第7天：第一周总结与小项目

### 学习目标
整合本周所学，构建一个简化的存储引擎

### 项目：MiniStorageEngine

实现一个具有以下功能的存储引擎：

1. **文件层**
   - [ ] 创建/打开数据库文件
   - [ ] 读/写指定字节范围
   - [ ] 基础文件锁

2. **页面层**
   - [ ] 固定大小页面 (4KB)
   - [ ] 页面缓存 (LRU)
   - [ ] 脏页跟踪

3. **B-Tree 层**
   - [ ] 表 B-Tree (整数 rowid)
   - [ ] 插入、查找、删除操作
   - [ ] 页面分裂和合并

4. **事务层**
   - [ ] 读/写事务
   - [ ] 回滚支持
   - [ ] 持久化 (fsync)

### API 设计

```c
// 初始化/清理
int storage_open(const char *path, Storage **ppStorage);
int storage_close(Storage *pStorage);

// 事务控制
int storage_begin(Storage *pStorage, int isWrite);
int storage_commit(Storage *pStorage);
int storage_rollback(Storage *pStorage);

// 数据操作
int storage_insert(Storage *pStorage, i64 rowid, const void *pData, int nData);
int storage_select(Storage *pStorage, i64 rowid, void *pData, int *pnData);
int storage_delete(Storage *pStorage, i64 rowid);
```

### 测试用例

```c
void test_basic_operations() {
    Storage *db;
    storage_open("test.db", &db);

    storage_begin(db, 1); // 写事务

    // 插入
    char data1[] = "Hello";
    storage_insert(db, 1, data1, sizeof(data1));

    char data2[] = "World";
    storage_insert(db, 2, data2, sizeof(data2));

    storage_commit(db);

    // 查询
    storage_begin(db, 0); // 读事务
    char buf[100];
    int nBuf;
    storage_select(db, 1, buf, &nBuf);
    assert(nBuf == 5 && memcmp(buf, "Hello", 5) == 0);
    storage_rollback(db);

    storage_close(db);
}

void test_transaction_rollback() {
    Storage *db;
    storage_open("test.db", &db);

    // 插入初始数据
    storage_begin(db, 1);
    storage_insert(db, 1, "Before", 6);
    storage_commit(db);

    // 开启事务但回滚
    storage_begin(db, 1);
    storage_delete(db, 1);
    storage_rollback(db);

    // 验证数据仍然存在
    storage_begin(db, 0);
    char buf[100];
    int nBuf;
    storage_select(db, 1, buf, &nBuf);
    assert(nBuf == 6 && memcmp(buf, "Before", 6) == 0);
    storage_rollback(db);

    storage_close(db);
}
```

### 代码组织

```
mini_storage/
├── include/
│   ├── storage.h         # 公共 API
│   ├── btree.h           # B-Tree 接口
│   ├── pager.h           # Pager 接口
│   └── vfs.h             # VFS 接口
├── src/
│   ├── main.c            # 测试程序
│   ├── storage.c         # 主实现
│   ├── btree.c           # B-Tree 实现
│   ├── pager.c           # Pager 实现
│   └── vfs.c             # VFS 实现
└── README.md
```

### 扩展挑战

- [ ] 支持索引 B-Tree
- [ ] 实现 WAL 模式
- [ ] 添加 MVCC 支持
- [ ] 实现 EXPLAIN 功能

---

# 第二周：查询处理与高级功能

## 第8天：SQL 分词器

### 学习目标
实现 SQL 分词器，理解词法分析原理

### 分词器基础

分词器将 SQL 文本转换为标记(token)序列。

### SQLite 的词法分析器

```c
// src/tokenize.c:273 - 获取下一个 token
int sqlite3GetToken(const unsigned char *z, int *tokenType) {
    unsigned char c = z[0];

    // 跳过空白
    while (c == ' ' || c == '\t' || c == '\n' || c == '\r') {
        z++;
        c = z[0];
    }

    // 1. 字符和标识符
    if (c >= 'a' && c <= 'z') {
        *tokenType = TK_ID;
        return id_length(z);
    }

    // 2. 数字
    if (c >= '0' && c <= '9') {
        *tokenType = TK_INTEGER;
        return number_length(z);
    }

    // 3. 字符串
    if (c == '\'') {
        *tokenType = TK_STRING;
        return string_literal_length(z);
    }

    // 4. 运算符
    switch (c) {
        case '+': *tokenType = TK_PLUS; return 1;
        case '-': *tokenType = TK_MINUS; return 1;
        case '*': *tokenType = TK_STAR; return 1;
        case '/': *tokenType = TK_SLASH; return 1;
        case '=': *tokenType = TK_EQ; return 1;
        case '<':
            if (z[1] == '=') { *tokenType = TK_LE; return 2; }
            if (z[1] == '>') { *tokenType = TK_NE; return 2; }
            *tokenType = TK_LT;
            return 1;
        case '>':
            if (z[1] == '=') { *tokenType = TK_GE; return 2; }
            *tokenType = TK_GT;
            return 1;
        // ... 更多运算符
    }

    *tokenType = TK_ILLEGAL;
    return 1;
}
```

### 标记类型

```c
#define TK_SELECT          1
#define TK_FROM            2
#define TK_WHERE           3
#define TK_INSERT          4
#define TK_UPDATE          5
#define TK_DELETE          6
#define TK_CREATE          7
#define TK_TABLE           8
#define TK_ID              9
#define TK_INTEGER         10
#define TK_STRING          11
#define TK_PLUS            20
#define TK_MINUS           21
#define TK_STAR            22
#define TK_SLASH           23
#define TK_EQ              30
#define TK_LT              31
#define TK_GT              32
#define TK_LE              33
#define TK_GE              34
#define TK_NE              35
// ... 更多标记
```

### 字符分类

```c
// SQLite 使用字符分类表加速分词
#define CC_SPACE          0x01
#define CC_KYWD           0x02  // 关键字首字母
#define CC_ID             0x04  // 标识符字符
#define CC_DIGIT          0x08
#define CC_DQUOTE         0x10  // 双引号
#define CC_SQUOTE         0x20  // 单引号
#define CC_OPERATOR       0x40

static const unsigned char asciiClass[] = {
    /*   0 */ 0,
    /* ... */
    /*  32 */ CC_SPACE,
    /*  48 */ CC_DIGIT,  // '0'
    /*  65 */ CC_KYWD,   // 'A'
    /*  97 */ CC_KYWD,   // 'a'
    /* ... */
};
```

### 简化版分词器实现

```c
typedef struct {
    const char *z;        // 输入文本
    int i;                // 当前位置
    int n;                // 文本长度
    int tokenType;        // 当前标记类型
    const char *tokenStart; // 标记起始位置
    int tokenLength;     // 标记长度
} Tokenizer;

int tokenizer_next(Tokenizer *p) {
    // 跳过空白
    while (p->i < p->n && (p->z[p->i] == ' ' || p->z[p->i] == '\n')) {
        p->i++;
    }

    if (p->i >= p->n) {
        p->tokenType = TK_EOF;
        return TK_EOF;
    }

    p->tokenStart = &p->z[p->i];
    char c = p->z[p->i];

    // 关键字或标识符
    if ((c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || c == '_') {
        while (p->i < p->n &&
               ((c = p->z[p->i]) >= 'a' && c <= 'z') ||
               (c >= 'A' && c <= 'Z') || c == '_' ||
               (c >= '0' && c <= '9')) {
            p->i++;
        }

        p->tokenLength = &p->z[p->i] - p->tokenStart;

        // 检查是否为关键字
        p->tokenType = lookup_keyword(p->tokenStart, p->tokenLength);
        if (p->tokenType == TK_ID) {
            return TK_ID;
        }
        return p->tokenType;
    }

    // 数字
    if (c >= '0' && c <= '9') {
        while (p->i < p->n && (c = p->z[p->i]) >= '0' && c <= '9') {
            p->i++;
        }

        if (p->i < p->n && p->z[p->i] == '.') {
            p->i++; // 小数点
            while (p->i < p->n && (c = p->z[p->i]) >= '0' && c <= '9') {
                p->i++;
            }
            p->tokenType = TK_FLOAT;
        } else {
            p->tokenType = TK_INTEGER;
        }

        p->tokenLength = &p->z[p->i] - p->tokenStart;
        return p->tokenType;
    }

    // 字符串
    if (c == '\'') {
        p->i++; // 跳过起始引号
        while (p->i < p->n && p->z[p->i] != '\'') {
            if (p->z[p->i] == '\\' && p->i + 1 < p->n) {
                p->i++; // 转义字符
            }
            p->i++;
        }
        if (p->i < p->n) {
            p->i++; // 跳过结束引号
        }
        p->tokenType = TK_STRING;
        p->tokenLength = &p->z[p->i] - p->tokenStart;
        return TK_STRING;
    }

    // 运算符
    switch (c) {
        case '(': p->i++; p->tokenType = TK_LPAREN; return TK_LPAREN;
        case ')': p->i++; p->tokenType = TK_RPAREN; return TK_RPAREN;
        case ',': p->i++; p->tokenType = TK_COMMA; return TK_COMMA;
        case ';': p->i++; p->tokenType = TK_SEMI; return TK_SEMI;
        case '+': p->i++; p->tokenType = TK_PLUS; return TK_PLUS;
        case '-': p->i++; p->tokenType = TK_MINUS; return TK_MINUS;
        case '*': p->i++; p->tokenType = TK_STAR; return TK_STAR;
        case '/': p->i++; p->tokenType = TK_SLASH; return TK_SLASH;
        case '=': p->i++; p->tokenType = TK_EQ; return TK_EQ;
        case '<':
            p->i++;
            if (p->i < p->n && p->z[p->i] == '=') { p->i++; p->tokenType = TK_LE; return TK_LE; }
            if (p->i < p->n && p->z[p->i] == '>') { p->i++; p->tokenType = TK_NE; return TK_NE; }
            p->tokenType = TK_LT;
            return TK_LT;
        case '>':
            p->i++;
            if (p->i < p->n && p->z[p->i] == '=') { p->i++; p->tokenType = TK_GE; return TK_GE; }
            p->tokenType = TK_GT;
            return TK_GT;
    }

    p->i++;
    p->tokenType = TK_ILLEGAL;
    return TK_ILLEGAL;
}
```

### 实践练习

1. 实现基本的分词器，支持 SELECT, FROM, WHERE, AND, OR 等关键字
2. 支持整数、字符串、标识符
3. 支持基本运算符 (=, <, >, <=, >=, !=)
4. 测试分词器输出正确的标记序列

### 参考资料

- `src/tokenize.c` - SQLite 分词器实现

---

## 第9天：SQL 解析器

### 学习目标
理解解析器的工作原理，学习如何使用 Lemon 生成解析器

### 解析器概述

解析器将标记序列转换为抽象语法树(AST)。SQLite 使用 Lemon 解析器生成器。

### Lemon 解析器语法

```yacc
// src/parse.y - SQLite SQL 语法

// 声明部分
%include {
#include "sqliteInt.h"
}

%token_type {Token*}
%default_type {Token*}

// 终结符声明
%token SELECT FROM WHERE ID INTEGER STRING EQ LT GT
       PLUS MINUS STAR SLASH LPAREN RPAREN
       AND OR SEMI COMMA

// 语法规则

// SELECT 语句
cmd ::= SELECT selcollist(F) from(S) where_opt(W) . {
    sqlite3Select(pParse, W, F, S, 0, 0, 0, 0, 0, 0);
}

// 选择列表
selcollist(A) ::= selcollist(X) COMMA expr(Y) .
selcollist(A) ::= expr(Y).

// FROM 子句
from(A) ::= . {A = sqlite3DbMallocZero(db, sizeof(*A));}
from(A) ::= FROM seltablist(X). {A = X;}

// WHERE 子句
where_opt(A) ::= .                {A = 0;}
where_opt(A) ::= WHERE expr(X).   {A = X;}

// 表达式
expr(A) ::= term(X).
expr(A) ::= expr(X) PLUS term(Y).  {A = sqlite3ExprAdd(pParse, X, Y, TK_PLUS);}
expr(A) ::= expr(X) MINUS term(Y). {A = sqlite3ExprAdd(pParse, X, Y, TK_MINUS);}
expr(A) ::= term(X) EQ term(Y).    {A = sqlite3ExprAdd(pParse, X, Y, TK_EQ);}
expr(A) ::= term(X) LT term(Y).    {A = sqlite3ExprAdd(pParse, X, Y, TK_LT);}
expr(A) ::= term(X) GT term(Y).    {A = sqlite3ExprAdd(pParse, X, Y, TK_GT);}
expr(A) ::= term(X) LE term(Y).    {A = sqlite3ExprAdd(pParse, X, Y, TK_LE);}
expr(A) ::= term(X) GE term(Y).    {A = sqlite3ExprAdd(pParse, X, Y, TK_GE);}

term(A) ::= INTEGER(X).      {A = sqlite3ExprAlloc(db, TK_INTEGER, &X, 0);}
term(A) ::= STRING(X).       {A = sqlite3ExprAlloc(db, TK_STRING, &X, 0);}
term(A) ::= ID(X).          {A = sqlite3ExprAlloc(db, TK_ID, &X, 0);}
term(A) ::= LPAREN expr(X) RPAREN. {A = X;}

// 布尔表达式
expr(A) ::= expr(X) AND expr(Y).  {A = sqlite3ExprAnd(pParse, X, Y);}
expr(A) ::= expr(X) OR expr(Y).   {A = sqlite3ExprOr(pParse, X, Y);}
```

### 语法规则执行流程

```
输入: "SELECT id, name FROM users WHERE age > 18"

分词:
SELECT -> TK_SELECT
id -> TK_ID
, -> TK_COMMA
name -> TK_ID
FROM -> TK_FROM
users -> TK_ID
WHERE -> TK_WHERE
age -> TK_ID
> -> TK_GT
18 -> TK_INTEGER

解析:
cmd
 └─ SELECT (selcollist, from, where)
     ├─ selcollist
     │   ├─ expr (id)
     │   └─ expr (name)
     ├─ from (users)
     └─ where
         └─ expr (age > 18)
             ├─ expr (age)
             ├─ GT
             └─ expr (18)
```

### 表达式树结构

```c
// src/sqliteInt.h - 表达式节点
struct Expr {
    u8 op;                 // 操作符
    u8 op2;                // 次操作符 (如 BETWEEN)
    u16 flags;             // 标志位
    Expr *pLeft;           // 左子树
    Expr *pRight;          // 右子树
    ExprList *pList;       // 参数列表
    const char *u.zToken;   // 标记字符串
    union {
        i64 iValue;       // 整数值
        double rValue;     // 浮点数值
        const char *zValue; // 字符串值
        FuncDef *pFunc;   // 函数
    } u;
};
```

### 简化版解析器示例

```c
// 简化的递归下降解析器

typedef struct {
    Tokenizer *pTokenizer;
    ParseContext *pParse;
} Parser;

Expr *parse_expr(Parser *p) {
    Expr *pExpr = parse_term(p);

    while (1) {
        int op = p->pTokenizer->tokenType;

        if (op == TK_PLUS || op == TK_MINUS || op == TK_STAR || op == TK_SLASH) {
            tokenizer_next(p->pTokenizer);
            Expr *pRight = parse_term(p);
            pExpr = create_binary_expr(op, pExpr, pRight);
        } else {
            break;
        }
    }

    return pExpr;
}

Expr *parse_term(Parser *p) {
    int type = p->pTokenizer->tokenType;

    if (type == TK_INTEGER) {
        Expr *pExpr = create_expr(TK_INTEGER);
        pExpr->u.iValue = atoi(p->pTokenizer->tokenStart);
        tokenizer_next(p->pTokenizer);
        return pExpr;
    } else if (type == TK_STRING) {
        Expr *pExpr = create_expr(TK_STRING);
        pExpr->u.zValue = extract_string(p->pTokenizer->tokenStart,
                                          p->pTokenizer->tokenLength);
        tokenizer_next(p->pTokenizer);
        return pExpr;
    } else if (type == TK_ID) {
        Expr *pExpr = create_expr(TK_ID);
        pExpr->u.zToken = extract_id(p->pTokenizer->tokenStart,
                                     p->pTokenizer->tokenLength);
        tokenizer_next(p->pTokenizer);
        return pExpr;
    } else if (type == TK_LPAREN) {
        tokenizer_next(p->pTokenizer); // 跳过 '('
        Expr *pExpr = parse_expr(p);
        if (p->pTokenizer->tokenType != TK_RPAREN) {
            error("Expected ')'");
            return NULL;
        }
        tokenizer_next(p->pTokenizer); // 跳过 ')'
        return pExpr;
    }

    error("Unexpected token");
    return NULL;
}

Select *parse_select(Parser *p) {
    Select *pSelect = create_select();

    // SELECT
    if (p->pTokenizer->tokenType != TK_SELECT) {
        error("Expected SELECT");
        return NULL;
    }
    tokenizer_next(p->pTokenizer);

    // 列表
    while (p->pTokenizer->tokenType != TK_FROM && p->pTokenizer->tokenType != TK_EOF) {
        Expr *pExpr = parse_expr(p);
        append_column(pSelect, pExpr);
        if (p->pTokenizer->tokenType == TK_COMMA) {
            tokenizer_next(p->pTokenizer);
        } else {
            break;
        }
    }

    // FROM
    if (p->pTokenizer->tokenType != TK_FROM) {
        error("Expected FROM");
        return NULL;
    }
    tokenizer_next(p->pTokenizer);

    // 表名
    if (p->pTokenizer->tokenType != TK_ID) {
        error("Expected table name");
        return NULL;
    }
    pSelect->zTable = extract_id(p->pTokenizer->tokenStart,
                                  p->pTokenizer->tokenLength);
    tokenizer_next(p->pTokenizer);

    // WHERE (可选)
    if (p->pTokenizer->tokenType == TK_WHERE) {
        tokenizer_next(p->pTokenizer);
        pSelect->pWhere = parse_expr(p);
    }

    return pSelect;
}
```

### 实践练习

1. 使用 Lemon 编写简单的 SQL 语法
2. 实现递归下降解析器
3. 解析 SELECT * FROM table WHERE id = 1
4. 打印解析生成的 AST

### 参考资料

- `src/parse.y` - SQLite 语法
- `doc/lemon.html` - Lemon 文档

---

## 第10天：VDBE - 虚拟数据库引擎

### 学习目标
理解 VDBE 的设计，学习如何生成和执行虚拟机代码

### VDBE 概述

VDBE 是 SQLite 的虚拟机，它执行由查询规划器生成的字节码程序。

### VDBE 指令结构

```c
// src/vdbe.h:55
struct VdbeOp {
    u8 opcode;          // 操作码
    signed char p4type; // p4 参数类型
    u16 p5;             // 第五个参数 (16位无符号整数)
    int p1;             // 第一个操作数
    int p2;             // 第二个参数 (通常是跳转目标)
    int p3;             // 第三个参数
    union p4union {     // 第四个参数 (可以是多种类型)
        int i;
        void *p;
        char *z;
        i64 *pI64;
        double *pReal;
        FuncDef *pFunc;
        sqlite3_context *pCtx;
        CollSeq *pColl;
        Mem *pMem;
        VTable *pVtab;
        KeyInfo *pKeyInfo;
        u32 *ai;
        SubProgram *pProgram;
        Table *pTab;
    } p4;
};
```

### 常见操作码

| 操作码 | 描述 | p1 | p2 | p3 | p4 |
|--------|------|-----|-----|-----|-----|
| OP_Integer | 加载整数到寄存器 | 整数值 | 目标寄存器 | - | - |
| OP_String | 加载字符串到寄存器 | 长度 | 目标寄存器 | - | 字符串 |
| OP_Copy | 复制寄存器 | 源寄存器 | 目标寄存器 | - | - |
| OP_Add | 加法 | 结果寄存器 | 操作数1 | 操作数2 | - |
| OP_Subtract | 减法 | 结果寄存器 | 操作数1 | 操作数2 | - |
| OP_Eq | 相等比较 | 跳转地址 | 操作数1 | 操作数2 | - |
| OP_Goto | 无条件跳转 | 跳转地址 | - | - | - |
| OP_If | 条件跳转 | 跳转地址 | 条件寄存器 | - | - |
| OP_OpenRead | 打开表进行读 | 游标ID | 根页面 | - | KeyInfo |
| OP_OpenWrite | 打开表进行写 | 游标ID | 根页面 | - | KeyInfo |
| OP_Column | 读取列 | 游标ID | 列索引 | 目标寄存器 | - |
| OP_Next | 移动到下一行 | 游标ID | 跳转地址 | - | - |
| OP_Rowid | 读取 rowid | 游标ID | 目标寄存器 | - | - |
| OP_Insert | 插入记录 | 数据寄存器 | - | - | - |
| OP_Halt | 停止执行 | 错误码 | - | - | - |

### VDBE 程序示例

```sql
-- SQL: SELECT name FROM users WHERE age > 18
```

对应的 VDBE 程序：

```
addr  opcode         p1    p2    p3  p4             comment
----  -------------  -----  -----  ---  -------------  ----------------------
0     Init           0     10    0                   Start at 10
1     OpenRead       0     2     0   0              root=2; nColumn=2
2     Rewind         0     8     0
3       Column        0     1     1                  r[1]=age
4       Integer       18    2     0                  r[2]=18
5       Gt            2     7     1                  if r[1]>r[2] goto 7
6       Next          0     3     0
7     Column          0     0     3                  r[3]=name
8     ResultRow      3     1     0                  output=r[3]
9     Next           0     3     0
10    Halt           0     0     0
```

### VDBE 主执行循环

```c
// src/vdbe.c:929
int sqlite3VdbeExec(Vdbe *p) {
    VdbeOp *aOp = p->aOp;      // 指令数组
    Mem *aMem = p->aMem;        // 寄存器数组
    int pc = 0;                 // 程序计数器

    for (pOp = &aOp[pc]; 1; pOp++) {
        // 基于操作码分发
        switch (pOp->opcode) {
            case OP_Integer:
                aMem[pOp->p2].u.i = pOp->p1;
                aMem[pOp->p2].flags = MEM_Int;
                break;

            case OP_String: {
                const char *z = pOp->p4.z;
                aMem[pOp->p2].z = z;
                aMem[pOp->p2].n = pOp->p1;
                aMem[pOp->p2].flags = MEM_Str;
                break;
            }

            case OP_Add: {
                sqlite3VdbeMemIntegerify(&aMem[pOp->p2]);
                sqlite3VdbeMemIntegerify(&aMem[pOp->p3]);
                aMem[pOp->p1].u.i = aMem[pOp->p2].u.i + aMem[pOp->p3].u.i;
                aMem[pOp->p1].flags = MEM_Int;
                break;
            }

            case OP_Gt: {
                int c = compare_values(&aMem[pOp->p2], &aMem[pOp->p3]);
                if (c > 0) {
                    pc = pOp->p1 - 1;
                }
                break;
            }

            case OP_Goto:
                pc = pOp->p1 - 1;
                break;

            case OP_OpenRead: {
                Btree *pBt = p->db->aDb[pOp->p3].pBt;
                sqlite3BtreeCursor(pBt, pOp->p2, 0, 0, p->apCsr[pOp->p1]);
                break;
            }

            case OP_Column: {
                BtCursor *pCsr = p->apCsr[pOp->p1];
                sqlite3VdbeMemSetNull(&aMem[pOp->p3]);
                sqlite3BtreeColumn(pCsr, pOp->p2, &aMem[pOp->p3]);
                break;
            }

            case OP_Next: {
                BtCursor *pCsr = p->apCsr[pOp->p1];
                int res;
                sqlite3BtreeNext(pCsr, &res);
                if (res == 0) {
                    pc = pOp->p2 - 1;  // 继续循环
                }
                break;
            }

            case OP_Halt:
                return pOp->p1;
        }
    }
}
```

### 生成 VDBE 代码

```c
// 代码生成器辅助函数
int sqlite3VdbeAddOp0(Vdbe *p, int op) {
    return sqlite3VdbeAddOp3(p, op, 0, 0, 0);
}

int sqlite3VdbeAddOp1(Vdbe *p, int op, int p1) {
    return sqlite3VdbeAddOp3(p, op, p1, 0, 0);
}

int sqlite3VdbeAddOp2(Vdbe *p, int op, int p1, int p2) {
    return sqlite3VdbeAddOp3(p, op, p1, p2, 0);
}

int sqlite3VdbeAddOp3(Vdbe *p, int op, int p1, int p2, int p3) {
    int i = p->nOp;
    VdbeOp *pOp;
    if (i >= p->nOpAlloc) {
        grow_op_array(p);
    }
    pOp = &p->aOp[i];
    pOp->opcode = op;
    pOp->p1 = p1;
    pOp->p2 = p2;
    pOp->p3 = p3;
    p->nOp++;
    return i;
}
```

### 实践练习

1. 实现一个简化的 VDBE，支持 Integer, Add, Goto, Halt 操作码
2. 实现 `EXPLAIN` 功能，打印 VDBE 程序
3. 编写简单的 VDBE 程序并执行

### 参考资料

- `src/vdbe.c` - VDBE 实现
- `src/vdbe.h` - VDBE 接口

---

## 第11天：查询规划与优化

### 学习目标
理解查询规划器如何选择最优的执行计划

### 查询规划器概述

查询规划器分析 SQL 查询，选择最优的执行策略。

### WhereLoop 结构

```c
// src/whereInt.h:129
struct WhereLoop {
    u32 iTab;               // 表的索引 (0..nTab-1)
    u32 iSortIdx;           // 用于排序的索引
    LogEst rSetup;          // 初始化代价
    LogEst rRun;            // 运行代价 (每行)
    LogEst nOut;            // 估计输出行数
    u16 wsFlags;            // WHERE 约束标志
    u16 nLTerm;             // WHERE 项的数量
    WhereTerm **aLTerm;     // WHERE 项数组
    Btree *pBtree;          // B-Tree 句柄
    Index *pIndex;          // 使用的索引
    Pragma *pPragmas;       // Pragma 设置
};
```

### 查询规划流程

```
1. 分析 WHERE 子句
   └─ 提取可用的约束条件
   └─ 估计选择性和代价

2. 为每个表生成可能的访问路径
   └─ 全表扫描
   └─ 索引扫描
   └─ 覆盖索引

3. 使用动态规划选择最优连接顺序
   └─ 评估每种连接组合
   └─ 计算总代价

4. 生成 VDBE 代码
   └─ 按最优顺序访问表
   └─ 应用 WHERE 条件
   └─ 生成结果行
```

### 代价估计

```c
// SQLite 使用 LogEst 格式进行代价估计
// LogEst 是以 2 为底的对数，比浮点数更快

typedef int64_t LogEst;

LogEst sqlite3LogEst(u64 x) {
    static const u64 a[] = {
        1, 2, 4, 8, 16, 32, 64, 128, 256, 512,
        1024, 2048, 4096, 8192, 16384, 32768,
        65536, 131072, 262144, 524288, 1048576,
        ...
    };
    // ... 二分查找最接近的 LogEst
}

// 代价模型
// 总代价 = setup_cost + row_est * per_row_cost
```

### 索引选择示例

```sql
-- 查询
SELECT * FROM orders WHERE user_id = 5 AND status = 'active'
```

考虑的访问路径：

1. **全表扫描**
   - 代价: 10000 (扫描所有行)
   - 输出: ~100 行

2. **使用 idx_user_id 索引**
   - 建立代价: 2 (查找用户 5)
   - 运行代价: 100 (约 100 订单)
   - 总代价: 2 + 100 = 102
   - 输出: ~10 行 (还需过滤 status)

3. **使用 idx_status 索引**
   - 建立代价: 3 (查找 active)
   - 运行代价: 1000 (约 1000 active 订单)
   - 总代价: 3 + 1000 = 1003
   - 输出: ~5 行 (还需过滤 user_id)

4. **使用复合索引 idx_user_status**
   - 建立代价: 2
   - 运行代价: 10 (精确匹配)
   - 总代价: 12
   - 输出: ~5 行

**选择: 使用 idx_user_status 索引**

### 简化的查询规划器

```c
typedef struct {
    int table_idx;
    int is_full_scan;
    Index *pIndex;
    LogEst cost;
} AccessPath;

typedef struct {
    AccessPath *paths;     // 访问路径数组
    int nPath;
    int *join_order;       // 连接顺序
} QueryPlan;

void optimize_select(ParseContext *pParse, Select *pSelect) {
    QueryPlan plan;
    plan.paths = malloc(sizeof(AccessPath) * pSelect->nSrc);
    plan.nPath = pSelect->nSrc;
    plan.join_order = malloc(sizeof(int) * pSelect->nSrc);

    // 1. 为每个表生成访问路径
    for (int i = 0; i < pSelect->nSrc; i++) {
        AccessPath *pPath = &plan.paths[i];
        pPath->table_idx = i;

        // 尝试全表扫描
        pPath->is_full_scan = 1;
        pPath->cost = estimate_full_scan_cost(pSelect->pSrc[i]);
        pPath->pIndex = NULL;

        // 尝试可用索引
        for (Index *pIdx = pSelect->pSrc[i].pIndex; pIdx; pIdx = pIdx->pNext) {
            LogEst idx_cost = estimate_index_cost(pIdx, pSelect->pWhere);
            if (idx_cost < pPath->cost) {
                pPath->is_full_scan = 0;
                pPath->cost = idx_cost;
                pPath->pIndex = pIdx;
            }
        }
    }

    // 2. 使用贪心算法选择连接顺序
    int used[MAX_TABLES] = {0};
    for (int i = 0; i < pSelect->nSrc; i++) {
        int best = -1;
        LogEst best_cost = -1;

        for (int j = 0; j < pSelect->nSrc; j++) {
            if (used[j]) continue;

            LogEst cost = estimate_join_cost(plan, used, j);
            if (best == -1 || cost < best_cost) {
                best = j;
                best_cost = cost;
            }
        }

        plan.join_order[i] = best;
        used[best] = 1;
    }

    // 3. 生成 VDBE 代码
    generate_code(pParse, &plan, pSelect);
}
```

### 实践练习

1. 实现代价估计函数
2. 实现简单的索引选择
3. 实现两表连接的顺序选择
4. 使用 `EXPLAIN QUERY PLAN` 比较不同查询计划

### 参考资料

- `src/where.c` - 查询规划器实现

---

## 第12天：聚集函数与排序

### 学习目标
实现聚集函数和排序功能

### 聚集函数支持

### 聚集函数操作码

| 操作码 | 描述 |
|--------|------|
| OP_AggStep | 处理聚集步骤 |
| OP_AggFinal | 完成聚集计算 |
| OP_AggInit | 初始化聚集上下文 |
| OP_SorterOpen | 打开排序器 |
| OP_SorterInsert | 插入排序键 |
| OP_SorterSort | 执行排序 |
| OP_SorterData | 获取排序后的数据 |

### 聚集函数实现

```c
// 聚集上下文
struct AggInfo {
    FuncDef *pFunc;         // 聚集函数
    Mem *pMem;              // 累积值
    int nAccumulator;       // 累积器数量
    Mem *aAccumulator;      // 累积器数组
};

// SQL: SELECT COUNT(*) FROM users WHERE age > 18
/*
VDBE 程序:
0     Init            0    5    0
1     OpenRead        0    2    0
2     Rewind          0    4    0
3       Column         0    1    1   r[1]=age
4       Integer        18   2    0   r[2]=18
5       Gt             2    7    1   if r[1]>r[2] goto 7
6       Next           0    3    0
7     AggInit         0    1    0   r[1]=count accumulator
8     Rewind          0    10   0
9       AggStep        1    0    0   count(*)
10    Next            0    9    0
11    AggFinal        1    3    0   r[3]=count(*)
12    ResultRow      3    1    0
13    Halt            0    0    0
*/

// OP_AggStep 实现
case OP_AggStep: {
    Mem *pMem = &aMem[pOp->p1];    // 累积器
    FuncDef *pFunc = pOp->p4.pFunc; // 聚集函数

    // 调用聚集函数的 step 函数
    pFunc->xStep(pFunc, pMem, p->nMem, aMem);
    break;
}

// OP_AggFinal 实现
case OP_AggFinal: {
    Mem *pMem = &aMem[pOp->p1];
    FuncDef *pFunc = pOp->p4.pFunc;

    // 调用聚集函数的 final 函数
    pFunc->xFinalize(pFunc, pMem);
    break;
}
```

### 常见聚集函数

```c
// COUNT 函数
static void count_step(sqlite3_context *ctx, int argc, sqlite3_value **argv) {
    sqlite3_int64 *pCount = (sqlite3_int64 *)sqlite3_aggregate_context(ctx, sizeof(sqlite3_int64));
    (*pCount)++;
}

static void count_final(sqlite3_context *ctx) {
    sqlite3_int64 count = *(sqlite3_int64 *)sqlite3_aggregate_context(ctx, 0);
    sqlite3_result_int64(ctx, count);
}

// SUM 函数
static void sum_step(sqlite3_context *ctx, int argc, sqlite3_value **argv) {
    double *pSum = (double *)sqlite3_aggregate_context(ctx, sizeof(double));
    *pSum += sqlite3_value_double(argv[0]);
}

static void sum_final(sqlite3_context *ctx) {
    double sum = *(double *)sqlite3_aggregate_context(ctx, 0);
    sqlite3_result_double(ctx, sum);
}

// AVG 函数
static void avg_step(sqlite3_context *ctx, int argc, sqlite3_value **argv) {
    struct AvgCtx {
        double sum;
        sqlite3_int64 count;
    } *pAvg = sqlite3_aggregate_context(ctx, sizeof(*pAvg));
    pAvg->sum += sqlite3_value_double(argv[0]);
    pAvg->count++;
}

static void avg_final(sqlite3_context *ctx) {
    struct AvgCtx *pAvg = sqlite3_aggregate_context(ctx, 0);
    sqlite3_result_double(ctx, pAvg->sum / pAvg->count);
}

// MAX/MIN 函数
static void max_step(sqlite3_context *ctx, int argc, sqlite3_value **argv) {
    sqlite3_value *pMax = sqlite3_aggregate_context(ctx, sizeof(sqlite3_value));
    if (pMax->flags == MEM_Null) {
        *pMax = *argv[0];
    } else if (compare_values(pMax, argv[0]) < 0) {
        *pMax = *argv[0];
    }
}
```

### 排序实现

```sql
-- SQL: SELECT * FROM users ORDER BY name, age DESC
```

对应的 VDBE 程序：

```
addr  opcode         p1    p2    p3  p4             comment
----  -------------  -----  -----  ---  -------------  ----------------------
0     Init           0     11    0
1     OpenRead       0     2     0
2     Rewind         0     7     0
3       Column         0     1     1   r[1]=name
4       Column         0     2     2   r[2]=age
5       Column         0     0     3   r[3]=*
6       SorterInsert   0    0    0   r[1..r[3]
7     Next           0     3     0
8     SorterSort     0    0    0
9     SorterData     0    4    0   r[4]=payload
10    ResultRow      4    3    0
11    SorterNext     0    9     0
12    Halt           0     0    0
```

### 排序器实现

```c
// 排序键比较
int sort_key_compare(const void *a, const void *b, SortInfo *pInfo) {
    for (int i = 0; i < pInfo->nKey; i++) {
        Mem *pA = &((Mem *)a)[i];
        Mem *pB = &((Mem *)b)[i];
        int cmp = compare_values(pA, pB);
        if (cmp != 0) {
            return pInfo->aSortOrder[i] ? cmp : -cmp;
        }
    }
    return 0;
}

// OP_SorterSort 实现
case OP_SorterSort: {
    VdbeCursor *pCsr = p->apCsr[pOp->p1];
    // 使用快速排序
    qsort_r(pCsr->aData, pCsr->nData, pCsr->nKey * sizeof(Mem),
            (void *)pCsr->pSortInfo, sort_key_compare);
    break;
}
```

### 实践练习

1. 实现简单的 COUNT 和 SUM 聚集函数
2. 实现单列排序
3. 测试 SELECT COUNT(*), AVG(score) FROM students

### 参考资料

- `src/func.c` - 聚集函数实现

---

## 第13天：子查询与连接

### 学习目标
理解子查询和连接的实现

### 连接类型

```sql
-- 内连接 (INNER JOIN)
SELECT * FROM a INNER JOIN b ON a.id = b.a_id

-- 左连接 (LEFT JOIN)
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id

-- 交叉连接 (CROSS JOIN)
SELECT * FROM a, b
```

### 嵌套循环连接

```
for (row1 in table1) {
    for (row2 in table2) {
        if (join_condition(row1, row2)) {
            output(row1, row2);
        }
    }
}
```

### VDBE 连接代码示例

```sql
-- SELECT a.name, b.value FROM a INNER JOIN b ON a.id = b.a_id
```

```
addr  opcode         p1    p2    p3  p4             comment
----  -------------  -----  -----  ---  -------------  ----------------------
0     Init           0     15    0
1     OpenRead       0     1     0   cursor 0 for table a
2     OpenRead       1     2     0   cursor 1 for table b
3     Rewind         0     13    0
4       Column         0     0     1   r[1]=a.id
5     Rewind          1     11    0
6       Column         1     1     2   r[2]=b.a_id
7       Eq             2     9     1   if r[2]==r[1] goto 9
8       Next           1     6     0
9       Column         0     1     3   r[3]=a.name
10      Column         1     0     4   r[4]=b.value
11      ResultRow      3     2     0   output r[3..r[4]
12      Next           1     6     0
13    Next            0     4     0
14    Halt            0     0     0
```

### 子查询处理

```sql
-- 相关子查询
SELECT * FROM orders o
WHERE total > (SELECT AVG(total) FROM orders WHERE user_id = o.user_id)
```

子查询可以通过以下方式优化：

1. **展平**: 将相关子查询转换为 JOIN
2. **物化**: 提前计算子查询结果
3. **协程**: 使用协程延迟计算

```sql
-- 展平为 JOIN
SELECT o.*
FROM orders o
JOIN (
    SELECT user_id, AVG(total) as avg_total
    FROM orders
    GROUP BY user_id
) avg ON o.user_id = avg.user_id
WHERE o.total > avg.avg_total
```

### 实践练习

1. 实现两表的内连接
2. 实现简单的子查询支持
3. 测试复杂查询性能

### 参考资料

- `src/where.c` - 连接和子查询处理

---

## 第14天：完整项目整合

### 学习目标
整合两周所学，构建一个功能完整的简化版 SQLite

### MiniSQL 最终项目

实现支持以下功能的数据库引擎：

#### 支持的 SQL 语句

```sql
-- DDL
CREATE TABLE table_name (column1 type, column2 type, ...)

-- DML
INSERT INTO table_name VALUES (value1, value2, ...)
SELECT column1, column2 FROM table_name WHERE condition
DELETE FROM table_name WHERE condition

-- 聚集
SELECT COUNT(*) FROM table_name
SELECT AVG(column) FROM table_name
SELECT MAX(column) FROM table_name

-- 连接
SELECT * FROM table1 INNER JOIN table2 ON condition

-- 排序
SELECT * FROM table_name ORDER BY column ASC
```

#### 架构设计

```
minisql/
├── include/
│   ├── minisql.h         # 公共 API
│   ├── parse.h           # 解析器
│   ├── vdbe.h            # VDBE
│   ├── btree.h           # B-Tree
│   ├── pager.h           # Pager
│   └── vfs.h             # VFS
├── src/
│   ├── main.c            # CLI
│   ├── minisql.c         # 主逻辑
│   ├── parse.c           # 解析器实现
│   ├── vdbe.c            # VDBE 实现
│   ├── btree.c           # B-Tree 实现
│   ├── pager.c           # Pager 实现
│   ├── vfs.c             # VFS 实现
│   ├── func.c            # 聚集函数
│   └── build.c           # 构建工具
├── test/
│   ├── test_basic.c      # 基础测试
│   ├── test_select.c     # 查询测试
│   ├── test_join.c       # 连接测试
│   └── test_benchmark.c  # 性能测试
└── README.md
```

#### API 设计

```c
// 初始化/清理
int minisql_open(const char *filename, minisql **ppDb);
int minisql_close(minisql *pDb);
int minisql_exec(minisql *pDb, const char *sql, callback cb, void *arg);

// 预编译语句
int minisql_prepare(minisql *pDb, const char *sql, int nBytes,
                    minisql_stmt **ppStmt);
int minisql_step(minisql_stmt *pStmt);
int minisql_finalize(minisql_stmt *pStmt);

// 值绑定
int minisql_bind_int(minisql_stmt *pStmt, int idx, int value);
int minisql_bind_text(minisql_stmt *pStmt, int idx,
                      const char *value, int n);

// 结果获取
int minisql_column_count(minisql_stmt *pStmt);
int minisql_column_int(minisql_stmt *pStmt, int idx);
const char *minisql_column_text(minisql_stmt *pStmt, int idx);
```

#### 实现路线图

**第一阶段：核心存储**
- [ ] VFS 层
- [ ] Pager 层
- [ ] B-Tree 层
- [ ] 基础事务

**第二阶段：SQL 处理**
- [ ] 分词器
- [ ] 解析器
- [ ] VDBE 引擎
- [ ] 代码生成

**第三阶段：查询功能**
- [ ] SELECT 查询
- [ ] INSERT/DELETE
- [ ] WHERE 条件
- [ ] ORDER BY

**第四阶段：高级功能**
- [ ] 聚集函数
- [ ] 连接操作
- [ ] 子查询
- [ ] 索引支持

#### 测试用例

```c
void test_comprehensive() {
    minisql *db;
    minisql_open(":memory:", &db);

    // 创建表
    minisql_exec(db, "CREATE TABLE users (id INT, name TEXT, age INT)", NULL, NULL);

    // 插入数据
    minisql_exec(db, "INSERT INTO users VALUES (1, 'Alice', 25)", NULL, NULL);
    minisql_exec(db, "INSERT INTO users VALUES (2, 'Bob', 30)", NULL, NULL);
    minisql_exec(db, "INSERT INTO users VALUES (3, 'Charlie', 20)", NULL, NULL);

    // 查询
    minisql_exec(db, "SELECT * FROM users WHERE age > 22", callback, NULL);

    // 聚集
    minisql_exec(db, "SELECT AVG(age) FROM users", callback, NULL);

    // 排序
    minisql_exec(db, "SELECT * FROM users ORDER BY age DESC", callback, NULL);

    minisql_close(db);
}
```

#### 扩展方向

- [ ] 添加 CREATE INDEX 支持
- [ ] 实现 WAL 模式
- [ ] 支持 PREPARED STATEMENTS
- [ ] 添加 EXPLAIN 功能
- [ ] 实现 MVCC
- [ ] 支持更多数据类型
- [ ] 添加约束 (PRIMARY KEY, UNIQUE, NOT NULL)
- [ ] 实现触发器
- [ ] 支持视图 (VIEW)
- [ ] 添加完整的错误处理

---

# 第三周：高级特性

## 第15天：约束系统实现

### 学习目标
理解 SQLite 如何实现和强制执行各种数据库约束

### 约束类型

```sql
-- PRIMARY KEY 约束
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT
);

-- UNIQUE 约束
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    order_no TEXT UNIQUE
);

-- FOREIGN KEY 约束
CREATE TABLE order_items (
    id INTEGER PRIMARY KEY,
    order_id INTEGER,
    product_id INTEGER,
    FOREIGN KEY (order_id) REFERENCES orders(id)
);

-- NOT NULL 约束
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

-- CHECK 约束
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    price REAL CHECK (price > 0)
);
```

### Column 结构

```c
// src/sqliteInt.h:2244
struct Column {
    char *zCnName;        // 列名
    unsigned notNull :4;  // NOT NULL 约束 (OE_ 代码)
    unsigned eCType :4;   // 类型 (COLTYPE_BLOB, INTEGER, TEXT, etc.)
    char affinity;        // 亲和性 (SQLITE_AFF_*)

    u8 szEst;             // 值估计大小
    u8 hName;             // 列名哈希 (加速查找)
    u16 iDflt;            // 默认值索引 (0=无)
    u16 colFlags;         // 标志位 (COLFLAG_*)

    // 列类型标志
    #define COLFLAG_PRIMKEY   0x0001  // 主键列
    #define COLFLAG_HIDDEN    0x0002  // 隐藏列
    #define COLFLAG_HASTYPE  0x0004  // 有类型后缀
    #define COLFLAG_UNIQUE    0x0008  // UNIQUE 列
    #define COLFLAG_NOTNULL  0x0010  // NOT NULL 列
};
```

### 主键约束

```c
// IPK (隐式主键) 机制
// Table.iPKey >= 0 表示有隐式主键

// 检查主键唯一性
int sqlite3UniqueConstraint(Parse *pParse, int onError, Index *pIdx) {
    // 在插入/更新时检查主键唯一性
    // 如果发现重复，根据 onError 处理:
    //   - OE_Abort: 回滚事务，返回错误
    //   - OE_Ignore: 跳过当前行
    //   - OE_Replace: 删除旧行后插入新行
}
```

### UNIQUE 约束

```c
// src/sqliteInt.h:2789 - Index 结构
struct Index {
    char *zName;             // 索引名
    i16 *aiColumn;           // 索引列数组 (0-based)

    // 索引类型
    // 0: 普通
    // 1: UNIQUE
    // 2: PRIMARY KEY
    // 3: IPK (INTEGER PRIMARY KEY)
    unsigned idxType:2;

    u8 onError;              // 违规时行为 (OE_Abort, OE_Ignore, etc.)

    Table *pTable;           // 所属表
    Pgno tnum;               // 根页面号
    // ... 更多字段
};
```

### FOREIGN KEY 约束

```c
// src/sqliteInt.h:2583
struct FKey {
    Table *pFrom;         // 子表 (包含外键的表)
    FKey *pNextFrom;      // 同一子表的下一个外键
    char *zTo;            // 父表名 (被引用的表)
    FKey *pNextTo;        // 同一父表的下一个外键

    int nCol;             // 列数
    u8 isDeferred;        // 是否延迟约束
    u8 aAction[2];        // ON DELETE 和 ON UPDATE 动作

    // ON DELETE/UPDATE 动作
    // OE_None: 无动作 (NO ACTION)
    // OE_Restrict: 禁止操作
    // OE_Cascade: 级联删除/更新
    // OE_SetNull: 设为 NULL

    Trigger *apTrigger[2]; // 实现级联动作的触发器

    // 列映射
    struct sColMap {
        int iFrom;    // 子表列索引
        char *zCol;   // 父表列名 (NULL=主键)
    } aCol[FLEXARRAY];
};
```

### 外键检查时机

```c
// 外键检查在数据修改时执行

// INSERT 操作:
// 1. 对于每个外键（当前表是子表），检查父表是否存在匹配行
//    - 不存在 → 递增约束计数器
// 2. 对于每个外键（当前表是父表），检查子表是否有依赖行
//    - 存在 → 递减约束计数器（约束现在满足）

// DELETE 操作:
// 1. 对于每个外键（当前表是子表），检查父表是否有匹配行
//    - 不存在 → 递减约束计数器
// 2. 对于每个外键（当前表是父表），检查子表是否有依赖行
//    - 存在 → 递增约束计数器（约束现在违反）

// UPDATE 操作:
// - 对于受影响的列的所有外键，执行 INSERT 和 DELETE 的组合
```

### 延迟 vs 立即约束

```c
// 延迟约束：提交时检查
if (pFKey->isDeferred) {
    // 使用全局约束计数器
    db->nDeferredCons++;
} else {
    // 立即约束：语句执行时检查
    if (violation) {
        return SQLITE_CONSTRAINT_FOREIGNKEY;
    }
}

// 提交时检查延迟约束
int sqlite3VdbeCommit(Vdbe *p) {
    if (db->nDeferredCons > 0) {
        return SQLITE_CONSTRAINT_FOREIGNKEY;
    }
}
```

### 实践练习

1. 实现 NOT NULL 约束检查
2. 实现 UNIQUE 约束（使用索引）
3. 实现简单的外键检查（子表 → 父表）
4. 测试约束违反时的各种错误处理

### 参考资料

- `src/fkey.c` - 外键实现
- `src/build.c` - DDL 和约束创建
- `src/insert.c` - INSERT 时的约束检查

---

## 第16天：触发器系统

### 学习目标
理解触发器的创建、存储和执行机制

### 触发器概述

触发器是在特定数据库事件（INSERT, UPDATE, DELETE）发生时自动执行的 SQL 语句。

### 触发器创建

```sql
-- BEFORE 触发器：在修改前执行
CREATE TRIGGER update_timestamp
BEFORE UPDATE ON users
FOR EACH ROW
BEGIN
    UPDATE users SET updated_at = datetime('now') WHERE id = NEW.id;
END;

-- AFTER 触发器：在修改后执行
CREATE TRIGGER log_changes
AFTER INSERT ON orders
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (table, action, row_id)
    VALUES ('orders', 'INSERT', NEW.id);
END;
```

### Trigger 结构

```c
// src/trigger.c
struct Trigger {
    char *zName;            // 触发器名
    char *table;             // 关联的表名
    Schema *pTabSchema;      // 表的模式

    // 触发时机
    u8 op;                 // TK_DELETE, TK_UPDATE, TK_INSERT
    u8 tr_tm;              // TRIGGER_BEFORE 或 TRIGGER_AFTER

    // 触发器类型
    u8 omask;              // 触发事件掩码
    u8 orconf;             // ON CONFLICT 处理方式

    // 触发器步骤列表（要执行的语句）
    TriggerStep *step_list;
};
```

### TriggerStep 结构

```c
// 触发器中的每个 SQL 语句被转换为 TriggerStep
struct TriggerStep {
    u8 op;                 // 操作类型
    u8 orconf;             // OR CONFLICT 子句

    // 语句组件
    Expr *pWhere;          // WHERE 条件
    ExprList *pExprList;     // 表达式列表
    ExprList *pIdList;       // 标识符列表
    Select *pSelect;        // SELECT 语句
    IdList *pIdList;        // ID 列表
    SrcList *pSrc;          // FROM 子句

    // Upsert 支持
    Upsert *pUpsert;       // ON CONFLICT ... DO UPDATE

    // 步骤间链接
    TriggerStep *pNext;
    char *zSpan;           // 原始 SQL 文本
};
```

### 触发器执行流程

```
INSERT/UPDATE/DELETE 操作
    ↓
查找相关触发器
    ↓
BEFORE 触发器 (在数据修改前执行)
    ↓
执行实际数据修改
    ↓
AFTER 触发器 (在数据修改后执行)
    ↓
继续执行
```

### NEW 和 OLD 引用

```sql
-- 触发器中可用的特殊行引用
-- NEW: INSERT/UPDATE 时的新值
-- OLD: UPDATE/DELETE 时的旧值

CREATE TRIGGER before_update
BEFORE UPDATE ON products
FOR EACH ROW
WHEN NEW.price < OLD.price
BEGIN
    -- 拒绝降价
    SELECT RAISE(ABORT, 'Cannot reduce price');
END;

CREATE TRIGGER archive_deleted
AFTER DELETE ON orders
FOR EACH ROW
BEGIN
    INSERT INTO orders_archive
    SELECT * FROM OLD;
END;
```

### 触发器编译

```c
// 触发器语句被编译为 VDBE 程序
// 然后嵌入到主 VDBE 程序中

// 主语句：INSERT INTO users VALUES (1, 'Alice')
// 触发器：UPDATE stats SET user_count = user_count + 1

// 生成的 VDBE 程序：
// 1. 执行触发器程序
// 2. 执行主 INSERT 语句
```

### 实践练习

1. 实现简单的 BEFORE INSERT 触发器
2. 实现 AFTER UPDATE 触发器访问 NEW 和 OLD 值
3. 实现触发器级联（如自动更新时间戳）
4. 测试触发器在事务回滚时的行为

### 参考资料

- `src/trigger.c` - 触发器实现
- `src/insert.c` - INSERT 时的触发器执行

---

## 第17天：视图系统

### 学习目标
理解视图的存储、展开和物化机制

### 视图概述

视图是虚拟表，其内容由存储的 SQL 查询定义。

### 视图创建

```sql
-- 创建视图
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active';

-- 使用视图
SELECT * FROM active_users WHERE name LIKE 'A%';

-- 可更新视图（有足够信息）
CREATE VIEW user_emails AS
SELECT id, name, email
FROM users;
```

### 视图存储

```c
// 视图作为特殊类型的表存储
// Table.tabFlags |= TF_View

struct Table {
    char *zName;            // 表/视图名
    Schema *pSchema;         // 所属模式

    // 视图标志
    u16 tabFlags;           // 包含 TF_View

    // 视图的 SELECT 语句存储在 pCheck 中
    // (通常用于 CHECK 约束，但视图复用此字段)
    ExprList *pCheck;       // 视图定义
};

// 视图标志
#define TF_View     0x0001  // 这是一个视图
#define TF_Ephemeral 0x0002  // 临时表
```

### 视图展开

视图展开是将视图定义替换到使用该视图的查询中。

```sql
-- 原查询
SELECT v.name, o.order_date
FROM active_users v
JOIN orders o ON v.id = o.user_id;

-- 展开后（查询规划器处理）
SELECT u.name, o.order_date
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE u.status = 'active';
```

### 视图展开算法

```c
// 查询规划器中的视图展开过程

int sqlite3ViewGetColumnNames(Parse *pParse, Table *pView) {
    // 获取视图的列名
    // 分析视图定义中的 SELECT 语句
    Select *pSelect = pView->pCheck;

    // 确定输出列
    resolve_column_names(pParse, pSelect);

    return SQLITE_OK;
}

// 递归展开视图
int expand_view(Parse *pParse, Select *pSelect) {
    for (int i = 0; i < pSelect->pSrc->nSrc; i++) {
        Table *pTab = pSelect->pSrc->a[i].pTab;

        if (pTab->tabFlags & TF_View) {
            // 这是一个视图，需要展开
            Select *pViewDef = pTab->pCheck;

            // 替换源表为视图的源表
            expand_src_list(pSelect, pViewDef->pSrc, i);

            // 合并 WHERE 条件
            merge_where_clauses(pSelect, pViewDef->pWhere);

            // 处理 JOIN 条件
            // ... 可能需要重命名列
        }
    }
    return SQLITE_OK;
}
```

### 视图物化

当视图无法直接展开时，需要将其物化为临时表。

```sql
-- 可能需要物化的情况：
-- 1. 视图包含 UNION
CREATE VIEW combined AS
SELECT * FROM table1
UNION ALL
SELECT * FROM table2;

-- 2. 视图包含聚合
CREATE VIEW order_totals AS
SELECT user_id, SUM(total) as total
FROM orders
GROUP BY user_id;

-- 3. 视图包含 ORDER BY/LIMIT
CREATE VIEW top_products AS
SELECT * FROM products
ORDER BY sales DESC
LIMIT 10;
```

### 可更新视图

```sql
-- 可更新视图：SQLite 可以自动推导如何更新
CREATE VIEW user_info AS
SELECT id, name, email, status
FROM users;

-- 这些操作会被转换为对基表的操作：
INSERT INTO user_info (name, email) VALUES ('Bob', 'bob@example.com');
-- → INSERT INTO users (name, email) VALUES ('Bob', 'bob@example.com');

UPDATE user_info SET email = 'new@email.com' WHERE id = 1;
-- → UPDATE users SET email = 'new@email.com' WHERE id = 1;

DELETE FROM user_info WHERE id = 1;
-- → DELETE FROM users WHERE id = 1;
```

### 实践练习

1. 实现简单的视图存储（将 SELECT 语句存储为特殊表）
2. 实现视图展开（替换视图引用为实际表）
3. 处理视图列名解析
4. 测试视图的只读和可更新行为

### 参考资料

- `src/view.c` - 视图实现
- `src/select.c` - 查询展开逻辑

---

## 第18天：索引管理

### 学习目标
深入理解索引的创建、维护和使用

### 索引类型

```sql
-- B-Tree 索引（默认）
CREATE INDEX idx_user_email ON users(email);

-- 唯一索引
CREATE UNIQUE INDEX idx_order_no ON orders(order_number);

-- 复合索引
CREATE INDEX idx_order_user_date ON orders(user_id, order_date);

-- 表达式索引
CREATE INDEX idx_user_upper ON users(UPPER(name));

-- 部分索引
CREATE INDEX idx_active_orders ON orders(status)
WHERE status = 'completed';

-- WITHOUT ROWID 表（主键即索引）
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL
) WITHOUT ROWID;
```

### Index 结构详解

```c
// src/sqliteInt.h:2789
struct Index {
    char *zName;             // 索引名
    i16 *aiColumn;           // 索引包含的列（1-based in pTable）
    LogEst *aiRowLogEst;     // 统计信息：每列估计的选择行数

    Table *pTable;           // 索引所属的表
    char *zColAff;           // 每列的亲和性字符串
    Index *pNext;            // 同一表的下一个索引
    Schema *pSchema;         // 所属模式

    u8 *aSortOrder;          // 排序顺序：0=ASC, 1=DESC
    const char **azColl;     // 每列的排序规则名
    Expr *pPartIdxWhere;     // 部分索引的 WHERE 条件
    ExprList *aColExpr;      // 表达式索引的表达式列表

    Pgno tnum;               // 索引 B-Tree 的根页面
    LogEst szIdxRow;         // 索引行的平均大小
    u16 nKeyCol;             // 形成键的列数
    u16 nColumn;             // 索引 B-Tree 中的列数
    u8 onError;              // 约束违反时的处理方式

    // 索引类型
    unsigned idxType:2;      // 0=普通, 1=UNIQUE, 2=PRIMARY, 3=IPK
    unsigned bUnordered:1;   // 只用于 =/IN 查询
    unsigned uniqNotNull:1;   // UNIQUE 且所有列 NOT NULL
    unsigned isResized:1;    // 是否已调用 resizeIndexObject()
};
```

### 索引创建

```c
// src/build.c
int sqlite3CreateIndex(Parse *pParse, Token *pName, SrcList *pTable,
                      ExprList *pList, int onError, Token *pStart,
                      Expr *pPIWhere, ExprList *pList1,
                      int sortOrder, int ifTail) {
    // 1. 解析索引定义
    Index *pIndex = sqlite3AllocateIndexObject(db);

    // 2. 设置索引列
    for (int i = 0; i < pList->nExpr; i++) {
        pIndex->aiColumn[i] = find_column(pTable, pList->a[i].zEName);
    }

    // 3. 设置排序顺序
    for (int i = 0; i < pIndex->nKeyCol; i++) {
        pIndex->aSortOrder[i] = sortOrder;
    }

    // 4. 创建索引 B-Tree
    int rc = sqlite3BtreeCreateIndex(pTable->pBt, pIndex);

    // 5. 链接到表
    pIndex->pNext = pTable->pIndex;
    pTable->pIndex = pIndex;

    return SQLITE_OK;
}
```

### 索引维护

INSERT/UPDATE/DELETE 操作时自动维护索引：

```c
// INSERT 操作
int sqlite3Insert(Parse *pParse, SrcList *pTabList,
                ExprList *pList, IdList *pColumn,
                int onError) {
    Table *pTab = pTabList->a[0].pTab;

    // 1. 插入到主表
    sqlite3BtreeInsert(pTab->pBtree, rowid, pData, nData);

    // 2. 插入到每个索引
    for (Index *pIdx = pTab->pIndex; pIdx; pIdx = pIdx->pNext) {
        // 构建索引键（包含所有索引列）
        build_index_key(pIdx, pData, nData, &idxKey, &idxKeyLen);

        // 检查 UNIQUE 约束
        if (pIdx->idxType == IDX_UNIQUE) {
            if (check_unique_violation(pIdx, idxKey, idxKeyLen)) {
                handle_constraint_error(pIdx->onError);
            }
        }

        // 插入索引记录
        sqlite3BtreeInsert(pIdx->pBtree, idxKey, idxKeyLen,
                           rowid, NULL, 0);
    }
}

// UPDATE 操作
int sqlite3Update(Parse *pParse, SrcList *pTabList,
                ExprList *pChanges, Expr *pWhere,
                int onError) {
    Table *pTab = pTabList->a[0].pTab;

    // 1. 查找旧行
    sqlite3BtreeMoveto(pCur, rowid, ...);
    // 2. 从索引删除旧索引记录
    for (Index *pIdx = pTab->pIndex; pIdx; pIdx = pIdx->pNext) {
        build_index_key(pIdx, oldData, oldLen, &oldIdxKey, &oldIdxKeyLen);
        sqlite3BtreeDelete(pIdx->pCursor);
    }

    // 3. 从主表删除旧行
    sqlite3BtreeDelete(pCur);

    // 4. 插入新行到主表
    sqlite3BtreeInsert(pTab->pBtree, rowid, newData, nLen);

    // 5. 插入新索引记录
    for (Index *pIdx = pTab->pIndex; pIdx; pIdx = pIdx->pNext) {
        build_index_key(pIdx, newData, newLen, &newIdxKey, &newIdxKeyLen);
        sqlite3BtreeInsert(pIdx->pBtree, newIdxKey, newIdxKeyLen,
                           rowid, NULL, 0);
    }
}
```

### 覆盖索引

```sql
-- 覆盖索引：所有查询列都在索引中
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT,
    age INTEGER
);

CREATE INDEX idx_users_name_email ON users(name, email);

-- 这个查询使用覆盖索引（不需要访问表）
SELECT name, email FROM users WHERE name LIKE 'A%';

-- VDBE 程序：
-- 1. OpenRead idx_users_name_email
-- 2. 使用索引搜索
-- 3. 直接返回索引中的数据
-- (无需 OpenRead 主表！)
```

### 索引统计信息

```c
// ANALYZE 命令收集统计信息
struct IndexSample {
    void *p;              // 采样记录指针
    int n;                // 采样大小
    tRowcnt *anEq;        // 等于该值的估计行数
    tRowcnt *anLt;        // 小于该值的估计行数
    tRowcnt *anDLt;       // 小于该值的不同值数
};

// 统计信息用于查询规划：
// - 估计索引的选择性
// - 估计索引的大小
// - 选择最优连接顺序
```

### 实践练习

1. 实现 CREATE INDEX 语句解析
2. 实现索引插入/删除逻辑
3. 实现覆盖索引优化（避免表访问）
4. 使用 ANALYZE 收集并使用统计信息

### 参考资料

- `src/build.c` - 索引创建
- `src/insert.c` - INSERT 时的索引维护
- `src/where.c` - 索引选择和使用

---

## 第19天：CTE (Common Table Expressions)

### 学习目标
理解 WITH 子句和递归查询的实现

### CTE 概述

CTE 允许在查询中定义临时命名结果集，可以在主查询中引用。

### 非递归 CTE

```sql
-- 简单 CTE
WITH active_users AS (
    SELECT * FROM users WHERE status = 'active'
)
SELECT u.name, o.order_date
FROM active_users u
JOIN orders o ON u.id = o.user_id;

-- 多个 CTE
WITH
    recent_orders AS (
        SELECT * FROM orders WHERE order_date > date('now', '-7 days')
    ),
    active_users AS (
        SELECT * FROM users WHERE status = 'active'
    )
SELECT u.name, o.*
FROM recent_orders o
JOIN active_users u ON o.user_id = u.id;
```

### 递归 CTE

```sql
-- 计算层次结构
WITH RECURSIVE employee_tree AS (
    -- 锚成员：递归基础
    SELECT id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 递归成员
    SELECT e.id, e.name, e.manager_id, t.level + 1
    FROM employees e
    JOIN employee_tree t ON e.manager_id = t.id
)
SELECT * FROM employee_tree ORDER BY level, name;
```

### With 结构

```c
// CTE 在查询规划期间管理
struct With {
    With *pOuter;           // 外层 WITH (嵌套 CTE)
    char **a;               // CTE 名称数组
    Table **pTab;           // CTE 表对象数组
    int nCte;               // CTE 数量
};

// 在 SELECT 语句中
struct Select {
    // ...
    With *pWith;             // 此查询关联的 WITH 子句
};
```

### CTE 物化策略

```c
// src/select.c

int sqlite3WithPush(Parse *pParse, With *pWith) {
    // 将 CTE 推入解析上下文
    pWith->pOuter = pParse->pWith;
    pParse->pWith = pWith;
}

// CTE 可以在以下场景物化：
// 1. 递归 CTE（必须）
// 2. 多次引用同一 CTE（可能）
// 3. 复杂查询（可能）

int materialize_cte(Parse *pParse, Select *pSelect, Table *pCte) {
    // 创建临时表存储 CTE 结果
    Table *pTemp = create_temp_table(pParse);

    // 执行 CTE SELECT，写入临时表
    generate_code_for_cte(pParse, pCte->pSelect, pTemp);

    return pTemp;
}
```

### 递归 CTE 实现

```sql
-- 递归 CTE 执行模型
-- 1. 执行锚成员查询，存入临时表
-- 2. 循环：读取临时表，执行递归成员查询
-- 3. 将新行追加到临时表
-- 4. 重复直到没有新行
-- 5. 从临时表读取最终结果

-- SQLite 实现细节：
int sqlite3CodeRecursiveCTE(Parse *pParse, Select *pSelect) {
    // 1. 生成代码执行锚成员
    generate_anchor_step(pParse, pSelect);

    // 2. 生成循环执行递归成员
    //    a. 读取临时表（已计算行）
    //    b. 执行递归查询（引用临时表）
    //    c. 将新结果插入临时表
    generate_recursive_step(pParse, pSelect);

    // 3. 生成最终 SELECT（从临时表读取）
    generate_final_select(pParse, pSelect);
}
```

### CTE 优化

```c
// 查询规划器优化 CTE 引用
int optimize_cte_usage(Select *pSelect) {
    // 1. 检查 CTE 引用次数
    // 2. 如果只引用一次，考虑内联（展开到主查询）
    // 3. 如果多次引用，考虑物化

    // 内联示例：
    // WITH active AS (SELECT * FROM users WHERE active)
    // SELECT * FROM active WHERE name = 'Bob'
    // → 展开为：SELECT * FROM users WHERE active AND name = 'Bob'

    // 物化示例：
    // WITH active AS (SELECT * FROM users WHERE active)
    // SELECT u.*, o.* FROM active u JOIN orders o ON u.id = o.user_id
    //           WHERE u.name LIKE 'A%'
    // SELECT u.*, o.* FROM active u JOIN orders o ON u.id = o.user_id
    // WHERE u.active AND u.name LIKE 'A%'
}
```

### 实践练习

1. 实现非递归 CTE 支持
2. 实现递归 CTE（需要临时表和循环）
3. 实现简单 CTE 优化（单次引用内联）
4. 测试层次数据查询（如组织架构）

### 参考资料

- `src/select.c` - CTE 实现和展开
- `src/whereInt.h` - With 结构定义

---

## 第20天：内存管理

### 学习目标
理解 SQLite 的内存分配、类型系统和引用计数

### Mem 结构

```c
// src/vdbeInt.h
typedef struct sqlite3_value Mem;

struct Mem {
    union MemValue {
        double r;              // Real value
        i64 i;               // Integer value
        int nZero;             // Number of zero bytes
    } u;

    char *z;                // String/BLOB value
    int n;                  // Length of string/BLOB
    u16 flags;              // Type flags

    // 内存所有权标志
    // MEM_Dyn: z 指向动态分配的内存
    // MEM_Static: z 指向静态字符串
    // MEM_Ephem: z 在栈上，需要复制
    // MEM_Agg: 聚集上下文
};
```

### Mem 类型标志

```c
// 类型标志
#define MEM_Null      0x0001  // NULL 值
#define MEM_Str       0x0002  // String
#define MEM_Int       0x0004  // Integer
#define MEM_Real      0x0008  // Real (float)
#define MEM_Blob      0x0010  // BLOB

// 内存所有权
#define MEM_Dyn      0x0200  // z 指向 malloc'd 内存
#define MEM_Static   0x0400  // z 指向静态字符串
#define MEM_Ephem    0x0800  // z 在栈上
#define MEM_Agg      0x1000  // 聚集值
#define MEM_Zero     0x2000  // nZero 字节为 0

// 类型转换
#define MEM_Str       0x0002  // String
#define MEM_Int       0x0004  // Integer
#define MEM_Real      0x0008  // Real
```

### 类型系统和亲和性

```c
// 列亲和性（决定如何存储不同类型的值）
#define SQLITE_AFF_NONE     0   // 无亲和性
#define SQLITE_AFF_TEXT     1   // TEXT 亲和性
#define SQLITE_AFF_NUMERIC  2   // NUMERIC 亲和性
#define SQLITE_AFF_INTEGER  3   // INTEGER 亲和性
#define SQLITE_AFF_REAL     4   // REAL 亲和性

// 亲和性转换
sqlite3_value *value_to_real(Mem *pMem) {
    if (pMem->flags & MEM_Int) {
        pMem->r = (double)pMem->u.i;
        pMem->flags = MEM_Real;
    } else if (pMem->flags & MEM_Str) {
        pMem->r = atof(pMem->z);
        pMem->flags = MEM_Real;
        sqlite3DbFree(db, pMem->z);
    }
}
```

### 内存分配策略

```c
// SQLite 使用多种分配器优化内存使用

// 1. Lookaside（旁路）分配器
//    - 快速的小对象分配
//    - 固定大小的槽位池
struct LookasideSlot {
    struct LookasideSlot *pNext;  // 下一个空闲槽位
};

struct Lookaside {
    int nOut;               // 总分配数
    int nHit;                // 缓存命中数
    int nMiss;               // 缓存未命中数

    void *pBuf;              // 缓冲区
    int sz;                  // 槽位大小
    int nSlot;               // 槽位数
};

int sqlite3DbMallocRaw(sqlite3 *db, int n) {
    // 1. 尝试从 lookaside 分配
    if (db->lookaside.bEnabled && n <= db->lookaside.sz) {
        LookasideSlot *p = db->lookaside.pFree;
        if (p) {
            db->lookaside.pFree = p->pNext;
            db->lookaside.nHit++;
            return (void *)p;
        }
    }

    // 2. 回退到系统分配器
    db->lookaside.nMiss++;
    return db->pMethods->xMalloc(n);
}

// 2. 零分配（malloc + memset）
void *sqlite3DbMallocZero(sqlite3 *db, int n) {
    void *p = sqlite3DbMallocRaw(db, n);
    if (p) {
        memset(p, 0, n);
    }
    return p;
}
```

### 值复制与引用计数

```c
// 深度复制 vs 浅复制

int sqlite3VdbeMemCopy(Mem *pTo, const Mem *pFrom) {
    // 浅复制（共享大对象）
    if (pFrom->flags & MEM_Str) {
        // 复制字符串，共享缓冲区
        pTo->z = pFrom->z;
        pTo->n = pFrom->n;
        pTo->flags = pFrom->flags | MEM_Ephem;

        // 增加引用计数（如果有）
        if (pFrom->flags & MEM_Dyn) {
            // 共享动态内存
            pTo->xDel = pFrom->xDel;
        }
    } else if (pFrom->flags & MEM_Int) {
        pTo->u.i = pFrom->u.i;
        pTo->flags = MEM_Int;
    }
    return SQLITE_OK;
}

// 深度复制（完全独立）
int sqlite3VdbeMemDeepCopy(Mem *pTo, const Mem *pFrom) {
    if (pFrom->flags & MEM_Str) {
        // 分配新内存并复制字符串
        pTo->z = sqlite3DbMallocRaw(db, pFrom->n + 1);
        memcpy(pTo->z, pFrom->z, pFrom->n);
        pTo->n = pFrom->n;
        pTo->flags = MEM_Str | MEM_Dyn;
    } else if (pFrom->flags & MEM_Int) {
        pTo->u.i = pFrom->u.i;
        pTo->flags = MEM_Int;
    }
    return SQLITE_OK;
}
```

### 内存释放

```c
// 释放 Mem 时需要小心处理所有权
void sqlite3ValueFree(sqlite3_value *pVal) {
    Mem *p = (Mem *)pVal;

    if (p->flags & MEM_Dyn) {
        // 释放动态分配的内存
        sqlite3DbFree(db, p->z);
    }

    // 清除标志
    p->flags = MEM_Null;
    p->z = 0;
    p->n = 0;
}
```

### 实践练习

1. 实现简单的 Mem 类型系统（Int, Real, String, NULL）
2. 实现类型转换（Int → Real, String → Int）
3. 实现 lookaside 分配器（固定大小槽位池）
4. 实现引用计数用于共享字符串

### 参考资料

- `src/vdbeInt.h` - Mem 和相关结构定义
- `src/mem*.c` - 内存管理实现

---

## 第21天：JSON 扩展

### 学习目标
理解 SQLite 的 JSON 支持和实现

### JSON 概述

SQLite 内置 JSON 支持，提供了一套处理 JSON 数据的函数。

### JSON 函数

```sql
-- JSON 提取
SELECT json_extract('{"name": "Alice", "age": 25}', '$.name');
-- → "Alice"

SELECT json_extract(data, '$.items[0].price')
FROM products;

-- JSON 验证
SELECT json_valid('{"name": "Alice"}');
-- → 1

-- JSON 构造
SELECT json_object('name', 'Alice', 'age', 25);
-- → {"name":"Alice","age":25}

SELECT json_array(1, 2, 3);
-- → [1,2,3]

-- JSON 修改
SELECT json_set('{"name": "Bob"}', '$.name', 'Alice');
-- → {"name":"Alice"}

SELECT json_insert('{"name": "Bob"}', '$.email', 'alice@example.com');
-- → {"name":"Bob","email":"alice@example.com"}

-- JSON 聚合
SELECT json_each('{"a": 1, "b": 2}');
-- → [{"key":"a","value":1},{"key":"b","value":2}]

SELECT json_array_length('[1, 2, 3, 4]');
-- → 4
```

### JSON 路径表达式

```sql
-- JSON 路径语法
$                    - 根节点
$.name               - name 属性
$.items[0]          - 数组第一个元素
$.items[*].price   - 所有元素的 price 属性
$..id                - 任意深度的 id 属性

-- 示例
SELECT json_extract(data, '$.store.items[0..2].name')
FROM orders;
-- 获取 store.items 的前 3 个元素的 name
```

### JSON 存储格式

```c
// SQLite 支持两种 JSON 存储格式：
// 1. TEXT (JSON): RFC 8259 格式的字符串
// 2. BLOB (JSONB): 二进制编码，更小更快

// JSONB 编码
typedef struct {
    u8 type;     // 类型（对象、数组、字符串、数字等）
    u32 len;     // 值长度
} JsonHeader;

// JSON 类型
#define JSONB_NULL     0
#define JSONB_TRUE     1
#define JSONB_FALSE    2
#define JSONB_INT      3
#define JSONB_REAL     4
#define JSONB_STR      5
#define JSONB_ARR      6
#define JSONB_OBJ      7
```

### JSON 解析

```c
// 简化的 JSON 解析器

typedef enum {
    JSON_NULL,
    JSON_BOOL,
    JSON_NUMBER,
    JSON_STRING,
    JSON_ARRAY,
    JSON_OBJECT
} JsonType;

typedef struct JsonNode {
    JsonType type;
    const char *key;      // 对象的键
    union {
        i64 iValue;
        double rValue;
        const char *zValue;
        struct JsonNode *pChildren;  // 数组/对象的子节点
    } u;
} JsonNode;

JsonNode *parse_json(const char *zJson, int *pError) {
    JsonNode *pRoot = NULL;
    const char *p = zJson;

    // 跳过空白
    while (isspace(*p)) p++;

    // 解析值
    switch (*p) {
        case '{':
            pRoot = parse_object(&p);
            break;
        case '[':
            pRoot = parse_array(&p);
            break;
        case '"':
            pRoot = parse_string(&p);
            break;
        case 't':
            pRoot = parse_true(&p);
            break;
        case 'f':
            pRoot = parse_false(&p);
            break;
        case 'n':
            pRoot = parse_null(&p);
            break;
        case '0': case '1': case '2': case '3': case '4':
        case '5': case '6': case '7': case '8': case '9':
        case '-': case '.':
            pRoot = parse_number(&p);
            break;
        default:
            *pError = 1;
            return NULL;
    }

    return pRoot;
}
```

### 路径求值

```c
// JSON 路径解析和求值

typedef struct {
    const char *path;       // 路径字符串
    int nComponent;          // 组件数
    Component *aComponent;  // 路径组件
} JsonPath;

typedef enum {
    PATH_ROOT,      // $
    PATH_OBJECT,    // .key
    PATH_ARRAY     // [index]
} ComponentType;

// 路径求值
JsonNode *json_path_eval(JsonNode *pRoot, JsonPath *pPath) {
    JsonNode *pCurrent = pRoot;

    for (int i = 0; i < pPath->nComponent; i++) {
        Component *pComp = &pPath->aComponent[i];

        if (pComp->type == PATH_OBJECT) {
            // 对象访问
            if (pCurrent->type != JSON_OBJECT) {
                return NULL;
            }
            pCurrent = find_object_child(pCurrent, pComp->zKey);
        } else if (pComp->type == PATH_ARRAY) {
            // 数组访问
            if (pCurrent->type != JSON_ARRAY) {
                return NULL;
            }
            pCurrent = &pCurrent->u.pChildren[pComp->index];
        } else if (pComp->type == PATH_WILDCARD) {
            // 通配符 ..（递归搜索）
            // 需要完整树遍历
            pCurrent = json_find_recursive(pRoot, pComp->zKey);
        }
    }

    return pCurrent;
}
```

### 实践练习

1. 实现基本的 JSON 解析器（对象、数组、字符串、数字）
2. 实现 json_extract 函数（路径解析和求值）
3. 实现 json_object 和 json_array 构造函数
4. 实现简单的 JSONB 编码/解码

### 参考资料

- `ext/misc/json1.c` - JSON 扩展实现
- RFC 8259 - JSON 格式规范

---

## 第22天：高级主题综合

### 学习目标
整合第三周所学，实现更多高级特性

### 实践项目：MiniSQL Advanced

实现以下高级功能：

#### 约束支持
```sql
-- [ ] PRIMARY KEY 约束
-- [ ] UNIQUE 约束
-- [ ] NOT NULL 约束
-- [ ] CHECK 约束
```

#### 触发器
```sql
-- [ ] BEFORE 触发器
-- [ ] AFTER 触发器
-- [ ] NEW 和 OLD 引用
```

#### 视图
```sql
-- [ ] CREATE VIEW
-- [ ] 视图展开
-- [ ] 可更新视图
```

#### 高级索引
```sql
-- [ ] 复合索引
-- [ ] 表达式索引
-- [ ] 部分索引
-- [ ] 覆盖索引优化
```

#### CTE 支持
```sql
-- [ ] 非递归 CTE
-- [ ] 递归 CTE
-- [ ] CTE 物化
```

#### 扩展架构
```c
// [ ] 内存池（lookaside）
// [ ] 类型亲和性系统
// [ ] 自定义函数接口
// [ ] 自定义聚合函数接口
```

### 综合测试

```sql
-- 测试完整功能集

-- 1. 创建带约束的表
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    sku TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    price REAL CHECK (price > 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. 创建索引
CREATE INDEX idx_products_name ON products(name);
CREATE INDEX idx_products_price ON products(price);

-- 3. 创建视图
CREATE VIEW available_products AS
SELECT * FROM products WHERE price > 0;

-- 4. 创建触发器
CREATE TRIGGER update_product_timestamp
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    UPDATE products SET updated_at = CURRENT_TIMESTAMP
    WHERE id = NEW.id;
END;

-- 5. 使用 CTE
WITH category_stats AS (
    SELECT category, COUNT(*) as cnt, AVG(price) as avg_price
    FROM products
    GROUP BY category
)
SELECT c.category, c.cnt, c.avg_price, p.*
FROM category_stats c
CROSS JOIN (SELECT * FROM available_products) p
WHERE p.price >= c.avg_price * 0.8;

-- 6. JSON 支持
CREATE TABLE config (
    id INTEGER PRIMARY KEY,
    data JSON
);

INSERT INTO config (data)
VALUES (json_object('theme', 'dark', 'fontSize', 14));

SELECT json_extract(data, '$.fontSize') FROM config;
```

### 架构扩展

```c
// 高级功能实现检查清单

// 约束
#define HAS_PRIMARY_KEY     0x01
#define HAS_UNIQUE         0x02
#define HAS_NOT_NULL       0x04
#define HAS_CHECK          0x08
#define HAS_FK             0x10

// 触发器
#define HAS_BEFORE_TRIGGER  0x20
#define HAS_AFTER_TRIGGER   0x40

// 视图
#define HAS_VIEW          0x80

// CTE
#define HAS_CTE            0x100
#define HAS_RECURSIVE      0x200

// JSON
#define HAS_JSON           0x400

typedef struct {
    // ... 基础字段
    int features;           // 支持的特性标志位
} MiniSQL;

// 查询规划器需要根据特性选择策略
int plan_query(MiniSQL *db, Select *pSelect) {
    if (db->features & HAS_CTE) {
        // 使用支持 CTE 的规划
        plan_with_cte(pSelect);
    }

    if (db->features & HAS_VIEW) {
        // 需要展开视图
        expand_views(pSelect);
    }

    // ... 更多特性
}
```

### 进阶主题

#### EXPLAIN QUERY PLAN

```sql
-- 查看查询计划
EXPLAIN QUERY PLAN
SELECT * FROM products WHERE name LIKE 'A%' AND price > 10;

-- 输出示例：
-- SCAN products (~100000 rows)
--   USE TEMP B-TREE FOR IN-ORDER BY
--   SEARCH products USING INDEX idx_products_name (name>? AND name<?)
--     (~5000 rows)
```

#### 自定义函数

```c
// 注册标量函数
sqlite3_create_function(db, "upper", 1, SQLITE_UTF8,
                         upper_func, NULL, NULL);

// 注册聚合函数
sqlite3_create_function(db, "group_concat", -1, SQLITE_UTF8 | SQLITE_DETERMINISTIC,
                         NULL, group_concat_step, group_concat_final, NULL);
```

### 参考资料

- `ext/misc/` - 各种扩展实现
- `src/select.c` - CTE 和视图
- `src/trigger.c` - 触发器系统

---

# 总结与进阶建议

## 学习成果

完成本课程后，你将能够：

1. 理解数据库系统的分层架构
2. 从零实现一个 B+Tree 存储引擎
3. 理解事务和 WAL 的实现
4. 构建一个 SQL 解析器和虚拟机
5. 实现查询规划和优化
6. 添加聚集函数、连接等高级功能

## 进阶学习方向

### 1. 并发控制
- MVCC (多版本并发控制)
- 两阶段锁协议
- 乐观并发控制

### 2. 索引优化
- B+Tree 变体
- 哈希索引
- 位图索引
- 全文索引 (FTS)

### 3. 查询优化
- 基于规则的优化
- 基于代价的优化
- 统计信息收集
- 自适应查询处理

### 4. 分布式数据库
- 分片策略
- 一致性协议
- 分布式事务
- CAP 理论

### 5. 列式存储
- 列式 vs 行式
- 压缩技术
- 向量化执行

## 推荐阅读

1. **Architecture of a Database System**
   - Hellerstein, Stonebraker, 等

2. **Database System Concepts**
   - Silberschatz, Korth, Sudarshan

3. **Designing Data-Intensive Applications**
   - Martin Kleppmann

4. **SQLite 源码分析**
   - https://sqlite.org/arch.html

## 参考资源

- SQLite 官方文档: https://sqlite.org/
- SQLite 源码: https://github.com/mackyle/sqlite
- Lemon 解析器: https://sqlite.org/src/file/doc/lemon.html

---

祝你学习愉快！如有问题，欢迎在讨论区提问。

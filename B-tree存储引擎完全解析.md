# SQLite B-tree存储引擎完全解析

> 🌳 深入剖析SQLite的核心存储层——B-tree引擎

---

## 📖 目录

- [B-tree架构总览](#b-tree架构总览)
- [文件格式详解](#文件格式详解)
- [页面类型与结构](#页面类型与结构)
- [B-tree游标操作](#b-tree游标操作)
- [插入与删除算法](#插入与删除算法)
- [平衡与分裂](#平衡与分裂)
- [实战案例分析](#实战案例分析)

---

## B-tree架构总览

### 设计哲学

SQLite使用B+tree变体作为唯一的存储结构：

```
┌─────────────────────────────────────┐
│  SQLite数据库文件                    │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  File Header (100字节)        │  │
│  ├──────────────────────────────┤  │
│  │  Page 1: Schema B-tree Root  │  │
│  │  (sqlite_schema表)           │  │
│  ├──────────────────────────────┤  │
│  │  Page 2: User Table 1        │  │
│  ├──────────────────────────────┤  │
│  │  Page 3: Index 1             │  │
│  ├──────────────────────────────┤  │
│  │  Page 4: User Table 2        │  │
│  ├──────────────────────────────┤  │
│  │  ...                         │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘

两种B-tree类型：
┌────────────────────────┬────────────────────────┐
│  Table B-tree          │  Index B-tree          │
│  (IntKey)              │  (非IntKey)            │
├────────────────────────┼────────────────────────┤
│  - Key: 64位整数       │  - Key: 任意数据       │
│  - 数据在叶子节点       │  - 数据也在叶子节点     │
│  - 用于表              │  - 用于索引            │
│  - rowid作为key        │  - 索引列作为key       │
└────────────────────────┴────────────────────────┘
```

### 核心文件

**源码位置**：
- `src/btree.c` (11568行) - B-tree公共接口
- `src/btreeInt.h` (667行) - 内部数据结构
- `src/btree.h` - 外部API

---

## 文件格式详解

### 数据库文件头

**源码**: `src/btreeInt.h:1-100`

```c
/*
** 数据库文件头（页面1的前100字节）
*/
struct DatabaseHeader {
  char magic[16];           // "SQLite format 3\000"
  u16 page_size;            // 页面大小（512-65536）
  u8 file_format_write;     // 写文件格式版本
  u8 file_format_read;      // 读文件格式版本
  u8 reserved_space;        // 每页保留字节数
  u8 max_embed_frac;        // 最大嵌入载荷比例(64)
  u8 min_embed_frac;        // 最小嵌入载荷比例(32)
  u8 min_leaf_frac;         // 最小叶子载荷比例(32)
  u32 file_change_counter;  // 文件变更计数
  u32 db_size_pages;        // 数据库大小（页数）
  u32 freelist_trunk_page;  // 空闲页链表头
  u32 freelist_page_count;  // 空闲页总数
  u32 schema_cookie;        // Schema cookie
  u32 schema_format;        // Schema格式版本(1-4)
  u32 page_cache_size;      // 默认页面缓存大小
  u32 autovacuum_top_root;  // 自动vacuum最大根页
  u32 text_encoding;        // 文本编码(1=UTF-8, 2=UTF-16le, 3=UTF-16be)
  u32 user_version;         // 用户版本
  u32 incremental_vacuum;   // 增量vacuum模式
  u32 application_id;       // 应用ID
  u8 reserved[20];          // 保留空间
  u32 version_valid_for;    // 版本有效性检查
  u32 sqlite_version;       // SQLite版本号
};
```

**读取文件头实现**：

**源码**: `src/btree.c:3500-3600`

```c
/*
** 读取并解析数据库文件头
*/
static int readDatabaseHeader(Btree *p){
  sqlite3_file *fd = p->pBt->pPager->fd;
  unsigned char header[100];

  // 读取前100字节
  int rc = sqlite3OsRead(fd, header, 100, 0);
  if( rc!=SQLITE_OK ) return rc;

  // 验证魔数
  if( memcmp(header, "SQLite format 3", 16)!=0 ){
    return SQLITE_NOTADB;
  }

  // 解析页面大小
  u32 pageSize = (header[16]<<8) | header[17];
  if( pageSize==1 ) pageSize = 65536;

  // 验证页面大小（必须是2的幂，且在512-65536范围内）
  if( (pageSize & (pageSize-1))!=0 ||
      pageSize<512 ||
      pageSize>SQLITE_MAX_PAGE_SIZE ){
    return SQLITE_CORRUPT;
  }

  p->pBt->pageSize = pageSize;
  p->pBt->usableSize = pageSize - header[20];

  // 解析其他字段
  p->pBt->maxEmbedFrac = header[21];
  p->pBt->minEmbedFrac = header[22];
  p->pBt->minLeafFrac = header[23];

  // 数据库大小
  p->pBt->nPage = get4byte(&header[28]);

  // 文本编码
  p->db->enc = get4byte(&header[56]);

  return SQLITE_OK;
}
```

### 页面通用结构

**所有页面的前8-12字节**：

```c
/*
** B-tree页面头（在页面开始处）
*/
struct BtreePageHeader {
  u8 page_type;             // 页面类型
  u16 freeblock_offset;     // 第一个空闲块偏移
  u16 cell_count;           // 单元格数量
  u16 cell_content_offset;  // 单元格内容区偏移
  u8 fragmented_bytes;      // 碎片字节数
  u32 right_child;          // 右孩子页号（仅内部页面）
};

/*
** 页面类型标志
*/
#define PTRMAP_PAGENO(pBt, pgno) ...
#define BTREE_INTKEY      0x01  // Table B-tree
#define BTREE_ZERODATA    0x02  // Index B-tree (no data)
#define BTREE_LEAFDATA    0x04  // Leaf has data

// 实际使用的类型值
#define PTRMAP_ROOTPAGE   1
#define PTRMAP_FREEPAGE   2
#define PTRMAP_OVERFLOW   3
#define PTRMAP_BTREE      4
#define PTRMAP_ENTRY      5

// 页面类型组合
#define PTF_INTKEY    0x01
#define PTF_ZERODATA  0x02
#define PTF_LEAF      0x08

/*
** 0x05 = 0000 0101 = INTKEY | LEAF     → Table叶子节点
** 0x02 = 0000 0010 = ZERODATA          → Index内部节点
** 0x0A = 0000 1010 = ZERODATA | LEAF   → Index叶子节点
** 0x0D = 0000 1101 = INTKEY | ZERODATA | LEAF → Table内部节点
*/
```

---

## 页面类型与结构

### Table B-tree 叶子节点 (0x0D)

**源码**: `src/btreeInt.h:400-450`

```
┌────────────────────────────────────────┐
│  Page Header (8字节)                   │
│  ├─ type: 0x0D                        │
│  ├─ freeblock: 0                      │
│  ├─ ncell: 3                          │
│  ├─ cell_offset: 3900                 │
│  └─ nfrag: 0                          │
├────────────────────────────────────────┤
│  Cell Pointer Array                   │
│  ├─ Cell 1 offset: 3900 (2字节)       │
│  ├─ Cell 2 offset: 3800 (2字节)       │
│  └─ Cell 3 offset: 3700 (2字节)       │
├────────────────────────────────────────┤
│  Unallocated Space                    │
│  ...                                  │
├────────────────────────────────────────┤
│  Cell Content Area                    │
│  ┌──────────────────────────────────┐ │
│  │ Cell 3:                          │ │
│  │ ├─ payload_size (varint)         │ │
│  │ ├─ rowid (varint)                │ │
│  │ └─ payload (数据)                │ │
│  ├──────────────────────────────────┤ │
│  │ Cell 2: ...                      │ │
│  ├──────────────────────────────────┤ │
│  │ Cell 1: ...                      │ │
│  └──────────────────────────────────┘ │
└────────────────────────────────────────┘
```

**单元格格式**：

```c
/*
** Table叶子节点单元格
*/
struct TableLeafCell {
  // Varint: 总载荷大小
  u64 payload_size;

  // Varint: rowid（主键）
  i64 rowid;

  // 载荷数据
  // 如果太大，后面跟着overflow page number
  u8 payload[...];

  // 可选：溢出页号（如果载荷超过阈值）
  u32 overflow_page;  // 仅当载荷过大时存在
};
```

**解析叶子单元格**：

**源码**: `src/btree.c:1500-1600`

```c
/*
** 解析Table B-tree叶子单元格
*/
static void parseCell(
  MemPage *pPage,           // 页面
  int iCell,                // 单元格索引
  CellInfo *pInfo           // [out]单元格信息
){
  u8 *pCell = findCell(pPage, iCell);
  u32 nPayload;
  u64 rowid;

  // 1. 读取载荷大小（varint）
  pCell += getVarint32(pCell, &nPayload);
  pInfo->nPayload = nPayload;

  // 2. 读取rowid（varint）
  pCell += getVarint(pCell, &rowid);
  pInfo->nKey = rowid;

  // 3. 计算本地载荷大小
  int maxLocal = pPage->maxLocal;
  int minLocal = pPage->minLocal;

  if( nPayload <= maxLocal ){
    // 载荷完全在本页
    pInfo->nLocal = nPayload;
    pInfo->nOverflow = 0;
  } else {
    // 需要溢出页
    int surplus = minLocal + (nPayload - minLocal) % (pPage->pBt->usableSize - 4);
    pInfo->nLocal = surplus <= maxLocal ? surplus : minLocal;
    pInfo->nOverflow = nPayload - pInfo->nLocal;
  }

  pInfo->pPayload = pCell;
  pInfo->nSize = (u16)(pCell - pInfo->pCell) + pInfo->nLocal;
}
```

### Table B-tree 内部节点 (0x05)

```
┌────────────────────────────────────────┐
│  Page Header (12字节)                  │
│  ├─ type: 0x05                        │
│  ├─ freeblock: 0                      │
│  ├─ ncell: 2                          │
│  ├─ cell_offset: 3950                 │
│  ├─ nfrag: 0                          │
│  └─ right_child: 5 (最右孩子页号)     │
├────────────────────────────────────────┤
│  Cell Pointer Array                   │
│  ├─ Cell 1 offset: 3950               │
│  └─ Cell 2 offset: 3920               │
├────────────────────────────────────────┤
│  Unallocated Space                    │
├────────────────────────────────────────┤
│  Cell Content Area                    │
│  ┌──────────────────────────────────┐ │
│  │ Cell 2:                          │ │
│  │ ├─ left_child: 4                 │ │
│  │ └─ rowid: 1000                   │ │
│  ├──────────────────────────────────┤ │
│  │ Cell 1:                          │ │
│  │ ├─ left_child: 3                 │ │
│  │ └─ rowid: 500                    │ │
│  └──────────────────────────────────┘ │
└────────────────────────────────────────┘

逻辑结构：
  rowid < 500  →  Page 3 (left_child of Cell 1)
  500 ≤ rowid < 1000  →  Page 4 (left_child of Cell 2)
  rowid ≥ 1000  →  Page 5 (right_child)
```

**内部节点单元格**：

```c
/*
** Table内部节点单元格
*/
struct TableInteriorCell {
  u32 left_child;           // 左孩子页号（4字节）
  i64 rowid;                // 分隔键（varint）
};

/*
** 解析内部节点单元格
*/
static void parseCellInterior(
  MemPage *pPage,
  int iCell,
  CellInfo *pInfo
){
  u8 *pCell = findCell(pPage, iCell);

  // 读取左孩子页号
  pInfo->leftChild = get4byte(pCell);
  pCell += 4;

  // 读取rowid
  pCell += getVarint(pCell, &pInfo->nKey);

  pInfo->nSize = (u16)(pCell - pInfo->pCell);
  pInfo->nPayload = 0;  // 内部节点无载荷
}
```

### Index B-tree 叶子节点 (0x0A)

```
┌────────────────────────────────────────┐
│  Page Header (8字节)                   │
│  ├─ type: 0x0A                        │
│  └─ ...                               │
├────────────────────────────────────────┤
│  Cell Pointer Array                   │
├────────────────────────────────────────┤
│  Cell Content Area                    │
│  ┌──────────────────────────────────┐ │
│  │ Cell:                            │ │
│  │ ├─ payload_size (varint)         │ │
│  │ └─ payload:                      │ │
│  │     ├─ 索引列1 (Record格式)      │ │
│  │     ├─ 索引列2                   │ │
│  │     └─ rowid (指向表)            │ │
│  └──────────────────────────────────┘ │
└────────────────────────────────────────┘
```

**Record格式**（索引键值编码）：

**源码**: `src/vdbeaux.c:4000-4200`

```c
/*
** Record格式（用于索引和临时表）
*/
struct RecordFormat {
  // Header
  varint header_size;       // 头部大小
  varint type1;             // 列1类型
  varint type2;             // 列2类型
  varint type3;             // 列3类型
  // ...

  // Data
  u8 data1[...];           // 列1数据
  u8 data2[...];           // 列2数据
  u8 data3[...];           // 列3数据
  // ...
};

/*
** 类型编码（Serial Type）
*/
#define SERIAL_TYPE_NULL      0
#define SERIAL_TYPE_INT8      1
#define SERIAL_TYPE_INT16     2
#define SERIAL_TYPE_INT24     3
#define SERIAL_TYPE_INT32     4
#define SERIAL_TYPE_INT48     6
#define SERIAL_TYPE_INT64     8
#define SERIAL_TYPE_FLOAT     7
#define SERIAL_TYPE_ZERO      8  // 整数0
#define SERIAL_TYPE_ONE       9  // 整数1
// N>=12且N为偶数: Blob，长度=(N-12)/2
// N>=13且N为奇数: Text，长度=(N-13)/2

/*
** 示例：索引 (name TEXT, age INTEGER, rowid)
**
** Record: "Alice", 25, rowid=1
**
** Hex格式：
** 05           → header_size = 5字节
** 19           → type1 = 25 (TEXT, len=(25-13)/2=6)
** 04           → type2 = 4 (INT32)
** 01           → type3 = 1 (INT8)
** 416c696365   → "Alice" (6字节)
** 00000019     → 25 (4字节)
** 01           → rowid=1 (1字节)
*/
```

---

## B-tree游标操作

### BtCursor 数据结构

**源码**: `src/btreeInt.h:550-650`

```c
struct BtCursor {
  Btree *pBtree;            // B-tree对象
  BtShared *pBt;            // 共享B-tree
  BtCursor *pNext;          // 同一B-tree的下一个游标

  Pgno *aOverflow;          // 溢出页缓存
  CellInfo info;            // 当前单元格信息

  i64 nKey;                 // 当前键（IntKey模式）
  Pgno pgnoRoot;            // 根页号

  u8 curIntKey;             // 是否IntKey B-tree
  u8 eState;                // 游标状态
  u8 curPagerFlags;         // Pager标志
  u8 hints;                 // 优化提示

  i16 iPage;                // 栈深度（当前层级）

  struct CursorPage {
    MemPage *pPage;         // 页面对象
    u16 idx;                // 单元格索引
  } apPage[BTCURSOR_MAX_DEPTH];  // 路径栈

  // ... 更多字段
};

/*
** 游标状态
*/
#define CURSOR_INVALID    0  // 无效
#define CURSOR_VALID      1  // 指向有效单元格
#define CURSOR_SKIPNEXT   2  // 下次需要跳过
#define CURSOR_REQUIRESEEK 3 // 需要重新seek
#define CURSOR_FAULT      4  // 错误状态
```

### 游标移动操作

**源码**: `src/btree.c:5000-5500`

```c
/*
** 移动游标到下一条记录
*/
int sqlite3BtreeNext(BtCursor *pCur, int flags){
  MemPage *pPage;
  int rc = SQLITE_OK;

  assert( cursorOwnsBtShared(pCur) );
  assert( pCur->eState==CURSOR_VALID );

  pPage = pCur->apPage[pCur->iPage].pPage;
  u16 idx = ++pCur->apPage[pCur->iPage].idx;

  // 1. 如果当前页还有下一个单元格
  if( idx < pPage->nCell ){
    pCur->info.nSize = 0;  // 强制重新解析
    return SQLITE_OK;
  }

  // 2. 如果是叶子节点且已到末尾
  if( pPage->leaf ){
    // 回溯到父节点
    while( pCur->iPage > 0 ){
      pCur->iPage--;
      pPage = pCur->apPage[pCur->iPage].pPage;
      idx = ++pCur->apPage[pCur->iPage].idx;

      if( idx < pPage->nCell ){
        // 找到父节点的下一个单元格
        pCur->info.nSize = 0;
        return SQLITE_OK;
      }
    }

    // 已到B-tree末尾
    pCur->eState = CURSOR_INVALID;
    return SQLITE_DONE;
  }

  // 3. 内部节点：移动到右孩子的最左叶子
  rc = moveToChild(pCur, get4byte(&pPage->aData[pPage->hdrOffset+8]));
  if( rc ) return rc;

  return moveToLeftmost(pCur);
}

/*
** 移动到最左叶子
*/
static int moveToLeftmost(BtCursor *pCur){
  MemPage *pPage;
  Pgno pgno;
  int rc = SQLITE_OK;

  while( 1 ){
    pPage = pCur->apPage[pCur->iPage].pPage;

    // 如果是叶子，完成
    if( pPage->leaf ){
      return SQLITE_OK;
    }

    // 否则，进入最左孩子
    pgno = get4byte(findCell(pPage, 0));
    rc = moveToChild(pCur, pgno);
    if( rc ) return rc;
  }
}

/*
** 移动游标到上一条记录
*/
int sqlite3BtreePrevious(BtCursor *pCur, int flags){
  MemPage *pPage;

  assert( cursorOwnsBtShared(pCur) );
  assert( pCur->eState==CURSOR_VALID );

  pPage = pCur->apPage[pCur->iPage].pPage;

  // 1. 如果不是第一个单元格
  if( pCur->apPage[pCur->iPage].idx > 0 ){
    pCur->apPage[pCur->iPage].idx--;

    // 如果是内部节点，进入左孩子的最右叶子
    if( !pPage->leaf ){
      int rc = moveToChild(pCur, get4byte(findCell(pPage, pCur->apPage[pCur->iPage].idx)));
      if( rc ) return rc;
      return moveToRightmost(pCur);
    }

    pCur->info.nSize = 0;
    return SQLITE_OK;
  }

  // 2. 是第一个单元格，回溯
  while( pCur->iPage > 0 ){
    pCur->iPage--;
    pPage = pCur->apPage[pCur->iPage].pPage;

    if( pCur->apPage[pCur->iPage].idx > 0 ){
      pCur->apPage[pCur->iPage].idx--;
      pCur->info.nSize = 0;
      return SQLITE_OK;
    }
  }

  // 已到B-tree开头
  pCur->eState = CURSOR_INVALID;
  return SQLITE_DONE;
}
```

### 二分查找定位

**源码**: `src/btree.c:6000-6300`

```c
/*
** 在B-tree中查找键
*/
int sqlite3BtreeSeek(
  BtCursor *pCur,           // 游标
  const UnpackedRecord *pIdxKey,  // 查找键
  i64 intKey,               // IntKey模式的键
  int bias                  // 偏向（-1=LE, 0=EQ, 1=GE）
){
  int rc;

  // 从根开始
  rc = moveToRoot(pCur);
  if( rc!=SQLITE_OK ) return rc;

  // 逐层查找
  while( 1 ){
    MemPage *pPage = pCur->apPage[pCur->iPage].pPage;
    u16 nCell = pPage->nCell;

    // 在当前页二分查找
    int lwr = 0;
    int upr = nCell - 1;
    int c = -1;

    while( lwr <= upr ){
      int mid = (lwr + upr) / 2;

      // 比较键
      if( pPage->intKey ){
        // IntKey模式
        i64 cellKey;
        getCellKey(pPage, mid, &cellKey);

        if( cellKey < intKey ){
          c = -1;
        } else if( cellKey > intKey ){
          c = +1;
        } else {
          c = 0;
        }
      } else {
        // 索引模式
        c = compareRecords(pPage, mid, pIdxKey);
      }

      if( c==0 ){
        // 找到精确匹配
        pCur->apPage[pCur->iPage].idx = mid;
        pCur->info.nSize = 0;
        pCur->eState = CURSOR_VALID;
        return SQLITE_OK;
      }

      if( c<0 ){
        lwr = mid + 1;
      } else {
        upr = mid - 1;
      }
    }

    // 未找到精确匹配
    // lwr现在是第一个>=目标的位置

    if( pPage->leaf ){
      // 叶子节点：根据bias决定位置
      if( bias<0 && lwr>0 ){
        lwr--;
      }

      pCur->apPage[pCur->iPage].idx = lwr;

      if( lwr>=nCell ){
        pCur->eState = CURSOR_INVALID;
        return SQLITE_NOTFOUND;
      }

      pCur->info.nSize = 0;
      pCur->eState = CURSOR_VALID;
      return SQLITE_NOTFOUND;  // 未找到精确匹配
    }

    // 内部节点：进入合适的孩子
    Pgno childPgno;
    if( lwr >= nCell ){
      // 右孩子
      childPgno = get4byte(&pPage->aData[pPage->hdrOffset+8]);
    } else {
      // 左孩子
      childPgno = get4byte(findCell(pPage, lwr));
    }

    pCur->apPage[pCur->iPage].idx = lwr;
    rc = moveToChild(pCur, childPgno);
    if( rc!=SQLITE_OK ) return rc;
  }
}
```

---

## 插入与删除算法

### 插入流程

**源码**: `src/btree.c:7000-7500`

```c
/*
** 插入新记录
*/
int sqlite3BtreeInsert(
  BtCursor *pCur,           // 游标
  const BtreePayload *pX,   // 载荷
  int flags                 // 标志
){
  int rc;
  MemPage *pPage;
  Pgno pgnoRoot = pCur->pgnoRoot;

  assert( cursorOwnsBtShared(pCur) );
  assert( (flags & BTREE_PREFORMAT)==0 || pCur->eState==CURSOR_VALID );

  // 1. 定位插入位置
  rc = saveAllCursors(pCur->pBt, pCur->pgnoRoot, pCur);
  if( rc ) return rc;

  // 2. 检查是否需要分裂
  pPage = pCur->apPage[pCur->iPage].pPage;

  // 计算需要的空间
  int szNew = pX->nKey + pX->nData;
  szNew = cellSizePtr(pPage, szNew);

  // 可用空间
  int available = pPage->nFree;

  if( available < szNew ){
    // 需要分裂页面
    rc = balance(pCur);
    if( rc ) return rc;

    // 重新定位
    rc = moveToRoot(pCur);
    if( rc ) return rc;

    rc = sqlite3BtreeSeek(pCur, 0, pX->nKey, 0);
    if( rc ) return rc;

    pPage = pCur->apPage[pCur->iPage].pPage;
  }

  // 3. 插入单元格
  u16 idx = pCur->apPage[pCur->iPage].idx;

  rc = insertCell(pPage, idx, pX->pKey, pX->nKey, pX->pData, pX->nData,
                  pX->nZero, flags & BTREE_APPEND);

  if( rc!=SQLITE_OK ) return rc;

  // 4. 更新游标
  pCur->info.nSize = 0;
  pCur->eState = CURSOR_VALID;

  return SQLITE_OK;
}

/*
** 在页面中插入单元格
*/
static int insertCell(
  MemPage *pPage,           // 页面
  int idx,                  // 插入位置
  u8 *pKey,                 // 键
  i64 nKey,                 // 键大小
  u8 *pData,                // 数据
  int nData,                // 数据大小
  int nZero,                // 填充零的字节数
  int appendBias            // 是否追加
){
  int rc;
  u8 *pCell;
  int sz;

  // 1. 分配单元格空间
  rc = allocateSpace(pPage, nKey + nData + nZero, &pCell);
  if( rc ) return rc;

  // 2. 写入单元格内容
  u8 *pOut = pCell;

  if( pPage->intKey ){
    // Table B-tree
    // 写入载荷大小
    pOut += putVarint32(pOut, nKey + nData);
    // 写入rowid
    pOut += putVarint(pOut, nKey);
  } else {
    // Index B-tree
    // 写入载荷大小
    pOut += putVarint32(pOut, nKey + nData);
  }

  // 复制数据
  memcpy(pOut, pData, nData);
  pOut += nData;

  // 填充零
  if( nZero > 0 ){
    memset(pOut, 0, nZero);
  }

  sz = (int)(pOut - pCell) + nZero;

  // 3. 插入指针到指针数组
  u8 *pIns = &pPage->aCellIdx[idx * 2];
  memmove(pIns + 2, pIns, (pPage->nCell - idx) * 2);
  put2byte(pIns, pCell - pPage->aData);

  pPage->nCell++;
  pPage->nFree -= sz + 2;

  return SQLITE_OK;
}
```

### 删除流程

**源码**: `src/btree.c:8000-8300`

```c
/*
** 删除当前记录
*/
int sqlite3BtreeDelete(BtCursor *pCur, u8 flags){
  Btree *p = pCur->pBtree;
  BtShared *pBt = p->pBt;
  int rc;
  MemPage *pPage;

  assert( cursorOwnsBtShared(pCur) );
  assert( pCur->eState==CURSOR_VALID );

  pPage = pCur->apPage[pCur->iPage].pPage;

  // 1. 如果不是叶子节点
  if( !pPage->leaf ){
    // 找到后继（右子树的最左节点）
    rc = sqlite3BtreeNext(pCur, 0);
    if( rc!=SQLITE_OK ) return rc;

    // 用后继替换当前节点
    // 然后删除后继
  }

  // 2. 删除叶子节点的单元格
  u16 idx = pCur->apPage[pCur->iPage].idx;

  rc = dropCell(pPage, idx, cellSizePtr(pPage, idx));
  if( rc ) return rc;

  // 3. 检查是否需要合并
  if( pPage->nFree > pPage->pBt->usableSize * 2 / 3 ){
    // 页面太空，尝试合并
    rc = balance(pCur);
    if( rc ) return rc;
  }

  // 4. 移动游标到下一个有效位置
  if( idx >= pPage->nCell ){
    rc = sqlite3BtreeNext(pCur, 0);
  } else {
    pCur->info.nSize = 0;
  }

  return rc;
}

/*
** 删除单元格
*/
static int dropCell(MemPage *pPage, u16 idx, int sz){
  u8 *pCell = findCell(pPage, idx);

  // 1. 将单元格空间加入空闲链表
  freeSpace(pPage, pCell - pPage->aData, sz);

  // 2. 从指针数组删除
  u8 *pIns = &pPage->aCellIdx[idx * 2];
  memmove(pIns, pIns + 2, (pPage->nCell - idx - 1) * 2);

  pPage->nCell--;
  pPage->nFree += sz + 2;

  return SQLITE_OK;
}
```

---

## 平衡与分裂

### 页面分裂

**源码**: `src/btree.c:9000-10000`

```c
/*
** 平衡B-tree
*/
static int balance(BtCursor *pCur){
  int rc = SQLITE_OK;
  int iPage = pCur->iPage;
  MemPage *pPage = pCur->apPage[iPage].pPage;

  // 如果是根页且需要分裂
  if( iPage==0 && pPage->nOverflow>0 ){
    // 创建新根
    rc = balance_deeper(pPage);
    if( rc==SQLITE_OK ){
      pCur->iPage = 1;
      pCur->apPage[1].idx = 0;
    }
  } else {
    // 非根页
    while( iPage>0 && rc==SQLITE_OK ){
      MemPage *pParent = pCur->apPage[iPage-1].pPage;
      u16 idx = pCur->apPage[iPage-1].idx;

      rc = balance_nonroot(pParent, idx);

      if( pPage->nOverflow==0 && pPage->nFree<=pPage->minLocal ){
        break;
      }

      iPage--;
      pPage = pCur->apPage[iPage].pPage;
    }
  }

  return rc;
}

/*
** 根页分裂（增加树高）
*/
static int balance_deeper(MemPage *pRoot){
  int rc;
  Pgno pgnoChild;
  MemPage *pChild;
  BtShared *pBt = pRoot->pBt;

  // 1. 分配新页
  rc = allocateBtreePage(pBt, &pChild, &pgnoChild, 0, 0);
  if( rc ) return rc;

  // 2. 复制根页内容到新页
  memcpy(pChild->aData, pRoot->aData, pBt->usableSize);
  pChild->isInit = 1;
  pChild->nOverflow = pRoot->nOverflow;

  // 3. 清空根页，改为内部节点
  zeroPage(pRoot, pChild->aData[0] & ~PTF_LEAF);

  // 4. 在根页插入指向新页的指针
  put4byte(&pRoot->aData[pRoot->hdrOffset+8], pgnoChild);

  // 5. 插入一个单元格（最小键）
  u8 data[8];
  putVarint(data, 0);  // 最小键
  insertCell(pRoot, 0, data, 0, 0, 0, 0, 0);

  return SQLITE_OK;
}

/*
** 非根页平衡（可能分裂或合并）
*/
static int balance_nonroot(MemPage *pParent, int iParent){
  BtShared *pBt = pParent->pBt;
  int nCell = pParent->nCell;
  int nOld;
  MemPage *apOld[NB];
  int i, j, k;
  int nNew;
  MemPage *apNew[NB+2];

  // 1. 确定涉及的页面（当前页+可能的兄弟页）
  nOld = 1;
  apOld[0] = pCur->apPage[pCur->iPage].pPage;

  // 尝试获取左右兄弟
  if( iParent>0 ){
    // 左兄弟
    rc = getPage(pBt, get4byte(findCell(pParent, iParent-1)), &apOld[nOld]);
    if( rc==SQLITE_OK ) nOld++;
  }

  if( iParent<nCell-1 ){
    // 右兄弟
    rc = getPage(pBt, get4byte(findCell(pParent, iParent+1)), &apOld[nOld]);
    if( rc==SQLITE_OK ) nOld++;
  }

  // 2. 计算总单元格数
  int nTotalCell = 0;
  for(i=0; i<nOld; i++){
    nTotalCell += apOld[i]->nCell + apOld[i]->nOverflow;
  }

  // 3. 决定需要多少新页
  int usableSpace = pBt->usableSize;
  nNew = 1;

  int szAccum = 0;
  for(i=0; i<nTotalCell; i++){
    int sz = cellSize(i);  // 简化

    if( szAccum + sz > usableSpace ){
      nNew++;
      szAccum = sz;
    } else {
      szAccum += sz;
    }
  }

  // 4. 分配新页
  for(i=0; i<nNew; i++){
    if( i<nOld ){
      apNew[i] = apOld[i];
    } else {
      rc = allocateBtreePage(pBt, &apNew[i], &pgnoNew[i], 0, 0);
      if( rc ) goto balance_cleanup;
    }
  }

  // 5. 重新分配单元格到新页
  int iCell = 0;
  for(i=0; i<nNew; i++){
    MemPage *pNew = apNew[i];
    zeroPage(pNew, apOld[0]->aData[0]);

    // 填充单元格直到页满
    while( pNew->nFree > usableSpace/2 && iCell<nTotalCell ){
      // 插入单元格
      insertCell(pNew, pNew->nCell, ...);
      iCell++;
    }
  }

  // 6. 更新父节点指针
  // 7. 释放多余页面

balance_cleanup:
  // 清理
  return rc;
}
```

### 页面合并

```c
/*
** 合并过小的页面
*/
static int balance_merge(MemPage *pPage, MemPage *pSibling){
  // 1. 检查是否可以合并
  if( pPage->nFree + pSibling->nFree < pPage->pBt->usableSize ){
    // 可以合并

    // 2. 将所有单元格移到一个页面
    for(int i=0; i<pSibling->nCell; i++){
      insertCell(pPage, pPage->nCell, ...);
    }

    // 3. 释放另一个页面
    freePage(pSibling);

    // 4. 从父节点删除对应项
    // ...
  }

  return SQLITE_OK;
}
```

---

## 实战案例分析

### 案例1：分析数据库文件结构

**手动解析.db文件**：

```bash
# 创建测试数据库
sqlite3 test.db <<EOF
CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT, age INTEGER);
INSERT INTO users VALUES(1, 'Alice', 25);
INSERT INTO users VALUES(2, 'Bob', 30);
INSERT INTO users VALUES(100, 'Charlie', 35);
.quit
EOF

# 用hexdump查看
hexdump -C test.db | head -100
```

**解析输出**：

```python
# parse_db.py - 解析SQLite文件头
import struct

def parse_header(filename):
    with open(filename, 'rb') as f:
        header = f.read(100)

    # 验证魔数
    magic = header[0:16]
    print(f"Magic: {magic}")
    assert magic == b'SQLite format 3\x00'

    # 页面大小
    page_size = struct.unpack('>H', header[16:18])[0]
    if page_size == 1:
        page_size = 65536
    print(f"Page size: {page_size}")

    # 数据库大小
    db_size = struct.unpack('>I', header[28:32])[0]
    print(f"Database size: {db_size} pages ({db_size * page_size} bytes)")

    # 文本编码
    encoding = struct.unpack('>I', header[56:60])[0]
    enc_name = {1: 'UTF-8', 2: 'UTF-16le', 3: 'UTF-16be'}.get(encoding, 'Unknown')
    print(f"Text encoding: {enc_name}")

    # SQLite版本
    version = struct.unpack('>I', header[96:100])[0]
    print(f"SQLite version: {version}")

parse_header('test.db')
```

### 案例2：优化B-tree性能

**问题**：大量随机插入导致页面碎片化

```sql
-- 创建测试表
CREATE TABLE test(id INTEGER PRIMARY KEY, data TEXT);

-- 随机插入（模拟）
INSERT INTO test(id, data) VALUES(1000, 'data');
INSERT INTO test(id, data) VALUES(500, 'data');
INSERT INTO test(id, data) VALUES(1500, 'data');
-- ... 随机顺序插入10000条

-- 查看碎片
PRAGMA freelist_count;  -- 空闲页数
PRAGMA page_count;      -- 总页数
```

**解决方案**：

```sql
-- 1. 使用VACUUM重建数据库
VACUUM;

-- 2. 或者使用AUTOINCREMENT保证递增插入
CREATE TABLE test_new(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  data TEXT
);

-- 3. 批量插入时使用事务
BEGIN;
-- 插入10000条
COMMIT;
```

### 案例3：理解覆盖索引

**创建测试**：

```sql
CREATE TABLE posts(
  id INTEGER PRIMARY KEY,
  user_id INTEGER,
  title TEXT,
  content TEXT,
  created_at TIMESTAMP
);

CREATE INDEX idx_user_created ON posts(user_id, created_at);

-- 插入测试数据
-- ...

-- 查询1：需要回表
EXPLAIN QUERY PLAN
SELECT id, title FROM posts WHERE user_id = 100;

-- 输出：
-- SEARCH TABLE posts USING INDEX idx_user_created (user_id=?)

-- 查询2：覆盖索引
EXPLAIN QUERY PLAN
SELECT user_id, created_at FROM posts WHERE user_id = 100;

-- 输出：
-- SEARCH TABLE posts USING COVERING INDEX idx_user_created (user_id=?)
```

**创建覆盖索引**：

```sql
-- 如果经常查询user_id + title
CREATE INDEX idx_user_title ON posts(user_id, title);

-- 现在这个查询使用覆盖索引
EXPLAIN QUERY PLAN
SELECT title FROM posts WHERE user_id = 100;
-- SEARCH TABLE posts USING COVERING INDEX idx_user_title (user_id=?)
```

---

## 练习题

### 练习1：手动解析B-tree页面

```
给定hexdump输出：
00000000: 0d 00 00 00 03 0f b8 00  0f f6 0f d4 0f b8 00 00
00000010: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
...

任务：
1. 识别页面类型
2. 解析单元格数量
3. 找到单元格指针数组
4. 计算空闲空间
```

<details>
<summary>答案</summary>

```python
# 解析页面头
page_type = 0x0d  # Table B-tree 叶子节点
freeblock_offset = 0x0000
cell_count = 0x0003  # 3个单元格
cell_content_offset = 0x0fb8  # 4024

# 单元格指针数组（从offset 8开始）
# 0x0ff6 = 4086
# 0x0fd4 = 4052
# 0x0fb8 = 4024

# 空闲空间 = cell_content_offset - header_size - (cell_count * 2)
free_space = 4024 - 8 - (3 * 2) = 4010 bytes
```
</details>

### 练习2：实现miniB-tree

```c
// 实现一个简化的B-tree
typedef struct BTreeNode {
  int isLeaf;
  int numKeys;
  int keys[MAX_KEYS];
  void *children[MAX_KEYS+1];
} BTreeNode;

// TODO: 实现以下函数
BTreeNode* btree_search(BTreeNode *root, int key);
void btree_insert(BTreeNode **root, int key);
void btree_delete(BTreeNode **root, int key);
```

---

**下一章**: [事务与并发控制深度解析](./事务与并发控制深度解析.md)

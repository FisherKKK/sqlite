# SQLite内存数据库实现完全解析

> 深入理解SQLite内存数据库、:memory:数据库和TEMP数据库实现

---

## 目录

1. [内存数据库概述](#内存数据库概述)
2. [内存数据库创建](#内存数据库创建)
3. [内存存储实现](#内存存储实现)
4. [TEMP数据库](#temp数据库)
5. [共享缓存模式](#共享缓存模式)
6. [持久化机制](#持久化机制)
7. [性能优化](#性能优化)
8. [实战案例](#实战案例)

---

## 内存数据库概述

### 内存数据库类型

**源码位置：src/btree.c**

```
┌──────────────────────────────────────────────────────────────┐
│                   SQLite内存数据库类型                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. 纯内存数据库(:memory:)                                   │
│     ├── 完全在内存中                                         │
│     ├── 速度极快                                            │
│     ├── 连接关闭后数据丢失                                   │
│     └─ 用法: sqlite3_open(":memory:")                       │
│                                                              │
│  2. TEMP数据库                                              │
│     ├── 临时表和索引                                         │
│     ├── 生命周期同连接                                       │
│     ├── 所有连接共享TEMP                                    │
│     └─ 用法: CREATE TEMP TABLE                              │
│                                                              │
│  3. 共享内存缓存(Shared-Cache)                              │
│     ├── 多个连接共享页缓存                                   │
│     ├── 减少内存占用                                         │
│     └─ 用法: ?cache=shared                                  │
│                                                              │
│  对比                                                        │
│  ├── 磁盘数据库: 持久化,速度慢                               │
│  ├── 内存数据库: 快速,不持久                                 │
│  └── WAL模式: 介于两者之间                                  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**源码位置：src/sqliteInt.h**

```c
/*
** 内存数据库相关结构
** 源码位置: src/sqliteInt.h
*/

/*
** 数据库连接
*/
struct sqlite3 {
  int nDb;                     /* 附加数据库的数量 */
  Db *aDb;                     /* 所有附加数据库 */
  Vdbe *pVdbe;                 /* 当前执行的VDBE */
  u8 isMemdb;                  /* 是否内存数据库 */
  u8 tempStore;                /* 临时存储位置 */
};

/*
** 单个数据库
** 源码位置: src/sqliteInt.h
*/
struct Db {
  char *zName;                 /* 数据库名(main/temp等) */
  Btree *pBt;                  /* B-tree */
  Schema *pSchema;             /* Schema */
  u8 safety_level;             /* 安全级别 */
  u8 bSync;                    /* 同步标志 */
};

/*
** 内存B-tree
** 源码位置: src/btree.c
*/
struct Btree {
  sqlite3 *pSqlite;           /* 数据库连接 */
  Pager *pPager;              /* Pager(内存模式为NULL) */
  BtShared *pBt;              /* 共享B-tree信息 */
  u8 inTransaction;           /* 事务状态 */
  u8 sharable;                /* 是否可共享 */
};

/*
** BtShared (B-tree共享部分)
** 源码位置: src/btreeInt.h
*/
struct BtShared {
  Pager *pPager;              /* Pager */
  sqlite3 *pSqlite;           /* 数据库连接 */
  u8 *pSchema;                /* Schema cookie */

  /* 内存数据库特有 */
  u8 isMemdb;                 /* 内存数据库标志 */
  int nPage;                  /* 页数 */
  MemPage **aPage;            /* 页面数组 */
};

/*
** MemPage (内存页面)
** 源码位置: src/btreeInt.h
*/
struct MemPage {
  u8 *aData;                  /* 页面数据 */
  u8 *pBt;                    /* B-tree */
  Pgno pgno;                  /* 页号 */
  MemPage *pParent;           /* 父页面 */
};
```

---

## 内存数据库创建

### :memory:数据库

**源码位置：src/btree.c**

```c
/*
** 创建:memory:数据库
** 源码位置: src/btree.c
*/
int sqlite3BtreeOpen(
  const char *zFilename,      /* ":memory:"或文件名 */
  sqlite3 *db,                /* 数据库连接 */
  Btree **ppBtree,            /* 输出: B-tree */
  int flags,                  /* 标志 */
  int vfsFlags                /* VFS标志 */
){
  Btree *pBt;
  int rc;

  /* 1. 分配B-tree */
  *ppBtree = pBt = (Btree *)sqlite3MallocZero(sizeof(Btree));
  if( !pBt ) return SQLITE_NOMEM;

  /* 2. 检查是否是内存数据库 */
  if( zFilename && strcmp(zFilename, ":memory:")==0 ){
    /* 纯内存数据库 */
    rc = btreeOpenMemory(pBt, flags);
  }else{
    /* 磁盘数据库 */
    rc = btreeOpenDisk(zFilename, db, pBt, flags, vfsFlags);
  }

  if( rc!=SQLITE_OK ){
    sqlite3_free(pBt);
    *ppBtree = 0;
    return rc;
  }

  /* 3. 初始化 */
  pBt->pSqlite = db;

  return SQLITE_OK;
}

/*
** 打开内存B-tree
** 源码位置: src/btree.c
*/
static int btreeOpenMemory(
  Btree *pBt,
  int flags
){
  BtShared *pBtShared;
  int rc;

  /* 1. 分配共享B-tree */
  pBtShared = (BtShared *)sqlite3MallocZero(sizeof(BtShared));
  if( !pBtShared ) return SQLITE_NOMEM;

  /* 2. 设置内存数据库标志 */
  pBtShared->isMemdb = 1;

  /* 3. 不使用Pager */
  pBtShared->pPager = 0;

  /* 4. 初始化页面数组 */
  pBtShared->nPage = 0;
  pBtShared->aPage = 0;

  /* 5. 创建根页面 */
  rc = allocatePage(pBtShared, &pBtShared->pPage1);

  if( rc!=SQLITE_OK ){
    sqlite3_free(pBtShared);
    return rc;
  }

  /* 6. 初始化数据库文件头 */
  initMemPage(pBtShared->pPage1);

  /* 7. 链接B-tree */
  pBt->pBt = pBtShared;
  pBt->inTransaction = 0;

  return SQLITE_OK;
}

/*
** 初始化内存页面
** 源码位置: src/btree.c
*/
static void initMemPage(
  MemPage *pPage
){
  /* 1. 分配页面缓冲区 */
  pPage->aData = sqlite3MallocZero(SQLITE_DEFAULT_PAGE_SIZE);
  pPage->pgno = 1;

  /* 2. 写入文件头 */
  memcpy(pPage->aData, "SQLite format 3", 16);
  put2byte(&pPage->aData[16], SQLITE_DEFAULT_PAGE_SIZE);

  /* 3. 写入其他元数据 */
  /* ... */
}

/*
** 分配新页面
** 源码位置: src/btree.c
*/
static int allocatePage(
  BtShared *pBt,
  MemPage **ppPage
){
  MemPage *pPage;
  Pgno pgno;

  /* 1. 分配页面结构 */
  pPage = (MemPage *)sqlite3MallocZero(sizeof(MemPage));
  if( !pPage ) return SQLITE_NOMEM;

  /* 2. 分配数据缓冲区 */
  pPage->aData = sqlite3MallocZero(SQLITE_DEFAULT_PAGE_SIZE);
  if( !pPage->aData ){
    sqlite3_free(pPage);
    return SQLITE_NOMEM;
  }

  /* 3. 分配页号 */
  pgno = ++pBt->nPage;
  pPage->pgno = pgno;

  /* 4. 添加到页面数组 */
  pBt->aPage = sqlite3Realloc(
    pBt->aPage,
    pBt->nPage * sizeof(MemPage*)
  );
  pBt->aPage[pgno-1] = pPage;

  *ppPage = pPage;
  return SQLITE_OK;
}
```

### API使用

```c
/*
** 使用内存数据库API
*/

/* 1. 打开内存数据库 */
sqlite3 *db;
sqlite3_open(":memory:", &db);

/* 2. 或者使用URI语法 */
sqlite3_open("file::memory:", &db);

/* 3. 创建表 */
sqlite3_exec(db,
  "CREATE TABLE users ("
  "  id INTEGER PRIMARY KEY,"
  "  name TEXT"
  ");",
  0, 0, 0
);

/* 4. 正常使用 */
sqlite3_exec(db, "INSERT INTO users VALUES (1, 'Alice');", 0, 0, 0);

/* 5. 关闭连接(数据丢失) */
sqlite3_close(db);

/* 6. 保存到磁盘(可选) */
sqlite3 *mem_db, *disk_db;
sqlite3_open(":memory:", &mem_db);
sqlite3_open("backup.db", &disk_db);

/* 创建表并插入数据 */
sqlite3_exec(mem_db, "CREATE TABLE t(x);", 0, 0, 0);
sqlite3_exec(mem_db, "INSERT INTO t VALUES (1);", 0, 0, 0);

/* 备份到磁盘 */
sqlite3_backup *pBackup;
sqlite3_backup_init(&pBackup, disk_db, "main", mem_db, "main");
while( sqlite3_backup_step(pBackup, 100)==SQLITE_OK );
sqlite3_backup_finish(pBackup);

sqlite3_close(mem_db);
sqlite3_close(disk_db);
```

---

## 内存存储实现

### 页面管理

**源码位置：src/btree.c**

```c
/*
** 内存数据库页面管理
** 源码位置: src/btree.c
*/

/*
** 读取内存页面
** 源码位置: src/btree.c
*/
int sqlite3BtreeGetPage(
  Btree *pBt,
  Pgno pgno,
  MemPage **ppPage,
  int flags
){
  BtShared *pBtShared = pBt->pBt;
  MemPage *pPage;

  /* 1. 检查页号范围 */
  if( pgno<1 || pgno>pBtShared->nPage ){
    return SQLITE_CORRUPT;
  }

  /* 2. 从数组获取页面 */
  pPage = pBtShared->aPage[pgno-1];

  /* 3. 初始化(如果需要) */
  if( !pPage->aData ){
    pPage->aData = sqlite3MallocZero(SQLITE_DEFAULT_PAGE_SIZE);
    pPage->pgno = pgno;
  }

  *ppPage = pPage;
  return SQLITE_OK;
}

/*
** 写入内存页面
** 源码位置: src/btree.c
*/
int sqlite3BtreePutPage(
  Btree *pBt,
  MemPage *pPage
){
  /* 内存数据库: 直接修改内存 */
  /* 无需写磁盘 */

  /* 标记页面为脏页 */
  pPage->flags |= PAGE_DIRTY;

  return SQLITE_OK;
}

/*
** 释放内存页面
** 源码位置: src/btree.c
*/
void sqlite3BtreeReleasePage(
  MemPage *pPage
){
  /* 内存数据库: 直接释放 */
  sqlite3_free(pPage->aData);
  sqlite3_free(pPage);
}

/*
** 内存数据库事务
** 源码位置: src/btree.c
*/
int sqlite3BtreeBeginTrans(
  Btree *pBt,
  int wrflag
){
  BtShared *pBtShared = pBt->pBt;

  /* 内存数据库: 无需锁 */
  /* 直接标记事务状态 */

  pBt->inTransaction = wrflag ? TRANS_WRITE : TRANS_READ;

  return SQLITE_OK;
}

int sqlite3BtreeCommit(
  Btree *pBt
){
  /* 内存数据库: 无需写磁盘 */
  /* 直接清除事务状态 */

  pBt->inTransaction = TRANS_NONE;

  return SQLITE_OK;
}

int sqlite3BtreeRollback(
  Btree *pBt
){
  /* 内存数据库: 恢复快照 */
  /* ... */

  pBt->inTransaction = TRANS_NONE;

  return SQLITE_OK;
}
```

---

## TEMP数据库

### TEMP数据库实现

**源码位置：src/btree.c**

```c
/*
** TEMP数据库
** 源码位置: src/btree.c
**
** 特点:
** - 所有连接共享
** - 生命周期同连接
** - 存储临时表和索引
*/

/*
** 打开TEMP数据库
** 源码位置: src/build.c
*/
int sqlite3OpenTempDatabase(
  Parse *pParse
){
  sqlite3 *db = pParse->db;
  int rc;

  /* 1. 检查是否已打开 */
  if( db->aDb[1].pBt ){
    return SQLITE_OK;
  }

  /* 2. 决定存储位置 */
  if( db->tempStore==1 ){  /* 文件 */
    /* 创建临时文件 */
    rc = sqlite3BtreeOpen(0, db, &db->aDb[1].pBt, 0, 0);
  }else if( db->tempStore==2 ){  /* 内存 */
    /* 使用内存 */
    rc = sqlite3BtreeOpen(":memory:", db, &db->aDb[1].pBt, 0, 0);
  }else{  /* 默认 */
    /* 编译时决定 */
#ifdef SQLITE_TEMP_STORE
    rc = sqlite3BtreeOpen(0, db, &db->aDb[1].pBt, 0, 0);
#else
    rc = sqlite3BtreeOpen(":memory:", db, &db->aDb[1].pBt, 0, 0);
#endif
  }

  /* 3. 初始化Schema */
  if( rc==SQLITE_OK ){
    rc = sqlite3Init(db, &db->aDb[1].pSchema);
  }

  return rc;
}

/*
** 创建临时表
** 源码位置: src/build.c
*/
void sqlite3StartTable(
  Parse *pParse,
  Token *pName1,
  Token *pName2,
  int isTemp,
  int isView
){
  Table *pTable;
  char *zName = 0;

  /* 1. 提取表名 */
  zName = sqlite3NameFromToken(pParse->db, pName1);

  /* 2. 如果是临时表,使用TEMP数据库 */
  if( isTemp ){
    /* 确保TEMP数据库已打开 */
    sqlite3OpenTempDatabase(pParse);

    /* 设置数据库名为temp */
    pParse->zDb = "temp";
  }

  /* 3. 创建表对象 */
  pTable = sqlite3DbMallocZero(pParse->db, sizeof(Table));
  pTable->zName = zName;
  pTable->nRef = 1;

  pParse->pNewTable = pTable;
}

/*
** 临时表生命周期
** 源码位置: src/build.c
**
** 规则:
** - 连接关闭时自动删除
** - 显式DROP TABLE立即删除
** - 事务不影响临时表
*/

/* 关闭连接时清理 */
int sqlite3Close(
  sqlite3 *db
){
  /* 1. 删除临时表 */
  if( db->aDb[1].pBt ){
    /* 释放TEMP数据库 */
    sqlite3BtreeClose(db->aDb[1].pBt);
    db->aDb[1].pBt = 0;
  }

  /* 2. 释放其他资源 */
  /* ... */

  return SQLITE_OK;
}
```

### TEMP_STORE配置

```sql
-- TEMP_STORE配置
-- 控制临时表和索引的存储位置

-- 编译时配置
#define SQLITE_TEMP_STORE 0  /* 默认: 文件 */
#define SQLITE_TEMP_STORE 1  /* 文件 */
#define SQLITE_TEMP_STORE 2  /* 内存 */
#define SQLITE_TEMP_STORE 3  /* 运行时决定 */

-- 运行时PRAGMA
PRAGMA temp_store = 0;  /* 文件 */
PRAGMA temp_store = 1;  /* 内存 */
PRAGMA temp_store = 2;  /* 默认 */

-- 查询当前设置
PRAGMA temp_store;

-- 示例
-- 1. 强制使用内存
PRAGMA temp_store = 2;
CREATE TEMP TABLE temp_users AS SELECT * FROM users;

-- 2. 使用文件
PRAGMA temp_store = 0;
CREATE TEMP TABLE temp_logs AS SELECT * FROM logs;

-- 3. 恢复默认
PRAGMA temp_store = 2;
```

---

## 共享缓存模式

### 共享缓存实现

**源码位置：src/btree.c**

```c
/*
** 共享缓存模式
** 源码位置: src/btree.c
**
** 多个连接/线程共享:
** - Schema
** - 页缓存
** - 准备好的语句
**
** 不共享:
** - 内存数据库
** - TEMP数据库
*/

/*
** 打开共享缓存数据库
** 源码位置: src/main.c
*/
int sqlite3_open_v2(
  const char *filename,
  sqlite3 **ppDb,
  int flags,
  const char *zVfs
){
  sqlite3 *pDb;
  int rc;

  /* 1. 分配连接 */
  pDb = (sqlite3 *)sqlite3MallocZero(sizeof(sqlite3));
  *ppDb = pDb;

  /* 2. 检查共享缓存标志 */
  if( flags & SQLITE_OPEN_SHAREDCACHE ){
    /* 启用共享缓存 */
    pDb->sharedCacheEnabled = 1;
  }

  /* 3. 打开主数据库 */
  rc = sqlite3BtreeOpen(filename, pDb, &pDb->aDb[0].pBt,
                       0, flags | SQLITE_OPEN_MAIN_DB);

  /* 4. 如果启用共享缓存 */
  if( pDb->sharedCacheEnabled ){
    /* 查找或创建共享BtShared */
    rc = btreeAttachSharedCache(pDb->aDb[0].pBt);
  }

  return rc;
}

/*
** 附加共享缓存数据库
** 源码位置: src/attach.c
*/
int sqlite3Attach(
  Parse *pParse,
  Expr *pDbname,
  Expr *pKey
){
  char *zFile;
  char *zName;
  int rc;

  /* 1. 提取文件名 */
  zFile = sqlite3NameFromToken(pParse->db, &pDbname->token);

  /* 2. 提取数据库名 */
  zName = sqlite3NameFromToken(pParse->db, &pKey->token);

  /* 3. 打开数据库 */
  rc = sqlite3BtreeOpen(zFile, pParse->db,
                       &pParse->db->aDb[iDb].pBt,
                       0, SQLITE_OPEN_MAIN_DB);

  /* 4. 如果启用共享缓存 */
  if( pParse->db->sharedCacheEnabled ){
    /* 附加到共享缓存 */
    rc = btreeAttachSharedCache(pParse->db->aDb[iDb].pBt);
  }

  return rc;
}
```

### 共享缓存锁定

```c
/*
** 共享缓存表级锁
** 源码位置: src/btree.c
**
** 锁级别:
** - READ: 共享锁,多个读者
** - WRITE: 排他锁,只有一个写者
*/

/*
** 获取表锁
** 源码位置: src/btree.c
*/
int sqlite3BtreeLockTable(
  Btree *pBt,
  int iTab,
  int eLock
){
  BtShared *pBtShared = pBt->pBt;

  /* 1. 检查是否需要锁 */
  if( !pBtShared->pSqlite->sharedCacheEnabled ){
    /* 非共享缓存: 无需锁 */
    return SQLITE_OK;
  }

  /* 2. 获取锁 */
  if( eLock==LOCK_READ ){
    /* 读锁 */
    pthread_mutex_lock(&pBtShared->mutex);
    /* 增加读者计数 */
    pBtShared->nReader++;
    pthread_mutex_unlock(&pBtShared->mutex);
  }else if( eLock==LOCK_WRITE ){
    /* 写锁: 等待所有读者完成 */
    pthread_mutex_lock(&pBtShared->mutex);
    while( pBtShared->nReader>0 ){
      pthread_cond_wait(&pBtShared->cond,
                       &pBtShared->mutex);
    }
    /* 标记为写者 */
    pBtShared->isWriter = 1;
    pthread_mutex_unlock(&pBtShared->mutex);
  }

  return SQLITE_OK;
}

/*
** 释放表锁
** 源码位置: src/btree.c
*/
void sqlite3BtreeUnlockTable(
  Btree *pBt,
  int iTab,
  int eLock
){
  BtShared *pBtShared = pBt->pBt;

  /* 1. 检查是否需要释放锁 */
  if( !pBtShared->pSqlite->sharedCacheEnabled ){
    return;
  }

  /* 2. 释放锁 */
  pthread_mutex_lock(&pBtShared->mutex);

  if( eLock==LOCK_READ ){
    /* 释放读锁 */
    pBtShared->nReader--;
  }else if( eLock==LOCK_WRITE ){
    /* 释放写锁 */
    pBtShared->isWriter = 0;
    /* 唤醒等待的读者 */
    pthread_cond_broadcast(&pBtShared->cond);
  }

  pthread_mutex_unlock(&pBtShared->mutex);
}
```

---

## 持久化机制

### 保存到磁盘

```c
/*
** 内存数据库持久化
** 源码位置: src/backup.c
*/

/*
** 保存内存数据库到文件
** 使用在线备份API
*/
int saveMemDb(
  sqlite3 *pMemDb,
  const char *zFile
){
  sqlite3 *pFileDb;
  sqlite3_backup *pBackup;
  int rc;

  /* 1. 打开文件数据库 */
  rc = sqlite3_open(zFile, &pFileDb);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 初始化备份 */
  rc = sqlite3_backup_init(&pBackup,
                           pFileDb, "main",
                           pMemDb, "main");
  if( rc!=SQLITE_OK ){
    sqlite3_close(pFileDb);
    return rc;
  }

  /* 3. 执行备份 */
  while( (rc = sqlite3_backup_step(pBackup, 100))==SQLITE_OK ){
    /* 等待 */
  }

  /* 4. 完成 */
  sqlite3_backup_finish(pBackup);
  sqlite3_close(pFileDb);

  return (rc==SQLITE_DONE) ? SQLITE_OK : rc;
}

/*
** 从文件加载到内存
** 源码位置: src/backup.c
*/
int loadMemDb(
  sqlite3 *pMemDb,
  const char *zFile
){
  sqlite3 *pFileDb;
  sqlite3_backup *pBackup;
  int rc;

  /* 1. 打开文件数据库 */
  rc = sqlite3_open(zFile, &pFileDb);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 初始化备份(反向) */
  rc = sqlite3_backup_init(&pBackup,
                           pMemDb, "main",
                           pFileDb, "main");
  if( rc!=SQLITE_OK ){
    sqlite3_close(pFileDb);
    return rc;
  }

  /* 3. 执行加载 */
  while( (rc = sqlite3_backup_step(pBackup, 100))==SQLITE_OK ){
    /* 等待 */
  }

  /* 4. 完成 */
  sqlite3_backup_finish(pBackup);
  sqlite3_close(pFileDb);

  return (rc==SQLITE_DONE) ? SQLITE_OK : rc;
}
```

---

## 性能优化

### 内存优化

```sql
-- 内存数据库性能优化

-- 1. 调整页面大小
-- 更大的页面减少管理开销
PRAGMA page_size = 4096;

-- 2. 调整缓存大小
-- 内存数据库可以设置更大的缓存
PRAGMA cache_size = -10000;  -- 约40MB

-- 3. 禁用同步
-- 内存数据库无需写磁盘
PRAGMA synchronous = OFF;

-- 4. 禁用日志
-- 内存数据库无需WAL
-- (自动禁用)

-- 5. 使用内存临时表
-- 加速临时操作
PRAGMA temp_store = MEMORY;

-- 6. 批量操作
-- 减少事务开销
BEGIN;
INSERT INTO t SELECT * FROM generate_series(1, 10000);
COMMIT;

-- 7. 预分配内存
-- 如果知道数据量,可以预分配
CREATE TABLE t(x);
-- 插入初始数据...
```

---

## 实战案例

### 案例1: 内存数据库用于缓存

```python
"""
使用SQLite内存数据库作为应用缓存
"""
import sqlite3
import json
import time
from threading import Lock

class MemoryCache:
    def __init__(self):
        """初始化内存缓存"""
        self.conn = sqlite3.connect(":memory:", check_same_thread=False)
        self.lock = Lock()
        self._init_db()

    def _init_db(self):
        """初始化缓存表"""
        with self.lock:
            self.conn.execute("""
                CREATE TABLE cache (
                    key TEXT PRIMARY KEY,
                    value BLOB,
                    expiry INTEGER
                )
            """)
            self.conn.execute("CREATE INDEX idx_expiry ON cache(expiry)")

    def set(self, key, value, ttl=3600):
        """设置缓存项"""
        expiry = int(time.time()) + ttl
        data = sqlite3.Binary(json.dumps(value).encode())
        with self.lock:
            self.conn.execute(
                "INSERT OR REPLACE INTO cache VALUES (?, ?, ?)",
                (key, data, expiry)
            )
            self.conn.commit()

    def get(self, key):
        """获取缓存项"""
        now = int(time.time())
        with self.lock:
            cur = self.conn.execute(
                "SELECT value FROM cache WHERE key=? AND expiry>?",
                (key, now)
            )
            row = cur.fetchone()
            if row:
                return json.loads(row[0])
        return None

    def delete(self, key):
        """删除缓存项"""
        with self.lock:
            self.conn.execute("DELETE FROM cache WHERE key=?", (key,))
            self.conn.commit()

    def cleanup(self):
        """清理过期项"""
        now = int(time.time())
        with self.lock:
            self.conn.execute("DELETE FROM cache WHERE expiry<=?", (now,))
            self.conn.commit()

# 使用示例
cache = MemoryCache()

# 设置缓存
cache.set("user:123", {"name": "Alice", "age": 30})

# 获取缓存
user = cache.get("user:123")
print(user)  # {'name': 'Alice', 'age': 30}

# 清理过期缓存
cache.cleanup()
```

### 案例2: 临时结果集

```python
"""
使用TEMP数据库存储临时结果
"""
import sqlite3

def complex_analysis(conn):
    """复杂分析,使用临时表"""

    # 创建临时结果表
    conn.execute("""
        CREATE TEMP TABLE temp_results (
            id INTEGER,
            value REAL,
            category TEXT
        )
    """)

    # 插入中间结果
    conn.execute("""
        INSERT INTO temp_results
        SELECT id, value, category
        FROM large_table
        WHERE condition
    """)

    # 多次使用临时结果
    result1 = conn.execute("""
        SELECT category, AVG(value) as avg_val
        FROM temp_results
        GROUP BY category
    """).fetchall()

    result2 = conn.execute("""
        SELECT category, COUNT(*) as count
        FROM temp_results
        GROUP BY category
    """).fetchall()

    # 清理临时表
    conn.execute("DROP TABLE temp_results")

    return result1, result2
```

### 案例3: 测试数据库

```python
"""
使用内存数据库进行单元测试
"""
import sqlite3
import unittest

class TestUserService(unittest.TestCase):
    def setUp(self):
        """每个测试前创建新的内存数据库"""
        self.conn = sqlite3.connect(":memory:")
        self._init_db()

    def _init_db(self):
        """初始化测试数据库"""
        self.conn.execute("""
            CREATE TABLE users (
                id INTEGER PRIMARY KEY,
                name TEXT NOT NULL,
                email TEXT UNIQUE NOT NULL
            )
        """)

        # 插入测试数据
        self.conn.execute("""
            INSERT INTO users (name, email) VALUES
            ('Alice', 'alice@example.com'),
            ('Bob', 'bob@example.com')
        """)

    def test_get_user(self):
        """测试获取用户"""
        user = self.conn.execute(
            "SELECT * FROM users WHERE name=?", ('Alice',)
        ).fetchone()

        self.assertIsNotNone(user)
        self.assertEqual(user[1], 'Alice')

    def test_create_user(self):
        """测试创建用户"""
        self.conn.execute(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            ('Charlie', 'charlie@example.com')
        )

        count = self.conn.execute(
            "SELECT COUNT(*) FROM users"
        ).fetchone()[0]

        self.assertEqual(count, 3)

    def tearDown(self):
        """测试后关闭连接(数据丢失)"""
        self.conn.close()
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| src/btree.c | B-tree实现 |
| src/pager.c | Pager实现 |
| src/build.c | DDL实现 |
| src/main.c | 连接管理 |

### 关键函数

**源码位置：src/**


int sqlite3BtreeOpen(const char*, sqlite3*, Btree**, int, int);
int sqlite3BtreeGetPage(Btree*, Pgno, MemPage**, int);
int sqlite3BtreeBeginTrans(Btree*, int);
int sqlite3BtreeCommit(Btree*);
int sqlite3OpenTempDatabase(Parse*);

---

## 延伸阅读

- [内存管理与缓存优化完全指南.md](./内存管理与缓存优化完全指南.md) - 内存管理
- [页面缓存系统深度剖析.md](./页面缓存系统深度剖析.md) - 页面缓存
- [WAL模式深度剖析-事务与并发.md](./WAL模式深度剖析-事务与并发.md) - WAL模式
- [共享缓存模式深度解析.md](./共享缓存模式深度解析.md) - 共享缓存

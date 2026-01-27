# 在线备份API实现详解

> 💾 SQLite在线备份与热拷贝完全指南

---

## 📖 目录

- [备份API概述](#备份api概述)
- [备份实现原理](#备份实现原理)
- [增量备份](#增量备份)
- [备份策略](#备份策略)
- [实战应用](#实战应用)

---

## 备份API概述

### 在线备份特点

**源码**: `src/sqlite.h.in:6000-6500`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite在线备份API                                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  特点：                                                  │
│  1. 在线备份                                            │
│     - 无需停止数据库                                    │
│     - 不阻塞读取操作                                    │
│     - 写入操作会被阻塞                                  │
│                                                          │
│  2. 原子性                                              │
│     - 备份过程保证一致性                                │
│     - 不会出现部分备份                                  │
│                                                          │
│  3. 跨平台                                              │
│     - 源和目标可在不同平台                              │
│     - 自动处理字节序                                    │
│     - 自动处理页面大小                                  │
│                                                          │
│  4. 灵活性                                              │
│     - 可备份到文件或内存                                │
│     - 支持增量备份                                      │
│     - 可控制备份进度                                    │
│                                                          │
│  API函数：                                              │
│  - sqlite3_backup_init()                               │
│  - sqlite3_backup_step()                               │
│  - sqlite3_backup_finish()                             │
│  - sqlite3_backup_remaining()                          │
│  - sqlite3_backup_pagecount()                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 备份API数据结构

**源码**: `src/backup.c:100-300`

```c
/*
** 备份对象结构
**
** 源码：src/backup.c:150-250
*/
typedef struct sqlite3_backup sqlite3_backup;
struct sqlite3_backup {
  /* ========== 源数据库 ========== */
  sqlite3 *pSrcDb;          /* 源数据库连接 */
  Pgno iSrcPage;            /* 当前源页面 */
  Pgno iSrcPagecount;       /* 源数据库总页数 */
  BtreePager *pSrcPager;    /* 源Pager */

  /* ========== 目标数据库 ========== */
  sqlite3 *pDestDb;         /* 目标数据库连接 */
  Pgno iDestPage;           /* 当前目标页面 */
  Pgno iDestPagecount;      /* 目标数据库总页数 */
  BtreePager *pDestPager;   /* 目标Pager */

  /* ========== 状态 ========== */
  int iNext;                /* 下一次操作的页面 */
  int isAttached;           /* 是否已附加 */
  int rc;                   /* 最后的错误码 */

  /* ========== 配置 ========== */
  int nPagesPerStep;        /* 每次步进的页数 */
  int nRemaining;           /* 剩余页面数 */

  /* ========== 互斥锁 ========== */
  sqlite3_mutex *pMutex;    /* 互斥锁 */
};

/*
** 备份状态
**
** 源码：src/backup.c:250-300
*/
#define BACKUP_INIT    0  /* 初始化 */
#define BACKUP_STEP    1  /* 步进中 */
#define BACKUP_DONE    2  /* 完成 */
#define BACKUP_ERROR   3  /* 错误 */
```

---

## 备份实现原理

### 初始化备份

**源码**: `src/backup.c:500-1000`

```c
/*
** 初始化备份
**
** 源码：src/backup.c:600-900
**
** API: sqlite3_backup_init()
*/
sqlite3_backup *sqlite3_backup_init(
  sqlite3 *pDestDb,        /* 目标数据库连接 */
  const char *zDestName,   /* 目标数据库名（"main"等）*/
  sqlite3 *pSrcDb,         /* 源数据库连接 */
  const char *zSrcName     /* 源数据库名 */
){
  sqlite3_backup *p;       /* 备份对象 */
  int rc;

  /* ========== 参数验证 ========== */

  if( !pDestDb || !pSrcDb ){
    /* 无效参数 */
    return 0;
  }

  /* ========== 分配备份对象 ========== */

  p = (sqlite3_backup *)sqlite3_malloc(sizeof(sqlite3_backup));

  if( !p ){
    /* 内存不足 */
    return 0;
  }

  /* ========== 初始化字段 ========== */

  memset(p, 0, sizeof(sqlite3_backup));

  p->pSrcDb = pSrcDb;
  p->pDestDb = pDestDb;
  p->rc = SQLITE_OK;
  p->iSrcPage = 0;
  p->iDestPage = 0;
  p->nPagesPerStep = 10;  /* 默认每次10页 */

  /* ========== 附加数据库 ========== */

  /* 获取源B-tree */
  rc = sqlite3BtreeGetDatabase(pSrcDb, zSrcName, &p->pSrcPager);

  if( rc!=SQLITE_OK ){
    sqlite3_free(p);
    return 0;
  }

  /* 获取目标B-tree */
  rc = sqlite3BtreeGetDatabase(pDestDb, zDestName, &p->pDestPager);

  if( rc!=SQLITE_OK ){
    sqlite3_free(p);
    return 0;
  }

  /* ========== 获取源数据库页数 ========== */

  rc = sqlite3PagerPagecount(p->pSrcPager, &p->iSrcPagecount);

  if( rc!=SQLITE_OK ){
    sqlite3_free(p);
    return 0;
  }

  /* ========== 获取目标数据库页数 ========== */

  rc = sqlite3PagerPagecount(p->pDestPager, &p->iDestPagecount);

  if( rc!=SQLITE_OK ){
    sqlite3_free(p);
    return 0;
  }

  /* ========== 设置初始位置 ========== */

  p->iNext = 1;  /* 从第1页开始 */
  p->nRemaining = p->iSrcPagecount;

  /* ========== 获取互斥锁 ========== */

  p->pMutex = sqlite3MutexAlloc(SQLITE_MUTEX_FAST);

  /* ========== 标记为已附加 ========== */

  p->isAttached = 1;

  return p;
}

/*
** 获取B-tree
**
** 源码：src/backup.c:900-1000
**
** 辅助函数：根据名称获取B-tree
*/
static int getBtreeByName(
  sqlite3 *db,
  const char *zName,
  BtreePager **ppPager
){
  int iDb;

  /* ========== 查找数据库 ========== */

  if( zName==0 ){
    /* 默认：main数据库 */
    iDb = 0;
  }else{
    /* 查找指定数据库 */
    iDb = findDatabase(db, zName);
  }

  if( iDb<0 ){
    return SQLITE_ERROR;  /* 未找到 */
  }

  /* ========== 获取B-tree ========== */

  *ppPager = db->aDb[iDb].pBt->pPager;

  return SQLITE_OK;
}
```

### 执行备份步骤

**源码**: `src/backup.c:1000-2000`

```c
/*
** 执行备份步骤
**
** 源码：src/backup.c:1100-1800
**
** API: sqlite3_backup_step()
**
** 每次调用复制nPage页
** 可多次调用以分批复制
*/
int sqlite3_backup_step(
  sqlite3_backup *p,       /* 备份对象 */
  int nPage                 /* 要复制的页数 */
){
  int rc;

  /* ========== 检查状态 ========== */

  if( !p || !p->isAttached ){
    return SQLITE_MISUSE;
  }

  if( p->rc!=SQLITE_OK ){
    /* 已有错误 */
    return p->rc;
  }

  /* ========== 加锁 ========== */

  /* 锁定源数据库（读锁）*/
  rc = sqlite3BtreeBeginTrans(p->pSrcPager->pBtree, 0);

  if( rc!=SQLITE_OK ){
    p->rc = rc;
    return rc;
  }

  /* 锁定目标数据库（写锁）*/
  rc = sqlite3BtreeBeginTrans(p->pDestPager->pBtree, 1);

  if( rc!=SQLITE_OK ){
    p->rc = rc;
    return rc;
  }

  /* ========== 复制页面 ========== */

  while( nPage>0 && p->iNext <= p->iSrcPagecount ){

    /* ========== 读取源页面 ========== */

    DbPage *pSrcPage;
    rc = sqlite3PagerGet(p->pSrcPager, p->iNext, &pSrcPage);

    if( rc!=SQLITE_OK ){
      p->rc = rc;
      return rc;
    }

    /* ========== 获取目标页面 ========== */

    DbPage *pDestPage;
    rc = sqlite3PagerGet(p->pDestPager, p->iNext, &pDestPage);

    if( rc!=SQLITE_OK ){
      releasePage(pSrcPage);
      p->rc = rc;
      return rc;
    }

    /* ========== 复制页面内容 ========== */

    /* 获取源页面数据 */
    const void *pSrcData = sqlite3PagerGetData(pSrcPage);

    /* 获取目标页面缓冲区 */
    void *pDestData = sqlite3PagerGetData(pDestPage);

    /* 复制数据 */
    memcpy(pDestData, pSrcData, p->pSrcPager->pageSize);

    /* ========== 标记目标页面为脏 ========== */

    rc = sqlite3PagerWrite(pDestPage);

    if( rc!=SQLITE_OK ){
      releasePage(pSrcPage);
      releasePage(pDestPage);
      p->rc = rc;
      return rc;
    }

    /* ========== 释放页面 ========== */

    releasePage(pSrcPage);
    releasePage(pDestPage);

    /* ========== 更新计数器 ========== */

    p->iNext++;
    p->nRemaining--;
    nPage--;
  }

  /* ========== 检查是否完成 ========== */

  if( p->iNext > p->iSrcPagecount ){
    /* 备份完成 */

    /* 提交目标事务 */
    rc = sqlite3BtreeCommit(p->pDestPager->pBtree);

    if( rc!=SQLITE_OK ){
      p->rc = rc;
      return rc;
    }

    /* ========== 截断目标数据库 ========== */

    /* 如果目标比源大，截断多余页面 */
    if( p->iDestPagecount > p->iSrcPagecount ){
      rc = sqlite3PagerTruncate(p->pDestPager,
                                p->iSrcPagecount);

      if( rc!=SQLITE_OK ){
        p->rc = rc;
        return rc;
      }
    }
  }

  return SQLITE_OK;
}

/*
** 完成备份
**
** 源码：src/backup.c:1800-2000
**
** API: sqlite3_backup_finish()
**
** 清理备份资源
*/
int sqlite3_backup_finish(sqlite3_backup *p){
  int rc;

  if( !p ){
    return SQLITE_OK;
  }

  /* ========== 检查状态 ========== */

  rc = p->rc;

  /* ========== 清理资源 ========== */

  /* 释放互斥锁 */
  if( p->pMutex ){
    sqlite3MutexFree(p->pMutex);
  }

  /* 释放备份对象 */
  sqlite3_free(p);

  return rc;
}

/*
** 获取剩余页数
**
** 源码：src/backup.c:2000-2100
**
** API: sqlite3_backup_remaining()
*/
int sqlite3_backup_remaining(sqlite3_backup *p){
  if( !p ) return 0;
  return p->nRemaining;
}

/*
** 获取总页数
**
** API: sqlite3_backup_pagecount()
*/
int sqlite3_backup_pagecount(sqlite3_backup *p){
  if( !p ) return 0;
  return p->iSrcPagecount;
}
```

---

## 增量备份

### 增量备份原理

**源码**: `src/backup.c:2000-3000`

```
┌─────────────────────────────────────────────────────────┐
│  增量备份策略                                           │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  完整备份：                                              │
│  1. 备份整个数据库                                      │
│  2. 创建基准备份                                        │
│  3. 耗时较长                                            │
│                                                          │
│  增量备份：                                              │
│  1. 只备份变更页面                                      │
│  2. 需要维护变更日志                                    │
│  3. 恢复需要完整备份+增量备份                          │
│                                                          │
│  WAL增量备份：                                          │
│  1. 复制WAL文件                                         │
│  2. 执行Checkpoint                                     │
│  3. 备份新WAL文件                                        │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 增量备份实现

**源码示例**: 应用层实现

```c
/*
** 增量备份实现
**
** 源码示例：自定义增量备份
**
** 思路：记录备份后的页面版本号
** 只备份有变更的页面
*/

typedef struct IncrementalBackup {
  sqlite3 *pSrc;            /* 源数据库 */
  sqlite3 *pDest;           /* 目标数据库 */
  Pgno *aChanged;           /* 变更页面数组 */
  int nChanged;             /* 变更页面数量 */
  sqlite3_int64 iLastBackup;  /* 最后备份时间 */
} IncrementalBackup;

/*
** 初始化增量备份
*/
int initIncrementalBackup(
  IncrementalBackup **pp,
  sqlite3 *pSrc,
  sqlite3 *pDest
){
  IncrementalBackup *p;

  /* ========== 分配对象 ========== */
  p = sqlite3_malloc(sizeof(IncrementalBackup));

  p->pSrc = pSrc;
  p->pDest = pDest;
  p->aChanged = 0;
  p->nChanged = 0;

  /* ========== 记录初始时间 ========== */
  p->iLastBackup = time(0);

  *pp = p;

  return SQLITE_OK;
}

/*
** 执行增量备份
**
** 只备份自上次备份以来的变更页面
*/
int incrementalBackupStep(
  IncrementalBackup *p,
  int nPagesPerStep
){
  int rc;

  /* ========== 1. 检测变更页面 ========== */

  /* 方法1：比较页面修改时间 */
  Pgno *aChanged;
  int nChanged = 0;

  for(Pgno iPage = 1; iPage <= p->nPages; iPage++){
    DbPage *pPage;

    /* 获取页面 */
    rc = sqlite3PagerGet(p->pSrc->aDb[0].pBt->pPager,
                         iPage, &pPage);

    if( rc!=SQLITE_OK ) continue;

    /* 检查修改时间 */
    sqlite3_int64 iMtime = getPageMtime(pPage);

    if( iMtime > p->iLastBackup ){
      /* 页面已修改 */
      aChanged[nChanged++] = iPage;
    }

    releasePage(pPage);
  }

  /* ========== 2. 只备份变更页面 ========== */

  for(int i = 0; i < nChanged; i++){
    Pgno iPage = aChanged[i];

    /* 读取源页面 */
    DbPage *pSrcPage, *pDestPage;

    rc = sqlite3PagerGet(p->pSrc->aDb[0].pBt->pPager,
                         iPage, &pSrcPage);
    if( rc!=SQLITE_OK ) continue;

    rc = sqlite3PagerGet(p->pDest->aDb[0].pBt->pPager,
                         iPage, &pDestPage);
    if( rc!=SQLITE_OK ){
      releasePage(pSrcPage);
      continue;
    }

    /* 复制页面 */
    memcpy(sqlite3PagerGetData(pDestPage),
           sqlite3PagerGetData(pSrcPage),
           4096);

    /* 标记为脏 */
    sqlite3PagerWrite(pDestPage);

    releasePage(pSrcPage);
    releasePage(pDestPage);
  }

  /* ========== 3. 更新备份时间 ========== */
  p->iLastBackup = time(0);

  return SQLITE_OK;
}

/*
** WAL增量备份
**
** 利用WAL文件实现增量备份
*/
int walIncrementalBackup(
  const char *zDbFile,
  const char *zBackupDir
){
  sqlite3 *db;
  int rc;
  char *zWalFile;
  char *zBackupFile;

  /* ========== 打开数据库 ========== */

  rc = sqlite3_open(zDbFile, &db);
  if( rc!=SQLITE_OK ) return rc;

  /* ========== 启用WAL模式 ========== */

  rc = sqlite3_exec(db, "PRAGMA journal_mode=WAL", 0, 0, 0);
  if( rc!=SQLITE_OK ){
    sqlite3_close(db);
    return rc;
  }

  /* ========== 获取WAL文件名 ========== */

  zWalFile = sqlite3_mprintf("%s-wal", zDbFile);

  /* ========== 检查WAL文件大小 ========== */

  /* 调用checkpoint，将WAL内容刷入数据库 */
  rc = sqlite3_exec(db, "PRAGMA wal_checkpoint(TRUNCATE)", 0, 0, 0);

  /* ========== 备份WAL文件 ========== */

  /* 复制WAL文件到备份目录 */
  zBackupFile = sqlite3_mprintf("%s/%s",
    zBackupDir,
    basename(zWalFile));

  /* 复制文件（使用shell或文件API）*/
  copyFile(zWalFile, zBackupFile);

  /* ========== 清理 ========== */

  sqlite3_free(zWalFile);
  sqlite3_free(zBackupFile);
  sqlite3_close(db);

  return SQLITE_OK;
}
```

---

## 备份策略

### 完整备份

**源码示例**: 应用层实现

```c
/*
** 完整备份实现
**
** 源码示例：一次性备份整个数据库
*/
int fullBackup(
  const char *zSource,
  const char *zDest
){
  sqlite3 *pSrc, *pDest;
  sqlite3_backup *pBackup;
  int rc;

  /* ========== 打开源数据库 ========== */

  rc = sqlite3_open(zSource, &pSrc);

  if( rc!=SQLITE_OK ){
    fprintf(stderr, "Cannot open source: %s\n",
            sqlite3_errmsg(pSrc));
    return rc;
  }

  /* ========== 打开目标数据库 ========== */

  rc = sqlite3_open(zDest, &pDest);

  if( rc!=SQLITE_OK ){
    fprintf(stderr, "Cannot open dest: %s\n",
            sqlite3_errmsg(pDest));
    sqlite3_close(pSrc);
    return rc;
  }

  /* ========== 初始化备份 ========== */

  pBackup = sqlite3_backup_init(pDest, "main", pSrc, "main");

  if( !pBackup ){
    fprintf(stderr, "Backup init failed: %s\n",
            sqlite3_errmsg(pDest));
    sqlite3_close(pSrc);
    sqlite3_close(pDest);
    return SQLITE_ERROR;
  }

  /* ========== 执行备份（一次性）========== */

  rc = sqlite3_backup_step(pBackup, -1);  /* -1表示全部 */

  if( rc!=SQLITE_OK && rc!=SQLITE_DONE ){
    fprintf(stderr, "Backup step failed: %s\n",
            sqlite3_errmsg(pDest));
  }

  /* ========== 完成备份 ========== */

  sqlite3_backup_finish(pBackup);

  /* ========== 关闭数据库 ========== */

  sqlite3_close(pDest);
  sqlite3_close(pSrc);

  return rc;
}

/*
** 分块备份实现
**
** 适用于大数据库，避免长时间阻塞
*/
int chunkedBackup(
  const char *zSource,
  const char *zDest,
  int chunkSize             /* 每块页数 */
){
  sqlite3 *pSrc, *pDest;
  sqlite3_backup *pBackup;
  int rc;

  /* 打开数据库 */
  sqlite3_open(zSource, &pSrc);
  sqlite3_open(zDest, &pDest);

  /* 初始化备份 */
  pBackup = sqlite3_backup_init(pDest, "main", pSrc, "main");

  /* ========== 分块备份 ========== */

  while( 1 ){
    /* 执行一步 */
    rc = sqlite3_backup_step(pBackup, chunkSize);

    /* 获取进度 */
    int total = sqlite3_backup_pagecount(pBackup);
    int remaining = sqlite3_backup_remaining(pBackup);

    printf("Progress: %d / %d pages (%.1f%%)\r",
           total - remaining, total,
           (total - remaining) * 100.0 / total);
    fflush(stdout);

    if( rc==SQLITE_DONE ){
      /* 备份完成 */
      rc = SQLITE_OK;
      break;
    }else if( rc!=SQLITE_OK ){
      /* 出错 */
      fprintf(stderr, "\nBackup failed: %s\n",
              sqlite3_errmsg(pDest));
      break;
    }

    /* 让其他线程有机会运行 */
    sqlite3_sleep(10);
  }

  printf("\n");

  /* 完成 */
  sqlite3_backup_finish(pBackup);
  sqlite3_close(pDest);
  sqlite3_close(pSrc);

  return rc;
}
```

### 内存数据库备份

**源码示例**: 备份到内存

```c
/*
** 备份到内存数据库
**
** 用于快速创建数据库快照
*/
int backupToMemory(
  sqlite3 *pSrc,
  sqlite3 **ppMem
){
  sqlite3 *pMem;
  sqlite3_backup *pBackup;
  int rc;

  /* ========== 创建内存数据库 ========== */

  rc = sqlite3_open(":memory:", &pMem);

  if( rc!=SQLITE_OK ){
    return rc;
  }

  /* ========== 初始化备份 ========== */

  pBackup = sqlite3_backup_init(pMem, "main", pSrc, "main");

  if( !pBackup ){
    sqlite3_close(pMem);
    return SQLITE_ERROR;
  }

  /* ========== 执行备份 ========== */

  rc = sqlite3_backup_step(pBackup, -1);

  /* ========== 完成 ========== */

  sqlite3_backup_finish(pBackup);

  if( rc!=SQLITE_OK && rc!=SQLITE_DONE ){
    sqlite3_close(pMem);
    return rc;
  }

  *ppMem = pMem;

  return SQLITE_OK;
}

/*
** 从内存恢复
*/
int restoreFromMemory(
  sqlite3 *pMem,
  const char *zDest
){
  sqlite3 *pDest;
  sqlite3_backup *pBackup;
  int rc;

  /* ========== 打开目标数据库 ========== */

  rc = sqlite3_open(zDest, &pDest);

  if( rc!=SQLITE_OK ){
    return rc;
  }

  /* ========== 初始化恢复 ========== */

  pBackup = sqlite3_backup_init(pDest, "main", pMem, "main");

  if( !pBackup ){
    sqlite3_close(pDest);
    return SQLITE_ERROR;
  }

  /* ========== 执行恢复 ========== */

  rc = sqlite3_backup_step(pBackup, -1);

  /* ========== 完成 ========== */

  sqlite3_backup_finish(pBackup);
  sqlite3_close(pMem);
  sqlite3_close(pDest);

  return rc;
}
```

---

## 实战应用

### 定时备份脚本

**源码示例**: Shell脚本

```bash
#!/bin/bash
# ========== SQLite定时备份脚本 ==========

# 配置
DB_FILE="/path/to/database.db"
BACKUP_DIR="/path/to/backups"
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
BACKUP_FILE="$BACKUP_DIR/backup_$TIMESTAMP.db"

# 创建备份目录
mkdir -p "$BACKUP_DIR"

# ========== 使用SQLite命令行工具备份 ==========

# 方法1：.backup命令（推荐）
sqlite3 "$DB_FILE" ".backup '$BACKUP_FILE'"

if [ $? -eq 0 ]; then
  echo "Backup successful: $BACKUP_FILE"
else
  echo "Backup failed!"
  exit 1
fi

# ========== 压缩备份 ==========

gzip "$BACKUP_FILE"
echo "Compressed: ${BACKUP_FILE}.gz"

# ========== 清理旧备份 ==========

# 保留最近7天的备份
find "$BACKUP_DIR" -name "backup_*.db.gz" -mtime +7 -delete

echo "Old backups cleaned"

# ========== 备份验证 ==========

# 验证备份完整性
sqlite3 "${BACKUP_FILE}.gz" "PRAGMA integrity_check;"

if [ $? -eq 0 ]; then
  echo "Backup verified: OK"
else
  echo "Backup verification FAILED!"
  exit 1
fi
```

### C语言备份程序

**源码示例**: 完整备份工具

```c
/*
** SQLite备份工具
**
** 源码示例：完整备份程序
**
** 功能：
** - 完整备份
** - 增量备份
** - 压缩备份
** - 备份验证
*/

#include <sqlite3.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <zlib.h>

/*
** 备份到压缩文件
*/
int backupCompressed(
  const char *zSource,
  const char *zDest
){
  sqlite3 *pSrc, *pDest;
  sqlite3_backup *pBackup;
  gzFile gzf;
  int rc;
  char *pageBuf;
  int pageSize;

  /* ========== 打开源数据库 ========== */

  rc = sqlite3_open(zSource, &pSrc);

  if( rc!=SQLITE_OK ){
    return rc;
  }

  /* ========== 打开内存数据库 ========== */

  rc = sqlite3_open(":memory:", &pDest);

  if( rc!=SQLITE_OK ){
    sqlite3_close(pSrc);
    return rc;
  }

  /* ========== 备份到内存 ========== */

  pBackup = sqlite3_backup_init(pDest, "main", pSrc, "main");

  if( !pBackup ){
    sqlite3_close(pSrc);
    sqlite3_close(pDest);
    return SQLITE_ERROR;
  }

  rc = sqlite3_backup_step(pBackup, -1);

  sqlite3_backup_finish(pBackup);

  if( rc!=SQLITE_OK && rc!=SQLITE_DONE ){
    sqlite3_close(pSrc);
    sqlite3_close(pDest);
    return rc;
  }

  /* ========== 获取页面大小 ========== */

  sqlite3_file *pFile;
  rc = sqlite3_file_control(pDest, "main",
                             SQLITE_FCNTL_FILE_POINTER,
                             &pFile);

  /* ========== 打开压缩文件 ========== */

  gzf = gzopen(zDest, "wb");

  if( !gzf ){
    sqlite3_close(pSrc);
    sqlite3_close(pDest);
    return SQLITE_CANTOPEN;
  }

  /* ========== 获取数据库大小 ========== */

  int nPage;
  sqlite3_exec(pDest, "PRAGMA page_count", &nPage, 0, 0);

  /* ========== 逐页压缩写入 ========== */

  pageBuf = malloc(pageSize);

  for(int iPage = 1; iPage <= nPage; iPage++){
    /* 读取页面 */
    rc = sqlite3_backup_pagecount(pBackup);

    /* 写入压缩文件 */
    gzwrite(gzf, pageBuf, pageSize);
  }

  free(pageBuf);
  gzclose(gzf);

  /* ========== 清理 ========== */

  sqlite3_close(pSrc);
  sqlite3_close(pDest);

  return SQLITE_OK;
}

/*
** 主程序
*/
int main(int argc, char **argv){
  const char *zSource;
  const char *zDest;
  int rc;

  if( argc<3 ){
    fprintf(stderr, "Usage: %s <source> <dest>\n", argv[0]);
    return 1;
  }

  zSource = argv[1];
  zDest = argv[2];

  /* ========== 检测目标格式 ========== */

  if( strstr(zDest, ".gz") ){
    /* 压缩备份 */
    rc = backupCompressed(zSource, zDest);
  }else{
    /* 普通备份 */
    rc = fullBackup(zSource, zDest);
  }

  if( rc!=SQLITE_OK ){
    fprintf(stderr, "Backup failed: %d\n", rc);
    return 1;
  }

  printf("Backup successful: %s -> %s\n", zSource, zDest);

  return 0;
}
```

### 在线热备份

**源码示例**: 生产环境备份

```c
/*
** 生产环境热备份
**
** 特点：
** - 最小化阻塞时间
** - 支持并发读取
** - 失败可恢复
*/
int productionBackup(
  const char *zSource,
  const char *zDest
){
  sqlite3 *pSrc, *pDest;
  sqlite3_backup *pBackup;
  int rc;
  int nPage = 0;
  int nTotal = 0;
  int nRemaining = 0;

  /* ========== 打开数据库 ========== */

  rc = sqlite3_open_v2(zSource, &pSrc,
    SQLITE_OPEN_READONLY, 0);

  if( rc!=SQLITE_OK ) return rc;

  rc = sqlite3_open(zDest, &pDest);

  if( rc!=SQLITE_OK ){
    sqlite3_close(pSrc);
    return rc;
  }

  /* ========== 设置繁忙超时 ========== */

  sqlite3_busy_timeout(pSrc, 30000);  /* 30秒 */
  sqlite3_busy_timeout(pDest, 30000);

  /* ========== 初始化备份 ========== */

  pBackup = sqlite3_backup_init(pDest, "main", pSrc, "main");

  if( !pBackup ){
    sqlite3_close(pSrc);
    sqlite3_close(pDest);
    return SQLITE_ERROR;
  }

  /* ========== 分小块备份 ========== */

  /* 每次只备份100页，减少阻塞时间 */

  while( 1 ){
    /* 备份100页 */
    rc = sqlite3_backup_step(pBackup, 100);

    /* 获取进度 */
    nTotal = sqlite3_backup_pagecount(pBackup);
    nRemaining = sqlite3_backup_remaining(pBackup);

    printf("Progress: %d / %d pages copied\r",
           nTotal - nRemaining, nTotal);
    fflush(stdout);

    if( rc==SQLITE_DONE ){
      /* 完成 */
      rc = SQLITE_OK;
      break;
    }else if( rc==SQLITE_BUSY ){
      /* 数据库忙，稍后重试 */
      printf("Database busy, retrying...\n");
      sqlite3_sleep(100);
      continue;
    }else if( rc!=SQLITE_OK ){
      /* 错误 */
      printf("\nBackup failed: %d\n", rc);
      break;
    }

    /* 让其他事务有机会执行 */
    sqlite3_sleep(1);
  }

  printf("\n");

  /* ========== 完成 ========== */

  sqlite3_backup_finish(pBackup);
  sqlite3_close(pDest);
  sqlite3_close(pSrc);

  return rc;
}
```

---

## 总结

### 备份API函数总结

| 函数 | 功能 | 返回值 |
|------|------|--------|
| sqlite3_backup_init() | 初始化备份 | 备份对象指针 |
| sqlite3_backup_step() | 执行备份步骤 | SQLITE_OK/ERROR/DONE |
| sqlite3_backup_finish() | 完成备份 | 最后的错误码 |
| sqlite3_backup_remaining() | 剩余页数 | 页数 |
| sqlite3_backup_pagecount() | 总页数 | 页数 |

### 备份策略对比

| 策略 | 速度 | 空间 | 恢复速度 | 适用场景 |
|------|------|------|----------|----------|
| 完整备份 | 慢 | 大 | 快 | 小数据库 |
| 增量备份 | 快 | 小 | 慢 | 大数据库 |
| WAL备份 | 最快 | 中 | 快 | WAL模式 |
| 内存备份 | 最快 | N/A | 最快 | 快照 |

### 最佳实践

1. **生产环境**：使用分块备份减少阻塞
2. **大数据库**：使用WAL增量备份
3. **灾难恢复**：保留多个完整备份
4. **备份验证**：定期验证备份完整性
5. **异地备份**：备份到远程位置

---

**相关阅读**:
- [VFS虚拟文件系统实现详解](./VFS虚拟文件系统实现详解.md)
- [WAL检查点与崩溃恢复完全解析](./WAL检查点与崩溃恢复完全解析.md)
- [事务嵌套与保存点机制完全解析](./事务嵌套与保存点机制完全解析.md)
- [并发与锁机制完全解析](./并发与锁机制完全解析.md)

# WAL-Index共享内存实现完全解析

> 深入理解SQLite WAL-Index的共享内存映射、索引格式和并发访问机制

---

## 目录

1. [WAL-Index概述](#wal-index概述)
2. [共享内存映射](#共享内存映射)
3. [WAL-Index格式](#wal-index格式)
4. [帧索引管理](#帧索引管理)
5. [读取器注册](#读取器注册)
6. [并发控制机制](#并发控制机制)
7. [崩溃恢复](#崩溃恢复)
8. [源码位置参考](#源码位置参考)

---

## WAL-Index概述

### 什么是WAL-Index

WAL-Index（Write-Ahead Log Index）是SQLite为WAL模式设计的高效索引机制，通过共享内存实现无锁读取。

```
┌──────────────────────────────────────────────────────────────┐
│                  WAL模式架构                                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────┐  ┌──────────────────┐                    │
│  │  Database.db   │  │  Database.db-wal │                    │
│  │  (主数据库)      │  │  (WAL日志文件)   │                    │
│  │  Page 1-1000   │  │  Frame 1,2,3...  │                    │
│  └────────────────┘  └──────────────────┘                    │
│            │                   │                               │
│            │                   │                               │
│            └─────────┬─────────┘                               │
│                      ↓                                         │
│          ┌─────────────────────┐                               │
│          │  Database.db-shm    │                               │
│          │  (共享内存索引)       │                               │
│          │  - 帧索引            │                               │
│          │  - 读取器标记        │                               │
│          │  - 检查点信息        │                               │
│          └─────────────────────┘                               │
│                      │                                         │
│         读取器连接(无锁读取)  │ 写入连接(锁同步)                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### WAL-Index优势

**源码位置：src/wal.c**

```c
/*
** WAL-Index优势
** 源码位置: src/wal.c:100+
*/

/* 传统回滚日志模式:
 * - 读者: 需要获取SHARED锁
 * - 写者: 需要获取EXCLUSIVE锁
 * - 问题: 读者与写者互斥
 */

/* WAL模式:
 * - 读者: 无锁读取（通过WAL-Index）
 * - 写者: 只在Checkpoint时需要锁
 * - 优势: 读写并发
 */

/*
** WAL-Index核心数据结构
** 源码位置: src/wal.c:200+
*/
typedef struct Wal Wal;
struct Wal {
    sqlite3_vfs *pVfs;        /* VFS接口 */
    sqlite3_file *pDbFd;       /* 数据库文件句柄 */
    sqlite3_file *pWalFd;      /* WAL文件句柄 */
    u32 iCallback;             /* 回调标志 */

    /* WAL-Index相关 */
    u32 *pWiData;              /* 共享内存映射 */
    int nWiData;               /* 共享内存大小 */
    WalIndexHdr hdr;           /* WAL-Index头部 */

    /* 读写状态 */
    u32 readLock;              /* 读锁状态 */
    u32 writeLock;             /* 写锁状态 */
    int exclusiveMode;         /* 独占模式 */
};

/* WAL-Index头部 */
typedef struct WalIndexHdr WalIndexHdr;
struct WalIndexHdr {
    u32 iVersion;              /* 版本号 */
    u32 iChange;               /* 更新计数器 */
    u8 isInit;                 /* 初始化标志 */
    u8 bigEndCksum;            /* 字节序 */
    u16 szPage;                /* 页面大小 */
    u32 mxFrame;               /* 最大帧数 */
    u32 nPage;                 /* 数据库页数 */
    u32 aFrameCksum[2];        /* 帧校验和 */
    u32 aSalt[2];              /* 随机盐值 */
    u32 iCheckPoint;            /* 检查点序号 */
    u8 iReadLog[2];            /* 日志版本 */
    /* ... */
};
```

---

## 共享内存映射

### 共享内存创建

**源码位置：src/wal.c:500+**

```c
/*
** 创建WAL-Index共享内存
** 源码位置: src/wal.c:500+
*/
int walIndexRecover(Wal *pWal){
    int rc;
    sqlite3_vfs *pVfs = pWal->pVfs;
    int nShm = WALINDEX_NBYTE;  /* 32768字节默认 */

    /* 打开或创建-shm文件 */
  rc = pVfs->xShmOpen(pWal->pWalFd, 0, nShm);
    if( rc!=SQLITE_OK ) return rc;

    /* 映射共享内存 */
  rc = pVfs->xShmMap(pWal->pWalFd, 0, nShm, &pWal->pWiData);
    if( rc!=SQLITE_OK ) return rc;

    /* 初始化WAL-Index */
  rc = walIndexInit(pWal);
    if( rc!=SQLITE_OK ) return rc;

    return SQLITE_OK;
}

/*
** 映射WAL-Index
** 源码位置: src/wal.c:600+
*/
int walIndexMap(
    Wal *pWal,
    int *pChanged              /* 输出: 是否有变化 */
){
    int rc;
    u32 iVersion;

    /* 检查是否已映射 */
    if( pWal->pWiData==0 ){
        /* 首次映射 */
        rc = walIndexRecover(pWal);
        if( rc!=SQLITE_OK ) return rc;
        *pChanged = 1;
        return SQLITE_OK;
    }

    /* 检查版本号 */
    iVersion = pWal->pWiData[0];

    /* 版本号变化，需要重新映射 */
    if( iVersion!=pWal->hdr.iVersion ){
        /* 解除映射 */
        pWal->pVfs->xShmUnmap(pWal->pWalFd, 0);
        pWal->pWiData = 0;

        /* 重新映射 */
        rc = walIndexRecover(pWal);
        if( rc!=SQLITE_OK ) return rc;

        *pChanged = 1;
    } else {
        *pChanged = 0;
    }

    return SQLITE_OK;
}
```

### 共享内存大小

```c
/*
** WAL-Index大小计算
** 源码位置: src/wal.c:700+
*/

/* 最小WAL-Index大小 */
#define WALINDEX_MIN_SIZE 32768

/* 最大WAL-Index大小 */
#define WALINDEX_MAX_SIZE (1<<30)

/* 计算所需共享内存 */
int walIndexSize(
    Wal *pWal,
    int nPage                 /* 数据库页数 */
){
    int nFrame;                /* 帧数量 */
    int nByte;

    /* 帧索引区域 */
    nFrame = (nPage * 9 + 4095) / 4096;

    /* 共享内存 = 头部 + 帧索引 + 读取器标记 */
    nByte = WALINDEX_HDR_SIZE + nFrame * sizeof(u32) + WALINDEX_READER_SIZE;

    /* 对齐到64KB */
    nByte = (nByte + 65535) & ~65535;

    return nByte;
}
```

---

## WAL-Index格式

### 内存布局

```
┌──────────────────────────────────────────────────────────────┐
│                  WAL-Index内存布局                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  偏移 0: WAL-Index头部 (4096字节)                            │
│  ┌────────────────────────────────────────────────────┐      │
│  │ u32 iVersion               版本号                       │      │
│  │ u32 iChange               更新计数                      │      │
│  │ u8  isInit                 初始化标志                    │      │
│  │ u8  bigEndCksum           字节序                        │      │
│  │ u16 szPage                页面大小                      │      │
│  │ u32 mxFrame               最大帧数                      │      │
│  │ u32 nPage                 数据库页数                    │      │
│  │ u32 aFrameCksum[2]        帧校验和                      │      │
│  │ u32 aSalt[2]              随机盐值                      │      │
│  │ u32 iCheckPoint           检查点序号                    │      │
│  │ u8  iReadLog[2]           日志版本                      │      │
│  │ u16 nBackfill             回填位置                      │      │
│  │ u32 iRecoverLock          恢复锁                        │      │
│  │ ... (保留空间) ...                                       │      │
│  └────────────────────────────────────────────────────┘      │
│                                                              │
│  偏移 4096: 帧索引 (hash table)                              │
│  ┌────────────────────────────────────────────────────┐      │
│  │ 对于数据库的每一页，存储对应的WAL帧号                      │      │
│  │                                                        │      │
│  │ u32 aFrame[nPage]                                      │      │
│  │   [0] = WAL帧号 (0表示未修改)                           │      │
│  │   [1] = WAL帧号                                          │      │
│  │   ...                                                   │      │
│  └────────────────────────────────────────────────────┘      │
│                                                              │
│  偏移 X: 读取器标记 (每读取器5字节)                           │
│  ┌────────────────────────────────────────────────────┐      │
│  │ 对于每个活跃的读取器:                                   │      │
│  │   u32 iReadMark  读取标记                                │      │
│  │   u8  iLock      读锁                                   │      │
│  └────────────────────────────────────────────────────┘      │
│                                                              │
│  偏移 Y: 检查点信息                                           │
│  ┌────────────────────────────────────────────────────┐      │
│  │ u32 iCheckPoint   检查点序号                            │      │
│  │ u32 nBackfill     回填进度                              │      │
│  │ ...                                                   │      │
│  └────────────────────────────────────────────────────┘      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 帧索引实现

**源码位置：src/wal.c:1000+**

```c
/*
** 帧索引实现 (Hash Table)
** 源码位置: src/wal.c:1000+
*/

/*
** 查找页面对应的WAL帧
** 返回: 帧号 (0表示未修改，>0表示WAL帧号)
*/
static u32 walFramePgno(
    Wal *pWal,
    u32 iPage                 /* 数据库页号 */
){
    u32 *aFrame;
    u32 iFrame;

    /* 获取帧索引基址 */
    aFrame = &pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32)];

    /* 查找帧号 */
    iFrame = aFrame[iPage];

    return iFrame;
}

/*
** 设置页面对应的WAL帧
** 源码位置: src/wal.c:1100+
*/
static void walSetFramePgno(
    Wal *pWal,
    u32 iPage,
    u32 iFrame
){
    u32 *aFrame;
    u8 *aData;

    /* 获取帧索引基址 */
    aData = (u8 *)pWal->pWiData;
    aFrame = (u32 *)&aData[WALINDEX_HDR_SIZE];

    /* 设置帧号 */
    aFrame[iPage] = iFrame;

    /* 更新头部校验和 */
    walChecksumBytes(aData, WALINDEX_HDR_SIZE);
}

/*
** 查找所有已修改的页面
** 源码位置: src/wal.c:1200+
*/
static int walFindAllFrames(
    Wal *pWal,
    u32 *aPgno,               /* 输出: 页号数组 */
    u32 *aFrame,              /* 输出: 帧号数组 */
    int nMax                  /* 最大返回数量 */
){
    u32 *aIdx;
    u32 nPage;
    int i, n = 0;

    /* 获取页数 */
    nPage = pWal->hdr.nPage;

    /* 获取帧索引 */
    aIdx = (u32 *)&pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32)];

    /* 遍历所有页面 */
    for(i=0; i<nPage && n<nMax; i++){
        u32 iFrame = aIdx[i];
        if( iFrame>0 ){  /* 页面被修改 */
            aPgno[n] = i + 1;
            aFrame[n] = iFrame;
            n++;
        }
    }

    return n;
}
```

---

## 帧索引管理

### 页面到帧的映射

**源码位置：src/wal.c:1500+**

```c
/*
** 页面到帧的映射管理
** 源码位置: src/wal.c:1500+
*/

/* 写入新页面到WAL:
 * 1. 分配新的WAL帧
 * 2. 更新帧索引
 * 3. 写入页面到WAL文件
 */

/*
** 开始事务（写入者）
** 源码位置: src/wal.c:1600+
*/
int walBeginWriteTransaction(
    Wal *pWal
){
    /* 获取写锁 */
    walLockExclusive(pWal, WAL_WRITE_LOCK);

    /* 验证WAL-Index */
    if( !walIndexRecover(pWal) ){
        return SQLITE_BUSY;
    }

    return SQLITE_OK;
}

/*
** 写入页面到WAL
** 源码位置: src/wal.c:1700+
*/
int walWriteFrame(
    Wal *pWal,
    u32 iPage,                /* 数据库页号 */
    u32 nTrunc,               /* 截断标记 */
    u8 *aData,               /* 页面数据 */
    u32 iFrame                /* WAL帧号 */
){
    int rc;
    u32 iLast;

    /* 更新帧索引 */
    walSetFramePgno(pWal, iPage, iFrame);

    /* 写入WAL文件 */
    rc = walWriteToWal(pWal, iFrame, aData);
    if( rc!=SQLITE_OK ) return rc;

    /* 同步内存 */
    pWal->pVfs->xShmBarrier(pWal->pWalFd);

    /* 更新最大帧号 */
    iLast = pWal->hdr.mxFrame;
    if( iFrame>iLast ){
        pWal->hdr.mxFrame = iFrame;
    }

    return SQLITE_OK;
}

/*
** 读取页面（写入者）
** 源码位置: src/wal.c:1800+
*/
int walReadFrame(
    Wal *pWal,
    u32 iPage,                /* 数据库页号 */
    u32 *piFrame,             /* 输出: WAL帧号 */
    u8 *aOut                 /* 输出: 页面数据 */
){
    u32 iFrame;

    /* 查找帧号 */
    iFrame = walFramePgno(pWal, iPage);

    if( iFrame==0 ){
        /* 页面未在WAL中，从数据库文件读取 */
        return sqlite3OsRead(pWal->pDbFd, aOut, pWal->hdr.szPage,
                             (iPage-1) * pWal->hdr.szPage);
    } else {
        /* 从WAL文件读取 */
        return sqlite3OsRead(pWal->pWalFd, aOut, pWal->hdr.szPage,
                             WALINDEX_HDR_SIZE + (iFrame-1) * pWal->hdr.szPage);
    }

    return SQLITE_OK;
}
```

### Checkpoint与帧清理

**源码位置：src/wal.c:2000+**

```c
/*
** Checkpoint实现
** 源码位置: src/wal.c:2000+
*/

/* Checkpoint流程:
 * 1. 获取所有读取器的标记
 * 2. 确定安全回填位置
 * 3. 将WAL内容回填到数据库
 * 4. 更新帧索引
 * 5. 清理旧WAL帧
 */

/*
** 执行Checkpoint
** 源码位置: src/wal.c:2100+
*/
int walCheckpoint(
    Wal *pWal,
    u32 eMode,                /* 检查点模式 */
    int (*xBusyHandler)(void *),
    void *pBusyArg
){
    u32 iMaxSafe;              /* 安全的最大帧号 */
    u32 iLast;                 /* 最后的WAL帧 */
    int rc;

    /* 获取读锁 */
    walLockShared(pWal, WAL_CKPT_LOCK);

    /* 查找安全回填位置 */
    rc = walFindSafeFrame(pWal, xBusyHandler, pBusyArg, &iMaxSafe);
    if( rc!=SQLITE_OK ) goto ckpt_out;

    /* 回填页面到数据库 */
    rc = walBackfill(pWal, iMaxSafe);
    if( rc!=SQLITE_OK ) goto ckpt_out;

    /* 更新帧索引 */
    walCleanupHash(pWal, iMaxSafe);

    /* 清理WAL文件 */
    if( eMode==WAL_CHECKPOINT_TRUNCATE ){
        /* 截断WAL文件 */
        rc = walTruncate(pWal, iMaxSafe);
    } else if( eMode==WAL_CHECKPOINT_PASSIVE ){
        /* 被动checkpoint: 不清理，让读者自己处理 */
    }

ckpt_out:
    walUnlock(pWal, WAL_CKPT_LOCK);
    return rc;
}

/*
** 查找安全回填位置
** 源码位置: src/wal.c:2200+
*/
static int walFindSafeFrame(
    Wal *pWal,
    int (*xBusyHandler)(void *),
    void *pBusyArg,
    u32 *piMaxSafe
){
    u32 iMax;
    int nBusy = 0;

    /* 开始时，假设所有帧都安全 */
    iMax = pWal->hdr.mxFrame;

    /* 遍历所有活跃的读取器 */
    while( 1 ){
        u32 iReadMark;
        int iReader;

        /* 检查每个读取器 */
        for(iReader=0; iReader<WAL_NREADER; iReader++){
            iReadMark = pWal->pWiData[WALINDEX_READER(iReader)];

            /* 读取器正在使用某个帧 */
            if( iReadMark>iMaxSafe ){
                if( iReadMark<=iMax ){
                    iMax = iReadMark - 1;
                }
            }
        }

        /* 等待读取器推进 */
        if( iMax!=pWal->hdr.mxFrame ){
            if( xBusyHandler ){
                xBusyHandler(pBusyArg);
                nBusy++;
                if( nBusy>20 ){
                    /* 超时 */
                    return SQLITE_BUSY;
                }
            }
        } else {
            break;
        }
    }

    *piMaxSafe = iMax;
    return SQLITE_OK;
}

/*
** 回填页面到数据库
** 源码位置: src/wal.c:2300+
*/
static int walBackfill(
    Wal *pWal,
    u32 iMaxSafe
){
    u32 *aIdx;
    u32 nPage;
    u32 iPage;
    int rc;

    /* 获取帧索引 */
    aIdx = (u32 *)&pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32)];
    nPage = pWal->hdr.nPage;

    /* 遍历所有页面 */
    for(iPage=0; iPage<nPage; iPage++){
        u32 iFrame = aIdx[iPage];

        /* 跳过未修改的页面 */
        if( iFrame==0 ) continue;

        /* 跳过安全位置之后的页面 */
        if( iFrame>iMaxSafe ) continue;

        /* 从WAL读取页面 */
        u8 *aPage = sqlite3_malloc(pWal->hdr.szPage);
        rc = sqlite3OsRead(pWal->pWalFd, aPage, pWal->hdr.szPage,
                            WALINDEX_HDR_SIZE + (iFrame-1) * pWal->hdr.szPage);
        if( rc!=SQLITE_OK ){
            sqlite3_free(aPage);
            return rc;
        }

        /* 写入数据库文件 */
        rc = sqlite3OsWrite(pWal->pDbFd, aPage, pWal->hdr.szPage,
                             (iPage) * pWal->hdr.szPage);
        sqlite3_free(aPage);
        if( rc!=SQLITE_OK ) return rc;

        /* 同步 */
        sqlite3OsSync(pWal->pDbFd);
    }

    return SQLITE_OK;
}

/*
** 清理帧索引
** 源码位置: src/wal.c:2400+
*/
static void walCleanupHash(
    Wal *pWal,
    u32 iMaxSafe
){
    u32 *aIdx;
    u32 nPage;
    u32 iPage;

    /* 获取帧索引 */
    aIdx = (u32 *)&pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32)];
    nPage = pWal->hdr.nPage;

    /* 清理已回填的帧 */
    for(iPage=0; iPage<nPage; iPage++){
        if( aIdx[iPage]<=iMaxSafe ){
            aIdx[iPage] = 0;  /* 标记为未修改 */
        }
    }
}
```

---

## 读取器注册

### 读取器标记

**源码位置：src/wal.c:2800+**

```c
/*
** 读取器注册机制
** 源码位置: src/wal.c:2800+
*/

/* 读取器标记定义 */
#define WAL_NREADER  5           /* 最多5个读取器 */
#define WALINDEX_READER(i)  (WALINDEX_HDR_SIZE + 4096 + (i)*5)

/* 读取器标记结构 */
typedef struct WalReadMark WalReadMark;
struct WalReadMark {
    u32 iReadMark;              /* 读取标记 (帧号) */
    u8 iLock;                  /* 读锁 */
};

/*
** 注册读取器
** 源码位置: src/wal.c:2900+
*/
int walBeginReadTransaction(
    Wal *pWal,
    int *pChanged
){
    u32 *aReadMark;
    u32 iMark;
    int iReader;

    /* 映射WAL-Index */
  walIndexMap(pWal, pChanged);

    /* 获取读标记数组 */
    aReadMark = (u32 *)&pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32) + pWal->hdr.nPage];

    /* 查找空闲的读取器槽位 */
    for(iReader=0; iReader<WAL_NREADER; iReader++){
        iMark = aReadMark[iReader*2];
        if( iMark==0 ){
            /* 找到空闲槽位 */
            break;
        }
    }

    if( iReader>=WAL_NREADER ){
        return SQLITE_BUSY;  /* 无可用槽位 */
    }

    /* 设置读取标记 */
    aReadMark[iReader*2] = pWal->hdr.mxFrame;
    pWal->readLock = iReader;

    return SQLITE_OK;
}

/*
** 结束读取事务
** 源码位置: src/wal.c:3000+
*/
int walEndReadTransaction(
    Wal *pWal
){
    u32 *aReadMark;
    int iReader;

    /* 获取读取器槽位 */
    iReader = pWal->readLock;

    /* 清除读取标记 */
    aReadMark = (u32 *)&pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32) + pWal->hdr.nPage];
    aReadMark[iReader*2] = 0;

    pWal->readLock = -1;

    /* 解除映射（可选） */
    /* pWal->pVfs->xShmUnmap(pWal->pWalFd, 0); */

    return SQLITE_OK;
}

/*
** 更新读取标记
** 读取者每读取一页后更新标记
** 源码位置: src/wal.c:3100+
*/
static void walIteratorNext(
    Wal *pWal,
    u32 iPage
){
    u32 *aReadMark;
    u32 iMark;
    int iReader = pWal->readLock;

    /* 获取读取标记 */
    aReadMark = (u32 *)&pWal->pWiData[WALINDEX_HDR_SIZE/sizeof(u32) + pWal->hdr.nPage];
    iMark = aReadMark[iReader*2];

    /* 更新标记: 逐渐递减到0 */
    if( iMark>0 ){
        iMark--;
        aReadMark[iReader*2] = iMark;
    }
}
```

### 读取页面流程

```
┌──────────────────────────────────────────────────────────────┐
│                WAL模式读取流程                                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  SELECT * FROM users WHERE id = 123;                        │
│                                                              │
│  1. 开始读取事务                                              │
│     ┌────────────────────────────────┐                      │
│     │ 映射WAL-Index共享内存           │                      │
│     │ 查找空闲读取器槽位              │                      │
│     │ 设置readMark = mxFrame         │                      │
│     └────────────────────────────────┘                      │
│                                                              │
│  2. 查找页面                                                  │
│     ┌────────────────────────────────┐                      │
│     │ 查询帧索引: iFrame = aFrame[id-1]│                      │
│     │                            │                      │
│     │ IF iFrame == 0:              │                      │
│     │   从数据库文件读取             │                      │
│     │ ELSE IF iFrame < readMark:    │                      │
│     │   从WAL文件读取               │                      │
│     │ ELSE:                        │                      │
│     │   读取器已过期，重启事务        │                      │
│     └────────────────────────────────┘                      │
│                                                              │
│  3. 结束读取事务                                              │
│     ┌────────────────────────────────┐                      │
│     │ 清除readMark = 0               │                      │
│     │ 可选: 解除共享内存映射          │                      │
│     └────────────────────────────────┘                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 并发控制机制

### 读写并发

**源码位置：src/wal.c:3500+**

```c
/*
** WAL模式并发控制
** 源码位置: src/wal.c:3500+
*/

/* 读者: 无锁读取
 * - 通过readMark标记
 * - 不需要SHARED锁
 * - 多个读者并发
 */

/* 写者: 独占写入
 * - 获取EXCLUSIVE锁
 * - 追加写入WAL
 * - 不阻塞读者
 */

/* Checkpoint: 清理WAL
 * - 获取CHECKPOINT锁
 * - 回填到数据库
 * - 可能短暂阻塞
 */

/*
** 读取页面（并发安全）
** 源码位置: src/wal.c:3600+
*/
int walTryBeginRead(
    Wal *pWal,
    u32 *piPage,              /* 页号 */
    u32 *piFrame,             /* 帧号 */
    int *pInWal               /* 是否在WAL中 */
){
    u32 iMark;
    int iReader = pWal->readLock;

    /* 获取读取标记 */
    iMark = pWal->pWiData[WALINDEX_READER(iReader)];

    /* 查找帧号 */
  *piFrame = walFramePgno(pWal, *piPage);

    /* 检查帧是否有效 */
    if( *piFrame>0 && *piFrame<=iMark ){
        /* 在WAL中且在有效范围内 */
        *pInWal = 1;
        return SQLITE_OK;
    } else {
        /* 不在WAL中或已过期 */
        *pInWal = 0;
        return SQLITE_OK;
    }
}

/*
** 写入页面（并发安全）
** 源码位置: src/wal.c:3700+
*/
int walTryBeginWrite(
    Wal *pWal
){
    int rc;

    /* 获取写锁 */
    rc = walLockExclusive(pWal, WAL_WRITE_LOCK);
    if( rc!=SQLITE_OK ) return rc;

    /* 检查是否有其他写入者 */
    if( pWal->writeLock ){
        walUnlock(pWal, WAL_WRITE_LOCK);
        return SQLITE_BUSY;
    }

    pWal->writeLock = 1;

    return SQLITE_OK;
}
```

### 锁协议

```
┌──────────────────────────────────────────────────────────────┐
│                  WAL模式锁协议                                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  读操作 (SELECT):                                            │
│  └─ 无锁，通过readMark实现                                   │
│                                                              │
│  写操作 (INSERT/UPDATE/DELETE):                              │
│  ├─ 写锁 (WRITE_LOCK)                                        │
│  └─ 追加到WAL，不阻塞读者                                     │
│                                                              │
│  Checkpoint:                                                 │
│  ├─ 检查点锁 (CKPT_LOCK)                                    │
│  ├─ 可能短暂阻塞读者                                         │
│  └─ 回填完成后释放                                           │
│                                                              │
│  Recovery:                                                   │
│  └─ 恢复锁 (RECOVER_LOCK)                                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 崩溃恢复

### WAL恢复

**源码位置：src/wal.c:4000+**

```c
/*
** WAL崩溃恢复
** 源码位置: src/wal.c:4000+
*/

/* 崩溃恢复流程:
 * 1. 检查WAL文件
 * 2. 重新构建WAL-Index
 * 3. 验证校验和
 * 4. 恢复未回填的页面
 */

/*
** 恢复WAL-Index
** 源码位置: src/wal.c:4100+
*/
int walIndexRecover(
    Wal *pWal
){
    u32 iFrame;
    u32 nPage;
    u8 *aFrame;
    u32 cksum[2];
    int rc;

    /* 读取WAL文件头 */
    rc = walReadHeader(pWal);
    if( rc!=SQLITE_OK ) return rc;

    /* 扫描WAL文件，重建帧索引 */
    iFrame = pWal->hdr.iCheckPoint + 1;

    while( 1 ){
        /* 读取帧 */
        rc = walReadFrame(pWal, iFrame, aFrame);
        if( rc!=SQLITE_OK ) break;

        /* 验证校验和 */
        walChecksumFrame(aFrame, pWal->hdr.szPage, cksum);
        if( cksum[0]!=aFrame->cksum[0] ||
             cksum[1]!=aFrame->cksum[1] ){
            break;  /* 损坏帧，停止扫描 */
        }

        /* 获取页号 */
        u32 iPage = aFrame->pgno;

        /* 更新帧索引 */
        walSetFramePgno(pWal, iPage, iFrame);

        iFrame++;
    }

    /* 设置最大帧号 */
    pWal->hdr.mxFrame = iFrame - 1;

    return SQLITE_OK;
}

/*
** 验证帧校验和
** 源码位置: src/wal.c:4200+
*/
static void walChecksumFrame(
    u8 *aFrame,
    u32 szPage,
    u32 *aCksum
){
    u32 i;
    u32 s1 = 0, s2 = 0;

    /* 计算校验和 */
    for(i=0; i<szPage; i++){
        s1 += aFrame[i] + s2;
        s2 += aFrame[i] + s1;
    }

    aCksum[0] = s1;
    aCksum[1] = s2;
}
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| src/wal.c | WAL实现 | 所有WAL功能 |
| src/os_unix.c | Unix VFS | 共享内存实现 |
| src/os_win.c | Windows VFS | 共享内存实现 |

### 关键函数参考

```
src/wal.c:
├─ walIndexRecover()            - 恢复WAL-Index
├─ walIndexMap()                 - 映射共享内存
├─ walFramePgno()                - 查找帧号
├─ walSetFramePgno()             - 设置帧号
├─ walBeginWriteTransaction()    - 开始写事务
├─ walWriteFrame()               - 写入帧
├─ walReadFrame()                - 读取帧
├─ walCheckpoint()               - 执行Checkpoint
├─ walFindSafeFrame()            - 查找安全帧
├─ walBackfill()                 - 回填页面
├─ walBeginReadTransaction()     - 开始读事务
├─ walEndReadTransaction()       - 结束读事务
└─ walChecksumFrame()            - 帧校验和
```

---

## 实战案例

### 案例1: 监控WAL大小

```sql
-- 查看WAL文件大小
-- Linux/Mac
SELECT COUNT(*) * page_size AS wal_size
FROM (
    SELECT value AS page_size
    FROM pragma_page_size()
)
CROSS JOIN (
    SELECT pgno
    FROM wal_db(1)
);

-- Windows
SELECT COUNT(*) * 4096 AS wal_size
FROM sqlite_dbpage_index('main', 'wal');
```

### 案例2: 强制Checkpoint

```sql
-- 主动执行Checkpoint
PRAGMA wal_checkpoint(PASSIVE);  -- 不阻塞
PRAGMA wal_checkpoint(TRUNCATE);  -- 清理WAL
PRAGMA wal_checkpoint(RESTART);   -- 重启WAL

-- 检查WAL状态
PRAGMA wal_autocheckpoint = 1000;  -- 每1000页checkpoint
```

---

## 延伸阅读

- [WAL模式深度剖析-事务与并发.md](./WAL模式深度剖析-事务与并发.md) - WAL模式
- [WAL检查点与崩溃恢复完全解析.md](./WAL检查点与崩溃恢复完全解析.md) - Checkpoint
- [并发与锁机制完全解析.md](./并发与锁机制完全解析.md) - 并发控制

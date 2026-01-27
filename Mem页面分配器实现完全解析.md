# Mem页面分配器实现完全解析

> 深入理解SQLite的Mem页面分配器、Lookaside缓存和内存池管理机制

---

## 目录

1. [Mem分配器概述](#mem分配器概述)
2. [Lookaside缓存](#lookaside缓存)
3. [页面缓存分配](#页面缓存分配)
4. [Scratch内存池](#scratch内存池)
5. [内存统计与调试](#内存统计与调试)
6. [性能优化技巧](#性能优化技巧)
7. [源码位置参考](#源码位置参考)

---

## Mem分配器概述

### SQLite内存管理架构

```
┌──────────────────────────────────────────────────────────────┐
│               SQLite内存管理架构                                │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  应用层分配                                                   │
│  ┌────────────────────────────────┐                         │
│  │ sqlite3_malloc()               │  ← 低频大块分配        │
│  │ sqlite3_malloc64()             │                         │
│  └────────────────────────────────┘                         │
│              ↓                                               │
│  ┌────────────────────────────────┐                         │
│  │ 分配器选择层                    │                         │
│  │ ├─ Lookaside (128B以下)         │ ← 小对象快速分配        │
│  │ ├─ Heap (大块内存)              │                         │
│  │ └─ Stack (某些特定场景)         │                         │
│  └────────────────────────────────┘                         │
│              ↓                                               │
│  ┌────────────────────────────────┐                         │
│  │ 内存池系统                      │                         │
│  │ ├─ PageCache (页面池)            │  ← 页面复用           │
│  │ ├─ Scratch (临时内存)            │  ← 临时分配           │
│  │ └─ Malloc (系统分配器)          │                         │
│  └────────────────────────────────┘                         │
│              ↓                                               │
│  ┌────────────────────────────────┐                         │
│  │ 系统malloc/free                │                         │
│  └────────────────────────────────┘                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Mem分配器类型

**源码位置：src/mem1.c, src/mem2.c, src/mem5.c**

```c
/*
** Mem分配器接口
** 源码位置: src/global.c
*/

/* 内存分配器类型 */
#define SQLITE_MEMALLOC    0  /* 系统malloc */
#define SQLITE_MEMLOOKASIDE 1  /* Lookaside */
#define SQLITE_MEM5        5  /* 自定义分配器 */

/* 当前使用的分配器 */
#if SQLITE_SYSTEM_MALLOC
  #define SQLITE_DEFAULT_MEMLOOKASIDE 0
#elif SQLITE_LOOKASIDE_MALLOC
  #define SQLITE_DEFAULT_MEMLOOKASIDE 1
#else
  #define SQLITE_DEFAULT_MEMLOOKASIDE 2
#endif

/*
** 内存分配函数
** 源码位置: src/mem1.c, mem2.c, mem5.c
*/
void *sqlite3Malloc(u64 n);
void *sqlite3MallocZero(u64 n);
void *sqlite3Realloc(void *pOld, u64 n);
void sqlite3Free(void *p);
```

---

## Lookaside缓存

### Lookaside概述

Lookaside缓存是SQLite针对小对象分配的优化机制，为固定大小的分配请求提供极快速的内存分配。

```
┌──────────────────────────────────────────────────────────────┐
│                 Lookaside缓存架构                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  每个数据库连接有独立的Lookaside缓存                            │
│                                                              │
│  ┌─────────────────────────────────────┐                     │
│  │ Lookaside Slot (每个slot固定大小)     │                     │
│  │ ┌──────┐ ┌──────┐ ┌──────┐         │                     │
│  │ │Slot1│ │Slot2│ │Slot3│ ...      │                     │
│  │ │128B │ │128B │ │128B │         │                     │
│  │ └──────┘ └──────┘ └──────┘         │                     │
│  └─────────────────────────────────────┘                     │
│                                                              │
│  分配策略:                                                    │
│  1. 尝试从Lookaside分配                                       │
│  2. 如果缓存未命中 → 使用Heap                               │
│  3. 释放时放回Lookaside（不归还系统）                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Lookaside数据结构

**源码位置：src/sqliteInt.h**

```c
/*
** Lookaside缓存结构
** 源码位置: src/sqliteInt.h:3000+
*/

/* Lookaside配置 */
#ifndef SQLITE_LOOKASIDE_SLOT_SIZE
#define SQLITE_LOOKASIDE_SLOT_SIZE 128  /* 默认slot大小 */
#endif

#ifndef SQLITE_LOOKASIDE_INITIAL
#define SQLITE_LOOKASIDE_INITIAL 500   /* 初始slot数量 */
#endif

/* Lookaside分配器 */
typedef struct LookasideSlot LookasideSlot;
struct LookasideSlot {
    LookasideSlot *pNext;         /* 下一个空闲slot */
};

typedef struct Lookaside Lookaside;
struct Lookaside {
    int sz;                      /* slot大小 */
    u32 nSlot;                   /* 总slot数 */
    u32 nReserve;                 /* 保留slot数（不释放） */
    LookasideSlot *pFree;          /* 空闲slot链表 */
    u32 aStat[3];                 /* 统计信息 */
#define LOOKASIDE_STAT_HIT   0     /* 缓存命中 */
#define LOOKASIDE_STAT_MISS  1     /* 缓存未命中 */
#define LOOKASIDE_STAT_FREE  2     /* 释放次数 */
    LookasideSlot *pTrue;         /* 真实内存 */
    LookasideSlot slot0;          /* 第一个slot（内嵌） */
};
```

### Lookaside实现

**源码位置：src/mem2.c:200+**

```c
/*
** Lookaside分配实现
** 源码位置: src/mem2.c:200+
*/
void *sqlite3MemMalloc(
    sqlite3 *db,
    int nByte
){
    Lookaside *pLookaside;
    LookasideSlot *pSlot;
    void *p;

    /* 检查是否启用Lookaside */
    pLookaside = db->lookaside;
    if( pLookaside==0 ) goto heap_alloc;

    /* 检查大小是否匹配 */
    if( nByte>pLookaside->sz ) goto heap_alloc;

    /* 尝试从空闲链表分配 */
    pSlot = pLookaside->pFree;
    if( pSlot ){
        /* 从空闲链表移除 */
        pLookaside->pFree = pSlot->pNext;
        pLookaside->aStat[LOOKASIDE_STAT_HIT]++;
        return (void *)pSlot;
    }

    /* 缓存未命中，扩展缓存 */
    if( pLookaside->nSlot < pLookaside->nReserve ){
        /* 还可以扩展 */
        u32 nNew = pLookaside->nSlot + 1;
        int szNew = nNew * pLookaside->sz;

        /* 扩展缓存 */
        p = sqlite3MallocRaw(szNew);
        if( p==0 ) return 0;

        /* 初始化新slot */
        pSlot = (LookasideSlot *)p;

        /* 添加到空闲链表 */
        for(int i=pLookaside->nSlot; i<nNew-1; i++){
            pSlot[i].pNext = &pSlot[i+1];
        }
        pSlot[nNew-1].pNext = 0;

        pLookaside->nSlot = nNew;
        pLookaside->pFree = pSlot;

        /* 使用第一个新slot */
        pLookaside->aStat[LOOKASIDE_STAT_MISS]++;
        return (void *)pSlot;
    }

heap_alloc:
    /* 使用系统分配器 */
    return sqlite3MallocRaw(nByte);
}

/*
** Lookaside释放
** 源码位置: src/mem2.c:300+
*/
void sqlite3MemFree(
    sqlite3 *db,
    void *pOld
){
    Lookaside *pLookaside;
    LookasideSlot *pSlot;

    pLookaside = db->lookaside;
    if( pLookaside==0 ){
        sqlite3MallocRawFree(pOld);
        return;
    }

    /* 检查是否是Lookaside内存 */
    pSlot = (LookasideSlot *)pOld;

    /* 检查是否在有效范围内 */
    if( (u8 *)pSlot < (u8 *)pLookaside->pTrue ||
         (u8 *)pSlot >= (u8 *)pLookaside->pTrue +
                              pLookaside->nSlot * pLookaside->sz) ){
        /* 不是Lookaside内存 */
        sqlite3MallocRawFree(pOld);
        return;
    }

    /* 放回空闲链表 */
    pSlot->pNext = pLookaside->pFree;
    pLookaside->pFree = pSlot;
    pLookaside->aStat[LOOKASIDE_STAT_FREE]++;
}
```

### Lookaside配置

```sql
-- 查询当前Lookaside配置
PRAGMA lookaside_size;
-- 返回默认slot大小(字节)和初始slot数量

-- 设置Lookaside大小
PRAGMA lookaside_size = 512;  -- slot大小
PRAGMA lookaside_size = -1200; -- 1200个slots

-- 查看Lookaside统计
-- 需要编译时启用SQLITE_DEBUG
SELECT * FROM sqlite_db_debug();

-- 运行时配置
sqlite3_config(SQLITE_CONFIG_LOOKASIDE, 1024);
```

---

## 页面缓存分配

### PageCache分配器

**源码位置：src/pcache1.c**

```c
/*
** PageCache分配器
** 源码位置: src/pcache1.c:1000+
*/

/* PCache1是PageCache的实现
 * 用于缓存数据库页面
 */

typedef struct PCache1 PCache1;
struct PCache1 {
    /* 全局配置 */
    u32 szPage;                  /* 页面大小 */
    u32 nMaxPage;                /* 最大页面数 */
    u32 nMinPage;                /* 最小页面数 */
    u32 nRefSum;                 /* 总引用计数 */

    /* 缓存状态 */
    int nPurgeable;              /* 可清除的页面数 */
    Pgno iMaxKey;                /* 最大键值 */

    /* 页面管理 */
    sqlite3_mutex *mutex;         /* 互斥锁 */
    PgHdr *pLruHead, *pLruTail;   /* LRU链表 */

    /* 统计 */
    u64 nRef;                    /* 引用计数 */
    u64 nMiss;                   /* 缓存未命中 */
    u64 nPage;                   /* 页面分配 */
};

/* 页面头部 */
typedef struct PgHdr PgHdr;
struct PgHdr {
    void *pData;                 /* 页面数据 */
    PgHdr *pLruNext;             /* LRU下一个 */
    PgHdr *pLruPrev;             /* LRU前一个 */
    int nRef;                    /* 引用计数 */
    Pgno pgno;                   /* 页号 */
    PCache1 *pCache;             /* 所属缓存 */
    unsigned char *pDirty;       /* 脏页标记 */
    /* ... */
};
```

### 页面分配流程

```
┌──────────────────────────────────────────────────────────────┐
│                  PageCache分配流程                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  请求: 读取页面N                                             │
│                                                              │
│  1. 查找PageCache                                          │
│     ┌────────────────────────────────────┐                │
│     │ HashTable查找 (pgno % nMaxPage)     │                │
│     ├─ 命中 → 返回页面                  │                │
│     └─ 未命中 → 继续                  │                │
│     └────────────────────────────────────┘                │
│                ↓                                               │
│  2. 检查是否达到最大限制                                        │
│     ┌────────────────────────────────────┐                │
│     │ if nCurrent >= nMaxPage:          │                │
│     │   LRU回收页面                    │                │
│     │   选择最少使用的页面              │                │
│     └────────────────────────────────────┘                │
│                ↓                                               │
│  3. 分配新页面                                                │
│     ┌────────────────────────────────────┐                │
│     │ malloc(szPage)                   │                │
│     │ 初始化PgHdr                     │                │
│     │ 插入HashTable                    │                │
│     │ 加入LRU链表                     │                │
│     └────────────────────────────────────┘                │
│                ↓                                               │
│  4. 返回页面                                                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### PageCache实现

**源码位置：src/pcache1.c:1500+**

```c
/*
** 分配页面（Pin页面）
** 源码位置: src/pcache1.c:1500+
*/
int sqlite3Pcache1Fetch(
    PCache1 *pCache,
    Pgno pgno,
    int createFlag,             /* 如果不存在是否创建 */
    PgHdr **ppPage
){
    PgHdr *pPage;
    int rc;

    /* 1. 查找缓存 */
    pPage = pcache1Lookup(pCache, pgno);
    if( pPage ){
        /* 缓存命中 */
        pPage->nRef++;
        return SQLITE_OK;
    }

    /* 2. 缓存未命中，需要分配 */
    /* 检查是否需要回收 */
    if( pCache->nRefSum >= pCache->nMaxPage ){
        rc = pcache1Purge(pCache);
        if( rc!=SQLITE_OK ) return rc;
    }

    /* 3. 分配新页面 */
    pPage = (PgHdr *)sqlite3Malloc(sizeof(PgHdr) + pCache->szPage);
    if( pPage==0 ) return SQLITE_NOMEM;

    /* 初始化页面 */
    memset(pPage, 0, sizeof(PgHdr));
    pPage->pData = (void *)&pPage[1];
    pPage->pgno = pgno;
    pPage->nRef = 1;
    pPage->pCache = pCache;

    /* 添加到缓存 */
    rc = pcache1Insert(pCache, pPage);
    if( rc!=SQLITE_OK ){
        sqlite3_free(pPage);
        return rc;
    }

    /* 4. 从磁盘读取（如果需要） */
    if( createFlag ){
        rc = sqlite3OsRead(pCache->pFd, pPage->pData,
                             pCache->szPage,
                             (pgno-1) * pCache->szPage);
        if( rc!=SQLITE_OK ){
            pcache1Free(pCache, pPage);
            return rc;
        }
    }

    *ppPage = pPage;
    return SQLITE_OK;
}

/*
** 释放页面（Unpin页面）
** 源码位置: src/pcache1.c:1600+
*/
void sqlite3Pcache1Release(
    PCache1 *pCache,
    PgHdr *pPage
){
    /* 减少引用计数 */
    pPage->nRef--;
    pCache->nRefSum--;

    /* 如果引用计数为0，可以回收 */
    if( pPage->nRef==0 ){
        /* 添加到LRU链表 */
        pcache1AddToLru(pCache, pPage);
    }
}

/*
** 回收页面
** 源码位置: src/pcache1.c:1700+
*/
int pcache1Purge(
    PCache1 *pCache
){
    PgHdr *pPage;
    int nPurged = 0;

    /* 从LRU链表尾部回收 */
    while( pCache->nPurgeable > pCache->nMinPage ){
        pPage = pCache->pLruTail;

        /* 从LRU链表移除 */
        pCache->pLruTail = pPage->pLruPrev;
        if( pCache->pLruTail ){
            pCache->pLruTail->pNext = 0;
        }

        /* 检查是否被引用 */
        if( pPage->nRef>0 ){
            /* 跳过被引用的页面 */
            continue;
        }

        /* 回写脏页 */
        if( pPage->pDirty ){
            sqlite3OsWrite(pCache->pFd, pPage->pData,
                             pCache->szPage,
                             (pPage->pgno-1) * pCache->szPage);
        }

        /* 释放页面 */
        sqlite3_free(pPage);
        nPurged++;
        pCache->nPurgeable--;
    }

    return SQLITE_OK;
}
```

---

## Scratch内存池

### Scratch概述

Scratch内存池用于临时、短生命周期的内存分配，如SQL编译过程中的临时数据。

**源码位置：src/mem1.c:1000+**

```c
/*
** Scratch内存池
**源码位置: src/mem1.c:1000+
*/

/* Scratch内存池 */
typedef struct ScratchFreeslot {
    struct ScratchFreeslot *pNext;  /* 下一个空闲块 */
    int nSize;                       /* 块大小 */
    u8 zSpace[1];                   /* 空间 */
} ScratchFreeslot;

typedef struct ScratchMem ScratchMem;
struct ScratchMem {
    sqlite3 *db;                 /* 数据库连接 */
    ScratchFreeslot *pFree;        /* 空闲块链表 */
    int nAlloc;                    /* 已分配字节数 */
    int nSlot;                     /* slot数量 */
    ScratchFreeslot aSlot[4];      /* 预分配slot */
};

/*
** 分配Scratch内存
** 源码位置: src/mem1.c:1100+
*/
void *scratchMalloc(
    ScratchMem *pScratch,
    int nByte
){
    ScratchFreeslot *pSlot;
    int i;

    /* 检查预分配slot */
    for(i=0; i<pScratch->nSlot; i++){
        pSlot = &pScratch->aSlot[i];
        if( pSlot->nSize>=nByte && !pSlot->pNext ){
            /* 使用此slot */
            pSlot->pNext = pSlot;  /* 标记为已使用 */
            return pSlot->zSpace;
        }
    }

    /* 从空闲链表查找 */
    pSlot = pScratch->pFree;
    while( pSlot ){
        if( pSlot->nSize>=nByte ){
            /* 找到合适的块 */
            pScratch->pFree = pSlot->pNext;
            return pSlot->zSpace;
        }
        pSlot = pSlot->pNext;
    }

    /* 没找到合适的块，分配新块 */
    return sqlite3MallocRaw(nByte);
}

/*
** 释放Scratch内存
** 源码位置: src/mem1.c:1200+
*/
void scratchFree(
    ScratchMem *pScratch,
    int nByte,
    void *p
){
    ScratchFreeslot *pSlot;

    /* 查找对应的slot */
    for(int i=0; i<pScratch->nSlot; i++){
        pSlot = &pScratch->aSlot[i];
        if( pSlot->zSpace==p ){
            /* 找到了，标记为空闲 */
            pSlot->pNext = pScratch->pFree;
            pScratch->pFree = pSlot;
            return;
        }
    }

    /* 不是预分配的slot，直接释放 */
    sqlite3MallocRawFree(p);
}
```

### Scratch内存生命周期

```
┌──────────────────────────────────────────────────────────────┐
│              Scratch内存生命周期                                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  用途: SQL编译过程中的临时数据                                  │
│                                                              │
│  开始: sqlite3ScratchMalloc()                               │
│   └─ 分配Scratch内存空间                                   │
│                                                              │
│  使用: VDBE编译、表达式解析、代码生成                           │
│   └─ 频繁的小块分配                                         │
│                                                              │
│  结束: sqlite3ScratchFree() 或 sqlite3ScratchReset()          │
│   └─ 清空Scratch内存池                                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 内存统计与调试

### 内存统计接口

**源码位置：src/mem1.c:2000+**

```c
/*
** 内存统计
** 源码位置: src/mem1.c:2000+
*/

/* 内存统计结构 */
typedef struct sqlite3_memstat sqlite3_memstat;
struct sqlite3_memstat {
    int nLookasideSlot;          /* Lookaside slot数量 */
    int nLookasideHit;           /* Lookaside命中次数 */
    int nLookasideMiss;          /* Lookaside未命中次数 */
    int nLookasideFree;          /* Lookaside释放次数 */
    int nPageCacheHit;           /* 页面缓存命中 */
    int nPageCacheMiss;          /* 页面缓存未命中 */
    int nPageCacheWrite;         /* 页面缓存写入 */
    int nPageCacheRead;           /* 页面缓存读取 */
    int nMalloc;                 /* malloc次数 */
    int nFree;                   /* free次数 */
    i64 nCurrent;                 /* 当前使用内存 */
    i64 nMax;                    /* 最大使用内存 */
};

/*
** 获取内存统计
** 源码位置: src/mem1.c:2100+
*/
int sqlite3_status64(
    sqlite3 *db,
    int op,
    sqlite3_int64 *pOut
){
    switch( op ){
        case SQLITE_STATUS_MEMORY_USED:
            *pOut = sqlite3_memory_used;
            break;

        case SQLITE_STATUS_MALLOC_SIZE:
            *pOut = sqlite3_memory_highwater;
            break;

        case SQLITE_STATUS_MALLOC_COUNT:
            *pOut = sqlite3_malloc_count;
            break;

        case SQLITE_STATUS_PAGECACHE_USED:
            *pOut = pPageCache->nRefSum * pPageCache->szPage;
            break;

        default:
            return SQLITE_ERROR;
    }

    return SQLITE_OK;
}
```

### 内存调试

```sql
-- 查看内存使用情况
SELECT * FROM pragma_database_list;

-- 启用内存统计（需要编译时启用）
PRAGMA stats;
```

### 内存泄漏检测

**源码位置：src/mem1.c:2200+**

```c
/*
** 内存泄漏检测
** 源码位置: src/mem1.c:2200+
*/

/* 编译时启用: -DSQLITE_MEMDEBUG */
#ifdef SQLITE_MEMDEBUG

/* 内存分配跟踪 */
typedef struct MemBlock MemBlock;
struct MemBlock {
    void *p;                    /* 内存指针 */
    u32 nByte;                 /* 大小 */
    int nLine;                  /* 分配行号 */
    const char *zFile;           /* 文件名 */
    MemBlock *pNext;             /* 下一个块 */
};

MemBlock *pMemBlockList = 0;

/*
** 记录分配
*/
void *sqlite3MemMallocTrack(
    u32 nByte,
    int nLine,
    const char *zFile
){
    void *p = malloc(nByte);

    /* 添加到跟踪列表 */
    MemBlock *pBlock = malloc(sizeof(MemBlock));
    pBlock->p = p;
    pBlock->nByte = nByte;
    pBlock->nLine = nLine;
    pBlock->zFile = zFile;
    pBlock->pNext = pMemBlockList;
    pMemBlockList = pBlock;

    return p;
}

/*
** 记录释放
*/
void sqlite3MemFreeTrack(
    void *p,
    int nLine,
    const char *zFile
){
    MemBlock *pPrev, *pBlock;

    /* 从跟踪列表移除 */
    pPrev = 0;
    for(pBlock=pMemBlockList; pBlock; pBlock=pBlock->pNext){
        if( pBlock->p==p ){
            if( pPrev ){
                pPrev->pNext = pBlock->pNext;
            } else {
                pMemBlockList = pBlock->pNext;
            }
            free(pBlock);
            return;
        }
        pPrev = pBlock;
    }

    /* 未找到，报告泄漏 */
    fprintf(stderr, "Leak: %p at %s:%d\n", p, zFile, nLine);
}

/* 检查泄漏 */
void sqlite3MemCheckLeak(void){
    MemBlock *pBlock;
    int nLeak = 0;

    for(pBlock=pMemBlockList; pBlock; pBlock=pBlock->pNext){
        fprintf(stderr, "Leak: %p, %u bytes at %s:%d\n",
                pBlock->p, pBlock->nByte,
                pBlock->zFile, pBlock->nLine);
        nLeak++;
    }

    if( nLeak>0 ){
        fprintf(stderr, "Total leaks: %d\n", nLeak);
    }
}

#endif /* SQLITE_MEMDEBUG */
```

---

## 性能优化技巧

### 优化1: 调整Lookaside大小

```sql
-- 增大Lookaside缓存（减少系统malloc调用）
PRAGMA lookaside_size = 2048;  -- 2KB slots

-- 查看效果
SELECT name, value
FROM pragma_database_list;
```

### 优化2: 页面缓存大小

```sql
-- 设置页面缓存大小（单位：KB，默认-2MB）
PRAGMA cache_size = -20000;  -- 20MB

-- 查看缓存命中率
SELECT * FROM pragma_cache_stats;
```

### 优化3: 内存池复用

```c
/* 使用内存池避免频繁分配 */

/* 不好: 每次分配 */
for(i=0; i<1000; i++){
    char *p = sqlite3_malloc(1024);
    /* 使用p */
    sqlite3_free(p);
}

/* 更好: 分配一次，复用 */
char *p = sqlite3_malloc(1024);
for(i=0; i<1000; i++){
    /* 复用p */
}
sqlite3_free(p);
```

### 优化4: 固定大小分配

```c
/* 使用固定大小的Lookaside */
-- 编译时配置
#define SQLITE_LOOKASIDE_SLOT_SIZE 256

/* 确保分配大小匹配slot大小 */
sqlite3_malloc(256);  /* 快速 */
sqlite3_malloc(257);  /* 走heap，较慢 */
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| src/mem1.c | 基础分配器 | sqlite3Malloc |
| src/mem2.c | Lookaside | Lookaside分配 |
| src/mem5.c | 自定义分配器 | 所有分配函数 |
| src/pcache1.c | PageCache | 页面缓存 |
| src/global.c | 全局配置 | 内存配置 |

### 关键函数参考

```
src/mem1.c:
├─ sqlite3Malloc()                - 分配内存
├─ sqlite3Realloc()              - 重新分配
└─ sqlite3Free()                 - 释放内存

src/mem2.c:
├─ sqlite3MemMalloc()            - Lookaside分配
├─ sqlite3MemFree()              - Lookaside释放
└─ sqlite3MemSize()              - 获取大小

src/pcache1.c:
├─ sqlite3Pcache1Fetch()         - 获取页面
├─ sqlite3Pcache1Release()       - 释放页面
└─ pcache1Purge()                - 回收页面
```

---

## 实战案例

### 案例1: 内存优化

```sql
-- 查看当前内存使用
SELECT memory_used, memory_highwater
FROM pragma_database_list;

-- 优化Lookaside
PRAGMA lookaside_size = 1024;  -- 调整为合适大小

-- 优化页面缓存
PRAGMA cache_size = -10000;  -- 10MB
```

### 案例2: 泄漏检测

```c
// 编译时启用泄漏检测
gcc -DSQLITE_MEMDEBUG sqlite3.c

// 运行程序
./my_app

// 程序退出时自动报告泄漏
// Leak: 0x123456, 1024 bytes at main.c:234
```

### 案例3: 内存分析

```c
// 添加内存统计
sqlite3_int64 used;
sqlite3_status64(db, SQLITE_STATUS_MEMORY_USED, &used);
printf("Memory used: %lld bytes\n", used);
```

---

## 延伸阅读

- [内存分配子系统完全解析.md](./内存分配子系统完全解析.md) - 分配器详情
- [页面缓存系统深度剖析.md](./页面缓存系统深度剖析.md) - PageCache详情
- [内存管理与缓存优化完全指南.md](./内存管理与缓存优化完全指南.md) - 内存优化

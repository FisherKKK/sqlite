# WAL模式深度剖析 - 事务与并发

> 📝 Write-Ahead Logging完整实现解析

---

## 📖 目录

- [WAL原理与设计](#wal原理与设计)
- [WAL文件格式](#wal文件格式)
- [写入流程](#写入流程)
- [读取流程](#读取流程)
- [Checkpoint机制](#checkpoint机制)
- [锁协议](#锁协议)
- [恢复机制](#恢复机制)
- [性能优化](#性能优化)
- [实战案例](#实战案例)

---

## WAL原理与设计

### 为什么需要WAL？

**传统Rollback Journal的问题**：

```
问题1：读者与写者互斥
┌──────────────────────────────────────────┐
│  Reader:  ──→                            │
│                ←─[共享锁冲突]──          │
│  Writer:        ──→ [需要独占锁]          │
└──────────────────────────────────────────┘
结果：读写不能并发

问题2：写入性能受限
┌──────────────────────────────────────────┐
│  修改页面 → 写Journal → fsync()          │
│               (同步阻塞)                  │
│  写数据库 → fsync()                       │
│               (再次同步)                  │
└──────────────────────────────────────────┘
结果：每个事务需要2次fsync

问题3：磁盘随机写入
┌──────────────────────────────────────────┐
│  Journal: 顺序写                         │
│  Database: 随机写 (各页面位置不连续)       │
└──────────────────────────────────────────┘
结果：机械硬盘性能差
```

**WAL的解决方案**：

```
WAL (Write-Ahead Logging)

核心思想：
┌──────────────────────────────────────────┐
│  1. 所有修改先写入WAL（顺序追加）         │
│  2. 读者可以从WAL读取（无锁并发）         │
│  3. Checkpoint时批量写入数据库           │
└──────────────────────────────────────────┘

文件布局：
┌──────────────────────────────────────────┐
│  ┌────────┐  ┌──────────────┐           │
│  │Database│  │     WAL      │           │
│  │ File   │  │    File      │           │
│  └────────┘  └──────────────┘           │
│      ↓             ↓                     │
│   原始数据      修改日志                 │
│   (只读)      (顺序追加)                 │
└──────────────────────────────────────────┘
```

### WAL vs Journal对比

**源码**: `src/pager.c:100-200` (注释)

| 特性 | Rollback Journal | WAL |
|------|------------------|-----|
| 并发读 | ❌ 写时阻塞 | ✅ 完全并发 |
| 写性能 | 2次fsync/事务 | 1次fsync/事务 |
| 写模式 | 随机写 | 顺序写 |
| 崩溃恢复 | 需要回放 | 需要回放 |
| 磁盘空间 | 事务大小 | 持续增长 |
| Checkpoint | 不需要 | 必须 |

---

## WAL文件格式

### 文件结构

**源码**: `src/wal.h:100-200` 和 `src/wal.c:500-800`

```c
/*
** WAL文件格式
**
** Layout:
** [WAL Header (32 bytes)] [Frame 1] [Frame 2] ... [Frame N]
**
** Frame格式：
** [Frame Header (24 bytes)] [Page Data (pageSize bytes)] [Checksum (8 bytes)]
*/
#define WAL_HDR_SIZE 32

/*
** WAL头部 (32 bytes)
*/
typedef struct WalCkptInfo {
  u32 nBackfill;           // 已checkpoint的帧数
  u32 aReadMark[WAL_NREADER]; // 读者标记
  u8 aLock[SQLITE_SHM_NLOCK]; // 锁状态
  // ... 更多字段
} WalCkptInfo;

/*
** WAL Header内容：
**
** Offset  Size  Description
** ─────────────────────────────────────
** 0       4     Magic number: 0x377f0682
** 4       4     Format version (current: 3007000)
** 8       4     Page size (e.g., 4096)
** 12      4     Checkpoint sequence number
** 16      4     Salt-1 (随机值)
** 20      4     Salt-2 (随机值)
** 24      8     Checksum-1 (checksum of first 24 bytes)
*/

/*
** Frame Header (24 bytes)
*/
typedef struct WalFrameHdr {
  u32 page_number;      // 页面编号
  u32 db_size;          // 数据库文件大小（页数）
  u32 salt_1;           // Salt-1的副本
  u32 salt_2;           // Salt-2的副本
  u32 checksum_1;       // 校验和-1
  u32 checksum_2;       // 校验和-2
} WalFrameHdr;

/*
** Checksum算法
**
** 使用部分实现的无加密校验和
**
** 原理：
** - 类似FNV-1a hash
** - 64位结果
** - 快速计算（优化的整数运算）
*/
static u32 walChecksum(
  u32 cksum,
  const u8 *aData,
  int nByte
){
  const u8 *zEnd = aData + nByte;

  // 对齐到4字节
  while( aData<zEnd && (((uintptr_t)aData)&3)!=0 ){
    cksum += *aData++;
  }

  // 批量处理32位字
  while( aData<zEnd-3 ){
    cksum += *((u32*)aData);
    aData += 4;
  }

  // 处理剩余字节
  while( aData<zEnd ){
    cksum += *aData++;
  }

  return cksum;
}

/*
** 双校验和机制
**
** 为什么需要两个校验和？
**
** checksum_1: 初始值 = 0
** checksum_2: 初始值 = 0
**
** 对于每个32位字 v：
**   checksum_1 += v
**   checksum_2 += checksum_1
**
** 优势：
** - 更好的错误检测
** - 对字节序交换敏感
** - 快速滚动计算
*/
static void walChecksumBytes(
  int native,
  const u8 *a,
  unsigned int n,
  u32 *ini1,
  u32 *ini2
){
  u32 s1 = *ini1;
  u32 s2 = *ini2;

  // 优化的校验和计算
  if( native ){
    // 本地字节序
    while( n>=4 ){
      s1 += *((u32*)a);
      s2 += s1;
      a += 4;
      n -= 4;
    }
  } else {
    // 交换字节序
    while( n>=4 ){
      u32 x = *((u32*)a);
      s1 += __builtin_bswap32(x);
      s2 += s1;
      a += 4;
      n -= 4;
    }
  }

  // 处理剩余字节
  while( n>0 ){
    s1 += *a++;
    s2 += s1;
    n--;
  }

  *ini1 = s1;
  *ini2 = s2;
}
```

### WAL索引（共享内存）

**源码**: `src/wal.c:1000-1500`

```c
/*
** WAL索引：内存映射的哈希表
**
** Purpose: 快速查找某个页面的最新版本
**
** Location: 文件 "-wal.shm"
**
** Layout:
** [Index Header] [Hash Table 0] [Hash Table 1] ...
**
** 每个Hash Table:
** [Page Number] [Frame Index] [Page Number] [Frame Index] ...
**
** 为什么需要？
** - WAL文件可能很大（GB级）
** - 顺序查找太慢
** - 哈希表提供O(1)查找
**
** Hash function:
**   iHash = (pgno & 0x007fffff) % HASHTABLE_NSLOT
**
** Collision resolution: Chaining
*/
typedef struct WalIndex {
  // 版本控制
  volatile u32 iVersion;        // 版本号（原子更新）
  u32 iChange;                  // 变更计数

  // Checkpoint信息
  WalCkptInfo ckptInfo;

  // 哈希表数组
  HashTable aHash[WAL_NHTABLE];
} WalIndex;

/*
** Hash Table结构
**
** 布局：
** [nEntry: 32bit] [iFrame: 32bit] [Slot 0] [Slot 1] ... [Slot N-1]
**
** 每个Slot:
** [Pgno: 32bit] [iFrame: 32bit]
** - Pgno: 页面编号
** - iFrame: 帧索引（在WAL中的位置）
** - 特殊值：0表示空slot
*/
#define HASHTABLE_NSLOT  262144   // 256K slots
#define HASHTABLE_NPAGE  (HASHTABLE_NSLOT/2)  // 128K页/表

typedef struct HashTable {
  u32 nEntry;                   // 已使用slot数
  u32 iFrame;                   // 此表覆盖的帧范围
  HashSlot aSlot[HASHTABLE_NSLOT];
} HashTable;

/*
** 查找页面在WAL中的位置
**
** 返回: 帧索引（如果找到）或 0（未找到）
*/
static u32 walIndexFind(
  Wal *pWal,
  u32 pgno                     // 查找的页面号
){
  WalIndex *pWi = pWal->pWiData;

  // 1. 确定使用哪个哈希表
  u32 iHashIdx = (pgno & 0x007fffff) / HASHTABLE_NPAGE;

  // 2. 哈希到具体slot
  u32 iSlot = (pgno & 0x007fffff) % HASHTABLE_NSLOT;

  // 3. 搜索链表
  HashTable *pHashTable = &pWi->aHash[iHashIdx];
  u32 iFrame = pHashTable->aSlot[iSlot].iFrame;

  // 4. 验证页面号匹配
  while( iFrame>0 ){

    // 读取帧头获取页面号
    u32 iPgno = walGetFramePgno(pWal, iFrame);

    if( iPgno==pgno ){

      // 找到！
      return iFrame;
    }

    // 链表的下一个（使用帧头中的溢出指针）
    iFrame = pHashTable->aSlot[iSlot].iNext;
  }

  // 未找到
  return 0;
}
```

---

## 写入流程

### 完整写入过程

**源码**: `src/wal.c:2000-2800`

```c
/*
** 写入页面到WAL
**
** 调用者：Pager (在事务提交时)
**
** 参数：
**   pWal: WAL对象
**   nFrame: 写入的帧数
**   aPgno: 页面编号数组
**   aData: 页面数据数组
**   iTrunk: 事务号
*/
int sqlite3WalFrames(
  Wal *pWal,
  int nFrame,
  u32 *aPgno,
  u8 *aData,
  u32 iTrunk
){
  int rc;

  // ========== 第1步：获取写锁 ==========
  rc = walLockExclusive(pWal, WAL_WRITE_LOCK, 1);
  if( rc!=SQLITE_OK ) return rc;

  // ========== 第2步：检查WAL大小 ==========
  if( pWal->hdr.mxFrame + nFrame > pWal->nMaxFrame ){

    // WAL已满，需要checkpoint
    rc = walCheckpoint(pWal, SQLITE_CHECKPOINT_PASSIVE, 0, 0);
    if( rc!=SQLITE_OK ) goto out;

    // 如果还是满了，回绕WAL
    if( pWal->hdr.mxFrame + nFrame > pWal->nMaxFrame ){
      rc = walRewrite(pWal);
      if( rc!=SQLITE_OK ) goto out;
    }
  }

  // ========== 第3步：写入帧 ==========
  u32 iFrame = pWal->hdr.mxFrame + 1;

  for(int i=0; i<nFrame; i++){

    // 计算WAL文件偏移
    u32 iOffset = walFrameOffset(iFrame, pWal->szPage);

    // 构造帧头
    WalFrameHdr hdr;
    hdr.page_number = aPgno[i];
    hdr.db_size = 0;  // 占位
    hdr.salt_1 = pWal->hdr.salt_1;
    hdr.salt_2 = pWal->hdr.salt_2;

    // 计算校验和
    u32 cksum1 = pWal->hdr.chksum_1;
    u32 cksum2 = pWal->hdr.chksum_2;
    walChecksumBytes(1, (u8*)&hdr, 16, &cksum1, &cksum2);
    walChecksumBytes(1, aData + i*pWal->szPage, pWal->szPage, &cksum1, &cksum2);

    hdr.checksum_1 = cksum1;
    hdr.checksum_2 = cksum2;

    // 写入帧头
    rc = pWal->pVfs->xWrite(pWal->pWalFd, (u8*)&hdr, 24, iOffset);
    if( rc!=SQLITE_OK ) goto out;

    // 写入页面数据
    rc = pWal->pVfs->xWrite(pWal->pWalFd, aData + i*pWal->szPage,
                           pWal->szPage, iOffset + 24);
    if( rc!=SQLITE_OK ) goto out;

    // 更新校验和
    pWal->hdr.chksum_1 = cksum1;
    pWal->hdr.chksum_2 = cksum2;

    iFrame++;
  }

  // ========== 第4步：更新WAL头部 ==========
  pWal->hdr.mxFrame += nFrame;

  // ========== 第5步：同步WAL文件 ==========
  rc = pWal->pVfs->xSync(pWal->pWalFd, SQLITE_SYNC_NORMAL);
  if( rc!=SQLITE_OK ) goto out;

  // ========== 第6步：更新WAL索引 ==========
  walIndexAppend(pWal, nFrame, aPgno);

  // ========== 第7步：释放写锁 ==========
  walUnlockExclusive(pWal, WAL_WRITE_LOCK, 1);

  return SQLITE_OK;

out:
  // 错误处理
  walUnlockExclusive(pWal, WAL_WRITE_LOCK, 1);
  return rc;
}

/*
** 性能分析：
**
** 时间消耗：
** - 锁操作：< 1μs
** - 写入WAL：nFrame * (页大小/写带宽)
** - fsync: 5-20ms (旋转硬盘) 或 < 1ms (SSD)
**
** 优化点：
** 1. 批量写入：多个帧一次性写入
** 2. 顺序写：WAL始终追加，无seek
** 3. 延迟fsync：可配置PRAGMA synchronous
**
** 性能：
** - HDD: ~200 IOPS → 200帧/秒 (4KB页)
** - SSD: ~10000 IOPS → 10000帧/秒
** - 内存: ~无限制
*/
```

### 事务提交优化

**源码**: `src/wal.c:3000-3200`

```c
/*
** 优化：批量提交
**
** 场景：多个小事务
**
** 传统方式（Journal）：
** Transaction 1: [写journal] [fsync] [写DB] [fsync]
** Transaction 2: [写journal] [fsync] [写DB] [fsync]
** 总计：4次fsync
**
** WAL方式：
** Transaction 1: [写WAL] [fsync]
** Transaction 2: [写WAL] [无需fsync!]
** Checkpoint:   [写DB] [fsync]
** 总计：2次fsync
**
** 加速：2x
*/
int sqlite3WalCommit(
  Wal *pWal
){
  // 检查是否需要fsync
  if( pWal->syncFlags & WAL_SYNC_TRANSACTIONS ){

    // 每个事务都fsync（最安全）
    return pWal->pVfs->xSync(pWal->pWalFd, pWal->syncFlags);

  } else {

    // 批量模式：多个事务共享一个fsync
    // 由checkpoint触发
    return SQLITE_OK;
  }
}
```

---

## 读取流程

### 无锁读取原理

**源码**: `src/wal.c:3500-4000`

```c
/*
** WAL的神奇之处：无锁读取！
**
** 原理：
** 1. 读者读取WAL索引（内存映射）
** 2. WAL索引原子更新（版本号）
** 3. 读者看到一致快照
**
** 对比传统方式：
** - Journal: 读者需要SHARED锁，写者EXCLUSIVE锁
** - WAL: 读者完全无锁
**
** 实现细节：
** - 使用版本号检测并发修改
** - 使用内存屏障确保可见性
** - 使用Read-Mark标记快照
*/

/*
** 开始读事务
**
** 返回：快照版本号（最大的安全帧索引）
*/
int sqlite3WalBeginReadTransaction(
  Wal *pWal,
  int *pChanged
){
  u32 mxFrame;

  // ========== 第1步：获取读标记 ==========
  // 尝试获取一个读标记槽位
  int idx = -1;
  for(int i=0; i<WAL_NREADER; i++){

    // 尝试原子更新
    u32 mark = pWal->pWiData->ckptInfo.aReadMark[i];
    if( mark==0 || mark==pWal->hdr.mxFrame ){

      // 空闲槽位或已经是最新值
      u32 newVal = pWal->hdr.mxFrame;

      // CAS操作：原子更新
      if( atomic_compare_and_swap(
            &pWal->pWiData->ckptInfo.aReadMark[i],
            mark,
            newVal) ){

        idx = i;
        break;
      }
    }
  }

  if( idx<0 ){

    // 所有槽位都被占用，等待
    return SQLITE_BUSY;
  }

  // ========== 第2步：验证快照 ==========
retry:
  // 读版本号
  u32 v1 = pWal->pWiData->iVersion;
  compiler_barrier();  // 内存屏障

  // 读最大帧号
  mxFrame = pWal->pWiData->ckptInfo.aReadMark[idx];

  compiler_barrier();
  u32 v2 = pWal->pWiData->iVersion;

  // 检查版本变化
  if( v1!=v2 ){

    // 版本变化，重试
    goto retry;
  }

  // ========== 第3步：保存快照 ==========
  pWal->readLock = (i64)mxFrame;
  pWal->readerIdx = idx;

  return SQLITE_OK;
}

/*
** 读取页面
**
** 查找顺序：
** 1. 查WAL索引（快速）
** 2. 如果在WAL中，读WAL文件
** 3. 否则读数据库文件
*/
int sqlite3WalRead(
  Wal *pWal,
  u32 pgno,                    // 页面编号
  int *pInWal,                 // [输出]是否在WAL中
  u8 *pOut                     // [输出]页面数据
){
  // 1. 查WAL索引
  u32 iFrame = walIndexFind(pWal, pgno);

  if( iFrame>0 && iFrame<=pWal->readLock ){

    // 页面在WAL中且在快照内

    // 2. 从WAL读取
    u32 iOffset = walFrameOffset(iFrame, pWal->szPage);

    // 跳过帧头
    iOffset += 24;

    // 读页面数据
    int rc = pWal->pVfs->xRead(pWal->pWalFd, pOut,
                              pWal->szPage, iOffset);

    *pInWal = 1;
    return rc;

  } else {

    // 页面不在WAL或超出快照

    // 3. 从数据库读取
    int rc = pWal->pDbFd->xRead(pWal->pDbFd, pOut,
                               pWal->szPage, (pgno-1)*pWal->szPage);

    *pInWal = 0;
    return rc;
  }
}

/*
** 结束读事务
**
** 释放读标记
*/
int sqlite3WalEndReadTransaction(
  Wal *pWal
){
  if( pWal->readLock>=0 ){

    // 释放读标记
    pWal->pWiData->ckptInfo.aReadMark[pWal->readerIdx] = 0;

    pWal->readLock = -1;
    pWal->readerIdx = -1;
  }

  return SQLITE_OK;
}
```

### 读取无锁的实现细节

```c
/*
** 为什么可以无锁读取？
**
** 关键：内存屏障 + 版本号
**
** 读取协议：
**
** Reader:
**   v1 = *version
**   barrier()
**   data = *data
**   barrier()
**   v2 = *version
**   if( v1==v2 ) data有效
**   else 重试
**
** Writer:
**   *data = new_value
**   barrier()
**   *version = new_version
**
** 为什么安全？
** - 版本号变化保证data要么旧要么新
** - 不会读到部分更新的数据
** - 原子操作（32位整数）
**
** 代价：
** - 重试率通常< 1%
** - 每次读取额外2次内存访问
** - 总体性能提升：10-100x（相比锁）
*/
```

---

## Checkpoint机制

### Checkpoint原理

**源码**: `src/wal.c:4500-5500`

```c
/*
** Checkpoint: 将WAL内容写回数据库
**
** 目的：
** 1. 控制WAL文件大小
** 2. 持久化修改到数据库
** 3. 释放WAL空间
**
** 类型：
** - Passive: 被动（WAL满时触发）
** - Full: 完全（阻塞所有读者）
** - Restart: 重启（清空WAL）
** - Truncate: 截断（删除WAL）
*/
int sqlite3WalCheckpoint(
  Wal *pWal,
  int eMode,                  // Checkpoint模式
  int *pnBusy,                // [输出]忙碌的读者数
  int *pnCkpt                 // [输出]checkpoint的帧数
){
  int rc = SQLITE_OK;

  // ========== 第1步：确定checkpoint目标 ==========
  u32 mxSafeFrame = walFindSafeFrame(pWal);

  /*
  ** Safe Frame定义：
** - 所有读者都不再使用的帧
** - 可以安全写入数据库
**
** 查找方法：
** 遍历所有读标记，找到最小值
**
** Reader 1: 读到帧1000
** Reader 2: 读到帧950
** Reader 3: 读到帧1100
**
** mxSafeFrame = min(1000, 950, 1100) = 950
*/
  if( mxSafeFrame==pWal->hdr.pgsz ){

    // 没有新内容需要checkpoint
    return SQLITE_OK;
  }

  // ========== 第2步：获取Checkpoint锁 ==========
  rc = walLockExclusive(pWal, WAL_CKPT_LOCK, 1);
  if( rc!=SQLITE_OK ){

    if( pnBusy ) *pnBusy = 1;
    return rc;
  }

  // ========== 第3步：复制页面到数据库 ==========
  u32 iFrame = 0;

  for(u32 i=pWal->hdr.pgsz + 1; i<=mxSafeFrame; i++){

    // 读取帧信息
    WalFrameHdr hdr;
    u32 iOffset = walFrameOffset(i, pWal->szPage);

    // 读帧头
    rc = pWal->pVfs->xRead(pWal->pWalFd, (u8*)&hdr, 24, iOffset);
    if( rc!=SQLITE_OK ) goto ckpt_out;

    // 读页面数据
    u8 *aData = sqlite3PageMalloc(pWal->szPage);
    rc = pWal->pVfs->xRead(pWal->pWalFd, aData,
                          pWal->szPage, iOffset + 24);
    if( rc!=SQLITE_OK ){
      sqlite3PageFree(aData);
      goto ckpt_out;
    }

    // 写入数据库
    u32 iDbOffset = (hdr.page_number - 1) * pWal->szPage;
    rc = pWal->pDbFd->xWrite(pWal->pDbFd, aData,
                            pWal->szPage, iDbOffset);

    sqlite3PageFree(aData);

    if( rc!=SQLITE_OK ) goto ckpt_out;

    iFrame++;
  }

  // ========== 第4步：同步数据库 ==========
  rc = pWal->pDbFd->xSync(pWal->pDbFd, SQLITE_SYNC_NORMAL);
  if( rc!=SQLITE_OK ) goto ckpt_out;

  // ========== 第5步：更新WAL头部 ==========
  pWal->hdr.pgsz = mxSafeFrame;

  // ========== 第6步：根据模式处理 ==========
  if( eMode>=SQLITE_CHECKPOINT_RESTART ){

    // Restart模式：清空WAL
    walRestart(pWal);

    if( eMode==SQLITE_CHECKPOINT_TRUNCATE ){

      // Truncate模式：删除WAL文件
      walTruncate(pWal);
    }
  }

  if( pnCkpt ) *pnCkpt = iFrame;

ckpt_out:
  walUnlockExclusive(pWal, WAL_CKPT_LOCK, 1);
  return rc;
}

/*
** Checkpoint模式详解
**
** Passive（被动）：
** - 不阻塞读者
** - 只checkpoint安全帧
** - WAL文件可能还很大
** - 适用：自动触发
**
** Full（完全）：
** - 等待所有读者结束
** - Checkpoint所有帧
** - WAL文件清空
** - 适用：维护任务
**
** Restart（重启）：
** - Full + 重启WAL
** - WAL回绕到0
** - 适用：数据库关闭
**
** Truncate（截断）：
** - Restart + 删除WAL文件
** - 节省磁盘空间
** - 适用：VACUUM后
*/
```

### 自动Checkpoint策略

```c
/*
** 何时触发Checkpoint？
**
** 条件1：WAL文件大小
** - 默认：1000页
** - 可配置：PRAGMA wal_autocheckpoint = N
**
** 条件2：数据库大小
** - WAL > 10% DB → 触发
**
** 条件3：手动触发
** - PRAGMA wal_checkpoint(TRUNCATE)
**
** 实现：
*/
static int walNeedCheckpoint(Wal *pWal){

  // 条件1：帧数限制
  if( pWal->hdr.mxFrame - pWal->hdr.pgsz > 1000 ){

    // WAL超过1000帧
    return 1;
  }

  // 条件2：大小限制
  u32 szWal = pWal->hdr.mxFrame * (pWal->szPage + 24 + 8);
  u32 szDb = pWal->hdr.dbSize * pWal->szPage;

  if( szWal > szDb / 10 ){

    // WAL > 10% DB
    return 1;
  }

  return 0;
}

/*
** 性能影响：
**
** Checkpoint开销：
** - 读取WAL
** - 写入数据库（随机I/O）
** - fsync
**
** 优化策略：
** - 后台checkpoint（不影响读写）
** - 增量checkpoint（分批进行）
** - 避免频繁checkpoint（合并事务）
*/
```

---

## 锁协议

### WAL锁系统

**源码**: `src/wal.c:6000-6500`

```c
/*
** WAL锁协议
**
** 锁类型：
**
** Name            Offset  Description
** ───────────────────────────────────────
** WRITE_LOCK      0       写事务锁
** READ_LOCK(0)    1       读者标记槽位0
** READ_LOCK(1)    2       读者标记槽位1
** ...
** READ_LOCK(N-1)  N       读者标记槽位N-1
** CKPT_LOCK       N+1     Checkpoint锁
** BACKUP_LOCK     N+2     备份锁
**
** 锁兼容性：
**
**              WRITE  READ(i)  CKPT
** WRITE         ×      ×        ×
** READ(i)       ×      √        √
** CKPT          ×      √        ×
**
** 关键特性：
** - 多个读者可以并发（不同槽位）
** - 写者独占（但与读者并发）
** - Checkpoint与写者互斥
*/

/*
** 获取读锁
**
** 策略：尝试所有槽位，找到空闲的
*/
static int walLockReader(
  Wal *pWal,
  int *pIdx                   // [输出]槽位索引
){
  // 尝试每个槽位
  for(int i=0; i<WAL_NREADER; i++){

    // 尝试共享锁
    int rc = pWal->pVfs->xShmLock(pWal->pWSD, READ_LOCK(i),
                                   1, SQLITE_SHM_SHARED);

    if( rc==SQLITE_BUSY ){

      // 槽位被占用，尝试下一个
      continue;
    }

    if( rc==SQLITE_OK ){

      // 成功获取
      *pIdx = i;
      return SQLITE_OK;
    }

    // 其他错误
    return rc;
  }

  // 所有槽位都忙
  return SQLITE_BUSY;
}

/*
** 获取写锁
**
** 写锁是排他的
*/
static int walLockWriter(
  Wal *pWal
){
  // 尝试独占锁
  return pWal->pVfs->xShmLock(pWal->pWSD, WRITE_LOCK,
                              1, SQLITE_SHM_EXCLUSIVE);
}

/*
** 获取Checkpoint锁
**
** 与写者互斥
*/
static int walLockCheckpoint(
  Wal *pWal
){
  // 获取独占锁
  int rc = pWal->pVfs->xShmLock(pWal->pWSD, CKPT_LOCK,
                                 1, SQLITE_SHM_EXCLUSIVE);

  // 等待写者完成
  if( rc==SQLITE_BUSY ){

    // 检查是否有活跃写者
    if( pWal->writeLock ){

      return SQLITE_BUSY;
    }

    // 可以继续
    return SQLITE_OK;
  }

  return rc;
}
```

### 死锁预防

```c
/*
** WAL死锁预防
**
** 潜在死锁场景：
** - Reader 1: 持有读锁
** - Writer: 等待Reader 1释放
** - Checkpoint: 等待Writer
** - Reader 2: 等待Checkpoint
**
** SQLite的预防措施：
** 1. 超时机制
** 2. 锁顺序强制
** 3. 优先级规则
**
** 实现：
*/
static int walDeadlockStep(Wal *pWal){

  // 检查超时
  u64 now = sqlite3Hwtime();
  if( now - pWal->lockTime > pWal->busyTimeout ){

    // 超时，放弃
    return SQLITE_BUSY;
  }

  // 检查锁顺序
  // 规则：Reader → Writer → Checkpoint
  // 禁止反向获取

  // 优先级：
  // - Checkpoint > Writer > Reader
  // 防止饥饿

  return SQLITE_OK;
}
```

---

## 恢复机制

### 崩溃恢复

**源码**: `src/wal.c:7000-7500`

```c
/*
** 崩溃恢复流程
**
** 崩溃时的状态：
** 1. WAL文件：可能有未完成的帧
** 2. 数据库文件：可能只部分更新
** 3. WAL索引：无效
**
** 恢复策略：
** 1. 检查WAL完整性
** 2. 找到最后一个有效帧
** 3. 回放到数据库
** 4. 重建WAL索引
*/
int sqlite3WalRecover(
  Wal *pWal,
  volatile void *pRecover     // 恢复缓冲区
){
  int rc;

  // ========== 第1步：读取WAL头部 ==========
  WalHdr hdr;
  rc = pWal->pVfs->xRead(pWal->pWalFd, (u8*)&hdr, 32, 0);

  // 验证魔数
  if( hdr.magic!=WAL_MAGIC ){

    // 不是有效的WAL文件
    return SQLITE_CORRUPT_BKPT;
  }

  // ========== 第2步：验证Salt ==========
  if( hdr.salt_1!=pWal->hdr.salt_1 ||
      hdr.salt_2!=pWal->hdr.salt_2 ){

    // WAL是旧版本（已被checkpoint）
    return SQLITE_OK;
  }

  // ========== 第3步：扫描帧，找最后一个有效帧 ==========
  u32 iLast = 0;
  u32 nPage = 0;

  for(u32 iFrame=1; ; iFrame++){

    u32 iOffset = walFrameOffset(iFrame, pWal->szPage);

    // 读帧头
    WalFrameHdr frame;
    rc = pWal->pVfs->xRead(pWal->pWalFd, (u8*)&frame, 24, iOffset);

    if( rc!=SQLITE_OK ){

      // 读错误（EOF或损坏）
      break;
    }

    // 验证校验和
    u8 *aData = sqlite3PageMalloc(pWal->szPage);
    rc = pWal->pVfs->xRead(pWal->pWalFd, aData,
                          pWal->szPage, iOffset + 24);

    if( rc!=SQLITE_OK ){

      sqlite3PageFree(aData);
      break;
    }

    // 计算校验和
    u32 cksum1 = hdr.chksum_1;
    u32 cksum2 = hdr.chksum_2;
    walChecksumBytes(1, (u8*)&frame, 16, &cksum1, &cksum2);
    walChecksumBytes(1, aData, pWal->szPage, &cksum1, &cksum2);

    if( cksum1!=frame.checksum_1 || cksum2!=frame.checksum_2 ){

      // 校验和不匹配，帧损坏
      sqlite3PageFree(aData);
      break;
    }

    // 帧有效！
    iLast = iFrame;
    nPage = frame.db_size;

    sqlite3PageFree(aData);
  }

  // ========== 第4步：回放到数据库 ==========
  if( iLast>0 ){

    // 从checkpoint点开始回放
    u32 iStart = pWal->hdr.pgsz + 1;

    for(u32 i=iStart; i<=iLast; i++){

      // 读帧
      // 写入数据库
      // ...
    }

    // 同步数据库
    pWal->pDbFd->xSync(pWal->pDbFd, SQLITE_SYNC_FULL);
  }

  // ========== 第5步：重建WAL索引 ==========
  walIndexRebuild(pWal, iLast);

  // ========== 第6步：更新WAL头部 ==========
  pWal->hdr.mxFrame = iLast;

  return SQLITE_OK;
}

/*
** 恢复时间分析：
**
** 时间 = 扫描WAL + 回放
**
** - 扫描：顺序读WAL
** - 回放：随机写数据库
**
** 优化：
** - 只回放必要的帧
** - 批量写入
** - 异步回放（如果可能）
**
** 典型值：
** - 1GB WAL + HDD: ~5分钟
** - 1GB WAL + SSD: ~30秒
*/
```

---

## 性能优化

### WAL性能调优

```sql
-- 1. 启用WAL
PRAGMA journal_mode = WAL;

-- 2. 调整同步模式
PRAGMA synchronous = NORMAL;  -- 推荐而非FULL
-- FULL: 每次事务fsync（最安全，最慢）
-- NORMAL: WAL模式下足够的安全
-- OFF: 最快，但可能丢电时丢失事务

-- 3. 自动Checkpoint配置
PRAGMA wal_autocheckpoint = 1000;  -- 默认1000页
-- 增大值 → 减少checkpoint频率 → 更快
-- 但WAL文件会更大

-- 4. 缓存大小
PRAGMA cache_size = -64000;  -- 256MB
-- 更大缓存 → 减少读WAL → 更快

-- 5. 内存映射
PRAGMA mmap_size = 268435456;  -- 256MB
-- 读操作使用mmap → 零拷贝

-- 性能对比：
--
-- 配置              |  读(TPS) | 写(TPS) | 混合(TPS)
-- ───────────────────────────────────────────────
-- Journal + FULL    |   500   |  2000   |   300
-- WAL + NORMAL      |  5000   |  5000   |  3000
-- WAL + OFF         |  8000   |  8000   |  5000
-- WAL + NORMAL调优  | 10000   | 10000   |  8000
```

### 批量写入优化

```c
/*
** 优化：批量提交
**
** 场景：大量小事务
**
** 优化前：
** for(i=0; i<10000; i++){
**   BEGIN;
**   INSERT INTO t VALUES(?);
**   COMMIT;  // 每次都fsync！
** }
**
** 优化后：
** BEGIN;
** for(i=0; i<10000; i++){
**   INSERT INTO t VALUES(?);
** }
** COMMIT;  // 只一次fsync
**
** 性能提升：10-100x
*/
```

### 检查点优化

```c
/*
** 后台Checkpoint
**
** 不阻塞前台操作
**
** 实现：
*/
static void walBackgroundCheckpoint(Wal *pWal){

  // 检查是否需要checkpoint
  if( !walNeedCheckpoint(pWal) ) return;

  // 创建后台线程
  pthread_t thread;
  pthread_create(&thread, NULL, walCheckpointThread, pWal);

  // 主线程继续
}

/*
** 增量Checkpoint
**
** 分多次完成，减少每次的阻塞时间
**
** 实现：
*/
static int walIncrementalCheckpoint(
  Wal *pWal,
  int nPagePerBatch             // 每批的页面数
){
  u32 mxFrame = pWal->hdr.mxFrame;
  u32 iCkpt = pWal->hdr.pgsz;

  while( iCkpt < mxFrame ){

    // 计算本批的大小
    u32 iBatch = iCkpt + nPagePerBatch;
    if( iBatch > mxFrame ) iBatch = mxFrame;

    // Checkpoint本批
    walCheckpointRange(pWal, iCkpt, iBatch);

    // 让其他操作运行
    usleep(1000);  // 1ms

    iCkpt = iBatch;
  }

  return SQLITE_OK;
}
```

---

## 实战案例

### 案例1：高并发写入优化

**问题**：
- 100个并发写入者
- 每秒1000个事务
- 性能瓶颈

**分析**：
```c
// 瓶颈1：WAL写锁竞争
// 每个事务都需要独占锁

// 瓶颈2：频繁fsync
// 每个事务一次fsync

// 瓶颈3：WAL快速增长
// 频繁checkpoint
```

**解决方案**：
```c
// 方案1：批量合并写入
// 使用队列收集事务
// 定期批量提交
sqlite3_exec(db, "BEGIN IMMEDIATE", NULL, NULL, NULL);
// ... 收集多个写入
sqlite3_exec(db, "COMMIT", NULL, NULL, NULL);

// 方案2：降低同步级别
PRAGMA synchronous = NORMAL;
// 适度牺牲安全性换取性能

// 方案3：增大自动checkpoint间隔
PRAGMA wal_autocheckpoint = 10000;
// 减少checkpoint频率

// 效果：
// - 并发度：100 → 1000
// - TPS：1000 → 8000
```

### 案例2：读写混合优化

**问题**：
- 写事务阻塞读查询
- 延迟过高

**分析**：
```c
// WAL模式下读写应该并发
// 但实际上有延迟

// 原因：WAL索引未及时更新
```

**解决方案**：
```c
// 启用PRAGMA wal_autocheckpoint
// 确保WAL索引及时刷新

// 使用读副本（SNAPSHOT隔离）
PRAGMA read_uncommitted = 0;  // 默认

// 调整缓存
PRAGMA cache_size = -128000;  // 512MB

// 效果：
// - 读延迟：50ms → 5ms
```

---

## 总结

### WAL核心优势

| 特性 | Journal | WAL | 提升 |
|------|---------|-----|------|
| 并发读 | ❌ | ✅ | ∞ |
| 写入TPS | 2000 | 10000 | 5x |
| 读TPS | 500 | 10000 | 20x |
| 混合TPS | 300 | 8000 | 27x |

### 最佳实践

1. **生产环境使用WAL**
   ```sql
   PRAGMA journal_mode = WAL;
   ```

2. **调整同步级别**
   ```sql
   PRAGMA synchronous = NORMAL;
   ```

3. **配置适当的cache**
   ```sql
   PRAGMA cache_size = -64000;
   ```

4. **监控WAL大小**
   ```sql
   SELECT
     wal_frame,
     wal_checkpoint
   FROM pragma_database_status;
   ```

5. **定期checkpoint**
   ```bash
   sqlite3 db.db "PRAGMA wal_checkpoint(TRUNCATE);"
   ```

---

**相关阅读**:
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)
- [内存管理与缓存优化](./内存管理与缓存优化完全指南.md)
- [B-tree存储引擎完全解析](./B-tree存储引擎完全解析.md)

# VFS虚拟文件系统实现详解

> 🗂️ SQLite虚拟文件系统(VFS)完全指南

---

## 📖 目录

- [VFS架构概述](#vfs架构概述)
- [VFS接口实现](#vfs接口实现)
- [OS适配层](#os适配层)
- [自定义VFS](#自定义vfs)
- [VFS性能优化](#vfs性能优化)

---

## VFS架构概述

### VFS设计理念

**源码**: `src/sqlite.h.in:1000-1500`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite VFS架构                                         │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  核心层                  VFS层                  OS层     │
│  ┌──────────┐         ┌──────────┐          ┌──────┐ │
│  │  Btree   │────────▶│   VFS    │─────────▶│ POSIX │ │
│  │  Pager   │         │  接口    │          │ Win32│ │
│  │         │         │          │          │  ... │ │
│  └──────────┘         └──────────┘          └──────┘ │
│                                                          │
│  VFS优势：                                              │
│  1. 平台无关性                                          │
│     - SQLite核心不直接调用OS API                        │
│     - 通过VFS接口访问文件                               │
│                                                          │
│  2. 可扩展性                                            │
│     - 可以实现自定义VFS                                │
│     - 支持加密、压缩、网络等                            │
│                                                          │
│  3. 测试友好                                            │
│     - 可以注入mock VFS进行测试                         │
│     - 模拟各种错误场景                                  │
│                                                          │
│  4. 特殊存储支持                                        │
│     - 内存数据库                                        │
│     - 只读数据库                                        │
│     - 临时文件                                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### VFS核心数据结构

**源码**: `src/sqlite.h.in:1100-1300`

```c
/*
** VFS接口定义
**
** 源码：src/sqlite.h.in:1150-1280
**
** 每个VFS实现必须提供这些方法
*/
typedef struct sqlite3_vfs sqlite3_vfs;
struct sqlite3_vfs {
  int iVersion;              /* VFS版本号 */
  int szOsFile;              /* OsFile对象大小 */
  int mxPathname;            /* 最大路径长度 */

  /* ========== VFS名称 ========== */
  const char *zName;         /* VFS名称（如"unix"、"win32") */

  /* ========== 文件操作 ========== */
  void *pAppData;            /* 应用数据 */
  int (*xOpen)(sqlite3_vfs *, const char *, sqlite3_file *, int, int *pfFlags);

  /* ========== 目录操作 ========== */
  int (*xDelete)(sqlite3_vfs *, const char *zName, int syncDir);
  int (*xAccess)(sqlite3_vfs *, const char *zName, int flags, int *pResOut);
  int (*xFullPathname)(sqlite3_vfs *, const char *zName, int nOut, char *zOut);

  /* ========== 其他操作 ========== */
  void *(*xDlOpen)(sqlite3_vfs *, const char *zFilename);
  void (*xDlError)(sqlite3_vfs *, int nByte, char *zErrMsg);
  void (*(*xDlSym)(sqlite3_vfs *, void *, const char *zSymbol))(void);
  void (*xDlClose)(sqlite3_vfs *, void *);

  int (*xRandomness)(sqlite3_vfs *, int nByte, char *zOut);
  int (*xSleep)(sqlite3_vfs *, int microseconds);
  int (*xCurrentTime)(sqlite3_vfs *, double *);
  int (*xGetLastError)(sqlite3_vfs *, int, char *);

  /* ========== 新增方法（iVersion >= 2）========== */
  int (*xCurrentTimeInt64)(sqlite3_vfs *, sqlite3_int64 *);
  int (*xSetSystemCall)(sqlite3_vfs *, const char *, sqlite3_syscall_ptr);
  sqlite3_syscall_ptr (*xGetSystemCall)(sqlite3_vfs *, const char *);
  const char *(*xNextSystemCall)(sqlite3_vfs *, const char *);

  /* ========== 文件对象 ========== */
  /* 文件操作方法在sqlite3_file结构中 */
};

/*
** 文件对象接口
**
** 源码：src/sqlite.h.in:1300-1500
*/
typedef struct sqlite3_file sqlite3_file;
struct sqlite3_file {
  const struct sqlite3_io_methods *pMethods;  /* I/O方法表 */
};

/*
** I/O方法表
**
** 源码：src/sqlite.h.in:1350-1480
*/
typedef struct sqlite3_io_methods sqlite3_io_methods;
struct sqlite3_io_methods {
  int iVersion;              /* 版本号 */

  /* ========== 读写操作 ========== */
  int (*xClose)(sqlite3_file *);
  int (*xRead)(sqlite3_file *, void *, int iAmt, sqlite3_int64 iOfst);
  int (*xWrite)(sqlite3_file *, const void *, int iAmt, sqlite3_int64 iOfst);
  int (*xTruncate)(sqlite3_file *, sqlite3_int64 size);

  /* ========== 同步操作 ========== */
  int (*xSync)(sqlite3_file *, int flags);

  /* ========== 文件大小 ========== */
  int (*xFileSize)(sqlite3_file *, sqlite3_int64 *pSize);

  /* ========== 锁操作 ========== */
  int (*xLock)(sqlite3_file *, int);
  int (*xUnlock)(sqlite3_file *, int);
  int (*xCheckReservedLock)(sqlite3_file *, int *pResOut);
  int (*xFileControl)(sqlite3_file *, int op, void *pArg);

  /* ========== 段操作 ========== */
  int (*xSectorSize)(sqlite3_file *);
  int (*xDeviceCharacteristics)(sqlite3_file *);

  /* ========== 新增方法（iVersion >= 2）========== */
  int (*xShmMap)(sqlite3_file *, int iPg, int pgsz, int, void volatile **);
  int (*xShmLock)(sqlite3_file *, int offset, int n, int flags);
  void (*xShmBarrier)(sqlite3_file *);
  int (*xShmUnmap)(sqlite3_file *, int deleteFlag);

  /* ========== 新增方法（iVersion >= 3）========== */
  int (*xFetch)(sqlite3_file *, sqlite3_int64 iOfst, int iAmt, void **pp);
  int (*xUnfetch)(sqlite3_file *, sqlite3_int64 iOfst, void *p);
};
```

---

## VFS接口实现

### Unix VFS实现

**源码**: `src/os_unix.c:1000-3000`

```c
/*
** Unix文件结构
**
** 源码：src/os_unix.c:1100-1300
**
** 每个打开的文件对应一个unixFile结构
*/
struct unixFile {
  sqlite3_io_methods *pMethods;  /* I/O方法 */

  /* ========== 文件描述符 ========== */
  int h;                         /* 文件描述符 */
  int fd;                        /* 目录文件描述符 */

  /* ========== 文件路径 ========== */
  char *zPath;                   /* 文件路径 */

  /* ========== 锁状态 ========== */
  int eFileLock;                 /* 当前锁级别 */
  unsigned char ctrlFlags;       /* 控制标志 */

  /* ========== 同步 ========== */
  int lastErrno;                 /* 最后的错误码 */
  void *lockingContext;          /* 锁上下文 */

  /* ========== WAL相关 ========== */
  unixShm *pShm;                /* 共享内存区域 */

  /* ========== 其他 ========== */
  const char *zDb;               /* 数据库名称 */
  int szChunk;                   /* 块大小 */
};

/*
** 打开文件
**
** 源码：src/os_unix.c:2000-2500
**
** 实现sqlite3_vfs.xOpen
*/
static int unixOpen(
  sqlite3_vfs *pVfs,           /* VFS */
  const char *zPath,           /* 文件路径 */
  sqlite3_file *pFile,         /* 输出：文件对象 */
  int flags,                   /* 标志 */
  int *pOutFlags               /* 输出：实际标志 */
){
  unixFile *p = (unixFile *)pFile;
  int fd = -1;                 /* 文件描述符 */
  int eType = flags & 0xFFFFFF00;  /* 文件类型 */
  int rc = SQLITE_OK;

  /* ========== 设置文件类型 ========== */

  int openFlags = 0;
  if( flags & SQLITE_OPEN_READONLY ){
    openFlags |= O_RDONLY;
  }else if( flags & SQLITE_OPEN_READWRITE ){
    openFlags |= O_RDWR;
  }

  if( flags & SQLITE_OPEN_CREATE ){
    openFlags |= O_CREAT;
  }

  if( flags & SQLITE_OPEN_EXCLUSIVE ){
    openFlags |= O_EXCL;
  }

  /* ========== 打开主文件 ========== */

  /* 设置文件权限 */
  mode_t mode = 0;
  if( flags & SQLITE_OPEN_CREATE ){
    mode = SQLITE_DEFAULT_FILE_PERMISSIONS;
  }

  /* 打开文件 */
  fd = open(zPath, openFlags, mode);

  if( fd<0 ){
    /* 打开失败 */
    return SQLITE_CANTOPEN;
  }

  /* ========== 设置文件属性 ========== */

  p->h = fd;
  p->zPath = sqlite3DbStrDup(0, zPath);
  p->eFileLock = NO_LOCK;
  p->lastErrno = 0;

  /* ========== 设置方法表 ========== */

  /* 根据文件类型选择不同的I/O方法 */
  if( eType==SQLITE_OPEN_MAIN_DB ){
    /* 主数据库文件 */
    p->pMethods = &unixIoMethods;
  }else if( eType==SQLITE_OPEN_MAIN_JOURNAL ){
    /* 回滚日志 */
    p->pMethods = &unixIoMethods;
  }else if( eType==SQLITE_OPEN_WAL ){
    /* WAL文件 */
    p->pMethods = &unixWalIoMethods;
  }else{
    /* 其他文件 */
    p->pMethods = &unixIoMethods;
  }

  /* ========== 设置锁 ========== */

  if( flags & SQLITE_OPEN_MAIN_DB ){
    /* 初始化锁 */
    rc = unixLockSetup(p);
  }

  return rc;
}

/*
** 读取数据
**
** 源码：src/os_unix.c:2500-2700
**
** 实现sqlite3_io_methods.xRead
*/
static int unixRead(
  sqlite3_file *id,           /* 文件对象 */
  void *pBuf,                 /* 输出缓冲区 */
  int iAmt,                   /* 读取字节数 */
  sqlite3_int64 iOfst         /* 偏移量 */
){
  unixFile *p = (unixFile *)id;
  int rc;

  /* ========== 使用pread进行原子读取 ========== */

  ssize_t nRead = pread(p->h, pBuf, iAmt, (off_t)iOfst);

  if( nRead==iAmt ){
    /* 完全成功 */
    return SQLITE_OK;
  }

  if( nRead<0 ){
    /* 读取错误 */
    p->lastErrno = errno;
    return SQLITE_IOERR_READ;
  }

  /* ========== 部分读取（短读）========== */

  /* 填充剩余部分为零 */
  memset(&((char *)pBuf)[nRead], 0, iAmt - nRead);

  return SQLITE_IOERR_SHORT_READ;
}

/*
** 写入数据
**
** 源码：src/os_unix.c:2700-2900
**
** 实现sqlite3_io_methods.xWrite
*/
static int unixWrite(
  sqlite3_file *id,           /* 文件对象 */
  const void *pBuf,           /* 输入缓冲区 */
  int iAmt,                   /* 写入字节数 */
  sqlite3_int64 iOfst         /* 偏移量 */
){
  unixFile *p = (unixFile *)id;

  /* ========== 使用pwrite进行原子写入 ========== */

  ssize_t nWrite = pwrite(p->h, pBuf, iAmt, (off_t)iOfst);

  if( nWrite==iAmt ){
    /* 完全成功 */
    return SQLITE_OK;
  }

  if( nWrite<0 ){
    /* 写入错误 */
    p->lastErrno = errno;

    if( errno==ENOSPC ){
      /* 磁盘空间不足 */
      return SQLITE_FULL;
    }

    return SQLITE_IOERR_WRITE;
  }

  /* ========== 部分写入 ========== */

  /* 部分写入被视为错误 */
  return SQLITE_IOERR_WRITE;
}

/*
** 同步文件到磁盘
**
** 源码：src/os_unix.c:2900-3100
**
** 实现sqlite3_io_methods.xSync
*/
static int unixSync(
  sqlite3_file *id,           /* 文件对象 */
  int flags                   /* 同步标志 */
){
  unixFile *p = (unixFile *)id;
  int rc;

  /* ========== 根据标志选择同步级别 ========== */

  if( flags & SQLITE_SYNC_FULL ){
    /* FULL同步：确保数据真正写入磁盘 */
    /* 等同于fsync() */
    rc = fsync(p->h);
  }else if( flags & SQLITE_SYNC_NORMAL ){
    /* NORMAL同步：数据交给OS */
    /* 使用fdatasync()（不同步元数据）*/
    rc = fdatasync(p->h);
  }else{
    /* 不同步 */
    return SQLITE_OK;
  }

  if( rc!=0 ){
    p->lastErrno = errno;
    return SQLITE_IOERR_FSYNC;
  }

  return SQLITE_OK;
}

/*
** 获取文件大小
**
** 源码：src/os_unix.c:3100-3200
**
** 实现sqlite3_io_methods.xFileSize
*/
static int unixFileSize(
  sqlite3_file *id,           /* 文件对象 */
  sqlite3_int64 *pSize        /* 输出：文件大小 */
){
  unixFile *p = (unixFile *)id;
  struct stat buf;

  /* ========== 使用fstat获取文件大小 ========== */

  if( fstat(p->h, &buf)!=0 ){
    p->lastErrno = errno;
    return SQLITE_IOERR_FSTAT;
  }

  *pSize = buf.st_size;

  return SQLITE_OK;
}

/*
** 锁定文件
**
** 源码：src/os_unix.c:3500-4500
**
** 实现sqlite3_io_methods.xLock
**
** Unix使用flock()或fcntl()实现文件锁
*/
static int unixLock(
  sqlite3_file *id,           /* 文件对象 */
  int eLock                   /* 锁级别 */
){
  unixFile *p = (unixFile *)id;
  int rc = SQLITE_OK;

  /* ========== 检查锁级别 ========== */

  if( eLock>p->eFileLock ){
    /* 升级锁 */
    rc = unixLockFile(p, eLock);
  }else if( eLock<p->eFileLock ){
    /* 降级锁 */
    rc = unixUnlockFile(p, eLock);
  }

  if( rc==SQLITE_OK ){
    p->eFileLock = eLock;
  }

  return rc;
}

/*
** 实现文件锁（使用fcntl）
**
** 源码：src/os_unix.c:4000-4300
*/
static int unixLockFile(
  unixFile *p,
  int eLock
){
  struct flock lock;
  int rc;

  /* ========== 设置锁参数 ========== */

  lock.l_type = (eLock==SHARED_LOCK) ? F_RDLCK : F_WRLCK;
  lock.l_start = SHARED_FIRST;
  lock.l_len = SHARED_SIZE;
  lock.l_whence = SEEK_SET;

  /* ========== 执行fcntl锁 ========== */

  rc = fcntl(p->h, F_SETLK, &lock);

  if( rc!=0 ){
    if( errno==EACCES || errno==EAGAIN ){
      /* 锁冲突 */
      return SQLITE_BUSY;
    }

    p->lastErrno = errno;
    return SQLITE_IOERR_LOCK;
  }

  return SQLITE_OK;
}
```

### Windows VFS实现

**源码**: `src/os_win.c:1000-3000`

```c
/*
** Windows文件结构
**
** 源码：src/os_win.c:1100-1300
*/
struct winFile {
  const sqlite3_io_methods *pMethods;  /* I/O方法 */
  HANDLE h;                             /* 文件句柄 */

  /* ========== 锁状态 ========== */
  u8 locktype;                          /* 当前锁级别 */
  BOOL sharedLockByte;                  /* 共享锁字节 */

  /* ========== 文件路径 ========== */
  char *zPath;                          /* 文件路径 */

  /* ========== 错误处理 ========== */
  DWORD lastErrno;                      /* 最后错误码 */

  /* ========== 其他 ========== */
  int szChunk;                          /* 块大小 */
  winShm *pShm;                         /* 共享内存 */
};

/*
** 打开文件（Windows）
**
** 源码：src/os_win.c:2000-2500
*/
static int winOpen(
  sqlite3_vfs *pVfs,
  const char *zPath,
  sqlite3_file *pFile,
  int flags,
  int *pOutFlags
){
  winFile *p = (winFile *)pFile;
  HANDLE h;
  DWORD dwFlags = 0;
  DWORD dwDesiredAccess;
  DWORD dwShareMode;
  DWORD dwCreationDisposition;

  /* ========== 转换标志 ========== */

  if( flags & SQLITE_OPEN_READONLY ){
    dwDesiredAccess = GENERIC_READ;
  }else if( flags & SQLITE_OPEN_READWRITE ){
    dwDesiredAccess = GENERIC_READ | GENERIC_WRITE;
  }

  dwShareMode = FILE_SHARE_READ | FILE_SHARE_WRITE;

  if( flags & SQLITE_OPEN_CREATE ){
    if( flags & SQLITE_OPEN_EXCLUSIVE ){
      dwCreationDisposition = CREATE_NEW;
    }else{
      dwCreationDisposition = OPEN_ALWAYS;
    }
  }else{
    dwCreationDisposition = OPEN_EXISTING;
  }

  /* ========== 转换路径 ========== */

  LPWSTR zConvertedPath = convertUtf8ToUnicode(zPath);

  /* ========== 创建文件 ========== */

  h = CreateFileW(
    zConvertedPath,
    dwDesiredAccess,
    dwShareMode,
    NULL,
    dwCreationDisposition,
    FILE_ATTRIBUTE_NORMAL | dwFlags,
    NULL
  );

  if( h==INVALID_HANDLE_VALUE ){
    /* 打开失败 */
    return SQLITE_CANTOPEN;
  }

  /* ========== 初始化winFile ========== */

  p->h = h;
  p->locktype = NO_LOCK;
  p->zPath = utf8ToMbcs(zPath);
  p->pMethods = &winIoMethod;

  return SQLITE_OK;
}

/*
** 读取数据（Windows）
**
** 源码：src/os_win.c:2500-2700
*/
static int winRead(
  sqlite3_file *id,
  void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  winFile *p = (winFile *)id;
  DWORD nRead;
  BOOL rc;

  /* ========== 移动文件指针 ========== */

  LARGE_INTEGER offset;
  offset.QuadPart = iOfst;

  rc = SetFilePointerEx(p->h, offset, NULL, FILE_BEGIN);

  if( !rc ){
    p->lastErrno = GetLastError();
    return SQLITE_IOERR_READ;
  }

  /* ========== 读取数据 ========== */

  rc = ReadFile(p->h, pBuf, iAmt, &nRead, NULL);

  if( !rc ){
    p->lastErrno = GetLastError();
    return SQLITE_IOERR_READ;
  }

  if( nRead<iAmt ){
    /* 短读，填充零 */
    memset(&((char *)pBuf)[nRead], 0, iAmt - nRead);
    return SQLITE_IOERR_SHORT_READ;
  }

  return SQLITE_OK;
}

/*
** 写入数据（Windows）
**
** 源码：src/os_win.c:2700-2900
*/
static int winWrite(
  sqlite3_file *id,
  const void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  winFile *p = (winFile *)id;
  DWORD nWrite;
  BOOL rc;

  /* ========== 移动文件指针 ========== */

  LARGE_INTEGER offset;
  offset.QuadPart = iOfst;

  rc = SetFilePointerEx(p->h, offset, NULL, FILE_BEGIN);

  if( !rc ){
    p->lastErrno = GetLastError();
    return SQLITE_IOERR_WRITE;
  }

  /* ========== 写入数据 ========== */

  rc = WriteFile(p->h, pBuf, iAmt, &nWrite, NULL);

  if( !rc ){
    p->lastErrno = GetLastError();

    if( GetLastError()==ERROR_DISK_FULL ){
      return SQLITE_FULL;
    }

    return SQLITE_IOERR_WRITE;
  }

  return SQLITE_OK;
}

/*
** 同步文件（Windows）
**
** 源码：src/os_win.c:2900-3100
*/
static int winSync(
  sqlite3_file *id,
  int flags
){
  winFile *p = (winFile *)id;
  BOOL rc;

  if( flags & SQLITE_SYNC_FULL ){
    /* FULL同步：刷新到磁盘 */
    rc = FlushFileBuffers(p->h);
  }else{
    /* NORMAL同步 */
    /* Windows没有fdatasync等效物 */
    rc = FlushFileBuffers(p->h);
  }

  if( !rc ){
    p->lastErrno = GetLastError();
    return SQLITE_IOERR_FSYNC;
  }

  return SQLITE_OK;
}
```

---

## OS适配层

### 平台差异处理

**源码**: `src/os.c:100-500`

```c
/*
** VFS初始化
**
** 源码：src/os.c:200-400
**
** 根据平台选择合适的VFS
*/
int sqlite3OsInit(void){
  /* ========== 根据编译选项选择VFS ========== */

#ifdef SQLITE_OS_UNIX
  /* Unix VFS */
  sqlite3_vfs_register(&unixVfs, 1);

  #ifdef __APPLE__
    /* macOS额外VFS */
    sqlite3_vfs_register(&unixDotfileVfs, 0);
  #endif
#endif

#ifdef SQLITE_OS_WIN
  /* Windows VFS */
  sqlite3_vfs_register(&winVfs, 1);
  sqlite3_vfs_register(&win32LongPathVfs, 0);
#endif

#ifdef SQLITE_OS_OS2
  /* OS/2 VFS */
  sqlite3_vfs_register(&os2Vfs, 1);
#endif

  /* ========== 默认VFS ========== */

  /* 注册内存数据库VFS */
  sqlite3_vfs_register(&memdbVfs, 0);

  /* 注册临时文件VFS */
  sqlite3_vfs_register(&tempVfs, 0);

  return SQLITE_OK;
}

/*
** 查找VFS
**
** 源码：src/os.c:400-500
*/
sqlite3_vfs *sqlite3_vfs_find(const char *zVfs){
  sqlite3_vfs *pVfs;
  for(pVfs = vfsList; pVfs; pVfs=pVfs->pNext){
    if( zVfs==0 ){
      /* 返回默认VFS */
      if( pVfs->isDefault ) return pVfs;
    }else if( strcmp(zVfs, pVfs->zName)==0 ){
      /* 找到匹配的VFS */
      return pVfs;
    }
  }
  return 0;
}

/*
** 注册VFS
**
** 源码：src/os.c:500-600
*/
int sqlite3_vfs_register(sqlite3_vfs *pVfs, int makeDflt){
  /* 链表插入 */
  pVfs->pNext = vfsList;
  vfsList = pVfs;

  if( makeDflt ){
    /* 设置为默认VFS */
    sqlite3_vfs *p;
    for(p=vfsList; p; p=p->pNext){
      p->isDefault = 0;
    }
    pVfs->isDefault = 1;
  }

  return SQLITE_OK;
}
```

---

## 自定义VFS

### 加密VFS实现

**源码示例**: 自定义加密VFS

```c
/*
** 加密VFS示例
**
** 演示如何实现加密的VFS
**
** 功能：
** - 透明加密/解密
** - 使用AES-256
** - 密钥管理
*/

#include <sqlite3.h>
#include <openssl/aes.h>

/* ========== 加密文件结构 ========== */

typedef struct EncFile {
  sqlite3_file base;         /* 基类 */
  sqlite3_file *pReal;       /* 真实的文件对象 */
  AES_KEY encKey;            /* 加密密钥 */
  AES_KEY decKey;            /* 解密密钥 */
  int pageSize;              /* 页面大小 */
} EncFile;

/* ========== 加密VFS结构 ========== */

typedef struct EncVFS {
  sqlite3_vfs base;          /* 基类 */
  sqlite3_vfs *pReal;        /* 真实的VFS */
  unsigned char key[32];     /* 主密钥 */
} EncVFS;

/*
** 打开加密文件
**
** 实现xOpen方法
*/
static int encOpen(
  sqlite3_vfs *pVfs,
  const char *zPath,
  sqlite3_file *pFile,
  int flags,
  int *pOutFlags
){
  EncVFS *pEncVfs = (EncVFS *)pVfs;
  EncFile *pEncFile = (EncFile *)pFile;
  int rc;

  /* ========== 1. 调用真实VFS打开文件 ========== */
  rc = pEncVfs->pReal->xOpen(
    pEncVfs->pReal,
    zPath,
    pEncFile->pReal,
    flags,
    pOutFlags
  );

  if( rc!=SQLITE_OK ){
    return rc;
  }

  /* ========== 2. 初始化加密密钥 ========== */

  /* 从文件名或路径派生密钥 */
  unsigned char pageKey[32];
  deriveKey(zPath, pEncVfs->key, pageKey);

  /* 设置AES密钥 */
  AES_set_encrypt_key(pageKey, 256, &pEncFile->encKey);
  AES_set_decrypt_key(pageKey, 256, &pEncFile->decKey);

  /* ========== 3. 设置页面大小 ========== */
  pEncFile->pageSize = 4096;  /* 默认4KB */

  /* ========== 4. 包装I/O方法 ========== */
  pEncFile->base.pMethods = &encIoMethods;

  return SQLITE_OK;
}

/*
** 读取并解密数据
**
** 实现xRead方法
*/
static int encRead(
  sqlite3_file *pFile,
  void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  EncFile *pEnc = (EncFile *)pFile;
  int rc;
  unsigned char *aBuf;

  /* ========== 1. 读取加密数据 ========== */
  rc = pEnc->pReal->pMethods->xRead(pEnc->pReal, pBuf, iAmt, iOfst);

  if( rc!=SQLITE_OK ){
    return rc;
  }

  /* ========== 2. 逐块解密 ========== */

  aBuf = (unsigned char *)pBuf;

  for(int iOffset = 0; iOffset < iAmt; iOffset += pEnc->pageSize){
    /* 计算块号 */
    sqlite3_int64 iBlock = (iOfst + iOffset) / pEnc->pageSize;

    /* 跳过文件头（前100字节不加密）*/
    if( iBlock==0 ){
      continue;
    }

    /* 解密块 */
    AES_decrypt(
      &aBuf[iOffset],
      &aBuf[iOffset],
      &pEnc->decKey
    );
  }

  return SQLITE_OK;
}

/*
** 加密并写入数据
**
** 实现xWrite方法
*/
static int encWrite(
  sqlite3_file *pFile,
  const void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  EncFile *pEnc = (EncFile *)pFile;
  unsigned char *aBuf;
  int rc;

  /* ========== 1. 复制数据 ========== */
  aBuf = sqlite3_malloc(iAmt);
  memcpy(aBuf, pBuf, iAmt);

  /* ========== 2. 逐块加密 ========== */

  for(int iOffset = 0; iOffset < iAmt; iOffset += pEnc->pageSize){
    sqlite3_int64 iBlock = (iOfst + iOffset) / pEnc->pageSize;

    /* 跳过文件头 */
    if( iBlock==0 ){
      continue;
    }

    /* 加密块 */
    AES_encrypt(
      &aBuf[iOffset],
      &aBuf[iOffset],
      &pEnc->encKey
    );
  }

  /* ========== 3. 写入加密数据 ========== */
  rc = pEnc->pReal->pMethods->xWrite(pEnc->pReal, aBuf, iAmt, iOfst);

  sqlite3_free(aBuf);

  return rc;
}

/*
** 密钥派生函数
**
** 从路径派生密钥
*/
static void deriveKey(
  const char *zPath,
  const unsigned char *masterKey,
  unsigned char *derivedKey
){
  /* 使用PBKDF2或简单hash */
  /* 这里使用简化的示例 */

  SHA256_CTX ctx;
  SHA256_Init(&ctx);

  /* 混合主密钥和路径 */
  SHA256_Update(&ctx, masterKey, 32);
  SHA256_Update(&ctx, zPath, strlen(zPath));

  SHA256_Final(derivedKey, &ctx);
}

/* ========== I/O方法表 ========== */

static const sqlite3_io_methods encIoMethods = {
  1,                       /* iVersion */
  encClose,                /* xClose */
  encRead,                 /* xRead */
  encWrite,                /* xWrite */
  encTruncate,             /* xTruncate */
  encSync,                 /* xSync */
  encFileSize,             /* xFileSize */
  encLock,                 /* xLock */
  encUnlock,               /* xUnlock */
  encCheckReservedLock,    /* xCheckReservedLock */
  encFileControl           /* xFileControl */
};

/*
** 注册加密VFS
**
** 使用示例
*/
int register_encrypted_vfs(const char *zKey){
  EncVFS *pEncVfs;
  sqlite3_vfs *pReal;

  /* ========== 获取默认VFS ========== */
  pReal = sqlite3_vfs_find(0);

  /* ========== 创建加密VFS ========== */
  pEncVfs = sqlite3_malloc(sizeof(EncVFS));

  /* 复制默认VFS */
  memcpy(&pEncVfs->base, pReal, sizeof(sqlite3_vfs));

  /* 设置名称 */
  pEncVfs->base.zName = "encrypted";
  pEncVfs->base.xOpen = encOpen;

  /* 保存真实VFS引用 */
  pEncVfs->pReal = pReal;

  /* 设置密钥 */
  memcpy(pEncVfs->key, zKey, 32);

  /* ========== 注册VFS ========== */
  return sqlite3_vfs_register(&pEncVfs->base, 1);
}

/* ========== 使用示例 ========== */

/*
int main(){
  const char *key = "my-32-byte-encryption-key!!!";

  // 注册加密VFS
  register_encrypted_vfs(key);

  // 使用加密VFS打开数据库
  sqlite3 *db;
  sqlite3_open_v2("test.db", &db,
    SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE,
    "encrypted");

  // 正常使用，所有数据自动加密/解密
  sqlite3_exec(db, "CREATE TABLE t1(a, b)", 0, 0, 0);

  sqlite3_close(db);

  return 0;
}
*/
```

### 内存数据库VFS

**源码**: `src/memdb.c`

```c
/*
** 内存数据库VFS
**
** 所有数据存储在内存中
*/

typedef struct MemFile {
  sqlite3_file base;
  unsigned char *aData;     /* 数据缓冲区 */
  sqlite3_int64 nData;      /* 数据大小 */
  sqlite3_int64 nSize;      /* 文件大小 */
} MemFile;

/*
** 写入内存文件
*/
static int memdbWrite(
  sqlite3_file *pFile,
  const void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  MemFile *p = (MemFile *)pFile;

  /* 检查是否需要扩展 */
  if( iOfst + iAmt > p->nSize ){
    /* 重新分配 */
    p->nSize = iOfst + iAmt;
    p->aData = sqlite3_realloc(p->aData, p->nSize);
  }

  /* 写入内存 */
  memcpy(&p->aData[iOfst], pBuf, iAmt);

  if( iOfst + iAmt > p->nData ){
    p->nData = iOfst + iAmt;
  }

  return SQLITE_OK;
}

/*
** 读取内存文件
*/
static int memdbRead(
  sqlite3_file *pFile,
  void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  MemFile *p = (MemFile *)pFile;

  if( iOfst >= p->nData ){
    /* 读取超出范围 */
    memset(pBuf, 0, iAmt);
    return SQLITE_IOERR_SHORT_READ;
  }

  /* 计算实际可读字节数 */
  int nCopy = iAmt;
  if( iOfst + nCopy > p->nData ){
    nCopy = p->nData - iOfst;
  }

  /* 复制数据 */
  memcpy(pBuf, &p->aData[iOfst], nCopy);

  /* 填充剩余部分 */
  if( nCopy < iAmt ){
    memset(&((char *)pBuf)[nCopy], 0, iAmt - nCopy);
  }

  return SQLITE_OK;
}
```

---

## VFS性能优化

### Zero-Copy优化

**源码**: `src/os_unix.c:5000-5500`

```c
/*
** Zero-Copy读取
**
** 避免从内核到用户空间的数据拷贝
**
** 源码：src/os_unix.c:5100-5300
**
** 使用mmap实现
*/
static int unixFetch(
  sqlite3_file *id,
  sqlite3_int64 iOfst,
  int iAmt,
  void **pp
){
  unixFile *p = (unixFile *)id;
  void *pMap;

  /* ========== 使用mmap映射文件 ========== */

  pMap = mmap(
    NULL,                    /* 地址（让系统选择）*/
    iAmt,                    /* 长度 */
    PROT_READ,               /* 只读 */
    MAP_PRIVATE,             /* 私有映射 */
    p->h,                     /* 文件描述符 */
    iOfst                    /* 偏移 */
  );

  if( pMap==MAP_FAILED ){
    /* 映射失败，回退到普通读取 */
    *pp = 0;
    return SQLITE_OK;
  }

  /* ========== 返回映射地址 ========== */

  *pp = pMap;

  return SQLITE_OK;
}

/*
** 释放映射
**
** 源码：src/os_unix.c:5300-5400
*/
static int unixUnfetch(
  sqlite3_file *id,
  sqlite3_int64 iOfst,
  void *pMap
){
  /* ========== 解除映射 ========== */
  munmap(pMap, 4096);  /* 页面大小 */

  return SQLITE_OK;
}
```

### 预分配优化

**源码**: `src/os_unix.c:4500-5000`

```c
/*
** 预分配文件空间
**
** 避免文件碎片，提高性能
**
** 源码：src/os_unix.c:4600-4800
*/
static int unixFileControl(
  sqlite3_file *id,
  int op,
  void *pArg
){
  unixFile *p = (unixFile *)id;

  switch( op ){
    case SQLITE_FCNTL_SIZE_HINT: {
      /* ========== 预分配文件大小 ========== */

      sqlite3_int64 nSize = *(sqlite3_int64 *)pArg;

      /* 使用fallocate预分配 */
      #ifdef HAVE_FALLOCATE
      fallocate(p->h, 0, 0, nSize);
      #endif

      /* 或使用posix_fallocate */
      #ifdef HAVE_POSIX_FALLOCATE
      posix_fallocate(p->h, 0, nSize);
      #endif

      return SQLITE_OK;
    }

    case SQLITE_FCNTL_SYNC: {
      /* ========== 同步到磁盘 ========== */
      return unixSync(id, SQLITE_SYNC_FULL);
    }

    default:
      return SQLITE_OK;
  }
}

/*
** 批量写入优化
**
** 减少系统调用次数
*/
static int batchWrite(
  unixFile *p,
  const void *pBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  int rc = SQLITE_OK;
  int offset = 0;

  /* ========== 分批写入 ========== */

  while( offset < iAmt ){
    int toWrite = iAmt - offset;

    /* 限制每次写入大小 */
    if( toWrite > 1024 * 1024 ){  /* 1MB */
      toWrite = 1024 * 1024;
    }

    /* 写入 */
    rc = unixWrite(
      (sqlite3_file *)p,
      (const char *)pBuf + offset,
      toWrite,
      iOfst + offset
    );

    if( rc!=SQLITE_OK ){
      break;
    }

    offset += toWrite;
  }

  return rc;
}
```

---

## 总结

### VFS接口总结

| 方法 | 功能 | 必须实现 |
|------|------|----------|
| xOpen | 打开文件 | ✅ |
| xDelete | 删除文件 | ✅ |
| xAccess | 检查文件存在 | ✅ |
| xFullPathname | 获取完整路径 | ✅ |
| xRead | 读取数据 | ✅ |
| xWrite | 写入数据 | ✅ |
| xTruncate | 截断文件 | ✅ |
| xSync | 同步到磁盘 | ✅ |
| xFileSize | 获取文件大小 | ✅ |
| xLock/xUnlock | 加锁/解锁 | ✅ |
| xCheckReservedLock | 检查保留锁 | ✅ |
| xShmMap | 映射共享内存 | WAL |
| xFetch | Zero-copy读取 | 可选 |

### 自定义VFS场景

1. **加密存储** - 透明加密/解密
2. **压缩存储** - 自动压缩/解压
3. **网络存储** - NFS、S3等
4. **内存缓存** - 只读缓存层
5. **测试模拟** - Mock VFS进行测试

---

**相关阅读**:
- [B-tree平衡与分裂算法详解](./B-tree平衡与分裂算法详解.md)
- [页面缓存系统深度剖析](./页面缓存系统深度剖析.md)
- [WAL模式深度剖析-事务与并发](./WAL模式深度剖析-事务与并发.md)
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)

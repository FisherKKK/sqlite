# SQLite错误处理机制完全解析

> 深入理解SQLite错误码系统、错误消息处理和恢复机制

---

## 目录

1. [错误处理概述](#错误处理概述)
2. [错误码系统](#错误码系统)
3. [错误消息机制](#错误消息机制)
4. [错误处理流程](#错误处理流程)
5. [异常处理](#异常处理)
6. [忙等待处理](#忙等待处理)
7. [错误诊断工具](#错误诊断工具)
8. [最佳实践](#最佳实践)

---

## 错误处理概述

### 错误处理架构

**源码位置：src/sqlite.h**

```
┌──────────────────────────────────────────────────────────────┐
│                   SQLite错误处理架构                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  错误分类                                                    │
│  ├── 成功(SQLITE_OK)                                        │
│  ├── 错误码                                                 │
│  │   ├── 基础错误码(0-26)                                   │
│  │   └─ 扩展错误码                                          │
│  └── 警告/结果                                              │
│                                                              │
│  错误来源                                                    │
│  ├── SQL语法错误                                            │
│  ├── 约束违反                                                │
│  ├── I/O错误                                                │
│  ├── 内存不足                                                │
│  ├── 数据库损坏                                              │
│  └── 锁冲突                                                  │
│                                                              │
│  错误处理                                                    │
│  ├── 返回码检查                                              │
│  ├── 错误消息获取                                            │
│  ├── 清理资源                                                │
│  └─ 重试/恢复                                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 错误码定义

**源码位置：src/sqlite.h**

```c
/*
** 错误码定义
** 源码位置: src/sqlite.h
**
** SQLite使用整数错误码
** 0 = 成功
** 正数 = 错误/警告
**
** 基础错误码: 0-26
** 扩展错误码: >= 100
*/
#define SQLITE_OK           0   /* 成功 */
#define SQLITE_ERROR        1   /* SQL错误或缺失数据库 */
#define SQLITE_INTERNAL     2   /* 内部逻辑错误 */
#define SQLITE_PERM         3   /* 权限被拒绝 */
#define SQLITE_ABORT        4   /* 回调函数请求中止 */
#define SQLITE_BUSY         5   /* 数据库文件被锁定 */
#define SQLITE_LOCKED       6   /* 表中的一个或多个表被锁定 */
#define SQLITE_NOMEM        7   /* malloc()失败 */
#define SQLITE_READONLY     8   /* 尝试写入只读数据库 */
#define SQLITE_INTERRUPT    9   /* 操作被sqlite3_interrupt()中止 */
#define SQLITE_IOERR       10   /* 磁盘I/O错误 */
#define SQLITE_CORRUPT     11   /* 数据库磁盘映像不正确 */
#define SQLITE_NOTFOUND    12   /* sqlite3_file_control()找不到文件名 */
#define SQLITE_FULL        13   /* 插入失败,数据库已满 */
#define SQLITE_CANTOPEN    14   /* 无法打开数据库文件 */
#define SQLITE_PROTOCOL    15   /* 数据库锁定协议错误 */
#define SQLITE_EMPTY       16   /* 数据库为空 */
#define SQLITE_SCHEMA      17   /* 数据库Schema已更改 */
#define SQLITE_TOOBIG      18   /* 字符串或BLOB超出大小限制 */
#define SQLITE_CONSTRAINT  19   /* 违反约束 */
#define SQLITE_MISMATCH    20   /* 数据类型不匹配 */
#define SQLITE_MISUSE      21   /* 库使用不当 */
#define SQLITE_NOLFS       22   /* 使用了不支持的OS特性 */
#define SQLITE_AUTH        23   /* 授权被拒绝 */
#define SQLITE_FORMAT      24   /* 辅助数据库格式错误 */
#define SQLITE_RANGE       25   /* 2nd参数绑定越界 */
#define SQLITE_NOTADB      26   /* 文件不是数据库 */

/*
** 扩展错误码
** 更详细的错误信息
** 格式: (基础错误码 | (扩展错误码 << 8))
*/
#define SQLITE_IOERR_READ              (SQLITE_IOERR | (1<<8))
#define SQLITE_IOERR_SHORT_READ        (SQLITE_IOERR | (2<<8))
#define SQLITE_IOERR_WRITE             (SQLITE_IOERR | (3<<8))
#define SQLITE_IOERR_FSYNC             (SQLITE_IOERR | (4<<8))
#define SQLITE_IOERR_DIR_FSYNC         (SQLITE_IOERR | (5<<8))
#define SQLITE_IOERR_TRUNCATE          (SQLITE_IOERR | (6<<8))
#define SQLITE_IOERR_FSTAT             (SQLITE_IOERR | (7<<8))
#define SQLITE_IOERR_UNLOCK            (SQLITE_IOERR | (8<<8))
#define SQLITE_IOERR_RDLOCK            (SQLITE_IOERR | (9<<8))
#define SQLITE_IOERR_DELETE            (SQLITE_IOERR | (10<<8))
#define SQLITE_IOERR_BLOCKED           (SQLITE_IOERR | (11<<8))

#define SQLITE_CONSTRAINT_PRIMARYKEY   (SQLITE_CONSTRAINT | (1<<8))
#define SQLITE_CONSTRAINT_TRIGGER      (SQLITE_CONSTRAINT | (2<<8))
#define SQLITE_CONSTRAINT_UNIQUE       (SQLITE_CONSTRAINT | (3<<8))
#define SQLITE_CONSTRAINT_VCHECK       (SQLITE_CONSTRAINT | (4<<8))
#define SQLITE_CONSTRAINT_FOREIGNKEY   (SQLITE_CONSTRAINT | (5<<8))
```

---

## 错误码系统

### 错误码分类

**源码位置：src/sqlite.h**

```c
/*
** 错误码分类函数
** 源码位置: src/sqlite.c
*/

/*
** 提取基础错误码
** 从扩展错误码中提取基础错误码
*/
int sqlite3_errcode(
  sqlite3 *db                  /* 数据库连接 */
){
  return db ? db->errCode : SQLITE_NOMEM;
}

/*
** 提取扩展错误码
** 返回完整的扩展错误码
*/
int sqlite3_extended_errcode(
  sqlite3 *db                  /* 数据库连接 */
){
  return db ? db->errCode : SQLITE_NOMEM;
}

/*
** 错误码分类函数
** 源码位置: src/sqlite.c
*/
int sqlite3_error_offset(
  sqlite3 *db                  /* 数据库连接 */
){
  return db ? db->errOffset : -1;
}

/*
** 错误码字符串表示
** 返回错误码的英文描述
*/
const char *sqlite3_errstr(
  int rc                        /* 错误码 */
){
  static const char *aErr[] = {
    /* SQLITE_OK */           "not an error",
    /* SQLITE_ERROR */        "SQL logic error",
    /* SQLITE_INTERNAL */     "internal logic error",
    /* SQLITE_PERM */         "access permission denied",
    /* SQLITE_ABORT */        "callback requested query abort",
    /* SQLITE_BUSY */         "database is locked",
    /* SQLITE_LOCKED */       "database table is locked",
    /* SQLITE_NOMEM */        "out of memory",
    /* SQLITE_READONLY */     "attempt to write a readonly database",
    /* SQLITE_INTERRUPT */    "interrupted",
    /* SQLITE_IOERR */        "disk I/O error",
    /* SQLITE_CORRUPT */      "database disk image is malformed",
    /* SQLITE_NOTFOUND */     "unknown operation",
    /* SQLITE_FULL */         "database is full",
    /* SQLITE_CANTOPEN */     "unable to open database file",
    /* SQLITE_PROTOCOL */     "locking protocol",
    /* SQLITE_EMPTY */        "database is empty",
    /* SQLITE_SCHEMA */       "database schema has changed",
    /* SQLITE_TOOBIG */       "string or blob too big",
    /* SQLITE_CONSTRAINT */   "constraint failed",
    /* SQLITE_MISMATCH */     "data type mismatch",
    /* SQLITE_MISUSE */       "library routine called out of sequence",
    /* SQLITE_NOLFS */        "large file support is disabled",
    /* SQLITE_AUTH */         "authorization denied",
    /* SQLITE_FORMAT */       "auxiliary database format error",
    /* SQLITE_RANGE */        "bind parameter index out of range",
    /* SQLITE_NOTADB */       "file is not a database",
  };

  if( rc>=0 && rc<sizeof(aErr)/sizeof(aErr[0]) ){
    return aErr[rc];
  }
  return "unknown error";
}
```

---

## 错误消息机制

### 错误消息存储

**源码位置：src/sqliteInt.h**

```c
/*
** 数据库连接结构
** 包含错误信息
** 源码位置: src/sqliteInt.h
*/
struct sqlite3 {
  int errCode;                 /* 最近错误码 */
  int errMask;                 /* 错误掩码 */
  int errMsgno;                /* errno错误 */
  char *zErrMsg;               /* 错误消息 */
  int nErr;                    /* 错误计数 */

  /* 扩展错误信息 */
  u8 trace;                    /* 追踪标志 */
  u8 mTrace;                   /* 追踪标志 */
};

/*
** 设置错误消息
** 源码位置: src/main.c
*/
void sqlite3Error(
  sqlite3 *db,
  int err_code,
  const char *zFormat,         /* printf格式 */
  ...                          /* 可变参数 */
){
  va_list ap;
  char *zMsg;

  /* 1. 设置错误码 */
  db->errCode = err_code;

  /* 2. 释放旧消息 */
  sqlite3_free(db->zErrMsg);
  db->zErrMsg = 0;

  /* 3. 格式化新消息 */
  va_start(ap, zFormat);
  zMsg = sqlite3_vmprintf(zFormat, ap);
  va_end(ap);

  /* 4. 存储消息 */
  if( zMsg ){
    db->zErrMsg = zMsg;
  }

  /* 5. 增加错误计数 */
  db->nErr++;
}

/*
** 获取错误消息
** 源码位置: src/main.c
*/
const char *sqlite3_errmsg(
  sqlite3 *db                  /* 数据库连接 */
){
  if( !db ){
    return "out of memory";
  }

  /* 如果没有消息,生成默认消息 */
  if( !db->zErrMsg ){
    return sqlite3_errstr(db->errCode);
  }

  return db->zErrMsg;
}

/*
** 获取扩展错误消息
** 包含更多信息
** 源码位置: src/main.c
*/
const char *sqlite3_errmsg16(
  sqlite3 *db                  /* 数据库连接 */
){
  /* 返回UTF-16编码的错误消息 */
  /* ... */
  return 0;
}
```

### 错误消息生成

**源码位置：src/vdbe.c**

```c
/*
** VDBE错误处理
** 源码位置: src/vdbe.c
*/

/*
** 设置VDBE错误
** 源码位置: src/vdbe.c
*/
static int vdbeError(
  Vdbe *p,                     /* VDBE */
  int rc,                      /* 错误码 */
  const char *zFormat,         /* 格式字符串 */
  ...                          /* 可变参数 */
){
  va_list ap;
  char *zMsg;

  /* 1. 设置错误码 */
  p->rc = rc;

  /* 2. 格式化消息 */
  va_start(ap, zFormat);
  zMsg = sqlite3_vmprintf(zFormat, ap);
  va_end(ap);

  /* 3. 存储到数据库连接 */
  if( p->db ){
    sqlite3Error(p->db, rc, "%s", zMsg);
  }

  sqlite3_free(zMsg);
  return rc;
}

/*
** 抛出错误(abort due to error)
** 源码位置: src/vdbe.c
*/
abort_due_to_error:
  {
    /* 1. 记录错误 */
    p->rc = rc;

    /* 2. 设置错误消息 */
    if( zErrMsg ){
      sqlite3Error(p->db, rc, "%s", zErrMsg);
    }

    /* 3. 跳转到错误处理 */
    goto vdbe_return;
  }

/*
** 操作码: Halt
** 停止VDBE执行并返回错误码
** 源码位置: src/vdbe.c
*/
case OP_Halt: {
  /* 输入:
   * P1: 错误码
   * P2: 跳转目标
   * P3: 错误描述
   */

  /* 1. 设置返回值 */
  p->rc = pOp->p1;

  /* 2. 如果是错误 */
  if( pOp->p1!=SQLITE_OK ){
    /* 设置错误消息 */
    if( pOp->p4.z ){
      sqlite3Error(p->db, pOp->p1, "%s", pOp->p4.z);
    }

    /* 跳转到错误处理 */
    pc = pOp->p2 - 1;
  }else{
    /* 正常结束 */
    goto vdbe_return;
  }

  break;
}
```

---

## 错误处理流程

### 标准错误处理

**源码位置：src/sqlite.c**

```c
/*
** 标准错误处理流程
*/

/*
** 示例1: 执行SQL并处理错误
** 源码位置: src/shell.c
*/
static int execute_sql(
  sqlite3 *db,
  const char *zSql
){
  int rc;
  char *zErrMsg = 0;

  /* 1. 执行SQL */
  rc = sqlite3_exec(db, zSql, 0, 0, &zErrMsg);

  /* 2. 检查错误码 */
  if( rc!=SQLITE_OK ){
    /* 3. 处理错误 */
    fprintf(stderr, "SQL error: %d: %s\n", rc, zErrMsg);
    fprintf(stderr, "SQL: %s\n", zSql);

    /* 4. 清理错误消息 */
    sqlite3_free(zErrMsg);

    /* 5. 返回错误码 */
    return rc;
  }

  /* 成功 */
  return SQLITE_OK;
}

/*
** 示例2: 准备语句错误处理
** 源码位置: src/sqlite.c
*/
static int prepare_and_execute(
  sqlite3 *db,
  const char *zSql
){
  sqlite3_stmt *pStmt;
  int rc;

  /* 1. 准备语句 */
  rc = sqlite3_prepare_v2(db, zSql, -1, &pStmt, 0);
  if( rc!=SQLITE_OK ){
    /* 错误处理 */
    fprintf(stderr, "Prepare failed: %s\n", sqlite3_errmsg(db));
    return rc;
  }

  /* 2. 绑定参数(可能失败) */
  /* ... */

  /* 3. 执行(可能失败) */
  while( (rc = sqlite3_step(pStmt))==SQLITE_ROW ){
    /* 处理行 */
  }

  /* 4. 检查执行结果 */
  if( rc!=SQLITE_DONE && rc!=SQLITE_OK ){
    /* 执行错误 */
    fprintf(stderr, "Execution failed: %s\n", sqlite3_errmsg(db));

    /* 5. 清理 */
    sqlite3_finalize(pStmt);
    return rc;
  }

  /* 6. 清理 */
  sqlite3_finalize(pStmt);

  return SQLITE_OK;
}
```

### 错误恢复

```c
/*
** 错误恢复机制
*/

/*
** 忙等待重试
** 源码位置: src/sqlite.c
*/
static int execute_with_retry(
  sqlite3 *db,
  const char *zSql,
  int max_retry,
  int retry_delay_ms
){
  int rc;
  int retry = 0;

  while( retry<=max_retry ){
    /* 1. 执行SQL */
    rc = sqlite3_exec(db, zSql, 0, 0, 0);

    /* 2. 检查是否是BUSY/LOCKED错误 */
    if( rc==SQLITE_BUSY || rc==SQLITE_LOCKED ){
      /* 等待后重试 */
      retry++;
      sqlite3_sleep(retry_delay_ms);
      continue;
    }

    /* 其他错误: 直接返回 */
    break;
  }

  return rc;
}

/*
** 数据库损坏恢复
** 源码位置: src/vacuum.c
*/
static int recover_corrupt_db(
  const char *zDbFile,
  const char *zRecoverFile
){
  sqlite3 *db;
  int rc;

  /* 1. 尝试打开数据库 */
  rc = sqlite3_open(zDbFile, &db);

  if( rc==SQLITE_CORRUPT ){
    /* 2. 数据库损坏,尝试恢复 */

    /* 导出可读数据 */
    rc = sqlite3_exec(db,
      "SELECT sql FROM sqlite_master WHERE type='table';",
      export_schema_callback,
      0,
      0
    );

    /* 3. 创建新数据库 */
    /* ... */
  }

  sqlite3_close(db);
  return rc;
}
```

---

## 异常处理

### 约束违反处理

**源码位置：src/vdbe.c**

```c
/*
** 约束违反错误处理
** 源码位置: src/vdbe.c
*/

/*
** UNIQUE约束违反
** 源码位置: src/vdbe.c
*/
case OP_IdxInsert: {
  /* 输入:
   * P2: 寄存器(键)
   * P3: 是否检查uniqueness
   */

  /* 1. 尝试插入 */
  rc = sqlite3BtreeIdxInsert(pCrsr, zKey, nKey, 0, 0);

  /* 2. 检查错误 */
  if( rc==SQLITE_CONSTRAINT ){
    /* 3. UNIQUE约束违反 */
    if( pOp->p3 & OPFLAG_NCHANGE ){
      /* 设置错误消息 */
      sqlite3VdbeError(p,
        "UNIQUE constraint failed: %s.%s",
        pOp->p4.z,  /* 表名 */
        ""           /* 列名 */
      );
      rc = SQLITE_CONSTRAINT_UNIQUE;
      goto abort_due_to_error;
    }
  }

  break;
}

/*
** CHECK约束违反
** 源码位置: src/vdbe.c
*/
case OP_Check: {
  /* 输入: P4: CHECK表达式 */

  /* 1. 计算表达式 */
  rc = sqlite3ExprCode(pParse, pExpr, pOp->p1);

  /* 2. 检查结果 */
  if( (pMem->flags & MEM_Null) ||
      (pMem->flags & MEM_Int && pMem->u.i==0) ){
    /* CHECK失败 */
    sqlite3VdbeError(p,
      "CHECK constraint failed: %s",
      pExpr->u.zToken
    );
    rc = SQLITE_CONSTRAINT_CHECK;
    goto abort_due_to_error;
  }

  break;
}

/*
** NOT NULL约束违反
** 源码位置: src/vdbe.c
*/
case OP_NotNull: {
  /* 输入: P1: 寄存器 */

  Mem *pReg = &aMem[pOp->p1];

  /* 检查是否为NULL */
  if( (pReg->flags & MEM_Null) ){
    /* NOT NULL违反 */
    sqlite3VdbeError(p,
      "NOT NULL constraint failed: %s.%s",
      pOp->p4.z,
      ""
    );
    rc = SQLITE_CONSTRAINT_NOTNULL;
    goto abort_due_to_error;
  }

  break;
}
```

---

## 忙等待处理

### BUSY错误处理

**源码位置：src/sqlite.c**

```c
/*
** BUSY/LOCKED错误处理
** 源码位置: src/sqlite.c
*/

/*
** 超时处理器
** 源码位置: src/sqlite.c
*/
int sqlite3_busy_handler(
  sqlite3 *db,                 /* 数据库连接 */
  int (*xBusyHandler)(void*, int),  /* 忙回调 */
  void *pArg                   /* 回调参数 */
){
  /* 设置忙处理器 */
  db->xBusyHandler = xBusyHandler;
  db->pBusyHandlerArg = pArg;
  return SQLITE_OK;
}

/*
** 默认忙处理器
** 源码位置: src/sqlite.c
*/
static int default_busy_handler(
  void *pArg,                 /* 参数 */
  int count                    /* 已重试次数 */
){
  /* 最多重试N次 */
  if( count>5 ) return 0;

  /* 等待1秒 */
  sqlite3_sleep(1000);
  return 1;
}

/*
** 超时设置
** 源码位置: src/sqlite.c
*/
int sqlite3_busy_timeout(
  sqlite3 *db,                 /* 数据库连接 */
  int ms                       /* 毫秒超时 */
){
  /* 1. 设置忙处理器 */
  if( ms>0 ){
    sqlite3_busy_handler(db,
      (int(*)(void*,int))sqlite3BusyHandler,
      (void*)ms);
  }else{
    /* 清除忙处理器 */
    sqlite3_busy_handler(db, 0, 0);
  }

  return SQLITE_OK;
}

/*
** 内置忙处理器
** 源码位置: src/sqlite.c
*/
int sqlite3BusyHandler(
  void *pArg,
  int count
){
  int ms = (int)(intptr_t)pArg;
  int max_retry = ms / 100;

  if( count>max_retry ) return 0;

  sqlite3_sleep(100);
  return 1;
}
```

### 死锁处理

```c
/*
** 死锁检测与避免
*/

/*
** 死锁检测
** 源码位置: src/btree.c
*/
static int detect_deadlock(
  Btree *pBt
){
  /* 检测循环等待 */
  /* ... */

  return 0;  /* 无死锁 */
}

/*
** 死锁避免
** 源码位置: src/btree.c
*/
static int avoid_deadlock(
  Btree *pBt
){
  /* 避免死锁策略:
   * 1. 统一加锁顺序
   * 2. 超时机制
   * 3. 试锁-回退
   */

  /* 尝试获取锁 */
  int rc = try_lock(pBt);
  if( rc==SQLITE_BUSY ){
    /* 回退,等待后重试 */
    sqlite3_sleep(100);
    rc = try_lock(pBt);
  }

  return rc;
}
```

---

## 错误诊断工具

### PRAGMA integrity_check

```sql
-- 数据库完整性检查

-- 1. 基本检查
PRAGMA integrity_check;

-- 2. 快速检查
PRAGMA quick_check;

-- 3. 检查单个表
PRAGMA integrity_check('users');

-- 4. 详细检查
PRAGMA integrity_check(10000);  -- 最多10000个错误

-- 5. 外键检查
PRAGMA foreign_key_check;

-- 6. 索引检查
PRAGMA index_list('users');
PRAGMA index_info('idx_users_email');

-- 示例: 自动修复脚本
SELECT ('Error: ' || msg) AS error
FROM pragma_integrity_check
WHERE msg IS NOT NULL;
```

### 错误日志

```c
/*
** 错误日志配置
** 源码位置: src/main.c
*/

/*
** 设置错误日志
** 源码位置: src/main.c
*/
void sqlite3_config_log(
  void (*xLog)(void*, int, const char*),
  void *pArg
){
  /* 设置日志回调 */
  /* ... */
}

/*
** 自定义日志函数
** 源码位置: src/main.c
*/
static void my_log_handler(
  void *pArg,
  int errCode,
  const char *zMsg
){
  /* 记录到文件 */
  FILE *f = fopen("sqlite_errors.log", "a");
  fprintf(f, "[%d] %s\n", errCode, zMsg);
  fclose(f);

  /* 或发送到监控系统 */
  /* send_to_monitoring(errCode, zMsg); */
}

/* 使用 */
sqlite3_config(SQLITE_CONFIG_LOG, my_log_handler, NULL);
```

---

## 最佳实践

### 错误处理最佳实践

```c
/*
** 推荐的错误处理模式
*/

/* 1. 总是检查返回值 */
int safe_execute(
  sqlite3 *db,
  const char *zSql
){
  int rc;

  rc = sqlite3_exec(db, zSql, 0, 0, 0);
  if( rc!=SQLITE_OK ){
    /* 记录错误 */
    log_error(db, rc, zSql);
    return rc;
  }

  return SQLITE_OK;
}

/* 2. 使用RAII模式管理资源 */
typedef struct {
  sqlite3 *db;
  sqlite3_stmt *stmt;
} QueryContext;

void query_cleanup(
  QueryContext *ctx
){
  if( ctx->stmt ){
    sqlite3_finalize(ctx->stmt);
    ctx->stmt = 0;
  }
  if( ctx->db ){
    sqlite3_close(ctx->db);
    ctx->db = 0;
  }
}

int safe_query(
  const char *zDb,
  const char *zSql
){
  QueryContext ctx = {0, 0};
  int rc;

  /* 打开数据库 */
  rc = sqlite3_open(zDb, &ctx.db);
  if( rc!=SQLITE_OK ) goto cleanup;

  /* 准备语句 */
  rc = sqlite3_prepare_v2(ctx.db, zSql, -1, &ctx.stmt, 0);
  if( rc!=SQLITE_OK ) goto cleanup;

  /* 执行 */
  while( (rc = sqlite3_step(ctx.stmt))==SQLITE_ROW ){
    /* 处理行 */
  }

  if( rc!=SQLITE_DONE ) goto cleanup;

cleanup:
  query_cleanup(&ctx);
  return rc;
}

/* 3. 使用自定义错误处理 */
typedef int (*ErrorHandler)(
  sqlite3 *db,
  int rc,
  const char *zSql,
  void *pCtx
);

int execute_with_handler(
  sqlite3 *db,
  const char *zSql,
  ErrorHandler handler,
  void *pCtx
){
  int rc;

  rc = sqlite3_exec(db, zSql, 0, 0, 0);
  if( rc!=SQLITE_OK ){
    /* 调用错误处理器 */
    if( handler ){
      return handler(db, rc, zSql, pCtx);
    }
  }

  return rc;
}

/* 4. 事务错误处理 */
int transaction_execute(
  sqlite3 *db,
  const char **statements,
  int nStmt
){
  int rc;
  int i;

  /* 开始事务 */
  rc = sqlite3_exec(db, "BEGIN;", 0, 0, 0);
  if( rc!=SQLITE_OK ) return rc;

  /* 执行语句 */
  for(i=0; i<nStmt; i++){
    rc = sqlite3_exec(db, statements[i], 0, 0, 0);
    if( rc!=SQLITE_OK ){
      /* 回滚 */
      sqlite3_exec(db, "ROLLBACK;", 0, 0, 0);
      return rc;
    }
  }

  /* 提交 */
  rc = sqlite3_exec(db, "COMMIT;", 0, 0, 0);
  return rc;
}
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| src/sqlite.h | 错误码定义 |
| src/sqliteInt.h | 内部错误处理 |
| src/main.c | 错误消息 |
| src/vdbe.c | VDBE错误 |

### 关键函数

**源码位置：src/**


int sqlite3_errcode(sqlite3*);
int sqlite3_extended_errcode(sqlite3*);
const char *sqlite3_errmsg(sqlite3*);
const char *sqlite3_errstr(int);
void sqlite3Error(sqlite3*, int, const char*, ...);

---

## 延伸阅读

- [数据库完整性检查完全解析.md](./数据库完整性检查完全解析.md) - 完整性检查
- [数据库恢复与修复机制完全解析.md](./数据库恢复与修复机制完全解析.md) - 恢复机制
- [触发器系统实现完全解析.md](./触发器系统实现完全解析.md) - 触发器错误
- [Upsert冲突处理机制完全解析.md](./Upsert冲突处理机制完全解析.md) - 冲突解决

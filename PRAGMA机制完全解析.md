# PRAGMA机制完全解析

> ⚙️ SQLite PRAGMA命令与配置完全指南

---

## 📖 目录

- [PRAGMA概述](#pragma概述)
- [PRAGMA实现原理](#pragma实现原理)
- [常用PRAGMA命令](#常用pragma命令)
- [自定义PRAGMA](#自定义pragma)
- [PRAGMA最佳实践](#pragma最佳实践)

---

## PRAGMA概述

### PRAGMA命令

**源码**: `src/pragma.c:100-500`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite PRAGMA命令                                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  作用：                                                  │
│  - 修改SQLite操作参数                                   │
│  - 查询当前配置                                         │
│  - 执行特定操作                                         │
│                                                          │
│  分类：                                                  │
│  1. 查询PRAGMA                                          │
│     PRAGMA pragma_name;                                 │
│     返回当前值                                         │
│                                                          │
│  2. 设置PRAGMA                                          │
│     PRAGMA pragma_name = value;                         │
│     修改配置                                           │
│                                                          │
│  3. 函数调用PRAGMA                                       │
│     PRAGMA function_name(args);                         │
│     执行特定操作                                       │
│                                                          │
│  作用域：                                                │
│  - 连接级：影响当前连接                                 │
│  - 数据库级：影响指定数据库                             │
│  - 全局：影响所有连接（有限）                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### PRAGMA语法

**源码**: `src/parse.y:3000-3500`

```sql
-- ========== PRAGMA语法 ==========

-- 语法1：查询PRAGMA
PRAGMA pragma_name;

-- 示例
PRAGMA page_size;
PRAGMA cache_size;
PRAGMA journal_mode;

-- 语法2：设置PRAGMA
PRAGMA pragma_name = value;

-- 示例
PRAGMA page_size = 4096;
PRAGMA cache_size = -2000;
PRAGMA synchronous = NORMAL;

-- 语法3：指定数据库
PRAGMA database.pragma_name;
PRAGMA database.pragma_name = value;

-- 示例
PRAGMA main.page_size;
PRAGMA temp.cache_size = -1000;

-- 语法4：函数调用
PRAGMA function_name(value);

-- 示例
PRAGMA table_info(table_name);
PRAGMA index_list(table_name);
PRAGMA foreign_key_list(table_name);
```

---

## PRAGMA实现原理

### PRAGMA解析

**源码**: `src/pragma.c:500-1000`

```c
/*
** PRAGMA处理函数
**
** 源码：src/pragma.c:600-900
**
** 处理PRAGMA命令
*/
void sqlite3Pragma(
  Parse *pParse,            /* 解析上下文 */
  Token *pId1,              /* 第一个ID（数据库名或PRAGMA名）*/
  Token *pId2,              /* 第二个ID（PRAGMA名）*/
  Token *pValue,            /* 值（可选）*/
  int minusFlag             /* 是否为减号 */
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  char *zLeft;              /* 左侧（数据库名或PRAGMA名）*/
  char *zRight;             /* 右侧（PRAGMA名或值）*/
  const char *zDb = 0;      /* 数据库名 */

  /* ========== 提取标识符 ========== */

  zLeft = sqlite3NameFromToken(pParse->db, pId1);

  if( pId2 ){
    /* 有两个标识符 */
    zRight = sqlite3NameFromToken(pParse->db, pId2);

    /* 检查zLeft是否为数据库名 */
    if( !sqlite3StrICmp(zLeft, "main") ||
        !sqlite3StrICmp(zLeft, "temp") ){
      zDb = zLeft;
      zLeft = zRight;
      zRight = 0;
    }
  }

  /* ========== 查找PRAGMA处理函数 ========== */

  /* PRAGMA定义表 */
  const PragmaName *pName;

  for(pName = pragmaNameList; pName->zName; pName++){
    if( sqlite3StrICmp(zLeft, pName->zName)==0 ){
      /* 找到匹配的PRAGMA */
      break;
    }
  }

  if( !pName->zName ){
    /* 未找到 */
    sqlite3ErrorMsg(pParse, "unknown PRAGMA: %s", zLeft);
    goto pragma_out;
  }

  /* ========== 调用PRAGMA处理函数 ========== */

  if( pValue ){
    /* ========== 有值：设置PRAGMA ========== */

    if( pName->xSet ){
      /* 调用设置函数 */
      pName->xSet(pParse, zDb, pValue, minusFlag);
    }else{
      sqlite3ErrorMsg(pParse, "PRAGMA %s is read-only", zLeft);
    }

  }else{
    /* ========== 无值：查询PRAGMA ========== */

    if( pName->xGet ){
      /* 调用查询函数 */
      pName->xGet(pParse, zDb);
    }else{
      sqlite3ErrorMsg(pParse, "PRAGMA %s is write-only", zLeft);
    }
  }

pragma_out:
  sqlite3_free(zLeft);
  if( zRight ) sqlite3_free(zRight);
}

/*
** PRAGMA定义
**
** 源码：src/pragma.c:100-500
**
** PRAGMA名称与处理函数的映射
*/
typedef struct PragmaName {
  const char *zName;        /* PRAGMA名称 */
  int (*xGet)(Parse *, const char *);     /* 查询函数 */
  int (*xSet)(Parse *, const char *, Token *, int);  /* 设置函数 */
} PragmaName;

/* PRAGMA定义表 */
static const PragmaName pragmaNameList[] = {
  { "page_size",          PragmaPageSize_Get, PragmaPageSize_Set },
  { "cache_size",          PragmaCacheSize_Get, PragmaCacheSize_Set },
  { "journal_mode",        PragmaJournalMode_Get, PragmaJournalMode_Set },
  { "synchronous",         PragmaSynchronous_Get, PragmaSynchronous_Set },
  { "foreign_keys",        PragmaForeignKey_Get, PragmaForeignKey_Set },
  { "auto_vacuum",         PragmaAutoVacuum_Get, PragmaAutoVacuum_Set },
  /* ... 更多PRAGMA ... */
  { 0, 0, 0 }  /* 结束标记 */
};
```

### PRAGMA处理函数示例

**源码**: `src/pragma.c:1000-2000`

```c
/*
** page_size PRAGMA
**
** 源码：src/pragma.c:1100-1300
**
** 查询或设置页面大小
*/
static int PragmaPageSize_Get(
  Parse *pParse,
  const char *zDb
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  int iDb;

  /* ========== 获取数据库索引 ========== */

  iDb = sqlite3FindDbName(pParse->db, zDb);

  /* ========== 读取页面大小 ========== */

  sqlite3VdbeAddOp2(v, OP_PageSize, 0, 0);

  /* 返回结果 */
  sqlite3VdbeAddOp2(v, OP_ResultRow, 1, 0);

  return SQLITE_OK;
}

static int PragmaPageSize_Set(
  Parse *pParse,
  const char *zDb,
  Token *pValue,
  int minusFlag
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  int iDb;
  int pageSize;

  /* ========== 解析值 ========== */

  if( minusFlag ){
    /* 负数，转换为正数 */
    pageSize = -atoi(pValue->z);
  }else{
    pageSize = atoi(pValue->z);
  }

  /* ========== 验证页面大小 ========== */

  if( pageSize!=512 && pageSize!=1024 && pageSize!=2048 &&
      pageSize!=4096 && pageSize!=8192 && pageSize!=16384 &&
      pageSize!=32768 && pageSize!=65536 ){
    sqlite3ErrorMsg(pParse, "bad page size: %d", pageSize);
    return SQLITE_ERROR;
  }

  /* ========== 设置页面大小 ========== */

  iDb = sqlite3FindDbName(pParse->db, zDb);

  /* 只能对空数据库设置 */
  sqlite3VdbeAddOp3(v, OP_PageSize, iDb, pageSize, 0);

  return SQLITE_OK;
}

/*
** cache_size PRAGMA
**
** 源码：src/pragma.c:1300-1500
**
** 查询或设置缓存大小
*/
static int PragmaCacheSize_Get(
  Parse *pParse,
  const char *zDb
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  int iDb;

  iDb = sqlite3FindDbName(pParse->db, zDb);

  /* ========== 读取缓存大小 ========== */

  /* 从PCache获取 */
  sqlite3VdbeAddOp2(v, OP_CacheSize, iDb, 0);

  /* 返回结果 */
  sqlite3VdbeAddOp2(v, OP_ResultRow, 1, 0);

  return SQLITE_OK;
}

static int PragmaCacheSize_Set(
  Parse *pParse,
  const char *zDb,
  Token *pValue,
  int minusFlag
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  int iDb;
  int cacheSize;

  /* ========== 解析值 ========== */

  if( minusFlag ){
    /* 负数表示KB */
    cacheSize = -atoi(pValue->z);
  }else{
    /* 正数表示页面数 */
    cacheSize = atoi(pValue->z);
  }

  /* ========== 设置缓存大小 ========== */

  iDb = sqlite3FindDbName(pParse->db, zDb);

  sqlite3VdbeAddOp3(v, OP_CacheSize, iDb, cacheSize, minusFlag);

  return SQLITE_OK;
}

/*
** journal_mode PRAGMA
**
** 源码：src/pragma.c:1500-1800
**
** 查询或设置日志模式
*/
static int PragmaJournalMode_Get(
  Parse *pParse,
  const char *zDb
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  int iDb;

  iDb = sqlite3FindDbName(pParse->db, zDb);

  /* ========== 读取日志模式 ========== */

  /* 从Pager读取 */
  sqlite3VdbeAddOp2(v, OP_JournalMode, iDb, 0);

  /* 返回结果 */
  sqlite3VdbeAddOp2(v, OP_ResultRow, 1, 0);

  return SQLITE_OK;
}

static int PragmaJournalMode_Set(
  Parse *pParse,
  const char *zDb,
  Token *pValue,
  int minusFlag
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  int iDb;
  int eMode;

  /* ========== 解析日志模式 ========== */

  const char *zMode = pValue->z;

  if( sqlite3StrICmp(zMode, "DELETE")==0 ){
    eMode = PAGER_JOURNALMODE_DELETE;
  }else if( sqlite3StrICmp(zMode, "TRUNCATE")==0 ){
    eMode = PAGER_JOURNALMODE_TRUNCATE;
  }else if( sqlite3StrICmp(zMode, "PERSIST")==0 ){
    eMode = PAGER_JOURNALMODE_PERSIST;
  }else if( sqlite3StrICmp(zMode, "MEMORY")==0 ){
    eMode = PAGER_JOURNALMODE_MEMORY;
  }else if( sqlite3StrICmp(zMode, "WAL")==0 ){
    eMode = PAGER_JOURNALMODE_WAL;
  }else if( sqlite3StrICmp(zMode, "OFF")==0 ){
    eMode = PAGER_JOURNALMODE_OFF;
  }else{
    sqlite3ErrorMsg(pParse, "unknown journal mode: %s", zMode);
    return SQLITE_ERROR;
  }

  /* ========== 设置日志模式 ========== */

  iDb = sqlite3FindDbName(pParse->db, zDb);

  sqlite3VdbeAddOp3(v, OP_JournalMode, iDb, eMode, 1);

  /* 返回新模式 */
  sqlite3VdbeAddOp2(v, OP_ResultRow, 1, 0);

  return SQLITE_OK;
}
```

---

## 常用PRAGMA命令

### 数据库配置PRAGMA

**源码**: `src/pragma.c:2000-3000`

```sql
-- ========== 页面与缓存配置 ==========

-- 页面大小（只能在创建数据库时设置）
PRAGMA page_size;
PRAGMA page_size = 4096;  -- 4KB页面

-- 缓存大小
-- 负数=KB，正数=页数
PRAGMA cache_size;
PRAGMA cache_size = -2000;  -- 2MB缓存
PRAGMA cache_size = 1000;   -- 1000页缓存

-- ========== 日志配置 ==========

-- 日志模式
PRAGMA journal_mode;
PRAGMA journal_mode = DELETE;   -- 删除日志文件（默认）
PRAGMA journal_mode = TRUNCATE; -- 截断日志文件
PRAGMA journal_mode = PERSIST;  -- 保留日志文件
PRAGMA journal_mode = MEMORY;   -- 内存日志
PRAGMA journal_mode = WAL;      -- WAL模式
PRAGMA journal_mode = OFF;      -- 无日志（危险）

-- 同步级别
PRAGMA synchronous;
PRAGMA synchronous = OFF;      -- 不同步（最快，可能损坏）
PRAGMA synchronous = NORMAL;    -- 安全但快速（推荐）
PRAGMA synchronous = FULL;      -- 完全同步（最安全）
PRAGMA synchronous = EXTRA;     -- 额外同步

-- WAL自动检查点
PRAGMA wal_autocheckpoint;
PRAGMA wal_autocheckpoint = 1000;  -- 每1000页检查点

-- ========== 错误恢复配置 ==========

-- Temp store
-- 0=默认，1=文件，2=内存
PRAGMA temp_store = DEFAULT;
PRAGMA temp_store = FILE;
PRAGMA temp_store = MEMORY;

-- ========== 模式配置 ==========

-- 自动Vacuum
PRAGMA auto_vacuum = NONE;        -- 禁用（默认）
PRAGMA auto_vacuum = FULL;         -- 完全自动
PRAGMA auto_vacuum = INCREMENTAL; -- 增量模式
```

### 查询优化PRAGMA

**源码**: `src/pragma.c:3000-4000`

```sql
-- ========== 优化提示 ==========

-- 优化器提示
PRAGMA optimize;           -- 优化数据库

-- 列元数据
PRAGMA table_xinfo(table_name);  -- 详细列信息

-- ========== 索引信息 ==========

-- 索引列表
PRAGMA index_list(table_name);

-- 索引信息
PRAGMA index_info(index_name);

-- ========== 外键配置 ==========

-- 外键约束
PRAGMA foreign_keys;
PRAGMA foreign_keys = ON;   -- 启用外键
PRAGMA foreign_keys = OFF;  -- 禁用外键

-- 外键检查列表
PRAGMA foreign_key_list(table_name);

-- ========== 其他配置 ==========

-- 编码
PRAGMA encoding;
PRAGMA encoding = 'UTF-8';
PRAGMA encoding = 'UTF-16';
PRAGMA encoding = 'UTF-16le';
PRAGMA encoding = 'UTF-16be';

-- 应用级ID
PRAGMA application_id;
PRAGMA application_id = 1234567890;

-- 用户版本
PRAGMA user_version;
PRAGMA user_version = 1;
```

### Schema信息PRAGMA

**源码**: `src/pragma.c:4000-5000`

```sql
-- ========== 表信息 ==========

-- 表结构信息
PRAGMA table_info(table_name);

-- 输出：
-- cid | name      | type    | notnull | dflt_value | pk
-- ----|-----------|---------|---------|------------|----
-- 0   | id        | INTEGER | 99      | NULL       | 1
-- 1   | name      | TEXT    | 1       | NULL       | 0

-- 表索引
PRAGMA index_list(table_name);

-- 输出：
-- seq | name          | unique | origin | partial
-- ----|---------------|--------|--------|----------
-- 0   | pk_users      | 1      | pk     | 0
-- 1   | idx_email     | 1      | c      | 0

-- 外键信息
PRAGMA foreign_key_list(table_name);

-- 输出：
-- id | seq  | table             | from      | to        | on_update | on_delete | match
-- ---|------|-------------------|-----------|-----------|-----------|------------|--------
-- 0  | 0    | orders            | user_id   | id        | NO ACTION | CASCADE    | NONE

-- ========== 数据库信息 ==========

-- 数据库列表
PRAGMA database_list;

-- 输出：
-- seq | name | file
-- ----|------|-------------------------------------------------
-- 0   | main | /path/to/database.db
-- 1   | temp |

-- 表列表
PRAGMA table_list;

-- 输出：
-- schema | name  | type  | ncol | wr
-- -------|-------|-------|------|----
-- main   | users | table | 3    | 1
-- main   | idx   | index | 2    | 0
```

### 调试PRAGMA

**源码**: `src/pragma.c:5000-6000`

```sql
-- ========== 调试信息 ==========

-- 编译选项
PRAGMA compile_options;

-- 输出所有编译时选项

-- ========== 性能分析 ==========

-- 分析器统计
PRAGMA parser_trace = ON;   -- 跟踪解析器
PRAGMA vdbe_trace = ON;      -- 跟踪VDBE
PRAGMA vdbe_addoptrace = ON; -- 跟踪操作码
PRAGMA vdbe_debug = ON;      -- VDBE调试

-- ========== 测试 ==========

-- 倒置测试（检测损坏）
PRAGMA reverse_unordered_selects;

-- 随机化
PRAGMA randomize;

-- ========== 诊断 ==========

-- 完整性检查
PRAGMA integrity_check;

-- 快速检查
PRAGMA quick_check;

-- 外键检查
PRAGMA foreign_key_check;
```

---

## 自定义PRAGMA

### 添加自定义PRAGMA

**源码**: 扩展示例

```c
/*
** 自定义PRAGMA实现
**
** 源码示例：扩展PRAGMA
**
** 演示如何添加自定义PRAGMA
*/

/* ========== 方法1：修改源码 ========== */

/*
** 在src/pragma.c中添加PRAGMA定义
*/

/* 1. 添加处理函数 */
static int PragmaMyCustom_Get(
  Parse *pParse,
  const char *zDb
){
  Vdbe *v = sqlite3GetVdbe(pParse);

  /* 实现查询逻辑 */
  sqlite3VdbeAddOp4(v, OP_String8, 0, 1, 0,
                   "my_custom_value", P4_STATIC);

  /* 返回结果 */
  sqlite3VdbeAddOp2(v, OP_ResultRow, 1, 0);

  return SQLITE_OK;
}

static int PragmaMyCustom_Set(
  Parse *pParse,
  const char *zDb,
  Token *pValue,
  int minusFlag
){
  /* 实现设置逻辑 */

  /* 可以存储在全局变量或数据库中 */

  return SQLITE_OK;
}

/* 2. 添加到pragmaNameList表 */
static const PragmaName pragmaNameList[] = {
  /* ... 现有PRAGMA ... */
  { "my_custom", PragmaMyCustom_Get, PragmaMyCustom_Set },
  { 0, 0, 0 }
};

/* ========== 方法2：使用表函数 ========== */

/*
** 创建模拟PRAGMA的表函数
*/

#include <sqlite3.h>

/*
** 自定义PRAGMA表函数
**
** SELECT * FROM pragma_my_custom();
*/
static void pragmaMyCustomFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  const char *zDb = (const char *)sqlite3_value_text(argv[0]);

  /* 返回结果 */
  sqlite3_result_text(context, "custom_value", -1, SQLITE_STATIC);
}

/*
** 注册虚拟表（模拟PRAGMA）
*/
int register_custom_pragma(sqlite3 *db){
  struct sqlite3_module *pModule;

  /* 创建虚拟表模块 */
  pModule = sqlite3_malloc(sizeof(sqlite3_module));

  /* 实现xCreate, xConnect等方法 */

  /* 注册模块 */
  sqlite3_create_module_v2(
    db,
    "pragma_my_custom",
    pModule,
    0,  /* 客户数据 */
    0   /* 析构函数 */
  );

  return SQLITE_OK;
}

/* ========== 方法3：使用SQL函数 ========== */

/*
** 创建SQL函数模拟PRAGMA
*/

/*
** SELECT my_pragma('name');
** SELECT my_pragma('name', 'value');
*/

static void myPragmaFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  const char *zName = (const char *)sqlite3_value_text(argv[0]);

  if( argc==1 ){
    /* ========== 查询PRAGMA ========== */

    if( strcmp(zName, "version")==0 ){
      /* 返回版本 */
      sqlite3_result_text(context, "1.0.0", -1, SQLITE_STATIC);
    }else if( strcmp(zName, "stats")==0 ){
      /* 返回统计信息 */
      char *zStats = getStats();
      sqlite3_result_text(context, zStats, -1, sqlite3_free);
    }

  }else if( argc==2 ){
    /* ========== 设置PRAGMA ========== */

    const char *zValue = (const char *)sqlite3_value_text(argv[1]);

    if( strcmp(zName, "timeout")==0 ){
      /* 设置超时 */
      int timeout = atoi(zValue);
      setTimeout(timeout);
      sqlite3_result_int(context, timeout);
    }
  }
}

/*
** 注册函数
*/
int register_pragma_functions(sqlite3 *db){
  sqlite3_create_function(
    db,
    "my_pragma",
    1,  /* 参数数量（查询）*/
    SQLITE_UTF8,
    0,
    myPragmaFunc,
    0,
    0
  );

  /* 也支持2个参数（设置）*/
  sqlite3_create_function(
    db,
    "my_pragma",
    2,
    SQLITE_UTF8,
    0,
    myPragmaFunc,
    0,
    0
  );

  return SQLITE_OK;
}
```

---

## PRAGMA最佳实践

### 应用层配置管理

**源码示例**: 配置管理

```c
/*
** 应用配置管理
**
** 集中管理所有PRAGMA设置
*/

typedef struct AppConfig {
  /* ========== 缓存配置 ========== */
  int cacheSize;            /* KB */
  int pageSize;             /* 字节 */

  /* ========== 日志配置 ========== */
  const char *journalMode;
  int synchronous;

  /* ========== 锁配置 ========== */
  int busyTimeout;
  int lockingMode;

  /* ========== 其他配置 ========== */
  int foreignKeys;
  int mmapSize;
} AppConfig;

/*
** 应用配置到数据库
**
** 源码示例
*/
int applyConfig(sqlite3 *db, AppConfig *config){
  char *zSql;
  int rc;

  /* ========== 应用缓存配置 ========== */

  zSql = sqlite3_mprintf("PRAGMA cache_size = -%d",
                         config->cacheSize);
  rc = sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);

  if( rc!=SQLITE_OK ) return rc;

  /* ========== 应用日志配置 ========== */

  zSql = sqlite3_mprintf("PRAGMA journal_mode = %s",
                         config->journalMode);
  rc = sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);

  if( rc!=SQLITE_OK ) return rc;

  zSql = sqlite3_mprintf("PRAGMA synchronous = %d",
                         config->synchronous);
  rc = sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);

  if( rc!=SQLITE_OK ) return rc;

  /* ========== 应用锁配置 ========== */

  sqlite3_busy_timeout(db, config->busyTimeout);

  /* ========== 应用其他配置 ========== */

  zSql = sqlite3_mprintf("PRAGMA foreign_keys = %d",
                         config->foreignKeys);
  rc = sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);

  return rc;
}

/*
** 推荐配置
**
** 根据应用类型选择配置
*/

/* ========== Web应用配置 ========== */
/*
AppConfig webConfig = {
  .cacheSize = 64000,      // 64MB
  .pageSize = 4096,
  .journalMode = "WAL",
  .synchronous = NORMAL,
  .busyTimeout = 30000,    // 30秒
  .foreignKeys = ON,
  .mmapSize = 0
};
*/

/* ========== 嵌入式设备配置 ========== */
/*
AppConfig embeddedConfig = {
  .cacheSize = 2000,       // 2MB
  .pageSize = 1024,
  .journalMode = "MEMORY",
  .synchronous = OFF,
  .busyTimeout = 5000,     // 5秒
  .foreignKeys = OFF,      // 性能优先
  .mmapSize = 0
};
*/

/* ========== 桌面应用配置 ========== */
/*
AppConfig desktopConfig = {
  .cacheSize = -256000,    // 256MB
  .pageSize = 4096,
  .journalMode = "WAL",
  .synchronous = NORMAL,
  .busyTimeout = 60000,    // 60秒
  .foreignKeys = ON,
  .mmapSize = 268435456    // 256MB mmap
};
*/
```

### 配置持久化

**源码示例**: 配置存储

```sql
-- ========== 配置表 ==========

CREATE TABLE app_config (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ========== 保存配置 ==========

INSERT OR REPLACE INTO app_config (key, value)
VALUES
  ('cache_size', '-64000'),
  ('journal_mode', 'WAL'),
  ('synchronous', '1');

-- ========== 应用保存的配置 ==========

-- 应用层代码
/*
for each row in app_config:
  sql = "PRAGMA " + row.key + " = " + row.value
  execute(sql)
*/
```

---

## 总结

### PRAGMA分类

| 分类 | 常用PRAGMA | 作用 |
|------|-----------|------|
| 页面与缓存 | page_size, cache_size | 性能优化 |
| 日志 | journal_mode, synchronous | 安全性vs性能 |
| Schema | table_info, index_list | 元数据查询 |
| 外键 | foreign_keys | 约束控制 |
| 调试 | vdbe_trace, parser_trace | 开发调试 |
| 优化 | optimize, mmap_size | 性能调优 |

### 配置建议

| 应用类型 | 推荐配置 | 原因 |
|----------|----------|------|
| Web应用 | WAL+NORMAL | 高并发 |
| 嵌入式 | MEMORY+OFF | 低功耗 |
| 桌面应用 | WAL+NORMAL | 平衡 |
| 测试环境 | OFF+OFF | 速度优先 |

### 最佳实践

1. **在连接建立时设置**
   - 集中配置管理
   - 使用配置文件

2. **根据场景选择**
   - 开发：OFF/MEMORY
   - 生产：WAL/NORMAL
   - 嵌入式：MEMORY/OFF

3. **测试配置影响**
   - 性能测试
   - 稳定性测试
   - 数据安全测试

4. **文档化配置**
   - 记录PRAGMA设置
   - 说明选择原因
   - 版本控制

---

**相关阅读**:
- [WAL模式深度剖析-事务与并发](./WAL模式深度剖析-事务与并发.md)
- [查询优化器成本估算算法详解](./查询优化器成本估算算法详解.md)
- [实战性能调优案例集](./实战性能调优案例集.md)
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)

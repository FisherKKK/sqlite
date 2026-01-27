# SQLite扩展加载机制完全解析

> 🔌 SQLite动态扩展与Loadable Extensions完全指南

---

## 📖 目录

- [扩展概述](#扩展概述)
- [扩展加载实现](#扩展加载实现)
- [扩展开发](#扩展开发)
- [内置扩展](#内置扩展)
- [实战案例](#实战案例)

---

## 扩展概述

### 扩展类型

**源码**: `src/loadext.c:100-300`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite扩展类型                                         │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. 编译时扩展                                          │
│     - 静态链接到SQLite核心                              │
│     - 启用编译选项（如-DSQLITE_ENABLE_FTS5）          │
│     - 示例：FTS5, RTREE, GEOPOLY, SESSION              │
│                                                          │
│  2. 运行时扩展                                          │
│     - 动态加载共享库（.so/.dll）                        │
│     - 使用LOAD EXTENSION命令                           │
│     - 可选加载、按需使用                                 │
│     - 示例：自定义函数、虚拟表                           │
│                                                          │
│  3. 自动扩展                                            │
│     | - 通过配置自动加载                               │
│     - 需要SQLITE_ENABLE_LOAD_EXTENSION                   │
│     - 示例：C扩展（R*、csv）                            │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 扩展接口

**源码**: `src/sqlite3ext.h`

```c
/*
** 扩展接口定义
**
** 源码：src/sqlite3ext.h
**
** 扩展必须实现的接口
*/

/* ========== 扩展初始化函数 ========== */

/*
** 入口点
**
** 扩展必须导出此函数
**
** 函数名：sqlite3_X_init()
** X: 扩展名称
**
** 例如：sqlite3_csv_init()
*/
int sqlite3_csv_init(
  sqlite3 *db,              /* 数据库连接 */
  char **pzErrMsg,           /* 错误消息 */
  const sqlite3_api_routines *pApi  /* API函数表 */
);

/*
** API函数表
**
** 源码：src/sqlite3ext.h:100-200
**
** 提供的API函数列表
*/
typedef struct sqlite3_api_routines {
  int (*create_function)(
    sqlite3 *db,
    const char *zName,
    int nArg,
    void (*xFunc)(sqlite3_context*,int,sqlite3_value**),
    void *pUserData
  );

  int (*create_collation)(
    sqlite3 *db,
    const char *zName,
    int eTextRep,
    void *pCtx,
    int (*xCmp)(void*,int,const void*,int,const void*),
    void (*xDel)(void*)
  );

  int (*create_module)(
    sqlite3 *db,
    const char *zName,
    const sqlite3_module *pModule,
    void *pClientData,
    void (*xDestroy)(void*)
  );

  /* ... 更多函数 ... */
} sqlite3_api_routines;
```

---

## 扩展加载实现

### LOAD EXTENSION命令

**源码**: `src/loadext.c:300-800`

```c
/*
** LOAD EXTENSION命令
**
** 源码：src/loadext.c:400-700
**
** 动态加载共享库
*/
int sqlite3LoadExtension(
  sqlite3 *db,              /* 数据库连接 */
  const char *zLib,          /* 库文件名 */
  const char *zEntry,        /* 入口点（可选）*/
  char **pzErrMsg           /* 错误消息 */
){
  /* ========== 检查是否启用 ========== */

  #ifndef SQLITE_ENABLE_LOAD_EXTENSION
    return SQLITE_ERROR;
  #endif

  /* ========== 规范化库名 ========== */

  char *zLibCopy = sqlite3_malloc(strlen(zLib) + 1);

  /* 添加平台特定的扩展名 */
  #ifdef __APPLE__
    if( !strstr(zLib, ".dylib") ){
      strcat(zLibCopy, ".dylib");
    }
  #elif defined(_WIN32)
    if( !strstr(zLib, ".dll") ){
      strcat(zLibCopy, ".dll");
    }
  #else
    if( !strstr(zLib, ".so") ){
      strcat(zLibCopy, ".so");
    }
  #endif

  /* ========== 加载共享库 ========== */

  handle = dlopen(zLibCopy, RTLD_NOW | RTLD_LOCAL);

  if( !handle ){
    *pzErrMsg = sqlite3_mprintf("error loading extension: %s",
                                dlerror());
    sqlite3_free(zLibCopy);
    return SQLITE_ERROR;
  }

  sqlite3_free(zLibCopy);

  /* ========== 确定入口点 ========== */

  if( zEntry ){
    /* 使用指定的入口点 */
    zFunc = zEntry;
  }else{
    /* 从文件名推导入口点 */
    zFunc = sqlite3MPrintf("sqlite3_%s_init",
                              sqlite3Basename(zLib));
  }

  /* ========== 查找入口点 ========== */

  xInit = (int (*)(sqlite3*, char**, const sqlite3_api_routines*))
          dlsym(handle, zFunc);

  if( !xInit ){
    *pzErrMsg = sqlite3_mprintf("no entry point: %s",
                                zFunc);
    dlclose(handle);
    return SQLITE_ERROR;
  }

  /* ========== 调用初始化函数 ========== */

  rc = xInit(db, pzErrMsg, &sqlite3Apis);

  if( rc!=SQLITE_OK ){
    /* 初始化失败 */
    dlclose(handle);
    return rc;
  }

  /* ========== 记录已加载的扩展 ========== */

  /* 添加到扩展列表 */
  /* 以便在关闭数据库时卸载 */

  return SQLITE_OK;
}

/*
** 卸载扩展
**
** 源码：src/loadext.c:700-800
*/
int sqlite3UnloadExtension(
  sqlite3 *db,
  const char *zLib          /* 库名 */
){
  /* 调用扩展的清理函数 */
  /* dlclose(handle) */

  return SQLITE_OK;
}
```

### API函数表

**源码**: `src/loadext.c:800-1200`

```c
/*
** API函数表
**
** 源码：src/loadext.c:900-1100
**
** 传递给扩展的API函数表
*/
const sqlite3_api_routines sqlite3Apis = {
  /* ========== 核心函数 ========== */

  /* 注册标量函数 */
  sqlite3_create_function,

  /* 注册聚合函数 */
  sqlite3_create_function_v2,
  sqlite3_create_aggregate,

  /* 注册排序函数 */
  sqlite3_create_collation,
  sqlite3_create_collation_v2,

  /* 注册虚拟表 */
  sqlite3_create_module,
  sqlite3_create_module_v2,

  /* 注册错误消息 */
  sqlite3_errmsg,

  /* 结果值函数 */
  sqlite3_result_int,
  sqlite3_result_double,
  sqlite3_result_text,
  sqlite3_result_blob,
  sqlite3_result_null,
  sqlite3_result_value,

  /* 参数值函数 */
  sqlite3_value_int,
  sqlite3_value_double,
  sqlite3_value_text,
  sqlite3_value_blob,
  sqlite3_value_bytes,
  sqlite3_value_type,

  /* 其他函数 */
  sqlite3_malloc,
  sqlite3_free,
  sqlite3_snprintf,

  /* ... 更多函数 ... */
};

/*
** 使用API函数表
**
** 扩展中如何使用这些API
**
** 示例：注册标量函数
*/
int sqlite3_csv_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
){
  int rc;

  /* ========== 注册函数 ========== */

  rc = pApi->create_function(
    db,
    "csv_read",            /* 函数名 */
    2,                     /* 参数数量 */
    SQLITE_UTF8,           /* 编码 */
    0,                     /* 用户数据 */
    csv_read_func,         /* 实现函数 */
    0                      /* 析造函数 */
  );

  if( rc!=SQLITE_OK ){
    *pzErrMsg = sqlite3_mprintf("failed to register function");
    return rc;
  }

  /* ========== 注册虚拟表 ========== */

  rc = pApi->create_module(
    db,
    "csv",                 /* 模块名 */
    &csvModule,           /* 模块结构 */
    0,                     /* 用户数据 */
    csv_destroy           /* 析构函数 */
  );

  if( rc!=SQLITE_OK ){
    return rc;
  }

  return SQLITE_OK;
}
```

---

## 扩展开发

### 标量函数扩展

**源码示例**: 自定义函数

```c
/*
** 自定义标量函数扩展
**
** 源码示例：完整实现
**
** 添加SHA256哈希函数
*/

#include <sqlite3.h>
#include <openssl/sha.h>

/*
** SHA256函数实现
**
** 计算字符串的SHA256哈希
*/
static void sha256_func(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  const unsigned char *zInput;
  int nInput;
  unsigned char hash[32];
  char zHex[65];

  /* ========== 验证参数 ========== */

  if( argc!=1 ){
    sqlite3_result_error(context, "SHA256 requires exactly one argument");
    return;
  }

  /* ========== 获取输入 ========== */

  if( sqlite3_value_type(argv[0])==SQLITE_NULL ){
    sqlite3_result_null(context);
    return;
  }

  zInput = sqlite3_value_text(argv[0]);
  nInput = sqlite3_value_bytes(argv[0]);

  /* ========== 计算SHA256 ========== */

  SHA256(zInput, nInput, hash);

  /* ========== 转换为十六进制 ========== */

  for(int i = 0; i < 32; i++){
    sprintf(&zHex[i*2], "%02x", hash[i]);
  }

  zHex[64] = '\0';

  /* ========== 返回结果 ========== */

  sqlite3_result_text(context, zHex, 64, SQLITE_TRANSIENT);
}

/*
** 扩展初始化
**
** 导出入口点
*/
#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_sha256_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
){
  int rc;

  /* ========== 注册SHA256函数 ========== */

  rc = pApi->create_function(
    db,
    "sha256",              /* 函数名 */
    1,                    /* 参数数量 */
    SQLITE_UTF8,          /* 编码 */
    0,                    /* 用户数据 */
    sha256_func,          /* 实现函数 */
    0                     /* 构造函数 */
  );

  if( rc!=SQLITE_OK ){
    *pzErrMsg = sqlite3_mprintf("failed to register sha256");
    return rc;
  }

  /* ========== 注册SHA256_batch函数 ========== */

  rc = pApi->create_function(
    db,
    "sha256_batch",
    1,
    SQLITE_UTF8,
    0,
    sha256_batch_func,
    0
  );

  return SQLITE_OK;
}
```

### 虚拟表扩展

**源码示例**: CSV虚拟表

```c
/*
** CSV虚拟表扩展
**
** 源码示例：简化实现
**
** 读取CSV文件作为虚拟表
*/

#include <sqlite3.h>
#include <stdio.h>
#include <string.h>

/*
** CSV虚拟表结构
*/
typedef struct CsvTable {
  char *zFile;              /* CSV文件名 */
  FILE *fp;                 /* 文件句柄 */
  char *zDelim;             /* 分隔符 */
  int hasHeader;            /* 是否有标题行 */
} CsvTable;

/*
** 创建CSV虚拟表
**
** 实现xCreate方法
*/
static int csvCreate(
  sqlite3 *db,
  void *pAux,
  int argc,
  const char *const *argv,
  sqlite3_vtab **ppVtab,
  char **pzErr
){
  CsvTable *pCsv;

  /* ========== 分配结构 ========== */

  pCsv = (CsvTable *)sqlite3_malloc(sizeof(CsvTable));

  /* ========== 解析参数 ========== */

  /* argv[0] = 表名 */
  /* argv[1] = 文件名 */
  /* argv[2] = 分隔符（可选）*/

  pCsv->zFile = sqlite3_mprintf("%s", argv[1]);

  if( argc>=3 && argv[2] ){
    pCsv->zDelim = sqlite3_mprintf("%s", argv[2]);
  }else{
    pCsv->zDelim = sqlite3_mprintf(",");
  }

  /* ========== 打开文件 ========== */

  pCsv->fp = fopen(pCsv->zFile, "r");

  if( !pCsv->fp ){
    *pzErr = sqlite3_mprintf("cannot open file: %s", pCsv->zFile);
    sqlite3_free(pCsv->zFile);
    sqlite3_free(pCsv);
    return SQLITE_ERROR;
  }

  /* ========== 检测标题行 ========== */

  char line[1024];

  if( fgets(line, sizeof(line), pCsv->fp) ){
    /* 猜测第一行是否为标题 */
    pCsv->hasHeader = detectHeader(line, pCsv->zDelim);
    rewind(pCsv->fp);
  }

  /* ========== 创建虚拟表 ========== */

  /* ... 创建sqlite3_vtab结构 ... */

  *ppVtab = (sqlite3_vtab *)pCsv;

  return SQLITE_OK;
}

/*
** 连接CSV表
**
** 实现xConnect方法
*/
static int csvConnect(
  sqlite3 *db,
  void *pAux,
  int argc,
  const char *const *argv,
  sqlite3_vtab **ppVtab,
  char **pzErr
){
  /* 复用xCreate逻辑 */
  return csvCreate(db, pAux, argc, argv, ppVtab, pzErr);
}

/*
** 断开连接
**
** 实现xDisconnect方法
*/
static int csvDisconnect(sqlite3_vtab *pVtab){
  CsvTable *pCsv = (CsvTable *)pVtab;

  /* 关闭文件 */
  if( pCsv->fp ){
    fclose(pCsv->fp);
    pCsv->fp = 0;
  }

  /* 释放内存 */
  sqlite3_free(pCsv->zFile);
  sqlite3_free(pCsv->zDelim);
  sqlite3_free(pCsv);

  return SQLITE_OK;
}

/*
** 最佳索引
**
** 实现xBestIndex方法
*/
static int csvBestIndex(
  sqlite3_vtab *pVtab,
  sqlite3_index_info *pInfo
){
  /* ========== 简化实现：不支持索引 ========== */

  pInfo->estimatedCost = 1000000;  /* 高成本 */

  return SQLITE_OK;
}

/*
** 扫描表
**
** 实现xFilter方法
*/
static int csvFilter(
  sqlite3_vtab *pVtab,
  int idxNum,
  const char *idxStr,
  int argc,
  sqlite3_value **argv,
  sqlite3_int64 *pRowid,
  char **pErr
){
  CsvTable *pCsv = (CsvTable *)pVtab;
  char line[4096];
  int iRow = 0;

  /* ========== 跳过标题行 ========== */

  if( pCsv->hasHeader ){
    fgets(line, sizeof(line), pCsv->fp);
  }

  /* ========== 逐行扫描 ========== */

  while( fgets(line, sizeof(line), pCsv->fp) ){

    /* ========== 解析CSV行 ========== */

    int nCol;
    char **azCol;

    parseCsvLine(line, pCsv->zDelim, &azCol, &nCol);

    /* ========== 匹配WHERE条件 ========== */

    if( matchConstraints(pInfo, argc, argv, azCol, nCol) ){

      /* ========== 返回行 ========== */

      *pRowid = ++iRow;

      /* 传递值到SQLite */
      for(int i = 0; i < nCol; i++){

        sqlite3_result_text(context, azCol[i],
                             -1, SQLITE_TRANSIENT);
      }

      return SQLITE_OK;
    }
  }

  /* ========== 无更多行 ========== */

  return SQLITE_OK;
}

/*
** 虚拟表模块
**
** 定义所有方法
*/
static const sqlite3_module csvModule = {
  1,                      /* iVersion */
  csvCreate,              /* xCreate */
  csvConnect,             /* xConnect */
  csvBestIndex,           /* xBestIndex */
  csvDisconnect,          /* xDisconnect */
  csvDestroy,             /* xDestroy */
  csvOpen,                 /* xOpen - 可选 */
  csvClose,                /* xClose - 可选 */
  csvFilter,               /* xFilter */
  csvNext,                 /* xNext - 可选 */
  csvEof,                  /* xEof - 可选 */
  csvRowid,                /* xRowid - 可选 */
  csvUpdate                /* xUpdate - 可选 */
};

/*
** 扩展初始化
**
** 导出入口点
*/
#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_csv_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
){
  /* ========== 注册CSV虚拟表 ========== */

  return pApi->create_module(
    db,
    "csv",
    &csvModule,
    0,
    0
  );
}
```

---

## 内置扩展

### FTS5全文搜索

**源码**: `ext/fts5/`

```c
/*
** FTS5扩展
**
** 源码：ext/fts5/
**
** 全文搜索扩展
**
** 编译启用：-DSQLITE_ENABLE_FTS5
*/

/* ========== 使用FTS5 ========== */

/*
-- 1. 创建FTS5表
CREATE VIRTUAL TABLE documents USING fts5(
  title,
  content
);

-- 2. 插入数据
INSERT INTO documents VALUES(
  'SQLite Documentation',
  'SQLite is a software library...'
);

-- 3. 全文搜索
SELECT * FROM documents
WHERE documents MATCH 'SQLite library';

-- 4. BM25排名
SELECT
  title,
  bm25(documents) as score
FROM documents
WHERE documents MATCH 'search query'
ORDER BY score
LIMIT 10;

-- 5. 高亮匹配
SELECT
  highlight(documents, 2, '<b>', '</b>')
FROM documents
WHERE documents MATCH 'search query';
*/

/* ========== FTS5配置 ========== */

/*
-- 创建FTS5表时配置
CREATE VIRTUAL TABLE docs USING fts5(
  content,
  contentless_delete=1,
  tokenize='porter unicode61'
);

-- 配置选项：
-- contentless_delete=1    : 删除原内容
-- tokenize='porter'        : Porter词干提取
-- prefix='1'               : 启用前缀索引
*/
```

### RTREE空间索引

**源码**: `ext/rtree/

```c
/*
** RTREE扩展
**
** 源码：ext/rtree/
**
** 空间索引扩展
**
** 编译启用：-DSQLITE_ENABLE_RTREE
*/

/* ========== 使用RTREE ========== */

/*
-- 1. 创建RTREE表
CREATE VIRTUAL TABLE locations USING rtree(
  id,
  minX, maxX,
  minY, maxY
);

-- 2. 插入空间数据
INSERT INTO locations VALUES
  (1, -90.0, -180.0, 90.0, 180.0);

-- 3. 空间查询
-- 查找包含某点的区域
SELECT id FROM locations
WHERE minY < ? AND maxY > ?
  AND minX < ? AND maxX > ?;

-- 4. 范围查询
-- 查找重叠区域
SELECT id FROM locations a, locations b
WHERE a.id != b.id
  AND a.maxX > b.minX AND a.minX < b.maxX
  AND a.maxY > b.minY AND a.minY < b.maxY;
*/

/* ========== RTREE配置 ========== */

/*
-- 创建整数坐标RTREE
CREATE VIRTUAL TABLE int_locations USING rtree_i32(
  id,
  minX, maxX,
  minY, maxY
);

-- 应用：
-- - 屏幕坐标
-- - 像素坐标
-- - 网格索引
*/
```

### SESSION扩展

**源码**: `ext/session/

```c
/*
** SESSION扩展
**
** 源码：ext/session/
**
** 会话管理扩展
**
** 编译启用：-DSQLITE_ENABLE_SESSION
*/

/* ========== 使用SESSION ========== */

/*
-- 1. 创建SESSION表
CREATE TABLE session (
  token TEXT PRIMARY KEY,
  data TEXT,
  expire_at INTEGER
);

-- 2. 使用SESSION扩展辅助函数
-- 生成随机token
SELECT hex(randomblob(16)) as token;

-- 3. 创建会话
INSERT INTO session (token, data, expire_at)
SELECT
  hex(randomblob(16)) as token,
  'session_data',
  strftime('%s', 'now', '+1 hour') as expire_at;

-- 4. 查询会话
SELECT * FROM session
WHERE token = ?
  AND expire_at > strftime('%s', 'now');

-- 5. 清理过期会话
DELETE FROM session
WHERE expire_at < strftime('%s', 'now');
*/
```

---

## 实战案例

### 性能统计扩展

**源码示例**: 自定义扩展

```c
/*
** 性能统计扩展
**
** 源码示例：完整实现
**
** 提供查询性能统计功能
*/

#include <sqlite3.h>
#include <time.h>

/*
** 统计上下文
*/
typedef struct StatsContext {
  int nQuery;              /* 查询计数 */
  double totalTime;        /* 总时间 */
  sqlite3_int64 startTime;  /* 开始时间 */
} StatsContext;

/*
** 查询钩子
**
** 在查询执行前后调用
*/
static void query_stats_hook(
  void *pCtx,
  sqlite3 *db,
  const char *zSql,
  char **pzErrMsg
){
  StatsContext *pStats = (StatsContext *)pCtx;

  /* 记录开始时间 */
  pStats->startTime = sqlite3_int64_clock();

  /* 执行查询 */
  int rc = sqlite3_exec(db, zSql, 0, 0, pzErrMsg);

  /* 记录结束时间 */
  sqlite3_int64 elapsed = sqlite3_int64_clock() - pStats->startTime;

  /* 更新统计 */
  pStats->nQuery++;
  pStats->totalTime += elapsed / 1000000.0;  /* 转换为秒 */
}

/*
** stats()函数
**
** 返回统计信息
*/
static void stats_func(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  StatsContext *pStats = (StatsContext *)sqlite3_user_data(context);

  /* 构造JSON结果 */
  char *zJson = sqlite3_mprintf(
    "{"
    "\"nQuery\": %d,"
    "\"totalTime\": %.6f,"
    "\"avgTime\": %.6f"
    "}",
    pStats->nQuery,
    pStats->totalTime,
    pStats->totalTime / pStats->nQuery
  );

  sqlite3_result_text(context, zJson, -1, SQLITE_TRANSIENT);
}

/*
** stats_reset()函数
**
** 重置统计
*/
static void stats_reset_func(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  StatsContext *pStats = (StatsContext *)sqlite3_user_data(context);

  pStats->nQuery = 0;
  pStats->totalTime = 0;

  sqlite3_result_text(context, "Stats reset", -1, SQLITE_STATIC);
}

/*
** 扩展初始化
**
** 导出入口点
*/
int sqlite3_stats_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
){
  int rc;

  /* ========== 分配上下文 ========== */

  StatsContext *pStats = sqlite3_malloc(sizeof(StatsContext));

  pStats->nQuery = 0;
  pStats->totalTime = 0;

  /* ========== 注册stats函数 ========== */

  rc = pApi->create_function(
    db,
    "stats",
    0,
    SQLITE_UTF8,
    pStats,
    stats_func,
    0
  );

  if( rc!=SQLITE_OK ) return rc;

  /* ========== 注册stats_reset函数 ========== */

  rc = pApi->create_function(
    db,
    "stats_reset",
    0,
    SQLITE_UTF8,
    pStats,
    stats_reset_func,
    0
  );

  if( rc!=SQL_OK ) return rc;

  /* ========== 注册钩子 ========== */

  rc = sqlite3_trace(db, query_stats_hook, pStats);

  return SQLITE_OK;
}

/*
** 使用示例
*/

/*
-- 加载扩展
SELECT load_extension('./libstats');

-- 查询数据库
SELECT * FROM users WHERE id = 1;

-- 查看统计
SELECT stats;
-- {"nQuery": 100, "totalTime": 0.5234, "avgTime": 0.0052}

-- 重置统计
SELECT stats_reset;
*/
```

---

## 总结

### 扩展类型总结

| 类型 | 实现方式 | 加载方式 | 示例 |
|------|----------|----------|------|
| 编译时 | 静态链接 | 自动启用 | FTS5, RTREE |
| 运行时 | 共享库 | LOAD EXTENSION | 自定义函数 |
| 自动加载 | 配置 | 自动 | CSV |

### 开发流程

1. **设计扩展接口**
   - 确定扩展类型（函数/虚拟表）
   - 设计API

2. **实现扩展**
   - 实现必需的方法
   - 编译为共享库

3. **注册扩展**
   - 实现init函数
   - 注册所有对象

4. **测试扩展**
   - 单元测试
   - 集成测试

### 最佳实践

1. **错误处理**
   - 检查返回值
   - 提供详细错误信息

2. **内存管理**
   - 使用SQLite内存函数
   - 避免内存泄漏

3. **线程安全**
   - 使用互斥锁
   - 避免全局状态

4. **文档**
   - 提供使用说明
   - 包含示例代码

---

**相关阅读**:
- [虚拟表实现深度解析](./虚拟表实现深度解析.md)
- [扩展开发实战指南](./扩展开发实战指南.md)
- [VFS虚拟文件系统实现详解](./VFS虚拟文件系统实现详解.md)
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)

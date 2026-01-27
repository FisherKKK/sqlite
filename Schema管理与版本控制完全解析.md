# SQLite Schema管理与版本控制完全解析

> 深入理解SQLite数据库Schema管理、版本控制和元数据存储

---

## 目录

1. [Schema系统概述](#schema系统概述)
2. [Schema存储格式](#schema存储格式)
3. [Schema读取与解析](#schema读取与解析)
4. [Schema修改操作](#schema修改操作)
5. [版本控制机制](#版本控制机制)
6. [系统表详解](#系统表详解)
7. [Schema缓存管理](#schema缓存管理)
8. [实战案例](#实战案例)

---

## Schema系统概述

### Schema架构

**源码位置：src/sqliteInt.h**

```
┌──────────────────────────────────────────────────────────────┐
│                   SQLite Schema管理架构                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  元数据存储                                                   │
│  ├── sqlite_master (主表)                                   │
│  │   ├── type: 对象类型(table/index/view/trigger)          │
│  │   ├── name: 对象名称                                     │
│  │   ├── tbl_name: 关联表名                                 │
│  │   ├── sql: CREATE语句                                   │
│  │   └─ rootpage: 根页号                                    │
│  │                                                        │
│  ├── sqlite_sequence (自增序列)                             │
│  ├── sqlite_stat1 (统计信息)                                │
│  └── 其他系统表                                             │
│                                                              │
│  Schema对象                                                 │
│  ├── Schema结构                                             │
│  │   ├── tblHash: 表哈希表                                 │
│  │   ├── idxHash: 索引哈希表                               │
│  │   ├── trigHash: 触发器哈希表                            │
│  │   ├── fkeyHash: 外键哈希表                              │
│  │   └─ schema_cookie: 版本号                              │
│  │                                                        │
│  ├── Table结构                                              │
│  │   ├── zName: 表名                                       │
│  │   ├── aCol: 列数组                                      │
│  │   ├── pIndex: 索引链表                                  │
│  │   ├── pTrigger: 触发器链表                              │
│  │   └─ pFKey: 外键链表                                    │
│  │                                                        │
│  ├── Index结构                                              │
│  │   ├── zName: 索引名                                     │
│  │   ├── aiColumn: 列数组                                  │
│  │   ├── onError: 冲突策略                                 │
│  │   └─ uniqNotNull: UNIQUE标志                            │
│  │                                                        │
│  └── Trigger结构                                            │
│      ├── zName: 触发器名                                   │
│      ├── op: 触发操作(INSERT/UPDATE/DELETE)                │
│      ├── tr_tm: 触发时机(BEFORE/AFTER/INSTEAD OF)          │
│      └─ step_list: 操作链表                                │
│                                                              │
│  Schema操作                                                 │
│  ├── 读取: 从sqlite_master加载                              │
│  ├── 解析: 解析SQL创建语句                                  │
│  ├── 修改: ALTER TABLE等                                    │
│  ├── 缓存: Schema对象缓存                                   │
│  └── 同步: schema_cookie版本控制                            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**源码位置：src/sqliteInt.h**

```c
/*
** Schema管理核心数据结构
** 源码位置: src/sqliteInt.h
*/

/*
** Schema对象
** 包含数据库的所有Schema信息
*/
struct Schema {
  int schema_cookie;           /* Schema版本号 */
  Hash tblHash;                /* 所有表 */
  Hash idxHash;                /* 所有索引 */
  Hash trigHash;               /* 所有触发器 */
  Hash fkeyHash;               /* 所有外键 */
  Table *pSeqTab;              /* sqlite_sequence表 */
  u8 file_format;              /* 文件格式版本号 */
  u8 enc;                      /* 文本编码 */
  u16 cache_ctxt;              /* 缓存上下文 */

  /* Schema缓存 */
  int nTable;                  /* 表数量 */
  int nIndex;                  /* 索引数量 */
  int nTrigger;                /* 触发器数量 */
};

/*
** 表对象
** 包含表的所有信息
*/
struct Table {
  char *zName;                 /* 表名 */
  int iPKey;                   /* 主键列号(-1=无) */
  Column *aCol;                /* 列数组 */
  int nCol;                    /* 列数 */
  Index *pIndex;               /* 索引链表 */
  Index *pPrior;               /* 前一个索引 */
  Select *pSelect;             /* SELECT定义的视图 */
  int nRef;                    /* 引用计数 */
  Trigger *pTrigger;           /* 触发器链表 */
  FKey *pFKey;                 /* 外键链表 */
  char *zColAff;               /* 列亲和性字符串 */
  Expr *pCheck;                /* CHECK表达式 */
  tRowcnt nRowLogEst;          /* 估计行数 */

  /* 标志位 */
  u8 tabFlags;                 /* 表标志 */
  u8 keyConf;                  /* 默认冲突解决策略 */
};

/*
** 列对象
*/
struct Column {
  char *zName;                 /* 列名 */
  Expr *pDflt;                 /* 默认值表达式 */
  char *zColl;                 /* 排序规则名称 */
  u8 notNull;                  /* NOT NULL约束 */
  u8 affinity;                 /* 类型亲和性 */
  u8 colFlags;                 /* 列标志 */
};

/*
** 索引对象
*/
struct Index {
  char *zName;                 /* 索引名 */
  int *aiColumn;               /* 索引列数组 */
  int nColumn;                 /* 索引列数 */
  char **azColl;               /* 排序规则数组 */
  tRowcnt *aiRowLogEst;        /* 每列估计行数 */
  Table *pTable;               /* 关联的表 */
  int tnum;                    /* B-tree根页号 */
  Index *pNext;                /* 同一表的下一个索引 */
  int onError;                 /* 冲突解决策略 */
  u8 uniqNotNull;              /* UNIQUE标志 */
  u8 idxType;                  /* 索引类型 */
  u8 bUnordered;               /* 无序标志 */
};

/*
** 触发器对象
*/
struct Trigger {
  char *zName;                 /* 触发器名 */
  char *table;                 /* 关联表名 */
  u8 op;                       /* 触发操作 */
  u8 tr_tm;                    /* 触发时机 */
  Expr *pWhen;                 /* WHEN表达式 */
  IdList *pColumns;            /* 列列表(UPDATE) */
  TriggerStep *step_list;      /* 操作步骤列表 */
  Trigger *pNext;              /* 链表的下一个 */
};

/*
** 外键对象
*/
struct FKey {
  Table *pFrom;                /* 父表 */
  FKey *pNextFrom;             /* 同一表的下一个 */
  char *zTo;                   /* 引用表名 */
  FKey *pNextTo;               /* 同一引用表的下一个 */
  int nCol;                    /* 列数 */
  struct sColMap {
    int iFrom;                 /* 父表列号 */
    char *zCol;                /* 引用表列名 */
  } aCol[1];                   /* 列映射 */
  u8 onUpdate;                 /* ON UPDATE行为 */
  u8 onDelete;                 /* ON DELETE行为 */
};
```

---

## Schema存储格式

### sqlite_master表

**源码位置：src/build.c**

```c
/*
** sqlite_master表定义
** 源码位置: src/build.c
**
** 这是SQLite的系统表，存储所有Schema信息
**
** 表结构:
** CREATE TABLE sqlite_master(
**   type TEXT,      -- 对象类型: table, index, view, trigger
**   name TEXT,      -- 对象名称
**   tbl_name TEXT,  -- 关联的表名
**   rootpage INTEGER, -- B-tree根页号(0=无根页)
**   sql TEXT        -- 创建对象的SQL语句
** );
**
** 注意:
** - 此表只读(不能直接修改)
** - 只能通过CREATE/DROP等语句修改
** - DROP TABLE等操作会自动更新此表
*/

/*
** 初始化Schema
** 源码位置: src/build.c
*/
int sqlite3InitOne(
  sqlite3 *db,
  int iDb,
  char **pzErrMsg
){
  int rc;
  Schema *pSchema;

  /* 1. 分配Schema对象 */
  pSchema = db->aDb[iDb].pSchema;
  if( pSchema==0 ){
    pSchema = (Schema *)sqlite3DbMallocZero(db, sizeof(Schema));
    db->aDb[iDb].pSchema = pSchema;
  }

  /* 2. 初始化哈希表 */
  sqlite3HashInit(&pSchema->tblHash);
  sqlite3HashInit(&pSchema->idxHash);
  sqlite3HashInit(&pSchema->trigHash);
  sqlite3HashInit(&pSchema->fkeyHash);

  /* 3. 读取sqlite_master表 */
  rc = sqlite3ReadSchema(db, iDb);

  return rc;
}

/*
** 读取Schema
** 源码位置: src/build.c
*/
int sqlite3ReadSchema(
  sqlite3 *db,
  int iDb
){
  int rc;
  Table *pTab;
  char *zSql;

  /* 1. 查询sqlite_master */
  zSql = sqlite3MPrintf(db,
    "SELECT name, rootpage, sql, type FROM \"%w\".sqlite_master",
    db->aDb[iDb].zDbSName
  );

  /* 2. 执行查询 */
  rc = sqlite3_exec(db, zSql, initCallback, &initData, 0);

  /* 3. 解析返回的记录 */
  /* ... */

  return rc;
}

/*
** Schema初始化回调
** 源码位置: src/build.c
*/
static int initCallback(
  void *pInit,
  int argc,
  char **argv,
  char **azCol
){
  char *zName;
  char *zSql;
  char *zType;

  zName = argv[0];
  zType = argv[3];
  zSql = argv[2];

  if( zSql==0 ){
    /* 内部系统表 */
    return SQLITE_OK;
  }

  /* 根据类型处理 */
  if( strcmp(zType, "table")==0 ){
    /* 解析CREATE TABLE语句 */
    sqlite3InitCallbackTable(pInit, zName, zSql);
  }
  else if( strcmp(zType, "index")==0 ){
    /* 解析CREATE INDEX语句 */
    sqlite3InitCallbackIndex(pInit, zName, zSql);
  }
  else if( strcmp(zType, "view")==0 ){
    /* 解析CREATE VIEW语句 */
    sqlite3InitCallbackView(pInit, zName, zSql);
  }
  else if( strcmp(zType, "trigger")==0 ){
    /* 解析CREATE TRIGGER语句 */
    sqlite3InitCallbackTrigger(pInit, zName, zSql);
  }

  return SQLITE_OK;
}
```

### 系统表详解

**源码位置：src/build.c**

```sql
-- sqlite_master表结构(主数据库)
CREATE TABLE sqlite_master (
  type TEXT,           -- 对象类型: table, index, view, trigger
  name TEXT,           -- 对象名称
  tbl_name TEXT,       -- 关联的表名
  rootpage INTEGER,    -- B-tree根页号(视图和触发器为0)
  sql TEXT             -- 创建对象的SQL语句
);

-- 查询所有表
SELECT name, sql FROM sqlite_master WHERE type='table';

-- 查询所有索引
SELECT name, tbl_name FROM sqlite_master WHERE type='index';

-- 查询所有视图
SELECT name, sql FROM sqlite_master WHERE type='view';

-- 查询所有触发器
SELECT name, tbl_name, sql FROM sqlite_master WHERE type='trigger';

-- sqlite_temp_master表结构(临时数据库)
-- 与sqlite_master相同，但只包含临时对象

-- sqlite_sequence表
-- 用于跟踪AUTOINCREMENT的最大值
CREATE TABLE sqlite_sequence (
  name TEXT,    -- 表名
  seq INTEGER   -- 当前最大rowid
);

-- sqlite_stat1表
-- 存储ANALYZE命令生成的统计信息
CREATE TABLE sqlite_stat1 (
  tbl TEXT,      -- 表名
  idx TEXT,      -- 索引名
  stat TEXT      -- 统计数据
);

-- 查询统计信息
SELECT * FROM sqlite_stat1 WHERE tbl='users';
```

---

## Schema读取与解析

### Schema解析流程

**源码位置：src/build.c**

```c
/*
** Schema解析流程
** 源码位置: src/build.c
*/

/*
** 解析CREATE TABLE语句
** 源码位置: src/parse.y
*/
void sqlite3StartTable(
  Parse *pParse,
  Token *pName1,
  Token *pName2,
  int isTemp,
  int isView,
  int noErr
){
  Table *pTable;
  char *zName = 0;

  /* 1. 提取表名 */
  zName = sqlite3NameFromToken(pParse->db, pName1);

  /* 2. 创建Table对象 */
  pTable = sqlite3DbMallocZero(pParse->db, sizeof(Table));
  pTable->zName = zName;
  pTable->iPKey = -1;
  pTable->nRef = 1;

  /* 3. 设置为当前表 */
  pParse->pNewTable = pTable;
}

/*
** 添加列到表
** 源码位置: src/build.c
*/
void sqlite3AddColumn(
  Parse *pParse,
  Token *pName,
  char *zType
){
  Table *pTable;
  Column *pCol;

  pTable = pParse->pNewTable;
  if( pTable==0 ) return;

  /* 1. 扩展列数组 */
  pTable->aCol = sqlite3DbRealloc(pTable->db,
                                  pTable->aCol,
                                  (pTable->nCol+1)*sizeof(Column));

  /* 2. 初始化新列 */
  pCol = &pTable->aCol[pTable->nCol];
  memset(pCol, 0, sizeof(Column));

  /* 3. 设置列名 */
  pCol->zName = sqlite3NameFromToken(pTable->db, pName);

  /* 4. 设置类型亲和性 */
  pCol->affinity = sqlite3AffinityType(zType, 0);

  pTable->nCol++;
}

/*
** 完成表创建
** 源码位置: src/build.c
*/
void sqlite3EndTable(
  Parse *pParse,
  Token *pCons,
  Token *pEnd
){
  Table *pTable;
  Vdbe *v;

  pTable = pParse->pNewTable;
  if( pTable==0 ) return;

  /* 1. 生成VDBE代码 */
  v = sqlite3GetVdbe(pParse);
  sqlite3BeginWriteOperation(pParse, 1, 0);

  /* 2. 创建B-tree */
  int rootpage;
  sqlite3VdbeAddOp4(v, OP_CreateBtree, 0, 0, 0,
                   pTable->zName, P4_TRANSIENT);

  /* 3. 将Schema信息写入sqlite_master */
  sqlite3VdbeAddOp4(v, OP_Insert,
                   0, 0, 0,
                   (char*)pTable->zName, P4_TRANSIENT);

  /* 4. 创建主键索引(如果有) */
  if( pTable->iPKey>=0 ){
    createPrimaryKeyIndex(pParse, pTable);
  }

  /* 5. 添加到Schema */
  sqlite3SchemaInsert(pParse, pTable);
}

/*
** 解析CREATE INDEX语句
** 源码位置: src/build.c
*/
void sqlite3BeginIndex(
  Parse *pParse,
  Token *pName1,
  Token *pName2,
  Token *pTableName,
  int onError,
  Token *pStart,
  Expr *pPIWhere,
  int sortOrder
){
  /* 1. 查找表 */
  Table *pTab = sqlite3LocateTable(pParse, 0, pTableName->zName);

  /* 2. 创建Index对象 */
  Index *pIndex;
  pIndex = sqlite3AllocateIndexObject(pParse->db,
                                      0,
                                      pTab->nCol,
                                      0);

  /* 3. 设置索引信息 */
  pIndex->pTable = pTab;
  pIndex->zName = sqlite3NameFromToken(pParse->db, pName1);
  pIndex->onError = onError;

  /* 4. 设置当前索引 */
  pParse->pNewIndex = pIndex;
}

/*
** 添加索引列
** 源码位置: src/build.c
*/
void sqlite3AddIndexColumn(
  Parse *pParse,
  Token *pColName
){
  Index *pIndex;
  Table *pTable;
  int iCol;

  pIndex = pParse->pNewIndex;
  pTable = pParse->pNewTable;

  /* 1. 查找列 */
  iCol = sqlite3ColumnIndex(pTable, pColName->zName);

  /* 2. 添加到索引 */
  pIndex->aiColumn[pIndex->nColumn] = iCol;
  pIndex->azColl[pIndex->nColumn] = "BINARY";
  pIndex->aSortOrder[pIndex->nColumn] = sortOrder;

  pIndex->nColumn++;
}

/*
** 完成索引创建
** 源码位置: src/build.c
*/
void sqlite3EndIndex(
  Parse *pParse,
  Token *pCons
){
  Index *pIndex;
  Vdbe *v;

  pIndex = pParse->pNewIndex;
  if( pIndex==0 ) return;

  /* 1. 创建B-tree */
  v = sqlite3GetVdbe(pParse);
  sqlite3VdbeAddOp4(v, OP_CreateIndex, 0, 0, 0,
                   pIndex->zName, P4_TRANSIENT);

  /* 2. 写入sqlite_master */
  sqlite3VdbeAddOp4(v, OP_Insert,
                   0, 0, 0,
                   (char*)pIndex->zName, P4_TRANSIENT);

  /* 3. 构建索引内容 */
  sqlite3RefillIndex(pParse, pIndex, 0);

  /* 4. 添加到Schema */
  Table *pTable = pIndex->pTable;
  pIndex->pNext = pTable->pIndex;
  pTable->pIndex = pIndex;
}
```

---

## Schema修改操作

### ALTER TABLE实现

**源码位置：src/alter.c**

```c
/*
** ALTER TABLE实现
** 源码位置: src/alter.c
**
** SQLite的ALTER TABLE支持:
** 1. ALTER TABLE RENAME TO new_name
** 2. ALTER TABLE ADD COLUMN column_def
** 3. ALTER TABLE DROP COLUMN column_name (3.35.0+)
**
** 不支持:
** - 修改列类型
** - 修改列名(早期版本)
** - 添加/删除约束(部分支持)
*/

/*
** 重命名表
** 源码位置: src/alter.c
*/
void sqlite3AlterRenameTable(
  Parse *pParse,
  SrcList *pSrc,
  Token *pName
){
  Table *pTab;
  Vdbe *v;
  int iDb;

  /* 1. 查找表 */
  pTab = sqlite3LocateTable(pParse, 0, pSrc->a[0].zName);
  if( !pTab ) return;

  iDb = sqlite3SchemaToIndex(pParse->db, pTab->pSchema);

  /* 2. 开始写操作 */
  v = sqlite3GetVdbe(pParse);
  sqlite3BeginWriteOperation(pParse, 0, iDb);

  /* 3. 修改内部Schema */
  renameTable(pTab, pName->zName);

  /* 4. 更新sqlite_master */
  sqlite3VdbeAddOp4(v, OP_Rename,
                   0, 0, 0,
                   pName->zName, P4_TRANSIENT);

  /* 5. 修改相关对象 */
  /* - 触发器 */
  renameTriggerTables(pParse, pTab->zName, pName->zName);

  /* - 视图 */
  renameViewTables(pParse, pTab->zName, pName->zName);

  /* - 外键 */
  renameFkeyTables(pParse, pTab->zName, pName->zName);
}

/*
** 添加列
** 源码位置: src/alter.c
*/
void sqlite3AlterTableAddColumn(
  Parse *pParse,
  Token *pTableName,
  Token *pColumnName,
  char *zType,
  u8 notNull,
  Expr *pDflt
){
  Table *pTab;
  Vdbe *v;
  int iDb;
  int i;

  /* 1. 查找表 */
  pTab = sqlite3LocateTable(pParse, 0, pTableName->zName);
  if( !pTab ) return;

  iDb = sqlite3SchemaToIndex(pParse->db, pTab->pSchema);

  /* 2. 验证约束 */
  /* 不能添加NOT NULL列(除非有DEFAULT) */
  if( notNull && pDflt==0 ){
    sqlite3ErrorMsg(pParse,
      "Cannot add a NOT NULL column with default value NULL");
    return;
  }

  /* 3. 开始写操作 */
  v = sqlite3GetVdbe(pParse);
  sqlite3BeginWriteOperation(pParse, 0, iDb);

  /* 4. 扩展列数组 */
  pTab->aCol = sqlite3DbRealloc(pTab->db,
                                pTab->aCol,
                                (pTab->nCol+1)*sizeof(Column));

  /* 5. 初始化新列 */
  Column *pCol = &pTab->aCol[pTab->nCol];
  memset(pCol, 0, sizeof(Column));

  pCol->zName = sqlite3NameFromToken(pParse->db, pColumnName);
  pCol->affinity = sqlite3AffinityType(zType, 0);
  pCol->notNull = notNull;
  pCol->pDflt = pDflt;

  pTab->nCol++;

  /* 6. 更新sqlite_master */
  /* 重建CREATE TABLE语句 */
  char *zNewSql = rebuildCreateTableSql(pParse, pTab);
  sqlite3VdbeAddOp4(v, OP_Update,
                   0, 0, 0,
                   zNewSql, P4_TRANSIENT);

  /* 7. 更新现有行 */
  /* 为现有行添加新列的默认值 */
  if( pDflt ){
    sqlite3VdbeAddOp2(v, OP_Default, 0, 0);
    sqlite3VdbeAddOp2(v, OP_Update, 0, 0);
  }
}

/*
** 删除列(3.35.0+)
** 源码位置: src/alter.c
*/
void sqlite3AlterTableDropColumn(
  Parse *pParse,
  Token *pTableName,
  Token *pColumnName
){
  Table *pTab;
  Vdbe *v;
  int iDb;
  int iCol;

  /* 1. 查找表 */
  pTab = sqlite3LocateTable(pParse, 0, pTableName->zName);
  if( !pTab ) return;

  /* 2. 查找列 */
  iCol = sqlite3ColumnIndex(pTab, pColumnName->zName);
  if( iCol<0 ){
    sqlite3ErrorMsg(pParse, "no such column: %s", pColumnName->zName);
    return;
  }

  /* 3. 验证约束 */
  /* 不能删除主键列 */
  if( iCol==pTab->iPKey ){
    sqlite3ErrorMsg(pParse, "cannot drop primary key column");
    return;
  }

  /* 不能删除有外键引用的列 */
  if( isColumnReferenced(pTab, iCol) ){
    sqlite3ErrorMsg(pParse, "cannot drop column referenced by foreign key");
    return;
  }

  /* 4. 开始写操作 */
  iDb = sqlite3SchemaToIndex(pParse->db, pTab->pSchema);
  v = sqlite3GetVdbe(pParse);
  sqlite3BeginWriteOperation(pParse, 0, iDb);

  /* 5. 从Schema中移除列 */
  removeColumnFromSchema(pTab, iCol);

  /* 6. 重建表 */
  rebuildTable(pParse, pTab);

  /* 7. 更新sqlite_master */
  char *zNewSql = rebuildCreateTableSql(pParse, pTab);
  sqlite3VdbeAddOp4(v, OP_Update,
                   0, 0, 0,
                   zNewSql, P4_TRANSIENT);
}
```

---

## 版本控制机制

### Schema Cookie

**源码位置：src/build.c**

```c
/*
** Schema版本控制
** 源码位置: src/build.c
**
** schema_cookie:
** - 存储在数据库文件头
** - 每次Schema变化时递增
** - 用于检测Schema过时
**
** 工作流程:
** 1. 读取Schema时保存cookie值
** 2. 每次编译语句时检查cookie
** 3. 如果cookie变化，重新加载Schema
*/

/*
** 获取Schema版本
** 源码位置: src/build.c
*/
int sqlite3SchemaToIndex(
  sqlite3 *db,
  Schema *pSchema
){
  int i;
  for(i=0; i<db->nDb; i++){
    if( db->aDb[i].pSchema==pSchema ) return i;
  }
  return -1;
}

/*
** 增加Schema版本
** 源码位置: src/build.c
*/
void sqlite3ChangeSchema(
  Parse *pParse,
  int iDb
){
  Vdbe *v;
  v = sqlite3GetVdbe(pParse);

  /* 递增schema_cookie */
  sqlite3VdbeAddOp2(v, OP_Integer, 0, 0);
  sqlite3VdbeAddOp3(v, OP_SetCookie, iDb, 0, 0);

  /* 更新内存中的Schema */
  pParse->db->aDb[iDb].pSchema->schema_cookie++;
}

/*
** 检查Schema版本
** 源码位置: src/vdbe.c
*/
case OP_Transaction: {
  /* 开始事务时检查Schema版本 */
  int i = pOp->p1;  /* 数据库号 */

  /* 读取文件头中的cookie */
  int cookie;
  sqlite3BtreeGetMeta(db->aDb[i].pBt, 1, &cookie);

  /* 比较内存中的cookie */
  if( cookie!=db->aDb[i].pSchema->schema_cookie ){
    /* Schema已过期，重新加载 */
    sqlite3ParseSchema(pParse, db->aDb[i].zDbSName);
  }

  break;
}

/*
** 编译时Schema检查
** 源码位置: src/prepare.c
*/
int sqlite3Prepare(
  sqlite3 *db,
  const char *zSql,
  int nBytes,
  int saveSqlFlag,
  Vdbe *pReprepare
){
  int rc;
  Parse sParse;

  /* 1. 检查Schema版本 */
  rc = sqlite3SchemaValidate(db);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 解析SQL */
  rc = sqlite3RunParser(&sParse, zSql, &zErrMsg);

  /* 3. 编译VDBE */
  if( rc==SQLITE_OK ){
    rc = sqlite3VdbeFinish(&sParse);
  }

  return rc;
}
```

### Schema持久化

**源码位置：src/vdbe.c**

```c
/*
** Schema持久化到文件
** 源码位置: src/vdbe.c
*/

/*
** 写入sqlite_master记录
** 源码位置: src/vdbe.c
*/
case OP_Insert: {
  /* 输入:
   * - r[P2]: 要插入的数据
   * - P3: 是否更新
   */

  int i = pOp->p1;
  Mem *pData = &aMem[pOp->p2];

  /* 1. 插入到B-tree */
  rc = sqlite3BtreeInsert(pCrsr,
                        pData->z,
                        pData->n,
                        key,
                        keySize,
                        0,
                        0,
                        0
  );

  /* 2. 如果是Schema操作，更新Schema对象 */
  if( i==SCHEMA_TABLE_ROOTPAGE ){
    /* 更新内存中的Schema */
    sqlite3SchemaUpdate(db, pData);
  }

  /* 3. 更新schema_cookie */
  if( pOp->p3 & OPFLAG_SCHEMA_CHANGE ){
    sqlite3ChangeSchema(pParse, iDb);
  }

  break;
}

/*
** 删除Schema记录
** 源码位置: src/vdbe.c
*/
case OP_Delete: {
  /* 输入: P1: 光标号 */

  int i = pOp->p1;
  BtreeCursor *pCrsr = p->apCsr[i];

  /* 1. 从B-tree删除 */
  rc = sqlite3BtreeDelete(pCrsr, 0);

  /* 2. 如果是Schema操作，更新Schema对象 */
  if( i==SCHEMA_TABLE_ROOTPAGE ){
    /* 从内存Schema中移除 */
    sqlite3SchemaRemove(db, key);
  }

  /* 3. 更新schema_cookie */
  sqlite3ChangeSchema(pParse, iDb);

  break;
}
```

---

## 系统表详解

### 查询Schema信息

```sql
-- 查询所有表和视图
SELECT
  type,
  name,
  sql
FROM sqlite_master
WHERE type IN ('table', 'view')
ORDER BY name;

-- 查询表结构
SELECT
  sql
FROM sqlite_master
WHERE type='table' AND name='users';

-- 查询所有索引
SELECT
  name AS index_name,
  tbl_name AS table_name,
  sql
FROM sqlite_master
WHERE type='index'
  AND tbl_name='users';

-- 查询索引列(解析sql)
WITH idx_columns AS (
  SELECT
    name AS index_name,
    sql
  FROM sqlite_master
  WHERE type='index'
)
SELECT
  index_name,
  substr(sql, instr(sql, '(') + 1) AS columns
FROM idx_columns;

-- 查询所有触发器
SELECT
  name AS trigger_name,
  tbl_name AS table_name,
  sql
FROM sqlite_master
WHERE type='trigger';

-- 查询外键关系
SELECT
  m1.name AS table_name,
  m2.name AS referenced_table,
  sql
FROM sqlite_master m1
JOIN sqlite_master m2
  ON m1.sql LIKE 'REFERENCES ' || m2.name || '%'
WHERE m1.type='table';

-- 查询表统计信息
SELECT
  tbl AS table_name,
  idx AS index_name,
  stat AS statistics
FROM sqlite_stat1
WHERE tbl='users'
ORDER BY idx;

-- 计算表数量
SELECT count(*) AS table_count
FROM sqlite_master
WHERE type='table';

-- 计算索引数量
SELECT count(*) AS index_count
FROM sqlite_master
WHERE type='index';

-- 查询Schema版本
PRAGMA schema_version;
PRAGMA user_version;
```

---

## Schema缓存管理

### 缓存机制

**源码位置：src/sqliteInt.h**

```c
/*
** Schema缓存管理
** 源码位置: src/sqliteInt.h
*/

/*
** 查找表(从缓存)
** 源码位置: src/build.c
*/
Table *sqlite3FindTable(
  sqlite3 *db,
  const char *zName,
  const char *zDatabase
){
  Table *p;
  Schema *pSchema;

  /* 1. 查找Schema */
  if( zDatabase ){
    int iDb = sqlite3FindDbName(db, zDatabase);
    if( iDb<0 ) return 0;
    pSchema = db->aDb[iDb].pSchema;
  }else{
    pSchema = db->aDb[0].pSchema;
  }

  /* 2. 从哈希表查找 */
  p = sqlite3HashFind(&pSchema->tblHash, zName);

  return p;
}

/*
** 添加表到缓存
** 源码位置: src/build.c
*/
void sqlite3SchemaInsert(
  Parse *pParse,
  Table *pTable
){
  Schema *pSchema;
  char *zName;

  pSchema = pTable->pSchema;
  zName = pTable->zName;

  /* 插入到哈希表 */
  sqlite3HashInsert(&pSchema->tblHash, zName, pTable);

  /* 增加引用计数 */
  pTable->nRef++;
}

/*
** 移除表从缓存
** 源码位置: src/build.c
*/
void sqlite3SchemaRemove(
  Parse *pParse,
  Table *pTable
){
  Schema *pSchema;
  char *zName;

  pSchema = pTable->pSchema;
  zName = pTable->zName;

  /* 从哈希表移除 */
  sqlite3HashRemove(&pSchema->tblHash, zName);

  /* 减少引用计数 */
  pTable->nRef--;
  if( pTable->nRef==0 ){
    /* 释放表对象 */
    sqlite3DeleteTable(pParse->db, pTable);
  }
}

/*
** 清空Schema缓存
** 源码位置: src/build.c
*/
void sqlite3ResetSchema(
  sqlite3 *db,
  int iDb
){
  Schema *pSchema;
  HashElem *p;

  pSchema = db->aDb[iDb].pSchema;

  /* 清空所有表 */
  for(p=sqliteHashFirst(&pSchema->tblHash);
      p;
      p=sqliteHashNext(p)){
    Table *pTab = sqliteHashData(p);
    sqlite3DeleteTable(db, pTab);
  }
  sqliteHashClear(&pSchema->tblHash);

  /* 清空所有索引 */
  sqliteHashClear(&pSchema->idxHash);

  /* 清空所有触发器 */
  sqliteHashClear(&pSchema->trigHash);

  /* 清空所有外键 */
  sqliteHashClear(&pSchema->fkeyHash);
}
```

---

## 实战案例

### 案例1: Schema迁移工具

```sql
-- Schema迁移脚本

-- 1. 创建迁移历史表
CREATE TABLE schema_migrations (
  version INTEGER PRIMARY KEY,
  applied_at INTEGER DEFAULT (unixepoch()),
  description TEXT
);

-- 2. 应用迁移
CREATE FUNCTION apply_migration(
  version INTEGER,
  description TEXT,
  sql TEXT
) AS $$
BEGIN
  -- 检查是否已应用
  SELECT 1 FROM schema_migrations WHERE version = version;

  -- 执行迁移
  EXECUTE sql;

  -- 记录迁移
  INSERT INTO schema_migrations (version, description, sql)
  VALUES (version, description, sql);
END;
$$;

-- 3. 示例迁移
-- 迁移1: 创建用户表
SELECT apply_migration(
  1,
  'Create users table',
  'CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at INTEGER DEFAULT (unixepoch())
  )'
);

-- 迁移2: 添加索引
SELECT apply_migration(
  2,
  'Add index on created_at',
  'CREATE INDEX idx_users_created_at ON users(created_at)'
);

-- 迁移3: 添加列
SELECT apply_migration(
  3,
  'Add status column',
  'ALTER TABLE users ADD COLUMN status TEXT DEFAULT ''active'''
);

-- 4. 回滚迁移(手动)
CREATE FUNCTION rollback_migration(
  version INTEGER,
  sql TEXT
) AS $$
BEGIN
  -- 执行回滚SQL
  EXECUTE sql;

  -- 删除迁移记录
  DELETE FROM schema_migrations WHERE version = version;
END;
$$;

-- 回滚示例
SELECT rollback_migration(
  3,
  'CREATE TABLE users_backup AS SELECT * FROM users;
   DROP TABLE users;
   ALTER TABLE users_backup RENAME TO users;'
);
```

### 案例2: Schema比较工具

```sql
-- 比较两个数据库的Schema差异

-- 1. 导出Schema到表
CREATE TEMP TABLE schema_export1 AS
SELECT * FROM sqlite_master;

ATTACH DATABASE 'other.db' AS other;

CREATE TEMP TABLE schema_export2 AS
SELECT * FROM other.sqlite_master;

-- 2. 找出差异
-- 只在db1中的对象
SELECT type, name
FROM schema_export1
WHERE (type, name) NOT IN (
  SELECT type, name FROM schema_export2
);

-- 只在db2中的对象
SELECT type, name
FROM schema_export2
WHERE (type, name) NOT IN (
  SELECT type, name FROM schema_export1
);

-- 3. 比较表结构
WITH table_diffs AS (
  SELECT
    e1.name AS table_name,
    e1.sql AS sql1,
    e2.sql AS sql2
  FROM schema_export1 e1
  LEFT JOIN schema_export2 e2
    ON e1.name = e2.name
       AND e1.type = e2.type
       AND e1.type = 'table'
)
SELECT
  table_name,
  CASE
    WHEN sql2 IS NULL THEN 'Only in DB1'
    WHEN sql1 IS NULL THEN 'Only in DB2'
    WHEN sql1 != sql2 THEN 'Different'
    ELSE 'Same'
  END AS diff_type
FROM table_diffs
WHERE sql1 != sql2 OR sql2 IS NULL;

-- 4. 比较索引
SELECT
  e1.name AS index_name,
  e1.tbl_name AS table_name,
  CASE
    WHEN e2.name IS NULL THEN 'Only in DB1'
    WHEN e1.name IS NULL THEN 'Only in DB2'
    ELSE 'Both'
  END AS diff_type
FROM schema_export1 e1
FULL OUTER JOIN schema_export2 e2
  ON e1.name = e2.name
     AND e1.type = e2.type
     AND e1.type = 'index'
WHERE (e1.name IS NULL OR e2.name IS NULL)
   OR (e1.tbl_name != e2.tbl_name);

DETACH DATABASE other;
```

### 案例3: Schema文档生成

```sql
-- 生成Schema文档

-- 1. 创建文档表
CREATE TABLE schema_documentation (
  table_name TEXT,
  column_name TEXT,
  data_type TEXT,
  is_nullable INTEGER,
  default_value TEXT,
  is_pk INTEGER,
  description TEXT
);

-- 2. 提取表结构
INSERT INTO schema_documentation (table_name, column_name, data_type)
SELECT
  m.name AS table_name,
  -- 解析sql提取列信息
  '...' AS column_name,
  '...' AS data_type
FROM sqlite_master m
WHERE m.type = 'table'
  AND m.name NOT LIKE 'sqlite_%';

-- 3. 生成Markdown文档
SELECT
  '# ' || table_name || '\n\n' ||
  '## Columns\n\n' ||
  '| Column | Type | Nullable | Default | Primary Key |\n' ||
  '|--------|------|----------|---------|-------------|\n' ||
  GROUP_CONCAT(
    '| ' || column_name ||
    ' | ' || data_type ||
    ' | ' || is_nullable ||
    ' | ' || COALESCE(default_value, '') ||
    ' | ' || is_pk || ' |\n',
    ''
  ) AS markdown
FROM schema_documentation
GROUP BY table_name;
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| src/sqliteInt.h | 内部定义 |
| src/build.c | Schema创建 |
| src/alter.c | ALTER TABLE |
| src/parse.y | SQL解析 |
| src/prepare.c | 语句准备 |

### 关键函数

**源码位置：src/**


int sqlite3InitOne(sqlite3*, int, char**);
int sqlite3ReadSchema(sqlite3*, int);
void sqlite3StartTable(...);
void sqlite3AddColumn(...);
void sqlite3EndTable(...);
void sqlite3BeginIndex(...);
void sqlite3AddIndexColumn(...);
void sqlite3EndIndex(...);
void sqlite3AlterRenameTable(...);
void sqlite3AlterTableAddColumn(...);
Table *sqlite3FindTable(sqlite3*, const char*, const char*);

---

## 延伸阅读

- [数据库文件格式完整解析.md](./数据库文件格式完整解析.md) - 文件格式
- [B-tree平衡与分裂算法详解.md](./B-tree平衡与分裂算法详解.md) - B-tree结构
- [SQL执行全流程追踪.md](./SQL执行全流程追踪.md) - 执行流程
- [解析器实现完全解析.md](./解析器实现完全解析.md) - SQL解析

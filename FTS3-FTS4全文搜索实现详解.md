# FTS3/FTS4全文搜索实现详解

> 深入理解SQLite全文搜索索引、倒排索引和查询处理

---

## 目录

1. [FTS3/4系统概述](#fts34系统概述)
2. [倒排索引数据结构](#倒排索引数据结构)
3. [分词器与Tokenizer](#分词器与tokenizer)
4. [索引构建与维护](#索引构建与维护)
5. [查询处理与匹配](#查询处理与匹配)
6. [排名算法实现](#排名算法实现)
7. [性能优化策略](#性能优化策略)
8. [实战案例](#实战案例)

---

## FTS3/4系统概述

### FTS架构对比

**源码位置：ext/fts3/, ext/fts5/**

```
┌──────────────────────────────────────────────────────────────┐
│              FTS3/FTS4 vs FTS5 架构对比                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  FTS3/FTS4 (Legacy)                                         │
│  ├── 倒排索引                                               │
│  │   ├── Term → DocID列表                                  │
│  │   ├── 位置信息存储                                       │
│  │   └─ 变长编码                                           │
│  │                                                        │
│  ├── Shadow表                                             │
│  │   ├── %_content  (原始内容)                             │
│  │   ├── %_segments (词段数据)                             │
│  │   ├── %_segdir   (词段目录)                             │
│  │   ├── %_docsize  (文档大小)                             │
│  │   ├── %_stat     (统计信息)                             │
│  │   └─ %_dir      (FTS4专用)                              │
│  │                                                        │
│  ├── 查询处理                                               │
│  │   ├── MATCH运算符                                       │
│  │   ├── Boolean表达式                                     │
│  │   └─ NEAR查询                                          │
│  │                                                        │
│  └── 限制                                                  │
│      └─ 性能不如FTS5                                        │
│                                                              │
│  FTS5 (Current)                                             │
│  ├── 改进的倒排索引                                         │
│  ├── 更好的排名算法(BM25)                                   │
│  ├── 更高效的存储                                           │
│  └── 更多的查询选项                                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**源码位置：ext/fts3/fts3Int.h**

```c
/*
** FTS3/FTS4核心数据结构
** 源码位置: ext/fts3/fts3Int.h
*/

/*
** FTS虚拟表结构
*/
typedef struct Fts3Table {
  sqlite3_vtab base;           /* 基类: 虚拟表 */
  sqlite3 *db;                 /* 数据库连接 */
  const char *zDb;             /* 数据库名 */
  const char *zName;           /* 虚拟表名 */
  int nColumn;                 /* 列数 */
  char **azColumn;             /* 列名数组 */
  int *abNotindexed;           /* 跳过索引的列标记 */
  int nPendingData;            /* 待处理数据大小 */

  /* Tokenizer相关 */
  sqlite3_tokenizer *pTokenizer;  /* 分词器 */
  sqlite3_tokenizer_module *pTokModule;

  /* Shadow表名 */
  char *zReadExprlist;         /* SELECT表达式列表 */

  /* FTS4特定 */
  int bHasStat;                /* 是否有_stat表 */
  int bHasDocsize;             /* 是否有_docsize表 */
  int nLeafMax;                /* 最大叶子节点数 */

  /* 查询优化 */
  int nMergeCount;             /* 合并计数 */
  i64 iNextDocid;              /* 下一个DocID */
} Fts3Table;

/*
** 词段(Segment)结构
** FTS3/4使用分段存储倒排索引
*/
typedef struct Fts3Segment {
  i64 iStartBlock;             /* 起始块号 */
  i64 iEndBlock;               /* 结束块号 */
  i64 iRootLeaf;               /* 根叶子节点 */
  int nRootData;               /* 根数据大小 */
  char *RootData;              /* 根数据 */
} Fts3Segment;

/*
** 词段目录项
** 用于跟踪所有词段
*/
typedef struct Fts3SegFilter {
  int iCol;                    /* 列过滤 (-1=所有列) */
  int flags;                   /* 标志位 */
  const char *zTerm;           /* 术语(可选) */
  int nTerm;                   /* 术语长度 */
  int iLevel;                  /* 层级过滤 */
} Fts3SegFilter;

/*
** 词段遍历器
** 用于扫描倒排索引
*/
typedef struct Fts3SegReader {
  Fts3Table *pTable;           /* 虚拟表引用 */
  int iIdx;                    /* 索引号 */
  int iLevel;                  /* 层级 */
  int idx;                     /* 层内索引 */
  int bReverse;                /* 反向遍历 */

  /* 读取状态 */
  char *aNode;                 /* 当前节点数据 */
  int nNode;                   /* 节点大小 */
  char *pTerm;                 /* 当前术语 */
  int nTerm;                   /* 术语长度 */
  int iDocid;                  /* 当前DocID */
  int iPngIdx;                 /* 压缩索引 */

  /* 块信息 */
  i64 iStartBlock;             /* 起始块 */
  i64 iEndBlock;               /* 结束块 */
  sqlite3_stmt *pStmt;         /* 读取语句 */
} Fts3SegReader;

/*
** 文档写入器
** 处理INSERT/UPDATE/DELETE
*/
typedef struct Fts3TableToken {
  int iPos;                    /* 位置 */
  int iOff;                    /* 字节偏移 */
  int n;                       /* token长度 */
  char *z;                     /* token文本 */
} Fts3TableToken;
```

---

## 倒排索引数据结构

### 倒排索引原理

**源码位置：ext/fts3/fts3_write.c**

```c
/*
** 倒排索引(Inverted Index)结构
** 源码位置: ext/fts3/fts3_write.c
*/

/*
** 倒排索引存储格式
**
** 对于每个term，存储:
** {
**   term: "单词"
**   doclist: {
**     docid1: [pos1, pos2, pos3, ...],
**     docid2: [pos1, pos2, ...],
**     ...
**   }
** }
**
** 编码方式:
** - DocID使用varint编码(差值编码)
** - Position使用varint编码(差值编码)
** - 连接存储为一个二进制blob
**
** 示例:
** term = "sqlite"
** doclist = {
**   docid=1, positions=[0, 15, 42],
**   docid=5, positions=[7, 23],
**   docid=9, positions=[3]
** }
**
** 编码后:
** [docid_delta=1, pos_delta=0, pos_delta=15, pos_delta=27,
**  docid_delta=4, pos_delta=7, pos_delta=16,
**  docid_delta=4, pos_delta=3]
*/

/*
** 写入倒排索引
** 源码位置: ext/fts3/fts3_write.c
*/
static int fts3WriteSegment(
  Fts3Table *p,                /* FTS表 */
  int iLevel,                  /* 层级 */
  Fts3SegWriter *pWriter,      /* 写入器 */
  int iIdx                     /* 索引号 */
){
  int rc = SQLITE_OK;
  char *zRoot = NULL;
  int nRoot = 0;

  /* 1. 获取当前最大block号 */
  sqlite3_stmt *pStmt;
  pStmt = p->apSegment[iIdx]->pStmt;
  rc = sqlite3_bind_int(pStmt, 1, iLevel);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 写入数据块 */
  while( pWriter->aData ){
    /* 插入block到%_segments表 */
    rc = fts3WriteBlock(p, pWriter->aData, pWriter->nData,
                       &pWriter->iBlock);
    if( rc!=SQLITE_OK ) break;

    /* 释放已写数据 */
    sqlite3_free(pWriter->aData);
    pWriter->aData = NULL;
  }

  /* 3. 更新%_segdir表 */
  if( rc==SQLITE_OK ){
    rc = fts3WriteSegdir(p, iLevel, iIdx,
                        pWriter->iFirst, pWriter->iLast,
                        pWriter->iRootBlock, zRoot, nRoot);
  }

  return rc;
}

/*
** SegWriter写入器结构
** 用于构建单个词段
*/
typedef struct Fts3SegWriter {
  i64 iBlock;                  /* 当前block号 */
  char *aData;                 /* 数据缓冲区 */
  int nData;                   /* 数据大小 */
  int nDataUsed;               /* 已使用大小 */

  /* Term缓冲 */
  char *zTerm;                 /* 上一个term */
  int nTerm;                   /* term长度 */

  /* Doclist缓冲 */
  char *zDoclist;              /* doclist缓冲区 */
  int nDoclist;                /* doclist大小 */

  /* 统计 */
  int iFirst;                  /* 第一个block */
  int iLast;                   /* 最后一个block */
  int nLeaf;                   /* 叶子节点数 */
  int nRoot;                   /* 根节点大小 */
} Fts3SegWriter;

/*
** 添加term到词段
** 源码位置: ext/fts3/fts3_write.c
*/
static int fts3SegWriterAdd(
  Fts3SegWriter *pWriter,
  int iCol,
  int iPos,
  const char *zTerm,
  int nTerm,
  int iDocid
){
  /* 1. 检查是否是新term */
  if( pWriter->nTerm==0 ||
      fts3TermCmp(pWriter->zTerm, pWriter->nTerm, zTerm, nTerm)!=0 ){

    /* 如果已有数据，先flush */
    if( pWriter->nData>0 ){
      fts3FlushNode(pWriter);
    }

    /* 存储新term */
    pWriter->zTerm = sqlite3_malloc(nTerm);
    memcpy(pWriter->zTerm, zTerm, nTerm);
    pWriter->nTerm = nTerm;
  }

  /* 2. 添加到doclist */
  /* 使用varint编码增量 */
  char aVarint[16];
  int nVarint;

  /* DocID差值 */
  if( pWriter->iDocid!=iDocid ){
    nVarint = sqlite3PutVarint(aVarint, iDocid - pWriter->iDocid);
    fts3AppendData(pWriter, aVarint, nVarint);
    pWriter->iDocid = iDocid;
  }

  /* 位置差值 */
  nVarint = sqlite3PutVarint(aVarint, (iPos << 2) | iCol);
  fts3AppendData(pWriter, aVarint, nVarint);

  return SQLITE_OK;
}

/*
** Varint编码
** 源码位置: src/util.c
**
** Varint格式:
** - 使用7位数据 + 1位继续标志
** - 最高位为1表示还有后续字节
** - 小整数用1字节，大整数用多字节
**
** 示例:
** 300 (0x012C) -> [0xAC, 0x02]
**   300 = 256 + 44
**   Byte1: 0b10101100 (44 + 0x80)
**   Byte2: 0b00000010 (2)
*/
int sqlite3PutVarint(unsigned char *p, u64 v){
  int i, n;
  u8 buf[10];

  if( v & (((u64)0xff000000)<<32) ){
    p[8] = (u8)v;
    v >>= 8;
    i = 7;
  }else{
    i = 9;
  }

  for(; i>=0; i--){
    buf[i] = (u8)((v & 0x7f) | 0x80);
    v >>= 7;
  }

  buf[9] &= 0x7f;  /* 最后一个字节 */
  n = 10 - buf[9];
  memcpy(p, &buf[10-n], n);
  return n;
}

/*
** Varint解码
*/
int sqlite3GetVarint(const unsigned char *p, u64 *v){
  u32 x = 0;
  int n = 0;
  u8 c;

  do{
    c = p[n++];
    x = (x<<7) | (c&0x7f);
  }while( c&0x80 && n<9 );

  *v = x;
  return n;
}
```

### 倒排索引查询

**源码位置：ext/fts3/fts3.c**

```c
/*
** 查询倒排索引
** 源码位置: ext/fts3/fts3.c
*/
static int fts3TermQuery(
  Fts3Table *p,                /* FTS表 */
  const char *zTerm,            /* 查询term */
  int nTerm,                    /* term长度 */
  Fts3SegFilter *pFilter,       /* 过滤器 */
  Fts3SegReader **ppReader      /* 输出: 读取器 */
){
  int rc = SQLITE_OK;
  int iIdx;
  Fts3SegReader *pReader = NULL;

  /* 1. 为每个索引创建reader */
  for(iIdx=0; iIdx<p->nIndex; iIdx++){
    Fts3SegReader *pNew = NULL;

    /* 2. 从%_segdir读取词段信息 */
    rc = fts3SegReaderNew(p, iIdx, pFilter->iLevel,
                         zTerm, nTerm, &pNew);
    if( rc!=SQLITE_OK ) break;

    /* 3. 链接到reader链表 */
    pNew->pNext = pReader;
    pReader = pNew;
  }

  *ppReader = pReader;
  return rc;
}

/*
** 创建词段读取器
** 源码位置: ext/fts3/fts3.c
*/
static int fts3SegReaderNew(
  Fts3Table *p,
  int iIdx,
  int iLevel,
  const char *zTerm,
  int nTerm,
  Fts3SegReader **ppReader
){
  Fts3SegReader *pReader;
  int rc = SQLITE_OK;

  /* 分配reader */
  pReader = sqlite3_malloc(sizeof(Fts3SegReader));
  memset(pReader, 0, sizeof(Fts3SegReader));
  pReader->pTable = p;
  pReader->iIdx = iIdx;
  pReader->iLevel = iLevel;

  /* 如果指定了term，seek到该term */
  if( zTerm ){
    rc = fts3SegReaderSeek(pReader, zTerm, nTerm);
  }else{
    rc = fts3SegReaderStart(pReader);
  }

  *ppReader = pReader;
  return rc;
}

/*
** Seek到指定term
** 使用B-tree查找term位置
*/
static int fts3SegReaderSeek(
  Fts3SegReader *pReader,
  const char *zTerm,
  int nTerm
){
  /* 1. 读取根节点 */
  /* 2. 二分查找term */
  /* 3. 加载叶子节点 */
  /* 4. 定位到term位置 */

  return SQLITE_OK;
}
```

---

## 分词器与Tokenizer

### Tokenizer接口

**源码位置：ext/fts3/fts3_tokenizer.h**

```c
/*
** Tokenizer接口定义
** 源码位置: ext/fts3/fts3_tokenizer.h
*/

/*
** Tokenizer模块
*/
typedef struct sqlite3_tokenizer_module {
  int iVersion;                /* 版本号 */

  /* 创建tokenizer实例 */
  int (*xCreate)(
    int nArg,                   /* 参数个数 */
    const char * const *azArg,  /* 参数值 */
    sqlite3_tokenizer **ppTokenizer
  );

  /* 销毁tokenizer */
  int (*xDestroy)(sqlite3_tokenizer *pTokenizer);

  /* 打开tokenize会话 */
  int (*xOpen)(
    sqlite3_tokenizer *pTokenizer,
    const char *pInput,
    int nInput,
    sqlite3_tokenizer_cursor **ppCursor
  );

  /* 关闭tokenize会话 */
  int (*xClose)(sqlite3_tokenizer_cursor *pCursor);

  /* 获取下一个token */
  int (*xNext)(
    sqlite3_tokenizer_cursor *pCursor,
    const char **ppToken,
    int *pnBytes,
    int *piStartOffset,
    int *piEndOffset,
    int *piPosition
  );
} sqlite3_tokenizer_module;

/*
** Tokenizer实例
*/
typedef struct sqlite3_tokenizer {
  const sqlite3_tokenizer_module *pModule;  /* 模块方法 */
  void *pUserData;                          /* 用户数据 */
} sqlite3_tokenizer;

/*
** Tokenizer游标
** 用于遍历tokens
*/
typedef struct sqlite3_tokenizer_cursor {
  const sqlite3_tokenizer_module *pModule;  /* 模块方法 */
  void *pUserData;                          /* 用户数据 */
} sqlite3_tokenizer_cursor;
```

### Simple分词器实现

**源码位置：ext/fts3/fts3_tokenizer1.c**

```c
/*
** Simple分词器实现
** 源码位置: ext/fts3/fts3_tokenizer1.c
**
** 算法:
** - 按空白字符分割
** - 过滤标点符号
** - 转换为小写(可选)
*/

/*
** 分词器游标
*/
typedef struct simple_tokenizer_cursor {
  const char *pInput;          /* 输入文本 */
  int nInput;                  /* 输入长度 */
  int iOffset;                 /* 当前偏移 */
  int iToken;                  /* Token序号 */
  char *zToken;                /* 当前token */
  int nToken;                  /* token长度 */
} simple_tokenizer_cursor;

/*
** 创建分词器
*/
static int simpleCreate(
  int nArg,
  const char * const *azArg,
  sqlite3_tokenizer **ppTokenizer
){
  simple_tokenizer *p;

  p = sqlite3_malloc(sizeof(simple_tokenizer));
  p->bFold = 0;  /* 是否转小写 */

  /* 解析参数 */
  if( nArg>0 ){
    if( strcmp(azArg[0], "porter")==0 ){
      /* 使用Porter词干提取器 */
    }
  }

  *ppTokenizer = (sqlite3_tokenizer *)p;
  return SQLITE_OK;
}

/*
** 打开tokenize会话
*/
static int simpleOpen(
  sqlite3_tokenizer *pTokenizer,
  const char *pInput,
  int nInput,
  sqlite3_tokenizer_cursor **ppCursor
){
  simple_tokenizer_cursor *pCsr;

  pCsr = sqlite3_malloc(sizeof(simple_tokenizer_cursor));
  pCsr->pInput = pInput;
  pCsr->nInput = nInput;
  pCsr->iOffset = 0;
  pCsr->iToken = 0;
  pCsr->zToken = NULL;

  *ppCursor = (sqlite3_tokenizer_cursor *)pCsr;
  return SQLITE_OK;
}

/*
** 获取下一个token
*/
static int simpleNext(
  sqlite3_tokenizer_cursor *pCursor,
  const char **ppToken,
  int *pnBytes,
  int *piStartOffset,
  int *piEndOffset,
  int *piPosition
){
  simple_tokenizer_cursor *pCsr = (simple_tokenizer_cursor *)pCursor;
  int iStart;

  /* 跳过前导空白 */
  while( pCsr->iOffset<pCsr->nInput &&
         fts3_is_whitespace(pCsr->pInput[pCsr->iOffset]) ){
    pCsr->iOffset++;
  }

  if( pCsr->iOffset>=pCsr->nInput ){
    return SQLITE_DONE;  /* EOF */
  }

  /* 记录token开始 */
  iStart = pCsr->iOffset;

  /* 扫描token直到空白或标点 */
  while( pCsr->iOffset<pCsr->nInput &&
         !fts3_is_whitespace(pCsr->pInput[pCsr->iOffset]) &&
         !fts3_is_punctuation(pCsr->pInput[pCsr->iOffset]) ){
    pCsr->iOffset++;
  }

  /* 提取token */
  pCsr->nToken = pCsr->iOffset - iStart;
  pCsr->zToken = sqlite3_malloc(pCsr->nToken + 1);
  memcpy(pCsr->zToken, &pCsr->pInput[iStart], pCsr->nToken);
  pCsr->zToken[pCsr->nToken] = '\0';

  /* 转小写(可选) */
  if( ((simple_tokenizer *)pCursor->pTokenizer)->bFold ){
    fts3_unicode2ascii(pCsr->zToken, pCsr->nToken);
  }

  /* 返回结果 */
  *ppToken = pCsr->zToken;
  *pnBytes = pCsr->nToken;
  *piStartOffset = iStart;
  *piEndOffset = pCsr->iOffset;
  *piPosition = pCsr->iToken++;

  return SQLITE_OK;
}

/*
** 关闭游标
*/
static int simpleClose(sqlite3_tokenizer_cursor *pCursor){
  simple_tokenizer_cursor *pCsr = (simple_tokenizer_cursor *)pCursor;
  sqlite3_free(pCsr->zToken);
  sqlite3_free(pCsr);
  return SQLITE_OK;
}
```

### Porter分词器

**源码位置：ext/fts3/fts3_porter.c**

```c
/*
** Porter词干提取器
** 源码位置: ext/fts3/fts3_porter.c
**
** 基于Porter Stemming Algorithm
** 将单词还原为词干形式
** 示例:
**   running -> run
**   jumps   -> jump
**   happily -> happili
*/

/*
** Porter词干提取步骤
*/
static int porterStem(char *z, int n){
  /* 步骤1a: 处理复数 */
  if( z[n-1]=='s' ){
    if( z[n-2]=='e' ){
      if( z[n-3]=='i' ){
        /* ies -> y */
        z[n-3] = 'y';
        n -= 2;
      }else{
        /* es -> (删除) */
        z[n-2] = '\0';
        n -= 2;
      }
    }else if( z[n-2]=='s' && z[n-3]=='s' ){
      /* sses -> ss */
      n--;
    }else{
      /* s -> (删除) */
      z[n-1] = '\0';
      n--;
    }
  }

  /* 步骤1b: 处理-ed, -ing */
  if( n>4 && memcmp(&z[n-3], "ing", 3)==0 ){
    n -= 3;
    if( n>2 && z[n-1]=='g' && z[n-2]=='n' && z[n-3]=='i' ){
      /* 双写结尾还原 */
    }
  }

  /* 步骤2: 处理-y */
  /* 步骤3: 处理-ative等 */
  /* 步骤4: 处理-ive等 */
  /* 步骤5a: 处理-e */
  /* 步骤5b: 处理双写 */

  return n;
}
```

---

## 索引构建与维护

### 索引创建流程

**源码位置：ext/fts3/fts3_write.c**

```c
/*
** 创建FTS虚拟表
** 源码位置: ext/fts3/fts3.c
*/
static int fts3InitVtab(
  sqlite3 *db,
  void *pAux,
  int argc,
  const char *const *argv,
  sqlite3_vtab **ppVTab,
  char **pzErr
){
  Fts3Table *p;
  int rc;
  int iCol;
  char *zSql;

  /* 1. 分配FTS表结构 */
  p = (Fts3Table *)sqlite3_malloc(sizeof(Fts3Table));
  memset(p, 0, sizeof(Fts3Table));
  p->db = db;

  /* 2. 解析列定义 */
  p->nColumn = argc - 3;
  p->azColumn = sqlite3_malloc(p->nColumn * sizeof(char *));
  for(iCol=0; iCol<p->nColumn; iCol++){
    p->azColumn[iCol] = sqlite3_mprintf("%s", argv[iCol+3]);
  }

  /* 3. 创建Shadow表 */
  /* %_content表: 存储原始内容 */
  zSql = sqlite3_mprintf(
    "CREATE TABLE %Q.'%q_content'("
    "  docid INTEGER PRIMARY KEY,",
    argv[2], argv[2]
  );
  for(iCol=0; iCol<p->nColumn; iCol++){
    zSql = sqlite3_mprintf("%z%sc%u TEXT", zSql,
                          iCol?",":"", iCol);
  }
  zSql = sqlite3_mprintf("%z)", zSql);
  rc = sqlite3_exec(db, zSql, 0, 0, pzErr);
  sqlite3_free(zSql);

  if( rc!=SQLITE_OK ) return rc;

  /* %_segments表: 存储词段数据 */
  zSql = sqlite3_mprintf(
    "CREATE TABLE %Q.'%q_segments'("
    "  blockid INTEGER PRIMARY KEY, "
    "  block BLOB);",
    argv[2], argv[2]
  );
  rc = sqlite3_exec(db, zSql, 0, 0, pzErr);
  sqlite3_free(zSql);

  if( rc!=SQLITE_OK ) return rc;

  /* %_segdir表: 存储词段目录 */
  zSql = sqlite3_mprintf(
    "CREATE TABLE %Q.'%q_segdir'("
    "  level INTEGER, "
    "  idx INTEGER, "
    "  start_block INTEGER, "
    "  leaves_end_block INTEGER, "
    "  end_block INTEGER, "
    "  root BLOB, "
    "  PRIMARY KEY(level, idx));",
    argv[2], argv[2]
  );
  rc = sqlite3_exec(db, zSql, 0, 0, pzErr);
  sqlite3_free(zSql);

  if( rc!=SQLITE_OK ) return rc;

  /* FTS4额外表 */
  if( fts3_is_fts4(argv) ){
    /* %_stat表 */
    zSql = sqlite3_mprintf(
      "CREATE TABLE %Q.'%q_stat'(value BLOB);",
      argv[2], argv[2]
    );
    rc = sqlite3_exec(db, zSql, 0, 0, pzErr);
    sqlite3_free(zSql);

    /* %_docsize表 */
    zSql = sqlite3_mprintf(
      "CREATE TABLE %Q.'%q_docsize'("
      "  docid INTEGER PRIMARY KEY, "
      "  size BLOB);",
      argv[2], argv[2]
    );
    rc = sqlite3_exec(db, zSql, 0, 0, pzErr);
    sqlite3_free(zSql);
  }

  *ppVTab = (sqlite3_vtab *)p;
  return rc;
}
```

### 文档索引

**源码位置：ext/fts3/fts3_write.c**

```c
/*
** 插入文档到FTS表
** 源码位置: ext/fts3/fts3_write.c
*/
static int fts3InsertData(
  Fts3Table *p,
  sqlite3_value **apVal,
  sqlite3_int64 *piRowid
){
  int rc = SQLITE_OK;
  int iCol;
  sqlite3_int64 iRowid;

  /* 1. 获取或生成DocID */
  if( sqlite3_value_type(apVal[0])==SQLITE_NULL ){
    /* 自动生成DocID */
    iRowid = fts3NextDocid(p);
  }else{
    iRowid = sqlite3_value_int64(apVal[0]);
  }

  *piRowid = iRowid;

  /* 2. 插入到%_content表 */
  fts3ContentInsert(p, apVal, iRowid);

  /* 3. Tokenize并更新索引 */
  for(iCol=0; iCol<p->nColumn; iCol++){
    if( p->abNotindexed[iCol] ) continue;  /* 跳过未索引列 */

    const char *zText = (const char *)sqlite3_value_text(apVal[iCol+2]);
    int nText = sqlite3_value_bytes(apVal[iCol+2]);

    /* Tokenize */
    rc = fts3Tokenize(p, iCol, zText, nText, iRowid);
    if( rc!=SQLITE_OK ) break;
  }

  /* 4. 更新统计信息(FTS4) */
  if( p->bHasDocsize ){
    fts3UpdateDocsize(p, iRowid);
  }

  return rc;
}

/*
** Tokenize并更新索引
** 源码位置: ext/fts3/fts3_write.c
*/
static int fts3Tokenize(
  Fts3Table *p,
  int iCol,
  const char *zText,
  int nText,
  sqlite3_int64 iDocid
){
  sqlite3_tokenizer_cursor *pCsr;
  int rc;
  int iPos = 0;
  const char *zToken;
  int nToken;
  int iStartOff;
  int iEndOff;

  /* 1. 打开tokenizer */
  rc = p->pTokenizer->pModule->xOpen(p->pTokenizer,
                                     zText, nText, &pCsr);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 遍历所有tokens */
  while( SQLITE_OK==(rc = p->pTokenizer->pModule->xNext(
                        pCsr, &zToken, &nToken,
                        &iStartOff, &iEndOff, &iPos)) ){

    /* 3. 添加到倒排索引 */
    rc = fts3InsertTerm(p, iCol, iPos, zToken, nToken, iDocid);
    if( rc!=SQLITE_OK ) break;
  }

  /* 4. 关闭tokenizer */
  p->pTokenizer->pModule->xClose(pCsr);

  return (rc==SQLITE_DONE) ? SQLITE_OK : rc;
}

/*
** 插入term到索引
** 源码位置: ext/fts3/fts3_write.c
*/
static int fts3InsertTerm(
  Fts3Table *p,
  int iCol,
  int iPos,
  const char *zTerm,
  int nTerm,
  sqlite3_int64 iDocid
){
  Fts3SegWriter *pWriter;
  int rc;

  /* 1. 获取或创建writer */
  pWriter = p->apSegment[0]->pWriter;
  if( !pWriter ){
    pWriter = fts3SegWriterNew(p, 0);
    p->apSegment[0]->pWriter = pWriter;
  }

  /* 2. 写入term */
  rc = fts3SegWriterAdd(pWriter, iCol, iPos, zTerm, nTerm, iDocid);

  return rc;
}
```

### 索引合并

**源码位置：ext/fts3/fts3_write.c**

```c
/*
** 合并多个词段
** 目的: 减少词段数量，提高查询性能
**
** 合并策略:
** - Level 0: 包含单个文档
** - Level 1: 合并多个Level 0
** - Level 2: 合并多个Level 1
** - ...
**
** 类似于LSM-Tree的合并策略
*/
static int fts3SegmentMerge(
  Fts3Table *p,
  int iLevel,
  int iIdx
){
  int rc = SQLITE_OK;
  Fts3SegReader **apReader = NULL;
  Fts3SegWriter *pWriter = NULL;
  int nReader = 0;

  /* 1. 创建读取器(读取所有待合并的词段) */
  rc = fts3SegReaderMerge(p, iLevel, iIdx, &apReader, &nReader);
  if( rc!=SQLITE_OK ) goto merge_out;

  /* 2. 创建写入器(写入新词段) */
  pWriter = fts3SegWriterNew(p, iIdx);
  if( !pWriter ){
    rc = SQLITE_NOMEM;
    goto merge_out;
  }

  /* 3. 多路归并 */
  while( nReader>0 ){
    /* 找到最小的term */
    Fts3SegReader *pMin = fts3SegReaderMin(apReader, nReader);

    /* 写入term */
    rc = fts3SegWriterMerge(pWriter, apReader, nReader);
    if( rc!=SQLITE_OK ) break;

    /* 移除已完成的reader */
    fts3SegReaderRemoveFinished(&apReader, &nReader);
  }

  /* 4. 完成写入 */
  rc = fts3WriteSegment(p, iLevel+1, pWriter, iIdx);

  /* 5. 删除旧词段 */
  fts3DeleteSegments(p, iLevel, iIdx);

merge_out:
  fts3SegReaderArrayFree(apReader, nReader);
  fts3SegWriterFree(pWriter);
  return rc;
}

/*
** 多路归并term
** 源码位置: ext/fts3/fts3_write.c
*/
static int fts3SegWriterMerge(
  Fts3SegWriter *pWriter,
  Fts3SegReader **apReader,
  int nReader
){
  int rc = SQLITE_OK;

  while( nReader>0 ){
    int i;
    Fts3SegReader *pMin = NULL;
    const char *zMinTerm = NULL;
    int nMinTerm = 0;

    /* 1. 找到最小的term */
    for(i=0; i<nReader; i++){
      if( apReader[i]->pTerm ){
        if( !pMin ||
            fts3TermCmp(apReader[i]->pTerm, apReader[i]->nTerm,
                       zMinTerm, nMinTerm) < 0 ){
          pMin = apReader[i];
          zMinTerm = pMin->pTerm;
          nMinTerm = pMin->nTerm;
        }
      }
    }

    if( !pMin ) break;  /* 所有term处理完毕 */

    /* 2. 合并相同term的doclist */
    char *aDoclist = NULL;
    int nDoclist = 0;
    for(i=0; i<nReader; i++){
      if( fts3TermCmp(apReader[i]->pTerm, apReader[i]->nTerm,
                     zMinTerm, nMinTerm)==0 ){
        /* 合并doclist */
        fts3DoclistMerge(&aDoclist, &nDoclist,
                        apReader[i]->aDoclist,
                        apReader[i]->nDoclist);

        /* 移动到下一个term */
        fts3SegReaderNext(apReader[i]);
      }
    }

    /* 3. 写入合并后的term */
    fts3SegWriterAddTerm(pWriter, zMinTerm, nMinTerm,
                        aDoclist, nDoclist);
    sqlite3_free(aDoclist);
  }

  return rc;
}
```

---

## 查询处理与匹配

### MATCH运算符

**源码位置：ext/fts3/fts3.c**

```c
/*
** 处理MATCH查询
** 源码位置: ext/fts3/fts3.c
*/
static int fts3BestIndex(sqlite3_vtab *pVtab, sqlite3_index_info *pInfo){
  /* 查找MATCH约束 */
  int i;
  for(i=0; i<pInfo->nConstraint; i++){
    if( pInfo->aConstraint[i].usable &&
        pInfo->aConstraint[i].op==SQLITE_INDEX_CONSTRAINT_MATCH ){
      pInfo->aConstraintUsage[i].argvIndex = 1;
      pInfo->aConstraintUsage[i].omit = 1;
      pInfo->idxNum = FTS3_FULLSCAN_SEARCH;
      return SQLITE_OK;
    }
  }
  return SQLITE_OK;
}

/*
** 全文搜索过滤
** 源码位置: ext/fts3/fts3.c
*/
static int fts3FilterMethod(
  sqlite3_vtab_cursor *pCursor,
  int idxNum,
  const char *idxStr,
  int nVal,
  sqlite3_value **apVal
){
  Fts3Cursor *pCsr = (Fts3Cursor *)pCursor;
  Fts3Table *p = (Fts3Table *)pCursor->pVtab;
  int rc;
  const char *zQuery;

  /* 1. 获取查询字符串 */
  zQuery = (const char *)sqlite3_value_text(apVal[0]);
  if( !zQuery ) return SQLITE_OK;

  /* 2. 解析查询表达式 */
  rc = fts3ParseQuery(p, zQuery, &pCsr->pExpr);
  if( rc!=SQLITE_OK ) return rc;

  /* 3. 执行查询 */
  rc = fts3Eval(pCsr);

  return rc;
}
```

### 查询表达式解析

**源码位置：ext/fts3/fts3_expr.c**

```c
/*
** 查询表达式节点
** 源码位置: ext/fts3/fts3_expr.c
*/
typedef struct Fts3Expr {
  int eType;                   /* 节点类型 */
  int nPhrase;                 /* 短语中term数量 */

  union {
    struct {
      Fts3Expr *pLeft;         /* 左子树 */
      Fts3Expr *pRight;        /* 右子树 */
    } binary;
    struct {
      Fts3Phrase *pPhrase;     /* 短语 */
    } term;
  } u;

  /* 索引信息 */
  Fts3SegReader **apReader;    /* 读取器数组 */
  int nReader;                 /* 读取器数量 */
} Fts3Expr;

/*
** 节点类型
*/
#define FTSQUERY_AND           1
#define FTSQUERY_OR            2
#define FTSQUERY_NOT           3
#define FTSQUERY_PHRASE        4
#define FTSQUERY_NEAR          5

/*
** 短语结构
*/
typedef struct Fts3Phrase {
  int nToken;                  /* token数量 */
  struct Fts3PhraseToken {
    char *z;                   /* token文本 */
    int n;                     /* token长度 */
    int isPrefix;              /* 是否前缀查询 */
  } aToken[1];
} Fts3Phrase;

/*
** 解析查询字符串
** 源码位置: ext/fts3/fts3_expr.c
**
** 支持的语法:
** - term: 简单词项
** - "phrase": 短语查询
** - AND: 逻辑与
** - OR: 逻辑或
** - NOT: 逻辑非
** - term NEAR/3 term: 邻近查询
** - term*: 前缀查询
*/
static int fts3ParseQuery(
  Fts3Table *p,
  const char *zQuery,
  Fts3Expr **ppExpr
){
  int rc;
  ParseContext sParse;

  sParse.pTable = p;
  sParse.zQuery = zQuery;
  sParse.nQuery = strlen(zQuery);

  /* 调用递归下降解析器 */
  rc = fts3ParseExpr(&sParse, ppExpr);

  return rc;
}

/*
** 表达式解析
** 递归下降解析器
*/
static int fts3ParseExpr(ParseContext *pParse, Fts3Expr **ppExpr){
  int rc;
  Fts3Expr *pLeft = NULL;
  Fts3Expr *pRight = NULL;

  /* 解析左侧 */
  rc = fts3ParseTerm(pParse, &pLeft);
  if( rc!=SQLITE_OK ) return rc;

  /* 检查操作符 */
  while( pParse->i < pParse->nQuery ){
    const char *z = &pParse->zQuery[pParse->i];

    if( fts3_is_whitespace(z[0]) ){
      pParse->i++;
      continue;
    }

    /* AND操作符 */
    if( fts3_is_and(z) ){
      pParse->i += 3;  /* 跳过"AND" */
      rc = fts3ParseTerm(pParse, &pRight);
      if( rc!=SQLITE_OK ) break;

      *ppExpr = fts3ExprCreate(FSQUERY_AND, pLeft, pRight);
      pLeft = *ppExpr;
      pRight = NULL;
    }
    /* OR操作符 */
    else if( fts3_is_or(z) ){
      pParse->i += 2;  /* 跳过"OR" */
      rc = fts3ParseTerm(pParse, &pRight);
      if( rc!=SQLITE_OK ) break;

      *ppExpr = fts3ExprCreate(FSQUERY_OR, pLeft, pRight);
      pLeft = *ppExpr;
      pRight = NULL;
    }
    else{
      break;  /* 无操作符 */
    }
  }

  if( *ppExpr==NULL ){
    *ppExpr = pLeft;
  }

  return rc;
}
```

### 查询执行

**源码位置：ext/fts3/fts3.c**

```c
/*
** 执行查询表达式
** 源码位置: ext/fts3/fts3.c
*/
static int fts3Eval(Fts3Cursor *pCsr){
  Fts3Expr *pExpr = pCsr->pExpr;
  int rc = SQLITE_OK;

  /* 1. 评估表达式 */
  switch( pExpr->eType ){
    case FTSQUERY_PHRASE: {
      /* 短语查询 */
      rc = fts3EvalPhrase(pCsr, pExpr);
      break;
    }

    case FTSQUERY_AND: {
      /* AND运算 */
      Fts3Doclist *pLeft = NULL;
      Fts3Doclist *pRight = NULL;

      rc = fts3EvalExpr(pCsr, pExpr->u.binary.pLeft, &pLeft);
      if( rc==SQLITE_OK ){
        rc = fts3EvalExpr(pCsr, pExpr->u.binary.pRight, &pRight);
      }

      if( rc==SQLITE_OK ){
        /* 交集 */
        pCsr->pDoclist = fts3DoclistAnd(pLeft, pRight);
      }

      fts3DoclistFree(pLeft);
      fts3DoclistFree(pRight);
      break;
    }

    case FTSQUERY_OR: {
      /* OR运算 */
      Fts3Doclist *pLeft = NULL;
      Fts3Doclist *pRight = NULL;

      rc = fts3EvalExpr(pCsr, pExpr->u.binary.pLeft, &pLeft);
      if( rc==SQLITE_OK ){
        rc = fts3EvalExpr(pCsr, pExpr->u.binary.pRight, &pRight);
      }

      if( rc==SQLITE_OK ){
        /* 并集 */
        pCsr->pDoclist = fts3DoclistOr(pLeft, pRight);
      }

      fts3DoclistFree(pLeft);
      fts3DoclistFree(pRight);
      break;
    }

    case FTSQUERY_NOT: {
      /* NOT运算 */
      Fts3Doclist *pLeft = NULL;
      Fts3Doclist *pRight = NULL;

      rc = fts3EvalExpr(pCsr, pExpr->u.binary.pLeft, &pLeft);
      if( rc==SQLITE_OK ){
        rc = fts3EvalExpr(pCsr, pExpr->u.binary.pRight, &pRight);
      }

      if( rc==SQLITE_OK ){
        /* 差集 */
        pCsr->pDoclist = fts3DoclistNot(pLeft, pRight);
      }

      fts3DoclistFree(pLeft);
      fts3DoclistFree(pRight);
      break;
    }

    case FTSQUERY_NEAR: {
      /* NEAR查询 */
      rc = fts3EvalNear(pCsr, pExpr);
      break;
    }
  }

  return rc;
}

/*
** 评估短语查询
** 源码位置: ext/fts3/fts3.c
*/
static int fts3EvalPhrase(
  Fts3Cursor *pCsr,
  Fts3Expr *pExpr
){
  Fts3Phrase *pPhrase = pExpr->u.term.pPhrase;
  Fts3SegReader **apReader = NULL;
  int nReader = 0;
  int rc;
  int i;

  /* 1. 为每个token创建reader */
  for(i=0; i<pPhrase->nToken; i++){
    Fts3SegReader *pReader = NULL;
    char *zToken = pPhrase->aToken[i].z;
    int nToken = pPhrase->aToken[i].n;

    rc = fts3TermQuery(pCsr->pTable, zToken, nToken,
                      NULL, &pReader);
    if( rc!=SQLITE_OK ) break;

    apReader = sqlite3_realloc(apReader, (nReader+1) * sizeof(Fts3SegReader*));
    apReader[nReader++] = pReader;
  }

  /* 2. 多路归并查找匹配 */
  pCsr->pDoclist = fts3PhraseDoclist(apReader, nReader);

  fts3SegReaderArrayFree(apReader, nReader);
  return rc;
}

/*
** NEAR查询处理
** 查找相邻的terms
** 示例: "sqlite NEAR/5 database"
**       查找"sqlite"和"database"距离<=5的位置
*/
static int fts3EvalNear(
  Fts3Cursor *pCsr,
  Fts3Expr *pExpr
){
  /* 实现邻近匹配算法 */
  return SQLITE_OK;
}
```

---

## 排名算法实现

### 文档频率统计

**源码位置：ext/fts3/fts3.c**

```c
/*
** 排名(Ranking)相关
** FTS3/FTS4不提供内置排名，使用简单计数
** FTS5提供BM25排名
*/

/*
** 计算term频率
** 源码位置: ext/fts3/fts3.c
*/
static int fts3TermFrequency(
  Fts3Table *p,
  const char *zTerm,
  int nTerm,
  sqlite3_int64 iDocid
){
  /* 查询term在文档中的出现次数 */
  Fts3SegReader *pReader;
  int rc;
  int count = 0;

  rc = fts3TermQuery(p, zTerm, nTerm, NULL, &pReader);
  if( rc!=SQLITE_OK ) return -1;

  /* 遍历doclist */
  while( pReader->iDocid!=0 ){
    if( pReader->iDocid==iDocid ){
      count++;
    }
    fts3SegReaderNext(pReader);
  }

  return count;
}

/*
** 简单排名函数
** 源码位置: ext/fts3/fts3.c
**
** 算法:
** score = sum(term_frequency)
**
** FTS5使用更复杂的BM25算法
*/
static sqlite3_int64 fts3RankSimple(
  Fts3Cursor *pCsr
){
  Fts3Expr *pExpr = pCsr->pExpr;
  sqlite3_int64 score = 0;

  if( pExpr->eType==FTSQUERY_PHRASE ){
    /* 计算匹配数量 */
    score = pCsr->pDoclist->nMatch;
  }

  return score;
}
```

---

## 性能优化策略

### 索引优化

```sql
-- FTS3/4性能优化

-- 1. 选择合适的分词器
CREATE TABLE t1 USING fts3(
  content,
  tokenize=porter  -- 使用Porter词干提取
);

-- 2. 只索引需要的列
CREATE TABLE t2 USING fts4(
  title,           -- 索引标题
  content,         -- 索引内容
  author,          -- 不索引作者
  notindexed=author
);

-- 3. 使用FTS4(性能更好)
CREATE TABLE t3 USING fts4(
  content,
  tokenize=unicode61
);

-- 4. 启用统计信息(FTS4)
CREATE TABLE t4 USING fts4(
  content,
  matchinfo=fts3
);

-- 5. 分区索引(大表)
-- 按日期分区
CREATE TABLE articles_2024 USING fts4(title, content);
CREATE TABLE articles_2023 USING fts4(title, content);
```

### 查询优化

```sql
-- 查询优化技巧

-- 1. 限制结果集
SELECT * FROM docs WHERE docs MATCH 'query'
LIMIT 20;

-- 2. 使用前缀查询(而非LIKE)
SELECT * FROM docs WHERE docs MATCH 'sql*';  -- 好
-- vs
SELECT * FROM docs WHERE docs MATCH 'sql' AND content LIKE 'sql%';  -- 差

-- 3. 避免过度使用NEAR
-- NEAR查询较慢，优先使用AND
SELECT * FROM docs WHERE docs MATCH 'sqlite AND database';  -- 快
SELECT * FROM docs WHERE docs MATCH 'sqlite NEAR/10 database';  -- 慢

-- 4. 使用列限定
SELECT * FROM docs WHERE docs MATCH 'title:sqlite content:database';

-- 5. 复合查询优化
-- 先AND再OR
SELECT * FROM docs WHERE docs MATCH '(a AND b) OR (c AND d)';
```

### 维护优化

```sql
-- 索引维护

-- 1. 定期合并索引
-- FTS3/4会自动合并，但可以手动触发
INSERT INTO t1(t1) VALUES('optimize');

-- 2. 重建索引
INSERT INTO t1(t1) VALUES('rebuild');

-- 3. 检查完整性
INSERT INTO t1(t1) VALUES('integrity-check');

-- 4. 合并策略调整
-- 调整自动合并阈值
PRAGMA fts3_merge_count = 8;

-- 5. 监控索引大小
SELECT name, pgsize
FROM sqlite_dbpage('t1_segments')
WHERE pgno < 10;
```

---

## 实战案例

### 案例1: 全文搜索引擎

```sql
-- 创建全文搜索引擎

-- 1. 创建FTS表
CREATE VIRTUAL TABLE search_engine USING fts4(
  title,
  content,
  url,
  author,
  created_at,
  tokenize=porter unicode61
);

-- 2. 创建内容表(外部内容模式)
CREATE TABLE documents (
  id INTEGER PRIMARY KEY,
  title TEXT,
  content TEXT,
  url TEXT UNIQUE,
  author TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 3. 使用外部内容表(更灵活)
CREATE VIRTUAL TABLE search_engine USING fts4(
  content="documents",
  title,
  content,
  author
);

-- 4. 插入数据
INSERT INTO documents(title, content, url, author)
VALUES ('SQLite Tutorial', 'SQLite is a software library...',
        'https://example.com/sqlite', 'John Doe');

-- 索引自动更新

-- 5. 搜索功能
-- 基本搜索
SELECT * FROM search_engine
WHERE search_engine MATCH 'sqlite';

-- 短语搜索
SELECT * FROM search_engine
WHERE search_engine MATCH '"database engine"';

-- 布尔查询
SELECT * FROM search_engine
WHERE search_engine MATCH 'sqlite AND tutorial';

-- 列限定搜索
SELECT * FROM search_engine
WHERE search_engine MATCH 'title:sqlite';

-- 前缀搜索
SELECT * FROM search_engine
WHERE search_engine MATCH 'sql*';

-- 6. 高亮匹配
SELECT
  title,
  snippet(search_engine, '<b>', '</b>', '...', 30) AS highlight
FROM search_engine
WHERE search_engine MATCH 'sqlite';

-- 7. 排序(按相关性)
SELECT
  docid,
  title,
  offsets(search_engine) AS positions
FROM search_engine
WHERE search_engine MATCH 'sqlite'
ORDER BY docid;

-- 8. 分页
SELECT * FROM search_engine
WHERE search_engine MATCH 'database'
LIMIT 20 OFFSET 0;
```

### 案例2: 日志分析

```sql
-- 使用FTS分析日志

-- 1. 创建日志表
CREATE TABLE logs (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
  level TEXT,  -- ERROR, WARNING, INFO
  message TEXT,
  source TEXT
);

-- 2. 创建FTS索引
CREATE VIRTUAL TABLE logs_fts USING fts4(
  message,
  source,
  content=logs
);

-- 3. 触发器自动索引
CREATE TRIGGER logs_ai AFTER INSERT ON logs BEGIN
  INSERT INTO logs_fts(docid, message, source)
  VALUES (new.id, new.message, new.source);
END;

CREATE TRIGGER logs_ad AFTER DELETE ON logs BEGIN
  INSERT INTO logs_fts(logs_fts, docid, message, source)
  VALUES ('delete', old.id, old.message, old.source);
END;

CREATE TRIGGER logs_au AFTER UPDATE ON logs BEGIN
  INSERT INTO logs_fts(logs_fts, docid, message, source)
  VALUES ('delete', old.id, old.message, old.source);
  INSERT INTO logs_fts(docid, message, source)
  VALUES (new.id, new.message, new.source);
END;

-- 4. 搜索错误日志
SELECT
  l.timestamp,
  l.level,
  snippet(logs_fts, '[ERROR]', '[/ERROR]', '...', 50) AS error_msg
FROM logs l
JOIN logs_fts f ON l.id = f.docid
WHERE f MATCH 'ERROR'
ORDER BY l.timestamp DESC;

-- 5. 统计错误类型
SELECT
  snippet(logs_fts, '[ERR]', '[/ERR]', '...', 30) AS error_type,
  COUNT(*) AS count
FROM logs l
JOIN logs_fts f ON l.id = f.docid
WHERE f MATCH 'ERROR OR WARNING'
GROUP BY error_type
ORDER BY count DESC;

-- 6. 时间范围搜索
SELECT l.*
FROM logs l
JOIN logs_fts f ON l.id = f.docid
WHERE f MATCH 'connection timeout'
  AND l.timestamp >= datetime('now', '-1 hour');

-- 7. 源分析
SELECT
  l.source,
  COUNT(*) AS error_count
FROM logs l
JOIN logs_fts f ON l.id = f.docid
WHERE f MATCH 'ERROR'
GROUP BY l.source
ORDER BY error_count DESC;
```

### 案例3: 文档管理系统

```sql
-- 文档管理系统的全文搜索

-- 1. 创建文档表
CREATE TABLE documents (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  content TEXT,
  tags TEXT,
  category TEXT,
  author TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  modified_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 2. 创建FTS表(增强版本)
CREATE VIRTUAL TABLE documents_fts USING fts4(
  title,
  content,
  tags,
  category,
  tokenize=porter unicode61 "remove_diacritics=2"
);

-- 3. 自动同步触发器
CREATE TRIGGER doc_ai AFTER INSERT ON documents BEGIN
  INSERT INTO documents_fts(docid, title, content, tags, category)
  VALUES (new.id, new.title, new.content, new.tags, new.category);
END;

CREATE TRIGGER doc_ad AFTER DELETE ON documents BEGIN
  INSERT INTO documents_fts(documents_fts, docid)
  VALUES ('delete', old.id);
END;

CREATE TRIGGER doc_au AFTER UPDATE ON documents BEGIN
  INSERT INTO documents_fts(documents_fts, docid)
  VALUES ('delete', old.id);
  INSERT INTO documents_fts(docid, title, content, tags, category)
  VALUES (new.id, new.title, new.content, new.tags, new.category);
END;

-- 4. 高级搜索函数
CREATE FUNCTION advanced_search(query TEXT, category TEXT)
RETURNS TABLE (
  id INTEGER,
  title TEXT,
  snippet TEXT,
  rank REAL
) AS $$
  SELECT
    d.id,
    d.title,
    snippet(documents_fts, '<mark>', '</mark>', '...', 40) AS snippet,
    0.0 AS rank
  FROM documents d
  JOIN documents_fts f ON d.id = f.docid
  WHERE f MATCH query
    AND (category IS NULL OR d.category = category)
  ORDER BY d.modified_at DESC
  LIMIT 50;
$$;

-- 5. 标签搜索
SELECT d.*
FROM documents d
JOIN documents_fts f ON d.id = f.docid
WHERE f MATCH 'tags:python OR tags:django'
ORDER BY d.created_at DESC;

-- 6. 分类搜索
SELECT
  d.category,
  COUNT(*) AS doc_count
FROM documents d
JOIN documents_fts f ON d.id = f.docid
WHERE f MATCH 'tutorial'
GROUP BY d.category
ORDER BY doc_count DESC;

-- 7. 相关文档推荐
SELECT
  d2.title,
  d2.id
FROM documents_fts f1
JOIN documents_fts f2 ON f2.docid != f1.docid
JOIN documents d1 ON d1.id = f1.docid
JOIN documents d2 ON d2.id = f2.docid
WHERE f1 MATCH 'machine learning tutorial'
  AND f2 MATCH 'machine learning'
LIMIT 10;

-- 8. 搜索历史记录
CREATE TABLE search_history (
  id INTEGER PRIMARY KEY,
  query TEXT,
  result_count INTEGER,
  searched_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER log_search AFTER SELECT ON documents_fts BEGIN
  INSERT INTO search_history(query, result_count)
  VALUES (NULL, (SELECT COUNT(*) FROM documents_fts WHERE documents_fts MATCH MATCH));
END;

-- 9. 搜索建议(自动补全)
SELECT DISTINCT
  substr(term, 1, 20) AS suggestion
FROM (
  SELECT
    substr(content, 1, 30) AS term
  FROM documents
  WHERE content LIKE 'sql%'
  LIMIT 10
)
ORDER BY suggestion
LIMIT 10;

-- 10. 定期优化
-- 每天凌晨执行
CREATE TRIGGER optimize_fts
AFTER INSERT ON documents
WHEN (SELECT strftime('%H:%M', 'now')) = '03:00'
BEGIN
  INSERT INTO documents_fts(documents_fts) VALUES ('optimize');
END;
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| ext/fts3/fts3Int.h | FTS3内部定义 |
| ext/fts3/fts3.c | FTS3核心实现 |
| ext/fts3/fts3_write.c | 索引写入 |
| ext/fts3/fts3_expr.c | 查询表达式 |
| ext/fts3/fts3_tokenizer.c | 分词器接口 |
| ext/fts3/fts3_tokenizer1.c | Simple分词器 |
| ext/fts3/fts3_porter.c | Porter词干提取 |

### 关键函数

**源码位置：ext/fts3/**


typedef struct Fts3Table Fts3Table;
typedef struct Fts3Segment Fts3Segment;
typedef struct Fts3SegReader Fts3SegReader;
typedef struct Fts3SegWriter Fts3SegWriter;

int fts3InitVtab(...);
int fts3InsertData(...);
int fts3Tokenize(...);
int fts3TermQuery(...);
int fts3Eval(...);
int fts3SegWriterAdd(...);
int fts3SegmentMerge(...);

---

## 延伸阅读

- [FTS5全文搜索实现详解.md](./FTS5全文搜索实现详解.md) - FTS5实现
- [查询优化器成本估算算法详解.md](./查询优化器成本估算算法详解.md) - 成本估算
- [排序算法实现详解.md](./排序算法实现详解.md) - 外部排序
- [虚拟表实现深度解析.md](./虚拟表实现深度解析.md) - 虚拟表架构

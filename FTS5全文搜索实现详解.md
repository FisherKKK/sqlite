# FTS5全文搜索实现详解

> 🔍 SQLite FTS5全文搜索引擎完全解析

---

## 📖 目录

- [FTS5架构总览](#fts5架构总览)
- [倒排索引实现](#倒排索引实现)
- [BM25排名算法](#bm25排名算法)
- [查询处理](#查询处理)
- [辅助函数](#辅助函数)
- [外部内容表](#外部内容表)
- [性能优化](#性能优化)

---

## FTS5架构总览

### FTS5是什么

**源码**: `ext/fts5/fts5.c`, `ext/fts5/fts5.h`

```
┌─────────────────────────────────────────────────────────┐
│  FTS5全文搜索引擎架构                                   │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  SQL层                                                   │
│  CREATE VIRTUAL TABLE docs USING fts5(title, content);  │
│  SELECT * FROM docs WHERE docs MATCH 'sqlite';          │
│    ↓                                                    │
│  ┌─────────────────────────────────────────────┐        │
│  │ FTS5虚拟表模块                               │        │
│  │ - xCreate/xConnect                          │        │
│  │ - xBestIndex（查询规划）                    │        │
│  │ - xFilter（执行搜索）                        │        │
│  └─────────────┬───────────────────────────────┘        │
│                ↓                                         │
│  ┌─────────────────────────────────────────────┐        │
│  │ 倒排索引                                     │        │
│  │  Token → DocID列表                          │        │
│  │  位置信息存储                               │        │
│  │  变长编码                                   │        │
│  └─────────────┬───────────────────────────────┘        │
│                ↓                                         │
│  ┌─────────────────────────────────────────────┐        │
│  │ Shadow表（隐式创建）                         │        │
│  │ - docs_data      (实际数据)                  │        │
│  │ - docs_idx       (索引)                      │        │
│  │ - docs_config    (配置)                      │        │
│  │ - docs_docsize   (文档大小)                  │        │
│  │ - docs_content   (内容，可选)                │        │
│  └─────────────────────────────────────────────┘        │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 核心数据结构

**源码**: `ext/fts5/fts5Int.h:100-400`

```c
/*
** FTS5表结构
**
** 源码：ext/fts5/fts5Int.h:150-250
*/
typedef struct Fts5Table Fts5Table;
typedef struct Fts5Config Fts5Config;
typedef struct Fts5Index Fts5Index;

struct Fts5Table {
  sqlite3_vtab base;         // 虚拟表基类
  Fts5Config *pConfig;       // 配置
  Fts5Index *pIndex;         // 索引
  Hash *pHash;               // 特殊表哈希
  int nRef;                  // 引用计数
};

/*
** FTS5配置
**
** 源码：ext/fts5/fts5Int.h:200-280
*/
struct Fts5Config {
  char *zDb;                 // 数据库名
  char *zName;               // 表名
  int nCol;                  // 列数
  char **azCol;              // 列名数组
  int *aiColFlags;           // 列标志
  int eContent;              // 内容存储方式
  char *zContent;            // 内容表名（如果使用外部内容）
  int nPrefix;               // 前缀索引数量
  int *aPrefix;              // 前缀长度数组
  int bTokenize;             // 是否分词
  Fts5Tokenizer *pTok;       // 分词器
  char *zRank;               // 排名函数
  char *zRowid;              // 行ID列名
};

/*
** FTS5索引
**
** 源码：ext/fts5/fts5Int.h:280-350
*/
struct Fts5Index {
  Fts5Config *pConfig;       // 配置
  int nRef;                  // 引用计数
  int iStructVersion;        // 结构版本
  Fts5Structure *pStruct;    // 索引结构
  int nPendingData;          // 待写入数据大小
  Hash aHash;                // 待写入数据哈希
  sqlite3_stmt *pWriter;     // 写入语句
  sqlite3_stmt *pDeleter;    // 删除语句
  int eState;                // 状态（读/写）
  int nLeaf;                 // 页面数量
};

/*
** 索引结构
**
** 源码：ext/fts5/fts5Int.h:350-400
*/
struct Fts5Structure {
  int nRef;                  // 引用计数
  int nLevel;                // 层数（B-tree层级）
  Fts5StructureLevel *aLevel;// 层级数组
};

struct Fts5StructureLevel {
  int nSeg;                  // 段数量
  Fts5StructureSegment *aSeg;// 段数组
};

struct Fts5StructureSegment {
  i64 iFirstRowid;           // 首行ID
  i64 iLastRowid;            // 末行ID
  char *zTerm;               // 结束词项
  int nPgno;                 // 页面数量
  int *pgno;                 // 页面号数组
};
```

---

## 倒排索引实现

### 倒排索引结构

**源码**: `ext/fts5/fts5_index.c:100-800`

```c
/*
** 倒排索引格式
**
** 源码：ext/fts5/fts5_index.c:150-300
**
** 倒排索引结构：
**
** Term → [DocID1, PosList1, DocID2, PosList2, ...]
**
** Term: 词项（经过分词器处理）
** DocID: 文档ID（rowid）
** PosList: 位置列表（该词在文档中的位置）
*/

/*
** 索引页面结构
**
** 源码：ext/fts5/fts5_index.c:200-300
*/
typedef struct Fts5Page Fts5Page;
typedef struct Fts5Data Fts5Data;

struct Fts5Data {
  int nRef;                  // 引用计数
  int szLeaf;                // 叶子大小
  u8 *p;                     // 页面数据
  int n;                     // 数据大小
  int nData;                 // 可用数据
};

/*
** 位置列表格式
**
** 源码：ext/fts5/fts5_index.c:300-400
**
** PosList编码格式（变长）：
** +--------+--------+
** | DocID (varint)        |
** +--------+--------+
** | PosCount (varint)     |
** +--------+--------+
** | Pos1 (varint)         |  相对于DocID的偏移
** +--------+--------+
** | Pos2 (varint)         |  相对于Pos1的偏移
** +--------+--------+
** | ...                   |
** +--------+--------+
**
** 示例：
** DocID=5, Positions=[10, 15, 20]
**
** 编码后：
** 5 (DocID)
** 3 (PosCount)
** 10 (Pos1 - 绝对位置)
** 5 (Pos2 - 相对于Pos1)
** 5 (Pos3 - 相对于Pos2)
*/

/*
** 写入倒排索引
**
** 源码：ext/fts5/fts5_index.c:500-700
**
** 处理文档插入
*/
static int fts5WriteIndex(
  Fts5Index *p,             // 索引
  i64 iRowid,               // 文档ID
  int nCol,                 // 列数
  Fts5Token **apToken,      // 每列的token数组
  int *pnToken,             // 每列的token数量
  u8 *aColFlags             // 列标志
){
  Fts5Config *pConfig = p->pConfig;
  int rc = SQLITE_OK;
  int i;

  /* ========== 遍历所有列 ========== */
  for(i=0; i<nCol; i++){
    if( aColFlags[i]==0 ) continue;  /* 跳过未索引的列 */

    Fts5Token *pToken = apToken[i];
    int nToken = pnToken[i];
    int iToken;

    /* ========== 遍历该列的所有token ========== */
    for(iToken=0; iToken<nToken; iToken++){
      const char *zTerm = pToken[iToken].z;
      int nTerm = pToken[iToken].n;
      int iPos = pToken[iToken].iPos;

      /* ========== 写入token到索引 ========== */
      rc = fts5IndexWriteTerm(p, iRowid, i, zTerm, nTerm, iPos);
      if( rc!=SQLITE_OK ) return rc;
    }
  }

  return rc;
}

/*
** 写入单个token
**
** 源码：ext/fts5/fts5_index.c:700-900
*/
static int fts5IndexWriteTerm(
  Fts5Index *p,
  i64 iRowid,
  int iCol,
  const char *zTerm,
  int nTerm,
  int iPos
){
  /* ========== 查找或创建term条目 ========== */
  Fts5HashEntry *pEntry;

  /* 在待写入哈希中查找 */
  pEntry = fts5HashLookup(&p->aHash, zTerm, nTerm);

  if( pEntry==0 ){
    /* 创建新条目 */
    pEntry = fts5HashEntryAlloc(zTerm, nTerm);
    fts5HashInsert(&p->aHash, pEntry);
  }

  /* ========== 追加文档ID和位置 ========== */
  /* 格式：DocID (varint) | Col (varint) | Pos (varint) */

  /* 编码DocID */
  fts5AppendVarint(&pEntry->list, iRowid);

  /* 编码列号 */
  fts5AppendVarint(&pEntry->list, iCol);

  /* 编码位置 */
  fts5AppendVarint(&pEntry->list, iPos);

  /* 更新统计 */
  pEntry->nDoc++;
  pEntry->nOcc++;

  return SQLITE_OK;
}

/*
** 变长整数编码
**
** 源码：ext/fts5/fts5_index.c:900-1000
**
** SQLite的varint格式：
** - 每字节使用7位存储数据
** - 最高位表示是否还有后续字节
*/
static void fts5AppendVarint(
  Fts5Buffer *pBuf,
  i64 iVal
){
  /* 编码iVal为varint */
  while( iVal>0x7F ){
    pBuf->p[pBuf->n++] = (iVal & 0x7F) | 0x80;
    iVal >>= 7;
  }
  pBuf->p[pBuf->n++] = iVal & 0x7F;
}
```

### 索引段管理

```c
/*
** 索引段合并
**
** 源码：ext/fts5/fts5_index.c:1000-1300
**
** 后台合并小段以优化查询性能
*/

/*
** 段结构
**
** 源码：ext/fts5/fts5_index.c:1050-1100
*/
typedef struct Fts5SegWriter Fts5SegWriter;

struct Fts5SegWriter {
  int iIdx;                  // 索引编号
  int nLeaf;                 // 已写叶子页数
  i64 iRowid;                // 当前行ID
  int nPos;                  // 位置计数
  int nTerm;                 // term计数
  Fts5PageWriter writer;     // 页面写入器
  Fts5Buffer term;           // 当前term
  Fts5Buffer buf;            // 数据缓冲区
};

/*
** 合并段
**
** 源码：ext/fts5/fts5_index.c:1200-1300
*/
static int fts5MergeSegments(
  Fts5Index *p,
  Fts5StructureLevel *pLevel
){
  int rc = SQLITE_OK;
  int i;

  /* ========== 选择要合并的段 ========== */
  /* 策略：合并相邻的小段 */

  for(i=0; i<pLevel->nSeg-1; i++){
    Fts5StructureSegment *pSeg1 = &pLevel->aSeg[i];
    Fts5StructureSegment *pSeg2 = &pLevel->aSeg[i+1];

    /* 检查是否需要合并 */
    if( pSeg1->nPgno + pSeg2->nPgno < 1000 ){
      /* 合并这两个段 */

      /* 创建新段写入器 */
      Fts5SegWriter writer;
      rc = fts5SegWriterInit(p, &writer);

      /* 读取并合并两个段 */
      rc = fts5SegMerge(p, pSeg1, pSeg2, &writer);

      /* 完成写入 */
      fts5SegWriterFinish(&writer);

      /* 更新结构 */
      /* ... */
    }
  }

  return rc;
}
```

---

## BM25排名算法

### BM25实现

**源码**: `ext/fts5/fts5_rank.c`

```c
/*
** BM25排名算法
**
** 源码：ext/fts5/fts5_rank.c:100-400
**
** BM25是现代搜索引擎的标准排名算法
**
** 公式：
**
** score(D,Q) = Σ IDF(qi) * (f(qi,D) * (k1+1)) /
**                       (f(qi,D) + k1*(1-b+b*|D|/avgdl))
**
** 其中：
** - qi: 查询中的第i个词项
** - f(qi,D): 词项qi在文档D中的频率
** - |D|: 文档D的长度（词项数）
** - avgdl: 平均文档长度
** - k1, b: 调节参数
** - IDF(qi): 词项qi的逆文档频率
**
** IDF(qi) = log( (N - df(qi) + 0.5) / (df(qi) + 0.5) )
**
** N: 文档总数
** df(qi): 包含词项qi的文档数
*/

/*
** FTS5排名接口
**
** 源码：ext/fts5/fts5_rank.c:150-200
*/
typedef struct Fts5RankApi Fts5RankApi;

struct Fts5RankApi {
  int xSize;                 // 接口大小

  /*
  ** 计算排名分数
  **
  ** pApi: 排名API
  ** pFts: FTS5接口
  ** pCtx: 排名上下文
  ** nPhrase: 短语数量
  ** aScore: 输入分数（每个短语）
  ** ppRowid: 行ID数组（每个短语）
  */
  void (*xFunction)(
    const Fts5ExtensionApi *pApi,
    Fts5Context *pCtx,
    sqlite3_context *pOut,
    int nPhrase,
    const Fts5PhraseRange *aPhrase
  );
};

/*
** BM25排名函数实现
**
** 源码：ext/fts5/fts5_rank.c:250-400
*/
static void fts5Bm25Function(
  const Fts5ExtensionApi *pApi,
  Fts5Context *pFts,
  sqlite3_context *pCtx,
  int nPhrase,
  const Fts5PhraseRange *aPhrase
){
  /* ========== 参数 ========== */
  /* k1参数（默认1.2） */
  double k1 = 1.2;

  /* b参数（默认0.75） */
  double b = 0.75;

  /* 从user_data获取自定义参数 */
  sqlite3_value **apVal = 0;
  int nVal = 0;
  pApi->xUserData(pFts, (void**)&apVal, &nVal);

  if( nVal>0 ){
    k1 = sqlite3_value_double(apVal[0]);
  }
  if( nVal>1 ){
    b = sqlite3_value_double(apVal[1]);
  }

  /* ========== 计算文档统计 ========== */
  int nDoc;                  // 文档总数
  int nAvgLen;               // 平均文档长度
  int nDocLen;               // 当前文档长度

  pApi->xRowCount(pFts, &nDoc);
  pApi->xAvgDocSize(pFts, &nAvgLen);
  pApi->xDocSize(pFts, &nDocLen);

  /* ========== 计算每个短语的分数 ========== */
  double score = 0.0;

  for(int i=0; i<nPhrase; i++){
    int nHit;                 // 命中次数
    int nGlobalHit;           // 全局命中次数

    /* 获取短语命中次数 */
    pApi->xPhraseCount(pFts, i, &nHit);

    /* 获取全局文档频率 */
    pApi->xPhraseHits(pFts, NULL, i, &nGlobalHit);

    /* 计算IDF */
    /* IDF = log((N - df + 0.5) / (df + 0.5)) */
    int df = nGlobalHit;
    double idf = log((double)(nDoc - df + 0.5) / (df + 0.5));

    /* 计算BM25分量 */
    /* numerator = f * (k1 + 1) */
    double numerator = nHit * (k1 + 1);

    /* denominator = f + k1 * (1 - b + b * |D| / avgdl) */
    double denominator = nHit + k1 * (1 - b + b * nDocLen / nAvgLen);

    /* 分数 += IDF * (numerator / denominator) */
    score += idf * (numerator / denominator);
  }

  /* ========== 返回分数 ========== */
  sqlite3_result_double(pCtx, score);
}

/*
** 注册BM25排名函数
**
** 源码：ext/fts5/fts5_rank.c:400-450
*/
int sqlite3Fts5RegisterBm25(sqlite3 *db){
  /* 创建BM25排名函数 */
  int rc = sqlite3_create_function(
      db,
      "bm25",               // 函数名
      -1,                   // 可变参数
      SQLITE_UTF8,
      0,                    // 用户数据
      0,                    // xFunc（非聚合）
      0,                    // xStep（聚合）
      fts5Bm25Function      // xFinal（聚合）
  );

  return rc;
}
```

### 使用BM25排名

```sql
-- ========== 使用BM25排名 ==========

-- 创建FTS5表
CREATE VIRTUAL TABLE articles USING fts5(title, content);

-- 插入数据
INSERT INTO articles VALUES(
  'SQLite Introduction',
  'SQLite is a popular embedded database...'
);

-- 使用bm25()排名函数
SELECT
  title,
  bm25(articles) AS score
FROM articles
WHERE articles MATCH 'sqlite database'
ORDER BY score
LIMIT 10;

-- 自定义BM25参数
SELECT
  title,
  bm25(articles, 1.5, 0.8) AS score  -- k1=1.5, b=0.8
FROM articles
WHERE articles MATCH 'sqlite database'
ORDER BY score;

-- ========== 可用的排名函数 ==========

-- bm25: 标准BM25
-- bm25(k1, b): 自定义参数
-- highlight: 高亮匹配文本
-- snippet: 返回文本片段
```

---

## 查询处理

### MATCH查询解析

**源码**: `ext/fts5/fts5_expr.c`

```c
/*
** FTS5查询表达式
**
** 源码：ext/fts5/fts5_expr.c:100-500
**
** 支持的查询语法：
**
** 1. 简单查询：
**    MATCH 'sqlite'
**
** 2. 短语查询：
**    MATCH '"sqlite database"'
**
** 3. 前缀查询：
**    MATCH 'sql*'
**
** 4. 布尔查询：
**    MATCH 'sqlite AND database'
**    MATCH 'sqlite OR database'
**    MATCH 'sqlite NOT database'
**
** 5. NEAR查询：
**    MATCH 'sqlite NEAR/3 database'
*/

/*
** 表达式节点
**
** 源码：ext/fts5/fts5_expr.c:150-250
*/
typedef struct Fts5Expr Fts5Expr;
typedef struct Fts5ExprNode Fts5ExprNode;

struct Fts5ExprNode {
  int eType;                 // 节点类型
  int bEphem;                // 是否临时节点

  /* 子节点 */
  int nChild;                // 子节点数量
  Fts5ExprNode **apChild;    // 子节点数组

  /* 叶子节点特有 */
  Fts5ExprTerm *pTerm;       // 词项（如果是叶子）
  int iCol;                  // 列约束（-1=所有列）
};

/* 节点类型 */
#define FTS5_AND      1  // AND操作
#define FTS5_OR       2  // OR操作
#define FTS5_NOT      3  // NOT操作
#define FTS5_TERM     4  // 词项
#define FTS5_NEAR     5  // NEAR操作
#define FTS5_STRING   6  // 字符串（短语）

/*
** 词项结构
**
** 源码：ext/fts5/fts5_expr.c:250-300
*/
typedef struct Fts5ExprTerm Fts5ExprTerm;

struct Fts5ExprTerm {
  char *zTerm;               // 词项文本
  int nTerm;                 // 词项长度
  Fts5IndexIter *pIter;      // 索引迭代器
  int bPrefix;               // 是否前缀查询
  i64 iRowid;                // 当前文档ID
};

/*
** 解析MATCH查询
**
** 源码：ext/fts5/fts5_expr.c:400-500
*/
int sqlite3Fts5ExprParse(
  Fts5Config *pConfig,
  const char *zExpr,
  Fts5Expr **ppExpr
){
  Fts5Expr *pExpr;
  int rc;

  /* ========== Token化查询字符串 ========== */
  /* MATCH 'sqlite AND database'
  **
  ** Tokens:
  ** - "sqlite"
  ** - "AND"
  ** - "database"
  */

  /* ========== 构建表达式树 ========== */
  /* 简单示例：
  **
  **     AND
  **    /   \
  ** sqlite database
  */

  /* 分配表达式结构 */
  pExpr = sqlite3Fts5MallocZero(sizeof(Fts5Expr));
  if( pExpr==0 ) return SQLITE_NOMEM;

  /* 创建根节点（AND） */
  pExpr->pRoot = fts5ParseNode(FTS5_AND);
  if( pExpr->pRoot==0 ){
    sqlite3_free(pExpr);
    return SQLITE_NOMEM;
  }

  /* 添加左子节点（词项"sqlite"） */
  Fts5ExprNode *pLeft = fts5ParseNode(FTS5_TERM);
  pLeft->pTerm = fts5ParseTerm("sqlite", 6);

  /* 添加右子节点（词项"database"） */
  Fts5ExprNode *pRight = fts5ParseNode(FTS5_TERM);
  pRight->pTerm = fts5ParseTerm("database", 8);

  /* 连接子节点 */
  fts5ParseNodeAddChild(pExpr->pRoot, pLeft);
  fts5ParseNodeAddChild(pExpr->pRoot, pRight);

  *ppExpr = pExpr;
  return SQLITE_OK;
}
```

### 查询执行

```c
/*
** 查询执行
**
** 源码：ext/fts5/fts5_expr.c:600-900
**
** 遍历表达式树并匹配文档
*/

/*
** 推进到下一个匹配
**
** 源码：ext/fts5/fts5_expr.c:650-750
*/
int sqlite3Fts5ExprNext(
  Fts5Expr *pExpr,
  i64 *piRowid              // 输出：匹配的行ID
){
  Fts5ExprNode *pRoot = pExpr->pRoot;
  int rc;

  /* ========== 根据节点类型处理 ========== */
  switch( pRoot->eType ){
    case FTS5_AND: {
      /* AND节点：所有子节点都必须匹配 */
      i64 iLhs, iRhs;

      /* 左子节点 */
      rc = sqlite3Fts5ExprNext(pExpr->pLeft, &iLhs);
      if( rc!=SQLITE_OK ) return rc;

      /* 右子节点 */
      rc = sqlite3Fts5ExprNext(pExpr->pRight, &iRhs);
      if( rc!=SQLITE_OK ) return rc;

      /* 找到共同的行ID */
      while( iLhs!=iRhs ){
        if( iLhs < iRhs ){
          rc = sqlite3Fts5ExprNext(pExpr->pLeft, &iLhs);
        }else{
          rc = sqlite3Fts5ExprNext(pExpr->pRight, &iRhs);
        }
        if( rc!=SQLITE_OK ) return rc;
      }

      *piRowid = iLhs;
      break;
    }

    case FTS5_OR: {
      /* OR节点：任一子节点匹配即可 */
      i64 iLhs, iRhs;

      rc = sqlite3Fts5ExprNext(pExpr->pLeft, &iLhs);
      rc = sqlite3Fts5ExprNext(pExpr->pRight, &iRhs);

      /* 取较小的行ID */
      *piRowid = iLhs < iRhs ? iLhs : iRhs;
      break;
    }

    case FTS5_TERM: {
      /* 词项节点：从索引迭代器读取 */
      Fts5ExprTerm *pTerm = pRoot->pTerm;

      rc = fts5IndexIterNext(pTerm->pIter, piRowid);
      break;
    }

    case FTS5_NEAR: {
      /* NEAR节点：词项必须邻近 */
      rc = fts5NearQueryNext(pRoot, piRowid);
      break;
    }
  }

  return rc;
}
```

---

## 辅助函数

### highlight函数

**源码**: `ext/fts5/fts5_aux.c`

```c
/*
** highlight辅助函数
**
** 源码：ext/fts5/fts5_aux.c:100-300
**
** 高亮匹配的词项
**
** 用法：
** SELECT highlight(articles, 0, '<b>', '</b>')
** FROM articles
** WHERE articles MATCH 'sqlite';
*/

/*
** highlight实现
**
** 源码：ext/fts5/fts5_aux.c:150-250
*/
static void fts5HighlightFunction(
  const Fts5ExtensionApi *pApi,
  Fts5Context *pFts,
  sqlite3_context *pCtx,
  int nVal,
  sqlite3_value **apVal
){
  int iCol = sqlite3_value_int(apVal[0]);           // 列索引
  const char *zOpen = (const char*)sqlite3_value_text(apVal[1]);  // 前标签
  const char *zClose = (const char*)sqlite3_value_text(apVal[2]); // 后标签

  /* ========== 获取列文本 ========== */
  const char *zText;
  int nText;

  zText = (const char*)pApi->xColumnText(pFts, iCol, &nText);

  /* ========== 获取匹配位置 ========== */
  int nPhrase;
  int iPhrase;

  pApi->xPhraseCount(pFts, &nPhrase);

  /* 遍历每个短语 */
  for(iPhrase=0; iPhrase<nPhrase; iPhrase++){
    Fts5PhraseRange *aRange;
    int nRange;

    /* 获取该短语的匹配范围 */
    pApi->xPhraseRanges(pFts, iPhrase, &aRange, &nRange);

    /* 在文本中插入高亮标签 */
    /* ... */
  }

  /* ========== 返回高亮文本 ========== */
  sqlite3_result_text(pCtx, zHighlight, -1, SQLITE_TRANSIENT);
}
```

### snippet函数

```c
/*
** snippet辅助函数
**
** 源码：ext/fts5/fts5_aux.c:300-500
**
** 返回包含匹配的文本片段
**
** 用法：
** SELECT snippet(articles, 0, '<b>', '</b>', '...', 20)
** FROM articles
** WHERE articles MATCH 'sqlite';
*/

/*
** snippet实现
**
** 源码：ext/fts5/fts5_aux.c:350-500
*/
static void fts5SnippetFunction(
  const Fts5ExtensionApi *pApi,
  Fts5Context *pFts,
  sqlite3_context *pCtx,
  int nVal,
  sqlite3_value **apVal
){
  int iCol = sqlite3_value_int(apVal[0]);
  const char *zOpen = (const char*)sqlite3_value_text(apVal[1]);
  const char *zClose = (const char*)sqlite3_value_text(apVal[2]);
  const char *zEllipsis = (const char*)sqlite3_value_text(apVal[3]);
  int nToken = sqlite3_value_int(apVal[4]);  // 片段大小

  /* ========== 获取列文本 ========== */
  const char *zText;
  int nText;
  zText = (const char*)pApi->xColumnText(pFts, iCol, &nText);

  /* ========== 分词 ========== */
  int nWord;
  Fts5Token *aToken;

  fts5TokenizeText(pApi, zText, nText, &aToken, &nWord);

  /* ========== 找到最佳片段 ========== */
  int iBestStart = 0;
  int nBestScore = 0;

  for(int i=0; i<nWord-nToken; i++){
    int nScore = 0;

    /* 计算该窗口的分数 */
    for(int j=0; j<nToken; j++){
      if( aToken[i+j].bMatch ){
        nScore++;
      }
    }

    if( nScore>nBestScore ){
      nBestScore = nScore;
      iBestStart = i;
    }
  }

  /* ========== 构建片段 ========== */
  Fts5Buffer buf;
  fts5BufferInit(&buf);

  /* 添加省略号（如果需要） */
  if( iBestStart>0 ){
    fts5BufferAppendString(&buf, zEllipsis);
  }

  /* 添加匹配片段 */
  for(int i=0; i<nToken && iBestStart+i<nWord; i++){
    Fts5Token *pToken = &aToken[iBestStart+i];

    if( pToken->bMatch ){
      /* 添加高亮标签 */
      fts5BufferAppendString(&buf, zOpen);
      fts5BufferAppendBlob(&buf, pToken->z, pToken->n);
      fts5BufferAppendString(&buf, zClose);
    }else{
      /* 普通文本 */
      fts5BufferAppendBlob(&buf, pToken->z, pToken->n);
    }

    fts5BufferAppendString(&buf, " ");
  }

  /* 添加省略号（如果需要） */
  if( iBestStart+nToken<nWord ){
    fts5BufferAppendString(&buf, zEllipsis);
  }

  /* ========== 返回片段 ========== */
  sqlite3_result_text(pCtx, buf.p, buf.n, SQLITE_TRANSIENT);
  fts5BufferFree(&buf);
}
```

---

## 外部内容表

### contentless表 vs content表

**源码**: `ext/fts5/fts5.c:1000-1500`

```sql
-- ========== FTS5表类型 ==========

-- 1. 默认模式：content表（无内容表）
-- 内容存储在_fts表的隐式列中
CREATE VIRTUAL TABLE articles USING fts5(title, content);

-- 内部创建：
-- - articles_data (存储实际内容)
-- - articles_idx (倒排索引)
-- - articles_config (配置)

-- 2. content=none模式：无内容表
-- 不存储内容，只存储索引
CREATE VIRTUAL TABLE articles USING fts5(title, content, content='none');

-- 3. content=''模式：外部内容表
-- 内容存储在另一个表中
CREATE TABLE docs(id INTEGER PRIMARY KEY, title, content);
CREATE VIRTUAL TABLE docs_fts USING fts5(title, content, content='docs', content_rowid='id');

-- 查询时需要JOIN
SELECT docs.title, docs.content
FROM docs
JOIN docs_fts ON docs.id = docs_fts.rowid
WHERE docs_fts MATCH 'sqlite';
```

### 外部内容表实现

```c
/*
** 外部内容表查询
**
** 源码：ext/fts5/fts5.c:1200-1400
**
** content选项的实现
*/

/*
** xColumn - 读取列
**
** 源码：ext/fts5/fts5.c:1250-1350
**
** 支持从外部表读取内容
*/
static int fts5ColumnMethod(
  const Fts5ExtensionApi *pApi,
  Fts5Context *pFts,
  sqlite3_context *pCtx,
  int iCol
){
  Fts5Config *pConfig = (Fts5Config*)pApi->xUserData(pFts);

  /* 检查是否使用外部内容表 */
  if( pConfig->eContent==FTS5_CONTENT_EXTERNAL ){
    /* ========== 从外部表读取 ========== */

    /* 准备SQL语句 */
    char *zSql = sqlite3_mprintf(
        "SELECT %s FROM %Q WHERE rowid=?",
        pConfig->azCol[iCol],
        pConfig->zContent
    );

    /* 执行查询 */
    sqlite3_stmt *pStmt;
    int rc = sqlite3_prepare_v2(
        pApi->xDb(pFts),
        zSql,
        -1,
        &pStmt,
        0
    );

    if( rc==SQLITE_OK ){
      /* 绑定rowid */
      i64 iRowid;
      pApi->xRowid(pFts, &iRowid);
      sqlite3_bind_int64(pStmt, 1, iRowid);

      /* 执行并获取结果 */
      if( sqlite3_step(pStmt)==SQLITE_ROW ){
        const char *zValue = (const char*)sqlite3_column_text(pStmt, 0);
        sqlite3_result_text(pCtx, zValue, -1, SQLITE_TRANSIENT);
      }

      sqlite3_finalize(pStmt);
    }

    sqlite3_free(zSql);
  }else{
    /* ========== 从内部_data表读取 ========== */
    /* ... */
  }

  return SQLITE_OK;
}
```

---

## 性能优化

### 优化技巧

```sql
-- ========== FTS5性能优化 ==========

-- 1. 使用前缀索引（适合自动完成）
CREATE VIRTUAL TABLE docs USING fts5(
  title,
  content,
  prefix='2 3 4'  -- 2,3,4字符的前缀
);

-- 查询优化
SELECT * FROM docs WHERE docs MATCH 'sql*';  -- 使用前缀索引

-- 2. 限制列索引（只索引需要的列）
CREATE VIRTUAL TABLE docs USING fts5(
  title,
  content UNINDEXED  -- content不建立索引
);

-- 3. 使用content='none'节省空间
CREATE VIRTUAL TABLE docs USING fts5(
  title,
  content,
  content='none'
);

-- 4. 分区表（大数据集）
CREATE VIRTUAL TABLE docs_2020 USING fts5(title, content);
CREATE VIRTUAL TABLE docs_2021 USING fts5(title, content);

-- 查询时UNION
SELECT * FROM docs_2020 WHERE docs_2020 MATCH 'sqlite'
UNION ALL
SELECT * FROM docs_2021 WHERE docs_2021 MATCH 'sqlite';

-- 5. 使用automerge
INSERT INTO docs(docs, rank) VALUES('automerge', 2);

-- 6. 使用crisismerge
INSERT INTO docs(docs, rank) VALUES('crisismerge', 8);

-- 7. 增加page_size
INSERT INTO docs(docs, rank) VALUES('page_size', 4096);
```

### 分词器配置

```sql
-- ========== 分词器配置 ==========

-- 默认分词器（Unicode61）
CREATE VIRTUAL TABLE docs USING fts5(
  title,
  content,
  tokenize='unicode61 remove_diacritics 1'
);

-- Porter分词器（词干提取）
CREATE VIRTUAL TABLE docs USING fts5(
  title,
  content,
  tokenize='porter unicode61'
);

-- 自定义分词器（需要实现）
-- CREATE VIRTUAL TABLE docs USING fts5(
--   title,
--   content,
--   tokenize='my_tokenizer'
-- );
```

---

## 总结

### FTS5核心算法总结

| 算法 | 用途 | 复杂度 | 源码位置 |
|------|------|--------|----------|
| 倒排索引构建 | 建立term→doc映射 | O(n) | fts5_index.c:500 |
| 变长编码 | 压缩位置列表 | O(1) | fts5_index.c:900 |
| BM25排名 | 文档相关性排序 | O(n) | fts5_rank.c:250 |
| 段合并 | 优化索引结构 | O(n log n) | fts5_index.c:1200 |
| NEAR查询 | 邻近词搜索 | O(n²) | fts5_expr.c:850 |

### 使用建议

1. **选择合适的模式**
   - 小数据：默认模式
   - 大数据：content='none' + 外部表
   - 实时搜索：content='none'

2. **优化索引**
   - 使用前缀索引（prefix）
   - 合理配置列索引（UNINDEXED）
   - 定期automerge

3. **查询优化**
   - 使用特定的列名（title:sqlite）
   - 使用短语查询（"sqlite database"）
   - 限制结果集（LIMIT）

---

**相关阅读**:
- [B-tree平衡与分裂算法详解](./B-tree平衡与分裂算法详解.md)
- [查询优化器成本估算算法详解](./查询优化器成本估算算法详解.md)
- [虚拟表实现深度解析](./虚拟表实现深度解析.md)

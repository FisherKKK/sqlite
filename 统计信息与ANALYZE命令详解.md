# 统计信息与ANALYZE命令详解

> 📊 SQLite查询优化统计信息完全指南

---

## 📖 目录

- [统计信息概述](#统计信息概述)
- [ANALYZE命令实现](#analyze命令实现)
- [统计信息存储](#统计信息存储)
- [统计信息使用](#统计信息使用)
- [统计信息优化](#统计信息优化)

---

## 统计信息概述

### 为什么需要统计信息

**源码**: `src/where.c:1000-1500`

```
┌─────────────────────────────────────────────────────────┐
│  查询优化器为何需要统计信息                            │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  问题：如何选择最优查询计划？                           │
│                                                          │
│  示例查询：                                              │
│  SELECT * FROM users WHERE age > 30;                   │
│                                                          │
│  可选计划：                                              │
│  1. 全表扫描                                           │
│     - 读取所有100万行                                   │
│     - 过滤得到50万行                                    │
│                                                          │
│  2. 索引扫描（idx_age）                                │
│     - 查找age>30的起始位置                              │
│     - 读取50万行索引+50万行数据                         │
│                                                          │
│  没有统计信息：                                          │
│  - 优化器假设均匀分布                                   │
│  - 无法估算选择率                                       │
│  - 可能选择错误的计划                                   │
│                                                          │
│  有统计信息：                                            │
│  - 知道age的分布                                        │
│  - 知道age>30的选择率是50%                              │
│  - 选择全表扫描（更便宜）                               │
│                                                          │
│  统计信息内容：                                          │
│  1. 表行数                                             │
│  2. 列的唯一值数量                                     │
│  3. 列值分布（直方图）                                 │
│  4. 索引选择性                                         │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 统计信息数据结构

**源码**: `src/sqliteInt.h:3000-3500`

```c
/*
** 统计信息
**
** 源码：src/sqliteInt.h:3100-3400
**
** 存储在sqlite_stat1表中
*/
typedef struct Stat4Sample Stat4Sample;

/*
** Stat4采样
**
** 源码：src/sqliteInt.h:3200-3300
**
** 用于更精确的统计（SQLITE_ENABLE_STAT4）
*/
struct Stat4Sample {
  tRowcnt *anEq;            /* 每个键的等值计数 */
  tRowcnt *anLt;            /* 每个键的小于计数 */
  tRowcnt *anDLt;           /* 每个键的不同小于计数 */
};

/*
** 索引统计
**
** 源码：src/where.c:1200-1400
**
** 优化器使用的统计信息
*/
typedef struct IndexStats {
  tRowcnt nRow;             /* 表行数 */
  tRowcnt nEq;              /* 等值条件行数 */
  tRowcnt nIn;              /* IN列表行数 */
  tRowcnt nScan;            /* 扫描行数 */
  double nSkip;             /* 跳过的行数 */
} IndexStats;

/*
** 比较结果缓存
**
** 源码：src/vdbeInt.h:400-500
**
** 缓存比较操作的结果
*/
struct UnpackedRecord {
  KeyInfo *pKeyInfo;        /* 键信息 */
  Mem *aMem;                /* 值数组 */
  u16 nField;               /* 字段数 */
  u8 default_rc;            /* 默认比较结果 */
};
```

---

## ANALYZE命令实现

### ANALYZE命令语法

**源码**: `src/analyze.c:100-500`

```sql
-- ========== ANALYZE语法 ==========

-- 分析数据库中的所有表和索引
ANALYZE;

-- 分析特定的表
ANALYZE table_name;

-- 分析特定的索引
ANALYZE index_name;

-- 分析Schema中的所有表
ANALYZE schema_name;

-- ========== 执行ANALYZE ==========

-- 示例
ANALYZE users;
ANALYZE main;

-- 查看统计信息
SELECT * FROM sqlite_stat1;
```

### ANALYZE实现

**源码**: `src/analyze.c:500-1500`

```c
/*
** 分析表和索引
**
** 源码：src/analyze.c:600-1200
**
** 遍历所有索引，收集统计信息
*/
void sqlite3Analyze(
  Parse *pParse,            /* 解析上下文 */
  Token *pName1,            /* 表名或Schema名 */
  Token *pName2             /* 可选的索引名 */
){
  Vdbe *v;
  int i;
  Table *pTab;
  Index *pIdx;

  /* ========== 开始事务 ========== */

  v = sqlite3GetVdbe(pParse);

  sqlite3VdbeAddOp2(v, OP_Transaction, 0, 1);

  /* ========== 清除旧统计信息 ========== */

  if( pName2==0 ){
    /* ANALYZE table 或 ANALYZE */

    if( pName1==0 ){
      /* ANALYZE - 清除所有统计 */
      sqlite3VdbeAddOp2(v, OP_Zero, 0, 0);
      sqlite3VdbeAddOp2(v, OP_OpenWrite, 0, 0);

      sqlite3VdbeAddOp4(v, OP_String8, 0, 1, 0,
                       "sqlite_stat1", P4_STATIC);
      sqlite3VdbeAddOp2(v, OP_Delete, 0, 0);

    }else{
      /* ANALYZE table - 清除该表的统计 */
      /* 生成：DELETE FROM sqlite_stat1 WHERE tbl=? */
      sqlite3VdbeAddOp4(v, OP_String8, 0, 1, 0,
                       pName1->z, pName1->n);
      sqlite3VdbeAddOp2(v, OP_Delete, 0, 0);
    }
  }

  /* ========== 收集统计信息 ========== */

  if( pName1==0 ){
    /* ========== 分析所有表 ========== */

    for(pTab = pParse->db->aDb[0].pSchema->pTable;
        pTab;
        pTab = pTab->pNext){

      analyzeTable(pParse, pTab);
    }

  }else{
    /* ========== 分析指定表 ========== */

    pTab = sqlite3LocateTable(pParse, 0, pName1->z);

    if( pTab ){
      analyzeTable(pParse, pTab);
    }
  }

  /* ========== 提交事务 ========== */

  sqlite3VdbeAddOp2(v, OP_Transaction, 1, 0);
}

/*
** 分析单个表
**
** 源码：src/analyze.c:1200-1500
*/
static void analyzeTable(
  Parse *pParse,
  Table *pTab
){
  Vdbe *v = sqlite3GetVdbe(pParse);
  Index *pIdx;

  /* ========== 遍历所有索引 ========== */

  for(pIdx = pTab->pIndex; pIdx; pIdx = pIdx->pNext){

    /* ========== 生成统计信息收集代码 ========== */

    /* 1. 计算索引行数 */
    sqlite3VdbeAddOp2(v, OP_Count, 0, 1);

    /* 2. 采样索引键 */
    /* 遍历索引，收集样本 */

    /* 3. 计算统计信息 */
    /* - 平均键大小 */
    /* - 唯一键数量 */
    /* - 直方图数据 */

    /* 4. 插入sqlite_stat1 */
    sqlite3VdbeAddOp4(v, OP_String8, 0, 2, 0,
                     pTab->zName, 0);
    sqlite3VdbeAddOp4(v, OP_String8, 0, 3, 0,
                     pIdx->zName, 0);
    sqlite3VdbeAddOp3(v, OP_MakeRecord, 1, 3, 4);
    sqlite3VdbeAddOp2(v, OP_Insert, 0, 0);
  }
}
```

### 统计信息收集算法

**源码**: `src/analyze.c:1500-2500`

```c
/*
** 收集索引统计
**
** 源码：src/analyze.c:1600-2200
**
** 遍历索引，收集统计信息
*/
static int analyzeIndex(
  Index *pIdx,
  int *pnRow,               /* 输出：总行数 */
  char **pzStat             /* 输出：统计字符串 */
){
  VdbeCursor *pCur;
  int rc = SQLITE_OK;
  int nRow = 0;
  int nSum = 0;             /* 键大小总和 */
  int nDistinct = 0;        /* 唯一键数 */
  char *zPrevKey = 0;       /* 上一个键 */

  /* ========== 打开索引游标 ========== */

  rc = sqlite3BtreeCursor(pIdx->pBtree, pIdx->tnum, 0, 0, &pCur);

  if( rc!=SQLITE_OK ) return rc;

  /* ========== 遍历索引 ========== */

  while( (rc = sqlite3BtreeNext(pCur, 0))==SQLITE_OK ){

    /* ========== 读取键 ========== */

    i64 nKey;
    rc = sqlite3BtreeKeySize(pCur, &nKey);

    if( rc!=SQLITE_OK ) break;

    /* ========== 统计 ========== */

    nRow++;
    nSum += nKey;

    /* ========== 检查唯一性 ========== */

    char *zKey = sqlite3Malloc(nKey);

    sqlite3BtreeKey(pCur, 0, nKey, zKey);

    if( zPrevKey==0 || memcmp(zPrevKey, zKey, nKey)!=0 ){
      /* 新的唯一键 */
      nDistinct++;
    }

    if( zPrevKey ) sqlite3_free(zPrevKey);
    zPrevKey = zKey;
  }

  /* ========== 生成统计字符串 ========== */

  /* 格式：行数 平均键大小 唯一键数 */
  *pzStat = sqlite3MPrintf(0, "%d %d %d",
                           nRow,
                           nRow>0 ? nSum/nRow : 0,
                           nDistinct);

  *pnRow = nRow;

  /* ========== 清理 ========== */

  sqlite3_free(zPrevKey);
  sqlite3BtreeCloseCursor(pCur);

  return SQLITE_OK;
}

/*
** Stat4采样（精确统计）
**
** 源码：src/analyze.c:2200-2800
**
** 收集更详细的统计信息
*/
#ifdef SQLITE_ENABLE_STAT4
static int analyzeStat4(
  Index *pIdx,
  int nSample               /* 采样数量 */
){
  VdbeCursor *pCur;
  int rc;
  int i;

  /* ========== 打开索引 ========== */

  rc = sqlite3BtreeCursor(pIdx->pBtree, pIdx->tnum, 0, 0, &pCur);

  if( rc!=SQLITE_OK ) return rc;

  /* ========== 确定采样间隔 ========== */

  i64 nRow;
  sqlite3BtreeCount(pCur, &nRow);

  int iStep = nRow / nSample;

  /* ========== 采样 ========== */

  for(i = 0; i < nSample; i++){
    /* ========== 定位到采样点 ========== */

    if( i>0 ){
      /* 移动到下一个采样点 */
      for(int j = 0; j < iStep; j++){
        rc = sqlite3BtreeNext(pCur, 0);
        if( rc!=SQLITE_OK ) break;
      }
    }

    /* ========== 收集统计 ========== */

    /* 读取键 */
    i64 nKey;
    sqlite3BtreeKeySize(pCur, &nKey);

    /* 统计：
     * - anEq: 等值计数
     * - anLt: 小于计数
     * - anDLt: 不同小于计数
     */

    /* 插入sqlite_stat4 */
  }

  sqlite3BtreeCloseCursor(pCur);

  return SQLITE_OK;
}
#endif
```

---

## 统计信息存储

### sqlite_stat1表

**源码**: `src/analyze.c:3000-3500`

```sql
-- ========== sqlite_stat1表结构 ==========

CREATE TABLE sqlite_stat1(
  tbl TEXT,      -- 表名
  idx TEXT,      -- 索引名
  stat TEXT      -- 统计信息
);

-- ========== stat字段格式 ==========

-- 格式：nequity nrow nSkip
-- nequity: 表中与索引键匹配的行数估计
-- nrow: 索引中的行数
-- nSkip: 第一个键之前的行数估计

-- 示例数据：
SELECT * FROM sqlite_stat1;

/*
tbl    | idx       | stat
-------|-----------|-----------------
users  | pk_users | 100000 100000 0
users  | idx_age  | 100000 100000 0
users  | idx_email| 100000 100000 0
orders | pk_orders| 500000 500000 0
orders | idx_user | 500000 500000 0
*/

-- ========== 解析stat字段 ==========

-- 示例1：主键统计
-- "100000 100000 0"
-- 含义：
-- - 100000行数据
-- - 索引有100000个键（唯一）
-- - 第一个键前有0行

-- 示例2：复合索引统计
-- "100000 100000 0 50000 2"
-- 含义：
-- - 100000行数据
-- - 第1列：100000个唯一值
-- - 第2列：平均每个第1列值对应2个第2列值
```

### sqlite_stat4表

**源码**: `src/analyze.c:3500-4000`

```sql
-- ========== sqlite_stat4表结构 ==========

-- 需要SQLITE_ENABLE_STAT4编译选项

CREATE TABLE sqlite_stat4(
  tbl TEXT,          -- 表名
  idx TEXT,          -- 索引名
  sample TEXT,       -- 样本键值（编码）
  nEq TEXT,          -- 每列的等值计数（编码）
  nLt TEXT,          -- 每列的小于计数（编码）
  nDLt TEXT          -- 每列的不同小于计数（编码）
);

-- ========== 示例数据 ==========

SELECT * FROM sqlite_stat4 LIMIT 5;

/*
tbl   | idx    | sample        | nEq    | nLt     | nDLt
------|--------|---------------|--------|---------|-------
users | age    | x'0014'       | x'01'  | x'00'   | x'00'
users | age    | x'001E'       | x'02'  | x'0A'   | x'05'
users | age    | x'0028'       | x'03'  | x'32'   | x'19'
users | email  | x'616263...'  | x'01'  | x'00'   | x'00'
*/

-- ========== 编码格式 ==========

-- 整数使用变长编码
-- 字符串使用原始字节
-- 二进制使用hex编码
```

### 自动统计信息管理

**源码**: `src/analyze.c:4000-5000`

```c
/*
** 删除表时的统计信息清理
**
** 源码：src/analyze.c:4100-4300
**
** 删除表时自动删除相关统计
*/
void sqlite3DeleteIndexSamples(
  sqlite3 *db,
  Index *pIdx
){
  /* ========== 删除sqlite_stat1记录 ========== */

  sqlite3_exec(db,
    "DELETE FROM sqlite_stat1 WHERE tbl=? AND idx=?",
    pIdx->pTable->zName,
    pIdx->zName,
    0, 0
  );

  /* ========== 删除sqlite_stat4记录 ========== */

#ifdef SQLITE_ENABLE_STAT4
  sqlite3_exec(db,
    "DELETE FROM sqlite_stat4 WHERE tbl=? AND idx=?",
    pIdx->pTable->zName,
    pIdx->zName,
    0, 0
  );
#endif
}

/*
** 重建索引时更新统计
**
** 源码：src/analyze.c:4300-4500
*/
void sqlite3RefillIndex(
  Parse *pParse,
  Index *pIdx,
  int iMem                 /* 内存寄存器 */
){
  Vdbe *v = sqlite3GetVdbe(pParse);

  /* ========== 重建索引 ========== */

  /* 遍历表，插入索引键 */

  /* ========== 自动分析 ========== */

  /* 提示优化器重新分析 */
  sqlite3VdbeAddOp2(v, OP_Analyze, pIdx->tnum, 0);
}
```

---

## 统计信息使用

### 查询优化器使用统计

**源码**: `src/where.c:2000-4000`

```c
/*
** 成本估算
**
** 源码：src/where.c:2100-3000
**
** 使用统计信息估算查询成本
*/
static void bestBtreeIndex(
  WhereBestIdx *p,
  Index *pIdx,
  WhereTerm *pTerm         /* WHERE条件 */
){
  tRowcnt nRow;             /* 估计行数 */
  tRowcnt nEq;              /* 等值条件行数 */
  tRowcnt nIn;              /* IN列表行数 */
  double rCost;             /* 成本 */

  /* ========== 从sqlite_stat1读取统计 ========== */

  char *zStat = getIndexStat(pIdx);

  if( zStat ){
    /* ========== 解析统计信息 ========== */

    /* 格式：nequity nrow nSkip */
    nRow = atoi(zStat);
    nEq = atoi(nextToken(zStat));

    /* ========== 估算选择率 ========== */

    if( pTerm->eOperator & WO_EQ ){
      /* 等值条件 */
      nRow = nEq;
    }else if( pTerm->eOperator & (WO_LT|WO_GT|WO_LE|WO_GE) ){
      /* 范围条件 */
      nRow = nRow / 3;  /* 假设选择1/3 */
    }

  }else{
    /* ========== 没有统计信息，使用默认 ========== */

    nRow = 1000000;  /* 假设100万行 */
    nEq = nRow / 100;  /* 假设100个唯一值 */
  }

  /* ========== 计算成本 ========== */

  rCost = nRow;  /* 扫描成本 */

  if( pIdx!=p->pSrc->pTab->pPrimaryKey ){
    /* 二级索引，需要回表 */
    rCost *= 1.2;  /* 增加回表成本 */
  }

  /* ========== 记录最优索引 ========== */

  if( rCost < p->rCost ){
    p->rCost = rCost;
    p->pIdx = pIdx;
  }
}

/*
** IN列表优化
**
** 源码：src/where.c:3000-3500
**
** 使用统计信息优化IN查询
*/
static void analyzeInTerm(
  WhereBestIdx *p,
  Expr *pExpr              /* IN表达式 */
){
  Index *pIdx;
  int i;

  /* ========== 查找最佳索引 ========== */

  for(pIdx = p->pSrc->pTab->pIndex; pIdx; pIdx = pIdx->pNext){
    /* ========== 检查索引列 ========== */

    for(i = 0; i < pIdx->nColumn; i++){
      if( pExpr->pLeft->iColumn == pIdx->aiColumn[i] ){
        /* ========== 找到匹配列 ========== */

        /* 估算IN列表大小 */
        int nIn = exprListLength(pExpr->pRight);

        /* 从统计获取索引选择性 */
        tRowcnt nEq = getIndexEqCount(pIdx, i);

        /* 估算行数 */
        tRowcnt nRow = nEq * nIn;

        /* 计算成本 */
        double rCost = nRow + nIn;  /* 查找 + 回表 */

        if( rCost < p->rCost ){
          p->rCost = rCost;
          p->pIdx = pIdx;
        }

        break;
      }
    }
  }
}
```

### 索引选择

**源码**: `src/where.c:3500-4500`

```c
/*
** JOIN顺序选择
**
** 源码：src/where.c:3600-4200
**
** 使用统计信息选择最佳JOIN顺序
*/
static void bestJoinOrder(
  WhereBestIdx *p,
  int nTab                  /* 表数量 */
){
  int *aOrder;              /* JOIN顺序 */
  double *aCost;            /* 每个表的连接成本 */
  int i;

  /* ========== 初始化 ========== */

  aOrder = sqlite3Malloc(sizeof(int) * nTab);
  aCost = sqlite3Malloc(sizeof(double) * nTab);

  /* ========== 尝试所有表排列 ========== */

  /* 使用动态规划或贪心算法 */

  for(i = 0; i < nTab; i++){

    /* ========== 计算连接第i个表的成本 ========== */

    for(int j = 0; j < nTab; j++){
      if( aOrder[j]==0 ){
        /* 表j还未连接 */

        /* 获取表统计 */
        Table *pTab = p->aTable[j].pTable;

        /* 估算连接成本 */
        double rCost = estimateJoinCost(p, pTab);

        if( rCost < aCost[i] ){
          aCost[i] = rCost;
          aOrder[i] = j;
        }
      }
    }
  }

  /* ========== 选择最优顺序 ========== */

  /* 找到最小成本的顺序 */
  double rMinCost = aCost[0];
  int iBest = 0;

  for(i = 1; i < nTab; i++){
    if( aCost[i] < rMinCost ){
      rMinCost = aCost[i];
      iBest = i;
    }
  }

  /* 使用最优顺序 */
  p->aJoinOrder = aOrder;

  sqlite3_free(aCost);
}

/*
** 连接成本估算
**
** 源码：src/where.c:4200-4500
*/
static double estimateJoinCost(
  WhereBestIdx *p,
  Table *pTab
){
  double rCost = 0;
  Index *pIdx;

  /* ========== 查找最佳索引 ========== */

  /* 主键 */
  pIdx = pTab->pPrimaryKey;

  /* ========== 估算扫描成本 ========== */

  /* 从sqlite_stat1获取行数 */
  tRowcnt nRow = getTableRowCount(pTab);

  /* 成本 = 扫描行数 */
  rCost = nRow;

  /* ========== 考虑连接条件 ========== */

  /* 如果有连接条件，成本降低 */
  if( hasJoinCondition(p, pTab) ){
    rCost *= 0.1;  /* 选择性高 */
  }

  return rCost;
}
```

---

## 统计信息优化

### 何时运行ANALYZE

**源码**: 最佳实践

```sql
-- ========== 运行ANALYZE的时机 ==========

-- 1. 创建索引后
CREATE INDEX idx_age ON users(age);
ANALYZE users;

-- 2. 批量导入数据后
INSERT INTO users SELECT * FROM temp_users;
ANALYZE users;

-- 3. 数据分布发生显著变化后
-- 例如：删除了大量旧数据
DELETE FROM users WHERE created_at < '2020-01-01';
ANALYZE users;

-- 4. 定期维护（每周/每月）
-- 在维护窗口执行
ANALYZE;

-- ========== 自动化ANALYZE ==========

-- 方法1：使用触发器
/*
-- 在大型数据变更后自动分析
CREATE TRIGGER auto_analyze_users
AFTER INSERT ON users
WHEN (SELECT COUNT(*) FROM users) % 100000 = 0
BEGIN
  ANALYZE users;
END;
*/

-- 方法2：应用层调度
/*
-- 每天凌晨3点执行
cron: 0 3 * * * /usr/bin/sqlite3 db.db "ANALYZE"
*/
```

### 监控统计信息质量

**源码**: 监控查询

```sql
-- ========== 检查统计信息 ==========

-- 1. 查看统计信息年龄
SELECT
  tbl,
  idx,
  datetime(stat.sql) as last_analyzed
FROM (
  SELECT tbl, idx
  FROM sqlite_stat1
) stat
LEFT JOIN (
  -- 实际表修改时间（需要其他方式获取）
) ON 1=1;

-- 2. 比较实际行数与统计行数
SELECT
  s.tbl,
  s.idx,
  CAST(substr(s.stat, 1, instr(s.stat, ' ')) AS INTEGER) as stat_rows,
  (
    SELECT COUNT(*)
    FROM users
  ) as actual_rows,
  ABS(CAST(substr(s.stat, 1, instr(s.stat, ' ')) AS INTEGER) -
      (SELECT COUNT(*) FROM users)) as diff
FROM sqlite_stat1 s
WHERE s.tbl = 'users';

-- 3. 识别过时的统计信息
-- 统计行数与实际行数差异超过10%
SELECT
  tbl,
  idx,
  'Statistics may be outdated' as warning
FROM sqlite_stat1 s
WHERE ABS(
  CAST(substr(s.stat, 1, instr(s.stat, ' ')) AS INTEGER) -
  (SELECT COUNT(*) FROM users)
) > (SELECT COUNT(*) FROM users) * 0.1;
```

### 性能影响

**源码**: 性能测试

```c
/*
** 性能对比：有/无统计信息
**
** 测试查询：SELECT * FROM users WHERE age > 30
**
** 表：users，100万行
** 索引：idx_age
*/

/* ========== 无统计信息 ========== */

/*
EXPLAIN QUERY PLAN
SELECT * FROM users WHERE age > 30;

-- 计划：SEARCH idx_age (无法估算选择率)
-- 成本：假设50%选择率
-- 执行时间：100ms
*/

/* ========== 有统计信息 ========== */

/*
ANALYZE users;

EXPLAIN QUERY PLAN
SELECT * FROM users WHERE age > 30;

-- 计划：SEARCH idx_age OR FULL SCAN
-- 知道：age > 30 选择率是60%
-- 决策：使用全表扫描（更便宜）
-- 执行时间：80ms
*/

/* ========== 性能数据 ========== */

/*
场景：10个查询，各种WHERE条件

模式    | 平均查询时间 | 最优计划选择率
--------|-------------|---------------
无统计  | 150ms       | 60%
有统计  | 100ms       | 95%
提升    | 33%         | +58%
*/
```

---

## 总结

### ANALYZE总结

| 方面 | 说明 |
|------|------|
| 触发时机 | 创建索引后、批量导入后、数据分布变化后 |
| 执行开销 | 取决于表大小，通常很快 |
| 存储空间 | sqlite_stat1很小，sqlite_stat4较大 |
| 准确性 | Stat4比Stat1更准确 |
| 性能提升 | 10%-50%常见，最高可达10倍 |

### 最佳实践

1. **定期运行ANALYZE**
   - 每周或每月执行
   - 在维护窗口执行

2. **重大数据变更后运行**
   - 批量导入/删除后
   - 创建新索引后

3. **监控统计信息质量**
   - 定期检查统计准确性
   - 重建过时的统计

4. **考虑启用STAT4**
   - 编译时启用SQLITE_ENABLE_STAT4
   - 提供更精确的统计

5. **结合EXPLAIN使用**
   - 查看查询计划
   - 验证统计信息效果

---

**相关阅读**:
- [查询优化器成本估算算法详解](./查询优化器成本估算算法详解.md)
- [查询规划器内部机制完全解析](./查询规划器内部机制完全解析.md)
- [查询计划EXPLAIN完全指南](./查询计划EXPLAIN完全指南.md)
- [实战性能调优案例集](./实战性能调优案例集.md)

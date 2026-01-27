# View实现机制

> 🪟 SQLite视图底层实现与优化完全指南

---

## 📖 目录

- [View概述](#view概述)
- [View解析与编译](#view解析与编译)
- [View查询重写](#view查询重写)
- [View优化技术](#view优化技术)
- [物化视图](#物化视图)

---

## View概述

### View基础概念

**源码**: `src/build.c:2000-2500`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite View架构                                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  View定义：                                              │
│  CREATE VIEW view_name AS SELECT ...                    │
│                                                          │
│  View本质：                                              │
│  - 存储在sqlite_master表中                              │
│  - 保存SELECT语句（文本形式）                           │
│  - 不存储数据（虚拟表）                                 │
│  - 查询时展开为实际查询                                 │
│                                                          │
│  View类型：                                              │
│  1. 普通视图                                             │
│     - 简单SELECT                                        │
│     - 查询时实时展开                                    │
│                                                          │
│  2. 复杂视图                                             │
│     - 包含JOIN、聚合等                                  │
│     - 可能触发查询优化                                  │
│                                                          │
│  3. 可更新视图                                           │
│     - 简单单表视图                                     │
│     - 支持INSERT/UPDATE/DELETE                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### View创建与使用

**源码**: `src/build.c:2500-3000`

```sql
-- ========== 创建View ==========

-- 简单视图
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active';

-- 复杂视图（JOIN）
CREATE VIEW user_orders AS
SELECT
  u.id,
  u.name,
  COUNT(o.id) as order_count,
  SUM(o.amount) as total_amount
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;

-- 聚合视图
CREATE VIEW daily_stats AS
SELECT
  DATE(created_at) as date,
  COUNT(*) as count,
  AVG(amount) as avg_amount
FROM orders
GROUP BY DATE(created_at);

-- 使用CTE的视图
CREATE VIEW category_hierarchy AS
WITH RECURSIVE
  ancestors(id, name, parent_id, level) AS (
    SELECT id, name, parent_id, 0
    FROM categories
    WHERE parent_id IS NULL

    UNION ALL

    SELECT c.id, c.name, c.parent_id, a.level + 1
    FROM categories c
    JOIN ancestors a ON c.parent_id = a.id
  )
SELECT * FROM ancestors;

-- ========== 查询View ==========

-- 简单查询
SELECT * FROM active_users;

-- 带条件查询
SELECT * FROM user_orders
WHERE order_count > 10;

-- View连接
SELECT u.name, o.order_count
FROM active_users u
JOIN user_orders o ON u.id = o.id;

-- ========== 更新View（可更新视图） ==========

-- 简单视图可直接更新
UPDATE active_users
SET email = 'new@example.com'
WHERE id = 1;

-- DELETE也支持
DELETE FROM active_users
WHERE id = 1;

-- ========== 删除View ==========

DROP VIEW IF EXISTS active_users;
```

---

## View解析与编译

### View创建实现

**源码**: `src/build.c:3000-4000`

```c
/*
** 创建View
**
** 源码：src/build.c:3100-3700
**
** API: sqlite3CreateView()
*/
int sqlite3CreateView(
  Parse *pParse,          /* 解析上下文 */
  Token *pName,           /* View名称 */
  Token *pName2,          /* 数据库名（可选） */
  Select *pSelect,        /* SELECT语句 */
  int isTemp,             /* 是否临时视图 */
  int noErr               /* 如果已存在是否报错 */
){
  int rc;
  char *zName;
  char *zStmt;
  Table *pTab;

  /* ========== 1. 验证SELECT ========== */

  /* 检查是否包含ORDER BY */
  if( pSelect->pOrderBy ){
    sqlite3ErrorMsg(pParse,
      "ORDER BY not allowed in views");
    return SQLITE_ERROR;
  }

  /* 检查是否包含LIMIT */
  if( pSelect->pLimit ){
    sqlite3ErrorMsg(pParse,
      "LIMIT not allowed in views");
    return SQLITE_ERROR;
  }

  /* ========== 2. 创建Table结构 ========== */

  /* View也是用Table结构表示 */
  pTab = sqlite3DbMallocZero(db, sizeof(Table));

  /* 设置View标记 */
  pTab->tabFlags |= TF_View;

  /* 设置视图名称 */
  zName = sqlite3NameFromToken(db, pName);
  pTab->zName = zName;

  /* ========== 3. 分析SELECT列 ========== */

  /* 遍历SELECT的列，确定View的列 */
  int nCol = pSelect->pEList->nExpr;
  pTab->aCol = sqlite3DbMallocZero(db,
                sizeof(Column) * nCol);
  pTab->nCol = nCol;

  /* 为每个列创建Column结构 */
  for(int i=0; i<nCol; i++){
    Expr *pExpr = pSelect->pEList->a[i].pExpr;
    Column *pCol = &pTab->aCol[i];

    /* 列名 */
    if( pSelect->pEList->a[i].zName ){
      /* 有别名，使用别名 */
      pCol->zName = sqlite3DbStrDup(db,
                     pSelect->pEList->a[i].zName);
    }else if( pExpr->op==TK_COLUMN ){
      /* 列引用，使用原始列名 */
      pCol->zName = sqlite3DbStrDup(db,
                     pExpr->u.zToken);
    }else{
      /* 其他表达式，生成默认名称 */
      char zBuf[32];
      sqlite3_snprintf(sizeof(zBuf), zBuf, "expr%d", i);
      pCol->zName = sqlite3DbStrDup(db, zBuf);
    }

    /* 尝试推断类型 */
    pCol->affinity = sqlite3ExprAffinity(pExpr);

    /* 其他属性 */
    pCol->notNull = 0;  /* View列无NOT NULL约束 */
    pCol->pDflt = 0;    /* View列无默认值 */
  }

  /* ========== 4. 生成CREATE VIEW语句 ========== */

  /* 序列化SELECT语句 */
  zStmt = sqlite3MPrintf(db,
    "CREATE VIEW %T AS %s",
    pName,
    sqlite3SelectStr(db, pSelect)
  );

  /* ========== 5. 存储到sqlite_master ========== */

  /* 向sqlite_master插入记录 */
  sqlite3NestedParse(pParse,
    "INSERT INTO sqlite_master(name, type, tbl_name, rootpage, sql)"
    " VALUES(%Q, 'view', %Q, 0, %Q)",
    zName, zName, zStmt
  );

  /* ========== 6. 添加到Schema ========== */

  /* 添加到数据库Schema */
  rc = sqlite3AddTableToSchema(db, pTab);

  return rc;
}

/*
** 解析CREATE VIEW语句
**
** 源码：src/parse.y:1200-1400
**
** Lemon解析器规则
*/
view_create(A) ::= CREATE(V) temp(T) VIEW IF NOT EXISTS(K) nm(X) IDENTITY_OP(Z) view_select(Y). {
  /* 创建View */
  sqlite3CreateView(pParse, &X, &Y, T, K);
}

/*
** View的SELECT规则
*/
view_select(A) ::= SELECT selcmdlist(X). {
  A = X;
}
```

### View查询解析

**源码**: `src/build.c:4000-5000`

```c
/*
** 解析View引用
**
** 源码：src/build.c:4100-4700
**
** 当查询中出现View名称时调用
*/
Table *sqlite3ViewGetColumnNames(
  Parse *pParse,
  Table *pTable            /* View的Table结构 */
){
  if( pTable==0 ) return 0;

  /* ========== 检查是否为View ========== */
  if( !IsView(pTable) ){
    /* 不是View，是普通表 */
    return pTable;
  }

  /* ========== 检查是否已解析 ========== */
  if( pTable->aCol ){
    /* 已解析，返回 */
    return pTable;
  }

  /* ========== 需要解析View ========== */

  /* 从sqlite_master读取SELECT语句 */
  char *zSql = sqlite3MPrintf(db,
    "SELECT sql FROM sqlite_master WHERE name=%Q AND type='view'",
    pTable->zName
  );

  /* 执行查询 */
  sqlite3_stmt *pStmt;
  if( sqlite3_prepare_v2(db, zSql, -1, &pStmt, 0)==SQLITE_OK ){
    if( sqlite3_step(pStmt)==SQLITE_ROW ){
      const char *zViewSql = (const char *)
        sqlite3_column_text(pStmt, 0);

      /* 解析SELECT语句 */
      Parse *pParse = sqlite3ParseNew();

      /* 保存View的SELECT */
      pTable->pSelect = sqlite3SelectDup(db, pParse->pSelect, 0);

      sqlite3ParseFree(pParse);
    }
    sqlite3_finalize(pStmt);
  }

  sqlite3_free(zSql);

  /* ========== 分析SELECT的列 ========== */
  if( pTable->pSelect ){
    Select *pSelect = pTable->pSelect;
    int nCol = pSelect->pEList->nExpr;

    /* 分配Column数组 */
    pTable->aCol = sqlite3DbMallocZero(db,
                  sizeof(Column) * nCol);
    pTable->nCol = nCol;

    /* 填充列信息 */
    for(int i=0; i<nCol; i++){
      Expr *pExpr = pSelect->pEList->a[i].pExpr;
      Column *pCol = &pTable->aCol[i];

      /* 列名 */
      if( pSelect->pEList->a[i].zName ){
        pCol->zName = sqlite3DbStrDup(db,
                       pSelect->pEList->a[i].zName);
      }else{
        pCol->zName = sqlite3DbStrDup(db,
                       pExpr->u.zToken);
      }

      /* 类型亲和性 */
      pCol->affinity = sqlite3ExprAffinity(pExpr);
    }
  }

  return pTable;
}
```

---

## View查询重写

### View展开

**源码**: `src/select.c:3000-4000`

```c
/*
** View展开
**
** 源码：src/select.c:3100-3800
**
** 将查询中的View引用展开为实际的SELECT
*/
static int sqlite3ViewExpand(
  Parse *pParse,
  Select *pSelect           /* 要处理的SELECT */
){
  int rc = SQLITE_OK;
  int i;

  /* ========== 遍历FROM子句 ========== */

  SrcList *pSrc = pSelect->pSrc;

  for(i=0; i<pSrc->nSrc; i++){
    struct SrcList_item *pItem = &pSrc->a[i];

    /* 检查是否为View */
    Table *pTab = sqlite3LocateTable(pParse, 0, pItem->zName);

    if( pTab && IsView(pTab) ){
      /* ========== 这是一个View，需要展开 ========== */

      /* 获取View的SELECT */
      if( pTab->pSelect==0 ){
        /* 需要解析View */
        sqlite3ViewGetColumnNames(pParse, pTab);
      }

      /* ========== 展开：替换子查询 ========== */

      /* 将View的SELECT作为子查询插入 */
      Select *pSub = pTab->pSelect;

      /* 创建新的FROM项 */
      SrcList *pSubSrc = pSub->pSrc;

      /* 替换当前项 */
      pItem->pSelect = pSub;
      pItem->zName = 0;  /* 清除View名称 */

      /* 标记为子查询 */
      pItem->pSelect->selFlags |= SF_Expanded;

      /* ========== 处理列名映射 ========== */

      /* 如果查询使用了View的列名，需要映射 */
      /* 例如：SELECT name FROM active_users */
      /* active_users.name → (SELECT name FROM users WHERE status='active').name */

      if( pSelect->pEList ){
        ExprList *pEList = pSelect->pEList;

        for(int j=0; j<pEList->nExpr; j++){
          Expr *pExpr = pEList->a[j].pExpr;

          if( pExpr->op==TK_COLUMN ){
            /* 检查是否为View的列 */
            if( pExpr->iTable==i ){
              /* 映射到子查询的列 */
              pExpr->iTable = pSubSrc->nSrc - 1;
            }
          }
        }
      }

      /* ========== 递归展开嵌套View ========== */

      /* View可能引用其他View */
      rc = sqlite3ViewExpand(pParse, pSub);

      if( rc!=SQLITE_OK ) return rc;
    }
  }

  return SQLITE_OK;
}

/*
** View展开示例
**
** 原始查询：
**   SELECT u.name, o.order_count
**   FROM active_users u
**   JOIN user_orders o ON u.id = o.id;
**
** active_users定义：
**   CREATE VIEW active_users AS
**   SELECT id, name, email
**   FROM users WHERE status = 'active';
**
** 展开后：
**   SELECT u.name, o.order_count
**   FROM (
**     SELECT id, name, email
**     FROM users WHERE status = 'active'
**   ) u
**   JOIN user_orders o ON u.id = o.id;
**
** 再次展开user_orders：
**   SELECT u.name, o.order_count
**   FROM (
**     SELECT id, name, email
**     FROM users WHERE status = 'active'
**   ) u
**   JOIN (
**     SELECT u.id, u.name, COUNT(o.id) as order_count
**     FROM users u
**     LEFT JOIN orders o ON u.id = o.user_id
**     GROUP BY u.id, u.name
**   ) o
**   ON u.id = o.id;
*/
```

### View谓词下推

**源码**: `src/where.c:5000-6000`

```c
/*
** View谓词下推优化
**
** 源码：src/where.c:5100-5800
**
** 将外部WHERE条件下推到View内部
**
** 示例：
**   SELECT * FROM active_users WHERE id = 1;
**
** 优化为：
**   SELECT * FROM (
**     SELECT * FROM users WHERE status = 'active'
**   ) WHERE id = 1;
**
** 进一步优化：
**   SELECT * FROM users WHERE status = 'active' AND id = 1;
*/
static int sqlite3ViewPushDown(
  Parse *pParse,
  Select *pSelect,          /* 外部查询 */
  Expr *pWhere              /* WHERE条件 */
){
  int rc = SQLITE_OK;
  int i;

  /* ========== 查找可下推的View ========== */

  SrcList *pSrc = pSelect->pSrc;

  for(i=0; i<pSrc->nSrc; i++){
    struct SrcList_item *pItem = &pSrc->a[i];

    if( pItem->pSelect ){
      /* 这是一个子查询（可能是展开的View） */

      Select *pSub = pItem->pSelect;

      /* ========== 检查是否可以下推 ========== */

      /* 条件1：子查询没有聚合 */
      if( pSub->pGroupBy ){
        /* 有GROUP BY，不能下推 */
        continue;
      }

      /* 条件2：子查询没有LIMIT */
      if( pSub->pLimit ){
        /* 有LIMIT，不能下推 */
        continue;
      }

      /* 条件3：子查询没有DISTINCT */
      if( pSub->selFlags & SF_Distinct ){
        continue;
      }

      /* 条件4：子查询只引用一个表 */
      if( pSub->pSrc->nSrc!=1 ){
        /* 多表JOIN，下推可能改变结果 */
        continue;
      }

      /* ========== 可以安全下推 ========== */

      /* 构建新的WHERE条件 */
      Expr *pNewWhere = pSub->pWhere;

      if( pNewWhere ){
        /* 子查询已有WHERE，使用AND连接 */
        pNewWhere = sqlite3ExprAnd(db, pNewWhere, pWhere);
      }else{
        /* 子查询没有WHERE，直接使用 */
        pNewWhere = sqlite3ExprDup(db, pWhere, 0);
      }

      /* 设置子查询的WHERE */
      pSub->pWhere = pNewWhere;

      /* 清除外部WHERE（已下推） */
      pSelect->pWhere = 0;

      break;  /* 只处理第一个View */
    }
  }

  return SQLITE_OK;
}

/*
** 谓词下推示例
**
** 场景1：简单View
**
** 查询：
**   SELECT * FROM active_users WHERE id = 1;
**
** View定义：
**   CREATE VIEW active_users AS
**   SELECT id, name, email FROM users WHERE status = 'active';
**
** 优化后：
**   SELECT id, name, email
**   FROM users
**   WHERE status = 'active' AND id = 1;
**
** 优势：
** - 可以使用id上的索引
** - 减少扫描行数
**
** 场景2：聚合View
**
** 查询：
**   SELECT * FROM user_orders WHERE order_count > 10;
**
** View定义：
**   CREATE VIEW user_orders AS
**   SELECT u.id, COUNT(o.id) as order_count
**   FROM users u LEFT JOIN orders o ON u.id = o.user_id
**   GROUP BY u.id;
**
** 不能下推，因为有GROUP BY
**
** 场景3：JOIN View
**
** 查询：
**   SELECT * FROM user_orders WHERE order_count > 10;
**
** View定义：
**   CREATE VIEW user_orders AS
**   SELECT u.id, o.order_count
**   FROM users u
**   JOIN order_counts o ON u.id = o.id;
**
** 不能下推，因为是JOIN
*/
```

---

## View优化技术

### View优化策略

**源码**: `src/where.c:6000-7000`

```
┌─────────────────────────────────────────────────────────┐
│  View优化技术                                           │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. 谓词下推（Predicate Pushdown）                      │
│     将WHERE条件下推到View内部                           │
│     SELECT * FROM view WHERE col = 1                   │
│     → SELECT * FROM (SELECT ...) WHERE col = 1         │
│     → SELECT * FROM table WHERE view_cond AND col = 1  │
│                                                          │
│  2. 列裁剪（Column Pruning）                            │
│     只保留View中实际需要的列                           │
│     SELECT id FROM view                                │
│     → SELECT id FROM (SELECT id, name, ...)            │
│     → SELECT id FROM table                             │
│                                                          │
│  3. View合并（View Merging）                           │
│     将View直接合并到主查询                             │
│     SELECT * FROM view WHERE id = 1                   │
│     → SELECT * FROM table WHERE cond AND id = 1        │
│                                                          │
│  4. 物化（Materialization）                             │
│     对于复杂View，先执行并缓存结果                     │
│     然后在结果上执行外部查询                           │
│                                                          │
│  5. 索引使用                                           │
│     如果View定义包含索引列，可使用索引                 │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### View物化

**源码**: `src/select.c:4000-5000`

```c
/*
** View物化
**
** 源码：src/select.c:4100-4800
**
** 当View太复杂无法优化时，先执行并缓存
*/
static int sqlite3ViewMaterialize(
  Parse *pParse,
  Select *pSelect,          /* 包含View的查询 */
  Select *pView             /* View的SELECT */
){
  int rc = SQLITE_OK;
  Vdbe *v = pParse->pVdbe;

  /* ========== 判断是否需要物化 ========== */

  int needMaterialize = 0;

  /* 条件1：View有聚合 */
  if( pView->pGroupBy ){
    needMaterialize = 1;
  }

  /* 条件2：View有DISTINCT */
  if( pView->selFlags & SF_Distinct ){
    needMaterialize = 1;
  }

  /* 条件3：View有LIMIT/OFFSET */
  if( pView->pLimit ){
    needMaterialize = 1;
  }

  /* 条件4：View被多次引用 */
  if( pSelect->pSrc->nSrc > 1 ){
    /* 多表引用，可能物化更高效 */
    /* 需要成本估算 */
  }

  if( !needMaterialize ){
    /* 不需要物化，尝试其他优化 */
    return sqlite3ViewExpand(pParse, pSelect);
  }

  /* ========== 创建临时表存储结果 ========== */

  /* 生成临时表名 */
  char *zTemp = sqlite3MPrintf(db,
    "sqlite_view_%d",
    pParse->nTab++);

  /* 创建临时表 */
  sqlite3VdbeAddOp4(v, OP_OpenEphemeral,
    pParse->nTab++, 0, 0,
    zTemp, P4_DYNAMIC
  );

  /* ========== 执行View查询，写入临时表 ========== */

  /* 为View生成VDBE代码 */
  sqlite3Select(pParse, pView);

  /* 写入临时表 */
  sqlite3VdbeAddOp2(v, OP_Yield, pView->iSelectId, 0);
  sqlite3VdbeAddOp1(v, OP_MakeRecord, pView->pEList->nExpr);
  sqlite3VdbeAddOp2(v, OP_NewRowid, pParse->nTab, 0);
  sqlite3VdbeAddOp3(v, OP_Insert, pParse->nTab, 0, 0);

  /* ========== 重写主查询，使用临时表 ========== */

  /* 将View引用替换为临时表 */
  for(int i=0; i<pSelect->pSrc->nSrc; i++){
    struct SrcList_item *pItem = &pSelect->pSrc->a[i];

    if( pItem->pSelect==pView ){
      /* 清除子查询 */
      pItem->pSelect = 0;

      /* 设置表名 */
      pItem->zName = zTemp;
      pItem->pTab = sqlite3LocateTable(pParse, 0, zTemp);

      break;
    }
  }

  return SQLITE_OK;
}

/*
** 物化示例
**
** 场景：聚合View + WHERE
**
** 查询：
**   SELECT * FROM user_orders WHERE order_count > 10;
**
** View定义：
**   CREATE VIEW user_orders AS
**   SELECT u.id, COUNT(o.id) as order_count
**   FROM users u LEFT JOIN orders o ON u.id = o.user_id
**   GROUP BY u.id;
**
** 执行流程：
**
** 1. 物化View：
**    CREATE TEMP TABLE sqlite_view_1 AS
**    SELECT u.id, COUNT(o.id) as order_count
**    FROM users u LEFT JOIN orders o ON u.id = o.user_id
**    GROUP BY u.id;
**
** 2. 查询临时表：
**    SELECT * FROM sqlite_view_1 WHERE order_count > 10;
**
** 优势：
** - 聚合只执行一次
** - 避免重复计算
**
** 劣势：
** - 需要额外的临时存储
** - 无法使用底层表的索引
*/
```

---

## 物化视图

### 物化视图概念

**源码**: SQLite不原生支持，需要手动实现

```
┌─────────────────────────────────────────────────────────┐
│  物化视图（Materialized View）                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  概念：                                                  │
│  - 将View的查询结果实际存储在表中                       │
│  - 需要手动维护（触发器）                               │
│  - 查询速度快，但占用存储空间                           │
│                                                          │
│  SQLite实现方式：                                        │
│  1. 创建表存储View结果                                  │
│  2. 创建触发器自动更新                                 │
│  3. 或定期刷新                                          │
│                                                          │
│  适用场景：                                              │
│  - 复杂聚合查询                                         │
│  - 频繁访问但很少更新的数据                             │
│  - 报表、仪表盘数据                                     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 物化视图实现

**源码**: 触发器实现

```sql
-- ========== 物化视图实现 ==========

-- 场景：用户订单统计
-- 需要频繁查询，但数据不常变化

-- ========== 1. 创建物化视图表 ==========

CREATE TABLE user_orders_mv(
  user_id INTEGER PRIMARY KEY,
  order_count INTEGER NOT NULL,
  total_amount REAL NOT NULL,
  avg_amount REAL NOT NULL,
  last_order_date DATE,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ========== 2. 初始化数据 ==========

INSERT INTO user_orders_mv(user_id, order_count, total_amount, avg_amount, last_order_date)
SELECT
  user_id,
  COUNT(*) as order_count,
  SUM(amount) as total_amount,
  AVG(amount) as avg_amount,
  MAX(order_date) as last_order_date
FROM orders
GROUP BY user_id;

-- ========== 3. 创建触发器自动维护 ==========

-- INSERT触发器
CREATE TRIGGER orders_insert_mv
AFTER INSERT ON orders
BEGIN
  -- 尝试更新
  UPDATE user_orders_mv
  SET
    order_count = order_count + 1,
    total_amount = total_amount + NEW.amount,
    avg_amount = total_amount / order_count,
    last_order_date = MAX(last_order_date, NEW.order_date),
    updated_at = CURRENT_TIMESTAMP
  WHERE user_id = NEW.user_id;

  -- 如果没有更新（不存在），插入
  INSERT INTO user_orders_mv(user_id, order_count, total_amount, avg_amount, last_order_date)
  SELECT
    NEW.user_id,
    1,
    NEW.amount,
    NEW.amount,
    NEW.order_date
  WHERE changes() = 0;
END;

-- UPDATE触发器
CREATE TRIGGER orders_update_mv
AFTER UPDATE OF amount ON orders
BEGIN
  -- 更新统计（假设需要重新计算）
  DELETE FROM user_orders_mv WHERE user_id = NEW.user_id;

  INSERT INTO user_orders_mv(user_id, order_count, total_amount, avg_amount, last_order_date)
  SELECT
    user_id,
    COUNT(*),
    SUM(amount),
    AVG(amount),
    MAX(order_date)
  FROM orders
  WHERE user_id = NEW.user_id
  GROUP BY user_id;
END;

-- DELETE触发器
CREATE TRIGGER orders_delete_mv
AFTER DELETE ON orders
BEGIN
  -- 重新计算
  DELETE FROM user_orders_mv WHERE user_id = OLD.user_id;

  INSERT INTO user_orders_mv(user_id, order_count, total_amount, avg_amount, last_order_date)
  SELECT
    user_id,
    COUNT(*),
    SUM(amount),
    AVG(amount),
    MAX(order_date)
  FROM orders
  WHERE user_id = OLD.user_id
  GROUP BY user_id;
END;

-- ========== 4. 使用物化视图 ==========

-- 查询（直接从物化视图，非常快）
SELECT * FROM user_orders_mv WHERE order_count > 10;

-- 连接用户信息
SELECT u.name, mv.order_count, mv.total_amount
FROM users u
JOIN user_orders_mv mv ON u.id = mv.user_id
WHERE mv.order_count > 10;

-- ========== 5. 定期刷新（可选） ==========

-- 如果触发器维护复杂，可以定期刷新
CREATE TABLE mv_refresh_log(
  table_name TEXT,
  refreshed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 刷新函数（伪代码，需要应用层实现）
-- function refresh_materialized_view(view_name, base_table, mv_table):
--   BEGIN;
--   DELETE FROM mv_table;
--   INSERT INTO mv_table SELECT ... FROM base_table;
--   INSERT INTO mv_refresh_log VALUES (view_name, NOW());
--   COMMIT;

-- ========== 6. 性能对比 ==========

-- 普通视图（每次查询都计算）
EXPLAIN QUERY PLAN
SELECT user_id, COUNT(*), SUM(amount)
FROM orders
GROUP BY user_id;

-- SCAN TABLE orders (~1000000 rows)
-- USE TEMP B-TREE FOR GROUP BY

-- 物化视图（直接查询）
EXPLAIN QUERY PLAN
SELECT * FROM user_orders_mv;

-- SEARCH TABLE user_orders_mv USING INTEGER PRIMARY KEY (rowid=?)

-- 性能提升：100-1000倍
```

### 增量刷新实现

**源码**: 应用层实现

```sql
-- ========== 增量刷新策略 ==========

-- 方法1：时间戳增量刷新
CREATE TABLE orders_with_ts(
  id INTEGER PRIMARY KEY,
  user_id INTEGER,
  amount REAL,
  order_date DATE,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 物化视图
CREATE TABLE user_orders_inc_mv(
  user_id INTEGER PRIMARY KEY,
  order_count INTEGER NOT NULL,
  total_amount REAL NOT NULL,
  last_refresh TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 刷新存储过程（伪SQL）
-- DELIMITER //
-- CREATE PROCEDURE refresh_mv_since(last_ts TIMESTAMP)
-- BEGIN
--   -- 只处理变更的数据
--   INSERT OR REPLACE INTO user_orders_inc_mv
--   SELECT
--     user_id,
--     SUM(CASE WHEN updated_at > last_ts THEN 1 ELSE 0 END),
--     SUM(CASE WHEN updated_at > last_ts THEN amount ELSE 0 END)
--   FROM orders_with_ts
--   WHERE updated_at > last_ts
--   GROUP BY user_id;
--
--   -- 更新刷新时间
--   UPDATE user_orders_inc_mv
--   SET last_refresh = CURRENT_TIMESTAMP;
-- END //
-- DELIMITER ;

-- ========== 方法2：日志表增量刷新 ==========

-- 变更日志表
CREATE TABLE orders_change_log(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  operation TEXT NOT NULL CHECK(operation IN ('INSERT', 'UPDATE', 'DELETE')),
  order_id INTEGER NOT NULL,
  amount REAL,
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 记录变更的触发器
CREATE TRIGGER log_order_change
AFTER INSERT ON orders
BEGIN
  INSERT INTO orders_change_log(user_id, operation, order_id, amount)
  VALUES(NEW.user_id, 'INSERT', NEW.id, NEW.amount);
END;

-- 增量刷新（应用层）
-- 1. 读取变更日志
-- SELECT * FROM orders_change_log WHERE id > last_processed_id;

-- 2. 应用变更到物化视图
--   - INSERT: 累加
--   - UPDATE: 重新计算该用户
--   - DELETE: 重新计算该用户

-- 3. 删除已处理的日志
-- DELETE FROM orders_change_log WHERE id <= last_processed_id;

-- ========== 方法3：分区刷新 ==========

-- 按时间分区
CREATE TABLE orders_2024_01(
  CHECK(order_date >= '2024-01-01' AND order_date < '2024-02-01')
);
CREATE TABLE orders_2024_02(
  CHECK(order_date >= '2024-02-01' AND order_date < '2024-03-01')
);

-- 物化视图也分区
CREATE TABLE user_orders_mv_2024_01(...);
CREATE TABLE user_orders_mv_2024_02(...);

-- 只刷新当前月份
-- 1. 清空当前月份物化视图
-- DELETE FROM user_orders_mv_2024_01;

-- 2. 重新计算
-- INSERT INTO user_orders_mv_2024_01
-- SELECT ... FROM orders_2024_01 GROUP BY user_id;

-- 历史数据不需要刷新
```

---

## 总结

### View类型对比

| 类型 | 存储方式 | 查询性能 | 更新开销 | 适用场景 |
|------|----------|----------|----------|----------|
| 普通视图 | 只存SQL | 每次计算 | 无 | 简单查询 |
| 复杂视图 | 只存SQL | 慢（聚合） | 无 | 报表查询 |
| 物化视图 | 存结果 | 快 | 高 | 频繁查询 |
| 增量物化 | 存结果+日志 | 快 | 中 | 大数据量 |

### View优化总结

1. **谓词下推**：将条件下推到View内部
2. **列裁剪**：只保留需要的列
3. **View合并**：简单View直接展开
4. **物化**：复杂View先执行再查询
5. **索引使用**：View定义中的列可用索引

### 最佳实践

1. **简单查询**：使用普通View
2. **复杂聚合**：考虑物化视图
3. **频繁更新**：使用触发器维护物化视图
4. **很少更新**：定期刷新物化视图
5. **大数据量**：使用增量刷新或分区

---

**相关阅读**:
- [查询规划器内部机制完全解析](./查询规划器内部机制完全解析.md)
- [VDBE代码生成算法详解](./VDBE代码生成算法详解.md)
- [表达式求值器与聚合函数完全解析](./表达式求值器与聚合函数完全解析.md)
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)

# Upsert冲突处理机制完全解析

> 深入理解SQLite的UPSERT（ON CONFLICT）实现、冲突检测和解决策略

---

## 目录

1. [Upsert概述](#upsert概述)
2. [Upsert语法与解析](#upsert语法与解析)
3. [冲突检测机制](#冲突检测机制)
4. [Upsert代码生成](#upsert代码生成)
5. [冲突解决策略](#冲突解决策略)
6. [性能优化技巧](#性能优化技巧)
7. [常见应用场景](#常见应用场景)
8. [源码位置参考](#源码位置参考)

---

## Upsert概述

### 什么是Upsert

Upsert是"UPDATE or INSERT"的缩写，当插入数据时如果发生唯一性冲突（UNIQUE约束或PRIMARY KEY冲突），则执行更新操作而不是报错。

```
┌──────────────────────────────────────────────────────────────┐
│                    Upsert语义                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  传统方式:                                                    │
│  1. 先查询是否存在                                          │
│  2. 如果存在则UPDATE，否则INSERT                             │
│  └─ 问题: 竞态条件（race condition）                          │
│                                                              │
│  Upsert方式:                                                 │
│  INSERT ... ON CONFLICT DO UPDATE/NOTHING/REPLACE           │
│  └─ 原子操作，无竞态条件                                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Upsert语法

**源码位置：src/parse.y**

```sql
-- 基本Upsert语法
INSERT INTO table_name(column1, column2, ...)
VALUES(value1, value2, ...)
ON CONFLICT(conflict_target) DO UPDATE SET
    column1 = excluded.column1,
    column2 = excluded.column2;

-- conflict_target选项:
-- 1. 冲突列: ON CONFLICT(column_name)
-- 2. 约束名: ON CONFLICT ON CONSTRAINT constraint_name
-- 3. 主键: ON CONFLICT DO (WHERE column IS PRIMARY KEY)

-- 动作选项:
-- 1. DO UPDATE SET ... (更新冲突行)
-- 2. DO NOTHING (跳过冲突行)
-- 3. REPLACE (删除冲突行后插入)
```

### Upsert示例

```sql
-- 示例表
CREATE TABLE users(
    id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT UNIQUE,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Upsert示例1: 基于主键冲突
INSERT INTO users(id, name, email)
VALUES(1, 'Alice', 'alice@example.com')
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name,
    email = excluded.email,
    updated_at = CURRENT_TIMESTAMP;

-- Upsert示例2: 基于UNIQUE约束冲突
INSERT INTO users(id, name, email)
VALUES(2, 'Bob', 'bob@example.com')
ON CONFLICT(email) DO UPDATE SET
    name = excluded.name,
    updated_at = CURRENT_TIMESTAMP;

-- Upsert示例3: 多个冲突目标
INSERT INTO users(id, name, email)
VALUES(3, 'Charlie', 'charlie@example.com')
ON CONFLICT(id, email) DO UPDATE SET
    name = excluded.name;

-- Upsert示例4: DO NOTHING
INSERT INTO users(id, name, email)
VALUES(1, 'Duplicate', 'duplicate@example.com')
ON CONFLICT(id) DO NOTHING;

-- Upsert示例5: 带WHERE条件
INSERT INTO users(id, name, email)
VALUES(1, 'Alice', 'alice@example.com')
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name
WHERE updated_at < datetime('now', '-1 hour');
```

---

## Upsert语法与解析

### 解析规则

**源码位置：src/parse.y:600+**

```c
/*
** Upsert语法规则
** 源码位置: src/parse.y:600+
*/

%type upsert {Upsert*}

// Upsert子句
upsert(A) ::= .                          { A = 0; }
upsert(A) ::= ON CONFLICT LP idxlist(X) RP where_opt(Z) DO UPDATE SET setlist(Y).
    {
      A = sqlite3UpsertNew(pParse->db, X, Y, Z);
    }
upsert(A) ::= ON CONFLICT DO NOTHING.
    {
      A = sqlite3UpsertNew(pParse->db, 0, 0, 0);
    }
upsert(A) ::= ON CONFLICT LP idxlist(X) RP DO UPDATE SET setlist(Y) where_opt(Z).
    {
      A = sqlite3UpsertNew(pParse->db, X, Y, Z);
    }

// 索引列表（冲突目标）
idxlist(A) ::= idxlist(X) COMMA nm(Y).
    {
      A = sqlite3IdListAppend(pParse->db, X, &Y);
    }

/*
** 创建Upsert结构
** 源码位置: src/build.c:3000+
*/
Upsert *sqlite3UpsertNew(
    sqlite3 *db,
    IdList *pTarget,      /* 冲突目标列 */
    ExprList *pSet,       /* SET子句 */
    Expr *pWhere          /* WHERE条件 */
){
    Upsert *pNew;

    pNew = sqlite3DbMallocZero(db, sizeof(Upsert));
    if( pNew==0 ) return 0;

    pNew->pTarget = pTarget;   /* 冲突列 */
    pNew->pSet = pSet;         /* SET子句 */
    pNew->pWhere = pWhere;     /* WHERE条件 */
    pNew->pUpsertSrc = 0;      /* Upsert源 */

    return pNew;
}
```

### Upsert数据结构

**源码位置：src/sqliteInt.h**

```c
/*
** Upsert结构
** 源码位置: src/sqliteInt.h:2000+
*/

/* Upsert子句结构 */
typedef struct Upsert Upsert;
struct Upsert {
    IdList *pTarget;          /* 冲突目标列（ON CONFLICT列） */
    ExprList *pSet;           /* UPDATE的SET子句 */
    Expr *pWhere;             /* UPDATE的WHERE条件 */
    int iCur;                 /* 游标索引 */
    int iDataCur;             /* 数据游标 */
    Upsert *pNextUpsert;      /* 下一个Upsert */
    Expr *pUpsertTarget;      /* 冲突目标表达式 */
    Index *pIdx;              /* 冲突索引 */
};

/* Upsert虚拟表源 */
typedef struct UpsertSrc UpsertSrc;
struct UpsertSrc {
    char *zName;              /* 虚拟表名称: "excluded" */
    int nCursor;              /* 游标数量 */
    int *aCursor;             /* 游标索引数组 */
    Table *pTab;              /* 表结构 */
};
```

---

## 冲突检测机制

### 冲突检测流程

```
┌──────────────────────────────────────────────────────────────┐
│                  Upsert冲突检测流程                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  INSERT INTO users(id, name) VALUES(1, 'Alice')              │
│  ON CONFLICT(id) DO UPDATE SET name = excluded.name;         │
│                                                              │
│  1. 尝试INSERT                                               │
│     ┌────────────────────────────────────┐                  │
│     │ 查找位置: WHERE id = 1              │                  │
│     │ ├─ 找不到: 直接插入 → 完成          │                  │
│     │ └─ 找到: 检测到冲突 → 继续          │                  │
│     └────────────────────────────────────┘                  │
│              ↓ (发生冲突)                                      │
│  2. 检查冲突目标                                              │
│     ┌────────────────────────────────────┐                  │
│     │ ON CONFLICT(id)                     │                  │
│     │ └─ 验证冲突是否在id列               │                  │
│     └────────────────────────────────────┘                  │
│              ↓                                                │
│  3. 执行DO UPDATE                                            │
│     ┌────────────────────────────────────┐                  │
│     │ SET name = excluded.name           │                  │
│     │ WHERE <rowid> = <conflict_rowid>   │                  │
│     │                                 │                  │
│     │ excluded.name = 插入值('Alice')     │                  │
│     └────────────────────────────────────┘                  │
│              ↓                                                │
│  4. 完成                                                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 冲突检测实现

**源码位置：src/insert.c**

```c
/*
** Upsert冲突检测与处理
** 源码位置: src/insert.c:500+
*/

/* 查找冲突行 */
static int sqlite3UpsertFindConflict(
    Parse *pParse,
    Upsert *pUpsert,
    int iCur,
    int iDataCur,
    int *piConflict
){
    Index *pIdx;
    int addrConflict;
    int i;
    Expr *p;

    /* 获取冲突索引 */
    pIdx = pUpsert->pIdx;

    /* 生成冲突检测代码 */
    addrConflict = sqlite3VdbeMakeLabel(pParse);

    /* 遍历冲突目标列 */
    for(i=0; i<pUpsert->pTarget->nId; i++){
        char *zCol = pUpsert->pTarget->a[i].zName;

        /* 生成比较表达式 */
        p = sqlite3Expr(pParse->db, TK_EQ, 0);
        p->pLeft = sqlite3Expr(pParse->db, TK_ID, 0);
        p->pLeft->u.zToken = zCol;
        p->pRight = sqlite3Expr(pParse->db, TK_DOT, 0);
        p->pRight->pLeft = sqlite3Expr(pParse->db, TK_ID, 0);
        p->pRight->pLeft->u.zToken = "excluded";
        p->pRight->pRight = sqlite3Expr(pParse->db, TK_ID, 0);
        p->pRight->pRight->u.zToken = zCol;

        /* 生成条件跳转 */
        sqlite3ExprIfFalse(pParse, p, addrConflict, SQLITE_JUMPIFNULL);
    }

    /* 找到冲突 */
    sqlite3VdbeResolveLabel(pParse->pVdbe, addrConflict);
    *piConflict = sqlite3VdbeCurrentAddr(pParse->pVdbe);

    return SQLITE_OK;
}

/*
** 检查所有约束的冲突
** 源码位置: src/insert.c:600+
*/
static int sqlite3UpsertCheckConstraints(
    Parse *pParse,
    Table *pTab,
    Upsert *pUpsert,
    int iCur,
    int iDataCur
){
    Index *pIdx;
    int i;

    /* 遍历所有索引 */
    for(pIdx=pTab->pIndex; pIdx; pIdx=pIdx->pNext){
        /* 检查是否是UNIQUE索引 */
        if( pIdx->onError!=OE_None ){
            /* 检查是否是冲突目标索引 */
            if( pUpsert && pUpsert->pIdx==pIdx ){
                /* 这是冲突目标索引，跳过检查 */
                continue;
            }

            /* 检查其他UNIQUE约束的冲突 */
            sqlite3GenerateConstraintChecks(
                pParse, pTab, pIdx,
                iCur, iDataCur,
                0, OE_Abort, 0, 0
            );
        }
    }

    return SQLITE_OK;
}
```

---

## Upsert代码生成

### Upsert VDBE代码生成

**源码位置：src/insert.c:1000+**

```c
/*
** 生成Upsert的VDBE代码
** 源码位置: src/insert.c:1000+
*/
void sqlite3GenerateUpsert(
    Parse *pParse,
    Table *pTab,
    Upsert *pUpsert,
    int iCur,
    int iDataCur,
    int regNew,
    int regOld,
    int *piConflict,
    int addrUnique
){
    Vdbe *v = pParse->pVdbe;
    int addrTop = 0;
    int addrUpdate = 0;

    /* 如果有冲突 */
    if( pUpsert ){
        /* 查找冲突行 */
        sqlite3UpsertFindConflict(pParse, pUpsert, iCur, iDataCur, piConflict);

        /* 生成UPDATE代码（DO UPDATE） */
        if( pUpsert->pSet ){
            /* UPDATE标签 */
            addrUpdate = sqlite3VdbeMakeLabel(pParse);
            addrTop = sqlite3VdbeAddOp0(v, OP_Goto);
            sqlite3VdbeResolveLabel(v, addrUpdate);

            /* 检查WHERE条件 */
            if( pUpsert->pWhere ){
                sqlite3ExprIfFalse(pParse, pUpsert->pWhere,
                                  addrUnique, SQLITE_JUMPIFNULL);
            }

            /* 生成SET子句 */
            sqlite3Update(pParse,
                pTab,
                pUpsert->pSet,
                sqlite3ExprDup(pParse->db, pUpsert->pWhere, 0),
                OE_Abort, 0, 0, 0
            );

            /* 跳到完成 */
            sqlite3VdbeAddOp2(v, OP_Goto, 0, addrUnique);

            /* 插入标签 */
            sqlite3VdbeResolveLabel(v, addrTop);
        }

        /* DO NOTHING */
        else {
            /* 直接跳过插入 */
            sqlite3VdbeAddOp2(v, OP_Goto, 0, addrUnique);
        }
    }
}

/*
** 生成完整的INSERT...ON CONFLICT代码
** 源码位置: src/insert.c:1200+
*/
void sqlite3Insert(
    Parse *pParse,
    SrcList *pTabList,
    Select *pSelect,
    IdList *pColumn,
    int onError,
    Upsert *pUpsert
){
    Vdbe *v;
    int addrConflict = 0;
    int addrUnique;

    /* 准备VDBE */
    v = pParse->pVdbe;

    /* 打开表和索引 */
    sqlite3OpenTableAndIndices(pParse, pTab, OP_OpenWrite, 0);

    /* 生成INSERT代码 */
    /* ... 省略INSERT代码生成 ... */

    /* 检查约束冲突 */
    if( pUpsert ){
        /* 生成Upsert代码 */
        sqlite3GenerateUpsert(pParse, pTab, pUpsert,
                             iCur, iDataCur,
                             regNew, regOld,
                             &addrConflict,
                             addrUnique);
    } else {
        /* 普通约束冲突处理 */
        sqlite3GenerateConstraintChecks(
            pParse, pTab, 0, iCur, iDataCur,
            regNew, onError, 0, 0
        );
    }

    /* 插入成功 */
    addrUnique = sqlite3VdbeMakeLabel(pParse);
    sqlite3VdbeResolveLabel(v, addrUnique);
}
```

### Excluded表实现

**源码位置：src/insert.c:1400+**

```c
/*
** Excluded虚拟表实现
** 用于引用要插入的值: excluded.column_name
** 源码位置: src/insert.c:1400+
*/

/* 创建Excluded虚拟表 */
static void sqlite3CreateExcludedTable(
    Parse *pParse,
    Table *pTab,
    Upsert *pUpsert,
    int iDataCur
){
    /* 创建虚拟表结构 */
    pUpsert->pUpsertSrc = sqlite3DbMallocZero(pParse->db, sizeof(UpsertSrc));
    pUpsert->pUpsertSrc->zName = "excluded";
    pUpsert->pUpsertSrc->pTab = pTab;
    pUpsert->pUpsertSrc->nCursor = 1;
    pUpsert->pUpsertSrc->aCursor = sqlite3DbMallocRaw(pParse->db, sizeof(int));
    pUpsert->pUpsertSrc->aCursor[0] = iDataCur;
}

/* 解析excluded.column_name引用 */
static Expr *sqlite3ExprExcludedRef(
    Parse *pParse,
    Table *pTab,
    const char *zColumn
){
    Expr *pExpr;

    /* 创建表达式: excluded.column_name */
    pExpr = sqlite3Expr(pParse->db, TK_DOT, 0);

    /* 左边: "excluded" */
    pExpr->pLeft = sqlite3Expr(pParse->db, TK_ID, 0);
    pExpr->pLeft->u.zToken = "excluded";

    /* 右边: 列名 */
    pExpr->pRight = sqlite3Expr(pParse->db, TK_ID, 0);
    pExpr->pRight->u.zToken = zColumn;

    return pExpr;
}
```

---

## 冲突解决策略

### 策略对比

```
┌──────────────────────────────────────────────────────────────┐
│               ON CONFLICT解决策略对比                           │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. DO UPDATE                                                │
│     └─ 更新冲突行                                             │
│     └─ 使用excluded引用新值                                   │
│     └─ 可选WHERE条件                                          │
│                                                              │
│  2. DO NOTHING                                               │
│     └─ 跳过冲突行，不插入也不更新                               │
│     └─ 等价于INSERT OR IGNORE                                │
│                                                              │
│  3. REPLACE                                                   │
│     └─ 删除冲突行，然后插入新行                                │
│     └─ 触发ON DELETE触发器                                    │
│     └─ 等价于INSERT OR REPLACE                               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 策略示例

```sql
-- DO UPDATE: 更新冲突行
INSERT INTO users(id, name, email, version)
VALUES(1, 'Alice', 'alice@example.com', 2)
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name,
    email = excluded.email,
    version = excluded.version + 1,
    updated_at = CURRENT_TIMESTAMP;

-- DO NOTHING: 跳过冲突行
INSERT INTO users(id, name, email)
VALUES(1, 'Alice', 'alice@example.com')
ON CONFLICT(id) DO NOTHING;

-- REPLACE: 删除后重新插入
INSERT OR REPLACE INTO users(id, name, email)
VALUES(1, 'Alice', 'alice@example.com');

-- 条件更新: 只在满足条件时更新
INSERT INTO users(id, name, email, updated_at)
VALUES(1, 'Alice', 'alice@example.com', CURRENT_TIMESTAMP)
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name,
    email = excluded.email
WHERE users.updated_at < excluded.updated_at;
-- 如果现有记录的updated_at更新，则不更新
```

### 复杂Upsert模式

```sql
-- 模式1: 部分列更新
INSERT INTO users(id, name, email, phone)
VALUES(1, 'Alice', 'alice@example.com', '123-456-7890')
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name,
    email = CASE
        WHEN excluded.email != users.email
        THEN excluded.email
        ELSE users.email
    END,
    phone = COALESCE(excluded.phone, users.phone);
-- phone只在有新值时更新

-- 模式2: 计数器增量
INSERT INTO page_views(page_id, view_count)
VALUES(123, 1)
ON CONFLICT(page_id) DO UPDATE SET
    view_count = view_count + excluded.view_count;
-- 每次访问增加计数

-- 模式3: JSON字段合并
INSERT INTO settings(user_id, config)
VALUES(1, json_object('theme', 'dark'))
ON CONFLICT(user_id) DO UPDATE SET
    config = json_patch(settings.config, excluded.config);
-- 合并JSON配置

-- 模式4: 条件插入（只更新特定条件）
INSERT INTO inventory(product_id, quantity, version)
VALUES(101, 50, 2)
ON CONFLICT(product_id) DO UPDATE SET
    quantity = excluded.quantity,
    version = excluded.version
WHERE inventory.version < excluded.version;
-- 乐观锁：只更新版本更旧的记录
```

---

## 性能优化技巧

### 优化1: 使用合适的索引

```sql
-- 确保冲突目标列有索引
CREATE TABLE users(
    id INTEGER PRIMARY KEY,  -- 自动有索引
    email TEXT UNIQUE,       -- 自动有UNIQUE索引
    username TEXT
);

-- 为username添加索引
CREATE UNIQUE INDEX idx_users_username ON users(username);

-- Upsert使用username冲突目标
INSERT INTO users(id, email, username)
VALUES(1, 'alice@example.com', 'alice')
ON CONFLICT(username) DO UPDATE SET
    email = excluded.email;
```

### 优化2: 减少检查列数

```sql
-- 不好: 检查所有列
INSERT INTO users(id, name, email, phone, address, ...)
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name,
    email = excluded.email,
    phone = excluded.phone,
    address = excluded.address,
    ...;

-- 更好: 只检查必要的列
INSERT INTO users(id, name, email, phone, address, ...)
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name,       -- 只更新经常变化的列
    email = excluded.email;     -- phone和address不更新
```

### 优化3: 批量Upsert

```c
/* 批量Upsert优化 */
BEGIN TRANSACTION;

for( i=0; i<1000; i++ ){
    /* 准备语句 */
    sqlite3_bind_int(stmt, 1, id[i]);
    sqlite3_bind_text(stmt, 2, name[i], -1, SQLITE_TRANSIENT);

    /* 执行Upsert */
    sqlite3_step(stmt);
    sqlite3_reset(stmt);
}

COMMIT;
```

### 优化4: 避免触发器开销

```sql
-- Upsert会触发触发器
CREATE TRIGGER update_timestamp
AFTER UPDATE ON users
BEGIN
    SELECT update_modified_table();
END;

-- 优化: 在触发器中检查是否真正修改了数据
CREATE TRIGGER update_timestamp_optimized
AFTER UPDATE ON users
WHEN NEW.updated_at != OLD.updated_at  -- 只在真正更新时触发
BEGIN
    SELECT update_modified_table();
END;
```

---

## 常见应用场景

### 场景1: 数据同步

```sql
-- 从远程同步数据到本地
CREATE TABLE sync_data(
    id INTEGER PRIMARY KEY,
    data TEXT,
    remote_version INTEGER,
    local_version INTEGER
);

-- 同步操作
INSERT INTO sync_data(id, data, remote_version)
VALUES(123, 'new data', 5)
ON CONFLICT(id) DO UPDATE SET
    data = excluded.data,
    remote_version = excluded.remote_version
WHERE sync_data.remote_version < excluded.remote_version;
-- 只在远程版本更新时同步
```

### 场景2: 计数器

```sql
-- 页面访问计数
CREATE TABLE page_stats(
    page_id INTEGER PRIMARY KEY,
    view_count INTEGER DEFAULT 0,
    last_view DATETIME
);

-- 增加计数
INSERT INTO page_stats(page_id, view_count, last_view)
VALUES(456, 1, CURRENT_TIMESTAMP)
ON CONFLICT(page_id) DO UPDATE SET
    view_count = view_count + 1,
    last_view = CURRENT_TIMESTAMP;
```

### 场景3: 配置管理

```sql
-- 应用配置
CREATE TABLE app_config(
    key TEXT PRIMARY KEY,
    value TEXT,
    updated_at DATETIME
);

-- 设置配置（不存在则插入，存在则更新）
INSERT INTO app_config(key, value, updated_at)
VALUES('theme', 'dark', CURRENT_TIMESTAMP)
ON CONFLICT(key) DO UPDATE SET
    value = excluded.value,
    updated_at = excluded.updated_at;
```

### 场景4: 购物车

```sql
-- 购物车商品
CREATE TABLE cart_items(
    user_id INTEGER,
    product_id INTEGER,
    quantity INTEGER,
    PRIMARY KEY(user_id, product_id)
);

-- 添加商品到购物车
INSERT INTO cart_items(user_id, product_id, quantity)
VALUES(1001, 501, 1)
ON CONFLICT(user_id, product_id) DO UPDATE SET
    quantity = quantity + excluded.quantity;
-- 数量累加
```

### 场景5: 缓存更新

```sql
-- 缓存表
CREATE TABLE cache(
    key TEXT PRIMARY KEY,
    value BLOB,
    expires_at DATETIME
);

-- 更新缓存
INSERT INTO cache(key, value, expires_at)
VALUES('user:1234', x'...', datetime('now', '+1 hour'))
ON CONFLICT(key) DO UPDATE SET
    value = excluded.value,
    expires_at = excluded.expires_at
WHERE cache.expires_at < CURRENT_TIMESTAMP;
-- 只在缓存过期时更新
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| src/parse.y | Upsert语法解析 | upsert规则 |
| src/insert.c | INSERT实现 | sqlite3Insert |
| src/update.c | UPDATE实现 | sqlite3Update |
| src/build.c | 代码生成辅助 | 各种辅助函数 |

### 关键函数参考

```
src/parse.y:
└─ upsert规则                  - ON CONFLICT语法解析

src/insert.c:
├─ sqlite3Insert()             - INSERT语句处理
├─ sqlite3UpsertFindConflict() - 查找冲突行
├─ sqlite3UpsertCheckConstraints() - 检查约束冲突
├─ sqlite3GenerateUpsert()     - 生成Upsert代码
├─ sqlite3CreateExcludedTable() - 创建excluded表
└─ sqlite3ExprExcludedRef()    - 解析excluded引用

src/update.c:
└─ sqlite3Update()             - UPDATE语句处理
```

---

## 常见问题与最佳实践

### Q1: Upsert vs INSERT OR REPLACE？

**A**:
- **Upsert**: 更新特定列，更精细控制
- **REPLACE**: 删除整行再插入，触发DELETE/INSERT触发器

```sql
-- Upsert: 只更新name
INSERT INTO users(id, name, email, created_at)
VALUES(1, 'Alice', 'alice@example.com', '2024-01-01')
ON CONFLICT(id) DO UPDATE SET name = excluded.name;
-- created_at保持不变

-- REPLACE: 删除整行后插入
INSERT OR REPLACE INTO users(id, name, email, created_at)
VALUES(1, 'Alice', 'alice@example.com', '2024-01-01');
-- created_at会被更新为新值
```

### Q2: 如何处理多个冲突目标？

**A**:
```sql
-- 多列主键的Upsert
CREATE TABLE user_settings(
    user_id INTEGER,
    setting_key TEXT,
    setting_value TEXT,
    PRIMARY KEY(user_id, setting_key)
);

-- 使用两个列作为冲突目标
INSERT INTO user_settings(user_id, setting_key, setting_value)
VALUES(1001, 'theme', 'dark')
ON CONFLICT(user_id, setting_key) DO UPDATE SET
    setting_value = excluded.setting_value;
```

### Q3: Excluded表是什么？

**A**:
- Excluded是虚拟表，包含要插入的值
- 类似PostgreSQL的EXCLUDED表
- 用于引用INSERT值: excluded.column_name

```sql
INSERT INTO users(id, name)
VALUES(1, 'Alice')
ON CONFLICT(id) DO UPDATE SET
    name = excluded.name;  -- excluded.name = 'Alice'
```

### Q4: 性能考虑？

**A**:
- 确保冲突目标列有索引
- DO UPDATE比REPLACE快（不删除行）
- 批量操作使用事务
- 避免复杂的WHERE条件

---

## 延伸阅读

- [查询优化器成本估算算法详解.md](./查询优化器成本估算算法详解.md) - Upsert优化
- [表达式求值器与聚合函数完全解析.md](./表达式求值器与聚合函数完全解析.md) - Excluded表达式
- [触发器系统实现完全解析.md](./触发器系统实现完全解析.md) - Upsert触发器

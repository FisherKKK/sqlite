# CTE递归查询实现完全解析

> 深入理解SQLite的CTE（WITH子句）和递归查询的底层实现机制

---

## 目录

1. [CTE概述](#cte概述)
2. [CTE数据结构](#cte数据结构)
3. [CTE解析与编译](#cte解析与编译)
4. [递归查询实现](#递归查询实现)
5. [递归执行算法](#递归执行算法)
6. [CTE优化策略](#cte优化策略)
7. [常见递归查询模式](#常见递归查询模式)
8. [源码位置参考](#源码位置参考)

---

## CTE概述

### 什么是CTE

公用表表达式（Common Table Expression，CTE）是SQL标准中的一种临时命名结果集，使用WITH子句定义。CTE分为两种类型：

```
┌──────────────────────────────────────────────────────────────┐
│                    CTE类型分类                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. 非递归CTE (Non-Recursive CTE)                            │
│     WITH cte_name AS (SELECT ...)                            │
│     SELECT * FROM cte_name;                                  │
│     └─ 等价于子查询，可读性更好                                │
│                                                              │
│  2. 递归CTE (Recursive CTE)                                  │
│     WITH RECURSIVE cte_name AS (                             │
│         initial_query                                       │
│         UNION [ALL]                                         │
│         recursive_query referencing cte_name                │
│     )                                                       │
│     SELECT * FROM cte_name;                                 │
│     └─ 支持图遍历、层次查询等                                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### SQLite CTE特点

**源码位置：src/with.c**

```sql
-- 基本CTE示例
WITH dept_counts AS (
    SELECT department, COUNT(*) AS cnt
    FROM employees
    GROUP BY department
)
SELECT * FROM dept_counts WHERE cnt > 10;

-- 递归CTE示例（层次查询）
WITH RECURSIVE employee_tree AS (
    -- 初始查询：根节点
    SELECT id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 递归查询：子节点
    SELECT e.id, e.name, e.manager_id, t.level + 1
    FROM employees e
    JOIN employee_tree t ON e.manager_id = t.id
)
SELECT * FROM employee_tree ORDER BY level, name;
```

**核心特性**：
- 支持非递归和递归CTE
- 递归深度限制（防止无限递归）
- UNION与UNION ALL语义
- 多CTE定义
- CTE结果可多次引用

---

## CTE数据结构

### With结构（源码位置：src/with.c）

```c
/*
** CTE相关数据结构
** 源码位置: src/with.c:100+
*/

/* CTE定义 */
typedef struct With With;
struct With {
    int nCte;                /* CTE数量 */
    WithClause *a;           /* CTE数组 */
};

/* 单个CTE子句 */
typedef struct WithClause WithClause;
struct WithClause {
    char *zName;             /* CTE名称 */
    ExprList *pCols;         /* 显式列名（可选） */
    Select *pSelect;         /* CTE的SELECT语句 */
    char *zErr;              /* 错误消息 */
};

/* CTE游标状态（递归查询使用） */
typedef struct Cte Cte;
struct Cte {
    char *zName;             /* CTE名称 */
    Select *pSelect;         /* CTE定义 */
    int iCur;                /* 当前游标索引 */
    int eM10d;               /* 修饰符 */
    u8 zCteErr;              /* 错误代码 */
    Table *pDef;             /* CTE表定义 */
};

/*
** CTE执行状态
** 源码位置: src/with.c:200+
*/
typedef struct CteUse CteUse;
struct CteUse {
    Table *pDef;             /* CTE表定义 */
    int iCur;                /* 游标索引 */
    int addr;                /* VDBE代码地址 */
    CteUse *pPrior;          /* 前一个CTE使用 */
};
```

### 递归查询的内存结构

```
┌──────────────────────────────────────────────────────────────┐
│                  递归CTE内存结构示例                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  SQL: WITH RECURSIVE ancestors AS (                          │
│          SELECT id, parent_id, name FROM persons WHERE id=1  │
│          UNION ALL                                          │
│          SELECT p.id, p.parent_id, p.name                    │
│          FROM persons p, ancestors a                         │
│          WHERE p.parent_id = a.id                            │
│      )                                                       │
│      SELECT * FROM ancestors;                                │
│                                                              │
│  内存结构:                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ With (CTE上下文)                                      │   │
│  │  ├─ nCte: 1                                          │   │
│  │  └─ a[0]: WithClause                                 │   │
│  │      ├─ zName: "ancestors"                           │   │
│  │      ├─ pSelect: (SELECT ...) UNION ALL (SELECT ...) │   │
│  │      └─ pCols: NULL                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  VDBE执行:                                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 阶段1: 初始查询 (Initial Query)                        │   │
│  │   - 执行 SELECT id, parent_id, name FROM persons...  │   │
│  │   - 结果写入临时表T1                                  │   │
│  │   - 记录行数: 1                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                    ↓                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 阶段2: 递归查询 (Recursive Query)                      │   │
│  │   - 从T1读取行                                       │   │
│  │   - 执行 p.persons WHERE p.parent_id = a.id          │   │
│  │   - 新结果写入T2                                     │   │
│  │   - 重复直到没有新行                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                    ↓                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 阶段3: 合并结果                                        │   │
│  │   - T1 UNION ALL T2                                  │   │
│  │   - 返回最终结果集                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## CTE解析与编译

### WITH子句解析

**源码位置：src/parse.y**

```c
/*
** WITH子句语法规则
** 源码位置: src/parse.y:800+
*/

%type with {With*}
%type cte {WithClause}

// WITH子句规则
with(A) ::= WITH wqlist(W). { A = W; }
with(A) ::= WITH RECURSIVE wqlist(W). { A = W; }

// CTE列表
wqlist(A) ::= nm(X) eidlist_opt(Y) AS LP select(Z) RP. {
    A = sqlite3WithAdd(pParse, 0, &X, Y, Z);
}
wqlist(A) ::= wqlist(W) nm(X) eidlist_opt(Y) AS LP select(Z) RP. {
    A = sqlite3WithAdd(pParse, W, &X, Y, Z);
}

/*
** 添加CTE到WITH上下文
** 源码位置: src/with.c:300+
*/
With *sqlite3WithAdd(
    Parse *pParse,
    With *pWith,
    Token *pName,
    IdList *pArgs,
    Select *pSelect
){
    WithClause *pNew;

    /* 分配With结构（如果不存在） */
    if( pWith==0 ){
        pWith = sqlite3DbMallocZero(pParse->db, sizeof(With));
    }

    /* 扩展CTE数组 */
    pWith->a = sqlite3DbRealloc(pParse->db, pWith->a,
                               (pWith->nCte+1)*sizeof(WithClause));

    /* 填充CTE信息 */
    pNew = &pWith->a[pWith->nCte];
    pNew->zName = sqlite3NameFromToken(pParse->db, pName);
    pNew->pCols = pArgs;
    pNew->pSelect = pSelect;

    /* 标记SELECT为CTE定义 */
    pSelect->selFlags |= SF_Recursive;

    pWith->nCte++;
    return pWith;
}
```

### CTE名称解析

**源码位置：src/resolve.c**

```c
/*
** 解析CTE名称引用
** 源码位置: src/resolve.c:1000+
*/
static int resolveCteName(
    Parse *pParse,
    const char *zName,
    Select *pSelect
){
    With *pWith;
    int i;

    /* 查找WITH上下文 */
    pWith = pParse->pWith;
    if( pWith==0 ) return SQLITE_OK;

    /* 遍历CTE定义 */
    for(i=0; i<pWith->nCte; i++){
        WithClause *pCte = &pWith->a[i];

        /* 找到匹配的CTE */
        if( sqlite3StrICmp(pCte->zName, zName)==0 ){
            /* 标记为CTE引用 */
            return SQLITE_OK;
        }
    }

    return SQLITE_ERROR;
}
```

---

## 递归查询实现

### 递归CTE的结构

```
┌──────────────────────────────────────────────────────────────┐
│              递归CTE的结构要求                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  WITH RECURSIVE cte_name AS (                                │
│      -- 1. 初始查询（非递归部分）                              │
│      SELECT ... FROM table WHERE ...                        │
│                                                              │
│      UNION [ALL]                                            │
│                                                              │
│      -- 2. 递归查询（引用cte_name）                           │
│      SELECT ... FROM table, cte_name WHERE ...              │
│  )                                                           │
│  SELECT * FROM cte_name;                                     │
│                                                              │
│  关键规则:                                                    │
│  1. 初始查询和递归查询列数必须相同                             │
│  2. 递归查询必须引用CTE名称                                   │
│  3. UNION ALL允许重复，UNION去重                              │
│  4. 默认递归深度限制（防止无限循环）                            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 递归查询编译

**源码位置：src/with.c:400+**

```c
/*
** 编译递归CTE
** 源码位置: src/with.c:400+
*/
void sqlite3WithPush(
    Parse *pParse,
    With *pWith,
    u8 isRecursive
){
    assert( pParse->pWith==0 || pParse->pWith!=pWith );

    /* 压入新的WITH上下文 */
    pWith->pOuter = pParse->pWith;
    pParse->pWith = pWith;

    if( isRecursive ){
        /* 递归CTE需要特殊处理 */
        pWith->bRecursive = 1;
    }
}

/*
** 生成递归CTE的VDBE代码
** 源码位置: src/with.c:600+
*/
int sqlite3CteFinish(
    Parse *pParse,
    With *pWith,
    Select *pSelect
){
    Select *pLeft;     /* 初始查询 */
    Select *pRight;    /* 递归查询 */
    int regCurrent;    /* 当前寄存器 */
    int addrLoop;      /* 循环地址 */

    /* 分解UNION [ALL] */
    assert( pSelect->pPrior!=0 );
    pLeft = pSelect;
    pRight = pSelect->pPrior;

    /* 生成临时表 */
    sqlite3VdbeAddOp4(pParse->pVdbe, OP_OpenEphemeral,
                     regCurrent, pSelect->pEList->nExpr, 0,
                     0, P4_KEYINFO_HANDOFF);

    /* 阶段1: 执行初始查询 */
    sqlite3Select(pParse, pLeft, SRT_DistTable, regCurrent);

    /* 阶段2: 递归查询循环 */
    addrLoop = sqlite3VdbeMakeLabel(pParse);
    sqlite3VdbeGoto(pParse->pVdbe, addrLoop);

    /* 从临时表读取一行 */
    sqlite3VdbeAddOp3(pParse->pVdbe, OP_RowData, regCurrent, 0, 0);
    sqlite3VdbeAddOp1(pParse->pVdbe, OP_NotNull, addrLoop);

    /* 执行递归查询 */
    sqlite3Select(pParse, pRight, SRT_Union, regCurrent);

    /* 标签: 循环点 */
    sqlite3VdbeResolveLabel(pParse->pVdbe, addrLoop);

    return SQLITE_OK;
}
```

---

## 递归执行算法

### SQLite的递归执行策略

```
┌──────────────────────────────────────────────────────────────┐
│            SQLite递归CTE执行算法（迭代法）                      │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  输入: 初始查询I, 递归查询R                                     │
│  输出: 结果集T                                                │
│                                                              │
│  1. 执行初始查询I                                            │
│     T1 = I()                                                 │
│     T = T1                                                   │
│                                                              │
│  2. 递归循环                                                 │
│     WHILE TRUE:                                              │
│         T_new = R(T_last)  -- 使用上一次结果作为输入          │
│         IF T_new IS EMPTY:                                  │
│             BREAK                                           │
│         T = T UNION ALL T_new                                │
│         T_last = T_new                                       │
│                                                              │
│  3. 返回T                                                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 递归查询VDBE代码生成

**源码位置：src/select.c**

```c
/*
** 生成递归查询的VDBE代码
** 源码位置: src/select.c:2000+
*/
static int generateWithRecursiveQuery(
    Parse *pParse,
    Select *p,
    int iDest
){
    int regQueue;         /* 队列表寄存器 */
    int regCurrent;       /* 当前行寄存器 */
    int addrTop;          /* 循环顶部标签 */
    int addrCont;         /* 循环继续标签 */
    int addrBreak;        /* 循环退出标签 */
    Select *pSetup;       /* 初始查询 */
    Select *pRecursive;   /* 递归查询 */

    /* 分离初始查询和递归查询 */
    pSetup = p;
    pRecursive = p->pPrior;

    /* 分配寄存器 */
    regQueue = pParse->nMem + 1;
    pParse->nMem += p->pEList->nExpr;
    regCurrent = pParse->nMem + 1;
    pParse->nMem += p->pEList->nExpr;

    /* 1. 打开队列（临时表） */
    sqlite3VdbeAddOp2(pParse->pVdbe, OP_OpenEphemeral, regQueue,
                     p->pEList->nExpr);

    /* 2. 执行初始查询，将结果放入队列 */
    sqlite3Select(pParse, pSetup, SRT_Queue, regQueue);

    /* 3. 递归循环开始 */
    addrTop = sqlite3VdbeCurrentAddr(pParse->pVdbe);
    addrCont = sqlite3VdbeMakeLabel(pParse);

    /* 4. 从队列中取出一行 */
    sqlite3VdbeAddOp3(pParse->pVdbe, OP_Rowid, regQueue, regCurrent, 0);
    sqlite3VdbeAddOp3(pParse->pVdbe, OP_Column, regQueue,
                     p->pEList->nExpr, regCurrent);

    /* 5. 输出当前行 */
    selectInnerLoop(pParse, p, -1, &dest, addrCont, addrBreak);

    /* 6. 执行递归查询 */
    sqlite3Select(pParse, pRecursive, SRT_Queue, regQueue);

    /* 7. 循环回到顶部 */
    sqlite3VdbeGoto(pParse->pVdbe, addrTop);
    sqlite3VdbeResolveLabel(pParse->pVdbe, addrCont);

    /* 8. 退出标签 */
    addrBreak = sqlite3VdbeMakeLabel(pParse);
    sqlite3VdbeResolveLabel(pParse->pVdbe, addrBreak);

    return SQLITE_OK;
}
```

### UNION vs UNION ALL

```sql
-- UNION ALL（不去重，更快）
WITH RECURSIVE numbers AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 10
)
SELECT * FROM numbers;
-- 结果: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10

-- UNION（去重）
WITH RECURSIVE graph AS (
    SELECT 1 AS src, 2 AS dst
    UNION
    SELECT dst, src FROM graph
)
SELECT * FROM graph;
-- 结果: (1,2), (2,1) 但去重后只有 (1,2)
```

**实现区别**：

```c
/*
** UNION ALL vs UNION在递归CTE中的实现
** 源码位置: src/select.c:2100+
*/

/* UNION ALL: 直接追加 */
if( p->op==TK_ALL ){
    /* 直接追加到队列，无需去重检查 */
    sqlite3VdbeAddOp3(pParse->pVdbe, OP_IdxInsert,
                     regQueue, regRec, 0);
}
/* UNION: 去重 */
else {
    /* 检查是否已存在 */
    sqlite3VdbeAddOp4Int(pParse->pVdbe, OP_Found, regQueue,
                        addrSkip, regRec, 0);

    /* 不存在才插入 */
    sqlite3VdbeAddOp3(pParse->pVdbe, OP_IdxInsert,
                     regQueue, regRec, 0);
}
```

---

## CTE优化策略

### 优化1: 避免重复计算

```sql
-- 不好: CTE被多次引用，每次都重新计算
WITH expensive_cte AS (
    SELECT *, complex_calculation(*) AS value
    FROM large_table
    WHERE complex_condition
)
SELECT a.value FROM expensive_cte a
UNION ALL
SELECT b.value FROM expensive_cte b;

-- 更好: 只引用一次
WITH expensive_cte AS (
    SELECT *, complex_calculation(*) AS value
    FROM large_table
    WHERE complex_condition
)
SELECT value FROM expensive_cte;
```

### 优化2: 递归深度限制

```sql
-- 设置递归深度限制
PRAGMA recursive_triggers = ON;  -- 启用递归触发器
-- SQLite递归CTE默认限制为防止无限递归

-- 手动限制递归深度
WITH RECURSIVE ancestors(id, parent_id, name, depth) AS (
    SELECT id, parent_id, name, 0 AS depth
    FROM persons
    WHERE id = 1

    UNION ALL

    SELECT p.id, p.parent_id, p.name, a.depth + 1
    FROM persons p
    JOIN ancestors a ON p.parent_id = a.id
    WHERE a.depth < 10  -- 限制递归深度
)
SELECT * FROM ancestors;
```

### 优化3: 使用索引加速递归

```sql
-- 创建合适的索引
CREATE TABLE employees(
    id INTEGER PRIMARY KEY,
    name TEXT,
    manager_id INTEGER
);

-- 为递归连接创建索引
CREATE INDEX idx_manager ON employees(manager_id);

-- 递归查询会使用此索引
WITH RECURSIVE subordinates AS (
    SELECT id, name, manager_id
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT e.id, e.name, e.manager_id
    FROM employees e
    JOIN subordinates s ON e.manager_id = s.id
)
SELECT * FROM subordinates;
```

### 优化4: 物化CTE结果

```sql
-- 对于复杂CTE，可以物化到临时表
WITH complex_cte AS (
    SELECT ... FROM ... WHERE ...
)
-- 物化到临时表
CREATE TEMP TABLE cte_result AS
SELECT * FROM complex_cte;

-- 多次使用临时表
SELECT * FROM cte_result WHERE condition1;
SELECT * FROM cte_result WHERE condition2;
```

---

## 常见递归查询模式

### 模式1: 层次查询（树遍历）

```sql
-- 组织结构树
WITH RECURSIVE org_tree AS (
    -- 根节点
    SELECT id, name, manager_id, 1 AS level,
           CAST(name AS TEXT) AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 子节点
    SELECT e.id, e.name, e.manager_id, t.level + 1,
           t.path || ' > ' || e.name
    FROM employees e
    JOIN org_tree t ON e.manager_id = t.id
)
SELECT * FROM org_tree ORDER BY level, name;
```

### 模式2: 图遍历

```sql
-- 社交网络关系图
CREATE TABLE friendships(user1 INTEGER, user2 INTEGER);

WITH RECURSIVE friends_network(start_user, end_user, distance) AS (
    -- 初始节点
    SELECT user1, user2, 1
    FROM friendships
    WHERE user1 = 1

    UNION ALL

    -- 递归查找朋友的朋友
    SELECT f.start_user, f.user2, n.distance + 1
    FROM friendships f
    JOIN friends_network n ON f.user1 = n.end_user
    WHERE n.distance < 3  -- 限制深度
)
SELECT DISTINCT end_user, MIN(distance) AS min_distance
FROM friends_network
GROUP BY end_user;
```

### 模式3: 数值序列生成

```sql
-- 生成连续数字序列
WITH RECURSIVE numbers(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 100
)
SELECT n FROM numbers;

-- 生成日期序列
WITH RECURSIVE dates(date) AS (
    SELECT DATE('now', 'start of year')
    UNION ALL
    SELECT DATE(date, '+1 day')
    FROM dates
    WHERE date < DATE('now', 'start of year', '+1 year')
)
SELECT * FROM dates;
```

### 模式4: 路径查找

```sql
-- 地图路径查找
CREATE TABLE roads(from_city TEXT, to_city TEXT, distance INTEGER);

WITH RECURSIVE paths(from_city, to_city, total_distance, path) AS (
    -- 起始城市
    SELECT from_city, to_city, distance,
           CAST(from_city || ' -> ' || to_city AS TEXT)
    FROM roads
    WHERE from_city = 'Beijing'

    UNION ALL

    -- 递归查找
    SELECT p.from_city, r.to_city,
           p.total_distance + r.distance,
           p.path || ' -> ' || r.to_city
    FROM roads r
    JOIN paths p ON r.from_city = p.to_city
    WHERE p.total_distance + r.distance < 1000  -- 距离限制
       AND INSTR(p.path, r.to_city) = 0         -- 避免环路
)
SELECT * FROM paths
WHERE to_city = 'Shanghai'
ORDER BY total_distance
LIMIT 1;
```

### 模式5: 字符串分割

```sql
-- 分割逗号分隔的字符串
WITH RECURSIVE split(id, word, rest) AS (
    SELECT
        0,
        '',
        'apple,banana,cherry,date'
    UNION ALL
    SELECT
        id + 1,
        SUBSTR(rest, 1, INSTR(rest || ',', ',') - 1),
        SUBSTR(rest, INSTR(rest || ',', ',') + 1)
    FROM split
    WHERE rest != ''
)
SELECT id, word
FROM split
WHERE word != '';
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| src/with.c | CTE实现 | 所有CTE相关 |
| src/select.c | SELECT处理 | CTE代码生成 |
| src/parse.y | 语法分析 | WITH规则 |
| src/resolve.c | 名称解析 | CTE名称解析 |
| src/where.c | WHERE处理 | CTE引用处理 |

### 关键函数参考

```
src/with.c:
├─ sqlite3WithAdd()              - 添加CTE定义
├─ sqlite3WithPush()             - 压入WITH上下文
├─ sqlite3WithPop()              - 弹出WITH上下文
├─ sqlite3CteFinish()            - 完成CTE编译
├─ sqlite3CteNew()               - 创建新CTE
├─ sqlite3CteDelete()            - 删除CTE
└─ sqlite3CteExpr()              - CTE表达式

src/select.c:
├─ generateWithRecursiveQuery()  - 生成递归查询代码
├─ selectInnerLoop()             - 内层循环
└─ multiSelect()                 - 多SELECT处理
```

---

## 实战案例

### 案例1: 费波纳契数列

```sql
-- 生成费波纳契数列
WITH RECURSIVE fib(n, fib_n, next_fib) AS (
    SELECT 1, 0, 1
    UNION ALL
    SELECT n + 1, next_fib, fib_n + next_fib
    FROM fib
    WHERE n < 20
)
SELECT n, fib_n
FROM fib;
```

### 案例2: 权限继承

```sql
-- 角色权限继承
CREATE TABLE roles(
    id INTEGER PRIMARY KEY,
    name TEXT,
    parent_id INTEGER
);

CREATE TABLE permissions(
    role_id INTEGER,
    resource TEXT,
    permission TEXT
);

WITH RECURSIVE role_hierarchy(role_id, level) AS (
    SELECT id, 0 FROM roles WHERE name = 'admin'
    UNION ALL
    SELECT r.id, h.level + 1
    FROM roles r
    JOIN role_hierarchy h ON r.parent_id = h.role_id
    WHERE h.level < 10
)
SELECT DISTINCT h.role_id, p.resource, p.permission
FROM role_hierarchy h
JOIN permissions p ON p.role_id = h.role_id;
```

### 案例3: 数据修复

```sql
-- 修复层级数据中的parent_id循环
CREATE TABLE items(id INTEGER PRIMARY KEY, parent_id INTEGER);

-- 检测循环
WITH RECURSIVE ancestors(id, parent_id, path) AS (
    SELECT id, parent_id, CAST(id AS TEXT)
    FROM items
    WHERE parent_id IS NOT NULL

    UNION ALL

    SELECT i.id, i.parent_id, a.path || ',' || i.id
    FROM items i
    JOIN ancestors a ON i.id = a.parent_id
)
SELECT id, parent_id, path
FROM ancestors
WHERE ',' || path || ',' LIKE '%,' || id || ',%';
```

---

## 常见问题与最佳实践

### Q1: CTE vs 子查询？

**A**: CTE优势：
- 可读性更好
- 可以多次引用
- 支持递归
- 逻辑更清晰

```sql
-- 子查询（难以阅读）
SELECT * FROM (
    SELECT department, COUNT(*) AS cnt
    FROM employees
    GROUP BY department
) WHERE cnt > 10;

-- CTE（清晰易读）
WITH dept_counts AS (
    SELECT department, COUNT(*) AS cnt
    FROM employees
    GROUP BY department
)
SELECT * FROM dept_counts WHERE cnt > 10;
```

### Q2: 递归深度限制是多少？

**A**:
- 默认无限，但受`sqlite3_limit(SQLITE_LIMIT_EXPR_DEPTH)`限制
- 应用层应手动限制深度
- 使用`WHERE depth < N`条件

### Q3: 如何优化递归CTE？

**A**:
1. 添加索引（连接列）
2. 限制递归深度
3. 使用UNION ALL（避免去重开销）
4. 在递归条件中尽早过滤

---

## 延伸阅读

- [查询规划器内部机制完全解析.md](./查询规划器内部机制完全解析.md) - CTE优化
- [VDBE代码生成算法详解.md](./VDBE代码生成算法详解.md) - 代码生成
- [表达式求值器与聚合函数完全解析.md](./表达式求值器与聚合函数完全解析.md) - 表达式处理

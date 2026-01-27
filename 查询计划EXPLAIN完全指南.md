# 查询计划EXPLAIN完全指南

> 🔍 SQLite查询计划分析与优化完全指南

---

## 📖 目录

- [EXPLAIN基础](#explain基础)
- [EXPLAIN输出解读](#explain输出解读)
- [EXPLAIN QUERY PLAN](#explain-query-plan)
- [优化技巧](#优化技巧)
- [案例分析](#案例分析)
- [统计分析](#统计分析)

---

## EXPLAIN基础

### 什么是EXPLAIN

**源码**: `src/build.c`, `src/vdbe.c`

```
┌─────────────────────────────────────────────────────────┐
│  EXPLAIN的作用                                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. EXPLAIN                                              │
│     - 显示VDBE字节码                                     │
│     - 查看编译后的SQL如何执行                            │
│     - 理解SQL执行细节                                   │
│                                                          │
│  2. EXPLAIN QUERY PLAN                                  │
│     - 显示查询计划                                      │
│     - 查看使用的索引                                     │
│     - 理解JOIN策略                                      │
│     - 优化查询性能                                      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 使用方法

```sql
-- ========== 基础用法 ==========

-- 查看字节码
EXPLAIN SELECT * FROM users WHERE id = 1;

-- 查看查询计划
EXPLAIN QUERY PLAN SELECT * FROM users WHERE id = 1;

-- 等价简写
EXPLAIN QPLAN SELECT * FROM users WHERE id = 1;

-- ========== 详细选项 ==========

-- EXPLAIN QUERY PLAN的详细模式
-- 0x01: FULL（详细）
-- 0x02: VERBOSE（输出所有细节）

-- 开启详细模式
PRAGMA explain_query_plan_detail = ON;

-- 使用详细模式
EXPLAIN QUERY PLAN SELECT * FROM users WHERE id = 1;
```

---

## EXPLAIN输出解读

### 字节码输出

**源码**: `src/vdbe.c:1000-2000`

```sql
-- ========== 示例查询 ==========

EXPLAIN SELECT name, age FROM users WHERE age > 25;

-- ========== 输出 ==========

addr  opcode        p1    p2    p3    p4             p5  comment
----  ------------  ----  ----  ----  -------------  --  -------------
0     Init          0     0     0     0                 0  Start at 0
1     Null          0     2     0     0                 0  r[2]=NULL
2     Integer       25    1     0     0                 0  r[1]=25
3     OpenRead      0     2     0     0                 0  root=2
4     Rewind        0     12    0     0                 0
5       Column       0     2     0     0                 0  r[2]=users.age
6       Ge           1     2     3     0                 0  if r[1]>=r[2] goto 8
7       Next         0     11    0     0                 0
8       Column       0     1     0     0                 0  r[3]=users.name
9       Column       0     2     0     0                 0  r[4]=users.age
10      ResultRow    3     4     0     0                 0  output=r[3..4]
11    Goto          0     4     0     0                 0
12    Halt          0     0     0     0                 0

-- ========== 操作码说明 ==========

-- Init: 初始化
-- Null: 设置NULL值
-- Integer: 加载整数常量
-- OpenRead: 打开表/索引游标
-- Rewind: 定位到第一条记录
-- Column: 读取列值
-- Ge: 大于等于比较
-- Next: 移动到下一条记录
-- ResultRow: 输出结果行
-- Goto: 无条件跳转
-- Halt: 停止执行
```

### 常见操作码

```sql
-- ========== 控制流操作码 ==========

-- Goto: 跳转
EXPLAIN SELECT * FROM (SELECT 1);

-- 输出：
addr  opcode        p1    p2    p3
----  ------------  ----  ----  ----
0     Init          0     0     0
1     Goto          0     4     0
2     Integer       1     1     0
3     ResultRow     1     1     0
4     Halt          0     0     0

-- If: 条件跳转
EXPLAIN SELECT CASE WHEN 1>0 THEN 'yes' ELSE 'no' END;

-- ========== 读取操作码 ==========

-- OpenRead: 打开表
-- OpenWrite: 打开表（写模式）
-- Rewind: 定位到首条记录
-- Next: 下一条记录
-- Prev: 上一条记录
-- Last: 定位到最后一条记录

-- ========== 列操作码 ==========

-- Column: 读取列
-- Rowid: 读取ROWID
-- NotExists: 检查记录不存在

-- ========== 写入操作码 ==========

-- NewRowid: 生成新ROWID
-- Insert: 插入记录
-- InsertInt: 插入整数
-- Delete: 删除记录

-- ========== 事务操作码 ==========

-- Transaction: 开始事务
-- ReadCookie: 读取Cookie
-- WriteCookie: 写入Cookie
-- VerifyCookie: 验证Cookie
```

---

## EXPLAIN QUERY PLAN

### 基础输出

**源码**: `src/where.c`, `src/select.c`

```sql
-- ========== 简单查询 ==========

EXPLAIN QUERY PLAN SELECT * FROM users WHERE id = 1;

-- 输出：
-- SCAN TABLE users USING INDEX sqlite_autoindex_users_1 (id=?)

-- ========== 全表扫描 ==========

EXPLAIN QUERY PLAN SELECT * FROM users;

-- 输出：
-- SCAN TABLE users

-- ========== 索引扫描 ==========

-- 创建索引
CREATE INDEX idx_users_age ON users(age);

-- 使用索引
EXPLAIN QUERY PLAN SELECT * FROM users WHERE age > 25;

-- 输出：
-- SEARCH TABLE users USING INDEX idx_users_age (age>?)

-- ========== 覆盖索引 ==========

-- 创建覆盖索引
CREATE INDEX idx_users_name_age ON users(name, age);

-- 查询只使用索引列
EXPLAIN QUERY PLAN SELECT name, age FROM users WHERE age > 25;

-- 输出：
-- SEARCH TABLE users USING COVERING INDEX idx_users_name_age (age>?)
```

### JOIN查询计划

```sql
-- ========== INNER JOIN ==========

EXPLAIN QUERY PLAN
SELECT *
FROM orders
JOIN customers ON orders.customer_id = customers.id;

-- 输出：
-- SCAN TABLE orders (~100000 rows)
-- SEARCH TABLE customers USING AUTOMATIC COVERING INDEX (id=?) (~10 rows)

-- ========== LEFT JOIN ==========

EXPLAIN QUERY PLAN
SELECT *
FROM customers
LEFT JOIN orders ON customers.id = orders.customer_id;

-- 输出：
-- SCAN TABLE customers (~100 rows)
-- SEARCH TABLE orders USING AUTOMATIC INDEX (customer_id=?) (~100000 rows)

-- ========== 三个表JOIN ==========

EXPLAIN QUERY PLAN
SELECT *
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN products p ON o.product_id = p.id;

-- 输出：
-- SCAN TABLE orders (~100000 rows)
-- SEARCH TABLE customers USING AUTOMATIC COVERING INDEX (id=?) (~10 rows)
-- SEARCH TABLE products USING AUTOMATIC COVERING INDEX (id=?) (~100 rows)
```

### 子查询计划

```sql
-- ========== 相关子查询 ==========

EXPLAIN QUERY PLAN
SELECT name,
  (SELECT COUNT(*) FROM orders WHERE customer_id = customers.id)
FROM customers;

-- 输出：
-- SCAN TABLE customers (~100 rows)
-- CORRELATED SCALAR SUBQUERY #1 (~100000 rows)
--   SCAN TABLE orders (~100000 rows)

-- ========== 子查询扁平化 ==========

EXPLAIN QUERY PLAN
SELECT * FROM customers
WHERE id IN (SELECT customer_id FROM orders);

-- 输出（子查询被扁平化）：
-- SEARCH TABLE customers USING AUTOMATIC COVERING INDEX (id=?) (~10 rows)
-- SEARCH TABLE orders USING AUTOMATIC INDEX (customer_id=?) (~100000 rows)

-- ========== NOT EXISTS ==========

EXPLAIN QUERY PLAN
SELECT *
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.id
);

-- 输出：
-- SCAN TABLE customers (~100 rows)
-- CORRELATED SCALAR SUBQUERY #1
--   SCAN TABLE orders (~100000 rows)
```

---

## 优化技巧

### 避免全表扫描

```sql
-- ========== 问题：全表扫描 ==========

EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE customer_id = 100;

-- 输出：
-- SCAN TABLE orders (~100000 rows)  -- 全表扫描！

-- ========== 解决方案：创建索引 ==========

CREATE INDEX idx_orders_customer_id ON orders(customer_id);

EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE customer_id = 100;

-- 输出：
-- SEARCH TABLE orders USING INDEX idx_orders_customer_id (customer_id=?) (~10 rows)

-- 性能提升：从O(n)到O(log n)
```

### 使用覆盖索引

```sql
-- ========== 问题：索引后回表 ==========

-- 索引只有customer_id
CREATE INDEX idx_orders_customer_id ON orders(customer_id);

EXPLAIN QUERY PLAN
SELECT customer_id, total, date FROM orders WHERE customer_id = 100;

-- 输出：
-- SEARCH TABLE orders USING INDEX idx_orders_customer_id (customer_id=?)
-- 然后需要回表读取其他列

-- ========== 解决方案：覆盖索引 ==========

-- 包含所有查询列
CREATE INDEX idx_orders_covering ON orders(customer_id, total, date);

EXPLAIN QUERY PLAN
SELECT customer_id, total, date FROM orders WHERE customer_id = 100;

-- 输出：
-- SEARCH TABLE orders USING COVERING INDEX idx_orders_covering (customer_id=?)

-- 不需要回表！
```

### JOIN顺序优化

```sql
-- ========== 问题：JOIN顺序不当 ==========

EXPLAIN QUERY PLAN
SELECT *
FROM table_a a
JOIN table_b b ON a.b_id = b.id
JOIN table_c c ON b.c_id = c.id;

-- 输出：
-- SCAN TABLE table_a (~10000 rows)
-- SEARCH TABLE table_b USING AUTOMATIC INDEX (id=?) (~1000 rows)
-- SEARCH TABLE table_c USING AUTOMATIC INDEX (id=?) (~100 rows)

-- ========== 优化：调整JOIN顺序 ==========

-- 如果table_c最小，应该从它开始
-- 使用CROSS JOIN强制顺序
SELECT *
FROM table_c c
CROSS JOIN table_b b ON b.c_id = c.id
CROSS JOIN table_a a ON a.b_id = b.id;

-- 或者使用STATISTICS
ANALYZE;
UPDATE sqlite_stat1 SET stat = ...

-- SQLite会自动优化JOIN顺序
```

### 使用ANALYZE

```sql
-- ========== 收集统计信息 ==========

-- 执行ANALYZE
ANALYZE;

-- 查看统计信息
SELECT * FROM sqlite_stat1;

-- 输出：
-- tbl             idx             stat
-- ------------------------------  -------------------
-- orders          idx_customer_id  1000 500
-- customers       pk_id           100 100

-- ========== 统计信息的作用 ==========

-- 有了统计信息后，SQLite可以：
-- 1. 更准确地估算查询成本
-- 2. 选择更好的索引
-- 3. 优化JOIN顺序

-- 示例：
-- 两个索引可选
CREATE INDEX idx1 ON orders(customer_id);
CREATE INDEX idx2 ON orders(customer_id, date);

-- 哪个更好？
-- 如果知道WHERE customer_id = 100只返回10行，idx1就够
-- 如果WHERE customer_id = 100返回1000行，idx2更好
-- ANALYZE提供这些信息
```

---

## 案例分析

### 案例1：慢查询优化

```sql
-- ========== 问题查询 ==========

EXPLAIN QUERY PLAN
SELECT *
FROM orders
WHERE customer_id = 100
  AND total > 1000
  AND date > '2023-01-01';

-- 输出：
-- SCAN TABLE orders (~100000 rows)

-- 执行时间：~500ms

-- ========== 分析 ==========

-- 为什么全表扫描？
-- 因为没有合适的索引

-- ========== 解决方案1：复合索引 ==========

CREATE INDEX idx_orders_compound ON orders(customer_id, total, date);

EXPLAIN QUERY PLAN
SELECT *
FROM orders
WHERE customer_id = 100
  AND total > 1000
  AND date > '2023-01-01';

-- 输出：
-- SEARCH TABLE orders USING INDEX idx_orders_compound
--   (customer_id=? AND total>? AND date>?)

-- 执行时间：~10ms

-- 加速比：50x

-- ========== 解决方案2：部分索引 ==========

-- 如果只有少数大额订单
CREATE INDEX idx_orders_large ON orders(customer_id, date)
WHERE total > 1000;

EXPLAIN QUERY PLAN
SELECT *
FROM orders
WHERE customer_id = 100
  AND total > 1000
  AND date > '2023-01-01';

-- 输出：
-- SEARCH TABLE orders USING INDEX idx_orders_large (customer_id=?, date>?)
--   AND (total>?)

-- 执行时间：~5ms

-- 加速比：100x
```

### 案例2：IN查询优化

```sql
-- ========== 问题：大IN列表 ==========

EXPLAIN QUERY PLAN
SELECT *
FROM orders
WHERE customer_id IN (1, 2, 3, ..., 1000);

-- 输出：
-- SCAN TABLE orders (~100000 rows)
-- 使用IN列表进行全表扫描

-- 执行时间：~200ms

-- ========== 解决方案1：临时表JOIN ==========

-- 创建临时表
CREATE TEMP TABLE target_customers(id INTEGER PRIMARY KEY);
INSERT INTO target_customers VALUES(1);
INSERT INTO target_customers VALUES(2);
-- ... 或者使用SELECT UNION ALL
INSERT INTO target_customers
SELECT id FROM (SELECT 1 UNION ALL SELECT 2 UNION ALL ...);

-- JOIN查询
EXPLAIN QUERY PLAN
SELECT orders.*
FROM orders
JOIN target_customers ON orders.customer_id = target_customers.id;

-- 输出：
-- SCAN TABLE target_customers (~1000 rows)
-- SEARCH TABLE orders USING AUTOMATIC INDEX (customer_id=?) (~10 rows per row)

-- 执行时间：~50ms

-- 加速比：4x

-- ========== 解决方案2：EXISTS ==========

EXPLAIN QUERY PLAN
SELECT *
FROM orders o
WHERE EXISTS (
  SELECT 1 FROM target_customers t WHERE t.id = o.customer_id
);

-- 输出：
-- SCAN TABLE orders (~100000 rows)
-- CORRELATED SCALAR SUBQUERY #1 (~1000 rows)
--   SEARCH TABLE target_customers USING INDEX (?)

-- 执行时间：~100ms

-- 如果orders表很大，IN列表小，第一种方法更好
```

---

## 统计分析

### 查询计划统计

**源码**: `src/where.c:6000-6500`

```sql
-- ========== 启用计划统计 ==========

-- SQLite没有内置的计划统计，但可以估算

-- 方法1：使用EXPLAIN
EXPLAIN SELECT * FROM users WHERE age > 25;

-- 方法2：实际执行并计时
.timer on
SELECT * FROM users WHERE age > 25;
.timer off

-- ========== 估算行数 ==========

-- 使用COUNT
SELECT COUNT(*) FROM users WHERE age > 25;

-- 查看表统计
SELECT
  (SELECT COUNT(*) FROM users) as total_rows,
  (SELECT COUNT(DISTINCT age) FROM users) as unique_ages;

-- ========== 查看索引使用情况 ==========

-- 查看所有索引
PRAGMA index_list(users);

-- 查看索引信息
PRAGMA index_info(idx_users_age);

-- 查看索引统计
SELECT * FROM sqlite_stat1 WHERE tbl = 'users';
```

### 性能监控

```sql
-- ========== 运行时统计 ==========

-- 启用编译时选项
-- SQLITE_ENABLE_STMT_SCANSTATUS

-- 查看扫描统计
SELECT * FROM users WHERE age > 25;

-- 获取统计信息
SELECT
  fullscan_step,
  sort_step,
  autoindex,
  vm_steps
FROM (
  SELECT * FROM sqlite_master
  WHERE name = 'users'
);

-- ========== 自定义统计 ==========

-- 创建统计表
CREATE TABLE query_stats (
  query TEXT,
  scan_count INTEGER,
  result_count INTEGER,
  time_ms INTEGER
);

-- 使用触发器统计
CREATE TRIGGER log_query AFTER SELECT ON users
BEGIN
  INSERT INTO query_stats VALUES (
    sql,
    (SELECT changes()),
    (SELECT total_changes()),
    0
  );
END;
```

---

## 总结

### EXPLAIN指令总结

| 指令 | 用途 | 输出 |
|------|------|------|
| EXPLAIN | 字节码 | 操作码序列 |
| EXPLAIN QUERY PLAN | 查询计划 | 索引使用、JOIN策略 |
| EXPLAIN QPLAN | 查询计划（简写） | 同上 |

### 常见操作码

| 操作码 | 说明 |
|--------|------|
| OpenRead | 打开表/索引 |
| Rewind | 定位首条 |
| Next | 下一条 |
| Column | 读取列 |
| ResultRow | 输出行 |
| Seek | 定位到指定rowid |
| SCopy | 复制值 |

### 优化建议

1. **创建合适的索引**
   - 基于WHERE条件
   - 考虑覆盖索引
   - 复合索引列顺序很重要

2. **使用ANALYZE**
   - 定期收集统计
   - 帮助优化器选择

3. **避免SELECT ***
   - 只查询需要的列
   - 利用覆盖索引

4. **优化JOIN**
   - 小表在前
   - 使用索引JOIN

---

**相关阅读**:
- [查询优化器内部机制完全解析](./查询规划器内部机制完全解析.md)
- [SQL执行全流程追踪](./SQL执行全流程追踪.md)
- [实战性能调优案例集](./实战性能调优案例集.md)

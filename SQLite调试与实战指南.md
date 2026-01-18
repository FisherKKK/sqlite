# SQLite调试与实战指南

> 🔧 掌握调试技巧，深入理解SQLite运行机制

---

## 📖 目录

- [GDB调试技巧](#gdb调试技巧)
- [追踪SQL执行流程](#追踪sql执行流程)
- [内存分析](#内存分析)
- [性能分析工具](#性能分析工具)
- [常见问题排查](#常见问题排查)
- [实战案例](#实战案例)

---

## GDB调试技巧

### 编译调试版本

```bash
cd /home/dev/sqlite

# 清理之前的构建
make clean

# 配置调试版本
./configure --enable-debug CFLAGS='-g -O0 -DSQLITE_DEBUG'

# 编译
make sqlite3

# 验证
file sqlite3
# 应该看到 "not stripped" 表示包含调试符号
```

### GDB基础命令

```bash
# 启动GDB
gdb ./sqlite3

# GDB中的常用命令
(gdb) break main                    # 在main设置断点
(gdb) break sqlite3_exec            # 在函数设置断点
(gdb) break btree.c:1234            # 在文件特定行设置断点
(gdb) run test.db                   # 运行程序

# 执行控制
(gdb) continue (c)                  # 继续执行
(gdb) step (s)                      # 单步进入
(gdb) next (n)                      # 单步跳过
(gdb) finish                        # 执行到当前函数返回

# 查看信息
(gdb) print variable_name (p)       # 打印变量
(gdb) print *pVdbe                  # 打印指针指向的结构
(gdb) print pVdbe->aOp[0]           # 打印数组元素
(gdb) x/10i $pc                     # 查看当前位置的10条指令
(gdb) info locals                   # 查看局部变量
(gdb) info args                     # 查看函数参数
(gdb) backtrace (bt)                # 查看调用栈
(gdb) frame 3 (f 3)                 # 切换到调用栈的第3帧

# 监视点
(gdb) watch variable_name           # 变量改变时中断
(gdb) watch *(int*)0x12345678       # 监视内存地址

# 条件断点
(gdb) break sqlite3VdbeExec if pc==10  # pc==10时才中断
```

---

## 追踪SQL执行流程

### 案例1：追踪SELECT语句

**目标**：理解 `SELECT * FROM users WHERE age > 25` 的完整执行流程

```bash
gdb ./sqlite3

# 设置关键断点
(gdb) break sqlite3_exec           # 入口
(gdb) break sqlite3RunParser       # 解析器
(gdb) break sqlite3Select          # SELECT处理
(gdb) break sqlite3WhereBegin      # WHERE优化
(gdb) break sqlite3VdbeExec        # 执行器

(gdb) run test.db

# 在SQLite shell中执行
sqlite> SELECT * FROM users WHERE age > 25;
```

**完整追踪脚本**：

```gdb
# trace_select.gdb
set pagination off
set logging file trace.log
set logging on

# 1. 解析阶段
break sqlite3RunParser
commands
  silent
  printf "=== PARSER ===\n"
  printf "SQL: %s\n", zSql
  continue
end

# 2. 代码生成阶段
break sqlite3Select
commands
  silent
  printf "=== CODE GENERATION ===\n"
  printf "Table: %s\n", pTabList->a[0].zName
  backtrace 3
  continue
end

# 3. WHERE优化
break whereLoopAddBtree
commands
  silent
  printf "=== WHERE OPTIMIZATION ===\n"
  printf "Table: %s, Indexes: %d\n", pTab->zName, pTab->pIndex != 0
  continue
end

# 4. VDBE执行
break sqlite3VdbeExec
commands
  silent
  printf "=== VDBE EXECUTION ===\n"
  printf "nOp: %d\n", p->nOp
  # 打印前10条指令
  set $i = 0
  while $i < 10 && $i < p->nOp
    printf "%d: %s\n", $i, sqlite3OpcodeName(p->aOp[$i].opcode)
    set $i = $i + 1
  end
  continue
end

run test.db
```

**使用脚本**：

```bash
gdb -x trace_select.gdb ./sqlite3
# 然后在SQLite中执行查询
# 查看trace.log
cat trace.log
```

### 案例2：追踪INSERT语句

**目标**：理解数据如何写入B-tree

```gdb
# trace_insert.gdb

# B-tree插入
break sqlite3BtreeInsert
commands
  silent
  printf "=== BTREE INSERT ===\n"
  printf "Cursor: %p, Key: %lld\n", pCur, pX->nKey
  backtrace 5
  continue
end

# 页面分裂
break balance_nonroot
commands
  silent
  printf "=== PAGE SPLIT ===\n"
  printf "Parent page cells: %d\n", pParent->nCell
  continue
end

# 事务提交
break sqlite3BtreeCommitPhaseOne
commands
  silent
  printf "=== COMMIT PHASE 1 ===\n"
  printf "Transaction started\n"
  continue
end

run test.db
```

### 案例3：单步执行VDBE

**目标**：逐条指令理解VDBE执行

```gdb
# 在VDBE执行循环设置断点
break vdbe.c:1400
commands
  silent
  # 打印当前指令
  set $op = &p->aOp[p->pc]
  printf "[%d] %s p1=%d p2=%d p3=%d p4=%s\n", \
    p->pc, \
    sqlite3OpcodeName($op->opcode), \
    $op->p1, $op->p2, $op->p3, \
    $op->p4.z ? $op->p4.z : "NULL"

  # 打印关键寄存器
  if $op->p1 >= 0 && $op->p1 < p->nMem
    set $mem = &p->aMem[$op->p1]
    printf "  r[%d] = ", $op->p1
    if $mem->flags & 0x0001
      printf "NULL"
    else
      if $mem->flags & 0x0004
        printf "%lld", $mem->u.i
      else
        if $mem->flags & 0x0008
          printf "%f", $mem->u.r
        else
          if $mem->flags & 0x0002
            printf "\"%s\"", $mem->z
          end
        end
      end
    end
    printf "\n"
  end

  # 按回车继续
  continue
end
```

---

## 内存分析

### Valgrind检测内存泄漏

```bash
# 编译时启用调试信息
./configure CFLAGS='-g -O0'
make sqlite3

# 运行Valgrind
valgrind --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --verbose \
         --log-file=valgrind.log \
         ./sqlite3 test.db

# 在SQLite中执行一些操作
sqlite> CREATE TABLE t(x);
sqlite> INSERT INTO t VALUES(1), (2), (3);
sqlite> SELECT * FROM t;
sqlite> .quit

# 查看报告
cat valgrind.log
```

### 内存使用分析

**创建内存追踪工具**：

```c
// mem_trace.c - SQLite内存分配追踪
#include <sqlite3.h>
#include <stdio.h>
#include <stdlib.h>

static int totalAlloc = 0;
static int totalFree = 0;
static int currentUsage = 0;
static int peakUsage = 0;

static void *my_malloc(int size){
  void *p = malloc(size + sizeof(int));
  if( p ){
    *(int*)p = size;
    totalAlloc++;
    currentUsage += size;
    if( currentUsage > peakUsage ){
      peakUsage = currentUsage;
    }
    return ((int*)p) + 1;
  }
  return NULL;
}

static void my_free(void *p){
  if( p ){
    int *pInt = ((int*)p) - 1;
    int size = *pInt;
    totalFree++;
    currentUsage -= size;
    free(pInt);
  }
}

static void *my_realloc(void *p, int newSize){
  void *pNew = my_malloc(newSize);
  if( pNew && p ){
    int *pInt = ((int*)p) - 1;
    int oldSize = *pInt;
    memcpy(pNew, p, oldSize < newSize ? oldSize : newSize);
    my_free(p);
  }
  return pNew;
}

static int my_size(void *p){
  if( p ){
    int *pInt = ((int*)p) - 1;
    return *pInt;
  }
  return 0;
}

static int my_roundup(int n){
  return (n + 7) & ~7;
}

static int my_init(void *p){
  return SQLITE_OK;
}

static void my_shutdown(void *p){
  printf("\n=== Memory Statistics ===\n");
  printf("Total allocations: %d\n", totalAlloc);
  printf("Total frees: %d\n", totalFree);
  printf("Current usage: %d bytes\n", currentUsage);
  printf("Peak usage: %d bytes\n", peakUsage);
  printf("Leaked: %d allocations\n", totalAlloc - totalFree);
}

int main(){
  sqlite3_mem_methods myMem = {
    my_malloc,
    my_free,
    my_realloc,
    my_size,
    my_roundup,
    my_init,
    my_shutdown,
    NULL
  };

  sqlite3_config(SQLITE_CONFIG_MALLOC, &myMem);
  sqlite3_initialize();

  sqlite3 *db;
  sqlite3_open("test.db", &db);

  // 执行一些操作
  sqlite3_exec(db, "CREATE TABLE IF NOT EXISTS t(x)", NULL, NULL, NULL);

  for(int i = 0; i < 1000; i++){
    char sql[100];
    sprintf(sql, "INSERT INTO t VALUES(%d)", i);
    sqlite3_exec(db, sql, NULL, NULL, NULL);
  }

  sqlite3_exec(db, "SELECT * FROM t WHERE x > 500", NULL, NULL, NULL);

  sqlite3_close(db);
  sqlite3_shutdown();

  return 0;
}
```

**编译运行**：

```bash
gcc -o mem_trace mem_trace.c -lsqlite3
./mem_trace
```

---

## 性能分析工具

### 1. EXPLAIN QUERY PLAN

```sql
-- 查看查询计划
EXPLAIN QUERY PLAN
SELECT u.name, COUNT(o.id)
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.age > 25
GROUP BY u.id;

-- 输出示例：
-- QUERY PLAN
-- |--SCAN TABLE users AS u
-- `--SEARCH TABLE orders AS o USING INDEX orders_user_id (user_id=?)
```

### 2. EXPLAIN（字节码）

```sql
-- 查看VDBE字节码
EXPLAIN
SELECT * FROM users WHERE age > 25 LIMIT 10;

-- 输出：完整的VDBE程序
```

### 3. 性能分析脚本

```python
#!/usr/bin/env python3
# perf_analyzer.py - SQLite性能分析工具

import sqlite3
import time
import sys

def analyze_query(db_path, query, iterations=100):
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()

    # 1. 查看查询计划
    print("=== Query Plan ===")
    cursor.execute(f"EXPLAIN QUERY PLAN {query}")
    for row in cursor:
        print(row)

    # 2. 查看字节码长度
    print("\n=== VDBE Program ===")
    cursor.execute(f"EXPLAIN {query}")
    instructions = list(cursor)
    print(f"Total instructions: {len(instructions)}")
    print("First 10 instructions:")
    for i, row in enumerate(instructions[:10]):
        print(f"{row[0]:3d}: {row[1]:15s} {row[2]:3d} {row[3]:3d} {row[4]:3d}")

    # 3. 性能测试
    print(f"\n=== Performance ({iterations} iterations) ===")

    # 预热
    for _ in range(10):
        cursor.execute(query)
        cursor.fetchall()

    # 测试
    start = time.time()
    for _ in range(iterations):
        cursor.execute(query)
        cursor.fetchall()
    elapsed = time.time() - start

    print(f"Total time: {elapsed:.4f}s")
    print(f"Average time: {elapsed/iterations*1000:.4f}ms")
    print(f"Queries per second: {iterations/elapsed:.2f}")

    # 4. 统计信息
    print("\n=== Statistics ===")
    cursor.execute("SELECT * FROM sqlite_stat1")
    for row in cursor:
        print(row)

    conn.close()

if __name__ == "__main__":
    if len(sys.argv) < 3:
        print("Usage: perf_analyzer.py <db_path> <query>")
        sys.exit(1)

    analyze_query(sys.argv[1], sys.argv[2])
```

**使用示例**：

```bash
python3 perf_analyzer.py test.db "SELECT * FROM users WHERE age > 25"
```

### 4. SQLite内置性能追踪

```c
// perf_test.c - 使用SQLite内置性能追踪
#include <sqlite3.h>
#include <stdio.h>

int main(){
  sqlite3 *db;
  sqlite3_open("test.db", &db);

  // 启用详细追踪
  sqlite3_trace_v2(db,
    SQLITE_TRACE_STMT | SQLITE_TRACE_PROFILE,
    [](unsigned type, void *ctx, void *p, void *x) -> int {
      if( type == SQLITE_TRACE_STMT ){
        sqlite3_stmt *stmt = (sqlite3_stmt*)p;
        printf("SQL: %s\n", sqlite3_sql(stmt));
      } else if( type == SQLITE_TRACE_PROFILE ){
        sqlite3_stmt *stmt = (sqlite3_stmt*)p;
        sqlite3_int64 *ns = (sqlite3_int64*)x;
        printf("Time: %lld ns (%.3f ms)\n", *ns, *ns / 1000000.0);
      }
      return 0;
    },
    NULL
  );

  // 执行查询
  sqlite3_exec(db, "SELECT * FROM users WHERE age > 25", NULL, NULL, NULL);

  sqlite3_close(db);
  return 0;
}
```

---

## 常见问题排查

### 1. 查询性能慢

**诊断步骤**：

```sql
-- 1. 检查是否使用了索引
EXPLAIN QUERY PLAN SELECT ...;

-- 如果看到 "SCAN TABLE"（全表扫描）而不是 "SEARCH TABLE USING INDEX"
-- 说明没有使用索引

-- 2. 检查统计信息
SELECT * FROM sqlite_stat1;

-- 如果为空，运行
ANALYZE;

-- 3. 检查索引是否有效
-- 索引 (a, b, c)
SELECT * FROM t WHERE a=1 AND b=2 AND c=3;  -- ✓ 全部使用
SELECT * FROM t WHERE a=1 AND c=3;          -- ✓ 使用a，跳过b
SELECT * FROM t WHERE b=2 AND c=3;          -- ✗ 不使用（缺少a）

-- 4. 检查是否需要覆盖索引
EXPLAIN QUERY PLAN SELECT id, name FROM users WHERE age > 25;
-- 如果没有 "COVERING INDEX"，考虑：
CREATE INDEX idx_age_id_name ON users(age, id, name);
```

### 2. 数据库锁定

**诊断**：

```python
# check_locks.py
import sqlite3
import threading
import time

def reader():
    conn = sqlite3.connect("test.db")
    cursor = conn.cursor()
    print("Reader: Starting transaction")
    cursor.execute("BEGIN")
    cursor.execute("SELECT * FROM t")
    print("Reader: Query executed")
    time.sleep(5)
    cursor.execute("COMMIT")
    print("Reader: Committed")
    conn.close()

def writer():
    time.sleep(1)  # 让reader先获得锁
    conn = sqlite3.connect("test.db", timeout=2)
    try:
        print("Writer: Attempting write")
        cursor = conn.cursor()
        cursor.execute("INSERT INTO t VALUES(999)")
        print("Writer: Write successful")
    except sqlite3.OperationalError as e:
        print(f"Writer: {e}")
    finally:
        conn.close()

# 测试
t1 = threading.Thread(target=reader)
t2 = threading.Thread(target=writer)
t1.start()
t2.start()
t1.join()
t2.join()
```

**解决方案**：

```sql
-- 1. 使用WAL模式
PRAGMA journal_mode=WAL;

-- 2. 设置busy_timeout
-- Python中：
conn = sqlite3.connect("test.db", timeout=30)

-- 3. 使用更细粒度的事务
-- 不要：
BEGIN;
-- 大量操作
COMMIT;

-- 应该：
BEGIN;
-- 少量操作
COMMIT;
```

### 3. 数据库损坏

**检查与修复**：

```bash
# 1. 完整性检查
sqlite3 test.db "PRAGMA integrity_check;"

# 2. 快速检查
sqlite3 test.db "PRAGMA quick_check;"

# 3. 修复尝试
# a. 导出数据
sqlite3 corrupt.db ".dump" > backup.sql

# b. 重建数据库
rm corrupt.db
sqlite3 new.db < backup.sql

# 4. 使用恢复工具
# 如果.dump失败，使用SQLite Forensics工具
```

---

## 实战案例

### 案例1：优化慢查询

**问题**：

```sql
-- 这个查询很慢（10秒）
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at > '2023-01-01'
GROUP BY u.id
ORDER BY order_count DESC
LIMIT 10;
```

**分析**：

```sql
-- 查看执行计划
EXPLAIN QUERY PLAN ...;

-- 输出：
-- SCAN TABLE users AS u          <- 全表扫描！
-- SEARCH TABLE orders AS o USING INDEX orders_user_id

-- 检查索引
SELECT * FROM sqlite_stat1 WHERE tbl='users';
-- 发现：users表没有created_at索引
```

**优化**：

```sql
-- 1. 创建索引
CREATE INDEX idx_users_created ON users(created_at);

-- 2. 再次查看执行计划
EXPLAIN QUERY PLAN ...;
-- 输出：
-- SEARCH TABLE users AS u USING INDEX idx_users_created

-- 3. 测试性能
-- 优化后：0.5秒（20x提升！）
```

### 案例2：B-tree页面碎片整理

**问题**：随机插入导致性能下降

```python
# 测试脚本
import sqlite3
import random
import time

conn = sqlite3.connect("test.db")
cursor = conn.cursor()

cursor.execute("CREATE TABLE t(id INTEGER PRIMARY KEY, data TEXT)")

# 随机插入10000条
start = time.time()
ids = list(range(10000))
random.shuffle(ids)

for i in ids:
    cursor.execute("INSERT INTO t VALUES(?, ?)", (i, f"data{i}"))

conn.commit()
insert_time = time.time() - start

# 查询性能
start = time.time()
for _ in range(1000):
    cursor.execute("SELECT * FROM t WHERE id = ?", (random.randint(0, 9999),))
    cursor.fetchone()
query_time = time.time() - start

print(f"Insert time: {insert_time:.2f}s")
print(f"Query time: {query_time:.2f}s")

# VACUUM优化
start = time.time()
cursor.execute("VACUUM")
vacuum_time = time.time() - start
print(f"VACUUM time: {vacuum_time:.2f}s")

# 重新测试查询
start = time.time()
for _ in range(1000):
    cursor.execute("SELECT * FROM t WHERE id = ?", (random.randint(0, 9999),))
    cursor.fetchone()
query_time_after = time.time() - start

print(f"Query time after VACUUM: {query_time_after:.2f}s")
print(f"Improvement: {query_time/query_time_after:.2f}x")
```

### 案例3：WAL模式并发性能测试

```python
# wal_concurrency_test.py
import sqlite3
import threading
import time
import random

DB_PATH = "test.db"
NUM_READERS = 5
NUM_WRITERS = 2
DURATION = 10  # seconds

read_count = [0] * NUM_READERS
write_count = [0] * NUM_WRITERS
errors = []

def reader(index):
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    start = time.time()

    while time.time() - start < DURATION:
        try:
            cursor.execute("SELECT * FROM t WHERE id = ?",
                          (random.randint(0, 9999),))
            cursor.fetchone()
            read_count[index] += 1
        except Exception as e:
            errors.append(f"Reader {index}: {e}")

    conn.close()

def writer(index):
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    start = time.time()

    while time.time() - start < DURATION:
        try:
            cursor.execute("INSERT INTO t VALUES(?, ?)",
                          (random.randint(10000, 99999), f"data{index}"))
            conn.commit()
            write_count[index] += 1
        except Exception as e:
            errors.append(f"Writer {index}: {e}")

    conn.close()

def test_mode(mode):
    print(f"\n=== Testing {mode} mode ===")

    # 准备数据库
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    cursor.execute(f"PRAGMA journal_mode={mode}")
    cursor.execute("DROP TABLE IF EXISTS t")
    cursor.execute("CREATE TABLE t(id INTEGER PRIMARY KEY, data TEXT)")

    # 插入初始数据
    for i in range(10000):
        cursor.execute("INSERT INTO t VALUES(?, ?)", (i, f"data{i}"))
    conn.commit()
    conn.close()

    # 重置计数
    for i in range(NUM_READERS):
        read_count[i] = 0
    for i in range(NUM_WRITERS):
        write_count[i] = 0
    errors.clear()

    # 启动线程
    threads = []
    for i in range(NUM_READERS):
        t = threading.Thread(target=reader, args=(i,))
        threads.append(t)
        t.start()

    for i in range(NUM_WRITERS):
        t = threading.Thread(target=writer, args=(i,))
        threads.append(t)
        t.start()

    # 等待完成
    for t in threads:
        t.join()

    # 统计
    total_reads = sum(read_count)
    total_writes = sum(write_count)

    print(f"Total reads: {total_reads} ({total_reads/DURATION:.1f}/s)")
    print(f"Total writes: {total_writes} ({total_writes/DURATION:.1f}/s)")
    if errors:
        print(f"Errors: {len(errors)}")
        for err in errors[:5]:  # 只显示前5个
            print(f"  {err}")

# 测试两种模式
test_mode("DELETE")  # 回滚日志
time.sleep(1)
test_mode("WAL")     # WAL模式
```

**运行结果示例**：

```
=== Testing DELETE mode ===
Total reads: 15234 (1523.4/s)
Total writes: 45 (4.5/s)
Errors: 23

=== Testing WAL mode ===
Total reads: 48921 (4892.1/s)    <- 3.2x faster!
Total writes: 387 (38.7/s)        <- 8.6x faster!
Errors: 0
```

---

## 调试技巧总结

### 快速定位问题

1. **使用EXPLAIN QUERY PLAN** - 第一步，看执行计划
2. **启用日志** - `PRAGMA vdbe_trace=ON`
3. **GDB断点** - 在关键函数设置断点
4. **内存分析** - Valgrind查找泄漏
5. **性能剖析** - 找出热点函数

### 推荐工作流

```
问题出现
  ↓
查看EXPLAIN QUERY PLAN
  ↓
运行ANALYZE
  ↓
GDB追踪关键路径
  ↓
修改代码/添加索引
  ↓
性能测试验证
  ↓
提交修复
```

---

**下一步**：[源码导航地图](./源码导航地图.md) 📍

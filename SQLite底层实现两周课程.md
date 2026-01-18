# SQLite 数据库底层实现 - 两周深度课程

**课程目标**: 通过深入学习 SQLite 源码，理解如何构建一个完整的关系型数据库系统

**学习方式**: 理论讲解 + 源码分析 + 实践练习

---

## 第一周：核心架构与基础组件

### 第1天：SQLite 整体架构与数据流

#### 上午：架构概览

**核心概念**

SQLite 采用分层架构设计，每一层都有明确的职责：

```
用户SQL查询
    ↓
┌─────────────────────────────────────┐
│    接口层 (Interface)               │  sqlite3.h - 公共API
├─────────────────────────────────────┤
│    SQL编译器 (SQL Compiler)         │
│    ├─ 词法分析器 (Tokenizer)        │
│    ├─ 语法分析器 (Parser)           │  parse.y → parse.c (Lemon生成)
│    └─ 代码生成器 (Code Generator)   │  build.c, expr.c
├─────────────────────────────────────┤
│    虚拟机 (Virtual Machine)         │  vdbe.c, vdbe*.c
│       - 执行字节码指令              │  opcodes.h 定义所有操作码
├─────────────────────────────────────┤
│    B-tree 存储引擎                  │  btree.c, btreeInt.h
│       - 表和索引的组织              │
├─────────────────────────────────────┤
│    页缓存 (Pager)                   │  pager.c
│       - 事务管理                    │
│       - 页面缓存                    │
├─────────────────────────────────────┤
│    OS 接口 (OS Interface)           │  os_unix.c, os_win.c
│       - VFS 虚拟文件系统            │
└─────────────────────────────────────┘
         ↓
    磁盘文件 (.db)
```

**数据流示例**

以 `SELECT * FROM users WHERE id = 5` 为例：

1. **接口层**: 应用调用 `sqlite3_prepare_v2()` 编译SQL
2. **词法/语法分析**: parse.y 将SQL文本解析为抽象语法树(AST)
3. **代码生成**: where.c 生成优化的VDBE字节码
4. **虚拟机执行**: vdbe.c 逐条执行字节码指令
   - `SeekRowid`: 在B-tree中查找rowid=5的记录
   - `Column`: 提取列数据
   - `ResultRow`: 返回结果行
5. **B-tree层**: btree.c 执行实际的页面遍历和数据读取
6. **Pager层**: pager.c 从缓存或磁盘加载页面
7. **OS层**: os_unix.c 执行真实的文件I/O

#### 下午：源码导读

**关键文件结构**

```bash
src/
├── sqlite.h.in          # 公共API定义 (生成 sqlite3.h)
├── sqliteInt.h          # 内部核心数据结构
├── parse.y              # SQL语法定义 (Lemon输入)
├── vdbe.c               # 虚拟机执行引擎
├── vdbeInt.h            # VDBE内部结构
├── btree.c              # B-tree实现
├── btreeInt.h           # B-tree格式文档
├── pager.c              # 页面管理和事务
├── where.c              # 查询优化器
└── os_unix.c/os_win.c   # OS抽象层
```

**实践任务**

1. 阅读 `README.md` 的 "How It All Fits Together" 部分
2. 浏览 `src/sqliteInt.h:1-500` 了解核心数据结构：
   - `struct sqlite3`: 数据库连接对象
   - `struct Vdbe`: 虚拟机/prepared statement
   - `struct Parse`: 解析器上下文
3. 使用 `.explain` 查看字节码：

```bash
cd bld
./sqlite3
sqlite> .explain
sqlite> EXPLAIN SELECT * FROM sqlite_master;
```

观察生成的VDBE指令序列，理解虚拟机如何执行查询。

**扩展阅读**

- 文档: `doc/` 目录下的架构文档
- 在线资源: https://sqlite.org/arch.html

---

### 第2天：SQL解析器与Lemon

#### 上午：Lemon解析器生成器

**为什么SQLite使用Lemon而不是Yacc/Bison？**

Lemon是专门为SQLite设计的LALR(1)解析器生成器，相比Yacc有以下优势：
- **线程安全**: 解析器是可重入的
- **内存安全**: 使用token析构器防止内存泄漏
- **性能更好**: 生成的解析器更快

**Lemon工作原理**

```
parse.y (语法定义)
    ↓
tool/lemon.c (解析器生成器)
    ↓
parse.c + parse.h (生成的C代码)
```

**语法文件结构** (`src/parse.y`)

```c
// 1. 头部代码 (会被复制到parse.c)
%include {
#include "sqliteInt.h"
}

// 2. 配置指令
%token_type {Token}      // Token类型定义
%token_prefix TK_        // Token前缀
%extra_context {Parse *pParse}  // 额外的上下文参数

// 3. 语法规则
cmd ::= select.
select ::= SELECT selcollist from where_opt.
selcollist ::= selcollist COMMA expr.
selcollist ::= expr.

// 4. 归约动作
expr(A) ::= expr(X) PLUS expr(Y). {
  A = sqlite3ExprFunction(pParse, X, Y, TK_PLUS);
}
```

#### 下午：构建自己的简单解析器

**实践：理解Lemon**

1. 查看 `tool/lemon.c` 的主要函数：
   - `Parse()`: 解析.y文件
   - `ReportTable()`: 生成状态机
   - `CompressTables()`: 优化状态表

2. 修改 `src/parse.y` 添加简单规则（学习用）：

```c
// 在parse.y中找到类似的规则，观察其结构
// 不要真的修改，只是阅读理解

// 例如：理解 SELECT 语句是如何解析的
cmd ::= select(X). {
  sqlite3FinishCoding(pParse);
}

select(A) ::= SELECT(S) selcollist(W) from(X) where_opt(Y). {
  // 创建SELECT结构
  // 生成VDBE代码
}
```

3. 重新生成解析器：

```bash
cd bld
make parse.c
# 观察生成的parse.c文件大小和结构
```

**Token化过程**

查看 `src/tokenize.c` 了解词法分析：
- 如何识别关键字 (keywordhash.h)
- 如何处理字符串字面量
- 如何处理标识符

**练习**

编写一个简单的SQL语句，使用调试器跟踪：
1. Tokenizer如何分解SQL文本
2. Parser如何构建语法树
3. Code Generator如何生成VDBE指令

```bash
# 使用gdb调试
gdb ./sqlite3
(gdb) break sqlite3RunParser
(gdb) run
sqlite> SELECT 1+1;
# 单步执行观察解析过程
```

---

### 第3天：B-tree 存储引擎基础

#### 上午：B-tree理论与SQLite实现

**B-tree基础**

B-tree是一种自平衡的树状数据结构，专为磁盘I/O优化：

```
特性：
- 每个节点可以有多个子节点（不只是2个）
- 所有叶子节点在同一层
- 查找、插入、删除都是 O(log N)
- 顺序遍历非常高效
```

**SQLite中的B-tree页面格式**

详细文档在 `src/btreeInt.h:1-300`，这里是核心概念：

```
数据库文件 = 页面序列
页面大小 = 512 到 65536 字节（2的幂）

第一页（页1）= 文件头 + B-tree页面

文件头格式（100字节）：
  0-15:  "SQLite format 3\0"  魔数
  16-17: 页面大小
  18:    写版本
  19:    读版本
  24-27: 文件变更计数器
  28-31: 数据库大小（页数）
  ...
```

**B-tree页面内部结构**

```
┌─────────────────┐
│  页面头部       │ 8-12字节
├─────────────────┤
│  Cell指针数组   │ 2字节/cell，向下增长
│  [ptr0][ptr1].. │
├─────────────────┤
│  未分配空间     │
├─────────────────┤
│  Cell内容区域   │ 向上增长
│  [cell2]        │
│  [cell1]        │
│  [cell0]        │
└─────────────────┘

页面类型：
- 0x02: 内部索引页（Interior Index B-tree Page）
- 0x05: 内部表页（Interior Table B-tree Page）
- 0x0A: 叶子索引页（Leaf Index B-tree Page）
- 0x0D: 叶子表页（Leaf Table B-tree Page）
```

#### 下午：源码深入分析

**核心数据结构** (`src/btreeInt.h`)

```c
// B-tree句柄
struct Btree {
  sqlite3 *db;           // 数据库连接
  BtShared *pBt;         // 共享的B-tree信息
  u8 inTrans;            // 事务状态
  // ...
};

// 共享的B-tree信息
struct BtShared {
  Pager *pPager;         // 页面管理器
  u32 pageSize;          // 页面大小
  u8 autoVacuum;         // 自动清理模式
  BtCursor *pCursor;     // 游标列表
  // ...
};

// B-tree游标
struct BtCursor {
  Btree *pBtree;         // 所属的B-tree
  i64 cachedRowid;       // 缓存的rowid
  CellInfo info;         // 当前cell信息
  u8 curFlags;           // 游标状态标志
  // ...
};
```

**关键函数分析** (`src/btree.c`)

```c
// 1. 打开B-tree
int sqlite3BtreeOpen(
  sqlite3_vfs *pVfs,     // VFS接口
  const char *zFilename, // 数据库文件名
  sqlite3 *db,           // 数据库连接
  Btree **ppBtree,       // 输出：B-tree句柄
  int flags,             // 打开标志
  int vfsFlags           // VFS标志
)

// 2. 创建游标
int sqlite3BtreeCursor(
  Btree *p,              // B-tree对象
  Pgno iTable,           // 根页号
  int wrFlag,            // 是否可写
  KeyInfo *pKeyInfo,     // 索引键信息
  BtCursor *pCur         // 游标对象
)

// 3. 移动游标到指定rowid
int sqlite3BtreeMoveto(
  BtCursor *pCur,        // 游标
  const void *pKey,      // 要查找的键
  i64 nKey,              // 键长度（或intkey）
  int bias,              // 偏向
  int *pRes              // 输出：比较结果
)

// 4. 读取数据
int sqlite3BtreePayload(
  BtCursor *pCur,        // 游标
  u32 offset,            // 偏移量
  u32 amt,               // 要读取的字节数
  void *pBuf             // 输出缓冲区
)
```

**实践任务**

1. 使用hexdump查看数据库文件格式：

```bash
# 创建一个简单的数据库
./sqlite3 test.db "CREATE TABLE t(a,b); INSERT INTO t VALUES(1,2);"

# 查看前100字节（文件头）
hexdump -C test.db | head -20

# 验证：
# - 前16字节应该是 "SQLite format 3\0"
# - 字节16-17是页面大小（大端序）
```

2. 阅读 `src/btree.c:1-500` 的注释，理解文件格式

3. 使用SQLite的内置工具查看B-tree结构：

```bash
./sqlite3 test.db
sqlite> .dbinfo
# 查看页面数、页面大小等信息
```

---

### 第4天：页面管理与缓存

#### 上午：Pager架构

**Pager的职责**

Pager（页面管理器）是B-tree和文件系统之间的中间层：

```
职责：
1. 页面缓存 - 减少磁盘I/O
2. 事务管理 - 实现ACID
3. 并发控制 - 多进程访问协调
4. 崩溃恢复 - 使用日志保证一致性
```

**页面状态机** (`src/pager.c:135-160`)

```
状态转换图：

OPEN <------+------+
  |         |      |
  V         |      |
READER------+      |    读取页面
  |                |
  V                |
WRITER_LOCKED      |    开始写事务
  |                |
  V                |
WRITER_CACHEMOD----+    修改缓存中的页面
  |
  V
WRITER_DBMOD           写入磁盘
  |
  V
WRITER_FINISHED        准备提交
  |
  V
OPEN                   事务完成
```

#### 下午：事务实现

**日志模式**

SQLite支持两种主要的日志模式：

1. **回滚日志 (Rollback Journal)**
   - 传统模式
   - 写前日志（Write-Ahead Logging的相反）
   - 将原始页面写入日志，然后修改数据库

   ```
   事务流程：
   1. BEGIN: 创建journal文件
   2. 修改页面前：写入原始页面到journal
   3. COMMIT: 删除journal
   4. ROLLBACK: 从journal恢复页面
   ```

2. **WAL模式 (Write-Ahead Log)**
   - 推荐用于高并发场景
   - 写入修改到WAL文件，定期checkpoint到主库
   - 读写可以并发

   ```
   ext/wal.c 实现
   wal.h 接口定义
   ```

**源码分析**

关键函数 (`src/pager.c`):

```c
// 开始事务
int sqlite3PagerBegin(
  Pager *pPager,         // Pager对象
  int exFlag,            // 是否独占
  int subjInMemory       // 是否内存日志
)

// 获取页面（带缓存）
int sqlite3PagerGet(
  Pager *pPager,         // Pager对象
  Pgno pgno,             // 页号
  DbPage **ppPage,       // 输出：页面对象
  int flags              // 标志
)

// 标记页面为脏（将被修改）
int sqlite3PagerWrite(DbPage *pDbPage)

// 提交事务
int sqlite3PagerCommitPhaseOne(
  Pager *pPager,         // Pager对象
  const char *zSuper,    // 超级日志名
  int noSync             // 是否同步
)
```

**页面缓存实现**

查看 `src/pcache.c` 和 `src/pcache1.c`:
- LRU（最近最少使用）缓存策略
- 可插拔的缓存实现
- 页面引用计数

**实践任务**

1. 观察事务日志文件：

```bash
./sqlite3 test.db
sqlite> BEGIN;
sqlite> INSERT INTO t VALUES(3,4);
# 此时查看目录，应该看到 test.db-journal 文件
sqlite> COMMIT;
# journal文件消失
```

2. WAL模式实验：

```bash
./sqlite3 test.db "PRAGMA journal_mode=WAL;"
./sqlite3 test.db "INSERT INTO t VALUES(5,6);"
# 查看 test.db-wal 文件
./sqlite3 test.db "PRAGMA wal_checkpoint;"
```

3. 阅读 `doc/pager-invariants.txt` 理解不变量

**扩展阅读**
- https://sqlite.org/atomiccommit.html
- https://sqlite.org/wal.html

---

### 第5天：虚拟机(VDBE)基础

#### 上午：VDBE架构

**什么是VDBE？**

VDBE (Virtual Database Engine) 是SQLite的执行引擎：
- 每条SQL语句被编译成VDBE字节码程序
- 字节码由虚拟机解释执行
- 类似于Java的JVM，但专门为数据库操作设计

**VDBE指令格式** (`src/vdbeInt.h:43-46`)

```c
struct VdbeOp {
  u8 opcode;          // 操作码 (OP_*)
  signed char p4type; // P4参数类型
  u16 p5;             // 第5个参数
  int p1;             // 第1个参数
  int p2;             // 第2个参数
  int p3;             // 第3个参数
  union p4union {     // 第4个参数（联合体）
    int i;
    void *p;
    char *z;
    // ...
  } p4;
};
```

**常用操作码** (`src/vdbe.c` 和自动生成的 `opcodes.h`)

```
内存操作：
- OP_Init: 初始化程序
- OP_Null: 将NULL压入栈
- OP_Integer: 将整数压入栈
- OP_String8: 将字符串压入栈
- OP_Copy: 复制寄存器

游标操作：
- OP_OpenRead: 打开表/索引游标（只读）
- OP_OpenWrite: 打开游标（可写）
- OP_Close: 关闭游标
- OP_Rewind: 移动到第一条记录

查找操作：
- OP_SeekRowid: 按rowid查找
- OP_SeekGE: 查找>=指定键的记录
- OP_Next: 移动到下一条记录

数据操作：
- OP_Column: 读取列数据
- OP_MakeRecord: 创建记录
- OP_Insert: 插入记录
- OP_Delete: 删除记录

控制流：
- OP_Goto: 无条件跳转
- OP_If: 条件跳转
- OP_ResultRow: 返回结果行
- OP_Halt: 程序结束
```

#### 下午：字节码生成与执行

**代码生成示例**

查看 `SELECT * FROM t WHERE a=5` 的字节码：

```bash
./sqlite3 test.db
sqlite> EXPLAIN SELECT * FROM t WHERE a=5;

输出示例：
addr  opcode         p1    p2    p3    p4             p5  comment
----  -------------  ----  ----  ----  -------------  --  -------------
0     Init           0     12    0                    0   Start at 12
1     OpenRead       0     2     0     2              0   root=2 iDb=0; t
2     Integer        5     1     0                    0   r[1]=5
3     Rewind         0     11    0                    0
4       Column       0     0     2                    0   r[2]=t.a
5       Ne           1     10    2                    0   if r[1]!=r[2] goto 10
6       Column       0     0     3                    0   r[3]=t.a
7       Column       0     1     4                    0   r[4]=t.b
8       ResultRow    3     2     0                    0   output=r[3..4]
9     Next           0     4     0                    1
10    Close          0     0     0                    0
11    Halt           0     0     0                    0
12    Transaction    0     0     1     0              1   usesStmtJournal=0
13    Goto           0     1     0                    0
```

解读：
- 指令0: 初始化，跳转到指令12
- 指令12: 开始事务
- 指令1: 打开表t的游标（游标0）
- 指令2: 将整数5放入寄存器1
- 指令3-9: 循环遍历所有记录
- 指令4-5: 检查 a=5
- 指令6-8: 读取列并返回结果

**源码分析**

执行循环 (`src/vdbe.c` 核心函数):

```c
int sqlite3VdbeExec(Vdbe *p) {
  Op *aOp = p->aOp;           // 指令数组
  Op *pOp;                     // 当前指令
  int pc = p->pc;              // 程序计数器
  Mem *aMem = p->aMem;         // 寄存器数组

  for(;;) {
    pOp = &aOp[pc];

    // 根据opcode分发到不同的处理代码
    switch(pOp->opcode) {
      case OP_Goto: {
        pc = pOp->p2 - 1;
        break;
      }
      case OP_Column: {
        // 从游标读取列数据
        // ...
        break;
      }
      // ... 200+ 种操作码
    }

    pc++;
  }
}
```

**实践任务**

1. 生成并分析更多查询的字节码：

```sql
-- 简单查询
EXPLAIN SELECT * FROM t;

-- 带索引的查询
CREATE INDEX idx_a ON t(a);
EXPLAIN SELECT * FROM t WHERE a=5;

-- JOIN查询
CREATE TABLE t2(x,y);
EXPLAIN SELECT * FROM t JOIN t2 ON t.a=t2.x;

-- 聚合查询
EXPLAIN SELECT COUNT(*), MAX(b) FROM t GROUP BY a;
```

2. 手动跟踪字节码执行（纸上模拟）：
   - 画出寄存器状态变化
   - 跟踪游标位置
   - 理解跳转逻辑

3. 使用 `PRAGMA vdbe_trace=ON` 查看执行过程：

```bash
./sqlite3 test.db
sqlite> PRAGMA vdbe_trace=ON;
sqlite> SELECT * FROM t WHERE a=5;
# 观察每条指令的执行
```

---

## 第二周：高级特性与优化

### 第6天：查询优化器

#### 上午：WHERE子句优化

**查询优化器的目标**

- 选择最优的访问路径（全表扫描 vs 索引）
- 选择最优的JOIN顺序
- 估算查询成本
- 生成高效的VDBE代码

**核心文件** (`src/where.c` + `src/whereInt.h`)

```c
// Where子句信息
struct WhereInfo {
  Parse *pParse;           // 解析上下文
  SrcList *pTabList;       // FROM子句的表列表
  ExprList *pOrderBy;      // ORDER BY子句
  ExprList *pResultSet;    // SELECT列表
  Expr *pWhere;            // WHERE表达式
  int aiCurOnePass[2];     // 单次遍历优化的游标
  WhereLoop **a;           // 循环数组
  // ...
};

// 查询循环（访问一个表的方式）
struct WhereLoop {
  Bitmask prereq;          // 前置条件
  Bitmask maskSelf;        // 本循环涉及的表
  LogEst nOut;             // 估计输出行数
  LogEst rRun;             // 运行成本
  u8 wsFlags;              // WHERE_* 标志
  u16 nLTerm;              // WHERE条件数量
  WhereTerm **aLTerm;      // WHERE条件数组
  // ...
};
```

**优化技术**

1. **索引选择**
   - 分析WHERE条件中使用的列
   - 评估每个索引的选择性
   - 选择成本最低的索引

2. **查询扁平化 (Query Flattening)**
   - 将子查询合并到外层查询
   - 减少临时表的使用

3. **单次遍历优化 (One-Pass)**
   - 某些UPDATE/DELETE可以在一次遍历中完成
   - 不需要先收集rowid列表

4. **覆盖索引 (Covering Index)**
   - 如果索引包含所有需要的列，不需要访问表
   - `EXPLAIN QUERY PLAN` 会显示 "USING COVERING INDEX"

#### 下午：成本估算

**统计信息**

SQLite使用 `ANALYZE` 收集统计信息存储在 `sqlite_stat1`, `sqlite_stat4` 表中：

```sql
-- 收集统计信息
ANALYZE;

-- 查看统计信息
SELECT * FROM sqlite_stat1;
-- tbl: 表名
-- idx: 索引名
-- stat: 统计数据
```

**对数估算 (LogEst)**

SQLite使用对数刻度估算行数以避免溢出：

```c
// src/sqliteInt.h
typedef i16 LogEst;  // 以2为底的对数 * 10

// 例如：
// 100 行 -> LogEst = 66 (因为 log2(100) ≈ 6.6)
// 1000行 -> LogEst = 99
```

**实践任务**

1. 使用 `EXPLAIN QUERY PLAN` 分析优化决策：

```sql
-- 创建测试数据
CREATE TABLE big(a,b,c);
CREATE INDEX idx_a ON big(a);
CREATE INDEX idx_b ON big(b);
INSERT INTO big SELECT random(), random(), random()
  FROM (SELECT 1 UNION SELECT 2) t1,
       (SELECT 1 UNION SELECT 2) t2,
       (SELECT 1 UNION SELECT 2) t3;
-- ... 重复插入生成更多数据

-- 分析查询计划
EXPLAIN QUERY PLAN SELECT * FROM big WHERE a=5;
-- 应该使用 idx_a

EXPLAIN QUERY PLAN SELECT * FROM big WHERE a=5 AND b=10;
-- 观察索引选择

EXPLAIN QUERY PLAN SELECT a,b FROM big WHERE a=5;
-- 可能使用覆盖索引
```

2. 阅读 `src/where.c:1-200` 的架构说明

3. 研究 JOIN 重排序：

```sql
CREATE TABLE t1(x);
CREATE TABLE t2(y);
CREATE TABLE t3(z);

EXPLAIN QUERY PLAN
SELECT * FROM t1, t2, t3
WHERE t1.x=t2.y AND t2.y=t3.z;
-- 观察JOIN顺序
```

---

### 第7天：事务与并发控制

#### 上午：事务隔离级别

**SQLite的事务特性**

SQLite实现完整的ACID：
- **Atomicity**: 通过日志保证原子性
- **Consistency**: 通过约束检查保证一致性
- **Isolation**: 通过锁保证隔离性
- **Durability**: 通过fsync保证持久性

**锁机制**

SQLite使用5级锁协议（`src/pager.c`）：

```
UNLOCKED -> SHARED -> RESERVED -> PENDING -> EXCLUSIVE

UNLOCKED:  没有访问数据库
SHARED:    可以读，不能写（多个连接可以同时持有）
RESERVED:  准备写，还可以读（只有1个连接可以持有）
PENDING:   等待所有SHARED锁释放
EXCLUSIVE: 独占访问（写入数据）
```

**读-写冲突**

```
传统回滚日志模式：
- 读和写互斥
- 同时只能有一个写入者
- 可以有多个读取者（当没有写入时）

WAL模式：
- 读和写可以并发
- 同时只能有一个写入者
- 读取者不会阻塞写入
```

#### 下午：WAL模式深入

**WAL文件格式** (`ext/wal.c`)

```
WAL文件 = 文件头 + 帧序列

文件头（32字节）：
  0-3:   魔数 0x377f0682 或 0x377f0683
  4-7:   文件格式版本
  8-11:  页面大小
  12-15: Checkpoint序号
  16-19: Salt-1
  20-23: Salt-2
  24-31: Checksum

帧（页面大小 + 24字节）：
  0-3:   页号
  4-7:   数据库大小（此帧提交后）
  8-11:  Salt-1
  12-15: Salt-2
  16-23: Checksum
  24+:   页面数据
```

**Checkpoint机制**

Checkpoint将WAL中的更改合并回主数据库：

```sql
-- 手动checkpoint
PRAGMA wal_checkpoint;
PRAGMA wal_checkpoint(FULL);
PRAGMA wal_checkpoint(TRUNCATE);

-- 自动checkpoint阈值
PRAGMA wal_autocheckpoint=1000;  -- 默认值
```

**源码分析**

关键函数 (`ext/wal.c`):

```c
// 开始读事务
int sqlite3WalBeginReadTransaction(Wal *pWal, int *pChanged);

// 开始写事务
int sqlite3WalBeginWriteTransaction(Wal *pWal);

// 提交事务
int sqlite3WalEndWriteTransaction(Wal *pWal);

// Checkpoint
int sqlite3WalCheckpoint(
  Wal *pWal,
  sqlite3 *db,
  int eMode,
  int (*xBusy)(void*),
  void *pBusyArg,
  int sync_flags,
  int nBuf,
  u8 *zBuf,
  int *pnLog,
  int *pnCkpt
);
```

**实践任务**

1. 多进程并发测试：

```bash
# 终端1
./sqlite3 test.db "PRAGMA journal_mode=WAL;"
./sqlite3 test.db
sqlite> BEGIN;
sqlite> INSERT INTO t VALUES(100,200);
# 不要提交

# 终端2（同时）
./sqlite3 test.db
sqlite> SELECT * FROM t;
# 应该能正常读取（不会看到未提交的数据）

# 终端1
sqlite> COMMIT;

# 终端2
sqlite> SELECT * FROM t;
# 现在能看到新数据
```

2. 分析WAL文件：

```bash
ls -lh test.db*
# 观察 .db, .db-wal, .db-shm 文件大小

# 进行大量写入
./sqlite3 test.db "INSERT INTO t SELECT random(), random() FROM t, t, t;"
ls -lh test.db-wal
# WAL文件增长

# Checkpoint
./sqlite3 test.db "PRAGMA wal_checkpoint(TRUNCATE);"
ls -lh test.db-wal
# WAL文件应该被清空或删除
```

3. 阅读 `doc/wal-lock.md` 理解WAL锁机制

---

### 第8天：索引实现

#### 上午：索引B-tree

**表 vs 索引的B-tree**

```
表B-tree (rowid表):
- 键: rowid (整数)
- 值: 记录的所有列
- 叶子页类型: 0x0D

索引B-tree:
- 键: 索引列 + rowid
- 值: 空（所有信息都在键中）
- 叶子页类型: 0x0A
```

**WITHOUT ROWID表**

SQLite也支持无rowid表（类似InnoDB的聚簇索引）：

```sql
CREATE TABLE t_norowid(
  a INTEGER PRIMARY KEY,
  b TEXT
) WITHOUT ROWID;

-- 数据直接存储在主键B-tree中
-- 不需要单独的rowid列
```

#### 下午：索引优化技巧

**复合索引**

列的顺序很重要：

```sql
CREATE INDEX idx_ab ON t(a,b);

-- 可以使用索引
SELECT * FROM t WHERE a=5;
SELECT * FROM t WHERE a=5 AND b=10;
SELECT * FROM t WHERE a=5 ORDER BY b;

-- 不能充分使用索引
SELECT * FROM t WHERE b=10;  -- 只有b条件
```

**表达式索引**

```sql
CREATE INDEX idx_lower ON t(lower(name));

SELECT * FROM t WHERE lower(name)='alice';
-- 可以使用索引
```

**部分索引**

```sql
CREATE INDEX idx_active ON users(created_at)
WHERE status='active';

-- 只索引活跃用户，节省空间
```

**实践任务**

1. 索引效率测试：

```sql
-- 创建大表
CREATE TABLE benchmark(id INTEGER PRIMARY KEY, a, b, c);
INSERT INTO benchmark
SELECT NULL, random(), random(), random()
FROM (SELECT ... );  -- 生成大量数据

-- 无索引查询
.timer ON
SELECT * FROM benchmark WHERE a=12345;

-- 创建索引
CREATE INDEX idx_a ON benchmark(a);

-- 再次查询，观察性能差异
SELECT * FROM benchmark WHERE a=12345;
```

2. 分析索引使用：

```sql
EXPLAIN QUERY PLAN SELECT * FROM t WHERE a=5 AND b=10;
-- 观察是否使用了索引，使用了哪个索引

-- 强制不使用索引
SELECT * FROM t INDEXED BY sqlite_autoindex_t_1 WHERE ...;
SELECT * FROM t NOT INDEXED WHERE ...;
```

3. 研究 `src/build.c` 中的 `sqlite3CreateIndex()` 函数

---

### 第9天：操作系统抽象层与VFS

#### 上午：VFS架构

**什么是VFS？**

VFS (Virtual File System) 是SQLite的可插拔I/O层：
- 抽象不同操作系统的差异
- 支持自定义存储后端
- 实现加密、压缩等功能

**VFS接口** (`src/sqlite.h.in` 中定义)

```c
struct sqlite3_vfs {
  int iVersion;            // VFS版本
  int szOsFile;            // sqlite3_file大小
  int mxPathname;          // 最大路径名长度
  sqlite3_vfs *pNext;      // 下一个VFS
  const char *zName;       // VFS名称
  void *pAppData;          // 应用数据

  // 方法指针
  int (*xOpen)(sqlite3_vfs*, const char *zName, sqlite3_file*, int flags, int *pOutFlags);
  int (*xDelete)(sqlite3_vfs*, const char *zName, int syncDir);
  int (*xAccess)(sqlite3_vfs*, const char *zName, int flags, int *pResOut);
  // ... 更多方法
};

struct sqlite3_file {
  const struct sqlite3_io_methods *pMethods;  // 文件操作方法
};

struct sqlite3_io_methods {
  int iVersion;
  int (*xClose)(sqlite3_file*);
  int (*xRead)(sqlite3_file*, void*, int iAmt, sqlite3_int64 iOfst);
  int (*xWrite)(sqlite3_file*, const void*, int iAmt, sqlite3_int64 iOfst);
  int (*xTruncate)(sqlite3_file*, sqlite3_int64 size);
  int (*xSync)(sqlite3_file*, int flags);
  int (*xFileSize)(sqlite3_file*, sqlite3_int64 *pSize);
  int (*xLock)(sqlite3_file*, int);
  int (*xUnlock)(sqlite3_file*, int);
  // ...
};
```

#### 下午：Unix VFS实现

**源码分析** (`src/os_unix.c`)

```c
// Unix文件对象
struct unixFile {
  sqlite3_io_methods const *pMethod;  // 方法表
  sqlite3_vfs *pVfs;                  // VFS对象
  unixInodeInfo *pInode;              // Inode信息（用于锁）
  int h;                              // 文件描述符
  unsigned char eFileLock;            // 锁状态
  // ...
};

// 读取文件
static int unixRead(
  sqlite3_file *id,          // 文件对象
  void *pBuf,                // 缓冲区
  int amt,                   // 要读取的字节数
  sqlite3_int64 offset       // 文件偏移
){
  unixFile *pFile = (unixFile*)id;
  int got;

  // 使用pread系统调用
  got = osPread(pFile->h, pBuf, amt, offset);

  if( got<0 ){
    return SQLITE_IOERR_READ;
  }else if( got<amt ){
    // 文件太短，填充0
    memset(&((char*)pBuf)[got], 0, amt-got);
    return SQLITE_IOERR_SHORT_READ;
  }

  return SQLITE_OK;
}

// 文件锁实现
static int unixLock(sqlite3_file *id, int eFileLock){
  // 使用fcntl或flock实现锁
  // ...
}
```

**实践任务**

1. 列出可用的VFS：

```bash
./sqlite3 test.db
sqlite> PRAGMA compile_options;
# 查找 VFS 相关选项

sqlite> .vfslist
# 列出所有注册的VFS
```

2. 使用特定VFS打开数据库：

```c
// C代码示例
sqlite3 *db;
sqlite3_open_v2(
  "test.db",
  &db,
  SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE,
  "unix-none"  // 使用unix-none VFS（无文件锁）
);
```

3. 研究内存VFS (`src/test_vfstrace.c`): 用于调试的VFS追踪器

---

### 第10天：综合项目与总结

#### 上午：构建简化版数据库

**项目目标**

实现一个极简的键值数据库，包含核心组件：
- 简单的B-tree（只支持整数键）
- 基本的页面管理
- 简单的查询接口

**参考架构**

```
minidb/
├── btree.c       // 简化的B-tree实现
├── pager.c       // 基本页面管理
├── minidb.c      // 主接口
└── minidb.h      // 公共头文件

功能：
- open(filename) -> db
- put(db, key, value)
- get(db, key) -> value
- delete(db, key)
- close(db)
```

**核心实现要点**

1. **页面格式**（简化）：

```c
// 页面头
struct PageHeader {
  uint32_t page_type;   // 0=leaf, 1=internal
  uint32_t num_cells;   // cell数量
  uint32_t free_offset; // 空闲空间偏移
};

// Cell格式（叶子页）
struct LeafCell {
  uint64_t key;
  uint32_t value_size;
  char value[]; // 变长
};
```

2. **B-tree操作**：

```c
// 查找
int btree_find(BTree *bt, uint64_t key, Value *out);

// 插入
int btree_insert(BTree *bt, uint64_t key, const Value *val);

// 可能需要分裂页面
int split_page(Page *page, Page *new_page);
```

3. **页面缓存**（简化）：

```c
struct Pager {
  int fd;           // 文件描述符
  Page *cache[16];  // 简单的固定大小缓存
  uint32_t page_size;
};

Page* pager_get_page(Pager *p, uint32_t page_num);
int pager_write_page(Pager *p, Page *page);
```

#### 下午：SQLite最佳实践与总结

**性能优化清单**

1. **使用合适的索引**
   ```sql
   -- 为频繁查询的列创建索引
   CREATE INDEX idx_user_email ON users(email);

   -- 复合索引考虑列顺序
   CREATE INDEX idx_order ON orders(user_id, created_at);
   ```

2. **启用WAL模式**
   ```sql
   PRAGMA journal_mode=WAL;
   ```

3. **调整缓存大小**
   ```sql
   PRAGMA cache_size=-64000;  -- 64MB缓存
   ```

4. **使用事务批量操作**
   ```sql
   BEGIN;
   INSERT INTO t VALUES ...;  -- 重复多次
   COMMIT;
   ```

5. **使用预编译语句**
   ```c
   sqlite3_stmt *stmt;
   sqlite3_prepare_v2(db, "INSERT INTO t VALUES(?,?)", -1, &stmt, NULL);
   for(int i=0; i<1000; i++) {
     sqlite3_bind_int(stmt, 1, i);
     sqlite3_bind_text(stmt, 2, "data", -1, SQLITE_STATIC);
     sqlite3_step(stmt);
     sqlite3_reset(stmt);
   }
   sqlite3_finalize(stmt);
   ```

**两周学习回顾**

我们学习了：

**第一周 - 基础**
- ✅ SQLite整体架构和数据流
- ✅ SQL解析器（Lemon）原理
- ✅ B-tree存储引擎实现
- ✅ 页面管理和缓存机制
- ✅ VDBE虚拟机执行模型

**第二周 - 高级**
- ✅ 查询优化器工作原理
- ✅ 事务和并发控制（锁机制、WAL）
- ✅ 索引设计和优化
- ✅ 操作系统抽象层（VFS）
- ✅ 综合项目实践

**深入学习资源**

1. **官方文档**
   - https://sqlite.org/docs.html
   - https://sqlite.org/arch.html
   - https://sqlite.org/fileformat2.html

2. **源码阅读顺序建议**
   ```
   1. README.md
   2. src/sqliteInt.h (数据结构)
   3. src/btreeInt.h (文件格式)
   4. src/vdbe.c (虚拟机核心循环)
   5. src/pager.c (事务管理)
   6. src/where.c (查询优化)
   ```

3. **调试工具**
   ```sql
   EXPLAIN              -- 查看字节码
   EXPLAIN QUERY PLAN   -- 查看查询计划
   PRAGMA vdbe_trace=ON -- 跟踪执行
   .schema              -- 查看schema
   .dbinfo              -- 数据库信息
   ```

4. **推荐书籍**
   - "Database Internals" by Alex Petrov
   - "Database System Concepts" by Silberschatz
   - SQLite官方源码注释（最佳学习材料）

**下一步方向**

根据兴趣可以深入：
- 🔍 **查询优化**: 研究 `where.c`, `select.c` 的优化算法
- 🔐 **加密扩展**: 学习 SQLCipher 如何加密数据库
- 🌐 **分布式**: 研究如何基于SQLite构建分布式数据库
- 🚀 **性能**: 阅读性能优化相关的文档和测试用例
- 🔧 **扩展开发**: 编写自定义函数、虚拟表、VFS

**最后的建议**

1. **多读注释**: SQLite的注释非常详细，是最好的文档
2. **多做实验**: 修改代码、运行测试、观察行为
3. **循序渐进**: 从小功能开始，逐步理解整体
4. **参与社区**: SQLite论坛是提问和学习的好地方

---

## 附录：常用命令速查

### 编译相关

```bash
# 配置构建
../sqlite/configure --all --debug CFLAGS='-O0 -g'

# 编译核心组件
make sqlite3         # CLI工具
make sqlite3.c       # amalgamation
make testfixture     # 测试工具

# 运行测试
make test            # 快速测试
make devtest         # 开发测试
make releasetest     # 完整测试
```

### SQLite命令

```bash
# 数据库信息
.dbinfo
.schema
.tables
.indexes

# 输出格式
.mode column
.headers on
.timer on

# 执行脚本
.read script.sql

# 导出/导入
.dump
.import file.csv table

# 调试
.explain
PRAGMA vdbe_trace=ON
```

### 性能相关

```sql
-- 统计信息
ANALYZE;

-- 查询计划
EXPLAIN QUERY PLAN SELECT ...;

-- 优化设置
PRAGMA journal_mode=WAL;
PRAGMA synchronous=NORMAL;
PRAGMA cache_size=-64000;
PRAGMA temp_store=MEMORY;
```

---

**祝学习顺利！建立数据库系统的知识不是一蹴而就的，需要时间和实践。保持好奇心，持续探索！** 🚀

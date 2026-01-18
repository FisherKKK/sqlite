# SQLite 数据库内核实现 - 完整课程（V2.0）

> 📖 **课程说明**: 这是一个系统化、深入的SQLite源码学习课程，适合想要理解数据库底层实现的开发者。
>
> **预计学习时间**: 2周（每天3-4小时）
> **难度级别**: ⭐⭐⭐⭐（需要C语言和数据结构基础）
> **仓库位置**: `/home/dev/sqlite`

---

## 📋 目录

- [学习前准备](#学习前准备)
- [第一周：核心架构](#第一周核心架构)
  - [Day 1: 整体架构与数据流](#day-1-整体架构与数据流)
  - [Day 2: SQL解析器深入](#day-2-sql解析器深入)
  - [Day 3: B-tree存储引擎](#day-3-b-tree存储引擎)
  - [Day 4: 页面管理器](#day-4-页面管理器)
  - [Day 5: VDBE虚拟机](#day-5-vdbe虚拟机)
- [第二周：高级特性](#第二周高级特性)
  - [Day 6: 查询优化器](#day-6-查询优化器)
  - [Day 7: 事务与并发](#day-7-事务与并发)
  - [Day 8: 索引与性能](#day-8-索引与性能)
  - [Day 9: 扩展机制](#day-9-扩展机制)
  - [Day 10: 综合项目](#day-10-综合项目)
- [附录与资源](#附录与资源)

---

## 学习前准备

### 环境搭建

```bash
# 1. 克隆或进入SQLite仓库
cd /home/dev/sqlite

# 2. 创建构建目录
mkdir -p build && cd build

# 3. 配置（调试模式）
../configure --all --debug CFLAGS='-O0 -g3 -Wall'

# 4. 编译核心组件
make sqlite3          # 命令行工具
make testfixture      # 测试框架
make sqlite3.c        # 单文件版本

# 5. 验证安装
./sqlite3 --version
```

### 推荐工具

- **调试器**: GDB 或 LLDB
- **编辑器**: VSCode（带C/C++扩展）或Vim
- **可视化**: DB Browser for SQLite
- **性能分析**: Valgrind、perf

### 学习资源

```
仓库文件：
├── src/            # 源代码（125个.c文件）
├── test/           # 测试用例
├── doc/            # 文档
├── tool/           # 工具脚本
└── ext/            # 扩展模块

核心文件（必读）：
1. README.md                    # 项目概览
2. src/sqliteInt.h              # 内部数据结构
3. src/btreeInt.h               # B-tree文件格式
4. src/vdbeInt.h                # 虚拟机内部
5. doc/arch.html（线上）        # 架构文档
```

---

## 第一周：核心架构

---

### Day 1: 整体架构与数据流

**学习目标**
- ✅ 理解SQLite的分层架构
- ✅ 掌握SQL执行的完整流程
- ✅ 熟悉核心数据结构

#### 上午：架构剖析（2小时）

**1.1 架构层次图**

```
┌─────────────────────────────────────────────────────┐
│              应用程序层 (Application)               │
├─────────────────────────────────────────────────────┤
│           接口层 (Interface - sqlite3.h)            │
│  • sqlite3_open()   • sqlite3_exec()                │
│  • sqlite3_prepare() • sqlite3_step()               │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│                  编译器层 (Compiler)                │
├─────────────────────────────────────────────────────┤
│  Tokenizer (分词器)         [tokenize.c]            │
│    └─ 将SQL文本分解为tokens                         │
│                                                     │
│  Parser (语法分析器)        [parse.y → parse.c]     │
│    └─ 构建抽象语法树 (AST)                          │
│                                                     │
│  Code Generator (代码生成)  [build.c, select.c]     │
│    ├─ WHERE优化器          [where.c]                │
│    ├─ 表达式处理           [expr.c]                 │
│    └─ 生成VDBE字节码                                │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│              虚拟机层 (Virtual Machine)             │
├─────────────────────────────────────────────────────┤
│  VDBE (Virtual Database Engine)  [vdbe.c]          │
│    ├─ 字节码执行引擎                                │
│    ├─ 寄存器管理            [vdbemem.c]             │
│    ├─ 排序器                [vdbesort.c]            │
│    └─ 游标管理                                      │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│               存储引擎层 (Storage Engine)           │
├─────────────────────────────────────────────────────┤
│  B-tree Manager                  [btree.c]          │
│    ├─ 表的B-tree（rowid为键）                       │
│    ├─ 索引的B-tree（索引列为键）                    │
│    └─ 游标操作（seek, next, insert, delete）       │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│                事务层 (Transaction)                 │
├─────────────────────────────────────────────────────┤
│  Pager (页面缓存器)          [pager.c]              │
│    ├─ 页面缓存管理          [pcache.c, pcache1.c]  │
│    ├─ 事务日志              [journal/WAL]           │
│    ├─ 锁管理                                        │
│    └─ 崩溃恢复                                      │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│               OS接口层 (OS Interface)               │
├─────────────────────────────────────────────────────┤
│  VFS (Virtual File System)                          │
│    ├─ Unix实现             [os_unix.c]              │
│    ├─ Windows实现          [os_win.c]               │
│    └─ 内存/自定义实现                               │
└─────────────────────────────────────────────────────┘
                        ↓
                  磁盘文件 (.db)
```

**1.2 核心数据结构**

阅读并理解 `src/sqliteInt.h` 中的关键结构：

```c
// 数据库连接对象（每个连接一个）
struct sqlite3 {
  sqlite3_vfs *pVfs;           // 使用的VFS
  Db *aDb;                     // 所有数据库（main, temp, attached）
  int nDb;                     // 数据库数量
  u32 mDbFlags;                // 数据库标志
  u64 flags;                   // 连接标志
  i64 lastRowid;               // 最后插入的rowid
  Schema *pDfltSchema;         // 默认schema
  sqlite3_mutex *mutex;        // 线程互斥锁
  // ... 更多字段
};

// 解析器上下文（编译一条SQL时使用）
struct Parse {
  sqlite3 *db;                 // 数据库连接
  char *zErrMsg;               // 错误消息
  Vdbe *pVdbe;                 // 正在生成的VDBE程序
  int rc;                      // 返回码
  u8 colNamesSet;              // 列名已设置
  u8 nTempReg;                 // 临时寄存器数量
  Table *pNewTable;            // CREATE TABLE正在创建的表
  // ... 更多字段
};

// 虚拟机/预编译语句
struct Vdbe {
  sqlite3 *db;                 // 数据库连接
  Op *aOp;                     // 指令数组
  Mem *aMem;                   // 寄存器数组
  Mem **apArg;                 // 参数数组
  VdbeCursor **apCsr;          // 游标数组
  int pc;                      // 程序计数器（下一条要执行的指令）
  int nOp;                     // 指令总数
  int nMem;                    // 寄存器总数
  // ... 更多字段
};

// 表定义
struct Table {
  char *zName;                 // 表名
  Column *aCol;                // 列数组
  Index *pIndex;               // 索引链表
  int nCol;                    // 列数
  u32 tabFlags;                // 表标志（是否有ROWID等）
  Pgno tnum;                   // B-tree根页号
  // ... 更多字段
};
```

**1.3 SQL执行流程实例**

让我们通过一个具体例子理解整个流程：

```sql
SELECT name, age FROM users WHERE age > 18 ORDER BY age LIMIT 10;
```

**执行步骤详解：**

```
第1步：接口层调用
  应用: sqlite3_prepare_v2(db, sql, -1, &stmt, NULL);

第2步：词法分析 (tokenize.c)
  输入: "SELECT name, age FROM users WHERE age > 18..."
  输出: [TK_SELECT, TK_ID("name"), TK_COMMA, TK_ID("age"),
         TK_FROM, TK_ID("users"), TK_WHERE, ...]

第3步：语法分析 (parse.y → parse.c)
  构建AST：
    SelectStmt
    ├─ ResultColumns: [name, age]
    ├─ FROM: users
    ├─ WHERE: age > 18
    ├─ ORDER BY: age
    └─ LIMIT: 10

第4步：代码生成 (select.c, where.c)
  - 分析WHERE条件
  - 选择访问路径（全表扫描 或 索引扫描）
  - 生成VDBE字节码

第5步：VDBE字节码（简化）
  addr  opcode         p1    p2    p3    p4
  0     Init           0     15    0
  1     OpenRead       0     2     0     3       # 打开表users
  2     Rewind         0     12    0              # 移到第一条记录
  3       Column       0     2     1              # 读取age列
  4       Integer      18    2     0              # 常量18
  5       Gt           2     11    1              # if age <= 18 goto 11
  6       Column       0     0     3              # 读取name列
  7       Column       0     2     4              # 读取age列
  8       MakeRecord   3     2     5              # 创建记录
  9       SorterInsert 1     5     0              # 插入到排序器
  10    Next           0     3     0              # 下一条记录
  11    SorterSort     1     12    0              # 排序
  12      SorterData   1     6     0              # 取排序后的数据
  13      ResultRow    3     2     0              # 返回结果
  14      SorterNext   1     12    0              # 排序器下一条
  15    Halt           0     0     0

第6步：VDBE执行 (vdbe.c)
  - 初始化寄存器和游标
  - 逐条执行字节码
  - 调用B-tree API读取数据

第7步：B-tree操作 (btree.c)
  - 打开表的根页面
  - 遍历B-tree叶子节点
  - 读取每条记录

第8步：Pager读取页面 (pager.c)
  - 检查页面缓存
  - 如果缓存未命中，从磁盘读取
  - 加锁（SHARED锁用于读）

第9步：OS层文件I/O (os_unix.c)
  - pread() 系统调用读取4KB页面
  - 返回页面数据

第10步：返回结果
  - VDBE返回每一行到应用
  - 应用调用 sqlite3_step() 获取下一行
```

#### 下午：动手实践（2小时）

**实验1：观察字节码生成**

```bash
cd build
./sqlite3 test.db

# 创建测试表
sqlite> CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT, age INTEGER);
sqlite> INSERT INTO users VALUES(1, 'Alice', 25), (2, 'Bob', 17), (3, 'Charlie', 30);

# 查看字节码
sqlite> .explain
sqlite> EXPLAIN SELECT name, age FROM users WHERE age > 18;
```

**练习题1**: 分析字节码，回答以下问题：
1. 第一条指令是什么？它的作用是？
2. 哪条指令打开了表的游标？
3. 如何实现WHERE条件的过滤？
4. 结果是如何返回的？

**实验2：使用GDB跟踪执行**

```bash
# 编译带调试信息的版本（如果还没有）
gdb ./sqlite3

(gdb) break sqlite3_prepare_v2    # 在prepare处设断点
(gdb) run test.db
sqlite> SELECT * FROM users WHERE age > 18;

(gdb) step                         # 单步执行
(gdb) print *pParse                # 查看Parse结构
(gdb) print *pParse->pVdbe->aOp    # 查看生成的指令
```

**实验3：追踪API调用**

创建文件 `trace_example.c`:

```c
#include <sqlite3.h>
#include <stdio.h>

// 追踪回调
void trace_callback(void *ctx, const char *sql) {
    printf("执行SQL: %s\\n", sql);
}

int main() {
    sqlite3 *db;
    sqlite3_open("test.db", &db);

    // 设置追踪
    sqlite3_trace(db, trace_callback, NULL);

    // 执行查询
    sqlite3_exec(db, "SELECT * FROM users", NULL, NULL, NULL);

    sqlite3_close(db);
    return 0;
}
```

编译运行：
```bash
gcc trace_example.c -lsqlite3 -o trace_example
./trace_example
```

#### 晚间作业（1小时）

1. **阅读作业**：
   - 阅读 `README.md` 第304-390行（"How It All Fits Together"）
   - 阅读 `src/sqliteInt.h:1-500` 理解核心结构

2. **思考题**：
   - SQLite为什么不使用线程池？
   - 为什么VDBE使用字节码而不是直接执行SQL？
   - B-tree为什么适合数据库存储？

3. **预习**：
   - 浏览 `src/parse.y:1-100`
   - 了解Lemon解析器生成器

**第1天总结**

今天我们学习了：
- ✅ SQLite的9层架构
- ✅ 核心数据结构（sqlite3, Parse, Vdbe, Table）
- ✅ SQL从文本到执行的完整流程
- ✅ 使用工具查看和调试SQLite

明天我们将深入学习SQL解析器和Lemon工具。

---

### Day 2: SQL解析器深入

**学习目标**
- ✅ 理解词法分析和语法分析
- ✅ 掌握Lemon解析器生成器
- ✅ 学会阅读和修改parse.y

#### 上午：Lemon解析器原理（2小时）

**2.1 为什么选择Lemon？**

对比Yacc/Bison：

| 特性 | Yacc/Bison | Lemon |
|------|-----------|--------|
| 线程安全 | ❌ 使用全局变量 | ✅ 可重入 |
| 内存管理 | ⚠️ 需手动管理 | ✅ 自动析构 |
| 错误处理 | 基本 | 更好 |
| 性能 | 好 | 更好 |
| 代码大小 | 较大 | 较小 |

**2.2 Lemon工作流程**

```
src/parse.y (语法定义)
     ↓
tool/lemon.c (解析器生成器)
     ├─ 读取语法规则
     ├─ 构建LALR(1)状态机
     ├─ 生成解析表
     └─ 使用tool/lempar.c作为模板
     ↓
parse.c (生成的C代码)
parse.h (生成的头文件)
parse.out (状态机描述)
```

**2.3 parse.y 文件结构**

让我们详细分析parse.y的各个部分：

```c
// ============ 第1部分：头部代码 ============
%include {
#include "sqliteInt.h"
// 这部分代码会被原样复制到parse.c开头
}

// ============ 第2部分：配置指令 ============
%token_type {Token}              // Token类型
%token_prefix TK_                // Token前缀（如TK_SELECT）
%default_type {Token}            // 默认非终结符类型
%extra_context {Parse *pParse}  // 额外参数传递给所有规约动作

// 栈配置
%stack_size 50
%stack_size_limit parserStackSizeLimit

// 内存管理
%realloc parserStackRealloc
%free parserStackFree

// ============ 第3部分：运算符优先级 ============
%left OR.                        // 左结合，低优先级
%left AND.
%right NOT.
%left IS MATCH LIKE_KW BETWEEN IN NE EQ.
%left GT LE LT GE.
%right ESCAPE.
%left BITAND BITOR LSHIFT RSHIFT.
%left PLUS MINUS.
%left STAR SLASH REM.
%left CONCAT.
%left COLLATE.
%right BITNOT.                   // 右结合，高优先级

// ============ 第4部分：语法规则 ============

// 顶层命令
cmd ::= select.                  // SQL命令可以是SELECT

// SELECT语句的完整语法
select(A) ::= SELECT(S) selcollist(W) from(X) where_opt(Y)
              groupby_opt(P) having_opt(Q) orderby_opt(Z) limit_opt(L). {
  // 归约动作：当匹配到这个规则时执行
  A.pSelect = sqlite3SelectNew(pParse, W, X, Y, P, Q, Z,
                                SF_SelectNormal, L);
}

// SELECT子句
selcollist(A) ::= sclp(X) expr(Y) as(Z). {
  // 添加一个列到列表
  A = sqlite3ExprListAppend(pParse, X, Y);
  if( Z.n>0 ) sqlite3ExprListSetName(pParse, A, &Z, 1);
}

selcollist(A) ::= sclp(X) STAR. {
  // SELECT * 的情况
  Expr *p = sqlite3Expr(pParse->db, TK_ASTERISK, 0);
  A = sqlite3ExprListAppend(pParse, X, p);
}

// FROM子句
from(A) ::= FROM seltablist(X). {A = X;}

// WHERE子句
where_opt(A) ::= .                {A = 0;}  // 可选的WHERE
where_opt(A) ::= WHERE expr(X).   {A = X;}

// 表达式规则
expr(A) ::= expr(X) AND expr(Y). {
  A = sqlite3ExprAnd(pParse, X, Y);
}

expr(A) ::= expr(X) PLUS expr(Y). {
  A = sqlite3PExpr(pParse, TK_PLUS, X, Y);
}

// ... 还有几百条规则
```

**2.4 状态机示例**

Lemon生成LALR(1)状态机。查看 `parse.out` 文件：

```
State 0:
  (0) input ::= * cmdlist
  (1) cmdlist ::= * cmdlist ecmd
  (2) cmdlist ::= * ecmd

  SELECT        shift  23
  CREATE        shift  45
  ...

State 23:  (进入SELECT处理)
  (150) cmd ::= SELECT * selcollist from where_opt...

  STAR          shift  67
  ID            shift  89
  ...
```

#### 下午：词法分析与实践（2小时）

**2.5 Tokenizer工作原理**

查看 `src/tokenize.c`:

```c
// 主要函数
int sqlite3GetToken(const unsigned char *z, int *tokenType){
  int i, c;
  switch( *z ){
    case ' ': case '\\t': case '\\n': case '\\f': case '\\r': {
      // 跳过空白
      for(i=1; sqlite3Isspace(z[i]); i++){}
      *tokenType = TK_SPACE;
      return i;
    }
    case '-': {
      if( z[1]=='-' ){
        // 注释 --
        for(i=2; z[i] && z[i]!='\\n'; i++){}
        *tokenType = TK_SPACE;
        return i;
      }
      *tokenType = TK_MINUS;
      return 1;
    }
    case '(': {
      *tokenType = TK_LP;
      return 1;
    }
    // ... 处理各种token
    case 'a': case 'b': ... case 'z':
    case 'A': case 'B': ... case 'Z': {
      // 标识符或关键字
      int nId;
      for(nId=1; IdChar(z[nId]); nId++){}
      *tokenType = keywordCode((char*)z, nId);  // 检查是否是关键字
      return nId;
    }
  }
}
```

**关键字识别**（使用完美哈希）：

查看自动生成的 `keywordhash.h`:

```c
// 完美哈希函数
static unsigned int sqlite3KeywordHash(const char *z, int n){
  static const unsigned char aHash[127] = {
    76, 105, 117, 74, 105, 102, ...  // 哈希表
  };
  unsigned int h = 0;
  if( n<=0 ) return 0;
  h = aHash[z[0]&0x7f];
  for(i=1; i<n; i++) h += aHash[z[i]&0x7f];
  return h;
}

// 关键字查找
int sqlite3KeywordCode(const char *z, int n){
  static const char * const azKeywordText[] = {
    "SELECT", "FROM", "WHERE", ...
  };
  static const unsigned char aLen[] = {6, 4, 5, ...};

  int id = sqlite3KeywordHash(z, n);
  if( id<127 && sqlite3_strnicmp(z, azKeywordText[id], n)==0 ){
    return aCode[id];  // 返回TK_SELECT等
  }
  return TK_ID;  // 不是关键字，是标识符
}
```

**实验4：手动解析SQL**

创建 `tokenize_test.c`:

```c
#include <stdio.h>
#include <string.h>

// 简化版tokenizer
typedef enum {
  TK_SELECT, TK_FROM, TK_WHERE,
  TK_ID, TK_NUMBER, TK_STRING,
  TK_COMMA, TK_STAR, TK_SEMI,
  TK_EOF
} TokenType;

void tokenize(const char *sql) {
  const char *p = sql;
  while(*p) {
    // 跳过空白
    while(*p == ' ' || *p == '\\t' || *p == '\\n') p++;
    if(!*p) break;

    // 识别token
    if(strncmp(p, "SELECT", 6) == 0) {
      printf("TK_SELECT\\n");
      p += 6;
    } else if(strncmp(p, "FROM", 4) == 0) {
      printf("TK_FROM\\n");
      p += 4;
    } else if(*p == '*') {
      printf("TK_STAR\\n");
      p++;
    } else if(*p == ',') {
      printf("TK_COMMA\\n");
      p++;
    }
    // ... 更多规则
  }
}

int main() {
  tokenize("SELECT * FROM users");
  return 0;
}
```

**实验5：修改parse.y添加新语法**

（仅作学习，不要真的修改SQLite）

假设我们想添加一个简单的 `SHOW TABLES` 命令：

```c
// 在parse.y中添加：

// 1. 定义token
%token SHOW TABLES.

// 2. 添加语法规则
cmd ::= SHOW TABLES(X). {
  // 生成显示所有表的代码
  sqlite3BeginParse(pParse, 0);
  // 实际上会调用：SELECT name FROM sqlite_master WHERE type='table'
  sqlite3SelectNew(...);  // 构造SELECT
}

// 3. 重新生成解析器
// make parse.c
```

#### 晚间作业（1小时）

1. **代码阅读**：
   - 完整阅读 `src/parse.y:1-200`
   - 浏览 `tool/lemon.c:1-500` 了解实现

2. **实践任务**：
   ```bash
   # 观察不同SQL的token
   ./sqlite3 test.db
   sqlite> .trace stdout
   sqlite> SELECT * FROM users;
   sqlite> INSERT INTO users VALUES(4, 'Dave', 22);
   sqlite> UPDATE users SET age=23 WHERE id=4;
   ```

3. **思考题**：
   - 为什么使用LALR(1)而不是LR(1)或LL(1)？
   - 完美哈希如何加速关键字识别？
   - 如何处理SQL注释（-- 和 /* */）？

**第2天总结**

今天我们学习了：
- ✅ Lemon解析器的优势和工作原理
- ✅ parse.y文件的结构（配置、规则、动作）
- ✅ Tokenizer如何识别关键字和标识符
- ✅ LALR(1)状态机的基本概念

明天我们将进入存储引擎的核心——B-tree。

---

### Day 3: B-tree存储引擎

**学习目标**
- ✅ 理解B-tree数据结构原理
- ✅ 掌握SQLite的文件格式
- ✅ 学会解析数据库文件

#### 上午：B-tree理论与文件格式（2.5小时）

**3.1 为什么选择B-tree？**

与其他数据结构对比：

| 数据结构 | 查找 | 插入 | 删除 | 顺序遍历 | 磁盘友好 |
|---------|------|------|------|---------|---------|
| 数组 | O(n) | O(n) | O(n) | ✅ O(n) | ✅ |
| 哈希表 | O(1) | O(1) | O(1) | ❌ | ❌ |
| 二叉搜索树 | O(log n) | O(log n) | O(log n) | ✅ O(n) | ❌ 太多I/O |
| **B-tree** | **O(log n)** | **O(log n)** | **O(log n)** | **✅ O(n)** | **✅ 少I/O** |

B-tree的关键优势：
- **磁盘I/O优化**: 每个节点可容纳多个键（对应一个磁盘页）
- **平衡保证**: 所有叶子在同一层，查找性能稳定
- **范围查询高效**: 叶子节点有序链接

**3.2 SQLite文件格式详解**

完整文档在 `src/btreeInt.h:45-300`，这里是核心内容：

```
┌──────────────────────────────────┐
│      数据库文件 = 页面序列        │
└──────────────────────────────────┘

页面编号：1, 2, 3, ... (从1开始，0表示无效)
页面大小：512, 1024, 2048, 4096, 8192, 16384, 32768, 65536字节
默认：4096字节
```

**文件头部（页面1的前100字节）**：

```
偏移   大小   说明
═══════════════════════════════════════
0      16    文件魔数："SQLite format 3\\000"
16     2     页面大小（字节）
              特殊：1表示65536
18     1     写版本（1=旧格式，2=WAL）
19     1     读版本（1=旧格式，2=WAL）
20     1     页尾保留字节数
21     1     最大嵌入payload分数（64）
22     1     最小嵌入payload分数（32）
23     1     叶子payload分数（32）
24     4     文件变更计数器
28     4     数据库大小（页数）
32     4     第一个空闲页
36     4     空闲页总数
40     4     Schema cookie
44     4     Schema格式号（1-4）
48     4     默认页缓存大小
52     4     最大根页（auto-vacuum）
56     4     文本编码（1=UTF-8, 2=UTF-16le, 3=UTF-16be）
60     4     用户版本号
64     4     增量vacuum模式
68     4     Application ID
72     20    保留（全0）
92     4     版本有效号
96     4     SQLite版本号
```

**实验6：解析文件头**

```bash
cd build
./sqlite3 test.db "VACUUM;"  # 整理数据库

# 使用hexdump查看前100字节
hexdump -C test.db | head -10

# 输出示例：
# 00000000  53 51 4c 69 74 65 20 66  6f 72 6d 61 74 20 33 00  |SQLite format 3.|
# 00000010  10 00 01 01 00 40 20 20  00 00 00 03 00 00 00 03  |.....@  ........|
#           ^^^^                    ^^^^^^^^^^  ^^^^^^^^^^
#           页面大小=4096           变更计数=3   页数=3
```

创建解析工具 `dbheader.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

// 读取大端序2字节整数
uint16_t read_be16(FILE *f) {
    uint8_t buf[2];
    fread(buf, 1, 2, f);
    return (buf[0] << 8) | buf[1];
}

// 读取大端序4字节整数
uint32_t read_be32(FILE *f) {
    uint8_t buf[4];
    fread(buf, 1, 4, f);
    return (buf[0] << 24) | (buf[1] << 16) | (buf[2] << 8) | buf[3];
}

int main(int argc, char *argv[]) {
    if(argc < 2) {
        printf("用法: %s <database.db>\\n", argv[0]);
        return 1;
    }

    FILE *f = fopen(argv[1], "rb");
    if(!f) {
        perror("打开文件失败");
        return 1;
    }

    // 读取魔数
    char magic[16];
    fread(magic, 1, 16, f);
    printf("魔数: %s\\n", magic);

    // 页面大小
    uint16_t page_size = read_be16(f);
    if(page_size == 1) page_size = 65536;
    printf("页面大小: %u 字节\\n", page_size);

    // 文件版本
    uint8_t write_ver, read_ver;
    fread(&write_ver, 1, 1, f);
    fread(&read_ver, 1, 1, f);
    printf("写版本: %u, 读版本: %u\\n", write_ver, read_ver);

    // 跳过3字节
    fseek(f, 3, SEEK_CUR);

    // 文件变更计数
    uint32_t change_counter = read_be32(f);
    printf("变更计数器: %u\\n", change_counter);

    // 数据库大小
    uint32_t db_size = read_be32(f);
    printf("数据库大小: %u 页\\n", db_size);

    // 空闲页
    uint32_t first_free = read_be32(f);
    uint32_t num_free = read_be32(f);
    printf("空闲页: %u 个，第一个在 %u\\n", num_free, first_free);

    fclose(f);
    return 0;
}
```

编译运行：
```bash
gcc -o dbheader dbheader.c
./dbheader test.db
```

**3.3 B-tree页面格式**

每个页面都有统一的结构：

```
┌─────────────────────────────┐  ← 页面开始
│   页面头部（8或12字节）      │
├─────────────────────────────┤
│   Cell指针数组               │  每个指针2字节
│   [ptr0] [ptr1] [ptr2] ...   │  指向cell内容区
│   （向下增长）               │
├─────────────────────────────┤
│                              │
│   未分配空间                 │
│                              │
├─────────────────────────────┤
│   （向上增长）               │
│   [cell 2]                   │  Cell内容区
│   [cell 1]                   │  无序排列
│   [cell 0]                   │
└─────────────────────────────┘  ← 页面结束
```

**页面头部格式**：

```
偏移   大小   说明
════════════════════════════════════
0      1     页面类型
              0x02 = 内部索引页
              0x05 = 内部表页
              0x0A = 叶子索引页
              0x0D = 叶子表页
1      2     第一个freeblock的偏移
3      2     页面上的cell数量
5      2     cell内容区起始偏移
7      1     碎片空闲字节数
8      4     右指针（仅内部页）
```

**Cell格式（表叶子页）**：

```c
struct TableLeafCell {
  varint  payload_size;      // Payload总大小
  varint  rowid;             // 行ID
  byte    payload[...];      // 实际数据
  uint32  overflow_page;     // 溢出页（如果payload太大）
};
```

**Varint编码**（变长整数）：

```
编码示例：
0x00          → 0
0x7F          → 127
0x81 0x00     → 128
0x81 0x91 0xD1 0xAC 0x78  → 0x12345678

规则：
- 每字节的最高位是继续标志
- 最多9字节
- 第9字节使用全部8位
```

#### 下午：源码分析与实践（1.5小时）

**3.4 核心数据结构**

```c
// B-tree句柄（一个数据库连接一个）
struct Btree {
  sqlite3 *db;           // 数据库连接
  BtShared *pBt;         // 共享的B-tree数据
  u8 inTrans;            // 事务状态
                        // 0=None, 1=Read, 2=Write
  u8 sharable;           // 是否可共享
  u8 locked;             // 页面锁定状态
  // ...
};

// 共享的B-tree数据（多个连接可共享）
struct BtShared {
  Pager *pPager;         // 页面管理器
  sqlite3 *db;           // 主数据库连接
  BtCursor *pCursor;     // 所有游标链表
  MemPage *pPage1;       // 页面1（文件头+根页）

  u8 openFlags;          // 打开标志
  u8 autoVacuum;         // Auto-vacuum设置
  u8 incrVacuum;         // 增量vacuum
  u8 bDoTruncate;        // 是否需要truncate

  u32 pageSize;          // 页面大小
  u32 usableSize;        // 可用大小（pageSize - 保留字节）
  u16 maxLocal;          // 最大本地payload
  u16 minLocal;          // 最小本地payload
  u16 maxLeaf;           // 叶子页最大payload
  u16 minLeaf;           // 叶子页最小payload
  // ...
};

// B-tree游标
struct BtCursor {
  u8 eState;             // 游标状态（VALID, INVALID等）
  u8 curFlags;           // 标志
  Pgno pgnoRoot;         // 根页号
  CellInfo info;         // 当前cell的信息
  i64 cachedRowid;       // 缓存的rowid
  BtShared *pBt;         // B-tree对象

  // 路径信息（从根到叶子）
  i16 iPage;             // pPage[]数组的索引
  u16 aiIdx[BTCURSOR_MAX_DEPTH];  // 每层的cell索引
  MemPage *pPage;        // 当前页面
  MemPage *apPage[BTCURSOR_MAX_DEPTH];  // 路径上的页面
  // ...
};
```

**3.5 关键函数解析**

```c
// 1. 打开B-tree
int sqlite3BtreeOpen(
  sqlite3_vfs *pVfs,          // VFS接口
  const char *zFilename,      // 文件名
  sqlite3 *db,                // 数据库连接
  Btree **ppBtree,            // [输出]B-tree句柄
  int flags,                  // 打开标志
  int vfsFlags                // VFS标志
) {
  // 1. 分配Btree结构
  // 2. 通过Pager打开文件
  // 3. 读取文件头
  // 4. 验证魔数
  // 5. 初始化共享数据
}

// 2. 创建游标
int sqlite3BtreeCursor(
  Btree *p,                   // B-tree
  Pgno iTable,                // 表的根页号
  int wrFlag,                 // 写标志
  struct KeyInfo *pKeyInfo,   // 索引键信息
  BtCursor *pCur              // [输出]游标
) {
  // 1. 初始化游标结构
  // 2. 设置根页
  // 3. 加入游标链表
}

// 3. 移动游标到指定键
int sqlite3BtreeMoveto(
  BtCursor *pCur,             // 游标
  const void *pKey,           // 查找的键
  i64 nKey,                   // 键长度（表用rowid）
  int bias,                   // 偏向(-1,0,+1)
  int *pRes                   // [输出]比较结果
) {
  // 1. 从根页开始
  // 2. 二分查找当前页的cell
  // 3. 如果是内部页，跟随指针到子页
  // 4. 重复直到叶子页
  // 5. 返回比较结果
}

// 4. 读取当前cell的数据
int sqlite3BtreePayload(
  BtCursor *pCur,             // 游标
  u32 offset,                 // payload内偏移
  u32 amt,                    // 要读取的字节数
  void *pBuf                  // [输出]缓冲区
) {
  // 1. 定位到cell
  // 2. 解析payload头
  // 3. 从页面复制数据
  // 4. 如果有溢出页，跟随链表
}
```

**实验7：追踪B-tree操作**

```bash
# 使用SQLite的调试功能
./sqlite3 test.db
sqlite> .trace stdout
sqlite> .eqp on

# 创建表并插入数据
sqlite> CREATE TABLE btree_test(id INTEGER PRIMARY KEY, data TEXT);
sqlite> INSERT INTO btree_test VALUES(1, 'A' || randomblob(100));
sqlite> INSERT INTO btree_test VALUES(2, 'B' || randomblob(100));
...

# 查看B-tree结构
sqlite> PRAGMA page_count;
sqlite> PRAGMA page_size;
sqlite> PRAGMA freelist_count;
```

使用调试器跟踪：

```bash
gdb ./sqlite3
(gdb) break sqlite3BtreeMoveto
(gdb) run test.db
sqlite> SELECT * FROM btree_test WHERE id=5;

(gdb) print *pCur
(gdb) print *pCur->pPage     # 查看当前页面
(gdb) print pCur->iPage      # 查看路径深度
```

#### 晚间作业（1小时）

1. **文件分析**：
   ```bash
   # 创建不同大小的数据库观察文件格式
   ./sqlite3 small.db "CREATE TABLE t(x); INSERT INTO t VALUES(1);"
   ./sqlite3 large.db "CREATE TABLE t(x);"
   # 插入大量数据

   hexdump -C small.db | head -20
   hexdump -C large.db | head -20
   # 对比文件头
   ```

2. **思考题**：
   - B-tree的最大深度是多少？（提示：BTCURSOR_MAX_DEPTH）
   - 为什么使用varint编码？
   - 什么情况下会使用溢出页？

3. **阅读**：
   - 完整阅读 `src/btreeInt.h:1-300`
   - 浏览 `src/btree.c:1-500`

**第3天总结**

今天我们学习了：
- ✅ B-tree相比其他数据结构的优势
- ✅ SQLite完整的文件格式规范
- ✅ 页面结构和cell格式
- ✅ B-tree核心数据结构和API

明天我们将学习页面缓存和事务管理。

---

### Day 4: 页面管理器

**学习目标**
- ✅ 理解页面缓存机制
- ✅ 掌握事务ACID实现
- ✅ 学习锁协议和WAL模式

#### 上午：Pager架构（2.5小时）

**4.1 Pager的三大职责**

```
┌──────────────────────────────┐
│         Pager职责            │
├──────────────────────────────┤
│ 1. 页面缓存                  │
│    - LRU缓存策略             │
│    - 脏页管理                │
│    - 页面引用计数            │
├──────────────────────────────┤
│ 2. 事务管理                  │
│    - ACID保证                │
│    - 日志（Journal/WAL）     │
│    - 回滚/提交               │
├──────────────────────────────┤
│ 3. 并发控制                  │
│    - 5级锁协议               │
│    - 多进程协调              │
│    - 死锁预防                │
└──────────────────────────────┘
```

**4.2 页面状态机**

详见 `src/pager.c:135-180`：

```
状态转换图：

        OPEN  ←─────────┐
         │              │
         │ pagerBegin   │ 读事务结束
         ↓              │
       READER ──────────┤
         │              │
         │ 开始写       │
         ↓              │
   WRITER_LOCKED        │
         │              │
         │ 修改页面     │
         ↓              │
   WRITER_CACHEMOD ─────┤
         │              │
         │ 写入磁盘     │ 错误
         ↓              │
    WRITER_DBMOD ───────┼→ ERROR
         │              │
         │ 提交准备     │
         ↓              │
  WRITER_FINISHED       │
         │              │
         └──────────────┘

状态说明：
- OPEN: 初始状态，未打开事务
- READER: 读事务，持有SHARED锁
- WRITER_LOCKED: 获得RESERVED锁，准备写
- WRITER_CACHEMOD: 缓存中有脏页
- WRITER_DBMOD: 已写入数据库文件
- WRITER_FINISHED: 写事务完成，准备提交
- ERROR: 错误状态，需要回滚
```

**(待续...)**

由于内容很长，我会继续完善后续的第4-10天内容。让我先创建这个文件，然后创建补充材料。


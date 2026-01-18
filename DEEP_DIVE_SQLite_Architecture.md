# SQLite 架构深度解析：从 SQL 到执行

> 本文档将深入讲解 SQLite 的完整架构，结合实际源码，帮助你理解数据库系统是如何工作的。

---

# 目录

1. [整体架构概览](#1-整体架构概览)
2. [数据库连接生命周期](#2-数据库连接生命周期)
3. [语句准备流程](#3-语句准备流程)
4. [VDBE 执行引擎深度解析](#4-vdbe-执行引擎深度解析)
5. [查询规划算法](#5-查询规划算法)
6. [事务生命周期](#6-事务生命周期)
7. [Schema 管理](#7-schema-管理)
8. [架构设计模式总结](#8-架构设计模式总结)

---

# 1. 整体架构概览

## 1.1 分层架构图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        用户 API 层                        │
│                 sqlite3_open(), sqlite3_exec()                 │
├─────────────────────────────────────────────────────────────────────────┤
│                    Statement 接口层                       │
│           sqlite3_prepare(), sqlite3_step(), sqlite3_finalize()      │
├─────────────────────────────────────────────────────────────────────────┤
│                    编译器层                │
│      解析器 → 代码生成器 → VDBE 编译器               │
├─────────────────────────────────────────────────────────────────────────┤
│                   执行引擎层 (VDBE)                        │
│            操作码分发 → 寄存器管理 → 游标管理           │
├─────────────────────────────────────────────────────────────────────────┤
│                  存储引擎层                              │
│         B-Tree ← Pager ← VFS ← 操作系统                 │
└─────────────────────────────────────────────────────────────────────────┘
```

## 1.2 数据流向图

```
用户 SQL 输入
    ↓
┌─────────────────────────────┐
│  sqlite3_prepare()     │  词法分析
├─────────────────────────────┤ │  语法分析 (parse.y)
│   Tokenizer (tokenize.c)  │  ↓ 构建语法树
├─────────────────────────────┤  │
│   Parser (parse.c)        │  ↓
├─────────────────────────────┤  │ 语义分析与优化
│   Code Gen (build.c,      │
│   where.c, select.c)     │  ↓ 生成 VDBE 程序
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│  VDBE 程序             │  程序准备与优化
├─────────────────────────────┤  │  分配寄存器和游标
│   sqlite3VdbeMakeReady()  │
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│  sqlite3_step()          │  循环执行操作码
├─────────────────────────────┤  │  操作码分发
│   switch (opcode) {      │
│     case OP_Column:       │  │ 读取列值
│     case OP_Add:          │  │  算术运算
│     case OP_Next:         │  │  移动游标
│     ...                  │  │
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│  B-Tree 操作              │  实际数据访问
├─────────────────────────────┤  │  sqlite3BtreeColumn()
│   sqlite3BtreeInsert()    │  sqlite3BtreeMoveto()
│   sqlite3BtreeDelete()     │
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│  Pager 层                │  页面缓存与事务
├─────────────────────────────┤  │  sqlite3PagerGet()
│   sqlite3PagerWrite()       │  SQLite3PagerCommit()
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│  VFS 层                  │  文件 I/O
├─────────────────────────────┤  │  unixRead()
│   unixWrite()             │  unixSync()
└─────────────────────────────┘
```

---

# 2. 数据库连接生命周期

## 2.1 sqlite3_open() 入口点

SQLite 提供了三个主要的打开函数：

```c
// src/main.c
int sqlite3_open(const char *zFilename, sqlite3 **ppDb);
int sqlite3_open_v2(const char *zFilename, int flags, const char *zVfs, sqlite3 **ppDb);
int sqlite3_open16(const char *zFilename, int flags, const char *zVfs, sqlite3 **ppDb);
```

最终都调用核心函数 `openDatabase()`：

```c
// src/main.c
static int openDatabase(
  const char *zFilename,  // 数据库文件名
  sqlite3 **ppDb           // 输出：数据库句柄
  int flags               // 打开标志
){
  sqlite3 *db;
  int isThreadsafe;
  int rc = SQLITE_OK;

  // 步骤 1：分配数据库句柄
  db = sqlite3MallocZero( sizeof(*db));
  if( !db ){
    return SQLITE_NOMEM;
  }

  // 步骤 2：线程安全设置
  if( sqlite3GlobalConfig.bCoreMutex==0 ){
    isThreadsafe = 0;
  }else if( flags & SQLITE_OPEN_NOMUTEX ){
    isThreadsafe = 0;
  }else if( flags & SQLITE_OPEN_FULLMUTEX ){
    isThreadsafe = 1;
  }else{
    isThreadsafe = 0;
  }

  // 步骤 3：分配互斥锁
  if( isThreadsafe ){
    db->mutex = sqlite3MutexAlloc(SQLITE_MUTEX_RECURSIVE);
  }else{
    db->mutex = sqlite3MutexAlloc(SQLITE_MUTEX_FAST);
  }

  // 步骤 4：初始化数据库结构
  db->nDb = 2;  // 主数据库 + 临时数据库
  db->aDb = db->aDbStatic;  // 使用静态数组
  db->aDb[0].pBt = 0;
  db->aDb[1].pBt = 0;

  // 步骤 5：自动提交标志
  db->autoCommit = 1;

  // 步骤 6：打开数据库文件
  rc = sqlite3BtreeOpen(0, zFilename, &db->aDb[0].pBt);

  if( rc != SQLITE_OK ){
    sqlite3DbFree(db);
    return rc;
  }

  // 步骤 7：设置输出参数
  *ppDb = db;

  return SQLITE_OK;
}
```

## 2.2 数据库句柄结构 (sqlite3)

```c
// src/sqliteInt.h
struct sqlite3 {
  // === 核心子系统 ===
  sqlite3_vfs *pVfs;      // 虚拟文件系统接口
  struct Vdbe *pVdbe;       // 当前活跃的虚拟机列表
  CollSeq *pDfltColl;     // 默认排序序列
  sqlite3_mutex *mutex;     // 连接互斥锁

  // === 数据库后端 ===
  Db aDb[2];                // 最多两个数据库：主数据库 + 临时数据库
  int nDb;                   // 当前使用的数据库数量

  // === 连接状态 ===
  u32 mDbFlags;               // 数据库标志
  u64 flags;                   // 用户设置的标志
  i64 lastRowid;              // 最后插入的 ROWID

  // === 扩展接口 ===
  void *pExt;                 // 扩展数据
  void (*xExtFree)(void*); // 扩展释放函数

  // === 辅助字段 ===
  int errCode;                 // 最后错误码
  int errMask;                 // 错误掩码
  const char *zErrMsg;      // 错误消息
};
```

## 2.3 数据库后端 (Db)

```c
// src/sqliteInt.h
struct Db {
  // === B-Tree 接口 ===
  Btree *pBt;                 // B-Tree 句柄
  Schema *pSchema;           // Schema 对象
  u8 inTransaction;           // 是否在事务中
  u8 safety_level;            // PRAGMA synchronous 设置

  // === Schema 缓存 ===
  char *zDbSName;           // 数据库名称 ("main", "temp")
  u8 schema_cookie;            // Schema 版本 cookie
};
```

### 连接创建的完整流程

```
用户调用: sqlite3_open("test.db", &db)
         ↓
1. openDatabase() 分配 sqlite3 结构
         ↓
2. 设置线程安全模式（根据 flags）
         ↓
3. 创建/获取互斥锁
         ↓
4. 初始化 Db[0] 和 Db[1]（主数据库和临时数据库）
         ↓
5. 调用 sqlite3BtreeOpen() 打开数据库文件
         ↓
   - VFS → 打开文件描述符
   - Btree → 打开第一页
   - Schema → 读取 sqlite_master 表
         ↓
6. 返回数据库句柄给用户
         ↓
用户现在可以: sqlite3_prepare(db, "SELECT ...")
```

---

# 3. 语句准备流程

## 3.1 准备流程总览

```
┌─────────────────────────────────────────────────────────────────────┐
│  sqlite3_prepare()                                    │
├─────────────────────────────────────────────────────────────────────┤
│  1. sqlite3LockAndPrepare()                           │
│     - 检查互斥锁                                 │
│     - 重复处理 schema 变化                           │
│     - 调用 sqlite3Prepare()                        │
├─────────────────────────────────────────────────────────────────────┤
│  2. sqlite3Prepare()                                │
│     a. 初始化解析上下文                              │
│     b. 运行解析器构建语法树                         │
│     c. 执行代码生成器                                  │
│     d. 准备 VDBE 程序                              │
├─────────────────────────────────────────────────────────────────────┤
│  3. 返回准备好的语句给用户                            │
└─────────────────────────────────────────────────────────────────────┘
```

## 3.2 sqlite3Prepare() 源码详解

```c
// src/prepare.c
static int sqlite3Prepare(
  sqlite3 *db,              // 数据库连接
  const char *zSql,          // SQL 语句
  int nBytes,                // SQL 字节长度
  u32 prepFlags,            // 准备标志
  Vdbe *pReprepare,          // 重用之前的 VDBE（可选）
  sqlite3_stmt **ppStmt,    // 输出：准备好的语句
  const char **pzTail        // 输出：未解析的 SQL 尾部
){
  Parse sParse;              // 解析上下文
  int rc = SQLITE_OK;

  // === 步骤 1：初始化解析上下文 ===
  memset(&sParse, 0, PARSE_HDR_SZ);
  sParse.db = db;

  // 设置解析限制
  sParse.nMaxVar = 0;
  sParse.nVar = 0;
  sParse.nzVar = 0;

  // === 步骤 2：运行解析器 ===
  // Lemon 生成的解析器
  rc = sqlite3RunParser(&sParse, zSql);

  if( rc != SQLITE_OK ){
    // 解析失败，返回错误
    return rc;
  }

  // === 步骤 3：保存 SQL 文本（如果需要） ===
  // 用于 sqlite3_sql() 函数
  if( db->init.busy==0 ){
    // 只有在没有进行 schema 变更时保存
    sqlite3VdbeSetSql(sParse.pVdbe, zSql,
                       (int)(sParse.zTail-zSql), prepFlags);
  }

  // === 步骤 4：返回语句 ===
  // VDBE 对象包含准备好的程序
  *ppStmt = (sqlite3_stmt*)sParse.pVdbe;

  // 设置 pzTail 指向剩余的 SQL
  if( pzTail && sParse.zTail[0] ){
    *pzTail = &sParse.zTail[0];
  }

  return SQLITE_OK;
}
```

### 解析上下文 (Parse)

```c
// src/sqliteInt.h
struct Parse {
  // === 连接与内存 ===
  sqlite3 *db;              // 关联的数据库连接
  int nVar;                   // 参数数量 (?1, ?2...)
  int nzVar;                  // 命名参数数量 (:name, :age)
  int nVar;                   // 参数索引表大小

  // === 解析结果 ===
  Table *pNewTable;          // 新创建的表
  Trigger *pNewTrigger;        // 新创建的触发器
  int nErr;                    // 解析错误数量

  // === VDBE 准备 ===
  Vdbe *pVdbe;               // 虚拟机实例
  u8 explain;                // 是否处于 EXPLAIN 模式

  // === Schema 修改跟踪 ===
  int nTableLock;              // Schema 锁计数
  const char *zErrMsg;      // 错误消息
  int rc;                     // 结果码

  // 解析临时空间
  u8 *aLookaside;            // 快速分配缓冲区
  u8 *aTemp;                // 临时分配缓冲区
  Lookaside lookaside;         // 旁路分配器
};
```

## 3.3 从语法树到 VDBE 代码

代码生成器遍历解析树并生成操作码：

```c
// src/build.c - SELECT 语句处理
void sqlite3Select(
  Parse *pParse,           // 解析上下文
  Select *p,               // SELECT 语法树
  SelectDest *pDest          // 结果目的地
){
  Vdbe *v = pParse->pVdbe;   // VDBE 实例

  // === 步骤 1：准备结果寄存器 ===
  int nResultCol = p->pEList->nExpr;
  if( pDest->eDest==SRT_Callback ){
    // 回调模式：分配寄存器用于输出
    pParse->nMem += nResultCol;
  }

  // === 步骤 2：生成 FROM 子句代码 ===
  // 打开源表游标
  pParse->iSelectTab = 0;
  sqlite3SrcListAssignCursors(pParse, p->pSrc);

  // 生成游标打开操作码
  for(i=0; i<p->pSrc->nSrc; i++){
    Table *pTab = p->pSrc->a[i].pTab;
    sqlite3OpenCursor(pParse, pTab, &p->pSrc->a[i].iCursor);
  }

  // === 步骤 3：生成 WHERE 子句代码 ===
  if( p->pWhere ){
    Expr *pWhere = p->pWhere;

    // 优化 WHERE 子句
    pWhere = sqlite3ExprOptimize(pParse, pWhere);

    // 生成 WHERE 过滤操作码
    sqlite3WhereCode(pParse, pWhere);
  }

  // === 步骤 4：生成分组/排序代码 ===
  if( p->pGroupBy ){
    sqlite3GroupBy(pParse, p);
  }
  if( p->pOrderBy ){
    sqlite3OrderBy(pParse, p, p->pOrderBy);
  }

  // === 步骤 5：生成结果输出代码 ===
  sqlite3SelectDest(pParse, pDest, nResultCol);

  // === 步骤 6：添加 Halt 操作码 ===
  sqlite3VdbeAddOp0(v, OP_Halt);

  // === 步骤 7：准备 VDBE 执行 ===
  sqlite3VdbeMakeReady(v);
}
```

### WHERE 子句代码生成详解

```c
// src/where.c
int sqlite3WhereCode(
  Parse *pParse,           // 解析上下文
  Expr *pWhere,           // WHERE 表达式
){
  WhereInfo *pWInfo;       // WHERE 规划信息
  Vdbe *v = pParse->pVdbe;

  // === 步骤 1：初始化规划器 ===
  pWInfo = sqlite3WhereBegin(pParse, pWhere);
  pParse->nChangeLevel = 1;

  // === 步骤 2：生成执行循环 ===
  for(i=0; i<pWInfo->nLevel; i++){
    int iCur;
    pWInfo->pParse->nChangeLevel = i + 1;

    // 打开表游标
    for(iCur=0; iCur<pWInfo->nTable; iCur++){
      sqlite3OpenCursor(pWInfo->pParse, pWInfo->apTab[iCur],
                          pWInfo->aiCur[iCur]);
    }

    // 生成 WHERE 条件检查
    sqlite3WhereBeginLoop(pWInfo, i, 0, 0);

    // 生成循环体操作码
    // OP_Column: 读取 WHERE 条件列
    // OP_If: 条件跳转
    // OP_Next: 移动到下一行

    // === 步骤 3：关闭游标 ===
    for(iCur=0; iCur<pWInfo->nTable; iCur++){
      sqlite3VdbeAddOp2(v, OP_Close, pWInfo->aiCur[iCur]);
    }
  }

  return SQLITE_OK;
}
```

---

# 4. VDBE 执行引擎深度解析

## 4.1 VDBE 程序准备 (sqlite3VdbeMakeReady)

在执行之前，VDBE 程序需要经过准备：

```c
// src/vdbe.c
int sqlite3VdbeMakeReady(Vdbe *p){
  // === 步骤 1：解析参数 ===
  resolveP2Values(p);

  // === 步骤 2：优化操作码 ===
  // 移除不必要的操作码
  // 常量折叠
  // 死代码消除
  optimizeCode(p);

  // === 步骤 3：准备寄存器 ===
  // 分析每个寄存器的使用
  // 合并寄存器到最小集合
  resolveRegisterUsage(p);

  // === 步骤 4：计算错误偏移 ===
  // 计算每个可能的错误位置
  computeErrorOffsets(p);

  // === 步骤 5：最终化 ===
  p->nMem = nMem;
  p->nOp = nOp;
  p->magic = VDBE_MAGIC_READY;

  return SQLITE_OK;
}
```

## 4.2 VDBE 执行循环 (sqlite3VdbeExec)

这是整个数据库引擎的核心执行循环：

```c
// src/vdbe.c:929
int sqlite3VdbeExec(Vdbe *p){
  // === 变量初始化 ===
  Op *aOp = p->aOp;          // 操作码数组（常量指针）
  Mem *aMem = p->aMem;       // 寄存器数组
  VdbeCursor **apCsr = p->apCsr; // 游标数组
  int pc = 0;                 // 程序计数器
  int rc = SQLITE_OK;

  // === 主执行循环 ===
  for(pOp=&aOp[pc]; ; pOp++){   // 递增 pc
    nVmStep++;                     // 步骤计数器

    // === 操作码分发 ===
    switch( pOp->opcode ){

    /* === 数据移动操作码 === */
    case OP_Integer:  // 加载整数到寄存器
      aMem[pOp->p2].u.i = pOp->p1;
      aMem[pOp->p2].flags = MEM_Int;
      break;

    case OP_Real:  // 加载实数到寄存器
      aMem[pOp->p2].u.r = pOp->p4.pReal;
      aMem[pOp->p2].flags = MEM_Real;
      break;

    case OP_String8:  // 加载 UTF-8 字符串
      aMem[pOp->p2].z = pOp->p4.z;
      aMem[pOp->p2].n = pOp->p1;
      aMem[pOp->p2].flags = MEM_Str | MEM_Term;
      break;

    case OP_ResultRow:  // 返回一行结果
      p->pResultSet->nData = p->nMem;
      p->pResultSet->azData = &p->aMem[pOp->p1];
      if( p->xCallback ){
        // 调用用户回调
        p->xCallback(p->pOut, p->nMem, p->azData, p->pOutArg);
      }
      break;

    /* === 控制流操作码 === */
    case OP_Goto:  // 无条件跳转
      pc = pOp->p1 - 1;  // 修改循环计数器
      goto op_changed;
      break;

    case OP_If:  // 条件跳转
      // 检查寄存器是否为真
      c = aMem[pOp->p3].flags & MEM_Null;
      if( !c ){
        pc = pOp->p1 - 1;  // 跳转
        goto op_changed;
      }
      break;

    case OP_Halt:  // 停止执行
      return pOp->p1;  // 返回码

    /* === B-Tree 操作码 === */
    case OP_Column:  // 读取列值
      VdbeCursor *pCsr = apCsr[pOp->p1];
      sqlite3VdbeMemSetNull(&aMem[pOp->p3]);  // 清空目标寄存器

      // 调用 B-Tree 列读取函数
      sqlite3BtreeColumn(pCsr, pOp->p2, &aMem[pOp->p3]);
      break;

    case OP_Rowid:  // 读取 ROWID
      VdbeCursor *pCsr = apCsr[pOp->p1];
      sqlite3BtreeKey(pCsr, &aMem[pOp->p3]);
      break;

    case OP_Next:  // 移动到下一行
      VdbeCursor *pCsr = apCsr[pOp->p1];
      rc = sqlite3BtreeNext(pCsr, &res);
      if( res==0 ){
        // 还有数据，跳转继续循环
        pc = pOp->p2 - 1;
      }
      break;

    /* === 聚集操作码 === */
    case OP_AggStep:  // 聚集函数步骤
      Mem *pMem = &aMem[pOp->p1];
      FuncDef *pFunc = pOp->p4.pFunc;

      // 调用聚集函数的 step 方法
      pFunc->xStep(pFunc->pCtx, p->nMem, aMem);
      break;

    case OP_AggFinal:  // 聚集函数完成
      Mem *pMem = &aMem[pOp->p1];
      FuncDef *pFunc = pOp->p4.pFunc;

      // 调用聚集函数的 final 方法
      pFunc->xFinalize(pFunc->pCtx, pMem);
      break;

    /* === 算术操作码 === */
    case OP_Add:
      // 浮点加法
      Mem *pOut = &aMem[pOp->p1];
      Mem *pIn1 = &aMem[pOp->p2];
      Mem *pIn2 = &aMem[pOp->p3];

      sqlite3VdbeMemRealify(pIn1);
      sqlite3VdbeMemRealify(pIn2);
      pOut->u.r = pIn1->u.r + pIn2->u.r;
      pOut->flags = MEM_Real;
      break;
    }

    op_changed:;  // 标签：操作码可能改变了 pc
  }

  return rc;
}
```

## 4.3 操作码执行的关键点

### 4.3.1 操作码结构

每个 VDBE 操作码都有固定的结构：

```c
// src/vdbe.h:55
struct VdbeOp {
  u8 opcode;              // 操作码类型
  signed char p4type;      // p4 参数的类型
  u16 p5;                // 第五个操作数

  int p1;                 // 第一个操作数（常用于寄存器索引）
  int p2;                 // 第二个操作数（常用于跳转目标）
  int p3;                 // 第三个操作数

  union p4union {        // 第四个操作数（可变类型）
    int i;
    void *p;
    char *z;
    i64 *pI64;
    double *pReal;
    FuncDef *pFunc;
    CollSeq *pColl;
    Mem *pMem;
    VTable *pVtab;
    KeyInfo *pKeyInfo;
    u32 *ai;
  } p4;

  int32_t iTreeNode;       // 解析树节点（用于 EXPLAIN）
  int n;                  // p4 的字节数
  char *zComment;         // 注释（用于 EXPLAIN）
};
```

### 4.3.2 寄存器类型系统

```c
// src/vdbeInt.h
#define MEM_Null      0x0001  // NULL 值
#define MEM_Str       0x0002  // 字符串
#define MEM_Int       0x0004  // 整数
#define MEM_Real      0x0008  // 浮点数
#define MEM_Blob      0x0010  // BLOB

// 动态标志
#define MEM_Ephem    0x0080  // 在栈上（需要复制）
#define MEM_Static   0x0040  // 静态字符串（不需要释放）
#define MEM_Dyn      0x0080  // 动态分配（需要释放）

// 类型亲和性
#define SQLITE_AFF_NONE    0
#define SQLITE_AFF_TEXT     1
#define SQLITE_AFF_NUMERIC  2
#define SQLITE_AFF_INTEGER  3
#define SQLITE_AFF_REAL    4
```

### 4.3.3 游标生命周期

```
创建阶段：OP_OpenRead/OP_OpenWrite → 游标初始化
    ↓
使用阶段：OP_Column, OP_Rowid, OP_Next → 读取数据
    ↓
销毁阶段：OP_Close → 释放游标和 B-Tree 锁
```

---

# 5. 查询规划算法

## 5.1 查询规划流程图

```
WHERE 子句
    ↓
┌─────────────────────────────────────────┐
│  1. 分析约束条件               │
│     - 提取 = 条件             │
│     - 提取 < 条件             │
│     - 提取连接条件              │
├─────────────────────────────────────────┤
│  2. 为每个表生成候选访问路径  │
│     WhereLoop: 全表扫描        │
│     WhereLoop: 索引扫描         │
│     WhereLoop: 覆盖索引         │
├─────────────────────────────────────────┤
│  3. 动态规划选择最优连接顺序 │
│     - 枚举所有连接顺序         │
│     - 估计每条路径的成本         │
│     - 选择成本最低的路径         │
├─────────────────────────────────────────┤
│  4. 生成 VDBE 代码             │
│     - 按选定顺序打开游标       │
│     - 插入 WHERE 条件检查         │
│     - 生成输出循环             │
└─────────────────────────────────────────┘
```

## 5.2 WhereLoop 候选生成

```c
// src/where.c
static int whereLoopAddBtree(WhereLoopBuilder *pBuilder,
                                   WhereInfo *pWInfo){
  WhereLoop *pNew;
  Table *pTab = pBuilder->pTabList->a[pBuilder->iFrom];
  int rc = SQLITE_OK;

  // === 生成全表扫描候选 ===
  pNew = sqlite3WhereMalloc(pWInfo, sizeof(WhereLoop));
  pNew->iTab = pBuilder->iFrom;
  pNew->wsFlags = WHERE_IDX_ONLY;  // 使用索引
  pNew->rSetup = 0;

  // 成本估计：
  // rRun: 每行操作成本 (通常 10-20)
  // nOut: 估计输出行数
  if( pTab->nRowLogEst ){
    pNew->rRun = pTab->nRowLogEst;     // 假设扫描每行
    pNew->nOut = pTab->nRowLogEst;
  }else{
    pNew->rRun = 200;                 // 默认估计
    pNew->nOut = 200;
  }

  // 注册候选
  whereLoopInsert(pWInfo, pNew);
  return SQLITE_OK;

  // === 生成索引扫描候选 ===
  for(Index *pIdx = pTab->pIndex; pIdx; pIdx = pIdx->pNext){
    pNew = sqlite3WhereMalloc(pWInfo, sizeof(WhereLoop));
    pNew->iTab = pBuilder->iFrom;
    pNew->pIdx = pIdx;

    // 估计索引选择性
    LogEst nRow, nSelect;
    if( checkConstraintUsability(pIdx, pWInfo, &nRow, &nSelect) ){
      pNew->wsFlags = 0;      // 可以使用索引
      pNew->rSetup = costIndexLookup(pIdx);
      pNew->rRun = nSelect;
    }else{
      pNew->wsFlags = WHERE_IDX_ONLY;  // 索引不可用
    }

    whereLoopInsert(pWInfo, pNew);
  }
}
```

## 5.3 动态规划算法

```c
// src/where.c
static int wherePathSolver(WhereInfo *pWInfo, LogEst nRowEst){
  int i, j, k;                    // 循环变量
  int mxChoice = 0;               // 最大选择数
  LogEst mxCost;                // 最大成本
  int nRowEst = pWInfo->nRow;
  LogEst rCost;
  WhereLoop *pLoop;

  // === 外层循环：每次添加一个表到连接 ===
  for(i=0; i<pWInfo->nTable; i++){
    pWInfo->nRowEst = nRowEst;

    // === 内层循环：选择最优的表添加到路径 ===
    for(j=0; j<=i; j++){
      mxChoice = 0;

      // 对于每个可能的表
      for(k=0; k<pWInfo->nTable; k++){
        if( isPathUsed(pWInfo, k, i) ) continue;  // 表已使用

        // 计算添加这个表后的成本
        rCost = costOfAddingTable(pWInfo, i, k, mxChoice);

        // 更新最佳路径
        if( rCost < mxCost ){
          mxCost = rCost;
          mxChoice = k;
        }
      }

      // 选择最佳表并添加到路径
      addTableToPath(pWInfo, i, mxChoice);
    }

    // 记录最终选择的路径成本
    pWInfo->pFinal->rCost = mxCost;
  }

  return SQLITE_OK;
}
```

### 成本估计模型

```c
// src/whereInt.h
typedef i64_t LogEst;  // 对数形式的成本估计

// 成本公式：
// 总成本 = rSetup + rRun * nOut
// 其中：
// - rSetup: 初始化成本（通常是索引查找）
// - rRun: 每行操作成本
// - nOut: 估计输出行数

// 常见成本值（对数尺度）：
// COST_INDEX_LOOKUP: 10      // 索引 B-Tree 查找
// COST_ROW_SCAN: 25           // 顺序扫描一行
// COST_ROW_ACCESS: 10         // 通过游标访问一行
// COST_DISK_IO: 50            // 磁盘 I/O 成本
```

---

# 6. 事务生命周期

## 6.1 事务状态机

```
    ┌─────────┐
    │  None    │ ← sqlite3PagerBegin()
    └────┬────┘
         │
         ▼
    ┌─────────┐
    │  Reader  │ ← SELECT 语句开始
    └────┬────┘
         │
         ▼ 第一次写操作
    ┌─────────┐
    │  Writer  │ ← sqlite3PagerWrite()
    └────┬────┘
         │
    ┌────┴────┐
    └─→ 检查点 ──┐ 检查点
         ▼           ▼
    ┌─────────┐
    │  Locked   │ ← 获取互斥锁
    └────┬────┘
         │
         ▼ 开始修改
    ┌─────────┐
    │  CacheMod│ ← 修改缓存
    └────┬────┘
         │
    ┌────┴────┐
    └─→ 提交 ──┐ sqlite3PagerCommit()
         ▼           ▼
    ┌─────────┐
    │  Finished │ ← 事务完成
    └──────────┘
```

## 6.2 Pager 层事务管理

```c
// src/pager.c
int sqlite3PagerBegin(Pager *pPager, int eState){
  // 验证状态
  assert( eState==PAGER_OPEN || eState==PAGER_READER );

  // 获取互斥锁
  sqlite3_mutex_enter(pPager->mutex);

  // 标记为读者状态
  pPager->eState = PAGER_READER;
  pPager->nChange = 0;        // 改变计数器

  // ... 等待实际写操作 ...

  return SQLITE_OK;
}
```

## 6.3 写事务处理

```c
// src/pager.c
int sqlite3PagerWrite(Pager *pDbPage){
  Pager *pPager = pDbPage->pPager;

  // 获取互斥锁（写入者锁）
  sqlite3_mutex_enter(pPager->mutex);
  if( !pPager->exclusiveMode ){
    rc = pager_wait_on_lock(pPager, SHARED_LOCK);
    if( rc!=SQLITE_OK ) goto failed;
  }

  // 状态转换：READER → WRITER_CACHEMOD
  pPager->eState = PAGER_WRITER_CACHEMOD;

  // 标记页面为脏页
  pDbPage->flags |= PGHDR_DIRTY;
  pDbPage->flags &= ~PGHDR_NEED_SYNC;

  // 如果是第一次写操作，初始化回滚日志
  if( !pPager->pInJournal ){
    rc = open_journal(pPager);
    if( rc!=SQLITE_OK ) goto failed;
  }

  // ... 等待实际数据写入到页面 ...

  return SQLITE_OK;
}
```

## 6.4 两阶段提交

```c
// src/pager.c
int sqlite3PagerCommitPhaseOne(Pager *pPager, int *pDone){
  int rc = SQLITE_OK;

  // === 阶段 1：同步回滚日志 ===
  // 将所有页面写入磁盘并同步
  rc = syncJournal(pPager);
  if( rc!=SQLITE_OK ) return rc;

  // === 阶段 2：标记日志为完成 ===
  rc = pager_write_segment(pPager, JOURNAL_HDR_SZ, (u8*)JOURNAL_HDR_MAGIC8);
  if( rc!=SQLITE_OK ) return rc;

  // === 阶段 3：写入数据库文件 ===
  // 将所有脏页写入数据库文件
  for(pPg=pPager->pDirty; pPg; pPg=pPg->pDirtyNext){
    rc = pager_write_page(pPager, pPg);
  }

  // === 阶段 4：同步数据库文件 ===
  rc = pager_sync(pPager);
  if( rc!=SQLITE_OK ) return rc;

  // === 阶段 5：清理 ===
  // 删除回滚日志文件
  rc = pager_unlink(pPager->zJournal);
  if( rc!=SQLITE_OK ) return rc;

  // 标记事务完成
  pPager->eState = PAGER_READER;

  return SQLITE_OK;
}
```

---

# 7. Schema 管理

## 7.1 sqlite_master 表结构

Schema 信息存储在一个特殊的系统表中：

```sql
-- sqlite_master 表结构
CREATE TABLE sqlite_master (
    type TEXT,          -- 对象类型: table, index, view, trigger, etc.
    name TEXT,          -- 对象名称
    tbl_name TEXT,      -- 关联表名（对索引和触发器）
    rootpage INTEGER,   -- 根页面编号
    sql TEXT            -- 创建对象的 SQL（对于视图）
);
```

## 7.2 Schema 缓存机制

```c
// src/sqliteInt.h
struct Schema {
  u16 iCookie;           // Schema cookie（版本号）
  u16 file_format;       // 文件格式
  u16 enc;               // 文本编码

  // 哈希表（缓存解析的对象）
  Hash tblHash;          // 表名 → Table 对象
  Hash idxHash;          // 索引名 → Index 对象
  Hash trigHash;         // 触发器名 → Trigger 对象
  Hash viewHash;         // 视图名 → View 对象
  Hash fkeyHash;         // 外键名 → FKey 对象

  VTable *pVTable;     // 链表（虚拟表）
  u32 generation;         // 生成计数器
};
```

## 7.3 表对象 (Table)

```c
// src/sqliteInt.h
struct Table {
  // === 基本信息 ===
  char *zName;            // 表名
  Schema *pSchema;        // 所属 schema

  // === 列定义 ===
  int nCol;               // 列数量
  Column *aCol;           // 列数组
  tRowcnt nRowLogEst;      // 估计行数

  // === 索引信息 ===
  Index *pIndex;          // 索引链表
  int nIdxRef;             // 索引引用计数

  // === 主键 ===
  iPKey: 1-64;          // 主键列索引（-1 表示无）
  u8 tabFlags;             // 表标志（TF_Ephemeral, TF_WithoutRowid, etc.)

  // === 触发器 ===
  Trigger *pTrigger;      // 触发器链表

  // === 事务状态 ===
  int nRef;                // 引用计数
  u8 tabFlags;             // 表变更状态
};
```

## 7.4 Schema 初始化流程

```c
// src/build.c
void sqlite3InitOneTable(Parse *pParse, int iDb, int iDbReady){
  // === 步骤 1：从 sqlite_master 读取表定义 ===
  zMasterSchema = iDb==1 ? "sqlite_master" : "sqlite_temp_master";

  // 准备查询
  const char *zSql = sqlite3MPEPrintf("SELECT name, rootpage, sql FROM %Q", zMasterSchema);

  rc = sqlite3Prepare(pParse, zSql, -1, 0, &pStmt);
  if( rc!=SQLITE_OK ) return;

  // === 步骤 2：执行查询 ===
  while( sqlite3_step(pStmt)==SQLITE_ROW ){
    // 读取每行的 name, rootpage, sql
    const char *zName = (char*)sqlite3_column_text(pStmt, 0);
    Pgno iRoot = sqlite3_column_int64(pStmt, 1);
    const char *zSql = (char*)sqlite3_column_text(pStmt, 2);

    // 创建或更新表对象
    Table *pTab = sqlite3FindTable(pParse->db, zName);
    if( !pTab ){
      pTab = sqlite3MallocZero(pParse->db, sizeof(Table));
      pTab->zName = sqlite3DbStrDup(pParse->db, zName);
      pTab->iPKey = sqlite3StrICmp(zName, "id");
    }

    // 设置根页面
    pTab->tnum = iRoot;

    // 如果有 sql 字段（视图），需要进一步解析
    if( zSql ){
      pTab->zSelect = sqlite3DbStrDup(pParse->db, zSql);
    }
  }

  sqlite3_finalize(pStmt);
}
```

---

# 8. 架构设计模式总结

## 8.1 虚拟机架构

SQLite 采用堆栈式虚拟机，具有以下特点：

1. **寄存器机器**：有限数量的寄存器存储中间值
2. **操作码驱动**：每个操作码执行单一特定任务
3. **无栈操作**：没有显式的栈，但通过嵌套调用实现递归
4. **类型系统**：动态类型，运行时转换
5. **异常处理**：通过 Halt 操作码返回错误

## 8.2 状态分离模式

SQLite 将不同组件的状态分离到不同的结构中：

| 组件 | 状态变量 | 文件 |
|--------|-----------|------|
| 连接 | `sqlite3::nChangeLevel` | `sqlite3.c` |
| VDBE | `Vdbe::eVdbeState` | `src/vdbe.c` |
| Pager | `Pager::eState` | `src/pager.c` |
| Schema | `Schema::iCookie` | `src/sqliteInt.h` |

## 8.3 内存管理模式

1. **Lookaside 分配器**：快速分配小对象
   ```c
   struct Lookaside {
       void *pBuf;      // 固定大小的缓冲区
       int nSlot;       // 槽位数量
       int szSlot;       // 每个槽位大小
   };
   ```

2. **Mem 池计数**：共享大对象避免复制
   ```c
   struct Mem {
       sqlite3_value *pFree;  // 指向需要释放的内存
   };
   ```

3. **引用计数**：追踪对象生命周期
   ```c
   // 每次 Mem 被复制时：
   if( pFrom->flags & MEM_Dyn ){
       pTo->xDel = pFrom->xDel;
       (*pFrom->xDel)++;  // 增加引用计数
   }
   ```

## 8.4 B-Tree 缓存优化

1. **页面缓存**：最近访问的页面保留在内存
2. **游标缓存**：复用 B-Tree 游标对象
3. **游标位置记录**：记住最近访问的页面位置

## 8.5 查询优化技术

1. **常量传播**：编译时计算常量表达式
2. **WHERE 子句下推**：将过滤条件尽可能下推到索引扫描
3. **覆盖索引**：避免访问主表
4. **索引使用提示**：使用 INDEX 子句指导优化器
5. **JOIN 重排序**：基于统计重新安排连接顺序

## 8.6 事务保证

1. **ACID 属性**（SQLite 的实际实现）
   - A (Atomicity)：每个事务是原子的
   - C (Consistency)：事务隔离
   - I (Isolation)：可串行化
   - D (Durability)：提交后持久化

2. **实现机制**：
   - 写前日志：回滚日志记录原始数据
   - 两阶段提交：确保原子性
   - 检查点：定期将 WAL 合并到主数据库

## 8.7 性能优化设计

1. **页面对齐**：4096 字节页面，优化磁盘 I/O
2. **批量写入**：合并多个页面的写入
3. **延迟清理**：不立即删除回滚日志
4. **内存映射 I/O**：对大文件使用 mmap
5. **预读**：顺序读取时预取下一页

---

# 学习路径建议

## 对于初学者

1. **第一周**：从 VFS 到 B-Tree 基础实现
2. **第二周**：SQL 解析、VDBE、查询规划基础
3. **第三周**：高级功能（约束、触发器、视图、索引、CTE）

## 对于深入学习

1. **选择一个主题深入研究**：
   - B-Tree 页面分裂/合并算法
   - 查询规划的动态规划实现
   - VDBE 操作码优化
   - WAL 模式的并发控制

2. **使用 GDB 跟踪执行流程**：
   ```bash
   gdb --args --batch ex1='b sqlite3_open("test.db", &db)' \
        --batch ex2='b sqlite3_prepare(db, "SELECT * FROM t")' \
        --batch ex3='b sqlite3_step(pStmt)' \
        --batch ex4='b sqlite3_column_int64(pStmt, 0)'
   ```

3. **阅读相关源码文件**：
   - 主要关注领域：`src/where.c`, `src/vdbe.c`, `src/btree.c`
   - 数据结构：`src/sqliteInt.h`

4. **实践练习**：
   - 实现简化版的 VDBE（5-10 个操作码）
   - 实现简单的动态规划算法
   - 实现基础的事务支持

---

# 总结

SQLite 的架构体现了优秀的软件工程实践：

1. **清晰的分层**：每层职责单一，接口清晰
2. **高效的数据结构**：精心设计的内存布局
3. **虚拟机抽象**：VDBE 提供了良好的可移植性
4. **鲁棒的事务**：多层机制保证数据完整性
5. **智能的优化**：基于统计的查询规划

通过理解这些组件如何协同工作，你将掌握构建可靠、高性能数据库系统的核心技能。

祝你学习愉快！

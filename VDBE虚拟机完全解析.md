# SQLite 深度源码分析 - VDBE虚拟机完全解析

> 🔬 深入剖析SQLite的执行引擎 - Virtual Database Engine

---

## 📖 目录

- [VDBE架构总览](#vdbe架构总览)
- [核心数据结构深度解析](#核心数据结构深度解析)
- [指令执行流程](#指令执行流程)
- [内存管理与Mem对象](#内存管理与mem对象)
- [游标管理](#游标管理)
- [实战：手写VDBE解释器](#实战手写vdbe解释器)

---

## VDBE架构总览

### 设计哲学

VDBE（Virtual Database Engine）是SQLite的执行引擎，类似JVM之于Java：

```
SQL文本
   ↓ [Compiler]
字节码程序
   ↓ [VDBE]
执行结果
```

**核心特点**：
1. **基于寄存器**: 不是栈机，而是寄存器机（更高效）
2. **类型灵活**: 动态类型系统，支持NULL/INTEGER/REAL/TEXT/BLOB
3. **游标导向**: 使用游标访问B-tree
4. **可检查**: EXPLAIN可查看字节码

### VDBE vs 其他虚拟机

| 特性 | VDBE | JVM | Python VM |
|------|------|-----|-----------|
| 架构 | 寄存器 | 栈 | 栈 |
| 类型 | 动态 | 静态 | 动态 |
| 用途 | 数据库操作 | 通用计算 | 通用计算 |
| 指令数 | ~180 | ~200 | ~120 |
| 优化 | 编译时 | JIT | JIT可选 |

---

## 核心数据结构深度解析

### 1. Vdbe结构 - 虚拟机实例

**源码位置**: `src/vdbeInt.h:280-400`

```c
struct Vdbe {
  sqlite3 *db;            // 数据库连接
  Vdbe *pPrev,*pNext;     // 双向链表（连接内的所有VDBE）
  Parse *pParse;          // 解析器上下文（编译时）

  // ========== 程序代码 ==========
  int nOp;                // 指令总数
  int nOpAlloc;           // aOp数组容量
  Op *aOp;                // 指令数组（程序）

  // ========== 执行状态 ==========
  int pc;                 // 程序计数器（下一条要执行的指令）
  int rc;                 // 最近的返回码

  // ========== 寄存器（内存） ==========
  int nMem;               // 寄存器总数
  Mem *aMem;              // 寄存器数组
  Mem **apArg;            // 参数指针数组

  // ========== 游标 ==========
  int nCursor;            // 游标总数
  VdbeCursor **apCsr;     // 游标数组

  // ========== 变量绑定 ==========
  int nVar;               // SQL参数数量（?）
  Mem *aVar;              // 绑定的变量值

  // ========== 结果集 ==========
  Mem *pResultRow;        // 当前结果行
  int nResColumn;         // 结果列数

  // ========== 性能统计 ==========
  u32 aCounter[7];        // 性能计数器
  i64 startTime;          // 开始时间（用于profiling）

  // ========== SQL文本 ==========
  char *zSql;             // 原始SQL（用于错误消息）

  // ========== 其他 ==========
  u16 nResAlloc;          // 分配的结果列空间
  u8 errorAction;         // 错误时的动作
  u8 minWriteFileFormat;  // 最小写文件格式
  u8 eVdbeState;          // 当前状态（见下文）
  bft expired:2;          // 是否需要重新编译
  bft explain:2;          // EXPLAIN模式
  bft changeCntOn:1;      // 是否更新change_count
  bft usesStmtJournal:1;  // 是否使用语句日志
  // ... 更多标志位
};
```

**VDBE状态机**（`eVdbeState`）：

```c
#define VDBE_INIT_STATE  0  // 初始化完成
#define VDBE_READY_STATE 1  // 准备执行
#define VDBE_RUN_STATE   2  // 正在执行
#define VDBE_HALT_STATE  3  // 已停止
```

### 2. VdbeOp结构 - 指令格式

**源码位置**: `src/vdbeInt.h:43-80`

```c
struct VdbeOp {
  u8 opcode;          // 操作码（OP_*）
  signed char p4type; // P4参数类型（P4_*）
  u16 p5;             // 第5参数（标志位）
  int p1;             // 第1参数（通常是目标寄存器）
  int p2;             // 第2参数（通常是跳转地址）
  int p3;             // 第3参数（通常是源寄存器）
  union p4union {     // 第4参数（联合体）
    int i;                // 整数
    void *p;              // 通用指针
    char *z;              // 字符串
    i64 *pI64;            // 64位整数指针
    double *pReal;        // 浮点数指针
    FuncDef *pFunc;       // 函数定义
    sqlite3_context *pCtx; // 上下文
    CollSeq *pColl;       // 排序规则
    Mem *pMem;            // Mem对象
    VTable *pVtab;        // 虚拟表
    KeyInfo *pKeyInfo;    // 索引键信息
    u32 *ai;              // 整数数组
    SubProgram *pProgram; // 子程序
  } p4;

#ifdef SQLITE_ENABLE_EXPLAIN_COMMENTS
  char *zComment;     // 注释（调试用）
#endif

#ifdef SQLITE_VDBE_COVERAGE
  u32 iSrcLine;       // 源代码行号
#endif

#if defined(SQLITE_ENABLE_STMT_SCANSTATUS) || defined(VDBE_PROFILE)
  u64 nExec;          // 执行次数
  u64 nCycle;         // 总CPU周期
#endif
};
```

**P4类型**：

```c
#define P4_NOTUSED    0   // 未使用
#define P4_TRANSIENT  0   // 临时字符串
#define P4_STATIC   (-1)  // 静态字符串
#define P4_COLLSEQ  (-2)  // 排序规则
#define P4_INT32    (-3)  // 32位整数
#define P4_KEYINFO  (-4)  // 键信息
#define P4_MEM      (-5)  // Mem对象
#define P4_FUNCDEF  (-6)  // 函数定义
// ... 更多类型
```

**指令格式示例**：

```
地址  操作码       P1   P2   P3   P4              P5  注释
0     Init         0    12   0                   0   Start at 12
1     OpenRead     0    2    0    3              0   root=2; t1
2     Rewind       0    11   0                   0
3       Column     0    1    2                   0   r[2]=t1.b
4       ResultRow  2    1    0                   0   output=r[2]
5     Next         0    3    0                   1
```

### 3. Mem结构 - 寄存器/值

**源码位置**: `src/vdbeInt.h:230-280`

```c
struct Mem {
  union MemValue {
    double r;           // REAL值
    i64 i;              // INTEGER值
    int nZero;          // 零字节数（blob）
    const char *zPType; // 指针类型名
    FuncDef *pDef;      // 聚合函数定义
    RowSet *pRowSet;    // RowSet对象
    VdbeFrame *pFrame;  // 栈帧
    sqlite3_value *pValue; // 递归值
  } u;

  u16 flags;            // 类型标志（MEM_*）
  u8 enc;               // 文本编码（SQLITE_UTF8等）
  u8 eSubtype;          // 子类型

  int n;                // 字符串/blob长度
  char *z;              // 字符串/blob数据

  // 内存管理
  char *zMalloc;        // 动态分配的内存
  int szMalloc;         // zMalloc大小
  u32 uTemp;            // 临时存储
  sqlite3 *db;          // 数据库连接
  void (*xDel)(void*);  // 析构函数

#ifdef SQLITE_DEBUG
  Mem *pScopyFrom;      // 浅拷贝的来源
  u16 mScopyFlags;      // 浅拷贝标志
#endif
};
```

**Mem类型标志**：

```c
#define MEM_Null      0x0001   // NULL值
#define MEM_Str       0x0002   // 字符串
#define MEM_Int       0x0004   // 整数
#define MEM_Real      0x0008   // 浮点数
#define MEM_Blob      0x0010   // 二进制数据
#define MEM_IntReal   0x0020   // INTEGER实际存储为REAL
#define MEM_AffMask   0x003f   // 类型亲和性掩码

#define MEM_Dyn       0x1000   // 需要调用xDel释放
#define MEM_Static    0x2000   // 静态字符串，不需释放
#define MEM_Ephem     0x4000   // 临时字符串
#define MEM_Cleared   0x0200   // 已清空
#define MEM_TypeMask  0xc03f   // 类型掩码
```

**类型示例**：

```c
// NULL值
Mem null_value = { .flags = MEM_Null };

// 整数42
Mem int_value = { .u.i = 42, .flags = MEM_Int };

// 字符串"hello"
Mem str_value = {
  .z = "hello",
  .n = 5,
  .flags = MEM_Str | MEM_Static,
  .enc = SQLITE_UTF8
};

// BLOB
Mem blob_value = {
  .z = blob_data,
  .n = blob_len,
  .flags = MEM_Blob | MEM_Dyn,
  .xDel = free
};
```

### 4. VdbeCursor结构 - 游标

**源码位置**: `src/vdbeInt.h:180-220`

```c
struct VdbeCursor {
  u8 eCurType;          // 游标类型（CURTYPE_*）
  i8 iDb;               // 数据库索引
  u8 nullRow;           // True=指向空行
  u8 deferredMoveto;    // 延迟的moveto操作
  u8 isTable;           // True=表，False=索引

  Bool isEphemeral:1;   // 临时表
  Bool useRandomRowid:1;// 使用随机rowid
  Bool isOrdered:1;     // 是否有序

  // B-tree游标
  union {
    BtCursor *pCursor;  // CURTYPE_BTREE
    sqlite3_vtab_cursor *pVCur; // CURTYPE_VTAB
    VdbeSorter *pSorter;// CURTYPE_SORTER
  } uc;

  Btree *pBtx;          // 独立的B-tree（临时表）
  i64 seqCount;         // 序列计数器
  i64 movetoTarget;     // MoveTo的目标rowid

  // 记录解析缓存
  u32 cacheStatus;      // 缓存有效性
  u32 *aOffset;         // 列偏移数组
  const u8 *aRow;       // 当前行数据
  u32 payloadSize;      // Payload大小
  u32 szRow;            // 行大小

  // 类型数组（动态大小）
  u32 aType[1];         // 列类型数组
};
```

---

## 指令执行流程

### 核心执行循环

**源码位置**: `src/vdbe.c:1000-5000`

```c
int sqlite3VdbeExec(Vdbe *p) {
  Op *aOp = p->aOp;           // 指令数组
  Op *pOp;                     // 当前指令
  int pc = p->pc;              // 程序计数器
  int rc = SQLITE_OK;          // 返回码
  Mem *aMem = p->aMem;         // 寄存器数组
  Mem *pIn1 = 0;               // 输入寄存器1
  Mem *pIn2 = 0;               // 输入寄存器2
  Mem *pIn3 = 0;               // 输入寄存器3
  Mem *pOut = 0;               // 输出寄存器

#ifdef VDBE_PROFILE
  u64 start = sqlite3Hwtime();  // 开始时间
#endif

  assert( p->eVdbeState==VDBE_RUN_STATE );

  // ========== 主执行循环 ==========
  for(;;) {
    assert( pc>=0 && pc<p->nOp );

    pOp = &aOp[pc];

#ifdef VDBE_PROFILE
    pOp->nCycle -= sqlite3Hwtime();
#endif

    // 根据opcode跳转到对应的处理代码
    switch( pOp->opcode ) {

    // ========== 算术运算 ==========
    case OP_Add:              // r[P3] = r[P1] + r[P2]
    case OP_Subtract:         // r[P3] = r[P2] - r[P1]
    case OP_Multiply:         // r[P3] = r[P1] * r[P2]
    case OP_Divide:           // r[P3] = r[P2] / r[P1]
    case OP_Remainder: {      // r[P3] = r[P2] % r[P1]
      pIn1 = &aMem[pOp->p1];
      pIn2 = &aMem[pOp->p2];
      pOut = &aMem[pOp->p3];

      // 类型转换
      if( (pIn1->flags | pIn2->flags) & MEM_Null ) {
        sqlite3VdbeMemSetNull(pOut);
        break;
      }

      // 数值化
      applyNumericAffinity(pIn1, 0);
      applyNumericAffinity(pIn2, 0);

      // 执行运算
      if( pOp->opcode==OP_Add ) {
        if( (pIn1->flags & pIn2->flags & MEM_Int)!=0 ){
          // 整数加法
          i64 result = pIn1->u.i + pIn2->u.i;
          pOut->u.i = result;
          pOut->flags = MEM_Int;
        } else {
          // 浮点加法
          double result = sqlite3VdbeRealValue(pIn1) +
                         sqlite3VdbeRealValue(pIn2);
          pOut->u.r = result;
          pOut->flags = MEM_Real;
        }
      }
      // ... 其他运算符

      break;
    }

    // ========== 比较运算 ==========
    case OP_Eq:               // if r[P1]==r[P3] goto P2
    case OP_Ne:               // if r[P1]!=r[P3] goto P2
    case OP_Lt:               // if r[P1]<r[P3] goto P2
    case OP_Le:               // if r[P1]<=r[P3] goto P2
    case OP_Gt:               // if r[P1]>r[P3] goto P2
    case OP_Ge: {             // if r[P1]>=r[P3] goto P2
      int res, res2;

      pIn1 = &aMem[pOp->p1];
      pIn3 = &aMem[pOp->p3];

      // 比较两个值
      res = sqlite3MemCompare(pIn3, pIn1, pOp->p4.pColl);

      // 根据操作码判断是否跳转
      switch( pOp->opcode ) {
        case OP_Eq:  res2 = (res==0); break;
        case OP_Ne:  res2 = (res!=0); break;
        case OP_Lt:  res2 = (res<0);  break;
        case OP_Le:  res2 = (res<=0); break;
        case OP_Gt:  res2 = (res>0);  break;
        default:     res2 = (res>=0); break;
      }

      if( res2 ) {
        pc = pOp->p2 - 1;  // 跳转（-1因为循环末尾会pc++）
      }

      break;
    }

    // ========== 游标操作 ==========
    case OP_OpenRead:         // 打开只读游标
    case OP_OpenWrite: {      // 打开读写游标
      int nField;
      KeyInfo *pKeyInfo;
      int p2;
      Pgno p3;
      VdbeCursor *pCur;
      Btree *pX;

      assert( pOp->p1>=0 && pOp->p1<p->nCursor );

      p2 = pOp->p2;  // 根页号
      p3 = pOp->p3;  // 列数

      pCur = p->apCsr[pOp->p1];
      if( pCur==0 ) {
        // 分配游标
        pCur = allocateCursor(p, pOp->p1, p3, CURTYPE_BTREE);
      }

      // 打开B-tree游标
      rc = sqlite3BtreeCursor(
        pX,                    // B-tree
        p2,                    // 根页号
        (pOp->opcode==OP_OpenWrite), // 写标志
        pKeyInfo,              // 键信息
        pCur->uc.pCursor       // 游标
      );

      break;
    }

    case OP_SeekRowid: {      // 按rowid查找
      i64 iKey;
      VdbeCursor *pC;
      BtCursor *pCrsr;

      pC = p->apCsr[pOp->p1];
      pCrsr = pC->uc.pCursor;

      pIn3 = &aMem[pOp->p3];
      iKey = sqlite3VdbeIntValue(pIn3);

      // 在B-tree中查找
      rc = sqlite3BtreeMoveto(pCrsr, 0, iKey, 0, &pC->seekResult);

      if( pC->seekResult!=0 ) {
        // 未找到，跳转
        pc = pOp->p2 - 1;
      }

      break;
    }

    case OP_Column: {         // r[P3] = column P2 from cursor P1
      VdbeCursor *pC;
      u32 *aOffset;
      int p2;
      const u8 *zRec;
      Mem *pDest;

      pC = p->apCsr[pOp->p1];
      p2 = pOp->p2;  // 列号

      // 获取记录数据
      zRec = pC->aRow;

      // 解析varint头部
      aOffset = pC->aOffset;
      if( pC->cacheStatus != p->cacheCtr ) {
        // 缓存失效，重新解析
        sqlite3VdbeSerialTypeLen(zRec, ...);
      }

      // 读取列数据
      pDest = &aMem[pOp->p3];
      sqlite3VdbeSerialGet(
        &zRec[aOffset[p2]],    // 数据位置
        pC->aType[p2],         // 类型
        pDest                  // 目标
      );

      break;
    }

    // ========== 控制流 ==========
    case OP_Goto: {           // goto P2
      pc = pOp->p2 - 1;
      break;
    }

    case OP_If: {             // if r[P1] goto P2
      pIn1 = &aMem[pOp->p1];
      if( sqlite3VdbeIntValue(pIn1)!=0 ) {
        pc = pOp->p2 - 1;
      }
      break;
    }

    case OP_ResultRow: {      // 输出结果行
      Mem *pMem;
      int i;

      p->pResultRow = &aMem[pOp->p1];
      p->nResColumn = pOp->p2;

      // 设置列名（如果需要）
      if( p->explain==2 ) {
        // EXPLAIN QUERY PLAN模式
      }

      // 返回SQLITE_ROW，暂停执行
      p->pc = pc + 1;
      return SQLITE_ROW;
    }

    case OP_Halt: {           // 停止执行
      p->rc = pOp->p1;
      p->errorAction = (u8)pOp->p2;
      p->pc = pc;

      if( pOp->p1!=SQLITE_OK ) {
        // 错误
        if( pOp->p4.z ) {
          sqlite3VdbeError(p, "%s", pOp->p4.z);
        }
      }

      return SQLITE_DONE;
    }

    // ========== 更多操作码（~180种）==========
    // ...

    default: {
      // 未实现的操作码
      sqlite3VdbeError(p, "unknown opcode %d", pOp->opcode);
      return SQLITE_CORRUPT_BKPT;
    }

    } // switch结束

#ifdef VDBE_PROFILE
    pOp->nCycle += sqlite3Hwtime();
    pOp->nExec++;
#endif

    pc++;  // 下一条指令

  } // for(;;)结束
}
```

### 执行流程图

```
sqlite3_step()
    ↓
sqlite3VdbeExec()
    ↓
┌─────────────────────┐
│  初始化              │
│  - 设置pc=0         │
│  - 准备寄存器        │
└─────────────────────┘
    ↓
┌─────────────────────┐
│  主循环              │ ←──────┐
│  while(1)           │        │
└─────────────────────┘        │
    ↓                          │
┌─────────────────────┐        │
│  取指令              │        │
│  pOp = aOp[pc]      │        │
└─────────────────────┘        │
    ↓                          │
┌─────────────────────┐        │
│  译码&执行           │        │
│  switch(opcode)     │        │
└─────────────────────┘        │
    ↓                          │
┌─────────────────────┐        │
│  更新pc              │        │
│  pc++               │ ───────┘
└─────────────────────┘
    ↓
    │ ResultRow返回SQLITE_ROW
    │ Halt返回SQLITE_DONE
    ↓
返回给应用
```

---

## 内存管理与Mem对象

### Mem生命周期

```c
// 1. 分配
Mem *pMem = &aMem[reg_num];

// 2. 初始化为NULL
sqlite3VdbeMemSetNull(pMem);

// 3. 设置值
sqlite3VdbeMemSetInt64(pMem, 42);
// 或
sqlite3VdbeMemSetStr(pMem, "hello", 5, SQLITE_UTF8, SQLITE_TRANSIENT);

// 4. 类型转换
sqlite3VdbeMemStringify(pMem, SQLITE_UTF8, 0);  // 转字符串
sqlite3VdbeMemIntegerify(pMem);                 // 转整数

// 5. 释放
sqlite3VdbeMemRelease(pMem);
```

### 关键函数详解

**源码位置**: `src/vdbemem.c`

```c
// 设置整数值
int sqlite3VdbeMemSetInt64(Mem *pMem, i64 val){
  sqlite3VdbeMemRelease(pMem);  // 释放旧值
  pMem->u.i = val;
  pMem->flags = MEM_Int;
  return SQLITE_OK;
}

// 设置字符串值
int sqlite3VdbeMemSetStr(
  Mem *pMem,          // 目标
  const char *z,      // 字符串
  int n,              // 长度（-1=strlen）
  u8 enc,             // 编码
  void (*xDel)(void*) // 析构函数
){
  int nByte;

  if( n<0 ) n = sqlite3Strlen30(z);
  nByte = n;

  // 释放旧值
  sqlite3VdbeMemRelease(pMem);

  // 分配新内存
  if( xDel==SQLITE_TRANSIENT ) {
    // 需要拷贝
    if( sqlite3VdbeMemGrow(pMem, nByte+2, 0) ) {
      return SQLITE_NOMEM;
    }
    memcpy(pMem->z, z, nByte);
    pMem->z[nByte] = 0;
    pMem->z[nByte+1] = 0;
    pMem->flags = MEM_Str | MEM_Term;
  } else if( xDel==SQLITE_STATIC ) {
    // 静态字符串，不需拷贝
    pMem->z = (char*)z;
    pMem->flags = MEM_Str | MEM_Static | MEM_Term;
  } else {
    // 动态字符串，记录析构函数
    pMem->z = (char*)z;
    pMem->xDel = xDel;
    pMem->flags = MEM_Str | MEM_Dyn | MEM_Term;
  }

  pMem->n = nByte;
  pMem->enc = enc;

  return SQLITE_OK;
}

// 释放Mem
void sqlite3VdbeMemRelease(Mem *p){
  assert( sqlite3VdbeCheckMemInvariants(p) );

  if( VdbeMemDynamic(p) ) {
    // 动态内存，需要释放
    if( p->xDel ) {
      // 调用析构函数
      p->xDel((void*)p->z);
    } else {
      // 使用malloc分配的
      sqlite3DbFree(p->db, p->zMalloc);
      p->szMalloc = 0;
    }
  }

  p->flags = MEM_Undefined;
}

// 类型转换：转为整数
int sqlite3VdbeMemIntegerify(Mem *pMem){
  assert( pMem->db==0 || sqlite3_mutex_held(pMem->db->mutex) );
  assert( EIGHT_BYTE_ALIGNMENT(pMem) );

  if( pMem->flags & MEM_Int ) {
    // 已经是整数
    return SQLITE_OK;
  }

  if( pMem->flags & MEM_Real ) {
    // 浮点转整数
    pMem->u.i = doubleToInt64(pMem->u.r);
  } else if( pMem->flags & (MEM_Str|MEM_Blob) ) {
    // 字符串转整数
    i64 value = 0;
    if( sqlite3Atoi64(pMem->z, &value, pMem->n, pMem->enc)==0 ){
      return SQLITE_ERROR;
    }
    pMem->u.i = value;
  } else {
    // NULL转0
    pMem->u.i = 0;
  }

  pMem->flags = MEM_Int;
  return SQLITE_OK;
}
```

### 类型强制转换规则

```
NULL → INTEGER: 0
NULL → REAL:    0.0
NULL → TEXT:    NULL (保持NULL)
NULL → BLOB:    NULL

INTEGER → REAL:    (double)i
INTEGER → TEXT:    itoa(i)
INTEGER → BLOB:    raw bytes

REAL → INTEGER:    (i64)r
REAL → TEXT:       ftoa(r)
REAL → BLOB:       raw bytes

TEXT → INTEGER:    atoi(z)
TEXT → REAL:       atof(z)
TEXT → BLOB:       memcpy

BLOB → INTEGER:    0 (或解析)
BLOB → REAL:       0.0
BLOB → TEXT:       hex(blob)
```

---

## 游标管理

### VdbeCursor详解

```c
// 分配游标
VdbeCursor* allocateCursor(
  Vdbe *p,           // VDBE
  int iCur,          // 游标编号
  int nField,        // 字段数
  u8 eCurType        // 类型
){
  int nByte = ROUND8(sizeof(VdbeCursor)) +
              sizeof(u32)*2*nField;

  VdbeCursor *pCx = sqlite3DbMallocZero(p->db, nByte);

  pCx->eCurType = eCurType;
  pCx->nField = nField;
  pCx->aOffset = &pCx->aType[nField];

  return pCx;
}

// 打开B-tree游标
int sqlite3VdbeOpenCursor(
  Vdbe *p,           // VDBE
  int iCur,          // 游标索引
  Pgno iRootPage,    // 根页号
  int wrFlag         // 写标志
){
  VdbeCursor *pCur = p->apCsr[iCur];

  // 打开B-tree游标
  rc = sqlite3BtreeCursor(
    db->aDb[iDb].pBt,
    iRootPage,
    wrFlag,
    pKeyInfo,
    pCur->uc.pCursor
  );

  return rc;
}
```

---

## 实战：手写VDBE解释器

让我们实现一个简化版的VDBE解释器：

**miniVDBE.c**:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

// ========== 类型定义 ==========

typedef enum {
  OP_INIT,
  OP_INTEGER,
  OP_STRING,
  OP_ADD,
  OP_SUB,
  OP_MUL,
  OP_PRINT,
  OP_HALT
} OpCode;

typedef struct {
  OpCode opcode;
  int p1, p2, p3;
  char *p4;
} Op;

typedef enum {
  TYPE_NULL,
  TYPE_INT,
  TYPE_STRING
} ValueType;

typedef struct {
  ValueType type;
  union {
    int64_t i;
    char *s;
  } value;
} Value;

typedef struct {
  Op *program;
  int programSize;
  Value *registers;
  int numRegisters;
  int pc;
} MiniVDBE;

// ========== 辅助函数 ==========

Value* getRegister(MiniVDBE *vm, int reg) {
  if(reg < 0 || reg >= vm->numRegisters) {
    fprintf(stderr, "错误：寄存器%d越界\\n", reg);
    exit(1);
  }
  return &vm->registers[reg];
}

void setInt(Value *v, int64_t i) {
  if(v->type == TYPE_STRING && v->value.s) {
    free(v->value.s);
  }
  v->type = TYPE_INT;
  v->value.i = i;
}

void setString(Value *v, const char *s) {
  if(v->type == TYPE_STRING && v->value.s) {
    free(v->value.s);
  }
  v->type = TYPE_STRING;
  v->value.s = strdup(s);
}

void printValue(Value *v) {
  switch(v->type) {
    case TYPE_NULL:
      printf("NULL");
      break;
    case TYPE_INT:
      printf("%lld", (long long)v->value.i);
      break;
    case TYPE_STRING:
      printf("%s", v->value.s);
      break;
  }
}

// ========== 执行引擎 ==========

int execute(MiniVDBE *vm) {
  while(1) {
    if(vm->pc >= vm->programSize) {
      fprintf(stderr, "错误：PC越界\\n");
      return -1;
    }

    Op *op = &vm->program[vm->pc];

    printf("[PC=%d] ", vm->pc);

    switch(op->opcode) {
      case OP_INIT:
        printf("INIT\\n");
        break;

      case OP_INTEGER: {
        // r[p2] = p1
        printf("INTEGER %d -> r[%d]\\n", op->p1, op->p2);
        setInt(getRegister(vm, op->p2), op->p1);
        break;
      }

      case OP_STRING: {
        // r[p2] = p4
        printf("STRING \\\"%s\\\" -> r[%d]\\n", op->p4, op->p2);
        setString(getRegister(vm, op->p2), op->p4);
        break;
      }

      case OP_ADD: {
        // r[p3] = r[p1] + r[p2]
        printf("ADD r[%d] + r[%d] -> r[%d]\\n", op->p1, op->p2, op->p3);
        Value *v1 = getRegister(vm, op->p1);
        Value *v2 = getRegister(vm, op->p2);
        Value *out = getRegister(vm, op->p3);

        if(v1->type == TYPE_INT && v2->type == TYPE_INT) {
          setInt(out, v1->value.i + v2->value.i);
        } else {
          fprintf(stderr, "错误：ADD需要整数\\n");
          return -1;
        }
        break;
      }

      case OP_PRINT: {
        // 打印r[p1]
        printf("PRINT r[%d] = ", op->p1);
        printValue(getRegister(vm, op->p1));
        printf("\\n");
        break;
      }

      case OP_HALT:
        printf("HALT\\n");
        return 0;

      default:
        fprintf(stderr, "错误：未知操作码%d\\n", op->opcode);
        return -1;
    }

    vm->pc++;
  }
}

// ========== 主程序 ==========

int main() {
  // 程序：计算 5 + 3 并打印
  Op program[] = {
    {OP_INIT,    0, 0, 0, NULL},
    {OP_INTEGER, 5, 1, 0, NULL},  // r[1] = 5
    {OP_INTEGER, 3, 2, 0, NULL},  // r[2] = 3
    {OP_ADD,     1, 2, 3, NULL},  // r[3] = r[1] + r[2]
    {OP_PRINT,   3, 0, 0, NULL},  // print r[3]
    {OP_HALT,    0, 0, 0, NULL}
  };

  MiniVDBE vm = {
    .program = program,
    .programSize = sizeof(program) / sizeof(Op),
    .numRegisters = 10,
    .pc = 0
  };

  vm.registers = calloc(vm.numRegisters, sizeof(Value));

  printf("========== 执行开始 ==========\\n");
  int result = execute(&vm);
  printf("========== 执行结束 (code=%d) ==========\\n", result);

  // 清理
  for(int i = 0; i < vm.numRegisters; i++) {
    if(vm.registers[i].type == TYPE_STRING && vm.registers[i].value.s) {
      free(vm.registers[i].value.s);
    }
  }
  free(vm.registers);

  return result;
}
```

**编译运行**：

```bash
gcc -o miniVDBE miniVDBE.c
./miniVDBE
```

**输出**：

```
========== 执行开始 ==========
[PC=0] INIT
[PC=1] INTEGER 5 -> r[1]
[PC=2] INTEGER 3 -> r[2]
[PC=3] ADD r[1] + r[2] -> r[3]
[PC=4] PRINT r[3] = 8
[PC=5] HALT
========== 执行结束 (code=0) ==========
```

---

## 进阶练习

### 练习1：添加更多操作码

扩展miniVDBE支持：
- OP_SUB, OP_MUL, OP_DIV
- OP_EQ, OP_LT, OP_GT
- OP_GOTO, OP_IF

### 练习2：添加游标支持

实现简单的表扫描：
- OP_OPEN_READ
- OP_REWIND
- OP_COLUMN
- OP_NEXT

### 练习3：性能分析

为每条指令添加执行计数和时间统计。

---

**下一章**: [查询优化器深度解析](./查询优化器深度解析.md)

*这份文档展示了VDBE的核心实现，结合实际源码深入理解SQLite的执行引擎。*

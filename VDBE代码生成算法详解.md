# VDBE代码生成算法详解

> 🔧 SQLite SQL编译器核心算法深度解析

---

## 📖 目录

- [编译流程总览](#编译流程总览)
- [表达式编译算法](#表达式编译算法)
- [查询计划编译](#查询计划编译)
- [控制流编译](#控制流编译)
- [优化技术](#优化技术)
- [代码生成实战](#代码生成实战)

---

## 编译流程总览

### 从SQL到字节码

**源码**: `src/build.c`, `src/expr.c`, `src/select.c`

```
┌─────────────────────────────────────────────────────────┐
│  SQL → VDBE字节码编译流程                               │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  SQL文本                                                 │
│    ↓                                                    │
│  Tokenizer (tokenize.c)                                 │
│    ↓                                                    │
│  Parser (parse.y)                                       │
│    ↓                                                    │
│  AST (Expr, Select, etc.)                               │
│    ↓                                                    │
│  Code Generator (build.c, expr.c, select.c)             │
│    ↓                                                    │
│  VDBE字节码程序                                          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 核心数据结构

```c
/*
** 编译上下文
**
** 源码：src/sqliteInt.h:2000-2100
*/

struct Parse {
  sqlite3 *db;           // 数据库连接
  int rc;                // 最近错误码

  /* VDBE生成 */
  Vdbe *pVdbe;           // 正在构造的VDBE程序
  int nVar;              // 参数数量

  /* AST节点 */
  Expr *pNewTable;       // CREATE TABLE
  Expr *pNewIndex;       // CREATE INDEX
  Select *pSelect;       // SELECT语句

  /* 编译选项 */
  u8 eParseMode;         // 解析模式
  u8 bReturning;         // RETURNING子句
  u8 nested;             // 嵌套级别

  /* 命名空间 */
  Hash tblHash;          // 表名哈希
  Hash idxHash;          // 索引哈希
  Hash trigHash;         // 触发器哈希

  /* 错误处理 */
  char *zErrMsg;         // 错误消息
  int nErr;              // 错误计数
};

/*
** VDBE程序构建
**
** 源码：src/vdbe.h:100-200
*/
struct Vdbe {
  sqlite3 *db;           // 数据库连接
  Vdbe *pPrev, *pNext;   // 链表指针

  /* 程序 */
  int nOp;               // 操作码数量
  int nOpAlloc;          // 已分配操作码空间
  Op *aOp;               // 操作码数组

  /* 内存 */
  Mem *aMem;             // 寄存器数组
  int nMem;              // 寄存器数量
  int nMemAlloc;         // 已分配寄存器

  /* 游标 */
  VdbeCursor *apCsr;     // 游标数组
  int nCursor;           // 游标数量

  /* 其他 */
  int nChange;           // 变更计数
  int nResColumn;        // 结果列数
};
```

### 基础代码生成函数

**源码**: `src/vdbeaux.c:100-500`

```c
/*
** 操作码生成
**
** 源码：src/vdbeaux.c:100-300
*/

/*
** 添加单个操作码
**
** 源码：src/vdbeaux.c:150-200
*/
int sqlite3VdbeAddOp(
  Vdbe *p,               // VDBE程序
  int op,                // 操作码
  int p1,                // 操作数1
  int p2,                // 操作数2
  int p3                 // 操作数3
){
  int i;                 // 操作码索引

  /* 确保空间 */
  if( p->nOpAlloc<=p->nOp ){
    growOpArray(p);
  }

  /* 添加操作码 */
  i = p->nOp++;
  p->aOp[i].opcode = op;
  p->aOp[i].p1 = p1;
  p->aOp[i].p2 = p2;
  p->aOp[i].p3 = p3;

  return i;  // 返回操作码索引
}

/*
** 添加操作码（带解析信息）
**
** 源码：src/vdbeaux.c:200-250
*/
int sqlite3VdbeAddOp3(
  Parse *pParse,
  int op,
  int p1,
  int p2,
  int p3
){
  Vdbe *p = pParse->pVdbe;
  int addr = sqlite3VdbeAddOp(p, op, p1, p2, p3);

  /* 添加调试信息 */
  #ifdef SQLITE_DEBUG
  p->aOp[addr].zComment = pParse->zErrMsg;
  #endif

  return addr;
}

/*
** 添加操作码（带解析上下文）
**
** 源码：src/vdbeaux.c:250-300
*/
int sqlite3VdbeAddOp4(
  Parse *pParse,
  int op,
  int p1,
  int p2,
  int p3,
  const char *zP4,
  int p4type
){
  Vdbe *p = pParse->pVdbe;
  int addr = sqlite3VdbeAddOp3(pParse, op, p1, p2, p3);

  /* 设置P4参数 */
  sqlite3VdbeChangeP4(pParse, addr, zP4, p4type);

  return addr;
}

/*
** 修改P4参数
**
** 源码：src/vdbeaux.c:300-400
*/
void sqlite3VdbeChangeP4(
  Parse *pParse,
  int addr,
  const char *zP4,
  int p4type
){
  Vdbe *p = pParse->pVdbe;
  Op *pOp;

  if( addr<0 || addr>=p->nOp ) return;
  pOp = &p->aOp[addr];

  /* 释放旧P4 */
  if( pOp->p4type==P4_DYNAMIC ){
    sqlite3DbFree(p->db, pOp->p4.z);
  }

  /* 设置新P4 */
  if( p4type==P4_KEYINFO ){
    pOp->p4.pKeyInfo = (KeyInfo*)zP4;
  }else if( p4type==P4_STRING ){
    pOp->p4.z = zP4;
  }

  pOp->p4type = p4type;
}
```

---

## 表达式编译算法

### 表达式树结构

**源码**: `src/sqliteInt.h:2500-2700`

```c
/*
** Expr节点结构
**
** 源码：src/sqliteInt.h:2550-2650
*/
struct Expr {
  u8 op;                 // 操作码（TK_PLUS, TK_COLUMN等）
  u8 op2;                // 次操作码
  u8 flags;              // 标志位（EP_IntValue, EP_xxx等）
  u8 p2;                 // 第二个参数

  /* 值 */
  union {
    int iValue;          // 整数值（如果设置了EP_IntValue）
    char *zToken;        // 字符串值
    Table *pTab;         // 表（用于TK_COLUMN）
  } u;

  /* 子表达式 */
  Expr *pLeft;           // 左子树
  Expr *pRight;          // 右子树
  ExprList *pList;       // 列表（用于函数参数）

  /* 其他 */
  AggInfo *pAggInfo;     // 聚合信息（用于TK_AGG_COLUMN）
  Window *pWin;          // 窗口函数
  Select *pSelect;       // 子查询
};

/*
** 表达式列表
**
** 源码：src/sqliteInt.h:2700-2750
*/
struct ExprList {
  int nExpr;             // 表达式数量
  int nAlloc;            // 已分配空间
  struct ExprList_item {
    Expr *pExpr;         // 表达式
    char *zName;         // 列名
    char *zSpan;         // 类型
    u8 sortOrder;        // 排序方向
    u8 done;             // 处理标志
  } *a;
};

/*
** 操作码类型
**
** 源码：src/parse.y:100-200
*/

/* 一元操作 */
#define TK_NOT        20
#define TK_UMINUS     21
#define TK_UPLUS      22

/* 二元操作 */
#define TK_PLUS       30
#define TK_MINUS      31
#define TK_STAR       32
#define TK_SLASH      33
#define TK_REM        34
#define TK_CONCAT     40

/* 比较 */
#define TK_EQ         50
#define TK_NE         51
#define TK_LT         52
#define TK_LE         53
#define TK_GT         54
#define TK_GE         55

/* 逻辑 */
#define TK_AND        60
#define TK_OR         61

/* 特殊 */
#define TK_COLUMN     70   // 列引用
#define TK_INTEGER    71   // 整数常量
#define TK_FLOAT      72   // 浮点常量
#define TK_STRING     73   // 字符串常量
#define TK_NULL       74   // NULL值
#define TK_FUNCTION   75   // 函数调用
```

### 表达式编译主函数

**源码**: `src/expr.c:1000-2000`

```c
/*
** 表达式编译
**
** 源码：src/expr.c:1200-1500
**
** 目标：将表达式树编译为VDBE字节码
*/
int sqlite3ExprCodeTarget(
  Parse *pParse,        // 解析上下文
  Expr *pExpr,          // 要编译的表达式
  int target            // 目标寄存器
){
  Vdbe *v = pParse->pVdbe;
  int op;               // 操作码
  int inReg;            // 结果所在寄存器

  if( pExpr==0 ){
    return 0;  // NULL表达式
  }

  /* 处理不同类型的表达式 */
  switch( pExpr->op ){
    /* ========== 常量 ========== */
    case TK_INTEGER: {
      /* 整数常量：直接加载 */
      if( pExpr->flags & EP_IntValue ){
        /* 小整数：使用操作数 */
        sqlite3VdbeAddOp2(v, OP_Integer, pExpr->u.iValue, target);
      }else{
        /* 大整数：使用P4 */
        sqlite3VdbeAddOp4(v, OP_Int64, 0, target, 0,
                          pExpr->u.zToken, P4_INT64);
      }
      return target;
    }

    case TK_FLOAT: {
      /* 浮点数 */
      sqlite3VdbeAddOp4(v, OP_Real, 0, target, 0,
                        pExpr->u.zToken, P4_REAL);
      return target;
    }

    case TK_STRING: {
      /* 字符串常量 */
      sqlite3VdbeAddOp4(v, OP_String8, 0, target, 0,
                        pExpr->u.zToken, P4_STRING);
      return target;
    }

    case TK_NULL: {
      /* NULL值 */
      sqlite3VdbeAddOp2(v, OP_Null, 0, target);
      return target;
    }

    /* ========== 列引用 ========== */
    case TK_COLUMN: {
      /* 列引用：从游标读取 */
      int iCur;          // 游标编号
      int iColumn;       // 列索引

      iCur = pExpr->iTable;
      iColumn = pExpr->iColumn;

      if( iColumn<0 ){
        /* ROWID */
        sqlite3VdbeAddOp2(v, OP_Rowid, iCur, target);
      }else{
        /* 普通列 */
        sqlite3VdbeAddOp3(v, OP_Column, iCur, iColumn, target);
      }
      return target;
    }

    /* ========== 算术运算 ========== */
    case TK_PLUS: {
      /* 加法 */
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp3(v, OP_Add, r1, r2, target);
      return target;
    }

    case TK_MINUS: {
      /* 减法 */
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp3(v, OP_Subtract, r1, r2, target);
      return target;
    }

    case TK_STAR: {
      /* 乘法 */
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp3(v, OP_Multiply, r1, r2, target);
      return target;
    }

    case TK_SLASH: {
      /* 除法 */
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp3(v, OP_Divide, r1, r2, target);
      return target;
    }

    /* ========== 比较运算 ========== */
    case TK_EQ: {
      /* 相等比较 */
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp4(v, OP_Eq, r1, r2, target,
                        (char*)pExpr->pLeft, P4_COLLSEQ);
      return target;
    }

    case TK_LT: {
      /* 小于 */
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp4(v, OP_Lt, r1, r2, target,
                        (char*)pExpr->pLeft, P4_COLLSEQ);
      return target;
    }

    /* ========== 逻辑运算 ========== */
    case TK_AND: {
      /* 逻辑AND：短路求值 */
      int dest = sqlite3VdbeMakeLabel(pParse);
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);

      /* 如果左操作数为假，跳过右操作数 */
      sqlite3VdbeAddOp2(v, OP_IfNot, r1, dest);

      /* 计算右操作数 */
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp3(v, OP_And, r1, r2, target);

      sqlite3VdbeResolveLabel(v, dest);
      return target;
    }

    case TK_OR: {
      /* 逻辑OR：短路求值 */
      int dest = sqlite3VdbeMakeLabel(pParse);
      int r1 = sqlite3ExprCodeTemp(pParse, pExpr->pLeft, &inReg);

      /* 如果左操作数为真，跳过右操作数 */
      sqlite3VdbeAddOp2(v, OP_If, r1, dest);

      /* 计算右操作数 */
      int r2 = sqlite3ExprCodeTemp(pParse, pExpr->pRight, &inReg);
      sqlite3VdbeAddOp3(v, OP_Or, r1, r2, target);

      sqlite3VdbeResolveLabel(v, dest);
      return target;
    }

    /* ========== 函数调用 ========== */
    case TK_FUNCTION: {
      /* 函数调用 */
      ExprList *pList = pExpr->pList;
      FuncDef *pDef = pExpr->u.pDef;
      int nArg = pList ? pList->nExpr : 0;

      /* 编译参数 */
      int r1 = ++pParse->nMem;
      for(int i=0; i<nArg; i++){
        sqlite3ExprCode(pParse, pList->a[i].pExpr, r1+i);
      }

      /* 调用函数 */
      sqlite3VdbeAddOp4(v, OP_Function, r1, nArg, target,
                        (char*)pDef, P4_FUNCDEF);

      return target;
    }

    /* ========== 其他 ========== */
    default: {
      /* 递归处理 */
      return sqlite3ExprCodeTarget(pParse, pExpr->pLeft, target);
    }
  }
}

/*
** 编译表达式到临时寄存器
**
** 源码：src/expr.c:1500-1600
*/
int sqlite3ExprCodeTemp(
  Parse *pParse,
  Expr *pExpr,
  int *pReg
){
  int r1;

  /* 尝试复用寄存器 */
  if( pExpr->op==TK_COLUMN || pExpr->op==TK_REGISTER ){
    r1 = pExpr->iTable;
  }else{
    r1 = ++pParse->nMem;
  }

  if( pReg ) *pReg = r1;
  return sqlite3ExprCodeTarget(pParse, pExpr, r1);
}
```

### 表达式优化

**源码**: `src/expr.c:2000-3000`

```c
/*
** 常量折叠
**
** 源码：src/expr.c:2200-2400
**
** 编译时计算常量表达式
*/
int sqlite3ExprCodeConstant(Parse *pParse, Expr *pExpr){
  /* 检查是否为常量表达式 */
  if( !ExprIsConstant(pExpr) ){
    return 0;
  }

  /* 尝试求值 */
  sqlite3_value *pVal = sqlite3ValueFromExpr(pExpr);

  if( pVal ){
    /* 编译为常量 */
    if( sqlite3_value_type(pVal)==SQLITE_INTEGER ){
      sqlite3VdbeAddOp4(pParse->pVdbe, OP_Int64, 0, ++pParse->nMem, 0,
                        (char*)sqlite3_value_int64(pVal), P4_INT64);
    }else if( sqlite3_value_type(pVal)==SQLITE_FLOAT ){
      sqlite3VdbeAddOp4(pParse->pVdbe, OP_Real, 0, ++pParse->nMem, 0,
                        (char*)sqlite3_value_double(pVal), P4_REAL);
    }else if( sqlite3_value_type(pVal)==SQLITE_TEXT ){
      sqlite3VdbeAddOp4(pParse->pVdbe, OP_String8, 0, ++pParse->nMem, 0,
                        (char*)sqlite3_value_text(pVal), P4_STRING);
    }

    sqlite3ValueFree(pVal);
    return pParse->nMem;
  }

  return 0;
}

/*
** 表达式简化
**
** 源码：src/expr.c:2400-2600
*/
Expr *sqlite3ExprSimplify(Expr *pExpr){
  if( pExpr==0 ) return 0;

  /* 递归简化子表达式 */
  pExpr->pLeft = sqlite3ExprSimplify(pExpr->pLeft);
  pExpr->pRight = sqlite3ExprSimplify(pExpr->pRight);

  /* 应用简化规则 */
  switch( pExpr->op ){
    case TK_PLUS: {
      /* x + 0 => x */
      if( pExpr->pRight->op==TK_INTEGER &&
          pExpr->pRight->u.iValue==0 ){
        return pExpr->pLeft;
      }
      /* 0 + x => x */
      if( pExpr->pLeft->op==TK_INTEGER &&
          pExpr->pLeft->u.iValue==0 ){
        return pExpr->pRight;
      }
      break;
    }

    case TK_MINUS: {
      /* x - 0 => x */
      if( pExpr->pRight->op==TK_INTEGER &&
          pExpr->pRight->u.iValue==0 ){
        return pExpr->pLeft;
      }
      break;
    }

    case TK_STAR: {
      /* x * 0 => 0 */
      if( pExpr->pRight->op==TK_INTEGER &&
          pExpr->pRight->u.iValue==0 ){
        return pExpr->pRight;
      }
      /* x * 1 => x */
      if( pExpr->pRight->op==TK_INTEGER &&
          pExpr->pRight->u.iValue==1 ){
        return pExpr->pLeft;
      }
      break;
    }

    case TK_AND: {
      /* x AND 0 => 0 */
      if( pExpr->pRight->op==TK_INTEGER &&
          pExpr->pRight->u.iValue==0 ){
        return pExpr->pRight;
      }
      /* x AND 1 => x */
      if( pExpr->pRight->op==TK_INTEGER &&
          pExpr->pRight->u.iValue==1 ){
        return pExpr->pLeft;
      }
      break;
    }
  }

  return pExpr;
}
```

---

## 查询计划编译

### SELECT编译

**源码**: `src/select.c:1000-3000`

```c
/*
** SELECT编译
**
** 源码：src/select.c:1200-2000
*/
int sqlite3Select(
  Parse *pParse,
  Select *pSelect,
  SelectDest *pDest
){
  int rc;                // 返回码
  Vdbe *v = pParse->pVdbe;

  /* 1. 处理FROM子句 */
  rc = sqlite3SelectPrep(pParse, pSelect);
  if( rc ) return rc;

  /* 2. 分析WHERE子句 */
  sqlite3WhereBegin(pParse, pSelect->pWhere);

  /* 3. 编译SELECT列表 */
  int nCol = pSelect->pEList->nExpr;
  for(int i=0; i<nCol; i++){
    Expr *pExpr = pSelect->pEList->a[i].pExpr;
    int target = ++pParse->nMem;
    sqlite3ExprCodeTarget(pParse, pExpr, target);
  }

  /* 4. 处理GROUP BY */
  if( pSelect->pGroupBy ){
    sqlite3ExprListCode(pParse, pSelect->pGroupBy, ++pParse->nMem);
  }

  /* 5. 处理HAVING */
  if( pSelect->pHaving ){
    int addr = sqlite3VdbeAddOp2(v, OP_If, ++pParse->nMem, 0);
    sqlite3ExprCode(pParse, pSelect->pHaving, ++pParse->nMem);
    sqlite3VdbeJumpHere(v, addr);
  }

  /* 6. 处理DISTINCT */
  if( pSelect->distinct ){
    int r = ++pParse->nMem;
    sqlite3VdbeAddOp4(v, OP_Found, pSelect->iLimit, 0, r,
                      (char*)pSelect->pDistinct, P4_KEYINFO);
  }

  /* 7. 处理ORDER BY */
  if( pSelect->pOrderBy ){
    sqlite3ExprListCode(pParse, pSelect->pOrderBy, ++pParse->nMem);
    sqlite3VdbeAddOp2(v, OP_Sort, 0, 0);
  }

  /* 8. 处理LIMIT */
  if( pSelect->pLimit ){
    int r1 = sqlite3ExprCode(pParse, pSelect->pLimit, ++pParse->nMem);
    sqlite3VdbeAddOp2(v, OP_Limit, r1, 0);
  }

  /* 9. 输出结果 */
  switch( pDest->eDest ){
    case SRT_Output: {
      /* 输出到客户端 */
      sqlite3VdbeAddOp3(v, OP_ResultRow, pDest->iMem, nCol, 0);
      break;
    }
    case SRT_Table: {
      /* 插入到表 */
      sqlite3VdbeAddOp2(v, OP_NewRowid, pDest->iSDParm, ++pParse->nMem);
      sqlite3VdbeAddOp3(v, OP_Insert, pDest->iSDParm, pDest->iMem, nCol);
      break;
    }
  }

  /* 10. 结束查询 */
  sqlite3WhereEnd(pParse);

  return SQLITE_OK;
}
```

### WHERE编译

**源码**: `src/where.c:2000-4000`

```c
/*
** WHERE子句编译
**
** 源码：src/where.c:2200-3000
*/
void sqlite3WhereBegin(
  Parse *pParse,
  Expr *pWhere
){
  Vdbe *v = pParse->pVdbe;
  WhereInfo *pWInfo;
  int i;

  /* 1. 构建WHERE信息 */
  pWInfo = sqlite3WhereBegin(pParse, pWhere);

  /* 2. 生成循环 */
  for(i=0; i<pWInfo->nLevel; i++){
    WhereLevel *pLevel = &pWInfo->a[i];

    /* 打开游标 */
    sqlite3VdbeAddOp3(v, OP_OpenRead, pLevel->iTabCur,
                      pLevel->iRoot, 0);

    if( pLevel->pIdx ){
      /* 使用索引 */
      sqlite3VdbeAddOp3(v, OP_OpenRead, pLevel->iIdxCur,
                        pLevel->pIdx->tnum, 0);
    }

    /* 定位到第一条记录 */
    sqlite3VdbeAddOp2(v, OP_Rewind, pLevel->iTabCur,
                      pLevel->addrBrk);

    /* 编译WHERE条件 */
    if( pLevel->pWhere ){
      int r1 = sqlite3ExprCode(pParse, pLevel->pWhere, ++pParse->nMem);
      sqlite3VdbeAddOp2(v, OP_IfNot, r1, pLevel->addrCont);
    }
  }

  /* 3. 添加Next循环 */
  for(i=pWInfo->nLevel-1; i>=0; i--){
    WhereLevel *pLevel = &pWInfo->a[i];

    sqlite3VdbeAddOp2(v, OP_Next, pLevel->iTabCur,
                      pLevel->addrBrk);
    sqlite3VdbeJumpHere(v, pLevel->addrCont);
  }
}
```

---

## 控制流编译

### 条件跳转

**源码**: `src/vdbeaux.c:500-800`

```c
/*
** 跳转标签管理
**
** 源码：src/vdbeaux.c:550-650
*/

/*
** 创建标签
**
** 标签：未解析的跳转目标
*/
int sqlite3VdbeMakeLabel(Parse *pParse){
  Vdbe *v = pParse->pVdbe;

  /* 分配标签编号 */
  int label = ++pParse->nLabel;

  /* 初始化为-1（未解析） */
  if( pParse->aLabel==0 ){
    pParse->aLabel = sqlite3Malloc(sizeof(int)*10);
    pParse->nLabelAlloc = 10;
  }

  if( pParse->nLabel>=pParse->nLabelAlloc ){
    pParse->nLabelAlloc *= 2;
    pParse->aLabel = sqlite3Realloc(pParse->aLabel,
                                    sizeof(int)*pParse->nLabelAlloc);
  }

  pParse->aLabel[label-1] = -1;
  return -label;
}

/*
** 解析标签
**
** 设置标签的实际位置
*/
void sqlite3VdbeResolveLabel(Vdbe *v, int label){
  /* 标签是负数 */
  if( label>0 ) return;

  label = -label;

  /* 获取当前地址 */
  int addr = v->nOp;

  /* 设置标签位置 */
  pParse->aLabel[label-1] = addr;

  /* 修复所有引用 */
  for(int i=0; i<v->nOp; i++){
    if( v->aOp[i].p2==-label ){
      v->aOp[i].p2 = addr;
    }
  }
}

/*
** 条件跳转
**
** 源码：src/expr.c:3000-3200
*/
int sqlite3IfTrue(Parse *pParse, Expr *pExpr, int dest){
  int r1 = sqlite3ExprCode(pParse, pExpr, ++pParse->nMem);
  return sqlite3VdbeAddOp2(pParse->pVdbe, OP_If, r1, dest);
}

int sqlite3IfFalse(Parse *pParse, Expr *pExpr, int dest){
  int r1 = sqlite3ExprCode(pParse, pExpr, ++pParse->nMem);
  return sqlite3VdbeAddOp2(pParse->pVdbe, OP_IfNot, r1, dest);
}
```

### 循环编译

**源码**: `src/select.c:4000-5000`

```c
/*
** 循环结构
**
** 源码：src/select.c:4200-4500
*/

/*
** FOR循环（用于SELECT）
**
** 编译模式：
**   LOOP_START:
**     Next cur, LOOP_END
**     ...
**     Goto LOOP_START
**   LOOP_END:
*/
void sqlite3CodeLoop(
  Parse *pParse,
  int iCur,               // 游标编号
  int addrStart,          // 循环开始地址
  int addrEnd             // 循环结束地址
){
  Vdbe *v = pParse->pVdbe;

  /* 添加Next指令 */
  sqlite3VdbeAddOp3(v, OP_Next, iCur, addrStart, addrEnd);

  /* 设置跳转目标 */
  sqlite3VdbeJumpHere(v, addrEnd);
}

/*
** WHILE循环（用于JOIN）
*/
void sqlite3CodeWhile(
  Parse *pParse,
  int addrStart,
  int addrEnd
){
  Vdbe *v = pParse->pVdbe;

  /* 跳转到开始 */
  sqlite3VdbeGoto(v, addrStart);

  /* 设置结束标签 */
  sqlite3VdbeJumpHere(v, addrEnd);
}
```

---

## 优化技术

### 常量传播

**源码**: `src/expr.c:3500-4000`

```c
/*
** 常量传播
**
** 源码：src/expr.c:3600-3800
**
** 将常量值传播到使用点
*/
void sqlite3ExprConstantPropagation(Expr *pExpr){
  if( pExpr==0 ) return;

  /* 检查是否为常量 */
  if( pExpr->op==TK_INTEGER || pExpr->op==TK_FLOAT ||
      pExpr->op==TK_STRING || pExpr->op==TK_NULL ){
    pExpr->flags |= EP_Constant;
  }

  /* 递归处理 */
  sqlite3ExprConstantPropagation(pExpr->pLeft);
  sqlite3ExprConstantPropagation(pExpr->pRight);
}
```

### 死代码消除

**源码**: `src/vdbeaux.c:1000-1500`

```c
/*
** 死代码消除
**
** 源码：src/vdbeaux.c:1100-1300
**
** 移除永远不会执行的操作码
*/
void sqlite3VdbeDeleteDeadCode(Vdbe *p){
  unsigned char *pSeen;    // 已访问标记
  int i;

  /* 分配标记数组 */
  pSeen = sqlite3MallocZero(p->nOp);

  /* 标记可达操作码 */
  pSeen[0] = 1;
  for(i=0; i<p->nOp; i++){
    if( !pSeen[i] ) continue;

    Op *pOp = &p->aOp[i];

    /* 标记跳转目标 */
    if( pOp->opcode==OP_Goto ){
      if( pOp->p2>=0 && pOp->p2<p->nOp ){
        pSeen[pOp->p2] = 1;
      }
    }

    /* 标记条件跳转 */
    if( pOp->opcode==OP_If || pOp->opcode==OP_IfNot ){
      if( pOp->p2>=0 && pOp->p2<p->nOp ){
        pSeen[pOp->p2] = 1;
      }
      pSeen[i+1] = 1;  // fallthrough
    }
  }

  /* 移除不可达操作码 */
  int n = 0;
  for(i=0; i<p->nOp; i++){
    if( pSeen[i] ){
      if( n!=i ){
        p->aOp[n] = p->aOp[i];
      }
      n++;
    }
  }

  p->nOp = n;
  sqlite3Free(pSeen);
}
```

### 寄存器重用

**源码**: `src/vdbeaux.c:1500-2000`

```c
/*
** 寄存器分配
**
** 源码：src/vdbeaux.c:1600-1800
**
** 重用寄存器减少内存使用
*/

/*
** 分配寄存器
**
** 策略：优先复用已释放的寄存器
*/
int sqlite3GetTempReg(Parse *pParse){
  /* 检查空闲列表 */
  if( pParse->nTempReg>0 ){
    return pParse->aTempReg[--pParse->nTempReg];
  }

  /* 分配新寄存器 */
  return ++pParse->nMem;
}

/*
** 释放寄存器
**
** 源码：src/vdbeaux.c:1700-1750
*/
void sqlite3ReleaseTempReg(Parse *pParse, int iReg){
  /* 添加到空闲列表 */
  if( pParse->nTempReg<20 ){
    pParse->aTempReg[pParse->nTempReg++] = iReg;
  }
}

/*
** 清理所有临时寄存器
**
** 源码：src/vdbeaux.c:1750-1800
*/
void sqlite3ClearTempRegs(Parse *pParse){
  pParse->nTempReg = 0;
}
```

---

## 代码生成实战

### 完整示例：SELECT编译

```sql
-- SQL
SELECT name, age * 2 FROM users WHERE age > 25;
```

```c
/*
** 生成的VDBE字节码
**
** 源码：模拟输出
*/

/* 1. 打开表 */
sqlite3VdbeAddOp3(v, OP_OpenRead, 0, 2, 0);

/* 2. 开始扫描 */
sqlite3VdbeAddOp2(v, OP_Rewind, 0, 15);

/* 3. 循环开始 */
/*    读取列 */
sqlite3VdbeAddOp3(v, OP_Column, 0, 1, 1);  // name -> r1
sqlite3VdbeAddOp3(v, OP_Column, 0, 2, 2);  // age -> r2

/*    WHERE条件 */
sqlite3VdbeAddOp2(v, OP_Integer, 25, 3);    // 25 -> r3
sqlite3VdbeAddOp4(v, OP_Gt, 2, 3, 4, 0, 0); // r2 > r3 -> r4

/*    跳过不满足条件的行 */
sqlite3VdbeAddOp2(v, OP_IfNot, 4, 12);     // if not r4 goto 12

/*    计算表达式 */
sqlite3VdbeAddOp2(v, OP_Integer, 2, 5);     // 2 -> r5
sqlite3VdbeAddOp3(v, OP_Multiply, 2, 5, 6); // r2 * r5 -> r6

/*    输出结果 */
sqlite3VdbeAddOp3(v, OP_ResultRow, 1, 2, 0);

/* 4. 下一条记录 */
sqlite3VdbeAddOp2(v, OP_Next, 0, 3);

/* 5. 结束 */
sqlite3VdbeAddOp1(v, OP_Halt, 0);
```

### 完整示例：INSERT编译

```sql
-- SQL
INSERT INTO users (name, age) VALUES ('Alice', 30);
```

```c
/*
** 生成的VDBE字节码
*/

/* 1. 打开表 */
sqlite3VdbeAddOp3(v, OP_OpenWrite, 0, 2, 0);

/* 2. 生成新ROWID */
sqlite3VdbeAddOp2(v, OP_NewRowid, 0, 1);  // new rowid -> r1

/* 3. 编译值 */
sqlite3VdbeAddOp4(v, OP_String8, 0, 2, 0, "Alice", P4_STRING);
sqlite3VdbeAddOp2(v, OP_Integer, 30, 3);

/* 4. 构造记录 */
sqlite3VdbeAddOp3(v, OP_MakeRecord, 2, 2, 4); // r2, r3 -> r4

/* 5. 插入 */
sqlite3VdbeAddOp3(v, OP_Insert, 0, 4, 1);

/* 6. 增加变更计数 */
sqlite3VdbeAddOp1(v, OP_InsertInt, 1);

/* 7. 结束 */
sqlite3VdbeAddOp1(v, OP_Halt, 0);
```

---

## 总结

### 代码生成算法总结

| 算法 | 目标 | 复杂度 | 源码位置 |
|------|------|--------|----------|
| 表达式编译 | 编译表达式树 | O(n) | expr.c:1200 |
| 常量折叠 | 编译时求值 | O(1) | expr.c:2200 |
| 表达式简化 | 代数简化 | O(n) | expr.c:2400 |
| WHERE编译 | 生成循环 | O(n²) | where.c:2200 |
| 死代码消除 | 移除不可达码 | O(n) | vdbeaux.c:1100 |
| 寄存器分配 | 重用寄存器 | O(1) | vdbeaux.c:1600 |

### 优化技巧

1. **编译时优化**
   - 常量折叠
   - 常量传播
   - 表达式简化
   - 死代码消除

2. **代码生成优化**
   - 寄存器重用
   - 跳转优化
   - 内联小函数
   - 特殊操作码

3. **运行时优化**
   - 即时编译（JIT）实验性支持
   - 操作码融合
   - 缓存解释结果

---

**相关阅读**:
- [VDBE虚拟机完全解析](./VDBE虚拟机完全解析.md)
- [VDBE操作码完全参考手册](./VDBE操作码完全参考手册.md)
- [SQL执行全流程追踪](./SQL执行全流程追踪.md)
- [查询优化器成本估算算法详解](./查询优化器成本估算算法详解.md)

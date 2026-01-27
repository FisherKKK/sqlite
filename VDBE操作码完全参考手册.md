# VDBE操作码完全参考手册

> 📖 SQLite虚拟机字节码指令全集 - 完整参考手册

---

## 📖 目录

- [操作码分类与概览](#操作码分类与概览)
- [控制流操作码](#控制流操作码)
- [数学运算操作码](#数学运算操作码)
- [字符串操作码](#字符串操作码)
- [B-tree操作码](#b-tree操作码)
- [记录操作码](#记录操作码)
- [函数与聚合操作码](#函数与聚合操作码)
- [事务操作码](#事务操作码)
- [辅助操作码](#辅助操作码)
- [操作码执行流程](#操作码执行流程)
- [实战：手写字节码](#实战手写字节码)

---

## 操作码分类与概览

### 操作码统计

SQLite 3.x 包含 **约150-200个** 操作码（不同版本略有差异）

**源码**: `src/vdbe.c` (包含所有操作码实现)

**分类统计**:

| 类别 | 数量 | 说明 |
|------|------|------|
| 控制流 | 15+ | 跳转、循环、条件分支 |
| 数学运算 | 20+ | 算术、位运算、逻辑 |
| 字符串 | 15+ | 拼接、比较、匹配 |
| B-tree | 25+ | 表/索引操作 |
| 记录操作 | 20+ | 记录构造、解析、比较 |
| 函数调用 | 10+ | 标量函数、聚合函数 |
| 事务管理 | 10+ | 事务开始/提交/回滚 |
| 辅助操作 | 30+ | 类型转换、复制、移动 |

### 操作码命名规范

```c
/*
** 命名模式: OP_<Name>
**
** 常见前缀:
** - 无前缀: 标准操作
** - String*: 字符串操作
** - Blob*: 二进制操作
** - MustBeInt: 整数检查
** - Real: 浮点操作
** - Nullable: 可空操作
*/
```

---

## 控制流操作码

### OP_Init - 初始化

```c
/* OP_Init P1 P2 * * *
**
** 程序入口点
**
** P1: 跳转目标（通常在最后）
** P2: 保留（未使用）
**
** 效果：
** - 初始化执行环境
** - 跳转到P1（通常程序末尾的Halt）
** - 实际开始执行在下一个操作码
*/
case OP_Init: {
  // 设置程序计数器
  pc = pOp->p2 - 1;
  break;
}
```

### OP_Goto - 无条件跳转

```c
/* OP_Goto * P2 * * *
**
** 无条件跳转
**
** P1: 未使用
** P2: 跳转目标地址
**
** 效果：pc = P2 - 1（因为循环结束后会pc++）
*/
case OP_Goto: {
  pc = pOp->p2 - 1;
  break;
}
```

### OP_If / OP_IfNot - 条件跳转

```c
/* OP_If P1 P2 P3 * *
**
** 条件为真时跳转
**
** P1: 条件（寄存器）
** P2: 为真时跳转目标
** P3: 为假时跳转目标（可选）
**
** 伪代码：
** if( r[P1] ) goto P2;
** else if( P3 ) goto P3;
*/
case OP_If: {
  pIn1 = &aMem[pOp->p1];
  if( sqlite3VdbeBoolean(pIn1) ){
    pc = pOp->p2 - 1;
  } else if( pOp->p3 ){
    pc = pOp->p3 - 1;
  }
  break;
}

/* OP_IfNot P1 P2 * * *
**
** 条件为假时跳转
**
** P1: 条件（寄存器）
** P2: 为假时跳转目标
**
** 伪代码：
** if( !r[P1] ) goto P2;
*/
case OP_IfNot: {
  pIn1 = &aMem[pOp->p1];
  if( !sqlite3VdbeBoolean(pIn1) ){
    pc = pOp->p2 - 1;
  }
  break;
}
```

### OP_IsNull / OP_NotNull

```c
/* OP_IsNull P1 P2 * * *
**
** 检查是否为NULL
**
** P1: 要检查的寄存器
** P2: 如果是NULL，跳转到P2
**
** 常用于WHERE子句的NULL检查
*/
case OP_IsNull: {
  pIn1 = &aMem[pOp->p1];
  if( (pIn1->flags & MEM_Null)!=0 ){
    pc = pOp->p2 - 1;
  }
  break;
}

/* OP_NotNull P1 P2 * * *
**
** 检查是否不为NULL
**
** P1: 要检查的寄存器
** P2: 如果不是NULL，跳转到P2
*/
case OP_NotNull: {
  pIn1 = &aMem[pOp->p1];
  if( (pIn1->flags & MEM_Null)==0 ){
    pc = pOp->p2 - 1;
  }
  break;
}
```

### OP_Halt - 停止执行

```c
/* OP_Halt P1 P2 * * *
**
** 终止程序
**
** P1: 返回码（SQLITE_OK = 0）
** P2: 错误是否静态（用于错误处理）
**
** 这是每个VDBE程序的最后一个操作码
*/
case OP_Halt: {
  if( pOp->p1==SQLITE_OK && pOp->p2==OE_Abort ){
    // 正常停止
    rc = SQLITE_OK;
  } else {
    // 错误停止
    rc = pOp->p1;
  }
  goto vdbe_return;
}
```

---

## 数学运算操作码

### OP_Integer - 加载整数常量

```c
/* OP_Integer P1 P2 * * *
**
** 加载整数常量到寄存器
**
** P1: 整数值
** P2: 目标寄存器
**
** 示例：
** OP_Integer 42, r1    -- r1 = 42
** OP_Integer 0, r2     -- r2 = 0
*/
case OP_Integer: {
  pOut = &aMem[pOp->p2];
  memSetInt64(pOut, pOp->p1);
  break;
}

// 辅助函数：设置整数
static void memSetInt64(Mem *pMem, i64 val){
  sqlite3VdbeMemSetNull(pMem);
  pMem->u.i = val;
  pMem->flags = MEM_Int;
}
```

### OP_Int64 - 加载64位整数

```c
/* OP_Int64 * P2 P3 * *
**
** 加载64位整数常量
**
** P2 P3: 组合成64位值 (P3<<32 | P2)
** 目标: r[P1]
**
** 用于大于P1范围（16位）的整数
*/
case OP_Int64: {
  pOut = &aMem[pOp->p1];
  pOut->u.i = (i64)pOp->p3<<32 | (u64)pOp->p2;
  pOut->flags = MEM_Int;
  break;
}
```

### OP_Real - 加载浮点数

```c
/* OP_Real * P2 * * *
**
** 加载浮点数常量
**
** P2: 浮点数值（存储在P4中）
** P1: 目标寄存器
*/
case OP_Real: {
  pOut = &aMem[pOp->p1];
  pOut->r = pOp->p4.pReal;
  pOut->flags = MEM_Real;
  break;
}
```

### OP_Add / OP_Subtract / OP_Multiply / OP_Divide

```c
/* OP_Add P1 P2 P3 * *
**
** 加法运算
**
** P1: 左操作数寄存器
** P2: 右操作数寄存器
** P3: 结果寄存器
**
** 伪代码：r[P3] = r[P1] + r[P2]
*/
case OP_Add: {
  pIn1 = &aMem[pOp->p1];
  pIn2 = &aMem[pOp->p2];
  pOut = &aMem[pOp->p3];

  // 类型提升和计算
  int rc = sqlite3VdbeAdd(pOut, pIn1, pIn2);
  if( rc ) goto abort_due_to_error;
  break;
}

/* 加法实现细节 */
static int sqlite3VdbeAdd(Mem *pOut, const Mem *pIn1, const Mem *pIn2){
  // 1. 处理NULL情况
  if( (pIn1->flags | pIn2->flags) & MEM_Null ){
    sqlite3VdbeMemSetNull(pOut);
    return SQLITE_OK;
  }

  // 2. 类型提升
  // 整数 + 整数 -> 整数
  // 整数 + 浮点 -> 浮点
  // 浮点 + 浮点 -> 浮点

  if( (pIn1->flags & pIn2->flags & MEM_Int)!=0 ){
    // 整数加法（检查溢出）
    i64 iA = pIn1->u.i;
    i64 iB = pIn2->u.i;
    pOut->u.i = iA + iB;
    pOut->flags = MEM_Int;
  } else {
    // 浮点加法
    double rA = sqlite3VdbeRealValue(pIn1);
    double rB = sqlite3VdbeRealValue(pIn2);
    pOut->r = rA + rB;
    pOut->flags = MEM_Real;
  }

  return SQLITE_OK;
}

/* OP_Subtract P1 P2 P3 * *
** 减法：r[P3] = r[P1] - r[P2]
*/
case OP_Subtract: {
  // 类似Add，但调用sqlite3VdbeSubtract
  break;
}

/* OP_Multiply P1 P2 P3 * *
** 乘法：r[P3] = r[P1] * r[P2]
*/
case OP_Multiply: {
  // 检查整数溢出，或使用浮点
  break;
}

/* OP_Divide P1 P2 P3 * *
** 除法：r[P3] = r[P1] / r[P2]
**
** 特殊处理：
** - 除以0 -> NULL
** - 整数除法 -> 浮点结果
*/
case OP_Divide: {
  // 除法实现
  break;
}
```

### OP_Remainder - 取模

```c
/* OP_Remainder P1 P2 P3 * *
**
** 取模运算
**
** r[P3] = r[P1] % r[P2]
**
** 只对整数有效
** 除以0 -> NULL
*/
case OP_Remainder: {
  // 取模实现
  break;
}
```

### OP_BitAnd / OP_BitOr / OP_ShiftLeft / OP_ShiftRight

```c
/* OP_BitAnd P1 P2 P3 * *
** 按位与：r[P3] = r[P1] & r[P2]
*/

/* OP_BitOr P1 P2 P3 * *
** 按位或：r[P3] = r[P1] | r[P2]
*/

/* OP_ShiftLeft P1 P2 P3 * *
** 左移：r[P3] = r[P1] << r[P2]
*/

/* OP_ShiftRight P1 P2 P3 * *
** 右移：r[P3] = r[P1] >> r[P2]
*/
```

---

## 字符串操作码

### OP_String8 - 加载字符串常量

```c
/* OP_String8 * P2 * P4 *
**
** 加载UTF-8字符串
**
** P2: 目标寄存器
** P4: 字符串指针
**
** 示例：
** OP_String8 0, 'Hello World', r1
*/
case OP_String8: {
  pOut = &aMem[pOp->p2];
  assert( pOp->p4.z!=0 );
  assert( pOp->p4type==P4_STATIC );
  sqlite3VdbeMemSetStr(pOut, pOp->p4.z, -1, SQLITE_UTF8, SQLITE_STATIC);
  break;
}
```

### OP_Concat - 字符串拼接

```c
/* OP_Concat P1 P2 P3 * *
**
** 字符串拼接
**
** P1: 字符串数量
** P2-P2+P1-1: 源寄存器
** P3: 目标寄存器
**
** 示例：
** OP_Concat 2, r1, r3  -- r3 = r1 || r2
**
** 特殊处理：
** - 如果任何操作数为NULL，结果为NULL
** - 自动类型转换（数字->字符串）
*/
case OP_Concat: {
  int nArg = pOp->p1;  // 操作数数量

  // 检查NULL
  for(int i=0; i<nArg; i++){
    pIn1 = &aMem[pOp->p2 + i];
    if( (pIn1->flags & MEM_Null)!=0 ){
      sqlite3VdbeMemSetNull(&aMem[pOp->p3]);
      break;
    }
  }

  // 计算总长度
  int nTotal = 0;
  for(int i=0; i<nArg; i++){
    pIn1 = &aMem[pOp->p2 + i];
    int n = pIn1->n;
    if( n<0 ){
      // 需要获取字符串长度
      sqlite3VdbeMemToString(pIn1);
      n = pIn1->n;
    }
    nTotal += n;
  }

  // 分配结果
  pOut = &aMem[pOp->p3];
  sqlite3VdbeMemGrow(pOut, nTotal+1, 1);
  pOut->n = nTotal;
  pOut->flags = MEM_Str;
  pOut->enc = SQLITE_UTF8;

  // 拼接
  char *zOut = pOut->z;
  for(int i=0; i<nArg; i++){
    pIn1 = &aMem[pOp->p2 + i];
    int n = pIn1->n;
    memcpy(zOut, pIn1->z, n);
    zOut += n;
  }
  *zOut = '\0';

  break;
}
```

### OP_Length - 字符串长度

```c
/* OP_String P1 P2 * * *
**
** 获取字符串长度
**
** P1: 源寄存器
** P2: 目标寄存器
**
** 示例：SELECT LENGTH(name)
*/
case OP_String: {
  pIn1 = &aMem[pOp->p1];
  pOut = &aMem[pOp->p2];

  // 获取长度
  int len = sqlite3VdbeMemLength(pIn1);
  pOut->u.i = len;
  pOut->flags = MEM_Int;

  break;
}
```

### OP_Substr - 子串

```c
/* OP_Substr P1 P2 P3 * *
**
** 获取子串
**
** P1: 源字符串寄存器
** P2: 起始位置（从1开始）
** P3: 长度
** 结果: r[P1] = substr(r[P2], r[P3], r[P4])
**
** 示例：
** SELECT substr('hello', 2, 3) -> 'ell'
*/
case OP_Substr: {
  // 子串实现
  break;
}
```

---

## B-tree操作码

### OP_OpenRead / OP_OpenWrite - 打开游标

```c
/* OP_OpenRead P1 P2 P3 P4 P5
**
** 打开只读游标
**
** P1: 游标编号
** P2: 根页号（数据库中表的B-tree根）
** P3: 表个数（0=主数据库, 1=临时数据库）
** P4: 表名（仅用于错误消息）
** P5: 标志位
**
** OP_OpenWrite类似，但以写模式打开
*/

/* OP_OpenWrite P1 P2 P3 P4 P5
**
** 打开读写游标
**
** 参数同OpenRead
**
** 自动开始写事务
*/

case OP_OpenRead:
case OP_OpenWrite: {
  int iDb = pOp->p3;      // 数据库编号
  int wrFlag = (pOp->opcode==OP_OpenWrite);  // 写标志

  // 获取表的根页号
  Pgno pgnoRoot = pOp->p2;

  // 打开B-tree游标
  Btree *pBt = db->aDb[iDb].pBt;
  VdbeCursor *pCur = allocateCursor(p, pOp->p1, nField, iDb);
  if( pCur==0 ) goto no_mem;

  // 设置游标
  pCur->nullRow = 1;
  pCur->isTable = 1;  // 假设是表（非索引）

  // 打开B-tree
  rc = sqlite3BtreeCursor(pBt, pgnoRoot, wrFlag,
                          0, &pCur->pCursor);
  if( rc ) goto abort_due_to_error;

  // 设置游标类型
  pCur->curFlags |= BTCF_TaCursor;

  break;
}
```

### OP_Rewind - 移到第一条记录

```c
/* OP_Rewind P1 P2 * * *
**
** 将游标重置到第一条记录
**
** P1: 游标编号
** P2: 如果表为空，跳转到P2
**
** 通常与OP_Next配合使用做循环
**
** 伪代码模式：
** OP_Rewind cursor, 10   -- 如果为空goto 10
** ... 处理第一条记录 ...
** OP_Next cursor, 5      -- 下一条，如果没有goto 5
** goto 2                 -- 循环
*/
case OP_Rewind: {
  VdbeCursor *pC = p->apCsr[pOp->p1];

  // 移动到第一条记录
  rc = sqlite3BtreeFirst(pC->pCursor, &res);
  pC->nullRow = 0;
  pC->deferredMoveto = 0;

  if( rc!=SQLITE_OK ) goto abort_due_to_error;

  // 如果没有记录，跳转
  if( res ){
    pc = pOp->p2 - 1;
  }

  break;
}
```

### OP_Next - 移动到下一条记录

```c
/* OP_Next P1 P2 * * *
**
** 移动到下一条记录
**
** P1: 游标编号
** P2: 如果没有更多记录，跳转到P2
**
** 与OP_Rewind配合实现表扫描循环
*/
case OP_Next: {
  VdbeCursor *pC = p->apCsr[pOp->p1];

  // 移动到下一条
  rc = sqlite3BtreeNext(pC->pCursor, &res);

  if( rc ) goto abort_due_to_error;

  // 检查是否到达末尾
  if( res ){
    // 没有更多记录
    pc = pOp->p2 - 1;
    pC->nullRow = 1;
  }

  break;
}
```

### OP_SeekGE / OP_SeekGT - 索引查找

```c
/* OP_SeekGE P1 P2 P3 P4 *
**
** 在B-tree中查找键>=目标值的位置
**
** P1: 游标编号
** P2: 键的寄存器
** P3: 键的个数
** P4: 前缀长度（用于部分键匹配）
**
** 优化：二分查找 + 树遍历
*/

/* OP_SeekGT P1 P2 P3 P4 *
**
** 查找键>目标值的位置
*/

case OP_SeekGE: {
  VdbeCursor *pC = p->apCsr[pOp->p1];

  // 从寄存器构造键
  UnpackedRecord *pIdxKey = sqlite3VdbeRecordUnpack(...);

  // 执行查找
  rc = sqlite3BtreeMovetoUnpacked(pC->pCursor, pIdxKey, -1, 0, &res);

  // 如果res<0，需要前进到下一个
  if( res<0 ){
    sqlite3BtreeNext(pC->pCursor, &res);
    res = 0;
  }

  break;
}
```

### OP_Column - 读取列值

```c
/* OP_Column P1 P2 P3 P4 P5
**
** 从当前记录读取列
**
** P1: 游标编号
** P2: 列索引（从0开始）
** P3: 目标寄存器
** P4: 表达式类型（OPFLAG_...）
** P5: 标志位
**
** 伪代码：
** r[P3] = Cursor[P1].Column[P2]
**
** 这是使用最频繁的操作码之一！
*/
case OP_Column: {
  VdbeCursor *pC = p->apCsr[pOp->p1];
  u32 p2 = pOp->p2;          // 列号
  Mem *pDest = &aMem[pOp->p3];  // 目标寄存器

  assert( pC->nullRow==0 );  // 确保不在null行

  // 从B-tree读取载荷
  rc = sqlite3VdbeCursorMoveto(pC);
  if( rc ) goto abort_due_to_error;

  // 读取第p2列
  assert( pC->eCurType==CURTYPE_BTREE );
  rc = sqlite3BtreePayloadChecked(pC->pCursor, offset, amt, pDest);

  break;
}
```

---

## 记录操作码

### OP_MakeRecord - 构造记录

```c
/* OP_MakeRecord P1 P2 P3 P4 *
**
** 从多个值构造一条记录
**
** P1: 起始寄存器
** P2: 字段数量
** P3: 目标寄存器
** P4: 类型字符串（可选）
**
** 伪代码：
** r[P3] = Record(r[P1], r[P1+1], ..., r[P1+P2-1])
**
** 用于INSERT时构造行数据
*/
case OP_MakeRecord: {
  u8 *zNewRecord;        // 新记录
  int nHdr;              // 头部大小
  int nByte;             // 总大小
  int nField = pOp->p2;  // 字段数
  Mem *pRec = &aMem[pOp->p1];  // 起始寄存器

  // 1. 计算头部大小
  nHdr = nField * serialize_type_size;

  // 2. 计算数据大小
  for(int i=0; i<nField; i++){
    Mem *pMem = &pRec[i];
    nByte += serial_type_len(pMem);
  }

  // 3. 分配缓冲区
  zNewRecord = sqlite3DbMallocRaw(db, nHdr + nByte);

  // 4. 写入头部（序列化类型）
  u8 *zHdr = zNewRecord;
  for(int i=0; i<nField; i++){
    putVarint(&zHdr, serial_type_of(&pRec[i]));
  }

  // 5. 写入数据
  u8 *zData = zNewRecord + nHdr;
  for(int i=0; i<nField; i++){
    Mem *pMem = &pRec[i];
    int len = sqlite3VdbeSerialPut(zData, pMem);
    zData += len;
  }

  // 6. 设置结果
  pOut = &aMem[pOp->p3];
  pOut->z = zNewRecord;
  pOut->n = nHdr + nByte;
  pOut->flags = MEM_Blob | MEM_ZeroTerm;
  pOut->xDel = sqlite3DbFree;

  break;
}
```

### OP_Rowid - 获取rowid

```c
/* OP_Rowid P1 P2 * * *
**
** 获取当前记录的rowid
**
** P1: 游标编号
** P2: 目标寄存器
**
** 伪代码：
** r[P2] = Cursor[P1].rowid
**
** 仅用于有rowid的表
*/
case OP_Rowid: {
  VdbeCursor *pC = p->apCsr[pOp->p1];
  i64 rowid;

  // 获取rowid
  rc = sqlite3BtreeKeySize(pC->pCursor, (u64*)&rowid);
  if( rc ) goto abort_due_to_error;

  // 设置结果
  pOut = &aMem[pOp->p2];
  pOut->u.i = rowid;
  pOut->flags = MEM_Int;

  break;
}
```

### OP_Insert - 插入记录

```c
/* OP_Insert P1 P2 P3 P4 P5
**
** 插入新记录到B-tree
**
** P1: 游标编号
** P2: 记录数据寄存器
** P3: rowid寄存器（可选）
** P4: 表名（用于触发器）
** P5: 标志位（OPFLAG_...）
**
** 伪代码：
** INSERT INTO table VALUES(r[P2])
** (如果P3存在，使用r[P3]作为rowid)
**
** 触发器：
** - OPFLAG_NCHANGE: 增加修改计数
** - OPFLAG_LASTROWID: 设置last_insert_rowid
*/
case OP_Insert: {
  VdbeCursor *pC = p->apCsr[pOp->p1];
  Mem *pData = &aMem[pOp->p2];      // 记录数据
  Mem *pKey = &aMem[pOp->p3];        // rowid（如果指定）
  i64 nKey;                          // 实际rowid

  // 1. 确定rowid
  if( pOp->p3 ){
    // 显式指定rowid
    sqlite3VdbeMemIntegerify(pKey);
    nKey = pKey->u.i;
  } else {
    // 自动生成rowid
    rc = sqlite3BtreeLast(pC->pCursor, &nKey);
    if( rc ) goto abort_due_to_error;
    nKey++;
  }

  // 2. 插入记录
  rc = sqlite3BtreeInsert(pC->pCursor, 0, nKey, pData->z, pData->n, 0);

  // 3. 设置last_insert_rowid
  if( pOp->p5 & OPFLAG_LASTROWID ){
    db->lastRowid = nKey;
  }

  // 4. 增加修改计数
  if( pOp->p5 & OPFLAG_NCHANGE ){
    p->nChange++;
  }

  break;
}
```

### OP_Delete - 删除记录

```c
/* OP_Delete P1 P2 P3 P4 *
**
** 删除当前记录
**
** P1: 游标编号
** P2: 保留（未使用）
** P3: 保留（未使用）
** P4: 表名（用于触发器）
** P5: 标志位
**
** 伪代码：
** DELETE FROM table WHERE CURRENT OF cursor
**
** 删除游标当前指向的记录
*/
case OP_Delete: {
  VdbeCursor *pC = p->apCsr[pOp->p1];

  // 删除当前记录
  rc = sqlite3BtreeDelete(pC->pCursor);

  // 增加修改计数
  if( pOp->p5 & OPFLAG_NCHANGE ){
    p->nChange++;
  }

  break;
}
```

---

## 函数与聚合操作码

### OP_Function - 调用标量函数

```c
/* OP_Function P1 P2 P3 P4 *
**
** 调用标量SQL函数
**
** P1: 参数个数
** P2: 参数起始寄存器
** P3: 结果寄存器
** P4: FuncDef*（函数定义）
**
** 示例：
** OP_Function 1, r1, r3, abs
** -- r3 = abs(r1)
*/
case OP_Function: {
  int argc = pOp->p1;
  Mem *pArg = &aMem[pOp->p2];  // 参数数组
  Mem *pRes = &aMem[pOp->p3];  // 结果
  FuncDef *pFunc = pOp->p4.pFunc;

  // 调用函数
  rc = sqlite3ExprCodeInvoke(pFunc, argc, pArg, pRes);

  break;
}
```

### OP_AggStep - 聚合步骤

```c
/* OP_AggStep P1 P2 P3 P4 *
**
** 聚合函数步骤
**
** P1: 参数个数
** P2: 参数起始寄存器
** P3: 聚合上下文寄存器
** P4: FuncDef*（函数定义）
**
** 用于GROUP BY或聚合函数
**
** 调用流程：
** 1. 分组开始：OP_AggStep初始化
** 2. 每行：OP_AggStep累积
** 3. 分组结束：OP_AggFinal获取结果
**
** 示例：
** SELECT COUNT(*), SUM(age) FROM users GROUP BY city
**
** 字节码：
** -- 遍历每一行
** OP_AggStep 0, r1, agg_count, count_func  -- count(*)
** OP_AggStep 1, r2, agg_sum, sum_func      -- sum(age)
** -- 遍历结束
** OP_AggFinal agg_count, r_result1
** OP_AggFinal agg_sum, r_result2
*/
case OP_AggStep: {
  int argc = pOp->p1;
  Mem *pArg = &aMem[pOp->p2];
  Mem *pMem = &aMem[pOp->p3];     // 聚合上下文
  FuncDef *pFunc = pOp->p4.pFunc;

  // 获取或创建聚合上下文
  if( (pMem->flags & MEM_Null)!=0 ){
    // 首次调用，初始化
    rc = createAggContext(pFunc, pMem);
    if( rc ) goto abort_due_to_error;
  }

  // 调用步骤函数
  rc = pFunc->xStep(pFunc->pAppData, argc, pArg, pMem->z);

  break;
}
```

### OP_AggFinal - 聚合最终化

```c
/* OP_AggFinal P1 P2 * * *
**
** 聚合函数最终化
**
** P1: 聚合上下文寄存器
** P2: 结果寄存器
**
** 将聚合结果放入P2，释放P1
*/
case OP_AggFinal: {
  Mem *pMem = &aMem[pOp->p1];
  Mem *pOut = &aMem[pOp->p2];
  FuncDef *pFunc = pMem->u.pDef;

  // 调用最终函数
  if( pFunc->xFinalize ){
    rc = pFunc->xFinalize(pMem);
  }

  // 移动结果到P2
  if( rc==SQLITE_OK ){
    memcpy(pOut, pMem, sizeof(*pMem));
  }

  // 清空上下文
  sqlite3VdbeMemSetNull(pMem);

  break;
}
```

---

## 事务操作码

### OP_Transaction - 开始事务

```c
/* OP_Transaction P1 * * P4 *
**
** 开始事务
**
** P1: 数据库编号（0=主, 1=temp）
** P4: 事务类型（DEFERRED/IMMEDIATE/EXCLUSIVE）
**
** 伪代码：
** BEGIN [DEFERRED|IMMEDIATE|EXCLUSIVE] TRANSACTION
*/
case OP_Transaction: {
  int iDb = pOp->p1;
  u8 eType = (u8)pOp->p4.z[0];  // 事务类型

  // 开始事务
  rc = sqlite3BtreeBeginTrans(db->aDb[iDb].pBt, eType);
  if( rc ) goto abort_due_to_error;

  // 标记事务状态
  db->aDb[iDb].inTrans = 1;

  break;
}
```

### OP_Goto - 提交事务

```c
/* 没有专门的Commit操作码 **
**
** 事务提交是通过Halt之前的状态隐式完成
**
** 提交流程：
** 1. 所有修改已完成
** 2. OP_Halt触发Pager提交
** 3. 写入数据库文件
** 4. 释放锁
*/
```

### OP_IdxInsert - 索引插入

```c
/* OP_IdxInsert P1 P2 P3 P4 *
**
** 插入到索引
**
** P1: 游标编号
** P2: 键寄存器
** P3: rowid寄存器（用于WITHOUT ROWID表）
**
** 与OP_Insert类似，但用于索引
*/
case OP_IdxInsert: {
  VdbeCursor *pC = p->apCsr[pOp->p1];
  Mem *pKey = &aMem[pOp->p2];
  Mem *pData = &aMem[pOp->p3];

  // 插入到索引B-tree
  rc = sqlite3BtreeInsert(pC->pCursor, pKey->z, pKey->n,
                          pData->z, pData->n, 0);

  break;
}
```

---

## 辅助操作码

### OP_Copy - 复制值

```c
/* OP_Copy P1 P2 * * *
**
** 复制寄存器
**
** P1: 源寄存器
** P2: 目标寄存器
**
** 伪代码：r[P2] = r[P1]
*/
case OP_Copy: {
  pIn1 = &aMem[pOp->p1];
  pOut = &aMem[pOp->p2];

  // 深拷贝
  rc = sqlite3VdbeMemCopy(pOut, pIn1);

  break;
}
```

### OP_SCopy - 浅拷贝

```c
/* OP_SCopy P1 P2 * * *
**
** 浅拷贝寄存器
**
** P1: 源寄存器
** P2: 目标寄存器
**
** 伪代码：r[P2] = r[P1]（浅拷贝）
**
** 比Copy快，但要注意副作用
*/
case OP_SCopy: {
  pIn1 = &aMem[pOp->p1];
  pOut = &aMem[pOp->p2];

  // 浅拷贝
  pOut->u = pIn1->u;
  pOut->flags = pIn1->flags;
  // 不复制字符串/二进制内容

  break;
}
```

### OP_ResultRow - 返回结果行

```c
/* OP_ResultRow P1 * * P4 *
**
** 返回结果行给调用者
**
** P1: 结果列数（寄存器从r[P1+1]开始）
** P4: 结果集信息
**
** 每次sqlite3_step()返回一行的标志
*/
case OP_ResultRow: {
  p->nResColumn = pOp->p1;
  p->pResultSet = &aMem[pOp->p1];

  // 返回SQLITE_ROW给调用者
  rc = SQLITE_ROW;
  goto vdbe_return;
}
```

---

## 操作码执行流程

### 主执行循环

**源码**: `src/vdbe.c:1400-1600`

```c
/*
** VDBE主执行循环
**
** 这是整个SQLite的核心执行引擎！
*/
int sqlite3VdbeExec(Vdbe *p){
  // ... 初始化 ...

  // 主循环
  while(1){
    // 获取当前操作码
    pOp = &aOp[pc];

    // 执行操作码
    switch( pOp->opcode ){
      case OP_Init: /* ... */ break;
      case OP_Goto: /* ... */ break;
      case OP_Integer: /* ... */ break;
      // ... 150+个操作码 ...
      case OP_Halt: /* ... */ goto vdbe_return;
    }

    // 下一条指令
    pc++;
  }

vdbe_return:
  // 清理并返回
  return rc;
}
```

### 优化：Computed Goto

```c
/*
** 使用computed goto优化分支预测
**
** 原理：
** - 直接跳转到操作码的case标签
** - 减少switch的比较次数
** - 提高分支预测准确率
**
** 性能提升：10-15%
*/

#ifdef __GNUC__
  // GCC/Clang特定的优化
  static void *aOpCode[] = {
    &&op_Init,
    &&op_Goto,
    &&op_Integer,
    // ... 所有操作码的标签
  };

  // 主循环
  while(1){
    pOp = &aOp[pc];
    pc++;

    // Computed goto
    goto *aOpCode[pOp->opcode];

op_Init:
    // OP_Init实现
    goto jump_to_next;

op_Goto:
    // OP_Goto实现
    goto jump_to_next;

// ... 所有操作码 ...

jump_to_next:
    continue;
  }
#else
  // 标准switch-case
  while(1){
    switch( pOp->opcode ){
      case OP_Init: /* ... */ break;
      // ...
    }
  }
#endif
```

---

## 实战：手写字节码

### 示例1：简单SELECT

```sql
-- SQL
SELECT 42, 'Hello', 3.14;

-- 对应字节码
addr  opcode         p1    p2    p3    p4
----  -------------  ----  ----  ----  -------------------
0     Init           0     15    0
1     Integer        42    1     0
2     String8        0     2     0     'Hello'
3     Real           0     3     0     3.14
4     ResultRow      3     0     0
5     Halt           0     0     0
```

### 示例2：WHERE子句

```sql
-- SQL
SELECT * FROM users WHERE age > 18;

-- 对应字节码
addr  opcode         p1    p2    p3    p4
----  -------------  ----  ----  ----  -------------------
0     Init           0     20    0
1     OpenRead       0     2     0     users
2     Rewind         0     19    0
3       Column       0     2     1     -- age
4       Integer      18    2     0
5       Gt           2     19    1     -- age > 18 ?
6       Column       0     0     3     -- id
7       Column       0     1     4     -- name
8       MakeRecord   3     2     5
9       ResultRow    3     0     0
10    Next           0     3     0
11    Halt           0     0     0
```

### 示例3：聚合查询

```sql
-- SQL
SELECT COUNT(*), AVG(age) FROM users;

-- 对应字节码
addr  opcode         p1    p2    p3    p4
----  -------------  ----  ----  ----  -------------------
0     Init           0     15    0
1     OpenRead       0     2     0     users
2     Rewind         0     13    0
3       AggStep      0     0     1     count_func
4       AggStep      1     2     3     avg_func
5     Next           0     3     0
6     AggFinal       1     1     0
7     AggFinal       3     2     0
8     ResultRow      2     0     0
9     Halt           0     0     0
```

---

## 总结

### 操作码使用频率统计

| 操作码类别 | 使用频率 | 说明 |
|-----------|---------|------|
| Column | 最高 | 读取列是最常见操作 |
| Next | 很高 | 表扫描循环 |
| MakeRecord | 高 | INSERT时构造记录 |
| Integer | 高 | 常量加载 |
| Goto/If | 高 | 控制流 |
| AggStep | 中 | 聚合查询 |
| Function | 中 | 函数调用 |

### 性能关键路径

```
最热的操作码（优化优先级）：
1. OP_Column     - 每个SELECT都会大量使用
2. OP_Next       - 表扫描的核心
3. OP_MakeRecord - INSERT性能关键
4. OP_Rewind     - 循环开始
5. OP_SCopy      - 寄存器复制
```

### 调试技巧

```sql
-- 查看字节码
EXPLAIN SELECT ...;

-- 详细字节码（带注释）
EXPLAIN QUERY PLAN SELECT ...;

-- 完整执行追踪
PRAGMA vdbe_trace = ON;
SELECT ...;
```

---

**相关阅读**:
- [VDBE虚拟机完全解析](./VDBE虚拟机完全解析.md)
- [SQL执行全流程追踪](./SQL执行全流程追踪.md)
- [查询优化器完全解析](./查询优化器完全解析.md)

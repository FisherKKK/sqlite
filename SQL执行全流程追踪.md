# SQL执行全流程追踪

> 🔍 从SQL文本到查询结果的完整旅程

---

## 📖 目录

- [简单SELECT完整追踪](#简单select完整追踪)
- [INSERT语句完整追踪](#insert语句完整追踪)
- [JOIN查询完整追踪](#join查询完整追踪)
- [事务提交完整追踪](#事务提交完整追踪)
- [索引查找完整追踪](#索引查找完整追踪)
- [数据流动图](#数据流动图)

---

## 简单SELECT完整追踪

### SQL语句

```sql
SELECT name, age FROM users WHERE id = 100;
```

### 流程概览

```
用户输入SQL
  ↓
[1] 接口层 (main.c)
  ↓
[2] 词法分析 (tokenize.c)
  ↓
[3] 语法分析 (parse.y)
  ↓
[4] 语义分析 (build.c, expr.c)
  ↓
[5] 查询优化 (where.c, select.c)
  ↓
[6] 代码生成 (select.c, wherecode.c)
  ↓
[7] VDBE执行 (vdbe.c)
  ↓
[8] B-tree访问 (btree.c)
  ↓
[9] 页面读取 (pager.c)
  ↓
[10] 结果返回
  ↓
用户获得结果
```

### 详细步骤追踪

#### 步骤1：接口层入口

**文件**: `src/main.c`

```c
// 用户调用
sqlite3_exec(db, "SELECT name, age FROM users WHERE id = 100", callback, NULL, NULL);

↓ 内部流程

int sqlite3_exec(
  sqlite3 *db,                // 数据库连接
  const char *zSql,           // SQL字符串
  int (*callback)(...),       // 回调函数
  void *pArg,
  char **pzErrMsg
){
  // 1. 准备语句
  sqlite3_stmt *pStmt = NULL;
  rc = sqlite3_prepare_v2(db, zSql, -1, &pStmt, &zLeftover);

  // 2. 执行语句
  while( sqlite3_step(pStmt) == SQLITE_ROW ){
    // 3. 调用回调处理每行
    if( callback ){
      callback(pArg, nCol, azVals, azCols);
    }
  }

  // 4. 清理
  sqlite3_finalize(pStmt);
  return rc;
}
```

#### 步骤2：预编译（词法+语法分析）

**文件**: `src/tokenize.c` → `src/parse.y`

```c
sqlite3_prepare_v2(db, zSql, -1, &pStmt, NULL)
  ↓
sqlite3Prepare(db, zSql, ...)
  ↓
sqlite3RunParser(pParse, zSql)
  ↓

// 词法分析 (tokenize.c:200)
int sqlite3GetToken(const unsigned char *z, int *tokenType){
  // 分析SQL字符串，返回token

  输入: "SELECT name, age FROM users WHERE id = 100"

  输出token序列:
  TK_SELECT    "SELECT"
  TK_ID        "name"
  TK_COMMA     ","
  TK_ID        "age"
  TK_FROM      "FROM"
  TK_ID        "users"
  TK_WHERE     "WHERE"
  TK_ID        "id"
  TK_EQ        "="
  TK_INTEGER   "100"
}

  ↓

// 语法分析 (parse.y)
// Lemon解析器根据token构建AST

select ::= SELECT selcollist FROM from WHERE expr.
  {
    // 创建Select结构体
    pSelect = sqlite3SelectNew(
      pParse,
      selcollist,   // name, age
      from,         // users
      expr,         // id = 100
      ...
    );
  }
```

**AST结构**：

```
Select
├─ pSrc (FROM子句)
│   └─ SrcList: ["users"]
├─ pEList (SELECT列表)
│   ├─ ExprList: ["name", "age"]
├─ pWhere (WHERE表达式)
│   └─ Expr:
│       op = TK_EQ
│       pLeft = Column{table=users, column=id}
│       pRight = Integer{100}
├─ pOrderBy (ORDER BY) = NULL
└─ pLimit (LIMIT) = NULL
```

#### 步骤3：语义分析

**文件**: `src/build.c`, `src/expr.c`

```c
// 解析器回调中的操作

// 1. 查找表定义
sqlite3LocateTable(pParse, "users")
  ↓
  从 db->aDb[0].pSchema->tblHash 中查找 "users"
  ↓
  返回 Table* 结构

// 2. 解析列引用
sqlite3ExprAnalyze(pParse, pWhere)
  ↓
  检查 users.id 是否存在
  ↓
  设置 Expr->iColumn = 0 (id是第一列)
  设置 Expr->iTable = 0 (users是第0个表)

// 3. 类型检查
sqlite3ExprCheckType(pParse, pWhere, SQLITE_INTEGER)
  ↓
  验证 id = 100 的类型兼容性
```

#### 步骤4：查询优化

**文件**: `src/where.c`, `src/select.c`

```c
sqlite3WhereBegin(pParse, pTabList, pWhere, ...)
  ↓

// 1. 分析WHERE子句
exprAnalyzeAll(pTabList, &pWInfo->sWC)
  ↓
  分解 "id = 100" 为 WhereTerm:
  {
    eOperator: WO_EQ
    leftCursor: 0 (users表)
    iField: 0 (id列)
    pExpr: 右侧 = 100
  }

// 2. 枚举访问路径
whereLoopAddBtree(pBuilder, 0)
  ↓

  路径1: 全表扫描
  {
    wsFlags: WHERE_BTREE_FULL_SCAN
    nOut: 1000 (假设表有1000行)
    rRun: 1000
    rSetup: 0
  }

  路径2: 主键索引
  {
    wsFlags: WHERE_INDEXED | WHERE_UNIQUE
    nOut: 1 (主键唯一)
    rRun: 1
    rSetup: 20 (seek成本)
    u.btree.pIndex: PRIMARY KEY
    u.btree.nEq: 1
  }

// 3. 选择最优路径
wherePathSolver(pWInfo, nRowEst)
  ↓
  比较成本:
    全表扫描: cost = 1000
    主键索引: cost = 20 + 1 = 21
  ↓
  选择主键索引 ✓
```

**优化决策**：

```
WHERE id = 100
  ↓
检查可用索引:
  - PRIMARY KEY on (id) ✓ 可用
  - 其他索引: 无
  ↓
选择: 使用主键索引
估计结果行数: 1行
```

#### 步骤5：代码生成

**文件**: `src/select.c`, `src/wherecode.c`

```c
sqlite3Select(pParse, p, &dest)
  ↓

// 生成VDBE指令

Vdbe *v = pParse->pVdbe;

// 初始化
sqlite3VdbeAddOp2(v, OP_Init, 0, end_label);

// 打开表游标
sqlite3VdbeAddOp3(v, OP_OpenRead, iCursor=0, rootPage=2, nColumn=3);
  // 参数: 游标0, users表的根页号=2, 3列

// WHERE开始
sqlite3WhereBegin(...)
  ↓
  // 生成查找代码
  sqlite3VdbeAddOp4Int(v, OP_SeekGE, 0, notfound, 0, 1);
    // 在游标0上查找 rowid >= 100

  sqlite3VdbeAddOp4Int(v, OP_IdxGT, 0, notfound, 0, 1);
    // 检查 rowid > 100 (确保唯一)

// 读取列
sqlite3VdbeAddOp3(v, OP_Column, 0, 1, regName);
  // 从游标0读取第1列(name)到寄存器regName

sqlite3VdbeAddOp3(v, OP_Column, 0, 2, regAge);
  // 从游标0读取第2列(age)到寄存器regAge

// 输出结果行
sqlite3VdbeAddOp2(v, OP_ResultRow, regName, 2);
  // 输出2个寄存器: regName, regAge

// WHERE结束
sqlite3WhereEnd(pWInfo)
  ↓
  sqlite3VdbeAddOp2(v, OP_Goto, 0, next_label);

// 关闭游标
sqlite3VdbeAddOp1(v, OP_Close, 0);

// 结束
sqlite3VdbeAddOp0(v, OP_Halt);
```

**生成的VDBE程序**：

```
地址  操作码         P1   P2   P3   P4             说明
────────────────────────────────────────────────────────
0     Init           0    15   0                   跳转到15
1     OpenRead       0    2    0    3              打开表users(根页2)
2     Integer        100  1    0                   r[1] = 100
3     SeekGE         0    12   1    1              游标0查找rowid>=r[1]
4     IdxGT          0    12   1    1              如果rowid>r[1]跳到12
5     Column         0    1    2                   r[2] = 列1(name)
6     Column         0    2    3                   r[3] = 列2(age)
7     ResultRow      2    2    0                   输出r[2..3]
8     Next           0    3    0                   游标0下一条(实际不会有)
9     Close          0    0    0                   关闭游标0
10    Halt           0    0    0                   结束
11    Transaction    0    0    1    0              开始事务
12    Goto           0    1    0                   跳到1
```

#### 步骤6：VDBE执行

**文件**: `src/vdbe.c`

```c
sqlite3_step(pStmt)
  ↓
sqlite3VdbeExec(p)
  ↓

// 执行循环
while(1){
  pOp = &aOp[p->pc];

  switch(pOp->opcode){

  // [PC=0] Init
  case OP_Init:
    p->pc = pOp->p2;  // 跳到15
    break;

  // [PC=15] Transaction
  case OP_Transaction:
    rc = sqlite3BtreeBeginTrans(db->aDb[0].pBt, 0);  // 只读事务
    break;

  // [PC=1] OpenRead
  case OP_OpenRead:
    rc = sqlite3BtreeCursor(
      pBt,
      pOp->p2,      // rootPage = 2
      0,            // 只读
      &pC->uc.pCursor
    );
    break;

  // [PC=2] Integer
  case OP_Integer:
    pOut = &aMem[pOp->p2];
    pOut->u.i = pOp->p1;  // r[1] = 100
    pOut->flags = MEM_Int;
    break;

  // [PC=3] SeekGE
  case OP_SeekGE:
    pC = p->apCsr[pOp->p1];
    res = 0;

    // 在B-tree中查找
    rc = sqlite3BtreeSeek(
      pC->uc.pCursor,
      NULL,           // 非索引模式
      aMem[pOp->p3].u.i,  // intKey = 100
      0               // bias
    );

    if( rc==SQLITE_OK && res<0 ){
      // 精确找到rowid=100
      // 继续执行
    } else {
      // 没找到，跳转
      p->pc = pOp->p2;  // 跳到12
    }
    break;

  // [PC=5] Column
  case OP_Column:
    pC = p->apCsr[pOp->p1];

    // 读取列数据
    rc = sqlite3BtreePayload(
      pC->uc.pCursor,
      offset,
      len,
      pDest
    );

    // 反序列化Record格式
    sqlite3VdbeSerialGet(pDest, serialType, &aMem[pOp->p3]);
    break;

  // [PC=7] ResultRow
  case OP_ResultRow:
    // 将寄存器内容返回给用户
    p->pResultSet = &aMem[pOp->p1];
    p->nResColumn = pOp->p2;

    // 暂停执行，返回SQLITE_ROW
    p->pc++;
    return SQLITE_ROW;

  // [PC=10] Halt
  case OP_Halt:
    return SQLITE_DONE;
  }

  p->pc++;
}
```

#### 步骤7：B-tree查找

**文件**: `src/btree.c`

```c
sqlite3BtreeSeek(pCur, NULL, intKey=100, bias=0)
  ↓

// 1. 从根页开始
moveToRoot(pCur)
  ↓
  rc = getAndInitPage(pBt, pCur->pgnoRoot, &pRoot);
  pCur->apPage[0].pPage = pRoot;
  pCur->iPage = 0;

// 2. 二分查找循环
while(1){
  pPage = pCur->apPage[pCur->iPage].pPage;

  // 在当前页二分查找
  int lwr = 0;
  int upr = pPage->nCell - 1;

  while(lwr <= upr){
    int mid = (lwr + upr) / 2;

    // 读取单元格的key
    i64 cellKey;
    getCellKey(pPage, mid, &cellKey);

    // 比较
    if(cellKey < 100){
      lwr = mid + 1;
    } else if(cellKey > 100){
      upr = mid - 1;
    } else {
      // 找到！
      pCur->apPage[pCur->iPage].idx = mid;
      return SQLITE_OK;
    }
  }

  // 未找到精确匹配
  if(pPage->leaf){
    // 叶子节点，查找结束
    pCur->apPage[pCur->iPage].idx = lwr;
    return SQLITE_NOTFOUND;
  } else {
    // 内部节点，进入子页面
    Pgno childPgno;
    if(lwr >= pPage->nCell){
      childPgno = get4byte(&pPage->aData[pPage->hdrOffset+8]);
    } else {
      childPgno = get4byte(findCell(pPage, lwr));
    }

    rc = moveToChild(pCur, childPgno);
  }
}
```

#### 步骤8：页面读取

**文件**: `src/pager.c`

```c
getAndInitPage(pBt, pgno=2, &pPage)
  ↓
sqlite3PagerGet(pPager, pgno, &pDbPage)
  ↓

// 1. 检查缓存
pPg = pcache1Fetch(pCache, pgno);
if(pPg){
  // 缓存命中
  return SQLITE_OK;
}

// 2. 缓存未命中，从磁盘读取
pPg = pcache1AllocPage(pCache);

// 3. 读取数据
i64 offset = (pgno - 1) * pPager->pageSize;
rc = sqlite3OsRead(
  pPager->fd,         // 文件句柄
  pPg->pBuf,          // 缓冲区
  pPager->pageSize,   // 4096字节
  offset              // 文件偏移
);

// 4. 插入缓存
pcache1Insert(pCache, pPg);

return SQLITE_OK;
```

#### 步骤9：数据反序列化

**文件**: `src/vdbe.c:OP_Column`

```c
// Record格式：
// [header_size][type1][type2][type3][data1][data2][data3]

// 读取页面载荷
u8 *aPayload = /* 从B-tree读取 */;

// 解析Record头部
int nHdr;
nHdr = getVarint32(aPayload, &nHdr);

// 读取列类型
int offset = nHdr;
for(int i = 0; i <= targetColumn; i++){
  u32 serialType;
  getVarint32(&aPayload[offset], &serialType);

  if(i == targetColumn){
    // 找到目标列
    // 反序列化
    sqlite3VdbeSerialGet(&aPayload[offset], serialType, pDest);
    break;
  }

  offset += serialTypeLen(serialType);
}
```

#### 步骤10：结果返回

**文件**: `src/vdbeapi.c`

```c
// sqlite3_step返回SQLITE_ROW后

// 用户读取列值
const char *name = sqlite3_column_text(pStmt, 0);
  ↓
  Mem *pMem = &p->pResultSet[0];
  if(pMem->flags & MEM_Str){
    return pMem->z;
  }

int age = sqlite3_column_int(pStmt, 1);
  ↓
  Mem *pMem = &p->pResultSet[1];
  if(pMem->flags & MEM_Int){
    return pMem->u.i;
  }
```

### 完整时序图

```
时间 →

用户     接口层    解析器    优化器    代码生成   VDBE     B-tree    Pager
│        │        │        │        │         │        │        │
├─exec──→│        │        │        │         │        │        │
│        ├─prep──→│        │        │         │        │        │
│        │        ├─token─→│        │         │        │        │
│        │        ├─parse─→│        │         │        │        │
│        │        │        ├─opt───→│         │        │        │
│        │        │        │        ├─gen────→│        │        │
│        ├─step──→│        │        │         │        │        │
│        │        │        │        │         ├─exec──→│        │
│        │        │        │        │         │        ├─seek──→│
│        │        │        │        │         │        │        ├─read→
│        │        │        │        │         │        │←─data──┤
│        │        │        │        │         │←─data──┤        │
│        │←─ROW───┤        │        │         │        │        │
├─col(0)→│        │        │        │         │        │        │
│←─name──┤        │        │        │         │        │        │
├─col(1)→│        │        │        │         │        │        │
│←─age───┤        │        │        │         │        │        │
```

---

## INSERT语句完整追踪

### SQL语句

```sql
INSERT INTO users(name, age) VALUES('Alice', 25);
```

### 关键步骤

#### 1. 解析与验证

```c
// parse.y
insert ::= INSERT INTO nm(inscollist) VALUES LP exprlist RP.
  {
    sqlite3Insert(pParse, pTabList, pExprList, ...);
  }
```

#### 2. 代码生成

**文件**: `src/insert.c`

```c
sqlite3Insert(pParse, pTabList, pList, ...)
  ↓

// 1. 打开表
int iCur = pParse->nTab++;
sqlite3OpenTable(pParse, iCur, iDb, pTab, OP_OpenWrite);
  ↓
  // 生成: OpenWrite 0 2 0 3  (游标0, rootPage=2, 写模式)

// 2. 生成rowid
int regRowid = sqlite3GetTempReg(pParse);
sqlite3VdbeAddOp2(v, OP_NewRowid, iCur, regRowid);
  ↓
  // 生成: NewRowid 0 1  (为游标0生成新rowid到r[1])

// 3. 构造Record
int regRec = sqlite3GetTempRange(pParse, nColumn);
for(int i = 0; i < nColumn; i++){
  sqlite3ExprCode(pParse, pList->a[i].pExpr, regRec+i);
}
  ↓
  // 生成: String8 0 2 0 "Alice"  (r[2] = "Alice")
  //      Integer 25 3 0           (r[3] = 25)

sqlite3VdbeAddOp3(v, OP_MakeRecord, regRec, nColumn, regData);
  ↓
  // 生成: MakeRecord 2 2 4  (r[4] = record(r[2..3]))

// 4. 插入B-tree
sqlite3VdbeAddOp3(v, OP_Insert, iCur, regData, regRowid);
  ↓
  // 生成: Insert 0 4 1  (插入r[4]到游标0, rowid=r[1])
```

#### 3. VDBE执行

```c
// OP_NewRowid
case OP_NewRowid:
  pC = p->apCsr[pOp->p1];

  // 查找最大rowid
  rc = sqlite3BtreeLast(pC->uc.pCursor, &res);
  if(res){
    v = 1;  // 空表
  } else {
    sqlite3BtreeKeySize(pC->uc.pCursor, &v);
    v++;    // +1
  }

  pOut->u.i = v;
  break;

// OP_MakeRecord
case OP_MakeRecord:
  nField = pOp->p2;
  pData0 = &aMem[pOp->p1];

  // 计算Record大小
  nByte = computeRecordSize(pData0, nField);

  // 分配空间
  pOut->z = sqlite3DbMallocRaw(db, nByte);

  // 序列化
  u8 *p = pOut->z;
  p += putVarint32(p, nHdr);  // 头部大小
  for(int i = 0; i < nField; i++){
    p += putVarint32(p, serialType(pData0[i]));  // 类型
  }
  for(int i = 0; i < nField; i++){
    p += serializeValue(&pData0[i], p);  // 数据
  }
  break;

// OP_Insert
case OP_Insert:
  pC = p->apCsr[pOp->p1];
  pData = &aMem[pOp->p2];
  pKey = &aMem[pOp->p3];

  BtreePayload x;
  x.nKey = pKey->u.i;      // rowid
  x.pData = pData->z;      // Record数据
  x.nData = pData->n;      // 长度

  rc = sqlite3BtreeInsert(
    pC->uc.pCursor,
    &x,
    0,                     // flags
    0                      // seekResult
  );
  break;
```

#### 4. B-tree插入

```c
sqlite3BtreeInsert(pCur, pX, flags, seekResult)
  ↓

// 1. 定位插入位置
if(!seekResult){
  rc = sqlite3BtreeSeek(pCur, NULL, pX->nKey, 0);
}

// 2. 检查空间
pPage = pCur->apPage[pCur->iPage].pPage;
int nData = pX->nKey + pX->nData;

if(pPage->nFree < nData + 10){
  // 需要平衡/分裂
  rc = balance(pCur);
  if(rc) return rc;

  // 重新定位
  rc = sqlite3BtreeSeek(pCur, NULL, pX->nKey, 0);
}

// 3. 插入单元格
idx = pCur->apPage[pCur->iPage].idx;
rc = insertCell(pPage, idx, pCell, nCell, ...);
  ↓
  // 在页面中分配空间
  allocateSpace(pPage, nCell, &pCell);

  // 写入单元格内容
  putVarint(pCell, nData);     // 载荷大小
  putVarint(pCell, pX->nKey);  // rowid
  memcpy(pCell, pX->pData, pX->nData);

  // 更新指针数组
  memmove(&pPage->aCellIdx[idx*2+2],
          &pPage->aCellIdx[idx*2],
          (pPage->nCell - idx) * 2);
  put2byte(&pPage->aCellIdx[idx*2], cellOffset);

  pPage->nCell++;
  pPage->nFree -= nCell + 2;

// 4. 标记页面为脏
rc = sqlite3PagerWrite(pPage->pDbPage);
```

#### 5. 事务提交

```c
// 用户调用
sqlite3_exec(db, "COMMIT", ...);
  ↓
sqlite3VdbeHalt(p)
  ↓
sqlite3BtreeCommitPhaseOne(db->aDb[i].pBt)
  ↓
sqlite3PagerCommitPhaseOne(pBt->pPager)
  ↓

// 1. 写日志
pager_write_pagelist(pPager, pDirtyList)
  ↓
  for(pPg in dirtyList){
    // 写日志头
    write32bits(jfd, pgno);

    // 写页面原始数据
    sqlite3OsWrite(jfd, pPg->pData, pageSize, offset);

    // 写校验和
    write32bits(jfd, checksum);
  }

// 2. 同步日志
sqlite3OsSync(jfd, SQLITE_SYNC_NORMAL);

  ↓
sqlite3PagerCommitPhaseTwo(pPager)
  ↓

// 3. 写数据库文件
for(pPg in dirtyList){
  i64 offset = (pgno - 1) * pageSize;
  sqlite3OsWrite(dbfd, pPg->pData, pageSize, offset);
}

// 4. 同步数据库
sqlite3OsSync(dbfd, SQLITE_SYNC_NORMAL);

// 5. 删除日志
sqlite3OsDelete(vfs, journalFile);

// 6. 释放锁
pagerUnlockDb(pPager, NO_LOCK);
```

---

## JOIN查询完整追踪

### SQL语句

```sql
SELECT u.name, o.amount
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE u.age > 25;
```

### 关键步骤

#### 1. JOIN顺序选择

**文件**: `src/where.c`

```c
wherePathSolver(pWInfo, nRowEst)
  ↓

// 枚举所有可能的JOIN顺序

表：users (1000行), orders (5000行)

可能顺序1: users → orders
  成本 = scan(users) + foreach_user(scan_orders)
       = 1000 + 1000 * 5 = 6000
       (假设WHERE过滤后users剩1000行)

可能顺序2: orders → users
  成本 = scan(orders) + foreach_order(lookup_user)
       = 5000 + 5000 * 1 = 10000

选择顺序1 (users → orders)
```

#### 2. 代码生成（嵌套循环）

```c
// 生成的VDBE程序

0:  Init                  开始
1:  OpenRead   0 2 ...    打开users表 (游标0)
2:  OpenRead   1 3 ...    打开orders表 (游标1)
3:  Rewind     0 13       users回到开始

// 外层循环 (users)
4:    Column    0 2 r1    r1 = users.age
5:    Integer   25 r2     r2 = 25
6:    Le        r2 12 r1  if r2 <= r1 goto 12 (跳过)
7:    Column    0 0 r3    r3 = users.id (用于JOIN)
8:    Rewind    1 11      orders回到开始

// 内层循环 (orders)
9:      Column  1 1 r4    r4 = orders.user_id
10:     Eq      r3 10 r4  if r3 != r4 goto 10 (下一个order)
11:     Column  0 1 r5    r5 = users.name
12:     Column  1 2 r6    r6 = orders.amount
13:     ResultRow r5 2    输出 (name, amount)
14:     Next    1 9       orders下一条

15:   Next      0 4       users下一条

16: Close       0
17: Close       1
18: Halt
```

实际优化会使用索引：

```c
// 如果orders有索引(user_id)

8:  SeekGE     1 11 r3    在orders中查找user_id=r3
9:  IdxGT      1 11 r3    如果>r3则跳出
10: ...                   处理匹配的orders
11: Next       1 9        下一条匹配的order
```

---

## 数据流动图

### 完整数据路径

```
[用户] → SQL字符串
   ↓
[Tokenizer] → Token序列
   ↓
[Parser] → AST (抽象语法树)
   ↓
[Semantic Analyzer] → 验证的AST
   ↓
[Query Optimizer] → 查询计划 (WhereInfo)
   ↓
[Code Generator] → VDBE字节码 (Op数组)
   ↓
[VDBE] → 执行指令
   ↓
[B-tree] → 页号 + 偏移
   ↓
[Pager] → 页面数据 (4KB)
   ↓
[OS/VFS] → 磁盘I/O
   ↓
[磁盘] 数据库文件
```

### 内存中的数据表示

```
阶段1: SQL字符串
  "SELECT name FROM users WHERE id=100"

阶段2: Token数组
  [TK_SELECT, TK_ID("name"), TK_FROM, TK_ID("users"),
   TK_WHERE, TK_ID("id"), TK_EQ, TK_INTEGER(100)]

阶段3: AST
  Select {
    pSrc: ["users"]
    pEList: [Expr{op=TK_ID, zToken="name"}]
    pWhere: Expr{op=TK_EQ,
                 left=Expr{column="id"},
                 right=Expr{value=100}}
  }

阶段4: VDBE程序
  [
    Op{opcode=OP_Init, p2=15},
    Op{opcode=OP_OpenRead, p1=0, p2=2},
    Op{opcode=OP_Integer, p1=100, p2=1},
    Op{opcode=OP_SeekGE, p1=0, p2=12, p3=1},
    ...
  ]

阶段5: 执行状态
  Vdbe {
    pc: 5
    aMem: [undefined, 100, "Alice", ...]
    apCsr: [BtCursor{pgno=2, idx=3}, ...]
  }

阶段6: B-tree位置
  BtCursor {
    pgnoRoot: 2
    iPage: 1 (叶子层)
    apPage: [
      {pPage=根页, idx=5},
      {pPage=叶子页, idx=3}  ← 当前位置
    ]
  }

阶段7: 页面数据
  PgHdr {
    pgno: 42
    pData: [0x0D, 0x00, 0x03, 0x0F, 0xB8, ...]
                 ↑
                 页面类型 = Table叶子
  }

阶段8: Record数据
  [0x05, 0x19, 0x04,  'A', 'l', 'i', 'c', 'e',  0x00, 0x00, 0x00, 0x19]
    ↑     ↑     ↑      \___ name = "Alice" ____/  \__ age = 25 __/
    |     |     |
  hdr  type1 type2
  size
```

---

## 性能关键路径

### 热点函数（按调用频率）

```
1. sqlite3VdbeExec()        - 每个SQL执行一次，但内部循环多次
2. sqlite3BtreeSeek()        - 每个索引查找
3. sqlite3PagerGet()         - 每次页面访问
4. pcache1Fetch()            - 每次页面访问（缓存查找）
5. sqlite3VdbeSerialGet()    - 每列反序列化
```

### 优化点

```
瓶颈1: 磁盘I/O
  → 增大页面缓存 (PRAGMA cache_size)
  → 使用WAL模式

瓶颈2: B-tree查找
  → 创建合适的索引
  → 使用覆盖索引避免回表

瓶颈3: 数据序列化/反序列化
  → 只SELECT需要的列
  → 使用合适的数据类型
```

---

**下一步**：[扩展开发实战指南](./扩展开发实战指南.md) 🔧

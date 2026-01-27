# SQLite比较和排序实现完全解析

> 深入理解SQLite的比较函数、排序算法和Collation序列实现

---

## 目录

1. [比较和排序概述](#比较和排序概述)
2. [比较函数实现](#比较函数实现)
3. [Collation序列](#collation序列)
4. [排序算法实现](#排序算法实现)
5. [BLOB比较](#blob比较)
6. [多语言排序支持](#多语言排序支持)
7. [性能优化技巧](#性能优化技巧)
8. [源码位置参考](#源码位置参考)

---

## 比较和排序概述

### 比较操作类型

```
┌──────────────────────────────────────────────────────────────┐
│                   SQLite比较操作类型                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. 等值比较 (=, !=, <, >, <=, >=)                            │
│     └─ 比较各种数据类型                                       │
│                                                              │
│  2. 排序 (ORDER BY)                                           │
│     └─ 使用B-tree索引或内存排序                                │
│                                                              │
│  3. 唯一性约束 (UNIQUE, PRIMARY KEY)                             │
│     └─ 检测重复值                                           │
│                                                              │
│  4. 集合操作 (UNION, INTERSECT, EXCEPT)                        │
│     └─ 需要排序来去重                                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 比较结果排序规则

**源码位置：src/sqliteInt.h**

```c
/*
** SQL比较结果排序规则（遵循SQL标准）
** 源码位置: src/sqliteInt.h:100+
*/

/* 比较类型 */
#define SQLITE_NULLEQ    1  /* NULL等于 */
#define SQLITE_NOTEQ     5  /* NULL不等于 */
#define SQLITE_AFF       2  /* 小于 */
#define SQLITE_GT         4  /* 大于 */

/* 排序规则:
 * 1. NULL值最小（ASCEND）或最大（DESC）
 * 2. 数值按数值大小
 * 3. 文本按Collation序列
 * 4. BLOB按内存字节
 */
```

---

## 比较函数实现

### 核心比较函数

**源码位置：src/vdbeapi.c**

```c
/*
** SQLite比较函数
** 源码位置: src/vdbeapi.c:3000+
*/

/* 核心比较函数 */
int sqlite3MemCompare(
    const void *p1,
    const void *p2,
    int nByte
){
    return memcmp(p1, p2, nByte);
}

/*
** 字符串比较
** 源码位置: src/vdbeapi.c:3100+
*/
int sqlite3StrCompare(
    const void *p1,
    int n1,
    const void *p2,
    int n2
){
    int c;
    int n = MIN(n1, n2);

    /* 按字节比较 */
    c = memcmp(p1, p2, n);
    if( c!=0 ) return c;

    /* 较较长度 */
    return n1 - n2;
}

/*
** 通用比较函数
** 支持各种SQL类型
** 源码位置: src/vdbe.c:8000+
*/
int sqlite3MemCompare(
    const Mem *pMem1,
    const Mem *pMem2
){
    /* 根据类型调用相应比较函数 */
    switch( pMem1->flags & MEM_Real ){
        case MEM_Real:    /* 浮点数 */
            return sqlite3MemRealCompare(pMem1->u.r, pMem2->u.r);

        case MEM_Int:      /* 整数 */
            return sqlite3MemIntCompare(pMem1->u.i, pMem2->u.i);

        case MEM_Str:      /* 字符串 */
            return sqlite3StrCompare(pMem1->n, pMem1->z,
                                          pMem2->n, pMem2->z);

        case MEM_Blob:     /* BLOB */
            return sqlite3MemBlobCompare(pMem1->n, pMem1->zBlob,
                                            pMem2->n, pMem2->zBlob);
    }
    return 0;
}

/*
** 浮点数比较
** 源码位置: src/vdbe.c:8050+
*/
static int sqlite3MemRealCompare(
    double f1,
    double f2
){
    if( f1<f2 ) return -1;
    if( f1>f2 ) return 1;
    return 0;
}

/*
** 整数比较
** 源码位置: src/vdbe.c:8060+
*/
static int sqlite3MemIntCompare(
    sqlite3_int64 i1,
    sqlite3_int64 i2
){
    return (i1 > i2) ? 1 : (i1 < i2) ? -1 : 0;
}
```

### VDBE比较操作码

**源码位置：src/vdbe.c**

```c
/*
** VDBE比较操作码
** 源码实现
** 源码位置: src/vdbe.c:7000+
*/

/* Eq: 相等比较 */
case OP_Eq: {             /* same as OP_Eq, P1==P2 */
    pIn1 = &aMem[pOp->p1];
    pIn2 = &aMem[pOp->p2];
    flags = pIn1->flags;
    /* Apply affinity to P2 if necessary */
    if( (pIn2->flags & MEM_Str)==(flags & MEM_Str)
         && pIn2->flags & MEM_Str ){
        sqlite3VdbeMemExpand(pIn2, flags);
    }
    if( flags==MEM_Null || pIn2->flags & MEM_Null ){
        /* 如果有NULL，则结果为NULL */
        flags = MEM_Null;
        break;
    }
    res = sqlite3MemCompare(pIn1, pIn2);
    break;
}

/* Ne: 不等于 */
case OP_Ne: {
    /* 类似OP_Eq，但结果取反 */
    res = sqlite3MemCompare(pIn1, pIn2)!=0;
    break;
}

/* Lt: 小于 */
case OP_Lt: {
    res = sqlite3MemCompare(pIn1, pIn2) < 0;
    break;
}

/* Le: 小于等于 */
case OP_Le: {
    res = sqlite3MemCompare(pIn1, pIn1) <= 0;
    break;
}

/* Gt: 大于 */
case OP_Gt: {
    res = sqlite3MemCompare(pIn1, pIn1) > 0;
    break;
}

/* Ge: 大于等于 */
case OP_Ge: {
    res = sqlite3MemCompare(pIn1, pIn1) >= 0;
    break;
}
```

---

## Collation序列

### Collation概述

Collation定义了文本比较和排序的规则。

**源码位置：src/pager.c, src/btreeInt.h**

```c
/*
** Collation定义
**源码位置: src/btreeInt.h:2000+
*/

/* Collation类型 */
enum collation_type {
    COLLATION_BINARY,    /* 二进制比较 */
    COLLATION_NOCASE,    /* 不区分大小写 */
    COLLATION_RTRIM,     /* 反向比较（用于ORDER BY DESC） */
    COLLATION_UNICODE,   /* Unicode比较 */
    COLLATION_CUSTOM     /* 自定义Collation */
};

/*
** 内置Collation
** 源码位置: src/global.c:500+
*/

/* BINARY: 二进制比较（默认） */
static const sqlite3CollationBin_collation = {
    "BINARY",
    SQLITE_UTF8,
    SQLITE_BINARY,
    0,  /* xCmp */
    0   /* xSort */
};

/* NOCASE: 不区分大小写 */
static const sqlite3CollationNoCase_collation = {
    "NOCASE",
    SQLITE_UTF8,
    SQLITE_NOCASE,
    0,  /* xCmp */
    0   /* xSort */
};

/* RTRIM: 反向比较（DESC优化） */
static const sqlite3CollationReverse_collation = {
    "RTRIM",
    SQLITE_UTF8,
    SQLITE_RTRIM,
    0,  /* xCmp */
    0   /* xSort */
};

/* Unicode: Unicode标准 */
static const sqlite3CollationUnicode {
    "UNICODE",
    SQLITE_UTF8,
    SQLITE_UNICODE,
    0,  /* xCmp */
    0   /* xSort */
};
```

### Collation实现

**源码：src/func.c**

```c
/*
** BINARY Collation实现
** 源码位置: src/func.c:100+
*/
static int binCollFunc(
    void *pAux,
    int nKey1,
    const void *pKey1,
    int nKey2,
    const void *pKey2
){
    int nCmp;
    nCmp = nKey1 < nKey2 ? nKey1 : nKey2;
    if( nCmp>0 ){
        /* 二进制比较 */
        int rc = memcmp(pKey1, pKey2, nCmp);
        return rc;
    }
    return nKey1 - nKey2;
}

/*
** NOCASE Collation实现
** 源码位置: src/func.c:200+
*/
static int nocaseCollFunc(
    void *pAux,
    int nKey1,
    const void *pKey1,
    int nKey2,
    const void *pKey2
){
    int nCmp = nKey1 < nKey2 ? nKey1 : nKey2;
    /* 不区分大小写比较 */
    return sqlite3StrICmp(pKey1, pKey2, nCmp);
}

/*
** RTRIM Collation实现（用于DESC优化）
** 源码位置: src/func.c:300+
*/
static int reverseCollFunc(
    void *pAux,
    int nKey1,
    const void *pKey1,
    int nKey2,
    const void *pKey2
){
    /* 反向比较：通过反转比较结果实现DESC */
    int cmp = binCollFunc(pAux, nKey1, pKey1, nKey2, pKey2);
    return -cmp;  /* 反转结果 */
}
```

### Collation使用

```sql
-- 创建表时指定Collation
CREATE TABLE users(
    name TEXT COLLATE NOCASE,  -- 不区分大小写
    email TEXT COLLATE BINARY,    -- 二进制比较
    id INTEGER PRIMARY KEY
);

-- 查询时指定Collation
SELECT * FROM users
WHERE name = 'Alice' COLLATE NOCASE;

-- 排序时指定Collation
SELECT * FROM users
ORDER BY name COLLATE NOCASE ASC;

-- 默认Collation
PRAGMA collation_list;
```

---

## 排序算法实现

### 排序策略选择

```
┌──────────────────────────────────────────────────────────────┐
│                  SQLite排序策略选择                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  查询: SELECT * FROM users ORDER BY name;                       │
│                                                              │
│  策略决策:                                                   │
│  ┌────────────────────────────────────┐                    │
│  │ 1. 是否有索引可用？                  │                    │
│  │   有(name列索引) → 使用索引排序      │                    │
│  │   无索引 → 继续                    │                    │
│  │                                    │                    │
│  │ 2. 数据量多少？                     │                    │
│  │   小数据集 → 内存快速排序           │                    │
│  │   大数据集 → 外部排序             │                    │
│  │                                    │                    │
│  │ 3. 内存是否足够？                   │                    │
│  │   内存足够 → 内存排序                │                    │
│  │   内存不足 → 外部排序              │                    │
│  └────────────────────────────────────┘                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 内存排序（快速排序）

**源码位置：src/vdbesort.c**

```c
/*
** 内存排序实现（快速排序）
** 源码位置: src/vdbesort.c:1000+
*/

/* 排序上下文 */
typedef struct SorterSorter SorterSorter;
struct SorterSorter {
    int nField;                 /* 排序字段数 */
    SortOrder *pField;        /* 排序字段 */
    int mxSize;                 /* 最大内存大小 */
    u8 *pSpace;                /* 排序空间 */
};

/* 排序字段 */
typedef struct SortOrder SortOrder;
struct SortOrder {
    int iField;                 /* 字段索引 */
    u8 desc;                    /* 是否降序 */
    CollSeq *pCollSeq;         /* Collation序列 */
};

/*
** 快速排序实现
** 源码位置: src/vdbesort.c:1100+
*/
static void sqlite3VdbeSorterSort(
    SorterSorter *pSorter,
    int *paCnt                  /* 每个字段的数据计数 */
){
    int iField;
    int nField = pSorter->nField;

    /* 单字段排序 */
    if( nField==1 ){
        iField = 0;
        if( paCnt[0]<=1 ){
            /* 0或1行，无需排序 */
            return;
        }
        /* 检查是否已排序 */
        if( isSorted(pSorter, 0, paCnt[0]) ){
            return;
        }
        /* 执行快速排序 */
        quickSort(pSorter, iField);
    } else {
        /* 多字段排序 */
        /* 使用稳定的归并排序 */
        mergeSort(pSorter, paCnt);
    }
}

/*
** 快速排序实现
** 源码位置: src/vdbesort.c:1200+
*/
static void quickSort(
    SorterSorter *pSorter,
    int iField
){
    void *aSpace;               /* 辅助空间 */
    int nCmp;                  /* 比较函数 */
    int (*xCmp)(void*, int, const void*, int);

    /* 获取比较函数 */
    xCmp = getCompareFunc(pSorter, iField);

    /* 使用标准快速排序 */
    qsort(aSpace, nCmp, xCmp);
}

/*
** 归并排序实现（多字段）
** 源码位置: src/vdbesort.c:1300+
*/
static void mergeSort(
    SorterSorter *pSorter,
    int *paCnt
){
    /* 归并排序实现 */
    /* 稳定排序算法 */
    mergeSortHelper(pSorter, 0, paCnt[0]);
}

/*
** 归并排序辅助函数
** 源码位置: src/vdbesort.c:1400+
*/
static void mergeSortHelper(
    SorterSorter *pSorter,
    int lo,
    int hi
){
    if( lo < hi ){
        int mid = (lo + hi) / 2;
        mergeSortHelper(pSorter, lo, mid);
        mergeSortHelper(pSorter, mid+1, hi);
        merge(pSorter, lo, mid, hi);
    }
}

/*
** 归并操作
** 源码位置: src/vdbesort.c:1500+
*/
static void merge(
    SorterSorter *pSorter,
    int lo,
    int mid,
    int hi
){
    /* 归并两个已排序的子数组 */
    /* ... 标准归并算法 ... */
}
```

### 外部排序

**源码位置：src/vdbesort.c:2000+**

```c
/*
** 外部排序实现
** 源码位置: src/vdbesort.c:2000+
*/

/*
** 外部排序流程:
** 1. 分割：将数据分成可放入内存的小块
** 2. 排序：对每块单独进行内存排序
** 3. 写入：将排序后的块写入临时文件
** 4. 归并：多路归并临时文件
*/

/*
** 外部排序入口
** 源码位置: src/vdbesort.c:2100+
*/
int sqlite3VdbeSorterWrite(
    SorterSorter *pSorter,
    Mem *pMem                   /* 要写入的数据 */
){
    /* 检查内存是否足够 */
    if( pSorter->nMemory < pSorter->mxSize ){
        /* 内存足够，内存排序 */
        return writeInMemory(pSorter, pMem);
    } else {
        /* 内存不足，使用外部排序 */
        return writeExternal(pSorter, pMem);
    }
}

/*
** 内存中写入（外部排序第1步）
** 源码位置: src/vdbesort.c:2200+
*/
static int writeInMemory(
    SorterSorter *pSorter,
    Mem *pMem
){
    /* 直接添加到内存排序器 */
    addToSorter(pSorter, pMem);
    return SQLITE_OK;
}

/*
** 外部写入（外部排序第1步）
** 源码位置: src/vdbesort.c:2300+
*/
static int writeExternal(
    SorterSorter *pSorter,
    Mem *pMem
){
    /* 创建临时文件 */
    char zFile[100];
    sprintf(zFile, "temp-sort-%p.tmp", pSorter);

    /* 写入排序后的块 */
    /* 排序数据 */
    quickSort(pSorter, 0);

    /* 写入文件 */
    writeToFile(pSorter, zFile, pMem);
}
```

### 排序优化

```
┌──────────────────────────────────────────────────────────────┐
│                   排序优化策略                                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. 利用索引排序                                               │
│     CREATE INDEX idx_name ON users(name);                      │
│     SELECT * FROM users ORDER BY name;                        │
│     → 使用索引，避免排序                                       │
│                                                              │
│  2. LIMIT优化                                                  │
│     SELECT * FROM large_table ORDER BY date LIMIT 100;           │
│     → 只排序前100行，而非整个表                             │
│                                                              │
│  3. 避免 SELECT * 排序                                          │
│     SELECT id, name FROM users ORDER BY name;                      │
│     → 减少数据量，提升排序速度                                   │
│                                                              │
│  4. 使用覆盖索引                                               │
│     CREATE INDEX idx_covering ON users(status, created_at);        │
│     SELECT * FROM users                                     │
│     WHERE status='active' ORDER BY created_at;                    │
│     → 覆盖索引避免表扫描                                       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## BLOB比较

### BLOB比较实现

**源码位置：src/vdbe.c:8500+**

```c
/*
** BLOB比较实现
** 源码位置: src/vdbe.c:8500+
*/

/*
** BLOB比较函数
*/
static int sqlite3MemBlobCompare(
    const void *pBlob1,
    int nBlob1,
    const void *pBlob2,
    int nBlob2
){
    int nCmp;
    u8 *pb1, *pb2;

    /* 首先比较前n个字节 */
    nCmp = nBlob1 < nBlob2 ? nBlob1 : nBlob2;
    pb1 = (u8 *)pBlob1;
    pb2 = (u8 *)pBlob2;

    while( nCmp>0 ){
        if( *pb1 != *pb2 ){
            return (*pb1 - *pb2);
        }
        pb1++;
        pb2++;
        nCmp--;
    }

    /* 比较长度 */
    return nBlob1 - nBlob2;
}

/*
** BLOB排序
** BLOB按以下规则排序：
** 1. 长度（短的在前）
** 2. 内容（字节序）
*/
```

---

## 多语言排序支持

### ICU Collation

```bash
# 启用ICU支持
./configure --enable-icu

# 使用ICU Collation
CREATE TABLE users(
    name TEXT COLLATE unicode
);

# ICU支持的Collation
SELECT * FROM pragma_collation_list;
```

### 自定义Collation

```c
/*
** 自定义Collation
** 源码位置: src/func.c:500+
*/

/* 创建自定义Collation */
int sqlite3_create_collation(
    sqlite3 *db,
    const char *zName,
    int enc,
    void *pCtx,
    int (*xCmp)(void*, int, const void*, int),
    void (*xDel)(void*)
){
    /* 注册Collation */
    return sqlite3CollationCustom(
        db,
        zName,
        enc,
        pCtx,
        xCmp,
        xDel
    );
}

/* 中文拼音Collation示例 */
static int pinyinCmp(
    void *pCtx,
    int nKey1,
    const void *pKey1,
    int nKey2,
    const void *pKey2
){
    /* 自定义比较逻辑 */
    return chinese_pinyin_compare(pKey1, nKey1, pKey2, nKey2);
}
```

---

## 性能优化技巧

### 优化1: 使用索引排序

```sql
-- 不好: 全表扫描排序
SELECT * FROM large_table ORDER BY date;

-- 更好: 创建索引
CREATE INDEX idx_date ON large_table(date);

SELECT * FROM large_table ORDER BY date;
```

### 优化2: 避免函数在ORDER BY中

```sql
-- 不好: 排序时计算函数
SELECT * FROM items ORDER BY MD5(id);

-- 更好: 预计算MD5并存储
ALTER TABLE items ADD COLUMN id_md5 TEXT;
UPDATE items SET id_md5 = MD5(id);

SELECT * FROM items ORDER BY id_md5;
```

### 优化3: 减少排序列

```sql
-- 不好: 排序很多列
SELECT * FROM users ORDER BY status, name, email, created_at;

-- 更好: 只排序列名
SELECT * FROM users ORDER BY status, name;
```

### 优化4: 使用覆盖索引

```sql
-- 创建覆盖索引
CREATE INDEX idx_status_name ON users(status, name);

SELECT status, name FROM users ORDER BY status, name;
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| src/vdbeapi.c | VDBE API | 比较函数 |
| src/vdbe.c | VDBE引擎 | 比较操作码 |
| src/vdbesort.c | 排序实现 | 各种排序 |
| src/func.c | 内置函数 | Collation实现 |
| src/compare.c | 比较底层实现 | 核心比较 |

### 关键函数参考

```
src/vdbeapi.c:
├─ sqlite3MemCompare()         - 内存比较
└─ sqlite3StrCompare()         - 字符串比较

src/vdbe.c:
├─ OP_Eq/Ne/Lt/Le/Gt/Ge    - 比较操作码
└─ sqlite3MemCompare()        - Mem对象比较

src/vdbesort.c:
├─ sqlite3VdbeSorterSort()   - 排序入口
├─ quickSort()                 - 快速排序
├─ mergeSort()                - 归并排序
└─ writeExternal()              - 外部排序

src/func.c:
├─ binCollFunc()               - BINARY Collation
├─ nocaseCollFunc()           - NOCASE Collation
└─ reverseCollFunc()          - RTRIM Collation
```

---

## 实战案例

### 案例1: 优化慢查询

```sql
-- 问题: 排序查询慢
SELECT * FROM large_table ORDER BY random();

-- 分析: 无索引，每次都全表扫描排序

-- 方案1: 预计算随机数
ALTER TABLE large_table ADD COLUMN sort_key REAL;
UPDATE large_table SET sort_key = RANDOM();

-- 创建索引
CREATE INDEX idx_sort_key ON large_table(sort_key);

-- 优化后的查询
SELECT * FROM large_table ORDER BY sort_key LIMIT 100;
```

### 案例2: 中文本排序

```sql
-- 创建表时指定中文Collation
CREATE TABLE articles(
    title TEXT COLLATE zh_CN,
    content TEXT,
    published_at DATETIME
);

-- 插入数据
INSERT INTO articles VALUES ('中文标题', '内容', '2024-01-01');

-- 正确排序（拼音）
SELECT * FROM articles ORDER BY title COLLATE zh_CN;

-- 使用二进制排序（按字节）
SELECT * FROM articles ORDER BY title COLLATE BINARY;
```

### 案例3: 性能测试

```sql
-- 测试排序性能
.timer on
SELECT * FROM large_table ORDER BY status, name;
.timer off

-- 使用EXPLAIN分析
EXPLAIN QUERY PLAN
SELECT * FROM large_table ORDER BY status, name;
```

---

## 延伸阅读

- [查询优化器成本估算算法详解.md](./查询优化器成本估算算法详解.md) - 成本估算
- [B-tree平衡与分裂算法详解.md](./B-tree平衡与分支算法详解.md) - B-tree排序
- [查询计划EXPLAIN完全指南.md](./查询计划EXPLAIN完全指南.md) - 排序计划分析

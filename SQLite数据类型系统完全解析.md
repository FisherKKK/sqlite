# SQLite数据类型系统完全解析

> 深入理解SQLite的动态类型系统、存储类和类型亲和性

---

## 目录

1. [类型系统概述](#类型系统概述)
2. [存储类详解](#存储类详解)
3. [类型亲和性](#类型亲和性)
4. [类型转换机制](#类型转换机制)
5. [比较与排序规则](#比较与排序规则)
5. [BLOB处理](#blob处理)
6. [特殊值处理](#特殊值处理)
7. [类型优化策略](#类型优化策略)
8. [实战案例](#实战案例)

---

## 类型系统概述

### SQLite类型系统特点

**源码位置：src/sqliteInt.h**

```
┌──────────────────────────────────────────────────────────────┐
│              SQLite动态类型系统架构                             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  传统数据库(静态类型)                                         │
│  ├── 创建表时指定列类型                                       │
│  ├── 插入时强制类型检查                                       │
│  ├── 类型不匹配则拒绝                                         │
│  └─ 示例: PostgreSQL, MySQL                                  │
│                                                              │
│  SQLite(动态类型)                                             │
│  ├── 创建表时的类型只是"建议"                                 │
│  ├── 任何列可以存储任何类型                                   │
│  ├── 使用"类型亲和性"优化存储                                 │
│  └─ 更灵活但需要开发者自律                                    │
│                                                              │
│  类型层次                                                     │
│  ├── 存储类(Storage Classes)                                 │
│  │   └─ 实际存储格式(5种)                                    │
│  ├── 类型亲和性(Type Affinity)                               │
│  │   └─ 列类型偏好(5种)                                      │
│  └── 类型转换(Type Conversion)                               │
│      └─ 运行时动态转换                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**源码位置：src/sqliteInt.h**

```c
/*
** 类型系统核心定义
** 源码位置: src/sqliteInt.h
*/

/*
** Mem对象 - SQLite的通用值容器
**
** Mem是SQLite中所有值的内部表示
** 可以存储任何类型的值
*/
typedef struct Mem {
  union {
    double r;                  /* 浮点值 */
    i64 i;                     /* 整数值 */
    sqlite3_int64 u;           /* 无符号整数 */
    struct {
      int n;                   /* 字符串/BLOB长度 */
      char *z;                 /* 字符串/BLOB指针 */
    } str;
    /* 其他联合成员... */
  } u;

  u16 flags;                   /* 类型标志 */
  u8 enc;                      /* 编码(UTF-8/16LE/16BE) */
  u8 subtype;                  /* 子类型 */
  int n;                       /* 字符串/BLOB长度(别名) */
  char *z;                     /* 字符串/BLOB指针(别名) */
  double r;                    /* 浮点值(别名) */
  sqlite3_int64 i;             /* 整数值(别名) */
  void *pMalloc;              /* 分配的内存指针 */
} Mem;

/*
** 类型标志位
** 源码位置: src/sqlite3.h
*/
#define MEM_Null      0x0001   /* NULL值 */
#define MEM_Str       0x0002   /* 字符串 */
#define MEM_Int       0x0004   /* 整数 */
#define MEM_Real      0x0008   /* 浮点数 */
#define MEM_Blob      0x0010   /* BLOB */
#define MEM_AffMask   0x0060   /* 亲和性掩码 */
#define MEM_IntReal   0x0080   /* 整数作为浮点存储 */
#define MEM_FromBind  0x0200   /* 来自绑定参数 */
#define MEM_Zero      0x0400   /* 零填充的BLOB */
#define MEM_Subtype   0x0800   /* 有子类型 */
#define MEM_Term      0x1000   /* 以零结尾 */
#define MEM_Cleared   0x2000   /* 已清除 */
#define MEM_TypeMask  0x00ff   /* 类型掩码 */

/*
** 存储类(Storage Classes)
** 源码位置: src/sqliteLimit.h
*/
#define SQLITE_TEXT          3   /* 文本字符串 */
#define SQLITE_BLOB          4   /* 二进制数据 */
#define SQLITE_NULL          5   /* NULL值 */
#define SQLITE_INTEGER       1   /* 有符号整数 */
#define SQLITE_FLOAT         2   /* 浮点数 */
```

---

## 存储类详解

### 5种存储类

**源码位置：src/sqliteInt.h**

```c
/*
** 5种存储类详解
** 源码位置: src/sqliteInt.h, src/vdbe.c
*/

/*
** 1. NULL - 空值
**
** 表示缺失或未知的数据
** 存储开销: 0字节(使用特殊标记)
** 示例: NULL
**
** 实现细节:
** - 使用MEM_Null标志
** - 不占用额外存储空间
** - 是任何表达式的有效结果
*/
#define SQLITE_NULL  5

/*
** 2. INTEGER - 整数
**
** 有符号整数，可变长度存储
** 存储范围: -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807
** 存储开销: 1, 2, 3, 4, 6, 或 8字节
** 示例: 123, -456, 7890123456789
**
** 变长整数编码:
** - 0-127: 1字节
** - 128-32767: 2字节
** - 32768-8388607: 3字节
** - 8388608-2147483647: 4字节
** - 2147483648-140737488355327: 6字节
** - 更大: 8字节
**
** 实现细节:
** - 使用varint编码
** - 小整数占用更少空间
** - 自动选择最优编码
*/
#define SQLITE_INTEGER  1

/*
** Varint编码实现
** 源码位置: src/util.c
*/
int sqlite3PutVarint(unsigned char *p, u64 v){
  int i, n;
  u8 buf[10];

  if( v & (((u64)0xff000000)<<32) ){
    p[8] = (u8)v;
    v >>= 8;
    i = 7;
  }else{
    i = 9;
  }

  for(; i>=0; i--){
    buf[i] = (u8)((v & 0x7f) | 0x80);
    v >>= 7;
  }

  buf[9] &= 0x7f;
  n = 10 - buf[9];
  memcpy(p, &buf[10-n], n);
  return n;
}

/*
** 3. REAL - 浮点数
**
** IEEE 754双精度浮点数
** 存储范围: 约±1.7976931348623157×10^308
** 精度: 15-17位十进制数字
** 存储开销: 固定8字节
** 示例: 3.14, -0.001, 1.23e10
**
** 实现细节:
** - 使用IEEE 754 binary64格式
** - 1位符号 + 11位指数 + 52位尾数
** - 硬件原生支持，速度快
*/
#define SQLITE_FLOAT  2

/*
** 4. TEXT - 文本字符串
**
** 字符串数据，支持多种编码
** 存储编码: UTF-8, UTF-16LE, UTF-16BE
** 存储开销: 2字节长度 + 实际字符串
** 示例: 'hello', "世界", '🚀'
**
** 实现细节:
** - 默认UTF-8编码
** - 可在编译时选择UTF-16
** - 长度使用varint编码
** - 以\0结尾(可选)
**
** 存储格式:
** [varint长度][字符串数据][可选的\0]
*/
#define SQLITE_TEXT  3

/*
** 5. BLOB - 二进制数据
**
** 二进制大对象
** 存储格式: 原始字节
** 存储开销: 2字节长度 + 实际数据
** 示例: x'0011aaff', CAST(data AS BLOB)
**
** 实现细节:
** - 完全原样存储
** - 不进行任何转换
** - 适合存储图片、文件等
**
** 存储格式:
** [varint长度][二进制数据]
*/
#define SQLITE_BLOB  4
```

### 存储类转换

**源码位置：src/vdbe.c**

```c
/*
** Mem对象类型转换
** 源码位置: src/vdbe.c
*/

/*
** 转换为整数
** 源码位置: src/vdbeaux.c
*/
int sqlite3VdbeIntValue(Mem *pMem){
  int flags = pMem->flags;

  /* 已经是整数 */
  if( flags & MEM_Int ){
    return pMem->u.i;
  }

  /* 从浮点数转换 */
  if( flags & MEM_Real ){
    return (i64)pMem->u.r;
  }

  /* 从字符串转换 */
  if( flags & MEM_Str ){
    i64 value;
    sqlite3Atoi64(pMem->z, &value, pMem->n, pMem->enc);
    return value;
  }

  /* 从BLOB转换(首4字节) */
  if( flags & MEM_Blob ){
    if( pMem->n>=4 ){
      return GET4BYTE(pMem->z);
    }
    return 0;
  }

  /* NULL */
  return 0;
}

/*
** 转换为浮点数
** 源码位置: src/vdbeaux.c
*/
double sqlite3VdbeRealValue(Mem *pMem){
  int flags = pMem->flags;

  /* 已经是浮点数 */
  if( flags & MEM_Real ){
    return pMem->u.r;
  }

  /* 从整数转换 */
  if( flags & MEM_Int ){
    return (double)pMem->u.i;
  }

  /* 从字符串转换 */
  if( flags & MEM_Str ){
    return sqlite3AtoF(pMem->z, &pMem->u.r, pMem->n, pMem->enc);
  }

  /* NULL -> 0.0 */
  return 0.0;
}

/*
** 转换为字符串
** 源码位置: src/vdbeaux.c
*/
int sqlite3VdbeMemStringify(Mem *pMem, int enc){
  int rc = SQLITE_OK;
  int fg = pMem->flags & MEM_AffMask;

  pMem->flags |= MEM_Str;
  pMem->enc = enc;

  /* INTEGER -> 字符串 */
  if( fg==MEM_Int ){
    sqlite3_int64 i = pMem->u.i;
    char zBuf[50];
    int n = sqlite3Strlen30(sqlite3_mprintf("%lld", i));
    pMem->z = sqlite3DbStrDup(pMem->db, zBuf);
    pMem->n = n;
  }
  /* REAL -> 字符串 */
  else if( fg==MEM_Real ){
    sqlite3_snprintf(50, pMem->z, "%!.15g", pMem->u.r);
    pMem->n = sqlite3Strlen30(pMem->z);
  }
  /* BLOB -> hex字符串 */
  else if( fg==MEM_Blob ){
    sqlite3VdbeMemHexify(pMem);
  }

  pMem->flags &= ~(MEM_Int|MEM_Real|MEM_Blob);
  return rc;
}

/*
** 应用类型亲和性
** 源码位置: src/vdbe.c
*/
void sqlite3VdbeMemApplyTypeAffinity(
  Mem *pMem,
  char affinity
){
  if( affinity==SQLITE_AFF_NONE ) return;

  switch( affinity ){
    case SQLITE_AFF_TEXT: {
      /* 转换为文本 */
      sqlite3VdbeMemStringify(pMem, SQLITE_UTF8);
      break;
    }

    case SQLITE_AFF_NUMERIC: {
      /* 尝试转换为数值 */
      if( (pMem->flags & (MEM_Int|MEM_Real|MEM_Str))==MEM_Str ){
        if( sqlite3AtoF(pMem->z, &pMem->u.r, pMem->n, pMem->enc) ){
          pMem->flags |= MEM_Real;
        }
      }
      break;
    }

    case SQLITE_AFF_INTEGER: {
      /* 转换为整数 */
      sqlite3VdbeMemIntegerify(pMem);
      break;
    }

    case SQLITE_AFF_REAL: {
      /* 转换为浮点数 */
      sqlite3VdbeMemRealify(pMem);
      break;
    }
  }
}
```

---

## 类型亲和性

### 亲和性规则

**源码位置：src/sqliteInt.h**

```c
/*
** 类型亲和性(Type Affinity)
** 源码位置: src/sqliteInt.h
**
** 概念:
** 列类型只是"建议"而非强制
** SQLite使用亲和性来决定如何存储数据
**
** 5种类型亲和性:
** 1. TEXT  - 优先存储为文本
** 2. NUMERIC - 尝试转换为整数或浮点数
** 3. INTEGER - 尝试转换为整数
** 4. REAL   - 尝试转换为浮点数
** 5. NONE   - 不做转换，原样存储
*/

/*
** 亲和性类型
** 源码位置: src/sqlite.h
*/
#define SQLITE_AFF_NONE     0x41  /* 'A' - 无亲和性 */
#define SQLITE_AFF_TEXT     0x54  /* 'T' - 文本亲和性 */
#define SQLITE_AFF_NUMERIC  0x4E  /* 'N' - 数值亲和性 */
#define SQLITE_AFF_INTEGER  0x49  /* 'I' - 整数亲和性 */
#define SQLITE_AFF_REAL     0x52  /* 'R' - 浮点亲和性 */

/*
** 查找类型亲和性
** 源码位置: src/expr.c
*/
char sqlite3AffinityType(const char *zType, char *pzAuth){
  char aff = SQLITE_AFF_NONE;

  /* 检查类型名称关键字 */
  if( zType ){
    int n = strlen(zType);

    /* INT / INTEGER / TINYINT / SMALLINT / MEDIUMINT / BIGINT */
    if( sqlite3StrNICmp(zType, "int", 3)==0 ){
      aff = SQLITE_AFF_INTEGER;
    }
    /* TEXT / VARCHAR / VARYING CHARACTER / CLOB */
    else if( sqlite3StrNICmp(zType, "char", 4)==0 ||
             sqlite3StrNICmp(zType, "clob", 4)==0 ||
             sqlite3StrNICmp(zType, "text", 4)==0 ){
      aff = SQLITE_AFF_TEXT;
    }
    /* BLOB */
    else if( sqlite3StrNICmp(zType, "blob", 4)==0 ){
      aff = SQLITE_AFF_NONE;
    }
    /* REAL / DOUBLE / DOUBLE PRECISION / FLOAT */
    else if( sqlite3StrNICmp(zType, "real", 4)==0 ||
             sqlite3StrNICmp(zType, "floa", 4)==0 ||
             sqlite3StrNICmp(zType, "doub", 4)==0 ){
      aff = SQLITE_AFF_REAL;
    }
    /* NUMERIC */
    else if( sqlite3StrNICmp(zType, "nume", 4)==0 ){
      aff = SQLITE_AFF_NUMERIC;
    }
    /* 默认: NUMERIC亲和性 */
    else{
      aff = SQLITE_AFF_NUMERIC;
    }
  }

  return aff;
}

/*
** 类型到亲和性映射表
** 源码位置: src/expr.c
**
** 列类型声明         → 亲和性
** ============================================
** INT                → INTEGER
** TINYINT            → INTEGER
** SMALLINT           → INTEGER
** MEDIUMINT          → INTEGER
** BIGINT             → INTEGER
** UNSIGNED BIG INT   → INTEGER
** INT2               → INTEGER
** INT8               → INTEGER
**
** CHARACTER(20)      → TEXT
** VARCHAR(255)       → TEXT
** VARYING CHARACTER(255) → TEXT
** NCHAR(55)          → TEXT
** NATIVE CHARACTER(70) → TEXT
** NVARCHAR(100)      → TEXT
** TEXT               → TEXT
** CLOB               → TEXT
**
** BLOB               → NONE
** (no type specified) → NONE
**
** REAL               → REAL
** DOUBLE             → REAL
** DOUBLE PRECISION   → REAL
** FLOAT              → REAL
**
** NUMERIC            → NUMERIC
** DECIMAL(10,5)       → NUMERIC
** BOOLEAN            → NUMERIC
** DATE               → NUMERIC
** DATETIME           → NUMERIC
**
** (其他任何类型)      → NUMERIC
*/
```

### 亲和性应用

**源码位置：src/vdbe.c**

```c
/*
** 应用类型亲和性到值
** 源码位置: src/vdbe.c
*/

/*
** INTEGER亲和性
** 尝试将值转换为整数
*/
static void applyIntegerAffinity(Mem *pMem){
  /* 如果是浮点数且可以无损转换为整数 */
  if( (pMem->flags & MEM_Real) ){
    double r = pMem->u.r;
    if( r==((double)((i64)r)) ){
      pMem->u.i = (i64)r;
      pMem->flags &= ~MEM_Real;
      pMem->flags |= MEM_Int;
    }
  }
  /* 如果是字符串，尝试解析为整数 */
  else if( (pMem->flags & MEM_Str) ){
    i64 value;
    if( sqlite3Atoi64(pMem->z, &value, pMem->n, pMem->enc)==0 ){
      pMem->u.i = value;
      pMem->flags &= ~MEM_Str;
      pMem->flags |= MEM_Int;
    }
  }
}

/*
** TEXT亲和性
** 强制转换为字符串
*/
static void applyTextAffinity(Mem *pMem){
  sqlite3VdbeMemStringify(pMem, SQLITE_UTF8);
}

/*
** NUMERIC亲和性
** 按优先级转换: INTEGER → REAL → TEXT
*/
static void applyNumericAffinity(Mem *pMem){
  /* 尝试解析为整数 */
  if( (pMem->flags & MEM_Str) ){
    i64 value;
    if( sqlite3Atoi64(pMem->z, &value, pMem->n, pMem->enc)==0 ){
      pMem->u.i = value;
      pMem->flags &= ~MEM_Str;
      pMem->flags |= MEM_Int;
      return;
    }

    /* 尝试解析为浮点数 */
    double r;
    if( sqlite3AtoF(pMem->z, &r, pMem->n, pMem->enc) ){
      pMem->u.r = r;
      pMem->flags &= ~MEM_Str;
      pMem->flags |= MEM_Real;
      return;
    }
  }

  /* 如果是浮点数，尝试转为整数 */
  if( (pMem->flags & MEM_Real) ){
    double r = pMem->u.r;
    if( r==((double)((i64)r)) ){
      pMem->u.i = (i64)r;
      pMem->flags &= ~MEM_Real;
      pMem->flags |= MEM_Int;
    }
  }
}

/*
** REAL亲和性
** 强制转换为浮点数
*/
static void applyRealAffinity(Mem *pMem){
  if( (pMem->flags & MEM_Int) ){
    pMem->u.r = (double)pMem->u.i;
    pMem->flags &= ~MEM_Int;
    pMem->flags |= MEM_Real;
  }
  else if( (pMem->flags & MEM_Str) ){
    double r;
    if( sqlite3AtoF(pMem->z, &r, pMem->n, pMem->enc) ){
      pMem->u.r = r;
      pMem->flags &= ~MEM_Str;
      pMem->flags |= MEM_Real;
    }
  }
}

/*
** NONE亲和性
** 不做任何转换，原样存储
*/
static void applyNoneAffinity(Mem *pMem){
  /* 不做任何事 */
  return;
}
```

---

## 类型转换机制

### 表达式求值中的类型转换

**源码位置：src/vdbe.c**

```c
/*
** 表达式求值时的类型转换
** 源码位置: src/vdbe.c
*/

/*
** 算术运算的类型转换
** 规则:
** - 如果任一操作数是NULL，结果为NULL
** - 如果任一操作数是TEXT，尝试转换为NUMERIC
** - 否则，使用INTEGER或REAL
*/
static int arithmeticOp(
  Mem *pResult,
  Mem *p1,
  Mem *p2,
  char op
){
  /* 检查NULL */
  if( (p1->flags | p2->flags) & MEM_Null ){
    pResult->flags = MEM_Null;
    return SQLITE_OK;
  }

  /* 应用NUMERIC亲和性 */
  applyNumericAffinity(p1);
  applyNumericAffinity(p2);

  /* 如果都是整数，使用整数运算 */
  if( (p1->flags & p2->flags & MEM_Int) ){
    i64 a = p1->u.i;
    i64 b = p2->u.i;
    i64 result;

    switch( op ){
      case '+': result = a + b; break;
      case '-': result = a - b; break;
      case '*': result = a * b; break;
      case '/':
        if( b==0 ){
          /* 除零错误 */
          pResult->flags = MEM_Null;
          return SQLITE_OK;
        }
        result = a / b;
        break;
      default: return SQLITE_ERROR;
    }

    pResult->u.i = result;
    pResult->flags = MEM_Int;
    return SQLITE_OK;
  }

  /* 否则使用浮点运算 */
  double a = sqlite3VdbeRealValue(p1);
  double b = sqlite3VdbeRealValue(p2);
  double result;

  switch( op ){
    case '+': result = a + b; break;
    case '-': result = a - b; break;
    case '*': result = a * b; break;
    case '/':
      if( b==0.0 ){
        pResult->flags = MEM_Null;
        return SQLITE_OK;
      }
      result = a / b;
      break;
    default: return SQLITE_ERROR;
  }

  pResult->u.r = result;
  pResult->flags = MEM_Real;
  return SQLITE_OK;
}

/*
** 比较运算的类型转换
** 规则:
** - NULL与任何值比较都为NULL
** - 数值之间按数值比较
** - 文本之间按文本比较
** - 数值和文本: 文本转NUMERIC后比较
** - BLOB按字节比较
*/
static int compareOp(
  Mem *p1,
  Mem *p2,
  int *pResult
){
  /* NULL比较 */
  if( (p1->flags | p2->flags) & MEM_Null ){
    *pResult = 1;  /* NULL */
    return SQLITE_OK;
  }

  /* 都是数值 */
  if( (p1->flags & p2->flags & (MEM_Int|MEM_Real)) ){
    double a = sqlite3VdbeRealValue(p1);
    double b = sqlite3VdbeRealValue(p2);
    if( a < b ) *pResult = -1;
    else if( a > b ) *pResult = 1;
    else *pResult = 0;
    return SQLITE_OK;
  }

  /* 都是文本 */
  if( (p1->flags & p2->flags & MEM_Str) ){
    /* 使用Collating序列比较 */
    *pResult = sqlite3StrCompare(p1->z, p1->n,
                                 p2->z, p2->n);
    return SQLITE_OK;
  }

  /* 都是BLOB */
  if( (p1->flags & p2->flags & MEM_Blob) ){
    int c = memcmp(p1->z, p2->z, MIN(p1->n, p2->n));
    if( c<0 ) *pResult = -1;
    else if( c>0 ) *pResult = 1;
    else if( p1->n < p2->n ) *pResult = -1;
    else if( p1->n > p2->n ) *pResult = 1;
    else *pResult = 0;
    return SQLITE_OK;
  }

  /* 混合类型: 应用NUMERIC亲和性 */
  applyNumericAffinity(p1);
  applyNumericAffinity(p2);

  /* 重新比较 */
  if( (p1->flags & p2->flags & (MEM_Int|MEM_Real)) ){
    double a = sqlite3VdbeRealValue(p1);
    double b = sqlite3VdbeRealValue(p2);
    if( a < b ) *pResult = -1;
    else if( a > b ) *pResult = 1;
    else *pResult = 0;
  }
  else{
    /* 退回到文本比较 */
    *pResult = sqlite3StrCompare(p1->z, p1->n,
                                 p2->z, p2->n);
  }

  return SQLITE_OK;
}

/*
** 字符串连接(||)的类型转换
** 规则:
** - 如果任一操作数是NULL，结果为NULL
** - 否则转换为TEXT后连接
*/
static int concatOp(
  Mem *pResult,
  Mem *p1,
  Mem *p2
){
  /* 检查NULL */
  if( (p1->flags | p2->flags) & MEM_Null ){
    pResult->flags = MEM_Null;
    return SQLITE_OK;
  }

  /* 转换为字符串 */
  sqlite3VdbeMemStringify(p1, SQLITE_UTF8);
  sqlite3VdbeMemStringify(p2, SQLITE_UTF8);

  /* 分配结果缓冲区 */
  int n1 = p1->n;
  int n2 = p2->n;
  char *z = sqlite3DbMallocRaw(p1->db, n1 + n2 + 1);

  /* 连接 */
  memcpy(z, p1->z, n1);
  memcpy(z + n1, p2->z, n2);
  z[n1 + n2] = '\0';

  pResult->z = z;
  pResult->n = n1 + n2;
  pResult->flags = MEM_Str | MEM_Term;

  return SQLITE_OK;
}
```

### CAST表达式

**源码位置：src/func.c**

```c
/*
** CAST表达式实现
** 源码位置: src/func.c
*/
static void castFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  Mem *pMem = (Mem *)argv[0];
  const char *zType = (const char *)sqlite3_value_text(argv[1]);

  /* 获取目标类型 */
  int to_type = sqlite3StrICmp(zType, "TEXT")==0 ? SQLITE_TEXT :
                sqlite3StrICmp(zType, "BLOB")==0 ? SQLITE_BLOB :
                sqlite3StrICmp(zType, "INTEGER")==0 ? SQLITE_INTEGER :
                sqlite3StrICmp(zType, "REAL")==0 ? SQLITE_FLOAT :
                SQLITE_NULL;

  /* 执行转换 */
  switch( to_type ){
    case SQLITE_TEXT: {
      /* 转换为TEXT */
      char *z;
      if( (pMem->flags & MEM_Str) ){
        z = sqlite3DbStrDup(context->db, pMem->z);
      }else if( (pMem->flags & MEM_Int) ){
        z = sqlite3_mprintf("%lld", pMem->u.i);
      }else if( (pMem->flags & MEM_Real) ){
        z = sqlite3_mprintf("%!.15g", pMem->u.r);
      }else if( (pMem->flags & MEM_Blob) ){
        z = sqlite3DbStrDup(context->db, pMem->z);
      }else{
        z = sqlite3DbStrDup(context->db, "NULL");
      }
      sqlite3_result_text(context, z, -1, SQLITE_DYNAMIC);
      break;
    }

    case SQLITE_INTEGER: {
      /* 转换为INTEGER */
      i64 i;
      if( (pMem->flags & MEM_Int) ){
        i = pMem->u.i;
      }else if( (pMem->flags & MEM_Real) ){
        i = (i64)pMem->u.r;
      }else if( (pMem->flags & MEM_Str) ){
        sqlite3Atoi64(pMem->z, &i, pMem->n, pMem->enc);
      }else{
        i = 0;
      }
      sqlite3_result_int64(context, i);
      break;
    }

    case SQLITE_FLOAT: {
      /* 转换为REAL */
      double r;
      if( (pMem->flags & MEM_Real) ){
        r = pMem->u.r;
      }else if( (pMem->flags & MEM_Int) ){
        r = (double)pMem->u.i;
      }else if( (pMem->flags & MEM_Str) ){
        sqlite3AtoF(pMem->z, &r, pMem->n, pMem->enc);
      }else{
        r = 0.0;
      }
      sqlite3_result_double(context, r);
      break;
    }

    case SQLITE_BLOB: {
      /* 转换为BLOB */
      if( (pMem->flags & MEM_Blob) ){
        sqlite3_result_blob(context, pMem->z, pMem->n, SQLITE_TRANSIENT);
      }else if( (pMem->flags & MEM_Str) ){
        sqlite3_result_blob(context, pMem->z, pMem->n, SQLITE_TRANSIENT);
      }else{
        sqlite3_result_null(context);
      }
      break;
    }

    default: {
      sqlite3_result_null(context);
      break;
    }
  }
}
```

---

## 比较与排序规则

### 比较规则详解

**源码位置：src/sqliteInt.h**

```c
/*
** 数据比较规则
** 源码位置: src/vdbeaux.c
*/

/*
** 核心比较函数
** 源码位置: src/vdbeaux.c
*/
int sqlite3MemCompare(
  const Mem *pMem1,
  const Mem *pMem2,
  const CollSeq *pColl
){
  int rc;
  int f1, f2;
  int combined_flags;

  f1 = pMem1->flags;
  f2 = pMem2->flags;
  combined_flags = f1 | f2;

  /* NULL比较: NULL小于任何值 */
  if( combined_flags & MEM_Null ){
    if( (f1 & MEM_Null) && (f2 & MEM_Null) ) return 0;
    if( f1 & MEM_Null ) return -1;
    return 1;
  }

  /* 数值与数值比较 */
  if( (combined_flags & (MEM_Int|MEM_Real))==(MEM_Int|MEM_Real) ){
    if( (f1 & f2 & MEM_Int) ){
      /* 都是整数 */
      if( pMem1->u.i < pMem2->u.i ) return -1;
      if( pMem1->u.i > pMem2->u.i ) return 1;
      return 0;
    }
    /* 至少一个是浮点数 */
    double r1 = sqlite3VdbeRealValue((Mem *)pMem1);
    double r2 = sqlite3VdbeRealValue((Mem *)pMem2);
    if( r1 < r2 ) return -1;
    if( r1 > r2 ) return 1;
    return 0;
  }

  /* 文本比较(使用CollSeq) */
  if( (f1 & MEM_Str) && (f2 & MEM_Str) ){
    if( pColl ){
      rc = pColl->xCmp(pColl->pUser,
                      pMem1->n, pMem1->z,
                      pMem2->n, pMem2->z);
    }else{
      /* 二进制比较 */
      rc = sqlite3StrCompare(pMem1->z, pMem1->n,
                             pMem2->z, pMem2->n);
    }
    return rc;
  }

  /* BLOB比较 */
  if( (f1 & MEM_Blob) && (f2 & MEM_Blob) ){
    int c;
    int n = MIN(pMem1->n, pMem2->n);
    c = memcmp(pMem1->z, pMem2->z, n);
    if( c ) return c;
    return pMem1->n - pMem2->n;
  }

  /* 混合类型比较 */
  /* 规则: 数值 < BLOB < TEXT */
  if( (f1 & (MEM_Int|MEM_Real)) && (f2 & MEM_Str) ){
    /* 数值 < 文本 */
    return -1;
  }
  if( (f1 & MEM_Str) && (f2 & (MEM_Int|MEM_Real)) ){
    /* 文本 > 数值 */
    return 1;
  }
  if( (f1 & MEM_Blob) && (f2 & MEM_Str) ){
    /* BLOB < 文本 */
    return -1;
  }
  if( (f1 & MEM_Str) && (f2 & MEM_Blob) ){
    /* 文本 > BLOB */
    return 1;
  }

  /* 相同类型 */
  return 0;
}
```

### 排序规则

**源码位置：src/vdbe.c**

```c
/*
** 排序键生成
** 源码位置: src/vdbe.c
**
** 用于ORDER BY, DISTINCT等操作
*/
static void sortKeyFromValue(
  Mem *pVal,
  KeyInfo *pKeyInfo,
  Mem *pKey
){
  /* 根据类型生成排序键 */

  if( pVal->flags & MEM_Null ){
    /* NULL排在最前 */
    pKey->flags = MEM_Null;
  }
  else if( pVal->flags & (MEM_Int|MEM_Real) ){
    /* 数值 */
    if( pVal->flags & MEM_Int ){
      pKey->u.i = pVal->u.i;
      pKey->flags = MEM_Int;
    }else{
      pKey->u.r = pVal->u.r;
      pKey->flags = MEM_Real;
    }
  }
  else if( pVal->flags & MEM_Str ){
    /* 文本: 转换为排序键 */
    if( pKeyInfo->aColl[0] ){
      /* 使用Collating序列 */
      pKey->z = sqlite3StrDup(pVal->z);
      pKey->n = pVal->n;
      pKey->flags = MEM_Str;
    }else{
      /* BINARY排序 */
      pKey->z = sqlite3StrDup(pVal->z);
      pKey->n = pVal->n;
      pKey->flags = MEM_Str;
    }
  }
  else if( pVal->flags & MEM_Blob ){
    /* BLOB: 原始字节 */
    pKey->z = sqlite3DbStrDup(pVal->db, pVal->z);
    pKey->n = pVal->n;
    pKey->flags = MEM_Blob;
  }
}
```

---

## BLOB处理

### BLOB操作

**源码位置：src/vdbe.c**

```c
/*
** BLOB操作函数
** 源码位置: src/vdbe.c, src/func.c
*/

/*
** 创建BLOB值
** 源码位置: src/vdbeaux.c
*/
void sqlite3VdbeMemSetBlob(
  Mem *pMem,
  const void *z,
  int n,
  void (*xDel)(void*)
){
  /* 释放旧值 */
  sqlite3VdbeMemRelease(pMem);

  /* 设置新值 */
  if( xDel==SQLITE_TRANSIENT ){
    /* 复制数据 */
    pMem->z = sqlite3DbMallocRaw(pMem->db, n);
    memcpy(pMem->z, z, n);
    pMem->flags = MEM_Blob;
  }else if( xDel==SQLITE_STATIC ){
    /* 静态数据，不复制 */
    pMem->z = (char *)z;
    pMem->flags = MEM_Blob | MEM_Static;
  }else{
    /* 使用提供的释放函数 */
    pMem->z = (char *)z;
    pMem->flags = MEM_Blob | MEM_Dyn;
    pMem->xDel = xDel;
  }

  pMem->n = n;
}

/*
** BLOB切片操作
** 源码位置: src/func.c
*/
static void substrFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  const unsigned char *z;
  unsigned char *zOut;
  int n;
  int p1, p2;
  int len;

  /* 获取输入字符串/BLOB */
  z = sqlite3_value_text(argv[0]);
  n = sqlite3_value_bytes(argv[0]);

  /* 获取起始位置和长度 */
  p1 = sqlite3_value_int(argv[1]);
  p2 = argc>2 ? sqlite3_value_int(argv[2]) : n;

  /* 调整索引(1-based) */
  if( p1<0 ) p1 += n;
  if( p1<0 ) p1 = 0;
  if( p1>n ) p1 = n;

  /* 限制长度 */
  if( p2<0 ) p2 = 0;
  if( p2>n-p1 ) p2 = n-p1;

  /* 提取子串 */
  zOut = sqlite3_malloc(p2);
  memcpy(zOut, z + p1, p2);

  sqlite3_result_blob(context, zOut, p2, SQLITE_FREE);
}

/*
** BLOB拼接
** 源码位置: src/func.c
*/
static void concatFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  int i;
  char *zOut;
  int nOut = 0;
  int offset = 0;

  /* 计算总长度 */
  for(i=0; i<argc; i++){
    if( sqlite3_value_type(argv[i])!=SQLITE_NULL ){
      nOut += sqlite3_value_bytes(argv[i]);
    }
  }

  /* 分配缓冲区 */
  zOut = sqlite3_malloc(nOut);

  /* 拼接 */
  for(i=0; i<argc; i++){
    if( sqlite3_value_type(argv[i])!=SQLITE_NULL ){
      int n = sqlite3_value_bytes(argv[i]);
      const char *z = sqlite3_value_blob(argv[i]);
      memcpy(zOut + offset, z, n);
      offset += n;
    }
  }

  sqlite3_result_blob(context, zOut, nOut, SQLITE_FREE);
}
```

---

## 特殊值处理

### NULL处理

**源码位置：src/vdbe.c**

```c
/*
** NULL值处理
** 源码位置: src/vdbe.c
*/

/*
** 三值逻辑
** SQLite使用三值逻辑: TRUE, FALSE, NULL
**
** AND真值表:
**   TRUE  AND TRUE  = TRUE
**   TRUE  AND FALSE = FALSE
**   TRUE  AND NULL  = NULL
**   FALSE AND NULL  = FALSE
**   NULL  AND NULL  = NULL
**
** OR真值表:
**   TRUE  OR TRUE  = TRUE
**   TRUE  OR FALSE = TRUE
**   TRUE  OR NULL  = TRUE
**   FALSE OR NULL  = NULL
**   NULL  OR NULL  = NULL
**
** NOT真值表:
**   NOT TRUE  = FALSE
**   NOT FALSE = TRUE
**   NOT NULL  = NULL
*/

/*
** 逻辑AND运算
*/
static int logicalAnd(Mem *p1, Mem *p2, Mem *pResult){
  /* 检查NULL */
  if( (p1->flags | p2->flags) & MEM_Null ){
    /* 如果有一个是FALSE，结果是FALSE */
    if( (p1->flags & MEM_Int) && p1->u.i==0 ){
      pResult->flags = MEM_Int;
      pResult->u.i = 0;
    }else if( (p2->flags & MEM_Int) && p2->u.i==0 ){
      pResult->flags = MEM_Int;
      pResult->u.i = 0;
    }else{
      pResult->flags = MEM_Null;
    }
    return SQLITE_OK;
  }

  /* 正常AND运算 */
  pResult->flags = MEM_Int;
  pResult->u.i = p1->u.i && p2->u.i;
  return SQLITE_OK;
}

/*
** COALESCE函数
** 返回第一个非NULL值
*/
static void coalesceFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  int i;
  for(i=0; i<argc; i++){
    if( sqlite3_value_type(argv[i])!=SQLITE_NULL ){
      sqlite3_result_value(context, argv[i]);
      return;
    }
  }
  /* 全部是NULL */
  sqlite3_result_null(context);
}

/*
** IFNULL函数
** COALESCE的二元版本
*/
static void ifnullFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  /* 与COALESCE相同 */
  coalesceFunc(context, argc, argv);
}
```

---

## 类型优化策略

### 存储优化

```sql
-- 类型优化最佳实践

-- 1. 选择合适的亲和性
CREATE TABLE users (
  -- 使用INTEGER亲和性存储ID
  id INTEGER PRIMARY KEY,

  -- 使用TEXT亲和性存储用户名
  username TEXT,

  -- 使用NONE亲和性存储二进制数据
  avatar BLOB,

  -- 使用REAL亲和性存储评分
  rating REAL,

  -- 使用NUMERIC亲和性存储混合数据
  metadata NUMERIC
);

-- 2. 避免不必要的类型转换
-- 好: 使用正确的类型
INSERT INTO users (id, username, rating)
VALUES (1, 'alice', 4.5);

-- 差: 类型不匹配导致转换
INSERT INTO users (id, username, rating)
VALUES ('1', 'alice', '4.5');

-- 3. 使用CHECK约束确保类型
CREATE TABLE products (
  id INTEGER PRIMARY KEY,
  price REAL CHECK(price >= 0),
  quantity INTEGER CHECK(quantity >= 0),
  sku TEXT CHECK(length(sku) > 0)
);

-- 4. 日期时间存储
-- 方案1: TEXT(ISO 8601)
CREATE TABLE events (
  id INTEGER PRIMARY KEY,
  timestamp TEXT,  -- '2024-01-15 12:30:00'
  CHECK(timestamp IS datetime(timestamp))
);

-- 方案2: INTEGER(Unix时间戳)
CREATE TABLE events (
  id INTEGER PRIMARY KEY,
  timestamp INTEGER,  -- 1705315800
  CHECK(timestamp > 0)
);

-- 5. 枚举类型使用TEXT+CHECK
CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  status TEXT CHECK(status IN ('pending', 'processing',
                               'shipped', 'delivered'))
);
```

---

## 实战案例

### 案例1: 动态类型应用

```sql
-- 利用动态类型的灵活性

-- 1. 日志存储(多种类型共存)
CREATE TABLE logs (
  id INTEGER PRIMARY KEY,
  timestamp INTEGER,
  level TEXT,
  message TEXT,
  extra_data BLOB  -- 可以是任意类型
);

-- 插入不同类型的extra_data
INSERT INTO logs (timestamp, level, message, extra_data)
VALUES
  (unixepoch(), 'INFO', 'User login', '{"user_id": 123}'),
  (unixepoch(), 'ERROR', 'Connection failed', x'484541444552'),
  (unixepoch(), 'DEBUG', 'Query executed', 1234);

-- 2. 多态列
CREATE TABLE notifications (
  id INTEGER PRIMARY KEY,
  recipient_id INTEGER,
  type TEXT,
  content BLOB  -- TEXT, JSON, 或自定义格式
);

-- 不同类型的content
INSERT INTO notifications (recipient_id, type, content)
VALUES
  (1, 'email', 'Subject: Hello\nBody: World'),
  (2, 'sms', 'Your code is 123456'),
  (3, 'push', x'7b227469746c65223a2248656c6c6f227d');
```

### 案例2: 类型安全包装

```sql
-- 在应用层确保类型安全

-- 1. 使用VIEW创建类型安全层
CREATE TABLE _users_raw (
  data TEXT  -- 存储JSON
);

-- 类型安全的VIEW
CREATE VIEW users AS
SELECT
  CAST(json_extract(data, '$.id') AS INTEGER) AS id,
  json_extract(data, '$.name') AS name,
  CAST(json_extract(data, '$.age') AS INTEGER) AS age,
  CAST(json_extract(data, '$.score') AS REAL) AS score
FROM _users_raw;

-- 插入时验证
CREATE TRIGGER validate_user_insert BEFORE INSERT ON _users_raw
BEGIN
  SELECT CASE
    WHEN json_valid(NEW.data) = 0 THEN
      RAISE(ABORT, 'Invalid JSON')
    WHEN json_extract(NEW.data, '$.id') IS NULL THEN
      RAISE(ABORT, 'Missing id')
    WHEN TYPEOF(json_extract(NEW.data, '$.id')) != 'integer' THEN
      RAISE(ABORT, 'id must be integer')
    WHEN json_extract(NEW.data, '$.age') < 0 THEN
      RAISE(ABORT, 'age must be positive')
  END;
END;

-- 2. 使用存储过程验证
CREATE FUNCTION validate_and_insert(
  name TEXT,
  age INTEGER,
  score REAL
) AS $$
BEGIN
  -- 类型检查
  IF age < 0 OR age > 150 THEN
    RAISE(ABORT, 'Invalid age');
  END IF;

  IF score < 0 OR score > 100 THEN
    RAISE(ABORT, 'Invalid score');
  END IF;

  -- 插入
  INSERT INTO users (name, age, score)
  VALUES (name, age, score);
END;
$$;
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| src/sqliteInt.h | 内部定义，Mem结构 |
| src/sqlite3.h | 公共API |
| src/vdbe.c | VDBE执行，类型转换 |
| src/vdbeaux.c | VDBE辅助，比较函数 |
| src/func.c | 内置函数实现 |
| src/expr.c | 表达式解析 |
| src/util.c | 工具函数 |

### 关键函数

**源码位置：src/**

```c
/* 类型转换 */
int sqlite3VdbeIntValue(Mem *pMem);
double sqlite3VdbeRealValue(Mem *pMem);
int sqlite3VdbeMemStringify(Mem *pMem, int enc);
void sqlite3VdbeMemApplyTypeAffinity(Mem *pMem, char affinity);

/* 比较 */
int sqlite3MemCompare(const Mem *pMem1, const Mem *pMem2,
                     const CollSeq *pColl);

/* 类型亲和性 */
char sqlite3AffinityType(const char *zType, char *pzAuth);

/* BLOB操作 */
void sqlite3VdbeMemSetBlob(Mem *pMem, const void *z, int n,
                          void (*xDel)(void*));
```

---

## 延伸阅读

- [VDBE虚拟机完全解析.md](./VDBE虚拟机完全解析.md) - Mem对象
- [表达式求值器与聚合函数完全解析.md](./表达式求值器与聚合函数完全解析.md) - 表达式求值
- [比较和排序实现完全解析.md](./SQLite比较和排序实现完全解析.md) - 比较规则
- [Blob存储优化指南.md](./Blob存储优化指南.md) - BLOB存储

# SQLite日期时间函数实现完全解析

> 深入理解SQLite日期时间处理、Julian日历、修饰符和时区机制

---

## 目录

1. [日期时间系统概述](#日期时间系统概述)
2. [Julian Day算法](#julian-day算法)
3. [核心时间函数](#核心时间函数)
4. [修饰符处理](#修饰符处理)
5. [格式化函数](#格式化函数)
6. [时区处理](#时区处理)
7. [性能优化](#性能优化)
8. [实战案例](#实战案例)

---

## 日期时间系统概述

### SQLite时间架构

**源码位置：src/date.c**

```
┌──────────────────────────────────────────────────────────────┐
│                   SQLite日期时间系统架构                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  输入格式                                                     │
│  ├── YYYY-MM-DD             ISO 8601日期                     │
│  ├── YYYY-MM-DD HH:MM:SS.S  ISO 8601时间戳                   │
│  ├── now                    当前时间                          │
│  ├── today                  今日日期                          │
│  └── Julian Day Number      儒略日数                         │
│                                                              │
│  核心表示                                                     │
│  ├── Julian Day Number      内部统一表示(浮点数)              │
│  │   └─ 范围: -5374117 到 5373480                          │
│  │                                                         │
│  ├── DateTime结构          解析后的时间分量                   │
│  │   ├── Y, M, D          年月日                           │
│  │   ├── h, m, s          时分秒                           │
│  │   ├── f                毫秒(浮点)                       │
│  │   └─ valid             有效性标志                        │
│  │                                                         │
│  └── 修饰符链              时间变换操作                      │
│      ├── '+/- N days'      日期偏移                        │
│      ├── 'start of month'  月初                            │
│      ├── 'weekday N'       星期N                           │
│      └─ 'utc'/'localtime'  时区转换                        │
│                                                              │
│  输出格式                                                     │
│  ├── strftime(format, time) 自定义格式                       │
│  ├── date(time)              YYYY-MM-DD                     │
│  ├── time(time)              HH:MM:SS                       │
│  ├── datetime(time)          YYYY-MM-DD HH:MM:SS            │
│  └── julianday(time)         Julian Day Number             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**源码位置：src/date.c**

```c
/*
** DateTime结构
** 源码位置: src/date.c
*/
typedef struct DateTime {
  i64 iJD;          /* Julian Day Number (JD)*86400000 */
  YMD s;            /* 年月日分解 */
  /* s.Y = 年 (0-9999) */
  /* s.M = 月 (1-12) */
  /* s.D = 日 (1-31) */

  HMS s;            /* 时分秒分解 */
  /* s.h = 时 (0-23) */
  /* s.m = 分 (0-59) */
  /* s.s = 秒 (0-59.999) */

  int tz;           /* 时区偏移(分钟) */
  int validYMD;     /* YMD有效标志 */
  int validHMS;     /* HMS有效标志 */
  int validJD;      /* JD有效标志 */
  int validTZ;      /* 时区有效标志 */
} DateTime;

/*
** YMD结构 - 年月日
*/
typedef struct YMD {
  int Y;  /* 年 (0-9999) */
  int M;  /* 月 (1-12) */
  int D;  /* 日 (1-31) */
} YMD;

/*
** HMS结构 - 时分秒
*/
typedef struct HMS {
  int h;   /* 时 (0-23) */
  int m;   /* 分 (0-59) */
  double s;/* 秒 (0-59.999) */
} HMS;
```

---

## Julian Day算法

### Julian Day概念

**源码位置：src/date.c:60-90**

```c
/*
** Julian Day Number (JDN)
** 天文计时系统，从公元前4713年1月1日中午开始计数
**
** 优势:
** - 连续计数，没有闰年/闰月复杂性
** - 易于计算日期差值
** - 浮点数表示，精度到毫秒
**
** 范围:
** - 最小: -5374117 (公元前4713年)
** - 最大: 5373480  (公元9999年)
** - 精度: 1/86400000 (约11.6微秒)
**
** 公式:
** JD = 整数部分 + 小数部分
**   - 整数部分: 从公元前4713年1月1日中午起的天数
**   - 小数部分: 当天的时间比例 (0.5 = 中午, 0.0 = 午夜)
*/

/*
** 计算Julian Day Number
** 源码位置: src/date.c
*/
static void computeJD(DateTime *p){
  int Y, M, D, A, B, X1, X2;

  /* 从YMD计算JD */
  if( p->validYMD ){
    Y = p->s.Y;
    M = p->s.M;
    D = p->s.D;

    /* 公元前/后处理 */
    if( Y <= 0 ){
      Y++;
      B = 0;
    }else{
      A = Y/100;
      B = 2 - A + A/4;
    }

    /* Gregorian历法转换 */
    X1 = 36525*(Y+4716)/100;
    X2 = 306*(M+9)/10;

    /* JD计算公式 */
    p->iJD = (X1 + X2 + D + B - 1524) * 86400000;
    p->validJD = 1;
  }

  /* 从HMS添加时间部分 */
  if( p->validHMS ){
    p->iJD += p->s.h*3600000 + p->s.m*60000 + (i64)(p->s.s*1000);
  }
}

/*
** 从JD计算YMD
** 源码位置: src/date.c
*/
static void computeYMD(DateTime *p){
  int Z, A, B, C, D, E, X1;
  int Y, M, D;

  /* JD转天数 */
  Z = (int)((p->iJD + 43200000)/86400000);

  /* Gregorian历法逆转换 */
  if( Z < 2299161 ){
    A = Z;
  }else{
    int alpha = (int)((Z - 1867216.25)/36524.25);
    A = Z + 1 + alpha - alpha/4;
  }

  B = A + 1524;
  C = (int)((B - 122.1)/365.25);
  D = (int)(365.25*C);
  E = (int)((B - D)/30.6001);

  /* 提取月日 */
  M = (E < 14) ? E - 1 : E - 13;
  D = B - D - (int)(30.6001*E);

  /* 提取年份 */
  Y = (M > 2) ? C - 4716 : C - 4715;

  p->s.Y = Y;
  p->s.M = M;
  p->s.D = D;
  p->validYMD = 1;
}

/*
** 从JD计算HMS
** 源码位置: src/date.c
*/
static void computeHMS(DateTime *p){
  int s;
  i64 jd;
  i64 rem;  /* 余数(毫秒) */

  /* 提取时间部分 */
  jd = p->iJD;
  s = (int)((jd % 86400000 + 86400000) % 86400000);
  rem = s;

  /* 计算时分秒 */
  p->s.h = (int)(rem/3600000);
  rem %= 3600000;

  p->s.m = (int)(rem/60000);
  rem %= 60000;

  p->s.s = rem/1000.0;

  p->validHMS = 1;
}
```

### Julian Day示例

```c
/*
** Julian Day计算示例
*/

/* 示例1: 2024-01-01 00:00:00 UTC */
DateTime dt;
memset(&dt, 0, sizeof(dt));
dt.s.Y = 2024;
dt.s.M = 1;
dt.s.D = 1;
dt.s.h = 0;
dt.s.m = 0;
dt.s.s = 0.0;
dt.validYMD = 1;
dt.validHMS = 1;

computeJD(&dt);
/* 结果: dt.iJD = 2460312 * 86400000 */
/* JD = 2460312.0 */

/* 示例2: 计算日期差 */
DateTime dt1, dt2;
/* dt1 = 2024-01-01 */
/* dt2 = 2024-12-31 */
/* 差值 = (dt2.iJD - dt1.iJD) / 86400000 = 365天 */

/* 示例3: 添加天数 */
dt.iJD += 7 * 86400000;  /* 加7天 */
computeYMD_HMS(&dt);     /* 转回YMD */
```

---

## 核心时间函数

### 时间解析函数

**源码位置：src/date.c:250-350**

```c
/*
** 解析时间字符串
** 源码位置: src/date.c
*/
static int parseDatetime(
  sqlite3_value *pVal,    /* 输入值 */
  DateTime *p              /* 输出DateTime */
){
  const char *z;           /* 输入字符串 */
  int n;                   /* 字符串长度 */
  int i, nRet;

  z = (const char*)sqlite3_value_text(pVal);
  if( !z ) return SQLITE_ERROR;

  n = sqlite3Strlen30(z);

  /* 情况1: ISO 8601格式: YYYY-MM-DD HH:MM:SS */
  if( n>=10 && z[4]=='-' && z[7]=='-' ){
    p->s.Y = atoi(z);
    p->s.M = atoi(z+5);
    p->s.D = atoi(z+8);
    p->validYMD = 1;

    /* 解析时间部分 */
    if( n>=19 && z[13]==':' && z[16]==':' ){
      p->s.h = atoi(z+11);
      p->s.m = atoi(z+14);
      p->s.s = atof(z+17);
      p->validHMS = 1;
    }

    computeJD(p);
    return SQLITE_OK;
  }

  /* 情况2: 'now' */
  if( sqlite3StrICmp(z, "now")==0 ){
    double r;
    sqlite3CurrentTime(&r);
    p->iJD = (i64)(r * 86400000.0);
    p->validJD = 1;
    return SQLITE_OK;
  }

  /* 情况3: 'today' */
  if( sqlite3StrICmp(z, "today")==0 ){
    sqlite3CurrentTime(&r);
    p->iJD = (i64)(r * 86400000.0);
    p->validJD = 1;
    /* 清零时间部分 */
    p->s.h = p->s.m = 0;
    p->s.s = 0.0;
    p->validHMS = 1;
    return SQLITE_OK;
  }

  /* 情况4: Julian Day Number (纯数字) */
  if( isAllDigits(z) ){
    p->iJD = atoi(z) * 86400000;
    p->validJD = 1;
    return SQLITE_OK;
  }

  return SQLITE_ERROR;
}

/*
** 解析修饰符
** 源码位置: src/date.c
*/
static int parseModifier(
  const char *zMod,       /* 修饰符字符串 */
  DateTime *p             /* 修改DateTime */
){
  int n = sqlite3Strlen30(zMod);

  /* 1. +/- N units */
  if( zMod[0]=='+' || zMod[0]=='-' ){
    double r = atof(zMod);
    const char *zUnit = zMod;

    /* 跳过数字部分 */
    while( (*zUnit && *zUnit!='+' && *zUnit!='-') ){
      zUnit++;
    }
    while( (*zUnit && !sqlite3Isspace(*zUnit)) ){
      zUnit++;
    }

    /* 应用修饰符 */
    if( sqlite3StrICmp(zUnit, "days")==0 ){
      p->iJD += (i64)(r * 86400000.0);
    }else if( sqlite3StrICmp(zUnit, "hours")==0 ){
      p->iJD += (i64)(r * 3600000.0);
    }else if( sqlite3StrICmp(zUnit, "minutes")==0 ){
      p->iJD += (i64)(r * 60000.0);
    }else if( sqlite3StrICmp(zUnit, "seconds")==0 ){
      p->iJD += (i64)(r * 1000.0);
    }else if( sqlite3StrICmp(zUnit, "months")==0 ){
      int y, m;
      computeYMD(p);
      y = p->s.Y;
      m = p->s.M + (int)r;
      /* 处理月份溢出 */
      while( m > 12 ){
        y++;
        m -= 12;
      }
      while( m < 1 ){
        y--;
        m += 12;
      }
      p->s.Y = y;
      p->s.M = m;
      p->validJD = 0;
      computeJD(p);
    }else if( sqlite3StrICmp(zUnit, "years")==0 ){
      computeYMD(p);
      p->s.Y += (int)r;
      p->validJD = 0;
      computeJD(p);
    }
  }

  /* 2. 'start of unit' */
  else if( sqlite3StrNICmp(zMod, "start of", 9)==0 ){
    const char *zUnit = zMod + 10;

    if( sqlite3StrICmp(zUnit, "year")==0 ){
      /* 设置为1月1日 */
      computeYMD(p);
      p->s.M = 1;
      p->s.D = 1;
      p->s.h = p->s.m = 0;
      p->s.s = 0.0;
      p->validJD = 0;
      computeJD(p);
    }else if( sqlite3StrICmp(zUnit, "month")==0 ){
      /* 设置为月初 */
      computeYMD(p);
      p->s.D = 1;
      p->s.h = p->s.m = 0;
      p->s.s = 0.0;
      p->validJD = 0;
      computeJD(p);
    }else if( sqlite3StrICmp(zUnit, "day")==0 ){
      /* 清零时间部分 */
      p->s.h = p->s.m = 0;
      p->s.s = 0.0;
      p->validJD = 0;
      computeJD(p);
    }else if( sqlite3StrICmp(zUnit, "week")==0 ){
      /* 设置为周一 */
      computeYMD_HMS(p);
      int wd = day_of_week(p->s.Y, p->s.M, p->s.D);
      p->iJD -= (wd - 1) * 86400000;
      p->s.h = p->s.m = 0;
      p->s.s = 0.0;
      p->validJD = 0;
      computeJD(p);
    }
  }

  /* 3. 'weekday N' */
  else if( sqlite3StrNICmp(zMod, "weekday", 7)==0 ){
    int wd = atoi(zMod + 8);
    /* 移动到下一个星期N */
    computeYMD_HMS(p);
    int current_wd = day_of_week(p->s.Y, p->s.M, p->s.D);
    int offset = wd - current_wd;
    if( offset <= 0 ) offset += 7;
    p->iJD += offset * 86400000;
  }

  /* 4. 时区转换 */
  else if( sqlite3StrICmp(zMod, "utc")==0 ){
    /* 转换到UTC */
    p->iJD -= p->tz * 60000;
    p->tz = 0;
  }else if( sqlite3StrICmp(zMod, "localtime")==0 ){
    /* 转换到本地时区 */
    struct tm *pTm;
    time_t t;
    computeJD(p);
    t = p->iJD/86400000 - 2440588;
    pTm = localtime(&t);
    p->tz = pTm->tm_gmtoff/60;
    p->iJD += p->tz * 60000;
  }

  return SQLITE_OK;
}
```

### 主要时间函数

**源码位置：src/date.c:600-800**

```c
/*
** date() 函数
** 返回: YYYY-MM-DD
*/
static void dateFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  DateTime x;
  if( isDate(argc, argv, &x)==0 ){
    char zBuf[20];
    computeYMD(&x);
    sqlite3_snprintf(20, zBuf, "%04d-%02d-%02d", x.s.Y, x.s.M, x.s.D);
    sqlite3_result_text(context, zBuf, -1, SQLITE_TRANSIENT);
  }
}

/*
** time() 函数
** 返回: HH:MM:SS
*/
static void timeFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  DateTime x;
  if( isDate(argc, argv, &x)==0 ){
    char zBuf[20];
    computeHMS(&x);
    sqlite3_snprintf(20, zBuf, "%02d:%02d:%02d",
                     x.s.h, x.s.m, (int)x.s.s);
    sqlite3_result_text(context, zBuf, -1, SQLITE_TRANSIENT);
  }
}

/*
** datetime() 函数
** 返回: YYYY-MM-DD HH:MM:SS
*/
static void datetimeFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  DateTime x;
  if( isDate(argc, argv, &x)==0 ){
    char zBuf[100];
    computeYMD_HMS(&x);
    sqlite3_snprintf(100, zBuf, "%04d-%02d-%02d %02d:%02d:%02d",
                     x.s.Y, x.s.M, x.s.D,
                     x.s.h, x.s.m, (int)x.s.s);
    sqlite3_result_text(context, zBuf, -1, SQLITE_TRANSIENT);
  }
}

/*
** julianday() 函数
** 返回: Julian Day Number
*/
static void juliandayFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  DateTime x;
  if( isDate(argc, argv, &x)==0 ){
    double r;
    computeJD(&x);
    r = x.iJD / 86400000.0;
    sqlite3_result_double(context, r);
  }
}

/*
** now() 函数
** 返回: 当前时间的Julian Day
*/
static void nowFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  double r;
  sqlite3CurrentTime(&r);
  sqlite3_result_double(context, r);
}
```

---

## 修饰符处理

### 修饰符链处理

**源码位置：src/date.c:400-500**

```c
/*
** 处理修饰符链
** 源码位置: src/date.c
*/
static int isDate(
  int argc,
  sqlite3_value **argv,
  DateTime *p
){
  int i;
  const char *z;

  /* 第一个参数是基础时间 */
  if( parseDatetime(argv[0], p)!=SQLITE_OK ){
    return 1;
  }

  /* 后续参数是修饰符 */
  for(i=1; i<argc; i++){
    z = (const char*)sqlite3_value_text(argv[i]);
    if( z==0 || parseModifier(z, p)!=SQLITE_OK ){
      return 1;
    }
  }

  return 0;
}
```

### 修饰符示例

```sql
-- 修饰符链示例

-- 1. 计算下个月的第一天
SELECT date('now', 'start of month', '+1 month');
-- 结果: '2024-02-01'

-- 2. 计算下一个星期一
SELECT date('now', 'weekday 1');
-- 结果: 下一个周一的日期

-- 3. 计算本月最后一天
SELECT date('now', 'start of month', '+1 month', '-1 day');
-- 结果: '2024-01-31'

-- 4. 计算N天前
SELECT datetime('now', '-3 days');
-- 结果: 3天前的日期时间

-- 5. 计算工作日
SELECT date('now', 'start of day', '+9 hours');
-- 结果: 今天上午9点

-- 6. 时区转换
SELECT datetime('now', 'localtime');
SELECT datetime('now', 'utc');

-- 7. 复杂计算: 计算季度开始
SELECT date('now',
  'start of year',
  '+' || (CAST(strftime('%m', 'now') AS INTEGER) - 1) / 3 * 3 || ' months'
);
-- 结果: 当前季度第一天
```

---

## 格式化函数

### strftime实现

**源码位置：src/date.c:850-1050**

```c
/*
** strftime() 函数
** 格式化输出日期时间
**
** 格式说明符:
** %Y - 年 (4位)
** %m - 月 (01-12)
** %d - 日 (01-31)
** %H - 时 (00-23)
** %M - 分 (00-59)
** %S - 秒 (00-59)
** %f - 毫秒 (000)
** %w - 星期 (0=周日, 6=周六)
** %j - 一年中的第几天 (001-366)
** %W - 一年中的第几周 (00-53)
*/
static void strftimeFunc(
  sqlite3_context *context,
  int argc,
  sqlite3_value **argv
){
  DateTime x;
  int i, n;
  const char *zFmt;
  char zBuf[100];
  char *z;

  /* 解析格式字符串和日期 */
  zFmt = (const char*)sqlite3_value_text(argv[0]);
  if( zFmt==0 || isDate(argc-1, argv+1, &x) ){
    return;
  }

  /* 确保YMD和HMS已计算 */
  computeYMD_HMS(&x);

  /* 处理格式字符串 */
  for(i=n=0; zFmt[i]; i++){
    if( zFmt[i]!='%' ){
      zBuf[n++] = zFmt[i];
    }else{
      i++;
      switch( zFmt[i] ){
        case 'Y':  /* 年 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%04d", x.s.Y);
          break;
        case 'm':  /* 月 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%02d", x.s.M);
          break;
        case 'd':  /* 日 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%02d", x.s.D);
          break;
        case 'H':  /* 时 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%02d", x.s.h);
          break;
        case 'M':  /* 分 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%02d", x.s.m);
          break;
        case 'S':  /* 秒 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%02d", (int)x.s.s);
          break;
        case 'f':  /* 毫秒 */
          z = &zBuf[n];
          n += sqlite3_snprintf(100-n, &zBuf[n], "%03d",
                                (int)((x.s.s - (int)x.s.s)*1000));
          break;
        case 'w':  /* 星期 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%d",
                                day_of_week(x.s.Y, x.s.M, x.s.D));
          break;
        case 'j':  /* 一年中的第几天 */
          computeJD(&x);
          n += sqlite3_snprintf(100-n, &zBuf[n], "%03d",
                                (int)(x.iJD/86400000) % 1000);
          break;
        case 'W':  /* 一年中的第几周 */
          n += sqlite3_snprintf(100-n, &zBuf[n], "%02d",
                                week_of_year(x.s.Y, x.s.M, x.s.D));
          break;
        case '%':  %% */
          zBuf[n++] = '%';
          break;
      }
    }
    if( n>90 ) break;  /* 防止溢出 */
  }

  zBuf[n] = '\0';
  sqlite3_result_text(context, zBuf, -1, SQLITE_TRANSIENT);
}

/*
** day_of_week() 辅助函数
** Zeller公式计算星期几
** 返回: 0=周日, 1=周一, ..., 6=周六
*/
static int day_of_week(int Y, int M, int D){
  int h, y, m, d;

  /* Zeller公式 */
  y = Y - (14 - M) / 12;
  m = M + 12 * ((14 - M) / 12) - 2;
  d = D;
  h = (d + (13*m - 1)/5 + y + y/4 - y/100 + y/400) % 7;

  /* 转换: 0=周一 -> 0=周日 */
  return (h + 6) % 7;
}

/*
** week_of_year() 辅助函数
** ISO 8601周数
*/
static int week_of_year(int Y, int M, int D){
  int doy, dow, jan1_dow, week;

  /* 一年中的第几天 */
  doy = day_of_year(Y, M, D);

  /* 1月1日是星期几 */
  jan1_dow = day_of_week(Y, 1, 1);

  /* ISO周数 */
  dow = day_of_week(Y, M, D);
  week = (doy - dow + 10) / 7;

  /* 处理第一周和最后一周 */
  if( week < 1 ){
    /* 上一年的最后一周 */
    return week_of_year(Y-1, 12, 31);
  }else if( week > 52 ){
    /* 检查是否是下一年的第一周 */
    if( week > 53 ){
      week = 1;
    }
  }

  return week;
}
```

### 格式化示例

```sql
-- strftime格式化示例

-- 1. 自定义格式
SELECT strftime('%Y年%m月%d日 %H:%M:%S', 'now');
-- 结果: '2024年01月15日 14:30:25'

-- 2. Unix时间戳
SELECT strftime('%s', 'now');
-- 结果: '1705315825'

-- 3. ISO 8601格式
SELECT strftime('%Y-%m-%dT%H:%M:%S', 'now');
-- 结果: '2024-01-15T14:30:25'

-- 4. 只取日期
SELECT strftime('%Y-%m-%d', 'now');
-- 结果: '2024-01-15'

-- 5. 只取时间
SELECT strftime('%H:%M:%S', 'now');
-- 结果: '14:30:25'

-- 6. 星期几
SELECT CASE CAST(strftime('%w', 'now') AS INTEGER)
  WHEN 0 THEN '周日'
  WHEN 1 THEN '周一'
  WHEN 2 THEN '周二'
  WHEN 3 THEN '周三'
  WHEN 4 THEN '周四'
  WHEN 5 THEN '周五'
  WHEN 6 THEN '周六'
END;
-- 结果: '周一'

-- 7. 季度
SELECT 'Q' || CAST((CAST(strftime('%m', 'now') AS INTEGER) - 1) / 3 + 1 AS TEXT);
-- 结果: 'Q1'
```

---

## 时区处理

### 时区转换机制

**源码位置：src/date.c:500-600**

```c
/*
** 时区处理
** 源码位置: src/date.c
*/

/*
** 应用时区偏移
*/
static void applyTimezone(DateTime *p, int tzOffset){
  /* tzOffset单位: 分钟 */

  if( p->validTZ ){
    /* 移除旧时区 */
    p->iJD -= p->tz * 60000;
  }

  /* 应用新时区 */
  p->iJD += tzOffset * 60000;
  p->tz = tzOffset;
  p->validTZ = 1;
}

/*
** 时区修饰符实现
*/
static int timezoneModifier(
  const char *zMod,
  DateTime *p
){
  /* 格式1: 'utc' */
  if( sqlite3StrICmp(zMod, "utc")==0 ){
    applyTimezone(p, 0);
    return SQLITE_OK;
  }

  /* 格式2: 'localtime' */
  if( sqlite3StrICmp(zMod, "localtime")==0 ){
    struct tm tmInfo;
    time_t t;

    /* 获取系统时区 */
    computeJD(p);
    t = (time_t)(p->iJD / 86400000 - 2440588);
#ifdef HAVE_LOCALTIME_R
    localtime_r(&t, &tmInfo);
#else
    memcpy(&tmInfo, localtime(&t), sizeof(tmInfo));
#endif

    /* 应用时区偏移 */
#ifdef HAVE_TM_GMTOFF
    applyTimezone(p, tmInfo.tm_gmtoff / 60);
#else
    /* Windows: 没有tm_gmtoff */
    applyTimezone(p, 0);
#endif

    return SQLITE_OK;
  }

  /* 格式3: '+HH:MM' 或 '-HH:MM' */
  if( zMod[0]=='+' || zMod[0]=='-' ){
    int sign = (zMod[0]=='+') ? 1 : -1;
    int hh, mm;

    hh = atoi(zMod+1);
    mm = atoi(zMod+4);

    applyTimezone(p, sign * (hh*60 + mm));
    return SQLITE_OK;
  }

  return SQLITE_ERROR;
}
```

### 时区示例

```sql
-- 时区处理示例

-- 1. UTC转本地时间
SELECT datetime('now', 'localtime');
-- 结果: '2024-01-15 22:30:25' (假设UTC+8)

-- 2. 本地时间转UTC
SELECT datetime('2024-01-15 22:30:25', 'utc');
-- 结果: '2024-01-15 14:30:25'

-- 3. 指定时区偏移
SELECT datetime('2024-01-15 14:30:25', '+08:00');
-- 结果: '2024-01-15 22:30:25'

-- 4. 跨时区计算
SELECT datetime(
  '2024-01-15 14:30:25',
  '+08:00',
  '+1 day'
);
-- 结果: '2024-01-16 22:30:25'

-- 5. 获取UTC时间
SELECT strftime('%Y-%m-%d %H:%M:%S', 'now', 'utc');
-- 结果: UTC当前时间

-- 6. 获取时区偏移
SELECT strftime('%z', 'now');
-- 结果: '+0800' (UTC+8)
```

---

## 性能优化

### 时间计算优化

```c
/*
** 性能优化技巧
** 源码位置: src/date.c
*/

/*
** 优化1: 缓存Julian Day计算
**
** 避免重复计算JD，在DateTime结构中使用valid标志
*/
static void lazyCompute(DateTime *p){
  /* 只有在需要时才计算 */
  if( !p->validJD ){
    computeJD(p);
  }
}

/*
** 优化2: 使用整数运算代替浮点
**
** JD内部表示使用i64(毫秒)而不是double
*/
static void fastAddDays(DateTime *p, int nDays){
  p->iJD += nDays * 86400000LL;
  /* 不需要重新计算YMD，直到需要输出 */
  p->validYMD = 0;
}

/*
** 优化3: 批量修饰符处理
**
** 先合并所有修饰符，一次性应用
*/
static int applyModifiers(
  DateTime *p,
  int argc,
  sqlite3_value **argv
){
  int iTotalDays = 0;
  int iTotalMonths = 0;
  int iTotalYears = 0;

  /* 第一遍: 收集所有偏移量 */
  for(i=1; i<argc; i++){
    const char *z = (char*)sqlite3_value_text(argv[i]);
    if( strncmp(z, "+", 1)==0 || strncmp(z, "-", 1)==0 ){
      int n = atoi(z+1);
      if( strstr(z, "days") )      iTotalDays += n;
      else if( strstr(z, "months") ) iTotalMonths += n;
      else if( strstr(z, "years") )  iTotalYears += n;
    }
  }

  /* 第二遍: 一次性应用 */
  if( iTotalYears ){
    p->s.Y += iTotalYears;
    p->validJD = 0;
  }
  if( iTotalMonths ){
    /* 处理月份 */
    p->s.M += iTotalMonths;
    /* ... 处理溢出 ... */
    p->validJD = 0;
  }
  if( iTotalDays ){
    p->iJD += iTotalDays * 86400000;
  }

  return SQLITE_OK;
}
```

### SQL层优化

```sql
-- 时间查询优化

-- 1. 避免函数包裹索引列
-- 慢:
SELECT * FROM orders
WHERE date(order_date) = '2024-01-15';

-- 快:
SELECT * FROM orders
WHERE order_date >= '2024-01-15'
  AND order_date < '2024-01-16';

-- 2. 使用Julian Day计算日期差
-- 慢:
SELECT julianday(end_date) - julianday(start_date);

-- 快:
SELECT (julianday(end_date) - julianday(start_date));

-- 3. 预计算常用时间
CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  order_date TEXT,
  year INTEGER,
  month INTEGER,
  day INTEGER,
  weekday INTEGER
);

-- 插入时计算
INSERT INTO orders (order_date, year, month, day, weekday)
VALUES ('2024-01-15',
  CAST(strftime('%Y', '2024-01-15') AS INTEGER),
  CAST(strftime('%m', '2024-01-15') AS INTEGER),
  CAST(strftime('%d', '2024-01-15') AS INTEGER),
  CAST(strftime('%w', '2024-01-15') AS INTEGER)
);

-- 4. 索引年月日
CREATE INDEX idx_orders_year_month ON orders(year, month);

-- 5. 使用时间范围查询
SELECT * FROM orders
WHERE year = 2024
  AND month = 1;

-- 6. 缓存计算结果
CREATE VIEW current_month AS
SELECT
  date('now', 'start of month') AS start_date,
  date('now', 'start of month', '+1 month', '-1 day') AS end_date;

SELECT * FROM orders o
JOIN current_month c
  ON o.order_date BETWEEN c.start_date AND c.end_date;
```

---

## 实战案例

### 案例1: 日期范围查询优化

```sql
-- 问题: 查询最近30天的订单
-- 低效版本
SELECT * FROM orders
WHERE date(order_date) >= date('now', '-30 days');

-- 优化版本
CREATE INDEX idx_orders_date ON orders(order_date);

SELECT * FROM orders
WHERE order_date >= strftime('%Y-%m-%d', 'now', '-30 days')
  AND order_date <= strftime('%Y-%m-%d', 'now');

-- 更优版本(使用绑定参数)
SELECT * FROM orders
WHERE order_date BETWEEN ? AND ?;

-- 应用层计算日期范围
start_date = datetime.now() - timedelta(days=30)
end_date = datetime.now()
cursor.execute("SELECT * FROM orders WHERE order_date BETWEEN ? AND ?",
               (start_date.strftime('%Y-%m-%d'),
                end_date.strftime('%Y-%m-%d')))
```

### 案例2: 工作日计算

```sql
-- 创建工作日历表
CREATE TABLE calendar (
  date TEXT PRIMARY KEY,
  is_holiday INTEGER DEFAULT 0,
  is_workday INTEGER DEFAULT 1
);

-- 标记周末
INSERT INTO calendar (date, is_workday)
SELECT date, CASE WHEN CAST(strftime('%w', date) AS INTEGER) IN (0, 6)
                 THEN 0 ELSE 1 END
FROM generate_series(
  date('now', '-365 days'),
  date('now', '+365 days'),
  '1 day'
);

-- 标记节假日
UPDATE calendar SET is_holiday = 1, is_workday = 0
WHERE date IN ('2024-01-01', '2024-02-10', '2024-02-11');

-- 添加工作日(补班)
UPDATE calendar SET is_workday = 1
WHERE date IN ('2024-02-04', '2024-02-18');

-- 查询: 计算两个工作日之间的天数
CREATE FUNCTION workdays_between(start_date TEXT, end_date TEXT)
RETURNS INTEGER AS $$
  SELECT COUNT(*) FROM calendar
  WHERE date BETWEEN ? AND ?
    AND is_workday = 1;
$$;

-- 使用
SELECT workdays_between('2024-01-01', '2024-01-31');
-- 结果: 22个工作日

-- 查询: N个工作日后的日期
CREATE FUNCTION add_workdays(base_date TEXT, n INTEGER)
RETURNS TEXT AS $$
  WITH RECURSIVE workday_cte(date, cnt) AS (
    SELECT ?, 0
    UNION ALL
    SELECT
      (SELECT date FROM calendar
       WHERE date > date
       AND is_workday = 1
       LIMIT 1),
      cnt + 1
    FROM workday_cte
    WHERE cnt < ?
  )
  SELECT date FROM workday_cte WHERE cnt = ?;
$$;

-- 使用
SELECT add_workdays('2024-01-01', 10);
-- 结果: 10个工作日后的日期
```

### 案例3: 时间序列分析

```sql
-- 创建时间序列数据
CREATE TABLE sensor_readings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  sensor_id INTEGER,
  timestamp TEXT,
  value REAL,
  created_at TEXT DEFAULT (strftime('%Y-%m-%d %H:%M:%S', 'now'))
);

CREATE INDEX idx_sensor_timestamp
  ON sensor_readings(sensor_id, timestamp);

-- 插入测试数据
INSERT INTO sensor_readings (sensor_id, timestamp, value)
SELECT
  1,
  strftime('%Y-%m-%d %H:%M:%S',
    datetime('2024-01-01 00:00:00',
      '+' || (i*15) || ' minutes')),
  (random() % 100) / 10.0
FROM generate_series(0, 96) AS i;

-- 查询1: 按小时聚合
SELECT
  strftime('%Y-%m-%d %H:00:00', timestamp) AS hour,
  AVG(value) AS avg_value,
  MIN(value) AS min_value,
  MAX(value) AS max_value,
  COUNT(*) AS count
FROM sensor_readings
WHERE sensor_id = 1
GROUP BY 1
ORDER BY 1;

-- 查询2: 滑动窗口平均
SELECT
  t1.timestamp,
  t1.value,
  AVG(t2.value) AS moving_avg
FROM sensor_readings t1
JOIN sensor_readings t2
  ON t2.sensor_id = t1.sensor_id
  AND t2.timestamp BETWEEN
    datetime(t1.timestamp, '-1 hour')
    AND datetime(t1.timestamp, '+1 hour')
WHERE t1.sensor_id = 1
GROUP BY t1.timestamp, t1.value
ORDER BY t1.timestamp;

-- 查询3: 时间段对比
WITH period1 AS (
  SELECT AVG(value) AS avg_value
  FROM sensor_readings
  WHERE timestamp BETWEEN '2024-01-01 00:00:00'
                      AND '2024-01-01 12:00:00'
),
period2 AS (
  SELECT AVG(value) AS avg_value
  FROM sensor_readings
  WHERE timestamp BETWEEN '2024-01-01 12:00:00'
                      AND '2024-01-02 00:00:00'
)
SELECT
  p1.avg_value AS first_half,
  p2.avg_value AS second_half,
  p2.avg_value - p1.avg_value AS difference
FROM period1 p1, period2 p2;

-- 查询4: 检测异常值(超过3倍标准差)
WITH stats AS (
  SELECT
    AVG(value) AS mean,
    (AVG(value*value) - AVG(value)*AVG(value)) AS variance
  FROM sensor_readings
  WHERE sensor_id = 1
)
SELECT
  timestamp,
  value,
  ABS(value - mean) / SQRT(variance) AS z_score
FROM sensor_readings, stats
WHERE sensor_id = 1
  AND ABS(value - mean) > 3 * SQRT(variance)
ORDER BY timestamp;
```

### 案例4: 会话超时检测

```sql
-- 用户会话表
CREATE TABLE user_sessions (
  session_id TEXT PRIMARY KEY,
  user_id INTEGER,
  last_activity TEXT,
  timeout_seconds INTEGER DEFAULT 1800  -- 30分钟
);

-- 插入会话
INSERT INTO user_sessions (session_id, user_id, last_activity)
VALUES ('abc123', 1, strftime('%Y-%m-%d %H:%M:%S', 'now'));

-- 更新活动时间
UPDATE user_sessions
SET last_activity = strftime('%Y-%m-%d %H:%M:%S', 'now')
WHERE session_id = 'abc123';

-- 查询超时会话
SELECT
  session_id,
  user_id,
  last_activity,
  timeout_seconds,
  (julianday('now') - julianday(last_activity)) * 86400 AS inactive_seconds
FROM user_sessions
WHERE (julianday('now') - julianday(last_activity)) * 86400 > timeout_seconds;

-- 删除超时会话
DELETE FROM user_sessions
WHERE (julianday('now') - julianday(last_activity)) * 86400 > timeout_seconds;

-- 优化: 使用Julian Day计算
CREATE INDEX idx_sessions_last_activity
  ON user_sessions(last_activity);

-- 更高效的查询
SELECT
  session_id,
  user_id
FROM user_sessions
WHERE last_activity < datetime('now', '-' || timeout_seconds || ' seconds');
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| src/date.c | 日期时间函数实现 |
| src/sqlite3.h | 公共API接口 |
| src/sqliteInt.h | 内部数据结构 |

### 关键函数

**源码位置：src/date.c**

```c
/* 时间解析 */
int parseDatetime(sqlite3_value *pVal, DateTime *p);
int parseModifier(const char *zMod, DateTime *p);

/* Julian Day转换 */
void computeJD(DateTime *p);
void computeYMD(DateTime *p);
void computeHMS(DateTime *p);

/* 格式化 */
void strftimeFunc(sqlite3_context *ctx, int argc, sqlite3_value **argv);

/* 时区 */
int timezoneModifier(const char *zMod, DateTime *p);
void applyTimezone(DateTime *p, int tzOffset);

/* 辅助函数 */
int day_of_week(int Y, int M, int D);
int day_of_year(int Y, int M, int D);
int week_of_year(int Y, int M, int D);
```

---

## 延伸阅读

- [内存管理与缓存优化完全指南.md](./内存管理与缓存优化完全指南.md) - 内存优化
- [比较和排序实现完全解析.md](./SQLite比较和排序实现完全解析.md) - 排序规则
- [编译优化选项完全指南.md](./SQLite编译优化选项完全指南.md) - 编译配置
- [查询优化深度解析.md](./查询优化深度解析.md) - 查询性能

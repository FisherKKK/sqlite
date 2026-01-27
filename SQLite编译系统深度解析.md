# SQLite编译系统深度解析

> 🔨 SQLite构建系统与编译优化完全指南

---

## 📖 目录

- [构建系统架构](#构建系统架构)
- [Amalgamation](#amalgamation)
- [编译优化](#编译优化)
- [交叉编译](#交叉编译)
- [自定义构建](#自定义构建)
- [性能测试](#性能测试)

---

## 构建系统架构

### Makefile系统

**源码**: `main.mk`, `Makefile.in`, `configure`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite构建系统                                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. 配置阶段                                              │
│     ./configure --enable-debug --enable-fts5 ...          │
│        ↓                                               │
│     生成Makefile                                    │
│                                                          │
│  2. 编译阶段                                              │
│     make sqlite3                                   │
│        ↓                                               │
│     ├── 编译核心C文件                                  │
│     ├── 解析parse.y → parse.c                         │
│     ├── 生成opcodes.h/c                               │
│     └── 链接生成sqlite3                              │
│                                                          │
│  3. 安装阶段                                              │
│     make install                                    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 核心Makefile

**源码**: `main.mk:100-500`

```makefile
# SQLite主Makefile片段
# 源码：main.mk:150-350

# ========== 编译目标 ==========

# sqlite3可执行文件
sqlite3:	$(TOP)/src/shell.c \
		$(TOP)/src/sqlite3.c \
		$(TOP)/src/tclsqlite3.c \
		$(OPT_FEATURE_FLAGS) $(OPT_EXTENSION_FLAGS) \
		$(TLIBS) $(LIBS)

	$(TCCX) -o $@ $(SQLITE_FEATURE_CFLAGS)

# sqlite3.c (amalgamation)
sqlite3.c:	$(TOP)/src/sqlite3.c

# sqlite3.h
sqlite3.h:	$(TOP)/src/sqlite3.h.in $(TOP)/manifest.uuid $(TOP)/VERSION
	$(TCLSH) $(TOP)/src/tool/mksqlite3h.c

	$(TCLSH) $(TOP)/src/tool/mksqlite3h.c $(TOP) $(OPTS) $(TOP)/manifest.uuid \
		$(TOP) $(VERSION) > sqlite3.h

# ========== 工具 ==========

# lemon解析器生成器
lemon:	$(TOP)/tool/lemon.c $(TOP)/tool/lempar.c
	$(BCC) -o lemon $(OPT_FEATURE_FLAGS) $(OPTS)

# mkopcodh
opcodes.h:	$(TOP)/src/vdbe.c $(TOP)/tool/mkopcodh.tcl
	$(TCLSH) $(TOP)/tool/mkopcodh.tcl $(TOP) $(OPTS)

# mkkeywordhash
keywordhash.h:	$(TOP)/tool/mkkeywordhash.c
	$(BCC) -o mkkeywordhash $(OPTS)

# ========== 测试 ==========

# testfixture (Tcl解释器)
testfixture$(TESTFIXTURE_FLAGS):	$(TOP)/src/tclsqlite.c \
		$(TOP)/src/test1.c \
		$(TOP/src/test2.c \
		$(TOP)/src/test3.c \
		$(TOP)/src/test_malloc.c \
		$(TOP)/src/test_vfs.c \
		$(TOP)/src/test_demovfs.c \
		$(TOP)/src/test_devext.c \
		$(TOP)/src/test_func.c \
		$(TOP)/src/threadtest.c \
		$(TOP)/src/test_async.c \
		$(TOP)/src/test_backup.c \
		$(TOP)/src/test_wsd.c

	$(TCCX) -o $@ $(SQLITE_FEATURE_CFLAGS) $(TESTFIXTURE_FLAGS)
```

---

## Amalgamation

### Amalgamation原理

**源码**: `tool/mksqlite3c.tcl`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite Amalgamation                                   │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  目的：将多个C文件合并为单一文件                         │
│                                                          │
│  优点：                                                  │
│  - 编译简单（一个文件）                               │
│  - 性能提升（编译器优化更好）                         │
│  - 部署方便（单个源文件）                             │
│                                                          │
│  流程：                                                  │
│  1. 按依赖顺序合并所有.c文件                          │
│  2. 添加必要的前置声明                                │
│  3. 生成sqlite3.c（约6MB，150000+行）                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 生成Amalgamation

**源码**: `tool/mksqlite3c.tcl:100-300`

```tcl
# SQLite Amalgamation生成器
# 源码：tool/mksqlite3c.tcl

# ========== 文件列表（按依赖顺序） ==========

set aDontCombine {
  tclsqlite.c
  # 排除的文件（Tcl相关）
}

set aIncluded {
  # 核心文件
  sqlite3.c
  btree.c
  vdbe.c

  # 解析器相关（自动生成）
  parse.c

  # 工具生成的文件（合并到主文件）
  opcodes.c
  keywordhash.c

  # 其他核心文件
  build.c
  delete.c
  expr.c
  func.c
  # ... 更多文件
}

# ========== 生成过程 ==========

# 1. 添加文件头
puts "/* Early C code */"
puts "typedef ... sqlite3_int64;"

# 2. 合并每个文件
foreach file $aIncluded {
  set fin [open $file r]
  set content [read $fin]
  close $fin

  # 移除注释和空行（可选）
  # 添加文件标识
  puts "/* Begin file $file */"

  # 输出内容
  puts -nonewline $content

  puts "/* End file $file */"
}

# 3. 添加尾部
puts "/* End of sqlite3.c */"
```

### 使用Amalgamation

**源码**: `Makefile.in:1000-1500`

```bash
# ========== 生成amalgamation ==========

# 方法1：使用Makefile
cd build
../configure
make sqlite3.c

# 方法2：使用工具
cd src
tclsh ../tool/mksqlite3c.tcl

# ========== 编译amalgamation ==========

# 直接编译
gcc -o sqlite3 sqlite3.c \
  -DSQLITE_THREADSAFE=1 \
  -DSQLITE_ENABLE_FTS5 \
  -lpthread -ldl

# 静态链接
gcc -o sqlite3 sqlite3.c \
  -DSQLITE_THREADSAFE=1 \
  -static
```

---

## 编译优化

### 编译器优化标志

**源码**: `configure.ac:100-500`

```bash
# ========== 基础优化 ==========

# O2优化
./configure CFLAGS="-O2"
make sqlite3

# O3优化（最大优化）
./configure CFLAGS="-O3"
make sqlite3

# ========== 架特定优化 ==========

# GCC/Clang优化
./configure CFLAGS="-O3 -march=native -mtune=native"
make sqlite3

# 优化说明：
# -O3: 最高优化级别
# -march=native: 生成本机代码
# -mtune=native: 针对本机CPU优化
# 注意：生成的二进制文件不可移植

# ========== 链接时优化 ==========

# LTO（链接时优化）
./configure CFLAGS="-O3 -flto"
make sqlite3

# 优点：
# - 跨文件优化
# - 死代码消除
# - 内联优化

# ========== 函数内联 ==========

# 强制内联小函数
./configure CFLAGS="-O3 \
  -DSQLITE_API_PROFILE \
  -DSQLITE_ENABLE_EXPLAIN_COMMENTS"

# ========== 去除调试信息 ==========

# 发布版本
./configure CFLAGS="-O3 \
  -DSQLITE_DEBUG \
  -DSQLITE_OMIT_LOAD_EXTENSION \
  -DNDEBUG

# 结果：更小的二进制文件
```

### CPU特定优化

```bash
# ========== x86/x64优化 ==========

# SSE2优化
./configure CFLAGS="-O3 -msse2"

# AVX2优化
./configure CFLAGS="-O3 -mavx2"

# AVX-512优化（Skylake+）
./configure CFLAGS="-O3 -mavx512vw"

# ========== ARM优化 ==========

# ARM NEON
./configure CFLAGS="-O3 -mfpu=neon"

# ARM64
./configure CFLAGS="-O3 -march=armv8-a"

# ========== 其他平台 ==========

# MIPS
./configure CFLAGS="-O3 -march=mips32"

# PowerPC
./configure CFLAGS="-O3 -mcpu=powerpc"
```

---

## 交叉编译

### Android交叉编译

**源码**: `Android.mk`, `configure`

```bash
# ========== Android NDK编译 ==========

# 设置NDK路径
export NDK=/path/to/android-ndk

# 设置工具链
export CC=$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android21-clang
export CXX=$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android21-clang++

# 配置
mkdir build-android
cd build-android

# 配置（禁用线程）
../configure \
  --host=aarch64-linux-android \
  --disable-shared \
  --enable-static \
  CFLAGS="-O3"

# 编译
make sqlite3

# ========== CMake配置 ==========

# CMakeLists.txt
cmake_minimum_required(VERSION 3.14)
project(sqlite3)

# 源文件
add_library(sqlite3 STATIC
  sqlite3.c
)

# 头文件
target_include_directories(sqlite3 PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

# 编译选项
target_compile_options(sqlite3 PRIVATE
  -fPIC
  -O3
)
```

### iOS交叉编译

```bash
# ========== iOS编译 ==========

# iPhoneOS (ARM64)
export SDK=/path/to/iPhoneOS.sdk
export CC=clang
export CFLAGS="-O3 -arch arm64"

../configure \
  --host=arm-apple-darwin \
  --disable-shared \
  --enable-static \
  CFLAGS="-O3"

# iOS Simulator (x86_64)
../configure \
  --host=x86_64-apple-darwin \
  --disable-shared \
  --enable-static \
  CFLAGS="-O3"
```

### Windows交叉编译

```bash
# ========== MinGW交叉编译 ==========

# Linux编译Windows版本
export CC=x86_64-w64-mingw32-gcc
export CFLAGS="-O3"

../configure \
  --host=x86_64-w64-mingw32 \
  --disable-shared \
  --enable-static \
  CFLAGS="-O3"

make sqlite3.exe

# ========== MSVC编译 ==========

# 使用Visual Studio命令行
cl /O2 /Oi /Oy /Gy- /MT /DSQLITE_ENABLE_FTS5=1 \
  sqlite3.c /link /out:sqlite3.exe
```

---

## 自定义构建

### 禁用组件

**源码**: `configure.ac:2000-2500`

```bash
# ========== 禁用不需要的功能 ==========

# 精简构建（嵌入式）
../configure \
  --disable-shared \
  --enable-static \
  --disable-tcl \
  --disable-readline \
  --disable-dynamic-extensions \
  CFLAGS="-Os" \
  CXXFLAGS="-Os"

# 只启用需要的功能
../configure \
  --disable-fts3 \
  --disable-fts4 \
  --enable-fts5 \
  --disable-rtree \
  --disable-geopoly \
  --disable-session \
  CFLAGS="-Os"

# ========== 启用扩展 ==========

# 所有扩展
../configure --enable-all

# 特定扩展
../configure \
  --enable-fts5 \
  --enable-rtree \
  --enable-session \
  --enable-stat4 \
  --enable-json1

# ========== 禁用调试 ==========

# 发布版本
../configure \
  --disable-debug \
  CFLAGS="-Os" \
  NDEBUG
```

### 自定义选项

**源码**: `config.h.in`, `sqliteInt.h`

```c
/*
** 自定义编译选项
**
** 源码：config.h.in:100-200
**
** 使用：
** ./configure CFLAGS="-D..."
**
*/

/* ========== 内存设置 ========== */

/* 页面大小 */
#define SQLITE_DEFAULT_PAGE_SIZE 4096

/* 缓存大小（字节） */
#define SQLITE_DEFAULT_CACHE_SIZE 2000

/* MMAP大小 */
#define SQLITE_TEMP_STORE 2

/* ========== 功能开关 ========== */

/* 启用FTS5 */
#define SQLITE_ENABLE_FTS5 1

/* 禁用线程安全 */
#define SQLITE_THREADSAFE 0

/* 启用覆盖索引优化 */
#define SQLITE_ENABLE_OVERWRITE性 1

/* ========== 性能调优 ========== */

/* 启用内存调试 */
/* #define SQLITE_MEMDEBUG */

/* 启用VDBE跟踪 */
/* #define SQLITE_VDBE_PROFILE */

/* 启用查询计划跟踪 */
/* #define SQLITE_DEBUG */
```

---

## 性能测试

### 编译时性能对比

**源码**: `test/speedtest.c`

```sql
-- ========== 性能测试套件 ==========

-- speedtest是SQLite自带的性能测试工具

-- 编译
gcc -O2 -I../src \
  ../src/shell.c \
  ../src/sqlite3.c \
  ../test/speedtest.c \
  -o speedtest \
  -lm -lpthread -ldl

-- ========== 运行测试 ==========

./speedtest test.db 1000

-- 输出示例：
-- Query: SELECT * FROM t1 WHERE rowid BETWEEN ? AND ?
-- 1000 iterations

-- 结果：
-- Time: 12.345 ms
-- Queries: 1000
-- Rows: 1000000

-- ========== 性能对比 ==========

| 编译选项 | 大小 | 性能 |
|----------|------|------|
| 默认 | 1.2MB | 100% |
| -O2 | 1.0MB | 110% |
| -O3 | 980KB | 115% |
| -Os | 850KB | 105% |
| -flto | 920KB | 125% |
| -march=native | 950KB | 130% |

-- 注意：实际结果因平台而异
```

### 基准测试

```bash
# ========== 使用speedtest ==========

# 创建测试数据库
./speedtest init test.db 100

# 运行测试
./speedtest test.db 1000

# 自定义测试
./speedtest test.db 1000 \
  --query "SELECT * FROM t1 WHERE rowid BETWEEN ? AND ?" \
  --count 100

# ========== 常见优化测试 ==========

# 1. 无锁读取
PRAGMA read_uncommitted = true;

# 2. 同步设置
PRAGMA synchronous = OFF;    -- 最快（可能损坏）
PRAGMA synchronous = NORMAL;  -- 默认
PRAGMA synchronous = FULL;    -- 最安全

# 3. 缓存大小
PRAGMA cache_size = -2000;  -- 2MB
```

---

## 总结

### 构建系统总结

| 阶段 | 工具 | 输出 |
|------|------|------|
| 配置 | autoconf | Makefile |
| 解析 | Lemon | parse.c |
| 生成 | mkopcodh.tcl | opcodes.h/c |
| 合并 | mksqlite3c.tcl | sqlite3.c |
| 编译 | gcc/clang | sqlite3 |

### 编译优化建议

| 场景 | 推荐选项 |
|------|----------|
| 开发 | `-O0 -g3` |
| 发布 | `-O3 -DNDEBUG` |
| 嵌入式 | `-Os -static` |
| 最大性能 | `-O3 -march=native -flto` |

### 交叉编译

| 目标平台 | 配置示例 |
|----------|----------|
| Android | `--host=aarch64-linux-android` |
| iOS | `--host=arm-apple-darwin` |
| Windows | `--host=x86_64-w64-mingw32` |

---

**相关阅读**:
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)
- [内存管理与缓存优化完全指南](./内存管理与缓存优化完全指南.md)
- [实战性能调优案例集](./实战性能调优案例集.md)

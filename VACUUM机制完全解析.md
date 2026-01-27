# VACUUM机制完全解析

> 🧹 SQLite数据库压缩与碎片整理完全指南

---

## 📖 目录

- [VACUUM概述](#vacuum概述)
- [VACUUM实现原理](#vacuum实现原理)
- [Auto-Vacuum模式](#auto-vacuum模式)
- [增量Vacuum](#增量vacuum)
- [VACUUM优化技巧](#vacuum优化技巧)

---

## VACUUM概述

### 什么是VACUUM

**源码**: `src/vacuum.c`, `src/build.c`

```
┌─────────────────────────────────────────────────────────┐
│  SQLite数据库碎片问题                                   │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  碎片来源：                                              │
│  1. 删除数据（DELETE）                                   │
│     - 页面产生空闲空间                                   │
│     - 页面标记为可重用                                   │
│                                                          │
│  2. 更新数据（UPDATE）                                   │
│     - 旧数据删除                                         │
│     - 新数据可能导致页分裂                               │
│                                                          │
│  3. 删除表/DROP TABLE                                    │
│     - 整棵B-tree删除                                     │
│     - 空闲页面加入freelist                               │
│                                                          │
│  影响：                                                  │
│  - 文件大小不释放（数据库文件持续增长）                  │
│  - 查询性能下降（扫描更多页面）                          │
│  - 缓存效率降低                                          │
│                                                          │
│  解决方案：VACUUM                                        │
│  - 重建数据库                                           │
│  - 整理碎片                                             │
│  - 释放空闲空间                                         │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### VACUUM命令

**源码**: `src/vacuum.c:100-200`

```sql
-- ========== 基础VACUUM ==========

-- 压缩当前数据库
VACUUM;

-- 压缩指定数据库
VACUUM database_name;

-- 压缩到指定文件
VACUUM INTO '/path/to/new.db';

-- ========== VACUUM与事务 ==========

-- VACUUM不能在事务中使用
BEGIN;  -- 错误！
VACUUM; -- 错误：cannot VACUUM from within a transaction
COMMIT;

-- ========== 增量VACUUM（需要auto_vacuum） ==========

-- 释放部分空闲页面
PRAGMA incremental_vacuum(0);   -- 释放所有空闲页面
PRAGMA incremental_vacuum(100);  -- 释放100个页面

-- ========== 查看vacuum状态 ==========

-- 检查auto_vacuum设置
PRAGMA auto_vacuum;  -- 0=禁用, 1=FULL, 2=INCREMENTAL

-- 查看页面计数
PRAGMA page_count;

-- 查看空闲页面
PRAGMA freelist_count;
```

---

## VACUUM实现原理

### VACUUM执行流程

**源码**: `src/vacuum.c:500-1500`

```c
/*
** VACUUM实现
**
** 源码：src/vacuum.c:600-1400
**
** 流程：
** 1. 创建临时数据库
** 2. 逐个表复制数据
** 3. 重建索引
** 4. 替换原数据库
*/
int sqlite3RunVacuum(
  char **pzErrMsg,        // 错误消息
  sqlite3 *db,            // 数据库连接
  int iDb,                // 数据库索引
  const char *zOut        // 输出文件（可选）
){
  int rc = SQLITE_OK;
  int i;
  char *zSql = 0;

  /* ========== 阶段1：准备工作 ========== */

  /* 检查是否在事务中 */
  if( db->nDb>0 && sqlite3BtreeIsInTrans(db->aDb[0].pBt) ){
    *pzErrMsg = sqlite3MPrintf(db, "cannot VACUUM from within a transaction");
    return SQLITE_ERROR;
  }

  /* 检查是否有活跃语句 */
  if( db->activeVdbeCnt>0 ){
    *pzErrMsg = sqlite3MPrintf(db, "cannot VACUUM - there are active statements");
    return SQLITE_ERROR;
  }

  /* ========== 阶段2：创建临时数据库 ========== */

  /* 生成临时文件名 */
  const char *zTemp;
  if( zOut ){
    zTemp = zOut;  /* VACUUM INTO */
  }else{
    zTemp = "vacuum_db:-";
  }

  /* 附加临时数据库 */
  rc = sqlite3BtreeFactory(db, zTemp, 0, SQLITE_OPEN_READWRITE |
                           SQLITE_OPEN_CREATE | SQLITE_OPEN_TEMP_DB,
                           &pTemp);
  if( rc!=SQLITE_OK ) return rc;

  /* ========== 阶段3：设置页面大小 ========== */

  /* 获取原数据库页面大小 */
  int pageSize = sqlite3BtreeGetPageSize(db->aDb[iDb].pBt);

  /* 设置临时数据库页面大小 */
  rc = sqlite3BtreeSetPageSize(pTemp, pageSize, -1, 0);
  if( rc!=SQLITE_OK ) goto end_of_vacuum;

  /* ========== 阶段4：复制Schema ========== */

  /* 读取原数据库Schema */
  rc = sqlite3BtreeBeginTrans(pTemp, 1);
  if( rc!=SQLITE_OK ) goto end_of_vacuum;

  /* 复制所有表结构 */
  zSql = "SELECT sql FROM sqlite_master WHERE sql IS NOT NULL";
  rc = sqlite3_prepare(db, zSql, -1, &pStmt, 0);
  if( rc!=SQLITE_OK ) goto end_of_vacuum;

  while( sqlite3_step(pStmt)==SQLITE_ROW ){
    const char *zCreateTable = (const char*)sqlite3_column_text(pStmt, 0);

    /* 在临时数据库创建表 */
    rc = sqlite3Exec(db, zCreateTable);
    if( rc!=SQLITE_OK ) goto end_of_vacuum;
  }

  sqlite3Finalize(pStmt);

  /* ========== 阶段5：复制数据 ========== */

  /* 遍历所有表 */
  zSql = "SELECT name FROM sqlite_master WHERE type='table'";
  rc = sqlite3_prepare(db, zSql, -1, &pStmt, 0);
  if( rc!=SQLITE_OK ) goto end_of_vacuum;

  while( sqlite3_step(pStmt)==SQLITE_ROW ){
    const char *zTableName = (const char*)sqlite3_column_text(pStmt, 0);

    /* 构建INSERT INTO ... SELECT * FROM ... */
    char *zCopySql = sqlite3MPrintf(db,
      "INSERT INTO vacuum_db.%Q SELECT * FROM %Q",
      zTableName, zTableName);

    /* 执行复制 */
    rc = sqlite3Exec(db, zCopySql);
    sqlite3_free(zCopySql);

    if( rc!=SQLITE_OK ) goto end_of_vacuum;
  }

  sqlite3Finalize(pStmt);

  /* ========== 阶段6：重建索引 ========== */

  /* 索引在复制Schema时已创建 */
  /* 现在需要填充索引数据 */
  /* （SQLite自动处理） */

  /* ========== 阶段7：替换原数据库 ========== */

  if( zOut==0 ){
    /* 不是VACUUM INTO，需要替换原文件 */

    /* 提交所有更改 */
    rc = sqlite3BtreeCommit(pTemp);
    if( rc!=SQLITE_OK ) goto end_of_vacuum;

    /* 关闭两个数据库 */
    sqlite3BtreeClose(db->aDb[iDb].pBt);
    sqlite3BtreeClose(pTemp);

    /* 删除原文件，重命名临时文件 */
    /* （OS层处理） */

    /* 重新打开数据库 */
    rc = sqlite3BtreeFactory(db, db->aDb[iDb].zName, 0,
                             SQLITE_OPEN_READWRITE, &db->aDb[iDb].pBt);
  }else{
    /* VACUUM INTO，保持原数据库 */
    rc = sqlite3BtreeCommit(pTemp);
  }

end_of_vacuum:
  /* 清理 */
  if( pStmt ) sqlite3Finalize(pStmt);
  if( zSql ) sqlite3_free(zSql);

  return rc;
}
```

### VACUUM INTO实现

**源码**: `src/vacuum.c:1500-2000`

```sql
-- ========== VACUUM INTO ==========

-- 用途：将数据库复制到新文件

-- 示例1：备份到压缩数据库
VACUUM INTO '/backup/compact.db';

-- 示例2：创建只读副本
VACUUM INTO '/readonly/copy.db';

-- 示例3：更改页面大小
PRAGMA page_size = 4096;
VACUUM INTO '/new/page_size.db';

-- ========== 应用场景 ==========

-- 1. 数据库备份
-- 压缩的同时创建干净副本

-- 2. 迁移数据
-- 导出到新位置，原数据库保持不变

-- 3. 更改页面大小
-- 先设置新页面大小，再VACUUM INTO

-- 4. 清理损坏
-- 跳过损坏页面，创建可用副本
```

---

## Auto-Vacuum模式

### Auto-Vacuum概述

**源码**: `src/vacuum.c:2000-3000`

```
┌─────────────────────────────────────────────────────────┐
│  Auto-Vacuum模式对比                                    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  NONE (0) - 默认模式                                     │
│  - 空闲页面留在freelist                                │
│  - 文件大小不自动缩小                                   │
│  - 需要手动VACUUM                                       │
│  - 性能最好                                             │
│                                                          │
│  FULL (1) - 完全自动vacuum                              │
│  - 每次事务后自动移动页面                               │
│  - 文件大小自动缩小                                     │
│  - 性能影响较大                                         │
│  - 适合频繁删除的场景                                   │
│                                                          │
│  INCREMENTAL (2) - 增量vacuum                           │
│  - 空闲页面跟踪                                         │
│  - 手动控制释放                                         │
│  - 性能影响较小                                         │
│  - 灵活性最高                                           │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Auto-Vacuum实现

**源码**: `src/btree.c:5000-6000`

```c
/*
** Auto-Vacuum页面移动
**
** 源码：src/btree.c:5100-5800
**
** 当删除页面时，自动移动最后一页到删除位置
*/
static int autoVacuumMovePage(
  Btree *pBt,              // B-tree
  Pgno iTrunk,             // 要删除的页面
  Pgno iLast               // 数据库最后一页
){
  int rc;
  MemPage *pLast;          // 最后一页
  MemPage *pTrunk;         // 要删除的页

  /* ========== 读取最后一页 ========== */
  rc = getAndInitPage(pBt, iLast, &pLast);
  if( rc!=SQLITE_OK ) return rc;

  /* ========== 读取目标页 ========== */
  rc = getAndInitPage(pBt, iTrunk, &pTrunk);
  if( rc!=SQLITE_OK ){
    releasePage(pLast);
    return rc;
  }

  /* ========== 复制数据 ========== */
  /* 复制页面内容 */
  memcpy(pTrunk->aData, pLast->aData, pBt->pageSize);

  /* ========== 更新指针 ========== */
  /* 遍历所有B-tree，更新指向iLast的指针 */
  rc = relocatePage(pBt, pLast, iTrunk);

  /* ========== 释放最后一页 ========== */
  rc = sqlite3PagerWrite(pLast->pDbPage);
  if( rc==SQLITE_OK ){
    /* 标记为空闲 */
    sqlite3PagerDontWrite(pLast->pDbPage);
  }

  releasePage(pLast);
  releasePage(pTrunk);

  return rc;
}

/*
** 页面重定位
**
** 源码：src/btree.c:5800-6500
**
** 更新所有指向旧页面的指针
*/
static int relocatePage(
  Btree *pBt,
  MemPage *pPage,          // 页面
  Pgno iNew                // 新页号
){
  int rc = SQLITE_OK;
  int i;

  /* ========== 更新父节点指针 ========== */

  /* 遍历所有B-tree */
  for(i=0; i<pBt->nPage; i++){
    MemPage *pParent;
    Pgno iParent = i + 1;

    rc = getAndInitPage(pBt, iParent, &pParent);
    if( rc!=SQLITE_OK ) continue;

    /* 检查是否为叶子节点 */
    if( pParent->leaf ){
      /* 遍历所有cell */
      int nCell;
      Cell *aCell = pParent->aCell;
      nCell = pParent->nCell;

      for(int j=0; j<nCell; j++){
        /* 检查子页面指针 */
        Pgno iChild = getChildPage(aCell[j]);

        if( iChild==pPage->pgno ){
          /* 更新指针 */
          setChildPage(aCell[j], iNew);
        }
      }
    }

    releasePage(pParent);
  }

  /* ========== 更新指针映射表 ========== */

  /* auto-vacuum使用ptrmap跟踪页面关系 */
  rc = ptrmapPut(pBt, iNew, PTRMAP_BTREE, pPage->pgno);

  return rc;
}

/*
** 指针映射表（PtrMap）
**
** 源码：src/btree.c:6500-7000
**
** ptrmap结构：
** - 页面1（root page）：ptrmap根
** - 页面2+：ptrmap数据
**
** 映射类型：
** - PTRMAP_BTREE: B-tree页面
** - PTRMAP_OVERFLOW1: 第一个overflow页面
** - PTRMAP_OVERFLOW2: 后续overflow页面
** - PTRMAP_ROOTPAGE: 根页面
*/
#define PTRMAP_BTREE       1
#define PTRMAP_OVERFLOW1   2
#define PTRMAP_OVERFLOW2   3
#define PTRMAP_ROOTPAGE    5

static int ptrmapPut(
  Btree *pBt,
  Pgno iKey,              // 页号
  u8 eType,               // 类型
  Pgno iParent            // 父页号
){
  /* 计算ptrmap位置 */
  Pgno iPtrMap = (iKey - 1) / 5 + 2;

  /* 读取ptrmap页面 */
  MemPage *pPtrMap;
  int rc = getAndInitPage(pBt, iPtrMap, &pPtrMap);
  if( rc!=SQLITE_OK ) return rc;

  /* 计算偏移 */
  int iOffset = ((iKey - 1) % 5) * 5;

  /* 写入映射 */
  pPtrMap->aData[iOffset] = eType;
  put4byte(&pPtrMap->aData[iOffset+1], iParent);

  releasePage(pPtrMap);

  return SQLITE_OK;
}
```

### 设置Auto-Vacuum

**源码**: `src/pragma.c:1000-1500`

```sql
-- ========== 设置auto_vacuum ==========

-- 方法1：创建数据库时设置
PRAGMA auto_vacuum = FULL;        -- 完全自动
PRAGMA auto_vacuum = INCREMENTAL; -- 增量模式
PRAGMA auto_vacuum = NONE;        -- 禁用（默认）

-- 然后创建数据库
CREATE TABLE ...;

-- 方法2：修改现有数据库
-- 注意：需要VACUUM才能生效
PRAGMA auto_vacuum = INCREMENTAL;
VACUUM;  -- 应用更改

-- ========== 使用INFORMATION_SCHEMA查看设置 ==========

-- 查看当前设置
PRAGMA auto_vacuum;

-- 查看freelist大小
PRAGMA freelist_count;

-- ========== 性能对比 ==========

-- 测试1：频繁删除
-- NONE模式：
-- - 文件大小：100MB
-- - 删除50%数据后：100MB（不变）
-- - VACUUM后：50MB

-- FULL模式：
-- - 文件大小：100MB
-- - 删除50%数据后：50MB（自动缩小）
-- - 但每次删除都慢

-- INCREMENTAL模式：
-- - 文件大小：100MB
-- - 删除50%数据后：100MB（不变）
-- - PRAGMA incremental_vacuum后：50MB
-- - 灵活控制
```

---

## 增量Vacuum

### 增量Vacuum原理

**源码**: `src/vacuum.c:3000-4000`

```
┌─────────────────────────────────────────────────────────┐
│  增量Vacuum工作流程                                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. 开启INCREMENTAL模式                                  │
│     PRAGMA auto_vacuum = INCREMENTAL;                   │
│     VACUUM;                                             │
│                                                          │
│  2. 数据库维护freelist                                   │
│     DELETE操作 → 页面加入freelist                      │
│     文件大小不变                                         │
│                                                          │
│  3. 手动触发vacuum                                       │
│     PRAGMA incremental_vacuum;                          │
│     ↓                                                   │
│     从freelist末尾移除页面                              │
│     缩小数据库文件                                       │
│                                                          │
│  4. 灵活控制                                            │
│     - 可指定释放页面数                                  │
│     - 可在空闲时执行                                    │
│     - 避免影响写入性能                                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 增量Vacuum实现

**源码**: `src/vacuum.c:3500-4200`

```c
/*
** 增量Vacuum
**
** 源码：src/vacuum.c:3600-4100
**
** PRAGMA incremental_vacuum(N)
*/
int sqlite3IncrementalVacuum(
  Btree *pBt,              // B-tree
  int nPage                // 要释放的页面数（0=全部）
){
  int rc = SQLITE_OK;
  Pgno nFin;               // 最终页面数

  /* ========== 检查auto_vacuum模式 ========== */
  if( pBt->autoVacuum!=2 ){
    /* 不是INCREMENTAL模式 */
    return SQLITE_ERROR;
  }

  /* ========== 获取当前freelist大小 ========== */
  Pgno nFree = 0;
  rc = sqlite3BtreeGetFreelistCount(pBt, &nFree);
  if( rc!=SQLITE_OK ) return rc;

  if( nFree==0 ){
    /* 没有空闲页面 */
    return SQLITE_OK;
  }

  /* ========== 计算要释放的页面 ========== */
  if( nPage<=0 || nPage>nFree ){
    nPage = nFree;  /* 释放所有 */
  }

  /* ========== 计算最终大小 ========== */
  Pgno nCurrent = pBt->nPage;
  nFin = nCurrent - nPage;

  /* ========== 开始事务 ========== */
  rc = sqlite3BtreeBeginTrans(pBt, 1);
  if( rc!=SQLITE_OK ) return rc;

  /* ========== 释放末尾页面 ========== */

  /* 从最后一页开始，向前释放 */
  Pgno iPage = nCurrent;

  while( iPage>nFin && nPage>0 ){
    iPage--;

    /* 检查是否为空闲页面 */
    if( isPageFree(pBt, iPage) ){
      /* 从freelist移除 */
      rc = removeFromFreelist(pBt, iPage);

      if( rc==SQLITE_OK ){
        /* 截断数据库 */
        rc = sqlite3PagerTruncate(pBt->pPager, iPage);
      }

      if( rc!=SQLITE_OK ) goto vacuum_abort;

      nPage--;
    }
  }

  /* ========== 提交事务 ========== */
  return sqlite3BtreeCommit(pBt);

vacuum_abort:
  sqlite3BtreeRollback(pBt);
  return rc;
}

/*
** 检查页面是否空闲
**
** 源码：src/btree.c:7000-7200
*/
static int isPageFree(
  Btree *pBt,
  Pgno iPage
){
  /* 检查freelist */
  Pgno iTrunk = pBt->pPage1->aData[32];

  while( iTrunk>0 ){
    MemPage *pTrunk;
    getAndInitPage(pBt, iTrunk, &pTrunk);

    /* 检查trunk页面 */
    int nFree = get4byte(&pTrunk->aData[4]);

    /* 检查是否有匹配的页号 */
    for(int i=0; i<nFree; i++){
      Pgno iFree = get4byte(&pTrunk->aData[8 + i*4]);
      if( iFree==iPage ){
        releasePage(pTrunk);
        return 1;  /* 找到，是空闲页面 */
      }
    }

    /* 检查下一个trunk */
    iTrunk = get4byte(&pTrunk->aData[0]);
    releasePage(pTrunk);
  }

  return 0;  /* 不是空闲页面 */
}
```

### 增量Vacuum使用

**源码**: `src/pragma.c:1500-2000`

```sql
-- ========== 增量Vacuum使用 ==========

-- 1. 启用INCREMENTAL模式
PRAGMA auto_vacuum = INCREMENTAL;
VACUUM;  -- 必须执行VACUUM才能生效

-- 2. 正常使用数据库
CREATE TABLE users(id INTEGER, name TEXT);
INSERT INTO users VALUES(1, 'Alice');
DELETE FROM users WHERE id = 1;  -- 页面加入freelist

-- 3. 查看空闲页面
PRAGMA freelist_count;  -- 返回空闲页面数

-- 4. 释放空闲页面
PRAGMA incremental_vacuum;  -- 释放所有空闲页面

-- 5. 释放部分页面
PRAGMA incremental_vacuum(100);  -- 只释放100个页面

-- ========== 定期维护脚本 ==========

-- 示例：每小时执行一次
-- 在应用空闲时执行
PRAGMA incremental_vacuum(50);  -- 每次释放50页

-- ========== 监控脚本 ==========

-- 查看数据库大小
SELECT
  page_count * page_size as database_size,
  freelist_count * page_size as free_space
FROM pragma_page_count(), pragma_page_size();

-- ========== 自动化脚本 ==========

-- Python示例
import sqlite3
import time

def auto_vacuum(db_path):
  conn = sqlite3.connect(db_path)
  cursor = conn.cursor()

  # 获取空闲页面
  cursor.execute("PRAGMA freelist_count")
  free_pages = cursor.fetchone()[0]

  if free_pages > 100:
    # 释放100页
    cursor.execute(f"PRAGMA incremental_vacuum(100)")
    conn.commit()
    print(f"Released 100 pages, {free_pages-100} remaining")

  conn.close()

# 每小时执行
while True:
  auto_vacuum("test.db")
  time.sleep(3600)
```

---

## VACUUM优化技巧

### 优化VACUUM性能

**源码**: `src/vacuum.c:100-500`

```sql
-- ========== VACUUM优化技巧 ==========

-- 1. 在VACUUM前设置更大的缓存
PRAGMA cache_size = -10000;  -- 10MB缓存
VACUUM;
PRAGMA cache_size = -2000;   -- 恢复默认

-- 2. 禁用同步（仅用于单用户数据库）
PRAGMA synchronous = OFF;
VACUUM;
PRAGMA synchronous = NORMAL;

-- 3. 使用VACUUM INTO并行备份
-- 主数据库可以继续使用
VACUUM INTO '/backup/backup.db';

-- 4. 分批处理大型数据库
-- 对于非常大的数据库，考虑分表
-- 分别VACUUM每个表
DROP TABLE old_table_2020;
PRAGMA incremental_vacuum(1000);

-- 5. 使用内存模式加速
-- 附加内存数据库
ATTACH ':memory:' AS vacuum_mem;
-- 在内存中处理
DETACH vacuum_mem;
```

### 减少碎片产生

**源码**: `src/vdbe.c:10000-11000`

```sql
-- ========== 减少碎片技巧 ==========

-- 1. 使用合适的页面大小
PRAGMA page_size = 4096;  -- 较大页面减少碎片
VACUUM;

-- 2. 批量插入而非逐条插入
-- 不好（产生碎片）
INSERT INTO users VALUES(1, 'Alice');
INSERT INTO users VALUES(2, 'Bob');

-- 好（减少碎片）
INSERT INTO users VALUES
  (1, 'Alice'),
  (2, 'Bob');

-- 3. 预分配空间
-- 创建表后立即插入预计数据量
-- 然后VACUUM
CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT);
INSERT INTO users SELECT * FROM large_dataset;
VACUUM;  -- 整理后变成紧凑数据库

-- 4. 使用WAL模式
PRAGMA journal_mode = WAL;
-- WAL模式下checkpoint更高效
PRAGMA wal_autocheckpoint = 1000;

-- 5. 定期维护
-- 每周执行一次增量vacuum
PRAGMA incremental_vacuum;
```

### 监控数据库大小

**源码**: `src/pragma.c:2000-3000`

```sql
-- ========== 监控查询 ==========

-- 1. 查看数据库大小
SELECT
  page_count * page_size as size_bytes,
  (page_count * page_size) / 1024.0 / 1024.0 as size_mb
FROM pragma_page_count(), pragma_page_size();

-- 2. 查看表大小
SELECT
  name,
  pgsize,
  (pgsize * 1.0) / 1024 as size_kb
FROM dbstat
ORDER BY pgsize DESC;

-- 3. 查看碎片率
SELECT
  (SELECT count(*) FROM freelist) as free_pages,
  (SELECT count(*) FROM dbstat) as used_pages,
  CAST(free_pages AS REAL) / (free_pages + used_pages) as fragmentation_ratio;

-- 4. 查看每个表的大小
SELECT
  name,
  sum(pgsize) as total_size
FROM dbstat
GROUP BY name
ORDER BY total_size DESC;

-- ========== 监控脚本 ==========

-- Python监控脚本
import sqlite3
import time

def monitor_db(db_path):
  conn = sqlite3.connect(db_path)
  cursor = conn.cursor()

  # 获取大小
  cursor.execute("SELECT page_count, page_size FROM pragma_page_count(), pragma_page_size()")
  page_count, page_size = cursor.fetchone()

  size_mb = (page_count * page_size) / 1024.0 / 1024.0

  # 获取空闲页面
  cursor.execute("PRAGMA freelist_count")
  free_pages = cursor.fetchone()[0]

  free_mb = (free_pages * page_size) / 1024.0 / 1024.0

  print(f"Database: {size_mb:.2f} MB")
  print(f"Free space: {free_mb:.2f} MB ({free_pages} pages)")

  # 如果碎片超过10%，建议vacuum
  fragmentation = free_mb / size_mb
  if fragmentation > 0.1:
    print("WARNING: High fragmentation, consider VACUUM")

  conn.close()

# 每天监控
while True:
  monitor_db("test.db")
  time.sleep(86400)
```

### 最佳实践

```sql
-- ========== VACUUM最佳实践 ==========

-- 1. 生产环境
-- 使用INCREMENTAL模式
PRAGMA auto_vacuum = INCREMENTAL;
VACUUM;

-- 在维护窗口执行vacuum
PRAGMA incremental_vacuum;

-- 2. 开发环境
-- 使用NONE模式（默认）
-- 定期手动VACUUM
VACUUM;

-- 3. 嵌入式设备
-- 使用NONE模式
-- 减少写入次数
-- 定期full vacuum
VACUUM;

-- 4. 高频删除场景
-- 使用FULL模式
PRAGMA auto_vacuum = FULL;
-- 自动收缩，但牺牲性能

-- 5. 备份场景
-- 使用VACUUM INTO
VACUUM INTO '/backup/clean.db';
-- 保持原数据库不变

-- ========== 维护计划 ==========

-- 每日：增量vacuum
PRAGMA incremental_vacuum(100);

-- 每周：检查碎片
SELECT (CAST(freelist_count AS REAL) / page_count) as frag_ratio;

-- 每月：full vacuum（如果需要）
VACUUM;

-- 每季度：VACUUM INTO备份
VACUUM INTO '/backup/quarterly.db';
```

---

## 总结

### VACUUM方法对比

| 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| VACUUM | 完全重建，最彻底 | 需要2倍空间，锁表 | 定期维护 |
| VACUUM INTO | 创建副本，不影响原库 | 需要2倍空间 | 备份、迁移 |
| Auto-Vacuum FULL | 自动收缩 | 性能影响大 | 频繁删除 |
| Auto-Vacuum INCREMENTAL | 灵活控制 | 需要手动触发 | 生产环境 |

### 性能影响

| 操作 | NONE模式 | FULL模式 | INCREMENTAL模式 |
|------|----------|----------|-----------------|
| DELETE | 最快 | 慢 | 稍慢 |
| INSERT | 最快 | 慢 | 稍慢 |
| 文件大小 | 增长不缩小 | 自动缩小 | 手动控制 |
| VACUUM时间 | 长 | 不需要 | 短 |

### 推荐配置

| 场景 | 推荐模式 | 维护策略 |
|------|----------|----------|
| Web应用 | INCREMENTAL | 每周增量vacuum |
| 嵌入式 | NONE | 每月full vacuum |
| 桌面应用 | FULL | 无需维护 |
| 数据仓库 | NONE | 定期VACUUM INTO |

---

**相关阅读**:
- [B-tree平衡与分裂算法详解](./B-tree平衡与分裂算法详解.md)
- [WAL检查点与崩溃恢复完全解析](./WAL检查点与崩溃恢复完全解析.md)
- [SQLite性能优化深度解析](./SQLite性能优化深度解析.md)
- [实战性能调优案例集](./实战性能调优案例集.md)

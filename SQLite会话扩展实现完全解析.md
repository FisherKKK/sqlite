# SQLite会话扩展实现完全解析

> 深入理解SQLite Session Extension的变更跟踪、数据同步和冲突检测机制

---

## 目录

1. [会话扩展概述](#会话扩展概述)
2. [会话数据结构](#会话数据结构)
3. [变更跟踪机制](#变更跟踪机制)
4. [补丁生成与应用](#补丁生成与应用)
5. [冲突检测与解决](#冲突检测与解决)
6. [增量备份](#增量备份)
7. [数据同步](#数据同步)
8. [源码位置参考](#源码位置参考)

---

## 会话扩展概述

### 什么是Session扩展

Session扩展是SQLite的一个扩展模块，用于跟踪数据库表的变更（INSERT、UPDATE、DELETE），并生成可用于同步到其他数据库的"补丁"（patch）。

```
┌──────────────────────────────────────────────────────────────┐
│                  Session扩展应用场景                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. 数据库同步                                               │
│     └─ 在多个设备间同步数据                                   │
│                                                              │
│  2. 变更审计                                                 │
│     └─ 记录谁在何时修改了什么数据                              │
│                                                              │
│  3. 增量备份                                                 │
│     └─ 只备份变更的数据                                       │
│                                                              │
│  4. 离线编辑合并                                             │
│     └─ 合并离线修改到主数据库                                 │
│                                                              │
│  5. 数据复制                                                 │
│     └─ 将主库的变更复制到副本                                  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Session扩展编译

**源码位置：ext/session/**

```bash
# 编译带Session扩展的SQLite
gcc -DSQLITE_ENABLE_SESSION \
    -DSQLITE_ENABLE_PREUPDATE_HOOK \
    shell.c sqlite3.c ext/session/sqlite3session.c \
    -o sqlite3

# 或使用Autoconf
./configure --enable-session
make
```

### Session扩展API

```c
/*
** Session扩展API
** 源码位置: ext/session/sqlite3session.h
*/

/* 创建会话对象 */
int sqlite3session_create(
    sqlite3 *db,
    const char *zDb,
    sqlite3_session **ppSession
);

/* 附加要跟踪的表 */
int sqlite3session_attach(
    sqlite3_session *pSession,
    const char *zTab
);

/* 设置变更过滤器 */
int sqlite3session_table_filter(
    sqlite3_session *pSession,
    int (*xFilter)(void *pCtx, const char *zTab),
    void *pCtx
);

/* 生成变更集（Changeset） */
int sqlite3session_changeset(
    sqlite3_session *pSession,
    int *pnChangeset,
    void **ppChangeset
);

/* 应用变更集 */
int sqlite3changeset_apply(
    sqlite3 *db,
    int nChangeset,
    void *pChangeset,
    int(*xConflict)(void *pCtx, int eConflict,
                     sqlite3_changeset_iter *p),
    void *pCtx
);
```

---

## 会话数据结构

### Session对象结构

**源码位置：ext/session/sqlite3session.c**

```c
/*
** Session对象结构
** 源码位置: ext/session/sqlite3session.c:100+
*/

/* 会话对象 */
typedef struct sqlite3_session sqlite3_session;
struct sqlite3_session {
    sqlite3 *db;               /* 数据库连接 */
    char *zDb;                 /* 数据库名称 */
    int rc;                    /* 错误代码 */
    sqlite3_session *pNext;    /* 下一个会话（链表） */
    void *pFilterCtx;          /* 过滤器上下文 */
    int (*xFilter)(void *pCtx, const char *zTab);  /* 过滤器函数 */
    SessionTable *pTable;      /* 跟踪的表列表 */
    int bEnableIndel;          /* 启用间接删除检测 */
};

/* 表跟踪对象 */
typedef struct SessionTable SessionTable;
struct SessionTable {
    char *zName;               /* 表名 */
    int nEntry;                /* 记录数 */
    SessionChange *pChange;    /* 变更记录列表 */
    SessionTable *pNext;       /* 下一个表 */
    int bStat1;                /* 是否有sqlite_stat1 */
};

/* 变更记录 */
typedef struct SessionChange SessionChange;
struct SessionChange {
    int op;                    /* 操作类型: INSERT/UPDATE/DELETE */
    int bIndirect;             /* 间接变更 */
    int nRecord;               /* 记录大小 */
    u8 *aRecord;               /* 记录数据 */
    SessionChange *pNext;      /* 下一个变更 */
};

/* 变更集迭代器 */
typedef struct sqlite3_changeset_iter sqlite3_changeset_iter;
struct sqlite3_changeset_iter {
    const u8 *aChangeset;      /* 变更集数据 */
    int nChangeset;            /* 变更集大小 */
    int iNext;                 /* 下一个记录偏移 */
    int rc;                    /* 错误代码 */
    int op;                    /* 当前操作 */
    int bIndirect;             /* 间接标志 */
    u8 *aBuf;                  /* 缓冲区 */
};
```

### 变更集格式

```
┌──────────────────────────────────────────────────────────────┐
│                    变更集(Changeset)格式                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  文件头 (8 bytes):                                           │
│  ┌──────────────────────────────────────────────────┐        │
│  │ 0x00 0x00 (格式标识)                             │        │
│  │ version (2 bytes, 当前0x0001)                    │        │
│  │ nTable (4 bytes, 表数量)                         │        │
│  └──────────────────────────────────────────────────┘        │
│                                                              │
│  表定义 (每个表):                                              │
│  ┌──────────────────────────────────────────────────┐        │
│  │ zName (变长, 表名)                                │        │
│  │ nCol (1 byte, 列数)                              │        │
│  │ aPK[] (nCol bits, PK列掩码)                      │        │
│  └──────────────────────────────────────────────────┘        │
│                                                              │
│  变更记录 (每个变更):                                          │
│  ┌──────────────────────────────────────────────────┐        │
│  │ op (1 byte, 操作类型)                            │        │
│  │ bIndirect (1 bit, 间接标志)                       │        │
│  │ nCol (1 byte, 列数)                              │        │
│  │ aOld[] (旧值, 可变长)                             │        │
│  │ aNew[] (新值, 可变长)                             │        │
│  └──────────────────────────────────────────────────┘        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 变更跟踪机制

### Pre-update Hook

**源码位置：ext/session/sqlite3session.c:500+**

```c
/*
** Pre-update Hook机制
** 源码位置: ext/session/sqlite3session.c:500+
*/

/* 注册pre-update hook */
static int sessionPreupdateHooks(
    sqlite3_session *pSession
){
    sqlite3 *db = pSession->db;

    /* 注册pre-update hook */
    sqlite3_preupdate_hook(db, sessionPreupdate, (void *)pSession);

    /* 注册rollback hook（清理会话） */
    sqlite3_rollback_hook(db, sessionRollback, (void *)pSession);

    return SQLITE_OK;
}

/*
** Pre-update回调函数
** 在每个INSERT/UPDATE/DELETE之前调用
*/
static void sessionPreupdate(
    void *pCtx,
    sqlite3 *db,
    int op,
    const char *zDb,
    const char *zName,
    sqlite3_int64 iKey1,
    sqlite3_int64 iKey2
){
    sqlite3_session *pSession = (sqlite3_session *)pCtx;
    SessionTable *pTab;
    int rc;

    /* 查找跟踪的表 */
    for(pTab=pSession->pTable; pTab; pTab=pTab->pNext){
        if( strcmp(pTab->zName, zName)==0 ) break;
    }

    /* 表未跟踪 */
    if( pTab==0 ) return;

    /* 根据操作类型记录变更 */
    switch( op ){
        case SQLITE_INSERT:
            rc = sessionInsert(pSession, pTab);
            break;

        case SQLITE_UPDATE:
            rc = sessionUpdate(pSession, pTab);
            break;

        case SQLITE_DELETE:
            rc = sessionDelete(pSession, pTab);
            break;
    }
}

/*
** 记录INSERT操作
*/
static int sessionInsert(
    sqlite3_session *pSession,
    SessionTable *pTab
){
    SessionChange *pChange;
    int nByte;
    u8 *aRec;
    int i;

    /* 读取新值 */
    nByte = 0;
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pNew;
        sqlite3_preupdate_new(pSession->db, i, &pNew);
        nByte += sessionSerialLen(pNew);
    }

    /* 分配变更记录 */
    pChange = (SessionChange *)sqlite3_malloc(sizeof(SessionChange) + nByte);
    pChange->op = SQLITE_INSERT;
    pChange->bIndirect = sqlite3_preupdate_indirect(pSession->db);
    pChange->aRecord = (u8 *)&pChange[1];

    /* 序列化新值 */
    aRec = pChange->aRecord;
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pNew;
        sqlite3_preupdate_new(pSession->db, i, &pNew);
        sessionSerialize(&aRec, pNew);
    }
    pChange->nRecord = aRec - pChange->aRecord;

    /* 添加到变更列表 */
    pChange->pNext = pTab->pChange;
    pTab->pChange = pChange;
    pTab->nEntry++;

    return SQLITE_OK;
}

/*
** 记录UPDATE操作
*/
static int sessionUpdate(
    sqlite3_session *pSession,
    SessionTable *pTab
){
    SessionChange *pChange;
    int nByte;
    u8 *aRec;
    int i;

    /* 分配变更记录 */
    nByte = 0;

    /* 计算旧值大小 */
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pOld;
        sqlite3_preupdate_old(pSession->db, i, &pOld);
        nByte += sessionSerialLen(pOld);
    }

    /* 计算新值大小 */
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pNew;
        sqlite3_preupdate_new(pSession->db, i, &pNew);
        nByte += sessionSerialLen(pNew);
    }

    pChange = (SessionChange *)sqlite3_malloc(sizeof(SessionChange) + nByte);
    pChange->op = SQLITE_UPDATE;
    pChange->bIndirect = sqlite3_preupdate_indirect(pSession->db);
    pChange->aRecord = (u8 *)&pChange[1];

    /* 序列化旧值和新值 */
    aRec = pChange->aRecord;
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pOld;
        sqlite3_preupdate_old(pSession->db, i, &pOld);
        sessionSerialize(&aRec, pOld);
    }
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pNew;
        sqlite3_preupdate_new(pSession->db, i, &pNew);
        sessionSerialize(&aRec, pNew);
    }
    pChange->nRecord = aRec - pChange->aRecord;

    /* 添加到变更列表 */
    pChange->pNext = pTab->pChange;
    pTab->pChange = pChange;
    pTab->nEntry++;

    return SQLITE_OK;
}

/*
** 记录DELETE操作
*/
static int sessionDelete(
    sqlite3_session *pSession,
    SessionTable *pTab
){
    SessionChange *pChange;
    int nByte;
    u8 *aRec;
    int i;

    /* 计算旧值大小 */
    nByte = 0;
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pOld;
        sqlite3_preupdate_old(pSession->db, i, &pOld);
        nByte += sessionSerialLen(pOld);
    }

    /* 分配变更记录 */
    pChange = (SessionChange *)sqlite3_malloc(sizeof(SessionChange) + nByte);
    pChange->op = SQLITE_DELETE;
    pChange->bIndirect = sqlite3_preupdate_indirect(pSession->db);
    pChange->aRecord = (u8 *)&pChange[1];

    /* 序列化旧值 */
    aRec = pChange->aRecord;
    for(i=0; i<pTab->nCol; i++){
        sqlite3_value *pOld;
        sqlite3_preupdate_old(pSession->db, i, &pOld);
        sessionSerialize(&aRec, pOld);
    }
    pChange->nRecord = aRec - pChange->aRecord;

    /* 添加到变更列表 */
    pChange->pNext = pTab->pChange;
    pTab->pChange = pChange;
    pTab->nEntry++;

    return SQLITE_OK;
}
```

### 值序列化

**源码位置：ext/session/sqlite3session.c:800+**

```c
/*
** 值序列化（SQLite内部格式）
** 源码位置: ext/session/sqlite3session.c:800+
*/

/* 获取值的序列化长度 */
static int sessionSerialLen(sqlite3_value *pVal){
    int eType = sqlite3_value_type(pVal);

    if( eType==SQLITE_NULL ){
        return 0;
    } else if( eType==SQLITE_INTEGER || eType==SQLITE_FLOAT ){
        return 8;
    } else if( eType==SQLITE_TEXT ){
        return sqlite3_value_bytes(pVal) + 2;
    } else if( eType==SQLITE_BLOB ){
        return sqlite3_value_bytes(pVal) + 2;
    }

    return 0;
}

/* 序列化值 */
static void sessionSerialize(u8 **pp, sqlite3_value *pVal){
    int eType = sqlite3_value_type(pVal);

    if( eType==SQLITE_NULL ){
        /* NULL: 0字节 */
    } else if( eType==SQLITE_INTEGER ){
        /* 整数: 类型(1) + 值(8) */
        (*pp)[0] = 0x01;
        sqlite3_int64 v = sqlite3_value_int64(pVal);
        memcpy(&(*pp)[1], &v, 8);
        *pp += 9;
    } else if( eType==SQLITE_FLOAT ){
        /* 浮点数: 类型(2) + 值(8) */
        (*pp)[0] = 0x02;
        double v = sqlite3_value_double(pVal);
        memcpy(&(*pp)[1], &v, 8);
        *pp += 9;
    } else if( eType==SQLITE_TEXT ){
        /* 文本: 类型(3) + 长度(变长) + 内容 */
        int n = sqlite3_value_bytes(pVal);
        const char *z = (const char *)sqlite3_value_text(pVal);
        (*pp)[0] = 0x03;
        (*pp)++;
        /* 变长整数编码长度 */
        (*pp) += sessionVarintPut(*pp, n);
        memcpy(*pp, z, n);
        *pp += n;
    } else if( eType==SQLITE_BLOB ){
        /* BLOB: 类型(4) + 长度(变长) + 内容 */
        int n = sqlite3_value_bytes(pVal);
        const void *z = sqlite3_value_blob(pVal);
        (*pp)[0] = 0x04;
        (*pp)++;
        /* 变长整数编码长度 */
        (*pp) += sessionVarintPut(*pp, n);
        memcpy(*pp, z, n);
        *pp += n;
    }
}

/* 变长整数编码 */
static int sessionVarintPut(u8 *p, int v){
    if( v<(1<<7) ){
        p[0] = v;
        return 1;
    } else if( v<(1<<14) ){
        p[0] = 0x80 | (v&0x7F);
        p[1] = v>>7;
        return 2;
    } else if( v<(1<<21) ){
        p[0] = 0x80 | (v&0x7F);
        p[1] = 0x80 | ((v>>7)&0x7F);
        p[2] = v>>14;
        return 3;
    }
    /* ... 更大值的编码 */
    return 0;
}
```

---

## 补丁生成与应用

### 生成变更集

**源码位置：ext/session/sqlite3session.c:1000+**

```c
/*
** 生成变更集
** 源码位置: ext/session/sqlite3session.c:1000+
*/
int sqlite3session_changeset(
    sqlite3_session *pSession,
    int *pnChangeset,
    void **ppChangeset
){
    SessionTable *pTab;
    SessionChange *pChange;
    int nChangeset = 0;
    u8 *pChangeset = 0;
    u8 *pOut;

    /* 计算变更集大小 */
    nChangeset += 8;  /* 文件头 */
    for(pTab=pSession->pTable; pTab; pTab=pTab->pNext){
        nChangeset += strlen(pTab->zName) + 1;  /* 表名 */
        nChangeset += 1;  /* 列数 */
        nChangeset += 4;  /* PK掩码 */

        for(pChange=pTab->pChange; pChange; pChange=pChange->pNext){
            nChangeset += 2;  /* 操作 + 标志 */
            nChangeset += pChange->nRecord;
        }
    }

    /* 分配变更集 */
    pChangeset = (u8 *)sqlite3_malloc(nChangeset);
    pOut = pChangeset;

    /* 写入文件头 */
    sessionPutFileHeader(pOut);
    pOut += 8;

    /* 写入每个表的变更 */
    for(pTab=pSession->pTable; pTab; pTab=pTab->pNext){
        /* 写入表定义 */
        pOut += sessionSerializeTable(pTab, pOut);

        /* 写入变更记录 */
        for(pChange=pTab->pChange; pChange; pChange=pChange->pNext){
            pOut += sessionSerializeChange(pTab, pChange, pOut);
        }
    }

    *pnChangeset = nChangeset;
    *ppChangeset = pChangeset;

    return SQLITE_OK;
}

/*
** 写入文件头
*/
static void sessionPutFileHeader(u8 *aBuf){
    aBuf[0] = 0x00;
    aBuf[1] = 0x00;
    aBuf[2] = 0x01;
    aBuf[3] = 0x00;
    /* 版本号 */
    aBuf[4] = 0x01;
    aBuf[5] = 0x00;
    /* 表数量占位 */
    aBuf[6] = 0x00;
    aBuf[7] = 0x00;
}
```

### 应用变更集

**源码位置：ext/session/sqlite3changeset.c**

```c
/*
** 应用变更集
** 源码位置: ext/session/sqlite3changeset.c:1000+
*/
int sqlite3changeset_apply(
    sqlite3 *db,
    int nChangeset,
    void *pChangeset,
    int(*xConflict)(void *, int, sqlite3_changeset_iter *),
    void *pCtx
){
    sqlite3_changeset_iter *pIter;
    int rc;

    /* 创建迭代器 */
    rc = sqlite3changeset_start(&pIter, nChangeset, pChangeset);
    if( rc!=SQLITE_OK ) return rc;

    /* 遍历变更 */
    while( SQLITE_ROW==(rc = sqlite3changeset_next(pIter)) ){
        const char *zTab;
        int nCol;
        int op;

        /* 获取变更信息 */
        sqlite3changeset_op(pIter, &zTab, &nCol, &op, 0);

        /* 应用变更 */
        rc = sessionApplyOne(db, pIter, op, xConflict, pCtx);
        if( rc!=SQLITE_OK ) break;
    }

    sqlite3changeset_finalize(pIter);
    return rc;
}

/*
** 应用单个变更
*/
static int sessionApplyOne(
    sqlite3 *db,
    sqlite3_changeset_iter *pIter,
    int op,
    int(*xConflict)(void *, int, sqlite3_changeset_iter *),
    void *pCtx
){
    const char *zTab;
    int nCol;
    int rc;

    /* 获取表名 */
    sqlite3changeset_table(pIter, &zTab);

    /* 根据操作类型应用 */
    switch( op ){
        case SQLITE_INSERT:
            rc = sessionApplyInsert(db, pIter, zTab);
            break;

        case SQLITE_UPDATE:
            rc = sessionApplyUpdate(db, pIter, zTab);
            break;

        case SQLITE_DELETE:
            rc = sessionApplyDelete(db, pIter, zTab);
            break;
    }

    /* 处理冲突 */
    if( rc==SQLITE_MISMATCH ){
        if( xConflict ){
            rc = xConflict(pCtx, SQLITE_CHANGESET_CONFLICT, pIter);
        }
    }

    return rc;
}

/*
** 应用INSERT变更
*/
static int sessionApplyInsert(
    sqlite3 *db,
    sqlite3_changeset_iter *pIter,
    const char *zTab
){
    sqlite3_stmt *pStmt = 0;
    int rc;
    int i;

    /* 准备INSERT语句 */
    rc = sqlite3_prepare_v2(db,
        sqlite3_mprintf("INSERT INTO main.%s VALUES(?", zTab),
        -1, &pStmt, 0);

    /* 绑定参数 */
    for(i=0; i<nCol; i++){
        sqlite3_value *pVal;
        sqlite3changeset_new(pIter, i, &pVal);
        sqlite3_bind_value(pStmt, i+1, pVal);
    }

    /* 执行INSERT */
    rc = sqlite3_step(pStmt);
    if( rc!=SQLITE_DONE ){
        rc = SQLITE_MISMATCH;  /* 冲突 */
    }

    sqlite3_finalize(pStmt);
    return rc;
}
```

---

## 冲突检测与解决

### 冲突类型

```
┌──────────────────────────────────────────────────────────────┐
│                    变更集应用冲突类型                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. SQLITE_CHANGESET_CONFLICT                                │
│     └─ 目标数据库中已存在相同PK的行                             │
│                                                              │
│  2. SQLITE_CHANGESET_NOTFOUND                                │
│     └─ 目标数据库中不存在要UPDATE/DELETE的行                   │
│                                                              │
│  3. SQLITE_CHANGESET_CONSTRAINT                              │
│     └─ 违反约束（UNIQUE, FOREIGN KEY等）                       │
│                                                              │
│  4. SQLITE_CHANGESET_FOREIGN_KEY                             │
│     └─ 违反外键约束                                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 冲突解决策略

```c
/*
** 冲突解决回调
*/
static int conflict_handler(
    void *pCtx,
    int eConflict,
    sqlite3_changeset_iter *pIter
){
    switch( eConflict ){
        case SQLITE_CHANGESET_CONFLICT:
            /* 策略1: 跳过 */
            return SQLITE_CHANGESET_OMIT;

            /* 策略2: 替换 */
            return SQLITE_CHANGESET_REPLACE;

            /* 策略3: 中止 */
            return SQLITE_CHANGESET_ABORT;

        case SQLITE_CHANGESET_NOTFOUND:
            /* 策略: 跳过不存在的行 */
            return SQLITE_CHANGESET_OMIT;
    }

    return SQLITE_CHANGESET_ABORT;
}

/* 应用变更集并处理冲突 */
sqlite3changeset_apply(db, nChangeset, pChangeset,
                      conflict_handler, NULL);
```

### 冲突解决示例

```sql
-- 场景: 同步两个数据库的变更

-- 数据库A (主库)
CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT);
INSERT INTO users VALUES(1, 'Alice');
INSERT INTO users VALUES(2, 'Bob');

-- 数据库B (副本)
CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT);
INSERT INTO users VALUES(1, 'Alice');
INSERT INTO users VALUES(2, 'Bob');
-- 用户离线修改
UPDATE users SET name = 'Robert' WHERE id = 2;

-- 同步时冲突: 主库也修改了id=2
-- 冲突解决策略: 使用REPLACE（用副本的值替换主库）
```

---

## 增量备份

### 使用Session进行增量备份

```c
/*
** 增量备份实现
*/

/* 创建会话并跟踪变更 */
sqlite3_session *pSession;
sqlite3session_create(db, "main", &pSession);
sqlite3session_attach(pSession, NULL);  /* 跟踪所有表 */

/* 应用运行中，数据库被修改... */

/* 生成变更集 */
int nChangeset;
void *pChangeset;
sqlite3session_changeset(pSession, &nChangeset, &pChangeset);

/* 保存变更集到文件 */
FILE *fp = fopen("incremental.backup", "wb");
fwrite(pChangeset, 1, nChangeset, fp);
fclose(fp);

/* 释放资源 */
sqlite3_free(pChangeset);
sqlite3session_delete(pSession);

/* 恢复: 应用增量备份 */
sqlite3 *db_restore;
sqlite3_open("backup.db", &db_restore);

/* 读取变更集 */
fp = fopen("incremental.backup", "rb");
fseek(fp, 0, SEEK_END);
nChangeset = ftell(fp);
fseek(fp, 0, SEEK_SET);
pChangeset = sqlite3_malloc(nChangeset);
fread(pChangeset, 1, nChangeset, fp);
fclose(fp);

/* 应用变更集 */
sqlite3changeset_apply(db_restore, nChangeset, pChangeset, NULL, NULL);

sqlite3_free(pChangeset);
```

---

## 数据同步

### 双向同步示例

```c
/*
** 双向同步实现
*/

/* 1. 获取两个数据库的变更集 */
sqlite3_session *pSession1, *pSession2;
int nChangeset1, nChangeset2;
void *pChangeset1, *pChangeset2;

/* 数据库1的变更 */
sqlite3session_create(db1, "main", &pSession1);
sqlite3session_attach(pSession1, NULL);
sqlite3session_changeset(pSession1, &nChangeset1, &pChangeset1);

/* 数据库2的变更 */
sqlite3session_create(db2, "main", &pSession2);
sqlite3session_attach(pSession2, NULL);
sqlite3session_changeset(pSession2, &nChangeset2, &pChangeset2);

/* 2. 合并变更集 */
void *pMerged;
int nMerged;
sqlite3changeset_invert(nChangeset2, pChangeset2, &nChangeset2, &pChangeset2);
sqlite3changeset_concat(nChangeset1, pChangeset1,
                        nChangeset2, pChangeset2,
                        &nMerged, &pMerged);

/* 3. 应用到两个数据库 */
sqlite3changeset_apply(db1, nMerged, pMerged, NULL, NULL);
sqlite3changeset_apply(db2, nMerged, pMerged, NULL, NULL);

/* 释放资源 */
sqlite3_free(pChangeset1);
sqlite3_free(pChangeset2);
sqlite3_free(pMerged);
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| ext/session/sqlite3session.c | Session扩展实现 | 所有Session函数 |
| ext/session/sqlite3changeset.c | 变更集操作 | 所有Changeset函数 |
| ext/session/test_session.c | 测试代码 | 测试用例 |

### 关键函数参考

```
ext/session/sqlite3session.c:
├─ sqlite3session_create()       - 创建会话
├─ sqlite3session_attach()        - 附加表
├─ sqlite3session_table_filter()  - 设置过滤器
├─ sqlite3session_changeset()     - 生成变更集
├─ sqlite3session_patchset()      - 生成补丁集
├─ sqlite3session_diff()          - 比较两个表
├─ sqlite3session_isempty()       - 检查是否有变更
└─ sqlite3session_delete()        - 删除会话

ext/session/sqlite3changeset.c:
├─ sqlite3changeset_apply()       - 应用变更集
├─ sqlite3changeset_concat()      - 连接变更集
├─ sqlite3changeset_invert()      - 反转变更集
├─ sqlite3changeset_start()       - 创建迭代器
├─ sqlite3changeset_next()        - 下一个变更
├─ sqlite3changeset_op()          - 获取操作
├─ sqlite3changeset_new()         - 获取新值
├─ sqlite3changeset_old()         - 获取旧值
└─ sqlite3changeset_finalize()    - 释放迭代器
```

---

## 实战案例

### 案例1: 数据库复制

```c
/* 主库到副本的实时复制 */
sqlite3 *db_master, *db_replica;
sqlite3_session *pSession;

/* 打开两个数据库 */
sqlite3_open("master.db", &db_master);
sqlite3_open("replica.db", &db_replica);

/* 创建会话 */
sqlite3session_create(db_master, "main", &pSession);
sqlite3session_attach(pSession, NULL);

/* 主库运行中... */

/* 定期同步（每秒） */
while( 1 ){
    sleep(1);

    /* 生成变更集 */
    int nChangeset;
    void *pChangeset;
    sqlite3session_changeset(pSession, &nChangeset, &pChangeset);

    /* 应用到副本 */
    if( nChangeset>0 ){
        sqlite3changeset_apply(db_replica, nChangeset, pChangeset, NULL, NULL);
        sqlite3_free(pChangeset);
    }
}
```

### 案例2: 离线编辑合并

```c
/* 移动设备离线编辑后同步到服务器 */

/* 移动设备: 创建本地变更集 */
sqlite3 *db_local;
sqlite3_open("local.db", &db_local);

sqlite3_session *pSession;
sqlite3session_create(db_local, "main", &pSession);
sqlite3session_attach(pSession, "changes");

/* 用户离线编辑... */

/* 生成变更集 */
int nChangeset;
void *pChangeset;
sqlite3session_changeset(pSession, &nChangeset, &pChangeset);

/* 发送到服务器 */
send_to_server(pChangeset, nChangeset);

/* 服务器: 应用变更集 */
sqlite3 *db_server;
sqlite3_open("server.db", &db_server);

/* 处理冲突: 使用服务器版本 */
int conflict_handler(void *ctx, int eConflict, sqlite3_changeset_iter *pIter){
    return SQLITE_CHANGESET_OMIT;  /* 跳过冲突，保留服务器版本 */
}

sqlite3changeset_apply(db_server, nChangeset, pChangeset,
                      conflict_handler, NULL);
```

---

## 常见问题与最佳实践

### Q1: Session扩展与触发器的区别？

**A**:
- **Session**: 扩展API，可编程控制
- **触发器**: SQL级别，自动执行

### Q2: 如何处理循环依赖？

**A**: 变更集应用时按顺序处理，避免循环依赖

### Q3: 性能影响？

**A**:
- 跟踪变更有轻微开销（~5%）
- 生成变更集需要遍历所有变更

---

## 延伸阅读

- [触发器系统实现完全解析.md](./触发器系统实现完全解析.md) - 触发器对比
- [在线备份API实现详解.md](./在线备份API实现详解.md) - 备份对比
- [事务嵌套与保存点机制完全解析.md](./事务嵌套与保存点机制完全解析.md) - 并发控制

# SQLite加密扩展实现完全解析

> 深入理解SQLite数据库加密、SQLCipher和自定义VFS加密的实现机制

---

## 目录

1. [加密概述](#加密概述)
2. [SQLite加密扩展(SEE)](#sqlite加密扩展see)
3. [SQLCipher实现](#sqlcipher实现)
4. [自定义VFS加密](#自定义vfs加密)
5. [加密页面管理](#加密页面管理)
6. [密钥管理](#密钥管理)
7. [性能优化策略](#性能优化策略)
8. [源码位置参考](#源码位置参考)

---

## 加密概述

### SQLite加密方案

```
┌──────────────────────────────────────────────────────────────┐
│                    SQLite加密方案对比                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. SQLite Encryption Extension (SEE)                        │
│     └─ 官方商业扩展（需购买许可证）                            │
│     └─ 透明加密、多种算法支持                                  │
│                                                              │
│  2. SQLCipher (开源)                                         │
│     └─ 基于SQLite的加密扩展                                   │
│     └─ 使用OpenSSL/LibreSSL                                  │
│     └─ AES-256加密                                           │
│                                                              │
│  3. 自定义VFS加密                                            │
│     └─ 通过VFS接口实现加密                                    │
│     └─ 完全控制加密算法和密钥管理                              │
│     └─ 免费且灵活                                            │
│                                                              │
│  4. 应用层加密                                               │
│     └─ 加密敏感列数据                                         │
│     └─ 使用sqlite3_encrypt_sql等函数                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 加密原理

```
┌──────────────────────────────────────────────────────────────┐
│                    数据库加密流程                               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  明文数据库                                                    │
│  ┌──────────────────────────────────┐                       │
│  │ Page 1: Header (SQLite format 3)│                       │
│  │ Page 2: Data                    │                       │
│  │ Page 3: Index                   │                       │
│  │ ...                              │                       │
│  └──────────────────────────────────┘                       │
│           ↓                                                   │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              加密引擎 (Encryption)                     │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐              │  │
│  │  │ AES-256 │  │密钥派生  │  │  HMAC   │              │  │
│  │  │  加密   │  │ (PBKDF2)│  │  校验   │              │  │
│  │  └─────────┘  └─────────┘  └─────────┘              │  │
│  └──────────────────────────────────────────────────────┘  │
│           ↓                                                   │
│  加密数据库                                                    │
│  ┌──────────────────────────────────┐                       │
│  │ Salt (16 bytes)                  │                       │
│  │ Encrypted Page 1                 │                       │
│  │ Encrypted Page 2                 │                       │
│  │ Encrypted Page 3                 │                       │
│  │ ...                              │                       │
│  └──────────────────────────────────┘                       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## SQLite加密扩展(SEE)

### SEE概述

SQLite Encryption Extension (SEE)是SQLite的官方加密扩展，但它是商业产品，需要购买许可证。SEE提供了透明的数据库加密功能。

**注意**: SEE是闭源的商业产品，以下文档基于公开信息和逆向分析。

### SEE API接口

```c
/*
** SEE API接口（基于公开文档）
** 注意: 这是商业产品，需要购买许可证
*/

/* 打开加密数据库 */
int sqlite3_open(
    const char *filename,
    sqlite3 **ppDb
);

/* 设置密钥 */
int sqlite3_key(
    sqlite3 *db,
    const void *pKey,
    int nKey
);

/* 重新设置密钥 */
int sqlite3_rekey(
    sqlite3 *db,
    const void *pKey,
    int nKey
);

/* 指定密钥（文件名中包含密钥） */
int sqlite3_open_v2(
    const char *filename,
    sqlite3 **ppDb,
    int flags,
    const char *zVfs
);
```

### SEE使用示例

```c
/*
** SEE使用示例
*/

/* 打开加密数据库 */
sqlite3 *db;
int rc;

/* 方式1: 先打开后设置密钥 */
rc = sqlite3_open("encrypted.db", &db);
if( rc==SQLITE_OK ){
    /* 设置密钥 */
    rc = sqlite3_key(db, "my_secret_key", 14);
    if( rc!=SQLITE_OK ){
        fprintf(stderr, "Wrong key: %s\n", sqlite3_errmsg(db));
    }
}

/* 方式2: 在URI中指定密钥 */
rc = sqlite3_open_v2(
    "file:encrypted.db?key=x'my_secret_key'",
    &db,
    SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE,
    NULL
);

/* 方式3: 重新加密（更改密钥） */
rc = sqlite3_rekey(db, "new_secret_key", 15);

/* 使用数据库... */
sqlite3_close(db);
```

---

## SQLCipher实现

### SQLCipher概述

SQLCipher是基于SQLite的开源加密扩展，使用OpenSSL进行加密。它提供了与SQLite相同的API，但增加了透明的数据库加密功能。

**项目地址**: https://github.com/sqlcipher/sqlcipher

### SQLCipher编译

```bash
# 下载SQLCipher
git clone https://github.com/sqlcipher/sqlcipher.git
cd sqlcipher

# 编译SQLCipher
./configure --enable-tempstore=yes CFLAGS="-DSQLITE_HAS_CODEC" \
    LDFLAGS="-lcrypto"

make

# 安装
make install
```

### SQLCipher API

```c
/*
** SQLCipher API
*/

/* 设置密钥（PRAGMA方式） */
int sqlite3_exec(
    sqlite3 *db,
    const char *sql,
    sqlite3_callback callback,
    void *arg,
    char **errmsg
);

/* 示例: 设置密钥 */
sqlite3_exec(db, "PRAGMA key = 'my_secret_key';", NULL, NULL, NULL);

/* 重新加密 */
sqlite3_exec(db, "PRAGMA rekey = 'new_secret_key';", NULL, NULL, NULL);

/* 查询密钥设置 */
sqlite3_exec(db, "PRAGMA cipher_version;", callback, NULL, NULL);
```

### SQLCipher PRAGMA配置

```sql
-- 设置密钥
PRAGMA key = 'my_secret_key';

-- 使用十六进制密钥
PRAGMA key = "x'A1B2C3D4E5F6...'";

-- 使用PBKDF2密钥派生
PRAGMA key = 'my_secret_key';
PRAGMA cipher_kdf_algorithm = PBKDF2_HMAC_SHA1;
PRAGMA kdf_iter = 256000;

-- 设置加密算法（默认AES-256-CBC）
PRAGMA cipher = 'aes-256-cbc';

-- 设置页面大小（影响性能）
PRAGMA cipher_page_size = 4096;

-- 设置HMAC算法
PRAGMA cipher_hmac_algorithm = HMAC_SHA1;

-- 重新加密
PRAGMA rekey = 'new_secret_key';

-- 导出加密数据库
ATTACH DATABASE 'plaintext.db' AS plaintext KEY '';
SELECT sqlcipher_export('plaintext');
DETACH DATABASE plaintext;
```

---

## 自定义VFS加密

### VFS加密架构

**源码位置：src/test_vfs.c**

```c
/*
** 自定义加密VFS实现
** 基于标准VFS包装加密层
*/

/* 加密VFS结构 */
typedef struct EncVFS EncVFS;
struct EncVFS {
    sqlite3_vfs base;           /* VFS基类 */
    sqlite3_vfs *pRealVfs;      /* 真实VFS */
    char *zPrefix;              /* 前缀名称 */
};

/* 加密文件结构 */
typedef struct EncFile EncFile;
struct EncFile {
    sqlite3_file base;          /* 文件基类 */
    sqlite3_file *pRealFile;    /* 真实文件 */
    int pageSize;               /* 页面大小 */
    unsigned char key[32];      /* AES-256密钥 */
};

/* 加密上下文 */
typedef struct EncCtx EncCtx;
struct EncCtx {
    int pageSize;               /* 页面大小 */
    int reserve;                /* 保留空间 */
    unsigned char salt[16];     /* 盐值 */
};
```

### 加密VFS实现

```c
/*
** 加密VFS实现
*/

/* 打开加密文件 */
static int encOpen(
    sqlite3_vfs *pVfs,
    const char *zName,
    sqlite3_file *pFile,
    int flags,
    int *pOutFlags
){
    EncVFS *pEncVfs = (EncVFS *)pVfs;
    EncFile *pEncFile = (EncFile *)pFile;
    int rc;

    /* 调用真实VFS打开文件 */
    rc = pEncVfs->pRealVfs->xOpen(
        pEncVfs->pRealVfs,
        zName,
        pEncFile->pRealFile,
        flags,
        pOutFlags
    );

    if( rc==SQLITE_OK ){
        /* 初始化加密上下文 */
        pEncFile->pRealFile->pMethods = &encIoMethods;
        encInitKey(pEncFile);
    }

    return rc;
}

/* 读取加密页面 */
static int encRead(
    sqlite3_file *pFile,
    void *pBuf,
    int iAmt,
    sqlite3_int64 iOfst
){
    EncFile *pEncFile = (EncFile *)pFile;
    unsigned char *aBuf = (unsigned char *)pBuf;
    int rc;

    /* 读取加密数据 */
    rc = pEncFile->pRealFile->pMethods->xRead(
        pEncFile->pRealFile,
        aBuf,
        iAmt,
        iOfst
    );

    if( rc==SQLITE_OK ){
        /* 解密页面 */
        if( iOfst >= pEncFile->pageSize ){
            encDecryptPage(pEncFile, aBuf, iAmt);
        }
    }

    return rc;
}

/* 写入加密页面 */
static int encWrite(
    sqlite3_file *pFile,
    const void *pBuf,
    int iAmt,
    sqlite3_int64 iOfst
){
    EncFile *pEncFile = (EncFile *)pFile;
    unsigned char *aBuf;
    int rc;

    /* 复制缓冲区（不修改原始数据） */
    aBuf = sqlite3_malloc(iAmt);
    memcpy(aBuf, pBuf, iAmt);

    /* 加密页面 */
    if( iOfst >= pEncFile->pageSize ){
        encEncryptPage(pEncFile, aBuf, iAmt);
    }

    /* 写入加密数据 */
    rc = pEncFile->pRealFile->pMethods->xWrite(
        pEncFile->pRealFile,
        aBuf,
        iAmt,
        iOfst
    );

    sqlite3_free(aBuf);
    return rc;
}
```

### 页面加密实现

```c
/*
** 页面加密/解密实现
*/

/* AES-256加密 */
static void encEncryptPage(
    EncFile *pFile,
    unsigned char *aData,
    int nData
){
    EVP_CIPHER_CTX *ctx;
    int nOut;

    /* 创建加密上下文 */
    ctx = EVP_CIPHER_CTX_new();

    /* 初始化AES-256-CBC */
    EVP_EncryptInit_ex(ctx, EVP_aes_256_cbc(), NULL,
                      pFile->key, aData);

    /* 加密数据 */
    EVP_EncryptUpdate(ctx, aData, &nOut, aData+16, nData-16);

    /* 清理 */
    EVP_CIPHER_CTX_free(ctx);
}

/* AES-256解密 */
static void encDecryptPage(
    EncFile *pFile,
    unsigned char *aData,
    int nData
){
    EVP_CIPHER_CTX *ctx;
    int nOut;

    /* 创建解密上下文 */
    ctx = EVP_CIPHER_CTX_new();

    /* 初始化AES-256-CBC */
    EVP_DecryptInit_ex(ctx, EVP_aes_256_cbc(), NULL,
                      pFile->key, aData);

    /* 解密数据 */
    EVP_DecryptUpdate(ctx, aData+16, &nOut, aData+16, nData-16);

    /* 清理 */
    EVP_CIPHER_CTX_free(ctx);
}

/* 密钥派生（PBKDF2） */
static void encDeriveKey(
    const char *zPassword,
    unsigned char *salt,
    unsigned char *key
){
    /* 使用PBKDF2从密码派生密钥 */
    PKCS5_PBKDF2_HMAC(zPassword, strlen(zPassword),
                     salt, 16,
                     256000,  /* 迭代次数 */
                     EVP_sha256(),
                     32, key);
}
```

### 注册加密VFS

```c
/*
** 注册加密VFS
*/
int sqlite3_register_enc_vfs(const char *zName, const char *zParent){
    EncVFS *pEncVfs;
    sqlite3_vfs *pParent;
    int nByte;

    /* 查找父VFS */
    pParent = sqlite3_vfs_find(zParent);
    if( pParent==0 ) return SQLITE_ERROR;

    /* 分配加密VFS */
    nByte = sizeof(EncVFS) + pParent->szOsFile;
    pEncVfs = (EncVFS *)sqlite3_malloc(nByte);
    memset(pEncVfs, 0, nByte);

    /* 初始化VFS */
    pEncVfs->base.szOsFile = sizeof(EncFile);
    pEncVfs->base.mxPathname = pParent->mxPathname;
    pEncVfs->base.zName = sqlite3_mprintf("%s", zName);
    pEncVfs->pRealVfs = pParent;

    /* 设置方法 */
    pEncVfs->base.xOpen = encOpen;
    pEncVfs->base.xDelete = encDelete;
    pEncVfs->base.xFullPathname = encFullPathname;
    /* ... 其他方法 */

    /* 注册VFS */
    return sqlite3_vfs_register(&pEncVfs->base, 0);
}

/* 使用加密VFS */
int main(){
    /* 注册加密VFS */
    sqlite3_register_enc_vfs("enc", "unix");

    /* 打开加密数据库 */
    sqlite3 *db;
    sqlite3_open_v2("file:test.db?vfs=enc", &db,
                    SQLITE_OPEN_READWRITE | SQLITE_OPEN_CREATE, NULL);

    /* 设置密钥 */
    sqlite3_key_v2(db, "main", "my_password", 11);

    /* 使用数据库... */
    sqlite3_close(db);
    return 0;
}
```

---

## 加密页面管理

### 加密页面格式

```
┌──────────────────────────────────────────────────────────────┐
│                  加密页面格式                                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  原始页面 (4096 bytes):                                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Page Header (24 bytes)                               │   │
│  │ Data (4072 bytes)                                    │   │
│  └──────────────────────────────────────────────────────┘   │
│           ↓ 加密                                              │
│  加密页面 (4096 + 16 = 4112 bytes):                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Salt/IV (16 bytes)                                   │   │
│  │ Encrypted Data (4096 bytes)                          │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 页面加密流程

```c
/*
** 页面加密/解密流程
*/

/* 写入页面时加密 */
static int encWritePage(
    EncFile *pFile,
    int pgno,
    void *pData
){
    unsigned char aBuf[4096];
    unsigned char iv[16];

    /* 生成随机IV */
    RAND_bytes(iv, 16);

    /* 加密页面 */
    AES_encrypt(pData, aBuf, pFile->key, iv);

    /* 写入IV + 加密数据 */
    pFile->pRealFile->pMethods->xWrite(pFile->pRealFile, iv, 16, 0);
    pFile->pRealFile->pMethods->xWrite(pFile->pRealFile, aBuf, 4096, 16);

    return SQLITE_OK;
}

/* 读取页面时解密 */
static int encReadPage(
    EncFile *pFile,
    int pgno,
    void *pData
){
    unsigned char aBuf[4096];
    unsigned char iv[16];

    /* 读取IV */
    pFile->pRealFile->pMethods->xRead(pFile->pRealFile, iv, 16, 0);

    /* 读取加密数据 */
    pFile->pRealFile->pMethods->xRead(pFile->pRealFile, aBuf, 4096, 16);

    /* 解密页面 */
    AES_decrypt(aBuf, pData, pFile->key, iv);

    return SQLITE_OK;
}
```

---

## 密钥管理

### 密钥派生函数

```c
/*
** PBKDF2密钥派生
*/

/* 从密码派生密钥 */
int deriveKey(
    const char *zPassword,
    int nPassword,
    unsigned char *salt,
    int nSalt,
    int iterations,
    unsigned char *key,
    int nKey
){
    int rc;

    /* 使用PKCS5_PBKDF2_HMAC */
    rc = PKCS5_PBKDF2_HMAC(
        zPassword,          /* 密码 */
        nPassword,          /* 密码长度 */
        salt,               /* 盐值 */
        nSalt,              /* 盐值长度 */
        iterations,         /* 迭代次数 */
        EVP_sha256(),       /* 哈希算法 */
        nKey,               /* 密钥长度 */
        key                 /* 输出密钥 */
    );

    return rc ? SQLITE_OK : SQLITE_ERROR;
}

/* 示例: 生成密钥 */
unsigned char salt[16];
unsigned char key[32];

/* 生成随机盐值 */
RAND_bytes(salt, 16);

/* 从密码派生密钥 */
deriveKey("my_password", 11,
         salt, 16,
         256000,  /* 迭代次数 */
         key, 32);
```

### 密钥存储策略

```sql
-- 方案1: 应用层管理密钥
-- 密钥存储在配置文件或环境变量中
export SQLITE_KEY="my_secret_key"

-- 方案2: 密钥库集成
-- 使用系统的密钥库（如Keychain、DPAPI等）

-- 方案3: 硬件安全模块（HSM）
-- 密钥存储在硬件安全模块中

-- 方案4: 主密钥加密
-- 使用主密钥加密数据库密钥
CREATE TABLE encryption_keys(
    database_name TEXT PRIMARY KEY,
    encrypted_key BLOB
);
```

---

## 性能优化策略

### 优化1: 调整页面大小

```sql
-- 测试不同页面大小的性能
PRAGMA key = 'my_secret_key';
PRAGMA cipher_page_size = 1024;   -- 小页面，加密开销大
PRAGMA cipher_page_size = 4096;   -- 默认，平衡
PRAGMA cipher_page_size = 32768;  -- 大页面，加密开销小
```

### 优化2: 减少加密强度

```sql
-- 降低迭代次数（牺牲安全性）
PRAGMA kdf_iter = 4000;  -- 默认256000

-- 使用更快的加密算法
PRAGMA cipher = 'aes-128-cbc';  -- 而非 aes-256-cbc
```

### 优化3: 批量操作

```c
/* 批量操作减少加密/解密次数 */
BEGIN TRANSACTION;
for( i=0; i<1000; i++ ){
    /* 插入数据 */
    sqlite3_exec(db, "INSERT INTO table VALUES(...)", ...);
}
COMMIT;
/* 只加密/解密一次提交 */
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 说明 |
|------|------|------|
| src/crypto.c | 加密接口（SEE） | 商业产品 |
| src/test_vfs.c | 测试VFS | 可用于加密VFS |
| src/pager.c | 页面管理器 | 需修改支持加密 |

### SQLCipher源码

| 文件 | 描述 |
|------|------|
| src/crypto.c | OpenSSL加密实现 |
| src/crypto_cc.c | CommonCrypto实现（macOS） |
| src/crypto_nss.c | NSS实现 |

---

## 实战案例

### 案例1: 创建加密数据库

```sql
-- 使用SQLCipher创建加密数据库
$sqlcipher encrypted.db
SQLCipher> PRAGMA key = 'my_secret_key';
SQLCipher> CREATE TABLE users(id INTEGER, name TEXT);
SQLCipher> INSERT INTO users VALUES(1, 'Alice');
SQLCipher> .quit

-- 尝试用错误密钥打开
$sqlcipher encrypted.db
SQLCipher> PRAGMA key = 'wrong_key';
SQLCipher> SELECT * FROM users;
Error: file is encrypted or is not a database

-- 用正确密钥打开
SQLCipher> PRAGMA key = 'my_secret_key';
SQLCipher> SELECT * FROM users;
1|Alice
```

### 案例2: 更改数据库密钥

```sql
-- 重新加密数据库
PRAGMA key = 'old_key';
PRAGMA rekey = 'new_key';

-- 验证新密钥
-- 关闭并重新打开
PRAGMA key = 'new_key';
SELECT * FROM users;  -- 应该成功
```

### 案例3: 加密现有数据库

```sql
-- 1. 打开未加密数据库
$sqlcipher plaintext.db
SQLCipher> ATTACH DATABASE 'encrypted.db' AS encrypted KEY 'my_secret_key';
SQLCipher> SELECT sqlcipher_export('encrypted');
SQLCipher> DETACH DATABASE encrypted;

-- 2. 验证加密数据库
$sqlcipher encrypted.db
SQLCipher> PRAGMA key = 'my_secret_key';
SQLCipher> SELECT * FROM users;
```

---

## 常见问题与最佳实践

### Q1: 加密对性能的影响？

**A**:
- 读/写性能: 约10-30%下降
- 加密开销: 与页面大小成正比
- 建议: 使用更大的页面大小（4KB-32KB）

### Q2: 如何选择加密方案？

**A**:
- **SQLCipher**: 开源，社区支持
- **SEE**: 商业支持，认证合规
- **自定义VFS**: 完全控制，维护成本高

### Q3: 密钥管理最佳实践？

**A**:
1. 不要硬编码密钥
2. 使用环境变量或配置文件
3. 考虑使用系统密钥库
4. 定期轮换密钥
5. 使用强密码（至少12字符）

---

## 延伸阅读

- [VFS虚拟文件系统实现详解.md](./VFS虚拟文件系统实现详解.md) - 自定义VFS
- [页面缓存系统深度剖析.md](./页面缓存系统深度剖析.md) - 页面管理
- [事务嵌套与保存点机制完全解析.md](./事务嵌套与保存点机制完全解析.md) - 事务安全

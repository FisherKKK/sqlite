# SQLite加密系统完全解析

> 深入理解SQLite数据库加密、SEE、SQLCipher和自定义VFS加密

---

## 目录

1. [加密系统概述](#加密系统概述)
2. [加密架构](#加密架构)
3. [页面级加密](#页面级加密)
4. [密钥管理](#密钥管理)
5. [SQLCipher实现](#sqlcipher实现)
6. [自定义VFS加密](#自定义vfs加密)
7. [性能优化](#性能优化)
8. [实战案例](#实战案例)

---

## 加密系统概述

### SQLite加密方案

```
┌──────────────────────────────────────────────────────────────┐
│                   SQLite加密方案对比                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. SQLite Encryption Extension (SEE)                        │
│     - 官方商业产品                                           │
│     - 支持AES-256                                           │
│     - 需要购买许可证                                         │
│     - 链接: https://sqlite.org/see                           │
│                                                              │
│  2. SQLCipher (开源)                                         │
│     - 基于SQLite的加密扩展                                   │
│     - 支持AES-256-CBC                                       │
│     - 使用PBKDF2密钥派生                                     │
│     - 链接: https://www.zetetic.net/sqlcipher/               │
│                                                              │
│  3. 自定义VFS加密                                            │
│     - 通过VFS层实现加密                                      │
│     - 完全控制加密算法                                       │
│     - 需要实现xRead/xWrite等                                 │
│                                                              │
│  4. 应用层加密                                               │
│     - 在应用层加密数据                                       │
│     - SQLite不感知                                           │
│     - 灵活性高但功能受限                                     │
│                                                              │
│  加密粒度                                                    │
│  ├── 数据库级(整库加密)                                      │
│  │   └─ 推荐方式,简单高效                                   │
│  │                                                         │
│  ├── 页面级(按页加密)                                        │
│  │   └─ SQLite/SQLCipher使用                                 │
│  │                                                         │
│  └── 列级/行级加密                                           │
│      └─ 需应用层实现                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 加密数据结构

```c
/*
** 加密相关数据结构
*/

/*
** 加密VFS
** 包装标准VFS,实现加密读写
*/
typedef struct EncVFS {
  sqlite3_vfs base;            /* 基类VFS */
  sqlite3_vfs *pReal;          /* 真实的VFS */
  char *zKey;                  /* 加密密钥 */
  int nKey;                    /* 密钥长度 */
} EncVFS;

/*
** 加密文件
** 包装真实文件,提供加密接口
*/
typedef struct EncFile {
  sqlite3_file base;           /* 基类文件 */
  sqlite3_file *pReal;         /* 真实文件 */
  EncVFS *pVfs;                /* VFS引用 */

  /* 加密上下文 */
  void *pEncryptCtx;           /* 加密上下文 */
  void *pDecryptCtx;           /* 解密上下文 */
  int pageSize;                /* 页面大小 */
} EncFile;

/*
** 页面加密格式
**
│──────────────────────────────────────│
│  IV (16字节,随机)                    │
├──────────────────────────────────────┤
│  加密的页面数据 (4096-N字节)         │
├──────────────────────────────────────┤
│  HMAC/签名 (N字节,可选)              │
│──────────────────────────────────────│
│
** 总大小 = 原页面大小 + IV + HMAC
** 例如: 4096 + 16 + 32 = 4144字节
*/
```

---

## 加密架构

### SQLCipher架构

**源码位置：ext/crypto/crypto.c**

```c
/*
** SQLCipher加密架构
**
** 1. 钩子SQLite的pager层
** 2. 在读写页面时加解密
** 3. 使用PBKDF2派生密钥
** 4. 支持密钥变更
*/

/*
** SQLCipher配置
** 源码位置: ext/crypto/crypto.c
*/
typedef struct CipherCtx {
  /* 密钥派生 */
  char *zPassphrase;           /* 密码短语 */
  int nPassphrase;             /* 密码长度 */
  unsigned char *kdf_salt;     /* KDF盐值 */
  int kdf_iter;                /* KDF迭代次数 */
  int kdf_algorithm;           /* KDF算法 */

  /* 加密算法 */
  int cipher;                  /* 加密算法(AES-256等) */
  int mode;                    /* 加密模式(CBC等) */

  /* 派生的密钥 */
  unsigned char *key;          /* 派生的密钥 */
  int key_sz;                  /* 密钥大小 */

  /* IV */
  unsigned char iv[16];        /* 初始化向量 */

  /* HMAC(可选) */
  int hmac_algorithm;
  unsigned char *hmac_key;
} CipherCtx;

/*
** 初始化加密上下文
** 源码位置: ext/crypto/crypto.c
*/
static int sqlcipher_cipher_ctx_init(
  CipherCtx **ppCtx,
  const char *zPassphrase,
  int nPassphrase
){
  CipherCtx *pCtx;
  int rc;

  /* 分配上下文 */
  *ppCtx = pCtx = (CipherCtx *)sqlite3_malloc(sizeof(CipherCtx));
  memset(pCtx, 0, sizeof(CipherCtx));

  /* 设置密码 */
  pCtx->zPassphrase = sqlite3_malloc(nPassphrase);
  memcpy(pCtx->zPassphrase, zPassphrase, nPassphrase);
  pCtx->nPassphrase = nPassphrase;

  /* 默认配置 */
  pCtx->kdf_iter = 256000;     /* PBKDF2迭代次数 */
  pCtx->kdf_algorithm = KDF_PBKDF2;
  pCtx->cipher = CIPHER_AES_256_CBC;
  pCtx->mode = MODE_CBC;

  /* 生成随机盐值 */
  pCtx->kdf_salt = sqlite3_malloc(16);
  rc = sqlcipher_random(pCtx->kdf_salt, 16);
  if( rc!=SQLITE_OK ) return rc;

  /* 派生密钥 */
  rc = sqlcipher_cipher_kdf(pCtx);
  if( rc!=SQLITE_OK ) return rc;

  return SQLITE_OK;
}

/*
** 密钥派生函数(PBKDF2)
** 源码位置: ext/crypto/crypto.c
*/
static int sqlcipher_cipher_kdf(
  CipherCtx *pCtx
){
  int rc;

  /* 分配密钥缓冲区 */
  pCtx->key_sz = 32;  /* AES-256 = 32字节 */
  pCtx->key = sqlite3_malloc(pCtx->key_sz);

  /* PBKDF2-HMAC-SHA256 */
  rc = PKCS5_PBKDF2_HMAC(pCtx->zPassphrase,
                         pCtx->nPassphrase,
                         pCtx->kdf_salt,
                         16,
                         pCtx->kdf_iter,
                         EVP_sha256(),
                         pCtx->key_sz,
                         pCtx->key);

  if( rc!=1 ){
    return SQLITE_ERROR;
  }

  return SQLITE_OK;
}

/*
** 加密单个页面
** 源码位置: ext/crypto/crypto.c
*/
static int sqlcipher_page_cipher(
  CipherCtx *pCtx,
  int page,
  unsigned char *in,
  int in_sz,
  unsigned char *out
){
  EVP_CIPHER_CTX *evp_ctx;
  int out_len, final_len;
  int rc;

  /* 1. 创建EVP上下文 */
  evp_ctx = EVP_CIPHER_CTX_new();

  /* 2. 初始化加密 */
  EVP_EncryptInit_ex(evp_ctx,
                    EVP_aes_256_cbc(),
                    NULL,
                    pCtx->key,
                    pCtx->iv);

  /* 3. 加密数据 */
  EVP_EncryptUpdate(evp_ctx,
                   out,
                   &out_len,
                   in,
                   in_sz);

  /* 4. 完成加密 */
  EVP_EncryptFinal_ex(evp_ctx,
                     out + out_len,
                     &final_len);

  out_len += final_len;

  /* 5. 清理 */
  EVP_CIPHER_CTX_free(evp_ctx);

  return out_len;
}

/*
** 解密单个页面
** 源码位置: ext/crypto/crypto.c
*/
static int sqlcipher_page_decipher(
  CipherCtx *pCtx,
  int page,
  unsigned char *in,
  int in_sz,
  unsigned char *out
){
  EVP_CIPHER_CTX *evp_ctx;
  int out_len, final_len;
  int rc;

  /* 1. 创建EVP上下文 */
  evp_ctx = EVP_CIPHER_CTX_new();

  /* 2. 初始化解密 */
  EVP_DecryptInit_ex(evp_ctx,
                    EVP_aes_256_cbc(),
                    NULL,
                    pCtx->key,
                    pCtx->iv);

  /* 3. 解密数据 */
  EVP_DecryptUpdate(evp_ctx,
                   out,
                   &out_len,
                   in,
                   in_sz);

  /* 4. 完成解密 */
  EVP_DecryptFinal_ex(evp_ctx,
                     out + out_len,
                     &final_len);

  out_len += final_len;

  /* 5. 清理 */
  EVP_CIPHER_CTX_free(evp_ctx);

  return out_len;
}
```

---

## 页面级加密

### Pager层加密

**源码位置：src/pager.c**

```c
/*
** Pager层加密集成
** 源码位置: src/pager.c
*/

/*
** Pager加密钩子
** Pager在读写页面时调用加密函数
*/

/*
** 写入加密页面
** 源码位置: src/pager.c
*/
int sqlite3PagerWrite(
  Pager *pPager,
  Pgno pgno
){
  int rc;
  PgHdr *pPg;

  /* 1. 获取页面 */
  rc = sqlite3PagerGet(pPager, pgno, &pPg);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 如果启用了加密 */
  if( pPager->pCodec ){
    /* 加密页面数据 */
    rc = pPager->pCodec->xEncrypt(pPg->pData,
                                 pPager->pageSize,
                                 pgno);
    if( rc!=SQLITE_OK ){
      sqlite3PagerUnref(pPg);
      return rc;
    }
  }

  /* 3. 写入磁盘 */
  rc = sqlite3OsWrite(pPager->pFd,
                     pPg->pData,
                     pPager->pageSize,
                     (pgno-1) * pPager->pageSize);

  sqlite3PagerUnref(pPg);
  return rc;
}

/*
** 读取解密页面
** 源码位置: src/pager.c
*/
int sqlite3PagerGet(
  Pager *pPager,
  Pgno pgno,
  DbPage **ppPage
){
  int rc;
  PgHdr *pPg;

  /* 1. 从缓存查找 */
  pPg = pager_lookup(pPager, pgno);
  if( pPg ){
    *ppPage = pPg;
    return SQLITE_OK;
  }

  /* 2. 从磁盘读取 */
  pPg = sqlite3PagerAllocate(pPager->pageSize);
  rc = sqlite3OsRead(pPager->pFd,
                    pPg->pData,
                    pPager->pageSize,
                    (pgno-1) * pPager->pageSize);

  if( rc!=SQLITE_OK ){
    sqlite3_free(pPg);
    return rc;
  }

  /* 3. 如果启用了加密 */
  if( pPager->pCodec ){
    /* 解密页面数据 */
    rc = pPager->pCodec->xDecrypt(pPg->pData,
                                 pPager->pageSize,
                                 pgno);
    if( rc!=SQLITE_OK ){
      sqlite3_free(pPg);
      return rc;
    }
  }

  *ppPage = pPg;
  return SQLITE_OK;
}

/*
** Codec接口
** 源码位置: src/sqliteInt.h
*/
struct Codec {
  void *pCtx;                  /* 上下文 */
  int (*xEncrypt)(void*, int, void*, int, int);
  int (*xDecrypt)(void*, int, void*, int, int);
  int (*xSize)(void*);
  void (*xFree)(void*);
};
```

---

## 密钥管理

### 密钥派生

```c
/*
** 密钥管理实现
*/

/*
** PBKDF2密钥派生
** 使用密码、盐值和迭代次数派生密钥
*/
static int derive_key_pbkdf2(
  const char *zPassphrase,
  int nPassphrase,
  const unsigned char *salt,
  int nSalt,
  int iter,
  unsigned char *key,
  int nKey
){
  int rc;

  /* 使用OpenSSL PBKDF2 */
  rc = PKCS5_PBKDF2_HMAC(
    zPassphrase,           /* 密码 */
    nPassphrase,           /* 密码长度 */
    salt,                  /* 盐值 */
    nSalt,                 /* 盐值长度 */
    iter,                  /* 迭代次数 */
    EVP_sha256(),          /* 哈希算法 */
    nKey,                  /* 密钥长度 */
    key                    /* 输出密钥 */
  );

  return (rc==1) ? SQLITE_OK : SQLITE_ERROR;
}

/*
** 密钥变更
** 重新加密数据库使用新密钥
*/
static int sqlcipher_rekey(
  CipherCtx *pOldCtx,
  const char *zNewPassphrase,
  int nNewPassphrase
){
  CipherCtx *pNewCtx;
  int rc;
  int i;
  int nPage;

  /* 1. 创建新密钥上下文 */
  rc = sqlcipher_cipher_ctx_init(&pNewCtx,
                                 zNewPassphrase,
                                 nNewPassphrase);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 获取页数 */
  nPage = /* 获取数据库页数 */;

  /* 3. 逐页重新加密 */
  for(i=1; i<=nPage; i++){
    unsigned char *page;
    unsigned char *enc_old, *enc_new;

    /* 读取页面(用旧密钥解密) */
    page = read_page(i);
    rc = sqlcipher_page_decipher(pOldCtx, i,
                                 page, page_sz,
                                 enc_old);
    if( rc!=SQLITE_OK ) break;

    /* 用新密钥加密 */
    rc = sqlcipher_page_cipher(pNewCtx, i,
                              enc_old, page_sz,
                              enc_new);
    if( rc!=SQLITE_OK ) break;

    /* 写回 */
    write_page(i, enc_new);

    sqlite3_free(enc_old);
    sqlite3_free(enc_new);
  }

  /* 4. 更新上下文 */
  sqlcipher_cipher_ctx_free(pOldCtx);
  *pOldCtx = *pNewCtx;

  return rc;
}
```

### 密钥存储

```c
/*
** 密钥存储选项
*/

/*
** 方案1: 运行时提供密钥
** 应用启动时输入密码,运行时使用
*/
sqlite3 *db;
sqlite3_open("encrypted.db", &db);
sqlite3_key(db, "mypassword", 10);

/*
** 方案2: UR参数
** 在文件名中指定密钥
*/
sqlite3_open("file:encrypted.db?key=mypassword", &db);

/*
** 方案3: PRAGMA key
** SQLCipher专用
*/
sqlite3_exec(db, "PRAGMA key = 'mypassword';", 0, 0, 0);

/*
** 方案4: 密钥文件
** 从文件读取密钥
*/
char *zKey = read_key_file("/secure/db.key");
sqlite3_key(db, zKey, strlen(zKey));
```

---

## SQLCipher实现

### SQLCipher配置

```sql
-- SQLCipher使用示例

-- 1. 创建加密数据库
-- 使用PRAGMA key指定密钥
PRAGMA key = 'mypassword';

-- 创建表
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  username TEXT,
  password TEXT
);

-- 插入数据(自动加密)
INSERT INTO users VALUES (1, 'alice', 'secret');

-- 2. 打开加密数据库
PRAGMA key = 'mypassword';

-- 验证密钥
-- 如果密钥错误,查询会失败
SELECT count(*) FROM users;

-- 3. 密钥派生配置
-- 设置PBKDF2迭代次数
PRAGMA kdf_iter = 256000;

-- 设置密钥长度(默认256位)
PRAGMA cipher_memory_security = ON;

-- 设置页面大小
PRAGMA cipher_page_size = 4096;

-- 4. 密钥变更
-- 重新加密数据库
PRAGMA rekey = 'newpassword';

-- 5. 导出加密数据库
-- 导出到新的加密文件
ATTACH DATABASE 'new_encrypted.db' AS encrypted KEY 'newkey';
SELECT sqlcipher_export('encrypted');
DETACH DATABASE encrypted;
```

### SQLCipher API

```c
/*
** SQLCipher C API
** 扩展了标准SQLite API
*/

/*
** 设置密钥
** 等同于: PRAGMA key = 'password'
*/
int sqlcipher_key_export(
  sqlite3 *db,
  const void *zKey,
  int nKey
);

/*
** 重新加密
** 等同于: PRAGMA rekey = 'newkey'
*/
int sqlcipher_rekey(
  sqlite3 *db,
  const void *zNewKey,
  int nNewKey
);

/*
** 导出加密数据库
*/
int sqlcipher_export(
  sqlite3 *db,
  const char *zDestFile
);
```

---

## 自定义VFS加密

### VFS加密实现

**源码位置：src/test_vfs.c**

```c
/*
** 自定义加密VFS实现
** 完全控制加密读写操作
*/

/*
** 加密VFS定义
** 源码位置: src/test_vfs.c
*/
typedef struct EncVFS {
  sqlite3_vfs base;            /* 基类 */
  sqlite3_vfs *pRealVfs;       /* 真实VFS */
  char *zKey;                  /* 密钥 */
  int nKey;                    /* 密钥长度 */
} EncVFS;

/*
** 加密文件定义
*/
typedef struct EncFile {
  sqlite3_file base;           /* 基类 */
  sqlite3_file *pReal;         /* 真实文件 */
  EncVFS *pVfs;                /* VFS */
} EncFile;

/*
** 打开加密文件
** 源码位置: src/test_vfs.c
*/
static int encOpen(
  sqlite3_vfs *pVfs,
  const char *zName,
  sqlite3_file *pFile,
  int flags,
  int *pOutFlags
){
  EncVFS *pEnc = (EncVFS *)pVfs;
  EncFile *pEncFile = (EncFile *)pFile;
  int rc;

  /* 1. 初始化结构 */
  memset(pEncFile, 0, sizeof(EncFile));
  pEncFile->pVfs = pEnc;

  /* 2. 打开真实文件 */
  pEncFile->pReal = (sqlite3_file *)sqlite3_malloc(
    pEnc->pRealVfs->szOsFile
  );

  rc = pEnc->pRealVfs->xOpen(pEnc->pRealVfs, zName,
                            pEncFile->pReal,
                            flags, pOutFlags);
  if( rc!=SQLITE_OK ){
    sqlite3_free(pEncFile->pReal);
    return rc;
  }

  /* 3. 设置加密方法 */
  pEncFile->base.pMethods = &enc_io_methods;

  return SQLITE_OK;
}

/*
** 加密读取
** 源码位置: src/test_vfs.c
*/
static int encRead(
  sqlite3_file *pFile,
  void *zBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  EncFile *pEncFile = (EncFile *)pFile;
  int rc;

  /* 1. 读取加密数据 */
  rc = pEncFile->pReal->pMethods->xRead(pEncFile->pReal,
                                       zBuf,
                                       iAmt,
                                       iOfst);

  if( rc!=SQLITE_OK ) return rc;

  /* 2. 解密数据 */
  if( iAmt>0 ){
    decrypt_page(pEncFile->pVfs->zKey,
                pEncFile->pVfs->nKey,
                zBuf,
                iAmt,
                (int)iOfst);
  }

  return SQLITE_OK;
}

/*
** 加密写入
** 源码位置: src/test_vfs.c
*/
static int encWrite(
  sqlite3_file *pFile,
  const void *zBuf,
  int iAmt,
  sqlite3_int64 iOfst
){
  EncFile *pEncFile = (EncFile *)pFile;
  void *zEncBuf;
  int rc;

  /* 1. 分配加密缓冲区 */
  zEncBuf = sqlite3_malloc(iAmt);

  /* 2. 加密数据 */
  if( iAmt>0 ){
    encrypt_page(pEncFile->pVfs->zKey,
                pEncFile->pVfs->nKey,
                (void *)zBuf,
                iAmt,
                (int)iOfst,
                zEncBuf);
  }

  /* 3. 写入加密数据 */
  rc = pEncFile->pReal->pMethods->xWrite(pEncFile->pReal,
                                        zEncBuf,
                                        iAmt,
                                        iOfst);

  sqlite3_free(zEncBuf);
  return rc;
}

/*
** 注册加密VFS
** 源码位置: src/test_vfs.c
*/
int sqlite3_encvfs_register(
  const char *zName,
  const char *zKey,
  int makeDefault
){
  sqlite3_vfs *pVfs;
  EncVFS *pEnc;
  int rc;

  /* 1. 分配VFS */
  pVfs = (sqlite3_vfs *)sqlite3_malloc(sizeof(EncVFS));
  pEnc = (EncVFS *)pVfs;

  /* 2. 初始化 */
  memset(pEnc, 0, sizeof(EncVFS));

  /* 3. 保存密钥 */
  pEnc->zKey = sqlite3_mprintf("%s", zKey);
  pEnc->nKey = strlen(zKey);

  /* 4. 设置VFS方法 */
  pVfs->xOpen = encOpen;
  pVfs->xDelete = encDelete;
  pVfs->xFullPathname = encFullPathname;
  /* ... 其他方法 ... */

  /* 5. 保存真实VFS */
  pEnc->pRealVfs = sqlite3_vfs_find(0);

  /* 6. 注册VFS */
  rc = sqlite3_vfs_register(pVfs, makeDefault);

  return rc;
}

/*
** 使用加密VFS
*/
int main(){
  sqlite3 *db;
  int rc;

  /* 注册加密VFS */
  sqlite3_encvfs_register("enc", "mykey", 1);

  /* 打开数据库(自动加密) */
  rc = sqlite3_open("test.db", &db);

  /* 正常使用SQLite */
  sqlite3_exec(db, "CREATE TABLE t(x);", 0, 0, 0);

  sqlite3_close(db);
  return 0;
}
```

---

## 性能优化

### 加密性能优化

```c
/*
** 加密性能优化技巧
*/

/*
** 1. 批量操作
** 减少加解密次数
*/
void batch_insert(
  sqlite3 *db,
  int n
){
  /* 开始事务 */
  sqlite3_exec(db, "BEGIN;", 0, 0, 0);

  /* 批量插入 */
  for(int i=0; i<n; i++){
    sqlite3_exec(db, "INSERT INTO t VALUES(?);", 0, 0, 0);
  }

  /* 提交(只加密一次WAL) */
  sqlite3_exec(db, "COMMIT;", 0, 0, 0);
}

/*
** 2. 调整页面大小
** 更大的页面减少加解密开销
*/
void set_page_size(
  sqlite3 *db,
  int page_size
){
  char *zSql = sqlite3_mprintf(
    "PRAGMA page_size = %d;", page_size
  );
  sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);
}

/*
** 3. 减少KDF迭代次数
** 在安全性和性能间权衡
*/
void set_kdf_iter(
  sqlite3 *db,
  int iter
){
  char *zSql = sqlite3_mprintf(
    "PRAGMA kdf_iter = %d;", iter
  );
  sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);
}

/*
** 4. 使用内存缓存
** 避免重复加解密
*/
void set_cache_size(
  sqlite3 *db,
  int cache_size
){
  char *zSql = sqlite3_mprintf(
    "PRAGMA cache_size = -%d;", cache_size
  );
  sqlite3_exec(db, zSql, 0, 0, 0);
  sqlite3_free(zSql);
}
```

### 性能测试

```c
/*
** 性能基准测试
*/
void benchmark_encryption(
  const char *zDb,
  const char *zKey
){
  sqlite3 *db;
  int i;
  time_t tStart, tEnd;

  /* 测试1: 插入性能 */
  time(&tStart);

  sqlite3_open(zDb, &db);
  sqlite3_key(db, zKey, strlen(zKey));

  sqlite3_exec(db, "BEGIN;", 0, 0, 0);

  for(i=0; i<10000; i++){
    sqlite3_exec(db, "INSERT INTO t VALUES(?);", 0, 0, 0);
  }

  sqlite3_exec(db, "COMMIT;", 0, 0, 0);
  sqlite3_close(db);

  time(&tEnd);

  printf("10000次插入耗时: %ld秒\n", (long)(tEnd - tStart));

  /* 测试2: 查询性能 */
  /* ... */
}
```

---

## 实战案例

### 案例1: 创建加密数据库

```c
/*
** 创建加密数据库
*/
#include <sqlite3.h>
#include <sqlcipher/sqlite3.h>

int create_encrypted_db(
  const char *zFile,
  const char *zPassword
){
  sqlite3 *db;
  int rc;

  /* 1. 打开数据库 */
  rc = sqlite3_open(zFile, &db);
  if( rc!=SQLITE_OK ) return rc;

  /* 2. 设置密钥 */
  rc = sqlite3_key(db, zPassword, strlen(zPassword));
  if( rc!=SQLITE_OK ){
    sqlite3_close(db);
    return rc;
  }

  /* 3. 创建表 */
  rc = sqlite3_exec(db,
    "CREATE TABLE users ("
    "  id INTEGER PRIMARY KEY,"
    "  username TEXT NOT NULL,"
    "  password TEXT NOT NULL"
    ");",
    0, 0, 0
  );

  if( rc!=SQLITE_OK ){
    fprintf(stderr, "Error: %s\n", sqlite3_errmsg(db));
  }

  /* 4. 关闭 */
  sqlite3_close(db);

  return rc;
}
```

### 案例2: 密钥管理

```c
/*
** 安全的密钥管理
*/
#include <sqlite3.h>
#include <openssl/rand.h>
#include <openssl/evp.h>

/* 从安全来源生成密钥 */
int generate_key(
  unsigned char *key,
  int key_len
){
  /* 使用OpenSSL随机数生成器 */
  if( RAND_bytes(key, key_len)!=1 ){
    return 0;
  }
  return 1;
}

/* 从密码派生密钥 */
int derive_key(
  const char *zPassword,
  int nPassword,
  const unsigned char *salt,
  int nSalt,
  int iter,
  unsigned char *key,
  int nKey
){
  /* PBKDF2-HMAC-SHA256 */
  int rc = PKCS5_PBKDF2_HMAC(
    zPassword, nPassword,
    salt, nSalt,
    iter,
    EVP_sha256(),
    nKey, key
  );

  return (rc==1) ? 0 : -1;
}

/* 存储盐值(可以明文存储) */
void store_salt(
  const char *zDb,
  const unsigned char *salt,
  int nSalt
){
  char *zHex;
  int i;

  /* 转换为hex */
  zHex = sqlite3_malloc(nSalt * 2 + 1);
  for(i=0; i<nSalt; i++){
    sprintf(&zHex[i*2], "%02x", salt[i]);
  }

  /* 存储(可以明文,因为需要用它派生密钥) */
  /* ... */

  sqlite3_free(zHex);
}
```

### 案例3: 密钥轮换

```c
/*
** 定期密钥轮换
** 提高安全性
*/
int rotate_key(
  const char *zFile,
  const char *zOldKey,
  const char *zNewKey
){
  sqlite3 *db;
  int rc;

  /* 1. 打开数据库(旧密钥) */
  rc = sqlite3_open(zFile, &db);
  if( rc!=SQLITE_OK ) return rc;

  sqlite3_key(db, zOldKey, strlen(zOldKey));

  /* 2. 设置新密钥 */
  rc = sqlite3_rekey(db, zNewKey, strlen(zNewKey));

  if( rc!=SQLITE_OK ){
    fprintf(stderr, "Rekey failed: %s\n", sqlite3_errmsg(db));
  }

  /* 3. 关闭 */
  sqlite3_close(db);

  return rc;
}

/* 定期轮换计划 */
void scheduled_key_rotation(
  const char *zFile,
  int interval_days
){
  char zOldKey[256], zNewKey[256];

  while( 1 ){
    /* 等待间隔 */
    sleep(interval_days * 24 * 3600);

    /* 生成新密钥 */
    read_secure_key(zNewKey, sizeof(zNewKey));

    /* 执行轮换 */
    if( rotate_key(zFile, zOldKey, zNewKey)==0 ){
      printf("密钥轮换成功\n");
      memcpy(zOldKey, zNewKey, sizeof(zOldKey));
    }else{
      printf("密钥轮换失败\n");
    }
  }
}
```

---

## 源码位置参考

### 核心源文件

| 文件 | 描述 |
|------|------|
| ext/crypto/crypto.c | SQLCipher加密实现 |
| src/pager.c | Pager层加密集成 |
| src/test_vfs.c | VFS加密示例 |
| src/sqliteInt.h | Codec接口 |

### 关键函数

**源码位置：src/**


int sqlite3_key(sqlite3*, const void *zKey, int nKey);
int sqlite3_rekey(sqlite3*, const void *zKey, int nKey);

---

## 延伸阅读

- [VFS虚拟文件系统实现详解.md](./VFS虚拟文件系统实现详解.md) - VFS架构
- [WAL检查点与崩溃恢复完全解析.md](./WAL检查点与崩溃恢复完全解析.md) - WAL恢复
- [数据库文件格式完整解析.md](./数据库文件格式完整解析.md) - 页面格式
- [SQLite会话扩展实现完全解析.md](./SQLite会话扩展实现完全解析.md) - 同步机制

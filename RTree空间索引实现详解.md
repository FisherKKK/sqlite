# RTree空间索引实现详解

> 深入理解SQLite R*Tree扩展的空间索引算法、数据结构和查询优化

---

## 目录

1. [RTree概述](#rtree概述)
2. [R树数据结构](#r树数据结构)
3. [R树构建算法](#r树构建算法)
4. [空间查询实现](#空间查询实现)
5. [R树插入与删除](#r树插入与删除)
6. [R树分裂算法](#r树分裂算法)
7. [性能优化策略](#性能优化策略)
8. [源码位置参考](#源码位置参考)

---

## RTree概述

### 什么是R树

R树是一种用于空间数据访问的树形索引结构，类似于B树，但用于多维空间数据。R*Tree是R树的优化版本，提供了更好的空间利用率和查询性能。

```
┌──────────────────────────────────────────────────────────────┐
│                      R树 vs B树                                │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  B树:                     R树:                               │
│  ┌─────────┐              ┌───────────────┐                  │
│  │ [1-100] │              │  Root(MBR)    │                  │
│  └────┬────┘              │   ┌─────┐     │                  │
│       │                  │   │MBR1 │     │                  │
│  ┌────┴────┐              │   └──┬──┘     │                  │
│  │[1-50]   │              │      │        │                  │
│  │[51-100] │              │   ┌──┴──┐     │                  │
│  └────┬────┘              │   │MBR2 │     │                  │
│       │                  │   └─────┘     │                  │
│  ┌────┴────┐              └───────────────┘                  │
│  │ 1,2,3...│                                                    │
│  └─────────┘              一维: 精确匹配      二维: 空间范围    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### SQLite R*Tree特点

**源码位置：ext/rtree/rtree.c**

```sql
-- 创建RTree索引
CREATE VIRTUAL TABLE demo_index USING rtree(
    id,              -- 整数主键
    minX, maxX,     -- X坐标范围
    minY, maxY      -- Y坐标范围
);

-- 插入空间数据
INSERT INTO demo_index VALUES(1, -10, 10, -5, 5);

-- 空间查询
SELECT * FROM demo_index
WHERE minX >= -5 AND maxX <= 5
  AND minY >= -3 AND maxY <= 3;
```

**核心特性**：
- 支持二维到五维空间索引
- 基于R*Tree算法（优化的R树）
- 最小边界矩形（MBR）索引
- 范围查询和KNN查询
- 虚拟表接口实现

---

## R树数据结构

### MBR（最小边界矩形）

**源码位置：ext/rtree/rtree.h**

```c
/*
** R树节点结构
** 源码位置: ext/rtree/rtree.h:100+
*/

/* 坐标维度 (2-5维) */
#ifndef RTREE_MAX_DIMENSIONS
#define RTREE_MAX_DIMENSIONS 5
#endif

/* R树节点 */
typedef struct RtreeNode RtreeNode;
struct RtreeNode {
    RtreeNode *pParent;    /* 父节点 */
    i64 iNode;             /* 节点ID */
    int nRef;              /* 引用计数 */
    u8 *zData;             /* 节点数据 */
    u8 nData;              /* 数据大小 */
};

/* R树单元格（Cell）- 存储MBR */
typedef struct RtreeCell RtreeCell;
struct RtreeCell {
    i64 iRowid;            /* 行ID */
    /* aCoord[0] = minX, aCoord[1] = maxX
     * aCoord[2] = minY, aCoord[3] = maxY
     * ...
     */
    RtreeCoord aCoord[RTREE_MAX_DIMENSIONS*2];
};

/* 坐标值（使用浮点数或整数） */
typedef struct RtreeCoord RtreeCoord;
union RtreeCoord {
    float f;               /* 浮点坐标 */
    int i;                 /* 整数坐标 */
};

/* R树结构 */
typedef struct Rtree Rtree;
struct Rtree {
    sqlite3_vtab base;     /* 虚拟表基类 */
    sqlite3 *db;           /* 数据库连接 */
    int nDim;              /* 维度数 (2-5) */
    int nBytesPerCell;     /* 每个单元格的字节数 */
    u8 eCoordType;         /* 坐标类型 (整数/浮点) */
    i64 nRowEst;           /* 估计行数 */
    int depth;             /* 树深度 */
    RtreeNode *pNode;      /* 节点缓存 */
};
```

### R树内存结构

```
┌──────────────────────────────────────────────────────────────┐
│                    R树内存结构示例                             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  示例: 2维空间，6个矩形对象                                    │
│                                                              │
│           R0 (Root MBR)                                      │
│      ┌──────────────────────────────┐                        │
│      │                              │                        │
│      │   ┌─────────┐  R1           │                        │
│      │   │ R2 ┌───┐│                │                        │
│      │   │    │R3 ││                │                        │
│      │   └────┴───┘│                │                        │
│      │              │                │                        │
│      │         R4   │                │                        │
│      └──────────────────────────────┘                        │
│                                                              │
│  树结构:                                                      │
│  ┌─────────────────────────────────┐                        │
│  │ Level 0: Root (内部节点)         │                        │
│  │   MBR: [minX, maxX, minY, maxY]  │                        │
│  │   Children: R1, R4               │                        │
│  └─────────────────────────────────┘                        │
│              │                       │                        │
│  ┌───────────────────┐  ┌───────────────────┐               │
│  │ Level 1: R1       │  │ Level 1: R4       │               │
│  │   MBR: [...]     │  │   MBR: [...]     │               │
│  │   Children:      │  │   Children:      │               │
│  │     R2, R3       │  │     (叶子)        │               │
│  └───────────────────┘  └───────────────────┘               │
│        │      │                                             │
│  ┌───────┐ ┌──────┐                                       │
│  │ R2    │ │ R3   │  (叶子节点 - 包含实际对象)               │
│  │(叶子) │ │(叶子)│                                         │
│  └───────┘ └──────┘                                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### R树节点格式

**源码位置：ext/rtree/rtree.c:200+**

```c
/*
** R树节点数据格式
** 源码位置: ext/rtree/rtree.c:200+
*/

/* 节点头部格式 */
#define RTREE_NODE_HEADER_SIZE 4  /* 字节 */

/* 节点类型标志 */
#define RTREE_IS_LEAF(p) ((p)->zData[0] == 1)

/* 节点中的单元格数量 */
#define RTREE_CELL_COUNT(p) (                                                           \
    ((p)->nData - RTREE_NODE_HEADER_SIZE) / ((p)->pRtree->nBytesPerCell)                \
)

/* 读取单元格 */
static void nodeGetCell(
    Rtree *pRtree,
    RtreeNode *pNode,
    int iCell,
    RtreeCell *pCell
){
    u8 *pData;
    pCell->iRowid = nodeGetRowid(pRtree, pNode, iCell);

    pData = pNode->zData + RTREE_NODE_HEADER_SIZE
                      + iCell * pRtree->nBytesPerCell;
    memcpy(pCell->aCoord, pData, pRtree->nDim * 2 * sizeof(RtreeCoord));
}

/* 写入单元格 */
static void nodePutCell(
    Rtree *pRtree,
    RtreeNode *pNode,
    int iCell,
    RtreeCell *pCell
){
    u8 *pData;

    nodeWriteRowid(pRtree, pNode, iCell, pCell->iRowid);

    pData = pNode->zData + RTREE_NODE_HEADER_SIZE
                      + iCell * pRtree->nBytesPerCell;
    memcpy(pData, pCell->aCoord, pRtree->nDim * 2 * sizeof(RtreeCoord));
}
```

---

## R树构建算法

### R*Tree插入算法

```
┌──────────────────────────────────────────────────────────────┐
│                 R*Tree插入算法流程                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  输入: 新矩形对象 R                                           │
│                                                              │
│  1. 选择插入叶子节点 (ChooseLeaf)                             │
│     ┌────────────────────────────────┐                      │
│     │ 从根节点开始                    │                      │
│     │   ↓                             │                      │
│     │ 对于每个节点:                    │                      │
│     │   计算插入R后的面积增长          │                      │
│     │   选择面积增长最小的子节点       │                      │
│     │   递归向下直到叶子节点            │                      │
│     └────────────────────────────────┘                      │
│                ↓                                             │
│  2. 插入到叶子节点                                            │
│     ┌────────────────────────────────┐                      │
│     │ 如果叶子节点未满:                │                      │
│     │   直接插入R                     │                      │
│     │                                │                      │
│     │ 如果叶子节点已满:                │                      │
│     │   执行分裂算法 (SplitNode)       │                      │
│     └────────────────────────────────┘                      │
│                ↓                                             │
│  3. 向上调整MBR (AdjustTree)                                  │
│     ┌────────────────────────────────┐                      │
│     │ 从叶子节点向上遍历到根:          │                      │
│     │   更新每个节点的MBR              │                      │
│     │   如果节点溢出则分裂             │                      │
│     └────────────────────────────────┘                      │
│                ↓                                             │
│  4. 必要时增加树高度                                           │
│     ┌────────────────────────────────┐                      │
│     │ 如果根节点分裂:                  │                      │
│     │   创建新的根节点                 │                      │
│     │   高度+1                       │                      │
│     └────────────────────────────────┘                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 选择叶子节点算法

**源码位置：ext/rtree/rtree.c:500+**

```c
/*
** 选择最佳叶子节点
** 使用R*Tree的启发式算法
** 源码位置: ext/rtree/rtree.c:500+
*/
static int ChooseLeaf(
    Rtree *pRtree,
    RtreeCell *pCell,
    RtreeNode **ppLeaf
){
    int ii;
    RtreeNode *pNode = pRtree->pNode;  /* 从根节点开始 */

    while( !RTREE_IS_LEAF(pNode) ){
        int iBest = 0;
        float fMinGrowth = 0.0;
        float fMinArea = 0.0;

        /* 遍历所有子节点 */
        for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
            RtreeCell cell;
            float growth;
            float area;

            /* 获取子节点MBR */
            nodeGetCell(pRtree, pNode, ii, &cell);

            /* 计算插入后的面积增长 */
            growth = areaGrowth(pRtree, &cell, pCell);

            /* 计算当前MBR面积 */
            area = cellArea(pRtree, &cell);

            /* 选择增长最小的节点 */
            if( ii==0 || growth<fMinGrowth ||
                (growth==fMinGrowth && area<fMinArea) ){
                iBest = ii;
                fMinGrowth = growth;
                fMinArea = area;
            }
        }

        /* 加载最佳子节点 */
        pNode = nodeLoadChild(pRtree, pNode, iBest);
    }

    *ppLeaf = pNode;
    return SQLITE_OK;
}

/*
** 计算面积增长
** 插入pCell后，cell的MBR会扩大多少
*/
static float areaGrowth(
    Rtree *pRtree,
    RtreeCell *cell,
    RtreeCell *pCell
){
    int ii;
    float fUnion = 1.0;
    float fCurrent = 1.0;

    /* 计算并集MBR面积 */
    for(ii=0; ii<pRtree->nDim; ii++){
        float f1 = MIN(cell->aCoord[ii*2], pCell->aCoord[ii*2]);
        float f2 = MAX(cell->aCoord[ii*2+1], pCell->aCoord[ii*2+1]);
        fUnion *= (f2 - f1);
    }

    /* 计算当前MBR面积 */
    for(ii=0; ii<pRtree->nDim; ii++){
        fCurrent *= (cell->aCoord[ii*2+1] - cell->aCoord[ii*2]);
    }

    /* 返回增长量 */
    return (fUnion - fCurrent);
}

/*
** 计算MBR面积
*/
static float cellArea(Rtree *pRtree, RtreeCell *pCell){
    int ii;
    float fArea = 1.0;

    for(ii=0; ii<pRtree->nDim; ii++){
        fArea *= (pCell->aCoord[ii*2+1] - pCell->aCoord[ii*2]);
    }

    return fArea;
}
```

### 调整树算法

**源码位置：ext/rtree/rtree.c:700+**

```c
/*
** 调整树（从叶子到根更新MBR）
** 源码位置: ext/rtree/rtree.c:700+
*/
static int AdjustTree(
    Rtree *pRtree,
    RtreeNode *pNode,
    RtreeNode **ppLeaf
){
    RtreeNode *p = pNode;
    int rc = SQLITE_OK;

    /* 从叶子节点向上遍历 */
    while( p && p->iNode!=1 ){
        RtreeNode *pParent = nodeParent(pRtree, p);
        if( pParent==0 ) return SQLITE_CORRUPT;

        /* 更新父节点的MBR */
        rc = updateParentMBR(pRtree, p, pParent);
        if( rc!=SQLITE_OK ) break;

        /* 如果父节点溢出，需要分裂 */
        if( RTREE_CELL_COUNT(pParent)>RTREE_MAXCELLS(pRtree) ){
            rc = SplitNode(pRtree, pParent, ppLeaf);
            if( rc!=SQLITE_OK ) break;
        }

        p = pParent;
    }

    return rc;
}

/*
** 更新父节点MBR
*/
static int updateParentMBR(
    Rtree *pRtree,
    RtreeNode *pChild,
    RtreeNode *pParent
){
    int ii, jj;
    RtreeCell cell;

    /* 查找指向pChild的单元格 */
    for(ii=0; ii<RTREE_CELL_COUNT(pParent); ii++){
        i64 iRowid;
        nodeGetCell(pRtree, pParent, ii, &cell);
        if( cell.iRowid==pChild->iNode ){
            /* 重新计算pChild的MBR */
            cellUnion(pRtree, &cell, pChild);
            /* 更新父节点的MBR */
            nodePutCell(pRtree, pParent, ii, &cell);
            return SQLITE_OK;
        }
    }

    return SQLITE_CORRUPT;
}

/*
** 计算单元格的并集MBR
*/
static void cellUnion(
    Rtree *pRtree,
    RtreeCell *pTarget,
    RtreeNode *pNode
){
    int ii, jj;
    RtreeCell cell;

    /* 初始化为目标单元格 */
    memcpy(pTarget->aCoord, pTarget->aCoord,
           pRtree->nDim * 2 * sizeof(RtreeCoord));

    /* 与所有子节点的MBR取并集 */
    for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
        nodeGetCell(pRtree, pNode, ii, &cell);
        for(jj=0; jj<pRtree->nDim; jj++){
            pTarget->aCoord[jj*2] = MIN(pTarget->aCoord[jj*2],
                                        cell.aCoord[jj*2]);
            pTarget->aCoord[jj*2+1] = MAX(pTarget->aCoord[jj*2+1],
                                          cell.aCoord[jj*2+1]);
        }
    }
}
```

---

## 空间查询实现

### 范围查询算法

```
┌──────────────────────────────────────────────────────────────┐
│                  R树范围查询流程                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  查询: 找到与矩形Q相交的所有对象                               │
│                                                              │
│  ┌──────────────────────────────────┐                       │
│  │  1. 从根节点开始                   │                       │
│  │     Stack = [Root]                │                       │
│  └──────────────┬───────────────────┘                       │
│                 ↓                                             │
│  ┌──────────────────────────────────┐                       │
│  │  2. 深度优先遍历                  │                       │
│  │     while Stack not empty:       │                       │
│  │       Node = Stack.pop()         │                       │
│  │                                 │                       │
│  │       if Node is leaf:           │                       │
│  │         检查所有对象               │                       │
│  │         if Object intersects Q:   │                       │
│  │           Result.add(Object)     │                       │
│  │                                 │                       │
│  │       else:                      │                       │
│  │         for each Child:          │                       │
│  │           if Child intersects Q: │                       │
│  │             Stack.push(Child)    │                       │
│  └──────────────────────────────────┘                       │
│                 ↓                                             │
│  3. 返回结果集                                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 范围查询实现

**源码位置：ext/rtree/rtree.c:900+**

```c
/*
** R树范围查询
** 源码位置: ext/rtree/rtree.c:900+
*/
static int rtreeQuery(
    Rtree *pRtree,
    RtreeConstraint *aConstraint,
    int nConstraint,
    RtreeCursor *pCursor
){
    RtreeNode *pRoot;
    int ii;
    int rc = SQLITE_OK;

    /* 加载根节点 */
    rc = nodeAcquire(pRtree, 1, 0, &pRoot);
    if( rc!=SQLITE_OK ) return rc;

    /* 初始化游标栈 */
    pCursor->anQueue = sqlite3_malloc64(sizeof(int)*pRtree->iDepth);
    pCursor->iQueue = 0;
    pCursor->anQueue[pCursor->iQueue++] = 1;

    /* 深度优先搜索 */
    while( pCursor->iQueue>0 ){
        RtreeNode *pNode;
        int iNode = pCursor->anQueue[--pCursor->iQueue];

        /* 加载节点 */
        rc = nodeAcquire(pRtree, iNode, 0, &pNode);
        if( rc!=SQLITE_OK ) break;

        if( RTREE_IS_LEAF(pNode) ){
            /* 叶子节点：检查所有对象 */
            for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
                RtreeCell cell;
                nodeGetCell(pRtree, pNode, ii, &cell);

                /* 检查是否满足约束 */
                if( testConstraint(pRtree, &cell, aConstraint, nConstraint) ){
                    /* 返回匹配对象 */
                    pCursor->point.id = cell.iRowid;
                    return SQLITE_OK;
                }
            }
        } else {
            /* 内部节点：递归搜索子节点 */
            for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
                RtreeCell cell;
                nodeGetCell(pRtree, pNode, ii, &cell);

                /* 检查MBR是否与查询矩形相交 */
                if( testConstraint(pRtree, &cell, aConstraint, nConstraint) ){
                    /* 将子节点加入搜索队列 */
                    pCursor->anQueue[pCursor->iQueue++] = cell.iRowid;
                }
            }
        }

        nodeRelease(pRtree, pNode);
    }

    return rc;
}

/*
** 测试单元格是否满足约束
*/
static int testConstraint(
    Rtree *pRtree,
    RtreeCell *pCell,
    RtreeConstraint *aConstraint,
    int nConstraint
){
    int ii;

    for(ii=0; ii<nConstraint; ii++){
        RtreeConstraint *p = &aConstraint[ii];
        RtreeCoord *pCoord = pCell->aCoord + p->iCoord;

        switch( p->op ){
            case RTREE_EQ:  /* 等于 */
                if( pCoord->f!=p->fValue ) return 0;
                break;
            case RTREE_LT:  /* 小于 */
                if( pCoord->f>=p->fValue ) return 0;
                break;
            case RTREE_LE:  /* 小于等于 */
                if( pCoord->f>p->fValue ) return 0;
                break;
            case RTREE_GT:  /* 大于 */
                if( pCoord->f<=p->fValue ) return 0;
                break;
            case RTREE_GE:  /* 大于等于 */
                if( pCoord->f<p->fValue ) return 0;
                break;
        }
    }

    return 1;
}
```

### KNN查询（最近邻查询）

**源码位置：ext/rtree/rtree.c:1100+**

```c
/*
** KNN查询 - 找到距离查询点最近的K个对象
** 源码位置: ext/rtree/rtree.c:1100+
*/

/* KNN上下文 */
typedef struct RtreeKnnCtx RtreeKnnCtx;
struct RtreeKnnCtx {
    RtreeCoord *aCoord;     /* 查询点坐标 */
    int nDim;               /* 维度数 */
    sqlite3_int64 *aRowid;  /* 结果行ID数组 */
    float *aDistance;       /* 距离数组 */
    int nElem;              /* 数组元素数 */
    int nMax;               /* 最大容量 */
};

/*
** KNN查询实现
*/
static int rtreeKnn(
    Rtree *pRtree,
    RtreeKnnCtx *pKnn,
    RtreeCursor *pCursor
){
    RtreeNode *pRoot;
    int rc = SQLITE_OK;

    /* 加载根节点 */
    rc = nodeAcquire(pRtree, 1, 0, &pRoot);
    if( rc!=SQLITE_OK ) return rc;

    /* 使用优先队列进行最佳优先搜索 */
    rtreeKnnBestFirst(pRtree, pRoot, pKnn);

    return rc;
}

/*
** 最佳优先搜索
*/
static void rtreeKnnBestFirst(
    Rtree *pRtree,
    RtreeNode *pNode,
    RtreeKnnCtx *pKnn
){
    int ii;

    if( RTREE_IS_LEAF(pNode) ){
        /* 叶子节点：计算所有对象的距离 */
        for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
            RtreeCell cell;
            float fDist;

            nodeGetCell(pRtree, pNode, ii, &cell);
            fDist = pointCellDistance(pKnn->aCoord, &cell, pKnn->nDim);

            /* 插入到结果数组（保持K个最小） */
            knnInsert(pKnn, cell.iRowid, fDist);
        }
    } else {
        /* 内部节点：按最小距离排序子节点 */
        RtreeNode **apChild = malloc(RTREE_CELL_COUNT(pNode) * sizeof(RtreeNode*));
        float *afDist = malloc(RTREE_CELL_COUNT(pNode) * sizeof(float));

        /* 计算所有子节点的最小距离 */
        for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
            RtreeCell cell;
            nodeGetCell(pRtree, pNode, ii, &cell);
            afDist[ii] = pointCellDistance(pKnn->aCoord, &cell, pKnn->nDim);
        }

        /* 按距离排序 */
        sortWithDistance(apChild, afDist, RTREE_CELL_COUNT(pNode));

        /* 递归搜索 */
        for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
            rtreeKnnBestFirst(pRtree, apChild[ii], pKnn);
        }

        free(apChild);
        free(afDist);
    }
}

/*
** 计算点到单元格的最小距离
*/
static float pointCellDistance(
    RtreeCoord *aPoint,
    RtreeCell *pCell,
    int nDim
){
    int ii;
    float fDist = 0.0;

    for(ii=0; ii<nDim; ii++){
        float fMin = pCell->aCoord[ii*2];
        float fMax = pCell->aCoord[ii*2+1];
        float fValue = aPoint[ii].f;

        if( fValue<fMin ){
            fDist += (fMin - fValue) * (fMin - fValue);
        } else if( fValue>fMax ){
            fDist += (fValue - fMax) * (fValue - fMax);
        }
    }

    return sqrtf(fDist);
}

/*
** 插入到KNN结果数组
*/
static void knnInsert(
    RtreeKnnCtx *pKnn,
    sqlite3_int64 iRowid,
    float fDist
){
    int ii;

    if( pKnn->nElem < pKnn->nMax ){
        /* 数组未满，直接插入 */
        pKnn->aRowid[pKnn->nElem] = iRowid;
        pKnn->aDistance[pKnn->nElem++] = fDist;
    } else {
        /* 数组已满，替换最大的距离 */
        int iMax = 0;
        for(ii=1; ii<pKnn->nMax; ii++){
            if( pKnn->aDistance[ii] > pKnn->aDistance[iMax] ){
                iMax = ii;
            }
        }
        if( fDist < pKnn->aDistance[iMax] ){
            pKnn->aRowid[iMax] = iRowid;
            pKnn->aDistance[iMax] = fDist;
        }
    }
}
```

---

## R树插入与删除

### 插入操作

**源码位置：ext/rtree/rtree.c:1300+**

```c
/*
** R树插入操作
** 源码位置: ext/rtree/rtree.c:1300+
*/
static int rtreeInsert(
    Rtree *pRtree,
    sqlite3_int64 iRowid,
    RtreeCoord *aCoord
){
    RtreeNode *pLeaf;
    RtreeCell cell;
    int rc = SQLITE_OK;

    /* 构建单元格 */
    cell.iRowid = iRowid;
    memcpy(cell.aCoord, aCoord, pRtree->nDim * 2 * sizeof(RtreeCoord));

    /* 1. 选择叶子节点 */
    rc = ChooseLeaf(pRtree, &cell, &pLeaf);
    if( rc!=SQLITE_OK ) return rc;

    /* 2. 插入到叶子节点 */
    if( RTREE_CELL_COUNT(pLeaf) < RTREE_MAXCELLS(pRtree) ){
        /* 叶子节点未满，直接插入 */
        int iCell = RTREE_CELL_COUNT(pLeaf);
        nodePutCell(pRtree, pLeaf, iCell, &cell);
        pLeaf->nData += pRtree->nBytesPerCell;
    } else {
        /* 叶子节点已满，需要分裂 */
        rc = SplitNode(pRtree, pLeaf, &pLeaf);
        if( rc!=SQLITE_OK ) return rc;
        /* 重新插入到分裂后的节点 */
        nodePutCell(pRtree, pLeaf, RTREE_CELL_COUNT(pLeaf), &cell);
    }

    /* 3. 调整树 */
    rc = AdjustTree(pRtree, pLeaf, &pLeaf);

    return rc;
}
```

### 删除操作

**源码位置：ext/rtree/rtree.c:1400+**

```c
/*
** R树删除操作
** 源码位置: ext/rtree/rtree.c:1400+
*/
static int rtreeDelete(
    Rtree *pRtree,
    sqlite3_int64 iRowid
){
    RtreeNode *pLeaf;
    int ii, rc = SQLITE_OK;

    /* 1. 查找包含iRowid的叶子节点 */
    rc = findLeaf(pRtree, iRowid, &pLeaf);
    if( rc!=SQLITE_OK ) return rc;
    if( pLeaf==0 ) return SQLITE_NOTFOUND;

    /* 2. 从叶子节点中删除 */
    for(ii=0; ii<RTREE_CELL_COUNT(pLeaf); ii++){
        RtreeCell cell;
        nodeGetCell(pRtree, pLeaf, ii, &cell);
        if( cell.iRowid==iRowid ){
            /* 删除单元格（通过覆盖删除） */
            int jj;
            for(jj=ii+1; jj<RTREE_CELL_COUNT(pLeaf); jj++){
                RtreeCell cellNext;
                nodeGetCell(pRtree, pLeaf, jj, &cellNext);
                nodePutCell(pRtree, pLeaf, jj-1, &cellNext);
            }
            pLeaf->nData -= pRtree->nBytesPerCell;
            break;
        }
    }

    /* 3. 调整树（可能需要合并节点） */
    rc = AdjustTree(pRtree, pLeaf, &pLeaf);

    /* 4. 检查是否需要合并 */
    if( RTREE_CELL_COUNT(pLeaf) < RTREE_MINCELLS(pRtree) ){
        rc = CondenseTree(pRtree, pLeaf);
    }

    return rc;
}

/*
** 查找包含指定行ID的叶子节点
*/
static int findLeaf(
    Rtree *pRtree,
    sqlite3_int64 iRowid,
    RtreeNode **ppLeaf
){
    RtreeNode *pRoot;
    int rc;

    rc = nodeAcquire(pRtree, 1, 0, &pRoot);
    if( rc!=SQLITE_OK ) return rc;

    return findLeafRecursive(pRtree, pRoot, iRowid, ppLeaf);
}

/*
** 递归查找叶子节点
*/
static int findLeafRecursive(
    Rtree *pRtree,
    RtreeNode *pNode,
    sqlite3_int64 iRowid,
    RtreeNode **ppLeaf
){
    int ii, rc;

    if( RTREE_IS_LEAF(pNode) ){
        /* 叶子节点，检查是否包含iRowid */
        for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
            RtreeCell cell;
            nodeGetCell(pRtree, pNode, ii, &cell);
            if( cell.iRowid==iRowid ){
                *ppLeaf = pNode;
                return SQLITE_OK;
            }
        }
        *ppLeaf = 0;
        return SQLITE_NOTFOUND;
    } else {
        /* 内部节点，递归搜索子节点 */
        for(ii=0; ii<RTREE_CELL_COUNT(pNode); ii++){
            RtreeCell cell;
            RtreeNode *pChild;

            nodeGetCell(pRtree, pNode, ii, &cell);
            rc = nodeAcquire(pRtree, cell.iRowid, 0, &pChild);
            if( rc!=SQLITE_OK ) return rc;

            rc = findLeafRecursive(pRtree, pChild, iRowid, ppLeaf);
            if( rc==SQLITE_OK || rc==SQLITE_NOTFOUND ){
                return rc;
            }
        }
        return SQLITE_NOTFOUND;
    }
}

/*
** 压缩树（合并下溢节点）
*/
static int CondenseTree(
    Rtree *pRtree,
    RtreeNode *pNode
){
    RtreeNode *pParent;

    while( pNode->iNode!=1 ){
        pParent = nodeParent(pRtree, pNode);

        if( RTREE_CELL_COUNT(pNode) < RTREE_MINCELLS(pRtree) ){
            /* 节点下溢，需要合并或重新分配 */
            RtreeNode *pSibling;

            /* 找到一个兄弟节点 */
            pSibling = findSibling(pRtree, pParent, pNode);
            if( pSibling ){
                if( RTREE_CELL_COUNT(pNode) + RTREE_CELL_COUNT(pSibling)
                    <= RTREE_MAXCELLS(pRtree) ){
                    /* 合并节点 */
                    mergeNodes(pRtree, pNode, pSibling);
                } else {
                    /* 重新分配单元格 */
                    redistributeCells(pRtree, pNode, pSibling);
                }
            }
        }

        pNode = pParent;
    }

    return SQLITE_OK;
}
```

---

## R树分裂算法

### R*Tree分裂算法（Quadratic Split）

**源码位置：ext/rtree/rtree.c:1600+**

```c
/*
** R*Tree节点分裂算法
** 使用二次分裂算法（Quadratic Split）
** 源码位置: ext/rtree/rtree.c:1600+
*/
static int SplitNode(
    Rtree *pRtree,
    RtreeNode *pNode,
    RtreeNode **ppNew
){
    RtreeNode *pNew;
    RtreeCell *aCell;
    int nCell = RTREE_CELL_COUNT(pNode);
    int ii, rc = SQLITE_OK;

    /* 分配新节点 */
    rc = nodeNew(pRtree, &pNew);
    if( rc!=SQLITE_OK ) return rc;

    /* 提取所有单元格 */
    aCell = sqlite3_malloc64(nCell * pRtree->nBytesPerCell);
    for(ii=0; ii<nCell; ii++){
        nodeGetCell(pRtree, pNode, ii, &aCell[ii]);
    }

    /* 执行分裂算法 */
    rc = SplitNodeQuadratic(pRtree, aCell, nCell, pNode, pNew);

    sqlite3_free(aCell);
    *ppNew = pNew;
    return rc;
}

/*
** 二次分裂算法
** 1. 选择两个种子单元格（最远的两个）
** 2. 逐个将剩余单元格分配到两个组
*/
static int SplitNodeQuadratic(
    Rtree *pRtree,
    RtreeCell *aCell,
    int nCell,
    RtreeNode *pGroup1,
    RtreeNode *pGroup2
){
    int iSeed1 = 0, iSeed2 = 0;
    int ii, jj;
    RtreeCell cell1, cell2;
    int *aGroup;

    /* 1. 选择种子 */
    PickSeeds(pRtree, aCell, nCell, &iSeed1, &iSeed2);

    /* 初始化两个组 */
    cell1 = aCell[iSeed1];
    cell2 = aCell[iSeed2];
    nodePutCell(pRtree, pGroup1, 0, &cell1);
    nodePutCell(pRtree, pGroup2, 0, &cell2);

    /* 分配标记：0=未分配, 1=组1, 2=组2 */
    aGroup = sqlite3_malloc64(nCell * sizeof(int));
    memset(aGroup, 0, nCell * sizeof(int));
    aGroup[iSeed1] = 1;
    aGroup[iSeed2] = 2;

    /* 2. 分配剩余单元格 */
    for(ii=0; ii<nCell; ii++){
        if( aGroup[ii]==0 ){
            /* 计算分配到组1和组2的面积增长 */
            float fGrowth1, fGrowth2;
            RtreeCell cellTemp;
            int iGroup;

            /* 当前单元格 */
            RtreeCell cell = aCell[ii];

            /* 计算分配到组1的增长 */
            nodeGetCell(pRtree, pGroup1,
                       RTREE_CELL_COUNT(pGroup1)-1, &cellTemp);
            fGrowth1 = areaGrowth(pRtree, &cellTemp, &cell);

            /* 计算分配到组2的增长 */
            nodeGetCell(pRtree, pGroup2,
                       RTREE_CELL_COUNT(pGroup2)-1, &cellTemp);
            fGrowth2 = areaGrowth(pRtree, &cellTemp, &cell);

            /* 选择增长较小的组 */
            if( fGrowth1 < fGrowth2 ){
                iGroup = 1;
            } else if( fGrowth1 > fGrowth2 ){
                iGroup = 2;
            } else {
                /* 增长相同，选择当前面积较小的组 */
                float fArea1 = cellArea(pRtree, &cellTemp);
                fGrowth1 = fArea1;

                nodeGetCell(pRtree, pGroup2,
                           RTREE_CELL_COUNT(pGroup2)-1, &cellTemp);
                float fArea2 = cellArea(pRtree, &cellTemp);

                iGroup = (fArea1 < fArea2) ? 1 : 2;
            }

            /* 分配到选择的组 */
            if( iGroup==1 ){
                nodePutCell(pRtree, pGroup1,
                           RTREE_CELL_COUNT(pGroup1), &cell);
            } else {
                nodePutCell(pRtree, pGroup2,
                           RTREE_CELL_COUNT(pGroup2), &cell);
            }
            aGroup[ii] = iGroup;
        }
    }

    sqlite3_free(aGroup);
    return SQLITE_OK;
}

/*
** 选择两个种子单元格
** 选择使两个MBR面积最大的两个单元格
*/
static void PickSeeds(
    Rtree *pRtree,
    RtreeCell *aCell,
    int nCell,
    int *piSeed1,
    int *piSeed2
){
    int ii, jj;
    float fMaxArea = -1.0;

    /* 遍历所有单元格对 */
    for(ii=0; ii<nCell; ii++){
        for(jj=ii+1; jj<nCell; jj++){
            RtreeCell combined;
            float fArea;

            /* 合并两个单元格 */
            cellCombine(pRtree, &aCell[ii], &aCell[jj], &combined);

            /* 计算合并后的面积 */
            fArea = cellArea(pRtree, &combined);

            /* 保留最大面积的对 */
            if( fArea > fMaxArea ){
                fMaxArea = fArea;
                *piSeed1 = ii;
                *piSeed2 = jj;
            }
        }
    }
}

/*
** 合并两个单元格
*/
static void cellCombine(
    Rtree *pRtree,
    RtreeCell *pCell1,
    RtreeCell *pCell2,
    RtreeCell *pCombined
){
    int ii;

    for(ii=0; ii<pRtree->nDim; ii++){
        pCombined->aCoord[ii*2] =
            MIN(pCell1->aCoord[ii*2], pCell2->aCoord[ii*2]);
        pCombined->aCoord[ii*2+1] =
            MAX(pCell1->aCoord[ii*2+1], pCell2->aCoord[ii*2+1]);
    }
}
```

---

## 性能优化策略

### 节点填充因子优化

```c
/*
** 节点填充因子配置
** 源码位置: ext/rtree/rtree.c:1800+
*/

/* 最小填充因子 (40%) */
#ifndef RTREE_MINCELLS
#define RTREE_MINCELLS(p) ((p)->nMaxCells * 2 / 5)
#endif

/* 最大填充因子 (100%) */
#ifndef RTREE_MAXCELLS
#define RTREE_MAXCELLS(p) ((p)->nMaxCells)
#endif

/* 节点容量 */
#define RTREE_NODE_SIZE(p) ((p)->nNodeSize)
#define RTREE_CELL_SIZE(p) ((p)->nBytesPerCell)
#define RTREE_MAX_CAPACITY(p) \
    ((RTREE_NODE_SIZE(p) - 4) / RTREE_CELL_SIZE(p))
```

### 批量插入优化

```sql
-- 批量插入优化技巧

-- 方法1: 使用事务
BEGIN;
INSERT INTO rtree_demo SELECT i, x-1, x+1, y-1, y+1
FROM generate_series(1, 10000);
COMMIT;

-- 方法2: 预排序数据
-- 按空间位置排序后插入，可以减少节点分裂
CREATE TEMP TABLE sorted_data AS
SELECT * FROM raw_data
ORDER BY minX, minY;

BEGIN;
INSERT INTO rtree_demo SELECT * FROM sorted_data;
COMMIT;
```

### 查询优化

```sql
-- 查询优化技巧

-- 1. 使用精确的边界条件
-- 不好:
SELECT * FROM rtree_demo
WHERE minX > 100 AND maxX < 200;

-- 更好: 使用闭合区间
SELECT * FROM rtree_demo
WHERE minX >= 100 AND maxX <= 200;

-- 2. 结合其他索引
CREATE TABLE items(
    id INTEGER PRIMARY KEY,
    rtree_id INTEGER,
    name TEXT,
    category TEXT
);
CREATE INDEX idx_items_category ON items(category);

-- 使用连接查询
SELECT i.*
FROM items i
JOIN rtree_demo r ON i.rtree_id = r.id
WHERE r.minX >= 100 AND r.maxX <= 200
  AND i.category = 'electronics';

-- 3. 限制结果集
SELECT * FROM rtree_demo
WHERE minX >= ? AND maxX <= ?
  AND minY >= ? AND maxY <= ?
LIMIT 100;
```

---

## 源码位置参考

### 核心源码文件

| 文件 | 描述 | 关键函数 |
|------|------|----------|
| ext/rtree/rtree.c | R*Tree核心实现 | 所有R树操作 |
| ext/rtree/rtree.h | R*Tree接口定义 | 数据结构 |
| ext/rtree/rtree1.c | 向量距离计算 | KNN查询 |
| ext/rtree/rtree2.c | 变种R树实现 | R**Tree |
| ext/rtree/sqlite3rtree.h | 公共API接口 | rtree_callback |

### 关键函数参考

```
ext/rtree/rtree.c:
├─ rtreeCreate()           - 创建R树虚拟表
├─ rtreeConnect()          - 连接R树
├─ rtreeBestIndex()        - 查询规划
├─ rtreeDisconnect()       - 断开连接
├─ rtreeOpen()             - 打开游标
├─ rtreeClose()            - 关闭游标
├─ rtreeFilter()           - 过滤数据
├─ rtreeNext()             - 下一个结果
├─ rtreeEof()              - 是否结束
├─ rtreeColumn()           - 读取列值
├─ rtreeRowid()            - 读取行ID
├─ rtreeUpdate()           - 插入/删除
├─ rtreeInsert()           - 插入实现
├─ rtreeDelete()           - 删除实现
├─ ChooseLeaf()            - 选择叶子节点
├─ SplitNode()             - 分裂节点
├─ AdjustTree()            - 调整树
├─ nodeAcquire()           - 获取节点
├─ nodeRelease()           - 释放节点
├─ nodeGetCell()           - 读取单元格
├─ nodePutCell()           - 写入单元格
└─ cellArea()              - 计算面积
```

---

## 实战案例

### 案例1：地理空间查询

```sql
-- 创建地点索引
CREATE TABLE places(
    id INTEGER PRIMARY KEY,
    name TEXT,
    latitude REAL,
    longitude REAL
);

CREATE VIRTUAL TABLE places_idx USING rtree(
    id,
    min_longitude, max_longitude,
    min_latitude, max_latitude
);

-- 插入数据（假设每个地点覆盖0.01度范围）
INSERT INTO places_idx
SELECT id, longitude-0.005, longitude+0.005,
              latitude-0.005, latitude+0.005
FROM places;

-- 查找矩形范围内的地点
SELECT p.* FROM places p, places_idx r
WHERE p.id = r.id
  AND r.min_longitude >= ?
  AND r.max_longitude <= ?
  AND r.min_latitude >= ?
  AND r.max_latitude <= ?;

-- KNN查询：找最近的5个地点
SELECT p.name,
       p.latitude,
       p.longitude,
       distance(?, ?, p.latitude, p.longitude) AS dist
FROM places p, places_idx r
WHERE p.id = r.id
ORDER BY dist
LIMIT 5;
```

### 案例2：碰撞检测

```sql
-- 游戏对象索引
CREATE TABLE game_objects(
    id INTEGER PRIMARY KEY,
    type TEXT,
    x REAL,
    y REAL,
    width REAL,
    height REAL
);

CREATE VIRTUAL TABLE objects_spatial USING rtree(
    id,
    min_x, max_x,
    min_y, max_y
);

-- 更新空间索引
UPDATE objects_spatial
SET min_x = (SELECT x - width/2 FROM game_objects WHERE id = objects_spatial.id),
    max_x = (SELECT x + width/2 FROM game_objects WHERE id = objects_spatial.id),
    min_y = (SELECT y - height/2 FROM game_objects WHERE id = objects_spatial.id),
    max_y = (SELECT y + height/2 FROM game_objects WHERE id = objects_spatial.id);

-- 检测碰撞
SELECT o1.id AS obj1, o2.id AS obj2
FROM game_objects o1, game_objects o2, objects_spatial s1, objects_spatial s2
WHERE o1.id = s1.id AND o2.id = s2.id
  AND o1.id < o2.id  -- 避免重复
  AND s1.max_x > s2.min_x AND s1.min_x < s2.max_x
  AND s1.max_y > s2.min_y AND s1.min_y < s2.max_y;
```

### 案例3：时间范围查询

```sql
-- 使用R树索引时间范围（1维R树）
CREATE VIRTUAL TABLE appointments USING rtree(
    id,
    start_time, end_time,  -- 时间戳（Unix时间）
    0, 0  -- 填充维度
);

-- 查找时间重叠的预约
SELECT a1.id AS appt1, a2.id AS appt2
FROM appointments a1, appointments a2
WHERE a1.id < a2.id
  AND a1.start_time < a2.end_time
  AND a1.end_time > a2.start_time;
```

---

## 常见问题与最佳实践

### Q1: R树 vs B树索引？

**A**: R树适用于：
- 多维范围查询
- 空间数据
- KNN查询

B树适用于：
- 精确匹配
- 一维排序
- 范围查询（单维度）

### Q2: 如何选择维度数？

**A**:
- 2维：地图、平面空间
- 3维：3D模型、高度信息
- 4-5维：时空数据（时间+3D空间）

维度越高，性能下降越明显。

### Q3: 如何优化R树性能？

**A**:
1. 使用事务批量插入
2. 预排序数据（按空间顺序）
3. 适当的页面大小（PRAGMA page_size）
4. 定期VACUUM减少碎片
5. 考虑数据分布（均匀分布最好）

---

## 延伸阅读

- [虚拟表实现深度解析.md](./虚拟表实现深度解析.md) - R*Tree虚拟表接口
- [B-tree平衡与分裂算法详解.md](./B-tree平衡与分裂算法详解.md) - B树vs R树
- [查询优化器成本估算算法详解.md](./查询优化器成本估算算法详解.md) - 查询规划

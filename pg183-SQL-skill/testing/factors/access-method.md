# 共用因子：索引访问方法（access-method）

> 跨域共用因子。被引用：`indexing` · `partitioning` · `full-text-search`。

## 定义

索引的访问方法（access method），决定支持的查询形态、能否作分区键/唯一约束、FTS 索引选择。

## 取值域（带源）

| 取值 | 适用 | 来源 |
|------|------|------|
| btree | 等值/范围/排序，默认 | Ch 65 |
| hash | 等值；不支持范围/UNIQUE 约束 | Ch 65 |
| gist | 几何/范围/近邻/FTS | Ch 65 |
| gin | 数组/FTS/jsonb；fastupdate | Ch 65 |
| brin | 大表块级范围 | Ch 65 |
| spgist | 非平衡树 | Ch 65 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 btree 范围 | `WHERE k BETWEEN` | 走索引 |
| EC2 hash 范围 | `WHERE k>5` | 不走索引 |
| EC3 hash 唯一约束 | `ADD UNIQUE USING hash` | 报错 |
| EC4 gin 包含 | `arr @> ARRAY[1]` | 走索引 |
| EC5 gist 近邻 | `<->` | 走索引 |
| EC6 非 btree 唯一索引作分区键 | hash/gist/gin/brin/spgist unique | 须支持等值（PG18） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 主因子，访问方法×查询形态矩阵 |
| partitioning | `partitioning.md` | 非 btree 唯一索引可作分区键（PG18） |
| full-text-search | `full-text-search.md` | GIN（首选）/GiST（有损 recheck） |

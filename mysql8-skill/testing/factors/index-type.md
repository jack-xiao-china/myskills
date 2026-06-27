# 共用因子：索引类型（index-type）

> 跨域共用因子。被引用：`indexing` · `query-optimization` · `storage-engine`。

## 定义

MySQL 索引类型：聚簇索引（InnoDB 主键）/ 二级索引（含覆盖、回表）/ FULLTEXT / SPATIAL（R-tree）/ HASH（MEMORY 内部）/ 降序索引（8.0+）/ 函数索引（8.0.13+）/ 不可见索引（8.0+）/ 前缀索引。
不同类型决定可服务的谓词形态、是否走优化器、是否维护代价、是否影响写性能。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 聚簇索引 | InnoDB 主键即聚簇索引（叶子含全行） | §17.6.2 |
| 二级索引 | 非主键索引，叶子含主键值，需回表 | §17.6.2 |
| FULLTEXT | 全文索引（InnoDB/MyISAM，支持 ngram/MeCab） | §14.9、§15.1.15 |
| SPATIAL | 空间索引（R-tree，NOT NULL 几何列） | §13.4.10、§15.1.15 |
| 降序索引 | `INDEX(col DESC)`（8.0+，按降序存 B-tree） | §10.3.13 |
| 函数索引 | `INDEX((f(col)))`（8.0.13+，虚拟列等价） | §15.1.15 |
| 不可见索引 | `INVISIBLE`（优化器忽略，用于灰度删索引） | §15.1.9 |
| 前缀索引 | `INDEX(col(N))`（仅前 N 字节，不支持 ORDER BY 覆盖） | §10.3 |
| HASH | MEMORY 引擎内部 HASH 索引（仅等值，O(1)） | §18.3 |
| 复合/覆盖 | 组合索引多列 + 覆盖（index only scan） | §10.3 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 聚簇（主键） | `PRIMARY KEY(id)` | 按主键查直接定位全行；二级索引存主键值 |
| EC2 二级单列 | `INDEX(k)` | ref/range access；非覆盖需回表 |
| EC3 二级覆盖 | `INDEX(a,b)` 查 `SELECT a,b` | index only scan，不回表 |
| EC4 组合最左 | `INDEX(a,b,c)` 谓词 `a=? AND b=?` | 走最左前缀；跳过中间列后失效 |
| EC5 前缀索引 | `INDEX(name(10))` | 仅前缀；不支持该索引做 ORDER BY 全序 |
| EC6 FULLTEXT | `FULLTEXT(t)` + `MATCH...AGAINST` | 倒排索引，非 B-tree 语义；停用词/ngram |
| EC7 SPATIAL | `SPATIAL(g)` + `ST_Contains` 等 | R-tree，仅空间谓词 |
| EC8 降序索引 | `INDEX(k DESC)` + `ORDER BY k DESC` | 无需 filesort；8.0 前 DESC 仍正向扫 |
| EC9 函数索引 | `INDEX((LOWER(name)))` + `WHERE LOWER(name)='x'` | 使表达式谓词走索引 |
| EC10 不可见索引 | `INDEX(k) INVISIBLE` | 优化器忽略；用于评估删除影响 |
| EC11 HASH（MEMORY） | MEMORY `USING HASH` | 仅等值 O(1)，不支持范围/排序 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 主因子，索引类型矩阵与维护代价按此展开 |
| query-optimization | `query-optimization.md` | 索引类型决定 access method（ref/range/index/hash/FULLTEXT） |
| storage-engine | `storage-engine.md` | 引擎决定可用索引类型（InnoDB 无 HASH；MEMORY 无 FULLTEXT；MyISAM 非聚簇） |

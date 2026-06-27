# 共用因子：索引访问方法（access-method）

> 跨域共用因子。被引用：`indexing` · `storage-engine` · `partitioning`。

## 定义

索引的访问方法（index type），决定支持的查询形态、聚簇/二级结构、唯一约束可用性、全文/空间/函数索引选择、
优化器是否可见（invisible）。InnoDB 默认 BTREE，PK 即聚簇索引，二级索引回表。

## 取值域（带源）

| 取值 | 适用 | 来源 |
|------|------|------|
| BTREE | 默认；InnoDB 聚簇（PK）+ 二级；等值/范围/排序 | Ch 10.3、Ch 17（InnoDB） |
| HASH | MEMORY 引擎显式；InnoDB 自适应哈希索引（AHI） | Ch 10.3.9、Ch 17.5.3 |
| FULLTEXT | InnoDB/MyISAM；CHAR/VARCHAR/TEXT | Ch 10.3.5、Ch 17.15 |
| SPATIAL（R-tree） | spatial 类型；列须 NOT NULL | Ch 10.3.3、Ch 13.4 |
| Descending | 8.0+；`ASC`/`DESC` 真降序存储 | Ch 10.3.13 |
| Functional key index | 表达式索引；实现为隐藏虚拟生成列 | Ch 10.3 |
| Invisible | 优化器忽略；`INVISIBLE`/`VISIBLE` | Ch 10.3.12 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 BTREE 范围 | `WHERE k BETWEEN 1 AND 9` | 走索引 |
| EC2 BTREE 聚簇 PK | `SELECT * FROM t WHERE id=5` | 直接取行，无回表 |
| EC3 BTREE 二级索引 | `WHERE sec=5` | 走索引→回表聚簇 |
| EC4 HASH 等值 | MEMORY `WHERE k=5` | 走索引；`WHERE k>5` 不走 |
| EC5 FULLTEXT | `MATCH(c) AGAINST('x')` | 走索引；需 FULLTEXT 索引 |
| EC6 SPATIAL | `MBRContains(g1,g2)` | 走索引；列须 NOT NULL |
| EC7 Descending | `ORDER BY k DESC` | 8.0+ 正向扫描，免反序 |
| EC8 Functional | `WHERE LOWER(c)='a'` | 走隐藏虚拟列索引 |
| EC9 Invisible | `ALTER TABLE t ALTER INDEX i INVISIBLE` | 优化器忽略（回归点） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 主因子，访问方法×查询形态矩阵 |
| storage-engine | `storage-engine.md` | 聚簇仅 InnoDB；HASH 显式仅在 MEMORY；FULLTEXT InnoDB/MyISAM 实现差异 |
| partitioning | （规划） | 分区裁剪依赖索引类型/分区函数；非唯一索引作分区约束受类型限制 |

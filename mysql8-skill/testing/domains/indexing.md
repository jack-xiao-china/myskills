# 索引行为（Indexing）

> 官方章节：Ch 17.6.2 InnoDB Indexes（§17.6.2.1 Clustered and Secondary Indexes / §17.6.2.2 Physical Structure / §17.6.2.3 Sorted Index Builds / §17.6.2.4 InnoDB Full-Text Indexes，PDF 第 144245 行起）、Ch 10.3 Optimization and Indexes（§10.3.12 Invisible Indexes 第 80789 行 / §10.3.13 Descending Indexes 第 80893 行）、§15.1.15 CREATE INDEX Statement（Column Prefix / Functional Key Parts 第 119080/119111 行 / Spatial Indexes 第 119554 行）。
> 命令语法见 `references/ddl-dml.md`（CREATE/ALTER/DROP INDEX）；本域聚焦访问方法 × 因子 × 等价类。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

InnoDB 表即索引：每张表必有且仅有一个**聚簇索引（clustered index）**，存储完整行数据。聚簇索引选取顺序：显式 `PRIMARY KEY` → 首个全部列 `NOT NULL` 的 `UNIQUE` 索引 → InnoDB 生成隐藏 `GEN_CLUST_INDEX`（6 字节单调递增 row ID）。其余索引为**二级索引（secondary index）**，其每条叶子记录**内含主键列值**（非物理行指针），查找需经聚簇索引**回表**；故主键宜短（§17.6.2.1）。

InnoDB 索引物理结构（§17.6.2.2）：
- B-tree（默认页大小 16KB，由 `innodb_page_size` 实例初始化时设定）；空间索引用 **R-tree**。
- 聚簇索引顺序插入页约 15/16 满，随机插入 1/2~15/16 满；`innodb_fill_factor`（默认 100）控制 sorted index build 填充比；页填充低于 `MERGE_THRESHOLD`（默认 50）触发页合并。
- sorted index build（§17.6.2.3）：bulk-load 而非逐条插入，redo logging 关闭，空间索引不支持。

索引类型（`USING` 子句 / 关键字）：

| 索引类型 | 引擎/适用 | 特性 |
|---------|----------|------|
| BTREE | InnoDB 默认 | 等值/范围/排序；支持 UNIQUE、ORDER BY |
| HASH | MEMORY 默认（InnoDB 内部自适应哈希索引非用户建） | 仅等值；**不支持范围/排序**；MEMORY 亦可 `USING BTREE` |
| FULLTEXT | InnoDB/MyISAM | CHAR/VARCHAR/TEXT；`MATCH(col) AGAINST(expr)`；倒排索引（§17.6.2.4） |
| SPATIAL (R-tree) | InnoDB/MyISAM，**列须 NOT NULL 且有 SRID** | 8.0+ 空间列必 SPATIAL；单列；不可多列 |
| 多值索引 | InnoDB（JSON 数组） | `(CAST(... AS UNSIGNED ARRAY))`；仅 binary/utf8mb4_0900_as_cs |

MySQL 8.0+ 索引特性（与 PG 差异显著）：
- **降序索引（8.0+，§10.3.13）**：`DESC` 真降序存储，正向扫描更高效；优化器可为混合 ASC/DESC 的 `ORDER BY` 选合适复合索引免 filesort。**仅 InnoDB BTREE**；不支持 HASH/FULLTEXT/SPATIAL；含降序键的索引不用于无 GROUP BY 的 MIN()/MAX() 优化；InnoDB 全文搜索的 FTS_DOC_ID 列索引不可降序。
- **函数索引（8.0.13+，Functional Key Parts）**：`INDEX ((expr))`，实现为隐藏 VIRTUAL 生成列；**不可仅列名**（`(col1)` 非法，须去掉括号写普通 key part）；不可含列前缀（用 `SUBSTRING()` 替代）；不可用于外键/主键；SPATIAL/FULLTEXT 不可函数化；UNIQUE 可含函数键但不可被 InnoDB 提升为隐式主键；查询须用**完全相同表达式**才走索引（如 `SUBSTRING(c,1,10)` 索引，查询 `SUBSTRING(c,1,9)` 不走）。
- **不可见索引（8.0+，§10.3.12）**：`INVISIBLE` 使优化器忽略；仅非主键索引可置不可见；**隐式主键（无显式 PK 时首个 UNIQUE NOT NULL 索引）不可置 INVISIBLE**，报 3522（HY000）；`optimizer_switch` 的 `use_invisible_indexes=on` 或 `SET_VAR` hint 可临时启用；可见性不影响索引维护与 UNIQUE 约束。
- **前缀索引**：`col(length)` 仅索引前 N 字符（CHAR/VARCHAR/BINARY/VARBINARY 可选，BLOB/TEXT 必填且仅 InnoDB/MyISAM/BLACKHOLE）；前缀长度非二进制串按字符计、二进制串按字节计；唯一索引前缀过长会因截断后失唯一性而报错。
- **复合索引最左前缀**：`(c1,c2,c3)` 仅 c1 / c1,c2 / c1,c2,c3 可用；跳过首列不走索引。
- **覆盖索引**：二级索引叶子含主键列，查询列全在索引（含隐式 PK 列）时可免回表；`EXPLAIN` Extra `Using index`。

InnoDB 全文索引（§17.6.2.4）：倒排设计，6 个辅助索引表分片（按词首字符排序权重），`innodb_ft_sort_pll_degree` 控制并行度；`FTS_DOC_ID` 列必需且其索引不可降序；删表后公共索引表与 FTS_DOC_ID 列保留。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [access-method](../factors/access-method.md) — BTREE / HASH（MEMORY）/ FULLTEXT / SPATIAL(R-tree)
> - [function-volatility](../factors/function-volatility.md) — 函数索引表达式确定性等价（MySQL 无 IMMUTABLE/STABLE 标注，按生成列限制：禁子查询/变量/存储函数/loadable 函数）
> - [null-handling](../factors/null-handling.md) — NULL 排序（MySQL NULL 升序排首）、SPATIAL NOT NULL 要求、聚簇索引 NOT NULL 选择
> - [data-volume](../factors/data-volume.md) — 小表/大表、顺序插入 vs 随机插入（页填充率）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（3522 归 A；HASH/SPATIAL 不支持 DESC 归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 访问方法（共用 access-method） | BTREE / HASH / FULLTEXT / SPATIAL | §15.1.15 / §17.6.2.2 |
| 索引角色 | 聚簇（PK/隐式 PK/GEN_CLUST_INDEX）/ 二级 | §17.6.2.1 |
| 唯一性 | unique / non-unique | CREATE INDEX |
| 排序方向 | ASC / DESC（8.0+ 真降序） | §10.3.13 |
| 函数键 | 无 / `((expr))`（8.0.13+） | §15.1.15 Functional |
| 可见性 | VISIBLE / INVISIBLE（8.0+） | §10.3.12 |
| 前缀 | 无 / `col(N)`（字符/字节差异） | §15.1.15 Prefix |
| 复合顺序 | 单列 / 多列（最左前缀遵守/违反） | §10.3 |
| 覆盖 | 覆盖（含隐式 PK 列）/ 需回表 | §17.6.2.1 |
| 行格式（前缀上限） | REDUNDANT/COMPACT(767B) / DYNAMIC/COMPRESSED(3072B) | §15.1.15 |
| 页填充/合并 | innodb_fill_factor / MERGE_THRESHOLD | §17.6.2.2-3 |
| 失败/失效 | invalid（隐式 PK 不可 INVISIBLE 报 3522）/ DESC 用于非法类型报错 | §10.3.12-13 |

## 3. 等价类与期望行为

### 3.1 聚簇 vs 二级索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 索引角色 | EC1 聚簇 PK vs 二级索引 | `PRIMARY KEY(id)`；二级 `INDEX(k)` | 聚簇存全行；二级叶子含 PK 列，查询二级经 PK 回表；PK 宜短 |
| 索引角色 | 隐式 PK 提升 | 无显式 PK，首个 UNIQUE NOT NULL 索引 | InnoDB 提升为聚簇，**不可 INVISIBLE**（报 3522）；加显式 PK 后可 INVISIBLE |
| 索引角色 | GEN_CLUST_INDEX | 无 PK 无合适 UNIQUE | 隐藏聚簇索引，6 字节 row ID 顺序 |

### 3.2 降序索引（8.0+）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| DESC + BTREE | EC2 真降序 | `INDEX(a DESC, b ASC)`；`ORDER BY a ASC` | 正向扫描免 filesort；EXPLAIN Extra `Backward index scan` / `Using index` |
| DESC + 非法类型 | EC3 DESC 用于 HASH/FULLTEXT/SPATIAL | `FULLTEXT(c) DESC` | **报错**（ASC/DESC 对此类索引非法） |
| DESC + MIN/MAX | 无 GROUP BY 聚合 | 含降序键的索引 | **不用于** MIN()/MAX() 优化 |

### 3.3 函数索引（8.0.13+）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 表达式确定性 | EC3 函数索引加速表达式查询 | `INDEX((ABS(c1)))`；查询 `WHERE ABS(c1)=5` | 走索引（表达式精确匹配） |
| 表达式不匹配 | 查询未用同表达式 | 索引 `((SUBSTRING(c,1,10)))`，查询 `SUBSTRING(c,1,9)` | **不走索引** |
| 仅列名非法 | `INDEX((col1))` | — | **报错**（须写非函数 key part） |
| 函数键限制 | 主键/外键/SPATIAL/FULLTEXT | `PRIMARY KEY((expr))` | **报错**（PK 须 STORED，函数键为 VIRTUAL） |

### 3.4 不可见索引（8.0+）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 可见性 | EC4 invisible 优化器不选 | `ALTER TABLE t ALTER INDEX i INVISIBLE` | 默认优化器忽略；`use_invisible_indexes=on` 或 `SET_VAR` hint 可临时启用 |
| 可见性 | 隐式主键不可 INVISIBLE | 无显式 PK 下 `ALTER INDEX j INVISIBLE`（j 为 UNIQUE NOT NULL） | **报错 3522**（HY000，A primary key index cannot be invisible） |
| 维护 | invisible 仍维护 | 不可见 UNIQUE 索引插入重复值 | 仍阻止插入（可见性不影响约束） |

### 3.5 前缀索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 前缀 | EC5 前缀索引选择性 | `INDEX(name(10))` | 走索引，但选择性问题可能致优化器不走 |
| 前缀 | 唯一索引前缀过长 | `UNIQUE(name(1000))` 超 3072B | **报错**（截断将失唯一性） |
| 前缀 | 字符 vs 字节 | 非二进制串按字符计；二进制串按字节计 | 多字节字符集注意换算 |

### 3.6 复合索引最左前缀

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 最左前缀 | EC6 遵守 | `(c1,c2,c3)`；`WHERE c1=? AND c2=?` | 走索引 |
| 最左前缀 | 违反（跳首列） | `(c1,c2,c3)`；`WHERE c2=?` | **不走索引**（除非 index skip scan，MySQL 无 PG18 btree skip scan） |

### 3.7 FULLTEXT 全文索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 全文 | EC7 MATCH AGAINST | `FULLTEXT(c)`；`MATCH(c) AGAINST('word')` | 走全文倒排索引；FTS_DOC_ID 列索引不可 DESC |

### 3.8 SPATIAL 空间索引（8.0+）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 空间 | EC8 SPATIAL R-tree | `GEOMETRY NOT NULL SRID 4326`；`SPATIAL INDEX(g)` | 走 R-tree；**列须 NOT NULL 且有 SRID**；不可多列；仅 InnoDB/MyISAM |
| 空间 | NULL 列建 SPATIAL | `g GEOMETRY`（可空）`SPATIAL INDEX(g)` | **报错**（NOT NULL 要求） |

### 3.9 HASH 索引（MEMORY）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| HASH + 等值 | EC9 等值走索引 | MEMORY 表 `USING HASH`；`WHERE k=5` | 走索引 |
| HASH + 范围 | 不支持范围 | `WHERE k>5` | **不走索引**（哈希不支持范围/排序） |
| HASH + DESC | 非法 | `USING HASH ... DESC` | **报错** |

### 3.10 覆盖索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 覆盖 | EC10 含隐式 PK 列 | 二级索引列 + 查询列全在索引（含隐式 PK 列） | `EXPLAIN` Extra `Using index`，免回表 |
| 不覆盖 | 查询列不在索引 | 查询非索引列 | 二级扫描 + 回表聚簇索引 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 索引名长度 | 64 字符（标识符上限） | 超则报错 |
| 复合索引列数 | 16（InnoDB/MEMORY） | 超报错 |
| 单表索引数 | 64 | 超报错 |
| 索引键长度 | 767B（REDUNDANT/COMPACT）/ 3072B（DYNAMIC/COMPRESSED） | 超报错；非唯一非严格模式截断+warning |
| 前缀长度 | 同上行格式上限；BLOB/TEXT 必填前缀 | 超上限报错/截断 |
| innodb_page_size | 4K/8K/16K/32K/64K（实例初始化设定，默认 16K） | 影响页填充与键长上限 |
| innodb_fill_factor | 默认 100（聚簇留 1/16）；sorted build 提示值非硬限 | 填充比影响页分裂频率 |
| MERGE_THRESHOLD | 默认 50（页填充低于此触发合并） | 页合并行为回归 |
| MEMORY 索引键 | 3072B | 超报错 |
| 函数键 | 不可仅列名、不可列前缀、不可 PK/外键/SPATIAL/FULLTEXT | 违反报错 |

## 5. 组合覆盖建议

- **访问方法 × 查询形态**：核心矩阵（BTREE/HASH/FULLTEXT/SPATIAL × 等值/范围/排序/全文/空间）。pairwise 后必测：HASH×范围（不走）、BTREE×排序+DESC（免 filesort）、FULLTEXT×MATCH（走）、SPATIAL×NOT NULL 缺失（报错）。
- **函数索引 × 表达式匹配 × 可见性**：危险组合——表达式不精确匹配致不走索引；invisible 函数索引被 `SET_VAR` 临时启用。
- **聚簇选择 × 隐式 PK × INVISIBLE**：3522 是回归热点（无显式 PK 下 UNIQUE NOT NULL 不可 INVISIBLE）。
- **前缀 × 行格式 × 唯一性**：前缀上限随行格式变化（767 vs 3072）；唯一索引前缀过长必报错。
- **最左前缀违反**：优化器索引选择 bug 高发区（sqlancer NoREC/PQS 适用）。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：访问方法 × 查询形态 × DESC × INVISIBLE。
> 每行验证"是否走索引 + 结果正确 + EXPLAIN 一致"；**危险**行重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| IX-01 | BTREE × 等值 × 无 × 否 | 走索引 | — |
| IX-02 | BTREE × 范围 × DESC × 否 | 走降序索引，正向扫描免 filesort | **危险：DESC 真降序 vs 8.0 前反向扫描** |
| IX-03 | BTREE × 排序(混 ASC/DESC) × DESC × 否 | 走匹配复合降序索引 | — |
| IX-04 | BTREE × 等值 × 无 × INVISIBLE | 默认**不走**；`SET_VAR(use_invisible_indexes=on)` 后走 | **危险：隐式 PK 不可 INVISIBLE → 3522** |
| IX-05 | HASH × 等值 × 无 × 否 | 走索引 | — |
| IX-06 | HASH × 范围 × 无 × 否 | **不走索引** | **危险：HASH 不支持范围** |
| IX-07 | HASH × DESC × 无 × 否 | **报错** | DESC 对 HASH 非法 |
| IX-08 | FULLTEXT × MATCH × 无 × 否 | 走倒排索引 | — |
| IX-09 | FULLTEXT × DESC × 无 × 否 | **报错** | DESC 对 FULLTEXT 非法；FTS_DOC_ID 列索引亦不可 DESC |
| IX-10 | SPATIAL × 等值(MBR) × 无 × 否 | 走 R-tree | 列须 NOT NULL+SRID |
| IX-11 | SPATIAL × 列可空 × 无 × 否 | **报错** | **危险：NOT NULL 要求** |
| IX-12 | 函数键((expr)) × 等值(同表达式) × 无 × 否 | 走索引 | **危险：表达式不匹配→不走；SUBSTRING(c,1,10) 索引 vs 查询 SUBSTRING(c,1,9) 不走** |
| IX-13 | 前缀(col(N)) × 范围 × 无 × 否 | 选择性低可能不走 | 前缀+唯一报错风险 |
| IX-14 | 复合(c1,c2) × WHERE c2(跳首列) × 无 × 否 | **不走索引** | **危险：最左前缀违反** |
| IX-15 | 覆盖(二级含 PK 列) × 查询列全在索引 × 无 × 否 | `Using index` 免回表 | — |

## 6. 版本 delta

> 来源：MySQL 8.4 官方文档 §1.4 What Is New、§10.3.12-13、§17.6.2、Incompatible Changes in MySQL 8.4。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | **降序索引（§10.3.13）**：`DESC` 真降序存储，正向扫描免 filesort | EC2 真降序；混 ASC/DESC ORDER BY 选索引；MIN/MAX 不用降序键；HASH/FULLTEXT/SPATIAL DESC 报错 |
| 8.0 | **不可见索引（§10.3.12）**：`INVISIBLE` 优化器忽略 | EC4 默认不选；`use_invisible_indexes=on`/`SET_VAR` 临时启用；隐式 PK 不可 INVISIBLE 报 3522 |
| 8.0.13 | **函数索引（Functional Key Parts）**：`INDEX((expr))` 实现为隐藏 VIRTUAL 生成列 | EC3 表达式精确匹配才走；仅列名非法；PK/外键/SPATIAL/FULLTEXT 不可；SUBSTRING 参数须一致 |
| 8.4 | **空间索引升级不兼容（8.4.4+）**：升级前建议重建 SPATIAL 索引 | EC8 升级路径：drop→升级→recreate；SRID/NOT NULL 仍为硬约束 |
| 8.4 | **index dive skipping**：单表 + 单 FORCE INDEX + 非唯一非 FULLTEXT + 无子查询/DISTINCT/GROUP BY/ORDER BY 时跳过 index dive | EXPLAIN `rows`/`filtered` 为 NULL；`skip_index_dive_due_to_force=true`；与 EC1/EC10 选索引正确性联动 |
| 8.4 | **innodb_fill_factor / sorted index build 统计差异** | sorted build 产生的优化器统计可能与旧法不同（不影响性能预期）；统计正确性回归 |

## 7. 关联命令

- `references/ddl-dml.md`（CREATE INDEX / ALTER TABLE ... ADD/ALTER/DROP INDEX / DROP INDEX；USING BTREE|HASH；VISIBLE|INVISIBLE；ASC|DESC；前缀；函数键；FULLTEXT/SPATIAL 关键字）
- `references/innodb-system-tables.md`（INFORMATION_SCHEMA.INNODB_INDEXES / INNODB_TABLES；STATISTICS.IS_VISIBLE；FULLTEXT 辅助索引表 fts_*；GEN_CLUST_INDEX）
- `references/data-types.md`（GEOMETRY/POINT SRID、JSON 多值索引、生成列 VIRTUAL/STORED）
- `references/functions-operators.md`（MATCH ... AGAINST 全文搜索函数、SUBSTRING/CAST 与函数键匹配）

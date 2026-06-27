# 索引行为（Indexing）

> 官方章节：Ch 11 Indexes（PDF 第 12101 行起）、Ch 65 Built-in Index Access Methods（第 60476 行起）。
> 命令语法见 `references/index-definition.md`；本域聚焦访问方法 × 因子 × 等价类。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

PG 索引由"访问方法（access method）"决定能力。内建 6 种：

| 访问方法 | 适用 | 特性 |
|---------|------|------|
| btree | 默认，等值/范围/排序 | 支持 UNIQUE、ORDER BY、IS NULL |
| hash | 等值 | 不支持范围；PG 10+ 崩溃安全；**不支持 UNIQUE 约束** |
| gist | 几何/范围/近邻/FTS | 支持最近邻 `<->` |
| gin | 数组/FTS/jsonb | 多值高效；fastupdate |
| brin | 大表、列相关物理存储 | 极小占用；块级范围 |
| spgist | 非平衡树（IP/路由等） | 按需分叉 |

仅索引扫描（index-only scan）需：索引覆盖查询列 + 可见性图命中（Ch 11）。
CONCURRENTLY 构建不锁表，但构建中索引为 **invalid**，失败需手动 DROP。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[access-method](../factors/access-method.md) · [function-volatility](../factors/function-volatility.md) · [null-handling](../factors/null-handling.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42P16/55006 归 A；CONCURRENTLY 失效归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 访问方法 | btree/hash/gist/gin/brin/spgist | Ch 65 |
| 唯一性 | unique / non-unique | CREATE INDEX |
| 部分索引 | 无 / WHERE 谓词（形态：简单/复杂/含 NULL）| Ch 11.3 |
| 表达式索引 | 列 / 表达式 / 函数 / IMMUTABLE 函数 | Ch 11.7 |
| 并发构建 | 普通 / CONCURRENTLY | CREATE INDEX |
| 操作符类/族 | opclass / opfamily / 自定义 | Ch 11.10 |
| 排序规则 | 默认 / COLLATE x / NULLS FIRST/LAST | CREATE INDEX |
| 包含列 | 无 / INCLUDE(col) | Ch 11.3.4 |
| 表空间 | 默认 / 指定 | CREATE INDEX |
| 父表形态 | 普通表 / 分区表 / 继承表 / 物化视图 | Ch 11 |
| 失败/失效 | valid / invalid / 重建中崩溃 | CONCURRENTLY 语义 |

## 3. 等价类与期望行为

### 3.1 访问方法 × 唯一性

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| hash + UNIQUE | EC1 hash 唯一索引 | `CREATE INDEX i ON t USING hash (k)` | 允许（但 hash 索引不能做 UNIQUE **约束**）|
| hash + 约束 | EC2 hash 唯一约束 | `ALTER TABLE ADD UNIQUE USING hash` | **不支持，报错** 42601/0A000 |
| btree + 范围查询 | EC3 btree 范围 | `WHERE k BETWEEN ...` | 走索引 |
| hash + 范围查询 | EC4 hash 范围 | `WHERE k > 5` | **不走索引**（hash 不支持范围）|
| gin + 数组包含 | EC5 gin `@>` | `arr @> ARRAY[1]` | 走索引 |
| brin + 大表范围 | EC6 brin 范围 | 顺序物理列范围扫描 | 块级过滤 |

### 3.2 表达式索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 函数稳定性 | EC1 IMMUTABLE 函数 | `lower(col)` | 允许建表达式索引 |
| 函数稳定性 | EC2 STABLE/VOLATILE 函数 | `now()`/`random()` | **报错** 42P16（invalid object definition）|
| 表达式 | EC3 复杂表达式 | `(a+b)` | 允许 |
| 谓词匹配 | EC4 查询未用同表达式 | 索引建 `lower(col)`，查询 `col` | **不走索引**（需表达式精确匹配）|

### 3.3 部分索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 谓词 | EC1 简单 partial | `WHERE active` | 满足谓词的行才索引 |
| 谓词 | EC2 含 NULL 谓词 | `WHERE col IS NULL` | 索引 NULL 子集 |
| 谓词 | EC3 查询不满足谓词 | `WHERE NOT active` | **不走部分索引** |
| 谓词 | EC4 查询谓词蕴含索引谓词 | 索引 `WHERE x>10`，查询 `WHERE x>20` | 走索引（谓词蕴含）|

### 3.4 CONCURRENTLY / 失效索引

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 构建 | EC1 正常 CONCURRENTLY | 无冲突完成 | valid |
| 构建 | EC2 构建中崩溃/取消 | 异常中断 | 索引留为 **invalid**，需手动 DROP |
| 构建 | EC3 与 DDL 并发冲突 | 构建中 ALTER/DROP 冲突 | 报错 55006（object_in_use）|
| 失效 | EC4 查询使用 invalid 索引 | 优化器不选 invalid | 不走该索引；REINDEX 修复 |

### 3.5 仅索引扫描（index-only scan）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 覆盖 | EC1 索引覆盖查询列 + visibility map 命中 | 全可见页 | index-only scan |
| 覆盖 | EC2 部分页未 all-visible | 最近修改的页 | 回表查 visibility |
| 覆盖 | EC3 索引未覆盖查询列 | 查询列不在索引 | 普通索引扫描 + 回表 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 索引名长度 | 63B | 超则截断/报错 |
| 复合索引列数 | 32（`INDEX_MAX_KEYS`）| 超报错 54011/42P16 |
| 表达式索引表达式长度 | 受内存 | — |
| gin fastupdate 队列 | `gin_pending_list_limit` | 超阈值触发清理 |
| brin 范围块数 | `pages_per_range` | 默认 128 |

## 5. 组合覆盖建议

- **访问方法 × 查询形态**：核心矩阵（6 方法 × 等值/范围/包含/近邻/排序）。pairwise 后
  必测：hash×范围（不走）、gin×范围（不走）、btree×排序（走）、gist×近邻（走）。
- **表达式索引 × 函数稳定性 × 谓词匹配**：危险组合 IMMUTABLE 误标为 STABLE → 索引行为错误。
- **CONCURRENTLY × 并发 DDL × 崩溃**：失效索引与 55006 是回归热点。
- **部分索引 × 谓词蕴含**：优化器谓词蕴含判定是 bug 高发区（sqlancer NoREC/PQS 适用）。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：访问方法 × 查询形态 × 部分谓词 × CONCURRENTLY。
> 每行验证"是否走索引 + 结果正确"；**危险**行重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| IX-01 | btree × 等值 × 无 × 否 | 走索引 | — |
| IX-02 | btree × 范围 × 简单 × 是 | 走索引，CONCURRENTLY 正常完成→valid | — |
| IX-03 | btree × 包含(回表) × IS NULL × 否 | 部分索引 NULL 子集可走 | — |
| IX-04 | hash × 等值 × 无 × 是 | 走索引 | — |
| IX-05 | hash × 范围 × 简单 × 否 | **不走索引** | **危险：hash 不支持范围扫描** |
| IX-06 | hash × 近邻 × IS NULL × 是 | 不走索引 | hash 不支持近邻 |
| IX-07 | gin × 包含 × 无 × 否 | 走索引（`@>`） | — |
| IX-08 | gin × 范围 × 简单 × 是 | **不走索引** | **危险：gin 不支持范围扫描** |
| IX-09 | gin × 等值 × IS NULL × 否 | 走部分索引 NULL 子集 | — |
| IX-10 | gist × 近邻 × 无 × 是 | 走索引（`<->`） | **危险：CONCURRENTLY 构建中崩溃→索引留 invalid，须手动 DROP/REINDEX** |
| IX-11 | gist × 范围 × 简单 × 否 | 走索引（gist 范围） | — |
| IX-12 | btree × 等值 × 简单(蕴含) × 否 | 走部分索引（查询谓词蕴含索引谓词） | **危险：谓词蕴含判定 bug——索引 `WHERE x>10`，查询 `WHERE x>20` 应走；`x>5` 不走** |

## 6. 版本 delta

> 来源：`version-delta/pg18-changelog.md` §3（E.4.3.1.2 Indexes）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | **btree skip scan**（多列 btree 索引首列无约束仍可用，Peter Geoghegan） | §3.5 仅索引扫描扩展；多列索引首列无限制场景下仍走索引；与 v2.7.x 索引 oracle 联动 |
| PG 18 | **非 btree 唯一索引可作分区键/物化视图**（hash/gist/gin/brin/spgist 唯一索引，须支持等值） | EC1 hash 唯一索引作分区键/物化视图唯一键；§3.1 hash+UNIQUE 边界扩展 |
| PG 18 | **GIN 索引并行创建** | 并行构建结果等价性；CONCURRENTLY × 并行 workers 组合 |
| PG 18 | **GiST/btree 范围类型排序加速构建** | 范围类型索引构建结果等价；gist 范围排序正确性回归 |

## 7. 关联命令

- `references/index-definition.md`（CREATE/ALTER/DROP INDEX, REINDEX）
- `references/table-definition.md`（约束级索引：UNIQUE/PK/EXCLUDE）
- `references/object-definition.md`（CREATE OPERATOR CLASS/FAMILY）
- `references/extension-system.md`（CREATE ACCESS METHOD；内建 6 索引方法）

# 索引行为（Indexing）

> 官方章节：索引与访问方法（guide 2026 §14.3.37 UBTree、§7.12.9 CREATE INDEX、GLOBAL INDEX、行 25864/33322/33375）。
> 命令语法见 `references/ddl-syntax.md`（CREATE/ALTER/DROP INDEX, REINDEX, USING UBTREE, GLOBAL INDEX）；本域聚焦访问方法 × 因子 × 等价类。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

GaussDB 索引由"访问方法（access method）"决定能力。继承 PG 内建访问方法，叠加 GaussDB
特有访问方法与分布式索引语义：

| 访问方法 | 适用 | 特性 | 来源 |
|---------|------|------|------|
| btree | 默认，等值/范围/排序 | 支持 UNIQUE、ORDER BY、IS NULL；Astore 主力 | 继承 PG |
| ubtree | **Ustore 专用 B-Tree** | 额外维护可见性信息；支持 unique **延迟检查**；原地更新同步 | guide §14.3.37（69 处匹配）|
| hash | 等值 | 不支持范围；**不支持 UNIQUE 约束** | 继承 PG |
| gist | 几何/范围/近邻/FTS | 支持最近邻 `<->` | 继承 PG |
| gin | 数组/FTS/jsonb | 多值高效；fastupdate | 继承 PG |
| brin | 大表、列相关物理存储 | 极小占用；块级范围 | 继承 PG |
| spgist | 非平衡树（IP/路由等） | 按需分叉 | 继承 PG（指南未单列，按 PG 继承）|

> 说明：任务原文"psgi"在权威指南 0 匹配，按继承自 PG 的 spgist 处理；如确为 GaussDB 新增访问方法，需据指南补正。

GaussDB 特有索引语义（相对 PG 的增量）：

- **唯一索引仅 B-Tree/UBTree**：hash/gist/gin/brin/spgist 不能作 UNIQUE 约束（guide §14.3.37）。
- **UBTree unique 延迟检查**：Ustore 唯一索引在语句级而非行级检查冲突，影响并发插入语义。
- **GLOBAL INDEX（全局索引）**：分布式下跨分布键的索引，支持分布键外列的唯一约束与点查
  （guide 31 处匹配）。本地索引（LOCAL）仅索引单 DN 数据。
- **分布式索引**：分布键上的索引各 DN 本地构建；非分布键查询需 GLOBAL INDEX 或 REDISTRIBUTE。
- **引擎 × 索引兼容**：Astore+btree 正常；Astore+ubtree 报错（UBTree 仅 Ustore）；
  Ustore+ubtree 正常；Ustore+btree 视版本（见 `storage-engine.md` §3.1）。
- **列存索引**：列存表（orientation=column）索引行为与行存不同，受列存类型限制约束。
- 仅索引扫描（index-only scan）需索引覆盖查询列 + 可见性图命中；UBTree 自带可见性信息，
  index-only scan 路径与 Astore btree 不同。
- CONCURRENTLY 构建不锁表，构建中索引为 invalid，失败需手动 DROP（继承 PG 语义）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[access-method](../factors/access-method.md) · [function-volatility](../factors/function-volatility.md) · [null-handling](../factors/null-handling.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42P16/55006/0A000 归 A；CONCURRENTLY 失效、GLOBAL 一致性归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 访问方法 | btree/ubtree/hash/gist/gin/brin/spgist | guide §14.3.37、继承 PG |
| 唯一性 | unique / non-unique | CREATE INDEX |
| 引擎 | astore / ustore | `storage-engine.md` |
| 索引范围 | LOCAL（本地）/ GLOBAL（全局）| guide GLOBAL INDEX |
| 分布式形态 | 集中式（单 DN）/ 分布式（多 DN）| `distributed.md` |
| 部分索引 | 无 / WHERE 谓词（简单/复杂/含 NULL）| 继承 PG Ch 11.3 |
| 表达式索引 | 列 / 表达式 / IMMUTABLE 函数 | 继承 PG |
| 并发构建 | 普通 / CONCURRENTLY | CREATE INDEX |
| 操作符类/族 | opclass / opfamily / 自定义 | 继承 PG |
| 排序规则 | 默认 / COLLATE x / NULLS FIRST/LAST | CREATE INDEX |
| 包含列 | 无 / INCLUDE(col) | 继承 PG |
| 表空间 | 默认 / 指定 | CREATE INDEX |
| 父表形态 | 普通表 / 分区表 / 继承表 / 物化视图 / 列存表 | guide §7.12.9 |
| UBTree unique 检查 | 延迟 / 即时 | guide §14.3.37 |
| 失败/失效 | valid / invalid / 重建中崩溃 | CONCURRENTLY 语义 |

## 3. 等价类与期望行为

### 3.1 访问方法 × 唯一性 × 引擎

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| btree + UNIQUE | EC1 btree 唯一索引 | `CREATE UNIQUE INDEX i ON t(k)` | 允许 |
| ubtree + UNIQUE（ustore）| EC2 ubtree 唯一 | `WITH(storage_type=ustore)` + `USING UBTREE` UNIQUE | 允许，延迟检查 |
| hash + UNIQUE 约束 | EC3 hash 唯一约束 | `ALTER TABLE ADD UNIQUE USING hash` | **不支持，报错** 42601/0A000 |
| gist/gin/brin/spgist + UNIQUE | EC4 非唯一方法唯一约束 | `USING gin ... UNIQUE` | **不支持，报错**（仅 btree/ubtree）|
| astore + ubtree | EC5 引擎不匹配 | `WITH(storage_type=astore)` + `USING UBTREE` | **报错/忽略**（UBTree 仅 Ustore）|
| ustore + btree | EC6 ustore 用 btree | `WITH(storage_type=ustore)` + `USING BTREE` | 视版本；多数报错（需 ubtree）|
| btree + 范围查询 | EC7 btree 范围 | `WHERE k BETWEEN ...` | 走索引 |
| hash + 范围查询 | EC8 hash 范围 | `WHERE k > 5` | **不走索引**（hash 不支持范围）|
| gin + 数组包含 | EC9 gin `@>` | `arr @> ARRAY[1]` | 走索引 |

### 3.2 全局索引 / 分布式索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 分布键列 + LOCAL | EC1 本地索引 | `DISTRIBUTE BY HASH(id)` + 索引 on id | 各 DN 本地索引，点查走本地 |
| 非分布键列 + LOCAL | EC2 本地索引非分布键 | 索引 on non_dist_col | 仅命中本 DN 数据，跨 DN 需扫描所有 DN |
| 非分布键列 + GLOBAL | EC3 全局索引 | `CREATE GLOBAL INDEX i ON t(non_dist_col)` | 跨 DN 唯一/点查可用 |
| GLOBAL + UNIQUE | EC4 全局唯一约束 | 非分布键 UNIQUE | 需 GLOBAL INDEX，否则跨 DN 重复无法保证 |
| 集中式 + GLOBAL | EC5 集中式全局索引 | 单 DN 集群建 GLOBAL | 退化为本地语义 |
| GLOBAL 一致性 | EC6 分布式写 + GLOBAL | 并发写跨 DN | 索引一致性（**B 类关注**）|

### 3.3 表达式索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 函数稳定性 | EC1 IMMUTABLE 函数 | `lower(col)` | 允许建表达式索引 |
| 函数稳定性 | EC2 STABLE/VOLATILE 函数 | `now()`/`random()` | **报错** 42P16 |
| 表达式 | EC3 复杂表达式 | `(a+b)` | 允许 |
| 谓词匹配 | EC4 查询未用同表达式 | 索引建 `lower(col)`，查询 `col` | **不走索引** |
| Oracle 函数表达式 | EC5 TO_CHAR 等作表达式 | `USING btree(TO_CHAR(d,'YYYY'))` | 视函数稳定性（**B 类**）|

### 3.4 部分索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 谓词 | EC1 简单 partial | `WHERE active` | 满足谓词的行才索引 |
| 谓词 | EC2 含 NULL 谓词 | `WHERE col IS NULL` | 索引 NULL 子集 |
| 谓词 | EC3 查询不满足谓词 | `WHERE NOT active` | **不走部分索引** |
| 谓词 | EC4 查询谓词蕴含索引谓词 | 索引 `WHERE x>10`，查询 `WHERE x>20` | 走索引（谓词蕴含）|

### 3.5 CONCURRENTLY / 失效索引

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 构建 | EC1 正常 CONCURRENTLY | 无冲突完成 | valid |
| 构建 | EC2 构建中崩溃/取消 | 异常中断 | 索引留为 **invalid**，需手动 DROP |
| 构建 | EC3 与 DDL 并发冲突 | 构建中 ALTER/DROP 冲突 | 报错 55006（object_in_use）|
| 失效 | EC4 查询使用 invalid 索引 | 优化器不选 invalid | 不走该索引；REINDEX 修复 |

### 3.6 仅索引扫描（index-only scan）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 覆盖 | EC1 索引覆盖 + visibility 命中 | 全可见页（Astore btree）| index-only scan |
| 覆盖 | EC2 UBTree 可见性 | Ustore ubtree 自带可见性信息 | index-only scan 路径与 Astore 不同 |
| 覆盖 | EC3 部分页未 all-visible | 最近修改的页 | 回表查 visibility |
| 覆盖 | EC4 索引未覆盖查询列 | 查询列不在索引 | 普通索引扫描 + 回表 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 索引名长度 | 63B | 超则截断/报错 |
| 复合索引列数 | 32（`INDEX_MAX_KEYS`）| 超报错 54011/42P16 |
| 唯一索引方法集 | btree / ubtree | 其余方法 UNIQUE 报错 |
| UBTree unique 检查 | 语句级延迟 | 并发插入冲突在语句末检测 |
| GLOBAL INDEX 跨 DN 数 | 1（集中式）/ N（分布式）| DN 数影响全局索引维护成本 |
| gin fastupdate 队列 | `gin_pending_list_limit` | 超阈值触发清理 |
| brin 范围块数 | `pages_per_range` | 默认 128 |
| 列存表索引 | 受列存类型限制 | 不支持类型不可索引 |

## 5. 组合覆盖建议

- **访问方法 × 查询形态**：核心矩阵。必测：hash×范围（不走）、gin×范围（不走）、
  btree×排序（走）、gist×近邻（走）、ubtree×等值ustore（走）。
- **访问方法 × 引擎**：astore+ubtree（报错）、ustore+ubtree（正常）、ustore+btree（版本差异）——
  与 `storage-engine.md` §3.1 联动。
- **唯一性 × 访问方法**：仅 btree/ubtree 支持 UNIQUE；hash/gist/gin/brin/spgist 报错。
- **GLOBAL vs LOCAL × 分布式形态 × 分布键**：分布键列 LOCAL、非分布键 GLOBAL、集中式退化。
- **表达式索引 × 函数稳定性 × 谓词匹配**：IMMUTABLE 误标 STABLE → 索引行为错误。
- **CONCURRENTLY × 并发 DDL × 崩溃**：失效索引与 55006 是回归热点。
- **部分索引 × 谓词蕴含**：优化器谓词蕴含判定是 bug 高发区（sqlancer NoREC/PQS 适用）。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：访问方法 × 查询形态 × 引擎 × 索引范围。
> 每行验证"是否走索引 + 结果正确"；**危险**行重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| IX-01 | btree × 等值 × astore × LOCAL | 走索引 | — |
| IX-02 | btree × 范围 × astore × LOCAL | 走索引 | — |
| IX-03 | ubtree × 等值 × ustore × LOCAL | 走索引，延迟 unique 检查 | **UBTree unique 延迟语义** |
| IX-04 | ubtree × 等值 × astore × LOCAL | **报错** | **危险：UBTree 仅 Ustore** |
| IX-05 | hash × 等值 × astore × LOCAL | 走索引 | — |
| IX-06 | hash × 范围 × astore × LOCAL | **不走索引** | **危险：hash 不支持范围** |
| IX-07 | gin × 包含 × astore × LOCAL | 走索引（`@>`） | — |
| IX-08 | gin × 范围 × astore × LOCAL | **不走索引** | **危险：gin 不支持范围** |
| IX-09 | btree × 等值 × astore × GLOBAL(非分布键) | 走全局索引 | **GLOBAL 跨 DN 一致性** |
| IX-10 | btree × 等值 × astore × LOCAL(非分布键) | 仅本 DN，跨 DN 须扫所有 DN | **危险：本地索引非分布键陷阱** |
| IX-11 | btree × 等值 × ustore × LOCAL + invalid | 不走 invalid 索引 | CONCURRENTLY 失效 |
| IX-12 | btree × 等值 × astore × LOCAL + partial(蕴含) | 走部分索引（查询谓词蕴含索引谓词） | **危险：谓词蕴含判定 bug** |

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | UBTree 可见性 + unique 延迟检查、GLOBAL INDEX、引擎×索引兼容矩阵、列存索引 | Ustore 唯一索引语义、全局索引跨 DN 一致性、引擎不匹配报错路径 |
| 对比 PG18 | PG18 引入 btree skip scan、非 btree 唯一索引作分区键、GIN 并行创建；**GaussDB 暂无对等**，且 GaussDB 限制唯一索引仅 btree/ubtree | 不可依赖 PG18 非 btree 唯一索引；按 GaussDB 实际支持度回归 |

## 7. 关联命令

- `references/ddl-syntax.md`（CREATE/ALTER/DROP INDEX、REINDEX、USING UBTREE、GLOBAL INDEX、CREATE TABLE WITH storage_type）
- `references/dml-syntax.md`（索引选择对 INSERT/UPDATE/DELETE 的影响、UBTree unique 延迟检查触发）
- `references/functions.md`（表达式索引中的 IMMUTABLE 函数判定、Oracle 函数稳定性）
- `references/data-types.md`（变长类型/Oracle 类型/列存类型索引可用性）
- 与 `storage-engine.md` §3.1 引擎×索引兼容、`distributed.md` §3.2 分布键×索引 联动

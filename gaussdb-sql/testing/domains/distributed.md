# 分布式 / DISTRIBUTE BY·跨节点（Distributed）

> 官方章节：DISTRIBUTE BY 子句、Streaming 算子、PGXC_NODE、max_datanodes（guide 2026 §7.12.9、§13、行 24998/2749/104254）。
> 命令层面见 `references/ddl-syntax.md`（CREATE TABLE DISTRIBUTE BY、REDISTRIBUTE）。

> **风险评分**：变更率 4/5 × 缺陷密度 4/5 = 16/25（高）

## 1. 特性语义

GaussDB 分**集中式**与**分布式**两种部署。分布式下表数据按 `DISTRIBUTE BY` 策略散布到多个
DN（datanode），CN（coordinator）负责解析与下推。分布式语义是 GaussDB 区别于原生 PG 的核心
特性，跨节点 JOIN、数据倾斜、重分布直接影响正确性与性能。

- **DISTRIBUTE BY HASH(col)**：按列 hash 散到各 DN，最常用。
- **DISTRIBUTE BY RANGE(col)**：按范围分片，利于范围查询但易倾斜。
- **DISTRIBUTE BY LIST(col)**：按枚举值分片。
- **DISTRIBUTE BY REPLICATION**：每个 DN 全量副本，适合小表/维度表。
- **DISTRIBUTE BY NONE**：不指定分布，集中式语义（单 DN）。
- **NODES (n1,n2,...)**：限定分布到指定 DN 子集。
- **REDISTRIBUTE**：运行时重分布算子，跨节点 JOIN 时按 join key 重新散列。
- **跨节点 JOIN**：CN 通过 broadcast/redistribute/gather 协调，Streaming 算子流转数据。
- **数据倾斜**：分布键基数低/NULL 多/单值主导时，某些 DN 数据量远超均值。
- **max_datanodes**：GUC，限定集群 DN 上限（guide 行 104254）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-volume](../factors/data-volume.md)、[data-distribution](../factors/data-distribution.md)（倾斜直接由分布决定）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 分布策略 | HASH / RANGE / LIST / REPLICATION / NONE | guide §7.12.9 |
| 分布键 | 单列 / 多列 / 表达式 / NULL | guide §7.12.9 |
| NODES 限定 | ALL DATANODES / 子集 / 单 DN | guide 行 2749/31411 |
| 集群形态 | 集中式（单 DN）/ 分布式（多 DN） | guide §13 |
| 跨节点 JOIN | broadcast / redistribute / gather | guide 行 24998/25002 |
| Streaming 类型 | REDISTRIBUTE / LOCAL REDISTRIBUTE / BROADCAST | guide 行 25026/27862 |
| 数据倾斜 | 均匀 / 低基数倾斜 / NULL 倾斜 / 单值主导 | 分布键语义 |
| max_datanodes | 默认 / 显式 SET | guide 行 104254 |
| join key vs 分布键 | 对齐（同分布）/ 不对齐（需重分布） | Streaming 算子 |

## 3. 等价类与期望行为

### 3.1 分布策略 × 数据落点

| 策略 | 分布键 | 等价类代表 | 期望 |
|------|--------|-----------|------|
| HASH | 单列基数高 | `DISTRIBUTE BY HASH(id)` | 均匀散到各 DN |
| HASH | 低基数列 | `DISTRIBUTE BY HASH(sex)` | 严重倾斜（仅 2 DN） |
| RANGE | 连续范围 | `DISTRIBUTE BY RANGE(time)` | 范围查询命中单 DN |
| LIST | 枚举值 | `DISTRIBUTE BY LIST(region)` | 各值落指定 DN |
| REPLICATION | 无键 | `DISTRIBUTE BY REPLICATION` | 每 DN 全量副本 |
| NONE | 无 | `DISTRIBUTE BY NONE` | 集中式，单 DN |

### 3.2 跨节点 JOIN × Streaming

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 同分布键 JOIN | 两表均 HASH(id) JOIN on id | DN 内连接，无需重分布 |
| EC2 不同分布键 JOIN | HASH(a) JOIN on b | 触发 REDISTRIBUTE by b |
| EC3 小表 broadcast | 维度表 REPLICATION JOIN 事实表 | broadcast 小表到所有 DN |
| EC4 LOCAL REDISTRIBUTE | DN 内多线程重分布 | Streaming LOCAL REDISTRIBUTE（guide 行 25026） |
| EC5 gather 汇聚 | 聚合结果回 CN | Streaming GATHER |

### 3.3 分布键 NULL / 倾斜

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 分布键 NULL | HASH(col) col 为 NULL | 落到固定 DN（hash NULL）；倾斜 |
| EC2 单值主导 | 90% 同一值 | 单 DN 承载 90% 数据；查询变慢 |
| EC3 范围热点 | RANGE(time) 近期数据 | 热点 DN 写入压力集中 |

### 3.4 NODES 限定 / 集中式

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 ALL DATANODES | 默认 | 散到全部 DN |
| EC2 NODES 子集 | `TO NODE(n1,n2)` | 仅落指定 DN |
| EC3 集中式 | 单 DN 集群 | DISTRIBUTE BY 退化为本地 |

### 3.5 REDISTRIBUTE 重分布

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 显式 REDISTRIBUTE | 中间结果按新键散 | Streaming REDISTRIBUTE |
| EC2 redistribute_agg hint | 聚合前重分布 | guide 行 28780 计划变化 |
| EC3 重分布失败 | 键类型不可 hash | 报错或退化 broadcast |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| DN 数量 | 1（集中式）/ N（分布式） | 决定散列空间 |
| max_datanodes | SET 上限 | 超限报错 |
| 分布键基数 | 1（单值）/ 高基数 | 基数=1 全倾斜 |
| NULL 占比 | 0% / 100% | 全 NULL 落单 DN |
| broadcast 表大小 | 小表 / 大表 | 大表 broadcast 内存爆炸 |
| NODES 列表 | 空 / 全部 / 子集 | 空列表报错 |

## 5. 组合覆盖建议

- **分布策略 × 分布键基数**：核心矩阵。必测 HASH+高基数（均匀）、HASH+低基数（倾斜）、RANGE+连续（热点）。
- **跨节点 JOIN × 分布键对齐**：同分布（DN 内）vs 不同分布（REDISTRIBUTE）vs REPLICATION（broadcast）。
- **数据倾斜 × NULL**：分布键全 NULL、单值主导、范围热点，验证计划与性能退化。
- **NODES 限定 × 集群形态**：集中式（单 DN）下 DISTRIBUTE BY 退化为本地语义。
- **Streaming 算子 × hint**：redistribute_agg / broadcast hint 改变计划。
- 与 `factors/data-volume.md`、`factors/data-distribution.md` 交叉。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | LOCAL REDISTRIBUTE、redistribute_agg hint、max_datanode GUC | 多线程重分布、聚合重分布计划、DN 上限 |
| 后续 | 自适应分布键推荐、在线 REDISTRIBUTE | 重分布期间一致性、键选择准确性 |

## 7. 关联命令

- `references/ddl-syntax.md`（CREATE TABLE DISTRIBUTE BY、ALTER TABLE DISTRIBUTE BY、REDISTRIBUTE）
- 系统视图：`PGXC_NODE`（节点信息）、Streaming 算子（EXPLAIN 输出）
- GUC：`max_datanodes`、`enable_streaming`
- Hint：`broadcast`/`redistribute`/`local_roundrobin`、`redistribute_agg`

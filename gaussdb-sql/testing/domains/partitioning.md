# 分区（RANGE / LIST / HASH + 分布式分区）

> 官方章节：GaussDB 分区表（guide §5.12，PG Ch 5.12 适配 + 分布式分区扩展）。
> 命令层面见 `references/ddl-syntax.md`（CREATE TABLE PARTITION / ALTER TABLE PARTITION / DISTRIBUTE BY）。
> **本域为 JIR / CERT / PQS 的核心校验域**：分区路由 × 分布式落点 × 全局索引是等价变形高危点。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

GaussDB 分区在 PG 派生 RANGE/LIST/HASH 分区之上叠加 **分布式分区**（DISTRIBUTE BY × PARTITION BY 组合），
是 sqlancer 路由正确性（JIR）与约束等价（CERT）的核心校验域。

- **分区策略**（PG 同构，guide §5.12）：RANGE（范围）/ LIST（列表）/ HASH（哈希）/ INTERVAL（间隔，自动建分区）。
- **分区键**：单列或多列；分区键类型约束（表达式分区键受限）。
- **子分区**：分区下再建子分区（二级分区，组合策略）。
- **默认分区**：`DEFAULT` 分区捕获无匹配值（PG 同构）。
- **全局索引 vs 本地索引**（GaussDB 扩展）：全局索引跨分区，本地索引单分区；唯一约束含分区键方可建本地唯一索引。
- **分区裁剪**：查询谓词含分区键时优化器裁剪无关分区（PQS 校验点）。
- **分布式分区**（GaussDB 特有）：`DISTRIBUTE BY` 决定跨节点分布，`PARTITION BY` 决定单节点内分区；
  两者组合决定数据最终物理落点（MR17 单/多节点一致性校验点，见 `distributed.md`）。
- **分区 DDL**：ADD/DROP/SPLIT/MERGE/EXCHANGE/RENAME PARTITION（见 `references/ddl-syntax.md`）。
- **分区约束**：UNIQUE/PK 须含全部分区键列（CERT 校验点，否则报 42P17）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[access-method](../factors/access-method.md)（global/local index） · [data-distribution](../factors/data-distribution.md)（分区键基数） · [join-shape](../factors/join-shape.md)（分区表 JOIN） · [distribute-strategy](../factors/distribute-strategy.md)（DISTRIBUTE BY × PARTITION BY） · [predicate-shape](../factors/predicate-shape.md)（裁剪谓词形态） · [null-handling](../factors/null-handling.md)（分区键 NULL 路由）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42P17 分区约束违反归 B；23514 无匹配分区归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 分区策略 | RANGE / LIST / HASH / INTERVAL | guide §5.12 |
| 分区键列数 | 单列 / 多列 | guide §5.12 |
| 子分区 | 无 / 二级（组合策略） | guide §5.12 |
| 默认分区 | 有 / 无 | guide §5.12 |
| 索引类型 | 全局 / 本地 | guide §5.12、`factors/access-method.md` |
| 分区裁剪 | 命中 / 不命中 / 部分命中 | guide 优化器章 |
| DISTRIBUTE BY | HASH / ROUNDROBIN / REPLICATION | `references/ddl-syntax.md`、`factors/distribute-strategy.md` |
| 分区键 NULL | NULL / 非 NULL | `factors/null-handling.md` |

## 3. 等价类与期望行为

### 3.1 分区路由

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| RANGE 命中 | EC1 正确分区 | `INSERT` 值落入 p2024q1 | 路由到 p2024q1；查询仅扫该分区 |
| LIST 命中 | EC2 正确分区 | `INSERT` 值匹配列表值 | 路由到对应分区 |
| HASH 命中 | EC3 正确分区 | `INSERT` 值 hash 落入某分区 | 路由到 hash 对应分区 |
| 无匹配无 DEFAULT | EC4 报错 | `INSERT` 值无分区可落 | 报 23514（无匹配分区，归 B） |
| DEFAULT 捕获 | EC5 落默认分区 | `INSERT` 值无匹配但有 DEFAULT | 路由到 DEFAULT 分区 |

### 3.2 分区约束（CERT）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| UNIQUE 缺分区键 | EC6 报错 | UNIQUE 不含分区键列 | 报 42P17（归 B） |
| UNIQUE 含分区键 | EC7 本地唯一 | UNIQUE 含全部分区键 | 可建本地唯一索引 |
| 全局唯一 | EC8 全局索引 | UNIQUE 不含分区键但建全局索引 | 需全局索引；跨分区唯一 |

### 3.3 分区裁剪（PQS）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 谓词含分区键 | EC9 裁剪 | `WHERE order_date='2024-03-01'` | 仅扫 p2024q1；不扫全分区 |
| 谓词不含分区键 | EC10 全扫 | `WHERE amount>100` | 扫全分区 |
| 部分命中 | EC11 部分裁剪 | `WHERE order_date>='2024-03-01'` | 扫 p2024q1 起后续分区 |

### 3.4 分布式分区（MR17）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| DISTRIBUTE BY HASH × PARTITION | EC12 组合落点 | 跨节点分布 + 节点内分区 | 单/多节点查询结果一致（MR17） |
| 跨节点分区 JOIN | EC13 Stream 重分布 | 两分区表 JOIN 分区键不同 | Stream Redistribute；JIR 校验 |

## 4. 边界值

- 分区键 NULL：RANGE/HASH 路由到特定分区或 DEFAULT（策略相关）；LIST 不匹配 DEFAULT。
- INTERVAL 分区自动建分区：边界值触发自动建分区，并发下可能竞争。
- 全局索引跨分区：DDL（SPLIT/MERGE）触发全局索引重建，代价高。
- 分区键表达式：受限，部分函数不可作分区键。
- DISTRIBUTE BY REPLICATION：每节点全量副本；JOIN 优化点但写入放大。

## 5. 组合覆盖建议

- **策略 × 路由 × 裁剪**：核心矩阵。必测 RANGE/LIST/HASH 命中与无匹配（EC1–EC5）、裁剪命中/全扫/部分（EC9–EC11）。
- **UNIQUE × 分区键 × CERT**：缺分区键报 42P17（EC6）；全局索引唯一（EC8）。
- **DISTRIBUTE BY × PARTITION × MR17**：组合落点单/多节点一致性（EC12/EC13）。
- **分区 DDL × 并发**：SPLIT/MERGE 与并发 DML（见 `ddl-dml-concurrency.md`）。
- **分区表 JOIN × JIR**：分区键相同的两表 JOIN 走分区智能连接（Partition-wise JOIN）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| guide 2026（V2.0-8.x） | 全局索引支持完善 | 全局唯一约束；DDL 重建代价 |
| guide 2026 | INTERVAL 自动分区 | 边界值触发自动建分区；并发竞争 |
| 后续 | 新分区策略 / 分布式分区优化 | 路由等价类扩充；MR17 种子 |

## 7. 关联命令

- `references/ddl-syntax.md`（CREATE TABLE PARTITION BY RANGE/LIST/HASH、ALTER TABLE ADD/DROP/SPLIT/MERGE/EXCHANGE PARTITION、DISTRIBUTE BY 子句）
- 关联域：`distributed.md`（DISTRIBUTE BY × 跨节点）、`indexing.md`（全局/本地索引）、`data-integrity.md`（分区约束 CERT）、`query-optimization.md`（分区裁剪 PQS/JIR）

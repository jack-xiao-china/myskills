# 并行查询（Parallel Query）

> 官方章节：Ch 15 Parallel Query（PDF 第 15628 行起）。
> 与 `mvcc-concurrency.md`（锁/事务）联动。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

PG 可用多 worker 并行执行查询：`Gather` / `Gather Merge` 节点汇聚 worker 结果。
worker 数受 `max_parallel_workers_per_gather`（默认 2）、`max_worker_processes`、
`max_parallel_workers` 限制。**实际可能少于计划**（pool 耗尽），导致计划次优。

并行安全分级（PDF 15699）：
- **parallel safe**：不与并行冲突，可在 worker 中执行。
- **parallel restricted**：不能在 worker 执行，但可在 leader（含 Gather 的计划其他位置）执行；不能出现在 Gather/Gather Merge 之下。
- **parallel unsafe**：连 leader 也不能执行；出现则**整条查询禁用并行**。

规划器**不**为 parallel-restricted 函数延迟求值以获取更优计划（PDF 15712）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[parallel-safety](../factors/parallel-safety.md) · [isolation-level](../factors/isolation-level.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（并行结果不等价归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 并行算子 | Parallel Seq Scan / Index Scan / Bitmap / Hash Join / Merge Join / Aggregate / Append | Ch 15.3 |
| Gather 形态 | Gather / Gather Merge | Ch 15.3 |
| 函数并行标注 | PARALLEL SAFE / RESTRICTED / UNSAFE | Ch 15.4 |
| worker 数 | 0 / 1 / N（受限于配置） | Ch 15.1 |
| 并行开关 | enable_parallel_append / enable_parallel_hash / enable_partitionwise_* | Ch 19 |
| 成本参数 | parallel_setup_cost / parallel_tuple_cost | Ch 19 |
| 最小扫描阈值 | min_parallel_table_scan_size / min_parallel_index_scan_size | Ch 19 |
| 协议 | 简单协议 / 扩展协议（非零 fetch count 禁并行） | Ch 15.2 |
| leader 参与 | parallel_leader_participation | Ch 19 |
| 工具命令并行 | CREATE INDEX（btree/gin/brin）/ VACUUM | max_parallel_maintenance_workers |

## 3. 等价类与期望行为

### 3.1 并行安全分级

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 函数标注 | EC1 SAFE | `lower()` 标 SAFE | 可在 worker 执行 |
| 函数标注 | EC2 RESTRICTED | 查询非引用表/临时序列 | 仅 leader；不出现在 Gather 下 |
| 函数标注 | EC3 UNSAFE | 写临时表/非可重入 | **整查询禁用并行** |
| 计划行为 | EC4 WHERE 为 restricted | 规划器不延迟求值 | 该表扫描不出现在并行部分 |

### 3.2 worker 可用性（PDF 15638）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 pool 充足 | 计划 N worker，池足 | N worker 并行 |
| EC2 pool 不足 | 池被占 | **少于计划，甚至 0 worker**；计划次优 |
| EC3 扩展协议非零 fetch | 客户端带 fetch count | **不并行**（libpq 不触发，自研客户端可）|
| EC4 disabled | max_parallel_workers_per_gather=0 | 禁用并行 |

### 3.3 Parallel Append（PDF 15687）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 普通 Append（并行计划内）| 各进程顺序执行子计划 | 协作完成一个再下一个 |
| EC2 Parallel Append | 进程均匀分布到子计划 | 多子计划同时执行，避免争用 |
| EC3 混合 partial/非 partial | 非并行索引扫描组合 | 非partial 单进程扫，多扫描并行 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| max_parallel_workers_per_gather | 0 | 禁并行 |
| min_parallel_table_scan_size | 默认 8MB | 小表不并行 |
| max_parallel_workers | 总并行 worker 上限 | 超则排队 |
| 并行嵌套 | worker 内不能再起 Gather | 防递归 |

## 5. 组合覆盖建议

- **算子 × 函数并行标注 × worker 数**：核心矩阵。必测：
  - SAFE 函数 + Hash Join + 充足 worker → 并行。
  - UNSAFE 函数出现在任意位置 → 整查询串行。
  - RESTRICTED 函数在 WHERE → 规划器不延迟（易回归点）。
- **Parallel Append × 分区表 × 非并行索引扫描**：与 `partitioning.md` 联动。
- **扩展协议 × fetch count**：自研客户端并行禁用回归。
- sqlancer NoREC 等价 oracle：并行 vs 串行结果必须一致（**结果等价是核心回归点**）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 并行/分区并行 join 改进、partitionwise join 更多场景 | 见 `version-delta/pg18-changelog.md` |

## 7. 关联命令

- `references/select-syntax.md`（触发并行的查询形态）
- `references/object-definition.md`（CREATE FUNCTION ... PARALLEL SAFE/RESTRICTED/UNSAFE）
- `references/maintenance.md`（并行 VACUUM / CREATE INDEX）
- `references/cursor.md`（DECLARE/CLOSE/FETCH/MOVE；扩展协议非零 fetch count 禁并行）
- `references/prepared-statement.md`（PREPARE/EXECUTE；扩展协议与并行交互）
- 配置：`max_parallel_workers_per_gather`、`min_parallel_table_scan_size` 等

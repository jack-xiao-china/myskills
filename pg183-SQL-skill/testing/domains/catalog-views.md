# 系统目录与系统视图（System Catalogs & Views）

> 官方章节：Ch 52 System Catalogs（PDF 第 47000 行起）、Ch 53 System Views（第 48000 行起）、
> Appendix E.4 PG18 新增视图（pg_aios / pg_stat_io 字节列 / pg_stat_get_backend_wal）。
> 命令：通过 SELECT 查询 `pg_class` / `pg_attribute` / `pg_type` / `pg_proc` / `pg_index` /
> `pg_constraint` / `pg_statistic` / `pg_statistic_ext` / `pg_stat_*` / `pg_aios` 等。

> **风险评分**：变更率 2/5 × 缺陷密度 2/5 = 4/25（低，但 PG18 新视图需首测）

## 1. 特性语义

系统目录（system catalogs）是 PostgreSQL 元数据的关系化投影，本身是普通表，可被任意
SELECT/JOIN；系统视图（system views）在目录之上提供稳定查询接口（如 `pg_stat_activity`、
`pg_stat_io`、`pg_aios`）。二者是 NoREC/DQE 随机查询的重要数据源——sqlancer 生成器常从
`pg_class`/`pg_attribute` 取对象元信息构造等价变形；catalog 返回错误或语义偏差是假阳性潜在来源。

- **核心目录**：
  - `pg_class`：所有表/索引/视图/序列/复合类型一行一对象，`relname`/`relnamespace`/`relkind`/
    `reltuples`（ANALYZE 后估算行数）/`relpages`。
  - `pg_attribute`：列定义，`attrelid`/`attname`/`atttypid`/`attnotnull`/`attidentity`。
  - `pg_type`：类型，`typname`/`typtype`/`typcategory`/`typreceive`。
  - `pg_proc`：函数/过程，`proname`/`proargtypes`/`provolatile`/`proleakproof`。
  - `pg_index`：索引定义，`indrelid`/`indkey`/`indisunique`/`indisready`。
  - `pg_constraint`：约束，`conname`/`contype`/`conrelid`/`conkey`。
  - `pg_inherits`/`pg_partitioned_table`：分区继承链。
  - `pg_statistic`/`pg_statistic_ext`：规划器统计（见 `planner-stats.md`）。
- **系统视图**：
  - `pg_stat_activity`：后端会话状态（`state`/`wait_event_type`/`query`）。
  - `pg_stat_io`：I/O 计数，PG18 新增 `read_bytes`/`write_bytes`/`extend_bytes`/`op_bytes`。
  - `pg_stat_replication`/`pg_stat_wal_receiver`：复制状态。
  - `pg_stat_checkpointer`：PG18 新增 `num_done`/`num_requested`。
  - `pg_backend_memory_contexts`：PG18 新增 `type`/`path` 列。
  - `pg_aios`（PG18）：AIO 句柄状态视图。
- **可见性与权限**：普通用户可查 `pg_stat_activity` 自身行及非敏感列；`pg_stat_replication`、
  `pg_stat_wal_receiver` 需复制角色或超级用户（与 `factors/privilege-role.md` 联动）。
- **一致性语义**：catalog 查询在事务快照内读取，DDL 提交后立即可见；`reltuples` 为估算值，
  非 live 行数（与 `ANALYZE` 时机相关）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [statement-complexity](../factors/statement-complexity.md)（简单 SELECT / JOIN catalog / 聚合 catalog）
> - [data-volume](../factors/data-volume.md)（对象数：少量表 / 大量分区 / 大量索引）
> - [transaction-state](../factors/transaction-state.md)（catalog 与 DDL 并发读取的事务快照）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)
> （catalog 查询错误多归 C 工具层——对象不存在/权限不足由 sqlancer 容忍集覆盖）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| catalog 类别 | pg_class / pg_attribute / pg_type / pg_proc / pg_index / pg_constraint / pg_statistic / pg_statistic_ext / pg_stat_io / pg_aios | Ch 52、53 |
| 查询复杂度 | 简单 SELECT / JOIN catalog / 聚合 catalog（count/sum） | Ch 53 |
| 数据规模（对象数） | 少量表 / 大量分区 / 大量索引 | Ch 52、53 |
| schema 变更并发 | 无 DDL / DDL 提交后读 / ALTER 进行中读（见旧/新 schema） | Ch 52 |
| 对象可见性 | 自有 schema / 跨 schema 同名 / 系统对象 | Ch 52.1 |
| 权限角色 | 超级用户 / 普通用户 / 复制角色 | Ch 53、factors/privilege-role |
| 统计新鲜度 | ANALYZE 后 / 过时 | Ch 14.2（reltuples） |

## 3. 等价类与期望行为

### 3.1 catalog 返回一致性

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| reltuples vs 实际行数 | EC1 一致 | ANALYZE 后查 pg_class.reltuples | 估算接近实际（非精确） |
| pg_attribute vs schema | EC2 DDL 后立即可见 | CREATE/ALTER TABLE 后查列定义 | 新列立即可见 |
| pg_index vs 实际索引 | EC3 索引元信息准确 | CREATE INDEX 后查 pg_index | indisunique 反映定义 |
| pg_constraint vs 定义 | EC4 约束元信息准确 | ALTER ADD CONSTRAINT 后 | contype/conkey 一致 |

### 3.2 pg_stat_* 统计准确性

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| pg_stat_io 字节列 | EC3 字节统计 | read_bytes/write_bytes/extend_bytes | 反映实际 I/O（非负，op_bytes 倍数趋势） |
| pg_stat_activity 状态 | EC1 会话状态 | state=active/idle | 反映当前后端 |
| pg_stat_checkpointer | EC2 checkpoint 计数 | num_done/num_requested | 单调递增 |

### 3.3 PG18 新视图

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| pg_aios | EC4 AIO 句柄状态 | 查 pg_aios | 句柄状态正确，非崩溃 |
| pg_stat_get_backend_wal() | EC5 WAL 统计 | 调用函数 | 返回 WAL I/O 计数 |
| pg_backend_memory_contexts.type/path | EC6 内存上下文 | 查 type/path 列 | 列存在且非空 |

### 3.4 catalog 与 DDL 并发 / 跨 schema

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| DDL 提交后读 | EC5 一致 | ALTER 后同一事务读 catalog | 见新 schema |
| ALTER 进行中读 | EC5 快照隔离 | 并发事务在 ALTER 期间读 | 见旧 schema（事务快照） |
| 跨 schema 同名对象 | EC6 命名空间解析 | public.t vs s.t | pg_namespace.oid 正确区分 |
| 普通用户可见性 | EC7 权限可见 | 普通用户查 pg_stat_replication | 权限不足错误（C 类，sqlancer 容忍） |

## 4. 边界值

- 对象名长度：63 字节上限（`NAMEDATALEN-1`），超长截断告警。
- 大量分区：`pg_inherits` / `pg_partitioned_table` 行数膨胀，JOIN catalog 性能退化。
- 大量索引：`pg_index` 行数与表索引数线性增长。
- `pg_statistic` 行数受 `statistics_target`（默认 100）控制，target=0 该列不收集。
- `pg_stat_io.op_bytes`：单次 I/O 块大小（PG18 默认 8192），字节列为 op_bytes 倍数。
- catalog 查询返回 NULL：`reltuples`/`relpages` 在 ANALYZE 前可为 -1/0。

## 5. 组合覆盖建议

- **catalog 类别 × 查询复杂度 × schema 并发**（pairwise）：核心矩阵。必测：
  - **DDL 并发读 catalog**（危险组合）：ALTER TABLE 进行中读 `pg_attribute` → 见旧 schema，
    若 NoREC 等价变形在 DDL 窗口内执行，可能误判为结果偏差（假阳性回归点）。
  - **大量分区 catalog 查询**（危险组合）：`pg_inherits` JOIN `pg_class` 在数千分区下性能退化，
    sqlancer 超时风险。
- **权限角色 × 视图类别**：普通用户查 `pg_stat_replication` → 权限错误（C 类，容忍）。
- **统计新鲜度 × reltuples 估算**：与 `planner-stats.md` 联动，过时统计致估算偏差。
- sqlancer oracle：从 catalog 取元信息构造等价变形时，应确保 catalog 读取在快照内一致，
  避免 DDL 窗口内读取导致 NoREC 假阳性。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 新增 `pg_aios` 视图（AIO 句柄状态） | 首测：查询不崩溃，状态列正确 |
| PG 18 | `pg_stat_io` 新增字节列 `read_bytes`/`write_bytes`/`extend_bytes`/`op_bytes` | 字节列存在、非负、op_bytes 倍数趋势 |
| PG 18 | 新增 `pg_stat_get_backend_wal()` 函数 | 返回 WAL I/O 计数，类型正确 |
| PG 18 | `pg_stat_checkpointer` 新增 `num_done`/`num_requested` | 计数单调递增 |
| PG 18 | `pg_backend_memory_contexts` 新增 `type`/`path` 列 | 列存在、非空 |
| PG 18.2 | `pg_stat_get_backend_wait_event` 辅助进程修复 | 辅助进程 wait event 不再误报 |

> 详见 `version-delta/pg18-changelog.md`。

## 7. 关联命令

- `references/database-admin.md`（SCHEMA / STATISTICS 管理，影响 catalog 元数据）
- `references/object-definition.md`（CREATE/ALTER TABLE/INDEX/CONSTRAINT，更新 pg_class/pg_attribute/pg_index/pg_constraint）
- `references/maintenance.md`（ANALYZE 更新 catalog 统计：reltuples/pg_statistic）
- `references/select-syntax.md`（查询 catalog / 系统视图的 SELECT 语法）

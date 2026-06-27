# 二进制日志与复制（Binlog & Replication）

> 官方章节：Ch 19 Replication（§19.1 配置 / §19.2 实现 / §19.3 安全 / §19.4 解决方案 / §19.5 注意事项，
> PDF 160802 行起）、§7.4.4 The Binary Log、§7.4.4.1 Binary Logging Formats；
> 命令 CHANGE REPLICATION SOURCE TO / CHANGE REPLICATION FILTER / START|STOP REPLICA（见 `references/replication-statements.md`）。

> **风险评分**：变更率 4/5 × 缺陷密度 4/5 = 16/25（高，主从一致性是核心 bug 面）

## 1. 特性语义

源（source）→ 副本（replica），通过**二进制日志（binlog）**传输事务变更。binlog 有三种格式：
**STATEMENT**（语句级）/ **ROW**（行级，默认）/ **MIXED**（自动选择）。复制拓扑含
**异步复制**（默认）/ **半同步复制**（`rpl_semi_sync_*` 插件）/ **组复制 MGR**（基于 Paxos 的冲突检测）。
**GTID**（全局事务标识）格式 `UUID:NUMBER`，8.4 起支持 tagged `UUID:TAG:NUMBER`。

关键事实（PDF 46696 / 46826 / 46534 / 2371 / 2382 / 2071 / 2502）：
- **ROW 为默认格式**（PDF 46826）；STATEMENT 格式下非确定函数（`NOW()`/`UUID()`/`RAND()`/
  `USER()`/`CONNECTION_ID()`）在副本重放结果与源不一致——主从不一致的核心 bug 源（PDF 46534）。
- **MGR 冲突检测依赖 row-based writeset**：当 binlog_format 非 ROW 时，writeset 冲突检测受限，
  **MGR 场景下 binlog_format 必须 ROW，MIXED 不再支持**（PDF 2502）。
- **MGR 单主模式**（single-primary）仅主可写、冲突检测简化；**多主模式**（multi-primary）所有成员可写、
  每个写集需冲突检测；**运行中不可切换单主/多主模式**（PDF 2371/2382）。
- **半同步复制**：源等待至少 N 个副本 ACK（`rpl_semi_sync_master_wait_for_slave_count`）；
  `rpl_semi_sync_master_timeout` 超时后**降级为异步**（丢失事务风险）。
- **GTID 一致性**：`gtid_mode=ON` 时事务标识全局唯一；`IGNORE_SERVER_IDS` 与 GTID 模式不兼容（PDF 2485）；
  加载 dump 时若两端均 `gtid_mode=ON` 易产生多余 GTID（PDF 21958）。
- **复制过滤**：`CHANGE REPLICATION FILTER` 设 `REPLICATE_DO_DB`/`REPLICATE_IGNORE_DB`/
  `REPLICATE_WILD_DO_TABLE` 等；过滤规则求值见 §19.2.5（PDF 46696/46700）。
- **存储引擎**：源/副本可用不同存储引擎（§19.4.4），但 **MyISAM 无事务、无 crash-safe 复制**，
  与 GTID/ROW 复制交互有陷阱（PDF 160824）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[isolation-level](../factors/isolation-level.md) · [storage-engine](../factors/storage-engine.md) · [concurrency-degree](../factors/concurrency-degree.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（复制错误多归 C 工具层）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| binlog_format | STATEMENT / ROW / MIXED | §7.4.4.1 / §19.2.1 |
| 复制拓扑 | 异步 / 半同步 / MGR 单主 / MGR 多主 | §19.4.10 / Ch 20 |
| GTID | ON / OFF | §19.1.3 |
| 非确定函数 | 存在（NOW/UUID/RAND/USER）/ 不存在 | §19.5.1 |
| 复制过滤 | DO_DB / IGNORE_DB / WILD / 无 | §19.2.5 |
| 半同步 ACK | 满足 / 超时降级 / 客户端数=0 | §19.4.10 |
| MGR 冲突 | 无冲突 / 写集冲突 / 认证失败 | Ch 20 |
| 存储引擎 | InnoDB / MyISAM（共用，须 InnoDB） | §19.4.4 |
| 隔离级 | 共用 isolation-level | factors/ |
| 并发度 | 共用 concurrency-degree | factors/ |

## 3. 等价类与期望行为

### 3.1 binlog_format × 非确定函数（PDF 46534 / 46826）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| STATEMENT + 确定函数 | EC1 | `INSERT INTO t VALUES (1+2)` | 主从一致 |
| STATEMENT + 非确定函数 | EC2 | `INSERT INTO t VALUES (NOW(),UUID(),RAND())` | **主从不一致**（bug 源）|
| ROW | EC3 | 任意 DML 行级 | 确定性主从一致 |
| MIXED | EC4 | 非确定语句自动转 ROW | 自动选择、一致 |

### 3.2 GTID 一致性（PDF 2071 / 2485 / 21958）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| GTID 唯一性 | EC5 | `gtid_mode=ON` 正常事务 | 事务标识全局唯一、可追溯 |
| tagged GTID | EC6 | `UUID:TAG:NUMBER`（8.4） | TAG 区分来源、`TRANSACTION_GTID_TAG` 权限 |
| IGNORE_SERVER_IDS × GTID | EC7 | `gtid_mode=ON` 设 IGNORE_SERVER_IDS | 不兼容、被拒绝（PDF 2485）|
| dump 重放多余 GTID | EC8 | 两端 `gtid_mode=ON` 加载 dump | 多余 GTID 不致错但难对账（PDF 21958）|

### 3.3 复制拓扑等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| MGR 单主 | EC9 | single-primary | 仅主可写、冲突检测简化 |
| MGR 多主 | EC10 | multi-primary | 全员可写、写集冲突检测 |
| MGR 模式切换 | EC11 | 运行中切换单主↔多主 | **不允许**（PDF 2382）|
| MGR × binlog_format | EC12 | MGR + MIXED | 拒绝/受限（PDF 2502）|
| 半同步满足 | EC13 | ACK 数≥阈值 | 事务提交后返回 |
| 半同步超时降级 | EC14 | `rpl_semi_sync_master_timeout` 到 | 降级异步、丢失 ACK（PDF 30433）|

### 3.4 复制过滤与存储引擎

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 过滤跳过 | EC15 | `REPLICATE_IGNORE_DB=db1` | db1 变更不在副本应用 |
| 过滤求值依赖格式 | EC16 | DO_DB × STATEMENT vs ROW | 求值规则随格式不同（§19.2.5）|
| MyISAM × 复制 | EC17 | 源 MyISAM、副本 InnoDB | 无事务、crash 不安全、GTID 陷阱 |
| 引擎不一致 | EC18 | 源≠副本引擎 | §19.4.4 允许但有约束 |

### 3.5 术语（8.4）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| SOURCE/REPLICA 术语 | EC19 | `CHANGE REPLICATION SOURCE TO` / `START REPLICA` | 8.4 标准术语 |
| 旧 MASTER/SLAVE 术语 | EC20 | `CHANGE MASTER TO` / `START SLAVE` | 8.0.26 起弃用、8.4 移除 |

## 4. 边界值

- `max_binlog_size`：binlog 文件大小上限，达到后轮转新文件。
- `binlog_row_event_max_size`：行级 binlog 事件最大字节数（PDF 26761）。
- GTID 格式：`UUID:NUMBER`（传统）/ `UUID:TAG:NUMBER`（8.4 tagged，TAG ≤8 字符）。
- `rpl_semi_sync_master_timeout`：半同步超时阈值（=0 即时降级；极大值近似强同步）。
- `rpl_semi_sync_master_wait_for_slave_count`：所需 ACK 副本数。
- 复制延迟：`SOURCE_HEARTBEAT_PERIOD`、`replica_net_timeout`、延迟复制 `SOURCE_DELAY`。
- `gtid_purged` / `gtid_executed` 集合边界（dump 重放对账）。

## 5. 组合覆盖建议

- **binlog_format × 非确定函数 × GTID**（pairwise）：必测 EC2（STATEMENT + 非确定函数，主从不一致）
  与 EC3（ROW 确定性）对照；GTID ON/OFF 横切。
- **危险组合**：
  - STATEMENT × 非确定函数（`NOW()`/`UUID()`/`RAND()`）→ 主从不一致，最高优先级回归。
  - MyISAM × 复制 / MyISAM × GTID → 无事务 crash 不安全。
  - 半同步超时降级 × 高并发 → 丢失 ACK、事务丢失。
  - MGR × MIXED → 受限/拒绝（PDF 2502）。
  - `REPLICATE_IGNORE_DB` × 跨库语句（STATEMENT 求值 vs ROW 求值差异）。
- **MGR 单主/多主 × 冲突写入**：多主模式并发写同一行触发认证失败。
- **过滤 × 格式 × 隔离级**：与 `isolation-level.md` 联动测隔离级对复制可见性的影响。

## 6. 版本 delta

> 来源：`docs/mysql-8.4-doc-en.a4.md`（Ch 19 + §7.4.4 + 8.4 release notes）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0.26 | **SOURCE/REPLICA 术语引入**（`CHANGE REPLICATION SOURCE TO`/`START REPLICA`，旧 MASTER/SLAVE 弃用） | 术语迁移等价类（EC19/EC20）；旧名兼容/弃用告警 |
| 8.4.0 | **旧 MASTER/SLAVE 系统变量与选项移除**（含 `--ssl`/`have_ssl` 等 8.0.26 弃用项，PDF 2563） | 旧名变量/选项在 8.4 报错；半同步 `Rpl_semi_sync_master_*` 状态变量命名（PDF 30433） |
| 8.4.0 | **tagged GTID**（`UUID:TAG:NUMBER`，`TRANSACTION_GTID_TAG` 权限，PDF 2071） | tagged GTID 生成/对账；与传统 `UUID:NUMBER` 共存 |
| 8.4.0 | **MGR × MIXED 不再支持**（writeset 冲突检测限 row-based，PDF 2502） | MGR 场景 binlog_format 必须 ROW；MIXED 被拒 |
| 8.4.0 | **`WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS()` 移除**（PDF 12260） | 改用 `WAIT_FOR_EXECUTED_GTID_SET()`；旧函数报错 |
| 8.4.0 | **单主模式预emptive GC**（`group_replication_garbage_collection` 系列，PDF 2371/3000） | 单主模式 GC 行为；多主模式无效果 |

## 7. 关联命令

- `references/replication.md`（复制配置、binlog 选项与变量）
- `references/replication-statements.md`（CHANGE REPLICATION SOURCE TO / CHANGE REPLICATION FILTER / START|STOP REPLICA / RESET BINARY LOGS AND GTIDS）
- `references/transaction-locking.md`（事务隔离级、行锁与复制可见性交互）

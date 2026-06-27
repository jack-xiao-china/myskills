# InnoDB 锁与死锁（InnoDB Locking & Deadlock）

> 官方章节：Ch 17.7 InnoDB Locking and Transaction Model（17.7.1 InnoDB Locking / 17.7.3 Locks Set by Different SQL Statements / 17.7.4 Phantom Rows / 17.7.5 Deadlocks in InnoDB）。
> 本域聚焦 **InnoDB 锁类型与死锁/锁等待**（bug profile：gap lock 范围锁、无索引全表锁、反向锁序死锁）。
> 关联域：[[mvcc-concurrency]]（RR/RC 隔离级与 gap lock 开关）、[[mvcc-concurrency]]（写冲突与插入意向锁）。

> **风险评分**：变更率 3/5 × 缺陷密度 5/5 = 15/25（高 — gap lock 是 MySQL 核心 bug 源，PG 无对应概念）

## 1. 特性语义

InnoDB 行级锁体系（均锁在**索引记录**上，无索引则走隐藏聚簇索引）：
- **共享/排他锁（S/X）**：S 允许多事务并发读，X 排他更新/删除。
- **意向锁（IS/IX）**：表级锁，预示事务将在行级加 S/X 锁。`SELECT ... FOR SHARE` 取 IS，`SELECT ... FOR UPDATE` 取 IX。意向锁之间兼容，仅与全表请求（如 `LOCK TABLES ... WRITE`）冲突。
- **记录锁（record lock）**：锁单条索引记录，`lock_mode X locks rec but not gap`。
- **间隙锁（gap lock）**：锁索引记录之间的“间隙”（含首记录前、末记录后）。纯抑制性，仅防插入，不防读写；S/X gap lock 互相兼容。**RR 默认开启，RC 关闭**（除外键约束检查/唯一键重复检查）。
- **next-key 锁**：记录锁 + 前隙锁，RR 默认范围扫描锁型，防幻读。
- **插入意向锁（insert intention lock）**：INSERT 前的 gap lock，允许同间隙不同插入位置并发。
- **AUTO-INC 锁**：表级锁，由 `innodb_autoinc_lock_mode`（0/1/2）控制算法。
- **谓词锁（predicate lock）**：仅 SPATIAL 索引，锁 MBR。

关键事实：
- 死锁自动检测（`innodb_deadlock_detect=ON` 默认），回滚 victim，报 **1213**（`40001`，`ER_LOCK_DEADLOCK`）。
- 关闭死锁检测时依赖 `innodb_lock_wait_timeout` 超时回滚。
- 锁等待超时报 **1205**（`HY000`，`ER_LOCK_WAIT_TIMEOUT`），受 `innodb_lock_wait_timeout`（默认 50s）控制。
- `innodb_rollback_on_timeout` 控制超时回滚范围（默认 OFF 仅回滚当前语句）。
- RR 默认隔离级下用 next-key lock 防幻读；RC 关 gap lock → 幻读可能。
- 无索引 DML：每行被锁，等价全表锁，阻塞所有插入（严重）。
- 唯一索引等值查询：仅记录锁，不加 gap；非唯一/范围查询：next-key + gap。
- `NOWAIT`：遇锁立即报 **3572**（`HY000`）；`SKIP LOCKED`：跳过被锁行。
- 与 PG 不同：**MySQL gap lock 是范围锁**，PG 无 gap lock 概念（PG 用 SI/SSI MVCC，非范围锁）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [isolation-level](../factors/isolation-level.md) — RC / RR / Serializable（READ UNCOMMITTED 边缘）
> - [concurrency-degree](../factors/concurrency-degree.md) — 单事务 / 2 并发 / 多并发
> - [transaction-state](../factors/transaction-state.md) — active / committed / aborted / in-doubt
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（1213/1205 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 锁类型 | record / gap / next-key / IS / IX / insert-intention / AUTO-INC / predicate | 17.7.1 |
| 隔离级（共用 isolation-level）| READ UNCOMMITTED / RC / RR / Serializable | 17.7.2.1 |
| 索引类型 | 唯一索引 / 非唯一索引 / 无索引（→全表锁）| 17.7.1 / 17.7.3 |
| 查询形态 | 等值查询 / 范围查询 | 17.7.2.1 / 17.7.4 |
| DML 类型 | SELECT FOR UPDATE / SELECT FOR SHARE / UPDATE / DELETE / INSERT / INSERT ... ON DUPLICATE KEY UPDATE / REPLACE | 17.7.3 |
| 并发度（共用 concurrency-degree）| 1 / 2 / N | 17.7.5 |
| 事务状态（共用 transaction-state）| active / committed / aborted / in-doubt | 17.7.5 |
| AUTO-INC 模式 | innodb_autoinc_lock_mode = 0 / 1 / 2 | 17.7.3 |

## 3. 等价类与期望行为

### 3.1 锁类型等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 索引×查询 | EC1 等值唯一索引 | `SELECT ... WHERE id=100 FOR UPDATE`（id 唯一索引）| 仅记录锁，不加 gap，不阻塞前后插入 |
| 索引×查询 | EC2 等值非唯一索引 | `SELECT ... WHERE b=2 FOR UPDATE`（b 非唯一索引）| next-key + gap，阻塞间隙插入 |
| 查询形态 | EC3 范围查询 | `WHERE id BETWEEN 10 AND 20 FOR UPDATE` | next-key 锁多区间（(10,11]/(11,13]/(13,20]/(20,+∞)）|
| 索引 | EC4 无索引 DML | `UPDATE t SET ... WHERE b=3`（b 无索引）| 全表锁（每行加 X 锁），阻塞所有插入（严重）|
| 隔离级×gap | EC5 RR gap 防幻读 | RR 下范围扫描后另一事务插入间隙 | 插入阻塞，无幻读 |
| 隔离级×gap | EC6 RC 无 gap | RC 下范围扫描后另一事务插入间隙 | 插入成功，幻读可能（除外键/唯一键检查）|
| 锁型 | EC7 插入意向锁并发 | 两事务同间隙插入不同值（5 与 6）| 互不阻塞，均成功 |
| 锁型 | EC8 AUTO-INC 锁 | 批量插入自增列，mode 0/1/2 | mode 0/1 表级锁串行；mode 2 无表锁高并发 |

### 3.2 死锁与锁等待等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 锁顺序 | EC1 一致顺序 | T1,T2 同序 lock A→B | 无死锁 |
| 锁顺序 | EC2 反向顺序 | T1: A→B, T2: B→A | 死锁，回滚 victim **1213**（`40001`）|
| 间隙锁冲突 | EC3 gap×插入意向 | T1 持 gap，T2 插入意向等待 | T2 阻塞，超时报 **1205** |
| 重复键死锁 | EC4 INSERT 共享锁升级 | 三事务同插重复键，rollback 后 S 锁互持 | 死锁 1213 |
| NOWAIT | EC5 立即失败 | `SELECT ... FOR UPDATE NOWAIT` 遇锁 | **3572** 立即 |
| SKIP LOCKED | EC6 跳过 | `SELECT ... FOR UPDATE SKIP LOCKED` 遇锁 | 跳过该行，返回其余 |
| 超时 | EC7 锁等待超时 | T1 持锁不提交，T2 等待超过 `innodb_lock_wait_timeout` | **1205**，回滚（受 `innodb_rollback_on_timeout`）|

## 4. 边界值

- `innodb_lock_wait_timeout`：默认 50s；边界 0（立即超时）与极大值（等价无限等待）。仅作用于 InnoDB **行锁**，不作用于 MySQL 表锁。
- `innodb_deadlock_detect`：ON（默认）/ OFF；OFF 时退化为超时回滚。
- `innodb_rollback_on_timeout`：OFF（默认，仅回滚当前语句）/ ON（回滚整个事务）。
- `innodb_autoinc_lock_mode`：0（传统表级锁）/ 1（bulk 表级锁）/ 2（交错，高并发，值不连续）。
- 死锁检测开销：高并发下检测器本身成瓶颈，可关检测+靠超时。
- gap lock 的间隙为索引值间隙；空间隙、单值间隙、supremum 伪记录间隙均需覆盖。
- 唯一索引多列复合索引：仅当查询用到全部列且等值时才免 gap，部分列仍加 gap。

## 5. 组合覆盖建议

- **锁类型 × 隔离级 × 索引类型** pairwise：重点 EC1–EC6。
- 危险组合：
  - **RR × 范围查询 × gap lock** → 间隙插入阻塞/死锁（EC3+EC5）。
  - **无索引 × DML** → 全表锁（EC4），并发急剧下降，必测。
  - **AUTO-INC × 批量插入** mode 0/1 → 表级锁串行化瓶颈。
  - **INSERT 重复键 × 多事务** → 共享锁升级死锁（EC4 死锁）。
- 死锁 EC1–EC4 必测：一致顺序（无死锁）、反向（1213）、gap×插入意向（1205）、重复键升级（1213）。
- NOWAIT/SKIP LOCKED 的 3572 与跳过返回集正确性。
- `innodb_rollback_on_timeout` ON/OFF × 超时回滚范围。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 8.0 | 死锁检测改进；`innodb_deadlock_detect` 可动态关闭 | 关闭检测后靠超时回滚的正确性 |
| MySQL 8.4 | `innodb_table_locks=0` 对 `LOCK TABLES ... WRITE` 显式锁无效化调整；锁监视输出调整 | 表锁与行锁交互、`performance_schema.data_locks` 可见性 |

## 7. 关联命令

- `references/transaction-locking.md`（LOCK TABLES / SET TRANSACTION / FOR UPDATE / FOR SHARE / NOWAIT / SKIP LOCKED）
- `references/innodb-system-tables.md`（`performance_schema.data_locks` / `data_lock_waits` / `INNODB_METRICS` / SHOW ENGINE INNODB STATUS）
- `references/ddl-dml.md`（UPDATE/DELETE/INSERT/REPLACE 隐式锁）
- 域索引：[[mvcc-concurrency]]、[[mvcc-concurrency]]

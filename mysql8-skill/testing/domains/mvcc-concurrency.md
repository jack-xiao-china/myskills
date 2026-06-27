# 并发控制/MVCC（索引）

> 官方章节：Ch 17.7 InnoDB Locking and Transaction Model（17.7.1 InnoDB Locking / 17.7.2 InnoDB Transaction Model / 17.7.4 Phantom Rows / 17.7.5 Deadlocks in InnoDB）。
> **本域为索引域**：MySQL MVCC 体系比 PG 简单（无 SSI，SERIALIZABLE 用锁实现），故不拆分，内部用子节聚合隔离级 + 锁 + 并发写三主题。
> 详细锁语义（S/X、gap、next-key、insert intention、AUTO-INC、predicate）见 [[innodb-locking]]；本域聚焦隔离级语义、MVCC 可见性、并发写冲突与错误码归并。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高 — gap lock 范围锁与 RR 默认是核心 bug 源，但无 SSI 复杂度）

## 1. 特性语义

**声明**：MySQL（InnoDB）MVCC 比 PostgreSQL 简单——**无 SSI**。本域聚合隔离级 + 锁 + 并发写，详细锁类型/死锁语义见 [[innodb-locking]]。

InnoDB 事务模型结合多版本并发控制（MVCC）与传统两阶段锁：
- **读不阻塞写、写不阻塞读**（consistent nonlocking read，Oracle 风格）。
- 行级锁锁在**索引记录**上，锁信息空间高效，无需锁升级。
- MVCC 通过 **undo log + read view** 实现一致性非锁定读：RR 快照固定于事务首次读，RC 每语句刷新快照。

**4 隔离级**（SQL:1992 全集，PDF 146288 / 146283）：
- **READ UNCOMMITTED**：脏读，SELECT 非锁定读可能读到更早版本；其余行为同 RC。
- **READ COMMITTED**：每条一致读设自身新快照；gap lock 关闭（仅外键/唯一键检查保留）→ 幻读可能；UPDATE 对已锁行做"半一致读"。
- **REPEATABLE READ**（**默认**）：同事务内一致读共享首读快照；用 next-key lock 防幻读（gap lock 开启）。
- **SERIALIZABLE**：等同 RR，但 autocommit 关闭时**隐式将普通 SELECT 转为 `SELECT ... FOR SHARE`**（共享 next-key 锁）。

**与 PG 关键差异**：
- MySQL **无 SSI**：SERIALIZABLE 用锁（共享 next-key 锁）实现，并发下更易死锁（1213），与 PG SSI 主动 abort（40001）机制不同。
- MySQL gap lock 是**范围锁**（锁索引间隙），PG 无 gap lock 概念。
- MySQL RR 默认且**额外防幻读**（next-key lock）；PG RR 也防幻读（快照）但语义来源不同。
- MySQL 无 `ON CONFLICT`，等价语法为 `INSERT ... ON DUPLICATE KEY UPDATE` / `INSERT IGNORE`。

**错误码**：
- 死锁自动检测（`innodb_deadlock_detect=ON` 默认）→ 回滚 victim → **ER_LOCK_DEADLOCK 1213**（SQLSTATE `40001`）。
- 锁等待超时 → **ER_LOCK_WAIT_TIMEOUT 1205**（SQLSTATE `HY000`），受 `innodb_lock_wait_timeout`（默认 50s）控制。
- 关闭死锁检测时，死锁依赖 1205 超时回滚。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [isolation-level](../factors/isolation-level.md) — RU / RC / RR / Serializable（**去 SSI**，Serializable 用锁）
> - [transaction-state](../factors/transaction-state.md) — active / committed / aborted / in-doubt
> - [concurrency-degree](../factors/concurrency-degree.md) — 单事务 / 2 并发 / 多并发
> - [lock-mode](../factors/lock-mode.md) — record / gap / next-key / insert-intention / S/X / IS/IX
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（1213/1205 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 隔离级（共用 isolation-level）| RU / RC / RR / Serializable | §17.7.2.1 |
| 快照来源 | 语句级(RC) / 事务级(RR/Serializable) | §17.7.2.1, §17.7.2.3 |
| DML | SELECT / INSERT / UPDATE / DELETE / SELECT...FOR UPDATE/FOR SHARE | §17.7.2, §17.7.3 |
| 冲突类型 | 脏读 / 不可重复读 / 幻读 / 写-写冲突 / 死锁 | §17.7.4, §17.7.5 |
| 锁型（共用 lock-mode）| record / gap / next-key / insert-intention / S/X | §17.7.1 |
| 并发度（共用 concurrency-degree）| 单事务 / 2 并发 / 多并发 | §17.7.5 |
| 事务状态（共用 transaction-state）| active / committed / aborted / in-doubt | §17.7.2.2 |
| 冲突解决语法 | `ON DUPLICATE KEY UPDATE` / `INSERT IGNORE` / `SAVEPOINT` | §15.3.1 |

## 3. 等价类与期望行为

### 3.1 隔离级 × 冲突类型矩阵

| 隔离级 | 脏读 | 不可重复读 | 幻读 | 写-写冲突 | 期望 SQLSTATE（冲突时）|
|--------|:----:|:---------:|:----:|:--------:|----------------------|
| READ UNCOMMITTED | **可能** | 可能 | 可能 | 1213/1205 | 脏读为预期；写锁仍生效 |
| READ COMMITTED | 不可能 | **可能** | **可能**（gap lock 关）| 1213/1205 | RC 语句级快照；幻读为预期 |
| REPEATABLE READ（默认）| 不可能 | 不可能 | **不可能**（next-key lock）| 1213/1205 | RR 事务级快照；gap lock 防幻读 |
| SERIALIZABLE | 不可能 | 不可能 | 不可能 | **1213 高发**（共享 next-key 锁）| SELECT→FOR SHARE，并发更易死锁 |

> 注：MySQL 中"不可能"由锁机制保证（非 SSI abort）。SERIALIZABLE 下并发 SELECT...FOR SHARE 与 UPDATE 易触发 1213 死锁——**与 PG SSI 的 40001 abort 机制本质不同**。

### 3.2 并发写冲突等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 死锁 | EC1 反向锁序 | T1 锁 A→B，T2 锁 B→A | **1213**（`40001`）回滚 victim |
| 死锁 | EC2 gap + insert 冲突 | T1 持 gap lock，T2 insert 入间隙 | **1213** 或 1205（视检测开关）|
| 锁等待 | EC3 同行 X 锁争用 | T1 持 X 锁，T2 请求 X 锁 | **1205**（`HY000`）超时后回滚当前语句 |
| 锁等待 | EC4 NOWAIT 语义 | `SELECT ... FOR UPDATE NOWAIT` 遇锁 | **3572**（`HY000`）立即报错 |
| ON CONFLICT 等价 | EC5 ON DUPLICATE KEY UPDATE | 并发 INSERT 命中唯一键 | UPDATE 已存在行（不报错）|
| ON CONFLICT 等价 | EC6 INSERT IGNORE | 并发 INSERT 命中唯一键 | 跳过插入，warning 不报错 |
| 保存点 | EC7 SAVEPOINT 回滚 | SAVEPOINT s; ... ROLLBACK TO s | 回滚至保存点，锁不释放至保存点之后 |

### 3.3 ON DUPLICATE KEY UPDATE 可见性等价（RC 下）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ON DUPLICATE KEY UPDATE | EC1 命中并发未提交 | 行被另一未提交事务占 | 等待 X 锁释放后 UPDATE |
| ON DUPLICATE KEY UPDATE | EC2 RR 下并发 | 快照不一致 | 等待锁 → UPDATE 或 1213 |

## 4. 边界值

- RR 快照固定于**事务首次一致读**；后续非锁定 SELECT 共享同一快照（§17.7.2.3）。
- RC 每条一致读设新快照；跨语句不可重复读为预期行为。
- SERIALIZABLE 在 autocommit 关闭时将普通 SELECT 隐式转 `SELECT ... FOR SHARE`；autocommit 开启时 SELECT 独立事务可作非锁定一致读（§17.7.2.1）。
- gap lock 在 RC **关闭**（仅外键约束检查/唯一键重复检查保留）；RR 默认开启（§17.7.1）。
- **唯一索引等值查询**：仅记录锁，不加 gap（前提：单列唯一索引）；**非唯一索引/范围查询**：next-key + gap（§17.7.1, §17.7.2.1）。
- 无索引 DML：每行被锁，等价全表锁，阻塞所有插入（严重，§17.7.3）。
- `innodb_lock_wait_timeout` 默认 50s；超时仅回滚**当前语句**（非整个事务），除非 `--innodb-rollback-on-timeout`（§17.7.5）。
- `SET TRANSACTION ISOLATION LEVEL` 须在事务首条语句前；否则报错。
- 不建议在 RR 事务内混用锁定语句（UPDATE/DELETE/FOR UPDATE）与非锁定 SELECT——两状态不一致（§17.7.2.1）。

## 5. 组合覆盖建议

- **隔离级 × DML × 冲突类型**：4×5×5 全交叉成本高，用 pairwise，但**危险组合必测**：
  - RR × 幻读 → 应被 next-key lock 阻止（MySQL 加强点，易回归）。
  - RC × 幻读 → 幻读为预期（gap lock 关）。
  - SERIALIZABLE × 并发 UPDATE 同行 → **1213 死锁高发**（共享 next-key 锁 + X 锁冲突）。
  - RC × `ON DUPLICATE KEY UPDATE` × 并发 → 命中未提交行等待后 UPDATE。
- 死锁/锁等待场景：2 并发事务 + 反向锁序 / gap+insert 是 1213/1205 的核心触发路径。
- sqlancer EET/TLP/NoREC oracle 的"等价变形"应在此域登记等价前提（同快照、同隔离级、同锁型）。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：隔离级 × DML × 冲突类型 × 冲突解决语法。
> 每行验证可见性/异常/锁语义；**危险**行重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| MV-01 | RC × SELECT × 脏读 × 无 | 脏读不可能（RC 不读未提交） | — |
| MV-02 | RC × SELECT × 不可重复读 × 无 | 不可重复读为预期 | — |
| MV-03 | RC × SELECT × 幻读 × 无 | **幻读为预期**（gap lock 关） | **危险：RC × 幻读——应允许，与 RR 对比易回归** |
| MV-04 | RR × SELECT × 幻读 × 无 | **幻读被阻止**（next-key lock） | **危险：RR × 幻读——MySQL 核心防幻读，易回归** |
| MV-05 | RR × UPDATE × 不可重复读 × 无 | 不可重复读被阻止 | — |
| MV-06 | SERIALIZABLE × SELECT × 幻读 × 无 | 幻读被阻止（SELECT→FOR SHARE） | — |
| MV-07 | SERIALIZABLE × UPDATE × 写-写 × 无 | **1213 死锁** | **危险：SERIALIZABLE × 并发写——共享 next-key + X 锁冲突，1213 高发** |
| MV-08 | RC × INSERT × 写-写 × ON DUPLICATE KEY UPDATE | 命中唯一键→UPDATE | **危险：RC × ON DUPLICATE × 并发——等价 PG ON CONFLICT 路径** |
| MV-09 | RR × INSERT × 写-写 × INSERT IGNORE | 命中唯一键→跳过 | — |
| MV-10 | RC × DELETE × 锁等待 × NOWAIT | **3572** 立即报错 | NOWAIT 边界 |
| MV-11 | RR × UPDATE × 死锁 × 无（反向锁序）| **1213** 回滚 victim | **危险：gap + insert / 反向锁序死锁** |
| MV-12 | RU × SELECT × 脏读 × 无 | **脏读为预期** | RU 边缘，READ UNCOMMITTED 行为同 RC + 脏读 |

## 6. 版本 delta

> 来源：MySQL 8.0 → 8.4 changelog（§17.7 无隔离级/锁模型重大变更条目）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 8.0 → 8.4 | 隔离级/快照可见性无重大变更 | RR 默认稳定，4 级映射、gap lock 语义、next-key 防幻读不变；§3.1 矩阵回归基线 |
| MySQL 8.0 → 8.4 | `innodb_deadlock_detect` 默认仍 ON | 1213 检测路径稳定；关闭后依赖 1205 超时路径回归 |
| MySQL 8.0 → 8.4 | `innodb_lock_wait_timeout` 默认仍 50s | 1205 超时 + 当前语句回滚行为回归 |

## 7. 关联命令

- [references/transaction-locking.md](../../references/transaction-locking.md)（BEGIN/COMMIT/ROLLBACK/SET TRANSACTION/SAVEPOINT）
- [references/innodb-system-tables.md](../../references/innodb-system-tables.md)（`information_schema.INNODB_TRX`/`INNODB_LOCKS`/`INNODB_LOCK_WAITS`）
- 域内详细锁语义：[[innodb-locking]]（锁类型/死锁/锁等待/无索引全表锁）
- 域索引：本文件（mvcc-concurrency）

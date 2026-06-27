# 锁与死锁（Locking & Deadlock / Scheduling）

> 官方章节：Ch 13.3 Explicit Locking（PDF 14503 行起）、13.3.4 死锁检测。
> 本域从原 `mvcc-concurrency.md` 拆出，聚焦**锁调度与死锁**（bug profile：调度死锁）。
> 关联域：[[transaction-isolation]]（可见性）、[[concurrent-write-conflict]]（写冲突/SSI abort）。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

PostgreSQL 显式/隐式锁体系：
- **8 级表锁**（ACCESS SHARE → ACCESS EXCLUSIVE，强度递增）。
- **4 级行锁**（FOR UPDATE / FOR NO KEY UPDATE / FOR SHARE / FOR KEY SHARE）。
- **页锁**（内部管理，用户不可控）。
- **advisory lock**（应用级锁，`pg_advisory_lock` 系列函数）。
- 死锁由系统自动检测并 abort 一方（13.3.4）。
- `NOWAIT`：遇锁立即抛 **55P03**（lock_not_available）。
- `SKIP LOCKED`：跳过被锁行，不报错。
- `FOR UPDATE`/`FOR SHARE` 子句在 SELECT/MERGE 中加行锁。

关键事实：
- 行锁与表锁冲突矩阵见 Table 13.2/13.3。
- 死锁检测器周期性唤醒，abort 投入较少的事务。
- 预编译事务（PREPARE TRANSACTION）持有锁直至 `COMMIT PREPARED`。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [transaction-state](../factors/transaction-state.md) — active/committed/aborted/in-doubt
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（40P01/55P03 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 锁模式 | 8 级表锁 / 4 级行锁 / advisory | Ch 13.3 |
| 锁粒度 | 行级 / 表级 / 页级 / advisory | Ch 13.3 |
| NOWAIT | 有 / 无 | Ch 13.3.2 |
| SKIP LOCKED | 有 / 无 | Ch 13.3.2 |
| FOR UPDATE 子句 | 无 / FOR UPDATE / FOR SHARE / FOR NO KEY UPDATE / FOR KEY SHARE | Ch 13.3.2 |
| 事务状态（共用 transaction-state）| active / committed / aborted / in-doubt | Ch 13.3.4 |

## 3. 等价类与期望行为

### 3.1 死锁等价类（原 §3.2）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 锁顺序 | EC1 一致顺序 | T1,T2 同序 lock A→B | 无死锁 |
| 锁顺序 | EC2 反向顺序 | T1: A→B, T2: B→A | 死锁，一方 abort **40P01**（deadlock_detected）|
| 锁粒度 | EC3 行级 vs 表级 | UPDATE vs LOCK TABLE | 阻塞或死锁 |
| NOWAIT | EC4 立即失败 | SELECT FOR UPDATE NOWAIT 遇锁 | **55P03**（lock_not_available）|

### 3.2 锁等待等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 等待策略 | EC1 阻塞等待 | SELECT FOR UPDATE 遇锁 | 阻塞至持锁事务结束 |
| 等待策略 | EC2 NOWAIT | SELECT FOR UPDATE NOWAIT 遇锁 | 55P03 立即 |
| 等待策略 | EC3 SKIP LOCKED | SELECT ... SKIP LOCKED 遇锁 | 跳过该行，返回其余 |
| 锁升级 | EC4 行锁与表锁冲突 | FOR UPDATE 与 LOCK TABLE | 阻塞/死锁 |

## 4. 边界值

- advisory lock 的 key 空间为 bigint（应用自行约定语义）。
- `lock_timeout` / `deadlock_timeout` 可调；边界为 0（立即）与无限。
- 页锁用户不可直接触发，仅内部脏页场景。
- 预编译事务需 `max_prepared_transactions > 0`，否则报错。

## 5. 组合覆盖建议

- **FOR UPDATE × 锁模式 × NOWAIT**：重点 NOWAIT/SKIP LOCKED 的 55P03 与跳过行为。
- **死锁 EC1–EC4** 必测，覆盖一致顺序（无死锁）、反向（40P01）、粒度冲突、NOWAIT（55P03）。
- 行锁 4 变体（UPDATE/NO KEY UPDATE/SHARE/KEY SHARE）成对冲突矩阵采样。
- SKIP LOCKED 在分页/任务队列语义下的返回集正确性。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 锁/死锁检测器调整？见 `version-delta/pg18-changelog.md` | 待提炼 |

## 7. 关联命令

- `references/select-syntax.md`（FOR UPDATE / SHARE / NOWAIT / SKIP LOCKED）
- `references/transaction-control.md`（LOCK TABLE / PREPARE TRANSACTION）
- `references/data-modification.md`（UPDATE/DELETE 隐式行锁）
- 域索引：[[mvcc-concurrency]]

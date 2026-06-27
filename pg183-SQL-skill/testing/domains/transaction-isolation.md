# 事务隔离与可见性（Transaction Isolation & Visibility）

> 官方章节：Ch 13.2 Isolation Levels（PDF 14499 行起）、Table 13.1。
> 本域从原 `mvcc-concurrency.md` 拆出，聚焦**可见性语义**（bug profile：可见性错）。
> 关联域：[[locking-deadlock]]（锁/死锁）、[[concurrent-write-conflict]]（写冲突/SSI abort）。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

PostgreSQL 采用 MVCC（多版本并发控制）：读不阻塞写、写不阻塞读。
SQL 标准定义 4 级隔离，**PG 内部只实现 3 级**（Read Uncommitted 行为等同 Read Committed），
并通过 **SSI（Serializable Snapshot Isolation）** 实现 Serializable。

关键事实（PDF 14500 / 14499）：
- Read Uncommitted ≡ Read Committed（PG 映射）。
- PG 的 Repeatable Read **额外阻止 phantom read**（强于标准）。
- Serializable = SSI，阻止所有标准现象含序列化异常。
- 默认隔离级 = Read Committed。
- 快照在事务首条语句（RR/SSI）或每条语句（RC）建立。
- 可见性规则：行版本对快照可见当且仅当 xmax 未提交或 > 快照，xmin 已提交且 ≤ 快照。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [isolation-level](../factors/isolation-level.md) — RU(≡RC)/RC/RR/Serializable
> - [transaction-state](../factors/transaction-state.md) — active/committed/aborted/in-doubt
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（40001/40P01 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 隔离级（共用 isolation-level）| RU(≡RC) / RC / RR / Serializable | Ch 13.2 |
| 快照来源 | 语句级(RC) / 事务级(RR/SSI) | Ch 13.2 |
| DML | SELECT / INSERT / UPDATE / DELETE / MERGE | Ch 13.2 |
| 冲突类型 | 脏读 / 不可重复读 / 幻读 / 序列化异常 | Table 13.1 |
| 事务状态（共用 transaction-state）| active / committed / aborted / in-doubt | Ch 13.2 |

## 3. 等价类与期望行为

### 3.1 隔离级 × 冲突类型矩阵（Table 13.1 映射）

| 隔离级 | 脏读 | 不可重复读 | 幻读 | 序列化异常 | 期望 SQLSTATE（冲突时）|
|--------|:----:|:---------:|:----:|:--------:|----------------------|
| Read Uncommitted(≡RC) | 不可能 | 可能 | 可能 | 可能 | 40001（serialization failure 仅 SSI 触发；RC 下不触发）|
| Read Committed | 不可能 | 可能 | 可能 | 可能 | 40001（仅 SSI 序列化失败；RC 一般不报）|
| Repeatable Read | 不可能 | 不可能 | 不可能（PG 加强）| 可能 | 40001（冲突 abort）|
| Serializable | 不可能 | 不可能 | 不可能 | 不可能（SSI 主动 abort）| 40001 |

> 注：PG 中"不可能"指该现象不会发生；Serializable 下若检测到序列化异常风险，
> SSI 会主动 abort 一个事务并抛 **SQLSTATE 40001**。

### 3.2 ON CONFLICT 可见性等价类（Read Committed 下，PDF 14513）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ON CONFLICT | EC1 DO UPDATE 命中并发冲突 | 行被另一未提交事务占 | UPDATE 该行（即使不可见版本）|
| ON CONFLICT | EC2 DO NOTHING 被并发影响 | 另一事务提交致插入不进行 | 插入跳过，不报错 |
| ON CONFLICT | EC3 RR/SSI 下冲突 | 快照不一致 | 40001 abort |

## 4. 边界值

- RC 下语句级快照在语句边界刷新；跨语句不可重复读为预期行为。
- RR/SSI 快照固定于事务首条非事务控制语句；后续不可见新提交行。
- SSI 性能边界：高冲突率下 abort 频率激增。
- `SET TRANSACTION ISOLATION LEVEL` 必须在事务首条语句前；否则报错。

## 5. 组合覆盖建议

- **隔离级 × DML × 冲突类型**：4×5×4 全交叉成本高，用 pairwise，但**危险组合必测**：
  - Serializable × UPDATE 同行 → SSI abort 40001（实际属 [[concurrent-write-conflict]]）。
  - RR × 幻读 → 应被阻止（PG 加强点，易回归）。
  - RC × SELECT 跨语句 → 不可重复读为预期。
- sqlancer EET/TLP/NoREC oracle 的"等价变形"应在此域登记等价前提（同快照、同隔离级）。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：隔离级 × DML × 冲突类型 × ON CONFLICT。
> 每行验证可见性/异常语义；**危险**行重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| TI-01 | RC × SELECT × 脏读 × 无 | 脏读不可能（RC 不读未提交） | — |
| TI-02 | RC × UPDATE × 不可重复读 × DO UPDATE | 不可重复读为预期 | **危险：RC × ON CONFLICT DO UPDATE × 并发——命中不可见版本仍 UPDATE** |
| TI-03 | RC × DELETE × 幻读 × DO NOTHING | 幻读为预期（RC） | — |
| TI-04 | RR × SELECT × 幻读 × 无 | **幻读被阻止** | **危险：RR × 幻读——PG 加强点，应阻止，易回归** |
| TI-05 | RR × UPDATE × 不可重复读 × DO UPDATE | 不可重复读被阻止 | — |
| TI-06 | RR × DELETE × 序列化 × 无 | 冲突时 40001 abort | — |
| TI-07 | SSI × UPDATE × 序列化 × 无 | **40001 abort** | **危险：SSI × UPDATE 同行→序列化异常 40001** |
| TI-08 | SSI × SELECT × 不可重复读 × DO NOTHING | 不可能（SSI 阻止） | — |
| TI-09 | SSI × DELETE × 幻读 × DO UPDATE | 幻读被阻止；冲突→40001 | ON CONFLICT + SSI 冲突路径 |
| TI-10 | RC × SELECT × 幻读 × DO NOTHING | 幻读为预期 | — |

## 6. 版本 delta

> 来源：`version-delta/pg18-changelog.md`（E.4.3，无隔离级变更条目）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 隔离级/快照可见性无重大变更 | PG18 无重大隔离级变更，SSI 实现稳定（4 级映射、快照规则、Table 13.1 不变）；§3.1 矩阵回归基线 |
| PG 18 | partitionwise join 更多场景（优化器，影响计划非语义） | 可见性语义不变；仅计划形态变化，oracle 等价前提不变 |

## 7. 关联命令

- `references/transaction-control.md`（BEGIN/SET TRANSACTION）
- `references/select-syntax.md`（可见性/FOR UPDATE）
- `references/session-environment.md`（SET TRANSACTION 隔离级）
- 域索引：[[mvcc-concurrency]]

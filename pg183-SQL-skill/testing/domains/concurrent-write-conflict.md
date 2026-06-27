# 并发写冲突 / lost update / SSI（Concurrent Write Conflict）

> 官方章节：Ch 13.2.1 ON CONFLICT（PDF 14513）、13.2.3 保存点、13.5 错误处理。
> 本域从原 `mvcc-concurrency.md` 拆出，聚焦**写冲突与 abort**（bug profile：写冲突 abort）。
> 关联域：[[transaction-isolation]]（可见性）、[[locking-deadlock]]（锁/死锁）。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

并发写场景下的冲突与 abort：
- **lost update**：RC 下两事务读后改同行，后提交者覆盖前者，未报错（RC 弱点）。
- **SSI 序列化失败**：Serializable 下检测到写倾斜/序列化异常，主动 abort 一方，抛 **40001**。
- **行级写冲突**：UPDATE/DELETE 同行依赖锁串行化（见 [[locking-deadlock]]），后提交者在持锁方结束后继续。
- **ON CONFLICT DO UPDATE 并发行为**：RC 下命中"并发不可见"行时仍执行 UPDATE（依赖 xmin 而非快照可见性）。
- **ON CONFLICT DO NOTHING**：并发提交致插入跳过，不报错。
- **保存点**：嵌套部分回滚，释放后回滚到已释放 savepoint 报错。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [isolation-level](../factors/isolation-level.md) — RU(≡RC)/RC/RR/Serializable
> - [transaction-state](../factors/transaction-state.md) — active/committed/aborted/in-doubt
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（40001 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 隔离级（共用 isolation-level）| RU(≡RC) / RC / RR / Serializable | Ch 13.2 |
| DML 组合 | UPDATE / DELETE / MERGE / INSERT ON CONFLICT | Ch 13.2.1 |
| ON CONFLICT | 无 / DO NOTHING / DO UPDATE | Ch 13.2.1 |
| 冲突类型 | lost update / 序列化异常 / 行级写冲突 / 保存点回滚 | Ch 13.2 / 13.2.3 |
| 事务状态（共用 transaction-state）| active / committed / aborted / in-doubt | Ch 13.2.3 |
| 保存点嵌套 | 0–N（实务上限 ~1000）| Ch 13.2.3 |

## 3. 等价类与期望行为

### 3.1 SSI abort 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 隔离级 | EC1 Serializable 同行写冲突 | SSI 下两事务 UPDATE 同行 | 后者 **40001** abort |
| 隔离级 | EC2 Serializable 写倾斜 | 两事务改不同行但逻辑冲突 | SSI 检测后 **40001** abort |
| 隔离级 | EC3 RR/SSI 下序列化失败 | 快照不一致 | 40001 abort |

### 3.2 ON CONFLICT 并发等价类（RC 下，PDF 14513）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ON CONFLICT | EC1 DO UPDATE 命中并发冲突 | 行被另一未提交事务占 | UPDATE 该行（即使不可见版本）|
| ON CONFLICT | EC2 DO NOTHING 被并发影响 | 另一事务提交致插入不进行 | 插入跳过，不报错 |
| ON CONFLICT | EC3 RR/SSI 下冲突 | 快照不一致 | 40001 abort |

### 3.3 保存点等价类（原 §3.4）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 嵌套 | EC1 浅层正常 | SAVEPOINT s1 → ROLLBACK TO s1 | 部分回滚成功 |
| 嵌套 | EC2 深层 ~1000 | 大量嵌套 | 受内存约束 |
| 释放 | EC3 RELEASE 后回滚到已释放 | ROLLBACK TO 已释放 savepoint | 报错（savepoint 不存在，3B001 类）|

### 3.4 lost update 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 隔离级 | EC1 RC 下 lost update | 两事务 RC 读-改-写同行 | 后者覆盖，**不报错**（弱点）|
| 隔离级 | EC2 RR/SSI 下阻止 lost update | 两事务 RR/SSI 改同行 | 40001 abort |

## 4. 边界值

- 保存点嵌套实务上限 ~1000（受内存）。
- SSI SIREAD lock 累积导致 false positive abort；高冲突率边界。
- ON CONFLICT DO UPDATE 的 WHERE 子句在并发下基于行的"最新"版本评估。
- 并发事务数从 2 → N 的 abort 概率变化。

## 5. 组合覆盖建议

- **隔离级 × DML × ON CONFLICT**：重点 RC × ON CONFLICT DO UPDATE × 并发（行为微妙）。
- **SSI abort**：Serializable × UPDATE 同行 / 写倾斜两场景必测 40001。
- **保存点 EC1–EC3** 必测，覆盖正常回滚、深层、RELEASE 后报错。
- **lost update**：RC（弱点）vs RR/SSI（40001）对照。

## 6. 版本 delta

> 来源：`version-delta/pg18-changelog.md` §2（E.4.3，无直接 SSI 语义变更）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | **AFTER 触发器以排队时角色执行**（非 COMMIT 时角色） | 触发器权限在排队与 COMMIT 间角色变更的安全回归；触发器内写冲突路径 |
| PG 18 | SSI abort（40001）行为稳定 | PG18 无重大 SSI/写冲突语义变更；§3.1 SSI abort 等价类回归基线不变 |

## 7. 关联命令

- `references/transaction-control.md`（SAVEPOINT / ROLLBACK TO）
- `references/data-modification.md`（INSERT ON CONFLICT / MERGE）
- `references/session-environment.md`（SET TRANSACTION 隔离级）
- 域索引：[[mvcc-concurrency]]

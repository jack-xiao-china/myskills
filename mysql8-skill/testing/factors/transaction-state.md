# 共用因子：事务状态（transaction-state）

> 跨域共用因子。被引用：`mvcc-concurrency` · `data-integrity` · `ddl-dml-concurrency` · `error-codes`。

## 定义

语句执行时所在的事务上下文，影响行可见性、错误传播、约束校验时序、DDL 在事务内的合法性。
是 MVCC 一致性读快照、SAVEPOINT 部分回滚、XA 两阶段、事务状态错误码的共同输入维度。
**与 PG 关键差异**：MySQL InnoDB 语句失败只回滚该语句（statement-level rollback），事务**不进入 aborted**，
后续语句可正常执行；DDL 在事务内会**隐式提交**当前事务。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 提交模式 | `autocommit`（默认 ON，隐式提交）/ 显式 `BEGIN`…`COMMIT` | Ch 7（sysvar）、Ch 15.3 |
| 子事务 | `SAVEPOINT` 嵌套（可多层）/ `RELEASE`/`ROLLBACK TO` | Ch 15.3.3 |
| 两阶段 | `XA START` / `XA END` / `XA PREPARE` / `XA COMMIT` / `XA ROLLBACK` | Ch 15.3.8 |
| 失败状态 | 语句失败 → 语句级回滚，事务**继续**（非 aborted） | Ch 17（InnoDB Error Handling） |
| 隔离级别 | `READ UNCOMMITTED` / `READ COMMITTED` / `REPEATABLE READ`（默认）/ `SERIALIZABLE` | Ch 17.4（InnoDB Isolation） |
| 约束时序 | FK 即时校验（`FOREIGN_KEY_CHECKS`）；**无 `DEFERRABLE`** | Ch 15.1.4 |
| DDL 隐式提交 | 事务内执行 DDL → 隐式 `COMMIT` 当前事务 | Ch 15.3（Implicit Commit） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 autocommit | 单条语句隐式提交 | 每语句独立快照；DDL 直接生效 |
| EC2 显式事务内 | `BEGIN`…多条…`COMMIT` | 事务内共享一致性读快照（RR 默认） |
| EC3 保存点嵌套 | `SAVEPOINT s1`…`ROLLBACK TO s1` | 部分回滚；不存在则报 `1305`（`HY000` ER_SP_DOES_NOT_EXIST） |
| EC4 XA prepared | `XA PREPARE 'xid'` | 两阶段；崩溃恢复后仍可 `XA COMMIT`/`XA ROLLBACK`；状态错报 `1399`（`XAE07` XAER_RMFAIL） |
| EC5 语句失败后继续 | 语句失败后继续执行语句 | 语句级回滚，事务**不 aborted**，后续语句正常执行（与 PG `25P02` 关键差异） |
| EC6 DDL 隐式提交 | 事务内执行 `ALTER TABLE` 等 | 隐式 `COMMIT` 当前事务，无法回滚（与 PG 关键差异） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，事务状态决定一致性读快照与行可见性 |
| data-integrity | `data-integrity.md` | FK 即时校验依赖事务/SAVEPOINT 边界；MySQL 无 `DEFERRABLE` |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | DDL 在事务内隐式提交；Online DDL 与 DML 并发的元数据锁受事务状态约束 |
| error-codes | `error-codes.md` | 事务/XA 状态错：`1305` SAVEPOINT 不存在 / `1399`（`XAE07`）XAER_RMFAIL / XA 状态机各类 `XAE0x` |

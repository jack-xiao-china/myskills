# 共用因子：事务状态（transaction-state）

> 跨域共用因子。被引用：`mvcc-concurrency` · `data-integrity` · `ddl-dml-concurrency` · `error-codes`。

## 定义

语句执行时所在的事务上下文，影响行可见性、错误传播、约束校验时序、DDL 在事务内的合法性。
是 MVCC 快照、延迟约束、两阶段提交、事务状态错误码的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 提交模式 | autocommit（隐式）/ 显式 BEGIN…COMMIT | Ch 13.4 |
| 子事务 | SAVEPOINT 嵌套（可多层） | Ch 13.3.5 |
| 两阶段 | `PREPARE TRANSACTION` / `COMMIT PREPARED` | Ch 13.3.8 |
| 失败状态 | 事务已 aborted，后续语句应被拒 | Ch 13.3（错误处理） |
| 隔离级别 | READ COMMITTED / REPEATABLE READ / SERIALIZABLE | Ch 13.2 |
| 约束时序 | IMMEDIATE / DEFERRABLE / INITIALLY DEFERRED | Ch 11.2、11.5 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 autocommit | 单条语句隐式提交 | 每语句独立快照 |
| EC2 显式事务内 | BEGIN…多条…COMMIT | 事务内共享快照（依隔离级别） |
| EC3 保存点嵌套 | SAVEPOINT s1…RELEASE/ROLLBACK TO | 部分回滚；约束可推迟到 savepoint |
| EC4 prepared | `PREPARE TRANSACTION 'x'` | 两阶段；崩溃恢复后仍可提交 |
| EC5 aborted 后语句 | 事务失败后继续执行语句 | 报 `25P02 in_failed_sql_transaction`；直至 ROLLBACK |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，事务状态决定快照与行可见性 |
| data-integrity | `data-integrity.md` | DEFERRABLE 约束时序依赖事务/子事务边界 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | DDL 在事务内的合法性受事务状态约束 |
| error-codes | `error-codes.md` | 事务状态错：`25001 active_sql_transaction` / `25P01 no_active_sql_transaction` / `25P02 in_failed_sql_transaction` / `25P03 idle_in_transaction_session_timeout` |

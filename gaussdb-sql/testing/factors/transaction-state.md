# 共用因子：事务状态（transaction-state）

> 跨域共用因子。被引用：`mvcc-concurrency` · `data-integrity` · `ddl-dml-concurrency` · `error-codes`。
> 适配自 pg183；**GaussDB 新增分布式 2PC——CN 协调跨 DN PREPARE/COMMIT PREPARED（gxid）**。

## 定义

语句执行时所在的事务上下文，影响行可见性、错误传播、约束校验时序、DDL 在事务内的合法性、
分布式两阶段提交的协调状态。是 MVCC 快照、延迟约束、两阶段提交（单机+分布式）、
事务状态错误码的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 提交模式 | autocommit（隐式）/ 显式 BEGIN…COMMIT | guide 事务章、继承 PG Ch 13.4 |
| 子事务 | SAVEPOINT 嵌套（可多层） | 继承 PG Ch 13.3.5 |
| 单机两阶段 | `PREPARE TRANSACTION` / `COMMIT PREPARED` | 继承 PG Ch 13.3.8 |
| **分布式两阶段** | CN 协调 gxid；跨 DN PREPARE→COMMIT/ABORT PREPARED | `distributed.md`、guide 分布式事务章 |
| 失败状态 | 事务已 aborted，后续语句应被拒 | 继承 PG Ch 13.3 |
| 隔离级别 | READ COMMITTED / REPEATABLE READ / SERIALIZABLE(退化) | guide 事务章、见 `isolation-level.md` |
| 约束时序 | IMMEDIATE / DEFERRABLE / INITIALLY DEFERRED | 继承 PG Ch 11.2/11.5 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 autocommit | 单条语句隐式提交 | 每语句独立快照 |
| EC2 显式事务内 | BEGIN…多条…COMMIT | 事务内共享快照（依隔离级别） |
| EC3 保存点嵌套 | SAVEPOINT s1…RELEASE/ROLLBACK TO | 部分回滚；约束可推迟到 savepoint |
| EC4 单机 prepared | `PREPARE TRANSACTION 'x'` | 两阶段；崩溃恢复后仍可提交 |
| EC5 分布式 2PC | CN 协调跨 DN PREPARE | 全 DN prepared 后全局 COMMIT；任一 DN 失败触发全局 ABORT/悬挂 |
| EC6 aborted 后语句 | 事务失败后继续执行语句 | 报 `25P02 in_failed_sql_transaction`；直至 ROLLBACK |
| EC7 分布式悬挂 | DN prepared 后 CN 崩溃 | 恢复后需人工 `COMMIT/ROLLBACK PREPARED` 清理 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，事务状态决定快照与行可见性 |
| data-integrity | `data-integrity.md` | DEFERRABLE 约束时序依赖事务/子事务边界 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | DDL 在事务内的合法性受事务状态约束 |
| error-codes | `cross-cutting/error-codes.md` | 事务状态错：`25001` / `25P01` / `25P02` / `25P03`；分布式 2PC 错另归类 |

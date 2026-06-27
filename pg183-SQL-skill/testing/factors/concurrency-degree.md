# 共用因子：并发度（concurrency-degree）

> 跨域共用因子。被引用：`locking-deadlock` · `ddl-dml-concurrency` · `concurrent-write-conflict` · `parallel-query`。

## 定义

并发连接/会话参与者数量，触发竞态、死锁、资源争用的必要维度。
决定多连接同时操作同一对象时的冲突触发面与资源边界。区别于 lock-mode（锁类型）与 isolation-level（隔离语义）——本因子关注"几个连接同时操作"，而非"持何种锁"或"何种隔离语义"。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 连接数 | 单连接(1) / 2连接(最小竞态) / 少量(3–5) / 中等(10–20) / 高(50–100) | Ch 13（并发控制） |
| 实验配置 | DDLumos / ATC25 并发实验档位 | DDLumos/ATC25 实验配置 |
| 工具参数 | SQLancer `--concurrency` 参数 | SQLancer --concurrency 参数 |
| 连接边界 | `max_connections`（默认 100） | Ch 20.3.1（19.3.1） |
| 资源耗尽 | 53300（too_many_connections） | Ch 13、Appendix A（SQLSTATE） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 单连接 | 1 连接 | 无竞态，串行可重现 |
| EC2 2连接最小竞态 | 2 连接 | 触发死锁/lost update 的最小配置 |
| EC3 少量(3–5) | 3–5 连接 | 级联锁等待、SSI 多方冲突 |
| EC4 中等(10–20) | 10–20 连接 | 连接池争用、锁队列长尾 |
| EC5 高(50–100) | 50–100 连接 | max_connections 边界、资源耗尽（53300 too_many_connections） |
| EC6 并发 DDL×DML | DDLumos 场景，≥2 连接（一 DDL 一 DML） | DDL 与 DML 同时操作同一对象 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| locking-deadlock | `locking-deadlock.md` | 死锁需 ≥2 连接反向锁序 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | DDLumos 需 ≥2 连接（一 DDL 一 DML） |
| concurrent-write-conflict | `concurrent-write-conflict.md` | SSI abort 需 ≥2 并发写 |
| parallel-query | `parallel-query.md` | worker 数受 `max_parallel_workers` 与连接并发度交互 |

# 共用因子：并发度（concurrency-degree）

> 跨域共用因子。被引用：`innodb-locking` · `mvcc-concurrency` · `ddl-dml-concurrency`。

## 定义

并发连接/会话参与者数量，触发竞态、死锁、资源争用的必要维度。
决定多连接同时操作同一对象时的冲突触发面与资源边界。区别于 `lock-mode`（持何种锁）与 `isolation-level`（隔离语义）——本因子关注"几个连接同时操作"。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 连接数 | 单连接(1) / 2连接(最小竞态) / 少量(3–5) / 中等(10–20) / 高(50–100) | §17.7（并发控制） |
| 连接边界 | `max_connections`（默认 151） | §7.1.8 |
| 死锁检测 | `innodb_deadlock_detect`（默认 ON） | §17.7 |
| 自适应休眠 | `innodb_thread_sleep_delay` | §17.8.4 |
| 并发线程 | `innodb_thread_concurrency`（并发线程上限） | §17.8.4 |
| 资源耗尽 | ER_CON_COUNT_ERROR(1040) Too many connections | §7.1.8 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 单连接 | 1 连接 | 无竞态，串行可重现 |
| EC2 2连接最小竞态 | 2 连接 | 触发死锁/lost update 的最小配置 |
| EC3 少量(3–5) | 3–5 连接 | 级联锁等待、间隙插入冲突 |
| EC4 中等(10–20) | 10–20 连接 | innodb_thread_concurrency 限流、锁队列长尾 |
| EC5 高(50–100) | 50–100 连接 | max_connections 边界、ER_CON_COUNT_ERROR(1040) |
| EC6 并发 DDL×DML | ≥2 连接（一 DDL 一 DML） | MDL 争用；Online DDL 等待 lock_wait_timeout |
| EC7 死锁检测关闭 | `innodb_deadlock_detect=OFF` + 高并发 | 不自动回滚，依赖 lock_wait_timeout 超时；高并发避免检测开销 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| innodb-locking | `innodb-locking.md` | 死锁需 ≥2 连接反向锁序；EC7 关闭检测后行为变化 |
| mvcc-concurrency | `mvcc-concurrency.md` | RR 下 ≥2 并发写触发 gap/next-key 冲突；lost update |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | Online DDL 需 ≥2 连接（一 DDL 一 DML）触发 MDL 等待 |

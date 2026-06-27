# 共用因子：并发度（concurrency-degree）

> 跨域共用因子。被引用：`mvcc-concurrency` · `ddl-dml-concurrency` · `storage-engine`。
> 适配自 pg183 `concurrency-degree.md`。GaussDB 连接边界与资源耗尽沿用 PG 派生模型。

## 定义

并发连接/会话参与者数量，触发竞态、死锁、资源争用的必要维度。
决定多连接同时操作同一对象时的冲突触发面与资源边界。区别于 lock-mode（锁类型）与隔离语义——
本因子关注"几个连接同时操作"，而非"持何种锁"或"何种隔离语义"。
GaussDB 在 Ustore（原位更新 + Undo）与 Astore（追加更新 + 版本链）下，并发更新引发的空间膨胀与清理行为不同。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 连接数 | 单连接(1) / 2连接(最小竞态) / 少量(3–5) / 中等(10–20) / 高(50–100) | §并发控制 |
| 工具参数 | SQLancer `--concurrency` 参数 | SQLancer --concurrency 参数 |
| 连接边界 | `max_connections`（默认 100） | §GUC |
| 资源耗尽 | 53300（too_many_connections） | §SQLSTATE |
| Ustore 并发更新 | 原位更新，不致堆膨胀 | §8.3.2.1 存储模型 |
| Astore 并发更新 | 追加更新，旧版本成死元组，频繁更新易空间膨胀 | §8.3.2.1 |
| enable_parallel_populate 上限 | 并行列写表数 = min(max_connections/40, 100) | §14 GUC |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 单连接 | 1 连接 | 无竞态，串行可重现 |
| EC2 2连接最小竞态 | 2 连接 | 触发死锁/lost update 的最小配置 |
| EC3 少量(3–5) | 3–5 连接 | 级联锁等待、SSI 多方冲突 |
| EC4 中等(10–20) | 10–20 连接 | 连接池争用、锁队列长尾 |
| EC5 高(50–100) | 50–100 连接 | max_connections 边界、资源耗尽（53300） |
| EC6 并发 DDL×DML | ≥2 连接（一 DDL 一 DML） | DDL 与 DML 同时操作同一对象；在线 DDL 后期阻塞 DQL |
| EC7 Astore 高并发更新 | 多连接频繁 UPDATE 同表 | 死元组堆积，空间膨胀，须 VACUUM 清理 |
| EC8 Ustore 高并发更新 | 多连接频繁 UPDATE 同表 | 原位更新，提交后即清理，空间稳定 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 死锁需 ≥2 连接反向锁序；SSI abort 需 ≥2 并发写 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | 在线 DDL × DML 需 ≥2 连接 |
| storage-engine | `storage-engine.md` | 并发更新引发的版本堆积/清理行为随 Astore/Ustore 不同 |

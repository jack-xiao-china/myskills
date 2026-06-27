# 共用因子：存储引擎（storage-engine）

> GaussDB 特有因子。被引用：`storage-engine`(域) · `indexing` · `crash-recovery` · `ddl-dml-concurrency`。

## 定义

GaussDB 表级存储引擎选择（Astore 追加更新 / Ustore 原位更新 / 盘古），决定版本链模型、索引类型、
崩溃恢复与闪回能力、fillfactor、在线建索引扫描策略、并发更新下的空间稳定性差异。
是 GaussDB 区别于 PG（单一堆表 + MVCC 版本链）的核心实现维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 引擎类型 | Astore（追加更新）/ Ustore（原位更新）/ 盘古（GaussDB 产品线引擎） | §1 事务管理、§7.12.9.48 CREATE TABLE |
| 语法 | `WITH(STORAGE_TYPE=ASTORE|USTORE)` | §CREATE TABLE |
| 默认 | ORIENTATION 与 STORAGE_TYPE 均未指定时默认 USTORE | §CREATE TABLE |
| Astore 版本模型 | 旧版本与当前元组同存堆表，形成版本链；无回滚段；VACUUM 清理 | §1、§8.3.2.1 |
| Ustore 版本模型 | 旧版本存 Undo 回滚段，undo recycle 线程清理；原位更新 | §1、§8.3.2.1 |
| Astore 索引 | heap 页 + btree | §CREATE INDEX |
| Ustore 索引 | uheap 页 + ubtree（UB-tree）；USING btree 自动转 ubtree | §CREATE INDEX、§ALTER TABLE |
| Astore fillfactor | 默认 100（满装） | §CREATE TABLE |
| Ustore fillfactor | 默认 92 | §CREATE TABLE |
| Astore 在线建索引 | SnapshotMVCC 扫描，双全表扫 | §CREATE INDEX |
| Ustore 在线建索引 | SnapshotNow 扫描，单全表扫 + cctmp 合并 | §CREATE INDEX |
| 闪回 TO TIME/CSN | 仅 Ustore | §TIMECAPSULE、§15.12 |
| 闪回 TO BEFORE DROP/TRUNCATE | Ustore 与 Astore 均支持 | §TIMECAPSULE |
| undo_retention_time | 0–259200s，默认 0（Ustore 闪回查询保留） | §14 GUC |
| UGIN 索引 | 仅 Ustore，单列 | §CREATE INDEX |
| Ustore autovacuum | 仅做分区表 GPI 清理/FSM/页回收 | §VACUUM |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 Astore 默认 fillfactor | `WITH(STORAGE_TYPE=ASTORE)` | fillfactor=100，追加更新，版本链在堆 |
| EC2 Ustore 默认 | `WITH(STORAGE_TYPE=USTORE)` 或不指定 | fillfactor=92，原位更新，Undo 回滚段 |
| EC3 Astore 频繁更新 | 多次 UPDATE 同行 | 旧版本成死元组，空间膨胀，须 VACUUM |
| EC4 Ustore 频繁更新 | 多次 UPDATE 同行 | 原位更新，提交后即清理，空间稳定 |
| EC5 Astore 在线建索引 | `CREATE INDEX CONCURRENTLY`（Astore） | 双全表扫，二扫等早期快照，可挂起 |
| EC6 Ustore 在线建索引 | `CREATE INDEX CONCURRENTLY`（Ustore） | 单全表扫 + cctmp 合并，并发 DML 不阻塞 |
| EC7 Ustore 闪回查询 | `TIMECAPSULE TABLE t TO TIME ...` | 仅 Ustore，依赖 undo_retention_time |
| EC8 Astore 仅闪回 DROP/TRUNCATE | `TIMECAPSULE TABLE t TO BEFORE DROP` | Astore 不支持 TO TIME/CSN |
| EC9 Ustore UGIN 索引 | Ustore 表建 GIN | 仅 Ustore + 单列 |
| EC10 盘古引擎 | 分布式/产品线场景 | 集中式指南未详述，见 GaussDB 分布式文档 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| storage-engine | `storage-engine.md` | 主域，引擎选择决定事务/索引/闪回/并发模型 |
| indexing | `indexing.md` | 索引类型（btree/ubtree/UGIN）、fillfactor、在线建索引扫描策略随引擎不同 |
| crash-recovery | `crash-recovery.md` | Astore 靠 WAL+VACUUM；Ustore 靠 Undo 回滚段 + undo recycle；闪回能力差异 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | 在线建索引持锁时长、autovacuum 行为随引擎不同 |

# 共用因子：锁模式（lock-mode）

> 跨域共用因子。被引用：`mvcc-concurrency` · `ddl-dml-concurrency` · `storage-engine` · `indexing`。
> 适配自 pg183 `lock-mode.md`。GaussDB（openGauss 基础）沿用 PG 8 级表锁 + 4 级行锁模型。

## 定义

表锁 8 级冲突模式、行锁级别、advisory 锁，以及 NOWAIT / SKIP LOCKED 控制下的获取行为。
GaussDB 在 Astore（追加更新，MVCC + 版本链在堆）与 Ustore（原位更新，Undo 回滚段）两种引擎下，
锁与版本清理、在线建索引扫描策略交互不同。决定 DDL/DML 并发、VACUUM 等维护操作与查询的阻塞矩阵、死锁触发。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 表锁 | AccessShare / RowShare / RowExclusive / ShareUpdateExclusive / Share / ShareRowExclusive / Exclusive / AccessExclusive | §锁管理（PG 派生 8 级） |
| 行锁 | FOR UPDATE / FOR NO KEY UPDATE / FOR SHARE / FOR KEY SHARE | §锁管理 |
| advisory | 会话级 / 事务级；单 key / 双 key | §锁管理 |
| 获取控制 | 默认阻塞 / NOWAIT / SKIP LOCKED | §锁管理 |
| Astore 在线建索引扫描 | SnapshotMVCC 扫描（双全表扫） | §CREATE INDEX |
| Ustore 在线建索引扫描 | SnapshotNow 扫描（单全表扫 + cctmp 合并） | §CREATE INDEX |
| VACUUM 锁 | 普通 VACUUM 无排他锁可并发读写；VACUUM FULL 需排他锁 | §VACUUM |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 AccessShare | `SELECT` | 最弱表锁，与 AccessExclusive 冲突 |
| EC2 RowExclusive | `INSERT/UPDATE/DELETE` | 与 Share/ShareRowExclusive/Exclusive/AccessExclusive 冲突 |
| EC3 ShareUpdateExclusive | `VACUUM（非 FULL）/ANALYZE/重统计` | 中等冲突面；Ustore autovacuum 仅做 GPI 清理/FSM/页回收 |
| EC4 AccessExclusive | `ALTER/TRUNCATE/DROP/LOCK ACCESS EXCLUSIVE` | 最强，阻塞一切 |
| EC5 NOWAIT | `SELECT ... FOR UPDATE NOWAIT` | 获锁失败即报错 55P03（lock_not_available） |
| EC6 SKIP LOCKED | `SELECT ... FOR UPDATE SKIP LOCKED` | 跳过已锁行，不报错 |
| EC7 死锁 | 两事务循环等待 | 自动检测，报错 40P01（deadlock_detected） |
| EC8 Astore CONCURRENTLY 二扫等待 | Astore 在线建索引第二扫须等早期快照事务结束 | 可致挂起/死锁 |
| EC9 Ustore CONCURRENTLY 单扫 | Ustore 在线建索引单全表扫 + cctmp 合并 | 并发 DML 不阻塞，冲突面小于 Astore |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，锁矩阵与死锁等价类按此展开；行锁与快照交互 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | AccessExclusive 与 DML 的阻塞关系；在线 DDL 后期阻塞 DQL |
| storage-engine | `storage-engine.md` | Astore/Ustore 在线建索引扫描策略与版本清理差异影响持锁时长 |
| indexing | `indexing.md` | CREATE INDEX CONCURRENTLY 持锁与扫描策略随引擎不同 |

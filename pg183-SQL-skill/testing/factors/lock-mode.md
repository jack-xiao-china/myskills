# 共用因子：锁模式（lock-mode）

> 跨域共用因子。被引用：`locking-deadlock` · `ddl-dml-concurrency` · `mvcc` · `maintenance`。

## 定义

表锁 8 级冲突模式、行锁级别、advisory 锁，以及 NOWAIT / SKIP LOCKED 控制下的获取行为。
决定 DDL/DML 并发、VACUUM 等维护操作与查询的阻塞矩阵、死锁触发。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 表锁 | AccessShare / RowShare / RowExclusive / ShareUpdateExclusive / Share / ShareRowExclusive / Exclusive / AccessExclusive | Ch 13.3 |
| 行锁 | FOR UPDATE / FOR NO KEY UPDATE / FOR SHARE / FOR KEY SHARE | Ch 13.3 |
| advisory | 会话级 / 事务级；单 key / 双 key | Ch 13.3.3 |
| 获取控制 | 默认阻塞 / NOWAIT / SKIP LOCKED | Ch 13.3 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 AccessShare | `SELECT` | 最弱表锁，与 AccessExclusive 冲突 |
| EC2 RowExclusive | `INSERT/UPDATE/DELETE` | 与 Share/ShareRowExclusive/Exclusive/AccessExclusive 冲突 |
| EC3 ShareUpdateExclusive | `VACUUM（非 FULL）/ANALYZE/重统计` | 中等冲突面 |
| EC4 AccessExclusive | `ALTER/TRUNCATE/DROP/LOCK ACCESS EXCLUSIVE` | 最强，阻塞一切 |
| EC5 NOWAIT | `SELECT ... FOR UPDATE NOWAIT` | 获锁失败即报错 55P03（lock_not_available） |
| EC6 SKIP LOCKED | `SELECT ... FOR UPDATE SKIP LOCKED` | 跳过已锁行，不报错 |
| EC7 死锁 | 两事务循环等待 | 自动检测，报错 40P01（deadlock_detected） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| locking-deadlock | `locking-deadlock.md` | 主因子，锁矩阵与死锁等价类按此展开 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | AccessExclusive 与 DML 的阻塞关系 |
| mvcc | `mvcc.md` | 行锁与快照交互；FOR UPDATE 锁住行版本 |
| maintenance | `maintenance.md` | VACUUM/ANALYZE 持 ShareUpdateExclusive |

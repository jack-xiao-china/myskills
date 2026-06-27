# 共用因子：隔离级（isolation-level）

> 跨域共用因子。被引用：`mvcc-concurrency` · `innodb-locking` · `binlog-replication`。

## 定义

事务隔离级，决定可见性与锁等待/死锁行为。InnoDB 实现 4 级（RU/RC/RR/Serializable）；
**与 PG 不同：MySQL 无 SSI**——Serializable 通过将所有读转为共享锁实现，不依赖序列化冲突 abort。
InnoDB 默认 REPEATABLE READ，并用 next-key lock 阻止幻读。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| READ UNCOMMITTED | 允许脏读 | Ch 17.3、§40312 |
| READ COMMITTED | 无脏读；每语句新快照；RC 下仅 record lock（无 gap） | Ch 17.3 |
| REPEATABLE READ | **默认**；事务级快照；InnoDB next-key lock 防幻读 | §130146、§146209、§146501 |
| SERIALIZABLE | 所有读转共享锁；**无 SSI abort**；并发下降 | Ch 17.3 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 RR 默认 | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` | next-key lock 防幻读（回归点） |
| EC2 RC | `SET ... READ COMMITTED` | 不可重复读/幻读可能；仅 record lock；semi-consistent read 优化 UPDATE |
| EC3 RU | `SET ... READ UNCOMMITTED` | 脏读可能 |
| EC4 SERIALIZABLE | `SET ... SERIALIZABLE` | 读加共享锁；无 SSI abort；锁等待/死锁概率上升 |
| EC5 RR + 唯一冲突 | 并发 INSERT 同唯一键 | 报错 1213 (40001) Deadlock/Lock wait |
| EC6 RC + gap lock | RC 默认无 gap；外键/唯一约束仍可加 gap | 行为微妙（回归点） |
| EC7 RR + 范围扫描 | `WHERE id BETWEEN 1 AND 9 FOR UPDATE` | next-key lock 锁住间隙 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，隔离×可见性/快照矩阵 |
| innodb-locking | `innodb-locking.md` | RR→next-key lock；RC→record lock；SERIALIZABLE→共享锁 |
| binlog-replication | `binlog-replication.md` | 隔离级影响复制一致性；RR 语句级快照与 binlog 对齐 |

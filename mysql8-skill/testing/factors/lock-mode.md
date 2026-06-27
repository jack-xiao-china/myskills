# 共用因子：锁模式（lock-mode）

> 跨域共用因子。被引用：`innodb-locking` · `mvcc-concurrency` · `ddl-dml-concurrency`。

## 定义

InnoDB 行锁（record / gap / next-key / 插入意向）与表级意向锁（IS / IX）及 AUTO-INC 锁、以及 `LOCK TABLES` 显式表锁（READ / WRITE），
决定 DDL/DML 并发、Online DDL 与 DML 的阻塞矩阵、间隙写冲突与死锁触发。区别于 `isolation-level`（快照可见性语义）——本因子关注"持何种锁、锁住哪个间隙/记录"。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 记录锁 | record lock（锁单行索引记录） | §17.7.1 |
| 间隙锁 | gap lock（锁索引区间，不含记录，RR 下生效） | §17.7.1 |
| next-key | next-key lock = record + gap | §17.7.1 |
| 意向锁 | IS / IX（表级，行锁前先设意向） | §17.7.1 |
| 插入意向 | insert intention lock（插入前对间隙声明意向） | §17.7.1 |
| AUTO-INC | AUTO-INC lock（自增列取号） | §17.7.1 |
| 显式表锁 | `LOCK TABLES t READ/WRITE` | §15.3.6 |
| 内部表锁 | 表锁（MyISAM 全表读写锁）/ InnoDB 意向 + 记录 | §10.11.1、§10.11.2 |
| 元数据锁 | MDL（DDL/DML 互斥，protect 表定义） | §10.11.4 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 record | `SELECT ... FOR UPDATE` 命中唯一索引等值 | 仅锁命中记录，无 gap |
| EC2 gap | 范围查询 `WHERE id BETWEEN 1 AND 10`（RR） | 锁区间，阻塞插入到间隙 |
| EC3 next-key | 非唯一索引等值 / 范围扫描 | record + 前置 gap，可阻塞相邻插入 |
| EC4 意向 IS/IX | `SELECT` / `INSERT/UPDATE/DELETE` | 表级意向，与表级 X/MDL 冲突判定 |
| EC5 插入意向 | `INSERT` 进入被 gap 锁的间隙 | 与现有 gap 锁不冲突（除非同值）；彼此互不阻塞 |
| EC6 AUTO-INC | `INSERT` 自增列 | 按 `innodb_autoinc_lock_mode` 取号；simple/combined/bulk 模式差异 |
| EC7 LOCK TABLES READ | `LOCK TABLES t READ` | 阻塞其他会话写；可多会话同持 READ |
| EC8 LOCK TABLES WRITE | `LOCK TABLES t WRITE` | 独占表锁，阻塞其他读写 |
| EC9 MDL 冲突 | DDL 与并发 DML 争 MDL | Online DDL 等待 `lock_wait_timeout`，超时报 ER_LOCK_WAIT_TIMEOUT(1203) |
| EC10 死锁 | 两事务反向锁序循环等待 | innodb_deadlock_detect 检测，回滚代价小者，报 ER_LOCK_DEADLOCK(1213) |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| innodb-locking | `innodb-locking.md` | 主因子，锁矩阵/间隙/死锁等价类按此展开 |
| mvcc-concurrency | `mvcc-concurrency.md` | 行锁与快照交互；FOR UPDATE 在 RR 下对聚簇索引加 next-key |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | MDL 与 Online DDL 的阻塞关系；LOCK TABLES 与事务互斥 |

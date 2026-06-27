# 跨DB一致性检查清单

> 从 5 个对比页提取的跨DB一致性测试维度和具体测试SQL。

## 适用范围

4 个目标数据库：MySQL、GaussDB-M（MySQL兼容模式）、GaussDB-A（Oracle兼容模式）、PostgreSQL

---

## 1. MVCC 一致性检查

**来源**: [[MVCC 实现对比]]

### 1.1 快照读一致性（RR隔离级别）

```sql
-- Setup（在所有目标DB中执行）
CREATE TABLE t_mvcc_snap (id INT PRIMARY KEY, val INT);
INSERT INTO t_mvcc_snap VALUES (1, 10), (2, 20), (3, 30);

-- Transaction A: 开启事务，首次快照读
BEGIN;
SELECT val FROM t_mvcc_snap WHERE id = 1;
-- 预期: 10

-- Transaction B: 更新并提交（在另一个会话）
UPDATE t_mvcc_snap SET val = 100 WHERE id = 1;
COMMIT;

-- Transaction A: 再次快照读
SELECT val FROM t_mvcc_snap WHERE id = 1;
-- MySQL/InnoDB: 10（RR下Read View不变）
-- PostgreSQL: 10（RR下Snapshot不变）
-- GaussDB-M: 10（继承InnoDB机制）
-- GaussDB-A: 待验证

-- Cleanup
ROLLBACK;
DROP TABLE t_mvcc_snap;
```

**预期行为**:
| DB | RR快照读结果 | 说明 |
|----|------------|------|
| MySQL | 10 | Read View在事务首次快照读创建 |
| GaussDB-M | 10 | 继承InnoDB机制 (兼容差异: 需验证m_format_dev_version影响) |
| GaussDB-A | 待验证 | Oracle兼容模式隔离级别语义不同 |
| PostgreSQL | 10 | Snapshot在事务首次读创建 |

### 1.2 旧版本清理机制

```sql
-- Setup
CREATE TABLE t_mvcc_purge (id INT PRIMARY KEY, val VARCHAR(100));
INSERT INTO t_mvcc_purge VALUES (1, 'original');

-- 大量更新产生旧版本
UPDATE t_mvcc_purge SET val = 'v2' WHERE id = 1;
UPDATE t_mvcc_purge SET val = 'v3' WHERE id = 1;
UPDATE t_mvcc_purge SET val = 'v4' WHERE id = 1;
-- 重复100次

-- 检查旧版本存储情况
-- MySQL: EXPLAIN ANALYZE 检查 Undo Log 使用
-- PostgreSQL: SELECT * FROM pg_stat_progress_vacuum; 检查 Vacuum 进度

-- Cleanup
DROP TABLE t_mvcc_purge;
```

**预期行为**:
| DB | 清理机制 | 空间膨胀风险 |
|----|---------|-------------|
| MySQL | Purge线程自动清理Undo Log | 低（Undo独立存储） |
| GaussDB-M | 继承InnoDB Purge | 低 |
| GaussDB-A | 待验证 | 待验证 |
| PostgreSQL | AutoVacuum自动清理Dead Tuples | 高（堆表膨胀需Vacuum） |

### 1.3 子事务对MVCC的影响

```sql
-- Setup
CREATE TABLE t_mvcc_sub (id INT PRIMARY KEY, val INT);
INSERT INTO t_mvcc_sub VALUES (1, 10);

-- MySQL: 使用 Savepoint
BEGIN;
UPDATE t_mvcc_sub SET val = 20 WHERE id = 1;
SAVEPOINT sp1;
UPDATE t_mvcc_sub SET val = 30 WHERE id = 1;
ROLLBACK TO SAVEPOINT sp1;
SELECT val FROM t_mvcc_sub WHERE id = 1;
-- 预期: 20

-- PostgreSQL: 子事务
BEGIN;
UPDATE t_mvcc_sub SET val = 20 WHERE id = 1;
SAVEPOINT sp1;
UPDATE t_mvcc_sub SET val = 30 WHERE id = 1;
ROLLBACK TO SAVEPOINT sp1;
SELECT val FROM t_mvcc_sub WHERE id = 1;
-- 预期: 20，但子事务可能导致Subtrans SLRU膨胀

-- Cleanup
COMMIT;
DROP TABLE t_mvcc_sub;
```

---

## 2. 复制机制一致性检查

**来源**: [[复制机制对比]]

### 2.1 主备数据一致性验证

```sql
-- Setup: 主库执行
CREATE TABLE t_rep_consist (id INT PRIMARY KEY, val INT) AUTO_INCREMENT = 1;
INSERT INTO t_rep_consist (val) VALUES (1), (2), (3);

-- 主库查询
SELECT * FROM t_rep_consist ORDER BY id;

-- 备库查询（延迟后）
SELECT * FROM t_rep_consist ORDER BY id;
-- 预期: 与主库一致

-- 检查复制延迟
-- MySQL: SHOW SLAVE STATUS; Seconds_Behind_Master
-- PostgreSQL: SELECT pg_last_wal_receive_lsn(), pg_last_xact_replay_lsn();
-- GaussDB: 待验证对应命令

-- Cleanup
DROP TABLE t_rep_consist;
```

### 2.2 并行复制一致性

```sql
-- Setup
CREATE TABLE t_rep_parallel (id INT PRIMARY KEY, val INT);

-- 主库并发写入（多线程模拟）
-- Thread 1: INSERT INTO t_rep_parallel VALUES (1, 10);
-- Thread 2: INSERT INTO t_rep_parallel VALUES (2, 20);
-- Thread 3: INSERT INTO t_rep_parallel VALUES (3, 30);

-- 备库并行回放后检查顺序
SELECT * FROM t_rep_parallel ORDER BY id;
-- 预期: (1,10), (2,20), (3,30) — 事务提交顺序应一致

-- Cleanup
DROP TABLE t_rep_parallel;
```

**预期行为**:
| DB | 并行复制机制 | 一致性保证 |
|----|------------|-----------|
| MySQL | 5.7按DB并行 / 8.0按组提交并行 | 事务顺序由Binlog保证 |
| GaussDB-M | 待验证 (兼容差异: 可能不支持MySQL并行复制参数) | 待验证 |
| GaussDB-A | WAL并行回放 | 待验证 |
| PostgreSQL | 逻辑复制按事务并行 / 物理复制串行回放 | WAL顺序保证 |

### 2.3 GTID一致性

```sql
-- MySQL: 检查GTID
SHOW VARIABLES LIKE 'gtid_mode';
SELECT @@GLOBAL.GTID_EXECUTED;

-- PostgreSQL: 无原生GTID，检查LSN
SELECT pg_current_wal_lsn();

-- GaussDB-M: 检查GTID兼容性 (兼容差异: 需验证是否支持MySQL GTID语法)
-- GaussDB-A: 检查GTID或等效机制
```

---

## 3. 锁与并发一致性检查

**来源**: [[锁与并发对比]]

### 3.1 行锁行为对比

```sql
-- Setup
CREATE TABLE t_lock_row (id INT PRIMARY KEY, val INT);
INSERT INTO t_lock_row VALUES (1, 10), (2, 20);

-- Transaction A: 锁定行
BEGIN;
SELECT * FROM t_lock_row WHERE id = 1 FOR UPDATE;

-- Transaction B: 尝试更新同行（应阻塞）
BEGIN;
UPDATE t_lock_row SET val = 100 WHERE id = 1;
-- 预期: 阻塞等待锁释放

-- Transaction A: 提交
COMMIT;

-- Transaction B: 应获取锁并完成
SELECT * FROM t_lock_row WHERE id = 1;
-- 预期: (1, 100)

ROLLBACK;

-- Cleanup
DROP TABLE t_lock_row;
```

**预期行为**:
| DB | 行锁实现 | 阻塞行为 |
|----|---------|---------|
| MySQL/InnoDB | Record Lock + Gap Lock | 阻塞直到锁释放或超时 |
| GaussDB-M | 继承InnoDB锁机制 (兼容差异: Gap Lock行为可能不同) | 需验证 |
| GaussDB-A | 行级锁 | 需验证 |
| PostgreSQL | 行级Tuple Lock | 阻塞或可配置等待 |

### 3.2 死锁检测与处理

```sql
-- Setup
CREATE TABLE t_lock_deadlock (id INT PRIMARY KEY, val INT);
INSERT INTO t_lock_deadlock VALUES (1, 10), (2, 20);

-- Transaction A: 锁定行1
BEGIN;
UPDATE t_lock_deadlock SET val = 11 WHERE id = 1;

-- Transaction B: 锁定行2
BEGIN;
UPDATE t_lock_deadlock SET val = 22 WHERE id = 2;

-- Transaction A: 尝试锁定行2（应阻塞）
UPDATE t_lock_deadlock SET val = 12 WHERE id = 2;

-- Transaction B: 尝试锁定行1（触发死锁）
UPDATE t_lock_deadlock SET val = 21 WHERE id = 1;

-- 预期: 一个事务被检测为死锁并回滚，另一个继续执行

-- Cleanup
ROLLBACK; -- 两个事务都回滚
DROP TABLE t_lock_deadlock;
```

**预期行为**:
| DB | 死锁检测 | 回滚策略 |
|----|---------|---------|
| MySQL | 自动检测，回滚代价最小的事务 | innodb_deadlock_detect参数控制 |
| GaussDB-M | 继承InnoDB机制 (兼容差异: 参数名可能不同) | 需验证 |
| GaussDB-A | 自动检测 | 需验证 |
| PostgreSQL | 自动检测，回滚触发检测的事务 | deadlock_timeout参数控制等待时间 |

### 3.3 乐观锁/无锁读

```sql
-- Setup
CREATE TABLE t_lock_optimistic (id INT PRIMARY KEY, val INT, version INT DEFAULT 0);
INSERT INTO t_lock_optimistic VALUES (1, 10, 0);

-- 乐观锁更新模式
UPDATE t_lock_optimistic SET val = 20, version = version + 1
WHERE id = 1 AND version = 0;

-- 检查更新结果
SELECT * FROM t_lock_optimistic WHERE id = 1;
-- 预期: (1, 20, 1) — 版本号自增

-- 冲突更新（version已变）
UPDATE t_lock_optimistic SET val = 30, version = version + 1
WHERE id = 1 AND version = 0;
-- 预期: 0行受影响（版本不匹配）

-- Cleanup
DROP TABLE t_lock_optimistic;
```

---

## 4. 优化器一致性检查

**来源**: [[优化器对比]]

### 4.1 Cost Model 行为差异

```sql
-- Setup
CREATE TABLE t_opt_cost (id INT PRIMARY KEY, val INT, name VARCHAR(50));
INSERT INTO t_opt_cost (val, name)
SELECT seq, CONCAT('name_', seq)
FROM generate_series(1, 10000) AS seq;  -- PG语法
-- MySQL: 使用存储程序或多次INSERT模拟

CREATE INDEX idx_val ON t_opt_cost(val);

-- 检查优化器选择的执行计划
EXPLAIN SELECT * FROM t_opt_cost WHERE val = 500;
-- MySQL: EXPLAIN FORMAT=JSON
-- PostgreSQL: EXPLAIN ANALYZE
-- GaussDB-M: EXPLAIN (兼容差异: 需验证是否支持FORMAT=JSON)
-- GaussDB-A: EXPLAIN

-- 对比: 是否选择索引扫描 vs 全表扫描
-- 预期: 小范围值应选择索引扫描
```

### 4.2 Optimizer Hints

```sql
-- MySQL Hints语法
SELECT /*+ INDEX(t_opt_hints idx_val) */ *
FROM t_opt_hints WHERE val > 500;

-- PostgreSQL: 无原生Hints（需pg_hint_plan扩展）
-- SELECT * FROM t_opt_hints WHERE val > 500;  -- 无Hints

-- GaussDB-M: 需验证是否支持MySQL Hints语法 (兼容差异: 关键验证点)
-- GaussDB-A: 需验证Hints语法

-- Cleanup
DROP TABLE IF EXISTS t_opt_hints;
```

**预期行为**:
| DB | Optimizer Hints | 说明 |
|----|-----------------|------|
| MySQL | 支持 `/*+ ... */` | 8.0新增多种Hint类型 |
| GaussDB-M | 需验证 (兼容差异: 不支持或不完全支持MySQL Hints) | 调用gaussdb-m-compatibility确认 |
| GaussDB-A | 需验证 | 调用gaussdb-sql确认 |
| PostgreSQL | 需pg_hint_plan扩展 | 原生不支持Hints |

---

## 5. WAL与日志一致性检查

**来源**: [[WAL 与日志对比]]

### 5.1 事务日志持久性

```sql
-- Setup
CREATE TABLE t_wal_persist (id INT PRIMARY KEY, val INT);

-- 插入并检查日志写入
INSERT INTO t_wal_persist VALUES (1, 10);

-- MySQL: 检查Binlog
SHOW MASTER STATUS;

-- PostgreSQL: 检查WAL
SELECT pg_current_wal_lsn();
SELECT pg_walfile_name(pg_current_wal_lsn());

-- GaussDB: 检查对应日志机制

-- 异步刷盘 vs 同步刷盘行为验证
-- MySQL: sync_binlog=0(异步) vs sync_binlog=1(同步)
-- PostgreSQL: synchronous_commit=off(异步) vs on(同步)

-- Cleanup
DROP TABLE t_wal_persist;
```

### 5.2 Checkpoint 行为

```sql
-- MySQL: 检查InnoDB Flush策略
SHOW VARIABLES LIKE 'innodb_flush_log_at_trx_commit';

-- PostgreSQL: 检查Checkpoint
SELECT * FROM pg_stat_bgwriter;
CHECKPOINT;  -- 手动触发

-- GaussDB-M: 检查Flush策略 (兼容差异: 参数名可能不同)
-- GaussDB-A: 检查对应Checkpoint机制

-- 性能对比: 不同flush策略下的写入吞吐
-- 通过批量INSERT测量:
INSERT INTO t_wal_checkpoint (val) VALUES (1);  -- 单条
-- vs 批量
INSERT INTO t_wal_checkpoint (val) SELECT seq FROM generate_series(1, 10000);
```

---

## 6. GaussDB-M 专项检查清单

以下维度需额外关注 GaussDB-M 兼容性差异：

### 6.1 必须验证的兼容性项目

| 维度 | MySQL特性 | GaussDB-M兼容状态 | 验证方法 |
|------|----------|-------------------|---------|
| MVCC | Read View RR | 继承InnoDB (需验证m_format_dev_version) | 对比快照读结果 |
| 行锁 | Gap Lock | 可能不支持/行为不同 | 并发更新测试 |
| 复制 | Binlog/GTID | 可能不支持Binlog语法 | SHOW命令兼容性 |
| Hints | `/*+ INDEX() */` | 可能不支持或不完全支持 | EXPLAIN对比 |
| WAL | sync_binlog | 参数名可能不同 | SHOW VARIABLES对比 |
| DDL | ALTER TABLE ONLINE | 需验证ONLINE关键字支持 | DDL执行测试 |

### 6.2 参数影响验证

```sql
-- GaussDB-M: 检查兼容性参数
SHOW VARIABLES LIKE 'm_format_dev_version';
SHOW VARIABLES LIKE 'sql_mode';

-- 不同参数值下的行为差异测试
-- m_format_dev_version = A vs B 的行为对比
```

---

## 7. 测试执行注意事项

1. **环境准备**：每个目标DB需要独立的测试环境，版本需匹配 version_range
2. **数据一致性**：Setup SQL 必须在所有目标DB中产生相同初始状态
3. **并发测试**：锁/MVCC相关测试需使用多会话模拟，注意会话管理
4. **结果采集**：记录实际结果与预期结果，标注差异
5. **版本标注**：所有测试需注明适用的数据库版本范围

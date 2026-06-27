# 共用因子：并行安全（parallel-safety）

> 跨域共用因子。被引用：`query-optimization` · `crash-recovery`。
> **MySQL 适配说明**：MySQL 无 PG 式并行查询（无 Gather 节点/worker pool），并行能力有限——仅 InnoDB 并行读（`innodb_parallel_read_threads`，用于 CHECK TABLE 等）与并行复制（`slave_parallel_workers`）。故本因子在 MySQL 语境下范围窄于 pg183。

## 定义

操作在 MySQL 并行执行路径（InnoDB 并行读 / 并行复制 worker）中的安全分级。MySQL 无 SQL 级 PARALLEL SAFE/RESTRICTED/UNSAFE 标注（区别于 pg183），并行安全由 binlog_format 与函数确定性隐式决定。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| InnoDB 并行读 | 单线程 / `innodb_parallel_read_threads=N` | Ch 17.8 |
| 并行复制 worker | 0（串行）/ N（`slave_parallel_workers`） | Ch 19.4 |
| binlog_format 交互 | STATEMENT（需确定性）/ ROW（并行安全） | Ch 19.4.1 |
| 函数确定性 | DETERMINISTIC / NOT DETERMINISTIC | Ch 15.1.14 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 DETERMINISTIC + STATEMENT | `NOW()` 标 NOT DETERMINISTIC | 复制安全需 ROW |
| EC2 NOT DETERMINISTIC + STATEMENT | `UUID()`/`RAND()` | 主从不一致（bug 源） |
| EC3 ROW 格式 | 任意函数 | 并行复制安全 |
| EC4 并行复制串行（worker=0） | 单线程回放 | 无并发冲突 |
| EC5 并行复制多 worker | N worker | 事务间无依赖时并行，有依赖时保序 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | InnoDB 并行读影响 CHECK TABLE 等性能 |
| crash-recovery | `crash-recovery.md` | 并行复制 worker 异常（信号处理） |
| binlog-replication | `binlog-replication.md` | 并行复制 worker × binlog_format 交互 |

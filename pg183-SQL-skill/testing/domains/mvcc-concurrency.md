# 并发控制/MVCC（索引）

本域已按 bug profile 拆分为 3 个独立行为域：
- [[transaction-isolation]] — 事务隔离与可见性（4 隔离级、快照、SSI）
- [[locking-deadlock]] — 锁与死锁（8 级锁、死锁检测、NOWAIT）
- [[concurrent-write-conflict]] — 并发写冲突（lost update、SSI abort 40001、ON CONFLICT）

> 拆分依据：三主题 bug profile 不同（可见性错/调度死锁/写冲突 abort），业界分域测试。
> 历史内容已迁入上述三文件。本索引保留以兼容既有引用。

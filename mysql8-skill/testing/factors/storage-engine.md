# 共用因子：存储引擎（storage-engine）

> 跨域共用因子。被引用：`storage-engine` · `indexing` · `crash-recovery` · `ddl-dml-concurrency`。

## 定义

MySQL 插件式存储引擎（InnoDB / MyISAM / MEMORY / NDB / Archive / CSV / Blackhole / Merge），
不同引擎在事务支持、锁粒度、索引类型、崩溃恢复、外键、并发模型上差异巨大，是 MySQL 特有、跨引擎行为分化的根因子。
InnoDB 为默认引擎（5.5+），具备 ACID、行锁、聚簇索引、崩溃恢复。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 默认/主引擎 | InnoDB（ACID、行锁、聚簇索引、redo/undo） | Ch 17 |
| 非事务引擎 | MyISAM（表锁、无崩溃恢复、全文索引） | §18.2 |
| 内存引擎 | MEMORY（表锁、内存表、重启丢失、HASH/BTREE 索引） | §18.3 |
| 集群引擎 | NDB / NDB Cluster（分布式、共享无磁盘） | §18.10 |
| 归档引擎 | ARCHIVE（只写无索引、行压缩、只读扫） | §18.5 |
| 文本引擎 | CSV（.csv 文件、无索引、表损坏需 REPAIR） | §18.4 |
| 黑洞引擎 | BLACKHOLE（丢弃数据、仅写 binlog） | §18.6 |
| 合并引擎 | MERGE（MyISAM 表集合） | §18.7 |
| 设置方式 | `CREATE TABLE ... ENGINE=` / `default_storage_engine` | §18.1、§7.1.8 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 InnoDB | `ENGINE=InnoDB` | ACID、行锁（record/gap/next-key）、聚簇+二级索引、redo 崩溃恢复、支持 FK |
| EC2 MyISAM | `ENGINE=MyISAM` | 表级读写锁、无事务、crash 后需 REPAIR、支持 FULLTEXT |
| EC3 MEMORY | `ENGINE=MEMORY` | 内存表、表锁、重启后表空；HASH/BTREE 索引；不支持 BLOB/TEXT |
| EC4 NDB | `ENGINE=NDB` | 分布式、网络往返延迟；支持事务与 FK；sql_node 行为 |
| EC5 ARCHIVE | `ENGINE=ARCHIVE` | 仅 INSERT+SELECT、无索引、必须全表扫；行压缩 |
| EC6 CSV | `ENGINE=CSV` | 数据落 .csv、无索引、损坏后 CHECK/REPAIR |
| EC7 BLACKHOLE | `ENGINE=BLACKHOLE` | 接受写入但丢弃行；仍记 binlog，用于复制中继 |
| EC8 跨引擎 JOIN | InnoDB 表 JOIN MyISAM 表 | 不同引擎混合，无跨引擎事务；锁粒度差异导致死锁面不同 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| storage-engine | `storage-engine.md` | 主因子，引擎特性矩阵按此展开 |
| indexing | `indexing.md` | 引擎决定可用索引类型（InnoDB 聚簇/二级；MyISAM 非聚簇；MEMORY HASH） |
| crash-recovery | `crash-recovery.md` | InnoDB redo 恢复 vs MyISAM REPAIR vs MEMORY 数据丢失 |
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | 行锁（InnoDB）vs 表锁（MyISAM/MEMORY）并发面差异 |

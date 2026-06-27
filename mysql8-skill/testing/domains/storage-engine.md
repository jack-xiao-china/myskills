# 存储引擎 / Storage Engine

> 官方章节：Ch 17 The InnoDB Storage Engine（PDF 第 142406 行起）+ Ch 18 Alternative Storage Engines（PDF 第 159159 行起）。
> 命令层面见 `references/ddl-dml.md`（CREATE/ALTER TABLE ... ENGINE=）。

> **风险评分**：变更率 2/5 × 缺陷密度 4/5 = 8/25（中，引擎差异是 bug 源）

## 1. 特性语义

MySQL 采用**可插拔多存储引擎架构**：每张表通过 `CREATE TABLE ... ENGINE=<name>` 绑定一个引擎，
`ALTER TABLE ... ENGINE=<name>` 在引擎间转换（触发数据重建）。`default_storage_engine`
决定省略 `ENGINE=` 时的引擎，MySQL 8.4 默认为 **InnoDB**；`default_tmp_storage_engine`
单独控制 `CREATE TEMPORARY TABLE` 的引擎（Ch 18.1，PDF 159353–159377）。

- **InnoDB**（默认）：ACID 事务、行级锁、MVCC、聚簇索引（主键即数据）、外键、崩溃恢复、
  自适应哈希索引（AHI，内部）、FULLTEXT（5.6+）、空间索引（5.7+）。存储上限 64TB，
  单表列数上限 **1017**（Ch 17.21，PDF 142427 表 17.1 / 81546）。
- **MyISAM**：表锁、**非事务**（ROLLBACK 无效）、无 MVCC、无外键、B-tree + FULLTEXT 索引快、
  压缩行格式（只读）。存储上限 256TB（Ch 18.2，PDF 159392 起）。
- **MEMORY**（原 HEAP）：数据全在内存、**默认 HASH 索引**（也支持 BTREE）、表锁、非事务、
  无 MVCC、**不支持 BLOB/TEXT 列**、无聚簇/外键/FULLTEXT/空间。崩溃即丢数据
  （Ch 18.3，PDF 159769 起；HASH 默认见 PDF 80391/159890）。
- **Archive**：仅支持插入与全表扫描、压缩、行锁、无索引（无 B-tree）、非事务。
- **CSV**：以 CSV 文本存表、无索引、非事务、列必须 NOT NULL（Ch 18.4）。
- **BLACKHOLE**：丢弃所有写入、不存数据，常用于复制中继（Ch 18.6）。
- **NDB（NDBCLUSTER）**：Cluster 分布式、内存表、事务 + 外键、HASH/T-tree 索引、行锁（Ch 25）。
- **MERGE / FEDERATED / EXAMPLE**：MyISAM 表集合 / 远程表 / 空壳引擎（Ch 18.7–18.9）。

**引擎能力矩阵**（Ch 18 表 18.1，PDF 159287–159340）：

| 特性 | MyISAM | MEMORY | InnoDB | Archive | NDB |
|------|:------:|:------:|:------:|:-------:|:---:|
| 事务 | ❌ | ❌ | ✅ | ❌ | ✅ |
| 行级锁 | ❌（表锁）| ❌（表锁）| ✅ | ✅ | ✅ |
| MVCC | ❌ | ❌ | ✅ | ❌ | ❌ |
| 外键 | ❌ | ❌ | ✅ | ❌ | ✅ |
| 聚簇索引 | ❌ | ❌ | ✅ | ❌ | ❌ |
| B-tree 索引 | ✅ | ✅ | ✅ | ❌ | ❌ |
| HASH 索引 | ❌ | ✅ | ❌（AHI 内部）| ❌ | ✅ |
| FULLTEXT | ✅ | ❌ | ✅ | ❌ | ❌ |
| 空间索引 | ✅ | ❌ | ✅ | ❌ | ❌ |
| 崩溃恢复 | ❌（易损）| ❌（易丢）| ✅ | N/A | ✅ |
| 压缩 | ✅（只读）| ❌ | ✅ | ✅ | ❌ |
| 存储上限 | 256TB | RAM | 64TB | None | 384EB |

**引擎不支持某特性时报错**：如 `ERROR 1031 (HY000): Table storage engine for 't1' doesn't
have this option`（InnoDB strict 模式下 KEY_BLOCK_SIZE 不适用，PDF 150000）；外键/事务等
不支持的特性类似以 `ER_ILLEGAL_HA`（PDF 141064）等形式失败。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-volume](../factors/data-volume.md)、[transaction-state](../factors/transaction-state.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（引擎不支持特性 → 1031 / 1296 / ER_ILLEGAL_HA）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 引擎类型 | InnoDB / MyISAM / MEMORY / NDB / Archive / CSV / BLACKHOLE | Ch 17–18 表 18.1 |
| 事务支持 | 支持（InnoDB/NDB）/ 不支持（MyISAM/MEMORY/Archive/CSV）| 表 18.1 |
| 锁粒度 | 行（InnoDB/Archive/NDB）/ 表（MyISAM/MEMORY）| 表 18.1 |
| 索引类型 | btree / hash / fulltext / spatial(R-tree) / 聚簇 | 表 18.1、PDF 80391 |
| 崩溃恢复 | 有（InnoDB/NDB）/ 无（MyISAM/MEMORY 易损）| Ch 17.2、Ch 18.2/18.3 |
| MVCC | 有（InnoDB）/ 无（其余）| 表 18.1 |
| 外键支持 | 有（InnoDB/NDB）/ 无（其余）| 表 18.1 |
| 引擎切换 | ALTER TABLE ENGINE=<new>（数据重建）/ CREATE TABLE ENGINE= | Ch 18.1，PDF 159374 |
| 引擎可用性 | 已编译可用 / 未编译（NO_ENGINE_SUBSTITUTION 控制替换 vs 报错）| Ch 18.1，PDF 159378–159386 |

## 3. 等价类与期望行为

### 3.1 引擎 × 事务 × 锁 × MVCC

| 等价类 | 引擎 | 事务 | 锁 | MVCC | 期望 |
|--------|------|:----:|----|:----:|------|
| EC1 | InnoDB | ✅ | 行 | ✅ | BEGIN/ROLLBACK 正常回滚；并发写不互斥不同行 |
| EC2 | MyISAM | ❌ | 表 | ❌ | ROLLBACK **无效**（已提交即持久）；并发写全表互斥 |
| EC3 | MEMORY | ❌ | 表 | ❌ | 同 EC2；且无 BLOB/TEXT 列 |
| EC4 | NDB | ✅ | 行 | ❌ | 事务回滚正常；但无 MVCC 快照 |
| EC5 | Archive/CSV | ❌ | 行/— | ❌ | Archive 仅插入扫描；CSV 无索引 |

### 3.2 索引类型等价类

| 等价类 | 引擎 | 索引 | 期望 |
|--------|------|------|------|
| EC1 | InnoDB | 聚簇（主键）| 主键即数据行；二级索引存主键值 |
| EC2 | MyISAM | B-tree + FULLTEXT | FULLTEXT 比 InnoDB 快；无聚簇 |
| EC3 | MEMORY | HASH 默认 | 等值查询走哈希（O(1)）；范围查询**不走**哈希，需显式 BTREE |
| EC4 | MEMORY | 显式 BTREE | `INDEX ... USING BTREE` 支持范围 |
| EC5 | Archive | 无 B-tree | 建索引报错/不支持 |
| EC6 | InnoDB | 自适应哈希（AHI）| 内部自动，不可显式声明 HASH 索引 |

### 3.3 引擎切换（ALTER TABLE ENGINE）

| 等价类 | 操作 | 期望 |
|--------|------|------|
| EC1 | InnoDB→MyISAM | 数据重建为 MyISAM 格式；事务特性丢失 |
| EC2 | MyISAM→InnoDB | 重建为聚簇；外键可加；ALTER 期间 Online DDL |
| EC3 | 任意→MEMORY | 含 BLOB/TEXT 列则失败（不支持）|
| EC4 | 不可用引擎 | NO_ENGINE_SUBSTITUTION 开 → 报错；关 → 替换为默认 + warning |

### 3.4 不支持特性报错

| 等价类 | 场景 | 期望 |
|--------|------|------|
| EC1 | MyISAM 加外键 | 报错（不支持外键）|
| EC2 | MyISAM ROLLBACK | 不报错但**无效**（已写数据不回滚）|
| EC3 | MEMORY 建 BLOB/TEXT 列 | 报错（不支持）|
| EC4 | MEMORY 建聚簇索引 | 不支持，报错/忽略 |
| EC5 | InnoDB strict + KEY_BLOCK_SIZE 不可用 | `ERROR 1031 (HY000)` |
| EC6 | NDB 索引虚拟列 | 报错（不支持，PDF 122634）|

### 3.5 崩溃恢复等价类

| 等价类 | 引擎 | 崩溃后期望 |
|--------|------|-----------|
| EC1 | InnoDB | redo log 重放，已提交事务不丢，未提交回滚（Ch 17.2/17.18.2）|
| EC2 | MyISAM | 表易损坏，需 `myisamchk` 修复（Ch 9.6）|
| EC3 | MEMORY | 数据全丢（内存表）|

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 引擎名 | InnoDB / MyISAM / MEMORY / NDB / NDBCLUSTER（同义）/ HEAP（MEMORY 同义）| 大小写不敏感；未知引擎按 EC4 §3.3 处理 |
| InnoDB 单表列数 | 1017 | 超则报错（Ch 17.21，PDF 81546）|
| InnoDB 索引键宽 | 767B（COMPACT/REDUNDANT）/ 3072B（DYNAMIC/COMPRESSED）| 超则报错 |
| MyISAM 索引键宽 | 1000B | 超则报错（PDF 1829）|
| MEMORY 索引键宽 | 3072B | 超则报错（PDF 92503）|
| 行大小 | 65,535B（MySQL 逻辑上限，全引擎共享）| 超则报错；InnoDB 用 off-page 溢出（PDF 81553）|
| MyISAM 表上限 | 256TB（默认指针）/ 65,536TB（指针=7）| 由 myisam_data_pointer_size 控制 |
| InnoDB 表上限 | 64TB | 表 18.1 |
| MEMORY 表上限 | 受 max_heap_table_size 限制 | 超则报错/转磁盘 |

## 5. 组合覆盖建议

- **引擎 × 事务 × 锁 × 索引**：核心 pairwise 矩阵。必测：
  - InnoDB × 事务回滚 × 行锁 × 聚簇 → MVCC 快照读正确。
  - MyISAM × 事务回滚 × 表锁 × FULLTEXT → **回滚无效**（数据已落盘）。
  - MEMORY × 等值查询 × HASH → 走哈希；MEMORY × 范围查询 × HASH → 不走索引。
  - Archive × 任意索引 → 不支持，报错。
- **危险组合**：
  - MyISAM × 事务回滚：**回滚无效**，已写入数据不撤销（高频 bug 源）。
  - MEMORY × 大表：内存耗尽（受 max_heap_table_size）。
  - 引擎切换 × 并发：ALTER TABLE ENGINE 期间表锁/复制延迟。
  - InnoDB→MEMORY × 含 BLOB 列：切换失败。
- **引擎可用性 × NO_ENGINE_SUBSTITUTION**：开关决定报错 vs 替换+warning。
- 与 `ddl-dml.md`（ENGINE= 语法）、`transaction.md`（事务回滚语义）交叉。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 5.6 | InnoDB 支持 FULLTEXT 索引 | FULLTEXT 在 InnoDB 上可用 |
| MySQL 5.6 | InnoDB 为默认存储引擎 | 省略 ENGINE= 时为 InnoDB |
| MySQL 5.7 | InnoDB 支持空间索引 | 空间索引在 InnoDB 上可用 |
| MySQL 8.0 | 临时表引擎改用 InnoDB（on-disk internal temp）| 临时表事务/崩溃行为与 5.7 不同 |
| MySQL 8.0 | `--innodb`/`--skip-innodb` 选项移除 | 不再可禁用 InnoDB |
| MySQL 8.4 | 多个 InnoDB 系统变量默认值变更（见表 1.1，PDF 1980–2018）| 默认值差异导致行为变化 |
| MySQL 8.4 | on-disk 内部临时表**仅用 InnoDB**（MYISAM 不再用于内部临时表，PDF 81428）| 临时表行为一致性 |

## 7. 关联命令

- `references/ddl-dml.md`（CREATE TABLE ... ENGINE= / default_storage_engine / default_tmp_storage_engine）
- `references/ddl-dml-extended.md`（ALTER TABLE ... ENGINE= 引擎切换、Online DDL）
- `references/innodb-system-tables.md`（INNODB_TABLES / INNODB_TABLESPACES 等元数据）
- 系统表/函数：`information_schema.TABLES`（`ENGINE` 列）、`SHOW TABLE STATUS`、
  `SHOW ENGINES`、`ENGINE_TABLES`；MyISAM 维护 `myisamchk`（Ch 9.6 / 6.6.4）

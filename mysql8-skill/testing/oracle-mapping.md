# Oracle × 域 × 因子映射矩阵（MySQL 8.4）

> 本文件是 `mysql8-skill/testing/` 的**执行设计层桥梁**：把
> `references/`（命令语法）+ `domains/`（特性语义/因子/EC）与
> SQLancer MySQL provider 的 oracle 集对齐，回答"哪个 oracle 打哪类
> bug、用哪些因子组合构造、期望走哪条 EC、关联哪些命令/references"。
>
> 上游：[README.md](README.md)（21 域 + 25 因子总览，6 MySQL 特有域）、
> [scenario-generation-guide.md](scenario-generation-guide.md)（组合方法论）。
> 下游：测试用例生成时按本表选 oracle + 因子组合 + EC。
>
> **双轨错误码约定**：MySQL 错误码双轨制——SQLSTATE（5 字符，SQL 标准，如
> `23000`）+ MySQL error number（整数，如 `1062`）。下方"推荐 EC"列凡涉及
> 错误码，均按 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类
> 双轨登记，与 `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` 容忍集总线一致。

## 0. 使用约定

- **域** 列引用 `domains/<area>.md`（§3 等价类与期望行为）。
- **关键因子组合** 引用 `factors/<factor>.md`（25 跨域因子，4 MySQL 特有：storage-engine / binlog-format / charset-collation / index-type）。
- **推荐 EC** 指向域文件 §3 的等价类表 或 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类（双轨：SQLSTATE + MySQL error number），以及 `equivalence-classes/metamorphic-relations.md`（MR1–MR16）。
- **关联 references** 指向 `references/` 命令语法层 + 论文出处 + sqlancer 实现类。
- "主目标域"为该 oracle 的核心打击面；"次要域"为协同覆盖。
- MySQL 与 pg183 关键差异（影响 oracle 选型）：**无 RLS**（以 `privilege` 层级 GRANT/REVOKE 替代）、**无 SSI**（隔离级因子去 SSI 分支，RR/RC/Serializable 三态）、**错误码双轨**、**存储引擎多态**（InnoDB/MyISAM/MEMORY，事务/崩溃恢复行为差异）、**binlog 格式**（STATEMENT/ROW/MIXED 主从一致性）、**字符集校对**（`_ci`/`_bin`/`_ai` 影响比较等价性）、**JSON 部分索引**（函数索引 + 不可见索引）。

---

## 1. 主矩阵：Oracle × Bug 类 × 域 × 因子 × EC × References

| Oracle | 目标 bug 类 | 主目标域（次要域） | 关键因子组合 | 推荐 EC | 关联 references / 论文 / 实现类 |
|--------|------------|-------------------|-------------|---------|-------------------------------|
| **NoREC** | 优化器 WHERE 子句等价性 bug（谓词求值/简化/常量折叠错误、谓词下推错位） | query-optimization（type-conversion, datatypes） | statement-complexity × predicate-shape × data-distribution × null-handling × function-volatility(DETERMINISTIC) | query-optimization §3 谓词形态 EC；MR1（恒等变形）；sqlstate A 类 | `SELECT`/`WHERE` 语法；NoREC 论文；`NoRECOracle` |
| **TLP_WHERE** | 布尔谓词等价（WHERE 拆分为 OR 三份并集 = 原集） | query-optimization（null-handling） | statement-complexity × predicate-shape × null-handling × data-distribution | query-optimization §3 谓词形态 EC；MR4（三分拆）；sqlstate A 类 | `SELECT`；TLP 论文；`TLPWhereOracle` |
| **TLP_HAVING** | HAVING 聚合后过滤等价 | query-optimization（functions-operators） | statement-complexity(聚合) × data-distribution × null-handling × charset-collation(字符串聚合) | query-optimization §3 聚合 EC；MR6；sqlstate A 类 | `SELECT ... HAVING`；`MySQLTLPHavingOracle` |
| **TLP_AGGREGATE** | 聚合函数（SUM/COUNT/AVG/MIN/MAX）等价 | query-optimization（type-conversion, datatypes） | statement-complexity(聚合) × data-distribution × null-handling × numeric-precision × function-volatility | query-optimization §3 聚合 EC；MR5；sqlstate A 类 | 聚合函数语法；`MySQLTLPAggregateOracle` |
| **TLP_DISTINCT** | DISTINCT 去重等价（受 collation 影响高） | query-optimization（charset-collation） | statement-complexity × data-distribution × null-handling × charset-collation | query-optimization §3 DISTINCT EC；MR7；charset-collation §3 `_ci`/`_bin` EC | `SELECT DISTINCT`；`MySQLTLPDistinctOracle` |
| **TLP_GROUP_BY** | GROUP BY 分组等价（受 collation、隐式排序影响） | query-optimization（charset-collation, functions-operators） | statement-complexity(分组) × data-distribution × null-handling × charset-collation × storage-engine(Only full group by) | query-optimization §3 分组 EC；MR8；sqlstate A 类（`42000`/1140 ONLY_FULL_GROUP_BY 为 B 关注点） | `SELECT ... GROUP BY`；`MySQLTLPGroupByOracle` |
| **PQS** | 部分索引/函数索引/不可见索引谓词蕴含 bug（索引谓词误用、漏匹配、不可见索引被错选） | indexing（query-optimization） | data-distribution × access-method × index-type(函数索引/不可见) × null-handling × statement-complexity(谓词) | indexing §3 部分索引/函数索引 EC；MR9（索引蕴含）；sqlstate A 类 | `CREATE INDEX ... ((expr))` / `INVISIBLE`；PQS 论文；`MySQLPivotedQuerySynthesisOracle` |
| **CERT** | 约束等价（PK/UK/FK/CHECK/NOT NULL）误判/漏检 | data-integrity（error-codes） | input-validity × transaction-state × data-type-category × charset-collation(UK 大小写) | data-integrity §3 约束 EC；sqlstate B 类双轨（`23000`/1062 唯一键、`23000`/1452 FK、`23000`/1048 CHECK、`23000`/1364 NOT NULL 缺省） | `CREATE TABLE` 约束子句；CERT 论文；`CERTOracle` |
| **EET** | 表达式等价（表达式变形/代数恒等） | functions-operators（type-conversion） | function-volatility × data-type-category × null-handling × type-conversion × charset-collation | functions-operators §3 表达式 EC；MR2；sqlstate A 类 | 表达式语法；EET 论文；`MySQLEETOracle` |
| **EET_UPDATE** | UPDATE SET 表达式等价（含 ON DUPLICATE KEY UPDATE 副作用） | functions-operators（ddl-dml-concurrency, data-integrity） | function-volatility × transaction-state × statement-complexity(DML) × null-handling × storage-engine(MyISAM 无事务) | functions-operators §3 DML EC；MR10；data-integrity §3；sqlstate B 类（`23000`/1062 重复键） | `UPDATE` / `INSERT...ON DUPLICATE KEY UPDATE`；`MySQLEETUpdateOracle` |
| **EET_DELETE** | DELETE 谓词表达式等价（含外键 CASCADE 副作用） | functions-operators（ddl-dml-concurrency, data-integrity） | function-volatility × transaction-state × statement-complexity(DML) × storage-engine(FK 仅 InnoDB) | functions-operators §3 DML EC；MR11；sqlstate B 类（`23000`/1451 CASCADE 超限） | `DELETE`；`MySQLEETDeleteOracle` |
| **EET_INSERT_SELECT** | INSERT...SELECT 子查询等价（含自增列、唯一键冲突） | functions-operators（ddl-dml-concurrency, data-integrity） | function-volatility × transaction-state × statement-complexity(DML) × data-distribution × charset-collation | functions-operators §3 DML EC；MR12；data-integrity §3；sqlstate B 类（`23000`/1062、`23000`/1467 AUTOINC） | `INSERT ... SELECT`；`MySQLEETInsertSelectOracle` |
| **DQP** | 分布式查询计划选择 bug（MySQL 联邦/副本读路径选择退化） | query-optimization（partitioning, catalog-views） | data-volume × data-distribution × statement-complexity × access-method(FEDERATED/副本) | query-optimization §3 分布式 EC；sqlstate A 类 | `FEDERATED` 引擎 / replica 读；`MySQLDQPOracle` |
| **DQE** | 分布式查询等价（主从结果一致性） | query-optimization（binlog-replication） | data-volume × data-distribution × statement-complexity × binlog-format | query-optimization §3 分布式 EC；binlog-replication §3 ROW/STATEMENT 一致性 EC | `FEDERATED` / replica；`MySQLDQEOracle` |
| **JIR** | JOIN 重排/下推/优化 bug（行数错/NULL 错/排序错） | query-optimization（type-conversion） | statement-complexity × join-shape × data-distribution × data-volume × null-handling | query-optimization §3 JOIN EC；MR3（JOIN 重排）；sqlstate A 类 | `SELECT ... JOIN`；JIR 设计；`MySQLJIRTransformer` + `JIROracle` |
| **SONAR** | n-gram flag 变异优化 bug（谓词 flag 等价） | query-optimization | statement-complexity(谓词形态) × predicate-shape × data-volume × null-handling | query-optimization §3 谓词形态 EC；sqlstate A 类 | `SELECT`/`WHERE`；`MySQLSonarOracle` |
| **CODDTEST** | NULL 三值逻辑处理 bug（IS NULL/NOT IN/OR 三值） | null-handling 因子（datatypes, functions-operators） | null-handling × data-type-category × statement-complexity(谓词) × charset-collation(NULL 排序) | `factors/null-handling.md` 等价类；datatypes §3 NULL EC；MR13（NULL 语义） | NULL 处理语法；Codd 规则；`MySQLCODDTestOracle` |
| **EDC_RADAR** | 错误驱动——雷达模式（覆盖已知双轨 SQLSTATE + MySQL error number） | error-codes（cross-cutting） | input-validity × data-type-category × transaction-state × charset-collation | `equivalence-classes/sqlstate-expectation.md` B/C 类双轨 | `cross-cutting/error-codes.md`；`MySQLEDCRadarOracle` |
| **EDC_DATA** | 错误驱动——数据模式（挖掘新 SQLSTATE/边界） | error-codes（datatypes, type-conversion） | input-validity × statement-complexity × data-type-category × numeric-precision × timestamp-timezone | `equivalence-classes/sqlstate-expectation.md` B/C 类双轨 | `cross-cutting/error-codes.md`；`MySQLEDCDataOracle`（SIGMOD 2026 EDC 方法论） |
| **TX_INFER** | 事务隔离级异常推断（脏读/不可重复读/幻读；**MySQL 无 SSI**，序列化靠 Next-Key 锁） | mvcc-concurrency（innodb-locking, binlog-replication） | isolation-level × transaction-state × statement-complexity × lock-mode × concurrency-degree | mvcc-concurrency §3 隔离 EC（RR/RC/Serializable 三态，**去 SSI 分支**）；sqlstate B 类双轨（`40001`/1213 死锁、`40001`/1205 锁等待） | `SET TRANSACTION ISOLATION LEVEL`；`MySQLTxInferOracle` |
| **WRITE_CHECK** | 写正确性（INSERT/UPDATE/DELETE 后行数/约束一致性） | data-integrity（ddl-dml-concurrency, innodb-locking） | transaction-state × statement-complexity(DML) × input-validity × storage-engine × lock-mode | data-integrity §3；ddl-dml-concurrency §3；sqlstate B 类双轨（`23000`/1062、`40001`/1213） | DML 语法；`MySQLWriteCheckOracle` |
| **WRITE_CHECK_REPRODUCE** | 写正确性复现（最小化重现） | data-integrity | transaction-state × statement-complexity(DML) × input-validity | data-integrity §3；sqlstate B 类双轨 | `MySQLWriteCheckReproduceOracle` |
| **FUCCI** | 覆盖引导——全域因子覆盖率最大化 | 全域（21 域） | 全 25 因子（覆盖率驱动，pairwise 策略） | 全域 §3 EC（按目标域选） | 全 `references/` 命令族；`MySQLFucciOracle` |
| **FUZZER** | 随机 SQL——语法合法性 + 边界 + 崩溃触发 | 全域（重点 datatypes, error-codes, input-validity, storage-engine） | input-validity × statement-complexity × data-type-category × storage-engine × charset-collation | `sqlstate-expectation.md` A/C 类双轨（容忍工具层噪声） | 全 `references/` 命令族；`MySQLFuzzer` |
| **FUZZER（crash-variant）** | crash / redo 损坏 / binlog XA 恢复失败（崩溃后实例不可启/数据不一致） | crash-recovery（storage-engine, binlog-replication） | transaction-state × data-volume × input-validity × binlog-format × storage-engine(InnoDB redo/MyISAM 无恢复) | crash-recovery §3 redo/undo/binlog crash-safe EC；sqlstate C 类（`HY000`/2013 连接丢失归 C） | `references/`（`FLUSH`/`RESET MASTER`/`SET GLOBAL innodb_fast_shutdown`）+ crash-recovery §3 |
| **FUZZER（storage-engine variant）** | InnoDB vs MyISAM 行为差异 bug（事务回滚无效/外键不支持/崩溃恢复差异/全文索引语义） | storage-engine（indexing, mvcc-concurrency, crash-recovery） | storage-engine × transaction-state × data-distribution × index-type(FULLTEXT) × input-validity | storage-engine §3 引擎行为差异 EC；sqlstate B 类双轨（`HY000`/1196 非事务引擎回滚告警、`23000`/1216 MyISAM 无 FK） | `CREATE TABLE ... ENGINE=`；storage-engine §3 + `factors/storage-engine.md` |
| **FUZZER（charset-collation variant）** | collation 差异 bug（`_ci` 唯一键大小写重复未检出/`_bin` 排序不等/聚合 DISTINCT 等价破坏） | charset-collation（query-optimization, data-integrity） | charset-collation × data-distribution × statement-complexity(聚合/去重) × null-handling × text-encoding | charset-collation §3 `_ci`/`_bin`/`_ai` EC；data-integrity §3 UK 大小写 EC；sqlstate B 类双轨（`23000`/1062 大小写重复） | `CREATE TABLE ... COLLATE=` / `COLLATE` 子句；charset-collation §3 + `factors/charset-collation.md` |

> 共 27 行（含 TLP 四变体、EET 三个 DML 变体、EDC 两模式、FUZZER 三个 MySQL 特有 variant）。
> SQLancer MySQL 主线 oracle 集中在 query-optimization / functions-operators × DML /
> data-integrity / error-codes 四域，叠加 6 个 MySQL 特有域（storage-engine /
> innodb-locking / charset-collation / binlog-replication / json / ddl-dml-concurrency）
> 形成 MySQL 专属打击面。crash-recovery / storage-engine / charset-collation
> 三域无专属等价 oracle，靠 FUZZER variant + 版本 delta 回归（见 §4 危险组合）。

---

## 2. 按 bug 类型选 oracle

五类 bug → 推荐 oracle（按效力排序）。

| Bug 类 | 主力 oracle | 次要 oracle | 说明 |
|--------|-----------|-----------|------|
| **crash**（断言失败/segfault/异常退出/实例不可启） | FUZZER（crash-variant） | EDC_RADAR、PQS、NoREC、JIR、FUZZER（storage-engine variant） | 随机 SQL 最高产；优化器/索引路径在特定谓词+数据分布下触发断言 crash；EDC 在边界输入触发内部错误；MyISAM 无事务/无崩溃恢复在并发 DML 下易数据损坏；InnoDB redo/binlog XA 崩溃恢复窗口见 §4 #5 |
| **logic**（结果错误/等价破坏） | NoREC、TLP_WHERE、PQS | TLP_HAVING/AGGREGATE/DISTINCT/GROUP_BY、EET family、CERT、JIR、CODDTEST、DQP/DQE、WRITE_CHECK、SONAR | 等价类 oracle 全员；按 bug 子类：谓词→NoREC/TLP_WHERE/SONAR，索引→PQS，聚合→TLP_HAVING/AGGREGATE/DISTINCT/GROUP_BY，JOIN→JIR，表达式/DML→EET family，约束/写一致性→CERT/WRITE_CHECK，NULL→CODDTEST，分布式→DQP/DQE；**collation 是 MySQL logic bug 高频根因**，DISTINCT/GROUP_BY/HAVING 必须交叉 charset-collation 因子 |
| **performance**（计划选择退化/慢查询/全表扫） | JIR、NoREC | PQS、SONAR、DQP | JIR 检测 JOIN 顺序退化；NoREC 检测谓词不被简化导致全扫；PQS 检测函数索引/不可见索引未被选用或被错选；与 `domains/query-optimization.md` 优化器 trace + `factors/data-distribution.md` 直方图/ANALYZE TABLE 因子协同 |
| **error-handling**（错误码错漏/异常吞没/双轨不一致） | EDC_RADAR、EDC_DATA | CERT、FUZZER | EDC 双模式覆盖已知+挖掘新双轨 SQLSTATE/MySQL error number；CERT 覆盖约束违反类（`23000`/1062/1452/1048/1364）；FUZZER 兜底边界错误；期望对齐 `equivalence-classes/sqlstate-expectation.md` B/C 类双轨；**MySQL 专属陷阱：部分错误仅 MySQL error number 有语义无标准 SQLSTATE（如 1140 ONLY_FULL_GROUP_BY），容忍集需双轨登记** |
| **security**（权限泄露/隔离异常/主从非授权读） | TX_INFER | CERT、WRITE_CHECK、FUZZER | TX_INFER 检测隔离级异常（RR 下幻读/序列化漏检，**MySQL 无 SSI，序列化靠 Next-Key 锁**）；MySQL 无 RLS，权限因子走 `factors/privilege-role.md`（全局/DB/表/列/例程层级 GRANT/REVOKE）；主从非授权读见 binlog-replication §3（`REQUIRE SSL`/副本账号）；隔离级异常 `40001`/1213 为 B 类 |

---

## 3. 按高风险域选 oracle

每个高风险域 → 主力 oracle + 协同因子。低风险域（datatypes/type-conversion/json/
partitioning/compound-statements/catalog-views/connection-lifecycle 等）默认走
FUZZER + FUCCI 覆盖，不单独列。

| 高风险域 | 主力 oracle | 协同 oracle | 关键因子 | 备注 |
|---------|-----------|-----------|---------|------|
| **query-optimization** | NoREC、TLP_WHERE、PQS、JIR | TLP_HAVING/AGGREGATE/DISTINCT/GROUP_BY、SONAR、DQP/DQE | statement-complexity × predicate-shape × join-shape × data-distribution × data-volume × null-handling × function-volatility × charset-collation | bug 密度最高域；按 bug 子类分流（见 §2 logic 行）；**collation 是 MySQL 谓词/聚合等价判定的隐藏变量** |
| **innodb-locking** | TX_INFER、WRITE_CHECK | EET family、FUZZER | lock-mode × concurrency-degree × isolation-level × transaction-state × statement-complexity(范围查询) | Next-Key/间隙锁在 RR + 范围查询下死锁 1213 高发；EC 期望 `40001`/1213 双轨（A 容忍） |
| **crash-recovery** | FUZZER（crash-variant） | EDC_RADAR | data-volume × transaction-state × binlog-format × storage-engine(InnoDB redo) × input-validity | 无专属等价 oracle；靠随机 SQL + 版本 delta（`version-delta/mysql84-changelog.md` 崩溃恢复修复项）回归；InnoDB redo/binlog XA 两阶段提交是 crash-safe 关键 |
| **data-integrity** | CERT、WRITE_CHECK | EDC_RADAR、EDC_DATA、EET family | input-validity × transaction-state × data-type-category × charset-collation(UK 大小写) × storage-engine(FK 仅 InnoDB) | 约束违反双轨 SQLSTATE（`23000`/1062/1452/1048/1364）期望对齐 sqlstate B 类；**MyISAM 无 FK，约束语义随引擎退化** |
| **storage-engine** | FUZZER（storage-engine variant） | EET family、CERT | storage-engine × transaction-state × index-type × data-distribution × input-validity | MySQL 专属；InnoDB(事务/行锁/崩溃恢复/外键) vs MyISAM(非事务/表锁/无恢复/无 FK) 行为差异；无等价 oracle，靠 FUZZER variant + 引擎交叉因子 |
| **binlog-replication** | DQE | TX_INFER、FUZZER（crash-variant） | binlog-format × transaction-state × data-distribution × function-volatility(非确定函数) × charset-collation | STATEMENT 格式下非确定函数主从不一致高发；ROW 格式下大事务/charset 转换问题；EC 对齐 binlog-replication §3 |
| **charset-collation** | FUZZER（charset-collation variant） | TLP_DISTINCT、TLP_GROUP_BY、CERT | charset-collation × data-distribution × statement-complexity(聚合/去重) × null-handling × text-encoding | MySQL 专属；`_ci` 唯一键大小写重复未检出、`_bin` 排序差异破坏 DISTINCT/GROUP_BY 等价；无专属等价 oracle，靠 FUZZER variant + collation 交叉因子 |
| **ddl-dml-concurrency** | EET_UPDATE、EET_DELETE、EET_INSERT_SELECT | WRITE_CHECK、TX_INFER | transaction-state × statement-complexity(DML) × function-volatility × schema-evolution × lock-mode | Online DDL（INSTANT/INPLACE/COPY）× DML 阻塞通过 EET 在事务内等价变形暴露；Metadata Lock 竞态见 §4 #8 |
| **mvcc-concurrency** | TX_INFER | EET family、FUZZER、WRITE_CHECK | isolation-level × transaction-state × statement-complexity × lock-mode × concurrency-degree | MySQL 无 SSI，隔离级因子三态（RR/RC/Serializable）；RR 默认 + Next-Key 锁防幻读；序列化异常 `40001`/1213 双轨（B 类） |
| **indexing** | PQS | NoREC、FUZZER | data-distribution × access-method × index-type × null-handling × statement-complexity(谓词) × charset-collation | PQS 是部分索引/函数索引唯一主力；MySQL 8.0+ 不可见索引（`INVISIBLE`）+ 降序索引 + 函数索引是高危面；见 `factors/index-type.md` |
| **error-codes** | EDC_RADAR、EDC_DATA | CERT、FUZZER | input-validity × data-type-category × transaction-state × charset-collation × numeric-precision × timestamp-timezone | 对齐 `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` 双轨容忍集；MySQL error number 专属陷阱（1140/1196/1216 等无标准 SQLSTATE） |

---

## 4. 危险组合（Oracle × 因子组合的高危搭配）

按"该搭配历史/理论上最易触发 false-positive 或漏报"排序。MySQL 专属高危搭配
标 ★。

| # | Oracle × 因子组合 | 风险机制 | 期望 EC / 护栏 |
|---|------------------|---------|---------------|
| 1 | **NoREC × LEFT JOIN 谓词下推 × null-handling** | 右表 NULL 行在谓词下推后被错误过滤/保留，行数与原查询不等 | query-optimization §3 JOIN×NULL EC；构造 LEFT JOIN 时强制 NULL 右表数据；MR1 + MR3 交叉 |
| 2 ★ | **PQS × 不可见索引（INVISIBLE）× data-distribution** | 不可见索引不应被优化器选用，若误选则 PQS 蕴含判定与原查询不等；优化器 trace 需验证索引未被选 | indexing §3 不可见索引 EC；`EXPLAIN` 验证索引未出现在 possible_keys |
| 3 ★ | **EET_UPDATE × INSERT...ON DUPLICATE KEY UPDATE × 并发 × storage-engine(InnoDB)** | ON DUPLICATE KEY UPDATE 的 `LAST_INSERT_ID()`/自增列副作用在并发下不可重放，等价变形后结果发散；`VALUES()` 函数 8.0+ 弃用陷阱 | functions-operators §3 DML EC；data-integrity §3；EC 必须标 DETERMINISTIC 且单线程；`23000`/1062 双轨 |
| 4 ★ | **TX_INFER × InnoDB 间隙锁 × RR × 范围查询** | RR 隔离级 + 范围查询触发 Next-Key/间隙锁，并发写易死锁 1213；隔离级推断与实际锁行为不符 | innodb-locking §3 间隙锁 EC；mvcc-concurrency §3；EC 期望 `40001`/1213 双轨（A 容忍）；`factors/lock-mode.md` GAP 水平 |
| 5 ★ | **FUZZER（crash-variant）× InnoDB redo × binlog XA × transaction-state** | 两阶段提交（prepare→redo→binlog→commit）崩溃窗口，binlog 已写未 commit 时崩溃导致主从不一致/恢复失败 | crash-recovery §3 crash-safe EC；`innodb_fast_shutdown`/`sync_binlog` 因子；EC 期望崩溃后实例可启且数据一致 |
| 6 ★ | **FUZZER（storage-engine variant）× MyISAM × 事务回滚（无效）** | MyISAM 非事务引擎，`ROLLBACK` 不生效（`HY000`/1196 告警），EET/CERT 等价变形误判通过 | storage-engine §3 引擎行为差异 EC；EC 必须区分 InnoDB/MyISAM 两态；`1196` 双轨登记 |
| 7 ★ | **FUZZER（charset-collation variant）× `_ci` collation × 唯一键** | `utf8mb4_0900_ai_ci` 下 `Abc` 与 `abc` 视为相等，唯一键大小写重复未检出（`23000`/1062 漏报）；DISTINCT/GROUP_BY 等价破坏 | charset-collation §3 `_ci`/`_bin` EC；data-integrity §3 UK 大小写 EC；EC 必须交叉 collation 水平 |
| 8 ★ | **binlog STATEMENT 格式 × 非确定函数 × 主从** | `NOW()`/`UUID()`/`RAND()`/`AUTO_INCREMENT` 在 STATEMENT 格式下主从值不一致，DQE 等价破坏；`@@hostname`/会话变量同理 | binlog-replication §3 STATEMENT 一致性 EC；`function-volatility` 必须 VOLATILE 排除或强制 ROW 格式；EC 标 binlog-format 水平 |
| 9 | **TLP_WHERE × NULL × OR 谓词三拆** | OR 拆分后 NULL 三值逻辑导致三份并集 ≠ 原集（`x OR NULL` 行丢失） | `factors/null-handling.md` 等价类；MR4；CODDTEST 交叉验证 |
| 10 | **CERT × 外键 × storage-engine(MyISAM)** | MyISAM 无 FK 支持，约束语义随引擎退化；`23000`/1216 漏报或错码 | data-integrity §3；EC 必须区分 InnoDB(有 FK)/MyISAM(无 FK) 两态 |
| 11 | **JIR × LEFT/RIGHT JOIN × null-handling** | JOIN 重排后连接谓词 NULL 匹配语义改变，行数膨胀/收缩 | query-optimization §3 JOIN EC；MR3；强制 NULL 连接键数据 |
| 12 | **CODDTEST × NOT IN × NULL 子查询** | `x NOT IN (SELECT ...)` 含 NULL 时整体返回 NULL/空，三值逻辑高频 bug | `factors/null-handling.md` 等价类；MR13；NOT IN 单列 EC |
| 13 | **TLP_HAVING/AGGREGATE × 空集 × NULL × data-distribution** | 空分组/全 NULL 组的 COUNT/SUM 返回 NULL vs 0 不一致；`ONLY_FULL_GROUP_BY` 模式下 `42000`/1140 | query-optimization §3 聚合 EC；MR5/MR6；空集 EC 必含；`1140` 双轨（B 类） |
| 14 | **EET × VOLATILE 函数 × transaction-state** | `RAND()`/`UUID()` 副作用不可重放，等价变形后结果发散 | functions-operators §3；EC 必须标 DETERMINISTIC 才进 EET；`function-volatility` 因子 VOLATILE 排除 |
| 15 | **EDC × input-validity 边界 × data-type-category × numeric-precision** | 数值溢出/时间越界/编码越界的双轨 SQLSTATE 漏报或错码；`22001`/1406 数据过长、`22003`/1264 数值溢出 | `sqlstate-expectation.md` B/C 类双轨；边界值表对齐 `domains/datatypes.md` §4 + `factors/numeric-precision.md` |
| 16 | **PQS × 函数索引 × data-distribution(稀疏)** | 稀疏数据下优化器误选/漏选函数索引，结果与全扫不等；`index-type` 函数索引水平 | indexing §3 函数索引 EC；`factors/index-type.md`；稀疏分布 EC |
| 17 ★ | **NoREC × OR 谓词 × function-volatility(VOLATILE) × binlog STATEMENT** | OR 短路求值次数变化导致 VOLATILE 函数副作用次数不等，且 STATEMENT binlog 主从复制时副作用次数发散 | functions-operators §3；VOLATILE 排除 EC；binlog-format 交叉（强制 ROW） |
| 18 ★ | **ddl-dml-concurrency × Online DDL（COPY/INPLACE）× DML × schema-evolution** | COPY/INPLACE DDL 期间 DML 阻塞/元数据锁竞态，EET 等价变形在 DDL 中途结果发散；Metadata Lock 释放时序错 | ddl-dml-concurrency §3 INSTANT/INPLACE/COPY × 阻塞 EC；`schema-evolution` 因子；`40001`/1205 锁等待双轨 |
| 19 ★ | **EET_INSERT_SELECT × AUTO_INCREMENT × 并发 × storage-engine(InnoDB)** | 并发 INSERT 下 `LAST_INSERT_ID()`/自增值不可重放，等价变形后自增列结果发散；`23000`/1467 AUTOINC 冲突 | functions-operators §3 DML EC；data-integrity §3；EC 标单线程 + DETERMINISTIC；`1467` 双轨 |
| 20 ★ | **FUZZER（charset-collation variant）× `_bin` × DISTINCT/GROUP_BY × null-handling** | `utf8mb4_bin` 下大小写敏感导致 DISTINCT/GROUP_BY 行数与 `_ci` 不等；NULL 在 `_bin` 排序中位序差异破坏等价 | charset-collation §3；query-optimization §3 DISTINCT/分组 EC；collation × null-handling 交叉 |

---

## 5. 设计说明

1. **矩阵定位**：本表是"知识库 → 执行设计"的桥。L1 域文件给语义/因子/EC，
   本表给"哪个 oracle 用哪些因子组合打哪类 bug"。测试生成时先查本表选 oracle+因子，
   再回 `domains/` §3 取 EC 代表值与期望双轨错误码（SQLSTATE + MySQL error number）。
2. **oracle 覆盖面**：27 行覆盖 SQLancer MySQL provider 全量 oracle。
   NoREC/PQS/TLP_WHERE/JIR/SONAR 打 query-optimization；TLP_HAVING/AGGREGATE/
   DISTINCT/GROUP_BY 打聚合优化（**必交叉 charset-collation 因子**）；EET family
   打 functions-operators × DML（含 INSERT...ON DUPLICATE KEY UPDATE）；CERT/
   WRITE_CHECK 打 data-integrity；CODDTEST 打 null-handling；EDC 双模式打
   error-codes；TX_INFER 打 mvcc-concurrency（**去 SSI 分支**）；DQP/DQE 打
   分布式/主从；FUCCI/FUZZER 全域兜底；三个 FUZZER variant 显式覆盖
   crash-recovery / storage-engine / charset-collation 三 MySQL 专属无等价
   oracle 域。
3. **EC 对齐**：所有"推荐 EC"列指向 `domains/<area>.md §3`、
   `equivalence-classes/sqlstate-expectation.md`（A 容忍/B 关注点/C 工具层，双轨）
   或 `equivalence-classes/metamorphic-relations.md`（MR1–MR16）。与 README
   §"与 sqlancer 的联动"三锚点（双轨错误码总线、privilege 替代 RLS、MVCC 等价
   变形去 SSI）一致。
4. **危险组合的用法**：§4 是 pairwise 之外的深度全 EC 重点，★ 标 MySQL 专属
   高危搭配（共 13 条）。每条搭配应在 `scenario-generation-guide.md` 的"深度全 EC"
   路径下生成专属用例，覆盖因子全水平。
5. **MySQL 与 pg183 差异**：
   - **无 RLS**：pg183 的 RLS 相关 CERT/privilege-role 协同 → MySQL 以 `privilege`
     层级 GRANT/REVOKE（全局/DB/表/列/例程）替代，见 `factors/privilege-role.md`。
   - **无 SSI**：`isolation-level` 因子去 SSI 分支，仅 RR/RC/Serializable 三态；
     序列化靠 InnoDB Next-Key 锁，死锁 `40001`/1213 双轨（A 容忍）。
   - **错误码双轨**：SQLSTATE + MySQL error number，容忍集需双轨登记；部分错误
     仅 MySQL error number 有语义无标准 SQLSTATE（1140/1196/1216/1467 等）。
   - **存储引擎多态**：InnoDB（事务/行锁/崩溃恢复/外键）vs MyISAM（非事务/表锁/
     无恢复/无 FK）行为差异，无专属等价 oracle，靠 FUZZER（storage-engine variant）
     + 引擎交叉因子。
   - **binlog 格式**：STATEMENT/ROW/MIXED 三态影响主从一致性，DQE/TX_INFER 必交叉。
   - **字符集校对**：`_ci`/`_bin`/`_ai` 影响比较/排序/聚合等价性，DISTINCT/GROUP_BY/
     HAVING/CERT(UK) 必交叉 charset-collation 因子。
   - **JSON 部分索引/函数索引/不可见索引**：MySQL 8.0+ 高危面，PQS 主力。
6. **未覆盖项**：json / partitioning / compound-statements / catalog-views /
   connection-lifecycle 域无专属等价 oracle，靠 FUZZER + FUCCI 覆盖率驱动 + 版本
   delta 回归；privilege 域走 `factors/privilege-role.md` 协同（MySQL 无 RLS）。
   crash-recovery / storage-engine / charset-collation 三域已补建 FUZZER variant
   映射行（§1 主矩阵末三行 + §4 危险组合 #5/#6/#7/#20），显式覆盖 InnoDB redo/
   binlog XA / MyISAM 无事务 / `_ci` 唯一键大小写 / `_bin` 排序差异场景。
7. **不修改其他文件**：本文件为纯增量；后续若新增 oracle 或域，按本表列结构
   追加行即可。

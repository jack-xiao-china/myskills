# Oracle × 域 × 因子映射矩阵

> 本文件是 `pg183-SQL-skill/testing/` 的**执行设计层桥梁**：把
> `references/`（命令语法）+ `domains/`（特性语义/因子/EC）与
> SQLancer 的 ~20 个 oracle 对齐，回答"哪个 oracle 打哪类 bug、
> 用哪些因子组合构造、期望走哪条 EC、关联哪些命令/references"。
>
> 上游：[README.md](README.md)（17 域 + 13 因子总览）、
> [scenario-generation-guide.md](scenario-generation-guide.md)（组合方法论）。
> 下游：测试用例生成时按本表选 oracle + 因子组合 + EC。

## 0. 使用约定

- **域** 列引用 `domains/<area>.md`（§3 等价类与期望行为）。
- **关键因子组合** 引用 `factors/<factor>.md`（13 跨域因子）。
- **推荐 EC** 指向域文件 §3 的等价类表 或 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类。
- **关联 references** 指向 `references/` 命令语法层（命令族）+ 论文出处。
- "主目标域"为该 oracle 的核心打击面；"次要域"为协同覆盖。

---

## 1. 主矩阵：Oracle × Bug 类 × 域 × 因子 × EC × References

| Oracle | 目标 bug 类 | 主目标域（次要域） | 关键因子组合 | 推荐 EC | 关联 references / 论文 |
|--------|------------|-------------------|-------------|---------|----------------------|
| **NoREC** | 优化器 WHERE 子句等价性 bug（谓词求值/简化/常量折叠错误） | query-optimization（functions-operators, null-handling） | statement-complexity × data-volume × null-handling × function-volatility(STABLE) | query-optimization §3 谓词形态 EC；sqlstate A 类 | `SELECT`/`WHERE` 语法；NoREC 论文 |
| **PQS** | 部分索引谓词蕴含/可证明性 bug（索引谓词误用、漏匹配） | indexing（query-optimization） | data-distribution × access-method(部分索引) × null-handling × statement-complexity(谓词) | indexing §3 部分索引 EC | `CREATE INDEX ... WHERE`；PQS 论文 |
| **TLP** | 布尔谓词等价（WHERE 拆分为 OR 三份并集 = 原集） | query-optimization（null-handling） | statement-complexity × null-handling × data-distribution | query-optimization §3 谓词形态 EC | `SELECT`；TLP 论文 |
| **HAVING** | HAVING 聚合后过滤等价 | query-optimization | statement-complexity(聚合) × data-distribution × null-handling | query-optimization §3 聚合 EC | `SELECT ... HAVING` |
| **AGGREGATE** | 聚合函数（SUM/COUNT/AVG/MIN/MAX）等价 | query-optimization（functions-operators） | statement-complexity(聚合) × data-distribution × null-handling × function-volatility | query-optimization §3 聚合 EC | 聚合函数语法 |
| **DISTINCT** | DISTINCT 去重等价 | query-optimization | statement-complexity × data-distribution × null-handling | query-optimization §3 DISTINCT EC | `SELECT DISTINCT` |
| **GROUP_BY** | GROUP BY 分组等价 | query-optimization | statement-complexity(分组) × data-distribution × null-handling | query-optimization §3 分组 EC | `SELECT ... GROUP BY` |
| **CERT** | 约束等价（CHECK/NOT NULL/UNIQUE/PK/FK/EXCLUSION）误判/漏检 | data-integrity（error-codes） | input-validity × transaction-state × data-type-category | data-integrity §3 约束 EC；sqlstate B 类（23505/23502/23514/23P01） | `CREATE TABLE` 约束子句；CERT 论文 |
| **EET** | 表达式等价（表达式变形/代数恒等） | functions-operators（type-conversion） | function-volatility × data-type-category × null-handling × type-conversion | functions-operators §3 表达式 EC | 表达式语法；EET 论文 |
| **EET_UPDATE** | UPDATE SET 表达式等价 | functions-operators（ddl-dml-concurrency, data-integrity） | function-volatility × transaction-state × statement-complexity(DML) × null-handling | functions-operators §3 DML EC；data-integrity §3 | `UPDATE` |
| **EET_DELETE** | DELETE 谓词表达式等价 | functions-operators（ddl-dml-concurrency） | function-volatility × transaction-state × statement-complexity(DML) | functions-operators §3 DML EC | `DELETE` |
| **EET_INSERT_SELECT** | INSERT...SELECT 子查询等价 | functions-operators（ddl-dml-concurrency, data-integrity） | function-volatility × transaction-state × statement-complexity(DML) × data-distribution | functions-operators §3 DML EC；data-integrity §3 | `INSERT ... SELECT` |
| **DQP** | 分布式查询计划选择 bug | query-optimization（partitioning, planner-stats） | data-volume × data-distribution × statement-complexity × access-method(FDW) | query-optimization §3 分布式 EC | `postgres_fdw`；FDW 语法 |
| **DQE** | 分布式查询等价（结果一致性） | query-optimization（partitioning） | data-volume × data-distribution × statement-complexity | query-optimization §3 分布式 EC | `postgres_fdw` |
| **JIR** | JOIN 重排/下推/优化 bug（行数错/NULL 错） | query-optimization（functions-operators） | statement-complexity(JOIN 形态) × data-distribution × data-volume × null-handling | query-optimization §3 JOIN EC | `SELECT ... JOIN`；JIR 设计 |
| **SONAR** | n-gram flag 变异优化 bug（谓词 flag 等价） | query-optimization | statement-complexity(谓词形态) × data-volume × null-handling | query-optimization §3 谓词形态 EC | `SELECT`/`WHERE` |
| **CODDTEST** | NULL 三值逻辑处理 bug（IS NULL/NOT IN/OR 三值） | null-handling（datatypes, functions-operators） | null-handling × data-type-category × statement-complexity(谓词) | null-handling 等价类；datatypes §3 NULL EC | NULL 处理语法；Codd 规则 |
| **EDC_RADAR** | 错误驱动——雷达模式（覆盖已知 SQLSTATE） | error-codes | input-validity × data-type-category × transaction-state | sqlstate-expectation B/C 类 | App A 错误码；`SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` |
| **EDC_DATA** | 错误驱动——数据模式（挖掘新 SQLSTATE/边界） | error-codes（datatypes, type-conversion） | input-validity × statement-complexity × data-type-category | sqlstate-expectation B/C 类 | App A 错误码 |
| **TX_INFER** | 事务隔离级异常推断（脏读/不可重复读/幻读/序列化异常） | mvcc-concurrency（logical-replication） | isolation-level × transaction-state × statement-complexity | mvcc-concurrency §3 隔离 EC；sqlstate B 类（40001/40P01） | `SET TRANSACTION`；隔离级语法 |
| **FUCCI** | 覆盖引导——全域因子覆盖率最大化 | 全域（17 域） | 全 13 因子（覆盖率驱动，pairwise 策略） | 全域 §3 EC（按目标域选） | 全 `references/` 命令族 |
| **FUZZER** | 随机 SQL——语法合法性 + 边界 + 崩溃触发 | 全域（重点 datatypes, error-codes, input-validity） | input-validity × statement-complexity × data-type-category | sqlstate-expectation A/C 类（容忍工具层噪声） | 全 `references/` 命令族 |
| **FUZZER（crash-variant）** | crash / WAL 损坏 / 恢复失败（崩溃后实例不可启/数据不一致） | crash-recovery（physical-storage） | transaction-state × data-volume × input-validity（损坏输入） × concurrency-degree | crash-recovery §3 的 WAL 完整性 / checkpoint / 崩溃场景 EC | `references/database-admin.md`（CHECKPOINT）+ `references/maintenance.md`（VACUUM）+ `references/transaction-control.md` |

> 共 23 行（含 EET 三个 DML 变体、EDC 两个模式与 FUZZER crash-variant）。SQLancer 主线 oracle
> 集中在 query-optimization / functions-operators / data-integrity /
> error-codes 四域，与 README §"风险驱动补建"的后 4 域高度重合。

---

## 2. 按 bug 类型选 oracle

五类 bug → 推荐 oracle（按效力排序）。

| Bug 类 | 主力 oracle | 次要 oracle | 说明 |
|--------|-----------|-----------|------|
| **crash**（断言失败/segfault/异常退出） | FUZZER | EDC_RADAR、PQS、NoREC、JIR | 随机 SQL 最高产；优化器/索引路径在特定谓词+数据分布下触发断言 crash；EDC 在边界输入触发内部错误 |
| **logic**（结果错误/等价破坏） | NoREC、TLP、PQS | EET family、CERT、AGGREGATE/HAVING/DISTINCT/GROUP_BY、JIR、CODDTEST、DQP/DQE | 等价类 oracle 全员；按 bug 子类：谓词→NoREC/TLP/SONAR，索引→PQS，聚合→HAVING/AGGREGATE/DISTINCT/GROUP_BY，JOIN→JIR，表达式/DML→EET，约束→CERT，NULL→CODDTEST，分布式→DQP/DQE |
| **performance**（计划选择退化/慢查询） | JIR、NoREC | PQS、planner-stats 相关 | JIR 检测 JOIN 顺序退化；NoREC 检测谓词不被简化导致全扫；PQS 检测部分索引未被选用；与 `domains/planner-stats.md` 统计信息因子协同 |
| **error-handling**（错误码错漏/异常吞没） | EDC_RADAR、EDC_DATA | CERT、FUZZER | EDC 双模式覆盖已知+挖掘新 SQLSTATE；CERT 覆盖约束违反类（235xx）；FUZZER 兜底边界错误；期望对齐 `equivalence-classes/sqlstate-expectation.md` B/C 类 |
| **security**（权限泄露/隔离异常/RLS 绕过） | TX_INFER | CERT（RLS 等价）、FUZZER | TX_INFER 检测隔离级异常（幻读/序列化漏检）；RLS 相关见 `domains/rls.md`（v2.7.9 根因）；权限因子 `factors/privilege-role.md` 协同 |

---

## 3. 按高风险域选 oracle

每个高风险域 → 主力 oracle + 协同因子。低风险域（datatypes/FTS/物理存储等）
默认走 FUZZER + FUCCI 覆盖，不单独列。

| 高风险域 | 主力 oracle | 协同 oracle | 关键因子 | 备注 |
|---------|-----------|-----------|---------|------|
| **query-optimization** | NoREC、TLP、PQS、JIR | HAVING/AGGREGATE/DISTINCT/GROUP_BY、SONAR、DQP/DQE | statement-complexity × data-distribution × data-volume × null-handling × function-volatility | bug 密度最高域；按 bug 子类分流（见 §2 logic 行） |
| **crash-recovery** | FUZZER（WAL/检查点路径） | EDC_RADAR | data-volume × transaction-state × input-validity | 无专属等价 oracle；靠随机 SQL + 版本 delta（`version-delta/pg18-changelog.md` 崩溃修复项）回归 |
| **ddl-dml-concurrency** | EET_UPDATE、EET_DELETE、EET_INSERT_SELECT | TX_INFER | transaction-state × statement-complexity(DML) × function-volatility × isolation-level | DDL×DML 竞态通过 EET 在事务内的等价变形暴露 |
| **data-integrity** | CERT | EDC_RADAR、EDC_DATA、EET family | input-validity × transaction-state × data-type-category | 约束违反 SQLSTATE（235xx/23P01）期望对齐 sqlstate B 类 |
| **indexing** | PQS | NoREC、FUZZER | data-distribution × access-method × null-handling × statement-complexity(谓词) | PQS 是部分索引唯一主力；B-tree/BRIN/GiST 见 `factors/access-method.md` |
| **mvcc-concurrency** | TX_INFER | EET family、FUZZER | isolation-level × transaction-state × statement-complexity | 隔离级异常（40001/40P01）期望对齐 sqlstate B 类 |
| **functions-operators** | EET family | CODDTEST、FUZZER | function-volatility × data-type-category × null-handling × type-conversion | VOLATILE 函数副作用是 EET 高危点 |
| **error-codes** | EDC_RADAR、EDC_DATA | CERT、FUZZER | input-validity × data-type-category × transaction-state | 对齐 `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`（v2.7.9） |

---

## 4. 危险组合（Oracle × 因子组合的高危搭配）

按"该搭配历史/理论上最易触发 false-positive 或漏报"排序。

| # | Oracle × 因子组合 | 风险机制 | 期望 EC / 护栏 |
|---|------------------|---------|---------------|
| 1 | **NoREC × LEFT JOIN 谓词下推 × null-handling** | 右表 NULL 行在谓词下推后被错误过滤/保留，行数与原查询不等 | query-optimization §3 JOIN×NULL EC；构造 LEFT JOIN 时强制 NULL 右表数据 |
| 2 | **PQS × 部分索引谓词蕴含 × null-handling** | 部分索引 `WHERE col IS NULL` 与查询谓词的 NULL 三值蕴含判定错，漏匹配/误匹配 | indexing §3 部分索引 EC；IS NULL 谓词单列 EC |
| 3 | **EET × VOLATILE 函数 × transaction-state** | VOLATILE 函数副作用不可重放，等价变形后结果发散（如 `random()`/`nextval()`） | functions-operators §3；EC 必须标 STABLE 以上才进 EET |
| 4 | **TLP × NULL × OR 谓词三拆** | OR 拆分后 NULL 三值逻辑导致三份并集 ≠ 原集（`x OR NULL` 行丢失） | null-handling 等价类；CODDTEST 交叉验证 |
| 5 | **CERT × DEFERRABLE 约束 × transaction-state** | 延迟约束在事务内不立即报错，等价变形误判通过；提交时才 23505/23502 | data-integrity §3；EC 必须区分 IMMEDIATE/DEFERRED 两态 |
| 6 | **JIR × LEFT/RIGHT JOIN × null-handling** | JOIN 重排后连接谓词 NULL 匹配语义改变，行数膨胀/收缩 | query-optimization §3 JOIN EC；强制 NULL 连接键数据 |
| 7 | **CODDTEST × NOT IN × NULL 子查询** | `x NOT IN (SELECT ...)` 含 NULL 时整体返回 NULL/空，三值逻辑高频 bug | null-handling 等价类；NOT IN 单列 EC |
| 8 | **TX_INFER × SERIALIZABLE × 并发写** | 序列化异常（40001）漏报或误报，隔离级推断与实际行为不符 | mvcc-concurrency §3；EC 期望 40001/40P01 |
| 9 | **HAVING/AGGREGATE × 空集 × NULL × data-distribution** | 空分组/全 NULL 组的 COUNT/SUM 返回 NULL vs 0 不一致 | query-optimization §3 聚合 EC；空集 EC 必含 |
| 10 | **EDC × input-validity 边界 × data-type-category** | 数值溢出/时间越界/编码越界的 SQLSTATE 漏报或错码 | sqlstate-expectation B/C 类；边界值表对齐 `domains/datatypes.md` §4 |
| 11 | **PQS × 部分索引 × data-distribution(稀疏)** | 稀疏数据下优化器误选/漏选部分索引，结果与全扫不等 | indexing §3；稀疏分布 EC |
| 12 | **EET_UPDATE × 触发器/CASCADE × transaction-state** | 触发器/级联副作用使 UPDATE 等价变形结果发散 | data-integrity §3；EC 标注触发器存在性两态 |
| 13 | **NoREC × OR 谓词 × function-volatility(VOLATILE)** | OR 短路求值次数变化导致 VOLATILE 函数副作用次数不等 | functions-operators §3；VOLATILE 排除 EC |
| 14 | **CERT × EXCLUSION 约束 × data-distribution** | EXCLUDE USING GIST 的范围重叠判定在特定分布下误判 | data-integrity §3；EXCLUSION EC 对齐 `factors/access-method.md` GiST |
| 15 | **JIR × 分布式 join × data-volume** | FDW 跨节点 join 行数/排序与本地不一致 | query-optimization §3 分布式 EC；DQP/DQE 交叉验证 |
| 16 | **FUZZER × crash-recovery × 大表 VACUUM 截断** | 大表 VACUUM 截断与 WAL/checkpoint 并发崩溃窗口（PG18.2 增量备份失败根因），崩溃后恢复失败或备份不可用 | crash-recovery §3 备份恢复 EC；CHECKPOINT × VACUUM 协同（`references/database-admin.md` + `references/maintenance.md`） |

---

## 5. 设计说明

1. **矩阵定位**：本表是"知识库 → 执行设计"的桥。L1 域文件给语义/因子/EC，
   本表给"哪个 oracle 用哪些因子组合打哪类 bug"。测试生成时先查本表选 oracle+因子，
   再回 `domains/` §3 取 EC 代表值与期望 SQLSTATE。
2. **oracle 覆盖面**：22 行覆盖 SQLancer 主线 ~20 oracle。NoREC/PQS/TLP/JIR/SONAR
   打 query-optimization；EET family 打 functions-operators×DML；CERT 打 data-integrity；
   CODDTEST 打 null-handling；EDC 双模式打 error-codes；TX_INFER 打 mvcc-concurrency；
   DQP/DQE 打分布式；HAVING/AGGREGATE/DISTINCT/GROUP_BY 打聚合优化；FUCCI/FUZZER 全域兜底。
3. **EC 对齐**：所有"推荐 EC"列指向 `domains/<area>.md §3` 或
   `equivalence-classes/sqlstate-expectation.md`（A 容忍/B 关注点/C 工具层）。
   与 README §"与 sqlancer 的联动"三锚点（SQLSTATE 总线、RLS 根因、MVCC 等价变形）一致。
4. **危险组合的用法**：§4 是 pairwise 之外的深度全 EC 重点。每条搭配应在
   `scenario-generation-guide.md` 的"深度全 EC"路径下生成专属用例，覆盖因子全水平。
5. **未覆盖项**：crash-recovery 与 physical-storage/TOAST、logical-replication
   历史上无专属等价 oracle，靠 FUZZER + 版本 delta 回归；现已补建 **FUZZER（crash-variant）**
   映射行（§1 主矩阵末行 + §4 危险组合 #16），显式覆盖 WAL 完整性 / checkpoint / 崩溃恢复 /
   大表 VACUUM 截断场景。RLS 走 CERT/privilege-role 协同（见 `domains/rls.md`）。
6. **不修改其他文件**：本文件为纯增量；后续若新增 oracle 或域，按本表列结构追加行即可。

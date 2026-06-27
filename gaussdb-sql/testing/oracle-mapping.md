# Oracle × 域 × 因子映射矩阵

> 本文件是 `gaussdb-sql/testing/` 的**执行设计层桥梁**：把
> `references/`（命令语法：ddl-syntax/dml-syntax/functions/stored-procedures/data-types）
> + `domains/`（17 行为域特性语义/因子/EC）与 SQLancer 的 oracle 集对齐，回答
> "哪个 oracle 打哪类 bug、用哪些因子组合构造、期望走哪条 EC、关联哪些命令/references"。
>
> **适配模型说明**：GaussDB-A（Oracle 兼容模式）走 PG 派生路径（openGauss/libpq），
> sqlancer 中 GaussDB provider 复用 PG 系生成器与 oracle 框架，**oracle 同构**
> （NoREC/TLP/PQS/CERT/EET/HAVING/AGGREGATE/DISTINCT/GROUP_BY/JIR/CODDTEST/SONAR/EDC/FUZZER）。
> 在 PG 通用映射之上叠加 GaussDB 特有域（storage-engine / distributed / oracle-compat /
> masking / audit-policy）与特有因子（storage-engine / distribute-strategy / oracle-compat-level）。
>
> 上游：[README.md](README.md)（17 域 + 24 因子总览）、
> [scenario-generation-guide.md](scenario-generation-guide.md)（组合方法论）。
> 下游：测试用例生成时按本表选 oracle + 因子组合 + EC。

## 0. 使用约定

- **域** 列引用 `domains/<area>.md`（§3 等价类与期望行为）。
- **关键因子组合** 引用 `factors/<factor>.md`（24 跨域因子 = pg183 21 + GaussDB 3）。
- **推荐 EC** 指向域文件 §3 的等价类表 或 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类。
- **关联 references** 指向 `references/` 命令语法层（命令族）+ 论文出处。
- "主目标域"为该 oracle 的核心打击面；"次要域"为协同覆盖。
- GaussDB 特有因子/域以 **加粗** 标注，提示需与 PG 通用因子叠加构造。

---

## 1. 主矩阵：Oracle × Bug 类 × 域 × 因子 × EC × References

| Oracle | 目标 bug 类 | 主目标域（次要域） | 关键因子组合 | 推荐 EC | 关联 references / 论文 |
|--------|------------|-------------------|-------------|---------|----------------------|
| **NoREC** | 优化器 WHERE 子句等价性 bug（谓词求值/简化/常量折叠错误） | query-optimization（functions-operators, oracle-compat, **distributed**） | statement-complexity × data-volume × null-handling × function-volatility(STABLE) × **distribute-strategy** | query-optimization §3 谓词形态 EC；sqlstate A 类；MR17 分布式等价 | `SELECT`/`WHERE` 语法；NoREC 论文 |
| **PQS** | 部分索引/全局索引谓词蕴含/可证明性 bug（索引谓词误用、漏匹配、GLOBAL/LOCAL 不一致） | indexing（query-optimization, **distributed**） | data-distribution × access-method(部分索引/全局索引) × null-handling × statement-complexity(谓词) × **distribute-strategy** | indexing §3 部分索引 EC；GLOBAL INDEX EC | `CREATE INDEX ... WHERE`；**GLOBAL/LOCAL INDEX**；PQS 论文 |
| **TLP** | 布尔谓词等价（WHERE 拆分为 OR 三份并集 = 原集） | query-optimization（null-handling, oracle-compat） | statement-complexity × null-handling × data-distribution × **oracle-compat-level** | query-optimization §3 谓词形态 EC；MR18 Oracle 兼容等价 | `SELECT`；TLP 论文 |
| **HAVING** | HAVING 聚合后过滤等价 | query-optimization | statement-complexity(聚合) × data-distribution × null-handling × **distribute-strategy** | query-optimization §3 聚合 EC；MR17 | `SELECT ... HAVING` |
| **AGGREGATE** | 聚合函数（SUM/COUNT/AVG/MIN/MAX）等价 | query-optimization（functions-operators, oracle-compat） | statement-complexity(聚合) × data-distribution × null-handling × function-volatility × **distribute-strategy** | query-optimization §3 聚合 EC；MR17 | 聚合函数语法 |
| **DISTINCT** | DISTINCT 去重等价 | query-optimization | statement-complexity × data-distribution × null-handling × **distribute-strategy** | query-optimization §3 DISTINCT EC；MR17（分布式去重落点） | `SELECT DISTINCT` |
| **GROUP_BY** | GROUP BY 分组等价 | query-optimization | statement-complexity(分组) × data-distribution × null-handling × **distribute-strategy** | query-optimization §3 分组 EC；MR17 | `SELECT ... GROUP BY` |
| **CERT** | 约束等价（CHECK/NOT NULL/UNIQUE/PK/FK）误判/漏检；**Oracle 空串=NULL 致唯一键差异** | data-integrity（error-codes, oracle-compat） | input-validity × transaction-state × data-type-category × **oracle-compat-level** | data-integrity §3 约束 EC；sqlstate B 类（23505/23502/23514）；MR18 | `CREATE TABLE` 约束子句；CERT 论文 |
| **EET** | 表达式等价（表达式变形/代数恒等；**Oracle 兼容函数与 PG 同名函数语义差异**） | functions-operators（type-conversion, oracle-compat） | function-volatility × data-type-category × null-handling × type-conversion × **oracle-compat-level** | functions-operators §3 表达式 EC；MR18 | 表达式语法；EET 论文 |
| **EET_UPDATE** | UPDATE SET 表达式等价 | functions-operators（ddl-dml-concurrency, data-integrity） | function-volatility × transaction-state × statement-complexity(DML) × null-handling | functions-operators §3 DML EC；data-integrity §3 | `UPDATE` |
| **EET_DELETE** | DELETE 谓词表达式等价 | functions-operators（ddl-dml-concurrency） | function-volatility × transaction-state × statement-complexity(DML) | functions-operators §3 DML EC | `DELETE` |
| **EET_INSERT_SELECT** | INSERT...SELECT 子查询等价 | functions-operators（ddl-dml-concurrency, data-integrity, **distributed**） | function-volatility × transaction-state × statement-complexity(DML) × data-distribution × **distribute-strategy** | functions-operators §3 DML EC；data-integrity §3；MR17 | `INSERT ... SELECT` |
| **JIR** | JOIN 重排/下推/优化 bug（行数错/NULL 错；**分布式 Stream 重分布 JOIN**） | query-optimization（functions-operators, **distributed**） | statement-complexity(JOIN 形态) × data-distribution × data-volume × null-handling × **distribute-strategy** | query-optimization §3 JOIN EC；distributed §3 跨节点 JOIN EC；MR17 | `SELECT ... JOIN`；JIR 设计；**Stream Redistribute** |
| **SONAR** | n-gram flag 变异优化 bug（谓词 flag 等价） | query-optimization | statement-complexity(谓词形态) × data-volume × null-handling | query-optimization §3 谓词形态 EC | `SELECT`/`WHERE` |
| **CODDTEST** | NULL 三值逻辑处理 bug（IS NULL/NOT IN/OR 三值；**Oracle 空串=NULL**） | null-handling（datatypes, functions-operators, oracle-compat） | null-handling × data-type-category × statement-complexity(谓词) × **oracle-compat-level** | null-handling 等价类；datatypes §3 NULL EC；MR18 | NULL 处理语法；Codd 规则 |
| **EDC_RADAR** | 错误驱动——雷达模式（覆盖已知 SQLSTATE；PG 派生 + Oracle 兼容错误形态） | error-codes | input-validity × data-type-category × transaction-state × **oracle-compat-level** | sqlstate-expectation B/C 类 | App A 错误码；`SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` |
| **EDC_DATA** | 错误驱动——数据模式（挖掘新 SQLSTATE/边界；Oracle 兼容 ORA-xxxxx 形态） | error-codes（datatypes, type-conversion, oracle-compat） | input-validity × statement-complexity × data-type-category × **oracle-compat-level** | sqlstate-expectation B/C 类 | App A 错误码；ORA-xxxxx |
| **TX_INFER** | 事务隔离级异常推断（脏读/不可重复读/幻读/序列化异常；**GaussDB SERIALIZABLE 退化 RR**） | mvcc-concurrency（**distributed**） | isolation-level × transaction-state × statement-complexity × **distribute-strategy** | mvcc-concurrency §3 隔离 EC；sqlstate B 类（40001/40P01） | `SET TRANSACTION`；隔离级语法 |
| **FUCCI** | 覆盖引导——全域因子覆盖率最大化 | 全域（16 域） | 全 24 因子（覆盖率驱动，pairwise 策略） | 全域 §3 EC（按目标域选） | 全 `references/` 命令族 |
| **FUZZER** | 随机 SQL——语法合法性 + 边界 + 崩溃触发 | 全域（重点 datatypes, error-codes, input-validity, **storage-engine**, **distributed**） | input-validity × statement-complexity × data-type-category × **storage-engine** | sqlstate-expectation A/C 类（容忍工具层噪声） | 全 `references/` 命令族 |
| **FUZZER（crash-variant）** | crash / WAL 损坏 / 2PC 悬挂 / Ustore undo 回滚失败 / 半页写 | crash-recovery（**storage-engine**, **distributed**, physical-storage） | transaction-state × data-volume × input-validity × concurrency-degree × **storage-engine** × **distribute-strategy** | crash-recovery §3 WAL/2PC/undo 完整性 EC | `references/transaction-control.md` + `references/maintenance.md`（CHECKPOINT/VACUUM） |

> 共 22 行（含 EET 三个 DML 变体、EDC 两个模式与 FUZZER crash-variant）。SQLancer 主线 oracle
> 集中在 query-optimization / functions-operators / data-integrity / error-codes 四域，
> GaussDB 在 distributed / storage-engine / oracle-compat / masking 域为高风险增量。

---

## 2. 按 bug 类型选 oracle

五类 bug → 推荐 oracle（按效力排序）。

| Bug 类 | 主力 oracle | 次要 oracle | 说明 |
|--------|-----------|-----------|------|
| **crash**（断言失败/segfault/异常退出/2PC 悬挂/半页写） | FUZZER（crash-variant） | EDC_RADAR、PQS、NoREC、JIR | 随机 SQL 最高产；Ustore undo 回滚路径与分布式 2PC 悬挂在 FUZZER crash-variant 下显式覆盖；优化器/索引路径在特定谓词+数据分布下触发断言 crash |
| **logic**（结果错误/等价破坏） | NoREC、TLP、PQS | EET family、CERT、AGGREGATE/HAVING/DISTINCT/GROUP_BY、JIR、CODDTEST、TX_INFER | 等价类 oracle 全员；按 bug 子类：谓词→NoREC/TLP/SONAR，索引→PQS（含 GLOBAL/LOCAL），聚合→HAVING/AGGREGATE/DISTINCT/GROUP_BY，JOIN→JIR（含分布式 Stream），表达式/DML→EET，约束→CERT，NULL→CODDTEST（含 Oracle 空串），并发→TX_INFER |
| **performance**（计划选择退化/慢查询/分布式落点错） | JIR、NoREC | PQS、query-optimization 相关 | JIR 检测 JOIN 顺序退化与分布式 Stream 重分布代价；NoREC 检测谓词不被简化导致全扫；PQS 检测部分索引/全局索引未被选用 |
| **error-handling**（错误码错漏/异常吞没/Oracle 兼容错误形态） | EDC_RADAR、EDC_DATA | CERT、FUZZER | EDC 双模式覆盖已知+挖掘新 SQLSTATE（PG 派生 + Oracle ORA-xxxxx 形态）；CERT 覆盖约束违反类（235xx）；期望对齐 `equivalence-classes/sqlstate-expectation.md` B/C 类 |
| **security**（权限泄露/隔离异常/RLS 绕过/MASKING 泄露） | TX_INFER | CERT（RLS/MASKING 等价）、FUZZER | TX_INFER 检测隔离级异常（SERIALIZABLE 退化 RR 漏 abort）；RLS 无 WITH CHECK 见 `domains/rls.md`；MASKING 策略组合泄露见 `domains/masking.md`；权限因子 `factors/privilege-role.md` 协同 |

---

## 3. 按高风险域选 oracle

每个高风险域 → 主力 oracle + 协同因子 + 风险评级（括号内为 bug 密度估值，源 v2.7.9 经验 + GaussDB 特性）。
低风险域（datatypes/FTS/物理存储等）默认走 FUZZER + FUCCI 覆盖，不单独列。

| 高风险域 | 风险 | 主力 oracle | 协同 oracle | 关键因子 | 备注 |
|---------|------|-----------|-----------|---------|------|
| **query-optimization** | 25 | NoREC、TLP、PQS、JIR | HAVING/AGGREGATE/DISTINCT/GROUP_BY、SONAR | statement-complexity × data-distribution × data-volume × null-handling × function-volatility | bug 密度最高域；按 bug 子类分流（见 §2 logic 行） |
| **distributed** | 16 | JIR、NoREC、TLP | EET_INSERT_SELECT、AGGREGATE/DISTINCT/GROUP_BY、TX_INFER、FUZZER（crash-variant） | **distribute-strategy** × data-distribution × data-volume × join-shape × null-handling × isolation-level | MR17 分布式等价；REDISTRIBUTE × 跨节点 JOIN 是高危点；2PC 悬挂走 crash-variant |
| **ddl-dml-concurrency** | 16 | EET_UPDATE、EET_DELETE、EET_INSERT_SELECT | TX_INFER、CERT | transaction-state × statement-complexity(DML) × function-volatility × isolation-level × **schema-evolution** | DDL×DML 竞态通过 EET 在事务内的等价变形暴露；ONLINE DDL 残留 online$$ddl$$ 见 `domains/ddl-dml-concurrency.md` |
| **crash-recovery** | 20 | FUZZER（crash-variant） | EDC_RADAR | data-volume × transaction-state × input-validity × concurrency-degree × **storage-engine** × **distribute-strategy** | 无专属等价 oracle；靠随机 SQL + Ustore undo 回滚 + 2PC 悬挂 + doublewrite=off 半页写场景回归 |
| **data-integrity** | — | CERT | EDC_RADAR、EDC_DATA、EET family | input-validity × transaction-state × data-type-category × **oracle-compat-level** | 约束违反 SQLSTATE（235xx）期望对齐 sqlstate B 类；Oracle 空串=NULL 致唯一键差异走 MR18 |
| **indexing** | — | PQS | NoREC、FUZZER | data-distribution × access-method × null-handling × statement-complexity(谓词) × **distribute-strategy** | PQS 是部分索引唯一主力；GLOBAL INDEX 与 LOCAL 不一致见 `domains/indexing.md`；Ustore ubtree 见 `factors/storage-engine.md` |
| **mvcc-concurrency** | — | TX_INFER | EET family、FUZZER | isolation-level × transaction-state × statement-complexity × **distribute-strategy** | 隔离级异常（40001/40P01）期望对齐 sqlstate B 类；SERIALIZABLE 退化 RR 无 SSI 见 `domains/mvcc-concurrency.md` |
| **functions-operators** | — | EET family | CODDTEST、FUZZER | function-volatility × data-type-category × null-handling × type-conversion × **oracle-compat-level** | VOLATILE 函数副作用是 EET 高危点；Oracle 兼容函数与 PG 同名函数语义差异走 MR18 |
| **error-codes** | — | EDC_RADAR、EDC_DATA | CERT、FUZZER | input-validity × data-type-category × transaction-state × **oracle-compat-level** | 对齐 `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`；Oracle ORA-xxxxx 形态单独标注 |
| **storage-engine** | — | FUZZER（crash-variant） | EDC_RADAR、PQS | **storage-engine** × data-volume × transaction-state × access-method | Ustore undo 回滚、ubtree、doublewrite=off 半页写；无等价 oracle，靠 FUZZER + 域 §3 EC |
| **oracle-compat** | — | EET、CERT、CODDTEST | TLP、EDC_DATA | **oracle-compat-level** × function-volatility × null-handling × data-type-category × type-conversion | MR18 Oracle 兼容等价；空串=NULL、PL/SQL 行为差异、隐式转换 |
| **rls** | — | CERT | TX_INFER、FUZZER | privilege-role × null-handling × **oracle-compat-level** | RLS 无 WITH CHECK（写入不拦截，与 PG 不同）见 `domains/rls.md` §3 |
| **masking** | — | FUZZER | CERT、EDC_DATA | privilege-role × data-type-category × **oracle-compat-level** | MASKING 策略组合泄露见 `domains/masking.md`；无专属等价 oracle |

---

## 4. 危险组合（Oracle × 因子组合的高危搭配）

按"该搭配历史/理论上最易触发 false-positive 或漏报"排序。前 5 条为 GaussDB 特有高危搭配。

| # | Oracle × 因子组合 | 风险机制 | 期望 EC / 护栏 |
|---|------------------|---------|---------------|
| 1 | **JIR × 分布式 REDISTRIBUTE × 跨节点 JOIN × data-volume** | Stream 重分布 bug：跨节点 JOIN 行数/排序与本地不一致，重分布键选错致数据落点错 | distributed §3 跨节点 JOIN EC；MR17；强制 NULL/重复重分布键数据 |
| 2 | **FUZZER（crash-variant） × Ustore × ubtree × transaction-state** | Ustore undo 回滚路径与 ubtree 索引在崩溃恢复下数据不一致/回滚错 | crash-recovery §3 undo 完整性 EC；storage-engine §3 Ustore EC |
| 3 | **EET × Oracle 兼容函数 × oracle-compat-level** | Oracle 兼容函数（如 `NVL`/`DECODE`/`TO_DATE`）与 PG 同名函数语义差异，等价变形后结果发散 | functions-operators §3；MR18；EC 必须标注 oracle-compat-level 两态 |
| 4 | **FUZZER（crash-variant） × 分布式 2PC × transaction-state** | 分布式 2PC 悬挂事务：PREPARE 后节点故障致事务残留，崩溃恢复后悬挂 | crash-recovery §3 2PC 完整性 EC；distributed §3 分布式事务 EC |
| 5 | **CERT × RLS + MASKING 叠加 × privilege-role** | RLS（行级）+ MASKING（列级）策略叠加时互相干扰，泄露行/列；RLS 无 WITH CHECK 致写入不拦截 | rls §3 RLS EC；masking §3 MASKING EC；EC 标注策略叠加两态 |
| 6 | **NoREC × LEFT JOIN 谓词下推 × null-handling** | 右表 NULL 行在谓词下推后被错误过滤/保留，行数与原查询不等 | query-optimization §3 JOIN×NULL EC；构造 LEFT JOIN 时强制 NULL 右表数据 |
| 7 | **PQS × 部分索引谓词蕴含 × null-handling** | 部分索引 `WHERE col IS NULL` 与查询谓词的 NULL 三值蕴含判定错，漏匹配/误匹配 | indexing §3 部分索引 EC；IS NULL 谓词单列 EC |
| 8 | **PQS × GLOBAL INDEX × distribute-strategy** | GLOBAL INDEX 与 LOCAL INDEX 在分布式表上结果不一致，跨节点查询走错索引 | indexing §3 GLOBAL/LOCAL EC；MR17；distributed §3 |
| 9 | **EET × VOLATILE 函数 × transaction-state** | VOLATILE 函数副作用不可重放，等价变形后结果发散（如 `random()`/`nextval()`） | functions-operators §3；EC 必须标 STABLE 以上才进 EET |
| 10 | **TLP × NULL × OR 谓词三拆 × oracle-compat-level** | OR 拆分后 NULL 三值逻辑导致三份并集 ≠ 原集；Oracle 空串=NULL 放大差异 | null-handling 等价类；CODDTEST 交叉验证；MR18 |
| 11 | **CERT × DEFERRABLE 约束 × transaction-state** | 延迟约束在事务内不立即报错，等价变形误判通过；提交时才 23505/23502 | data-integrity §3；EC 必须区分 IMMEDIATE/DEFERRED 两态 |
| 12 | **CERT × Oracle 空串=NULL × 唯一键 × oracle-compat-level** | Oracle 兼容模式下空串视为 NULL，致唯一键约束行为与 PG 语义不一致 | data-integrity §3 唯一键 EC；MR18；EC 标注 oracle-compat-level 两态 |
| 13 | **JIR × LEFT/RIGHT JOIN × null-handling** | JOIN 重排后连接谓词 NULL 匹配语义改变，行数膨胀/收缩 | query-optimization §3 JOIN EC；强制 NULL 连接键数据 |
| 14 | **CODDTEST × NOT IN × NULL 子查询 × oracle-compat-level** | `x NOT IN (SELECT ...)` 含 NULL 时整体返回 NULL/空；Oracle 空串放大 | null-handling 等价类；NOT IN 单列 EC；MR18 |
| 15 | **TX_INFER × SERIALIZABLE × 并发写 × distribute-strategy** | GaussDB SERIALIZABLE 退化 RR（无 SSI），序列化异常漏报；分布式场景放大 | mvcc-concurrency §3；EC 期望 40001/40P01 |
| 16 | **HAVING/AGGREGATE × 空集 × NULL × data-distribution × distribute-strategy** | 空分组/全 NULL 组的 COUNT/SUM 返回 NULL vs 0 不一致；分布式聚合落点错 | query-optimization §3 聚合 EC；MR17；空集 EC 必含 |
| 17 | **EDC × input-validity 边界 × data-type-category × oracle-compat-level** | 数值溢出/时间越界/编码越界的 SQLSTATE 漏报或错码；Oracle ORA-xxxxx 形态 | sqlstate-expectation B/C 类；边界值表对齐 `domains/datatypes.md` §4 |
| 18 | **FUZZER（crash-variant） × doublewrite=off × 半页写 × crash-recovery** | doublewrite=off 时崩溃致半页写，恢复后数据页撕裂 | crash-recovery §3 半页写 EC；storage-engine §3 |
| 19 | **FUZZER（crash-variant） × 大表 VACUUM 截断 × ONLINE DDL × ddl-dml-concurrency** | ONLINE DDL 残留 online$$ddl$$ 中间表 + 大表 VACUUM 截断并发崩溃窗口 | ddl-dml-concurrency §3 ONLINE DDL EC；crash-recovery §3 |
| 20 | **EET_INSERT_SELECT × 分布式 INSERT × distribute-strategy** | 分布式 INSERT...SELECT 重分布键 NULL 致数据落点错，结果与单节点不一致 | functions-operators §3 DML EC；MR17；distributed §3 |

---

## 5. 设计说明

1. **矩阵定位**：本表是"知识库 → 执行设计"的桥。L1 域文件给语义/因子/EC，
   本表给"哪个 oracle 用哪些因子组合打哪类 bug"。测试生成时先查本表选 oracle+因子，
   再回 `domains/` §3 取 EC 代表值与期望 SQLSTATE。
2. **oracle 覆盖面**：22 行覆盖 SQLancer 主线 ~20 oracle。NoREC/PQS/TLP/JIR/SONAR
   打 query-optimization（含分布式 Stream）；EET family 打 functions-operators×DML（含 Oracle 兼容差异）；
   CERT 打 data-integrity（含 Oracle 空串）；CODDTEST 打 null-handling（含 Oracle 空串）；
   EDC 双模式打 error-codes（含 ORA-xxxxx）；TX_INFER 打 mvcc-concurrency（含 SERIALIZABLE 退化）；
   HAVING/AGGREGATE/DISTINCT/GROUP_BY 打聚合优化（含分布式聚合）；FUCCI/FUZZER 全域兜底；
   FUZZER（crash-variant）显式覆盖 Ustore undo / 2PC 悬挂 / 半页写。
3. **EC 对齐**：所有"推荐 EC"列指向 `domains/<area>.md §3` 或
   `equivalence-classes/sqlstate-expectation.md`（A 容忍/B 关注点/C 工具层）。
   GaussDB error 多为 PG 派生，Oracle 兼容错误（ORA-xxxxx 形态）单独标注归类。
   MR17（分布式等价）/MR18（Oracle 兼容等价）为 GaussDB 特有元变关系。
4. **危险组合的用法**：§4 是 pairwise 之外的深度全 EC 重点。前 5 条为 GaussDB 特有高危搭配
   （分布式 REDISTRIBUTE / Ustore undo / Oracle 函数差异 / 2PC 悬挂 / RLS+MASKING 叠加），
   每条应在 `scenario-generation-guide.md` 的"深度全 EC"路径下生成专属用例，覆盖因子全水平。
5. **GaussDB provider 走 PG 路径**：sqlancer 中 GaussDB provider 复用 PG 系生成器与 oracle 框架，
   oracle 同构；GaussDB 特有因子/域（加粗标注）在生成器侧作为约束/变异维度叠加，
   非替换 PG 通用因子。RLS 走 CERT/privilege-role 协同（见 `domains/rls.md`），
   MASKING 走 FUZZER/CERT 协同（见 `domains/masking.md`）。
6. **不修改其他文件**：本文件为纯增量；后续若新增 oracle 或域，按本表列结构追加行即可。

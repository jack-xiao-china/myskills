# 已知 Bug 案例库（Known Bug Cases）

> 权威源：PostgreSQL 18.3 官方文档 Appendix E.1/E.2/E.3（Release 18.3/18.2/18.1 的 Changes 小节，
> PDF `D:\Jack.Xiao\dbtools\docs\postgresql-18.3-doc-A4.pdf`，E.1.2 / E.2.2 / E.3.2）。
> 互补源：sqlancer v2.7.9 真实根因（见 `domains/rls.md` §3.1、`domains/crash-recovery.md` §3）。
> 形态：`bug ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法`。
> 维护节奏：每轮 sqlancer 运行发现的新 bug 追加；从 PG commit log 定期提取（见 §3）。

## 1. 目的

本案例库收录 PostgreSQL 18.x 在各域已确认的真实 bug，服务于三件事：

- **(a) 验证 oracle 有效性**——每个 bug 标注关联 oracle（NoREC/TLP/PQS/AGGREGATE/CERT/FUZZER），
  证明该 oracle 在该 bug 的触发场景下能（或不能）检出差异，从而评估 oracle 对真实缺陷的覆盖力。
  若某 bug 无关联 oracle，则标 `—`，提示该缺陷超出当前 oracle 覆盖面，是 oracle/生成器扩展的候选点。
- **(b) 为 mutation testing 提供变异源**——每个 bug 提取"变异模式"（如谓词下推、nulling-join 计算、
  rowmark 剪枝），注入测试集中计算 kill rate（见 §4）。
- **(c) 为新域/新因子必要性提供证据**——当某域出现多个无 oracle 覆盖的 bug（如崩溃恢复域多为 FUZZER/—），
  即为该域需引入专用因子/等价类的直接证据。

> 与 sqlancer v2.7.9 真实根因互补：v2.7.9 根因（如 `rls.md` §3.1 的 FORCE RLS 假阳性）是
> "sqlancer 自身生成器/校验逻辑缺陷"；本案例库是"被测系统（PG）的真实缺陷"。两者共同构成
> 测试知识库的完整证据链。

## 2. 案例表

> 列说明：
> - **关联域**：见 `domains/` 下对应文件（`crash-recovery.md`、`rls.md`、`indexing.md` 等）。
> - **关联 oracle**：NoREC（非确定性等价）/ TLP（三值逻辑分区）/ PQS（部分索引查询）/ AGGREGATE（聚合等价）/ CERT（证书/约束校验）/ FUZZER（崩溃/损坏输入）。
> - **关联 MR/EC**：metamorphic relation / equivalence class 编号（见各域文件等价类表）。
> - **检测方法**：该 bug 在 sqlancer 框架内可被何种手段触发/观测。

### 2.1 查询优化器域（query-optimization）

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-001 | LATERAL UNION ALL 子查询的"潜在可空 outer join"集合计算错误，误判 NOT NULL 检查不必要，导致错误查询输出（Richard Guo） | 18.3 / E.1.2 | query-optimization | NoREC/TLP | MR3（等价变形违反） | 结果集对比：含 LATERAL UNION ALL + outer join 的查询与等价变形结果不一致 |
| BUG-002 | CTE 引用不应决定聚合语义层级；撤销两版前改动，改为对 sub-select 引用低于语义层级的 CTE 报错（Tom Lane） | 18.2 / E.2.2 | query-optimization | TLP | MR10 | 聚合+CTE 查询在 18.2 前后行为差异；含 sub-select 引用 CTE 的聚合查询报错/结果错 |
| BUG-003 | 含重复 window function calls 的查询致 planner 失败，报 "WindowFunc with winref N assigned to WindowAgg with winref M"（Meng Zhang, David Rowley） | 18.2 / E.2.2 | query-optimization | — | — | 规划器报错；去重 window call 后恢复正常 |
| BUG-004 | set-returning functions + grouping sets 致 planner 错误，ProjectSet 节点未识别 grouping 表达式已由输入计划计算，报 "variable not found in subplan target list"（Richard Guo） | 18.2 / E.2.2 | query-optimization | AGGREGATE | MR9（聚合等价） | SRF + GROUPING SETS 查询规划失败/低效计划 |
| BUG-005 | 子查询 grouping clause 含 volatile 或 set-returning function 时，规划器误将外层谓词下推，导致 volatile 函数多次求值或 SRF 被引入 WHERE/HAVING（Richard Guo） | 18.2 / E.2.2 | query-optimization | NoREC | MR3+MR12 | 多次求值致结果差异；谓词下推前后结果对比 |

### 2.2 崩溃恢复域（crash-recovery）

> 完整等价类见 `domains/crash-recovery.md` §3。本表仅列 bug 与等价类编号的映射。

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-006 | replay 旧小版本生成的 multixid truncation WAL 失败，报 "could not access status of transaction"；典型为 18.3 standby 消费 18.2 primary 的 WAL（Heikki Linnakangas） | 18.3 / E.1.2 | crash-recovery | FUZZER | EC1（跨小版本 multixid truncation replay） | 跨版本 standby→primary WAL replay；crash recovery 后启动 |
| BUG-007 | unlogged BRIN 索引的罕用代码路径误发 WAL，crash recovery replay 时报 "file already exists"（Kirill Reshke） | 18.2 / E.2.2 | crash-recovery | FUZZER | EC2（unlogged BRIN 误发 WAL） | 对 unlogged BRIN 走罕用路径 + crash recovery |
| BUG-008 | 非关系 rangetable 条目（如子查询）的 rowmark 被误剪枝，并发 UPDATE 触发 EvalPlanQual recheck 时结果错误（Dean Rasheed） | 18.2 / E.2.2 | crash-recovery / concurrent-write-conflict | — | EC5（rowmark 误剪枝） | 并发 UPDATE + 子查询 + EPQ recheck 结果对比 |
| BUG-009 | async I/O 代码存在竞争，异步 I/O 操作的结果码在 fetch 前被覆盖（Andres Freund） | 18.2 / E.2.2 | crash-recovery | FUZZER | EC8（AIO 结果码竞争） | 走 AIO 的顺序扫描/VACUUM 结果错乱或 crash |
| BUG-010 | 重初始化 parallel execution context 时内存上下文使用错误，附属数据结构生命周期短于并行上下文，致 crash；核心路径不可达，扩展可触发（Jakub Wartak, Jeevan Chalke） | 18.2 / E.2.2 | crash-recovery | FUZZER | EC10（并行上下文重初始化错位） | 扩展触发重复初始化并行上下文 |

### 2.3 数据完整性域（data-integrity）

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-011 | NOT NULL 自动命名与同 CREATE TABLE 内用户约束撞名；PG18 起 NOT NULL 约束有完整 pg_constraint 条目需命名（Laurenz Albe） | 18.3 / E.1.2 | data-integrity | CERT | — | 约束创建；同表内用户约束 + 隐式 NOT NULL 撞名 |
| BUG-012 | 生成列禁作分区键——此前检查漏掉 whole-row 引用等隐式列引用场景（Jian He, Ashutosh Bapat） | 18.1 / E.3.2 | data-integrity / partitioning | — | — | DDL 报错；whole-row 引用含生成列的分区键 |

### 2.4 DDL×DML 并发域（ddl-dml-concurrency）

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-013 | 分区目标表的全部子分区被 prune 后，UPDATE/DELETE 报 "could not find junk ctid column"，尽管无需操作（Amit Langrote） | 18.2 / E.2.2 | ddl-dml-concurrency | — | — | UPDATE/DELETE 全 prune 的分区目标表 |
| BUG-014 | 含 MERGE 的 data-modifying CTE 查询中，语句级 AFTER 触发器的 transition table 漏掉 MERGE 影响的行，仅含其他 DML 影响行（Dean Rasheed） | 18.2 / E.2.2 | ddl-dml-concurrency | — | — | MERGE + 另一 DML 在同 CTE + 触发器 transition table 内容校验 |

### 2.5 RLS 域（rls）

> 完整根因见 `domains/rls.md` §3.1。

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-015 | sqlancer v2.7.9 生成 `ALTER TABLE ... FORCE ROW LEVEL SECURITY` 但不生成 CREATE POLICY → "FORCE + 0 policy + owner" → default-deny，owner 写入报 42501，被误判为 oracle 假阳性（生成器侧缺陷，非 PG bug） | sqlancer v2.7.9 | rls | — | rls §3.1 EC3 | 生成器侧禁用 `FORCE_ROW_LEVEL_SECURITY` 动作；`PostgresAlterTableGenerator.isActionSupported` 返回 false |

### 2.6 索引域（indexing）

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-016 | 并行 GIN 索引构建用错排序函数——用了列数据类型 btree opclass 的默认排序操作符，而非 GIN opclass 指定的排序函数；无 btree opclass 则失败，不一致则产生 invalid 索引（Tomas Vondra） | 18.2 / E.2.2 | indexing | — | — | 并行 GIN build 后索引有效性校验（`amcheck`/查询结果） |
| BUG-017 | partial hash index 的谓词蕴含 WHERE 子句时，规划器误丢弃 WHERE 子句，导致无法创建索引扫描计划（hash 索引要求 leading key 上有 WHERE）（Tom Lane） | 18.2 / E.2.2 | indexing | PQS | MR4（索引选择等价） | 索引选择：partial hash index 谓词蕴含 WHERE 时是否走索引扫描 |

### 2.7 FTS / locale / 文本编码域（full-text-search / locale-encoding / datatypes）

| ID | 描述 | PG 版本/commit | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-018 | pg_trgm 在某些 locale 下 lower-casing 字符串产生更多字符（非字节），致 buffer overrun（CVE-2026-2007）；18.3 补全 `generate_trgm_only` 未返回扩展后 bounds 指针的遗漏，致 `strict_word_similarity()` 错误输出或 crash（Heikki Linnakangas / Zsolt Parragi） | 18.2 / E.2.2 + 18.3 / E.1.2 | full-text-search / locale-encoding | FUZZER | EC14（pg_trgm lower-casing overrun） | ICU locale + 单字节编码下 `strict_word_similarity`；损坏/边界 trigram 输入 |
| BUG-019 | substring() 应用于 toasted 数据时误报 invalid encoding；系 CVE-2026-2006 修复过激，对合法的不完整字符边界误报错（Noah Misch） | 18.3 / E.1.2 | datatypes / text-encoding | — | — | 对 toasted 列调用 substring()；多字节编码边界输入 |

> **注**：CVE-2026-2006 的原始修复在 18.2 / E.2.2（Thomas Munro, Noah Misch），修复多字节字符长度校验不足致 buffer overrun；
> BUG-019 是该修复过激的 18.3 跟进。两版历史互补，案例库均收录。

## 3. 案例维护

- **追加触发**：每轮 sqlancer 运行若发现新 bug（含崩溃、错误结果、规划器失败），追加一条案例，
  补全关联域/oracle/MR/EC 与检测方法列；无法归类的 bug 单列"待归类"小节。
- **定期提取**：从 PG commit log（git posterior / `git log --oneline REL_18_3..REL_18_STABLE`）
  定期提取已合入但未随小版本发布的修复，标注 `pending-release`。
- **去重**：同一根因跨小版本的多次修复（如 BUG-018 的 18.2+18.3、BUG-019 的 CVE 两段历史）
  合并为一条，在"PG 版本/commit"列标注多版本。
- **oracle 覆盖审计**：定期统计 `关联 oracle = —` 的案例比例；比例上升即提示当前 oracle 覆盖面不足，
  需扩展（新增 oracle 或新增生成器规则）。

## 4. 与 mutation score 的关系

案例库即 mutation testing 的**变异源**——每个 bug 对应一种"规划器/执行器可能犯的错误模式"：

- 从每个 bug 提取**变异模式**（如 BUG-001 的 nulling-outer-join 计算、BUG-005 的谓词下推、
  BUG-008 的 rowmark 剪枝、BUG-017 的索引谓词蕴含丢弃）。
- 将变异模式注入测试集（如对查询等价变形的中间表达式施加该错误变换），生成**变异体**。
- 用现有测试集（sqlancer 各 oracle 的等价校验用例）跑变异体，计算 **kill rate**：
  - 被 oracle 检出结果差异 → killed（oracle 有效）。
  - 未被检出 → survived（oracle 对该缺陷盲区，需扩展）。
- **目标**：kill rate ≥ 阈值的 bug 模式视为"已覆盖"；survived 的模式回填到 §2 的 `关联 oracle` 列
  标注 `survived`，并驱动新因子/等价类立项（联动 §3 的 oracle 覆盖审计）。

> 因此 §2 案例表既是"已知缺陷台账"，也是 mutation testing 的变异源种子库——
> 案例越多，变异体覆盖的错误模式越广，mutation score 对 oracle 有效性的评估越可信。

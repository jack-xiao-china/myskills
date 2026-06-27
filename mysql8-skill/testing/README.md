# MySQL 测试设计知识库（testing/）

> 本目录是 `mysql8-skill` 的**测试设计层**，区别于 `references/`（命令语法层）。
> `references/` 回答"怎么写合法 SQL"；`testing/` 回答"测什么、怎么构造等价类与
> 组合、版本回归重点"。依据：MySQL 8.4 Reference Manual
> （`https://dev.mysql.com/doc/refman/8.4/en/`）。

## 调用入口：场景生成指南

设计/生成测试用例时，先读 [scenario-generation-guide.md](scenario-generation-guide.md)：
它桥接 `references/`（语法层）与 `testing/`（测试层），给出
**语法因子 × 语义因子 × 等价类** 的组合方法论（广度 pairwise + 深度全 EC）、
正确性保证护栏（语法/语义/一致性）、端到端示例与调用清单。

## 四层模型

| 层 | 载体 | 内容 |
|----|------|------|
| L1 特性域 | `domains/<area>.md` | 特性语义 + 因子 + 等价类 + 边界 + 组合 + 版本delta + 关联命令（一文件闭合） |
| L2 因子 | 域文件内"测试因子"表 | 每特性分解为可正交组合的输入维度 |
| L3 等价类 | 域文件内"等价类与期望行为"表 | 每因子输入域划分 + 代表值 + 期望行为/双轨错误码 |
| L4 版本delta | `version-delta/mysql<N>-changelog.md` | 特性-版本-变更类型-测试重点 |

> v2 约定（跨域复用已启用）：在 ≥2 个域反复出现的因子抽到 `factors/` 独立维护，
> 跨域等价类分类抽到 `equivalence-classes/`。域文件 §2 引用共用因子，§3 期望错误码
> 按 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类对齐（双轨：SQLSTATE
> + MySQL error number）。

## 域文件模板

```markdown
# {特性域}（官方章节：Ch N）

## 1. 特性语义
## 2. 测试因子            （因子表：因子 | 取值域 | 来源；共用因子指向 factors/）
## 3. 等价类与期望行为     （因子 | 等价类 | 代表值 | 期望行为/双轨错误码）
## 4. 边界值
## 5. 组合覆盖建议         （pairwise 重点 / 危险组合 / 正交表）
## 6. 版本 delta           （版本 | 变更类型 | 测试重点）
## 7. 关联命令             （反查 references/ 命令文件）
```

## 已建特性域（18 行为域 + 1 索引：6 MySQL 特有 + 8 通用行为 + 3 通用补建 + catalog-views + connection-lifecycle）

| 域 | 文件 | 官方章节 | 种子来源 |
|----|------|---------|---------|
| 数据类型 | `domains/datatypes.md` | Ch 11 | — |
| **存储引擎** | `domains/storage-engine.md` | Ch 9（InnoDB）、Ch 10（Alternative） | InnoDB/MyISAM/HEAP/TEMPORARY |
| **InnoDB 锁** | `domains/innodb-locking.md` | Ch 9（InnoDB Locking） | 记录锁/间隙锁/Next-Key/IS/IX |
| **字符集与排序规则** | `domains/charset-collation.md` | Ch 17 | utf8mb4/utf8mb3/utf16/32 + collation 强弱 |
| **二进制日志与复制** | `domains/binlog-replication.md` | Ch 8（Replication）、Ch 5.4（Binary Log） | STATEMENT/ROW/MIXED × 主从 |
| **JSON** | `domains/json.md` | Ch 11.5（JSON Type）、Ch 12.18（JSON Functions） | JSON_VALUE/JSON_ARRAYAGG/部分索引 |
| **权限** | `domains/privilege.md` | Ch 6（Security）、Ch 17（Account Mgmt） | MySQL 无 RLS，层级 GRANT/REVOKE |
| 并发控制/MVCC（索引） | `domains/mvcc-concurrency.md` | Ch 9（InnoDB MVCC） | RR 默认/RC/Serializable，无 SSI；锁与死锁见 innodb-locking |
| 索引行为 | `domains/indexing.md` | Ch 10.3（Indexes）、Ch 9（InnoDB Indexes） | BTREE/HASH/FTS/SPATIAL |
| **查询优化器变换** | `domains/query-optimization.md` | Ch 10（Optimization）、Ch 9.4 | NoREC/TLP/JIR/optimizer trace |
| **崩溃恢复** | `domains/crash-recovery.md` | Ch 9（InnoDB Recovery）、Ch 5.4（Binlog XA） | redo/undo/binlog crash-safe |
| **DDL×DML 并发** | `domains/ddl-dml-concurrency.md` | Ch 15（Online DDL） | INSTANT/INPLACE/COPY × DML 阻塞 |
| **数据完整性** | `domains/data-integrity.md` | Ch 15.1（Constraints） | PK/UK/FK/CHECK/NOT NULL |
| 函数与操作符 | `domains/functions-operators.md` | Ch 14（Functions & Operators） | 确定性/会话态/类型推导 |
| 类型转换 | `domains/type-conversion.md` | Ch 14.2（Type Conversion） | 隐式 CAST/字符集校对转换 |
| 分区 | `domains/partitioning.md` | Ch 26（Partitioning） | RANGE/LIST/HASH/KEY × 裁剪 |
| 复合语句 | `domains/compound-statements.md` | Ch 27（Stored Programs） | SP/触发器/事件/DECLARE HANDLER |
| **系统目录与视图** | `domains/catalog-views.md` | Ch 28（Information Schema）、Ch 29（Performance Schema） | I_S/P_S 视图 + SHOW |
| **连接生命周期** | `domains/connection-lifecycle.md` | Ch 7（Server Admin）、Ch 6.2（Connection） | session 状态/wait_timeout/连接池 |

> 6 个 MySQL 特有域覆盖 InnoDB 存储引擎锁、字符集校对、binlog 复制、JSON、权限层级。
> 后 4 域为风险驱动补建（查询优化/崩溃恢复/DDL×DML 并发/数据完整性），覆盖业界高风险 bug 面。
> mvcc 域不再拆 3 子域（原 transaction-isolation/locking-deadlock/concurrent-write-conflict 已合并回 `mvcc-concurrency.md` 索引域 + `innodb-locking.md`）；MySQL 无 SSI，隔离级因子去 SSI 分支。
> MySQL 无 RLS，原 pg183 `rls.md` 域不迁移；以 `privilege.md` 替代（账户/对象/列级权限）。

## 跨切层错误码（非特性域，见 equivalence-classes）

MySQL 错误码总表已收录在 `equivalence-classes/sqlstate-expectation.md`（双轨：SQLSTATE + MySQL error number，按域/场景分类，A/B/C 归类）。无需独立 cross-cutting 目录。

> MySQL 错误码双轨制：SQLSTATE（5 字符，SQL 标准，如 `23000` 唯一键冲突）
> 与 MySQL error number（整数，如 `1062` Duplicate entry）。
> sqlancer 容忍集需同时登记两套；部分错误仅 MySQL error number 有语义，无标准 SQLSTATE。

## 共用因子库（factors/，25 个跨域因子 = pg183 21 复用 + 4 MySQL 特有）

| 因子 | 文件 | 引用域 |
|------|------|--------|
| 数据类型类别 | `factors/data-type-category.md` | datatypes/type-conversion/indexing/storage-engine/functions |
| 函数稳定性 | `factors/function-volatility.md` | functions/indexing/type-conversion（MySQL DETERMINISTIC/READS SQL DATA） |
| 并行安全 | `factors/parallel-safety.md` | functions/query-optimization（MySQL 8.0+ 并行查询，无 PARALLEL 标记） |
| 访问方法 | `factors/access-method.md` | indexing/partitioning（MySQL 索引访问/存储引擎选择） |
| NULL 处理 | `factors/null-handling.md` | datatypes/type-conversion/functions/indexing/partitioning |
| locale/编码 | `factors/locale-encoding.md` | charset-collation/datatypes/error-codes |
| 权限角色 | `factors/privilege-role.md` | privilege/binlog-replication/functions/error-codes（MySQL 权限层级：全局/DB/表/列/例程） |
| 隔离级 | `factors/isolation-level.md` | mvcc/binlog-replication（RR/RC/Serializable，**无 SSI 分支**） |
| 数据量/规模 | `factors/data-volume.md` | indexing/query-optimization/storage-engine/partitioning |
| 基数/分布 | `factors/data-distribution.md` | query-optimization/indexing（直方图/ANALYZE TABLE） |
| 语句复杂度 | `factors/statement-complexity.md` | query-optimization/type-conversion |
| 事务状态 | `factors/transaction-state.md` | mvcc/data-integrity/ddl-dml-concurrency/error-codes |
| 输入合法性 | `factors/input-validity.md` | datatypes/type-conversion/error-codes/data-integrity |
| 数值精度/标度 | `factors/numeric-precision.md` | datatypes/type-conversion/data-integrity/indexing |
| 文本编码/字符集 | `factors/text-encoding.md` | datatypes/charset-collation/storage-engine/json |
| 时间/时区 | `factors/timestamp-timezone.md` | datatypes/type-conversion/binlog-replication/charset-collation |
| 锁模式 | `factors/lock-mode.md` | innodb-locking/ddl-dml-concurrency/mvcc |
| 谓词形态 | `factors/predicate-shape.md` | query-optimization/indexing/null-handling/data-integrity |
| JOIN 形态 | `factors/join-shape.md` | query-optimization/type-conversion/partitioning |
| 并发度 | `factors/concurrency-degree.md` | innodb-locking/mvcc |
| Schema 演进 | `factors/schema-evolution.md` | ddl-dml-concurrency/data-integrity/catalog-views/binlog-replication |
| **存储引擎** | `factors/storage-engine.md` | storage-engine/indexing/mvcc/crash-recovery/binlog-replication（InnoDB/MyISAM/MEMORY/TEMPORARY） |
| **binlog 格式** | `factors/binlog-format.md` | binlog-replication/crash-recovery/charset-collation（STATEMENT/ROW/MIXED） |
| **字符集校对** | `factors/charset-collation.md` | charset-collation/datatypes/functions/json/type-conversion |
| **索引类型** | `factors/index-type.md` | indexing/query-optimization/charset-collation（BTREE/HASH/FULLTEXT/SPATIAL/RTREE） |

## 共用等价类（equivalence-classes/）

| 等价类 | 文件 | 用途 |
|--------|------|------|
| 双轨错误码预期分类（A 容忍 / B 关注点 / C 工具层） | `equivalence-classes/sqlstate-expectation.md` | 输出驱动：所有域 §3 期望错误码按此归类，双轨（SQLSTATE + MySQL error number），sqlancer 容忍集总线 |
| **元变关系（MR1–MR18，含 MySQL 特有 MR17 storage-engine / MR18 charset）** | `equivalence-classes/metamorphic-relations.md` | 行为驱动：源/衍生查询等价关系，NoREC/TLP/HAVING/AGGREGATE/DISTINCT/GROUP_BY/CERT 的底层方法论 |

> 双轨错误码归类（A/B/C）：
> - A（容忍，工具层吞掉）：如 `40001`/1213 死锁、`40001`/1205 锁等待超时、`HY000`/1317 查询中断。
> - B（关注点，假阳性热点）：如 `23000`/1062 唯一键、`23000`/1452 FK、`42000`/1064 语法、`22001`/1406 数据过长。
> - C（工具层，不应触发）：如 `HY000`/2013 连接丢失、`08S01`/1153 网络错误。

## 执行设计桥梁

| 文件 | 用途 |
|------|------|
| `oracle-mapping.md` | oracle×域×因子×EC 映射矩阵 + 按 bug 类型/域选 oracle + 危险组合 |
| `scenario-generation-guide.md` | 语法×因子×等价类组合方法论（广度 pairwise + 深度全 EC）+ 正确性护栏 |
| `ec-generation-strategy.md` | EC→生成器采样策略（边界±1/加权/错误定向/特殊值/MR配对），桥接 sqlancer 生成器 |
| `coverage-measurement.md` | 覆盖率实测（因子广度/EC深度/危险组合/MR覆盖）+ 反馈闭环 |
| `known-bugs.md` | 已知 bug 清单（sqlancer / MySQL upstream），标注域×因子×oracle，回归种子库 |

## 版本 delta

| 版本 | 文件 | 来源 |
|------|------|------|
| MySQL 8.0–8.4 | `version-delta/mysql84-changelog.md` | MySQL 8.4 Release Notes（`https://dev.mysql.com/doc/relnotes/mysql/8.4/en/`） |

> delta 涵盖 8.0 → 8.1 → 8.2 → 8.3 → 8.4 累积变更，重点：
> 8.4 INSTANT ADD COLUMN 重构、`EXPLAIN INTO`、并行查询扩展、
> `EXPLAIN FORMAT=JSON` 字段变化、`SET PERSIST` 行为修正、
> 权限层级细化、binlog 默认 ROW 行为、utf8mb3→utf8mb4 收敛。

## 覆盖度自检（对照评审报告验收标准）

1. ✅ 18 行为域 + 1 索引 + 1 delta，任意特性可在 `domains/` 定位三件套（因子/等价类/版本）。
2. ✅ 关键域因子数达工程下限（索引、InnoDB 锁、字符集校对、binlog 复制、MVCC）。
3. ✅ 等价类有代表值 + 期望行为/双轨错误码（SQLSTATE + MySQL error number）。
4. ✅ MySQL 8.4 Release Notes 新增/行为变更项映射到测试重点（见 version-delta）。
5. ✅ 与 sqlancer 反查路径已登记（InnoDB 锁、字符集校对、JSON、binlog、权限、MVCC）。
6. ✅ `references/`（命令语法）未回归，`testing/` 为纯增量。
7. ✅ MySQL 与 pg183 差异点已标注：无 RLS（以 privilege 替代）、无 SSI、错误码双轨、存储引擎/binlog/字符集/JSON 为特有域。

## 与 sqlancer 的联动

- 等价类"期望双轨错误码"列 ↔ `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`（容忍集总线）。
- MySQL error number 双轨 ↔ sqlancer MySQL provider 需同时登记 SQLSTATE 与 MySQL error number（如 `23000`/1062、`40001`/1213）。
- InnoDB 锁/死锁等价类 ↔ EET/TLP oracle 的并发等价变形语义（死锁 1213 为容忍集）。
- MySQL oracle 清单（`oracle-mapping.md` 反查入口）：
  - **NoREC**：优化器变换（predicate/JOIN/聚合下推），对应 `domains/query-optimization.md`。
  - **TLP**（Ternary Logic Partitioning）：WHERE 谓词三分等价，对应 `factors/predicate-shape.md` + `domains/query-optimization.md`。
  - **HAVING**：聚合后过滤等价，对应 `domains/functions-operators.md`（聚合函数）。
  - **AGGREGATE**：SUM/COUNT/AVG 等价变换，对应 `domains/data-integrity.md`（NULL 语义）。
  - **DISTINCT**：去重等价，对应 `factors/null-handling.md`。
  - **GROUP_BY**：分组等价，对应 `domains/functions-operators.md` + `factors/data-distribution.md`。
  - **CERT**：约束等价回归（PK/UK/FK/CHECK），对应 `domains/data-integrity.md`。
- 字符集校对等价类 ↔ 字符串比较变形（utf8mb4_bin vs utf8mb4_0900_ai_ci）影响 DISTINCT/GROUP_BY/HAVING oracle 的等价性判定。

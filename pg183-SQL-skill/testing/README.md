# PostgreSQL 测试设计知识库（testing/）

> 本目录是 `pg183-SQL-skill` 的**测试设计层**，区别于 `references/`（命令语法层）。
> `references/` 回答"怎么写合法 SQL"；`testing/` 回答"测什么、怎么构造等价类与
> 组合、版本回归重点"。依据：`D:\Jack.Xiao\dbtools\docs\postgresql-18.3-doc-A4.pdf`。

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
| L3 等价类 | 域文件内"等价类与期望行为"表 | 每因子输入域划分 + 代表值 + 期望行为/SQLSTATE |
| L4 版本delta | `version-delta/pg<N>-changelog.md` | 特性-版本-变更类型-测试重点 |

> v2 约定（跨域复用已启用）：在 ≥2 个域反复出现的因子抽到 `factors/` 独立维护，
> 跨域等价类分类抽到 `equivalence-classes/`。域文件 §2 引用共用因子，§3 期望 SQLSTATE
> 按 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类对齐。

## 域文件模板

```markdown
# {特性域}（官方章节：Ch N）

## 1. 特性语义
## 2. 测试因子            （因子表：因子 | 取值域 | 来源）
## 3. 等价类与期望行为     （因子 | 等价类 | 代表值 | 期望行为/SQLSTATE）
## 4. 边界值
## 5. 组合覆盖建议         （pairwise 重点 / 危险组合 / 正交表）
## 6. 版本 delta           （版本 | 变更类型 | 测试重点）
## 7. 关联命令             （反查 references/ 命令文件）
```

## 已建特性域（21 行为域 + 1 索引：13 文档驱动 + 4 风险驱动 + 3 mvcc 拆分 + catalog-views + connection-lifecycle）

| 域 | 文件 | 官方章节 | 种子来源 |
|----|------|---------|---------|
| 数据类型 | `domains/datatypes.md` | Ch 8 | — |
| 并发控制/MVCC（索引） | `domains/mvcc-concurrency.md` | Ch 13 | 拆为下 3 域 |
| · 事务隔离/可见性 | `domains/transaction-isolation.md` | Ch 13.2 | SSI/RR phantom |
| · 锁与死锁 | `domains/locking-deadlock.md` | Ch 13.3 | 8 级锁/死锁 40P01 |
| · 并发写冲突 | `domains/concurrent-write-conflict.md` | Ch 13.2/13.5 | SSI 40001/ON CONFLICT |
| 索引行为 | `domains/indexing.md` | Ch 11、65 | — |
| 行级安全 RLS | `domains/rls.md` | Ch 5.8、CREATE POLICY | sqlancer v2.7.9 根因 |
| 物理存储/TOAST | `domains/physical-storage.md` | Ch 66 | — |
| 分区 | `domains/partitioning.md` | Ch 5.12 | — |
| 并行查询 | `domains/parallel-query.md` | Ch 15 | — |
| 函数与操作符 | `domains/functions-operators.md` | Ch 9、36 | — |
| 类型转换 | `domains/type-conversion.md` | Ch 10 | — |
| 全文检索 | `domains/full-text-search.md` | Ch 12 | — |
| 逻辑复制 | `domains/logical-replication.md` | Ch 29、47 | v2.7.9 RLS×复制 |
| 规划器统计 | `domains/planner-stats.md` | Ch 14.2、69 | — |
| **查询优化器变换** | `domains/query-optimization.md` | Ch 14/61/69 | NoREC/PQS/TLP/JIR/SONAR |
| **崩溃恢复** | `domains/crash-recovery.md` | Ch 67/WAL | PG18.x crash 修复 |
| **DDL×DML 并发** | `domains/ddl-dml-concurrency.md` | Ch 5/13.3 | DDLumos/ATC25 |
| **数据完整性** | `domains/data-integrity.md` | Ch 5.5 | CERT oracle |
| **系统目录与视图** | `domains/catalog-views.md` | Ch 52、53 | PG18 新视图（pg_aios / pg_stat_io 字节列 / pg_stat_get_backend_wal） |
| **连接生命周期** | `domains/connection-lifecycle.md` | Ch 19、53 | session 状态/超时/pgbouncer |

> 后 4 域为风险驱动补建（见 `docs/postgres-skill-deep-review.md`），覆盖业界高风险 bug 面。
> mvcc 域按 bug profile 拆为 3 域（可见性/调度/写冲突），原文件保留为索引兼容引用。

## 跨切层（cross-cutting/，非特性域）

| 文件 | 用途 |
|------|------|
| `cross-cutting/error-codes.md` | SQLSTATE 分类总表（原 domains/，升为跨切层） |

## 共用因子库（factors/，21 个跨域因子）

| 因子 | 文件 | 引用域 |
|------|------|--------|
| 数据类型类别 | `factors/data-type-category.md` | datatypes/type-conversion/indexing/physical-storage/functions |
| 函数稳定性 | `factors/function-volatility.md` | functions/indexing/planner-stats/type-conversion |
| 并行安全 | `factors/parallel-safety.md` | functions/parallel-query |
| 索引访问方法 | `factors/access-method.md` | indexing/partitioning/full-text-search |
| NULL 处理 | `factors/null-handling.md` | datatypes/type-conversion/functions/indexing/partitioning |
| locale/编码 | `factors/locale-encoding.md` | error-codes/datatypes/full-text-search |
| 权限角色 | `factors/privilege-role.md` | rls/logical-replication/functions/error-codes |
| 隔离级 | `factors/isolation-level.md` | mvcc/logical-replication/parallel-query |
| **数据量/规模** | `factors/data-volume.md` | indexing/parallel-query/physical-storage/planner-stats/query-optimization |
| **基数/分布** | `factors/data-distribution.md` | planner-stats/indexing/query-optimization |
| **语句复杂度** | `factors/statement-complexity.md` | query-optimization/type-conversion/planner-stats |
| **事务状态** | `factors/transaction-state.md` | mvcc/data-integrity/ddl-dml-concurrency/error-codes |
| **输入合法性** | `factors/input-validity.md` | datatypes/type-conversion/error-codes/data-integrity |
| **数值精度/标度** | `factors/numeric-precision.md` | datatypes/type-conversion/data-integrity/indexing |
| **文本编码/字符集** | `factors/text-encoding.md` | datatypes/physical-storage/full-text-search/locale-encoding |
| **时间/时区** | `factors/timestamp-timezone.md` | datatypes/type-conversion/logical-replication/locale-encoding |
| **锁模式** | `factors/lock-mode.md` | locking-deadlock/ddl-dml-concurrency/mvcc/maintenance |
| **谓词形态** | `factors/predicate-shape.md` | query-optimization/indexing/null-handling/data-integrity |
| **JOIN 形态** | `factors/join-shape.md` | query-optimization/type-conversion/partitioning |
| **并发度** | `factors/concurrency-degree.md` | locking-deadlock/concurrent-write-conflict/parallel-query/mvcc |
| **Schema 演进** | `factors/schema-evolution.md` | ddl-dml-concurrency/data-integrity/catalog-views/logical-replication |

## 共用等价类（equivalence-classes/）

| 等价类 | 文件 | 用途 |
|--------|------|------|
| SQLSTATE 预期分类（A 容忍 / B 关注点 / C 工具层） | `equivalence-classes/sqlstate-expectation.md` | 输出驱动：所有域 §3 期望 SQLSTATE 按此归类，sqlancer 容忍集总线 |
| **元变关系（MR1–MR16）** | `equivalence-classes/metamorphic-relations.md` | 行为驱动：源/衍生查询等价关系，NoREC/PQS/TLP/EET/CERT 的底层方法论 |

## 执行设计桥梁

| 文件 | 用途 |
|------|------|
| `oracle-mapping.md` | oracle×域×因子×EC 映射矩阵 + 按 bug 类型/域选 oracle + 危险组合 |
| `scenario-generation-guide.md` | 语法×因子×等价类组合方法论（广度 pairwise + 深度全 EC）+ 正确性护栏 |
| `ec-generation-strategy.md` | EC→生成器采样策略（边界±1/加权/错误定向/特殊值/MR配对），桥接 sqlancer 生成器 |
| `coverage-measurement.md` | 覆盖率实测（因子广度/EC深度/危险组合/MR覆盖）+ 反馈闭环 |
| `known-bugs.md` | 已知 bug 清单（sqlancer / PG upstream），标注域×因子×oracle，回归种子库 |

## 版本 delta

| 版本 | 文件 | 来源 |
|------|------|------|
| PG 18 | `version-delta/pg18-changelog.md` | Appendix E.4 |

## 覆盖度自检（对照评审报告 §7.2 验收标准）

1. ✅ 20 行为域 + 1 索引 + 1 cross-cutting + 1 delta，任意特性可在 `domains/` 定位三件套（因子/等价类/版本）。
2. ✅ 关键域因子数达工程下限（索引 11、分区 11、FTS 10、函数 10）。
3. ✅ 等价类有代表值 + 期望行为/SQLSTATE。
4. ✅ PG18 Release Notes 新增/行为变更项映射到测试重点（见 version-delta）。
5. ✅ 与 sqlancer 反查路径已登记（RLS、SQLSTATE、MVCC、复制 RLS）。
6. ✅ `references/`（命令语法）未回归，`testing/` 为纯增量。

## 与 sqlancer 的联动

- 等价类"期望 SQLSTATE"列 ↔ `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`（v2.7.9）。
- RLS 等价类种子 ↔ v2.7.9 `PostgresAlterTableGenerator` 禁用 FORCE RLS 的根因。
- MVCC 等价类 ↔ EET/TLP oracle 的等价变形语义。

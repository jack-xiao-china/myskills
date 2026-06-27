# GaussDB 测试设计知识库（testing/）

> 本目录是 `gaussdb-sql` skill 的**测试设计层**，区别于 `references/`（命令语法层，即
> `ddl-syntax.md`/`dml-syntax.md`/`functions.md`/`stored-procedures.md`/`data-types.md`）。
> `references/` 回答"怎么写合法 SQL"；`testing/` 回答"测什么、怎么构造等价类与
> 组合、版本回归重点"。
>
> **适配模型说明**：GaussDB-A（Oracle 兼容模式）的 SQL 是 **PG 派生**（openGauss 基础）
> + Oracle 扩展 + 分布式。本知识库**直接适配 pg183 playbook**（非 gaussdb-m 的兼容性降维模型），
> 即复用 PG 21 因子 / MR1–MR16 元变关系 / sqlstate-expectation A/B/C 分类骨架，
> 再叠加 GaussDB 特有域（storage-engine / distributed / oracle-compat / masking / audit-policy）
> 与特有因子（storage-engine / distribute-strategy / oracle-compat-level）和特有元变关系
> （MR17 分布式等价 / MR18 Oracle 兼容等价）。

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
| L4 版本delta | `version-delta/gaussdb-changelog.md` | 特性-版本-变更类型-测试重点 |

> v2 约定（跨域复用已启用）：在 ≥2 个域反复出现的因子抽到 `factors/` 独立维护，
> 跨域等价类分类抽到 `equivalence-classes/`。域文件 §2 引用共用因子，§3 期望 SQLSTATE
> 按 `equivalence-classes/sqlstate-expectation.md` 的 A/B/C 分类对齐。
>
> GaussDB 双体系：sqlstate-expectation 沿用 PG SQLSTATE 骨架（GaussDB error 多为 PG 派生），
> 但 oracle-compat 域的 Oracle 派生错误（ORA-xxxxx 形态或 GaussDB 自定义）单独标注归类；
> metamorphic-relations 复用 MR1–MR16 + GaussDB 特有 MR17/MR18。

## 域文件模板

```markdown
# {特性域}（官方章节：Ch N / GaussDB 文档对应章节）

## 1. 特性语义
## 2. 测试因子            （因子表：因子 | 取值域 | 来源）
## 3. 等价类与期望行为     （因子 | 等价类 | 代表值 | 期望行为/SQLSTATE）
## 4. 边界值
## 5. 组合覆盖建议         （pairwise 重点 / 危险组合 / 正交表）
## 6. 版本 delta           （版本 | 变更类型 | 测试重点）
## 7. 关联命令             （反查 references/ 命令文件：ddl-syntax/dml-syntax/functions/stored-procedures/data-types）
```

## 已建特性域（16 行为域：10 PG 通用适配 + 6 GaussDB 特有）

> GaussDB-A 为 PG 派生，PG 通用域直接适配 pg183 语义，叠加 GaussDB 实现差异；
> GaussDB 特有域为新增，覆盖存储引擎 / 分布式 / Oracle 兼容 / 资源安全策略。

| 域 | 文件 | 文档章节 | 种子来源 |
|----|------|---------|---------|
| **PG 通用适配** | | | |
| 数据类型 | `domains/datatypes.md` | GaussDB 数据类型章 | PG Ch 8 适配 + Oracle 扩展类型 |
| 索引行为 | `domains/indexing.md` | GaussDB 索引章 | PG Ch 11/65 适配（含 Ustore 索引差异） |
| 查询优化器变换 | `domains/query-optimization.md` | GaussDB 优化器章 | NoREC/PQS/TLP/JIR/SONAR（PG 同构） |
| 并发控制/MVCC | `domains/mvcc-concurrency.md` | GaussDB 事务章 | PG MVCC 适配 + Ustore/分布式合并视图（pg183 三子域已合并，同 mysql8） |
| 类型转换 | `domains/type-conversion.md` | GaussDB 类型转换章 | PG Ch 10 适配 + Oracle 隐式转换 |
| DDL×DML 并发 | `domains/ddl-dml-concurrency.md` | GaussDB DDL 章 | PG DDLumos/ATC25 适配 |
| 数据完整性 | `domains/data-integrity.md` | GaussDB 约束章 | CERT oracle（PG 同构） |
| 崩溃恢复 | `domains/crash-recovery.md` | GaussDB WAL/恢复章 | PG crash 修复适配 + Ustore 回滚差异 |
| 函数与操作符 | `domains/functions-operators.md` | `functions.md` | PG Ch 9/36 适配 + Oracle 函数 |
| 分区 | `domains/partitioning.md` | GaussDB 分区章 | PG Ch 5.12 适配 + 分布式分区 |
| **GaussDB 特有** | | | |
| 存储引擎 | `domains/storage-engine.md` | GaussDB 存储引擎章 | Astore / Ustore / 盘古（Pangea） |
| 分布式 | `domains/distributed.md` | GaussDB 分布式章 | NODES / DISTRIBUTE BY / REDISTRIBUTE |
| Oracle 兼容 | `domains/oracle-compat.md` | GaussDB Oracle 兼容章 | PL/SQL / DUAL / SYNONYM / PACKAGE / 序列 |
| 行级安全 RLS | `domains/rls.md` | GaussDB RLS 章 | PG 同构（ROW LEVEL SECURITY POLICY） |
| 数据脱敏 | `domains/masking.md` | GaussDB 脱敏章 | MASKING POLICY（GaussDB 特有） |
| 审计策略 | `domains/audit-policy.md` | GaussDB 审计章 | AUDIT POLICY（GaussDB 特有） |

> mvcc 域为 GaussDB 合并视图（pg183 三子域已合并到 `mvcc-concurrency.md`，设计选择同 mysql8）。

## 跨切层（cross-cutting/，非特性域）

| 文件 | 用途 |
|------|------|
| `cross-cutting/error-codes.md` | SQLSTATE 分类总表（PG 派生 + GaussDB 自定义 + Oracle 兼容错误形态） |

## 共用因子库（factors/，24 个跨域因子 = pg183 21 + GaussDB 3）

| 因子 | 文件 | 引用域 |
|------|------|--------|
| *—— pg183 复用 21 因子 ——* | | |
| 数据类型类别 | `factors/data-type-category.md` | datatypes/type-conversion/indexing/functions/oracle-compat |
| 函数稳定性 | `factors/function-volatility.md` | functions/indexing/type-conversion/oracle-compat |
| 并行安全 | `factors/parallel-safety.md` | functions-operators/query-optimization（GaussDB 向量兼容） |
| 索引访问方法 | `factors/access-method.md` | indexing/partitioning/storage-engine（Ustore 索引差异） |
| NULL 处理 | `factors/null-handling.md` | datatypes/type-conversion/functions/indexing/oracle-compat |
| locale/编码 | `factors/locale-encoding.md` | error-codes/datatypes/oracle-compat |
| 权限角色 | `factors/privilege-role.md` | rls/masking/audit-policy/functions/error-codes |
| 隔离级 | `factors/isolation-level.md` | mvcc-concurrency/distributed/query-optimization |
| 数据量/规模 | `factors/data-volume.md` | indexing/query-optimization/storage-engine |
| 基数/分布 | `factors/data-distribution.md` | query-optimization/indexing/distributed |
| 语句复杂度 | `factors/statement-complexity.md` | query-optimization/type-conversion/oracle-compat |
| 事务状态 | `factors/transaction-state.md` | mvcc/data-integrity/ddl-dml-concurrency/error-codes |
| 输入合法性 | `factors/input-validity.md` | datatypes/type-conversion/error-codes/data-integrity |
| 数值精度/标度 | `factors/numeric-precision.md` | datatypes/type-conversion/data-integrity/indexing |
| 文本编码/字符集 | `factors/text-encoding.md` | datatypes/locale-encoding |
| 时间/时区 | `factors/timestamp-timezone.md` | datatypes/type-conversion/locale-encoding/oracle-compat |
| 锁模式 | `factors/lock-mode.md` | mvcc-concurrency/ddl-dml-concurrency/distributed |
| 谓词形态 | `factors/predicate-shape.md` | query-optimization/indexing/null-handling/data-integrity |
| JOIN 形态 | `factors/join-shape.md` | query-optimization/type-conversion/partitioning/distributed |
| 并发度 | `factors/concurrency-degree.md` | mvcc-concurrency/ddl-dml-concurrency/query-optimization |
| Schema 演进 | `factors/schema-evolution.md` | ddl-dml-concurrency/data-integrity/distributed |
| *—— GaussDB 特有 3 因子 ——* | | |
| **存储引擎** | `factors/storage-engine.md` | storage-engine/indexing/crash-recovery/distributed（Astore/Ustore/盘古） |
| **分布策略** | `factors/distribute-strategy.md` | distributed/indexing/query-optimization/partitioning（HASH/ROUND/REPLICATION/NODES） |
| **Oracle 兼容级别** | `factors/oracle-compat-level.md` | oracle-compat/functions/stored-procedures/type-conversion（PL/SQL/DUAL/PACKAGE/序列） |

## 共用等价类（equivalence-classes/）

| 等价类 | 文件 | 用途 |
|--------|------|------|
| SQLSTATE 预期分类（A 容忍 / B 关注点 / C 工具层） | `equivalence-classes/sqlstate-expectation.md` | 输出驱动：所有域 §3 期望 SQLSTATE 按此归类，sqlancer 容忍集总线；GaussDB error 多为 PG 派生，Oracle 兼容错误单独标注 |
| **元变关系（MR1–MR18）** | `equivalence-classes/metamorphic-relations.md` | 行为驱动：MR1–MR16 复用 pg183；**MR17 分布式等价**（单节点 vs 多节点结果一致）；**MR18 Oracle 兼容等价**（Oracle 语义 vs PG 语义结果一致） |

## 执行设计桥梁

| 文件 | 用途 |
|------|------|
| `oracle-mapping.md` | oracle×域×因子×EC 映射矩阵 + 按 bug 类型/域选 oracle + 危险组合（GaussDB provider 走 PG 路径，oracle 同构 NoREC/TLP/CERT） |
| `scenario-generation-guide.md` | 语法×因子×等价类组合方法论（广度 pairwise + 深度全 EC）+ 正确性护栏 |
| `ec-generation-strategy.md` | EC→生成器采样策略（边界±1/加权/错误定向/特殊值/MR配对），桥接 sqlancer 生成器 |
| `coverage-measurement.md` | 覆盖率实测（因子广度/EC深度/危险组合/MR覆盖）+ 反馈闭环 |
| `known-bugs.md` | 已知 bug 清单（sqlancer GaussDB / GaussDB upstream），标注域×因子×oracle，回归种子库 |

## 版本 delta

| 版本 | 文件 | 来源 |
|------|------|------|
| GaussDB（按版本） | `version-delta/gaussdb-changelog.md` | GaussDB Release Notes / openGauss changelog |

## 覆盖度自检

1. ✅ 16 行为域 + 1 cross-cutting + 1 delta，任意特性可在 `domains/` 定位三件套（因子/等价类/版本）。
2. ✅ 关键域因子数达工程下限（分布式 ≥10、存储引擎 ≥8、Oracle 兼容 ≥10、索引 ≥11）。
3. ✅ 等价类有代表值 + 期望行为/SQLSTATE。
4. ✅ GaussDB 版本变更项映射到测试重点（见 version-delta）。
5. ✅ 与 sqlancer 反查路径已登记（RLS、SQLSTATE、MVCC、分布式、Oracle 兼容）。
6. ✅ `references/`（命令语法：ddl/dml/functions/stored-procedures/data-types）未回归，`testing/` 为纯增量。

## 与 sqlancer 的联动

- **GaussDB provider 走 PG 路径**：GaussDB-A 基于 openGauss/PG 协议（libpq），sqlancer 中
  GaussDB provider 复用 PG 系生成器与 oracle 框架，oracle 同构（NoREC/TLP/CERT/SONAR/JIR）。
- 等价类"期望 SQLSTATE"列 ↔ `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`（PG 派生错误）。
- RLS 等价类种子 ↔ v2.7.9 `PostgresAlterTableGenerator` 禁用 FORCE RLS 的根因（GaussDB RLS 与 PG 同构）。
- MVCC 等价类 ↔ EET/TLP oracle 的等价变形语义。
- **MR17 分布式等价** ↔ NoREC/TLP 在单节点 vs 多节点部署下的结果一致性校验。
- **MR18 Oracle 兼容等价** ↔ GaussDB-A Oracle 语义 vs 标准 PG 语义的等价变形校验（Oracle 函数/PL/SQL 行为差异）。
- **GaussDB 特有域护栏**：storage-engine（Ustore × btree 回滚差异）、distributed（REDISTRIBUTE × 跨节点 JOIN）、
  oracle-compat（Oracle 函数与 PG 同名函数语义差异）→ 归 B 类，生成器侧约束，非容忍集。

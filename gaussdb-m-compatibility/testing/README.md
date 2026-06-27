# GaussDB-M 兼容性测试设计知识库（testing/）

> 本目录是 `gaussdb-m-compatibility` 技能的**测试设计层**，区别于 `references/`（兼容性约束层）与
> `constraints/`（88 语句条目索引）。
>
> `references/` 回答"GaussDB-M 怎么写合法兼容 SQL"；`testing/` 回答"GaussDB-M 与 MySQL 的兼容性
> 边界在哪、按什么等价类测、哪些组合会出假阳性"。

## 定位：兼容性边界测试，非全量 DB 测试

本层**不是**对 GaussDB-M 做全量功能测试（那是 GaussDB 自身 QA 的职责），也**不是**对 MySQL 做全量
回归（那是 MySQL QA 的职责）。本层聚焦**单一问题**：

> **同一 SQL 在 GaussDB-M 与 MySQL 上行为是否一致？不一致时差异类型是什么、sqlancer 该如何处理？**

因此测试维度只有两类：
1. **行为一致性**（EC1/EC4）：同输入是否同输出 / 同错误。
2. **兼容性边界**（EC2/EC3/EC5）：子集外、不支持、需改写的判定与期望。

非目标：性能、并发上限、存储引擎内部、GaussDB 扩展语法（非 MySQL 兼容语义）的正确性。

## 三层模型（简化版，对照 pg183 四层）

| 层 | 载体 | 回答的问题 | 保证 |
|----|------|-----------|------|
| L0 兼容性约束 | `references/` + `constraints/constraints-ch4-sql-statements.md` | "这条 MySQL SQL 在 GaussDB-M 合法吗？支持/不支持/差异？" | **兼容性正确** |
| L1 compat-EC | `compat-ec-matrix.md` | "这条差异属于哪类兼容性等价类？sqlancer 期望是什么？" | **期望可判** |
| L2 兼容性因子 | `compat-factors.md` | "哪些维度会改变兼容性结论？" | **覆盖完整** |

> 相比 pg183 的 L0–L3 四层 + 21 域 + 21 因子，本层只有 3 层 + 5 EC + ~10 因子。原因：兼容性测试的
> 复杂度在于"差异分类"而非"特性语义深挖"，单文件即可闭合。

## compat-EC 五类（核心模型）

| EC | 定义 | sqlancer 处理 |
|----|------|--------------|
| EC1 完全支持 | 行为同 MySQL（结果/错误一致）| MySQL SQL 直接跑 GaussDB-M，等价 oracle 应通过 |
| EC2 部分支持 | 子集/限制（部分子句不生效或降级）| 子集外语句期望报错或被忽略，oracle 应容忍该错误 |
| EC3 不支持 | 报错或忽略（用户层不可用）| sqlancer 应容忍该错误，不视为 oracle 失败 |
| EC4 行为差异 | 同语法不同结果 | 等价 oracle 的假阳性源，须在生成器侧规避或加期望 |
| EC5 替代方案 | 需改写才能等价 | 迁移评估点，非 oracle 测试对象 |

详见 `compat-ec-matrix.md`。

## 文件清单

| 文件 | 用途 |
|------|------|
| `README.md` | 本文件：层定位 + 三层模型 + 文件索引 |
| `compat-ec-matrix.md` | 5 类 EC 的定义 + 代表场景 + 期望 + sqlancer 检测点 |
| `compat-factors.md` | 兼容性因子表：影响兼容性结论的输入维度 |
| `dangerous-combos.md` | 危险组合清单：高频假阳性源，必测 |
| `known-compat-bugs.md` | 已知兼容性 bug/陷阱（从 88 语句约束提炼） |

## 与 sqlancer GaussDB-M 适配的联动

sqlancer 已有 `GaussdbMProvider`（参见 `src/sqlancer/gaussdbm/`）。本层的 EC 分类与因子直接对接：

- **EC1/EC4** ↔ 等价 oracle（NoREC/TLP/CERT）的通过/失败判定。
  - EC1 差异 → oracle 应通过；若失败 = 真 bug。
  - EC4 差异 → oracle 假阳性，须在生成器侧规避或在 `SQLQueryAdapter` 加期望。
- **EC2/EC3** ↔ `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` 容忍集。
  - 子集外/不支持的错误应进容忍集，不计 oracle 失败。
- **EC5** ↔ 不进 oracle 测试，列入迁移评估清单。
- **危险组合** ↔ 生成器侧的禁止/约束规则（如不生成 `FORCE ROW LEVEL SECURITY` 等价物）。

## 调用流程

当用本技能设计 GaussDB-M 兼容性测试用例时：

1. **查约束**：在 `constraints/constraints-ch4-sql-statements.md` 定位目标语句 → 取支持状态 + 关键差异。
2. **定 EC**：按差异类型在 `compat-ec-matrix.md` 归入 EC1–EC5 → 取 sqlancer 期望。
3. **选因子**：在 `compat-factors.md` 取会影响该结论的因子（如 sql_mode / m_format_dev_version）。
4. **避危险组合**：对照 `dangerous-combos.md`，若命中则强制单列反例。
5. **查已知 bug**：在 `known-compat-bugs.md` 看是否有已知陷阱需回归。

## 覆盖度自检

1. ✅ 88 语句均能在 `constraints/` 定位支持状态（A–V 段已覆盖）。
2. ✅ 5 类 EC 各有代表场景与 sqlancer 期望。
3. ✅ 高频假阳性源（危险组合 + 已知 bug）已登记。
4. ✅ 与 sqlancer GaussDB-M 适配的对接路径已登记（容忍集 / 生成器约束 / oracle 判定）。

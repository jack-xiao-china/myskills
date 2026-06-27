---
name: gaussdb-m-compatibility
description: Use when you need GaussDB M-Compatibility (centralized) SQL compatibility answers with chapter-and-page citations, including statements, functions/operators, data types, information_schema/m_schema objects, system views, and stored procedure support status.
---

# GaussDB M-Compatibility 兼容性（集中式）引用式查询

本 skill 用于在 **GaussDB M-Compatibility（集中式）** 场景下，按文档证据回答“是否支持 / 有哪些约束 / 有哪些差异 / 去哪里查原文”，并遵守 **渐进式披露**：先给最小结论与引用，再按需展开约束细节。

## 适用范围（硬边界）

- **唯一事实来源**：`d:\Jack.Xiao\dbtools\docs\gaussdb-sql-M-compatibility-guide-2026.pdf`（文档版本 01，发布日期 2026-04-02）。
- **覆盖章节**：扩展为该 PDF 的 **第 1~7 章**（整本）。
- **禁止越界**：不生成/不推断文档未覆盖或未明确支持的语法、对象、函数、关键字、行为。

## 渐进式披露（回答分层）

### L1（快速结论）

当用户问“X 是否支持/怎么写”：

- 给出：**支持性结论**（支持/部分支持/不支持/文档未声明）+ **1~2 条最关键限制**。
- 附：最小引用定位（章节号 + 条目名 + 页码/页码范围）。

### L2（约束展开）

当用户继续追问边界/参数/差异：

- 仅展开文档明确写出的：必须/禁止/默认行为/参数影响（如 `m_format_dev_version`、`sql_mode`、`lower_case_table_names`）、“暂不支持（置 NULL/不予显示/未实现/仅支持子集/数据为空）”、以及文档提供的替代建议（若有）。
- 仍以引用为主，不复述大段正文/语法图/字段表。

### L3（精准定位）

当用户需要“去哪里看原文”：

- 输出：目录路径（例如 `4 → 4.4.2 → S → SELECT` 或 `6 → 6.2 → m_schema.proc`）+ 页码范围。
- 如有前置依赖（如标识符、字符集与字符序），指向对应章节。

## 引用格式（必须）

统一格式：

`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》<章节号> <条目名>，p<起>-p<止>`

对以下结论必须带引用：

- 不支持/部分支持
- 当前版本暂不支持（置 NULL / 不予显示 / 未实现）
- 数据为空（由能力不支持导致）
- 任何“必须/禁止/仅在…条件下”的约束

## 拒答与降级规则（必须）

- **文档未覆盖**：直接说明“文档未覆盖/未声明支持”，并给出最接近的章节路径供用户自查。
- **无法定位条目**：先把用户问题归类到第 1~7 章的条目类型（创建/接入 / SQL 语句 / 函数操作符 / 类型 / Schema 对象 / 系统视图 / 存储过程），再返回 L3 的目录定位请求信息（例如需要用户提供语句名/对象名）。

## 目录与索引（请优先查这些文件）

- **范围索引（交付 A）**：`scope-index.md`
- **约束索引（交付 B）**：
  - 第 1~3 章：`constraints-ch1-3.md`
  - 第 5~7 章：`constraints-ch5-7.md`
  - 第 6 章：`constraints-ch6-schema.md`
  - 第 4 章 SQL 语句（4.4.2）：`constraints-ch4-sql-statements.md`
  - 第 4 章函数/类型/转换/表达式/注释（4.5~4.9）：`constraints-ch4-reference.md`

## 目录与索引：兼容性测试层（testing/）

> 兼容性边界测试设计（GaussDB-M vs MySQL），适配 sqlancer GaussDB-M 适配。区别于 pg183/mysql8 的全量 DB 测试，本层聚焦兼容性边界。
- `testing/README.md` — 兼容性测试层说明（3 层模型 + compat-EC 5 类 + sqlancer 联动）
- `testing/compat-ec-matrix.md` — compat-EC 矩阵（EC1 完全支持 / EC2 部分支持 / EC3 不支持 / EC4 行为差异 / EC5 替代方案）
- `testing/compat-factors.md` — 兼容性因子（含 m_format_dev_version s1/s2、sql_mode、lower_case_table_names、ansi_quotes、storage ustore/astore 等 10 因子）
- `testing/dangerous-combos.md` — 12 个强制必测危险组合（兼容性假阳性源）
- `testing/known-compat-bugs.md` — 15 条已知兼容性 bug/陷阱（回归种子库）

## 团队共享参考（不依赖原文引用）

当需要在团队内分享“基础语法范围与关键约束”而不携带原始文档引用时，优先使用：

- `references/gaussdb-m-compatibility/syntax-scope.md`
- `references/gaussdb-m-compatibility/constraints-summary.md`
- `references/gaussdb-m-compatibility/constraints-by-category.md`
- `references/gaussdb-m-compatibility/usage-scenarios.md`
- `references/gaussdb-m-compatibility/schema-summary.md`
- `references/gaussdb-m-compatibility/system-views-summary.md`

## 分类约束与使用场景（速查）

> 这一节用于团队共享时的“快速落类”。更完整的版本见 `references/gaussdb-m-compatibility/constraints-by-category.md` 与 `usage-scenarios.md`。

- **DCL（权限/用户/角色）**：重点看“权限可见性/字段缺失/引号模式（ansi_quotes）”。
- **DDL（对象定义）**：重点看“大小写开关（lower_case_table_names）/严格模式（strict_trans_tables）/元数据字段缺失（information_schema）”。
- **DML（查询与变更）**：重点看“隐式转换差异、BETWEEN/行表达式比较操作符限制”。
- **事务/会话**：重点看“sql_mode 与会话参数导致的行为差异；状态类视图仅支持子集”。
- **Schema/系统视图**：重点看“只读、置NULL/不予显示、m_format_dev_version 展示差异、`pg_*` ↔ `gs_*` 别名建议优先 GS_”。
- **存储过程**：作为“可能不支持/需替代方案”的迁移评估点。

## 最小使用示例（如何按 L1→L2→L3 输出）

- **用户问**：`SELECT INTO 是否支持？`
  - **L1**：先给“支持性结论 + 关键限制点（若文档有）+ 引用定位”，并给出目录路径：`4 → 4.4.2 → S → SELECT INTO`（p363）。
- **用户追问**：`有哪些限制/不支持点？`
  - **L2**：只列出文档明确的限制（例如“暂不支持/置NULL/仅支持子集/参数影响”）并附页码引用。
- **用户要原文**：`我想看文档原文在哪？`
  - **L3**：输出章节路径 + 页码范围，并提示相关前置章节（若必要）。

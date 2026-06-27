# {DBMS名} 测试设计知识库（testing/）

> 本目录是 `{skill-name}` 的**测试设计层**，区别于 `references/`（命令语法层）。
> `references/` 回答"怎么写合法 SQL"；`testing/` 回答"测什么、怎么构造等价类与
> 组合、版本回归重点"。依据：{官方文档引用/本地 PDF 路径}。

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
| L4 版本delta | `version-delta/<dbms>-changelog.md` | 特性-版本-变更类型-测试重点 |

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

## 已建特性域（{N 行为域 + M 索引}）

| 域 | 文件 | 官方章节 | 种子来源 |
|----|------|---------|---------|
| {域名1} | `domains/{file1}.md` | {章节} | {来源/—} |
| {域名2} | `domains/{file2}.md` | {章节} | {来源/—} |
| ... | ... | ... | ... |

> {补充说明：风险驱动补建域、拆分域、mvcc 索引兼容等。}

## 跨切层（cross-cutting/，非特性域）

| 文件 | 用途 |
|------|------|
| `cross-cutting/error-codes.md` | SQLSTATE 分类总表（原 domains/，升为跨切层） |

## 共用因子库（factors/，{N} 个跨域因子）

| 因子 | 文件 | 引用域 |
|------|------|--------|
| {因子1} | `factors/{file1}.md` | {引用域列表} |
| {因子2} | `factors/{file2}.md` | {引用域列表} |
| ... | ... | ... |

## 共用等价类（equivalence-classes/）

| 等价类 | 文件 | 用途 |
|--------|------|------|
| SQLSTATE 预期分类（A 容忍 / B 关注点 / C 工具层） | `equivalence-classes/sqlstate-expectation.md` | 输出驱动：所有域 §3 期望 SQLSTATE 按此归类，sqlancer 容忍集总线 |
| **元变关系（MR1–MR{N}）** | `equivalence-classes/metamorphic-relations.md` | 行为驱动：源/衍生查询等价关系，NoREC/PQS/TLP/EET/CERT 的底层方法论 |

## 执行设计桥梁

| 文件 | 用途 |
|------|------|
| `oracle-mapping.md` | oracle×域×因子×EC 映射矩阵 + 按 bug 类型/域选 oracle + 危险组合 |
| `scenario-generation-guide.md` | 语法×因子×等价类组合方法论（广度 pairwise + 深度全 EC）+ 正确性护栏 |
| `ec-generation-strategy.md` | EC→生成器采样策略（边界±1/加权/错误定向/特殊值/MR配对），桥接 sqlancer 生成器 |
| `coverage-measurement.md` | 覆盖率实测（因子广度/EC深度/危险组合/MR覆盖）+ 反馈闭环 |
| `known-bugs.md` | 已知 bug 清单（sqlancer / {DBMS} upstream），标注域×因子×oracle，回归种子库 |

## 版本 delta

| 版本 | 文件 | 来源 |
|------|------|------|
| {DBMS 版本} | `version-delta/{dbms}-changelog.md` | {来源} |

## 覆盖度自检（对照评审报告 §{N} 验收标准）

1. ☐ {N} 行为域 + {M} 索引 + 1 cross-cutting + 1 delta，任意特性可在 `domains/` 定位三件套（因子/等价类/版本）。
2. ☐ 关键域因子数达工程下限（{域1} {n}、{域2} {n}、...）。
3. ☐ 等价类有代表值 + 期望行为/SQLSTATE。
4. ☐ {DBMS版本} Release Notes 新增/行为变更项映射到测试重点（见 version-delta）。
5. ☐ 与 sqlancer 反查路径已登记（{域1}、{域2}、...）。
6. ☐ `references/`（命令语法）未回归，`testing/` 为纯增量。

## 与 sqlancer 的联动

- 等价类"期望 SQLSTATE"列 ↔ `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`（{版本}）。
- {域1} 等价类种子 ↔ {版本} {根因描述}。
- {域2} 等价类 ↔ {oracle} 的等价变形语义。

# Codex 审计提示词模板（Codex Audit Prompt）

> 目标：用 Codex MCP 对新建/更新的 DBMS testing skill 做 read-only 独立审计，产出 P0-P3 问题清单。
> 用法：填入 `{DBMS}` 等占位符后，作为 `mcp__codex__codex` 的 `prompt` 参数调用。
> 配置：`sandbox: "read-only"`，`approval-policy: "never"`，`cwd` 指向 skill 根目录。

## 调用配置（Codex MCP 参数）

```json
{
  "prompt": "<下方审计提示词全文>",
  "sandbox": "read-only",
  "approval-policy": "never",
  "cwd": "{skill 根目录绝对路径}"
}
```

## 审计提示词全文（填占位符后发送）

```
你是数据库测试设计 skill 的独立审计员。请对 {DBMS} 测试设计知识库（testing/ 目录）做 read-only 审计，不修改任何文件。

## 审计范围

skill 根目录：{skill 根目录绝对路径}
DBMS：{DBMS}（{版本/官方文档 URL}）
官方文档命令总数：{N_official}
本次审计目标：验证 testing/ 四层知识库的设计质量与覆盖完整性。

## 审计任务（6 项）

### 1. 结构完整性
- 检查 testing/README.md 是否含：四层模型表、域索引表、因子表、等价类表、桥梁层表、自检清单。
- 检查 domains/ 每个文件是否含 §1-§7 七节（特性语义/测试因子/等价类与期望行为/边界值/组合覆盖建议/版本delta/关联命令）。
- 检查 factors/ 每个文件是否含：定义、取值域带源、等价类、跨域表现 四段。
- 输出：缺失节/段的文件清单。

### 2. 命令覆盖
- 对照 references/_official-commands.txt（或 SKILL.md 命令清单），检查 references/ 是否 100% 覆盖。
- 检查 domains/ §7 关联命令是否反查到正确的 references/ 文件。
- 输出：未覆盖命令清单 + 悬空 references 引用清单。

### 3. 因子与等价类质量
- 检查每个域的因子数是否达工程下限（≥8）。
- 检查等价类是否有代表值 + 期望行为/SQLSTATE。
- 检查 §3 期望 SQLSTATE 是否按 equivalence-classes/sqlstate-expectation.md 的 A/B/C 分类对齐。
- 检查 factors/ 中跨域因子的"跨域表现"表是否覆盖所有引用该因子的域。
- 输出：因子不足的域、等价类缺代表值/期望的行、分类不一致的行。

### 4. 组合覆盖与危险组合
- 检查 §5 是否有 pairwise 矩阵实例（t=2）。
- 检查"危险"标注行是否有根因说明。
- 检查危险组合是否映射到 sqlancer oracle（NoREC/PQS/TLP/EET/CERT/SONAR/JIR）。
- 输出：缺矩阵的域、危险标注无根因的行、未映射 oracle 的危险组合。

### 5. 版本 delta 与风险评分
- 检查 version-delta/ 是否覆盖 {DBMS} 最新版本的 Release Notes 新增/行为变更项。
- 检查每个域文件是否有风险评分 blockquote（变更率 × 缺陷密度）。
- 输出：未映射的版本变更项、缺风险评分的域。

### 6. 桥梁层与悬空引用
- 检查 scenario-generation-guide.md / oracle-mapping.md / ec-generation-strategy.md / coverage-measurement.md / known-bugs.md 是否就位。
- 检查 README.md 域索引表、因子表、桥梁表中的文件引用是否全部存在。
- 检查 SKILL.md testing/ Directory 节的引用是否与 README.md 一致。
- 输出：缺失的桥梁文件、悬空引用清单、不一致引用。

## 输出格式

请按以下格式输出，每条问题标注严重级：

### P0（阻塞，必须修复才能交付）
- [{域/文件}] {问题描述} | 证据：{文件:行/引用} | 修复建议：{一句话}

### P1（重要，应修复）
- ...

### P2（建议改进）
- ...

### P3（提示，可选）
- ...

### 总体结论
- 结构完整度：{X}/6 任务通过
- 命令覆盖率：{X}%
- P0 数量：{n}
- 是否可交付：{是/否（列出阻塞项）}

## 约束
- 只读，不修改文件。
- 证据必须指向具体文件路径与行号/引用文本，禁止臆测。
- 若某项无法验证（文件缺失等），标注"无法验证"并说明原因，不计入通过。
```

## 审计后处理

1. 将 Codex 输出按 P0/P1/P2/P3 分级登记到 `checklists/completion-checklist.md`。
2. P0 全部修复后重新跑一次审计，直到 P0 = 0。
3. P1/P2 按优先级排期，P3 记录归档。

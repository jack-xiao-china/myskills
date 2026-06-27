# Codex 审计闭环

> 配套：`playbook.md` §7.1 / `execution-protocol.md`。载体：Codex MCP 工具
> （`mcp__codex__codex` / `mcp__codex__codex-reply`）。
> 验证：pg183 两轮 Codex（8.7/10）/ mysql8（8.7/10）/ gaussdb-sql（8.1/10）/
> gaussdb-m（9/10）。
> 红线：**自审会漏 P0 事实错误，每轮优化后必经 Codex 复审**（playbook 经验 1/8）。

## 0. 一句话

只读沙箱让 Codex 实际读文件 + pdftotext 核验，要"有证据的结论"，
每轮优化后必审，按 P0–P3 分级，修复→复审直到 0 P0。

## 1. 为什么必须 Codex 独立审计

- 自审会漏 P0 事实错误——pg183 的 TRUNCATE/MERGE 描述错就是 Codex 发现的，
  自审时认为"看起来对"。
- Codex 读 PDF 原文逐项比对，能 catch synopsis 与官方源不符的硬伤。
- 跨模型交叉验证：本 skill 由 Claude 构建，Codex（GPT 系）复审降低同模型盲点。

## 2. Codex MCP 调用配置

```
工具：mcp__codex__codex
- sandbox: read-only       （只读，不改文件）
- approval-policy: never   （只读无需审批）
- cwd: 指向被审 skill 根目录 （让 Codex 能 ls/read 文件）
- prompt: 见 §3 模板
```

`read-only` 是硬约束——审计阶段不修改文件，修改由人/subagent 在审计后执行。
`cwd` 指向 skill 根目录让 Codex 用相对路径读 references/ testing/。

多轮对话用 `mcp__codex__codex-reply` 传 `threadId` 续上下文。

## 3. 审计提示词模板

```
你是 DBMS 测试 skill 的独立审计员。只读审计，不改任何文件。

任务：审计 {skill 路径} 的测试知识库质量。要求"有证据的结论"——
每条发现必须附：被审文件:行号 + 官方源出处（PDF 页/手册章节）+ 不符点。

审计维度：
1. 覆盖完整性：references 命令清单 vs 官方全量命令清单 diff（缺口列出）。
2. 分类正确性：域划分是否按 bug profile；跨切层是否伪装成特性域。
3. Synopsis 准确性：抽查 10 条命令 synopsis，与 PDF 原文逐项比对
   （参数/约束/边界/示例）。
4. 因子正交性：重叠因子是否显式标注层次差异；抽离标准是否 ≥2 域。
5. EC 双体系：sqlstate-expectation A/B/C 归类是否 locale 无关；
   MR 等价前提是否强制（同快照/隔离级/locale、无 VOLATILE）。
6. 引用闭合：域 §7 反查 references；references See Also 正查域；
   factors 指针是否 0 dangling。
7. 版本 delta：是否留"待提炼"占位。
8. 危险组合：pairwise 是否实例化真表（非只描述）；危险组合是否强制保留。

输出格式（每条）：
- 严重级 P0/P1/P2/P3
- 文件:行号
- 问题描述
- 官方源证据
- 建议修复

最后给总评分 X/10 + P0/P1/P2/P3 计数。
```

空模板见 `checklists/codex-audit-prompt.md`。

## 4. 每轮优化后必审

```
建/改 skill → 自审（看 7 节齐全/引用闭合/无占位）
  → Codex 一审 → P0–P3 清单
    → 修复 P0–P3（subagent 批次）
      → Codex 二审（mcp__codex__codex-reply 续 threadId）
        → 直到 0 P0
```

**每轮优化后必审**——skill 是演化的，阶段 5/9 都要审，中间任意大改也要审
（playbook 经验 8）。不复审 = 改动可能引入新 P0。

## 5. P0–P3 缺陷分级

| 级 | 含义 | 处理 | 举例 |
|----|------|------|------|
| **P0** | 事实错误（与官方源不符） | 必修，阻塞 | TRUNCATE synopsis 漏 RESTART IDENTITY；错误码归类错（23000 归 A 而非 B） |
| **P1** | 覆盖缺口（缺命令/缺域/缺因子） | 必补 | 缺复制命令族；缺 crash-recovery 域；缺 storage-engine 因子 |
| **P2** | 结构/引用问题 | 必修 | 悬空引用；版本 delta 占位；pairwise 只描述未实例化 |
| **P3** | 优化建议 | 选做 | 因子粒度过粗；危险组合可补充；MR 可扩展 |

修复优先级：P0 > P1 > P2 > P3。P0 不清零不算闭环。

## 6. 修复→复审流程

1. 收 Codex 审计报告（P0–P3 清单 + 评分）。
2. 按 `execution-protocol.md` 排批次（P0 一批、P1 一批...）。
3. 每批 subagent 并行修复，给：权威源 + 目标文件 + 清单 + 格式范本 +
   "不修改其他文件"约束。
4. 修复完用 `mcp__codex__codex-reply` 续 threadId 复审（Codex 已有上轮上下文）。
5. 复审若发现新 P0（修复引入），再修再审。
6. 直到 0 P0 + P1/P2 清零或显式接受残留。

## 7. Codex 抽查 Synopsis 方法

Codex 审计 Synopsis 准确性的标准动作：
1. 从 references/ 随机抽 10 条命令。
2. 每条用 pdftotext 提取 PDF 对应页（或 WebFetch HTML 镜像）。
3. 逐项比对：参数清单 / 约束 / 边界值 / 示例 / See Also。
4. 不符即 P0，附 PDF 页码证据。

PG 有单一 PDF（pdftotext 直接提）；MySQL 无单一 PDF，用官方手册 HTML（WebFetch 或本地镜像）；
GaussDB 用文档 HTML。

## 8. 评分基线（四 skill 实测）

| Skill | 一审 | 二审 | 终评 |
|-------|------|------|------|
| pg183 | 8.0 | 8.7 | 8.7/10（2 轮） |
| mysql8 | — | — | 8.7/10 |
| gaussdb-sql | — | — | 8.1/10 |
| gaussdb-m | — | — | 9/10 |

8/10 以上为合格；低于 8 必有 P0 未清。

## 9. 自检清单

- [ ] Codex 用 read-only sandbox + cwd 指向 skill。
- [ ] 提示词含 8 维审计 + "有证据的结论"要求。
- [ ] 每轮优化后都复审（不只在阶段 5/9）。
- [ ] P0 清零才算闭环。
- [ ] 复审用 codex-reply 续 threadId 保上下文。
- [ ] Synopsis 抽查 10 条与 PDF 逐项比对。

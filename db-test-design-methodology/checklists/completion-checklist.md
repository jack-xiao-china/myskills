# 完成度自检清单（Completion Checklist）

> 目标：DBMS testing skill 交付前的最终自检，8 大项全部勾选方可声明完成。
> 用法：逐项对照实际文件勾选；任一项未通过则不可交付，先修复再回归。

## 1. references 100% 命令覆盖

- [ ] `references/_official-commands.txt` 已生成（官方命令清单，每行一条）
- [ ] `references/` 下文件覆盖全部官方命令（MISSING = 0）
- [ ] 覆盖率 = COVERED / N_official = 100%
- [ ] EXTRA 项已登记（别名/历史命令，非阻塞）
- [ ] 详见 `checklists/coverage-audit.md` 步骤 1-3

## 2. testing 四层就位

- [ ] **L1 特性域** `domains/`：每个文件含 §1-§7 七节
  - [ ] §1 特性语义（含分类表）
  - [ ] §2 测试因子（含共用因子指针行 + 等价类归类行 + 因子表）
  - [ ] §3 等价类与期望行为（含 ≥1 子节表）
  - [ ] §4 边界值（含表）
  - [ ] §5 组合覆盖建议（含 pairwise 矩阵实例）
  - [ ] §6 版本 delta（含表）
  - [ ] §7 关联命令（反查 references/）
- [ ] **L2 因子** `factors/`：每个文件含 定义/取值域带源/等价类/跨域表现 四段
- [ ] **L3 等价类** `equivalence-classes/`：`sqlstate-expectation.md` + `metamorphic-relations.md` 两文件就位
- [ ] **L4 版本delta** `version-delta/`：至少一个 `{dbms}-changelog.md`

## 3. 0 悬空引用

- [ ] `domains/*.md` §2/§7 中对 `factors/`、`references/`、`equivalence-classes/` 的链接全部命中
- [ ] `testing/README.md` 域索引表、因子表、桥梁表中的文件引用全部命中
- [ ] `SKILL.md` testing/ Directory 节引用与 README.md 一致且全部命中
- [ ] `cross-cutting/` 引用命中
- [ ] DANGLING = 0

## 4. Codex 审计 0 P0

- [ ] 已用 `checklists/codex-audit-prompt.md` 跑过至少一次 Codex 审计
- [ ] P0 问题数量 = 0（全部修复并回归通过）
- [ ] P1 问题已登记排期或修复
- [ ] 审计输出已归档（附在 PR/提交说明中）

## 5. 风险评分全覆盖

- [ ] 每个 `domains/*.md` 顶部含风险评分 blockquote
- [ ] 格式统一：`变更率 X/5 × 缺陷密度 Y/5 = Z/25（{低/中/中高/高}）`
- [ ] 评分依据可追溯（变更率←版本delta变更密度；缺陷密度←known-bugs/业界 bug 面）

## 6. 双等价类就位

- [ ] `equivalence-classes/sqlstate-expectation.md`：SQLSTATE 按 A 容忍 / B 关注点 / C 工具层 三分类
- [ ] `equivalence-classes/metamorphic-relations.md`：元变关系 MR1–MR{N}（覆盖 NoREC/PQS/TLP/EET/CERT/SONAR/JIR）
- [ ] 每个 `domains/*.md` §3 期望 SQLSTATE 按 A/B/C 对齐
- [ ] 危险组合行映射到至少一条 MR 或 oracle

## 7. 桥梁层就位

- [ ] `scenario-generation-guide.md`：语法×因子×等价类组合方法论（广度 pairwise + 深度全 EC）+ 正确性护栏
- [ ] `oracle-mapping.md`：oracle×域×因子×EC 映射矩阵 + 按 bug 类型/域选 oracle
- [ ] `ec-generation-strategy.md`：EC→生成器采样策略（边界±1/加权/错误定向/特殊值/MR配对）
- [ ] `coverage-measurement.md`：覆盖率实测 + 反馈闭环
- [ ] `known-bugs.md`：已知 bug 清单（sqlancer / DBMS upstream），标注域×因子×oracle

## 8. SKILL.md 引用同步

- [ ] `SKILL.md` 含 `### testing/ Directory (Test Design Knowledge Base)` 节
- [ ] 该节引用的文件清单与 `testing/README.md` 域索引/因子/桥梁表一致
- [ ] 域数量、因子数量、等价类数量描述与实际文件数一致
- [ ] See Also 节 `references/` 与 `testing/` 描述同步更新

---

## 交付判定

- 8 大项全部勾选 → 可交付
- 任一未勾选 → 不可交付，标注阻塞项并回到对应 checklist 修复

| 项 | 状态 | 阻塞原因（若有） |
|----|------|----------------|
| 1 references 覆盖 | ☐ | |
| 2 testing 四层 | ☐ | |
| 3 悬空引用 | ☐ | |
| 4 Codex 0 P0 | ☐ | |
| 5 风险评分 | ☐ | |
| 6 双等价类 | ☐ | |
| 7 桥梁层 | ☐ | |
| 8 SKILL.md 同步 | ☐ | |

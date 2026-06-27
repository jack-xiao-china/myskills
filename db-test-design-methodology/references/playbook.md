# DBMS Testing Skill 优化方法论 Playbook

> 来源：pg183-SQL-skill 9 阶段优化实践 + 两轮 Codex 独立审计 + P0–P3 全落地，
> 复用于 mysql8-skill / gaussdb-sql / gaussdb-m-compatibility 四个已建 skill。
> 目标：为任意 DBMS 测试 skill 的构建与优化提供可复用的方法论系统。
> 配套文件：`four-layer-architecture.md` / `domain-template.md` / `factor-catalog.md` /
> `equivalence-class-system.md` / `scenario-generation.md` / `codex-audit-loop.md` /
> `execution-protocol.md`。

---

## 0. 一句话方法论

**官方源驱动 + 风险驱动双轴分类，四层架构（语法/域/因子/等价类）+ 策略桥梁，
Codex 交叉审计闭环，P0→P3 优先级批次 subagent 执行。**

四层互补不重复：语法层管"合法"，特性域管"可预期"，因子管"维度完整"，
等价类管"深度覆盖"。桥梁层把等价类接到生成器与 oracle，闭环到覆盖率与已知 bug。

---

## 1. 优化阶段模型（9 阶段）

| 阶段 | 动作 | 产出 | 经验 |
|------|------|------|------|
| 1 语法层覆盖审计 | 提取官方全量命令清单 → diff 现有 references → 找遗漏 | 覆盖率矩阵 | 用 PDF TOC 正则提取命令名；diff 出缺口后按 P0–P3 批次补建 |
| 2 测试层搭建（doc-driven） | 建 testing/ 四层：domains/factors/equivalence-classes/version-delta | 域骨架 + EC 总线 | 域按官方章节切分；7 节模板（语义/因子/EC/边界/组合/版本/关联命令） |
| 3 跨域复用 | ≥2 域出现的因子抽到 factors/；EC 分类抽到 equivalence-classes/ | 共用因子库 + EC 总线 | 域 §2 引用共用因子指针；避免重复定义 |
| 4 场景生成方法论 | 语法因子 × 语义因子 × 等价类组合；广度 pairwise + 深度全 EC | scenario-generation-guide | 三层对比表（语法/语义/等价类）澄清概念；护栏清单保证正确性 |
| 5 Codex 独立审计 | 只读沙箱让 Codex 审计覆盖/分类/Synopsis 准确性 | 审计报告 + P0–P3 缺陷 | Codex 发现自审漏掉的 P0 事实错误（如 TRUNCATE/MERGE 描述） |
| 6 风险驱动转身 | doc-driven → risk-driven；补高风险缺域 + 关键因子 | 高风险域 + 关键因子 + 跨切层 | 按业界 bug 密度补域（优化器/崩溃/DDL并发/完整性）；按 bug profile 拆域 |
| 7 因子 populate + pairwise + 风险加权 | 域 §2 因子提升到 factors/；pairwise 实例化；全域风险评分 | 因子库 + pairwise 表 + 风险分 | 风险分 = 变更率 × 缺陷密度，排序回归优先级 |
| 8 策略 + 覆盖层 | EC→生成器采样策略；覆盖率实测 + 反馈闭环 | ec-generation-strategy + coverage-measurement | 策略层桥接 EC 与生成器；覆盖率 5 维 + 反馈闭环 |
| 9 二轮 Codex 审计 + P0–P3 | Codex 再审 → 全落地 | 域 + 因子 + MR + 案例库 | 每轮优化后必经 Codex 复审；mutation score + known-bugs 是终极证据 |

阶段非严格串行：阶段 5/9 的 Codex 审计可在任意阶段插入；阶段 6 的风险驱动可与阶段 2 并行预研。
关键节点是"每轮优化后必审"。

---

## 2. 架构原则（四层 + 桥梁 + 跨切）

详见 `four-layer-architecture.md`。要点：

```
L0 语法层 references/       命令 synopsis + 约束 + 边界 + 示例（保证写得对）
L1 特性域 testing/domains/  行为语义 + 因子 + EC + 边界 + 组合 + 版本 + 关联命令
L2 因子 testing/factors/    跨域输入维度（≥2 域复用即抽离）
L3 等价类 testing/equivalence-classes/  双体系：输出驱动(SQLSTATE A/B/C) + 行为驱动(MR)
L4 版本delta testing/version-delta/     changelog → 域 → 测试重点
跨切层 testing/cross-cutting/           错误码总表（非特性域）
桥梁层 scenario-generation-guide / oracle-mapping / ec-generation-strategy / coverage-measurement / known-bugs
```

**原则**：
- 渐进式披露：SKILL.md 速查 → references synopsis → testing 域 → PDF 兜底。
- 双向引用闭合：域 §7 反查 references，references See Also 正查域，0 悬空。
- 跨切目录（如错误码）不伪装成特性域，升为独立 cross-cutting 层。

---

## 3. 分类原则

### 3.1 双轴分类
- **doc-driven 轴**：按官方文档章节切分（保证覆盖可记账、与官方对齐）。
- **risk-driven 轴**：按业界 bug 密度补高风险域（保证测得准）。
- 两者并存：doc-driven 域在前，risk-driven 域在后并标注种子来源（论文/oracle）。
- 实践：pg183 21 域 = 13 doc-driven + 4 risk-driven + 3 mvcc 拆分 + catalog-views + connection-lifecycle；
  mysql8 18 域 = 6 MySQL 特有 + 8 通用行为 + 3 通用补建 + catalog + connection；
  gaussdb-sql 16 域 = 10 PG 通用适配 + 6 GaussDB 特有。

### 3.2 域粒度
- 按 **bug profile** 切分：若一域内多主题 bug profile 不同（如 mvcc 的可见性/调度/写冲突），
  拆为多域。pg183 拆 3 子域；mysql8/gaussdb-sql 选择合并回单索引域（设计选择，文档说明）。
- 跨切目录（如错误码）不伪装成特性域，升为独立 cross-cutting 层。
- 每域加**风险评分**（变更率 × 缺陷密度，1–5 各维）排序优先级。

### 3.3 域文件 7 节模板（强制）
详见 `domain-template.md`：
```
§1 特性语义   §2 测试因子（含共用因子指针+等价类归类行）
§3 等价类与期望行为（因子×EC×代表值×期望行为/SQLSTATE）
§4 边界值     §5 组合覆盖建议（pairwise+危险组合）§6 版本delta §7 关联命令
```

---

## 4. 因子设计原则

详见 `factor-catalog.md`。

### 4.1 抽离标准
- 在 ≥2 域反复出现 → 抽到 factors/ 单点维护。
- 域 §2 改为引用指针，不重复定义。

### 4.2 必备因子清单（25 项目录，详见 factor-catalog.md）
通用 21 因子（类型/输入/函数/索引/并发/数据/语句/环境 8 类）+ DB 特有因子
（MySQL: storage-engine/binlog-format/charset-collation/index-type；GaussDB: storage-engine/distribute-strategy/oracle-compat-level）。

### 4.3 正交性 + 粒度
- 验证因子正交（如 privilege×isolation 耦合、volatility×parallel-safety 相关需注明）。
- 重叠因子显式标注层次差异（如 text-encoding 字节级 vs locale-encoding 会话级，双向交叉引用）。
- 粒度一致：每因子文件四段（定义+取值域带源+等价类+跨域表现表）。

---

## 5. 等价类设计原则

详见 `equivalence-class-system.md`。

### 5.1 双体系互补
| 体系 | 驱动 | 判定 | 适用 |
|------|------|------|------|
| sqlstate-expectation | 输出驱动 | "应报错是否报对" → A 容忍/B 关注/C 工具层 | 所有 oracle 错误处理路径 |
| metamorphic-relations | 行为驱动 | "应等价却不等价" → B（违反=bug） | NoREC/PQS/TLP/EET/CERT |

### 5.2 EC 表四类覆盖
每因子 EC 须含：① 正常类 ② 边界类（±1）③ 错误类（SQLSTATE）④ 特殊值类（NULL/NaN/空）。

### 5.3 元变关系（MR）设计
- 每条 MR：源查询 ≡ 衍生查询 + 等价前提 + 违反→bug 映射 + 关联 oracle。
- 必备 MR1–MR16：TLP/NoREC/PQS/CERT/EET/JOIN 重排/子查询拉平/UNION 交换/NULL 语义/CTE 内联/窗口函数。
- 扩展 MR17–MR18：分布式等价 / Oracle 兼容等价（GaussDB）/ 存储引擎等价 / 字符集等价（MySQL）。
- 等价前提强制：同快照/隔离级/locale、无 VOLATILE、无并发写、表达式真等价。

---

## 6. 覆盖策略原则

详见 `scenario-generation.md`。

- **广度**：pairwise（t=2）跨因子组合 + 危险组合强制保留（不靠 pairwise 选中）。
- **深度**：每关键因子走全 EC（正常+边界+错误+特殊值）。
- **oracle 映射**：oracle × 域 × 因子 × EC 矩阵 + 按 bug 类型选 oracle + 危险搭配。
- **EC→生成器策略**：边界±1/加权采样/错误定向/特殊值枚举/组合/MR 配对（6 策略）。
- **覆盖率实测**：因子广度/EC深度/危险组合/MR覆盖/mutation score 五维 + 反馈闭环。
- **已知 bug 案例库**：真实 bug 归档，验证 oracle 有效性 + mutation 变异源。

---

## 7. 执行方法（Codex 闭环 + subagent 批次）

详见 `codex-audit-loop.md` 与 `execution-protocol.md`。

### 7.1 Codex 独立审计
- 只读沙箱（`sandbox: read-only`），cwd 指向 skill。
- 让 Codex 实际读文件 + pdftotext 核验，要"有证据的结论"。
- 每轮优化后必经 Codex 复审——自审会漏 P0 事实错误。

### 7.2 P0→P3 优先级批次 + subagent 并行
- 按投入产出比 × 风险缺口排 P0/P1/P2/P3。
- 每批内文件独立 → subagent 并行；批间顺序执行。
- 每个 subagent 给：权威源 + 目标文件 + 命令/因子清单 + 格式范本 +
  "不修改其他文件"约束。

### 7.3 权威源提取
- PDF 全量 pdftotext 到 /tmp 缓存，grep + sed 定位。
- 命令清单从 TOC 正则提取（注意短命令如 DO/SET，提取脚本要放宽）。
- Synopsis 抽查与 PDF 原文逐项比对（Codex 做 10 条样本）。
- MySQL 无单一 PDF——用官方手册 HTML（WebFetch 或本地镜像）。

### 7.4 引用闭合
- 重命名/移动用 sed 全量替换引用；保留旧文件为索引兼容既有引用。
- 最后用脚本做悬空引用检查（0 dangling 才算完）。

---

## 8. DBMS 适配要点

### 8.1 PostgreSQL 派生 DBMS（GaussDB-A/openGauss）
- pg183 playbook 直接适用：复用 21 因子 + MR1–MR16 + sqlstate A/B/C 骨架。
- 叠加特有域：storage-engine（Astore/Ustore/盘古）、distributed、oracle-compat、masking、audit-policy。
- 叠加特有因子：storage-engine / distribute-strategy / oracle-compat-level。
- 叠加特有 MR：MR17 分布式等价（单节点 vs 多节点结果一致）、
  MR18 Oracle 兼容等价（Oracle 语义 vs PG 语义结果一致）。
- 错误码：PG 派生 SQLSTATE；oracle-compat 域的 ORA-xxxxx 形态单独标注。

### 8.2 原生 SQL DBMS（MySQL 8.4）
- 复用 21 因子大部分；新增 4 特有因子：storage-engine / binlog-format /
  charset-collation / index-type。
- MySQL 特有域：storage-engine / innodb-locking / charset-collation /
  binlog-replication / json / privilege（MySQL 无 RLS，以 privilege 替代）。
- 隔离级无 SSI（Serializable 用锁实现），isolation-level 因子去 SSI 分支。
- 错误码双轨：SQLSTATE（5 字符）+ MySQL error number（整数），
  sqlstate-expectation 需兼容两套（如 23000/1062、40001/1213）。

### 8.3 兼容模式 DBMS（GaussDB-M MySQL 兼容）
- 不用全量 4 层模型，用降维的 3 层兼容模型：L0 兼容性约束 / L1 compat-EC / L2 compat-factors。
- 5 类 EC：EC1 完全支持 / EC2 部分支持 / EC3 不支持 / EC4 行为差异 / EC5 替代方案。
- 测试维度只有两类：行为一致性（EC1/EC4）+ 兼容性边界（EC2/EC3/EC5）。
- 非目标：性能、并发上限、存储引擎内部、GaussDB 扩展语法正确性。

### 8.4 错误码体系差异
| DBMS | 体系 | 适配 |
|------|------|------|
| PostgreSQL | SQLSTATE（5 字符） | sqlstate-expectation 单轨 |
| GaussDB-A | PG 派生 SQLSTATE + Oracle ORA-xxxxx | 双标注，oracle-compat 单独 |
| MySQL | SQLSTATE + MySQL error number | 双轨，容忍集同时登记两套 |
| GaussDB-M | MySQL error number 为主 | compat-EC 模型内联 |

---

## 9. 经验教训（避坑 10 条）

1. **自审会漏 P0 事实错误**——必须用 Codex 独立审计交叉验证
   （pg183 的 TRUNCATE/MERGE 描述错就是 Codex 发现的）。
2. **doc-driven 易掩盖 risk 缺口**——覆盖 100% 不等于测得准，
   必须补 risk-driven 高风险域（优化器/崩溃/DDL并发/完整性）。
3. **EC 输出驱动 ≠ 行为驱动**——SQLSTATE 容忍集管"误报错"，
   元变关系管"逻辑不等价"，缺一不可。
4. **因子正交性不能假设**——重叠因子（text×locale）必须显式标注层次差异。
5. **pairwise 不能只描述**——必须实例化真表，否则测试设计师仍要自建。
6. **重命名/移动要保留索引兼容**——mvcc 拆分后原文件保留为指针，
   避免大规模改引用。
7. **版本 delta 不能留"待提炼"占位**——占位 = 域文件与 version-delta 脱节，
   必须回流填实。
8. **每轮优化后必经 Codex 复审**——skill 是演化的，每阶段都要外部验证。
9. **PDF 提取注意短命令**——DO/SET 等被 `len>=4` 过滤漏掉，提取脚本要放宽。
10. **悬空引用检查必做**——重命名/移动后用脚本验证 0 dangling 才算闭环。

---

## 10. 四 skill 实践校验结果

| Skill | DBMS | 架构 | 域数 | 因子数 | MR | Codex 评分 |
|-------|------|------|------|--------|----|----|
| pg183-SQL-skill | PostgreSQL 18.3 | 全 4 层 | 21+1 索引 | 21 | MR1–16 | 8.7/10（2 轮） |
| mysql8-skill | MySQL 8.4 | 全 4 层 | 18+1 索引 | 25（21+4） | MR1–18 | 8.7/10 |
| gaussdb-sql | GaussDB-A | 全 4 层（PG 派生） | 16 | 24（21+3） | MR1–18 | 8.1/10 |
| gaussdb-m-compatibility | GaussDB-M | 3 层兼容降维 | — | ~10 | 5 EC | 9/10 |

结论：方法论在不同 DBMS 形态（原生/派生/兼容）下均可落地，
关键变量是"全 4 层 vs 兼容降维"与"特有域/因子/MR 的增量"。

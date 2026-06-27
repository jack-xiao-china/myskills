# 7 节域模板 + 风险评分

> 配套：`playbook.md` §3.3 / `four-layer-architecture.md` L1 / `factor-catalog.md` /
> `equivalence-class-system.md`。空模板见 `templates/domain-template.md`。
> 验证：pg183 21 域 / mysql8 18 域 / gaussdb-sql 16 域均用此模板。

## 0. 一句话

每域一文件闭合：**特性语义 + 测试因子（含共用因子指针+等价类归类行）+
等价类与期望行为 + 边界值 + 组合覆盖（pairwise+危险组合）+ 版本delta + 关联命令**。
风险评分排序回归优先级。

## 1. 风险评分（写在文件开头）

```
风险评分：变更率(1-5) × 缺陷密度(1-5) = N/25
- 变更率：该域近 3 个大版本的行为变更次数（changelog 频度）
- 缺陷密度：业界/上游 bug tracker 中该域相关 bug 密度
排序：≥16 高危 / 9–15 中危 / ≤8 低危
```

示例（pg183）：
- query-optimization：5×5=25（NoREC/PQS/TLP 高频 bug 源，每版变更）
- crash-recovery：4×5=20（PG18.x crash 修复，WAL 变更）
- ddl-dml-concurrency：4×4=16（DDLumos/ATC25，每版调整）
- data-integrity：3×4=12（CERT oracle，约束 bug 中频）
- catalog-views：3×2=6（PG18 新视图，bug 低频）

风险分用于：决定哪些域先建、哪些因子先 populate、pairwise 实例化优先选哪些域。

## 2. 7 节模板（强制）

```markdown
# {特性域}（官方章节：Ch N）

> 风险评分：变更率(1-5) × 缺陷密度(1-5) = N/25（高危/中危/低危）

## 1. 特性语义
{该域解决什么问题、核心行为、与相邻域边界、官方章节锚点}

## 2. 测试因子
| 因子 | 取值域 | 来源 | 共用因子指针 | 等价类归类 |
|------|--------|------|------------|----------|
| {因子名} | {取值} | {官方章节/源} | factors/{factor}.md（若已抽离） | {A/B/C 或 EC1-5} |
（≥2 域复用因子指向 factors/；单域因子就地定义）

## 3. 等价类与期望行为
| 因子 | 等价类 | 代表值 | 期望行为/SQLSTATE |
|------|--------|--------|-----------------|
（每因子 EC 须含四类：正常/边界(±1)/错误(SQLSTATE)/特殊值(NULL/NaN/空)）

## 4. 边界值
{每因子的 ±1 边界 + 类型极限值 + 语法边界}

## 5. 组合覆盖建议
- pairwise 重点（t=2 跨因子组合，指向 factors/ 实例化表）
- 危险组合强制保留（不靠 pairwise 选中，列出高频假阳性源）
- 正交表引用

## 6. 版本 delta
| 版本 | 变更类型 | 测试重点 |
|------|--------|---------|
（不留"待提炼"占位；回流填实，指向 version-delta/<db>-changelog.md）

## 7. 关联命令
| references 文件 | 命令 | 反查锚点 |
|---------------|------|--------|
（双向引用闭合：§7 反查 references，references See Also 正查域）
```

## 3. 各节填充要点

### §1 特性语义
- 一段话讲清：该域解决什么问题 + 核心行为 + 与相邻域边界。
- 锚点：官方章节号（PG Ch N / MySQL Manual 章 / GaussDB 文档章节）。
- 不展开语法——那是 L0 职责。

### §2 测试因子
- 必须含"共用因子指针"列：≥2 域复用因子指向 `factors/<factor>.md`，不重复定义。
- 必须含"等价类归类"列：每因子的 EC 归类（A/B/C 或 EC1–5），指向 §3。
- 单域因子就地定义取值域，不抽到 factors/。
- 因子数达工程下限：关键域 ≥10，一般域 ≥6（pg183 实测：索引 11、分区 11、FTS 10）。

### §3 等价类与期望行为
- 每因子 EC 须含四类：① 正常类 ② 边界类（±1）③ 错误类（SQLSTATE/双轨错误码）
  ④ 特殊值类（NULL/NaN/空串/空集）。
- 期望行为列：成功语义或错误码（按 `equivalence-classes/sqlstate-expectation.md`
  的 A/B/C 归类）。
- MySQL 用双轨（SQLSTATE + error number）；GaussDB oracle-compat 域 ORA 形态单独标注。

### §4 边界值
- 每因子的 ±1 边界（如 INT 最大值±1、VARCHAR 长度极限±1）。
- 类型极限值（如 FLOAT 精度极限、TIMESTAMP 范围端点）。
- 语法边界（如标识符长度上限、参数个数上限）。

### §5 组合覆盖建议
- pairwise 重点：指向 `factors/` 或本域实例化的 t=2 正交表（不能只描述，必须实例化）。
- 危险组合：列出高频假阳性源，强制保留（不靠 pairwise 选中）。
  示例（mysql8 innodb-locking）：RR + 间隙锁 + 范围扫描 = 死锁热点；
  charset-collation：utf8mb4_bin vs utf8mb4_0900_ai_ci 影响 DISTINCT 等价性。

### §6 版本 delta
- 表行：版本 | 变更类型（新增/行为变更/废弃/参数调整）| 测试重点。
- 不留"待提炼"占位——占位 = 域与 version-delta 脱节（playbook 经验 7）。
- 指向 `version-delta/<db>-changelog.md` 的对应行。

### §7 关联命令
- 表行：references 文件 | 命令 | 反查锚点（域内哪节用到该命令）。
- 双向引用闭合：references 文件 See Also 正查本域，本域 §7 反查 references。

## 4. 域粒度决策

按 **bug profile** 切分，不按语法分类切分：

| 场景 | 决策 | 实例 |
|------|------|------|
| 一域内多主题 bug profile 不同 | 拆多域 | pg183 mvcc 拆 3 子域（可见性/锁/写冲突） |
| 同主题 bug profile 同质 | 合并单索引域 | mysql8/gaussdb-sql mvcc 合并回单域 |
| 跨所有域的总表（错误码） | 升跨切层，不建特性域 | cross-cutting/error-codes.md |
| DB 无此特性 | 跳过该域，文档说明 | mysql8 无 RLS，以 privilege 替代 |

## 5. 风险驱动补域（playbook 阶段 6）

doc-driven 域覆盖 100% ≠ 测得准。必须按业界 bug 密度补 risk-driven 域：

| 风险域 | bug 密度来源 | oracle |
|--------|------------|--------|
| 查询优化器变换 | NoREC/PQS/TLP/JIR/SONAR 论文 | NoREC/PQS/TLP |
| 崩溃恢复 | PG18.x crash 修复 / WAL | — |
| DDL×DML 并发 | DDLumos/ATC25 | — |
| 数据完整性 | CERT oracle | CERT |

pg183/mysql8/gaussdb-sql 均补这 4 域；risk-driven 域标注种子来源（论文/oracle）。

## 6. 自检清单

- [ ] 7 节齐全（语义/因子/EC/边界/组合/版本/关联命令）。
- [ ] 风险评分写在文件头。
- [ ] §2 共用因子指向 factors/，不重复定义。
- [ ] §2 含"等价类归类"列。
- [ ] §3 每因子 EC 含四类（正常/边界/错误/特殊值）。
- [ ] §5 pairwise 已实例化真表，不只描述。
- [ ] §5 危险组合强制保留，列出高频假阳性源。
- [ ] §6 无"待提炼"占位，指向 version-delta。
- [ ] §7 双向引用闭合（references See Also 正查本域）。
- [ ] 因子数达工程下限（关键域 ≥10）。

# 覆盖率实测方法（coverage-measurement）

> 把 `scenario-generation-guide.md` §7 的**声明式指标**（因子广度≥80% 等）转为**可测量的覆盖率统计方法**。
> 本文件回答：sqlancer 跑完后，如何从生成日志反推实际命中了哪些因子/EC/危险组合/MR，并输出未覆盖清单。
>
> 上游：`scenario-generation-guide.md` §7 指标、`equivalence-classes/sqlstate-expectation.md`、
> `equivalence-classes/metamorphic-relations.md`、各域 `domains/<area>.md` §3 EC 表、§5 危险组合。
> 下游：`ec-generation-strategy.md` §6 反馈闭环（未覆盖 → 调整采样权重）。

---

## §1 测量维度

`scenario-generation-guide.md` §7 给出 6 项声明式指标，本文件聚焦其中 4 项**可从生成日志反推**的维度：

| 维度 | 定义 | 对应 §7 指标 | 测量来源 |
|------|------|------------|---------|
| **因子覆盖广度** | 被测特性因子被覆盖比例 | 因子覆盖广度 ≥80% | 解析生成的 SQL 命中的因子标签 |
| **EC 覆盖深度** | 关键因子 EC 被覆盖比例（含边界/错误类） | EC 覆盖深度 ≥90% | 解析生成的 SQL 命中的 EC 标签 |
| **危险组合命中率** | `scenario-generation-guide.md` §3.3 危险组合被命中比例 | 危险组合命中率 100% | 模式匹配危险组合清单 |
| **元变关系覆盖率** | `metamorphic-relations.md` MR1–MR14 被测比例 | （§7 未列，本文件补） | 解析 oracle 类型与配对查询 |
| **mutation score（变异检出率）** | 已知 bug 模式注入变异后，测试集检出的比例 | （§7 未列，本文件补） | PG commit log 中优化器/MVCC/约束相关 bug fix 提取变异模式；手工构造变异 SQL 场景或 mutation testing 框架（如 Mull for C） |

> 其余 2 项（语法合法率 100%、期望可查率 100%、归类一致率 100%）属**护栏**，
> 由 `scenario-generation-guide.md` §4 三层校验保证，不在本文件统计范围；本文件只测"生成出来的 SQL 覆盖了什么"。

> **mutation score 补充说明**：前 4 维回答"测了什么"（覆盖广度/深度/危险组合/MR），mutation score 回答"测的能不能检出已知 bug"。
> 从 PG commit log 中优化器/MVCC/约束相关 bug fix 提取变异模式，注入变异后看测试集是否报警（oracle 报不一致或 SQLSTATE 触发）。
> 初期阈值 ≥60%，是验证 oracle 有效性的终极证据——覆盖率再高，若检不出已知 bug，oracle 即失效。

---

## §2 测量方法

### §2.1 总体流程

```
sqlancer --log-each-select <dir>   →  每条 SQL 落盘
        ↓
解析器（正则 + AST 标注）          →  每条 SQL 打上 域/因子/EC 标签
        ↓
覆盖矩阵累加                       →  域 × 因子 × EC → 是否命中
        ↓
输出覆盖率报告 + 未覆盖清单        →  回流 ec-generation-strategy §6
```

### §2.2 步骤分解

**Step 1 — 提取生成的 SQL**
- 启用 sqlancer `--log-each-select <目录>`，每条 select 写一份日志文件（含 SQL 文本与命中表/列）。
- 对 DDL/DML 类生成器，启用对应日志选项（如 `--log-each-failure` 抓错误路径）。

**Step 2 — 解析每条 SQL 命中的因子/EC**
- **正则标注**：对结构稳定的因子（如 `USING\s+(btree|hash|gist|gin|brin|spgist)` 命中 access-method 因子）用正则。
- **AST 标注**：对语义因子（如表达式索引的 function-volatility 需识别表达式内函数的 volatility）用 SQL AST 解析（pg-query-parport 或类似解析器）。
- 每条 SQL 标注为 `{域, [(因子, EC)], SQLSTATE(若报错), oracle类型}`。

**Step 3 — 累计覆盖矩阵**
- 维护 `域 × 因子 × EC` 三维布尔矩阵（命中即置 true）。
- 对危险组合：维护 `危险组合ID → 命中次数`（子串/模式匹配）。
- 对 MR：维护 `MRID → 命中次数`（按 oracle 类型与配对查询结构识别）。

**Step 4 — 输出未覆盖清单**
- 对每个域，列出 `因子未覆盖`、`EC 未覆盖（含边界/错误/特殊值子类）`、`危险组合未命中`、`MR 未测`。
- 清单格式见 §3.4。

### §2.3 危险组合命中判定

用 `scenario-generation-guide.md` §3.3 危险组合清单做**模式匹配**（子串 + 结构模式）：

| 危险组合 | 模式匹配规则 | 命中即 +1 |
|---------|------------|----------|
| FORCE RLS + 0 policy + owner | `ALTER TABLE .* FORCE ROW LEVEL SECURITY` 且无 `CREATE POLICY` 于同表 | ✓ |
| 仅 restrictive 无 permissive | `CREATE POLICY .* AS RESTRICTIVE` 无同表 permissive | ✓ |
| 表达式索引 + 非 IMMUTABLE | `CREATE INDEX .* \(` 且表达式含 STABLE/VOLATILE 函数 | ✓ |
| hash 索引 + 范围查询 | `USING hash` 且查询含 `<`/`>`/`BETWEEN` | ✓ |
| UNIQUE 约束缺分区键列 | `UNIQUE \(` 列集 ⊄ 分区键列 | ✓ |
| 分区无匹配无 DEFAULT | `PARTITION OF` 且无 `DEFAULT` 分区 | ✓ |
| SSI 并发写依赖 | 隔离级 `SERIALIZABLE` 且并发 INSERT/UPDATE 同行 | ✓ |
| 中文 locale + 错误匹配 | `SET lc_messages TO 'zh_CN'` 且触发 SQLSTATE | ✓ |
| IMMUTABLE 误标 | `CREATE FUNCTION .* IMMUTABLE` 且函数体含 VOLATILE 操作 | ✓ |
| 非 LEAKPROOF + RLS 索引扫描 | RLS 启用 + 索引扫描 + 函数非 LEAKPROOF | ✓ |

> 完整清单见 `scenario-generation-guide.md` §3.3；本表给出匹配规则示例。

### §2.4 MR 覆盖判定

按 oracle 类型与配对查询结构识别 MR：

| MR | 识别规则 |
|----|---------|
| MR1 | TLP oracle，WHERE 三分拆查询出现 |
| MR3 | NoREC oracle，优化路径 + 逐行路径配对 |
| MR4 | PQS oracle，部分索引 + 谓词组合 |
| MR5 | CERT oracle，约束满足/违反 INSERT 对 |
| MR6 | EET oracle，等价表达式对 |
| MR11 | JIR oracle，JOIN 重排对 |
| MR14 | CODDTEST oracle，`IS NULL` ∪ `IS NOT NULL` 对 |

其余 MR（MR2/MR7–MR10/MR12/MR13）按各自 oracle 类型与查询结构识别，规则同上模式。

---

## §3 覆盖率字典（统一术语）

为避免"覆盖"一词多义，本节固定术语：

| 术语 | 公式 | 说明 |
|------|------|------|
| **因子覆盖** | (被命中因子数 / 该域因子总数) | 一个因子被**任意 EC** 命中即算覆盖 |
| **EC 覆盖** | (被命中 EC 数 / 该域 EC 总数) | 一个 EC 被任意用例命中即算覆盖；分母含正常+边界+错误+特殊值全部 EC |
| **EC 子类覆盖** | (被命中某子类 EC 数 / 该子类 EC 总数) | 单独统计边界类/错误类/特殊值类，便于发现"只覆盖正常类" |
| **t-way 组合覆盖** | (命中的 t 元组数 / 全部 t 元组数) | t=2 即 pairwise；分母 = Π(各因子代表值数) 的 t 元组合计 |
| **危险组合命中率** | (命中危险组合数 / 危险组合清单总数) | 清单见 `scenario-generation-guide.md` §3.3 |
| **MR 覆盖率** | (被测 MR 数 / MR 总数) | 分母 14（MR1–MR14） |
| **SQLSTATE 归类覆盖** | (被触发并归类的 SQLSTATE 类数 / 域 §3 声明 SQLSTATE 总数) | 验证 A/B/C 归类是否在实际错误中被验证 |

### §3.1 覆盖矩阵结构

```
域 = datatypes
因子 = numeric-precision
  EC = 正常类       → 命中: true  (12 条)
  EC = 边界类 ±1    → 命中: true  (3 条)
  EC = 超精度错误   → 命中: false (0 条) ← 未覆盖，回流
  EC = 特殊值 NaN   → 命中: true  (2 条)
因子 = text-length
  ...
```

### §3.2 笛卡尔 vs pairwise 分母

- **笛卡尔分母**：因子集小（≤3 因子，每因子 ≤4 代表值）时，分母 = Π 代表值数。
- **pairwise 分母**：因子集大时，分母 = 全部 t=2 元组数（ACTS/CTVJ 工具可算）。
- 危险组合**不计入 pairwise 分母**，单列 100% 命中要求。

### §3.3 加权覆盖率（可选）

简单计数会因正常类用例多而虚高，可选加权：

```
加权EC覆盖 = Σ(被命中EC的权重) / Σ(全部EC的权重)
```

权重建议：正常类 1、边界类 2、错误类 3、特殊值类 2（错误/边界更值钱）。
本文件默认用**不加权**计数，加权仅作辅助指标。

### §3.4 未覆盖清单格式

```
== 未覆盖清单（域: datatypes）==
[因子] numeric-precision
  - EC: 超精度错误 (期望 22003)  ← S3 定向补强
  - EC: 算术溢出 (期望 22003)    ← S3 定向补强
[因子] timestamp-range
  - EC: 4714 BC 越界 (期望 22008) ← S1 边界补强
[危险组合] 未命中: hash 索引 + 范围查询
[MR] 未测: MR4 (PQS), MR5 (CERT)
== 建议回流动作 ==
- numeric-precision 超精度: ec-generation-strategy S3，提升错误类权重
- timestamp 越界: ec-generation-strategy S1，补 4714 BC 边界三元组
- hash+范围: ec-generation-strategy S5，强制保留组合矩阵行
```

---

## §4 工具建议

### §4.1 t-way 组合统计工具

| 工具 | 用途 | 关联 |
|------|------|------|
| **ACTS** (NIST) | 生成 pairwise/t-way 组合矩阵，输出覆盖元组 | S5 策略落地 + §3.2 分母计算 |
| **CTVJ** | t-way 组合覆盖统计（给定用例集反算 t-way 覆盖率） | §3.2 实测覆盖率 |
| **AllPairs/PICT** | 轻量 pairwise 生成 | S5 策略落地 |

### §4.2 sqlancer 跑后统计脚本

复用 `scripts/classify-tool-errors.py` 的思路（按 SQLSTATE 分类错误），扩展为覆盖率统计：

```
sqlancer --log-each-select ./logs/
python scripts/measure_coverage.py ./logs/ --domain datatypes --output report.md
```

`measure_coverage.py` 职责：
1. 扫描 `./logs/` 每条 SQL 文件。
2. 正则 + AST 标注每条 SQL 的 {域, 因子, EC, SQLSTATE, oracle}。
3. 累加覆盖矩阵（§3.1 结构）。
4. 模式匹配危险组合清单（§2.3）。
5. 识别 MR 命中（§2.4）。
6. 输出覆盖率报告 + 未覆盖清单（§3.4 格式）。

> 关联 `scripts/classify-tool-errors.py`：该脚本已实现 SQLSTATE 分类逻辑，本脚本复用其分类骨架，
> 扩展为"因子/EC 标注 + 覆盖矩阵"而非仅按 SQLSTATE 分类。

### §4.3 AST 解析器选择

- **pg-query-parport**（PostgreSQL 原生 parser，最准）：适合语义因子标注（function-volatility、表达式形态）。
- **libpg_query** / **pglast**（Python 绑定）：轻量，适合正则不足时的结构识别。
- 正则优先：对结构稳定的因子（access-method、CONCURRENTLY 等）正则足够，避免引入 AST 依赖。

---

## §5 指标阈值

对照 `scenario-generation-guide.md` §7，本文件给出可测量的阈值与不达标处置：

| 指标 | 阈值 | 不达标处置 |
|------|------|----------|
| 因子覆盖广度 | ≥80% | 未覆盖因子 → 在 `ec-generation-strategy.md` S2 提升其采样权重 |
| EC 覆盖深度 | ≥90% | 未覆盖 EC → 按子类（边界/错误/特殊值）定向补强：S1/S3/S4 |
| 危险组合命中率 | **100%** | 未命中 → 在 S5 强制保留矩阵行（pairwise 之外单列） |
| MR 覆盖率 | ≥70% | 未测 MR → 在 S6 增配对查询，启用对应 oracle（NoREC/PQS/CERT 等） |
| SQLSTATE 归类覆盖 | ≥80% | 未触发 → 在 S3 定向构造触发该 SQLSTATE 的输入 |

> 危险组合 100% 是硬指标（历史假阳性源，不可漏），其余为软指标（达标即止，不追求 100%）。

### §5.1 阈值校验流程

每轮 sqlancer 跑完后：
1. `measure_coverage.py` 输出各项指标实测值。
2. 与本表阈值比对，标记达标/不达标。
3. 不达标项生成回流动作（见 §6）。
4. 达标项归档，进入下一轮（或结束）。

---

## §6 反馈闭环

未覆盖项回流到 `ec-generation-strategy.md` 调整采样策略，驱动下一轮 sqlancer：

```
┌─────────────────────────────────────────────────────────────┐
│  本文件 §3.4 未覆盖清单                                      │
│        ↓                                                     │
│  分类未覆盖项类型：                                           │
│    - 因子未覆盖      → ec-generation-strategy §2 S2 提权重   │
│    - 边界 EC 未覆盖  → ec-generation-strategy §2 S1 补±1     │
│    - 错误 EC 未覆盖  → ec-generation-strategy §2 S3 定向构造 │
│    - 特殊值未覆盖    → ec-generation-strategy §2 S4 枚举     │
│    - 危险组合未命中  → ec-generation-strategy §2 S5 强制保留 │
│    - MR 未测         → ec-generation-strategy §2 S6 增配对   │
│        ↓                                                     │
│  下一轮 sqlancer 运行（按调整后的策略）                       │
│        ↓                                                     │
│  回到本文件 §2 重新测量                                       │
└─────────────────────────────────────────────────────────────┘
```

### §6.1 回流动作映射

| 未覆盖类型 | 回流到 | 调整动作 |
|-----------|--------|---------|
| 因子广度缺口 | `ec-generation-strategy.md` S2 | 提升该因子在加权采样中的权重 |
| EC 深度缺口（边界子类） | S1 | 补该边界的 ±1 三元组 |
| EC 深度缺口（错误子类） | S3 | 定向构造触发该 SQLSTATE 的输入 |
| EC 深度缺口（特殊值子类） | S4 | 全枚举该特殊值集 |
| 危险组合缺口 | S5 | 在 pairwise 矩阵强制保留该组合行 |
| MR 覆盖缺口 | S6 | 增配对查询，启用对应 oracle |
| SQLSTATE 归类缺口 | S3 | 定向构造触发该 SQLSTATE 的输入 |
| fuzzer crash（SIGSEGV/assert failure，非 SQLSTATE 类） | 域文件（检查 crash 涉及的命令路径是否有对应域/EC） | 若 crash 在已有域内但 EC 未覆盖 → 补 EC；若 crash 在无域覆盖的特性 → 补建域；若 crash 涉及新因子 → 补建因子 |

### §6.2 闭环终止条件

- 全部指标达标（§5 阈值）→ 归档当前策略，结束闭环。
- 连续 2 轮不达标且无新未覆盖项出现 → 视为策略层已达极限，需回 `domains/` 检查 EC 定义是否缺失（可能是 EC 表本身漏列，而非采样不足）。
- 达标后仍有零星未覆盖 EC → 记录为"已知未覆盖"，附原因（如该 EC 触发条件 sqlancer 生成器无法构造），不阻塞闭环。

### §6.3 闭环产物

每轮闭环产出：
1. 覆盖率报告（`report.md`，含覆盖矩阵 + 未覆盖清单 + 指标达标状态）。
2. 策略调整记录（追加到 `ec-generation-strategy.md` §6 闭环日志，或单独 `coverage-log.md`）。
3. sqlancer 生成日志归档（`./logs-<轮次>/`），便于回溯。

> 闭环日志与 `sqlstate-expectation.md` / `metamorphic-relations.md` 无直接耦合，
> 但若闭环中发现新假阳性源（如新 SQLSTATE 归类不一致），应回流到 `equivalence-classes/` 更新 EC 定义。

> **fuzzer crash 补充说明**：fuzzer crash 是非 SQLSTATE 类信号（SIGSEGV/assert failure），
> 不走 SQLSTATE 归类通道，揭示的可能是新因子或新 MR 违反模式，而非已知 SQLSTATE 错误。
> 需与 `ec-generation-strategy.md` S1–S6 之外的"crash 定向构造"策略联动：
> 按 crash 涉及的命令路径（如某 DDL/查询结构）定向构造复现用例，再判定归属（补 EC / 补域 / 补因子），
> 不能套用既有 S1–S6 的未覆盖回流模板。

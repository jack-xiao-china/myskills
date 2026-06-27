# 覆盖率实测方法（coverage-measurement）

> 把 `scenario-generation-guide.md` §7 的**声明式指标**（因子广度≥80% 等）转为**可测量的覆盖率统计方法**。
> 本文件回答：sqlancer MySQL provider 跑完后，如何从生成日志反推实际命中了哪些因子/EC/危险组合/MR，并输出未覆盖清单。
>
> 上游：`scenario-generation-guide.md` §7 指标、`equivalence-classes/sqlstate-expectation.md`（MySQL 双轨：SQLSTATE + MySQL errno）、
> `equivalence-classes/metamorphic-relations.md`、各域 `domains/<area>.md` §3 EC 表、§5 危险组合。
> 下游：`ec-generation-strategy.md` §6 反馈闭环（未覆盖 → 调整采样权重）。
>
> **适配范围**：MySQL 8.4（InnoDB / MyISAM / sqlancer MySQL provider 支持的 oracle：TLR / NoREC / HAVING / WHERE / REPLICA 等）。

---

## §1 测量维度

`scenario-generation-guide.md` §7 给出声明式指标，本文件聚焦其中 5 项**可从生成日志反推**的维度：

| 维度 | 定义 | 对应 §7 指标 | 测量来源 |
|------|------|------------|---------|
| **因子覆盖广度** | 被测特性因子被覆盖比例 | 因子覆盖广度 ≥80% | 解析生成的 SQL 命中的因子标签 |
| **EC 覆盖深度** | 关键因子 EC 被覆盖比例（含边界/错误类） | EC 覆盖深度 ≥90% | 解析生成的 SQL 命中的 EC 标签 |
| **危险组合命中率** | `scenario-generation-guide.md` §3.3 危险组合被命中比例 | 危险组合命中率 100% | 模式匹配危险组合清单（MySQL 双轨错误码） |
| **元变关系覆盖率** | `metamorphic-relations.md` MR1–MR14 被测比例 | （§7 未列，本文件补） | 解析 oracle 类型与配对查询（MySQL 等价变形） |
| **mutation score（变异检出率）** | 已知 bug 模式注入变异后，测试集检出的比例 | （§7 未列，本文件补） | MySQL 8.x release notes / bugs.mysql.com 已知 bug 模式注入变异；手工构造变异 SQL 场景 |

> 其余护栏指标（语法合法率 100%、期望可查率 100%、归类一致率 100%）由 `scenario-generation-guide.md` §4 三层校验保证，不在本文件统计范围；本文件只测"生成出来的 SQL 覆盖了什么"。

> **mutation score 补充说明**：前 4 维回答"测了什么"（覆盖广度/深度/危险组合/MR），mutation score 回答"测的能不能检出已知 bug"。
> 从 MySQL 8.x release notes / bugs.mysql.com 中优化器/InnoDB/复制/分区相关 bug fix 提取变异模式，注入变异后看测试集是否报警（oracle 报不一致或 MySQL errno/SQLSTATE 触发）。
> 初期阈值 ≥60%，是验证 oracle 有效性的终极证据——覆盖率再高，若检不出已知 bug，oracle 即失效。

> **双轨错误码说明**：MySQL 同时返回 SQLSTATE（5 位，ANSI 标准）与 MySQL 自己的 errno/SQLSTATE（如 `ER_*` / `WARN_*`）。
> 覆盖率统计需双轨标注——同一错误可能 SQLSTATE 相同但 errno 不同（如 `ER_DUP_ENTRY` 1062 与 `ER_DUP_ENTRY_WITH_KEY_NAME` 1062 同 SQLSTATE `23000` 但语义不同）。

---

## §2 测量方法

### §2.1 总体流程

```
sqlancer MySQL --log-each-select <dir>   →  每条 SQL 落盘（含 SQL 文本与命中表/列）
        ↓
解析器（正则 + AST 标注）                 →  每条 SQL 打上 域/因子/EC 标签 + 双轨错误码
        ↓
覆盖矩阵累加                              →  域 × 因子 × EC → 是否命中
        ↓
输出覆盖率报告 + 未覆盖清单               →  回流 ec-generation-strategy §6
```

### §2.2 步骤分解

**Step 1 — 提取生成的 SQL**
- 启用 sqlancer `--log-each-select <目录>`，每条 select 写一份日志文件（含 SQL 文本与命中表/列）。
- MySQL provider 支持的 oracle 类型通过 `--oracle` 参数指定（如 `TLR`、`NoREC`、`HAVING`、`WHERE`、`REPLICA`）。
- 对 DDL/DML 类生成器（如 `--generator INSERT` / `--generator REPAIR`），启用对应日志选项（如 `--log-each-failure` 抓错误路径）。
- 抓取 MySQL 错误：启用 sqlancer 的错误捕获选项，确保 `errno` + `SQLSTATE` 都落盘（MySQL JDBC 返回 `getErrorCode()` 与 `getSQLState()` 双值）。

**Step 2 — 解析每条 SQL 命中的因子/EC**
- **正则标注**：对结构稳定的因子（如 `ENGINE\s*=\s*(InnoDB|MyISAM|MEMORY|NDB)` 命中 storage-engine 因子，`USING\s+(BTREE|HASH|RTREE)` 命中 index-type 因子）用正则。
- **AST 标注**：对语义因子（如 generated-column 表达式确定性判定、JSON 路径表达式合法性）用 MySQL SQL AST 解析。
- 每条 SQL 标注为 `{域, [(因子, EC)], errno, SQLSTATE, oracle类型}`。

**Step 3 — 累计覆盖矩阵**
- 维护 `域 × 因子 × EC` 三维布尔矩阵（命中即置 true）。
- 对危险组合：维护 `危险组合ID → 命中次数`（子串/结构模式匹配）。
- 对 MR：维护 `MRID → 命中次数`（按 oracle 类型与配对查询结构识别）。
- 对双轨错误码：维护 `(errno, SQLSTATE) → 命中次数`（验证 A/B/C 归类是否在实际错误中被验证）。

**Step 4 — 输出未覆盖清单**
- 对每个域，列出 `因子未覆盖`、`EC 未覆盖（含边界/错误/特殊值子类）`、`危险组合未命中`、`MR 未测`、`双轨错误码未触发`。
- 清单格式见 §3.4。

### §2.3 危险组合命中判定

用 `scenario-generation-guide.md` §3.3 危险组合清单做**模式匹配**（子串 + 结构模式），MySQL 8.4 典型危险组合示例：

| 危险组合 | 模式匹配规则 | 命中即 +1 |
|---------|------------|----------|
| `STRICT_TRANS_TABLES` 关闭 + INSERT 截断 | `sql_mode` 不含 `STRICT_TRANS_TABLES` 且 INSERT 列超长 | ✓ |
| InnoDB gap lock + `REPEATABLE READ` + 范围扫描 | 隔离级 `REPEATABLE READ` 且 `SELECT ... FOR UPDATE` 范围条件 | ✓ |
| `INSERT ... ON DUPLICATE KEY UPDATE` + 多唯一键 | 多个 `UNIQUE` 约束 + `ON DUPLICATE KEY UPDATE` | ✓ |
| generated column + 非确定性函数 | `GENERATED ALWAYS AS` 含 `UUID()`/`RAND()`/`NOW()` | ✓ |
| `CHECK` 约束 + 子查询 | `CHECK\s*\(` 内含子查询（MySQL 8.0.16+ 限制） | ✓ |
| 分区表 + `UNIQUE` 缺分区键列 | `UNIQUE \(` 列集 ⊄ 分区键列 | ✓ |
| 自增列 + `AUTO_INCREMENT` 跨步 | `AUTO_INCREMENT` 且 INSERT 显式指定大值 | ✓ |
| `EXPLAIN` 与实际执行计划背离 | `EXPLAIN` rows 估算与实际 `SELECT COUNT(*)` 差异 >10x | ✓ |
| JSON 路径 + `$` 语法错误 | `JSON_EXTRACT`/`->` 路径含非法字符 | ✓ |
| CTE 递归 + 无终止条件 | `WITH RECURSIVE` 且无 `WHERE` 终止 | ✓ |
| `ST_GEOMETRY` + 非 WKT 输入 | `ST_GeomFromText` 输入非 WKT 串 | ✓ |
| 复制过滤规则 + 数据不一致 | `REPLICATE_DO_DB` 与跨库 DDL | ✓ |

> 完整清单见 `scenario-generation-guide.md` §3.3；本表给出 MySQL 8.4 匹配规则示例。
> MySQL 危险组合命中判定**双轨**：结构模式匹配 + 错误码匹配（同一组合可能既触发结构模式又触发 errno）。

### §2.4 MR 覆盖判定

按 oracle 类型与配对查询结构识别 MR（MySQL 等价变形）：

| MR | 识别规则 | MySQL oracle 对应 |
|----|---------|------------------|
| MR1 | TLP oracle，WHERE 三分拆查询出现 | `--oracle TLR`（TLR = TLP-level Reduced） |
| MR3 | NoREC oracle，优化路径 + 逐行路径配对 | `--oracle NoREC` |
| MR4 | PQS oracle，部分索引 + 谓词组合 | `--oracle PQS`（MySQL provider 支持） |
| MR5 | CERT oracle，约束满足/违反 INSERT 对 | `--oracle CERT` |
| MR6 | EET oracle，等价表达式对 | `--oracle EET` |
| MR11 | JIR oracle，JOIN 重排对 | `--oracle JIR` |
| MR14 | CODDTEST oracle，`IS NULL` ∪ `IS NOT NULL` 对 | `--oracle CODDTEST` |
| MR-HAVING | HAVING 谓词 oracle | `--oracle HAVING` |
| MR-WHERE | WHERE 谓词 oracle | `--oracle WHERE` |
| MR-REPLICA | 主从一致性 oracle | `--oracle REPLICA`（需复制环境） |

其余 MR（MR2/MR7–MR10/MR12/MR13）按各自 oracle 类型与查询结构识别，规则同上模式。

> MySQL provider 的 oracle 命名与 PG 不同（TLR vs TLP），MR 编号沿用 `metamorphic-relations.md` 跨库统一编号，但识别规则映射到 MySQL provider 实际 oracle 参数。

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
| **MR 覆盖率** | (被测 MR 数 / MR 总数) | 分母 14（MR1–MR14）+ MySQL 专属（HAVING/WHERE/REPLICA） |
| **双轨 SQLSTATE/errno 归类覆盖** | (被触发并双轨归类的 (errno, SQLSTATE) 对数 / 域 §3 声明 (errno, SQLSTATE) 对总数) | 验证 A/B/C 归类是否在实际错误中被验证（双轨） |

### §3.1 覆盖矩阵结构

```
域 = datatypes
因子 = numeric-precision
  EC = 正常类       → 命中: true  (12 条)  errno: —
  EC = 边界类 ±1    → 命中: true  (3 条)   errno: —
  EC = 超精度错误   → 命中: false (0 条)   errno: 1264 / SQLSTATE: 22000 ← 未覆盖，回流
  EC = 特殊值 NULL  → 命中: true  (2 条)   errno: 1048 / SQLSTATE: 23000
因子 = json-path
  ...
```

### §3.2 笛卡尔 vs pairwise 分母

- **笛卡尔分母**：因子集小（≤3 因子，每因子 ≤4 代表值）时，分母 = Π 代表值数。
- **pairwise 分母**：因子集大时，分母 = 全部 t=2 元组数（ACTS/CTVJ 工具可算）。
- 危险组合**不计入 pairwise 分母**，单列 100% 命中要求。
- 双轨 (errno, SQLSTATE) 对**单列**统计，不并入 pairwise 分母。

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
  - EC: 超精度错误 (errno 1264 / SQLSTATE 22000)  ← S3 定向补强
  - EC: 算术溢出 (errno 1690 / SQLSTATE 22003)    ← S3 定向补强
[因子] datetime-range
  - EC: '1000-01-01' 越界 (errno 1292 / SQLSTATE 22007) ← S1 边界补强
[危险组合] 未命中: generated column + 非确定性函数
[MR] 未测: MR4 (PQS), MR5 (CERT)
[双轨错误码] 未触发: (1062, 23000) ER_DUP_ENTRY
== 建议回流动作 ==
- numeric-precision 超精度: ec-generation-strategy S3，提升错误类权重
- datetime 越界: ec-generation-strategy S1，补 '1000-01-01' 边界三元组
- generated+非确定性: ec-generation-strategy S5，强制保留组合矩阵行
- ER_DUP_ENTRY 未触发: ec-generation-strategy S3，构造多唯一键 INSERT 冲突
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

复用 `scripts/classify-tool-errors.py` 的思路（按错误码分类错误），扩展为 MySQL 双轨覆盖率统计：

```
sqlancer --dbms mysql --log-each-select ./logs/
python scripts/measure_coverage.py ./logs/ --domain datatypes --output report.md
```

`measure_coverage.py` 职责：
1. 扫描 `./logs/` 每条 SQL 文件。
2. 正则 + AST 标注每条 SQL 的 `{域, 因子, EC, errno, SQLSTATE, oracle}`。
3. 累加覆盖矩阵（§3.1 结构）。
4. 模式匹配危险组合清单（§2.3）。
5. 识别 MR 命中（§2.4）。
6. 双轨 (errno, SQLSTATE) 对统计。
7. 输出覆盖率报告 + 未覆盖清单（§3.4 格式）。

> 关联 `scripts/classify-tool-errors.py`：该脚本已实现错误码分类逻辑，本脚本复用其分类骨架，
> 扩展为"因子/EC 标注 + 覆盖矩阵 + 双轨错误码"而非仅按 SQLSTATE 分类。

### §4.3 AST 解析器选择

- **sqlparser**（Rust，支持 MySQL 方言，sqlancer 自带依赖）：最准，适合语义因子标注（generated-column 确定性、JSON 路径形态）。
- **MySQL 官方 parser**（C++，sql/ 目录下）：最权威，但集成成本高，适合离线深度标注。
- **Python sqlparse / sqlglot**：轻量，适合正则不足时的结构识别（sqlglot 对 MySQL 方言支持较好）。
- 正则优先：对结构稳定的因子（ENGINE=、USING BTREE/HASH、AUTO_INCREMENT 等）正则足够，避免引入 AST 依赖。

---

## §5 指标阈值

对照 `scenario-generation-guide.md` §7，本文件给出可测量的阈值与不达标处置：

| 指标 | 阈值 | 不达标处置 |
|------|------|----------|
| 因子覆盖广度 | ≥80% | 未覆盖因子 → 在 `ec-generation-strategy.md` S2 提升其采样权重 |
| EC 覆盖深度 | ≥90% | 未覆盖 EC → 按子类（边界/错误/特殊值）定向补强：S1/S3/S4 |
| 危险组合命中率 | **100%** | 未命中 → 在 S5 强制保留矩阵行（pairwise 之外单列） |
| MR 覆盖率 | ≥70% | 未测 MR → 在 S6 增配对查询，启用对应 oracle（NoREC/PQS/CERT 等） |
| mutation score | ≥60% | 检不出已知 bug → 检查 oracle 实现是否失效或等价变形不正确 |
| 双轨 SQLSTATE/errno 归类覆盖 | ≥80% | 未触发 → 在 S3 定向构造触发该 (errno, SQLSTATE) 的输入 |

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
│    - 因子未覆盖           → ec-generation-strategy §2 S2 提权重 │
│    - 边界 EC 未覆盖       → ec-generation-strategy §2 S1 补±1 │
│    - 错误 EC 未覆盖       → ec-generation-strategy §2 S3 定向构造 │
│    - 特殊值未覆盖         → ec-generation-strategy §2 S4 枚举 │
│    - 危险组合未命中       → ec-generation-strategy §2 S5 强制保留 │
│    - MR 未测              → ec-generation-strategy §2 S6 增配对 │
│    - 双轨错误码未触发     → ec-generation-strategy §2 S3 定向构造 │
│        ↓                                                     │
│  下一轮 sqlancer MySQL 运行（按调整后的策略）                  │
│        ↓                                                     │
│  回到本文件 §2 重新测量                                       │
└─────────────────────────────────────────────────────────────┘
```

### §6.1 回流动作映射

| 未覆盖类型 | 回流到 | 调整动作 |
|-----------|--------|---------|
| 因子广度缺口 | `ec-generation-strategy.md` S2 | 提升该因子在加权采样中的权重 |
| EC 深度缺口（边界子类） | S1 | 补该边界的 ±1 三元组 |
| EC 深度缺口（错误子类） | S3 | 定向构造触发该 (errno, SQLSTATE) 的输入 |
| EC 深度缺口（特殊值子类） | S4 | 全枚举该特殊值集 |
| 危险组合缺口 | S5 | 在 pairwise 矩阵强制保留该组合行 |
| MR 覆盖缺口 | S6 | 增配对查询，启用对应 oracle |
| 双轨 (errno, SQLSTATE) 归类缺口 | S3 | 定向构造触发该 (errno, SQLSTATE) 的输入 |
| mutation score 缺口（检不出已知 bug） | oracle 实现审查 | 检查等价变形正确性、oracle 比较逻辑、双轨错误码归类 |
| fuzzer crash（MySQL crash / assert failure，非 SQLSTATE 类） | 域文件（检查 crash 涉及的命令路径是否有对应域/EC） | 若 crash 在已有域内但 EC 未覆盖 → 补 EC；若 crash 在无域覆盖的特性 → 补建域；若 crash 涉及新因子 → 补建因子 |

### §6.2 闭环终止条件

- 全部指标达标（§5 阈值）→ 归档当前策略，结束闭环。
- 连续 2 轮不达标且无新未覆盖项出现 → 视为策略层已达极限，需回 `domains/` 检查 EC 定义是否缺失（可能是 EC 表本身漏列，而非采样不足）。
- 达标后仍有零星未覆盖 EC → 记录为"已知未覆盖"，附原因（如该 EC 触发条件 sqlancer MySQL provider 生成器无法构造），不阻塞闭环。

### §6.3 闭环产物

每轮闭环产出：
1. 覆盖率报告（`report.md`，含覆盖矩阵 + 未覆盖清单 + 指标达标状态）。
2. 策略调整记录（追加到 `ec-generation-strategy.md` §6 闭环日志，或单独 `coverage-log.md`）。
3. sqlancer 生成日志归档（`./logs-<轮次>/`），便于回溯。

> 闭环日志与 `sqlstate-expectation.md` / `metamorphic-relations.md` 无直接耦合，
> 但若闭环中发现新假阳性源（如新 errno/SQLSTATE 归类不一致），应回流到 `equivalence-classes/` 更新 EC 定义。

> **fuzzer crash 补充说明**：MySQL fuzzer crash 是非 SQLSTATE 类信号（mysqld 崩溃 / assert failure / `ER_*` 严重错误），
> 不走双轨 SQLSTATE/errno 归类通道，揭示的可能是新因子或新 MR 违反模式，而非已知 SQLSTATE 错误。
> 需与 `ec-generation-strategy.md` S1–S6 之外的"crash 定向构造"策略联动：
> 按 crash 涉及的命令路径（如某 DDL/查询结构/InnoDB 内部路径）定向构造复现用例，再判定归属（补 EC / 补域 / 补因子），
> 不能套用既有 S1–S6 的未覆盖回流模板。
> MySQL crash 来源参考：bugs.mysql.com 严重度 High/Critical 的崩溃类 bug、MySQL 8.x release notes 中 InnoDB/优化器崩溃修复。

# EC → 生成器采样策略（ec-generation-strategy）

> 桥接 `equivalence-classes/` 的**描述性等价类**（代表值）与 sqlancer 生成器的**可执行采样策略**。
> 本文件是 property-based testing 的 strategy 层：EC 回答"有哪些类、代表值是什么"，
> 本文回答"随机生成时如何按 EC 分布采样、如何命中边界 ±1、如何覆盖错误类"。
>
> 上游：`equivalence-classes/sqlstate-expectation.md`、`equivalence-classes/metamorphic-relations.md`、
> 各域 `domains/<area>.md` §3 等价类表、`scenario-generation-guide.md` §3 组合方法论。
> 下游：sqlancer `MySQLExpressionGenerator` / `MySQLTableGenerator` / `MySQLInsertGenerator` / `Randomly` 工具集。

---

## §1 为什么需要策略层

EC 是**描述性**的——它列出"正常类 / 边界类 / 错误类 / 特殊值类"的代表值，但不规定：

- 在一次随机生成中，**各类按什么概率分布被采到**？
- 边界类如何**精确命中** boundary-1 / boundary / boundary+1（而非随机落在区间内）？
- 错误类（MySQL error number / SQLSTATE 双轨）如何**定向构造**触发值（如超长字符串触发 1406/22001）？
- 多因子组合时，如何从每因子的代表值做 **pairwise 或笛卡尔**采样？
- 元变关系（MR）如何**成对**生成源/衍生查询？

策略层补上这层"如何执行"，使 EC 从纸面分类变为生成器可调用的采样动作。
没有策略层，生成器倾向于高频采到"正常类"，导致边界/错误类覆盖不足——
这正是 `scenario-generation-guide.md` §7 "EC 覆盖深度 ≥90%"指标难以达成的根因。

MySQL 域比 pg183 多两个风险维度——**storage-engine**（InnoDB vs MyISAM）与 **charset/collation**
（utf8mb4 vs latin1 等），这两个维度进一步放大了"无策略层则覆盖偏斜"的风险：
不同引擎/字符集下的边界值与错误码语义不同（如 MyISAM 无事务、latin1 不能存 emoji），
若不定向采样，生成器几乎不会触达这些维度的边界与错误类。

**分工澄清**：
| 层 | 载体 | 回答 |
|----|------|------|
| EC 描述层 | `equivalence-classes/*` + `domains/*/§3` | "有哪些类、代表值、期望 MySQL error number/SQLSTATE" |
| **策略层（本文件）** | 本文件 | "如何采样命中这些类" |
| 生成器层 | sqlancer `MySQL*Generator` + `Randomly` | "调用哪个 API 产出 SQL" |
| 测量层 | `coverage-measurement.md` | "实际命中了多少" |

---

## §2 采样策略模式

每条策略：**策略 ID | 适用 EC 类型 | 采样方法 | 示例**。

| 策略 ID | 适用 EC 类型 | 采样方法 | 示例 |
|---------|------------|---------|------|
| **S1 边界±1 采样** | 数值/长度边界类 EC | 对每个边界值 B，定向生成 `B-1`、`B`、`B+1` 三元组，确保边界两侧均被触及 | INT UNSIGNED 边界：`4294967294` / `4294967295` / `4294967296`（后者触发 1264/22003）；VARCHAR 行宽边界：`65534` / `65535` / `65536` 字节（后者建表触发 1118/42000）；TIMESTAMP Y2038：`2038-01-19 03:14:06` / `03:14:07` / `03:14:08`（后者越界 1264/1292） |
| **S2 等价类加权采样** | 一个因子的全部 EC | 按 EC 权重分布采样：正常类 60% / 边界类 20% / 错误类 15% / 特殊值 5%（权重可按域 §5 调整） | `storage-engine` 因子：InnoDB 60% / MyISAM 20% / MEMORY 15% / 误标 5%；`charset-collation` 因子：utf8mb4_0900_ai_ci 60% / latin1_swedish_ci 20% / utf8mb3_general_ci 15% / binary 5% |
| **S3 错误类定向采样** | 错误类 EC（期望 MySQL error number/SQLSTATE） | 不是随机生成后碰巧触发，而是**反向构造**触发值：从 error number/SQLSTATE 反推需什么输入 | 唯一键重复 → 1062/23000：插入已存在键值；外键拒绝 → 1452/23000：子表插入无父行引用；非法字符串 → 1366/22007：`'abc'` 入 INT 列；超长 → 1406/22001：VARCHAR(4) 插 `'abcde'`；BIGINT 溢出 → 1690/22003：`9223372036854775807 + 1` |
| **S4 特殊值枚举** | 特殊值类 EC | 对 NULL/`0000-00-00`/0/空串/emoji/-0/+0/unknown 等特殊值**必采**（不走加权，强制全枚举） | 数值：`0`、`-0`、`NULL`；字符串：`''`（空串）、`NULL`、emoji `'\xF0\x9F\x98\x80'`（须 utf8mb4）；日期：`'0000-00-00'`、`NULL`；TIME：`'-838:59:59'`/`'838:59:59'`（端点） |
| **S5 组合笛卡尔/pairwise** | 多因子组合 EC | 因子组合时取每因子代表值做笛卡尔（小因子集）或 pairwise（大因子集），保证 t-way 覆盖 | storage-engine × charset：3×4=12 笛卡尔可枚举；storage-engine × charset × index-type × SQL_MODE：4 因子用 pairwise ≈12 组合；危险组合（如 MyISAM × 外键）单列 100% 命中（见 `scenario-generation-guide.md` §3.3） |
| **S6 元变关系配对** | metamorphic-relations MR | 对每个 MR，成对生成源查询 Qs 与衍生查询 Qd，保证等价前提（同快照/同隔离级/同 charset/同 SQL_MODE）后送对应 oracle | MR3 NoREC：Qs=`SELECT a FROM t WHERE p`（优化路径），Qd=`SELECT a FROM (SELECT a, p IS TRUE AS flag FROM t) tmp WHERE flag`（逐行）；**MR17 storage-engine**：同 SQL 在 InnoDB 表与 MyISAM 表各跑一次，仅比对应一致维度；**MR18 charset**：`ORDER BY s` 在 `utf8mb4_general_ci` vs `utf8mb4_0900_ai_ci` 下比对 |

### §2.1 策略组合规则

- **S2 是默认底色**：单因子随机生成时按加权分布采样。
- **S1/S3/S4 是定向补强**：在 S2 之外，按"每 N 条随机生成补 1 条定向"的比例注入边界/错误/特殊值（建议 N=5~10）。
- **S5 管多因子组合**：当用例涉及 ≥2 因子时切换到 S5，避免 S2 在每因子独立采样导致组合爆炸或组合缺失。
- **S6 管元变 oracle**：仅当目标 oracle 是 NoREC/PQS/TLP/EET/CERT 时启用，成对生成；MR17/MR18 为 MySQL 特有，须先校验 `metamorphic-relations.md` §3 等价前提（storage-engine 维度可控、collation 同 charset 同源）。

### §2.2 策略与 EC 类型的映射矩阵

| EC 类型（`scenario-generation-guide.md` §3.2） | 主策略 | 补强策略 |
|----------------------------------------------|--------|---------|
| 正常类 | S2 | — |
| 边界类 | **S1** | S2 |
| 错误类 | **S3** | S2 |
| 特殊值类 | **S4** | S2 |
| 多因子组合 | **S5** | S1/S3/S4（对关键因子定向补强） |
| 元变关系 | **S6** | S5（成对查询内的因子组合） |

---

## §3 datatypes 域策略实例

以 `domains/datatypes.md` 三个核心类型为例，展示策略如何落地到具体 EC。
所有期望 error number / SQLSTATE 的归类见 `equivalence-classes/sqlstate-expectation.md` §2。

### §3.1 INT UNSIGNED（整数域）

| 策略 | 采样动作 | 命中 EC / 期望 error number·SQLSTATE |
|------|---------|------------------------|
| **S1** | UNSIGNED 上界 ±1：`4294967294` / `4294967295`（INT UNSIGNED 上界）/ `4294967296`（越界）；TINYINT 有符号下界 ±1：`-129` / `-128` / `-127` | 边界类 / `4294967296` → **1264/22003**；`-129`（UNSIGNED 列）→ **1264/22003** |
| **S4** | 强制枚举：`0`、`-0`、`NULL`；UNSIGNED 列的 `-1`（语义边界） | 特殊值类 / UNSIGNED `-1` → **1264/22003**（strict）或裁剪到 0 + 告警（非 strict） |
| **S3** | 反向构造越界：声明 `INT UNSIGNED`，插入 `4294967296`；构造 BIGINT 算术溢出 `9223372036854775807 + 1`；构造 UNSIGNED 减法负 `CAST(0 AS UNSIGNED) - 1` | 越界 → **1264/22003**；算术溢出 → **1690/22003**；UNSIGNED 减法负 → **1690/22003**（`NO_UNSIGNED_SUBTRACTION` 下得 -1） |
| **S2** | 正常类按 60% 权重随机生成常见整数（有符号/UNSIGNED 混合，落在范围内） | 正常类 |

> 注：1264 的报错 vs 告警取决于 SQL_MODE 是否 STRICT——见 §5。

### §3.2 VARCHAR / TEXT（字符串域）

| 策略 | 采样动作 | 命中 EC / 期望 error number·SQLSTATE |
|------|---------|------------------------|
| **S1** | 行宽边界 ±1：utf8mb4 VARCHAR 单列字节上限 65535，生成 `VARCHAR(16383)`（65532B，正常）/ `VARCHAR(16384)`（65536B，超行上限）；多列共享行上限：两列 VARCHAR 总字节 `65534` / `65535` / `65536` | 边界类 / 超 65535 字节行上限 → 建表 **1118/42000** |
| **S4** | 强制枚举：`''`（空串）、`NULL`、CHAR 右补空格串 `'ab  '`、emoji `'\xF0\x9F\x98\x80'`（须 utf8mb4，latin1 下触发 1366）、多字节首字节截断串 | 特殊值类 / emoji 入 latin1 列 → **1366/22007** |
| **S3** | 反向构造超长：VARCHAR(4) 插 `'abcde'`（strict 报错 / 非 strict 截断）；构造非法字符：`'abc'` 入 INT 列；构造 TEXT 无 DEFAULT：`TEXT DEFAULT 'x'` | 超长 → **1406/22001**（strict）或截断 + 告警 1265（非 strict）；非数字串入整数列 → **1366/22007**；TEXT DEFAULT → 建表 **1101/42000** |
| **S2** | 正常类按 60% 权重随机生成可打印 ASCII / 多字节 utf8mb4 串，长度落在列宽内 | 正常类 |

> 注：1406 的报错 vs 截断 + 告警取决于 SQL_MODE 是否 STRICT——见 §5。emoji 须在 utf8mb4 字符集下采样，utf8mb3/latin1 下为非法字节。

### §3.3 TIMESTAMP（日期时间域）

| 策略 | 采样动作 | 命中 EC / 期望 error number·SQLSTATE |
|------|---------|------------------------|
| **S1** | Y2038 边界 ±1：`2038-01-19 03:14:06` / `2038-01-19 03:14:07`（TIMESTAMP 上界）/ `2038-01-19 03:14:08`（越界）；下界：`1969-12-31 23:59:59`（越界，0 保留给零值）/ `1970-01-01 00:00:01`（内侧最小可表示） | 边界类 / `03:14:08` → **1264/1292·22007**；`1969-12-31...` → **1292/22007** |
| **S4** | 强制枚举：`'0000-00-00'`（零日期）、`'0000-00-00 00:00:00'`（零时间戳）、`NULL`、`'1970-01-01 00:00:00'`（不可表示，转零值） | 特殊值类 / `NO_ZERO_DATE`+strict 下 → 报错；默认接受 |
| **S3** | 反向构造非法日期：`'2026-02-31'`（2 月无 31 日）、`'2026-13-01'`（月越界）、`'25:00:00'`（时越界）；构造非法格式：`'2026/13/45'` | 非法日期 → 默认转零值；`NO_ZERO_IN_DATE`+strict → **1067/1292·22007**；非法格式 → **1292/22007** |
| **S2** | 正常类按 60% 权重随机生成合法范围内随机日期/时间（含 fsp 0–6 随机） | 正常类 |

> 注：TIMESTAMP 的 `'1970-01-01 00:00:00'` 不可表示（0 保留给零值），与 DATETIME 不同；零值 `'0000-00-00'` 的报错与否取决于 `NO_ZERO_DATE`/`NO_ZERO_IN_DATE`/`ALLOW_INVALID_DATES` 三模式——见 §5。

---

## §4 与 sqlancer 生成器的接口

策略层最终落到对 sqlancer `Randomly` 工具集与 `MySQL*Generator` 的调用。

| 策略 | Randomly / 生成器调用建议 | 说明 |
|------|--------------------------|------|
| S1 边界±1 | `Randomly.boundedInt(min, max)` 取边界，或直接硬编码 `B-1`/`B`/`B+1` 三值枚举 | 边界值已知（如 INT UNSIGNED 4294967295、Y2038），不应靠随机命中 |
| S2 加权采样 | `Randomly.fromOptions(weights)` 按权重选 EC，再从 EC 内随机取代表值 | `fromOptions` 接受 `List<T>` + 可选权重；storage-engine/charset 因子按此分布 |
| S3 错误定向 | 生成器侧**直接构造**触发值，不依赖随机；在 `MySQL*Generator` 加 `generateErrorCase(errno)` 钩子，并登记到 `ExpectedErrors` | 错误类必须定向，随机命中率极低；容忍集见 `sqlstate-expectation.md` §4 |
| S4 特殊值枚举 | `Randomly.fromOptions(specialValues)` 等概率枚举；或生成器维护 `SPECIAL_VALUES` 常量表（含 NULL/`0000-00-00`/`''`/emoji） | 特殊值数量有限，全枚举代价低 |
| S5 组合 | pairwise 工具（ACTS/AllPairs）预生成组合矩阵 → 生成器按矩阵逐行取值；或 `Randomly` 多次独立采样后过滤 | 大因子集用 pairwise，小因子集可直接笛卡尔；危险组合单列 100% |
| S6 元变配对 | 在 `MySQL*Generator` 侧成对调用：先生成 Qs，再按 MR 规则变形得 Qd，成对提交对应 oracle（NoREC/PQS/CERT/EET） | 须先校验 `metamorphic-relations.md` §3 等价前提（同快照/同隔离级/同 charset/同 SQL_MODE） |

### §4.1 关联 sqlancer 关键类

- `MySQLExpressionGenerator`：表达式生成，S1/S2/S4 落点（整数/字符串/timestamp 字面量与表达式）；实现 `CERTGenerator`/`NoRECGenerator`/`TLPWhereGenerator`/`UntypedExpressionGenerator` 接口，支撑 S6 的 oracle 成对生成。
- `MySQLTableGenerator`：DDL 生成，S3 落点（构造触发约束/越界错误的列定义，如 `TEXT DEFAULT 'x'` 触发 1101、超行上限触发 1118）；含 `MySQLEngine` 枚举，S5 落点（storage-engine 因子组合）。
- `MySQLInsertGenerator`：DML 生成，S3 落点（插入超长/越界/非法字符值触发 1406/1264/1366）；通过 `ExpectedErrors` 登记容忍集。
- `MySQLIndexGenerator`：索引生成，S5 落点（index-type 因子组合，invisible index 触发 MR4）。
- `Randomly`：底层随机工具，S2 加权与 S1 边界的主接口。
- `SQLQueryAdapter` / `ExpectedErrors` / `MySQLErrors`：S3 错误类的期望 MySQL error number / SQLSTATE 在此登记容忍集（对应 `sqlstate-expectation.md` A 类双轨集）。

### §4.2 生成器钩子建议

为支撑策略层，建议在 `MySQLExpressionGenerator` 暴露：

```java
// S1：边界三元组
List<T> generateBoundaryTriple(BoundaryDef def);  // 如 INT UNSIGNED → [4294967294, 4294967295, 4294967296]

// S3：定向错误用例（按 MySQL error number 反推）
Expression generateErrorCase(int errno);  // 如 1406 → 超长字面量；1366 → 非数字串入整数列

// S6：MR 配对（含 MySQL 特有 MR17/MR18）
Pair<Query, Query> generateMetamorphicPair(MRId mr);  // MR17 → InnoDB/MyISAM 同 SQL；MR18 → 切 collation 的 ORDER BY
```

实际实现可由调用方在 skill 侧编排，无需改 sqlancer 源码；本表只指明接口形状。

---

## §5 与 input-validity 因子的关系

`factors/input-validity.md` 把任意输入维度切成四类。MySQL 域的关键差异是
**SQL_MODE 主导容错**：同一"非法值"在 STRICT 模式下报错、在非 strict 模式下截断/置零值并告警，
等价类的期望行为随 SQL_MODE 切换，而非固定 SQLSTATE。

| input-validity EC | 含义 | 对应采样策略 | MySQL 期望 |
|-------------------|------|------------|------|
| **valid** | 语法语义均合法的输入 | S2 正常类加权 | 成功 |
| **boundary** | 边界值（含 ±1） | **S1** | 成功或边界语义触发（如 Y2038 上界成功、+1 越界 1264） |
| **invalid** | 语义非法但语法合法（超范围/超长/越界） | **S3** | **STRICT**：报期望 error number（1406/1264/1366，A 类）；**非 strict**：截断/置零值 + 告警 1265，oracle 须容忍两者 |
| **malformed** | 语法/编码非法（非法字节序列、残缺字面量） | **S3 + S4** | 报编码类 error number（1366/22007）；emoji 入 latin1 列属此类 |

策略层落地 input-validity 的方式：

1. 每个被测因子的 EC 表先按 input-validity 四类标注（在域 §3 等价类表加一列）。
2. 对 valid 类用 S2 加权采样（占大头 60%）。
3. 对 boundary 类用 S1 定向 ±1（占 20%）。
4. 对 invalid 类用 S3 反向构造触发值（占 15%）——**须同时覆盖 STRICT 与非 strict 两个 SQL_MODE 分支**，
   因同一触发值在两模式下期望不同（报错 vs 截断+告警），oracle 容忍集须同时登记 error number 与告警码。
5. 对 malformed 类用 S3+S4 枚举非法编码/特殊残缺值（占 5%）。
6. **SQL_MODE 作为独立因子参与 S5 组合**：invalid 类 × {STRICT, 非 strict} 是必测危险组合，
   确保容错分叉两侧均被覆盖（见 `scenario-generation-guide.md` §3.3）。

> input-validity 四类与 `scenario-generation-guide.md` §3.2 的"正常+边界+错误+特殊值"四类一一对应，
> 策略层是这两套术语的执行桥梁：input-validity 是分类视角，S1–S6 是采样视角。
> MySQL 的 SQL_MODE 双态使 invalid 类的期望非单一，策略层须显式枚举两态。

---

## §6 反馈闭环

策略层不是一次定死的，需与 `coverage-measurement.md` 联动：

1. 首轮按 §2 默认权重（60/20/15/5）运行 sqlancer。
2. `coverage-measurement.md` 统计实际 EC 覆盖率（含双轨 error number/SQLSTATE 归类覆盖）。
3. 未覆盖的 EC（尤其错误类、特殊值类、STRICT/非 strict 分叉的单侧）→ 在 S2 提升其权重，或改用 S3/S4 定向补强。
4. 过覆盖的 EC（正常类占比过高）→ 降低 S2 正常类权重。
5. 危险组合未命中（如 MyISAM × 外键、STRICT × invalid）→ 在 S5 强制保留矩阵行（见 `scenario-generation-guide.md` §3.3）。
6. 双轨归类覆盖不足（某 error number/SQLSTATE 从未触发）→ 在 S3 定向构造触发该 (errno, SQLSTATE) 的输入。
7. MR 覆盖不足（尤其 MR17 storage-engine、MR18 charset）→ 在 S6 增配对查询，启用对应 oracle。
8. 下一轮 sqlancer 运行，回到步骤 2。

闭环目标：因子覆盖广度 ≥80%、EC 覆盖深度 ≥90%、危险组合 100%、MR 覆盖 ≥70%、
双轨 SQLSTATE/errno 归类覆盖 ≥80%、mutation score ≥60%（阈值见 `coverage-measurement.md` §5）。

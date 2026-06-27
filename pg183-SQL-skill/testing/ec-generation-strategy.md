# EC → 生成器采样策略（ec-generation-strategy）

> 桥接 `equivalence-classes/` 的**描述性等价类**（代表值）与 sqlancer 生成器的**可执行采样策略**。
> 本文件是 property-based testing 的 strategy 层：EC 回答"有哪些类、代表值是什么"，
> 本文回答"随机生成时如何按 EC 分布采样、如何命中边界 ±1、如何覆盖错误类"。
>
> 上游：`equivalence-classes/sqlstate-expectation.md`、`equivalence-classes/metamorphic-relations.md`、
> 各域 `domains/<area>.md` §3 等价类表、`scenario-generation-guide.md` §3 组合方法论。
> 下游：sqlancer `PostgresExpressionGenerator` / `PostgresAlterTableGenerator` / `Randomly` 工具集。

---

## §1 为什么需要策略层

EC 是**描述性**的——它列出"正常类 / 边界类 / 错误类 / 特殊值类"的代表值，但不规定：

- 在一次随机生成中，**各类按什么概率分布被采到**？
- 边界类如何**精确命中** boundary-1 / boundary / boundary+1（而非随机落在区间内）？
- 错误类（SQLSTATE 类）如何**定向构造**触发值（如超长字符串触发 22001）？
- 多因子组合时，如何从每因子的代表值做 **pairwise 或笛卡尔**采样？
- 元变关系（MR）如何**成对**生成源/衍生查询？

策略层补上这层"如何执行"，使 EC 从纸面分类变为生成器可调用的采样动作。
没有策略层，生成器倾向于高频采到"正常类"，导致边界/错误类覆盖不足——
这正是 `scenario-generation-guide.md` §7 "EC 覆盖深度 ≥90%"指标难以达成的根因。

**分工澄清**：
| 层 | 载体 | 回答 |
|----|------|------|
| EC 描述层 | `equivalence-classes/*` + `domains/*/§3` | "有哪些类、代表值、期望 SQLSTATE" |
| **策略层（本文件）** | 本文件 | "如何采样命中这些类" |
| 生成器层 | sqlancer `Postgres*Generator` + `Randomly` | "调用哪个 API 产出 SQL" |
| 测量层 | `coverage-measurement.md` | "实际命中了多少" |

---

## §2 采样策略模式

每条策略：**策略 ID | 适用 EC 类型 | 采样方法 | 示例**。

| 策略 ID | 适用 EC 类型 | 采样方法 | 示例 |
|---------|------------|---------|------|
| **S1 边界±1 采样** | 数值/长度边界类 EC | 对每个边界值 B，定向生成 `B-1`、`B`、`B+1` 三元组，确保边界两侧均被触及 | numeric precision 边界：`NUMERIC(B-1,0)` / `NUMERIC(B,0)` / `NUMERIC(B+1,0)`；text 长度：`repeat('x',127)` / `128` / `129` |
| **S2 等价类加权采样** | 一个因子的全部 EC | 按 EC 权重分布采样：正常类 60% / 边界类 20% / 错误类 15% / 特殊值 5%（权重可按域 §5 调整） | `function-volatility` 因子：IMMUTABLE 60% / STABLE 20% / VOLATILE 15% / 误标 5% |
| **S3 错误类定向采样** | 错误类 EC（期望 SQLSTATE） | 不是随机生成后碰巧触发，而是**反向构造**触发值：从 SQLSTATE 反推需什么输入 | 超精度 → 22003：插入超过声明 precision 的值；超长字符串 → 22001：长度 = max + 1；非法 UTF8 → 22P02：构造 `\xC3\x28` |
| **S4 特殊值枚举** | 特殊值类 EC | 对 NaN/NULL/空串/Infinity/-0/+0/unknown 等特殊值**必采**（不走加权，强制全枚举） | numeric：`'NaN'::numeric`、`'Infinity'::numeric`、`NULL`；text：`''`、`NULL`；timestamp：`'infinity'::timestamptz` |
| **S5 组合笛卡尔/pairwise** | 多因子组合 EC | 因子组合时取每因子代表值做笛卡尔（小因子集）或 pairwise（大因子集），保证 t-way 覆盖 | access-method × function-volatility：6×4=24 笛卡尔可枚举；access-method × volatility × 表达式 × CONCURRENTLY：4 因子用 pairwise ≈12 组合 |
| **S6 元变关系配对** | metamorphic-relations MR | 对每个 MR，成对生成源查询 Qs 与衍生查询 Qd，保证等价前提（同快照/同隔离级/同 locale）后送对应 oracle | MR3 NoREC：Qs=`SELECT a FROM t WHERE p`（优化路径），Qd=`SELECT a FROM (SELECT a, p IS TRUE AS flag FROM t) WHERE flag`（逐行） |

### §2.1 策略组合规则

- **S2 是默认底色**：单因子随机生成时按加权分布采样。
- **S1/S3/S4 是定向补强**：在 S2 之外，按"每 N 条随机生成补 1 条定向"的比例注入边界/错误/特殊值（建议 N=5~10）。
- **S5 管多因子组合**：当用例涉及 ≥2 因子时切换到 S5，避免 S2 在每因子独立采样导致组合爆炸或组合缺失。
- **S6 管元变 oracle**：仅当目标 oracle 是 NoREC/PQS/TLP/EET/CERT 时启用，成对生成。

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

### §3.1 numeric

| 策略 | 采样动作 | 命中 EC / 期望 SQLSTATE |
|------|---------|------------------------|
| **S1** | precision 边界 ±1：PG numeric precision 上限 131072，生成 `NUMERIC(131071,0)` / `NUMERIC(131072,0)` / `NUMERIC(131073,0)`；scale 边界 ±1 相对 precision | 边界类 / 131073 → 数值精度错误 |
| **S4** | 强制枚举：`'NaN'::numeric`、`'Infinity'::numeric`、`'-Infinity'::numeric`、`0`、`-0`、`NULL` | 特殊值类 |
| **S3** | 反向构造超精度值：声明 `NUMERIC(3,1)`，插入 `999.9`（合法）与 `1000.0`（超精度）；构造算术溢出：`1e400 * 1e400` | 超精度 → **22003**；算术溢出 → **22003** |
| **S2** | 正常类按 60% 权重随机生成常见 precision/scale 组合 | 正常类 |

### §3.2 text

| 策略 | 采样动作 | 命中 EC / 期望 SQLSTATE |
|------|---------|------------------------|
| **S1** | 长度边界 ±1：127B/128B/129B（short-header 阈值）、2KB/2049B、1GB/1GB+1B（TOAST 阈值，见 `physical-storage.md`） | 边界类 / 1GB+1B → 超存储 |
| **S4** | 强制枚举：`''`（空串）、`NULL`、仅空格串、多字节首字节截断串 | 特殊值类 |
| **S3** | 反向构造非法 UTF8：`'\xC3\x28'::text`、`'\x00'`（NUL，text 不允许）；构造超长：`repeat('x', 1GB+1)` | 非法 UTF8 → **22P02**；超长 → **22001** |
| **S2** | 正常类按 60% 权重随机生成可打印 ASCII / 多字节 UTF8 串 | 正常类 |

### §3.3 timestamp

| 策略 | 采样动作 | 命中 EC / 期望 SQLSTATE |
|------|---------|------------------------|
| **S1** | 边界 ±1：PG timestamp 范围 4713 BC ~ 294276 AD，生成 `4714-01-01 BC`（越界）/ `4713-01-01 BC`（边界）/ `4712-12-31 BC`（内侧）；上端同理 | 边界类 / 越界 → 22008 |
| **S4** | 强制枚举：`'infinity'::timestamptz`、`'-infinity'::timestamptz`、`NULL`、epoch `1970-01-01 00:00:00+00` | 特殊值类 |
| **S3** | 反向构造非法格式：`'2024-02-30'::date`（2 月无 30 日）、`'2024-13-01'::date`（月越界）、`'25:00:00'::time`（时越界）；闰秒构造 `1998-12-31 23:59:60` | 非法格式/日期 → **22007**；越界 → **22008** |
| **S2** | 正常类按 60% 权重随机生成合法范围内随机日期/时间 | 正常类 |

> 注：闰秒在 PG 中实际触发 22007（`DateTimeOverflow`），归 `sqlstate-expectation.md` A 类容忍。

---

## §4 与 sqlancer 生成器的接口

策略层最终落到对 sqlancer `Randomly` 工具集与 `Postgres*Generator` 的调用。

| 策略 | Randomly / 生成器调用建议 | 说明 |
|------|--------------------------|------|
| S1 边界±1 | `Randomly.boundedInt(min, max)` 取边界，或直接硬编码 `B-1`/`B`/`B+1` 三值枚举 | 边界值已知，不应靠随机命中 |
| S2 加权采样 | `Randomly.fromOptions(weights)` 按权重选 EC，再从 EC 内随机取代表值 | `fromOptions` 接受 `List<T>` + 可选权重 |
| S3 错误定向 | 生成器侧**直接构造**触发值，不依赖随机；在 `Postgres*Generator` 加 `generateErrorCase(SQLSTATE)` 钩子 | 错误类必须定向，随机命中率极低 |
| S4 特殊值枚举 | `Randomly.fromOptions(specialValues)` 等概率枚举；或生成器维护 `SPECIAL_VALUES` 常量表 | 特殊值数量有限，全枚举代价低 |
| S5 组合 | pairwise 工具（ACTS/AllPairs）预生成组合矩阵 → 生成器按矩阵逐行取值；或 `Randomly` 多次独立采样后过滤 | 大因子集用 pairwise，小因子集可直接笛卡尔 |
| S6 元变配对 | 在 `Postgres*Generator` 侧成对调用：先生成 Qs，再按 MR 规则变形得 Qd，成对提交对应 oracle | 须先校验 `metamorphic-relations.md` §3 等价前提 |

### §4.1 关联 sqlancer 关键类

- `PostgresExpressionGenerator`：表达式生成，S1/S2/S4 落点（numeric/text/timestamp 字面量与表达式）。
- `PostgresAlterTableGenerator` / `PostgresTableGenerator`：DDL 生成，S3 落点（构造触发约束错误的列定义）。
- `Randomly`：底层随机工具，S2 加权与 S1 边界的主接口。
- `SQLQueryAdapter`：S3 错误类的期望 SQLSTATE 在此登记容忍集（对应 `sqlstate-expectation.md` A 类）。

### §4.2 生成器钩子建议

为支撑策略层，建议在 `PostgresExpressionGenerator` 暴露：

```java
// S1：边界三元组
List<T> generateBoundaryTriple(BoundaryDef def);

// S3：定向错误用例
Expression generateErrorCase(String sqlstate);  // 如 "22001" → 超长字面量

// S6：MR 配对
Pair<Query, Query> generateMetamorphicPair(MRId mr);
```

实际实现可由调用方在 skill 侧编排，无需改 sqlancer 源码；本表只指明接口形状。

---

## §5 与 input-validity 因子的关系

`factors/` 下的 input-validity 因子把任意输入维度切成四类：

| input-validity EC | 含义 | 对应采样策略 | 期望 |
|-------------------|------|------------|------|
| **valid** | 语法语义均合法的输入 | S2 正常类加权 | 成功 |
| **boundary** | 边界值（含 ±1） | **S1** | 成功或边界语义触发 |
| **invalid** | 语义非法但语法合法（超范围/超长/越界） | **S3** | 报期望 SQLSTATE（A/B 类） |
| **malformed** | 语法/编码非法（非法 UTF8、残缺字面量） | **S3 + S4** | 报编码/语法类 SQLSTATE（22P02 等） |

策略层落地 input-validity 的方式：

1. 每个被测因子的 EC 表先按 input-validity 四类标注（在域 §3 等价类表加一列）。
2. 对 valid 类用 S2 加权采样（占大头 60%）。
3. 对 boundary 类用 S1 定向 ±1（占 20%）。
4. 对 invalid 类用 S3 反向构造触发值（占 15%）。
5. 对 malformed 类用 S3+S4 枚举非法编码/特殊残缺值（占 5%）。

> input-validity 四类与 `scenario-generation-guide.md` §3.2 的"正常+边界+错误+特殊值"四类一一对应，
> 策略层是这两套术语的执行桥梁：input-validity 是分类视角，S1–S6 是采样视角。

---

## §6 反馈闭环

策略层不是一次定死的，需与 `coverage-measurement.md` 联动：

1. 首轮按 §2 默认权重（60/20/15/5）运行 sqlancer。
2. `coverage-measurement.md` 统计实际 EC 覆盖率。
3. 未覆盖的 EC（尤其错误类、特殊值类）→ 在 S2 提升其权重，或改用 S3/S4 定向补强。
4. 过覆盖的 EC（正常类占比过高）→ 降低 S2 正常类权重。
5. 危险组合未命中 → 在 S5 强制保留矩阵行（见 `scenario-generation-guide.md` §3.3）。
6. 下一轮 sqlancer 运行，回到步骤 2。

闭环目标：因子覆盖广度 ≥80%、EC 覆盖深度 ≥90%、危险组合 100%、MR 覆盖 ≥70%（阈值见 `coverage-measurement.md` §5）。

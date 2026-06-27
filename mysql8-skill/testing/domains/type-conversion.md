# 类型转换（Type Conversion）

> 官方章节：Ch 14.3 Type Conversion in Expression Evaluation（PDF 第 99699 行起；§13.2.8 时间类型互转；CAST/CONVERT 见 §14.10 Cast Functions）。
> 本域聚焦"隐式/显式转换 × SQL_MODE × charset/collation → 比较/算术/赋值行为/SQLSTATE"，而非类型定义本身。
> MySQL 类型转换是强特有维度：与 PG 三上下文（implicit/assignment/explicit + pg_cast）不同，MySQL 按层级自动提升，且 SQL_MODE STRICT 直接决定截断报错还是警告——是 MySQL 高频假阳性/假阴性来源。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

MySQL 表达式求值时的类型转换（§14.3）与 PG 截然不同：**无 pg_cast 那种三上下文 + preferred types 体系**，而是按一组比较/算术规则自动转换，辅以 `CAST()`/`CONVERT()` 显式函数。

**比较操作转换规则**（§14.3，PDF 99715）按优先级逐条匹配：
- 任一参数为 NULL：比较结果为 NULL（`<=>` 例外，`NULL <=> NULL` 为真，无需转换）。
- 两参数均为字符串：按字符串比较（受 collation 影响）。
- 两参数均为整数：按整数比较。
- 十六进制字面量：不与数字比较时按二进制字符串处理。
- 一参数为 TIMESTAMP/DATETIME 列、另一为常量：常量转为 timestamp 再比（ODDBC 友好）；**IN() 参数不适用此规则**；子查询返回值不算常量（按两整数比）。
- 一参数为 DECIMAL：另一为 decimal/integer 时按 decimal 比，另一为浮点时按浮点比。
- 其余情况：按 **double-precision 浮点** 比较（含字符串 vs 数字）。

**算术/字符串上下文转换**（§14.3）：
- `1 + '1'` → 2（字符串转数字）。
- `CONCAT(2, ' test')` → `'2 test'`（数字转字符串，因 CONCAT 期望字符串参数）。
- `1 > '6x'` → 0（`'6x'` 转 6）、`0 = 'x6'` → 1（`'x6'` 转 0，**非数字前缀转 0**）。
- 浮点 vs 大整数比较为近似（整数先转 double，64 位整数无法精确表示 2^53 以上）。

**隐式转换层级**（无 pg_cast，按类型层级自动提升）：
INT → DECIMAL → FLOAT → DOUBLE → CHAR/VARCHAR/TEXT（数字→字符串）；
反向（字符串→数字）取前导数字部分，无数字前缀转 0。

**CAST/CONVERT 显式转换**（§14.10）：
- `CAST(expr AS type)`：type 取 `BINARY[(N)]` / `CHAR[(N)] [charset]` / `DATE` / `DATETIME` / `DECIMAL[(M[,D])]` / `DOUBLE` / `FLOAT[(p)]` / `JSON` / `NCHAR[(N)]` / `REAL` / `SIGNED [INTEGER]` / `TIME` / `UNSIGNED [INTEGER]` / `YEAR`。
- `CONVERT(expr, type)`：与 CAST 等价的函数式语法。
- `CONVERT(expr USING charset_name)`：**charset 转换专用**（与 PG 无对应），转字符串字符集。

**SQL_MODE 对转换结果的影响**（§7.5）：
- STRICT_ALL_TABLES / STRICT_TRANS_TABLES：越界/截断赋值**报错**而非警告。
- 但 §14.3 PDF 99808 明确：**SELECT 处理不应用 strict mode**（如 `WHERE varchar_col = 0` 对非数字字符串静默转 0 警告，不报错）；仅在 `CREATE TABLE ... SELECT` 等 DDL 内 SELECT 才按 strict 报错 1292。
- ERROR_FOR_DIVISION_BY_ZERO / NO_ZERO_DATE / NO_ZERO_IN_DATE 等 mode 组件影响相关转换报错行为。

**charset/collation 与转换交互**（§12.4, §12.8.4 coercibility）：
- 隐式数字→字符串转换结果字符集/排序取决于 `character_set_connection` / `collation_connection`。
- 跨 charset 比较需 `CONVERT(x USING charset)` 或 `COLLATE` 强制统一，否则报 1267。
- coercibility 决定混合 collation 比较的解析优先级（列 > 字面量 > NULL）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md) · [text-encoding](../factors/text-encoding.md) · [charset-collation](../factors/charset-collation.md)（MySQL 新增，PG 无） · [input-validity](../factors/input-validity.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（截断 1292/1406；非法日期 22007；charset 1267 归 A）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| cast 方式 | 隐式(算术/比较/CONCAT) / 显式(CAST/CONVERT) / CONVERT USING(charset) | §14.3, §14.10 |
| 类型层级方向 | 数字→字符串 / 字符串→数字 / 整数→浮点 / DECIMAL↔浮点 / 时间↔字符串 | §14.3, §13.2.8 |
| 比较上下文 | = / <=> / > / IN() / BETWEEN / 子查询 vs 常量 / JOIN ON | §14.3 |
| SQL_MODE | STRICT_ALL_TABLES / STRICT_TRANS_TABLES / 无 strict / ERROR_FOR_DIVISION_BY_ZERO / NO_ZERO_DATE | §7.5, §14.3 |
| SELECT 上下文 | 纯 SELECT / CREATE TABLE...SELECT / INSERT...SELECT | §14.3 PDF 99797 |
| CAST 目标类型 | BINARY / CHAR / DATE / DATETIME / DECIMAL(p,s) / DOUBLE / JSON / SIGNED / TIME / UNSIGNED / YEAR | §14.10 |
| 字符串内容（转数字） | 全数字 / 数字+字母前缀('6x') / 字母前缀('x6') / 空串 / 前导空格(' 1') | §14.3 |
| charset 交互 | 同 charset / 跨 charset(repertoire subset) / 跨 charset(超 subset) | §12.2.1, §12.8.4 |
| 时间字面量合法性 | 合法日期 / 非法日期('2026-02-31') / 非法格式 / NULL | §13.2.8 |
| 列被函数转换 | 是(CAST(col)) / 否(裸列) → 索引是否失效 | §14.3 PDF 99757 |

## 3. 等价类与期望行为

### 3.1 隐式数字/字符串转换（§14.3）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 算术上下文 | EC1 隐式数字提升 | `1 + 1.0`（INT→DOUBLE）/ `1 + '1'` | 2 / 2（字符串转数字）|
| 字符串上下文 | EC2 隐式数字→字符串 | `CONCAT(38.8)` | `'38.8'` |
| 比较 | EC3 字符串↔数字 | `'1' = 1` / `1 > '6x'` | 真 / 真（'6x'→6）|
| 比较 | EC4 字母前缀转 0 | `0 = 'x6'` | 真（'x6'→0）|
| 比较 | EC5 空串转 0 | `0 = ''` | 真 |
| 算术 | EC6 浮点近似 | `'9223372036854775807' = 9223372036854775807` | 真（双精度近似，可能假相等）|

### 3.2 CAST/CONVERT 显式转换（§14.10）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| CAST | EC7 数值→CHAR | `CAST(38.8 AS CHAR)` | `'38.8'` |
| CAST | EC8 字符串→SIGNED | `CAST('123' AS SIGNED)` | 123 |
| CAST | EC9 字符串→DATE 合法 | `CAST('2026-06-26' AS DATE)` | DATE 值 |
| CAST | EC10 字符串→DATE 非法 | `CAST('2026-02-31' AS DATE)` | NULL + 警告（或 strict 报错 22007）|
| CAST | EC11 CAST AS JSON | `CAST('[1,2]' AS JSON)` | JSON 值（8.0+）|
| CAST | EC12 CAST AS DECIMAL(p,s) | `CAST(1.234 AS DECIMAL(5,2))` | 1.23（截断）|
| CONVERT | EC13 CONVERT(expr,type) | `CONVERT('123', SIGNED)` | 123（同 CAST）|
| CONVERT USING | EC14 charset 转换 | `CONVERT('abc' USING utf8mb4)` | utf8mb4 字符串 |

### 3.3 SQL_MODE × 截断/越界（§7.5, §14.3）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| strict + INSERT | EC15 strict 越界报错 | INSERT INT 列值 99999 → TINYINT | **报错** 1264/1406 Out of range |
| 非 strict + INSERT | EC16 非 strict 截断警告 | 同上 | 截断 + 警告（1264）|
| strict + SELECT | EC17 SELECT 不应用 strict | `WHERE varchar_col = 0`（非数字串）| 警告 + 行匹配（不报错，§14.3 99808）|
| strict + CTAS | EC18 CTAS 内 SELECT 报错 | `CREATE TABLE t2 SELECT * FROM t1 WHERE c3 = 0` | **报错** 1292 Truncated incorrect DOUBLE |
| 非法日期 + strict | EC19 非法日期赋值 | INSERT '2026-02-31' 到 DATE 列 strict | **报错** 22007 |
| 非法日期 + 非 strict | EC20 零日期 | 同上非 strict | 零日期 '0000-00-00' + 警告 |

### 3.4 charset/collation 转换交互（§12.4, §12.8.4）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 隐式数字→字符串 | EC21 用 connection charset | `CONCAT(1)` 结果 charset | character_set_connection |
| 跨 charset 比较 | EC22 subset→superset | latin1 列(ASCII 内容) vs ascii 列 | 正常 |
| 跨 charset 比较 | EC23 超 subset | latin1 列(非 ASCII) vs utf8mb4 列 | **报错** 1267 Illegal mix of collations |
| CONVERT USING | EC24 强制统一 | `CONVERT(latin1_col USING utf8mb4) = utf8mb4_col` | 正常比较 |
| coercibility | EC25 列 vs 字面量 | varchar_col = 'lit' | 用列 collation（列 coercibility 高）|

### 3.5 不可转换 / 非法输入（§14.3, §14.10）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| CAST 非法日期 | EC26 不可转 DATE | `CAST('not-a-date' AS DATE)` | NULL + 警告 / strict 报错 22007 |
| CAST 越界 | EC27 不可转 SIGNED | `CAST('999999999999999999999' AS SIGNED)` | 截断 + 警告 1292 |
| 未知 CAST 类型 | EC28 语法错 | `CAST(x AS FOO)` | **报错** 1064 syntax |
| ENUM↔数字 | EC29 ENUM→数字 | `CAST('low' AS SIGNED)`（ENUM 值）| 索引值（1-based）|
| ENUM↔字符串 | EC30 ENUM→字符串 | `CONCAT(enum_col)` | 枚举成员字符串 |

### 3.6 隐式转换致索引失效（§14.3 PDF 99757）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 字符串列 vs 数字 | EC31 索引失效 | `WHERE varchar_col = 1` | 全表扫描（无法用索引）|
| 列被 CAST 包裹 | EC32 函数转换失效 | `WHERE CAST(int_col AS CHAR) = '1'` | 索引失效 |
| 引号字面量 | EC33 索引可用 | `WHERE varchar_col = '1'` | 索引可用 |

## 4. 边界值

| 维度 | 边界 | 期望 |
|------|------|------|
| 字符串→数字前缀 | 全数字 / 数字+字母('6x') / 字母开头('x6') / 空串 / 前导空格(' 1') | 6 / 6 / 0 / 0 / 1 |
| 浮点近似边界 | 2^53 ± 1 整数与 double 比较 | 可能假相等（§14.3 PDF 99810）|
| DECIMAL(p,s) 截断 | `CAST(1.999 AS DECIMAL(3,1))` | 2.0（四舍五入）|
| CAST 字符串长度 | `CAST(x AS CHAR(1))` 截断 | strict 报错 / 非 strict 截断 + 警告 |
| 时间格式边界 | '2026-02-29'(闰年合法) vs '2025-02-29'(非法) | 合法 / NULL+警告或 strict 报错 |
| TIMESTAMP 范围 | 1970-01-01 ~ 2038-01-19（32 位边界） | 越界报错 1292/1067 |
| BINARY(N) 截断 | `CAST('abc' AS BINARY(1))` | 'a' |
| 零日期 | '0000-00-00' 在 NO_ZERO_DATE mode | 报错 vs 允许 |

## 5. 组合覆盖建议

- **cast 方式 × 类型层级方向 × 比较上下文**：核心矩阵。必测：
  - 隐式字符串→数字（`'1'=1` 为真，字母前缀转 0）。
  - 浮点近似（大整数假相等，sqlancer 等价变形易在此假阳性）。
  - IN() 不触发 TIMESTAMP/DATETIME 列的常量提升规则。
- **SQL_MODE × SELECT 上下文 × 截断/越界**：高危组合：
  - strict + 纯 SELECT（不报错，仅警告）vs strict + CTAS（报错 1292）——同一 WHERE 在不同语句中行为不同，是 sqlancer 假阴性热点。
  - strict + INSERT 越界（报错 1406）vs 非 strict（截断警告）。
- **charset × CONVERT USING × 跨 collation 比较**：
  - 跨 charset 比较 1267；`CONVERT USING` 强制统一后正常。
  - 隐式数字→字符串用 connection charset，跨 collation JOIN 可能 1267。
- **CAST 目标类型 × input-validity × SQL_MODE**：非法日期/越界/语法错的行为矩阵（NULL+警告 vs strict 报错 vs 1064 语法）。
- **隐式转换 × 索引失效**：`varchar_col = 1` 致索引失效，sqlancer 性能 oracle 易漏检。
- sqlancer 等价 oracle：等价变形须保证隐式转换语义一致，尤其字母前缀转 0、浮点近似、SELECT 不应用 strict 三处。

## 6. 版本 delta

> 来源：MySQL 8.0 / 8.4 变更；§14.10 CAST 类型、§7.5 SQL_MODE。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 8.0 | **`CAST AS JSON` / `CAST AS DECIMAL(p,s)` 支持** | JSON/DECIMAL 显式转换回归；JSON 与字符串互转语义 |
| MySQL 8.0 | **SQL_MODE 默认包含 STRICT_TRANS_TABLES**（5.7 默认空） | 升级后越界/截断从警告变报错；INSERT 行为回归 |
| MySQL 8.0 | **ERROR_FOR_DIVISION_BY_ZERO 等并入 STRICT** | 除零行为统一为报错 |
| MySQL 8.0 | 默认 charset/collation 改为 utf8mb4/utf8mb4_0900_ai_ci | 隐式数字→字符串 connection charset 变化；跨 collation 1267 回归 |
| MySQL 8.4 | **CAST/CONVERT 行为与 collation 调整**；deprecated items 清理 | `CAST AS YEAR`/`CAST AS REAL` 等边界；utf8mb3 继续弃用影响 charset 转换 |

## 7. 关联命令

- `references/functions-operators.md`（CAST / CONVERT / CONVERT USING，§14.10 Cast Functions；隐式转换规则 §14.3）
- `references/data-types.md`（类型层级、DECIMAL(p,s)、时间类型互转 §13.2.8、ENUM 索引语义）
- `references/character-sets.md`（CONVERT USING charset、character_set_connection/collation_connection、coercibility，§12.4, §12.8.4）
- `references/ddl-dml.md`（INSERT 赋值越界/截断、CREATE TABLE ... SELECT 内 SELECT 的 strict 差异，§14.3 PDF 99797）

# 交付B（第4章）：函数/类型/转换/表达式/注释 关键约束索引（引用式）

> 说明：本文件用于收录第 4 章中“跨语句可复用”的关键限制点（参数影响、暂不支持点、行为差异）。不复述长表与语法图。
>
> 引用格式建议：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》<章节号> <条目名>，p<起>-p<止>`
>
> 文档版本基准：01 (2026-04-02)

## 4.5 函数和操作符

### 4.5 函数总览（接口约束 / 暂不支持函数）

- **内部接口禁用**：《开发指南》“SQL参考 > 函数和操作符”章节中的函数/操作符在 M-Compatibility 下属内部接口，**禁止使用**，使用可能产生预期外结果。M-Compatibility 应使用本章（4.5）列出的函数。
- **与 MySQL 同名但 M-Compatibility 尚未支持的函数**（表4-27）：`isEmpty`、`overlaps`、`point`、`regexp_instr`、`regexp_like`、`regexp_replace`、`regexp_substr`、`stddev_pop`、`stddev_samp`、`var_pop`、`var_samp`、`variance`。
- **regexp_* 报错条件**：`regexp_instr`/`regexp_like`/`regexp_replace`/`regexp_substr` 在 `m_format_dev_version` 值为 `'s2'` 及以上版本 **且** `m_format_behavior_compat_options` 包含 `'enable_conflict_funcs'` 时使用会**报错**并提示不支持；其他情况行为与《开发指南》同名函数一致。
- **不支持的系统信息/统计/管理函数**（表4-28~4-32）：如 `session_context`、`get_global_transactions_prepared_xacts`、`dbe_perf.get_global_*`、`db4ai.*` 系列、`information_schema_pg_truetypid` 等，详见对应表。
- **引用**：`《…》4.5 函数和操作符，p395`

### 4.5.1 操作符概述（支持范围 / 优先级）

- **支持的操作符类别**：逻辑（`NOT/!`、`AND/&&`、`OR/||`、`XOR`）、位（`& | ^ << >> ~`）、模式匹配（`[NOT] LIKE`、`[NOT] REGEXP`）、比较（`< > <= >= = <>/!= <=> [NOT] BETWEEN AND IS [NOT] IS [NOT] NULL`）、算术（`+ - * / % MOD DIV`）、类型转换（`BINARY` 一元）。
- **`||` 语义**：在 M-Compatibility 中 `||` 是**逻辑或**操作符（同 `OR`），**不是字符串连接符**。`||` 不能用于拼接字符串/二进制数据（见 4.6.3/4.6.4）。
- **操作符优先级**（从低到高）：`OR` < `XOR` < `AND` < `NOT` < `=` < `< > >= <=` < `LIKE` < `BETWEEN` < `IN` < `|` < `&` < `<< >>` < `+ -` < `* / % DIV MOD` < `^` < `~` < `!`。
- **引用**：`《…》4.5.1 操作符概述，p396-p398`

### 4.5.2 逻辑操作符（类型归类差异）

- **类型提升规则差异**：不同大类型操作数先提升到大类型，再按“是否为 0”计算。
  - `XOR`：所有类型入参统一归类为 `BIGINT`。
  - `AND/OR/NOT`：整数/无符号整数/BIT/YEAR/BOOL 归类为 `BIGINT`；其它类型归类为 `DOUBLE`。
- **`!` 与 `NOT`**：功能相同，但 `!` 优先级高于 `NOT`。
- **引用**：`《…》4.5.2 逻辑操作符，p399-p401`

### 4.5.3 位运算操作符（结果类型）

- **结果类型约束**：操作数均非 NULL 时，位运算结果类型为 `BIGINT UNSIGNED`；任一操作数为 NULL 时结果为 NULL。位运算支持所有已支持数据类型。
- **优先级**：按位取反 `~` > 异或 `^` > 左移 `<<` = 右移 `>>` > 与 `&` > 或 `|`。
- **引用**：`《…》4.5.3 位运算操作符，p402`

### 4.5.4 模式匹配操作符（LIKE / REGEXP 行为差异）

- **LIKE 大小写**：是否区分大小写取决于字符序，如默认 `utf8mb4_general_ci` **不区分**大小写；`BINARY/BLOB` 字段（字符序 `utf8mb4_bin`）区分大小写。
- **LIKE 等价符**：`~~` 等效于 `LIKE`，`!~~` 等效于 `NOT LIKE`。
- **LIKE 含 0 字符**：支持含 0 字符的操作数（字符串/二进制/位串类型）进行模式匹配。
- **REGEXP 转义符开关差异**：
  - `m_format_behavior_compat_options` 开启 `enable_escape_string`：支持 `\' \" \b \n \r \t \Z \\ \% \_`；`\0` 报错 `invalid byte sequence for encoding "UTF8": 0x00`。
  - 关闭 `enable_escape_string` 并设置 `standard_conforming_strings='off'`、`escape_string_warning='off'`、`backslash_quote='on'`：支持 `\uXXXX`/`\xhhh`/八进制 `\xy`/`\xyz` 等；`\0` 同样报错。
- **多字节字符风险**：词法按字节流解析，多字节字符中若含与 `\`、`'`、`\\` 一致的编码会**与 MySQL 行为不一致**，建议暂时关闭转义符开关规避。
- **引用**：`《…》4.5.4 模式匹配操作符，p403-p408`

### 4.5.5 比较函数和比较操作符（索引/连接/行比较限制）

- **索引限制**：M-Compatibility 目前**只支持 btree 和 ubtree 索引**。
- **`<>` 和 `<=>`**：**不支持索引扫描**。
- **`<=>`（NULL 安全等于）**：**不支持 hash 连接和合并连接**；**不支持行比较**（`row <=> row` 报错 `unsupported operator`）。
- **行表达式与 NULL 比较**：`< <= = >= > <>` 操作符**支持**行表达式与 NULL 值比较；`IS NULL`/`ISNULL` 支持行表达式作为参数。
- **含 0 字符操作数**：`< > <= >= = != <> <=>` 及 `BETWEEN AND` 支持（字符串/二进制/位串类型）含 0 字符操作数。
- **优先级**：不等于的计算优先级高于等于。
- **引用**：`《…》4.5.5 比较函数和比较操作符，p409-p412`

### 4.5.6 数字操作函数和算术操作符（精度/结果类型）

- **DIV 整数除法**：返回商；`/` 返回数值（小数位数 = 被除数与除数小数位数之差 + `div_precision_increment` 系统变量值，**默认 4**）。
- **算术结果类型归类**（严格按大类型，非 MySQL 的“同一数值类型”）：
  - 整数 ± 整数 → `BIGINT`；整数 ± 小数/浮点 → `DECIMAL`/`DOUBLE`；其他默认 → `BIGINT`。
  - `*`：整数×整数 → `BIGINT`；涉及小数 → `DECIMAL`；涉及浮点 → `FLOAT8`；其他默认 → `BIGINT`。
- **引用**：`《…》4.5.6 数字操作函数和算术操作符，p413-p423`

### 4.5.7 字符串函数（行为差异要点）

- **GROUP_CONCAT**：
  - `GROUP_CONCAT(... ORDER BY 数字)` 中数字**不代表**按第几个参数排序，数字仅按字面值参与排序。
  - 最大返回长度受 GUC 参数 `group_concat_max_len` 限制，**超长截断**。
  - `SEPARATOR` 默认逗号 `,`；`DISTINCT` 与 `ORDER BY` 同时使用时若 ORDER BY 引用未在 DISTINCT 列表中的列**会报错**。
- **TRIM 类函数**：`remstr` 默认为空格；`direction` 默认 `BOTH`。
- **SUBSTRING_INDEX / REPLACE 等**：返回值类型多为 `TEXT/BLOB`，注意 `LONGBLOB`/`LONGTEXT` 在二进制上下文的差异。
- **引用**：`《…》4.5.7 字符串函数，p424-p447`

### 4.5.8 日期时间函数（范围/精度/无效输入行为）

- **微秒精度参数 scale**：`DATE_FORMAT`/`TIME`/`TIMESTAMP`/`DATETIME` 等函数的 `scale` 参数有效值为 0~6 整数，**默认 0**；超过 6 按 6 处理。
- **无效日期转换**：若参数 `dt` 无效则返回空；若 `dt` 超出 `TIMESTAMP` 类型支持范围则**不发生转换**。
- **WEEK 模式参数**：省略 `mode` 时使用系统变量 `default_week_format` 的值，**默认 0**。
- **严格模式**：`sql_mode` 含 `strict_trans_tables` 时，非法/超范围输入报 error；不含时报 warning 并返回 0 值（与 4.6.5 日期类型一致）。
- **引用**：`《…》4.5.8 日期时间函数，p448-p474`

### 4.5.11 聚合函数（精度差异 / 重要约束）

- **精度差异（关键）**：聚合函数结果与**数据输入顺序相关**，不同的数据输入顺序会导致结果精度差异。`ORDER BY` 改变聚合执行顺序会导致结果精度差异；与 `WITH ROLLUP` 使用也会改变执行顺序导致精度差异。
- **GROUP_CONCAT 截断**：超 `group_concat_max_len` 截断。
- **引用**：`《…》4.5.11 聚合函数，p479-p490`

### 4.5.12 JSON 函数和操作符（深度限制 / 报错条件）

- **JSON 最大嵌套深度**：数组和对象类型最大嵌套深度为 **100**；`json_doc` 深度超过 100 时**产生报错**（适用于所有 JSON 函数）。
- **JSON 数字范围**：数字类型取值范围与 `FLOAT8` 相同（最小 -1.797693e+308，最大 1.797693e+308），超出范围**报错**。
- **JSON 作主键/索引/分区键**：JSON 数据类型**不支持**作为主键、索引键和分区键。
- **大整数存储差异**：插入 JSON 列的整数大于 `2^64-1` 或小于 `-2^63` 时，作为 `DOUBLE` 类型存储，**精度会产生部分差异**。
- **NULL 与格式错误处理顺序**：可变参数列表中若 NULL 值与格式错误同时存在，按异常先后顺序处理——NULL 在前返回 NULL，格式错误在前产生报错。
- **JSON 别名**：`JSON` 相当于 `JSONM` 的别名，但 `JSONM` **不可作为数据类型名称**使用。
- **引用**：`《…》4.5.12 JSON 函数和操作符，p491-p506`

### 4.5.13 窗口函数（PRECEDING/FOLLOWING 约束）

- **`expr PRECEDING` / `expr FOLLOWING` 约束**：
  - `expr` 的值**仅支持非负数**。
  - **仅支持在 `ROWS` 场景使用**，**不支持在 `RANGE` 场景使用**。
- **引用**：`《…》4.5.13 窗口函数，p507-p515`

### 4.5.14 加解密函数（编码差异约束）

- **gsql 客户端编码差异**：由于编码差异，**不支持**从 gsql 客户端直接复制加密后的数据进行解密，此场景解密结果会不正确。
- **IV 参数**：`str` 和 `key_str` 均不为 NULL 时，IV 参数**不可为 NULL**，否则报错。OFB 模式建议每次加密 IV 唯一；CBC/CFB 模式建议 IV 不可预测。
- **非 ASCII 字符**：数据库不会帮助转换或校验非 ASCII 字符，需用户自行处理，否则报错。
- **引用**：`《…》4.5.14 加解密函数，p516-p517`

## 4.6 数据类型

### 4.6.1 概述（支持的数据类型列表）

- **支持类型集合（摘要）**：BOOLEAN/BOOL；二进制 BINARY/VARBINARY/TINYBLOB/BLOB/MEDIUMBLOB/LONGBLOB；字符 CHAR/VARCHAR/TINYTEXT/TEXT/MEDIUMTEXT/LONGTEXT；时间 DATE/TIME/TIMESTAMP/DATETIME/YEAR；BIT；数值 TINYINT/SMALLINT/MEDIUMINT/INT/INTEGER/BIGINT/NUMERIC/DECIMAL/FLOAT/DOUBLE；JSON/ENUM/SET。
- **引用**：`《…》4.6.1 概述，p550`

### 4.6.2 布尔类型（BOOLEAN/BOOL）

- **语义**：BOOLEAN/BOOL 为 TINYINT 的同义词；可插入 1/0 之外的值（文档示例与说明）。
- **建议**：SQL 中建议 BOOLEAN 值使用 `true/false`。
- **引用**：`《…》4.6.2 布尔类型，p551`

### 4.6.3 二进制类型（BINARY/VARBINARY/BLOB…）

- **strict 模式行为差异**：
  - `sql_mode` 包含 `strict_trans_tables`：非法输入或超范围 → 报 error。
  - `sql_mode` 不包含 `strict_trans_tables`：非法输入或超范围 → 报 warning，并返回截断后的值。
- **不支持**：不支持使用 `||` 连接符连接数据（`||` 为逻辑或，见 4.5.1）。
- **引用**：`《…》4.6.3 二进制类型，p552`

### 4.6.4 字符类型（CHAR/VARCHAR/TEXT…）

- **strict 模式行为差异**：同二进制类型（`strict_trans_tables` 控制 error/warning+截断）。
- **pad_char_to_full_length 行为差异**：
  - `sql_mode` 包含 `pad_char_to_full_length` 且 CHAR 作为表列/临时变量的数据类型时：输出带尾部空格的字符串；否则输出不带尾部空格。
- **不支持**：不支持使用 `||` 连接符连接数据。
- **引用**：`《…》4.6.4 字符类型，p553-p554`

### 4.6.5 日期时间类型（TIMESTAMP 范围 / ODBC / 精度）

- **TIMESTAMP 范围差异（关键）**：`1970-01-01 00:00:01 UTC ~ 2038-01-19 03:14:07 UTC`，受数据库时区影响；DATETIME 范围为 `1000-01-01 00:00:00 ~ 9999-12-31 23:59:59`，DATE 为 `1000-01-01 ~ 9999-12-31`，YEAR 为 `1901 ~ 2155`。
- **精度 p**：TIME/TIMESTAMP/DATETIME 的 `p` 取值 0~6，**超过 6 按 6 处理**，默认 0。
- **末尾零忽略**：时间类型数据显示时**自动忽略末尾的所有零**。
- **反斜杠语义差异**：有分隔符的字符串输入中，反斜杠 `\` 在 M-Compatibility 中视作**普通标点符号**而非转义字符标志（与 MySQL 不同）。
- **ODBC 字面量不支持**：M-Compatibility **不支持** ODBC 语法字面量 `{ d 'str' }`、`{ t 'str' }`、`{ ts 'str' }`；支持标准 SQL 字面量 `DATE 'str'`、`TIME 'str'`、`TIMESTAMP 'str'`。
- **sql_mode 对非法日期的处理**：
  - `allow_invalid_dates`：月 1-12 与日 1-31 可自由组合（如 2 月 31 日可存入）。
  - 不含 `no_zero_in_date`：允许月和日为 0（如 `1999-00-00` 合法）。
  - 不含 `no_zero_date`：允许年月日均为 0（如 `0000-00-00` 合法）。
  - 含 `strict_trans_tables`：非法/超范围报 error；不含则存入 0 值。
- **TIME 分隔符**：有分隔符场景下**仅单个英文冒号**可作为分隔符（DATE/DATETIME 任意标点符号均可）。
- **引用**：`《…》4.6.5 日期时间类型，p555-p558`

### 4.6.6 位串类型（BIT）

- **n 取值**：`BIT[(n)]` 中 `n` 取值范围 `[1,64]`，不带精度时默认 1。
- **转换截断**：明确转换为 `BIT(n)` 时，右边截断或补零至 n 位，**不返回错误**。
- **JDBC setBytes 限制**：JDBC/PBE 场景下通过 `setBytes`/`setBinaryStream` 向 BIT 列插入数据，若字节流**非 4 字节对齐**则无法成功插入并报错，需用 `setString` 替代。
- **strict 模式**：含 `strict_trans_tables` 时非法/超范围报 error；不含则存入当前长度最大值。
- **引用**：`《…》4.6.6 位串类型，p559`

### 4.6.7 数值类型（整数/定点/浮点 差异）

#### 4.6.7.1 / 4.6.7.2 有符号/无符号整数

- **strict 模式**：无符号整数列输入负值，含 `strict_trans_tables` 报 error；不含报 warning 并返回数值 0。有符号整数超范围：含 strict 报 error，不含报 warning 并返回截断值。
- **ZEROFILL 属性**：设置 ZEROFILL 时按显示宽度在数值前添零；**自动添加 UNSIGNED 属性**（即使设为 SIGNED 也会转为 UNSIGNED）。
- **引用**：`《…》4.6.7.1/4.6.7.2 整数类型，p560-p563`

#### 4.6.7.3 定点数（NUMERIC/DECIMAL/DEC/FIXED）

- **精度/标度**：`p` 取值范围受约束，`s` 不大于 `p`；未指定精度时默认 `p=10, s=0`。十进制位最大 81 位。
- **DECIMAL/DEC/FIXED 映射**：`DECIMAL`、`DEC`、`FIXED` 均映射为 `NUMERIC`。
- **超标度**：输入超过标度的数值时报 **notice** 并返回截断后的值；超精度：含 strict 报 error，不含报 warning 并返回截断值或当前精度最大值。
- **引用**：`《…》4.6.7.3 定点数数值类型，p564-p565`

#### 4.6.7.4 浮点数（FLOAT/DOUBLE/REAL）—— 精度差异重点

- **近似值存储**：浮点数存储的是**近似值**（不精确），与 MySQL 一致但需注意跨平台精度差异。
- **REAL 行为差异（关键）**：
  - `sql_mode` 含 `REAL_AS_FLOAT`：`REAL` 按 `FLOAT` 存储（4 字节，6 位十进制精度）。
  - 不含 `REAL_AS_FLOAT`：`REAL` 按 `DOUBLE` 存储（8 字节，15 位十进制精度）。
- **FLOAT(p) 精度分界**：`p` 取值 `[0,53]`；`p` 在 `[0,25)` 时 `FLOAT(p)` 同 `FLOAT4`（4 字节），`p` 在 `[25,54)` 时同 `FLOAT8`（8 字节）。
- **FLOAT4/FLOAT8 精度范围**：`p` 取值 `[1,255]`，`s` 取值 `[0, min(p,30)]`。
- **超精度**：含 strict 报 error（`float field overflow`）；不含报 warning 并返回当前精度最大值。
- **ZEROFILL**：按精度和标度对整数位和小数位添零，并**自动添加 UNSIGNED 属性**。
- **引用**：`《…》4.6.7.4 浮点数数值类型，p566-p568`

### 4.6.8 JSON 类型

- **存储上限**：最大 `1073741817` 个字节。
- **JSON 字面量规范**：`null`/`true`/`false` 必须全小写；数字支持科学计数法，**不支持多余前导零**；对象 key 只能是带双引号的字符串。
- **重复 key 处理**：对象中重复 key **只保留第一个**出现的键值对；key 排序规则为：key 长度长的位于较后位置，长度相等则 ASCII 码较大的位于较后位置。
- **数字范围**：数字类型取值范围与 `FLOAT8` 相同，超出报错。
- **嵌套深度**：数组和对象类型最大嵌套深度 **100**。
- **不支持作主键/索引键/分区键**。
- **大整数存储差异**：整数 > `2^64-1` 或 < `-2^63` 时作为 `DOUBLE` 存储，精度有差异。
- **JSONM 别名**：`JSON` 是 `JSONM` 的别名，但 `JSONM` 不可作为数据类型名称使用。
- **引用**：`《…》4.6.8 JSON 类型，p569-p572`

### 4.6.9 枚举类型（ENUM）

- **创建时机**：ENUM 只在建表时可创建。
- **NULL 值下标**：NULL 值的下标为 NULL。
- **非法值处理**：宽松模式或 `INSERT IGNORE` 插入非法值时插入 0 值（空串）；严格模式下插入非法值**报错**。
- **重复成员值**：每个成员值需唯一；重复时严格模式报错，宽松模式支持创建但默认使用第一个出现的值。
- **不支持作分区键**。
- **索引限制（关键）**：ENUM 上的索引**仅支持通过整型查找**，使用字符串值**无法走索引**；ENUM 与其它类型比较**不支持走索引扫描**，需创建函数表达式索引（如 `cast_to_cstring`/`cast_to_int8`）支持。
- **引用**：`《…》4.6.9 枚举类型，p573-p575`

### 4.6.10 集合类型（SET）

- **创建时机**：SET 只在建表时可创建。
- **非法值处理**：宽松模式插入非法值插入 0 值（空串）；严格模式报错。
- **重复成员值**：需唯一；重复时严格模式报错，宽松模式支持创建但默认使用第一个出现的值。
- **不支持作分区键**。
- **索引限制（同 ENUM）**：SET 上的索引**仅支持通过整型查找**，字符串值无法走索引；与其它类型比较不支持索引扫描，需创建函数表达式索引。
- **存储空间**：4~8 字节。
- **引用**：`《…》4.6.10 集合类型，p576-p577`

## 4.7 类型转换

### 4.7.1 隐式类型转换（值存储场景解析）

- **适用场景**：隐式转换主要适用于函数调用、操作符和值存储场景。
- **值存储解析三步**：① 查找与目标字段准确匹配 → ② 尝试直接转换（已知转换函数或 UNKNOWN 文本交给目标类型输入函数）→ ③ 应用长度转换（`atttypmod`，含长度检查/截断/空白填充）。
- **基本类型分类**：INTEGER、DECIMAL、STRING、BITSTRING、FLOAT、TEMPORAL；每种基本类型之间都存在隐式转换。
- **示例差异**：FLOAT 列值插入 BINARY(5) 列时，经 FLOAT→BINARY 隐式转换 + `binary(bpchar, integer, bool)` 长度转换，结果为 `1.2e6`（非原始数值字面）。
- **引用**：`《…》4.7.1 隐式类型转换，p579`

### 4.7.2 显式类型转换（CAST / 双冒号差异）

- **CAST 支持的目标类型**（表4-78）：`SIGNED [INTEGER]`→BIGINT、`UNSIGNED [INTEGER]`→BIGINT UNSIGNED、`DATE`、`TIME`、`DATETIME`、`BINARY`→TEXT、`CHAR`→TEXT、`DECIMAL`→NUMERIC、`FLOAT`→FLOAT4、`DOUBLE`→FLOAT8、`JSON`。
- **边界值处理**：`CAST(9223372036854775808 AS SIGNED)` 返回 `-9223372036854775808`（溢出回绕）；`CAST(... AS SIGNED)` 对超边界 DECIMAL 值产生 `Truncated incorrect DECIMAL value` warning 并截断。
- **双冒号语法 `::`（关键差异）**：
  - **不建议用户使用**，可能导致结果不符合预期。
  - 设置 `m_format_dev_version='s2'` 后：双冒号行为变更为**默认隐式转换逻辑**，且支持 M-Compatibility 新增数据类型（**除 SET、ENUM**，该两种类型**不支持双冒号类型转换**）。
  - 不设置时：支持 GaussDB 原有双冒号显式转换逻辑，M-Compatibility 新增数据类型**暂不支持**双冒号转换。
- **JSON 显式转换**（表4-79）：TEXT/字符常量→按 JSON 语法解析（不符合则 ERROR）；整数→INTEGER JSON 标量；无符号整数→UNSIGNED INTEGER JSON 标量；FLOAT4/FLOAT8→DOUBLE JSON 标量；NUMERIC→DECIMAL JSON 标量；BLOB 类→BLOB JSON 字符串标量；BIT→BIT JSON 字符串标量；YEAR/TIME/DATE/TIMESTAMP/DATETIME→对应类型 JSON 字符串标量；SET/ENUM→STRING JSON 字符串标量。
- **引用**：`《…》4.7.2 显式类型转换，p580-p581`

### 4.7.3 UNION / EXCEPT / CASE 和相关构造（类型解析 + 精度差异）

- **UNION/EXCEPT/CASE 类型解析**：将不同类型表达式转换为统一目标类型，通过隐式转换实现聚合。EXCEPT 与 UNION 使用相同解析算法。
- **EXCEPT 三种形态**：`EXCEPT`（去重）、`EXCEPT ALL`（不去重）、`EXCEPT DISTINCT`（去重，同 EXCEPT）。
- **CASE 精度传递差异（关键）**：使用 `CASE WHEN` 时会进行类型转换和精度重新计算，导致输出与 CASE 子句对比出现：
  - **补零场景**：THEN 子句精度比 CASE 节点精度小时，CASE 节点末尾补零；用户变量使用所保存类型的默认精度。
  - **末尾少零场景**：多层 CASE WHEN 嵌套时，内层 CASE 执行类型转换后只保留内层精度，外层 CASE 无法得到 THEN 子句精度信息，导致末尾少零。
- **引用**：`《…》4.7.3 UNION/EXCEPT/CASE，p582-p585`

## 4.8 表达式

### 4.8.1 简单表达式：BETWEEN

- **语义差异提醒（关键）**：`BETWEEN` 在转换时会先判断 `a` 和 `x` 的比较类型，再根据该类型与 `y` 判断最终比较类型，因此在**复杂类型场景下与 `a >= x AND a <= y` 结果不相等**（示例：`'2' between 'a' AND 3.0` 返回 `t` 并产生 warning，而 `'2' >= 'a' AND '2' <= 3.0` 返回 `f`）。
- **约束**：`a BETWEEN x AND y` 中，`x` 与 `y` **不允许使用表达式**（例如 `1 < 1`）。
- **引用**：`《…》4.8.1 简单表达式（BETWEEN），p586`

### 4.8.2 条件表达式（CASE / DECODE / COALESCE / NULLIF / GREATEST / LEAST）

- **CASE**：支持对 XML 类型数据操作；省略 ELSE 且无匹配条件时结果为 NULL。
- **COALESCE**：只计算用来判断结果的参数，第一个非空参数右边的参数**不会被计算**。
- **GREATEST/LEAST**：数字表达式必须都可转换成一个普通数据类型，该类型为结果类型；列表中 NULL 值被忽略，仅当所有表达式结果均为 NULL 时结果才为 NULL；GREATEST/LEAST 至少需要两个参数。
- **引用**：`《…》4.8.2 条件表达式，p587-p590`

### 4.8.3 子查询表达式（IN / ANY / ALL 的 NULL 规则）

- **IN/NOT IN**：右侧子查询只返回一个字段；NULL 遵循 SQL 布尔值与 NULL 组合规则——若每行结果都是不等或 NULL 且至少有一个 NULL，则 IN 结果为 NULL。
- **数组表达式 IN**：支持字符串/二进制/位串类型含零字符串**不截断**。
- **ANY/SOME**：`SOME` 是 `ANY` 的同义词；`IN` 与 `ANY` 可等效替换。
- **引用**：`《…》4.8.3 子查询表达式，p591-p592`

### 4.8.4 行表达式（行比较）

- **支持的比较操作符**：`=、<>、<、<=、>、>=`。
- **不支持**：暂不支持 `<=>` 等操作符（或相似语义符）。
- **行构造要求**：操作符两边都是行构造器，两行值必须具有相同数目的字段。
- **`< <= > >=` 语义**：行中元素从左到右依次比较，直到遇到一对不相等或一对为空的元素；若这对元素中存在至少一个 NULL，则比较结果为未知 NULL。
- **`= <>` 语义**：所有字段都非空且符合条件才认为符合；任一字段非空且不符合则不符合；任一字段为空则结果为未知 NULL。
- **引用**：`《…》4.8.4 行表达式，p593-p594`

### 4.8.5 时间间隔表达式（INTERVAL）

- **语法形态**：`INTERVAL EXPR UNIT`（`INTERVAL` 与 UNIT 不区分大小写）。
- **约束**：做减法运算时**不可以将 `interval_expr` 放在左侧**（“时间间隔 - 时间”不符合逻辑，如 `interval '1' YEAR - '1998-12-03'` 报 `syntax error`）。
- **UNIT 分类**：单时间单位（MICROSECOND~YEAR）将 EXPR 解释为单一单位数值；多时间单位（SECOND_MICROSECOND~YEAR_MONTH）将 EXPR 解释为跨时间单位数值。
- **EXPR 解析**：连续数字字符解析为一个有效数字，可用任意字符隔开；有效数字个数不足时高位补 0。
- **可作入参的函数**：`DATE_ADD()`、`DATE_SUB()`、`ADDDATE()`、`SUBDATE()`、`TIMESTAMPADD()`，或直接用 `+`/`-` 与时间类型运算。
- **引用**：`《…》4.8.5 时间间隔表达式，p595-p596`

## 4.9 注释

### 4.9.1 单行注释（--）

- **默认行为**：`--` 后内容视作单行注释，不进行语法解析。
- **参数约束**：当 `m_format_behavior_compat_options` 包含 `forbid_none_space_comment` 时，`--` 后**必须有一个空格**，空格后的内容才视为单行注释。
- **注释优先级**：注释优先级**低于引号优先级**，故 `SELECT '-- abc'` 中 `-- abc` 作为字符串字面量返回，不视作注释。
- **特殊场景**：`select 'a'--;`（`--` 后无空格直接接 `;`）在默认模式下 `--` 后至行尾视作注释，返回 `'a'`；开启 `forbid_none_space_comment` 后此场景 `--` 后无空格则不视作注释。
- **引用**：`《…》4.9.1 单行注释，p597-p598`

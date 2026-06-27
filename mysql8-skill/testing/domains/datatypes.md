# 数据类型（Data Types）

> 官方章节：Ch 13 Data Types（doc §13.1 Numeric / §13.2 Date and Time / §13.3 String / §13.4 Spatial / §13.9 Other DBMS）。
> 本域聚焦 MySQL 8.4 类型行为的"输入域等价类 → 错误码/SQLSTATE"，而非逐类型语法（语法见 `references/data-types.md`）。
> JSON 类型独立域覆盖，见 [`json.md`](./json.md)；本域仅在 §3.6 简注指向。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

MySQL 类型分四大类：数值、日期/时间、字符串、空间（Spatial）。空间类型（GEOMETRY 等）单列、本域不展开。

与 PG 截然不同的关键语义：

- **SQL_MODE 主导容错**：同一"非法值"在 strict 模式下报错、在非 strict 模式下截断/置零值并告警。等价类的期望行为
  随 SQL_MODE 切换，而非固定 SQLSTATE。
- **零值（"zero" value）**：非法/越界 DATE/DATETIME/TIMESTAMP 默认转 `'0000-00-00'`（DATE）/`'0000-00-00 00:00:00'`
  （DATETIME/TIMESTAMP），而非报错；TIME 越界则裁剪到端点（`-838:59:59`/`838:59:59`）；YEAR 越界转 `0000`。
  `NO_ZERO_DATE` / `NO_ZERO_IN_DATE` / `ALLOW_INVALID_DATES` 三模式调整此行为。
- **TIMESTAMP 的 UTC 自动转换**：存时转 UTC、取时按会话 `time_zone` 转回；DATETIME 不转换。TIMESTAMP 值 0 保留给零值，
  故 `'1970-01-01 00:00:00'` 不可表示。范围上界 `2038-01-19 03:14:07` UTC（Y2038 边界）。
- **UNSIGNED / ZEROFILL / 整数显示宽度 M 全部弃用**：8.0 起弃用，8.4 沿用；ZEROFILL 隐式加 UNSIGNED；
  UNSIGNED 在 FLOAT/DOUBLE/DECIMAL 上弃用（建议改用 CHECK 约束）。
- **DECIMAL 算术恒 65 位**：M≤65、D≤30；超 scale 截断（OS 相关，通常 truncation 而非四舍五入）；与 PG numeric 不同，
  无 NaN/Infinity。
- **字符串长度按字符 vs 按字节**：CHAR/VARCHAR/TEXT 按字符计 M，受字符集字节宽与行上限 65535 字节约束；
  BINARY/VARBINARY/BLOB 按字节计。CHAR 右补空格、取时去尾空（`PAD_CHAR_TO_FULL_LENGTH` 除外）；
  BINARY 右补 `0x00`、取时不删。
- **ENUM/SET 内部存整数**：ENUM 索引 1..N、非法值→`''`(索引 0)、strict 模式报错；SET 按位掩码、非法成员忽略+告警 1265。
- **fsp（ fractional seconds precision）**：TIME/DATETIME/TIMESTAMP 支持 0–6，**默认 0**（非标准 SQL 的 6）。

测试关注点：**输入域等价类 × SQL_MODE → 触发错误码/SQLSTATE**，重点在 strict 与非 strict 行为分叉。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md) · [numeric-precision](../factors/numeric-precision.md) · [text-encoding](../factors/text-encoding.md) · [timestamp-timezone](../factors/timestamp-timezone.md) · [input-validity](../factors/input-validity.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（本域 MySQL error code：1264/1690/1406/1366/1265/1292/1067 等，多为 A 容忍）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 类型类别 | int/decimal/float/double/bit/date/time/datetime/timestamp/year/char/varchar/binary/varbinary/blob/text/enum/set | §13.1–13.3 |
| 精度（numeric） | M(1–65)、D(0–30)；FLOAT(p) p 0–24/25–53 | §13.1.1, §13.1.3 |
| 整数宽度属性 | UNSIGNED / SIGNED / ZEROFILL(弃用) / 显示宽度 M(弃用) | §13.1.6 |
| 时区行为 | TIMESTAMP(UTC 转换) / DATETIME(不转换) / TIME / `time_zone` 会话变量 | §13.2.2 |
| SQL_MODE 容错 | STRICT / 非 strict / NO_ZERO_DATE / NO_ZERO_IN_DATE / ALLOW_INVALID_DATES / NO_UNSIGNED_SUBTRACTION | §7.1.11, §13.1.7 |
| 字符集/字节宽 | utf8mb4(4B/char) / utf8mb3(3B) / latin1(1B) / binary | §13.3.1, Ch 12 |
| 长度阈值 | 255(CHAR 上限/1→2 字节长度前缀) / 65535(行上限/VARCHAR/BLOB/TEXT) / 16M(MEDIUM) / 4GB(LONG) / `max_allowed_packet` / `max_sort_length`(默认 1024) | §13.3.2–13.3.4 |
| fsp | 0–6（默认 0） | §13.2.1 |
| 枚举成员数 | ENUM ≤65535 / SET ≤64 | §13.3.1 |

## 3. 等价类与期望行为

### 3.1 整数（TINYINT/SMALLINT/MEDIUMINT/INT/BIGINT）

| 因子 | 等价类 | 代表值 | 期望行为 / error code |
|------|--------|--------|------------------------|
| 值域 | EC1 零/正/负正常 | `0`/`+127`/`-128`(TINYINT) | 正常 |
| 值域 | EC2 有符号上界 | TINYINT `127` | 正常 |
| 值域 | EC3 有符号越界上 | TINYINT `128` | strict：报错 1264(22003)；非 strict：裁剪到 127 + 告警 1264 |
| 值域 | EC4 有符号越界下 | TINYINT `-129` | strict：1264；非 strict：裁剪到 -128 + 告警 |
| 值域 | EC5 UNSIGNED 范围 | INT UNSIGNED `4294967295` | 正常（PG 无 UNSIGNED，关键差异）|
| 值域 | EC6 UNSIGNED 越界 | INT UNSIGNED `-1` 或 `4294967296` | strict：1264；非 strict：裁剪到 0 / 4294967295 + 告警 |
| 表达式 | EC7 BIGINT 算术溢出 | `9223372036854775807 + 1` | 报错 1690(22003)（不论 SQL_MODE）|
| 表达式 | EC8 UNSIGNED 减法负 | `CAST(0 AS UNSIGNED) - 1` | 默认报错 1690(22003)；`NO_UNSIGNED_SUBTRACTION` 下得 -1 |
| 弃用属性 | EC9 ZEROFILL | `INT(4) ZEROFILL`，存 5 | 取出 `0005`；属性弃用告警；表达式/UNION 中忽略 ZEROFILL |
| 字面 | EC10 非数字串入整数列 | `'abc'` 入 INT | 报错 1366(22007)（strict）/ 截断为 0 + 告警（非 strict）|

### 3.2 DECIMAL / FLOAT / DOUBLE / BIT

| 因子 | 等价类 | 代表值 | 期望行为 / error code |
|------|--------|--------|------------------------|
| 精度 | EC1 正常定点 | DECIMAL(5,2) `999.99` | 正常 |
| 精度 | EC2 超 scale | DECIMAL(5,2) `1.234` | 截断到 `1.23`（OS 相关，通常 truncation）；非报错 |
| 精度 | EC3 超 precision | DECIMAL(5,2) `10000` | strict：1264(22003)；非 strict：裁剪到 999.99 + 告警 |
| 精度 | EC4 超 M(65)/D(30) | DECIMAL(66,0) | 建表报错 1427(42000) |
| 浮点 | EC5 FLOAT 正常 | `3.14` | 正常（近似值，比较不可当精确）|
| 浮点 | EC6 FLOAT(M,D) 弃用 | `FLOAT(7,4)` | 建表成功 + 弃用告警；`999.00009`→`999.0001`（四舍五入）|
| 浮点 | EC7 FLOAT(p) 选型 | FLOAT(24)→FLOAT / FLOAT(25)→DOUBLE | 4B / 8B 存储 |
| 弃用 | EC8 DECIMAL UNSIGNED | `DECIMAL(5,2) UNSIGNED` | 建表成功 + 弃用告警（建议改 CHECK）|
| BIT | EC9 BIT 正常 | BIT(6) `b'101'` | 左补零成 `b'000101`，存 5 |
| BIT | EC10 BIT 超 M | BIT(65) | 建表报错（M 须 1–64）|

### 3.3 DATE / TIME / DATETIME / TIMESTAMP / YEAR

| 因子 | 等价类 | 代表值 | 期望行为 / error code |
|------|--------|--------|------------------------|
| 值域 | EC1 DATE 正常 | `'2026-06-26'` | 正常 |
| 值域 | EC2 TIMESTAMP 正常 | `'2026-06-26 10:00:00'` | 存 UTC，取按会话 `time_zone` |
| 时区 | EC3 TIMESTAMP 跨时区 | 存后改 `time_zone` 再取 | 取出值变化（DATETIME 不变）|
| 值域 | EC4 TIMESTAMP 下限 | `'1970-01-01 00:00:00'` | 不可表示（0 保留给零值）→ 转零值或报错 |
| 值域 | EC5 TIMESTAMP 2038 边界 | `'2038-01-19 03:14:07'` | 正常；加 1 秒→越界 1264/1292 |
| 值域 | EC6 DATETIME 上限 | `'9999-12-31 23:59:59'` | 正常 |
| 零值 | EC7 非法日期 | `'2026-02-31'` | 默认转 `'0000-00-00'`；`ALLOW_INVALID_DATES` 下接受；`NO_ZERO_IN_DATE`+strict 报错 1067/1292 |
| 零值 | EC8 零日期 | `'0000-00-00'` | 默认接受；`NO_ZERO_DATE`+strict 报错 |
| 零值 | EC9 零月零日 | `'2026-00-00'` | 默认接受；`NO_ZERO_IN_DATE` 下报错 |
| 格式 | EC10 非法格式 | `'2026/13/45'` | 报错 1292(22007) truncated incorrect datetime |
| 格式 | EC11 2 位年 | `'69-01-01'` / `'70-01-01'` | 00-69→2000-2069；70-99→1970-1999 |
| TIME | EC12 TIME 越界 | `'900:00:00'` | 裁剪到 `838:59:59`（非零值策略）+ 告警/报错 |
| YEAR | EC13 YEAR 正常 | `2026` / `'2026'` | 正常（1901–2155）|
| YEAR | EC14 YEAR 越界 | `2156` | 转零值 `0000` 或报错 |
| 自动 | EC15 TIMESTAMP 自动更新 | 首列 TIMESTAMP（`explicit_defaults_for_timestamp=OFF`）| INSERT/UPDATE 未显式赋值→自动填 `CURRENT_TIMESTAMP` |
| 自动 | EC16 DATETIME ON UPDATE | `DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | 显式声明后同样自动 |
| fsp | EC17 fsp 越界 | `TIMESTAMP(7)` | 建表报错（须 0–6）|

### 3.4 CHAR / VARCHAR / BINARY / VARBINARY / TEXT / BLOB

| 因子 | 等价类 | 代表值 | 期望行为 / error code |
|------|--------|--------|------------------------|
| 长度 | EC1 CHAR 空串 | `''` | 正常；CHAR(0) 仅取 NULL/'' |
| 长度 | EC2 CHAR 右补空格 | CHAR(4) `'ab'` | 存 `'ab  '`，取时去尾空→`'ab'`（`PAD_CHAR_TO_FULL_LENGTH` 除外）|
| 长度 | EC3 VARCHAR 尾空保留 | VARCHAR(4) `'ab '` | 存取均保留 `'ab '`（标准 SQL）|
| 长度 | EC4 VARCHAR 超长 | VARCHAR(4) `'abcde'` | strict：报错 1406(22001) data too long；非 strict：截断到 `'abcd'` + 告警 |
| 长度 | EC5 CHAR 超长 | CHAR(4) `'abcde'` | 截断到 `'abcd'`（非空格字符截断，strict 报 1406）|
| 字节宽 | EC6 VARCHAR 受行上限 | utf8mb4 VARCHAR(21844) | 正常；超 65535 字节行上限→建表报错 1118(42000) |
| 字节宽 | EC7 多列共享行上限 | 多个 VARCHAR 总字节超 65535 | 建表报错 1118 |
| 二进制 | EC8 BINARY 补 0x00 | BINARY(3) `'a'` | 存 `61 00 00`，取 `610000`；`c='a'` 为假，`c='a\0\0'` 为真 |
| 二进制 | EC9 VARBINARY 不补 | VARBINARY(3) `'a'` | 原样存 `'a'` |
| BLOB/TEXT | EC10 超类型上限 | LONGBLOB >4GB | 受 `max_allowed_packet` 限制，传输报错 1153(08S01) |
| BLOB/TEXT | EC11 截断 | TEXT 超长 | 非 strict 截断+告警；strict 报 1406 |
| BLOB/TEXT | EC12 无 DEFAULT | `TEXT DEFAULT 'x'` | 建表报错 1101(42000) |
| 排序 | EC13 max_sort_length | TEXT 排序 | 仅前 1024 字节参与排序（可调 `max_sort_length`）|
| 编码 | EC14 非法字节序列 | utf8mb4 列存非法 UTF8 字节 | 报错 1366(22007) incorrect string value |
| 字符集 | EC15 CHARACTER SET binary | `VARCHAR(10) CHARACTER SET binary` | 静默转为 VARBINARY(10) |

### 3.5 ENUM / SET

| 因子 | 等价类 | 代表值 | 期望行为 / error code |
|------|--------|--------|------------------------|
| ENUM 值 | EC1 正常成员 | ENUM('a','b') `'b'` | 存索引 2，取 `'b'` |
| ENUM 值 | EC2 非法字符串 | ENUM('a','b') `'c'` | 非 strict：存 `''`(索引 0)+告警 1265；strict：报错 1265(01000→strict 升级) |
| ENUM 值 | EC3 数字当索引 | ENUM('a','b','c') 存 `2` | 解释为索引→存 `'b'`；存 `'2'` 匹配成员则存 `'2'` |
| ENUM 值 | EC4 NULL | ENUM 允许 NULL，存 NULL | 索引 NULL；NOT NULL 默认首成员 |
| ENUM 值 | EC5 数字串混淆 | ENUM('0','1','2') 存 `2` vs `'2'` vs `'3'` | `2`→`'1'`(索引2)；`'2'`→`'2'`(匹配)；`'3'`→`'2'`(索引3) |
| ENUM 定义 | EC6 成员数超限 | ENUM 65536 个 | 建表报错 |
| ENUM 定义 | EC7 重复成员 | ENUM('a','a') | 告警；strict 报错 |
| SET 值 | EC8 正常多成员 | SET('a','b','c','d') `'d,a'` | 规范化为 `'a,d'`（按定义序）|
| SET 值 | EC9 含非法成员 | SET('a','b') `'a,x'` | 忽略 `x`+告警 1265（strict 报错）|
| SET 值 | EC10 数字当位掩码 | SET('a','b','c','d') 存 `9`(1001) | →`'a,d'` |
| SET 定义 | EC11 成员数超限 | SET 65 个 | 建表报错 |

### 3.6 JSON（简注）

JSON 类型独立域覆盖，见 [`json.md`](./json.md)。关键边界：非法 JSON 报 3140/3141/3146(22032)；大小受 `max_allowed_packet`；
列不可直接索引（经生成列/函数索引/multi-valued index）。本域不重复。

## 4. 边界值

| 类型 | 边界 | 期望 |
|------|------|------|
| TINYINT | ±128 / 0..255 | -128 正常 / 127 正常 / +128 报 1264(strict)；UNSIGNED 255 正常 / 256 报 1264 |
| SMALLINT | ±32768 / 0..65535 | 同上模式 |
| MEDIUMINT | ±8388608 / 0..16777215 | 同上模式 |
| INT | ±2147483648 / 0..4294967295 | 同上模式 |
| BIGINT | ±9223372036854775808 / 0..18446744073709551615 | 同上模式；算术溢出报 1690 |
| DECIMAL | M=65, D=30 | 超 M/D 建表报 1427；超列 precision strict 报 1264 |
| FLOAT | ±3.402823466E+38 | 越界 strict 报 1264 / 裁剪到端点 |
| DOUBLE | ±1.7976931348623157E+308 | 同上 |
| BIT | M 1–64 | 超 64 建表报错 |
| DATE | '1000-01-01'..'9999-12-31' | 越界转零值或报错 |
| DATETIME | '1000-01-01 00:00:00'..'9999-12-31 23:59:59' | 同上 |
| TIMESTAMP | '1970-01-01 00:00:01'..'2038-01-19 03:14:07' UTC | 下限 00:00:00 不可表示；上限+1s 报 1264 |
| TIME | '-838:59:59'..'838:59:59' | 越界裁剪到端点（非零值策略）|
| YEAR | 1901–2155 / 0000 | 越界转 0000 |
| CHAR | M 0–255 | 超长 strict 报 1406 |
| VARCHAR | M 0–65535（受行字节上限约束）| 超 65535 字节行报 1118 |
| BLOB/TEXT | 255 / 65535 / 16M / 4GB | 超 `max_allowed_packet` 传输报 1153 |
| ENUM | ≤65535 成员 | 超限建表报错 |
| SET | ≤64 成员 | 超限建表报错 |

## 5. 组合覆盖建议

- **类型 × SQL_MODE × 输入有效性**：pairwise 选取（类型类别 × strict/非 strict × 合法/边界/非法）。
  最危险组合：整数越界、DECIMAL 超精度、DATE 非法、VARCHAR 超长、ENUM 非法值——每类在 strict/非 strict 下期望分叉。
- **TIMESTAMP × time_zone × DEFAULT/ON UPDATE**：自动初始化与 UTC 转换叠加，`explicit_defaults_for_timestamp` 开关是热点。
- **VARCHAR × 字符集字节宽 × 行上限**：utf8mb4(4B) 下 VARCHAR 实际字符上限远小于 65535；多列共享行上限易触发 1118。
- **BLOB/TEXT × max_allowed_packet × max_sort_length**：大字段传输/排序截断边界。
- **ENUM/SET × 数字 vs 字符串字面**：索引与成员值的混淆是 MySQL 特有缺陷高发区。
- **类型 × 字符集/排序规则**：见 [`charset-collation.md`](./charset-collation.md)，`_bin` collation 与 BINARY 属性差异。

## 6. 版本 delta

> 来源：`version-delta/mysql-8.4-changelog.md`（待建）+ §13.1.6/§13.3.1 弃用说明。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | **整数显示宽度 M 弃用**（`INT(11)` 仅元数据，不影响范围）| 旧 DDL 含显示宽度→弃用告警；范围不变回归 |
| 8.0 | **ZEROFILL 弃用**（隐式 UNSIGNED）| ZEROFILL 列弃用告警；表达式/UNION 中忽略；建议 LPAD() 替代 |
| 8.0 | **UNSIGNED 弃用于 FLOAT/DOUBLE/DECIMAL** | 弃用告警；建议 CHECK 约束替代 |
| 8.0 | `explicit_defaults_for_timestamp` 默认 ON | TIMESTAMP 不再自动赋 DEFAULT/ON UPDATE；需显式声明；旧表升级回归 |
| 8.0 | `BIGINT UNSIGNED` 与 `NO_UNSIGNED_SUBTRACTION` 语义稳定 | 减法负结果报 1690 vs 得负值 |
| 8.4 | **AUTO_INCREMENT 不再支持 FLOAT/DOUBLE**（§13.1.6）| 升级到 8.4 前须移除该属性或转整型；建表/ALTER 报错回归 |
| 8.4 | **BINARY 属性弃用**（§13.3.1，建议改 `_bin` collation）| `VARCHAR(10) BINARY` 弃用告警；`CHARACTER SET binary` 仍可转 BINARY 类型 |

## 7. 关联命令

- [`references/data-types.md`](../../references/data-types.md)（各类型完整语法、属性、存储需求）
- [`references/ddl-dml.md`](../../references/ddl-dml.md)（CREATE TABLE 列定义、ALTER TABLE 改类型、INSERT 赋值截断）
- [`references/character-sets.md`](../../references/character-sets.md)（CHARACTER SET / COLLATE / `_bin` collation）
- 关联测试域：[`json.md`](./json.md)（JSON 类型）· [`charset-collation.md`](./charset-collation.md)（字符集与排序）

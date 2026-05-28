# 交付B（第4章）：函数/类型/转换/表达式/注释 关键约束索引（引用式）

> 说明：本文件用于收录第 4 章中“跨语句可复用”的关键限制点（参数影响、暂不支持点、行为差异）。不复述长表与语法图。
>
> 引用格式建议：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》<章节号> <条目名>，p<起>-p<止>`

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
- **不支持**：不支持使用 `||` 连接符连接数据。
- **引用**：`《…》4.6.3 二进制类型，p552`

### 4.6.4 字符类型（CHAR/VARCHAR/TEXT…）

- **strict 模式行为差异**：同二进制类型（`strict_trans_tables` 控制 error/warning+截断）。
- **pad_char_to_full_length 行为差异**：
  - `sql_mode` 包含 `pad_char_to_full_length` 且 CHAR 作为表列/临时变量的数据类型时：输出带尾部空格的字符串；否则输出不带尾部空格。
- **不支持**：不支持使用 `||` 连接符连接数据。
- **引用**：`《…》4.6.4 字符类型，p553`

## 4.8 表达式

### 4.8.1 简单表达式：BETWEEN

- **语义差异提醒**：在复杂类型场景下，`BETWEEN` 的转换规则可能与 `a >= x AND a <= y` 结果不相等（文档解释）。
- **约束**：`a BETWEEN x AND y` 中，`x` 与 `y` 不允许使用表达式（例如 `1 < 1`）。
- **引用**：`《…》4.8.1 简单表达式（BETWEEN），p586`

### 4.8.4 行表达式（行比较）

- **支持的比较操作符**：`=、<>、<、<=、>、>=`。
- **不支持**：暂不支持 `<=>` 等操作符（或相似语义符）。
- **引用**：`《…》4.8.4 行表达式，p593`

### 4.8.5 时间间隔表达式（INTERVAL）

- **语法形态**：`INTERVAL EXPR UNIT`。
- **约束**：做减法运算时不可以将 `interval_expr` 放在左侧（“时间间隔 - 时间”不符合逻辑）。
- **引用**：`《…》4.8.5 时间间隔表达式，p595-p596`

## 4.9 注释

### 4.9.1 单行注释（--）

- **默认行为**：`--` 后内容视作单行注释，不进行语法解析。
- **参数约束**：当 `m_format_behavior_compat_options` 包含 `forbid_none_space_comment` 时，`--` 后必须有一个空格，空格后的内容才视为单行注释。
- **引用**：`《…》4.9.1 单行注释，p597`


# 共用因子：数据类型类别（data-type-category）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `indexing` · `storage-engine`。

## 定义

值的数据类型所属类别，决定可索引性（FULLTEXT/SPATIAL 需特定类型）、隐式转换路径、InnoDB 行内/溢出存储、
ENUM/SET 的数值内部表示与值≠序号陷阱。是类型行为、转换、存储、索引的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 大类 | numeric（TINYINT…BIGINT/DECIMAL/FLOAT/DOUBLE/BIT）/ datetime（DATE/TIME/DATETIME/TIMESTAMP/YEAR）/ string（CHAR/VARCHAR/BINARY/VARBINARY/TEXT/BLOB）/ JSON / ENUM / SET / spatial / boolean（TINYINT(1) 别名） | Ch 13 |
| 长度形态 | 定长（CHAR/BINARY，补齐）/ 变长（VARCHAR/VARBINARY/TEXT/BLOB） | Ch 13 |
| 存储 | InnoDB 行内 / 溢出页（TEXT/BLOB 超过行格式阈值溢出） | Ch 17（InnoDB 行格式） |
| ENUM/SET 内部 | 存为整数序号（1-based）；ENUM 单值、SET 位图 | Ch 13.3.5、13.3.6 |
| 聚合类型解析 | SUM/AVG/GROUP_CONCAT 按数值/字符串类别推导结果类型 | Ch 14（Aggregate Functions） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 定长 string | CHAR/BINARY | 末尾补空格/0x00；比较忽略尾随空格（PAD SPACE） |
| EC2 变长 string | VARCHAR/TEXT/BLOB | 超阈值→InnoDB 溢出页 |
| EC3 数值类别 | INT/DECIMAL/DOUBLE | 算术运算与隐式提升（INT→DECIMAL→DOUBLE） |
| EC4 日期类别 | DATE/DATETIME/TIMESTAMP | 时态函数；TIMESTAMP 时区转换（≠DATETIME） |
| EC5 JSON | JSON | 二进制 LOB 存储；JSON 函数；不可 DEFAULT 非常量 |
| EC6 ENUM/SET | ENUM('a','b') | 存为序号；`WHERE col=1` 命中序号非字符串值（值≠序号陷阱） |
| EC7 boolean | TINYINT(1) | 0=false、非0=true；TRUE/FALSE 为 1/0 常量 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，类型行为等价类按此展开 |
| type-conversion | `type-conversion.md` | 类别决定隐式 cast 路径与聚合类型解析（Ch 14） |
| indexing | `indexing.md` | 类型决定可用访问方法：FULLTEXT 需 CHAR/VARCHAR/TEXT；SPATIAL 需 spatial 且 NOT NULL；functional index 需确定性表达式 |
| storage-engine | `storage-engine.md` | InnoDB 行格式决定 TEXT/BLOB 溢出；MyISAM vs InnoDB 存储差异 |

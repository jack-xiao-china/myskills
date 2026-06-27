# 共用因子：字符集与排序规则（charset-collation）

> 跨域共用因子。被引用：`charset-collation` · `datatypes` · `type-conversion`。

## 定义

MySQL 字符集（charset）与排序规则（collation）的组合：字符集决定字节编码，排序规则决定比较/排序/去重语义。
影响字符串列存储、索引键序、JOIN 列比较、`_ci`（大小写不敏感）/`_cs`/`_bin` 比较、隐式转换与主从一致性。utf8mb4 为 8.0 默认字符集。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 字符集 | utf8mb4（默认）/ utf8mb3 / latin1 / binary / ascii / utf16/utf32 | Ch 12 |
| 排序规则 | `*_bin`（二进制）/ `*_ci`（大小写不敏感）/ `*_cs`（大小写敏感）/ `*_0900_ai_*`（口音不敏感 8.0） | Ch 12 |
| 默认组合 | utf8mb4_0900_ai_ci（8.0 默认） | §12.5 |
| 连接级 | `SET NAMES` / `character_set_client` / `collation_connection` | §12.4 |
| 列级 | `col VARCHAR(...) CHARACTER SET ... COLLATE ...` | §15.1.20 |
| 表级/库级 | `DEFAULT CHARACTER SET` / `DEFAULT COLLATE` | §15.1.12、§15.1.20 |
| 强制转换 | `_utf8mb4'str'` / `CONVERT(expr USING cs)` / `COLLATE` 子句 | §14.8.3、§14.10 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 utf8mb4_bin | `COLLATE utf8mb4_bin` | 二进制逐字节比较，大小写/口音敏感 |
| EC2 utf8mb4_0900_ai_ci | `COLLATE utf8mb4_0900_ai_ci` | 大小写+口音不敏感，`'Abc'='abc'` 去重为同一键 |
| EC3 latin1_swedish_ci | `COLLATE latin1_swedish_ci` | 单字节，大小写不敏感；与 utf8mb4 比较需转换 |
| EC4 binary | `COLLATE binary`（BINARY/VARBINARY） | 字节级比较，无字符语义 |
| EC5 跨字符集比较 | `utf8mb4_col = latin1_col` | 隐式转换到共同字符集，可能使索引失效 |
| EC6 跨 collation 比较 | `c1 COLLATE a = c2 COLLATE b`（不同 collation） | 报 ER_CANT_AGGREGATE_2COLLATIONS(1267) |
| EC7 连接字符集 | `SET NAMES latin1` 后插入 utf8mb4 字符 | 字节被按 latin1 解释，乱码或截断 |
| EC8 PAD 空格差异 | `NO PAD` vs `PAD SPACE` collation | `='a '` 行为不同；utf8mb4_0900_* 为 NO PAD |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| charset-collation | `charset-collation.md` | 主因子，字符集×collation 矩阵按此展开 |
| datatypes | `datatypes.md` | 字符串类型存储长度与 charset 字节数相关（utf8mb4 一字最多 4 字节） |
| type-conversion | `type-conversion.md` | 跨 charset/collation 比较的隐式转换与索引失效 |

# 共用因子：Oracle 兼容度（oracle-compat-level）

> GaussDB 特有因子。被引用：`oracle-compat`(域) · `type-conversion` · `datatypes`。

## 定义

GaussDB 数据库兼容模式（DBCOMPATIBILITY = A/B/C/PG/M）及 A 模式下 Oracle 兼容子版本
（a_format_version / a_format_dev_version）与 `behavior_compat_options` 开关集合，
决定函数语义、类型转换链、空串=NULL、DATE 类型替换、CHAR 字节/字符计数等 Oracle 兼容行为。
A 模式（默认）为 Oracle 兼容，本因子聚焦 A 模式对 SQL 语义的系统性影响。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| DBCOMPATIBILITY | A（Oracle）/ B（MySQL）/ C（Teradata）/ PG / M | §CREATE DATABASE、§4.2.4 |
| 默认模式 | A（Oracle 兼容） | §CREATE DATABASE |
| A 模板库 | templatea（A 库默认复制源） | §3 |
| a_format_version | '10c' 等 Oracle 兼容子版本 | §7、§14 GUC |
| a_format_dev_version | 's1' / 's2' | §7、§14 GUC |
| 空串语义（A 模式） | 默认空串→NULL | §7.3.4、§CREATE DATABASE |
| support_zero_character | on 时空串可存取（覆盖 A 默认） | §14 GUC |
| DATE 替换（A 模式） | DATE→TIMESTAMP(0) WITHOUT TIME ZONE | §7.3.6、§CREATE DATABASE |
| CHAR/VARCHAR 计数 | PG 模式按字符；A/B/C 按字节 | §CREATE DATABASE |
| 串→整数转换 | B 模式非法串→0；A/PG/C 报错 | §7 |
| behavior_compat_options | proc_outparam_override / enable_funcname_with_argsname / a_hash_bpchar / sys_function_without_brackets / plsql_security_definer 等 | §14 GUC |
| proc_outparam_override | A 模式下 OUT/IN OUT 参数生效 | §14 GUC、§PL/SQL |
| enable_volatile_match_index | A 模式 + ON 时 volatile 函数可匹配索引 | §14 GUC |
| enable_immutable_optimization | A 模式 + ON 时常量参数 immutable 存储过程免逐行执行 | §14 GUC |
| a_format_date_timestamp | on 时 current_date 返回含时间 timestamp | §14 GUC |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 A 模式默认 | `CREATE DATABASE db DBCOMPATIBILITY='A'` | Oracle 兼容，空串=NULL，DATE→TIMESTAMP(0) |
| EC2 B 模式 | `DBCOMPATIBILITY='B'` | MySQL 兼容，反引号标识符，非法串→整数取 0 |
| EC3 PG 模式 | `DBCOMPATIBILITY='PG'` | PG 语义，CHAR 按字符计，DATE 仅日期 |
| EC4 C 模式 | `DBCOMPATIBILITY='C'` | Teradata 兼容 |
| EC5 M 模式 | `DBCOMPATIBILITY='M'` | M-Compatibility（MySQL 增强，推荐于 B） |
| EC6 A + 空串=NULL | A 库 `INSERT t(c) VALUES('')` | 空串被转 NULL |
| EC7 A + support_zero_character | A 库 + GUC on | 空串可正确存取，不再转 NULL |
| EC8 A + DATE 替换 | A 库 `DATE '2026-01-01 12:00:00'` | 8 字节 TIMESTAMP(0)，含时分秒 |
| EC9 A + CHAR 按字节 | A 库 `CHAR(3)` 存中文（UTF8） | 仅 1 中文字符（3 字节） |
| EC10 PG + CHAR 按字符 | PG 库 `CHAR(3)` 存中文 | 3 中文字符 |
| EC11 A + 10c/s1 | a_format_version=10c, a_format_dev_version=s1 | 启用 EMPTY_CLOB、默认 DATE 值等细粒度 Oracle 行为 |
| EC12 A + proc_outparam_override | A 库 + 选项 on | OUT/IN OUT 参数生效（默认被忽略） |
| EC13 A + volatile 索引匹配 | A 库 + enable_volatile_match_index=ON | volatile 函数可匹配索引 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| oracle-compat | `oracle-compat.md` | 主域，兼容模式与子版本开关决定 Oracle 兼容行为全集 |
| type-conversion | `type-conversion.md` | A 模式串→整数报错（vs B 取 0）、CHAR/VARCHAR2/CLOB→NUMBER 近似转换链 |
| datatypes | `datatypes.md` | DATE→TIMESTAMP(0)、CHAR 字节/字符计数、空串=NULL 由兼容模式驱动 |

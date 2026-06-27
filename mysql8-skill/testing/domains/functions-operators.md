# 函数与操作符（Functions & Operators）

> 官方章节：Ch 14 Functions and Operators（内置/聚合/窗口/JSON/位/加密/信息）、Ch 15 Character Sets、Ch 27 Stored Objects（CREATE FUNCTION）。
> 命令语法见 `references/functions-operators.md`。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

MySQL 函数按**确定性**与**类别**分类，二者直接影响 binlog 复制、函数索引、优化器折叠与 charset/时区行为。

确定性（PDF 120004 起）：
- **DETERMINISTIC**：相同输入恒同结果，无副作用。binlog STATEMENT 模式下存储函数**必须**声明 DETERMINISTIC 或 NO SQL/READS SQL DATA（否则报 1418，PDF 220650）。
- **NOT DETERMINISTIC**（默认）：每次结果可能不同（`NOW()`/`UUID()`/`RAND()`/`CONNECTION_ID()`），不可用于函数索引表达式。

类别：
- **内置函数**：字符串/数值/日期时间/聚合/JSON/窗口(8.0+)/位/加密/信息/控制流。
- **窗口函数**（8.0+，PDF 99030）：`ROW_NUMBER()/RANK()/DENSE_RANK()/LAG()/LEAD()/NTILE()/NTH_VALUE()/CUME_DIST()/PERCENT_RANK()/FIRST_VALUE()/LAST_VALUE()`，需 `OVER()` 子句。
- **JSON 函数**（PDF 97194）：`JSON_EXTRACT()/JSON_OBJECT()/JSON_ARRAY()/JSON_VALUE()/JSON_TABLE()/JSON_CONTAINS()/JSON_MERGE_PATCH()` 等。
- **存储函数**（CREATE FUNCTION，PDF 119837）：SQL/PL 体，受 DETERMINISTIC/SQL SECURITY 控制。
- **UDF（可加载）**：C/C++ 编写，`CREATE FUNCTION ... SONAME`（见 `component-plugin-clone.md`）。

操作符：算术（`+ - * / DIV % MOD`）、比较（`= <> != <=> > >= < <=`、`BETWEEN/IN/IS NULL/LIKE REGEXP`）、逻辑（`AND/OR/NOT`/`&& || !`）、赋值（`:=`、`=` 在 SET 上下文）、位（`& | ^ ~ << >>`）。

SQL_MODE 影响：`ONLY_FULL_GROUP_BY` 改变聚合非分组列行为；`PIPES_AS_CONCAT` 改变 `||` 语义；`ANSI_QUOTES` 改变标识符引号；`ERROR_FOR_DIVISION_BY_ZERO`/`NO_ENGINE_SUBSTITUTION` 等影响函数与表达式报错。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md)（MySQL 适配 DETERMINISTIC/NOT DETERMINISTIC） · [data-type-category](../factors/data-type-category.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（函数错误归 A）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 函数类别 | 字符串/数值/日期/聚合/JSON/窗口/位/加密/信息/控制流 | Ch 14 |
| 确定性 | DETERMINISTIC / NOT DETERMINISTIC | Ch 27.4 |
| 参数形态 | 普通 / 变参 / 默认值 / 命名 | Ch 14 |
| 返回类型 | 标量 / 聚合 / 窗口（行集）/ 表值(JSON_TABLE) | Ch 14 |
| 聚合 vs 标量 vs 窗口 | 三类语义 | Ch 14.20-21 |
| charset 敏感 | 是（LENGTH/CHAR_LENGTH/CONCAT） / 否 | Ch 15 |
| 时区敏感 | 是（NOW/CURTIMESTAMP/CONVERT_TZ） / 否 | Ch 14.6 |
| SQL_MODE | ONLY_FULL_GROUP_BY / PIPES_AS_CONCAT / ANSI_QUOTES / 默认 | Ch 7 |
| binlog 模式 | STATEMENT / ROW / MIXED | Ch 19.x |
| SQL SECURITY | INVOKER / DEFINER | Ch 27.4 |
| 语言 | SQL / 单一语句 PL | Ch 27.4 |

## 3. 等价类与期望行为

### 3.1 确定性 × binlog × 函数索引

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| DETERMINISTIC | EC1 函数索引 | `CREATE INDEX i ON t ((upper(c)))` | 允许（须确定性表达式）|
| NOT DETERMINISTIC | EC2 函数索引 | `CREATE INDEX i ON t ((now()))` | **报错**（非确定性不可索引）|
| 非 DETERMINISTIC + binlog STATEMENT | EC3 存储函数 | `CREATE FUNCTION f() RETURNS INT BEGIN RETURN rand(); END` | **报错** 1418（PDF 220650）|
| DETERMINISTIC 误标 | EC4 误标复制 | 标 DETERMINISTIC 但体含 `now()` | binlog 不安全复制（**高危**）|
| DETERMINISTIC 常量折叠 | EC5 计划期 | `WHERE left(c,1)='a'` 常量部分 | 优化期求值 |

### 3.2 函数类别等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 聚合 | EC1 标量聚合 | `SELECT COUNT(*), SUM(v) FROM t` | 单行结果 |
| 聚合 + GROUP BY | EC2 分组聚合 | `GROUP BY k` | 每组一行 |
| 聚合 + ONLY_FULL_GROUP_BY | EC3 非分组列 | SELECT 非分组列未聚合 | **报错** |
| 窗口 | EC4 OVER() 全表 | `ROW_NUMBER() OVER ()` | 每行序号 |
| 窗口 + PARTITION | EC5 分区排序 | `RANK() OVER (PARTITION BY k ORDER BY v)` | 分区内排名 |
| 窗口 + 帧 | EC6 帧聚合 | `SUM(v) OVER (ORDER BY id ROWS BETWEEN 1 PRECEDING AND CURRENT ROW)` | 滑窗求和 |
| 标量 | EC7 简单标量 | `UPPER(c)`、`ABS(n)` | 一行一值 |

### 3.3 JSON 函数等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| JSON_EXTRACT | EC1 路径取值 | `JSON_EXTRACT(j, '$.a')` | 返回 JSON 值 |
| JSON_VALUE | EC2 标量取值 | `JSON_VALUE(j, '$.a' RETURNING INT)` | 返回 SQL 标量 |
| JSON_OBJECT/ARRAY | EC3 构造 | `JSON_OBJECT('k',1)` | 返回 JSON 文档 |
| JSON_TABLE | EC4 表值展开 | `JSON_TABLE(j,'$[*]' COLUMNS(c INT PATH '$'))` | 多行结果集 |
| JSON 路径错误 | EC5 非法路径 | `JSON_EXTRACT(j,'$.[')` | **报错** |

### 3.4 charset/时区/NULL 等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| charset 字节长度 | EC1 LENGTH | `LENGTH('中文')`（utf8mb4） | 字节数（6）|
| charset 字符长度 | EC2 CHAR_LENGTH | `CHAR_LENGTH('中文')` | 字符数（2）|
| 时区敏感 | EC3 CONVERT_TZ | `CONVERT_TZ(now(),'UTC','+08:00')` | 受会话时区影响 |
| NULL 输入 | EC4 多数返回 NULL | `UPPER(NULL)` | NULL（非 STRICT，按内置规则）|
| NULL 聚合 | EC5 聚合跳过 NULL | `SUM(v)` 含 NULL | 忽略 NULL；`COUNT(v)` 不计 NULL |

### 3.5 UDF 与 SQL SECURITY 等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| SQL SECURITY DEFINER | EC1 提权 | definer 有权，invoker 无 | invoker 调用成功 |
| SQL SECURITY INVOKER | EC2 调用者权限 | invoker 无权 | **报错**（权限不足）|
| UDF 加载 | EC3 CREATE FUNCTION SONAME | `CREATE FUNCTION lib_name RETURNS STRING SONAME 'lib.so'` | 需 plugin_dir 权限 |
| UDF 缺失 | EC4 未加载 | 调用未注册 UDF | **报错**（1305）|

## 4. 辦界值

- 函数名长度：64 字符；参数数无硬上限（受 `max_allowed_packet`）。
- 聚合 GROUP BY 大基数：受 `group_concat_max_len`（`GROUP_CONCAT` 截断）。
- 窗口帧边界：ROWS/RANGE 帧范围越界补 NULL。
- JSON 路径深度：受 `max_allowed_packet` 与文档大小。
- 存储函数递归：受 `max_recursion_depth`/`cte_max_recursion_depth`。

## 5. 组合覆盖建议

- **确定性 × binlog × 函数索引**：核心回归点。NOT DETERMINISTIC 误标 DETERMINISTIC → binlog 不安全复制且函数索引结果错误（**高危，必测**）。
- **窗口函数 × PARTITION × ORDER × 帧**：与 `ddl-dml.md` 联动，覆盖排序稳定性。
- **JSON 函数 × 函数索引 × charset**：JSON 路径表达式建索引需确定性。
- **聚合 × ONLY_FULL_GROUP_BY × GROUP BY**：SQL_MODE 联动回归。
- **charset 敏感函数 × 连接字符集**：与 `type-conversion.md` 联动。
- **SQL SECURITY DEFINER × 权限 × 触发器**：与 `stored-objects.md` 联动（提权注入）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | 引入窗口函数（ROW_NUMBER/RANK/LAG/LEAD 等）、JSON_TABLE、JSON_VALUE、函数索引 | 窗口语义、JSON 表值展开、确定性表达式索引 |
| 8.4 | 部分函数行为微调（见版本 changelog）、SQL_MODE 默认值调整 | ONLY_FULL_GROUP_BY 默认开启回归 |

## 7. 关联命令

- `references/functions-operators.md`（内置/聚合/窗口/JSON 函数清单与语法）
- `component-plugin-clone.md`（UDF：CREATE FUNCTION ... SONAME、INSTALL COMPONENT）
- `stored-objects.md`（CREATE FUNCTION 存储函数、SQL SECURITY、DETERMINISTIC、触发器调用）
- `references/ddl-dml.md`（窗口 OVER 子句、聚合 GROUP BY、JSON_TABLE in FROM）
- `references/ddl-dml.md`、`references/ddl-dml-extended.md`（函数索引需确定性表达式）

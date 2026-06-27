# GaussDB M-Compatibility 基础语法范围（团队共享版）

> 概述：本文件汇总 GaussDB M-Compatibility（集中式）开发指南第 1~7 章覆盖的 SQL 语法范围——语句、函数/操作符、数据类型、Schema 对象、系统视图、存储过程的对象类别清单。仅做"支持哪些类别"的范围总结，不带原始文档页码引用，供团队内分享基础语法边界。

## 1. 章节覆盖范围总览

| 章节 | 主题 | 范围类别 |
|------|------|----------|
| 第 1 章 | 系统概述 | 请求处理链路、不支持的 GaussDB 特性（能力边界） |
| 第 2 章 | 创建数据库及用户 | M-Compatibility 库/用户创建、templatem 模板依赖 |
| 第 3 章 | 应用程序开发教程 | 数据访问路由、开发规范、pymysql / GaussDB JDBC / MySQL JDBC / ODBC 驱动接入 |
| 第 4 章 | SQL 参考 | 关键字、字符集与字符序、SQL 语句、函数和操作符、数据类型、类型转换、表达式、注释 |
| 第 5 章 | 系统表和系统视图 | 继承 GaussDB 系统表、部分系统视图、`gs_*` 别名视图 |
| 第 6 章 | Schema | `information_schema` 视图（30 个）、`m_schema` 视图（5 个） |
| 第 7 章 | 存储过程 | 当前版本不支持，后续版本支持 |

## 2. SQL 语句范围（第 4 章 4.4.2）

### 2.1 DCL（权限/用户/角色）
`GRANT`、`REVOKE`、`CREATE ROLE`、`ALTER ROLE`、`DROP ROLE`、`CREATE USER`、`ALTER USER`、`DROP USER`、`CREATE GROUP` / `ALTER GROUP` / `DROP GROUP`（CREATE ROLE 别名，不推荐）、`SET ROLE`、`SET SESSION AUTHORIZATION`。

### 2.2 DDL（对象定义）
- 库/模式：`CREATE DATABASE` / `CREATE SCHEMA`（同义）、`ALTER DATABASE` / `ALTER SCHEMA`、`DROP DATABASE` / `DROP SCHEMA`、`USE`。
- 表：`CREATE TABLE`、`CREATE TABLE PARTITION`、`CREATE TABLE SUBPARTITION`、`CREATE TABLE SELECT`、`ALTER TABLE`、`ALTER TABLE PARTITION`、`ALTER TABLE SUBPARTITION`、`DROP TABLE`、`TRUNCATE`、`RENAME TABLE`、`PURGE`。
- 索引：`CREATE INDEX`、`ALTER INDEX`、`DROP INDEX`、`REINDEX`。
- 视图：`CREATE VIEW`、`ALTER VIEW`、`DROP VIEW`。
- 序列：`CREATE SEQUENCE`、`ALTER SEQUENCE`、`DROP SEQUENCE`。
- 函数：`CREATE FUNCTION`、`DROP FUNCTION`（标注内部使用，用户层不可用）。
- 扩展：`CREATE EXTENSION` / `ALTER EXTENSION` / `DROP EXTENSION`（用户层不可用）。
- 审计/资源标签：`CREATE AUDIT POLICY` / `ALTER AUDIT POLICY` / `DROP AUDIT POLICY`、`CREATE RESOURCE LABEL` / `ALTER RESOURCE LABEL` / `DROP RESOURCE LABEL`（GaussDB 扩展，MySQL 无对应）。
- 其他：`COMMENT ON`（PG 风格）、`ANALYZE`、`VACUUM`、`CHECKPOINT`、`CLEAN CONNECTION`、`DO`（匿名块，内部使用）、`EXPDP/IMPDP PLUGGABLE DATABASE`（PDB 备份恢复专用）。

### 2.3 DML（查询与变更）
`SELECT`、`SELECT INTO`（建表语义）、`INSERT`、`REPLACE`、`UPDATE`、`DELETE`、`LOAD DATA`、`COPY`（服务端文件，受 `enable_copy_server_files` 控制）。

### 2.4 事务/会话/其他
`START TRANSACTION` / `BEGIN`、`COMMIT`、`ROLLBACK`、`ROLLBACK TO SAVEPOINT`、`SAVEPOINT`、`RELEASE SAVEPOINT`、`SET`、`SET TRANSACTION`、`RESET`（仅 `RESET ALL`）、`SHOW`、`EXPLAIN`、`DESCRIBE`、`PREPARE` / `EXECUTE` / `DEALLOCATE` / `DROP PREPARE`、`LOCK`。

## 3. 函数和操作符范围（第 4 章 4.5）

| 类别 | 范围 |
|------|------|
| 操作符 | 逻辑、位运算、模式匹配、比较、算术 |
| 函数类别 | 数字操作、字符串、日期时间、类型转换、网络地址、聚合、JSON、窗口、加解密、流程控制、内部、安全、其他 |
| 计划外应用无损透明 | 流程控制/日期时间/字符串/强制转换/加密/比较/聚合/JSON/窗口/数字/网络地址/其他函数的子集（4.5.19） |

## 4. 数据类型范围（第 4 章 4.6）

| 类别 | 类型 |
|------|------|
| 布尔 | BOOLEAN / BOOL（TINYINT 同义词） |
| 二进制 | BINARY、VARBINARY、TINYBLOB、BLOB、MEDIUMBLOB、LONGBLOB |
| 字符 | CHAR、VARCHAR、TINYTEXT、TEXT、MEDIUMTEXT、LONGTEXT |
| 日期时间 | DATE、TIME、TIMESTAMP、DATETIME、YEAR |
| 位串 | BIT |
| 数值 | TINYINT、SMALLINT、MEDIUMINT、INT/INTEGER、BIGINT（有符号/无符号）、NUMERIC/DECIMAL、FLOAT、DOUBLE |
| JSON | JSON |
| 枚举/集合 | ENUM、SET |

## 5. 类型转换与表达式范围

- **隐式转换**（4.7.1）、**显式转换**（4.7.2）、**UNION/EXCEPT/CASE 构造**（4.7.3）。
- **表达式**：简单表达式（含 BETWEEN）、条件表达式、子查询表达式、行表达式（支持 `= <> < <= > >=`，不支持 `<=>`）、时间间隔表达式（INTERVAL）。
- **注释**：单行 `--`（受 `forbid_none_space_comment` 约束）。

## 6. Schema 对象范围（第 6 章）

- **information_schema**（30 个视图）：character_sets、collations、collation_character_set_applicability、columns、column_privileges、engines、events、files、global_status、global_variables、key_column_usage、optimizer_trace、parameters、partitions、plugins、processlist、profiling、referential_constraints、routines、schemata、schema_privileges、session_status、session_variables、statistics、tables、table_constraints、table_privileges、triggers、user_privileges、views。
- **m_schema**（5 个视图）：tables_priv、columns_priv、procs_priv、proc、func。

## 7. 系统视图范围（第 5 章）

- 继承 GaussDB 系统表（5.1）。
- 继承 GaussDB **部分**系统视图（5.2，见表 5-1），覆盖：db_links、分区表统计、审计、用户权限、动态脱敏、透明加密、通信、段页式存储、SPM 计划管理、负载管理、多租户及其他系统视图（pg_stat_*、pg_statio_*、pg_locks、pg_settings 等）。
- 部分视图提供 `GS_` 前缀别名（表 5-2），建议优先使用 `GS_` 前缀。
- 审计类（gs_auditing 系列）与脱敏类（gs_masking）视图数据为空（能力不支持）。

## 8. 存储过程范围（第 7 章）

- 当前版本**不支持**存储过程，后续版本支持。
- 迁移评估时作为"可能不支持/需替代方案"的关键评估点。

# 交付A：范围索引（目录级）

> 说明：本文件只做“覆盖范围锁定（条目清单 + 目录页码）”。不摘抄/复述正文语法与字段表。
>
> 唯一事实来源：`d:\Jack.Xiao\dbtools\docs\gaussdb-sql-M-compatibility-guide-2026.pdf`（文档版本 01，发布日期 2026-04-02）。

## 第 1 章：M-Compatibility 数据库系统概述（目录页码：p1）

- 1.1 数据查询请求处理过程（p2）
- 1.2 M-Compatibility 数据库不支持的 GaussDB 特性（p3）

## 第 2 章：创建 M-Compatibility 数据库及用户（目录页码：p4）

## 第 3 章：应用程序开发教程（目录页码起点：p5）

- 3.1 数据库访问路由（p5）
- 3.2 开发规范（p5）
- 3.3 基于 pymysql 开发（p6）
  - 3.3.1 开发流程（p7）
  - 3.3.2 开发步骤（p7）
  - 3.3.3 示例：常用操作（p9）
  - 3.3.4 pymysql 接口参考（p10）
    - 3.3.4.1 pymysql.connect()（p10）
    - 3.3.4.2 connection.cursor()（p11）
    - 3.3.4.3 cursor.execute(query, args)（p11）
    - 3.3.4.4 cursor.executemany(query,args)（p12）
    - 3.3.4.5 connection.begin()（p12）
    - 3.3.4.6 connection.commit()（p13）
    - 3.3.4.7 connection.rollback()（p13）
    - 3.3.4.8 cursor.fetchone()（p14）
    - 3.3.4.9 cursor.fetchall()（p14）
    - 3.3.4.10 cursor.fetchmany(size=None)（p15）
    - 3.3.4.11 cursor.close()（p15）
    - 3.3.4.12 connection.close()（p16）
    - 3.3.4.13 connection.ping(reconnect = True)（p16）
    - 3.3.4.14 connection.select_db(dbname)（p17）
    - 3.3.4.15 connection.set_character_set(charset, collation=None)（p17）
    - 3.3.4.16 connection.autocommit(arg)（p18）
- 3.4 基于 GaussDB JDBC 开发（p19）
- 3.5 基于 MySQL JDBC 开发（p21）
  - 3.5.1 开发流程（p22）
  - 3.5.2 开发步骤（p22）
    - 3.5.2.1 环境准备（p22）
    - 3.5.2.2 连接数据库（p23）
      - 3.5.2.2.1 加载驱动（p23）
      - 3.5.2.2.2 数据库连接参数（p24）
      - 3.5.2.2.3 以常规方式连接（p27）
      - 3.5.2.2.4 以 SSL 方式连接（p28）
    - 3.5.2.3 执行 SQL 语句（p30）
    - 3.5.2.4 处理结果集（p32）
    - 3.5.2.5 关闭数据库连接（p34）
  - 3.5.3 示例（p34）
    - 3.5.3.1 常用操作示例（p34）
  - 3.5.4 JDBC 接口参考（p42）
    - 3.5.4.1 java.sql.Connection（p42）
    - 3.5.4.2 java.sql.DatabaseMetaData（p47）
    - 3.5.4.3 java.sql.PreparedStatement（p56）
    - 3.5.4.4 java.sql.ResultSet（p59）
    - 3.5.4.5 java.sql.ResultSetMetaData（p66）
    - 3.5.4.6 java.sql.Statement（p67）
  - 3.5.5 附录（p69）
    - 3.5.5.1 JDBC 数据类型映射关系（p69）
- 3.6 基于 ODBC 开发（p71）

## 第 4 章：SQL 参考（目录页码起点：p72）

### 4.1 SQL 简介（p72）

### 4.2 关键字（p73）

### 4.3 字符集与字符序（p102）

- 4.3.1 客户端连接的字符集和字符序（p104）
- 4.3.2 库级字符集和字符序（p105）
- 4.3.3 表级字符集和字符序（p106）
- 4.3.4 列级字符集和字符序（p107）
- 4.3.5 字符类型表达式的字符集和字符序（p108）
- 4.3.6 字符集和字符序合并规则（p109）

### 4.4 SQL 语法（p111）

- 4.4.1 标识符说明（p111）
- 4.4.2 SQL 语句（p112）
  - 4.4.2.1 SQL 语法格式说明（p112）
  - 4.4.2.2 DCL 语法一览表（p112）
  - 4.4.2.3 DDL 语法一览表（p113）
  - 4.4.2.4 DML 语法一览表（p117）
  - 4.4.2.5 其他语法一览表（p118）
  - A（p120）
    - ALTER AUDIT POLICY（p120）
    - ALTER DATABASE（p122）
    - ALTER EXTENSION（p124）
    - ALTER GROUP（p126）
    - ALTER INDEX（p127）
    - ALTER RESOURCE LABEL（p129）
    - ALTER ROLE（p130）
    - ALTER SCHEMA（p132）
    - ALTER SEQUENCE（p134）
    - ALTER SESSION（p135）
    - ALTER TABLE（p137）
    - ALTER TABLE PARTITION（p154）
    - ALTER TABLE SUBPARTITION（p163）
    - ALTER USER（p167）
    - ALTER VIEW（p168）
    - ANALYZE（p170）
  - B（p173）
    - BEGIN（p173）
  - C（p174）
    - CLEAN CONNECTION（p174）
    - CHECKPOINT（p176）
    - COMMENT（p176）
    - COMMIT（p178）
    - COPY（p179）
    - CREATE AUDIT POLICY（p186）
    - CREATE DATABASE（p188）
    - CREATE EXTENSION（p190）
    - CREATE FUNCTION（p191）
    - CREATE GROUP（p197）
    - CREATE INDEX（p198）
    - CREATE RESOURCE LABEL（p205）
    - CREATE ROLE（p207）
    - CREATE SCHEMA（p211）
    - CREATE SEQUENCE（p212）
    - CREATE TABLE（p214）
    - CREATE TABLE PARTITION（p232）
    - CREATE TABLE SUBPARTITION（p246）
    - CREATE TABLE SELECT（p257）
    - CREATE USER（p269）
    - CREATE VIEW（p271）
  - D（p275）
    - DROP AUDIT POLICY（p276）
    - DEALLOCATE（p276）
    - DELETE（p277）
    - DESCRIBE（p282）
    - DO（p284）
    - DROP DATABASE（p284）
    - DROP EXTENSION（p285）
    - DROP FUNCTION（p286）
    - DROP GROUP（p288）
    - DROP INDEX（p288）
    - DROP OWNED（p290）
    - DROP PREPARE（p290）
    - DROP RESOURCE LABEL（p291）
    - DROP ROLE（p292）
    - DROP SCHEMA（p293）
    - DROP SEQUENCE（p294）
    - DROP TABLE（p294）
    - DROP USER（p295）
    - DROP VIEW（p297）
  - E（p297）
    - EXECUTE（p297）
    - EXPDP PLUGGABLE DATABASE（p298）
    - EXPLAIN（p299）
  - G（p305）
    - GRANT（p305）
  - I（p312）
    - IMPDP PLUGGABLE DATABASE RECOVER（p312）
    - INSERT（p313）
  - L（p320）
    - LOAD DATA（p320）
    - LOCK（p324）
  - P（p326）
    - PREPARE（p326）
    - PURGE（p328）
  - R（p329）
    - REINDEX（p329）
    - RELEASE SAVEPOINT（p332）
    - RENAME TABLE（p333）
    - REPLACE（p334）
    - RESET（p337）
    - REVOKE（p338）
    - ROLLBACK（p340）
    - ROLLBACK TO SAVEPOINT（p341）
  - S（p341）
    - SAVEPOINT（p341）
    - SELECT（p343）
    - SELECT INTO（p363）
    - SET（p364）
    - SET ROLE（p367）
    - SET SESSION AUTHORIZATION（p368）
    - SET TRANSACTION（p369）
    - SHOW（p370）
    - START TRANSACTION（p381）
  - T（p383）
    - TRUNCATE（p383）
  - U（p385）
    - UPDATE（p385）
    - USE（p391）
  - V（p392）
    - VACUUM（p392）

### 4.5 函数和操作符（p395）

- 4.5.1 操作符概述（p396）
- 4.5.2 逻辑操作符（p399）
- 4.5.3 位运算操作符（p402）
- 4.5.4 模式匹配操作符（p403）
- 4.5.5 比较函数和比较操作符（p409）
- 4.5.6 数字操作函数和算术操作符（p413）
- 4.5.7 字符串函数（p424）
- 4.5.8 日期时间函数（p448）
- 4.5.9 类型转换函数（p475）
- 4.5.10 网络地址函数（p478）
- 4.5.11 聚合函数（p479）
- 4.5.12 JSON 函数和操作符（p491）
  - 4.5.12.1 JSON 函数（p492）
  - 4.5.12.2 JSON 操作符（p505）
- 4.5.13 窗口函数（p507）
- 4.5.14 加解密函数（p516）
- 4.5.15 流程控制函数（p518）
- 4.5.16 内部函数（p519）
- 4.5.17 其他函数（p534）
- 4.5.18 安全函数（p540）
- 4.5.19 计划外应用无损透明（p541）
  - 4.5.19.1 计划外应用无损透明特性概述（p541）
  - 4.5.19.2 流程控制函数（p542）
  - 4.5.19.3 日期和时间函数（p542）
  - 4.5.19.4 字符串函数（p544）
  - 4.5.19.5 强制转换函数（p546）
  - 4.5.19.6 加密函数（p546）
  - 4.5.19.7 比较函数（p546）
  - 4.5.19.8 聚合函数（p547）
  - 4.5.19.9 JSON 函数（p547）
  - 4.5.19.10 窗口函数（p548）
  - 4.5.19.11 数字操作函数（p549）
  - 4.5.19.12 网络地址函数（p550）
  - 4.5.19.13 其他函数（p550）

### 4.6 数据类型（p550）

- 4.6.1 概述（p550）
- 4.6.2 布尔类型（p551）
- 4.6.3 二进制类型（p552）
- 4.6.4 字符类型（p553）
- 4.6.5 日期时间类型（p555）
- 4.6.6 位串类型（p559）
- 4.6.7 数值类型（p560）
  - 4.6.7.1 有符号整数类型（p560）
  - 4.6.7.2 无符号整数类型（p562）
  - 4.6.7.3 定点数数值类型（p564）
  - 4.6.7.4 浮点数数值类型（p566）
- 4.6.8 JSON 类型（p569）
- 4.6.9 枚举类型（p573）
- 4.6.10 集合类型（p576）

### 4.7 类型转换（p578）

- 4.7.1 隐式类型转换（p579）
- 4.7.2 显式类型转换（p580）
- 4.7.3 UNION，EXCEPT, CASE 和相关构造（p582）

### 4.8 表达式（p586）

- 4.8.1 简单表达式（p586）
- 4.8.2 条件表达式（p587）
- 4.8.3 子查询表达式（p591）
- 4.8.4 行表达式（p593）
- 4.8.5 时间间隔表达式（p595）

### 4.9 注释（p597）

- 4.9.1 单行注释（p597）

## 第 5 章：系统表和系统视图（目录页码起点：p599）

- 5 系统表和系统视图（p599）
  - 5.1 系统表（p599）
  - 5.2 系统视图（p599）

## 第 6 章：Schema（目录页码起点：p607）

- 6 Schema（p607）
  - 6.1 Information Schema（p615）
    - 6.1.1 character_sets（p617）
    - 6.1.2 collations（p618）
    - 6.1.3 collation_character_set_applicability（p619）
    - 6.1.4 columns（p620）
    - 6.1.5 column_privileges（p622）
    - 6.1.6 engines（p623）
    - 6.1.7 events（p623）
    - 6.1.8 files（p625）
    - 6.1.9 global_status（p626）
    - 6.1.10 global_variables（p627）
    - 6.1.11 key_column_usage（p627）
    - 6.1.12 optimizer_trace（p628）
    - 6.1.13 parameters（p629）
    - 6.1.14 partitions（p630）
    - 6.1.15 plugins（p632）
    - 6.1.16 processlist（p633）
    - 6.1.17 profiling（p633）
    - 6.1.18 referential_constraints（p634）
    - 6.1.19 routines（p635）
    - 6.1.20 schemata（p637）
    - 6.1.21 schema_privileges（p638）
    - 6.1.22 session_status（p638）
    - 6.1.23 session_variables（p639）
    - 6.1.24 statistics（p639）
    - 6.1.25 tables（p641）
    - 6.1.26 table_constraints（p642）
    - 6.1.27 table_privileges（p643）
    - 6.1.28 triggers（p644）
    - 6.1.29 user_privileges（p645）
    - 6.1.30 views（p646）
  - 6.2 m_schema（p646）
    - 6.2.1 tables_priv（p647）
    - 6.2.2 columns_priv（p647）
    - 6.2.3 procs_priv（p648）
    - 6.2.4 proc（p648）
    - 6.2.5 func（p649）

## 第 7 章：存储过程（目录页码起点：p651）

- 7 存储过程（p651）

---
name: prepared-statements
description: MySQL 8.4 SQL Statements - Prepared Statements (PREPARE, EXECUTE, DEALLOCATE PREPARE)
type: reference
---

# MySQL 8.4 Prepared Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.5

---

## Table of Contents
- [15.5.1 PREPARE](#1551-prepare)
- [15.5.2 EXECUTE](#1552-execute)
- [15.5.3 DEALLOCATE PREPARE](#1553-deallocate-prepare)

---

## 15.5.1 PREPARE

### PREPARE

```sql
PREPARE stmt_name FROM 'SQL_string';
PREPARE stmt_name FROM @user_var;
```

**参数:**
- `stmt_name`: 预编译语句的名称，不区分大小写；会话内唯一标识
- `preparable_stmt`: SQL 文本来源，取值二选一：
  - 字符串字面量（如 `'SELECT ... WHERE col = ?'`）
  - 包含 SQL 文本的用户变量（如 `@s`，可由 `CONCAT()` 拼接构造）
- `?`: 参数标记（parameter marker），标记执行时绑定数据值的位置；不应加引号，即使绑定字符串值

**约束:**
- **单语句限制**: `preparable_stmt` 必须是单条 SQL 语句，不能是多语句（multiple statements）
- **占位符仅支持值**: `?` 只能出现在数据值的位置，**不能**用于 SQL 关键字、标识符（表名/列名/库名）等；如需动态表名，须将名称拼入 SQL 文本字符串后再 PREPARE（见示例 3）
- **占位符不加引号**: `?` 不应被引号包围，即使打算绑定字符串
- **同名隐式释放**: 若同名预编译语句已存在，新 PREPARE 前会隐式释放旧语句；若新语句含错无法 prepare，则返回错误且该名称下不存在任何语句
- **会话级作用域**: 预编译语句仅在创建它的会话内可用；会话结束（正常或异常）即不存在；客户端启用 auto-reconnect 时不会收到断线通知，建议禁用 auto-reconnect 以避免语句静默丢失
- **存储程序内 prepare**: 在存储程序内创建的预编译语句在程序结束后继续存在，可在程序外后续执行；但程序内 prepare 的语句**不能引用**存储过程/函数参数或局部变量（它们在程序结束出作用域），需改用用户变量（同为会话作用域）
- **参数类型推导**: 参数类型在首次 prepare 时确定，后续 EXECUTE 保持该类型（除非触发 repreparation）；类型推导规则覆盖算术/字符/时间/比较/CASE 类操作符及 SELECT 列表/INSERT 列/UPDATE SET 等上下文
- **repreparation 触发**: 后续执行使用与首次不同的参数数据类型会触发语句 repreparation，效率较低且可能导致结果不一致；建议同一参数复用时保持相同数据类型
- **数量上限**: 受系统变量 `max_prepared_stmt_count` 限制
- **SQL 注入边界**: 参数值通过占位符绑定时，可含未转义的 SQL 引号与分隔符字符，提供针对 SQL 注入的保护；但通过字符串拼接构造 SQL 文本（如 `CONCAT('SELECT * FROM ', @table)`）的部分**不**受此保护，须自行校验

**与二进制协议 prepared 语句的区别:**
- SQL 接口的 PREPARE/EXECUTE/DEALLOCATE PREPARE 在 SQL 层面操作，无需编程 API，可从任意能发送 SQL 的客户端（如 mysql CLI）使用
- 不如通过 C API / Connector/J / Connector/NET 等二进制协议 prepared statement API 高效，但无需编程即可使用
- 适用于测试预编译行为、无编程接口时使用、交互式排障、构造复现问题的测试用例

**示例:**

```sql
-- 示例 1：字符串字面量提供 SQL 文本
PREPARE stmt1 FROM 'SELECT SQRT(POW(?,2) + POW(?,2)) AS hypotenuse';
SET @a = 3;
SET @b = 4;
EXECUTE stmt1 USING @a, @b;
-- +------------+
-- | hypotenuse |
-- +------------+
-- |          5 |
-- +------------+
DEALLOCATE PREPARE stmt1;

-- 示例 2：用户变量提供 SQL 文本
SET @s = 'SELECT SQRT(POW(?,2) + POW(?,2)) AS hypotenuse';
PREPARE stmt2 FROM @s;
SET @a = 6;
SET @b = 8;
EXECUTE stmt2 USING @a, @b;
-- +------------+
-- | hypotenuse |
-- +------------+
-- |         10 |
-- +------------+
DEALLOCATE PREPARE stmt2;

-- 示例 3：动态表名（占位符不能用于标识符，须拼接文本）
USE test;
CREATE TABLE t1 (a INT NOT NULL);
INSERT INTO t1 VALUES (4), (8), (11), (32), (80);
SET @table = 't1';
SET @s = CONCAT('SELECT * FROM ', @table);  -- 表名拼入文本，非占位符
PREPARE stmt3 FROM @s;
EXECUTE stmt3;
-- +----+
-- | a  |
-- +----+
-- |  4 |
-- |  8 |
-- | 11 |
-- | 32 |
-- | 80 |
-- +----+
DEALLOCATE PREPARE stmt3;
```

---

## 15.5.2 EXECUTE

### EXECUTE

```sql
EXECUTE stmt_name
    [USING @var_name [, @var_name] ...];
```

**参数:**
- `stmt_name`: 已由 PREPARE 创建的预编译语句名称
- `USING` 子句（可选）: 当预编译语句含参数标记 `?` 时必须提供，列出包含待绑定值的用户变量
  - `@var_name`: 用户变量；**只能**用用户变量传参，不能用常量字面量或表达式
  - 变量数量必须与语句中 `?` 标记的数量**精确一致**

**约束:**
- **参数绑定数量匹配**: USING 子句的变量数必须等于参数标记数，多或少均报错
- **仅用户变量传参**: 参数值只能由用户变量提供，不能直接写常量（如 `EXECUTE stmt USING 3, 4` 非法）
- **可重复执行**: 同一预编译语句可多次执行；每次执行前修改变量值即可传入不同参数
- **无参数时省略 USING**: 若语句不含 `?`，可省略 USING 子句直接 `EXECUTE stmt_name`
- **类型一致性**: 同一参数在多次执行间应保持相同数据类型，类型变化触发 repreparation，降低效率并可能导致结果不一致
- **作用域**: 仅可执行当前会话内已 prepare 且未 deallocate 的语句；执行已释放的语句会报错

**示例:**

```sql
-- 含参数标记的执行
PREPARE ins_stmt FROM 'INSERT INTO t1 (a) VALUES (?)';
SET @val = 42;
EXECUTE ins_stmt USING @val;

-- 多次执行，传入不同值
SET @val = 100;
EXECUTE ins_stmt USING @val;
SET @val = 200;
EXECUTE ins_stmt USING @val;

-- 无参数标记的执行（省略 USING）
PREPARE sel_all FROM 'SELECT * FROM t1';
EXECUTE sel_all;

DEALLOCATE PREPARE ins_stmt;
DEALLOCATE PREPARE sel_all;
```

---

## 15.5.3 DEALLOCATE PREPARE

### DEALLOCATE PREPARE

```sql
{DEALLOCATE | DROP} PREPARE stmt_name;
```

**参数:**
- `stmt_name`: 待释放的预编译语句名称
- `DEALLOCATE` 与 `DROP`: 二者等价，可互换使用

**约束:**
- **释放后不可执行**: 释放后再次 EXECUTE 该语句名会报错
- **隐式释放**: 会话结束（正常或异常）时其所有预编译语句自动释放，无需显式 DEALLOCATE
- **同名覆盖隐式释放**: 对同名语句再次 PREPARE 时，旧语句被隐式释放
- **数量上限**: 若大量预编译语句未被 DEALLOCATE 或会话结束释放，可能触及 `max_prepared_stmt_count` 上限；应及时显式释放
- **会话级**: 仅可释放当前会话内的预编译语句

**示例:**

```sql
-- 显式释放
PREPARE stmt FROM 'SELECT 1';
EXECUTE stmt;
DEALLOCATE PREPARE stmt;

-- DROP PREPARE 等价写法
PREPARE stmt2 FROM 'SELECT 2';
EXECUTE stmt2;
DROP PREPARE stmt2;

-- 释放后执行报错
-- EXECUTE stmt;  -- ERROR: Unknown prepared statement
```

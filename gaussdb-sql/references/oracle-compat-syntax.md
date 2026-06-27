---
name: gaussdb-oracle-compat-syntax
description: GaussDB-A Oracle compatibility syntax reference (types, functions, DUAL, SYNONYM, PACKAGE, CONNECT BY, ROWNUM)
type: reference
---

# GaussDB Oracle Compatibility Syntax Reference

> GaussDB-A（Oracle 兼容模式）在 PG 派生（openGauss）基础上提供 Oracle 兼容语法。本文件给出
> Oracle 兼容类型、函数、DUAL、SYNONYM、PACKAGE、CONNECT BY、ROWNUM、`||` 拼接、空串=NULL 的
> synopsis 与约束。测试设计见 `testing/domains/oracle-compat.md`（MR18 Oracle 语义等价）。

## 数据类型

### NUMBER
```sql
NUMBER [ ( precision [, scale ] ) ]
```
- **语义**：Oracle 兼容数值类型，等价 PG `numeric`，但语义细节（默认精度/标度、溢出处理）与 PG 有差异。
- **约束**：precision 1–38；scale -84–127（Oracle 边界）。未指定时为无界精度。
- **MR18 分叉点**：`NUMBER` 与 `numeric` 在溢出/舍入行为上可能发散。

### VARCHAR2
```sql
VARCHAR2 ( length [ BYTE | CHAR ] )
```
- **语义**：Oracle 兼容字符串类型，等价 PG `varchar`，但 `BYTE`/`CHAR` 语义单位差异。
- **约束**：length 上限 32767（Oracle 兼容边界）；`CHAR` 单位按字符集字节长度计算。
- **MR18 分叉点**：多字节字符集下 `VARCHAR2(n CHAR)` 与 `varchar(n)` 截断边界不同。

### DATE
```sql
DATE
```
- **语义**：Oracle 兼容日期类型，含日期 + 时间（秒级），**不含时区**。与 PG `timestamp` 语义相近但范围/精度不同。
- **约束**：范围公元前 4712 至公元 9999；秒级精度（无小数秒）。
- **MR18 分叉点**：`DATE` 与 PG `timestamp` 在小数秒/范围上发散。

## 函数

### NVL
```sql
NVL ( expr1 , expr2 )
```
- **语义**：`expr1` 为 NULL 时返回 `expr2`，否则返回 `expr1`。等价 `COALESCE(expr1, expr2)`。
- **约束**：两参数类型须兼容；返回类型按 `expr2` 提升。
- **MR18 分叉点**：Oracle 模式下**空串 = NULL**，`NVL('', 'x')` 返回 `'x'`；PG 模式下 `''` 非 NULL，返回 `''`。

### NVL2
```sql
NVL2 ( expr1 , expr2 , expr3 )
```
- **语义**：`expr1` 非 NULL 返回 `expr2`，NULL 返回 `expr3`。
- **约束**：三参数类型兼容；返回类型按 `expr2`/`expr3` 提升。

### DECODE
```sql
DECODE ( expr , search1 , result1 [, search2 , result2 ]... [, default ] )
```
- **语义**：`expr` 匹配某 `searchN` 返回对应 `resultN`，无匹配返回 `default`（或 NULL）。
- **约束**：等价 `CASE WHEN expr = search THEN result`，但 **NULL = NULL 在 DECODE 中视为匹配**（与 SQL 标准 `NULL = NULL` 为 NULL 不同）。
- **MR18 分叉点**：DECODE 的 NULL 比较语义与 `CASE WHEN` 不同；空串=NULL 进一步放大差异。

### TO_DATE
```sql
TO_DATE ( string [, fmt [, 'nls_param' ] ] )
```
- **语义**：按 Oracle 格式串 `fmt` 解析字符串为 DATE。格式串（YYYY/MM/DD/HH24/MI/SS）与 PG `to_date` 不同。
- **约束**：`fmt` 省略时按 NLS 默认格式；格式串不匹配报错。
- **MR18 分叉点**：格式串语义与 PG `to_date` 差异（如 `YYYYMMDD` vs `YYYY-MM-DD`）。

### TO_NUMBER
```sql
TO_NUMBER ( string [, fmt [, 'nls_param' ] ] )
```
- **语义**：按 Oracle 格式串解析字符串为 NUMBER。
- **约束**：格式串（如 `9999.99`）与 PG `to_number` 模板不同；非法数字报错。

### TO_CHAR
```sql
TO_CHAR ( expr [, fmt [, 'nls_param' ] ] )
```
- **语义**：按 Oracle 格式串将 DATE/NUMBER 格式化为字符串。
- **约束**：DATE 格式串（YYYY/MM/DD）与 PG `to_char` 模板不同。

## DUAL 表

### DUAL
```sql
SELECT expr FROM DUAL;
```
- **语义**：Oracle 兼容虚拟单行表，用于无表查询。GaussDB 兼容模式下 `DUAL` 为单行单列虚拟表。
- **约束**：仅返回一行；`SELECT * FROM DUAL` 返回一列 `'X'`（Oracle 兼容）。
- **MR18 分叉点**：PG 无 `DUAL`，用 `SELECT expr` 无 FROM；GaussDB 兼容模式两者皆支持。

## SYNONYM

### CREATE SYNONYM
```sql
CREATE [ OR REPLACE ] [ PUBLIC ] SYNONYM [ schema. ]synonym_name
    FOR [ schema. ]object_name [@ dblink];
```
- **语义**：为表/视图/序列/函数/存储过程等对象建别名（Oracle 兼容）。
- **约束**：`PUBLIC` 同义词需 DBA 权限；对象不存在时不立即报错（延迟解析）。
- **测试点**：同义词解析正确性、权限传播、延迟解析下无效对象报错时机。

### DROP SYNONYM
```sql
DROP [ PUBLIC ] SYNONYM [ schema. ]synonym_name [ FORCE ];
```
- **约束**：`FORCE` 强制删除有依赖的同义词；`PUBLIC` 需 DBA 权限。

## PACKAGE

### CREATE PACKAGE
```sql
CREATE [ OR REPLACE ] PACKAGE [ schema. ]package_name
    [ AUTHID { DEFINER | CURRENT_USER } ] { IS | AS }
    [ package_spec_element ... ]
END [ package_name ];
```
- **语义**：Oracle 兼容包规范，声明公有变量/游标/子程序。
- **约束**：`AUTHID` 决定权限上下文（DEFINER/CURRENT_USER）；包体须与规范匹配。

### CREATE PACKAGE BODY
```sql
CREATE [ OR REPLACE ] PACKAGE BODY [ schema. ]package_name { IS | AS }
    [ package_body_element ... ]
END [ package_name ];
```
- **约束**：包体私有实现；规范中声明的子程序须在包体定义。

### 调用包内子程序
```sql
CALL package_name.procedure_name ( args );
SELECT package_name.function_name ( args ) FROM DUAL;
```

## CONNECT BY 递归

### CONNECT BY
```sql
SELECT ... FROM table
    [ START WITH condition ]
    CONNECT BY [ NOCYCLE ] [ PRIOR ] condition
    [ ORDER SIBLINGS BY column ];
```
- **语义**：Oracle 兼容递归查询，`CONNECT BY PRIOR child = parent` 自顶向下遍历层次结构。
- **约束**：`PRIOR` 标识父行列；`NOCYCLE` 防止循环；`LEVEL` 伪列返回层次深度；`SYS_CONNECT_BY_PATH` 返回路径。
- **MR18 分叉点**：与 PG `WITH RECURSIVE` 语义/结果形态不同；循环检测策略不同。

### ROWNUM 伪列
```sql
SELECT ROWNUM, ... FROM table [ WHERE ROWNUM <= n ];
```
- **语义**：Oracle 兼容伪列，返回结果集行序号（从 1 递增）。
- **约束**：`ROWNUM` 在 ORDER BY 前赋值；`ROWNUM <= n` 限制输出行数（但与 ORDER BY 组合时语义陷阱）。
- **MR18 分叉点**：与 PG `LIMIT n` / `row_number() OVER()` 语义不同，尤其在 ORDER BY 下。

## 字符串拼接 `||`

### `||` 操作符
```sql
string_expr || string_expr [ || ... ]
```
- **语义**：Oracle 兼容字符串拼接。**Oracle 模式下任一操作数为 NULL 返回 NULL**（NULL 传播）；与 PG `||`（NULL 拼接得 NULL）一致但与 `concat`（忽略 NULL）不同。
- **约束**：操作数须为字符串或可隐式转换；空串=NULL 下 `'' || 'x'` 行为与 PG 模式不同。

## 空串 = NULL（Oracle 兼容核心语义）

- **语义**：GaussDB-A Oracle 兼容模式下，**空字符串 `''` 等价 NULL**（Oracle 语义）；PG 派生模式下 `''` 与 NULL 是两个值。
- **影响域**：UNIQUE 约束（`''` 多行插入在 Oracle 模式下违反唯一性）、`NVL('','x')`、`||` 拼接、`IS NULL` 判定、DECODE 比较。
- **MR18 分叉点**：这是 GaussDB-A 与标准 PG 语义的最大分叉，CERT/CODDTEST/EET oracle 须显式标注 `oracle-compat-level` 两态。

## 文档参考

- GaussDB Oracle 兼容章：guide §Oracle 兼容（类型/函数/DUAL/SYNONYM/PACKAGE/CONNECT BY/ROWNUM）
- 测试设计：`testing/domains/oracle-compat.md`（MR18 Oracle 语义等价）
- 函数 synopsis：`references/functions.md`（PG 派生内置函数）

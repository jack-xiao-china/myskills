# Oracle 兼容 / GaussDB-A 扩展（Oracle Compatibility）

> 官方章节：PL/SQL、CREATE PROCEDURE/PACKAGE/SYNONYM、DUAL、序列、Oracle 函数与类型（guide 2026 §9.1、§7.12.9、§12.3.15.71、行 4168/4185/4685/31449/31936）。
> 命令层面见 `references/stored-procedures.md` / `references/data-types.md`。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

GaussDB-A（Oracle 兼容模式）在 PG 内核之上提供 Oracle 语义扩展，覆盖 PL/SQL 语法、内置对象、
函数与类型。这些扩展的语义边界与原生 Oracle 不完全一致，且与 PG 基础语义并存，是兼容性测试
的重点。

- **PL/SQL 存储过程**：`CREATE [OR REPLACE] PROCEDURE`，支持 Oracle 风格过程体（guide §9.1、§15.11.3）。
- **DUAL 表**：单行单列哑表，Oracle 习惯 `SELECT ... FROM DUAL`；GaussDB 提供兼容视图（guide §12.3.15.71）。
- **SYNONYM**：对象别名，`CREATE SYNONYM`（guide §7.12.9.47），支持公共同义词/私有同义词。
- **PACKAGE**：包规格 + 包体，`CREATE PACKAGE` / `CREATE PACKAGE BODY`（guide §7.12.9.34），封装变量与子程序。
- **Oracle 函数**：`TO_DATE`/`TO_CHAR`/`TO_NUMBER`/`NVL`/`NVL2`/`DECODE`/`INSTR`/`SUBSTRB` 等（guide 行 31449/31936/31939/36806）。
- **序列**：`CREATE SEQUENCE`，`nextval('seq')`/`currval('seq')`，可作列默认值（guide 行 4168/4185/4191）。
- **Oracle 类型**：`NUMBER(p,s)`/`VARCHAR2(n)`/`DATE`/`NVARCHAR2`/`CLOB`/`BLOB`（guide 行 4411/4685/4761）。
- 语义边界：Oracle 函数/类型与 PG 同名函数行为可能不同（如 `||` 拼接、空串 vs NULL、DATE 精度）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md)（Oracle 类型映射）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)

| 因子 | 取值域 | 来源 |
|------|--------|------|
| PL/SQL 语法 | 过程体/控制流/异常/游标 | guide §9.1、§15.11 |
| DUAL 用法 | FROM DUAL / 无 FROM | guide §12.3.15.71 |
| SYNONYM 范围 | 公共 / 私有 / 跨 schema | guide §7.12.9.47 |
| PACKAGE 组成 | 规格 / 体 / 变量 / 子程序 | guide §7.12.9.34 |
| Oracle 函数 | TO_DATE / NVL / DECODE / INSTR / ... | guide 行 31449/31936 |
| 序列操作 | nextval / currval / 作默认值 | guide 行 4168/4185 |
| Oracle 类型 | NUMBER / VARCHAR2 / DATE / CLOB / BLOB | guide 行 4411/4685 |
| Oracle vs PG 同名 | `||`、空串、DATE、SUBSTR | 语义边界 |
| 兼容模式 | GaussDB-A（Oracle）/ GaussDB-M（MySQL） | 部署模式 |

## 3. 等价类与期望行为

### 3.1 PL/SQL 存储过程

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 基本过程 | `CREATE OR REPLACE PROCEDURE p AS BEGIN ... END;` | 正常创建（guide 行 4239） |
| EC2 控制流 | IF/LOOP/CASE | Oracle 语义 |
| EC3 异常处理 | EXCEPTION 块 | 命名异常 + OTHERS |
| EC4 游标 | CURSOR FOR / FETCH | 正常 |
| EC5 PROCEDURE 调 PROCEDURE | 嵌套调用 | 正常 |
| EC6 参数模式 | IN / OUT / IN OUT | Oracle 三模式 |

### 3.2 DUAL 表

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 SELECT 常量 FROM DUAL | `SELECT 1 FROM DUAL` | 单行结果 |
| EC2 函数 FROM DUAL | `SELECT TO_DATE(...) FROM DUAL` | 单行 |
| EC3 无 FROM | `SELECT 1`（PG 风格） | 视兼容模式；GaussDB-A 可能要求 DUAL |
| EC4 DUAL 多行 | `SELECT * FROM DUAL` 期望多行 | 仅单行（哑表语义） |

### 3.3 SYNONYM

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 私有同义词 | `CREATE SYNONYM s FOR tbl` | 当前 schema 可用 |
| EC2 公共同义词 | `CREATE PUBLIC SYNONYM s FOR tbl` | 全库可用 |
| EC3 跨 schema | `CREATE SYNONYM s FOR other.t` | 需权限 |
| EC4 同义词链 | s1→s2→tbl | 解析到基表 |
| EC5 同义词 DDL | ALTER/DROP SYNONYM | guide §7.12.7.32/§7.12.10.40 |

### 3.4 PACKAGE

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 仅规格 | `CREATE PACKAGE pkg AS ... END;` | 声明可见 |
| EC2 规格+体 | `CREATE PACKAGE BODY pkg AS ... END;` | 实现（guide 行 9927） |
| EC3 包变量 | 会话级/持久变量 | 跨调用保留 |
| EC4 包子程序 | pkg.proc() 调用 | 正常 |
| EC5 包重编译 | ALTER PACKAGE COMPILE | guide §7.12.7.21 |

### 3.5 Oracle 函数 vs PG 函数

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 TO_DATE | `TO_DATE('20260101','YYYYMMDD')` | Oracle 格式串 |
| EC2 NVL | `NVL(x,0)` | x NULL 返 0 |
| EC3 NVL2 | `NVL2(x,a,b)` | x 非 NULL 返 a |
| EC4 DECODE | `DECODE(x,1,'a',2,'b','other')` | Oracle 条件表达式 |
| EC5 INSTR | `INSTR(s,sub)` | 1-based 索引 |
| EC6 `||` 拼接 | `'a'||NULL` | Oracle 返 'a'；PG 语义需确认 |
| EC7 空串 vs NULL | `'' IS NULL` | Oracle：空串即 NULL；PG 不同 |

### 3.6 序列 nextval/currval

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 nextval | `SELECT nextval('seq1')` | 递增（guide 行 4185） |
| EC2 currval | `SELECT currval('seq1')` | 当前会话上次 nextval 值 |
| EC3 作列默认值 | `id DEFAULT nextval('seq1')` | guide 行 4191 |
| EC4 currval 未 nextval | 会话未调 nextval 直接 currval | 报错 |
| EC5 cache | `CREATE SEQUENCE seq1 CACHE 100` | guide 行 4185 |

### 3.7 Oracle 类型映射

| Oracle 类型 | PG/GaussDB 映射 | 期望 |
|------------|----------------|------|
| NUMBER(p,s) | numeric | guide 行 4685 |
| VARCHAR2(n) | varchar(n)/nvarchar2 | guide 行 4411/4761 |
| DATE | timestamp/date | 精度差异 |
| CLOB | text | astore 32TB / ustore 1GB |
| BLOB | bytea | 上限随引擎 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| NUMBER 精度 | p=1..38 / s=0..p | 超限报错 |
| VARCHAR2 长度 | n=1..32767（语义边界） | 超限报错/截断 |
| DATE 精度 | 秒 / 秒以下 | Oracle DATE 含时间；PG date 仅日期 |
| DUAL 行数 | 1 | 永远单行 |
| 序列 cache | 1 / 大值 | cache 影响跳号 |
| DECODE 参数 | 最少 3 个 | <3 报错 |
| INSTR 起始位 | 1-based / 负数 | 负数从尾检索 |

## 5. 组合覆盖建议

- **PL/SQL × 控制流/异常/游标**：核心矩阵。必测 IF+EXCEPTION+CURSOR 组合。
- **Oracle 函数 × 类型**：TO_DATE × DATE、NVL × NUMBER、DECODE × VARCHAR2 交叉。
- **Oracle vs PG 同名语义**：`||`拼接、空串=NULL、DATE 精度、SUBSTR 边界，验证兼容模式差异。
- **PACKAGE × 序列**：包内使用 nextval 作变量，验证会话状态。
- **SYNONYM × 跨 schema**：公共同义词 + 跨 schema 引用，权限与解析正确性。
- 与 `factors/data-type-category.md` 的 Oracle 类型等价类交叉。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | PACKAGE BODY、DBMS_ 系列、Oracle 函数集（NVL/NVL2/DECODE/INSTR） | 包体编译、函数语义对齐 Oracle |
| 后续 | 更多 Oracle 内置包（DBMS_OUTPUT/DBMS_LOB）、类型扩展 | 包行为一致性、类型精度边界 |

## 7. 关联命令

- `references/stored-procedures.md`（CREATE/ALTER/DROP PROCEDURE、CREATE/ALTER/DROP PACKAGE、CREATE/ALTER/DROP SYNONYM）
- `references/data-types.md`（NUMBER/VARCHAR2/DATE/CLOB/BLOB 映射）
- 系统视图：`DUAL`、`PG_SYNONYM`、`GS_PACKAGE`、`ADM_PROCEDURES`、`DB_SYNONYMS`
- 序列：`CREATE SEQUENCE`、`nextval`/`currval`

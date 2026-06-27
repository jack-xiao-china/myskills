# 数据类型（Data Types）

> 官方章节：数据类型（guide 2026 §7.12.9 列定义、§12.3 数据类型、Oracle 兼容类型 §12.3.15.71/行 4411/4685/4761）。
> 类型边界与列存限制另见 `references/data-types.md`；本域聚焦"类型行为等价类与 SQLSTATE"，而非语法。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

GaussDB SQL 为 PG 派生，内建类型大类与 PG 一致：数值、字符、二进制、日期/时间、布尔、
枚举、几何、网络地址、位串、文本检索、UUID、JSON/XML、数组、复合、范围、域。在此之上，
GaussDB 叠加三类特有语义，是相对原生 PG 的测试增量：

- **Oracle 兼容类型**（GaussDB-A 模式）：`NUMBER(p,s)`/`VARCHAR2(n)`/`NVARCHAR2(n)`/`DATE`/
  `CLOB`/`BLOB`，与 PG 同名类型行为可能不同（guide 行 4411/4685/4761，730 处匹配）。
- **列存类型限制**：列存表（orientation=column）仅支持数值/字符/日期/布尔/BYTEA 等标量类型，
  **不支持** ARRAY/JSON/JSONB/复合/范围/几何/网络地址类型（见 `references/data-types.md` 列存节）。
- **引擎相关 LOB 上限**：Astore 表 BLOB/TEXT 上限 32TB-1；Ustore 表上限 1GB-1（见
  `storage-engine.md` §3.5）。
- 类型转换：`CAST(x AS t)` / `x::t`；隐式提升链 SMALLINT→INTEGER→BIGINT→DECIMAL→REAL→DOUBLE，
  CHAR→VARCHAR→TEXT，DATE→TIMESTAMP（补 00:00:00）。
- TOAST 语义继承自 PG（变长 127B/2KB 阈值），详见 `storage-engine.md` 的引擎维度。

测试关注点：**输入域等价类 → 触发行为/SQLSTATE**，叠加 Oracle 兼容模式下的语义边界
（空串 vs NULL、DATE 精度、`||` 拼接）与列存/引擎维度的类型可用性。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md) · [null-handling](../factors/null-handling.md) · [locale-encoding](../factors/locale-encoding.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（本域多为 A 容忍：22003/22007/22P02…；Oracle 语义差异归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 类型类别 | numeric/int/浮点/char/text/bytea/timestamp/json/jsonb/uuid/array/range/Oracle(NUMBER/VARCHAR2/DATE/CLOB/BLOB) | guide §12.3、行 4411/4685 |
| 精度（numeric/NUMBER） | precision、scale；NUMBER p=1..38 | guide 行 4685 |
| 时区 | timestamptz / timestamp / time / timetz | guide §12.3 日期类型 |
| 兼容模式 | GaussDB-M（MySQL）/ GaussDB-A（Oracle） | 部署模式 |
| 存储引擎 | astore / ustore | `storage-engine.md` |
| 表存储形态 | row / column（列存类型限制） | `storage-engine.md`、data-types 列存节 |
| 特殊值 | NaN / Infinity / NULL / 空串 / 0 | guide §12.3 |
| 长度阈值 | 127B（单字节头）/ 2KB（TOAST）/ 1GB（text/bytea 上限）| 继承 PG |
| Oracle 空串语义 | 空串 IS NULL（A 模式）/ 空串非 NULL（PG 语义） | 兼容边界 |
| 数组维度 | 1–6 维 | 继承 PG |

## 3. 等价类与期望行为

### 3.1 numeric / decimal / NUMBER

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| 值域 | EC1 零值 | `0` | 正常 |
| 值域 | EC2 正/负整数 | `+123` / `-123` | 正常 |
| 值域 | EC3 有限小数 | `1.234` | 正常 |
| 值域 | EC4 超声明 precision | precision=3, 输入 `9999` | 报错 22001（right truncation）/或 22023 |
| 值域 | EC5 超声明 scale | scale=2, 输入 `1.234` | 四舍五入或 22001，依上下文 |
| 值域 | EC6 NaN | `'NaN'::numeric` | 正常（numeric 支持 NaN）|
| 值域 | EC7 Infinity | `'Infinity'::numeric` | 报错 22P02（invalid text representation）|
| 值域 | EC8 NUMBER 极大精度 | NUMBER(38) 接近上限 | 正常；超 38 位报错 |
| 算术 | EC9 乘法/幂溢出 | `power(1e100000,2)` | 报错 22003（value out of range）|

### 3.2 text / varchar / varchar2 / char

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 长度 | EC1 空串 | `''` | 正常（PG 语义）；A 模式视同 NULL |
| 长度 | EC2 单字节 | `'a'` | 单字节头 |
| 长度 | EC3 127B 边界 | 127B / 128B | 单/四字节头切换 |
| 长度 | EC4 2KB TOAST 阈值 | ~2000B / ~2KB+ | 触发 TOAST 压缩/外存 |
| 长度 | EC5 1GB 上限 | 接近 1GB | 正常；超 1GB 报错 |
| 长度 | EC6 varchar(n)/varchar2(n) 超长 | n+1 字符 | 报错 22001 |
| 编码 | EC7 非法 UTF8 字节序列 | `'\x80'`（非法起始字节）| 报错 22P02 / 22021 |
| Oracle | EC8 VARCHAR2 vs varchar | `VARCHAR2(100)` 列存 | 列存支持；语义映射 varchar |
| Oracle | EC9 空串=NULL | `'' IS NULL`（A 模式） | A 模式 true；PG/M 模式 false（**语义差异，B 类**）|

### 3.3 timestamp / timestamptz / DATE

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| 时区 | EC1 timestamptz 含时区 | `'2026-06-26 10:00+08'` | 存储 UTC，显示按会话时区 |
| 时区 | EC2 timestamp 无时区 | `'2026-06-26 10:00'` | 原样存 |
| 值域 | EC3 下限 4713 BC | `'4713-01-01 BC'` | 正常或边界 |
| 值域 | EC4 上限 294276 AD | `'294276-12-31'` | 正常或边界 |
| 格式 | EC5 非法格式 | `'2026/13/45'` | 报错 22007（invalid datetime format）|
| 格式 | EC6 闰秒 | `'...23:59:60'` | 不支持闰秒 → 22007 |
| 溢出 | EC7 字段溢出 | `'5882-12-31'`（年超 int2）| 报错 22008（datetime field overflow）|
| Oracle | EC8 Oracle DATE 含时间 | `DATE '2026-06-26 10:00:00'` | A 模式 DATE 含时分秒；PG date 仅日期（**精度差异，B 类**）|
| Oracle | EC9 TO_DATE 解析 | `TO_DATE('20260101','YYYYMMDD')` | Oracle 格式串（guide 行 31449）|

### 3.4 json / jsonb

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 形态 | EC1 标量 | `'1'::jsonb` | 正常 |
| 形态 | EC2 对象 | `'{"a":1}'` | 正常 |
| 形态 | EC3 数组 | `'[1,2]'` | 正常 |
| 形态 | EC4 嵌套深 | 深嵌套 | 正常（受内存）|
| 合法性 | EC5 非法 JSON | `'{a:1}'` | 报错 22P02 / 22P05 |
| 重复键 | EC6 对象重复键 | `'{"a":1,"a":2}'::jsonb` | jsonb 保留最后值；json 原样保留 |
| 列存 | EC7 json/jsonb 列存 | orientation=column + json 列 | **不支持，报错**（列存类型限制）|

### 3.5 boolean

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| 字面 | EC1 真值 | `true`/`'t'`/`'1'`/`'yes'`/`'on'` | true |
| 字面 | EC2 假值 | `false`/`'f'`/`'0'`/`'no'`/`'off'` | false |
| 字面 | EC3 非法 | `'maybe'::bool` | 报错 22P02 |

### 3.6 uuid

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| 生成 | EC1 v4 随机 | `gen_random_uuid()` | 正常（guide data-types）|
| 生成 | EC2 v1 时序 | `uuid_generate_v1()` | 正常 |
| 字面 | EC3 非法 UUID | `'not-a-uuid'::uuid` | 报错 22P02 |
| 对比 | EC4 与 PG18 uuidv7 | GaussDB **无 uuidv7()** | 不支持；不可依赖时序有序 UUID 聚集 |

## 4. 边界值

| 类型 | 边界 | 期望 |
|------|------|------|
| smallint | ±32768 | -32768 正常 / +32767 正常 / +32768 报 22003 |
| integer | ±2147483648 | -2147483648 正常 / +2147483647 正常 / +2147483648 报 22003 |
| bigint | ±9.22e18 | 同上模式 |
| numeric precision | 131072 位（小数点前）| 超则受限 |
| numeric scale | 16383 位（小数点后）| 超则 22023 |
| NUMBER(p,s) | p=1..38 / s=0..p | 超限报错（Oracle 边界）|
| char(n)/varchar(n)/varchar2(n) | n | 超长 22001 |
| text/bytea（astore） | 32TB-1（LOB）| 超 32TB 报错 |
| text/bytea（ustore） | 1GB-1（LOB）| 超 1GB 报错（引擎差异）|
| 数组维度 | 6 | 第 7 维报错 |
| 列存类型集 | 标量类型 | ARRAY/JSON/复合/范围/几何/网络 → 报错 |

## 5. 组合覆盖建议

- **类型 × 隐式转换 × 上下文**：pairwise 选取（类型类别 × 目标类型 × 表达式位置）。
  重点危险组合：numeric↔text、timestamp↔date 跨时区、jsonb↔text。
- **Oracle 类型 × 兼容模式 × PG 同名语义**：NUMBER↔numeric、VARCHAR2↔varchar、
  DATE 精度、`||`拼接、空串=NULL——A 模式与 PG 语义并存，行为差异是 B 类回归点。
- **类型 × 存储引擎**：LOB 上限 astore 32TB vs ustore 1GB；Ustore 表不支持 SET 类型字段
  （见 `storage-engine.md` §3.4）。
- **类型 × 列存**：列存表建 JSON/ARRAY/范围/几何列 → 报错；标量类型正常。
- **类型 × 索引**：见 `indexing.md`，变长类型与 Oracle 类型索引行为差异大。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | Oracle 兼容类型集（NUMBER/VARCHAR2/DATE/NVARCHAR2/CLOB/BLOB）、列存类型限制、引擎相关 LOB 上限 | A 模式语义边界、列存建表类型校验、跨引擎 LOB 边界 |
| 对比 PG18 | PG18 引入 `uuidv7()`、虚拟生成列、时态约束；**GaussDB 暂无对等** | 不可依赖 uuidv7 时序聚集；生成列/时态约束按 GaussDB 实际支持度回归 |

## 7. 关联命令

- `references/data-types.md`（数值/字符/日期/JSON/UUID/数组/范围/几何/网络/列存类型清单与转换）
- `references/ddl-syntax.md`（CREATE TABLE 列类型、WITH storage_type/orientation、列存建表）
- `references/dml-syntax.md`（INSERT/UPDATE 类型转换、字面量）
- `references/functions.md`（TO_CHAR/TO_DATE/TO_NUMBER/TO_TIMESTAMP、json_*、array_*、CAST）
- 与 `oracle-compat.md` §3.7 Oracle 类型映射、`storage-engine.md` §3.5 LOB 上限交叉

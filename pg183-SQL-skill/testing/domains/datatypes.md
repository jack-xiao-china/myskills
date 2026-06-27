# 数据类型（Data Types）

> 官方章节：Ch 8 Data Types（PDF 第 4189 行起）；类型边界另见 SKILL.md 速查。
> 本域聚焦"类型行为等价类与 SQLSTATE"，而非语法。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

PG 内建类型分大类：数值、字符、二进制、日期/时间、布尔、枚举、几何、网络地址、
位串、文本检索、UUID、JSON/XML、数组、复合、范围、域。变长（varlena）类型支持
TOAST（见 `physical-storage.md`，待建）。类型转换规则见 Ch 10（`type-conversion.md`，待建）。

测试关注点：**输入域等价类 → 触发行为/SQLSTATE**，而非"能不能写出字面量"。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md) · [null-handling](../factors/null-handling.md) · [locale-encoding](../factors/locale-encoding.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（本域多为 A 容忍：22003/22007/22P02…）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 类型类别 | numeric/int/浮点/char/text/bytea/timestamp/json/jsonb/uuid/array/range | Ch 8.1–8.21 |
| 精度（numeric/时间） | precision、scale | Ch 8.1 |
| 时区 | timestamptz / timestamp / time / timetz | Ch 8.5 |
| 编码/字符集 | SQL_ASCII / UTF8 / LC_* | Ch 8.4、22.3 |
| 特殊值 | NaN / Infinity / NULL / 空串 / 0 | Ch 8.1、8.5 |
| 长度阈值 | 127B（单字节头）/ 2KB（TOAST 阈值）/ 1GB（上限）| Ch 66.2 |
| 数组维度 | 1–6 维 | Ch 8.15 |
| 域约束 | NOT NULL / CHECK / DEFAULT | Ch 8.14 |

## 3. 等价类与期望行为

### 3.1 numeric / decimal

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| 值域 | EC1 零值 | `0` | 正常 |
| 值域 | EC2 正/负整数 | `+123` / `-123` | 正常 |
| 值域 | EC3 有限小数 | `1.234` | 正常 |
| 值域 | EC4 超声明 precision | precision=3, 输入 `9999` | 报错 22001（right truncation）/或 22023 |
| 值域 | EC5 超声明 scale | scale=2, 输入 `1.234` | 四舍五入或 22001，依上下文 |
| 值域 | EC6 NaN | `'NaN'::numeric` | 正常（numeric 支持 NaN）|
| 值域 | EC7 Infinity | `'Infinity'::numeric` | 报错 22P02（invalid text representation）|
| 值域 | EC8 极大值 | 接近 131072 位 | 正常或内存约束 |
| 算术 | EC9 乘法/幂溢出 | `power(1e100000,2)` | 报错 22003（value out of range）|

### 3.2 text / varchar / char

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 长度 | EC1 空串 | `''` | 正常 |
| 长度 | EC2 单字节 | `'a'` | 单字节头 |
| 长度 | EC3 127B 边界 | 127B / 128B | 单/四字节头切换 |
| 长度 | EC4 2KB TOAST 阈值 | ~2000B / ~2KB+ | 触发 TOAST 压缩/外存 |
| 长度 | EC5 1GB 上限 | 接近 1GB | 正常；超 1GB 报错 |
| 长度 | EC6 varchar(n) 超长 | n+1 字符 | 报错 22001 |
| 编码 | EC7 非法 UTF8 字节序列 | `'\x80'`（非法起始字节）| 报错 22P02 / 22021 |
| 编码 | EC8 字符集不兼容 | SQL_ASCII 库存 UTF8 | 替换/报错，依转换路径 |

### 3.3 timestamp / timestamptz

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| 时区 | EC1 timestamptz 含时区 | `'2026-06-26 10:00+08'` | 存储 UTC，显示按会话时区 |
| 时区 | EC2 timestamp 无时区 | `'2026-06-26 10:00'` | 原样存 |
| 值域 | EC3 下限 4713 BC | `'4713-01-01 BC'` | 正常或边界 |
| 值域 | EC4 上限 294276 AD | `'294276-12-31'` | 正常或边界 |
| 格式 | EC5 非法格式 | `'2026/13/45'` | 报错 22007（invalid datetime format）|
| 格式 | EC6 闰秒 | `'...23:59:60'` | PG 不支持闰秒 → 22007 |
| 溢出 | EC7 字段溢出 | `'5882-12-31'`（年超 int2）| 报错 22008（datetime field overflow）|

### 3.4 json / jsonb

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 形态 | EC1 标量 | `'1'::jsonb` | 正常 |
| 形态 | EC2 对象 | `'{"a":1}'` | 正常 |
| 形态 | EC3 数组 | `'[1,2]'` | 正常 |
| 形态 | EC4 嵌套深 | 深嵌套 | 正常（受 `jsonb_max_depth`? 实际无硬限，受内存）|
| 合法性 | EC5 非法 JSON | `'{a:1}'` | 报错 22P02（invalid text representation）/ 22P05 |
| 重复键 | EC6 对象重复键 | `'{"a":1,"a":2}'::jsonb` | jsonb 保留最后值；json 原样保留 |

### 3.5 boolean

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| 字面 | EC1 真值 | `true`/`'t'`/`'1'`/`'yes'` | true |
| 字面 | EC2 假值 | `false`/`'f'`/`'0'`/`'no'` | false |
| 字面 | EC3 非法 | `'maybe'::bool` | 报错 22P02 |

## 4. 边界值

| 类型 | 边界 | 期望 |
|------|------|------|
| smallint | ±32768 | -32768 正常 / +32767 正常 / +32768 报 22003 |
| integer | ±2147483648 | -2147483648 正常 / +2147483647 正常 / +2147483648 报 22003 |
| bigint | ±9.22e18 | 同上模式 |
| numeric precision | 131072 位（小数点前）| 超则受限 |
| numeric scale | 16383 位（小数点后）| 超则 22023 |
| char(n)/varchar(n) | n | 超长 22001 |
| text | 1GB | 超 1GB 报错 |
| 数组维度 | 6 | 第 7 维报错 |

## 5. 组合覆盖建议

- **类型 × 隐式转换 × 上下文**：pairwise 选取（类型类别 × 目标类型 × 表达式位置）。
  重点危险组合：numeric↔text、timestamp↔date 跨时区、jsonb↔text。
- **类型 × 索引**：见 `indexing.md`，变长类型索引行为差异大。
- **类型 × TOAST 策略**：见 `physical-storage.md`（待建），text/bytea 的 127B/2KB 阈值是热点。

## 6. 版本 delta

> 来源：`version-delta/pg18-changelog.md` §1（E.4.1 Overview + E.4.3）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | **`uuidv7()` 函数**（时间有序 UUID） | UUID 生成等价类；与 uuid v4 对比有序性/索引聚集性 |
| PG 18 | **虚拟生成列（virtual generated columns）**，且为生成列默认 | STORED vs VIRTUAL 行为差异；读时计算不占存储；INSERT/UPDATE 校验；默认形态变更回归 |
| PG 18 | **时态约束（temporal constraints）**——PK/UNIQUE/FK over ranges，`WITHOUT OVERLAPS` | 范围重叠/排他约束；EXCLUDE 升级为标准 PK/UNIQUE/FK 语义；PERIOD 重叠边界 |

## 7. 关联命令

- `references/table-definition.md`（CREATE TABLE 列类型）
- `references/type-definition.md`（CREATE TYPE / DOMAIN / CAST）
- `references/select-syntax.md`（字面量、类型标注 `::type`）

# 共用因子：数值精度/标度（numeric-precision）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `data-integrity` · `indexing`。

## 定义

数值类型的精度（precision）与标度（scale），整型范围边界，浮点精度，以及 serial/自增列。
决定算术溢出、舍入行为、CHECK 范围约束、数值索引匹配与类型转换的精度损失。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| numeric precision | 1–131072（十进制位） | Ch 8.1 |
| numeric scale | 0–16383（小数位） | Ch 8.1 |
| smallint | -32768–32767（2 字节） | Ch 8.1 |
| integer | -2147483648–2147483647（4 字节） | Ch 8.1 |
| bigint | -9223372036854775808–9223372036854775807（8 字节） | Ch 8.1 |
| real | 6 位十进制有效数字（4 字节，IEEE 754 单精度） | Ch 8.1 |
| double precision | 15 位十进制有效数字（8 字节，IEEE 754 双精度） | Ch 8.1 |
| serial / bigserial / smallserial | 自增整型（smallint/int/bigint + 序列） | Ch 8.1 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 零值 | numeric(0,0) 存 0 | 算术恒等 |
| EC2 整数范围内 | bigint 大值 | 精确，无舍入 |
| EC3 小数 | numeric(10,2)=1.23 | 精确到 scale 位 |
| EC4 超 precision | numeric(3,2) 存 12.34 | 报错 22001（numeric field overflow） |
| EC5 超 scale | numeric(5,2) 存 1.236 | 报错 22001 或按 round 舍入 |
| EC6 NaN | `'NaN'::numeric` | 数值非值，比较特例 |
| EC7 Infinity | `'Infinity'::float8` | 报错 22P02（实参无效）对 numeric；float 接受 |
| EC8 算术溢出 | 32767+1::smallint | 报错 22003（value out of range） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，数值类型行为按 precision/scale/范围展开 |
| type-conversion | `type-conversion.md` | numeric↔int cast 涉及精度损失与范围检查 |
| data-integrity | `data-integrity.md` | CHECK 约束依赖范围边界（如 `CHECK(x BETWEEN 1 AND 100)`) |
| indexing | `indexing.md` | 数值索引 btree 等值/范围匹配；scale 不一致影响索引命中 |

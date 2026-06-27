# 共用因子：数值精度/标度（numeric-precision）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `data-integrity` · `indexing`。
> 适配自 pg183 `numeric-precision.md`，叠加 GaussDB Oracle 兼容 `NUMBER` 类型。

## 定义

数值类型的精度（precision）与标度（scale），整型范围边界，浮点精度，serial/自增列，
以及 GaussDB-A（Oracle 兼容）下的 `NUMBER` 类型别名语义。
决定算术溢出、舍入行为、CHECK 范围约束、数值索引匹配与类型转换的精度损失。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| numeric precision | 1–131072（十进制位） | §7.3.1 数值类型（Table 7-3） |
| numeric scale | 0–16383（小数位） | §7.3.1 数值类型 |
| NUMBER(p,s) 显式精度 | p∈[1,1000]，s∈[0,p]（**显式 p 上限 1000**，区别于 PG 131072） | §7.3.1 Table 7-3 |
| NUMBER 无参 | 等价裸 NUMERIC，整数位至 131072、小数位至 16383 | §7.3.1（NUMBER 为 NUMERIC 别名） |
| B 模式 NUMERIC 默认 | B 兼容模式下裸 NUMERIC 默认 NUMERIC(10,0) | §7.3.1 |
| smallint | -32768–32767（2 字节） | §7.3.1 |
| integer | -2147483648–2147483647（4 字节） | §7.3.1 |
| bigint | -9223372036854775808–9223372036854775807（8 字节） | §7.3.1 |
| real | 6 位十进制有效数字（4 字节，IEEE 754 单精度） | §7.3.1 |
| double precision | 15 位十进制有效数字（8 字节，IEEE 754 双精度） | §7.3.1 |
| serial / bigserial / smallserial | 自增整型（smallint/int/bigint + 序列） | §7.3.1 |
| %TYPE 派生 | 不保留 NUMBER(p)/VARCHAR2(n) 约束，退化为裸类型 | §PL/SQL %TYPE |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 零值 | numeric(0,0) 存 0 | 算术恒等 |
| EC2 整数范围内 | bigint 大值 | 精确，无舍入 |
| EC3 小数 | numeric(10,2)=1.23 | 精确到 scale 位 |
| EC4 超 precision | numeric(3,2) 存 12.34 | 报错 22001（numeric field overflow） |
| EC5 超 scale | numeric(5,2) 存 1.236 | 报错 22001 或按 round 舍入 |
| EC6 NaN | `'NaN'::numeric` | 数值非值，比较特例 |
| EC7 Infinity | `'Infinity'::float8` | 报错 22P02 对 numeric；float 接受 |
| EC8 算术溢出 | 32767+1::smallint | 报错 22003（value out of range） |
| EC9 NUMBER 显式 p>1000 | `NUMBER(2000,2)` | GaussDB 显式 p 上限 1000，超限报错 |
| EC10 裸 NUMBER | `c NUMBER`（无参） | 不强制默认精度，同裸 NUMERIC，可达 131072/16383 |
| EC11 B 模式裸 NUMERIC | B 库下 `c NUMERIC` | 默认 NUMERIC(10,0)，小数被截断 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，数值类型行为按 precision/scale/范围展开；Oracle NUMBER 别名在此归一 |
| type-conversion | `type-conversion.md` | numeric↔int cast 涉及精度损失与范围检查；Oracle 兼容 CHAR→NUMBER 近似转换 |
| data-integrity | `data-integrity.md` | CHECK 约束依赖范围边界（如 `CHECK(x BETWEEN 1 AND 100)`) |
| indexing | `indexing.md` | 数值索引 btree 等值/范围匹配；scale 不一致影响索引命中 |

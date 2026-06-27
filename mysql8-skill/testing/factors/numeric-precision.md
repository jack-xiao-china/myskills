# 共用因子：数值精度/标度（numeric-precision）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `data-integrity` · `indexing`。

## 定义

数值类型的精度（precision）与标度（scale）、整型范围边界、浮点精度、`UNSIGNED` 与 `AUTO_INCREMENT`。
决定算术溢出、舍入行为、CHECK 范围约束、数值索引匹配与类型转换的精度损失。
**与 PG 差异**：MySQL 有 `UNSIGNED` 整型（上限翻倍）、`DECIMAL` 上限 65 位、
`AUTO_INCREMENT` 取代 serial、无 `NaN`（仅浮点 `Infinity`）；越界报 `1264`/`1690`。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| `DECIMAL(M,D)` | M=1–65，D=0–30（小数位）；运算以 65 位精度进行 | Ch 13.1 |
| `TINYINT` | -128–127 / `UNSIGNED` 0–255（1 字节） | Ch 13.1 |
| `SMALLINT` | -32768–32767 / `UNSIGNED` 0–65535（2 字节） | Ch 13.1 |
| `INT`/`INTEGER` | -2147483648–2147483647 / `UNSIGNED` 0–4294967295（4 字节） | Ch 13.1 |
| `BIGINT` | -9223372036854775808–9223372036854775807 / `UNSIGNED` 0–18446744073709551615（8 字节） | Ch 13.1 |
| `FLOAT` | 4 字节，IEEE 754 单精度；`FLOAT(p)` p≤24→FLOAT，>24→DOUBLE | Ch 13.1 |
| `DOUBLE`/`REAL` | 8 字节，IEEE 754 双精度 | Ch 13.1 |
| `BIT(M)` | M=1–64 | Ch 13.1 |
| 自增 | `AUTO_INCREMENT`（整型 + 属性）；`SERIAL` = `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` 别名 | Ch 13.1、15.1 |
| `UNSIGNED` | 整型上限翻倍（`ZEROFILL` 自 8.0.17 弃用） | Ch 13.1 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 零值 | `0` | 算术恒等 |
| EC2 整数范围内 | `BIGINT` 大值 | 精确，无舍入 |
| EC3 小数 | `DECIMAL(10,2)` = 1.23 | 精确到 scale 位 |
| EC4 超 precision/超范围 | `DECIMAL(3,2)` 存 12.34 | strict 报 `1264`（`22003` out of range）；非 strict 截断+告警 |
| EC5 超 scale | `DECIMAL(5,2)` 存 1.236 | 舍入+告警 `1265`；strict 下升级为 `1264`（`22003`） |
| EC6 UNSIGNED 越界 | 负值入 `INT UNSIGNED` | strict 报 `1264`（`22003`）；非 strict 截断为 0 + 告警 |
| EC7 算术溢出 | `9223372036854775807 + 1`（BIGINT） | 报 `1690`（`22003` BIGINT value is out of range） |
| EC8 浮点精度 | `0.1 + 0.2 ≠ 0.3`（DOUBLE） | 非精确；比较需容差 |
| EC9 AUTO_INCREMENT | 自增列 | 无 serial 类型；`AUTO_INCREMENT` 属性，间隙/重用语义 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，数值类型行为按 precision/scale/范围/UNSIGNED 展开 |
| type-conversion | `type-conversion.md` | 数值↔整型/浮点 cast 涉及精度损失与范围检查（`1264`） |
| data-integrity | `data-integrity.md` | CHECK 约束依赖范围边界（如 `CHECK(x BETWEEN 1 AND 100)`） |
| indexing | `indexing.md` | 数值 BTREE 等值/范围匹配；类型/scale 不一致影响索引命中 |

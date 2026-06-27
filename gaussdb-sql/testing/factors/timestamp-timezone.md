# 共用因子：时间/时区（timestamp-timezone）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `oracle-compat` · `indexing`。
> 适配自 pg183 `timestamp-timezone.md`，叠加 GaussDB-A 下 `DATE`→`TIMESTAMP(0)` 替换语义。

## 定义

日期时间类型的精度（小数秒位数）、是否含时区、取值范围、格式合法性，
以及 GaussDB-A（Oracle 兼容）下 `DATE` 被替换为 `TIMESTAMP(0) WITHOUT TIME ZONE` 的精度差异。
决定时间戳比较、时区转换、Oracle 兼容 DATE 含时分秒语义与 DateStyle/TimeZone/兼容模式 GUC 的交互。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 类型 | date / time / timetz / timestamp / timestamptz / interval | §7.3.6 日期/时间类型 |
| 时区 | 含时区（timestamptz/timetz）/ 无时区（timestamp/time） | §7.3.6 |
| 小数秒精度 | 0–6 位（microsecond 为上限） | §7.3.6 |
| 范围 | 4713 BC – 294276 AD（timestamp/timestamptz） | §7.3.6 |
| 格式 | 合法（ISO/SQL 等）/ 非法 | §7.3.6 |
| 时区设置 | TimeZone GUC / AT TIME ZONE 转换 | §7.3.6、§14 GUC |
| DATE 存储字节 | 默认模式 4 字节（仅日期）；A 模式 8 字节 | §7.3.6 |
| DATE（A 模式） | A 兼容下 `DATE` → `TIMESTAMP(0) WITHOUT TIME ZONE`（含时分秒，秒精度） | §7.3.6、§CREATE DATABASE |
| TIMESTAMP(p) | p∈[0,6]，8 字节 | §7.3.6 |
| TIMESTAMPTZ(p) | p∈[0,6]，8 字节，别名 TIMESTAMPTZ | §7.3.6 |
| SMALLDATETIME | 日期+时间，分钟精度（秒按 30/0 取整），8 字节 | §7.3.6 |
| datetime(p)（B 模式） | 替换为 TIMESTAMP(p) WITHOUT TIME ZONE | §7.3.6 |
| a_format_date_timestamp | on 时 current_date/current_timestamp 返回含时间的 timestamp；off 返回仅日期；默认 off | §14 GUC |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 timestamptz 含时区 | `2026-01-01 00:00:00+08` | 存储为 UTC，输出按 TimeZone |
| EC2 timestamp 无时区 | `2026-01-01 00:00:00` | 无时区语义，转换需显式 |
| EC3 下限 4713 BC | `4713-01-01 BC` | 取值边界 |
| EC4 上限 294276 AD | `294276-12-31` | 取值边界 |
| EC5 非法格式 | `'2026-13-01'` | 报错 22007（invalid datetime format） |
| EC6 闰秒 | `'23:59:60'` | 不支持，报错 22007 |
| EC7 字段溢出 | `'2026-01-01 25:00:00'` | 报错 22008（datetime field overflow） |
| EC8 时区转换边界 | DST 切换瞬间的 timestamptz | 转换可产生不存在的本地时刻 |
| EC9 DATE（默认模式） | `DATE '2026-01-01'` | 4 字节，仅日期，无时分秒（PG 语义） |
| EC10 DATE（A 模式） | A 库 `DATE '2026-01-01 12:30:45'` | 8 字节 TIMESTAMP(0)，含时分秒，秒精度无小数 |
| EC11 a_format_date_timestamp=on | A 库 + GUC on，`SELECT current_date` | 返回 `2026-01-01 11:25:09`（含时间） |
| EC12 SMALLDATETIME | `SMALLDATETIME '...:30'` | 秒按 30/0 取整，分钟精度 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，时间类型/时区/精度等价类按此展开；A 模式 DATE 替换在此归一 |
| type-conversion | `type-conversion.md` | timestamp↔timestamptz cast 引入时区转换；DATE(A) 与 PG date 互转含精度差异 |
| oracle-compat | `oracle-compat.md` | DATE→TIMESTAMP(0) 替换、空串=NULL 由 A 兼容模式决定 |
| indexing | `indexing.md` | 时间戳索引等值/范围匹配；A 模式 DATE 含时分秒影响范围扫描边界 |

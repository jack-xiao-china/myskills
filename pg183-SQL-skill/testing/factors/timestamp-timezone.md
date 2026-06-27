# 共用因子：时间/时区（timestamp-timezone）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `logical-replication` · `locale-encoding`。

## 定义

日期时间类型的精度（小数秒位数）、是否含时区、取值范围、格式合法性。
决定时间戳比较、时区转换、与逻辑复制一致性及 DateStyle/TimeZone 的交互。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 类型 | date / time / timetz / timestamp / timestamptz / interval | Ch 8.5 |
| 时区 | 含时区（timestamptz/timetz）/ 无时区（timestamp/time） | Ch 8.5 |
| 小数秒精度 | 0–6 位（microsecond 为上限） | Ch 8.5 |
| 范围 | 4713 BC – 294276 AD（timestamp/timestamptz） | Ch 8.5 |
| 格式 | 合法（ISO/SQL 等）/ 非法 | Ch 8.5、B. |
| 时区设置 | TimeZone GUC / AT TIME ZONE 转换 | Ch 8.5、20.11 |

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

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，时间类型/时区/精度等价类按此展开 |
| type-conversion | `type-conversion.md` | timestamp↔timestamptz cast 引入时区转换与边界 |
| logical-replication | `logical-replication.md` | 主备/订阅端 TimeZone 需一致，否则时间戳偏移 |
| locale-encoding | `locale-encoding.md` | DateStyle/TimeZone GUC 影响解析与输出格式 |

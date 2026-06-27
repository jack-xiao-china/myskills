# 共用因子：时间/时区（timestamp-timezone）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `binlog-replication` · `charset-collation`。

## 定义

日期时间类型的精度（小数秒位数）、是否含时区、取值范围、格式合法性、零值语义。
决定时间戳比较、时区转换、binlog 一致性、`time_zone` 与 `sql_mode`（`NO_ZERO_DATE`）的交互。
**与 PG 差异**：`TIMESTAMP` 上限为 2038（Y2038 边界）、存 UTC 取时按会话 `time_zone` 转；
`DATETIME` 不做时区转换；非法/越界值非 strict 下转**零值**（`'0000-00-00'`）而非报错。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 类型 | `DATE` / `TIME` / `DATETIME` / `TIMESTAMP` / `YEAR` | Ch 13.2 |
| 时区 | `TIMESTAMP` 含时区（存 UTC，按会话 `time_zone` 显示）；`DATETIME`/`TIME`/`DATE` 无时区 | Ch 13.2、Ch 7（`time_zone`） |
| 小数秒精度 | 0–6 位（microsecond 上限） | Ch 13.2 |
| `DATE` 范围 | `'1000-01-01'` – `'9999-12-31'` | Ch 13.2 |
| `TIME` 范围 | `'-838:59:59'` – `'838:59:59'`（约 ±838h，可裁剪到端点） | Ch 13.2 |
| `DATETIME` 范围 | `'1000-01-01 00:00:00'` – `'9999-12-31 23:59:59'` | Ch 13.2 |
| `TIMESTAMP` 范围 | `'1970-01-01 00:00:01' UTC` – `'2038-01-19 03:14:07' UTC`（Y2038 边界） | Ch 13.2 |
| `YEAR` | `YEAR(4)` 1901–2155（`YEAR(2)` 弃用） | Ch 13.2 |
| 零值 | 非法/越界 → `'0000-00-00'`（DATE/DATETIME）/ `0000`（YEAR）；受 `NO_ZERO_DATE`/`ALLOW_INVALID_DATES` 影响 | Ch 13.2、Ch 7 |
| 时区设置 | 会话/全局 `time_zone`（默认 `SYSTEM`）；`CONVERT_TZ()` | Ch 7、Ch 14 |
| 自动时间戳 | `DEFAULT CURRENT_TIMESTAMP` / `ON UPDATE CURRENT_TIMESTAMP`（TIMESTAMP/DATETIME 8.0+） | Ch 13.2 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 `TIMESTAMP` 含时区 | `2026-01-01 00:00:00` | 存 UTC，输出按会话 `time_zone` 转 |
| EC2 `DATETIME` 无时区 | `2026-01-01 00:00:00` | 原样存储，不转换；跨时区需应用层处理 |
| EC3 `TIMESTAMP` 下限 | `1970-01-01 00:00:01 UTC` | 取值下界边界 |
| EC4 `TIMESTAMP` 上限（Y2038） | `2038-01-19 03:14:07 UTC` | 取值上界；超限报 `1264`（`22003`）strict / 转零值+告警非 strict |
| EC5 `DATETIME` 范围边界 | `9999-12-31 23:59:59` / `1000-01-01 00:00:00` | 取值边界；超限报 `1264`（`22003`） |
| EC6 非法格式 | `'2026-13-01'` / `'2026-01-01 25:00:00'` | strict 报 `1292`（`22007` incorrect datetime value）；非 strict 转零值+告警 |
| EC7 零值 | `'0000-00-00'` | `NO_ZERO_DATE` 下报错；否则接受，比较/索引特例 |
| EC8 时区转换 | 切换会话 `time_zone` | `TIMESTAMP` 显示变；`DATETIME` 不变；DST 缝隙产生不存在的本地时刻 |
| EC9 `YEAR` | `1901`–`2155` | 越界转 `0000`；`YEAR(2)` 歧义 |
| EC10 小数秒精度 | `TIMESTAMP(6)` | 0–6 位；超 6 位按 `sql_mode` 截断/报错 |
| EC11 自动时间戳 | `DEFAULT CURRENT_TIMESTAMP ON UPDATE` | 插入/更新自动填值；`explicit_defaults_for_timestamp` 影响默认语义 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，时间类型/时区/精度/零值等价类按此展开 |
| type-conversion | `type-conversion.md` | `TIMESTAMP`↔`DATETIME` cast 引入时区转换与 Y2038 边界；字符串↔日期解析 |
| binlog-replication | `binlog-replication.md` | STATEMENT 格式 binlog 主从 `time_zone` 需一致，否则 `TIMESTAMP` 偏移；ROW 格式存 UTC 文本 |
| charset-collation | `charset-collation.md` | 日期字符串的解析受 `sql_mode` 与连接 charset 影响 |

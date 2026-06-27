# 共用因子：binlog 格式（binlog-format）

> 跨域共用因子。被引用：`binlog-replication` · `query-optimization`。

## 定义

二进制日志（binlog）记录格式：STATEMENT（记 SQL 语句）/ ROW（记行变更）/ MIXED（默认按语句，遇非确定场景切 ROW），
决定主从复制一致性、时间点恢复与非确定函数的行为边界。`binlog_format` 为会话/全局变量；ROW 下非确定函数可安全复制，STATEMENT 下可能主从不一致。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 格式 | STATEMENT / ROW / MIXED | §7.4.4、§19.2.1 |
| 会话级设置 | `SET SESSION binlog_format=` | §7.1.8 |
| ROW 模式细节 | `binlog_row_image=MINIMAL/FULL/NOBLOB` | §7.1.8 |
| 强制 ROW 场景 | UUID() / USER() / CURRENT_TIMESTAMP / INSERT...SELECT 带 AUTO_INCREMENT 等 | §7.4.4 |
| 事务边界 | `binlog_format` 切换需在事务外；事务内报错 | §7.4.4 |
| 不安全语句 | `Statement may not be safe for statement-based replication` | §19.2.1 |
| GTID | `gtid_mode=ON/OFF` + 格式交互（GTID 要求 ROW 更稳） | §19.1.3 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 STATEMENT 确定语句 | `UPDATE t SET c=1 WHERE id=5` | 记 SQL，主从行为一致，日志小 |
| EC2 STATEMENT 非确定函数 | `INSERT INTO t VALUES (UUID())` | 主从不一致风险，告警 ER_WARN_UNSAFE_STATEMENT |
| EC3 STATEMENT LIMIT 无 ORDER | `DELETE FROM t LIMIT 10` | 行选取不确定，主从可能不同行，不安全 |
| EC4 ROW | `binlog_format=ROW` | 记每行 before/after，主从严格一致，日志大 |
| EC5 MIXED | `binlog_format=MIXED` | 默认按语句，遇非确定函数/不安全语句自动切 ROW |
| EC6 事务内切换 | `SET SESSION binlog_format` 在事务中 | 报 ER_STORED_FUNCTION_PREVENTS_SWITCH / 不可切换 |
| EC7 GTID+ROW | `gtid_mode=ON` + ROW | 单事务单 GTID，保证因果一致；CREATE...SELECT 等需 ROW |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| binlog-replication | `binlog-replication.md` | 主因子，复制一致性按格式与等价类展开 |
| query-optimization | `query-optimization.md` | STATEMENT 复制时优化器行为需主从一致；ORDER BY+LIMIT 行选取影响复现性 |

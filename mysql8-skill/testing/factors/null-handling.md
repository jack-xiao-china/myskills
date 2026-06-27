# 共用因子：NULL 处理（null-handling）

> 跨域共用因子。被引用：`datatypes` · `data-integrity` · `indexing` · `type-conversion`。

## 定义

NULL/空值/空串在各语义下的处理方式，影响约束、聚合计数、比较短路、索引项、自增列触发。
MySQL 中 NULL 表示"无值"；任何与 NULL 的算术/比较运算结果均为 NULL（非 true/false）。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 值形态 | NULL / 空串 '' / 0 / JSON null | Ch 5.3.4.6 |
| 比较 | `1 = NULL`、`1 <> NULL`、`1 < NULL` 均得 NULL | Ch 5.3.4.6（§13760） |
| 聚合 | COUNT(*) 含 NULL 行 / COUNT(col) 忽略 NULL；SUM/AVG 忽略 NULL | Ch 14（Aggregate Functions） |
| 索引 NULL | InnoDB 索引含 NULL 项；`col IS NULL` 走索引 | §80559、Ch 10.3 |
| 约束 | NOT NULL / 可空；严格模式插 NULL 报 1048 (ER_BAD_NULL_ERROR) | Ch 15.1（CREATE TABLE） |
| GROUP BY | 两个 NULL 视为相等 | Ch 5.3.4.6 |
| ORDER BY | ASC→NULL 在前；DESC→NULL 在后 | Ch 5.3.4.6 |
| 自增 | 插入 NULL 到 AUTO_INCREMENT 列→取下一序号 | §94897 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 NULL 比较 | `WHERE c = NULL` | 结果恒 NULL→无行匹配（≠`IS NULL`） |
| EC2 IS NULL | `WHERE c IS NULL` | 走索引（若索引） |
| EC3 COUNT(*) vs COUNT(col) | `SELECT COUNT(*),COUNT(c)` | NULL 行计数差异（回归点） |
| EC4 GROUP BY NULL | NULL 值聚为一组 | 与"空串/0"分组不同 |
| EC5 空串 vs NULL | `'' IS NULL`→0；可插入 NOT NULL 列 | 行为不同（§13779） |
| EC6 索引含 NULL | InnoDB 二级索引 NULL 项存在 | `col IS NULL` 可走索引 |
| EC7 NOT NULL + 严格模式 | INSERT NULL | 报错 1048 |
| EC8 AUTO_INCREMENT + NULL | INSERT NULL INTO AI 列 | 触发取下一序号 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 空串/0 vs NULL；JSON null 与 SQL NULL 区别 |
| data-integrity | `data-integrity.md` | NOT NULL 约束；唯一索引允许多 NULL（InnoDB） |
| indexing | `indexing.md` | MySQL 无 partial index；但 `col IS NULL` 走索引（§80559） |
| type-conversion | `type-conversion.md` | NULL 在 cast 中→NULL；非空值按类别转换 |

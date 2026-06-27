# 危险组合清单（dangerous-combos）

> 高频假阳性源或语义微妙点。这些组合即使 pairwise 未选中也须**强制单列测试**。
> 来源：88 语句约束提炼 + sqlancer GaussDB-M 适配经验。

---

## DC1 ansi_quotes × 标识符引号

| 因子 | ansi_quotes=on | ansi_quotes=off |
|------|----------------|-----------------|
| `"ident"` | 标识符 | 字符串 |

**风险**：MySQL 默认 off，GaussDB-M 若开 ansi_quotes 则 `"col"` 从字符串变标识符，导致列引用
解析不同。等价 oracle（NoREC/TLP）可能因列名解析差异产生假阳性。

**必测**：`SELECT "col" FROM t` 在两库下结果是否一致。

## DC2 STRICT_TRANS_TABLES × 隐式转换

| 因子 | STRICT | 宽松 |
|------|--------|------|
| 非法值插入 | 报错 | 降 WARNING 并调最接近值 |

**风险**：IGNORE + 宽松模式下，INSERT 将破坏 NOT NULL/唯一键/分区匹配/子查询多行的 ERROR
降级为 WARNING 并调整值（p313/p385）。MySQL 严格模式报错，GaussDB-M 宽松降级 = EC4 行为差异。
oracle 期望"插入失败"会失配。

**必测**：`INSERT IGNORE INTO t (not_null_col) VALUES (NULL)` 两库行为对比。

## DC3 lower_case_table_names × 大小写对象名

**风险**：跨库引用对象名大小写解析不一致。MySQL 默认 1（大小写不敏感，依 OS），GaussDB-M
行为可能不同。表名 `MyTable` vs `mytable` 解析不同 = 假阳性。

**必测**：建 `MyTable` 后 `SELECT * FROM mytable` 在两库是否都能命中。

## DC4 information_schema 字段缺失 × 元数据查询

**风险**：GaussDB-M 的 `information_schema`（或 `m_schema`）字段与 MySQL 不完全一致。SHOW
COLUMNS/INDEX 的返回列结构不同（p370：SHOW [FULL] COLUMNS 含 Collation/Privilege/Comment 列，
Key 列仅 PRI/UNI/MUL/NULL）。元数据驱动的 oracle 会因列缺失/多余产生假阳性。

**必测**：`SHOW COLUMNS FROM t` 返回列集合对比；`SELECT * FROM information_schema.tables` 字段
差异。

## DC5 SERIALIZABLE 退化 RR × 并发

**风险**：GaussDB-M 的 SERIALIZABLE 等价 REPEATABLE READ（p173/p369），不提供真正可串行化。
READ UNCOMMITTED 等同 READ COMMITTED。并发 oracle（如 CERT/EET）若假设 MySQL SERIALIZABLE
语义（无幻读、可串行）会在 GaussDB-M 上失配 = EC4 假阳性。

**必测**：并发事务在 SERIALIZABLE 下是否出现 MySQL 不该有的现象（幻读/写偏序）。

## DC6 m_format_dev_version s1 vs s2 行为切换

**风险**：同一语句在 s1/s2 下行为不同（见 compat-factors F5）。若 oracle 在 s1 跑源查询、
s2 跑衍生查询（或反之），结果不同被误判为 bug。

**必测**：以下语句在 s1 与 s2 各跑一次，验证结果是否一致：
- `INSERT ... ON DUPLICATE KEY UPDATE` 引用前字段
- `DELETE/UPDATE ... USING` 多表匹配
- `ALTER TABLE DROP COLUMN`（CASCADE 行为）
- `SET TRANSACTION`（事务内设置下一个事务）
- `SELECT FETCH FIRST n ROWS ONLY`

**强制**：单次 oracle 会话固定一个 m_format_dev_version 值。

## DC7 ON DUPLICATE KEY UPDATE × m_format_dev_version

**风险**：ON DUPLICATE KEY UPDATE 中引用前字段须开 s2（p313）。s1 下该用法不支持，s2 下用
更新后值且同字段可多次修改。MySQL 行为对应 s2。若 GaussDB-M 处于 s1，同语句结果不同 = EC4。

**必测**：`INSERT ... ON DUPLICATE KEY UPDATE a=a+1, b=a` 在 s1（报错/旧值）vs s2（新值）vs MySQL。

## DC8 分区键无映射 × INSERT 丢弃行

**风险**：INSERT 指定分区但值不匹配该分区时，IGNORE 下降级 WARNING 并可能丢弃行（p313）。
非 IGNORE 下报错。MySQL 行为可能不同 = EC4。

**必测**：`INSERT INTO t PARTITION (p0) VALUES (属于p1的值)` 在 IGNORE/非 IGNORE 两库行为。

## DC9 生成列缺省 STORED/VIRTUAL × 列定义

**风险**：CREATE TABLE 生成列缺省在 s1 为 STORED、s2 为 VIRTUAL（p214）。MySQL 缺省 VIRTUAL。
跨库复制表定义时列类型/存储不同 = EC4。虚拟生成列不支持建索引/被外键引用/作分区键（s2）。

**必测**：`CREATE TABLE t (c INT, g INT GENERATED ALWAYS AS (c+1))` 在两库的列存储类型。

## DC10 ustore × btree 索引

**风险**：ustore 表不支持建 btree 索引（p214），astore 支持。MySQL InnoDB 全部走 btree。
若 GaussDB-M 用 ustore，`CREATE INDEX USING BTREE` 报错 = EC2，oracle 期望成功会失配。

**必测**：ustore 表上建 btree 索引是否报错；astore 对照。

## DC11 FORCE RLS 等价物（GaussDB-M 无）

**风险**：GaussDB-M 无 MySQL 的 FORCE ROW LEVEL SECURITY 等价（RLS 是 PG 风格，见 pg183）。
若 sqlancer 生成器复用 PG 的 RLS 逻辑到 GaussDB-M，会产生不存在的语法 = EC3。

**必测**：确认 GaussDB-M 生成器不产生 RLS 语句。

## DC12 CROSS 跨库级联删除用户

**风险**：DROP USER 不支持跨数据库级联删除（p295），须手动清理。MySQL 行为不同 = EC4。
受 `enable_kill_query` 影响（on 时 kill 锁定线程，off 时等待）。

**必测**：有跨库依赖的用户 DROP 行为对比。

## DC13 COMMIT 跨会话提交 × 事务边界

**风险**：GaussDB-M 允许事务创建与提交不在同一会话（跨会话提交，GaussDB 特有，与 MySQL
不同）——执行者须为事务创建者或系统管理员，但创建与提交可分属不同会话。sqlancer 并发
oracle（CERT/EET）若假设"事务创建者=提交者"（MySQL 语义）会在 GaussDB-M 上失配 = EC4 假阳性。
事务边界可见性语义与 MySQL 不一致。

**必测**：session A 创建事务（BEGIN + DML）→ session B COMMIT → 验证 session A 数据可见性
与提交生效性；对照 MySQL 同序列行为。

**关联**：KB13、EC4；见 `constraints-ch4-sql-statements.md` COMMIT（p178）。

---

## 危险组合命中要求

- 上述 13 组合在测试集中**100% 覆盖**。
- 每组合至少 1 个反例（期望假阳性）+ 1 个正例（期望一致）。
- 涉及 m_format_dev_version 的组合须 s1/s2 各测一次。

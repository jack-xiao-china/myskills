# GaussDB M-Compatibility 关键约束汇总（团队共享版）

> 概述：本文件汇总跨章节的关键约束——核心参数影响、不支持特性、行为差异点。从 SKILL.md 速查节与各 constraints 文件提炼，不带原始文档页码引用，供团队内快速识别"哪些参数会改变行为、哪些特性不能用"。

## 1. 核心参数影响速查

| 参数 | 影响范围 | 行为差异 |
|------|----------|----------|
| `m_format_dev_version` | 兼容版本开关 | `s1+` 与 `s2` 行为差异显著（见下） |
| `sql_mode` | 类型校验/语法解析 | `strict_trans_tables`、`ansi_quotes`、`pad_char_to_full_length`、`ONLY_FULL_GROUP_BY` 等子项各有影响 |
| `lower_case_table_names` | 标识符大小写 | 0=大小写敏感；1=不敏感（影响 information_schema 多字段） |
| `enable_copy_server_files` | COPY / LOAD DATA | 关闭时仅初始用户可执行；开启时允许 SYSADMIN 或 `gs_role_copy_files` 角色 |
| `safe_data_path` | 文件路径约束 | 普通用户路径须为其子路径，未设置则不拦截 |
| `enable_recyclebin` | DROP/ PURGE 回收站 | 开启后 DROP/PURGE 才有回收站语义 |
| `enable_kill_query` | DROP USER 级联 | on 时 kill 锁定线程，off 时等待 |
| `enable_precision_decimal` | 类型计算精度 | 开启后支持 BINARY/VARCHAR/TIME 等在 query 中函数/操作符计算 |
| `enable_thread_pool` | processlist ID | on 且后台空闲时 ID 值为 0 |
| `enable_security_policy` | 审计策略 DDL | 需开启才能用 ALTER/CREATE AUDIT POLICY |
| `allow_system_table_mods` | 系统模式改动 | on 时才能改 pg_catalog/sys 所有者/改名 |
| `xc_maintenance_mode` | 系统表锁 | 未开启时对系统表申请 WRITE 锁报错；VACUUM FULL 跳过系统表 |
| `behavior_compat_options` | 行为兼容选项集 | `proc_outparam_override`、`grant_database_nomapping`、`enable_load_data_remote_transmission`、`forbid_none_space_comment` 等子项 |
| `plsql_security_definer` | 函数 DEFINER 权限 | 开启后支持 DEFINER 权限模型 |
| `vacuum_defer_cleanup_age` | VACUUM 延迟清理 | 不立即清理刚删除元组 |

## 2. `m_format_dev_version` 版本差异要点

| 场景 | 非 s2 | s2 |
|------|-------|-----|
| `character_sets` / `collations` 展示范围 | 仅当前数据库 | 所有可用字符集/排序规则（collations 不含 C/POSIX/default） |
| `columns` 临时表可见性 | 含当前会话临时表 | 不含任何会话临时表 |
| `ALTER TABLE` CASCADE | s1+ 仅语法支持不生效 | — |
| `DROP TABLE` / `DROP VIEW` CASCADE/RESTRICT | s1+ 仅语法支持不生效 | — |
| `TRUNCATE` CASCADE/RESTRICT | s1+ 不支持（仅语法保留） | — |
| `FETCH FIRST/NEXT` | s1+ 不支持 | — |
| `SET TRANSACTION` 事务内设下一事务特性 | — | 不允许（报错） |
| `SHOW CREATE TABLE` 结果集 | — | 可能变化 |
| `DELETE`/`UPDATE` 多表 USING/别名引用 | 受 s2 影响 | 指定别名后只能通过别名引用 |
| `INSERT ON DUPLICATE KEY UPDATE` 多列引用前字段 | 需 s2 才支持 | 用更新后值，同字段可多次修改 |
| 生成列缺省存储 | 缺省 STORED | 缺省 VIRTUAL |

## 3. `sql_mode` 子项影响

| 子项 | 影响 |
|------|------|
| `strict_trans_tables` | 二进制/字符类型非法或超范围：含则报 error，不含则报 warning 并截断 |
| `ansi_quotes` | 查询 m_schema 视图 `user` 列需双引号；不含则需反引号 |
| `pad_char_to_full_length` | CHAR 列/临时变量输出带尾部空格；不含则不带 |
| `ONLY_FULL_GROUP_BY` | 非聚合列须与 GROUP BY 一致或为主键/唯一非空键或 WHERE 等值常量 |

## 4. 不支持特性汇总（能力边界）

### 4.1 系统层不支持（第 1 章）
- 物化视图、全密态数据库部分子能力、SPM 计划管理、DB4AI 特性。

### 4.2 语句/语法层不支持或部分支持
- **SERIALIZABLE 隔离级别**：功能不支持，等价 REPEATABLE READ。
- **READ UNCOMMITTED**：行为等同 READ COMMITTED。
- **`<=>` 行比较操作符**：不支持。
- **`UNLOCK TABLE`**：不支持（锁随事务结束释放）。
- **`RESET configuration_parameter`**：不支持，仅 `RESET ALL`。
- **`@@global` 修改参数**：不支持（仅运维平台下发全局参数）。
- **`PREPARE name(args) AS`** PG 风格参数化：不支持（仅 MySQL 形式 `PREPARE name FROM string`）。
- **`EXECUTE name USING @var`** 参数绑定：不支持。
- **`COMMIT AND CHAIN`**：不支持。
- **FULLTEXT / SPATIAL / HASH 索引**：不支持（仅 BTREE/UBTREE）。
- **`WITH(ORIENTATION=column)` 列存**：不支持（仅行存）。
- **分区表添加/切割/合并哈希分区**：不支持。
- **二级分区组合**：仅 4 种（Range-Hash/Range-Key/List-Hash/List-Key）。
- **`ALTER SEQUENCE` START/INCREMENT/MINVALUE/RESTART**：不支持。
- **MySQL `SELECT ... INTO OUTFILE` 导出文件语义**：M-Compatibility 的 SELECT INTO 为建表语义。
- **EXPLAIN 的 DETAIL/NODES/NUM_NODES**：分布式功能，集中式禁用。

### 4.3 标注"内部使用/用户不可用"
- `CREATE/ALTER/DROP EXTENSION`、`CREATE/DROP FUNCTION`、`DO`（匿名块）。

### 4.4 系统视图数据为空（能力不支持）
- 审计类：`gs_auditing`、`gs_auditing_access`、`gs_auditing_privilege`。
- 脱敏类：`gs_masking`。
- `information_schema.profiling`：未实现，全 NULL。

### 4.5 information_schema 字段缺失/置 NULL 高覆盖
- `files`：大量字段置 NULL（接近全量）。
- `events` / `routines` / `triggers`：多字段置 NULL（EVENT_BODY、SQL_MODE、CREATED、LAST_ALTERED、DEFINER、字符集/排序规则等）。
- `plugins`：PLUGIN_TYPE、PLUGIN_LIBRARY 等置 NULL。
- `processlist`：COMMAND、STATE 置 NULL。
- `optimizer_trace`：QUERY、TRACE 置 NULL。
- `views`：DEFINER、SECURITY_TYPE、CHARACTER_SET_CLIENT、COLLATION_CONNECTION 置 NULL。
- `partitions` / `statistics` / `tables`：多统计/时间字段置 NULL。
- `global_status` / `session_status`：仅支持 `Threads_connected`、`Uptime` 子集。

### 4.6 m_schema 字段缺失
- `tables_priv` / `columns_priv` / `procs_priv`：`Timestamp` 置 NULL；`Table_priv`/`Column_priv`/`Routine_type`/`Proc_priv` 不予显示。
- `proc`：`created`/`modified`/`comment`/`collation_connection`/`db_collation`/`body_utf8` 置 NULL；`type`/`language`/`sql_data_access`/`is_deterministic`/`security_type`/`sql_mode` 不予显示。
- `func`：`ret` 置 NULL；`type` 不予显示。

### 4.7 存储过程
- 第 7 章：当前版本不支持，后续版本支持。

## 5. 行为差异关键点

- **DATABASE 与 SCHEMA 同义**：CREATE/ALTER/DROP DATABASE 实际操作 schema。
- **`USE` 切换 schema**：非 MySQL 的 database 概念；无 USAGE 权限时当前模式置空但不报错。
- **`COMMENT` 采用 PG 风格** `COMMENT ON ... IS 'text'`，与 MySQL 内联 COMMENT 不兼容。
- **`COPY` 为 PG 风格**：MySQL 用 LOAD DATA/SELECT INTO OUTFILE。
- **序列**：PG 风格，MySQL 用 AUTO_INCREMENT（AUTO_INCREMENT 上限 2^127-1）。
- **`REPLACE`**：多唯一约束冲突会删除所有违反约束数据（可能误删）。
- **`SELECT INTO`**：建表语义，与 MySQL 导出文件语义不同。
- **`BETWEEN`**：复杂类型场景下可能与 `a >= x AND a <= y` 结果不等；`x`/`y` 不允许表达式。
- **INTERVAL 减法**：`interval_expr` 不可放在左侧。
- **`--` 注释**：`forbid_none_space_comment` 开启时 `--` 后必须有空格。
- **字符类型/二进制**：不支持 `||` 连接符。
- **`utf8` 与 `utf8mb4`**：M-Compatibility 下为同一字符集，字符序可互用。

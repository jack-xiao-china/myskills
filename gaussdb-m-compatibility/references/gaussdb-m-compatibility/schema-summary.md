# GaussDB M-Compatibility Schema 对象总结（团队共享版）

> 概述：本文件总结 GaussDB M-Compatibility 的 schema/database/table/view 等对象模型与 MySQL 差异——m_schema、lower_case_table_names、information_schema 字段缺失等。从第 6 章 Schema 约束提炼，不带原始文档页码引用。

## 1. Schema/Database 对象模型差异

| 维度 | M-Compatibility | MySQL |
|------|-----------------|-------|
| DATABASE 与 SCHEMA 关系 | 同义（CREATE/ALTER/DROP DATABASE 实际操作 schema） | DATABASE 与 SCHEMA 概念分离 |
| `USE` 语义 | 切换 schema，非 database | 切换 database |
| `USE` 无权限行为 | 当前模式置空但不报错，`SELECT database()` 返回 NULL | 报错 |
| 模式名限制 | 不能以 `pg_`/`gs_role_` 开头 | 无此限制 |
| 创建库前提 | 需在非 M-Compatibility 库下创建，环境需有 `templatem` 模板 | 无模板依赖 |
| 系统模式 | pg_catalog/sys 改名/改所有者需 `allow_system_table_mods=on` 且初始用户 | 无 |
| 临时表 schema | LOCAL 临时表存放 pg_temp_ 开头 schema，不建议手动删 pg_temp/pg_toast_temp | 无此概念 |
| 全局临时表 | 元数据所有会话可见、数据会话隔离；ON COMMIT PRESERVE/DELETE ROWS | 无原生全局临时表 |

## 2. `lower_case_table_names` 影响

| 值 | 行为 |
|----|------|
| 0 | 大小写敏感 |
| 1 | 大小写不敏感 |

**影响范围**：information_schema 多字段（如 `columns` 等）的大小写敏感规则随此参数变化。

## 3. information_schema 视图总览（30 个，均只读、所有用户可读）

| 视图 | 关键约束 |
|------|----------|
| `character_sets` | `m_format_dev_version` 非 s2 仅当前库字符集；s2 查所有可用 |
| `collations` | `SORTLEN` 置 NULL；s2 不含 C/POSIX/default；展示范围随 m_format_dev_version |
| `collation_character_set_applicability` | s2 不含 C/POSIX/default；`utf8`≡`utf8mb4` 字符序可互用 |
| `columns` | `lower_case_table_names` 影响大小写；临时表可见性随 m_format_dev_version（s2 不含任何会话临时表） |
| `column_privileges` | 数据来源 m_schema.columns_priv |
| `engines` | 固定返回集（Ustore/Astore 等） |
| `events` | 多字段置 NULL（EVENT_BODY/EVENT_TYPE/INTERVAL_FIELD/SQL_MODE/ON_COMPLETION/CREATED/LAST_ALTERED/字符集排序规则等） |
| `files` | 大量字段置 NULL（接近全量） |
| `global_status` | 仅支持 `Threads_connected`、`Uptime` |
| `global_variables` | — |
| `key_column_usage` | 表达式约束仅显示一条且不显示列名 |
| `optimizer_trace` | `QUERY`、`TRACE` 置 NULL |
| `parameters` | 不包括内置/可加载函数 |
| `partitions` | 建议先 ANALYZE；PARTITION_EXPRESSION/SUBPARTITION_EXPRESSION 等置 NULL |
| `plugins` | PLUGIN_TYPE、PLUGIN_LIBRARY 等置 NULL |
| `processlist` | COMMAND/STATE 置 NULL；`enable_thread_pool=on` 且空闲时 ID=0 |
| `profiling` | 未实现，全 NULL |
| `referential_constraints` | — |
| `routines` | CREATED/LAST_ALTERED/SQL_MODE/ROUTINE_COMMENT/DEFINER/字符集排序规则置 NULL |
| `schemata` | `SQL_PATH` 始终 NULL |
| `schema_privileges` | — |
| `session_status` | 仅支持 `Threads_connected`、`Uptime` |
| `session_variables` | — |
| `statistics` | 建议先 analyze；索引列非完整列不记录；PACKED/COMMENT 置 NULL |
| `tables` | 建议先 analyze；VERSION/ROW_FORMAT/MAX_DATA_LENGTH/CHECK_TIME/CHECKSUM 置 NULL；自带表/视图 CREATE_TIME/UPDATE_TIME 置 NULL |
| `table_constraints` | — |
| `table_privileges` | — |
| `triggers` | 多字段置 NULL（ACTION_ORDER/CREATED/SQL_MODE/DEFINER/字符集排序规则等） |
| `user_privileges` | 用户只能看到自己有访问权限的记录 |
| `views` | DEFINER/SECURITY_TYPE/CHARACTER_SET_CLIENT/COLLATION_CONNECTION 置 NULL |

## 4. m_schema 视图总览（5 个，均只读、所有用户可读）

| 视图 | 字段置 NULL | 字段不予显示 | ansi_quotes 引号约束 |
|------|-------------|--------------|----------------------|
| `tables_priv` | `Timestamp` | `Table_priv`、`Column_priv` | 含 ansi_quotes 查 `user` 列用双引号；不含用反引号 |
| `columns_priv` | `Timestamp` | `Column_priv` | 同上 |
| `procs_priv` | `Timestamp` | `Routine_type`、`Proc_priv` | 同上；仅看有权限记录 |
| `proc` | `created`/`modified`/`comment`/`collation_connection`/`db_collation`/`body_utf8` | `type`/`language`/`sql_data_access`/`is_deterministic`/`security_type`/`sql_mode` | 同上；仅看有权限记录 |
| `func` | `ret` | `type` | 同上；仅看有权限记录 |

> m_schema 视图字段缺失多与存储过程不支持相关（第 7 章当前版本不支持）。

## 5. Table 对象关键差异

| 维度 | 说明 |
|------|------|
| 存储引擎 | `ENGINE`/`ROW_FORMAT` 语法不报错但不生效；不支持 `WITH(ORIENTATION=column)` 列存（仅行存）；ustore 表不支持建 btree 索引 |
| 外键 | 列级 `REFERENCES` s1+ 不生效，仅表级 FOREIGN KEY 生效 |
| `ON UPDATE` now_expr | 仅 TIMESTAMP/DATETIME 列且精度须一致；分区键不支持 |
| 生成列 | 缺省 STORED（s2 缺省 VIRTUAL）；虚拟生成列不支持建索引/被外键引用/作分区键；不可直接写值仅 DEFAULT |
| `AUTO_INCREMENT` | 上限 2^127-1 |
| CHECK 约束 | `<>NULL`/`!=NULL` 无效，须改 `IS NOT NULL` |
| `DROP COLUMN` | 非物理删除，需 VACUUM 回收 |
| 分区表 | 哈希分区仅单列分区键；分区数上限 1048575；不支持 BLOB/TEXT/BIT 作分区键；二级分区组合仅 4 种（Range-Hash/Range-Key/List-Hash/List-Key） |
| `CASCADE`/`RESTRICT` | s1+ 仅语法支持不生效 |
| 临时表 | GLOBAL 元数据所有会话可见数据隔离；LOCAL 仅当前会话可见；不建议对临时表做 DDL；ALTER/DROP 全局临时表若其他会话正在使用则禁止 |

## 6. View 对象关键差异

| 维度 | 说明 |
|------|------|
| view_option | 仅支持 `security_barrier`，无 MySQL DEFINER/SQL SECURITY/ALGORITHM |
| 类型计算 | 未开 `enable_precision_decimal` 时 BINARY/VARCHAR/TIME 等在 query 中不允许函数/操作符计算 |
| 分区表分区子句 | 固化分区 OID，后续 DROP/SPLIT/MERGE 致视图不可用，需重建 |
| 可更新视图 | 不得含 DISTINCT/GROUP BY/HAVING/LIMIT/UNION/聚集/窗口/集合返回函数 |
| `ALTER VIEW` | 禁止改不可更新视图列名/列类型/删列；`SET/DROP DEFAULT` 无意义；改查询定义实为 CREATE OR REPLACE VIEW |
| 三权分立 | 开启时系统管理员不能改视图模式/属主 |

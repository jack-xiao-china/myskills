# 交付B（第6章）：Schema 支持性与约束索引（引用式）

> 说明：只抽取“只读/可见性/参数影响/暂不支持（置NULL/不予显示/未实现/仅支持子集）”等关键约束，并给出引用定位；不复述字段表细节。
>
> 引用格式建议：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》<章节号> <条目名>，p<起>-p<止>`

## 6.1 Information Schema（总体）

- **继承与改名**：M-Compatibility 继承 GaussDB 的 `Information_Schema` 原有视图，并存在“继承并改名”的 `gs_*` 视图清单。
  - **引用**：`《…》6.1 Information Schema，p615-p616`

## 6.1.1 `information_schema.character_sets`（p617）

- **只读/权限**：只读，不允许修改；所有用户可读。
- **参数影响（展示范围）**：`m_format_dev_version`
  - 非 `s2`：仅展示当前数据库字符集信息
  - `s2`：可查询所有可用字符集信息
- **引用**：`《…》6.1.1 character_sets，p617`

## 6.1.2 `information_schema.collations`（p618）

- **只读/权限**：只读；所有用户可读。
- **暂不支持字段**：`SORTLEN` 当前版本暂不支持，默认 `null`。
- **参数影响（展示范围）**：`m_format_dev_version`（非 `s2` 仅当前数据库相关；`s2` 查询所有可用排序规则）。
- **额外限制**：`m_format_dev_version=s2` 时查询结果不包含 `C`、`POSIX`、`default`。
- **引用**：`《…》6.1.2 collations，p618`

## 6.1.3 `information_schema.collation_character_set_applicability`（p619）

- **只读/权限**：只读；所有用户可读。
- **参数影响（展示范围）**：`m_format_dev_version`；且 `s2` 时结果不包含 `C`、`POSIX`、`default`。
- **兼容性语义点**：`utf8` 与 `utf8mb4` 在 M-Compatibility 兼容模式数据库下为同一字符集，字符序可互用（文档明确说明）。
- **引用**：`《…》6.1.3 collation_character_set_applicability，p619`

## 6.1.4 `information_schema.columns`（p620-p621）

- **只读/权限**：只读；所有用户可读。
- **大小写敏感规则**：多字段受 `lower_case_table_names` 影响（0 大小写敏感；1 不敏感）。
- **参数影响（临时表可见性）**：`m_format_dev_version`
  - 非 `s2`：包含当前会话创建的临时表；不包含其他会话创建的临时表
  - `s2`：既不包含其他会话创建的临时表，也不包含当前会话创建的临时表
- **引用**：`《…》6.1.4 columns，p620-p621`

## 6.1.5 `information_schema.column_privileges`（p622）

- **只读/权限**：只读；所有用户可读。
- **数据来源**：从 `m_schema.columns_priv` 获取值（文档明确）。
- **引用**：`《…》6.1.5 column_privileges，p622`

## 6.1.6 `information_schema.engines`（p623）

- **只读/权限**：只读；所有用户可读。
- **返回值限制**：文档给出了固定返回集（例如 `ENGINE` 返回 `Ustore`/`Astore` 等）。
- **引用**：`《…》6.1.6 engines，p623`

## 6.1.7 `information_schema.events`（p623-p624）

- **只读/权限**：只读；所有用户可读。
- **可见性**：用户只能看到自己有访问权限的记录（Schema）。
- **暂不支持字段（置NULL）**：多字段标注“当前版本暂不支持，置NULL”（如 `EVENT_BODY`、`EVENT_TYPE`、`INTERVAL_FIELD`、`SQL_MODE`、`ON_COMPLETION`、`CREATED`、`LAST_ALTERED`、字符集/排序规则相关字段等）。
- **引用**：`《…》6.1.7 events，p623-p624`

## 6.1.8 `information_schema.files`（p625）

- **只读/权限**：只读；所有用户可读。
- **暂不支持（高覆盖）**：字段表中大量字段标注“当前版本暂不支持，置NULL”（接近全量）。
- **引用**：`《…》6.1.8 files，p625`

## 6.1.9 `information_schema.global_status`（p626）

- **只读/权限**：只读；所有用户可读。
- **仅支持子集**：当前仅支持 `Threads_connected` 和 `Uptime`。
- **引用**：`《…》6.1.9 global_status，p626`

## 6.1.10 `information_schema.global_variables`（p627）

- **只读/权限**：只读；所有用户可读。
- **引用**：`《…》6.1.10 global_variables，p627`

## 6.1.11 `information_schema.key_column_usage`（p627）

- **只读/权限**：只读；所有用户可读。
- **表达式约束限制**：
  - 由于功能键部分信息是表达式，该视图不提供相关内容，仅提供列信息。
  - 对表达式约束（含组合表达式约束）仅显示一条数据，且不显示列名。
- **引用**：`《…》6.1.11 key_column_usage，p627`

## 6.1.12 `information_schema.optimizer_trace`（p628）

- **只读/权限**：只读；所有用户可读。
- **暂不支持字段（置NULL）**：`QUERY`、`TRACE` 等字段标注暂不支持、置NULL。
- **引用**：`《…》6.1.12 optimizer_trace，p628`

## 6.1.13 `information_schema.parameters`（p629）

- **只读/权限**：只读；所有用户可读。
- **范围限制**：不包括内置函数或可加载函数。
- **引用**：`《…》6.1.13 parameters，p629`

## 6.1.14 `information_schema.partitions`（p630-p631）

- **只读/权限**：只读；所有用户可读；用户只能看到自己有访问权限的记录。
- **统计依赖建议**：部分信息基于统计信息；建议执行 `ANALYZE` 后再查看。
- **暂不支持字段（置NULL）**：如 `PARTITION_EXPRESSION`/`SUBPARTITION_EXPRESSION` 等，及多统计/时间字段（文档字段表中明确标注）。
- **引用**：`《…》6.1.14 partitions，p630-p631`

## 6.1.15 `information_schema.plugins`（p632）

- **暂不支持字段（置NULL）**：多字段标注暂不支持、置NULL（如 `PLUGIN_TYPE`、`PLUGIN_LIBRARY` 等）。
- **引用**：`《…》6.1.15 plugins，p632`

## 6.1.16 `information_schema.processlist`（p633）

- **只读/权限**：只读；所有用户可读。
- **暂不支持字段（置NULL）**：`COMMAND`、`STATE` 当前版本暂不支持，置NULL。
- **行为约束**：当 `enable_thread_pool=on` 且后台空闲时，`ID` 值为 0。
- **引用**：`《…》6.1.16 processlist，p633`

## 6.1.17 `information_schema.profiling`（p633）

- **只读/权限**：只读；所有用户可读。
- **未实现**：当前版本该视图未实现，所有值均为 NULL。
- **引用**：`《…》6.1.17 profiling，p633`

## 6.1.18 `information_schema.referential_constraints`（p634）

- **只读/权限**：只读；所有用户可读。
- **引用**：`《…》6.1.18 referential_constraints，p634`

## 6.1.19 `information_schema.routines`（p635-p636）

- **只读/权限**：只读；所有用户可读。
- **置NULL字段（文档明确写“置null”）**：`CREATED`、`LAST_ALTERED`、`SQL_MODE`、`ROUTINE_COMMENT`、`DEFINER`、字符集/排序规则相关字段等。
- **引用**：`《…》6.1.19 routines，p635-p636`

## 6.1.20 `information_schema.schemata`（p637）

- **只读/权限**：只读；所有用户可读。
- **始终为NULL**：`SQL_PATH` 始终为 NULL（文档明确）。
- **引用**：`《…》6.1.20 schemata，p637`

## 6.1.21 `information_schema.schema_privileges`（p638）

- **只读/权限**：只读；所有用户可读。
- **引用**：`《…》6.1.21 schema_privileges，p638`

## 6.1.22 `information_schema.session_status`（p638）

- **只读/权限**：只读；所有用户可读。
- **仅支持子集**：当前仅支持 `Threads_connected` 和 `Uptime`。
- **引用**：`《…》6.1.22 session_status，p638`

## 6.1.23 `information_schema.session_variables`（p639）

- **只读/权限**：只读；所有用户可读。
- **引用**：`《…》6.1.23 session_variables，p639`

## 6.1.24 `information_schema.statistics`（p639-p640）

- **只读/权限**：只读；所有用户可读。
- **统计依赖建议**：部分信息基于统计信息；建议执行 `analyze` 后再查看。
- **范围限制**：索引列若不是表中的完整列，则不记录在该视图中。
- **暂不支持字段（置NULL）**：`PACKED`、`COMMENT` 标注暂不支持、置NULL。
- **引用**：`《…》6.1.24 statistics，p639-p640`

## 6.1.25 `information_schema.tables`（p641）

- **只读/权限**：只读；所有用户可读。
- **统计依赖建议**：部分信息基于统计信息；建议执行 `analyze` 后再查看。
- **暂不支持字段（默认NULL）**：`VERSION`、`ROW_FORMAT`、`MAX_DATA_LENGTH`、`CHECK_TIME`、`CHECKSUM` 等（文档字段表中明确）。
- **特殊置NULL规则**：对 M-Compatibility 模式数据库自带的表/视图，`CREATE_TIME` 与 `UPDATE_TIME` 设置为 NULL（文档字段说明明确）。
- **引用**：`《…》6.1.25 tables，p641`

## 6.1.26 `information_schema.table_constraints`（p642）

- **只读/权限**：只读；所有用户可读。
- **引用**：`《…》6.1.26 table_constraints，p642`

## 6.1.27 `information_schema.table_privileges`（p643）

- **只读/权限**：只读；所有用户可读。
- **引用**：`《…》6.1.27 table_privileges，p643`

## 6.1.28 `information_schema.triggers`（p644）

- **只读/权限**：只读；所有用户可读。
- **暂不支持字段（置NULL）**：多字段标注暂不支持、置NULL（如 `ACTION_ORDER`、`CREATED`、`SQL_MODE`、`DEFINER`、字符集/排序规则相关字段等）。
- **引用**：`《…》6.1.28 triggers，p644`

## 6.1.29 `information_schema.user_privileges`（p645）

- **只读/权限**：只读；所有用户可读。
- **可见性**：用户只能看到自己有访问权限的记录。
- **引用**：`《…》6.1.29 user_privileges，p645`

## 6.1.30 `information_schema.views`（p646）

- **暂不支持字段（置NULL）**：`DEFINER`、`SECURITY_TYPE`、`CHARACTER_SET_CLIENT`、`COLLATION_CONNECTION` 标注暂不支持、置NULL。
- **引用**：`《…》6.1.30 views，p646`

## 6.2 m_schema（p646-p650）

### 6.2.1 `m_schema.tables_priv`（p647）

- **字段暂不支持**：`Timestamp` 暂不支持，值为 NULL。
- **字段不予显示**：本版本 `Table_priv`、`Column_priv` 字段暂不予显示。
- **sql_mode / ansi_quotes 约束**：当 `sql_mode` 包含 `ansi_quotes` 时，查询 `user` 列需双引号；不包含时需反引号（文档给出示例 SQL）。
- **引用**：`《…》6.2.1 tables_priv，p647`

### 6.2.2 `m_schema.columns_priv`（p647）

- **字段暂不支持**：`Timestamp` 暂不支持，值为 NULL。
- **字段不予显示**：本版本 `Column_priv` 字段暂不予显示。
- **sql_mode / ansi_quotes 约束**：同上（查询 `user` 列引号规则）。
- **引用**：`《…》6.2.2 columns_priv，p647`

### 6.2.3 `m_schema.procs_priv`（p648）

- **只读/权限**：只读；所有用户可读；用户只能看到自己有访问权限的记录。
- **字段暂不支持**：`Timestamp` 暂不支持，值为 NULL。
- **字段不予显示**：本版本 `Routine_type`、`Proc_priv` 字段暂不予显示。
- **sql_mode / ansi_quotes 约束**：同上（查询 `user` 列引号规则）。
- **引用**：`《…》6.2.3 procs_priv，p648`

### 6.2.4 `m_schema.proc`（p648）

- **只读/权限**：只读；所有用户可读；用户只能看到自己有访问权限的记录。
- **字段暂不支持（置NULL）**：`created`、`modified`、`comment`、`collation_connection`、`db_collation`、`body_utf8` 等（文档逐字段标注）。
- **字段不予显示**：本版本 `type`、`language`、`sql_data_access`、`is_deterministic`、`security_type`、`sql_mode` 字段暂不予显示。
- **引用**：`《…》6.2.4 proc，p648`

### 6.2.5 `m_schema.func`（p649）

- **只读/权限**：只读；所有用户可读；用户只能看到自己有访问权限的记录。
- **字段暂不支持**：`ret` 暂不支持，默认 NULL。
- **字段不予显示**：本版本 `type` 字段暂不予显示。
- **引用**：`《…》6.2.5 func，p649`


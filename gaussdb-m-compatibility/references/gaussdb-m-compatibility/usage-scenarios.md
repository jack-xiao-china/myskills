# GaussDB M-Compatibility 使用场景（团队共享版）

> 概述：本文件描述 GaussDB M-Compatibility（集中式）的典型使用场景——MySQL 迁移评估、兼容性查询、存储过程替代评估、information_schema 字段缺失处理等。供团队内对齐"何时用、怎么用、要注意什么"。

## 1. 场景一：MySQL 迁移到 GaussDB M-Compatibility 评估

**何时用**：应用从 MySQL 迁移到 GaussDB M-Compatibility，需评估 SQL/对象/驱动层面的兼容性与改造点。

**评估检查清单**：

| 评估维度 | 关键检查项 |
|----------|-----------|
| 驱动/连接 | 开启 M 兼容端口；建议 SSL 或 RSA 加密；pymysql ≥1.0.2（用 RSA 需 `cryptography` + `plat_compat_allow_public_key_retrieval=on`）；JDBC/ODBC 驱动版本要求 |
| 库/Schema 模型 | DATABASE 与 SCHEMA 同义；`USE` 切换的是 schema；统一 Database/Schema 访问与切换策略 |
| 标识符大小写 | `lower_case_table_names` 0/1 影响；查询系统表/视图须小写名称 |
| 字符集 | `utf8` 与 `utf8mb4` 同一字符集；中文拼音排序需 gb18030/GBK 字符集 + 对应字符序 |
| DDL 改造 | `ENGINE`/`ROW_FORMAT` 不生效需删依赖；列级外键改表级；`COMMENT` 改 PG 风格 `COMMENT ON`；序列用 `CREATE SEQUENCE` 替代 AUTO_INCREMENT（或保留 AUTO_INCREMENT） |
| 索引 | FULLTEXT/SPATIAL/HASH 无直接替代；仅 BTREE/UBTREE |
| 分区表 | 哈希分区仅单列；二级分区组合仅 4 种；分区数上限 1048575 |
| DML 改造 | 视图更新约束；`SELECT INTO` 语义为建表非导出；`IGNORE` 升级观察期不支持 |
| 事务隔离 | SERIALIZABLE 等价 REPEATABLE READ；READ UNCOMMITTED 等同 READ COMMITTED |
| 权限模型 | GaussDB 扩展权限项（TRUNCATE/COMMENT/VACUUM 等）；ANY 权限不可赋 PUBLIC；密码 ≥8 位含三类 |
| 文件导入导出 | `LOAD DATA`/`COPY` 受 `enable_copy_server_files`/`safe_data_path` 控制；普通用户用 gsql `\copy` |
| 连接池 | 归还前 `SET SESSION AUTHORIZATION DEFAULT; RESET ALL;` 并删临时表 |

## 2. 场景二：兼容性查询（"X 是否支持/怎么写"）

**何时用**：开发或 DBA 需确认某 SQL 语句/函数/类型/对象在 M-Compatibility 下是否支持、有哪些限制。

**查询路径**：
1. 先查 `syntax-scope.md` 确认对象类别是否在覆盖范围内。
2. 再查 `constraints-by-category.md` 按类别（DCL/DDL/DML/事务/Schema/存储过程）定位约束点。
3. 涉及参数影响查 `constraints-summary.md` 的参数速查表与 `m_format_dev_version`/`sql_mode` 差异表。

**典型问题示例**：
- `SELECT INTO 是否支持？` → 支持（建表语义，非 MySQL 导出文件语义）。
- `SERIALIZABLE 隔离级别是否支持？` → 功能不支持，等价 REPEATABLE READ。
- `FULLTEXT 索引是否支持？` → 不支持，仅 BTREE/UBTREE。
- `存储过程是否支持？` → 当前版本不支持，后续支持。
- `<=> 操作符是否支持？` → 不支持，行表达式仅 `= <> < <= > >=`。

## 3. 场景三：存储过程替代评估

**何时用**：MySQL 应用使用了存储过程，迁移到 M-Compatibility 需评估替代方案。

**现状**：第 7 章明确当前版本不支持存储过程，后续版本支持。

**替代评估路径**：
1. 识别存储过程承担的逻辑类型：纯查询/聚合、流程控制、事务编排、定时任务。
2. 评估能否用单条 SQL（含 CTE/窗口函数）替代查询类逻辑。
3. 评估能否用 `CREATE FUNCTION`（注意标注内部使用，用户层不可用）——若不可用则移至应用层。
4. 流程控制/事务编排移至应用层（JDBC/pymysql）实现。
5. 定时任务用外部调度器 + SQL 脚本。
6. 相关 m_schema.proc/procs_priv/funcs_priv 字段因不支持而置 NULL/不予显示，迁移期不可依赖这些字段做元数据查询。

## 4. 场景四：information_schema 字段缺失处理

**何时用**：应用或工具依赖 information_schema 查询元数据，发现字段为 NULL 或不予显示。

**处理流程**：
1. 查 `system-views-summary.md` / `schema-summary.md` 确认该字段是否标注"暂不支持/置 NULL/不予显示"。
2. 若是能力不支持导致（如审计/脱敏视图数据为空），评估是否能用其他系统视图替代。
3. 若是字段未实现（如 `profiling` 全 NULL、`optimizer_trace` 的 QUERY/TRACE），评估是否能用 `SHOW`/`EXPLAIN` 替代。
4. 若受 `m_format_dev_version` 影响（如 character_sets/collations 展示范围），评估切换 s2 是否可行（注意 s2 其他行为变化）。
5. 状态类视图（global_status/session_status）仅支持 `Threads_connected`、`Uptime` 子集，其他指标需找替代数据源。

## 5. 场景五：系统视图选名（pg_* vs gs_*）

**何时用**：查询系统视图时在 `pg_*` 与 `gs_*` 别名间选择。

**建议**：优先使用 `GS_` 前缀的更名视图（表 5-2 映射），以保证兼容性。查询系统表/系统视图名称须用小写（information_schema 除外）。

## 6. 场景六：参数调优与行为差异排查

**何时用**：SQL 行为与预期不一致，怀疑是参数导致。

**排查路径**：
1. 查 `constraints-summary.md` 参数速查表，定位可能影响的参数。
2. `m_format_dev_version`：检查 s1+/s2 差异（CASCADE 不生效、临时表可见性、生成列缺省存储等）。
3. `sql_mode`：检查 `strict_trans_tables`/`ansi_quotes`/`pad_char_to_full_length`/`ONLY_FULL_GROUP_BY`。
4. `behavior_compat_options`：检查子项（proc_outparam_override/grant_database_nomapping/enable_load_data_remote_transmission/forbid_none_space_comment）。
5. `enable_precision_decimal`：类型计算是否报错。
6. `enable_copy_server_files`/`safe_data_path`：文件操作权限与路径。

## 7. 场景七：分区表运维

**何时用**：分区表结构调整后全局索引失效、空间回收。

**要点**：
- 删/切/合/清/交换分区使 Global 索引失效，需 `UPDATE GLOBAL INDEX` 或 `enable_gpi_auto_update=on`。
- EXCHANGE 不支持二级分区表交换一级分区；唯一索引致交换失败时用中间表方式。
- `DROP COLUMN` 非物理删除需 VACUUM 回收；DELETE 后需 1000 个非 SELECT 事务或等 1s 再 VACUUM FULL。
- VACUUM 不能在事务块内；VACUUM FULL 加排他锁阻塞 DML，不建议业务高峰期。
- `enable_recyclebin=on` 时 DROP/PURGE 才有回收站语义。

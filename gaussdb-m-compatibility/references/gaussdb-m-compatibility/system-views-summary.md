# GaussDB M-Compatibility 系统视图总结（团队共享版）

> 概述：本文件总结 GaussDB M-Compatibility 系统视图的关键特性——`pg_*` ↔ `gs_*` 别名、只读、置 NULL、`m_format_dev_version` 展示差异、状态类视图子集。从第 5 章与第 6 章 Schema 提炼，不带原始文档页码引用。

## 1. 系统视图总体特性

| 特性 | 说明 |
|------|------|
| 继承范围 | 继承 GaussDB **部分**系统视图（非全部），清单见表 5-1 |
| 只读 | 系统视图均只读，不允许修改 |
| 权限 | 所有用户可读；部分视图仅显示有访问权限的记录 |
| 名称大小写 | 查询系统表/系统视图须用**小写**名称；`information_schema` 例外 |
| `GS_` 前缀别名 | 部分视图提供 `GS_` 前缀别名（表 5-2），**建议优先使用 `GS_` 前缀** |
| 能力不支持致空 | 审计类、脱敏类视图数据为空 |

## 2. `pg_*` ↔ `gs_*` 别名建议

- 对部分继承的系统视图，在原视图下建立以 `GS_` 前缀的别名。
- **兼容性建议**：为保证兼容性，优先使用 `GS_` 前缀的更名视图。
- 用途：L3 精准定位与名称纠错（pg_* → gs_* 映射）。

## 3. 能力不支持致数据为空的视图

| 视图 | 原因 |
|------|------|
| `gs_auditing` | M-Compatibility 不支持审计能力 |
| `gs_auditing_access` | 同上 |
| `gs_auditing_privilege` | 同上 |
| `gs_masking` | M-Compatibility 不支持脱敏能力 |
| `information_schema.profiling` | 未实现，所有值均为 NULL |

## 4. `m_format_dev_version` 展示差异

| 视图 | 非 s2 | s2 |
|------|-------|-----|
| `character_sets` | 仅展示当前数据库字符集信息 | 可查询所有可用字符集信息 |
| `collations` | 仅当前数据库相关排序规则 | 查询所有可用排序规则，**不含 C/POSIX/default** |
| `collation_character_set_applicability` | 仅当前数据库相关 | 不含 C/POSIX/default |
| `columns`（临时表可见性） | 含当前会话创建的临时表，不含其他会话临时表 | 既不含其他会话临时表，也不含当前会话临时表 |

## 5. 状态类视图仅支持子集

| 视图 | 仅支持字段 |
|------|-----------|
| `global_status` | `Threads_connected`、`Uptime` |
| `session_status` | `Threads_connected`、`Uptime` |

## 6. 继承系统视图分类清单（表 5-1 摘要）

| 类别 | 代表视图 |
|------|----------|
| database links | `gs_db_links` |
| 分区表统计 | `gs_stat_all_partitions`、`gs_stat_xact_all_partitions`、`gs_statio_all_partitions` |
| 审计（数据为空） | `gs_auditing`、`gs_auditing_access`、`gs_auditing_privilege` |
| 用户和权限管理 | `gs_db_privileges`、`gs_labels`、`pg_rlspolicies`、`pg_roles`、`pg_seclabels`、`pg_shadow`、`pg_user`、`pg_user_mappings` |
| 动态脱敏（数据为空） | `gs_masking` |
| 透明加密 | `pg_tde_info` |
| 通信 | `gs_comm_listen_address_ext_info`、`gs_get_listen_address_ext_info`、`pg_comm_delay`、`pg_comm_recv_stream`、`pg_comm_send_stream`、`pg_comm_status`、`pg_get_invalid_backends` |
| 段页式存储 | `gs_seg_datafile_layout`、`gs_seg_datafiles`、`gs_seg_extents`、`gs_seg_segments`、`gs_seg_segment_layout`、`gs_seg_spc_segments`、`gs_seg_spc_extents`、`gs_seg_spc_remain_extents`、`gs_seg_spc_remain_segments` |
| SPM 计划管理 | `gs_spm_sql_baseline`、`gs_spm_sql_param`、`gs_spm_sql_evolution`、`gs_spm_sys_baseline` |
| 负载管理 | `gs_wlm_cgroup_info`、`gs_wlm_plan_operator_history`、`gs_wlm_rebuild_user_resource_pool`、`gs_wlm_user_info` |
| 多租户 | `mtd_user` |
| 会话/内存/统计 | `gs_session_*`、`gs_thread_memory_context`、`gs_total_memory_detail`、`gs_sql_count`、`pg_stat_*`、`pg_statio_*` |
| 锁/事务/复制 | `pg_locks`、`pg_running_xacts`、`pg_prepared_xacts`、`pg_replication_slots`、`pg_replication_origin_status` |
| 设置/环境 | `pg_settings`、`pg_node_env`、`pg_control_group_config`、`pg_available_extensions`、`pg_available_extension_versions` |
| 其他 | `pg_indexes`、`pg_tables`、`pg_views`、`pg_cursors`、`pg_prepared_statements`、`gs_all_prepared_statements`、`pg_timezone_*`、`pg_ext_stats`、`pg_stats`、`pg_group`、`pg_gtt_*`、`pg_os_threads`、`pg_session_iostat`、`pg_thread_wait_status`、`pg_total_user_resource_info*`、`pg_variable_info`、`gs_*` 系列（file_stat/instance_time/os_run_info/redo_stat/comm_proxy_thread_status/glc/gsc/lsc memory 等） |

## 7. information_schema 视图置 NULL/不予显示汇总

> 详细逐视图字段见 `schema-summary.md`。此处只做高覆盖类别汇总。

| 高覆盖类别 | 涉及视图 | 典型置 NULL 字段 |
|-----------|----------|------------------|
| 时间/创建修改 | events、routines、triggers、proc | CREATED、LAST_ALTERED、MODIFIED |
| SQL_MODE/DEFINER | events、routines、triggers、views、proc | SQL_MODE、DEFINER、SECURITY_TYPE |
| 字符集/排序规则 | events、routines、triggers、proc、views | CHARACTER_SET_CLIENT、COLLATION_CONNECTION、db_collation、collation_connection |
| 文件/插件 | files、plugins | files 大量字段；plugins 的 PLUGIN_TYPE/PLUGIN_LIBRARY |
| 进程/追踪 | processlist、optimizer_trace | COMMAND、STATE、QUERY、TRACE |
| 分区/统计 | partitions、statistics、tables | PARTITION_EXPRESSION、PACKED、COMMENT、VERSION、ROW_FORMAT、MAX_DATA_LENGTH、CHECK_TIME、CHECKSUM |
| 未实现 | profiling | 全部 NULL |

## 8. 查询系统视图的注意事项

1. **名称用小写**：系统表/系统视图名称须小写（information_schema 除外）。
2. **优先 GS_ 前缀**：在 pg_* 与 gs_* 间优先选 gs_*。
3. **能力不支持致空**：审计/脱敏视图数据为空属正常，非查询错误。
4. **字段缺失非 bug**：标注"暂不支持/置 NULL/不予显示"的字段缺失是已知约束，非数据问题。
5. **m_format_dev_version 影响**：查 character_sets/collations/columns 前确认当前版本（s2 展示范围更广但有副作用）。
6. **统计依赖**：查 partitions/statistics/tables 建议先 `ANALYZE` 再看。
7. **权限可见性**：user_privileges/procs_priv/proc/func 等仅显示有访问权限的记录。
8. **状态类仅子集**：global_status/session_status 仅 Threads_connected、Uptime，其他指标需找替代数据源。

# 交付B（第5~7章）：支持性与约束索引（引用式）

> 说明：只抽取“支持性/约束/差异/暂不支持点”，并给出引用定位；不复述大段正文与表定义细节。
>
> 引用格式建议：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》<章节号> <条目名>，p<起>-p<止>`

## 第 5 章：系统表和系统视图

### 5.0 名称大小写约束（系统表/系统视图）

- **约束**：查询系统表与系统视图时，需要使用**小写**的系统表/系统视图名称。
- **例外**：`information_schema` 中的系统表与系统视图除外。
- **引用**：`《…》5 系统表和系统视图，p599`

### 5.1 系统表

- **支持性**：M-Compatibility 继承 GaussDB 原有系统表。
- **定位说明**：具体定义与信息需参考《开发指南》中的“系统表和系统视图 > 系统表”章节（本 PDF 在此处不展开）。
- **引用**：`《…》5.1 系统表，p599`

### 5.2 系统视图（继承范围 + 数据为空限制）

- **支持性**：M-Compatibility 继承 GaussDB 的**部分**系统视图（清单见表 5-1）。
- **限制**：
  - 当前 M-Compatibility 模式数据库**不支持审计能力**：`gs_auditing`、`gs_auditing_access`、`gs_auditing_privilege` 视图数据为空。
  - 当前 M-Compatibility 模式数据库**不支持脱敏能力**：`gs_masking` 视图数据为空。
- **定位说明**：表 5-1 给出继承视图清单；视图定义与信息需参考《开发指南》“系统表和系统视图”章节。
- **引用**：`《…》5.2 系统视图，p599`；`《…》表 5-1，p599-p603`

#### 表 5-1（继承视图清单，按文档列示顺序）

> 仅做对象名索引，不解释字段与语义。

- **database links**：`gs_db_links`
- **分区表**：`gs_stat_all_partitions`、`gs_stat_xact_all_partitions`、`gs_statio_all_partitions`
- **审计**：`gs_auditing`、`gs_auditing_access`、`gs_auditing_privilege`
- **用户和权限管理**：`gs_db_privileges`、`gs_labels`、`pg_rlspolicies`、`pg_roles`、`pg_seclabels`、`pg_shadow`、`pg_user`、`pg_user_mappings`
- **动态脱敏**：`gs_masking`
- **透明加密**：`pg_tde_info`
- **通信**：`gs_comm_listen_address_ext_info`、`gs_get_listen_address_ext_info`、`pg_comm_delay`、`pg_comm_recv_stream`、`pg_comm_send_stream`、`pg_comm_status`、`pg_get_invalid_backends`
- **段页式存储**：`gs_seg_datafile_layout`、`gs_seg_datafiles`、`gs_seg_extents`、`gs_seg_segments`、`gs_seg_segment_layout`、`gs_seg_spc_segments`、`gs_seg_spc_extents`、`gs_seg_spc_remain_extents`、`gs_seg_spc_remain_segments`
- **SPM计划管理**：`gs_spm_sql_baseline`、`gs_spm_sql_param`、`gs_spm_sql_evolution`、`gs_spm_sys_baseline`
- **负载管理**：`gs_wlm_cgroup_info`、`gs_wlm_plan_operator_history`、`gs_wlm_rebuild_user_resource_pool`、`gs_wlm_user_info`
- **多租户**：`mtd_user`
- **其他系统视图**（文档在该类别下给出的清单）：
  - `gs_all_control_group_info`
  - `gs_all_prepared_statements`
  - `gs_comm_proxy_thread_status`
  - `gs_file_stat`
  - `gs_get_control_group_info`
  - `gs_glc_memory_detail`
  - `gs_gsc_memory_detail`
  - `gs_instance_time`
  - `gs_lsc_memory_detail`
  - `gs_my_plan_trace`
  - `gs_os_run_info`
  - `gs_redo_stat`
  - `gs_session_all_settings`
  - `gs_session_memory`
  - `gs_session_memory_context`
  - `gs_session_memory_detail`
  - `gs_session_stat`
  - `gs_session_time`
  - `gs_sql_count`
  - `gs_stat_session_cu`
  - `gs_thread_memory_context`
  - `gs_total_memory_detail`
  - `gs_total_nodegroup_memory_detail`
  - `pg_available_extension_versions`
  - `pg_available_extensions`
  - `pg_control_group_config`
  - `pg_cursors`
  - `pg_ext_stats`
  - `pg_get_senders_catchup_time`
  - `pg_group`
  - `pg_gtt_attached_pids`
  - `pg_gtt_relstats`
  - `pg_gtt_stats`
  - `pg_indexes`
  - `pg_locks`
  - `pg_node_env`
  - `pg_os_threads`
  - `pg_prepared_statements`
  - `pg_prepared_xacts`
  - `pg_replication_origin_status`
  - `pg_replication_slots`
  - `pg_running_xacts`
  - `pg_session_iostat`
  - `pg_settings`
  - `pg_stat_activity`
  - `pg_stat_activity_ng`
  - `pg_stat_all_indexes`
  - `pg_stat_all_tables`
  - `pg_stat_bad_block`
  - `pg_stat_bgwriter`
  - `pg_stat_database`
  - `pg_stat_database_conflicts`
  - `pg_stat_replication`
  - `pg_stat_sys_indexes`
  - `pg_stat_sys_tables`
  - `pg_stat_user_functions`
  - `pg_stat_user_indexes`
  - `pg_stat_user_tables`
  - `pg_stat_xact_all_tables`
  - `pg_stat_xact_sys_tables`
  - `pg_stat_xact_user_functions`
  - `pg_stat_xact_user_tables`
  - `pg_statio_all_indexes`
  - `pg_statio_all_sequences`
  - `pg_statio_all_tables`
  - `pg_statio_sys_indexes`
  - `pg_statio_sys_sequences`
  - `pg_statio_sys_tables`
  - `pg_statio_user_indexes`
  - `pg_statio_user_sequences`
  - `pg_statio_user_tables`
  - `pg_stats`
  - `pg_tables`
  - `pg_thread_wait_status`
  - `pg_timezone_abbrevs`
  - `pg_timezone_names`
  - `pg_total_memory_detail`
  - `pg_total_user_resource_info`
  - `pg_total_user_resource_info_oid`
  - `pg_variable_info`
  - `pg_views`
  - `gs_global_archive_status`
  - `gs_workload_rule_stat`

### 5.3 系统视图别名（GS_ 前缀建议优先使用）

- **行为**：对部分系统视图在继承的同时，在对应系统视图下建立以 **`GS_` 前缀** 的别名（映射见表 5-2）。
- **兼容性建议**：为保证兼容性，请优先使用 **`GS_` 前缀的更名视图**。
- **引用**：`《…》5 系统表和系统视图（表 5-2 说明段），p603-p605`

> 表 5-2 的映射清单较长，建议在实现阶段将“pg_* → gs_*”映射完整录入索引表，用于 L3 精准定位与名称纠错。

## 第 6 章：Schema

> 第 6 章对象级约束单独汇总在 `constraints-ch6-schema.md`。

## 第 7 章：存储过程

- **支持性结论**：当前版本不支持，后续支持。
- **引用**：`《…》7 存储过程，p651`


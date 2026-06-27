# MySQL 8.0 → 8.4 Changelog → 测试重点映射

> 来源：官方 MySQL 8.4 Reference Manual §1.4 "What Is New in MySQL 8.4 since MySQL 8.0"
> （`D:\Jack.Xiao\dbtools\docs\mysql-8.4-doc-en.a4.md` 第 1960 页起）+ §1.5 变量增废（第 2883 页起）。
> 覆盖区间：MySQL 8.0.x 全系列引入的特性，以及 8.4.0 LTS 相对 8.0 的增量/废弃/移除。
> 形态：`特性 | 变更类型 | 关联域 | 测试重点`。
> 变更类型：➕新增 / 🔄行为变更 / ⚠️废弃 / 🚫移除。

---

## 1. 新增特性（➕）—— 首测重点

### 1.1 8.0 系列引入的 SQL/优化器特性（相对 5.7 的增量，8.4 继承）

| 特性 | 变更类型 | 关联域 | 测试重点 |
|------|---------|--------|---------|
| **窗口函数**（`OVER()`/`PARTITION BY`/`ORDER BY`/帧 `ROWS BETWEEN`） | ➕ | `query-optimization.md` | 聚合 vs 窗口语义等价类；帧边界（UNBOUNDED/CURRENT ROW/n PRECEDING）；与 GROUP BY 结果对照 |
| **CTE**（`WITH` 递归/非递归） | ➕ | `query-optimization.md` | 递归 CTE 终止条件；自连接等价；CTE 物化 vs 内联展开结果一致性 |
| **降序索引**（`INDEX(... DESC)`，真正倒序存储） | ➕ | `indexing.md` | ASC/DESC 索引正反扫描等价；与 ORDER BY ... DESC 联动；最左前缀方向 |
| **不可见索引**（`INVISIBLE`/`VISIBLE`） | ➕ | `indexing.md` | 优化器忽略不可见索引；切换可见性后计划变化；与 force/ignore index 交互 |
| **函数索引**（`INDEX ((expr))`，8.0.13+） | ➕ | `indexing.md` | 函数表达式查询命中索引；与生成列索引行为对照；NULL/类型边界 |
| **直方图统计**（`ANALYZE TABLE ... UPDATE HISTOGRAM`） | ➕ | `query-optimization.md` | 等值/范围谓词基数估算；直方图 vs 索引统计；删除/重建 |
| **哈希连接**（8.0.18+，无索引等值连接） | ➕ | `query-optimization.md` | NLJ vs hash join 结果等价；内存溢出走磁盘；与 NO_BNL/BNL hint 交互 |
| **索引 skip scan**（8.0.13+，多列索引首列无约束） | ➕ | `indexing.md` | 多列索引首列无过滤仍可用；与 ref/range 计划对照；等价 oracle |
| **LATERAL 派生表**（8.0.14+，`JOIN ... LATERAL`） | ➕ | `query-optimization.md` | 相关子查询改写为 LATERAL 等价；与标量子查询对照 |
| **原子 DDL**（DDL 单次原子提交，无中间态） | ➕ | `ddl-dml-concurrency.md` | DDL 崩溃后无残留临时表；BINLOG 与 InnoDB 一致；表名冲突回滚 |
| **事务数据字典**（InnoDB 存储 `.ibd`，去 `.frm`） | ➕ | `storage-engine.md` | 升级迁移；DD 缓存行为；`information_schema` 视图重定向 |
| **角色**（`CREATE ROLE`/`GRANT role`/`SET ROLE`/`CURRENT_ROLE()`） | ➕ | `privilege-role`(因子) | 角色激活/去激活权限生效；mandatory roles；角色图环路 |
| **CHECK 约束**（8.0.16+，`CHECK (expr)`） | ➕ | `data-integrity.md` | INSERT/UPDATE 校验；表达式求值 NULL 语义；与触发器校验对照 |
| **`JSON_TABLE`**（JSON → 行列展开） | ➕ | `json.md` | 嵌套路径/默认值/错误处理；与 `JSON_EXTRACT` 等价；NESTED 路径 |
| **INSTANT ADD COLUMN**（8.0.12+，元数据级加列） | ➕ | `ddl-dml-concurrency.md` | ADD COLUMN 瞬时完成；物理行无变更；DROP/RENAME 仍非 INSTANT |
| **`INTERSECT` / `EXCEPT`**（8.0.31+） | ➕ | `query-optimization.md` | 与 `IN`/`NOT IN`/`INNER JOIN` 等价变形；NULL 去重语义；列数/类型对齐 |
| **MULTI_VALUE 索引**（JSON 数组索引，`CAST(... AS UNSIGNED ARRAY)`） | ➕ | `indexing.md`/`json.md` | `MEMBER OF` 命中索引；JSON 数组包含查询；与无索引全表扫描对照 |

### 1.2 8.4 新增特性（相对 8.0 的增量）

| 特性 | 变更类型 | 关联域 | 测试重点 |
|------|---------|--------|---------|
| **`EXPLAIN FORMAT=JSON INTO @var`**（捕获执行计划到变量） | ➕ | `query-optimization.md` | INTO 仅配 FORMAT=JSON 否则语法错；不可与 ANALYZE/FOR CONNECTION 同用；JSON 提取校验 |
| **`EXPLAIN FOR SCHEMA`/`FOR DATABASE`**（指定 schema 执行计划） | ➕ | `query-optimization.md` | 跨 schema 名解析；与 `USE` 库对照；不可与 FOR CONNECTION 同用 |
| **`explain_json_format_version`**（v1 线性 vs v2 access-path 格式） | ➕ | `query-optimization.md` | 两种格式输出差异；v2 面向未来优化器；默认 v1 |
| **直方图 AUTO UPDATE**（`ANALYZE TABLE ... AUTO UPDATE`/`MANUAL_UPDATE`） | ➕ | `query-optimization.md` | 自动随 ANALYZE/InnoDB 持久统计重算更新；桶数保持；默认 MANUAL |
| **`hash_set_operations` 优化器开关**（EXCEPT/INTERSECT 哈希优化，8.2+ 入 8.4） | ➕ | `query-optimization.md` | 开关 on/off 结果等价；`set_operations_buffer_size` 内存调优；大数据集性能 |
| **tagged GTID**（`UUID:TAG:NUMBER`，`SET gtid_next=AUTOMATIC:TAG`） | ➕ | `binlog-replication.md` | TAG ≤8 字符；`TRANSACTION_GTID_TAG` 权限；与 `GTID_SUBSET/SUBTRACT` 兼容；旧 UUID:NUMBER 不变 |
| **并行 DDL 相关变量**（`innodb_parallel_read_threads` 等） | ➕ | `storage-engine.md`/`ddl-dml-concurrency.md` | 并行建索引/读聚簇索引结果等价；线程数调优；与单线程结果对照 |
| **`FLUSH_PRIVILEGES` 权限**（独立于 RELOAD） | ➕ | `privilege-role`(因子) | 仅授权 FLUSH PRIVILEGES；RELOAD 仍向后兼容；升级自动授予 |
| **`OPTIMIZE_LOCAL_TABLE` 权限**（OPTIMIZE LOCAL/NO_WRITE_TO_BINLOG） | ➕ | `privilege-role`(因子) | 权限缺失报错；升级从 SYSTEM_USER 自动授予 |
| **`SET_ANY_DEFINER` / `ALLOW_NONEXISTENT_DEFINER` 权限**（替代 SET_USER_ID） | ➕ | `privilege-role`(因子) | definer 对象创建；孤儿对象保护；与旧 SET_USER_ID 迁移 |
| **WebAuthn/FIDO2 认证**（替代 authentication_fido） | ➕ | (security 待建) | 安全密钥注册/认证；仅 Enterprise Edition 服务端插件 |
| **`tls-certificates-enforced-validation`**（启动/重载强制证书校验） | ➕ | (security 待建) | 无效证书启动失败；ALTER INSTANCE RELOAD TLS 拦截 |
| **`SHOW PARSE_TREE`**（仅 debug 构建输出 SELECT 解析树 JSON） | ➕ | `query-optimization.md` | 仅 -DWITH_SHOW_PARSE_TREE 构建；非生产；SELECT 语法覆盖 |
| **`--output-as-version` mysqldump**（复制术语向后兼容） | ➕ | `binlog-replication.md` | SERVER/BEFORE_8_2_0/BEFORE_8_0_23 取值；旧版术语输出 |

### 1.3 优化器变更（➕，影响查询等价 oracle）

| 特性 | 测试重点 |
|------|---------|
| 标量相关子查询→派生表转换（8.4 解除"内操作数须简单列"限制，`subquery_to_derived`） | 内列可入确定性表达式；InnoDB 默认禁用转换；转换前后结果等价；GROUP BY 函数依赖误报 ERROR 1055 |
| hash_set_operations（EXCEPT/INTERSECT） | 哈希优化 vs 临时表实现结果等价 |
| 直方图 AUTO UPDATE | 自动重算不改变桶数；基数估算稳定性 |

---

## 2. 行为变更 / 废弃 / 移除（🔄 ⚠️ 🚫）—— 回归重点

| 变更 | 变更类型 | 关联域 | 回归重点 |
|------|---------|--------|---------|
| **`utf8`(utf8mb3, 3 字节) 弃用 → `utf8mb4`** | ⚠️ | `charset-collation.md` | 新建用 utf8mb4；emoji/4 字节字符插入；升维 `utf8`→`utf8mb4`；collation `_0900` 系列 |
| **`ZEROFILL` / 整数显示宽度弃用**（`INT(11)` 显示宽度无意义） | ⚠️ | `datatypes.md` | `SHOW CREATE TABLE` 不再输出宽度；ZEROFILL 警告；应用依赖宽度回归 |
| **`MASTER`/`SLAVE` 术语 → `SOURCE`/`REPLICA`**（8.0.26 起，8.4 移除旧语句） | 🚫 | `binlog-replication.md` | `CHANGE MASTER TO`/`START SLAVE`/`SHOW SLAVE STATUS` 等全部语法错；`DISABLE ON SLAVE` 弃用→`DISABLE ON REPLICA`；`SLAVESIDE_DISABLED`→`REPLICA_SIDE_DISABLED` |
| **`SET PASSWORD ... = '...'` 弃用** | ⚠️ | `privilege-role`(因子) | 改用 `ALTER USER ... IDENTIFIED BY`；旧语句警告 |
| **`SUPER` 静态权限弃用 → 动态权限**（`BINLOG_ADMIN`/`REPLICATION_SLAVE_ADMIN` 等） | ⚠️ | `privilege-role`(因子) | SUPER 仍可用但警告；动态权限粒度校验；`SHOW PRIVILEGES` 列表 |
| **`explicit_defaults_for_timestamp` 默认 ON**（8.0.24+，8.4 沿用） | 🔄 | `datatypes.md` | TIMESTAMP 不再隐式 DEFAULT 0/NOT NULL；`NULL` 插入语义；旧应用依赖隐式默认回归 |
| **`query_cache` 移除**（8.0 起） | 🚫 | `query-optimization.md` | `query_cache_size`/`query_cache_type` 不存在；SQL_NO_CACHE 警告；结果一致性不再依赖缓存 |
| **`mysql_native_password` 默认禁用**（8.4.0） | 🔄 | (security 待建) | 需 `--mysql-native-password=ON` 启用；旧客户端连接失败；`caching_sha2_password` 默认 |
| **`default_authentication_plugin` 移除 → `authentication_policy`** | 🚫 | (security 待建) | `authentication_policy` 语法变更；升级账号密码插件校验 |
| **`--ssl`/`--admin-ssl`/`have_ssl`/`have_openssl` 移除** | 🚫 | (security 待建) | 改用 `--tls-version`/`--admin-tls-version`；旧启动参数报错 |
| **弱密码套件禁止**（须 TLSv1.2+/PFS/SHA2/AES-GCM） | 🔄 | (security 待建) | `ssl_cipher`/`tls_ciphersuites` 取值受限；libmysqlclient 仍兼容旧套件 |
| **`expire_logs_days` 移除 → `binlog_expire_logs_seconds`** | 🚫 | `binlog-replication.md` | 旧变量运行时/get/set 报错；秒级粒度 |
| **`FLUSH HOSTS` 移除** | 🚫 | (server 待建) | 改 `TRUNCATE performance_schema.host_cache`/`mysqladmin flush-hosts` |
| **非标准外键（非唯一/部分键作 FK）弃用，`restrict_fk_on_non_standard_key=ON` 默认** | ⚠️ | `data-integrity.md` | CREATE/ALTER 报 `ER_WARN_DEPRECATED_NON_STANDARD_KEY`；关闭后仅警告；升级兼容 |
| **`AUTO_INCREMENT` 与 FLOAT/DOUBLE 移除支持** | 🚫 | `datatypes.md` | `FLOAT ... AUTO_INCREMENT` 报 `ER_WRONG_FIELD_SPEC`；升级前须清理 |
| **`$` 开头非引号标识符受限**（含多个 `$` 报语法错） | 🔄 | `datatypes.md`(命名) | 仅单 `$` 前缀允许；多 `$` 报错；迁移 |
| **分区键含索引前缀不再允许** | 🚫 | (partitioning 待建) | CREATE/ALTER 分区表键列含前缀报错；8.0 仅警告 |
| **`DROP/ALTER TABLESPACE ... ENGINE` 移除**（两类例外除外） | 🚫 | `storage-engine.md` | ENGINE 子句报错；NDB ADD DATAFILE/UNDO SET ACTIVE 例外 |
| **`INFORMATION_SCHEMA.TABLESPACES` 移除** | 🚫 | `storage-engine.md` | 改查 `INNODB_TABLESPACES`/`INNODB_DATAFILES`/`FILES` |
| **`LOW_PRIORITY` with `LOCK TABLES ... WRITE` 移除** | 🚫 | `ddl-dml-concurrency.md` | 含 LOW_PRIORITY 报语法错（自 5.5 起无效） |
| **`--character-set-client-handshake` 弃用** | ⚠️ | `charset-collation.md` | 升级旧版兼容用；未来移除；迁移 |
| **数据库授权通配符 `%`/`_` 弃用**（8.2 起，`partial_revokes=ON` 时按字面） | ⚠️ | `privilege-role`(因子) | 通配符匹配 vs 字面；`%` 作 localhost 同义词弃用 |
| **`group_replication_ip_whitelist` 移除 → `ip_allowlist`** | 🚫 | `binlog-replication.md` | 旧变量语法错 |
| **`SET_USER_ID` 权限移除 → `SET_ANY_DEFINER`+`ALLOW_NONEXISTENT_DEFINER`** | 🚫 | `privilege-role`(因子) | GRANT 含 SET_USER_ID 报语法错 |
| **`mysql_upgrade`/`mysqlpump`/`mysql_ssl_rsa_setup` 工具移除** | 🚫 | (tooling 待建) | 升级由 server `--upgrade` 完成；改用 mysqldump/MySQL Shell |

### 2.1 InnoDB 默认值变更（🔄，8.4 vs 8.0）

| 变量 | 8.4 新默认 | 8.0 旧默认 | 关联域 | 测试重点 |
|------|-----------|-----------|--------|---------|
| `innodb_buffer_pool_instances` | 1（≤1GiB 时）/ 否则 CPU 算法 | 8（或大小算） | `storage-engine.md` | 缓冲池实例数行为；并发 |
| `innodb_adaptive_hash_index` | OFF | ON | `indexing.md` | AHI 关闭后点查性能；等价性不变 |
| `innodb_doublewrite_files` | `buffer_pool_instances*2` | 2 | `crash-recovery.md` | doublewrite 文件化；崩溃恢复一致性 |
| `innodb_doublewrite_pages` | `innodb_write_io_threads`（默认 6） | 4 | `crash-recovery.md` | 写入批次；性能 |
| `innodb_flush_method` | O_DIRECT（支持时） | fsync | `storage-engine.md` | direct IO vs fsync；双写缓冲交互 |
| `innodb_io_capacity` / `io_capacity_max` | 10000 / 2×（min 2000） | 200 / 2000 | `storage-engine.md` | 后台刷盘速率；性能 |
| `innodb_log_buffer_size` | 64MiB | 16MiB | `crash-recovery.md` | redo 缓冲；大事务 |
| `innodb_redo_log_capacity` | CPU 算法（专用 server） | 内存算 | `crash-recovery.md` | redo 容量自动；`Innodb_redo_log_capacity_resized` |
| `innodb_parallel_read_threads` | `logical_processors/8`（min 4） | 4 | `storage-engine.md` | 并行读；结果等价 |
| `tempTable_max_ram` / `max_mmap` / `use_mmap` | 3% 总内存（1–4GiB）/ 0(OFF) / ON | 1GiB / 1GiB / ON | `storage-engine.md` | 临时表溢出 mmap；内存阈值 |

---

## 3. 引擎 / 复制（➕ 🔄）

| 特性 | 变更类型 | 关联域 | 测试重点 |
|------|---------|--------|---------|
| **8.0 InnoDB 改进**（原子 DDL/事务 DD/INSTANT ADD/并行读等，见 §1.1） | ➕ | `storage-engine.md`/`ddl-dml-concurrency.md` | 见 §1.1 各行 |
| **8.4 redo log 重构**（`innodb_redo_log_capacity` 单变量，32 文件动态容量） | 🔄 | `crash-recovery.md` | 容量调整动态；`innodb_log_file_size`/`innodb_log_files_in_group` 弃用；崩溃恢复一致性 |
| **8.4 doublewrite 文件化**（变量化 `innodb_doublewrite_files/pages`） | 🔄 | `crash-recovery.md` | 文件数随实例；部分页写入保护；崩溃恢复 oracle |
| **8.0 半同步复制**（`rpl_semi_sync_*` 插件） | ➕ | `binlog-replication.md` | 主从 ACK 超时降级；与异步一致性对照；插件安装 |
| **8.4 MGR 调整**（`group_replication_consistency` 默认 `BEFORE_ON_PRIMARY_FAILOVER`；`exit_state_action` 默认 `OFFLINE_MODE`；版本兼容内 8.4 系列降级） | 🔄 | `binlog-replication.md` | 故障转移后强一致；exit 行为 OFFLINE_MODE vs READ_ONLY；跨小版本成员加入 |
| **8.4 MGR 抢占式 GC**（`group_replication_preemptive_garbage_collection`，single-primary） | ➕ | `binlog-replication.md` | 单主模式写集早释放；行阈值默认 10 万；不可切主备模式 |
| **8.4 MGR `set_as_primary` 等 DDL/DCL 完成**（扩展等待语句清单） | 🔄 | `binlog-replication.md` | 选新主前 DDL 完成；语句清单覆盖；并发 DDL |
| **8.4 MGR 恢复元数据共享**（不再写 view_change 事件到 binlog；`group_replication_view_change_uuid` 弃用） | ⚠️ | `binlog-replication.md` | 全员 ≥8.3 时压缩元数据共享；GTID 不再分配给 view change；变量弃用 |
| **8.4 binlog 调整**（writeset 依赖跟踪仅 ROW 生效，MIXED 不再支持；`binlog_transaction_dependency_tracking` 移除，内部固定 WRITESET） | 🚫/🔄 | `binlog-replication.md` | `binlog_format=MIXED` + writeset 冲突检测不可用；多线程副本依赖；变量移除 |
| **8.4 relay log 清理恢复**（`--relay-log-recovery=OFF` 默认下移除不完整事务） | 🔄 | `crash-recovery.md` | 崩溃后 relay log sanitize；不完整事务/文件/索引引用清除 |
| **8.4 `SOURCE_RETRY_COUNT` 默认 10**（10 分钟超时） | 🔄 | `binlog-replication.md` | 重连退避；故障转移超时窗口 |
| **8.4 `SQL_AFTER_GTIDS` 兼容多线程 applier** | ➕ | `binlog-replication.md` | MTA + SQL_AFTER_GTIDS 不再降级单线程；追赶 GTID 性能 |
| **8.4 LDAP 认证超时变量**（connect/response 默认 30s） | 🔄 | (security 待建) | LDAP 宕机等待；超时降级 |
| **8.4 Clone 插件松绑版本**（同 major.minor 跨 point 版可克隆） | 🔄 | `storage-engine.md` | 8.4.0↔8.4.14 克隆；版本校验 |
| **8.4 `mysql_upgrade_history` JSON 文件**（替代 `mysql_upgrade_info`） | ➕ | `storage-engine.md` | 升级历史记录；旧文件删除 |

---

## 4. 待提炼（P1）

- §1.5 其余新增/移除变量（`Options and Variables Introduced/Deprecated/Removed in MySQL 8.4`，第 2883 页起）
  逐项映射到对应域因子（如 `authentication_*`、`binlog_*`、`innodb_*`）。
- 8.4 新关键字（`AUTO`/`BERNOULLI`/`GTIDS`/`LOG`/`MANUAL`(R)/`PARALLEL`(R)/`PARSE_TREE`/`QUALIFY`(R)/`S3`/`TABLESAMPLE`(R)）
  → 保留字冲突回归（建表/列名/别名）。
- 8.4 移除关键字（`MASTER_*` 系列）→ 旧复制语句语法错等价类。
- NDB Cluster 8.4 变更（第 3833 页起）暂不纳入（目标 DB 范围不含 NDB）。
- 与 sqlancer 适配交叉点：窗口函数/CTE/INTERSECT-EXCEPT/LATERAL/MULTI_VALUE 索引/CHECK 约束
  需新增生成规则与 oracle 等价校验；`subquery_to_derived` 转换为 NoREC 等价变形点。

---

## 5. 使用方式

- 新特性首测：从 §1 取特性 → 查关联域 → 用该域因子/等价类构造用例。
- 版本回归：从 §2/§2.1 取变更 → 关联域 → 验证 8.0 应用行为是否被 8.4 打破
  （重点：术语移除、utf8mb4、ZEROFILL、timestamp 默认、非标准 FK、AUTO_INCREMENT 浮点）。
- 引擎/复制回归：从 §3 取变更 → `crash-recovery.md`/`binlog-replication.md` →
  崩溃恢复一致性 oracle、MGR 故障转移、binlog writeset/MIXED 限制。
- 生成器扩展：sqlancer 适配 MySQL 8.4 时，§1.1/§1.2 特性需新增生成规则与 oracle 等价校验。

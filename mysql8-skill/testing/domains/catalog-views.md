# 系统目录与系统视图（System Catalogs & Views）

> 官方章节：Ch 28 INFORMATION_SCHEMA Tables（PDF 第 4621 行起）、Ch 29 MySQL Performance Schema（第 4735 行起）、
> §16.5 INFORMATION_SCHEMA and Data Dictionary Integration（PDF 2946）、§28.8 Extensions to SHOW Statements（PDF 4731）。
> 命令：通过 SELECT 查询 `INFORMATION_SCHEMA.TABLES` / `.COLUMNS` / `.SCHEMATA` /
> `.STATISTICS` / `.KEY_COLUMN_USAGE` / `.CHECK_CONSTRAINTS` / `.PARTITIONS` /
> `.PROCESSLIST` / `.INNODB_*` 等；`performance_schema.events_*` / `.setup_*` / `.summary_*`；
> 以及 `SHOW TABLES` / `SHOW COLUMNS` / `SHOW INDEX` / `SHOW DATABASES` 等价输出。

> **风险评分**：变更率 2/5 × 缺陷密度 2/5 = 4/25（低，但 8.0 数据字典事务化与 8.4 调整需首测）

## 1. 特性语义

MySQL 系统目录由三类只读视图提供，是 sqlancer 生成器构造等价变形与采样对象元信息的重要数据源；catalog 返回错误或 SHOW↔I_S 语义偏差是假阳性潜在来源。

- **INFORMATION_SCHEMA（I_S）**（§28.1，PDF 4622）：
  - 一个数据库 `information_schema`，内含只读表——实为视图而非基表，无对应文件、不可设触发器、不可 INSERT/UPDATE/DELETE。
  - 字符列多为 `VARCHAR(N) CHARACTER SET utf8mb3`（N≥64），使用 `utf8mb3_general_ci` 做搜索/排序；文件系统大小写敏感性可能影响字符串列搜索（§12.8.7）。
  - **SHOW 等价性**（§28.8，PDF 4731）：`SHOW DATABASES`≈`SCHEMATA`、`SHOW TABLES`≈`TABLES`、`SHOW COLUMNS`≈`COLUMNS`、`SHOW INDEX`≈`STATISTICS`；多数 SHOW 支持 `WHERE` 子句（按输出列名求值）。
  - **核心表**：`TABLES`（`TABLE_NAME`/`TABLE_SCHEMA`/`TABLE_TYPE`/`ENGINE`/`TABLE_ROWS` 估算/`DATA_LENGTH`）、`COLUMNS`（`COLUMN_NAME`/`DATA_TYPE`/`COLUMN_KEY`/`IS_NULLABLE`/`EXTRA`）、`SCHEMATA`、`STATISTICS`（索引列 `SEQ_IN_INDEX`/`NON_UNIQUE`/`INDEX_NAME`）、`KEY_COLUMN_USAGE`、`CHECK_CONSTRAINTS`、`TABLE_CONSTRAINTS`、`REFERENTIAL_CONSTRAINTS`、`PARTITIONS`、`VIEWS`、`ROUTINES`、`TRIGGERS`、`PLUGINS`、`ENGINES`、`CHARACTER_SETS`、`COLLATIONS`、`PROCESSLIST`、`COLUMN_STATISTICS`（直方图，视图投射数据字典）。
- **performance_schema（P_S）**（§29，PDF 4735）：
  - 使用 `PERFORMANCE_SCHEMA` 存储引擎 + `performance_schema` 数据库；监控服务器运行时事件（wait/stage/statement/transaction/connection/lock），与 I_S（元数据）定位不同。
  - 内存表，不持久化，重启清空；表内容**不复制、不写 binlog**，本地于实例。
  - 通过 `setup_instruments`/`setup_consumers` 动态配置采集，UPDATE 立即生效；可用 `TRUNCATE` 重置汇总表。
  - 关键表族：`events_waits_*` / `events_stages_*` / `events_statements_*` / `events_transactions_*` / `setup_*` / `summary_*` / `metadata_locks` / `replication_*`。
- **数据字典（8.0+ 事务化）**（§16.5，PDF 2946）：
  - 自 8.0 起，InnoDB 事务化数据字典表存于 `mysql` 系统库；以下 I_S 表实现为**数据字典表上的视图**：`CHARACTER_SETS`/`CHECK_CONSTRAINTS`/`COLLATIONS`/`COLUMNS`/`COLUMN_STATISTICS`/`EVENTS`/`FILES`/`INNODB_COLUMNS`/`INNODB_DATAFILES`/`INNODB_FIELDS`/`INNODB_FOREIGN`/`INNODB_FOREIGN_COLS`/`INNODB_INDEXES`/`INNODB_TABLES`/`INNODB_TABLESPACES`/`INNODB_TABLESPACES_BRIEF`/`INNODB_TABLESTATS`/`KEY_COLUMN_USAGE`/`KEYWORDS`/`PARAMETERS`/`PARTITIONS`/`REFERENTIAL_CONSTRAINTS`/`RESOURCE_GROUPS`/`ROUTINES`/`SCHEMATA`/`STATISTICS`/`ST_GEOMETRY_COLUMNS`/`ST_SPATIAL_REFERENCE_SYSTEMS`/`TABLES`/`TABLE_CONSTRAINTS`/`TRIGGERS`/`VIEWS`/`VIEW_ROUTINE_USAGE`/`VIEW_TABLE_USAGE`。
  - 收益：不再每查询建临时表；目录扫描/文件打开改为数据字典表查找；底层有索引、优化器可构造高效计划；SHOW 等价语句同样受益。
- **可见性与权限**（§28.1 INFORMATION_SCHEMA and Privileges，PDF 4624）：
  - 大多数 I_S 表所有用户可访问，但只能看到对之有恰当权限的对象对应的行；权限不足的敏感列（如 `ROUTINES.ROUTINE_DEFINITION`）显示 NULL。
  - `INNODB_*` 表需 **PROCESS** 权限（§28.1）。
  - SHOW 与 I_S 适用**相同权限**：须对对象有某种权限才能看到其信息。
  - `PROCESSLIST` / `SHOW PROCESSLIST`：有 PROCESS 可见全部线程；否则非匿名用户仅见自身线程（§8.2.2，PDF 5329）。
- **统计缓存**（§16.5，PDF 2946）：`STATISTICS`/`TABLES` 的表统计被缓存，`information_schema_stats_expiry`（默认 86400s/24h）定义过期窗口；过期或无缓存时回存储引擎取；`ANALYZE TABLE` 刷新缓存；设为 0 则每次直查存储引擎（较慢）。
- **一致性语义**：DDL 提交后（事务化数据字典）立即可见于 I_S；`TABLES.TABLE_ROWS`/`DATA_LENGTH` 为**估算值**，受 `information_schema_stats_expiry` 与 `ANALYZE TABLE` 时机影响，非精确 live 行数。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [statement-complexity](../factors/statement-complexity.md)（简单 SELECT / JOIN I_S / 聚合 I_S）
> - [data-volume](../factors/data-volume.md)（对象数：少量表 / 大量分区 / 大量索引）
> - [transaction-state](../factors/transaction-state.md)（catalog 与 DDL 并发读取的事务快照）
> - [privilege-role](../factors/privilege-role.md)（PROCESS / SHOW DATABASES / 普通用户）
> - [schema-evolution](../factors/schema-evolution.md)（DDL 后 catalog 可见性）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)
> （catalog 查询错误多归 **A 预期容忍**——对象不存在 1146/42S02、列不存在 1054/42S22、权限不足 1142/42000 由 sqlancer 容忍集覆盖；连接/资源类归 C 工具层）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| schema 类别 | INFORMATION_SCHEMA / performance_schema / sys / mysql 系统库 | §28、§29 |
| I_S 表类别 | TABLES / COLUMNS / SCHEMATA / STATISTICS / KEY_COLUMN_USAGE / CHECK_CONSTRAINTS / PARTITIONS / INNODB_* / PROCESSLIST / COLUMN_STATISTICS | §28.3、§28.4 |
| 查询复杂度 | 简单 SELECT / JOIN I_S / 聚合 I_S（COUNT/SUM） / I_S JOIN 用户表 | §28、§29.5 |
| 数据规模（对象数） | 少量表 / 大量分区 / 大量索引 / 大量例程 | §28.3.21、§28.3.34 |
| DDL 并发 | 无 DDL / DDL 提交后读 / ALTER 进行中读（见旧/新 schema） | §16.5 |
| 对象可见性 | 自有库 / 跨库同名对象 / 系统对象 / INFORMATION_SCHEMA 自身 | §28.1、§28.8 |
| 权限角色 | 超级用户 / 普通（无 PROCESS） / 有 PROCESS / 有 SHOW DATABASES | §28.1、§8.2.2 |
| 统计新鲜度 | ANALYZE 后 / 过期（information_schema_stats_expiry 内/外） / =0 直查 | §16.5 |
| SHOW 等价性 | SHOW TABLES↔TABLES / SHOW COLUMNS↔COLUMNS / SHOW INDEX↔STATISTICS / SHOW DATABASES↔SCHEMATA | §28.8 |

## 3. 等价类与期望行为

### 3.1 catalog 返回一致性

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| TABLES.TABLE_ROWS vs 实际行数 | EC1 一致 | ANALYZE 后查 TABLE_ROWS | 估算接近实际（非精确） |
| COLUMNS vs schema | EC2 DDL 后立即可见 | CREATE/ALTER TABLE 后查列定义 | 新列立即可见（事务化 DD） |
| STATISTICS vs 实际索引 | EC3 索引元信息准确 | CREATE INDEX 后查 STATISTICS | NON_UNIQUE/INDEX_NAME 反映定义 |
| CHECK_CONSTRAINTS vs 定义 | EC4 约束元信息准确 | ALTER ADD CHECK 后 | CHECK_CLAUSE 一致 |
| PARTITIONS vs 分区定义 | EC5 分区元信息准确 | ADD PARTITION 后 | PARTITION_NAME/PARTITION_METHOD 一致 |

### 3.2 SHOW 与 I_S 等价性

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| SHOW TABLES ≈ TABLES | EC1 等价 | 同库下两种查询行集一致 | 行集/列语义一致 |
| SHOW COLUMNS ≈ COLUMNS | EC2 等价 | 同表两种查询列定义一致 | 字段名/类型/可空/键一致 |
| SHOW INDEX ≈ STATISTICS | EC3 等价 | 同表索引信息一致 | 索引名/列序/唯一性一致 |
| SHOW DATABASES ≈ SCHEMATA | EC6 等价 | 同实例两种查询库名集一致 | 受权限过滤后行集一致 |

### 3.3 performance_schema 事件统计

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| events_statements_summary | EC3 语句统计 | 执行 SQL 后查 summary | 计数非负、单调递增趋势 |
| events_waits_summary | EC3 等待统计 | 触发等待后查 summary | 计数非负 |
| setup_consumers 动态配置 | EC4 即时生效 | UPDATE setup_consumers 启用 | 立即开始采集 |
| TRUNCATE 汇总表 | EC5 可重置 | TRUNCATE summary 表 | 计数归零，不报错 |

### 3.4 catalog 与 DDL 并发 / 跨库 / 权限

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| DDL 提交后读 | EC4 一致 | ALTER 提交后同一事务读 I_S | 见新 schema |
| ALTER 进行中读 | EC5 隔离 | 并发事务在 ALTER 期间读 I_S | 见旧 schema（事务快照隔离，MVCC） |
| 跨库同名对象 | EC6 命名空间解析 | db1.t vs db2.t | TABLE_SCHEMA 正确区分 |
| 普通用户可见性 | EC7 权限可见 | 普通用户查 INNODB_* 或他人 PROCESSLIST | 权限不足错误（A 类，1142/42000，容忍）或仅见自身行 |
| ROUTINE_DEFINITION NULL | EC7 敏感列 | 无权限查他人例程定义 | 列为 NULL（不报错） |

### 3.5 8.4 新视图 / 调整

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 数据字典视图化 I_S 表 | EC8 视图化 | 查 COLUMN_STATISTICS/VIEW_ROUTINE_USAGE | 数据来自 DD 表，查询不崩溃 |
| information_schema_stats_expiry=0 | EC8 直查 | 设 0 后查 TABLE_ROWS | 直查存储引擎（较慢但最新） |

## 4. 边界值

- 对象名长度：64 字节上限（`NAME_LEN`），超长报错（与 PG 的 63 字节截断告警不同）。
- 大量分区：`PARTITIONS` 行数随分区数线性膨胀，JOIN `TABLES` 性能退化；sqlancer 超时风险。
- 大量索引：`STATISTICS` 行数 = 表索引数 × 列数，随索引数增长。
- `information_schema_stats_expiry`：默认 86400s；=0 直查存储引擎；窗口内返回缓存（可能过时）。
- `TABLES.TABLE_ROWS`/`DATA_LENGTH`：在 ANALYZE 前/缓存过期窗口内可为估算或 0/NULL。
- I_S 字符列大小写敏感性受 `lower_case_table_names` 与文件系统影响（§12.8.7）。
- P_S 表为内存表，不持久化，重启清空；`TRUNCATE` 汇总表合法但对历史表（`events_*_history*`）不可 TRUNCATE。
- `INNODB_*` 表需 PROCESS 权限；普通用户查询应返回权限错误或仅可见自身相关行。

## 5. 组合覆盖建议

- **schema 类别 × 查询复杂度 × DDL 并发**（pairwise）：核心矩阵。必测：
  - **DDL 并发读 catalog**（危险组合）：ALTER TABLE 进行中读 `COLUMNS`/`STATISTICS` → 见旧 schema，
    若 NoREC 等价变形在 DDL 窗口内执行，可能误判为结果偏差（假阳性回归点）。
  - **大量分区 I_S 查询**（危险组合）：`PARTITIONS` JOIN `TABLES` 在数千分区下性能退化，
    sqlancer 超时风险（与 `partitioning.md` 联动）。
- **权限角色 × 表类别**：普通用户查 `INNODB_*` → 权限错误（A 类 1142，容忍）；查 `ROUTINES.ROUTINE_DEFINITION` 他人例程 → NULL。
- **统计新鲜度 × TABLE_ROWS 估算**：与 `query-optimization.md` 联动，过时/缓存统计致估算偏差，NoREC 等价变形可能误判。
- **SHOW ↔ I_S 等价性**：sqlancer 若用 SHOW 与 SELECT FROM I_S 构造等价对，须确认权限过滤后行集一致，
  否则权限差异致假阳性。
- sqlancer oracle：从 I_S 取元信息构造等价变形时，应确保 catalog 读取在事务快照内一致，
  避免 DDL 窗口内读取导致 NoREC 假阳性；避免依赖 `TABLE_ROWS` 估算值做精确等价。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | 事务化数据字典（InnoDB），I_S 多表实现为 DD 表视图 | DDL 提交后立即可见；不再每查询建临时表；性能改善 |
| 8.0 | `information_schema_stats_expiry` 引入统计缓存 | 缓存窗口内返回过时值；=0 直查；ANALYZE 刷新 |
| 8.0 | 角色系统影响 I_S 权限视图（`ADMINISTRABLE_ROLE_AUTHORIZATIONS`/`APPLICABLE_ROLES`/`ENABLED_ROLES`/`ROLE_*_GRANTS`） | 角色激活前后可见行集变化 |
| 8.0 | `CHECK_CONSTRAINTS`/`VIEW_ROUTINE_USAGE`/`VIEW_TABLE_USAGE`/`COLUMN_STATISTICS` 等新表 | 首测：查询不崩溃，语义正确 |
| 8.0 | P_S 扩展（statement digests、metadata_locks、replication_* 等） | 查询不崩溃，计数非负 |
| 8.0 | SUPER 弃用 → 动态权限；PROCESS 影响 INNODB_*/PROCESSLIST 可见性 | 普通用户可见性边界 |
| 8.4 | `information_schema_stats_expiry` 仍为会话变量，行为延续 | 会话级独立缓存窗口 |
| 8.4 | P_S 表族延续（telemetry/clone/firewall/keyring/thread pool 等子表） | 查询不崩溃，TRUNCATE 汇总表合法 |
| 8.4 | 部分插件/变量移除（见 §1.5）影响 I_S `PLUGINS`/`ENGINES` 行集 | 移除项不再出现于 PLUGINS |

> 详见 `version-delta/mysql84-changelog.md`。

## 7. 关联命令

- `references/show-statements.md`（SHOW TABLES/COLUMNS/INDEX/DATABASES 等价 I_S，§28.8）
- `references/utility-statements.md`（ANALYZE TABLE 刷新统计缓存；FLUSH PRIVILEGES 等）
- `references/innodb-system-tables.md`（INNODB_* I_S 表与数据字典表映射，§16.5、§28.4）
- `references/ddl-dml.md`、`references/ddl-dml-extended.md`（CREATE/ALTER TABLE/INDEX/CONSTRAINT，更新 TABLES/COLUMNS/STATISTICS/CHECK_CONSTRAINTS）
- `references/ddl-dml.md`（查询 I_S / P_S 的 SELECT 语法）

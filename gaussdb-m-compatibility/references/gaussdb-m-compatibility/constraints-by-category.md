# GaussDB M-Compatibility 按类别约束速查（团队共享版）

> 概述：本文件按 DCL / DDL / DML / 事务会话 / Schema 系统视图 / 存储过程 六类列出关键约束点，从 SKILL.md 速查节扩展而来，不带原始文档页码引用，供团队内快速落类定位。

## 1. DCL（权限/用户/角色）

| 约束点 | 说明 |
|--------|------|
| `WITH GRANT OPTION` 不可赋 PUBLIC | M-Compatibility 特有属性 |
| ANY 权限不可赋/收 PUBLIC | CREATE/ALTER/DROP/SELECT/INSERT/UPDATE/DELETE ANY TABLE/SEQUENCE/INDEX，仅对授权所在库内对象有效，需 `WITH ADMIN OPTION` 才可再授予 |
| `GRANT/REVOKE ON DATABASE` 受 GUC 控制 | `grant_database_nomapping` 未开启时映射为 ON SCHEMA，开启后解耦 |
| 权限项含 GaussDB 扩展 | TRUNCATE/COMMENT/INDEX/VACUUM/ALTER/DROP/TEMPORARY 等，非 MySQL 细分语义 |
| 系统权限不可继承/授 PUBLIC | SYSADMIN 等仅 `GRANT ALL PRIVILEGES` 可授/撤 |
| 角色默认 NOLOGIN | CREATE ROLE 默认无登录权限，需登录用 CREATE USER |
| 密码策略 | ≥8 位且含四类中三类；不支持 MySQL `IDENTIFIED WITH plugin` |
| `SET ROLE` 须带 PASSWORD | 不支持密文密码；INHERITS 角色会自动拥有可 SET ROLE 角色权限 |
| `ansi_quotes` 引号模式 | 查询 m_schema 视图 `user` 列：含 ansi_quotes 用双引号，不含用反引号 |
| 权限可见性 | 用户只能看到自己有访问权限的记录（user_privileges/procs_priv/proc/func 等） |
| 多层成员关系 | 建议 SET ROLE 成为目标角色再 REVOKE，避免误删/未删 |

## 2. DDL（对象定义）

| 约束点 | 说明 |
|--------|------|
| `lower_case_table_names` 大小写开关 | 0=敏感；1=不敏感；影响 information_schema 多字段 |
| `strict_trans_tables` 严格模式 | 二进制/字符类型非法或超范围：含则 error，不含则 warning+截断 |
| information_schema 元数据字段缺失 | 多视图字段置 NULL/不予显示（见 schema-summary） |
| DATABASE 与 SCHEMA 同义 | CREATE/ALTER/DROP DATABASE 实际操作 schema；模式名不能以 pg_/gs_role_ 开头 |
| `ENGINE`/`ROW_FORMAT` 不生效 | 语法不报错但实际不生效；不支持 `WITH(ORIENTATION=column)` 列存 |
| 列级 `REFERENCES` 不生效 | s1+ 仅表级 FOREIGN KEY 生效 |
| `ON UPDATE` now_expr | 仅 TIMESTAMP/DATETIME 列且精度须一致；分区键不支持 |
| 生成列 | 缺省 STORED（s2 缺省 VIRTUAL）；虚拟生成列不支持建索引/被外键引用/作分区键；不可直接写值仅 DEFAULT |
| `AUTO_INCREMENT` 上限 | 2^127-1 |
| CHECK 中 `<>NULL`/`!=NULL` 无效 | 须改 `IS NOT NULL` |
| 索引类型 | 仅 BTREE/UBTREE；不支持 FULLTEXT/SPATIAL/HASH；索引列普通表≤32、GLOBAL≤31 |
| 分区表 | 哈希分区仅单列分区键；分区数上限 1048575；不支持 BLOB/TEXT/BIT 作分区键；二级分区组合仅 4 种 |
| `CASCADE`/`RESTRICT` | s1+ 仅语法支持不生效（ALTER TABLE/DROP TABLE/DROP VIEW/TRUNCATE） |
| 分区操作致全局索引失效 | 需 `UPDATE GLOBAL INDEX` 或 `enable_gpi_auto_update=on` |
| `ALTER SEQUENCE` | 仅支持 MAXVALUE/CACHE/OWNED BY/OWNER TO；不可在事务/函数/存储过程中用；修改后清空所有会话 cache |
| `DROP COLUMN` 非物理删除 | 需 VACUUM 回收 |
| `CREATE/DROP FUNCTION` 标注内部使用 | 用户层不可用 |
| `CREATE/ALTER/DROP EXTENSION` 用户不可用 | 需 `support_extended_features`/`enable_extension` |
| `COMMENT` PG 风格 | `COMMENT ON ... IS 'text'`，与 MySQL 内联 COMMENT 不兼容；注释无安全机制任何用户可查 |
| `ANALYZE` | 非临时表不能在匿名块/事务块/函数/存储过程内执行；仅行存表 |
| `VACUUM` | 不能在事务块内；VACUUM FULL 重建表加排他锁；DELETE 后需 1000 个非 SELECT 事务或等 1s 再 VACUUM FULL 才回收 |

## 3. DML（查询与变更）

| 约束点 | 说明 |
|--------|------|
| 隐式转换差异 | `enable_precision_decimal` 未开启时 BINARY/VARCHAR/TIME 等在 query 中不允许函数/操作符计算 |
| `BETWEEN` 限制 | 复杂类型场景可能与 `a >= x AND a <= y` 不等；`x`/`y` 不允许表达式 |
| 行表达式操作符 | 支持 `= <> < <= > >=`，不支持 `<=>` |
| 多表 DELETE/UPDATE 视图 | 暂不支持对视图进行 |
| STREAM 子查询 | DELETE 不支持删行同时 UPDATE；UPDATE 不支持并发更新同一行 |
| `IGNORE` | 升级观察期不支持；将部分 ERROR 降级为 WARNING（NOT NULL/唯一键/分区/子查询多行/宽松 sql_mode） |
| `ON DUPLICATE KEY UPDATE` | `VALUES(col)` 仅在该子句内用；多列引用前字段需 s2；不支持子查询表达式 |
| 视图更新约束 | 仅直接引用基表用户列可更新；禁 DISTINCT/GROUP BY/HAVING/LIMIT/OFFSET/UNION/EXCEPT/聚集/窗口/集合返回函数 |
| `SELECT` 别名引用 | 只能同层引用 targetlist 别名、后引用前、不含 volatile/window；不支持 JOIN ON 引用别名 |
| `UNION ALL` 保序 | 受 `enable_union_all_order` 控制 |
| `EXCEPT` | PG 语法，MySQL 原生无；不可指定 FOR UPDATE/FOR SHARE |
| `ONLY_FULL_GROUP_BY` | LEFT JOIN 可不含右表列、RIGHT JOIN 可不含左表列、INNER/CROSS/STRAIGHT_JOIN 含任一即可 |
| `LIMIT` | 不支持 ROWNUM 作 count/offset |
| `FOR UPDATE/SHARE` | 不支持与 UNION/EXCEPT/DISTINCT/GROUP BY/HAVING 一起用；ustore 表仅支持 FOR SHARE/FOR UPDATE/FOR READ ONLY/LOCK IN SHARE MODE |
| `LOAD DATA` | 受 `enable_copy_server_files`/`safe_data_path` 控制；只能用于表不能用于视图 |
| `COPY` | 服务端文件受 `enable_copy_server_files`；普通用户用 gsql `\copy`；默认禁配置/密钥/证书/审计日志 |
| `LOCK` | 仅 READ/WRITE/IN ACCESS SHARE；事务块外报错；无 UNLOCK TABLE |
| `REPLACE` | 多唯一约束冲突删所有违反数据（可能误删）；不支持延迟生效唯一约束；不支持密态/内存表 |

## 4. 事务/会话

| 约束点 | 说明 |
|--------|------|
| SERIALIZABLE | 功能不支持，等价 REPEATABLE READ |
| READ UNCOMMITTED | 行为等同 READ COMMITTED |
| 隔离级别设置时机 | 首个数据修改语句执行后不能再设 |
| `WITH CONSISTENT SNAPSHOT` | 仅 REPEATABLE READ 下生效，其余级别产生 WARNING |
| `SET TRANSACTION` 事务内（s2） | 不允许设下一事务特性，报错 |
| `COMMIT` 跨会话 | 创建与提交可不在同一会话（GaussDB 特有） |
| `SAVEPOINT` 同名 | 不遵循 SQL 标准"自动删前面的"，保留旧的；故障/COPY 结构不一致导致整个事务回滚 |
| `RESET` | 仅 `RESET ALL`；不能对 role/session authorization 恢复 |
| `SET @var` | 仅存数值/字符/二进制/NULL；prepare 语句不支持自定义用户变量；非 SET 语句不支持赋值只支持查询 |
| `SET NAMES` | 暂不支持指定与数据库字符集不同的 charset_name |
| `@@global` | 不支持修改参数值（仅运维平台下发） |
| 会话状态归还（连接池） | 归还前需 `SET SESSION AUTHORIZATION DEFAULT; RESET ALL;` 并删临时表 |
| 状态类视图仅子集 | global_status/session_status 仅 Threads_connected、Uptime |

## 5. Schema/系统视图

| 约束点 | 说明 |
|--------|------|
| 只读 | information_schema 与 m_schema 视图均只读，所有用户可读 |
| 置 NULL/不予显示 | 大量字段标注暂不支持（见 schema-summary / system-views-summary） |
| `m_format_dev_version` 展示差异 | character_sets/collations/columns 等展示范围随 s2 变化 |
| `pg_*` ↔ `gs_*` 别名 | 建议优先使用 `GS_` 前缀视图 |
| 系统表/视图名称大小写 | 查询须用小写名称（information_schema 除外） |
| 审计/脱敏视图数据为空 | gs_auditing 系列、gs_masking（能力不支持） |
| `lower_case_table_names` | 影响 columns 等多字段大小写敏感规则 |
| `schemata.SQL_PATH` | 始终为 NULL |
| `tables.CREATE_TIME/UPDATE_TIME` | M-Compatibility 自带表/视图置 NULL |
| `processlist` | COMMAND/STATE 置 NULL；`enable_thread_pool=on` 且空闲时 ID=0 |
| `profiling` | 未实现，全 NULL |
| `key_column_usage` | 表达式约束仅显示一条且不显示列名 |
| `parameters` | 不包括内置/可加载函数 |
| `statistics` | 索引列非完整列不记录；PACKED/COMMENT 置 NULL |
| `partitions` | 建议先 ANALYZE 再查看 |

## 6. 存储过程

| 约束点 | 说明 |
|--------|------|
| 当前版本不支持 | 第 7 章明确，后续版本支持 |
| 迁移评估点 | 作为"可能不支持/需替代方案"的关键评估点 |
| 替代评估 | 流程逻辑需评估能否用单条 SQL/函数/应用层实现替代 |
| 相关字段缺失 | m_schema.proc/funcs_priv/procs_priv 多字段置 NULL/不予显示（因不支持致数据为空） |

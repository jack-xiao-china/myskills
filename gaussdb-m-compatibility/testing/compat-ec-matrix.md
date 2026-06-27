# compat-EC 矩阵：5 类兼容性等价类

> 每条 MySQL 语法在 GaussDB-M 上的兼容性结论归入下列 5 类之一。EC 分类决定 sqlancer 的期望
> 与处理方式。来源：`constraints/constraints-ch4-sql-statements.md`（88 语句约束）。

---

## EC1 完全支持（行为同 MySQL）

**定义**：同语法、同输入，GaussDB-M 与 MySQL 结果集/错误一致。无语义差异。

**代表场景**：

| 语句 | 代表用法 | 来源 |
|------|---------|------|
| `CREATE SCHEMA` | `CREATE SCHEMA s CHARSET utf8` | p211 完全兼容 |
| `DEALLOCATE` | `DEALLOCATE PREPARE stmt` | p276 支持 |
| `DROP PREPARE` | `DROP PREPARE stmt` | p290 支持 |
| `DESCRIBE` | `DESCRIBE tbl` | p282 支持 |
| `RENAME TABLE` | `RENAME TABLE a TO b` | p333 支持 |
| `REPLACE` | `REPLACE INTO t VALUES (...)` | p334 支持 |
| `RELEASE SAVEPOINT` | `RELEASE SAVEPOINT sp` | p332 支持 |
| `ROLLBACK` | `ROLLBACK` | p340 支持 |
| `ROLLBACK TO SAVEPOINT` | `ROLLBACK TO SAVEPOINT sp` | p341 支持 |
| `SAVEPOINT` | `SAVEPOINT sp` | p341 支持 |
| `SELECT INTO`（建表语义）| `SELECT ... INTO TABLE t` | p363 支持 |
| `SET ROLE` | `SET ROLE r PASSWORD 'p'` | p367 支持 |
| `SET SESSION AUTHORIZATION` | `SET SESSION AUTHORIZATION r PASSWORD 'p'` | p368 支持 |
| `USE` | `USE schema_name` | p391 支持 |

**期望**：sqlancer 等价 oracle（NoREC/TLP/CERT）应通过。若失败 = 真 bug，须上报。

**sqlancer 检测点**：结果集行数/行值一致；错误码与 MySQL 一致（或在容忍集内）。

---

## EC2 部分支持（子集/限制）

**定义**：语法接受但仅支持子集，子集外的子句报错、被忽略或降级为 WARNING。

**代表场景**：

| 语句 | 限制点 | 子集外行为 | 来源 |
|------|--------|-----------|------|
| `ALTER TABLE` | 列级 REFERENCES 不生效（s1+） | 静默忽略 | p137 |
| `ALTER TABLE` | CASCADE 仅语法支持不生效 | 不级联 | p137 |
| `ALTER INDEX` | 仅 RENAME/UNUSABLE/RENAME PARTITION | INVISIBLE/VISIBLE 不支持 | p127 |
| `ALTER SEQUENCE` | 仅 MAXVALUE/CACHE/OWNED BY | START/INCREMENT/RESTART 不支持 | p134 |
| `CREATE INDEX` | 仅 USING BTREE/UBTREE | FULLTEXT/SPATIAL/HASH 不支持 | p198 |
| `CREATE TABLE` | ENGINE/ROW_FORMAT 语法接受但不生效 | 静默忽略 | p214 |
| `DELETE` | 多表删除不支持视图 | 报错 | p277 |
| `INSERT` | IGNORE 将部分 ERROR 降级 WARNING | 调整值 | p313 |
| `LOCK` | lock_type 仅 READ/WRITE/IN ACCESS SHARE | ROW SHARE 等报错 | p324 |
| `RESET` | 仅 RESET ALL | 单参数不支持 | p337 |
| `SET` | 不支持 @@global 改参数 | 报错 | p364 |
| `SHOW` | 子集覆盖，列结构/权限有差异 | 部分列缺失 | p370 |
| `TRUNCATE` | CASCADE 仅语法保留（s1+） | 不级联 | p383 |
| `UPDATE` | 多表更新不支持视图 | 报错 | p385 |

**期望**：子集外语句应产生预期错误（在容忍集）或被忽略（结果不变）。sqlancer 应容忍该错误，
不计 oracle 失败。

**sqlancer 检测点**：
- 子集外用法 → 期望 SQLSTATE 在 `COMMON_EXPECTED_SQLSTATES`。
- "被忽略"类（如 ENGINE 不生效）→ 同语句在 MySQL 与 GaussDB-M 结果一致即可，忽略行为本身不报错。

---

## EC3 不支持（报错或忽略，用户层不可用）

**定义**：GaussDB-M 明确不支持用户使用该语法，或该语法为 PG/Oracle 风格扩展 MySQL 无对应。

**代表场景**：

| 语句 | 不支持原因 | 来源 |
|------|-----------|------|
| `ALTER EXTENSION` | 用户不可用，仅内部 | p124 |
| `CREATE EXTENSION` | 用户不可用，仅内部 | p190 |
| `DROP EXTENSION` | 用户不可用 | p285 |
| `DROP FUNCTION` | 用户不可用（标注内部）| p286 |
| `DO` | 仅内部工具使用 | p284 |
| `EXECUTE ... USING @var` | 不提供 MySQL 参数绑定形式 | p297 |
| `PREPARE name(args) AS ...` | 不支持 PG 风格参数化预编译 | p326 |

**期望**：用户层执行应报错。sqlancer 应容忍该错误。

**sqlancer 检测点**：
- 这类语句不应由 sqlancer 生成器主动产生（生成器约束）。
- 若 oracle 变形意外触达，期望错误进容忍集，不判失败。

---

## EC4 行为差异（同语法不同结果）

**定义**：语法都接受，但相同输入下 GaussDB-M 与 MySQL 结果/行为不同。**这是等价 oracle 的
假阳性源**，最危险。

**代表场景**：

| 语句 | 差异点 | 假阳性风险 | 来源 |
|------|--------|-----------|------|
| `BEGIN`/`SET TRANSACTION` | SERIALIZABLE 等价 REPEATABLE READ | 并发语义不同，oracle 期望隔离级行为会失配 | p173/p369 |
| `BEGIN`/`SET TRANSACTION` | READ UNCOMMITTED 行为等同 READ COMMITTED | 脏读期望失配 | p173/p369 |
| `ALTER SESSION` | READ UNCOMMITTED 等同 READ COMMITTED | 同上 | p135 |
| `COMMIT` | 跨会话提交（创建者或管理员可提交）| 事务边界语义不同 | p178 |
| `ALTER TABLE` | DROP COLUMN 非物理删除（需 VACUUM）| 空间/可见性行为差异 | p137 |
| `CREATE TABLE` | 生成列缺省 STORED（s1）/VIRTUAL（s2）| 列定义隐式行为不同 | p214 |
| `DELETE`/`UPDATE` | USING 匹配规则受 m_format_dev_version s2 影响 | 多表匹配结果不同 | p277/p385 |
| `INSERT` | ON DUPLICATE KEY UPDATE 引用前字段须 s2 | 同语句 s1/s2 结果不同 | p313 |
| `SELECT` | UNION ALL 子查询保序受 enable_union_all_order | 排序结果不同 | p343 |
| `SELECT` | FETCH FIRST/NEXT 在 s1+ 不支持 | 报错 vs 成功 | p343 |
| `SAVEPOINT` | 同名保存点保留旧的（非 SQL 标准覆盖）| 回滚目标不同 | p341 |
| `SHOW` | 列结构与 MySQL 不完全一致 | 元数据查询结果不同 | p370 |
| `SELECT INTO` | 建表语义（非 MySQL 的导出文件）| 完全不同语义 | p363 |

**期望**：等价 oracle（NoREC/TLP）可能产生假阳性。sqlancer 须在生成器侧规避或在 oracle 期望
中标注差异。

**sqlancer 检测点**：
- 隔离级差异（SERIALIZABLE/READ UNCOMMITTED）→ 并发 oracle 不应假设 MySQL 隔离语义。
- m_format_dev_version s1/s2 切换 → 同 SQL 跑两版本，结果不同 = 假阳性源，须固定版本。
- 生成列 STORED/VIRTUAL 缺省 → 列定义不能跨库假设。
- SAVEPOINT 同名保留 → 回滚目标判定不能假设 SQL 标准覆盖语义。

---

## EC5 替代方案（需改写才能等价）

**定义**：GaussDB-M 与 MySQL 无直接等价，须改写 SQL 才能达成相同目的。非 oracle 测试对象，
属迁移评估。

**代表场景**：

| MySQL 用法 | GaussDB-M 替代 | 来源 |
|-----------|--------------|------|
| `OPTIMIZE TABLE` | `VACUUM` / `VACUUM FULL` | p392 |
| `LOAD DATA` 服务端路径 | gsql `\copy` 客户端命令 | p179/p320 |
| `SELECT INTO OUTFILE` | COPY TO（受 enable_copy_server_files）| p179 |
| MySQL 内联 `COMMENT` | `COMMENT ON ... IS 'text'` | p176 |
| `KILL <conn_id>` | `CLEAN CONNECTION TO ALL` | p174 |
| MySQL 审计插件 | ALTER/CREATE AUDIT POLICY | p120/p186 |
| `AUTO_INCREMENT` | `CREATE SEQUENCE` + OWNED BY | p212 |
| `GRANT ON DATABASE`（解耦）| 开 grant_database_nomapping | p305 |
| MySQL `PURGE BINARY LOGS` | 无（GaussDB PURGE 是回收站语义）| p328 |
| `PREPARE name(args) AS` | `PREPARE name FROM string` | p326 |

**期望**：不进 oracle 测试。列入迁移评估清单，提示用户改写。

**sqlancer 检测点**：无（非测试对象）。生成器不应产生需改写的 MySQL 语法并期望 GaussDB-M 等价。

---

## EC 判定决策树

```
同语法都接受？
├─ 否 → MySQL 接受但 GaussDB-M 报错？
│       ├─ 用户层不可用 → EC3
│       └─ 子集外 → EC2
└─ 是 → 同输入同输出？
        ├─ 是 → EC1
        └─ 否 → 行为差异？
                ├─ 是 → EC4（假阳性源）
                └─ 否（无直接等价）→ EC5（需改写）
```

## 与 sqlancer 期望的映射

| EC | sqlancer 期望 | 容忍集 | 生成器约束 |
|----|--------------|--------|-----------|
| EC1 | oracle 通过 | — | 无 |
| EC2 | 子集外错误被容忍 | 是 | 不生成子集外用法 |
| EC3 | 错误被容忍 | 是 | 不生成该语句 |
| EC4 | 假阳性须规避 | 视情况 | 固定版本/隔离级/列缺省 |
| EC5 | 不测试 | — | 不生成需改写语法 |

---

## 完整 88 语句 × EC 分类映射表

> 来源：`constraints/constraints-ch4-sql-statements.md` 全 88 条逐语句约束。
> 推导规则：支持→EC1，部分支持→EC2，扩展→EC1/EC3/EC5（视可用性与替代映射），不支持→EC3，
> 行为差异→EC4，替代→EC5。已在 EC4/EC5 代表场景中列出的语句按其行为差异/替代语义优先归类。
> 标注"+ ECx"表示该语句同时具备次要等价类 facet（如部分支持语句含行为差异子项）。

| # | 语句 | 支持状态 | EC 分类 | 页码 |
|---|------|---------|---------|------|
| 1 | ALTER AUDIT POLICY | 扩展（MySQL无对应） | EC5 | p120 |
| 2 | ALTER DATABASE | 部分支持 | EC2 | p122 |
| 3 | ALTER EXTENSION | 扩展且用户不可用 | EC3 | p124 |
| 4 | ALTER GROUP | 扩展（MySQL无对应） | EC5 | p126 |
| 5 | ALTER INDEX | 部分支持 | EC2 | p127 |
| 6 | ALTER RESOURCE LABEL | 扩展（MySQL无对应） | EC3 | p129 |
| 7 | ALTER ROLE | 部分支持 | EC2 | p130 |
| 8 | ALTER SCHEMA | 部分支持 | EC2 | p132 |
| 9 | ALTER SEQUENCE | 扩展（MySQL无对应） | EC3 | p134 |
| 10 | ALTER SESSION | 扩展（Oracle/PG 风格） | EC4 | p135 |
| 11 | ALTER TABLE | 部分支持 | EC2 + EC4 | p137 |
| 12 | ALTER TABLE PARTITION | 部分支持 | EC2 | p154 |
| 13 | ALTER TABLE SUBPARTITION | 部分支持 | EC2 | p163 |
| 14 | ALTER USER | 部分支持 | EC2 | p167 |
| 15 | ALTER VIEW | 部分支持 | EC2 | p168 |
| 16 | ANALYZE | 部分支持 | EC2 | p170 |
| 17 | BEGIN | 部分支持 | EC4 | p173 |
| 18 | CLEAN CONNECTION | 扩展（MySQL无对应） | EC5 | p174 |
| 19 | CHECKPOINT | 扩展（MySQL无对应） | EC3 | p176 |
| 20 | COMMENT | 扩展 | EC5 | p176 |
| 21 | COMMIT | 部分支持 | EC4 | p178 |
| 22 | COPY | 扩展（MySQL 用 LOAD DATA/OUTFILE） | EC5 | p179 |
| 23 | CREATE AUDIT POLICY | 扩展（MySQL无对应） | EC5 | p186 |
| 24 | CREATE DATABASE | 部分支持 | EC2 | p188 |
| 25 | CREATE EXTENSION | 扩展且用户不可用 | EC3 | p190 |
| 26 | CREATE FUNCTION | 部分支持且标注内部使用 | EC2 | p191 |
| 27 | CREATE GROUP | 扩展（MySQL无对应） | EC5 | p197 |
| 28 | CREATE INDEX | 部分支持 | EC2 | p198 |
| 29 | CREATE RESOURCE LABEL | 扩展（MySQL无对应） | EC3 | p205 |
| 30 | CREATE ROLE | 部分支持 | EC2 | p207 |
| 31 | CREATE SCHEMA | 完全兼容 | EC1 | p211 |
| 32 | CREATE SEQUENCE | 扩展（MySQL无对应） | EC5 | p212 |
| 33 | CREATE TABLE | 部分支持 | EC2 + EC4 | p214 |
| 34 | CREATE TABLE PARTITION | 部分支持 | EC2 | p232 |
| 35 | CREATE TABLE SUBPARTITION | 部分支持 | EC2 | p246 |
| 36 | CREATE TABLE SELECT | 部分支持 | EC2 | p257 |
| 37 | CREATE USER | 扩展 | EC2 | p269 |
| 38 | CREATE VIEW | 部分支持 | EC2 | p271 |
| 39 | DROP AUDIT POLICY | 扩展（MySQL无对应） | EC3 | p276 |
| 40 | DEALLOCATE | 支持 | EC1 | p276 |
| 41 | DELETE | 部分支持 | EC2 + EC4 | p277 |
| 42 | DESCRIBE | 支持 | EC1 | p282 |
| 43 | DO | 扩展（MySQL无对应） | EC3 | p284 |
| 44 | DROP DATABASE | 部分支持 | EC2 | p284 |
| 45 | DROP EXTENSION | 不支持（用户层） | EC3 | p285 |
| 46 | DROP FUNCTION | 不支持（用户层） | EC3 | p286 |
| 47 | DROP GROUP | 扩展（MySQL无对应） | EC5 | p288 |
| 48 | DROP INDEX | 扩展 | EC1 | p288 |
| 49 | DROP OWNED | 扩展（MySQL无对应） | EC3 | p290 |
| 50 | DROP PREPARE | 支持 | EC1 | p290 |
| 51 | DROP RESOURCE LABEL | 扩展（MySQL无对应） | EC3 | p291 |
| 52 | DROP ROLE | 扩展（MySQL无对应） | EC5 | p292 |
| 53 | DROP SCHEMA | 支持 | EC1 | p293 |
| 54 | DROP SEQUENCE | 扩展（MySQL无对应） | EC3 | p294 |
| 55 | DROP TABLE | 部分支持 | EC2 + EC4 | p294 |
| 56 | DROP USER | 部分支持 | EC2 + EC4 | p295 |
| 57 | DROP VIEW | 部分支持 | EC2 | p297 |
| 58 | EXECUTE | 支持 | EC1 | p297 |
| 59 | EXPDP PLUGGABLE DATABASE | 扩展（MySQL无对应） | EC3 | p298 |
| 60 | EXPLAIN | 部分支持 | EC2 | p299 |
| 61 | GRANT | 部分支持 | EC2 + EC5 | p305 |
| 62 | IMPDP PLUGGABLE DATABASE RECOVER | 扩展（MySQL无对应） | EC3 | p312 |
| 63 | INSERT | 部分支持 | EC2 + EC4 | p313 |
| 64 | LOAD DATA | 部分支持 | EC2 + EC5 | p320 |
| 65 | LOCK | 部分支持 | EC2 | p324 |
| 66 | PREPARE | 支持 | EC1 | p326 |
| 67 | PURGE | 扩展（MySQL无对应） | EC5 | p328 |
| 68 | REINDEX | 部分支持 | EC2 | p329 |
| 69 | RELEASE SAVEPOINT | 支持 | EC1 | p332 |
| 70 | RENAME TABLE | 支持 | EC1 | p333 |
| 71 | REPLACE | 支持 | EC1 | p334 |
| 72 | RESET | 部分支持 | EC2 | p337 |
| 73 | REVOKE | 支持 | EC1 | p338 |
| 74 | ROLLBACK | 支持 | EC1 | p340 |
| 75 | ROLLBACK TO SAVEPOINT | 支持 | EC1 | p341 |
| 76 | SAVEPOINT | 支持 | EC4 | p341 |
| 77 | SELECT | 部分支持 | EC2 + EC4 | p343 |
| 78 | SELECT INTO | 支持 | EC4 | p363 |
| 79 | SET | 部分支持 | EC2 | p364 |
| 80 | SET ROLE | 支持 | EC1 | p367 |
| 81 | SET SESSION AUTHORIZATION | 支持 | EC1 | p368 |
| 82 | SET TRANSACTION | 支持 | EC4 | p369 |
| 83 | SHOW | 部分支持 | EC2 + EC4 | p370 |
| 84 | START TRANSACTION | 支持 | EC4 | p381 |
| 85 | TRUNCATE | 部分支持 | EC2 | p383 |
| 86 | UPDATE | 部分支持 | EC2 + EC4 | p385 |
| 87 | USE | 支持 | EC1 | p391 |
| 88 | VACUUM | 部分支持 | EC5 | p392 |

**汇总**：EC1 = 18 条（含 DROP INDEX 扩展等价）；EC2 = 36 条（含 11 条带 EC4 facet）；
EC3 = 14 条；EC4 = 13 条（含 7 条由部分支持语句升格）；EC5 = 11 条。带 "+ ECx" 标注的
语句在生成器与 oracle 期望两侧均须同时满足主/次等价类的容忍与规避要求。

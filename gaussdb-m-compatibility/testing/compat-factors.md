# 兼容性因子（compat-factors）

> 影响兼容性结论（EC 归类）的输入维度。一个因子取值变化可能改变 EC 归类（如 m_format_dev_version
> s1 vs s2 使同一语句从 EC2 变 EC4）。设计测试时须固定或遍历这些因子。

---

## 因子总表

| # | 因子 | 取值域 | 影响 | 来源语句 |
|---|------|--------|------|---------|
| F1 | 语句类型 | DDL / DML / DCL / 事务控制 / 复制/导入导出 / 维护 | 兼容性差异分布不同（DDL 多 EC2，事务多 EC4）| 全部 88 |
| F2 | compat-status | 完全支持 / 部分支持 / 不支持 / 扩展 / 差异 | 直接对应 EC1–EC5 | 88 语句约束 |
| F3 | sql_mode | STRICT_TRANS_TABLES / 宽松 / ONLY_FULL_GROUP_BY | 影响 IGNORE 降级、零值插入、GROUP BY 校验 | INSERT/UPDATE/REPLACE |
| F4 | lower_case_table_names | 0 / 1 / 2 | 对象名大小写解析，影响标识符匹配 | 全表/索引/视图操作 |
| F5 | m_format_dev_version | s1 / s2 | 切换 CASCADE/ON DUPLICATE/别名引用等行为 | ALTER TABLE/DROP/INSERT/DELETE/UPDATE/SHOW/SET TRANSACTION |
| F6 | ansi_quotes | on / off | 标识符引号 `"` 解析为标识符 vs 字符串 | 全部含标识符语句 |
| F7 | enable_precision_decimal | on / off | BINARY/VARCHAR/TIME 等类型在查询中是否允许计算 | CREATE VIEW/CREATE TABLE SELECT |
| F8 | storage 引擎 | ustore / astore | 影响索引类型（ustore 不支持 btree）、FOR UPDATE 行为、VACUUM 机制 | CREATE TABLE/INDEX/SELECT/VACUUM |
| F9 | grant_database_nomapping | on / off | GRANT/REVOKE ON DATABASE 是库级还是映射 SCHEMA | GRANT/REVOKE |
| F10 | enable_recyclebin | on / off | DROP/PURGE/TRUNCATE 是否走回收站 | DROP TABLE/TRUNCATE/PURGE |

---

## F1 语句类型

兼容性差异按语句类型分布不同，测试覆盖应按类型加权：

| 类型 | 主要 EC | 高风险点 |
|------|---------|---------|
| DDL | EC2 居多（子集/限制）| ALTER TABLE 列级 REFERENCES 不生效、CREATE INDEX 仅 BTREE |
| DML | EC2/EC4 混合 | IGNORE 降级、ON DUPLICATE 引用前字段、多表删除不支持视图 |
| DCL | EC2/EC5 | GRANT ANY 权限、WITH GRANT OPTION 不允许 PUBLIC |
| 事务控制 | EC4 居多（隔离级退化）| SERIALIZABLE→RR、READ UNCOMMITTED→RC |
| 复制/导入导出 | EC5 居多 | LOAD DATA/COPY 路径受 GUC 控制、SELECT INTO OUTFILE 无直接等价 |
| 维护 | EC5 | VACUUM vs OPTIMIZE TABLE |

## F2 compat-status

直接来自 88 语句约束的"支持状态"字段。取值：完全支持 / 部分支持 / 不支持（用户层）/ 扩展
（MySQL 无对应）/ 差异。映射到 EC：

| compat-status | → EC |
|--------------|------|
| 完全支持 | EC1 |
| 部分支持 | EC2（子集外报错/忽略）或 EC4（若有行为差异）|
| 不支持（用户层）| EC3 |
| 扩展（MySQL 无对应）| EC5（迁移评估）或 EC3（若用户误用）|
| 差异 | EC4 |

## F3 sql_mode

| 取值 | 影响语句 | 兼容性结论 |
|------|---------|-----------|
| STRICT_TRANS_TABLES | INSERT/UPDATE | 严格模式下非法值报错；宽松下降 WARNING 并调值（EC2）|
| 宽松 | INSERT/UPDATE/REPLACE | 零值插入（date 0000-00-00 等）行为与 MySQL 严格模式不同（EC4）|
| ONLY_FULL_GROUP_BY | SELECT | 非聚合列须匹配 GROUP BY，LEFT/RIGHT JOIN 有特殊规则（EC4）|

## F4 lower_case_table_names

GaussDB-M 与 MySQL 对象名大小写处理可能不一致。测试时须固定该值，避免标识符匹配假阳性。
重点：跨库引用对象名、大小写混用表名。

## F5 m_format_dev_version（s1 / s2）

**最高频的兼容性切换因子**。同一语句在 s1 与 s2 下行为不同 = EC4 假阳性源。

| 行为 | s1 | s2 | 影响语句 |
|------|----|----|---------|
| CASCADE（ALTER/DROP TABLE/VIEW/TRUNCATE）| 仅语法不生效 | 生效？| ALTER TABLE/DROP/TRUNCATE |
| ON DUPLICATE KEY UPDATE 引用前字段 | 不支持 | 支持（用更新后值）| INSERT |
| DELETE/UPDATE USING 多表匹配 | 旧规则 | 新规则 | DELETE/UPDATE |
| UPDATE 指定别名后引用 | — | 只能通过别名 | UPDATE |
| 生成列缺省 | STORED | VIRTUAL | CREATE TABLE |
| SET TRANSACTION 事务内设置下一个事务 | 允许 | 报错 | SET TRANSACTION |
| FETCH FIRST/NEXT | 不支持 | 支持？| SELECT |
| SHOW CREATE TABLE 结果集 | 旧 | 可能变化 | SHOW |

**测试要求**：每个受影响语句须在 s1 与 s2 各跑一次，结果不同 = EC4，须固定版本后再跑 oracle。

## F6 ansi_quotes

`"` 在 ansi_quotes=on 时为标识符引号，off 时为字符串引号。与 MySQL 默认（off）不一致会导致
标识符解析假阳性。测试含 `"ident"` 的语句时须固定该值。

## F7 enable_precision_decimal

| 取值 | 影响 |
|------|------|
| off | BINARY/VARCHAR/TIME 等类型在视图/CREATE TABLE SELECT 查询中不允许函数/操作符计算（报错）|
| on | 允许计算 |

跨库迁移视图定义时该值不同 = EC4。测试视图与 CTAS 时须固定。

## F8 storage（ustore / astore）

| 维度 | ustore | astore |
|------|--------|--------|
| btree 索引 | 不支持 | 支持 |
| FOR UPDATE/SHARE | 支持 FOR SHARE/FOR UPDATE/FOR READ ONLY/LOCK IN SHARE MODE | 全支持 |
| VACUUM FULL 机制 | 一次全表扫描（写 cctmp）| 两次全表扫描 |
| 事务块内 MERGE PARTITIONS | 不支持 | 支持 |

测试索引/锁/VACUUM 时须固定存储引擎。

## F9 grant_database_nomapping

| 取值 | GRANT/REVOKE ON DATABASE 行为 |
|------|------------------------------|
| off | 映射为 GRANT ON SCHEMA，仅支持 SCHEMA 选项 |
| on | 库级语义解耦 |

权限测试时须固定。

## F10 enable_recyclebin

| 取值 | DROP TABLE/TRUNCATE 行为 |
|------|--------------------------|
| on | 默认放回收站，PURGE 才物理删除 |
| off | 直接删除 |

与 MySQL（无回收站）行为不同 = EC4/EC5。测试 DROP/TRUNCATE 时须固定。

---

## 因子组合覆盖建议

由于因子较多，建议 pairwise 覆盖，但**强制固定**以下组合以排除 EC4 假阳性：
- m_format_dev_version：单次测试会话固定一个值，不混用。
- storage：单表固定一个引擎。
- sql_mode：单次测试固定。

跨因子危险组合见 `dangerous-combos.md`。

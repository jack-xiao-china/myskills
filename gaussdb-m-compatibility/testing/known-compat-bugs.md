# 已知兼容性 bug / 陷阱（known-compat-bugs）

> 从 88 语句约束提炼的高频假阳性源与已知陷阱。设计测试前先查本表，避免重复踩坑。
> 标注：EC 归类 + 因子 + sqlancer 处理。

---

## KB1 SERIALIZABLE 隔离级不提供可串行化

- **EC**：EC4
- **因子**：F1 事务控制 / F5（无）
- **现象**：`BEGIN; SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;` 下 GaussDB-M 实际等价
  REPEATABLE READ，不阻止幻读/写偏序。READ UNCOMMITTED 等同 READ COMMITTED。
- **根因**：GaussDB-M 功能不支持 SERIALIZABLE，等价降级 RR（p173/p369）。
- **sqlancer 处理**：并发 oracle 不应假设 SERIALIZABLE 语义；隔离级差异归 EC4，生成器侧固定
  隔离级为 READ COMMITTED 或 REPEATABLE READ。
- **来源**：BEGIN p173、SET TRANSACTION p369、ALTER SESSION p135。

## KB2 ON DUPLICATE KEY UPDATE 引用前字段依赖 s2

- **EC**：EC4
- **因子**：F5 m_format_dev_version
- **现象**：`INSERT ... ON DUPLICATE KEY UPDATE a=a+1, b=a` 中 `b=a` 引用前字段，s1 不支持，
  s2 用更新后值且同字段可多次修改。MySQL 对应 s2 行为。
- **根因**：s1/s2 行为切换（p313）。
- **sqlancer 处理**：测试须固定 s2；s1 下该用法期望报错或结果不同，归 EC4。

## KB3 ALTER TABLE 列级 REFERENCES 不生效

- **EC**：EC2
- **因子**：F1 DDL / F5（s1+）
- **现象**：列级 `REFERENCES` 实际不生效，仅表级 FOREIGN KEY 生效。
- **根因**：M-Compatibility 列级外键不实现（p137）。
- **sqlancer 处理**：生成器不产生列级 REFERENCES；外键须用表级。期望"列级不生效"不报错
  （静默忽略），归 EC2。

## KB4 CASCADE 仅语法支持不生效

- **EC**：EC2
- **因子**：F5（s1+）
- **现象**：ALTER TABLE/DROP TABLE/DROP VIEW/TRUNCATE 的 CASCADE|RESTRICT 仅语法保留，不级联
  删除依赖对象，存在依赖仍报错。
- **根因**：s1+ 不实现级联（p137/p294/p297/p383）。
- **sqlancer 处理**：不依赖 CASCADE 自动删依赖；生成器先手动删依赖对象。归 EC2。

## KB5 CREATE INDEX 仅 BTREE/UBTREE

- **EC**：EC2
- **因子**：F1 DDL / F8 storage
- **现象**：不支持 FULLTEXT/SPATIAL/HASH 索引。ustore 表不支持 btree。
- **根因**：M-Compatibility 索引类型受限（p198/p214）。
- **sqlancer 处理**：生成器只用 BTREE；ustore 表避免 btree。FULLTEXT/SPATIAL/HASH 无替代（EC5）。

## KB6 ENGINE/ROW_FORMAT 语法接受但不生效

- **EC**：EC2
- **因子**：F1 DDL
- **现象**：CREATE TABLE 的 ENGINE/ROW_FORMAT 不报错但实际不生效。
- **根因**：GaussDB-M 存储引擎非 MySQL InnoDB/MyISAM 模型（p214）。
- **sqlancer 处理**：不依赖 ENGINE 控制行为；同语句两库结果一致即可（忽略行为）。

## KB7 生成列缺省 STORED/VIRTUAL 随版本切换

- **EC**：EC4
- **因子**：F5
- **现象**：生成列缺省 s1 为 STORED，s2 为 VIRTUAL。MySQL 缺省 VIRTUAL。虚拟生成列不支持
  建索引/被外键引用/作分区键。
- **根因**：版本切换缺省（p214）。
- **sqlancer 处理**：生成列定义显式指定 STORED/VIRTUAL，不依赖缺省。归 EC4。

## KB8 IGNORE 将 ERROR 降级 WARNING

- **EC**：EC2/EC4
- **因子**：F3 sql_mode
- **现象**：INSERT/UPDATE IGNORE 将破坏 NOT NULL/唯一键/分区匹配/子查询多行的 ERROR 降为
  WARNING 并调整值。升级观察期不支持 IGNORE。
- **根因**：IGNORE 降级语义（p313/p385）。
- **sqlancer 处理**：严格模式期望报错，宽松期望降级。归 EC2（子集行为）/EC4（与 MySQL 严格
  模式不同时）。

## KB9 SELECT INTO 是建表语义而非导出文件

- **EC**：EC4
- **因子**：F1 DML
- **现象**：GaussDB-M `SELECT ... INTO TABLE t` 是建表并插入，MySQL `SELECT ... INTO OUTFILE`
  是导出文件。完全不同语义。
- **根因**：PG 风格 SELECT INTO（p363）。
- **sqlancer 处理**：不将 MySQL OUTFILE 语句直接跑 GaussDB-M；导出用 COPY（EC5）。

## KB10 SAVEPOINT 同名保留旧的

- **EC**：EC4
- **因子**：F1 事务控制
- **现象**：同名保存点不遵循 SQL 标准"自动删除前面的"，M-Compatibility 保留旧的，回滚/释放
  时只用最近的，释放新的后旧的再次可访问。
- **根因**：非标准保存点行为（p341）。
- **sqlancer 处理**：不假设 SQL 标准覆盖语义；回滚目标判定按"最近定义"。

## KB11 SHOW 返回列结构与 MySQL 不完全一致

- **EC**：EC4
- **因子**：F1 DCL
- **现象**：SHOW [FULL] COLUMNS 含 Collation/Privilege/Comment 列（仅 FULL），Key 列仅
  PRI/UNI/MUL/NULL。SHOW INDEX 临时表须指明 db_name。
- **根因**：列结构差异（p370）。
- **sqlancer 处理**：元数据驱动 oracle 不假设列集合一致；按列名而非位置取值。

## KB12 DROP USER 不支持跨库级联

- **EC**：EC4
- **因子**：F1 DCL / enable_kill_query
- **现象**：DROP USER 不支持跨数据库级联删除依赖对象，须 CASCADE 且受 enable_kill_query 影响。
- **根因**：跨库级联不实现（p295）。
- **sqlancer 处理**：跨库依赖先手动清理；不期望跨库自动级联。

## KB13 COMMIT 跨会话提交

- **EC**：EC4
- **因子**：F1 事务控制
- **现象**：执行者须为事务创建者或系统管理员，创建与提交可不在同一会话（跨会话提交为
  GaussDB 特有）。无 MySQL 的 COMMIT AND CHAIN。
- **根因**：GaussDB 特有事务模型（p178）。
- **sqlancer 处理**：事务边界语义不同，并发 oracle 不假设同会话提交。

## KB14 DROP COLUMN 非物理删除

- **EC**：EC4
- **因子**：F1 DDL
- **现象**：DROP COLUMN 非物理删除，需 VACUUM 回收空间。
- **根因**：PG 风格标记删除（p137）。
- **sqlancer 处理**：空间/可见性行为可能不同；若 oracle 检查空间须先 VACUUM。

## KB15 PREPARE 不支持参数化预编译

- **EC**：EC3/EC5
- **因子**：F1 DML
- **现象**：不支持 PG 风格 `PREPARE name(args) AS statement`，仅 `PREPARE name FROM string`。
  string 不支持 `@var`。EXECUTE 不提供 USING 参数绑定。
- **根因**：仅 MySQL 兼容形式（p326/p297）。
- **sqlancer 处理**：不生成参数化预编译；归 EC5（需改写为字符串拼接，注意注入风险）。

---

## 回归种子库建议

上述 15 条应作为 sqlancer GaussDB-M 适配的回归种子：
- EC4 类（KB1/2/7/9/10/11/12/13/14）→ 假阳性源，生成器侧规避。
- EC2 类（KB3/4/5/6/8）→ 容忍集 + 生成器约束。
- EC3/EC5 类（KB15）→ 不生成或改写。

每条至少 1 个反例用例（触发假阳性）+ 1 个正例（确认规避后一致）。

# 共用因子：schema 演进阶段（schema-evolution）

> 跨域共用因子。被引用：`ddl-dml-concurrency` · `data-integrity` · `distributed` · `storage-engine`。
> 适配自 pg183 `schema-evolution.md`，叠加 GaussDB 分布式 DDL 限制与存储引擎演进差异。

## 定义

表结构从简单到复杂的演进形态，影响 DDL 正确性、约束依赖解析、规划器行为与统计重建。
区别于事务级状态与数据规模——本因子关注 schema 结构复杂度本身，
即列数、约束链、继承、分区、触发器、规则、扩展统计在表生命周期的累积形态。
GaussDB 叠加存储引擎选择（Astore/Ustore）与分布式分布列约束（改分布列类型影响数据分布）。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 结构复杂度 | 空表 / 单列 / 多列 | §CREATE TABLE |
| 约束链 | 多 FK / 多 CHECK / NOT NULL 组合 | §约束 |
| 继承 | `INHERITS` 父子表 | §表继承 |
| 分区 | `PARTITION BY RANGE/LIST/HASH` | §表分区 |
| 触发器链 | 多触发器同事件/同列 | §触发器 |
| 规则 | `CREATE RULE … INSTEAD` | §规则系统 |
| 扩展统计 | `CREATE STATISTICS`（MCV/dependencies/ndistinct） | §扩展统计 |
| 演进中 ALTER | ADD/DROP COLUMN、ALTER TYPE、ADD CONSTRAINT | §ALTER TABLE |
| 存储引擎 | `WITH(STORAGE_TYPE=ASTORE|USTORE)`；默认 USTORE | §CREATE TABLE |
| 分布列演进 | 改分布列类型（如 char→varchar/text） | §distributed（同值分布可变） |
| 分区演进 | ATTACH/DETACH 分区切换 | §表分区 |
| 闪回演进 | TIMECAPSULE TO TIME/CSN（仅 Ustore）；TO BEFORE DROP/TRUNCATE（两者） | §TIMECAPSULE |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空表/单列 | `CREATE TABLE t(a int)` | DDL 简单成功；无约束依赖；plan 退化为 seq scan |
| EC2 多列+约束链 | 多列 + 多 FK/CHECK | ADD CONSTRAINT 依赖关系正确；DROP 须按序 |
| EC3 有继承 | `INHERITS(p)` 子表 | 子表继承父表列与约束；SELECT 父表含子表行 |
| EC4 有分区 | `PARTITION BY …` | DDL 限制：UNIQUE 须含分区键；ATTACH/DETACH 切换 |
| EC5 有触发器链 | 多触发器同事件 | DDL 后触发器按 name 字母序触发；BEFORE/AFTER 时序 |
| EC6 有规则 | `CREATE RULE INSTEAD` | QUERY REWRITE 改写；视图式行为 |
| EC7 有扩展统计 | `CREATE STATISTICS` | DDL 改列后统计失效须重建；`ALTER … DROP STATISTICS` |
| EC8 演进中 ALTER TABLE | 复杂 schema 下 ALTER TYPE/ADD CONSTRAINT | 区分 in-place vs 表重写；重写期间持 ACCESS EXCLUSIVE 锁 |
| EC9 Astore 引擎演进 | `WITH(STORAGE_TYPE=ASTORE)` | 追加更新，fillfactor 默认 100，版本链在堆 |
| EC10 Ustore 引擎演进 | `WITH(STORAGE_TYPE=USTORE)` | 原位更新，fillfactor 默认 92，Undo 回滚段；支持闪回 TO TIME/CSN |
| EC11 分布列类型变更 | char→varchar/text 同值 | 数据分布改变，可能触发数据重分布 |
| EC12 分区 ATTACH/DETACH | `ALTER TABLE … ATTACH PARTITION` | 分区切换，约束校验时序 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | 复杂 schema 下 ALTER 行为（rewrite vs in-place）与持锁时长 |
| data-integrity | `data-integrity.md` | 约束链依赖关系；FK/CHECK 在 schema 演进中的校验时序 |
| distributed | `distributed.md` | 分布列类型变更影响数据分布；分布式 DDL 限制 |
| storage-engine | `storage-engine.md` | 引擎选择决定 fillfactor、版本模型、闪回能力随演进累积 |

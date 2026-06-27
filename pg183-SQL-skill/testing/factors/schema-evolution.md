# 共用因子：schema 演进阶段（schema-evolution）

> 跨域共用因子。被引用：`ddl-dml-concurrency` · `data-integrity` · `partitioning` · `planner-stats`。

## 定义

表结构从简单到复杂的演进形态，影响 DDL 正确性、约束依赖解析、规划器行为与统计重建。
区别于 `transaction-state`（事务级状态）与 `data-volume`（数据规模）——本因子关注 schema 结构复杂度本身，
即列数、约束链、继承、分区、触发器、规则、扩展统计在表生命周期的累积形态。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 结构复杂度 | 空表 / 单列 / 多列 | Ch 5.1（CREATE TABLE） |
| 约束链 | 多 FK / 多 CHECK / NOT NULL 组合 | Ch 5.4（约束）、5.4.1（CHECK） |
| 继承 | `INHERITS` 父子表 | Ch 5.9（表继承） |
| 分区 | `PARTITION BY RANGE/LIST/HASH` | Ch 5.11（表分区） |
| 触发器链 | 多触发器同事件/同列 | Ch 38（触发器） |
| 规则 | `CREATE RULE … INSTEAD` | Ch 42（规则系统） |
| 扩展统计 | `CREATE STATISTICS`（MCV/dependencies/ndistinct） | Ch 14.2.2（扩展统计） |
| 演进中 ALTER | ADD/DROP COLUMN、ALTER TYPE、ADD CONSTRAINT | Ch 5.6（修改表）、5.6.2（ALTER TYPE 重写） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空表/单列 | `CREATE TABLE t(a int)` | DDL 简单成功；无约束依赖；plan 退化为 seq scan |
| EC2 多列+约束链 | 多列 + 多 FK/CHECK | ADD CONSTRAINT 依赖关系正确；DROP 须按序 |
| EC3 有继承 | `INHERITS(p)` 子表 | 子表继承父表列与约束；SELECT 父表含子表行 |
| EC4 有分区 | `PARTITION BY …` | DDL 限制：UNIQUE 须含分区键；ATTACH/DETACH 分区切换 |
| EC5 有触发器链 | 多触发器同事件 | DDL 后触发器按 name 字母序触发；BEFORE/AFTER 时序 |
| EC6 有规则 | `CREATE RULE INSTEAD` | QUERY REWRITE 改写；视图式行为 |
| EC7 有扩展统计 | `CREATE STATISTICS` | DDL 改列后统计失效须重建；`ALTER … DROP STATISTICS` |
| EC8 演进中 ALTER TABLE | 复杂 schema 下 ALTER TYPE/ADD CONSTRAINT | 区分 in-place vs 表重写；重写期间持 `ACCESS EXCLUSIVE` 锁 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | 复杂 schema 下 ALTER 行为（rewrite vs in-place）与持锁时长 |
| data-integrity | `data-integrity.md` | 约束链依赖关系；FK/CHECK 在 schema 演进中的校验时序 |
| partitioning | `partitioning.md` | 分区 schema DDL 限制（UNIQUE 须含分区键；ATTACH/DETACH） |
| planner-stats | `planner-stats.md` | 扩展统计随 schema 演进失效与重建；列变更后直方图重建 |

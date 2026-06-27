# 共用因子：schema 演进阶段（schema-evolution）

> 跨域共用因子。被引用：`ddl-dml-concurrency` · `data-integrity` · `partitioning`。

## 定义

表结构从简单到复杂的演进形态，影响 DDL 正确性、约束依赖解析、Online DDL 行为与统计信息。
区别于 `data-volume`（数据规模）——本因子关注 schema 结构复杂度本身，即列数、约束链、分区、触发器、生成列、索引在表生命周期的累积形态。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 结构复杂度 | 空表 / 单列 / 多列 | §15.1.20（CREATE TABLE） |
| 约束链 | 多 FK / 多 CHECK（8.0.16+强制）/ NOT NULL / UNIQUE 组合 | §1.7.3.2、§15.1.9（ALTER TABLE） |
| 生成列 | `GENERATED ALWAYS AS (expr)` STORED/VIRTUAL | §15.1.20 |
| 分区 | `PARTITION BY RANGE/LIST/HASH/KEY` | §26（Partitioning） |
| 触发器链 | 多触发器同事件/同列（BEFORE/AFTER + FOLLOWS/PRECEDES） | §15.1.22、§27.4 |
| 自增 | `AUTO_INCREMENT` 列 + `innodb_autoinc_lock_mode` | §17.7.1 |
| 表选项 | `ENGINE=InnoDB` / `ROW_FORMAT` / `CHARACTER SET` | §15.1.20 |
| 演进中 ALTER | ADD/DROP COLUMN、MODIFY COLUMN、ADD INDEX、ALGORITHM=INSTANT/INPLACE/COPY | §15.1.9 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空表/单列 | `CREATE TABLE t(a int)` | DDL 简单成功；无约束依赖；plan 退化为全表扫 |
| EC2 多列+约束链 | 多列 + 多 FK/CHECK/UNIQUE | ADD CONSTRAINT 依赖关系正确；DROP 须按序；CHECK 8.0.16+ 强制 |
| EC3 有生成列 | `c INT GENERATED ALWAYS AS (a+b) VIRTUAL` | 不能 INSERT 生成列；STORED 列变更触发表 COPY |
| EC4 有分区 | `PARTITION BY …` | DDL 限制：UNIQUE 须含分区键列；ADD/DROP/REORGANIZE PARTITION |
| EC5 有触发器链 | 多触发器同事件 | 按 FOLLOWS/PRECEDES 顺序触发；BEFORE/AFTER 时序影响新行可见性 |
| EC6 有自增 | `AUTO_INCREMENT` 列 | ALTER 后取号重置风险；并发 INSERT 受 lock mode 影响 |
| EC7 演进中 INSTANT | `ALTER TABLE ADD COLUMN ... ALGORITHM=INSTANT` | 8.0.12+ 元数据级，无锁无重建 |
| EC8 演进中 INPLACE/COPY | `MODIFY COLUMN` 跨类型 / ADD INDEX | INPLACE 持 MDL；COPY 重写表数据、持锁较长 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| ddl-dml-concurrency | `ddl-dml-concurrency.md` | 复杂 schema 下 ALTER 算法（INSTANT/INPLACE/COPY）与持锁时长 |
| data-integrity | `data-integrity.md` | 约束链依赖关系；FK/CHECK 在 schema 演进中的校验时序 |
| partitioning | `partitioning.md` | 分区 schema DDL 限制（UNIQUE 须含分区键；ADD/DROP/REORGANIZE） |

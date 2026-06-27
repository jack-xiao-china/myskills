# DDL 与 DML 并发（DDL/DML Concurrency）

> 官方章节：Ch 5.7（ALTER TABLE 教程）、Ch 13.3.1（表级锁模式）、ALTER TABLE 参考页（PDF 第 102695 行起）、CREATE INDEX 参考页（PDF 第 108960 行起）。
> 本域是 sqlancer 生成器在并发会话下交替执行 DDL/DML 时的等价类与期望行为依据。
> 与 `mvcc-concurrency.md` 互补：MVCC 域管"读不阻塞写"，本域管"DDL 锁层级与 rewrite 对并发 DML 的可见性/阻塞"。

> **风险评分**：变更率 4/5 × 缺陷密度 4/5 = 16/25（高）

## 1. 特性语义

PostgreSQL 的 DDL **非全原子**（早期版本尤甚）：多数 `ALTER TABLE` 子句需 **ACCESS EXCLUSIVE**
锁（与所有模式冲突），仅个别子句可用更弱锁。PG 通过 8 级表锁（Table 13.2）控制 DDL/DML 并发，
锁自动获取并持有至事务结束；DDL 是否 rewrite 表数据决定其对并发 DML 的可见性影响。

关键事实（PDF 102703 / 34362 / 6521 / 102749 / 108960 / 34806）：
- `ALTER TABLE` 默认取 **ACCESS EXCLUSIVE** 锁；多子句时取**最严**子句所需锁（PDF 102703）。
- **ADD COLUMN** 常量 DEFAULT → 元数据 only，不 rewrite，大表亦秒级（PDF 6521）；
  非常量（volatile，如 `clock_timestamp()`）DEFAULT → 逐行 UPDATE 填值（PDF 6526）。
- **SET NOT NULL** 默认全表扫描校验；若存在**valid CHECK** 证明无 NULL → 免扫描（PDF 102749）；
  `NOT VALID` 跳过扫描，留无效约束，后续 `VALIDATE CONSTRAINT` 补校验。
- **ALTER COLUMN TYPE**：存在隐式/赋值转换 → 在线转换；否则须 `USING`，通常触发 rewrite（PDF 6611/102740）。
- **CREATE INDEX CONCURRENTLY**（CIC）：不阻塞写，但**不能在事务块内**执行（PDF 108971）；
  第二阶段失败则留下 **invalid 索引**（`indisvalid=false`），且唯一索引在构建期可能误报唯一冲突（PDF 108960）。
  同一表同一时刻仅允许一个 concurrent index build；构建期禁止 schema 变更。
- 表 **rewrite / TRUNCATE 非 MVCC-safe**：rewrite 提交后，使用提交前快照的并发事务看到的表为空（PDF 34806）。
- DDL 多数可在事务块内执行；**例外**：`CREATE DATABASE`、`CREATE/DROP INDEX CONCURRENTLY`、
  `REINDEX CONCURRENTLY`、`ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` 的并发形等不可（PDF 108971/116738）。
- `ALTER TABLE ALL IN TABLESPACE` 批量迁移表/索引到新表空间（PDF 102536/100604）。
- `LOCK TABLE` 可显式取任意级锁；默认 ACCESS EXCLUSIVE（PDF 34439）。
- 并发 `UPDATE` 命中被改行时触发 **EvalPlanQual (EPQ) recheck**：重新评估更新计划是否符合当前行版本。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[transaction-state](../factors/transaction-state.md)（DDL 在事务内的合法性/约束时序） · [isolation-level](../factors/isolation-level.md)（快照与 EPQ 行为） · [data-volume](../factors/data-volume.md)（rewrite 耗时/采样）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（55006 归 A 容忍；40P01/55P03 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| DDL 类型 | ADD COLUMN / ALTER TYPE / SET DEFAULT / DROP DEFAULT / SET NOT NULL / DROP NOT NULL / ADD CONSTRAINT / DROP CONSTRAINT / DROP COLUMN / RENAME COLUMN / RENAME TABLE | Ch 5.7、ALTER TABLE |
| 锁模式（8 级） | ACCESS SHARE / ROW SHARE / ROW EXCLUSIVE / SHARE UPDATE EXCLUSIVE / SHARE / SHARE ROW EXCLUSIVE / EXCLUSIVE / ACCESS EXCLUSIVE | Ch 13.3.1（Table 13.2） |
| 是否 rewrite | 元数据 only / 在线转换（不 rewrite）/ 全表 rewrite / TRUNCATE-类 | PDF 6521/34806 |
| CONCURRENTLY | yes（CIC / DETACH CONCURRENTLY）/ no | PDF 108960/8107 |
| 并发 DML | SELECT / INSERT / UPDATE / DELETE / MERGE / SELECT FOR UPDATE | Ch 13.2 |
| 事务状态 | autocommit / 显式事务内 / 保存点嵌套 / aborted 后 / prepared | `factors/transaction-state.md` |
| 隔离级 | RC / RR / Serializable | `factors/isolation-level.md` |
| 数据量 | 空表 / 小 / 中 / 大（影响 rewrite 耗时与 EPQ 命中概率） | `factors/data-volume.md` |
| DEFAULT 性质（ADD COLUMN） | 常量 / volatile / 无 DEFAULT | PDF 6521–6526 |
| NOT NULL 校验路径 | 无 valid CHECK（全扫）/ 有 valid CHECK（免扫）/ NOT VALID | PDF 102749 |

## 3. 等价类与期望行为

### 3.1 ADD COLUMN × DEFAULT 性质

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ADD COLUMN | EC1 常量 DEFAULT 元数据 only | `ADD COLUMN c int DEFAULT 7` | 不 rewrite；并发 SELECT 立即可见新列旧值=7；秒级 |
| ADD COLUMN | EC2 非常量/volatile DEFAULT rewrite | `ADD COLUMN c timestamptz DEFAULT clock_timestamp()` | 逐行 UPDATE 填值；大表耗时长；持有 ACCESS EXCLUSIVE 期间阻塞一切 |

### 3.2 SET NOT NULL × 校验路径

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| SET NOT NULL | EC3 无 valid CHECK → 全表扫描 | 列无 CHECK，`SET NOT NULL` | 扫描全表；存在 NULL 则报 **23502**（not_null_violation，A 容忍） |
| SET NOT NULL | EC4 有 valid CHECK → 免扫描 | 已有 `CHECK (c IS NOT NULL)` valid | 跳过扫描；快速完成 |
| SET NOT NULL | NOT VALID 路径 | `SET NOT NULL NOT VALID` | 跳过扫描，留无效约束；`VALIDATE CONSTRAINT` 后补校验 |

### 3.3 ALTER COLUMN TYPE × rewrite

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ALTER TYPE | EC5 二进制兼容免 rewrite | `int4 → int8`（无）/ `varchar(n) → varchar(m> n)` | 在线转换；索引自动重建 |
| ALTER TYPE | EC6 不兼容 rewrite + USING | `text → int` 无隐式转换，须 `USING` | 全表 rewrite；持有 ACCESS EXCLUSIVE；并发 DML 全阻塞 |

### 3.4 CONCURRENTLY 路径

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| CREATE INDEX CONCURRENTLY | EC7 失败留 invalid 索引 | CIC 第二阶段失败（如唯一冲突） | 留下 `indisvalid=false` 索引；`DROP INDEX` 后可重建 |
| CREATE INDEX CONCURRENTLY | EC8 事务块内执行 | `BEGIN; CREATE INDEX CONCURRENTLY ...;` | 报错 **25001**（active_sql_transaction，A 容忍） |
| CONCURRENTLY 互斥 | EC9 同表第二个 CIC | 同表并发两个 CIC | 报 **55006**（object_in_use，A 容忍） |
| DETACH CONCURRENTLY | EC10 并发 DETACH | `ALTER TABLE ... DETACH PARTITION CONCURRENTLY` | 取 SHARE UPDATE EXCLUSIVE；期间分区仍可查 |

### 3.5 DDL × 并发 DML 可见性

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ALTER 期间 SELECT | EC11 旧快照见旧 schema | T1 BEGIN(RR) → T2 ADD COLUMN commit → T1 SELECT | T1 见旧 schema（无新列）；不阻塞 |
| ALTER 期间 SELECT | EC12 新语句见新 schema | T2 ADD COLUMN commit 后 T3 SELECT | T3 见新列 |
| ALTER 期间 INSERT/UPDATE | EC13 ACCESS EXCLUSIVE 阻塞 | T2 ADD COLUMN(volatile) 持锁 → T1 INSERT | T1 等待至 T2 提交/回滚；`lock_timeout` 触发 **55P03**（B 关注点） |
| rewrite 提交后旧快照 | EC14 表显空 | T1 BEGIN(RR) → T2 TRUNCATE/rewrite commit → T1 SELECT | T1 见空表（非 MVCC-safe，PDF 34806） |

### 3.6 EvalPlanQual recheck（并发 UPDATE）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| EPQ recheck | EC15 并发 UPDATE 命中改行 | T1 UPDATE r → T2 UPDATE r 提交 → T1 EPQ recheck | T1 按新行版本重新评估；不符合 WHERE 则跳过该行 |
| EPQ × rowmark pruning | EC16 rowmark 误裁 | UPDATE 含子查询 rangetable，并发 UPDATE 触发 EPQ | PG18.2 修复：旧版裁掉非关系 rangetable 的 rowmark 致错误结果（PDF 162766） |

### 3.7 锁冲突

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 锁模式 | EC17 ACCESS EXCLUSIVE 阻塞一切 | `ALTER TABLE ADD CONSTRAINT` 持锁 | 任何 SELECT(无 FOR)/INSERT/UPDATE/DELETE 等待 |
| 锁模式 | EC18 SHARE 允许读 | `CREATE INDEX`(非 CONCURRENTLY) | 并发 SELECT 可进行；INSERT/UPDATE/DELETE 等待 |
| NOWAIT | EC19 立即失败 | `SELECT FOR UPDATE NOWAIT` 遇 ALTER 持锁 | **55P03**（lock_not_available，B 关注点） |
| 死锁 | EC20 DDL 与 DML 反向锁序 | T1 ALTER→DML, T2 DML→ALTER | 死锁，一方 abort **40P01**（deadlock_detected，B 关注点） |

## 4. 边界值

- `lock_timeout` > 0 时锁等待超时 → **55P03**；为 0（默认）则无限等待。
- `deadlock_timeout`（默认 1 s）控制死锁检测唤醒。
- rewrite 大表耗时 → 持锁窗口长，并发 DML 长时间阻塞，`max_standby_streaming_delay` 可能触发备库取消。
- 并发会话数：CIC 同表仅 1 个；`max_connections` 上限。
- `max_prepared_transactions > 0` 方可用 `PREPARE TRANSACTION`（DDL 可进入 prepared 状态）。
- `ADD COLUMN` 常量 DEFAULT 的"元数据 only"边界：默认表达式须在**编译期可折叠为常量**（如 `now()` 不可折叠 → rewrite）。
- invalid 索引不会被规划器使用，但**唯一索引仍强制唯一性**（构建期失败后仍可能报冲突）。

## 5. 组合覆盖建议

- **DDL 类型 × 并发 DML × 锁模式**：7×6×8 全交叉成本过高，用 pairwise，但**危险组合必测**：
  - ALTER TYPE rewrite + 并发 UPDATE → EPQ recheck 路径（EC6×EC15/EC16）。
  - ADD COLUMN volatile DEFAULT + 并发 INSERT → 持锁阻塞（EC2×EC13）。
  - CIC + 崩溃/失败 → invalid 索引残留（EC7）。
  - SET NOT NULL 无 CHECK + 大表 → 全表扫描窗口（EC3×data-volume EC4）。
  - TRUNCATE/rewrite + RR 旧快照 → 表显空（EC14，易假阳性/假阴性回归点）。
- **CONCURRENTLY × 事务状态**：CIC 在事务块内必报 25001；DETACH CONCURRENTLY 在事务块内的合法性。
- **锁模式 × NOWAIT × 隔离级**：重点 55P03 与死锁 40P01 的 B 类回归。
- sqlancer 生成器约束：并发 DDL 期间 DML 的期望须区分"旧快照见旧 schema"（EC11）vs"新语句见新 schema"（EC12），
  避免将 EC14 的"表显空"误判为 oracle 失败。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | AFTER 触发器以**排队时角色**执行（非执行时角色） | DDL 改角色后 COMMIT 时触发器的权限语义；SECURITY DEFINER 例外 |
| PG 18 | **禁止 unlogged 分区表**（`ALTER TABLE SET [UN]LOGGED` 对分区表原为 no-op） | 建分区表 UNLOGGED / ALTER SET UNLOGGED 报错；子表不再被错误置为 unlogged |
| PG 18 | VACUUM/ANALYZE 处理继承子表（新 `ONLY` 恢复旧行为） | `VACUUM ONLY` 不递归子表；与 DDL 并发 vacuum 的锁交互 |
| PG 18.2 | 修复 rowmark 误裁：非关系 rangetable（子查询）的 rowmark 被错误裁剪，致 EPQ recheck 结果错误 | 并发 UPDATE × 含子查询的 UPDATE/DELETE → 结果正确性回归（EC16） |
| PG 18.2 | 修复 CIC 第二阶段失败后 invalid 唯一索引仍强制唯一性 | invalid 唯一索引行为边界；构建期 ON CONFLICT 误报 |
| PG 18 | NOT NULL 约束存入 `pg_constraint`（可命名/NO INHERIT/NOT VALID） | SET NOT NULL 元数据可见性；与 ADD COLUMN DEFAULT 的交互 |

## 7. 关联命令

- `references/table-definition.md`（CREATE TABLE / ALTER TABLE 子形式 / ADD COLUMN / SET NOT NULL / ALTER TYPE）
- `references/index-definition.md`（CREATE INDEX / CREATE INDEX CONCURRENTLY / invalid 索引 / REINDEX CONCURRENTLY）
- `references/maintenance.md`（LOCK TABLE / VACUUM / CLUSTER / 表 rewrite 触发条件）
- `references/transaction-control.md`（BEGIN/COMMIT/SAVEPOINT / 事务块内 DDL 合法性 / PREPARE TRANSACTION）

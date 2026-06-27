# DDL 与 DML 并发（DDL/DML Concurrency）

> 官方章节：GaussDB Online DDL（guide §7.12.6，行 76574–76643）、LOCK TABLE（guide §7.12.x，行 100025–100200）、ALTER TABLE 参考页、CREATE INDEX 参考页、online_ddl_cleanup()（guide 行 70368/80428）。
> 命令层面见 `references/ddl-syntax.md`（CREATE/ALTER TABLE、CREATE INDEX、TRUNCATE）、`references/dml-syntax.md`（并发 SELECT/INSERT/UPDATE/DELETE、SELECT FOR UPDATE）、`references/functions.md`（online_ddl_cleanup）。
> 本域是 sqlancer 生成器在并发会话下交替执行 DDL/DML 时的等价类与期望行为依据。与 `mvcc-concurrency.md` 互补：MVCC 域管"读不阻塞写"，本域管"DDL 锁层级 / Online DDL / 分布式 DDL 跨节点对并发 DML 的可见性与阻塞"。

> **风险评分**：变更率 4/5 × 缺陷密度 4/5 = 16/25（高）

## 1. 特性语义

GaussDB DDL/DML 并发在 PG 8 级表锁 + ALTER TABLE rewrite 模型上叠加 **Online DDL 关键字**
与**分布式 DDL 跨节点**两类差异，是并发回归的高发域。

- **8 级表锁**（PG 同构，guide 行 100042–100101）：ACCESS SHARE / ROW SHARE / ROW EXCLUSIVE /
  SHARE UPDATE EXCLUSIVE / SHARE / SHARE ROW EXCLUSIVE / EXCLUSIVE / ACCESS EXCLUSIVE；
  `LOCK TABLE` 默认取 **ACCESS EXCLUSIVE**（guide 行 100029）；锁自动获取并持有至事务结束。
- **ALTER TABLE 默认 ACCESS EXCLUSIVE**：多子句取最严子句所需锁（PG 同构）；
  GaussDB 通过 **`ONLINE` 关键字**对部分子句降级锁，减少业务阻塞（guide §7.12.6，行 76580）。
- **Online DDL 支持范围**（guide 行 76585–76643，表 7-251）：
  - **元数据 only（无锁/短锁）**：修改列类型（部分）、增删列默认值、增删列、改列名、改 ENUM/SET 列定义、
    增删表空间、改表所属空间 —— 多数通过 `ONLINE` 关键字实现。
  - **需重建数据（长锁/ONLINE 降级）**：改列类型（部分需重建）、改列长度/精度、增删 CHECK/NOT NULL/UNIQUE 约束、
    增 NOT NULL/唯一约束时需 `ONLINE` 关键字。
  - **VACUUM FULL**：以 `online$$ddl$$[hash]` 模式持锁，执行前后与持锁期均加载数据（guide 行 105392）。
- **Online DDL 清理**：`online_ddl_cleanup('schema','table')` 手动清理 DDL 残留；未清理可能致 VACUUM FULL
  终止或未知错误（guide 行 70368/80428/105468）；GUC `enable_online_ddl` / `enable_online_ddl_waitlock`
  控制是否启用与等锁行为（guide 行 181565/192241）。
- **ADD COLUMN 常量 DEFAULT**：元数据 only，不 rewrite（PG 同构）；非常量/volatile DEFAULT 逐行填值。
- **SET NOT NULL**：默认全表扫描；有 valid CHECK 可免扫描；`NOT VALID` 跳过扫描后续 `VALIDATE CONSTRAINT` 补校验。
- **ALTER COLUMN TYPE**：二进制兼容免 rewrite；不兼容须 `USING` 触发 rewrite。
- **CREATE INDEX CONCURRENTLY**（CIC）：不阻塞写，不可在事务块内（PG 同构）；失败留 invalid 索引。
- **TRUNCATE / rewrite 非 MVCC-safe**：提交后旧快照见空表（PG 同构，guide 行 195892/34806）。
- **分布式 DDL 跨节点**：分布式表 DDL（ALTER/CREATE INDEX/TRUNCATE）跨节点执行，锁与数据重建在
  各 datanode 上进行；跨节点一致性由 2PC 保证（与 `distributed.md` 联动）；`xc_maintenance_mode` 影响
  锁获取范围（guide 行 100038）。
- **EPQ recheck**：并发 UPDATE 命中被改行触发重新评估（PG 同构）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[transaction-state](../factors/transaction-state.md)（DDL 在事务内合法性/约束时序） · [isolation-level](../factors/isolation-level.md)（快照与 EPQ） · [data-volume](../factors/data-volume.md)（rewrite 耗时/采样） · [lock-mode](../factors/lock-mode.md)（8 级锁） · [schema-evolution](../factors/schema-evolution.md) · [distribute-strategy](../factors/distribute-strategy.md)（单节点 vs 跨节点 DDL） · [storage-engine](../factors/storage-engine.md)（Ustore 索引差异）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（55006 归 A 容忍；40P01/55P03 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| DDL 类型 | ADD COLUMN / ALTER TYPE / SET/DROP DEFAULT / SET/DROP NOT NULL / ADD/DROP CONSTRAINT / DROP/RENAME COLUMN / RENAME TABLE / TRUNCATE / VACUUM FULL | guide §7.12.6、ALTER TABLE |
| 锁模式（8 级） | ACCESS SHARE → ACCESS EXCLUSIVE | guide 行 100042–100101 |
| ONLINE 关键字 | 有 / 无 | guide §7.12.6 |
| 是否 rewrite | 元数据 only / 在线转换（不 rewrite）/ 全表 rewrite / TRUNCATE-类 | guide 行 76585–76643 |
| DEFAULT 性质 | 常量 / volatile / 无 DEFAULT | guide 行 76592 |
| NOT NULL 校验路径 | 无 valid CHECK（全扫）/ 有 valid CHECK（免扫）/ NOT VALID | guide 行 76633 |
| CONCURRENTLY | yes（CIC）/ no | guide §CREATE INDEX |
| 并发 DML | SELECT / INSERT / UPDATE / DELETE / SELECT FOR UPDATE | guide §13.2 |
| 事务状态 | autocommit / 显式事务内 / 保存点 / aborted / prepared | `factors/transaction-state.md` |
| 隔离级 | RC / RR / Serializable(降级RR) | `factors/isolation-level.md` |
| 数据量 | 空 / 小 / 中 / 大 | `factors/data-volume.md` |
| 分布式 | 单节点 / 跨节点（datanode 多节点） | `factors/distribute-strategy.md` |
| online_ddl_cleanup | 已清理 / 未清理 | guide 行 70368/80428 |
| xc_maintenance_mode | on / off | guide 行 100038 |

## 3. 等价类与期望行为

### 3.1 ADD COLUMN × DEFAULT 性质

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ADD COLUMN | EC1 常量 DEFAULT 元数据 only | `ADD COLUMN c int DEFAULT 7` | 不 rewrite；并发 SELECT 立即可见新列旧值=7；秒级 |
| ADD COLUMN | EC2 非常量/volatile DEFAULT rewrite | `ADD COLUMN c timestamptz DEFAULT clock_timestamp()` | 逐行 UPDATE 填值；持 ACCESS EXCLUSIVE 期间阻塞 |

### 3.2 SET NOT NULL × 校验路径

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| SET NOT NULL | EC3 无 valid CHECK → 全表扫描 | 列无 CHECK，`SET NOT NULL` | 扫描全表；存在 NULL 报 **23502**（A 容忍） |
| SET NOT NULL | EC4 有 valid CHECK → 免扫描 | 已有 `CHECK (c IS NOT NULL)` valid | 跳过扫描；快速完成 |
| SET NOT NULL | NOT VALID 路径 | `SET NOT NULL NOT VALID` | 跳过扫描留无效约束；`VALIDATE CONSTRAINT` 补校验 |

### 3.3 ALTER COLUMN TYPE × rewrite

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ALTER TYPE | EC5 二进制兼容免 rewrite | `varchar(n) → varchar(m>n)` | 在线转换；索引自动重建 |
| ALTER TYPE | EC6 不兼容 rewrite + USING | `text → int` 须 `USING` | 全表 rewrite；持 ACCESS EXCLUSIVE；并发 DML 全阻塞 |

### 3.4 ONLINE 关键字（GaussDB 独有）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ONLINE 降级锁 | EC7 ONLINE 加列默认值 | `ALTER TABLE t ADD COLUMN c int DEFAULT 7 ONLINE` | 元数据 only；业务中断小（guide 行 76592） |
| ONLINE 增约束 | EC8 ONLINE 加 NOT NULL/唯一 | `ADD CONSTRAINT ... NOT NULL ONLINE` | 需 ONLINE 关键字降级锁；否则长锁（guide 行 76633） |
| ONLINE 不支持项 | EC9 改 ENUM/SET 列定义 | `ALTER COLUMN ... MODIFY ENUM` | 视版本，部分需重建（guide 行 76608） |
| online_ddl_cleanup | EC10 未清理残留 | DDL 后未调 `online_ddl_cleanup` | 后续 VACUUM FULL 可能终止/未知错误（guide 行 80428/105468） |

### 3.5 CONCURRENTLY 路径

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| CREATE INDEX CONCURRENTLY | EC11 失败留 invalid 索引 | CIC 第二阶段失败 | 留 `indisvalid=false` 索引；DROP 后可重建 |
| CREATE INDEX CONCURRENTLY | EC12 事务块内执行 | `BEGIN; CREATE INDEX CONCURRENTLY ...;` | 报错 **25001**（A 容忍） |
| CONCURRENTLY 互斥 | EC13 同表第二个 CIC | 同表并发两个 CIC | 报 **55006**（A 容忍） |

### 3.6 DDL × 并发 DML 可见性

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ALTER 期间 SELECT | EC14 旧快照见旧 schema | T1 BEGIN(RR) → T2 ADD COLUMN commit → T1 SELECT | T1 见旧 schema；不阻塞 |
| ALTER 期间 SELECT | EC15 新语句见新 schema | T2 ADD COLUMN commit 后 T3 SELECT | T3 见新列 |
| ALTER 期间 INSERT/UPDATE | EC16 ACCESS EXCLUSIVE 阻塞 | T2 ADD COLUMN(volatile) 持锁 → T1 INSERT | T1 等待至 T2 提交/回滚；`lock_timeout` 触发 **55P03**（B） |
| rewrite 提交后旧快照 | EC17 表显空 | T1 BEGIN(RR) → T2 TRUNCATE/rewrite commit → T1 SELECT | T1 见空表（非 MVCC-safe，guide 行 195892） |

### 3.7 分布式 DDL 跨节点

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 跨节点 ALTER | EC18 多 datanode DDL | 分布式表 ALTER TYPE rewrite | 各 datanode 重建；2PC 保证原子；任一节点失败回滚 |
| 跨节点 TRUNCATE | EC19 | 分布式表 TRUNCATE | 全节点取 ACCESS EXCLUSIVE；旧快照见空（EC17 同构） |
| xc_maintenance_mode | EC20 维护模式 | xc_maintenance_mode=on | 系统取 ACCESS EXCLUSIVE 范围变更（guide 行 100038） |

### 3.8 锁冲突 / 死锁 / EPQ

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 锁模式 | EC21 ACCESS EXCLUSIVE 阻塞一切 | `ALTER TABLE ADD CONSTRAINT` 持锁 | 任何 SELECT(无 FOR)/INSERT/UPDATE/DELETE 等待 |
| 锁模式 | EC22 SHARE 允许读 | `CREATE INDEX`(非 CONCURRENTLY) | 并发 SELECT 可进行；INSERT/UPDATE/DELETE 等待 |
| NOWAIT | EC23 立即失败 | `SELECT FOR UPDATE NOWAIT` 遇 ALTER 持锁 | **55P03**（B 关注点） |
| 死锁 | EC24 DDL 与 DML 反向锁序 | T1 ALTER→DML, T2 DML→ALTER | 死锁，一方 abort **40P01**（B 关注点） |
| EPQ recheck | EC25 并发 UPDATE 命中改行 | T1 UPDATE r → T2 UPDATE r 提交 → T1 EPQ recheck | 按新行版本重新评估；不符合 WHERE 则跳过 |

## 4. 边界值

- `lock_timeout` > 0 时锁等待超时 → **55P03**；为 0（默认）无限等待。
- `deadlock_timeout` 控制死锁检测唤醒。
- rewrite 大表耗时 → 持锁窗口长，`max_standby_streaming_delay` 可能触发备库取消。
- 并发会话数：CIC 同表仅 1 个；`max_connections` 上限。
- `max_prepared_transactions > 0` 方可让 DDL 进入 prepared 状态（跨节点 2PC）。
- ADD COLUMN 常量 DEFAULT 的"元数据 only"边界：默认表达式须编译期可折叠为常量（`now()` 不可折叠 → rewrite）。
- `enable_online_ddl` / `enable_online_ddl_waitlock`：控制 Online DDL 启用与等锁行为（guide 行 181565/192241）。
- online_ddl_cleanup 边界：DDL 后未清理 → 后续 VACUUM FULL 风险（guide 行 105468）。
- invalid 索引不被规划器使用，但唯一索引仍强制唯一性。

## 5. 组合覆盖建议

- **DDL 类型 × 并发 DML × 锁模式**：全交叉成本过高，用 pairwise，但**危险组合必测**：
  - ALTER TYPE rewrite + 并发 UPDATE → EPQ recheck（EC6×EC25）。
  - ADD COLUMN volatile DEFAULT + 并发 INSERT → 持锁阻塞（EC2×EC16）。
  - CIC + 崩溃/失败 → invalid 索引残留（EC11）。
  - SET NOT NULL 无 CHECK + 大表 → 全表扫描窗口（EC3×data-volume）。
  - TRUNCATE/rewrite + RR 旧快照 → 表显空（EC17，假阳性/假阴性高发点）。
- **ONLINE 关键字 × DDL 子句**（GaussDB 独有）：ONLINE 加列默认值（EC7）、ONLINE 增约束（EC8）、
  不支持项（EC9）、online_ddl_cleanup 残留（EC10）。
- **分布式 DDL × 跨节点 × 2PC**：跨节点 ALTER/TRUNCATE 原子性（EC18/EC19）；与 `distributed.md` 联动。
- **CONCURRENTLY × 事务状态**：CIC 在事务块内必报 25001。
- **锁模式 × NOWAIT × 隔离级**：重点 55P03 与死锁 40P01 的 B 类回归。
- sqlancer 生成器约束：并发 DDL 期间 DML 期望须区分"旧快照见旧 schema"（EC14）vs"新语句见新 schema"（EC15），
  避免将 EC17"表显空"误判为 oracle 失败。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| guide 2026 | Online DDL ONLINE 关键字支持矩阵（表 7-251，行 76585） | ONLINE 降级锁 vs 长锁；支持项边界 |
| guide 2026 | online_ddl_cleanup() 手动清理 + enable_online_ddl/waitlock GUC | 残留清理；VACUUM FULL 终止风险 |
| guide 2026 | VACUUM FULL 以 online$$ddl$$[hash] 模式持锁 | VACUUM FULL 与并发 DDL 锁交互 |
| guide 2026 | 分布式 DDL 跨节点 + 2PC 原子性 | 跨节点 ALTER/TRUNCATE 回滚正确性 |
| 后续 | Online DDL 支持项扩展、跨引擎在线转换（暂不支持） | 支持矩阵完整性；storage_type 切换 |

## 7. 关联命令

- `references/ddl-syntax.md`（CREATE/ALTER TABLE 子形式 / ADD COLUMN / SET NOT NULL / ALTER TYPE / TRUNCATE / CREATE INDEX / CREATE INDEX CONCURRENTLY / ONLINE 关键字 / VACUUM FULL）
- `references/dml-syntax.md`（LOCK TABLE / SELECT FOR UPDATE NOWAIT / 并发 SELECT/INSERT/UPDATE/DELETE / EPQ recheck 路径 / BEGIN-COMMIT 事务块内 DDL 合法性 / PREPARE TRANSACTION 跨节点）
- `references/functions.md`（`online_ddl_cleanup('schema','table')` / online_ddl_status / online_ddl_lock_tag）
- 系统视图：`PGXC_NODE`（分布式节点）、`pg_locks`（锁模式观测）、`pg_index`（indisvalid）
- 关联域：`mvcc-concurrency.md`（rewrite 非 MVCC-safe / EPQ / 隔离级）、`distributed.md`（跨节点 DDL/2PC）、`storage-engine.md`（Ustore 索引重建差异）

# DDL 与 DML 并发（DDL/DML Concurrency）

> 官方章节：Ch 15.1.9 ALTER TABLE（PDF 第 117523 行起，ALGORITHM/LOCK 子句）、Ch 17.12 InnoDB and Online DDL（17.12.1 Online DDL Operations / 17.12.2 Performance and Concurrency / 17.12.3 Space Requirements / 17.12.7 Failure Conditions / 17.12.8 Limitations）、Ch 10.11.4 Metadata Locking。
> 本域是 sqlancer 生成器在并发会话下交替执行 DDL/DML 时的等价类与期望行为依据。
> 与 `mvcc-concurrency.md` 互补：MVCC 域管"InnoDB 行锁/gap 锁与一致性读"，本域管"**Online DDL 的 ALGORITHM/LOCK 选择**及其对并发 DML 的阻塞/可见性/失败回滚"。

> **风险评分**：变更率 4/5 × 缺陷密度 4/5 = 16/25（高）

## 1. 特性语义

MySQL（InnoDB）的 `ALTER TABLE` 通过 **Online DDL** 控制并发：以 `ALGORITHM`（DEFAULT/INSTANT/INPLACE/COPY）选择执行策略，以 `LOCK`（DEFAULT/NONE/SHARED/EXCLUSIVE）声明可接受的并发级别。与 PostgreSQL 的"表锁层级 + CONCURRENTLY 二元开关"不同，MySQL 把**算法**与**锁级别**正交化，且 8.0 起引入 **INSTANT**（元数据 only）。

关键事实（PDF 117759 / 117762 / 117777 / 117800 / 117859 / 151816 / 151844 / 151851 / 85514 / 85535）：
- **ALGORITHM 三档**（PDF 117759-117762）：
  - `INSTANT`：仅改数据字典元数据；取**短暂独占元数据锁**；不重建表、不复制数据、**不阻塞并发 DML/查询**。
  - `INPLACE`：避免复制表数据但可能**原地重建**；准备/执行期取短暂独占元数据锁；**通常允许并发 DML**。
  - `COPY`：复制表数据到临时表；**禁止并发 DML**（等同 LOCK=SHARED 的下限），但允许并发查询。
- **默认算法回退链**：省略 ALGORITHM 时按 `INSTANT → INPLACE → COPY` 顺序回退（PDF 117777）；`ALGORITHM=DEFAULT` 等同省略。
- **LOCK 子句**：`LOCK=NONE` 允许并发 DML 与查询；`LOCK=SHARED` 允许查询禁 DML；`LOCK=EXCLUSIVE` 全阻塞。
  `ALGORITHM=INSTANT` 仅允许 `LOCK=DEFAULT`（PDF 117907）。指定 `ALGORITHM=COPY` 或开启 `old_alter_table` 强制走 COPY。
- **Online DDL 失败条件**（§17.12.7，PDF 151816-151835）：
  - ALGORITHM/LOCK 与操作不兼容 → 报错回滚（如 `ERROR 1846 (0A000): ALGORITHM=INPLACE is not supported`，PDF 151866）。
  - 等待独占元数据锁超时 → 失败（`lock_wait_timeout`，默认 31536000s）。
  - 并发 DML 产生的在线日志超过 `innodb_online_alter_log_max_size` → **DB_ONLINE_LOG_TOO_BIG** 失败，回滚未提交并发 DML（PDF 151730）。
  - 并发 DML 写入与新定义冲突（如建唯一索引期间插入重复值 / 建主键期间插 NULL）→ **末尾应用日志时失败**，ALTER 回滚，并发 DML 仍以其结果为准（PDF 151830-151835）。
- **元数据锁（MDL）**（§10.11.4，PDF 85514-85535）：DDL 在准备/末尾阶段需**独占 MDL**，须等待持有 MDL 的事务提交/回滚；长事务会令 Online DDL 阻塞甚至超时。MDL 逐个获取并做死锁检测（PDF 85420）。DDL 失败前已获取的 MDL 会在语句失败时释放（PDF 85535）。
- **INSTANT ADD/DROP COLUMN**（8.0.12+ ADD；8.4 DROP 默认 INSTANT）：每次 INSTANT 增删列产生新 row version，`INNODB_TABLES.TOTAL_ROW_VERSIONS` 跟踪；上限 64（PDF 151066），超限报 `ERROR 4092` 要求 COPY/INPLACE 重建（PDF 151070）。重建类操作（OPTIMIZE TABLE / 表重建 ALTER）会重置为 0。
- **INSTANT 限制**（PDF 151028-151046）：不能与不支持 INSTANT 的子句同语句；ROW_FORMAT=COMPRESSED / 含 FULLTEXT 索引 / 数据字典表空间 / 临时表不支持（临时表仅 COPY）；行大小超限报 `ERROR 4092`；内部列数 > 1022 报 `ERROR 4158`；功能索引列不能 INSTANT DROP。
- **各操作的算法支持矩阵**（§17.12.1，PDF 150842 起）：
  - 建二级索引：非 INSTANT，INPLACE，不重建表，**允许并发 DML**（PDF 150845/150870）。
  - 删索引：非 INSTANT，INPLACE，不重建表，允许并发 DML（PDF 150849/150885）。
  - ADD COLUMN：**INSTANT（默认）**，INPLACE（重建表），允许并发 DML（除 auto-increment 列，须 INPLACE+LOCK≥SHARED）（PDF 150977/151079）。
  - DROP COLUMN：**INSTANT（默认）**，INPLACE（重建表），允许并发 DML（PDF 150980）。
  - RENAME COLUMN / 改列默认 / 改 ENUM/SET 定义 / 改索引类型：INSTANT 支持（PDF 150983/150989/151020/150864）。
  - 改列数据类型：**非 INSTANT 非 INPLACE**，仅 COPY，重建表，禁并发 DML（PDF 150993）。
  - 扩 VARCHAR 长度：INPLACE，不重建，允许并发 DML（PDF 150997）。
  - 加主键：INPLACE（重建表），允许并发 DML（受 NOT NULL 转换限制）（PDF 150909/150918）。
  - 删主键：**仅 COPY**，禁并发 DML（PDF 150911）。
  - 加 FULLTEXT 索引：INPLACE，首个会重建表，**禁并发 DML**（PDF 150853）。
  - 加 SPATIAL 索引：INPLACE，禁并发 DML（PDF 150856）。
- **行版本边界**：INSTANT 增删列后行带版本标记；超过 64 个 row version 后 INSTANT 增删被拒（PDF 151066-151071）。
- **临时表**：建索引复制表；`LOCK=NONE` 在有 `ON...CASCADE/SET NULL` 外键的表上**不允许**（PDF 151842）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [lock-mode](../factors/lock-mode.md) — MDL 独占/共享 + InnoDB 行锁层级
> - [transaction-state](../factors/transaction-state.md) — Online DDL 等待持有 MDL 的事务提交
> - [concurrency-degree](../factors/concurrency-degree.md) — 单会话 / 2 并发 / 多并发
> - [data-volume](../factors/data-volume.md) — 重建/复制耗时与在线日志溢出概率
> - [storage-engine](../factors/storage-engine.md) — InnoDB（支持 Online DDL）vs 其他引擎降级
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（0A000 归 A 容忍；HY000/1205/1846 归 B 关注点）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| ALGORITHM | DEFAULT / INSTANT / INPLACE / COPY | §15.1.9（PDF 117523） |
| LOCK | DEFAULT / NONE / SHARED / EXCLUSIVE | §15.1.9（PDF 117541） |
| 是否重建表 | 元数据 only(INSTANT) / 原地不重建(INPLACE) / 原地重建(INPLACE rebuild) / 复制重建(COPY) | §17.12.1 矩阵 |
| 是否允许并发 DML | yes(INSTANT/INPLACE+NONE) / no(COPY / FULLTEXT/SPATIAL / 改类型) | §17.12.1 矩阵 |
| DDL 操作 | ADD COLUMN / DROP COLUMN / RENAME COLUMN / ADD INDEX / DROP INDEX / ADD PK / DROP PK / CHANGE/MODIFY 列类型 / 扩 VARCHAR / ADD FULLTEXT / ADD SPATIAL / 改默认 / 改 ENUM-SET | §17.12.1 |
| 并发 DML | SELECT / INSERT / UPDATE / DELETE / SELECT...FOR UPDATE | §17.7 |
| 事务状态 | autocommit / 显式事务内（持 MDL）/ 长事务阻塞 DDL | `factors/transaction-state.md` |
| 数据量 | 空表 / 小 / 中 / 大（影响重建耗时与在线日志溢出） | `factors/data-volume.md` |
| row version 数 | 0 / <64 / =64（INSTANT 增删被拒） | §17.12.1（PDF 151066） |
| 在线日志上限 | `innodb_online_alter_log_max_size`（默认 128MB）是否被并发 DML 超出 | §17.12.3（PDF 151730） |
| INSTANT 限制触发 | ROW_FORMAT=COMPRESSED / FULLTEXT 索引 / 临时表 / 行大小超限 / 列数 >1022 | §17.12.1（PDF 151028） |

## 3. 等价类与期望行为

### 3.1 INSTANT 操作（元数据 only）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ADD COLUMN | EC1 INSTANT ADD COLUMN（8.0.12+） | `ALTER TABLE t ADD COLUMN c INT, ALGORITHM=INSTANT` | 仅改元数据；并发 DML/查询不阻塞；秒级；`TOTAL_ROW_VERSIONS` +1；旧行新列取 DEFAULT |
| DROP COLUMN | EC2 INSTANT DROP COLUMN（8.4 默认） | `ALTER TABLE t DROP COLUMN c, ALGORITHM=INSTANT` | 元数据 only；不阻塞并发 DML；row version +1；列逻辑删除（重建时物理清除） |
| RENAME COLUMN / 改默认 / 改 ENUM-SET 末尾追加 | EC3 INSTANT 元数据操作 | `ALTER TABLE t RENAME COLUMN a TO b` | 仅元数据；不阻塞；旧行立即可见新名/新默认 |
| row version 上限 | EC4 达 64 个 row version 后 INSTANT 被拒 | 已 64 次 INSTANT 增删列后再 ADD COLUMN INSTANT | `ERROR 4092` 要求 COPY/INPLACE 重建（A 容忍） |

### 3.2 INPLACE 在线操作（不阻塞 DML）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ADD INDEX | EC5 INPLACE 建二级索引 | `ALTER TABLE t ADD INDEX k(c), ALGORITHM=INPLACE, LOCK=NONE` | 不重建表；并发 INSERT/UPDATE/DELETE 不阻塞；索引含提交时已提交数据；末尾应用在线日志 |
| DROP INDEX | EC6 INPLACE 删索引 | `ALTER TABLE t DROP INDEX k, ALGORITHM=INPLACE, LOCK=NONE` | 不重建表；并发 DML 不阻塞 |
| 扩 VARCHAR | EC7 INPLACE 扩长度 | `VARCHAR(50)→VARCHAR(100)` | 不重建表；允许并发 DML（长度变更在元数据层） |
| ADD PK | EC8 INPLACE 加主键 | `ADD PRIMARY KEY(c), ALGORITHM=INPLACE, LOCK=NONE` | 原地重建表；允许并发 DML；列转 NOT NULL 受限；strict 模式下列含 NULL 则失败 |

### 3.3 COPY / 重建（阻塞 DML）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 改列类型 | EC9 COPY 改类型 | `MODIFY c BIGINT`（无隐式转换） | 仅 COPY；重建表；禁并发 DML；并发查询可进行（LOCK=SHARED 下限） |
| DROP PK | EC10 COPY 删主键 | `DROP PRIMARY KEY` | 仅 COPY；禁并发 DML |
| ADD FULLTEXT | EC11 INPLACE 但禁 DML | `ADD FULLTEXT INDEX(c)` | INPLACE 重建（首个）；禁并发 DML；LOCK=NONE 不允许 |
| ADD SPATIAL | EC12 INPLACE 但禁 DML | `ADD SPATIAL INDEX(g)` | INPLACE；禁并发 DML |
| 强制 COPY | EC13 old_alter_table/ALGORITHM=COPY | 对本可 INPLACE 的操作指定 COPY | 复制表；禁并发 DML；并发查询允许 |

### 3.4 LOCK 级别与并发度

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| LOCK=NONE | EC14 允许并发 DML | `ADD INDEX k(c), LOCK=NONE` | 并发 INSERT/UPDATE/DELETE 不阻塞；仅末尾短暂独占 MDL |
| LOCK=SHARED | EC15 允许查询禁 DML | `LOCK=SHARED` | 并发 SELECT 可进行；并发 INSERT/UPDATE/DELETE 等待 |
| LOCK=EXCLUSIVE | EC16 全阻塞 | `LOCK=EXCLUSIVE` | 任何 SELECT/INSERT/UPDATE/DELETE 等待至 DDL 结束 |
| LOCK 与 ALGORITHM 冲突 | EC17 INSTANT 仅许 DEFAULT | `ALGORITHM=INSTANT, LOCK=NONE` | 报错（A 容忍）；INSTANT 操作 LOCK 只能 DEFAULT |
| 外键限制 | EC18 CASCADE 表禁 NONE | 表有 `ON DELETE CASCADE` 外键，`LOCK=NONE` | 报错；不允许 LOCK=NONE（A 容忍） |

### 3.5 Online DDL 失败与回滚

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| ALGORITHM 不支持 | EC19 INPLACE 不支持 | 对改列类型指定 `ALGORITHM=INPLACE` | `ERROR 1846 (0A000)` 建议 COPY（A 容忍） |
| 在线日志溢出 | EC20 DB_ONLINE_LOG_TOO_BIG | 大量并发 DML 超过 `innodb_online_alter_log_max_size` | ALTER 失败回滚；未提交并发 DML 回滚（B 关注点） |
| 并发 DML 与新定义冲突 | EC21 建唯一索引期插重复值 | 建唯一索引时并发 INSERT 重复值 | 末尾应用日志时报 `ERROR 1062 (23000) Duplicate entry`；ALTER 回滚，并发 DML 结果保留（B 关注点） |
| MDL 等待超时 | EC22 长事务持 MDL | 长事务持 MDL，另一会话 ALTER 等独占 MDL 超时 | `lock_wait_timeout` 触发失败（B 关注点） |
| INSTANT 限制 | EC23 COMPRESSED/FULLTEXT/临时表 | ROW_FORMAT=COMPRESSED 表 ADD COLUMN INSTANT | 报错降级 INPLACE/COPY（A 容忍） |
| 行大小超限 | EC24 INSTANT 增列致行超 max | 增列后 max row size 超限 | `ERROR 4092` 建议 INPLACE/COPY（A 容忍） |

### 3.6 DDL × 并发 DML 可见性

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| INSTANT 后立即可见 | EC25 新列即时可见 | T1 ADD COLUMN INSTANT 提交 → T2 SELECT | T2 立即见新列；旧行新列=DEFAULT |
| INPLACE 期间 DML | EC26 并发写不阻塞 | T1 ADD INDEX INPLACE → T2 INSERT | T2 不阻塞；新行进入在线日志，末尾并入索引 |
| COPY 期间 DML | EC27 并发写阻塞 | T1 MODIFY 类型 COPY → T2 INSERT | T2 等待至 T1 提交/回滚 |
| 末尾独占 MDL | EC28 短暂阻塞 | INPLACE 末尾应用日志阶段取独占 MDL | 并发 DML 在末尾短暂等待 |

### 3.7 锁冲突与死锁

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| MDL 死锁 | EC29 DDL 与 DML 反向锁序 | T1 持 MDL→ALTER 等，T2 DML 等 MDL | 死锁检测回滚 victim |
| MDL 逐个获取 | EC30 语句级 MDL 顺序 | 多表 ALTER 的 MDL 获取顺序 | 按 server 内部顺序逐个获取并做死锁检测（PDF 85420） |

## 4. 边界值

- `lock_wait_timeout`（默认 31536000s）控制 MDL 等待超时；超时 → DDL 失败（B 关注点）。
- `innodb_online_alter_log_max_size`（默认 128MB）：在线日志上限，超限 → DB_ONLINE_LOG_TOO_BIG（PDF 151730）。
- `innodb_lock_wait_timeout`（默认 50s）：行锁等待超时 → `ER_LOCK_WAIT_TIMEOUT 1205`（与本域末尾独占阶段的行锁交互）。
- `old_alter_table=ON`：强制 COPY（与 ALGORITHM 子句冲突时 ALGORITHM 优先，PDF 117806-117808）。
- row version 上限 64（PDF 151066）；超限 INSTANT 增删被拒，需重建表重置。
- INSTANT 列数上限：内部表示 ≤ 1022 列（PDF 151040）。
- 临时表仅支持 ALGORITHM=COPY（PDF 151034/151841）。
- `LOCK=NONE` 在有 `ON...CASCADE/SET NULL` 外键的表上不允许（PDF 151842）。
- 在线日志末尾应用阶段：可能遇 `ERROR 1062 Duplicate entry`，即便重复是临时性、会被后续日志回退（PDF 151852-151857）——sqlancer 须将此归 B 关注点而非 oracle 失败。
- Online DDL 不可暂停/限流；失败回滚代价高；大表长 DDL 致复制延迟（PDF 151868-151876）。

## 5. 组合覆盖建议

- **操作 × ALGORITHM × LOCK × 并发 DML**：全交叉成本过高，用 pairwise，但**危险组合必测**：
  - 改列类型 COPY + 并发 INSERT → 阻塞（EC9×EC27）。
  - 建唯一索引 INPLACE + 并发 INSERT 重复值 → 末尾 1062 回滚（EC5×EC21）。
  - 大表 ADD INDEX INPLACE + 大量并发 DML → 在线日志溢出（EC20）。
  - INSTANT ADD COLUMN ×64 后再 INSTANT → 4092 拒绝（EC4）。
  - 长事务持 MDL + ALTER → MDL 超时（EC22）。
- **ALGORITHM × 不支持降级**：改类型 INPLACE 报 1846（EC19）；FULLTEXT/SPATIAL 虽 INPLACE 但禁 DML（EC11/EC12）。
- **LOCK × 外键限制**：CASCADE 表 LOCK=NONE 报错（EC18）。
- **INSTANT 限制矩阵**：COMPRESSED / FULLTEXT / 临时表 / 行超限 / 列数超限 全覆盖（EC23/EC24）。
- sqlancer 生成器约束：
  - DDL 期间 DML 的期望须区分"INSTANT 立即可见"（EC25）vs"INPLACE 末尾并入"（EC26）vs"COPY 阻塞"（EC27），避免误判 oracle。
  - 建唯一索引期间并发写重复值导致的 `1062` 属 EC21，须归 B 关注点（DDL 回滚而 DML 保留），不能当作 oracle 不一致。
  - 在线日志溢出 DB_ONLINE_LOG_TOO_BIG 与 MDL 超时属环境相关，归 B 关注点。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0.12 | 引入 **INSTANT ADD COLUMN**（元数据 only，不锁） | ADD COLUMN INSTANT 不阻塞并发 DML；row version 机制 |
| 8.0 | Online DDL 全面改进：默认算法回退链 INSTANT→INPLACE→COPY；ALGORITHM/LOCK 正交化 | 默认算法选择；省略 ALGORITHM 时的回退行为 |
| 8.0.29 | INSTANT ADD COLUMN 支持任意位置（不止末尾） | ADD COLUMN FIRST/AFTER 配合 INSTANT |
| 8.4 | **DROP COLUMN 默认 INSTANT**；更多操作支持 INSTANT（RENAME COLUMN/改默认/改 ENUM-SET/改索引类型/RENAME TABLE） | DROP COLUMN INSTANT；row version 累积与上限 |
| 8.4 | `innodb_ddl_buffer_size` / `innodb_ddl_threads` / `innodb_parallel_read_threads` 并行 DDL | 大表 ADD INDEX 的并行扫描/排序路径 |
| 8.4 | row version 上限 64（9.1 起 255） | 累积 INSTANT 增删列达上限后的 4092 降级 |

## 7. 关联命令

- `references/ddl-dml.md`（ALTER TABLE 语法 / ALGORITHM / LOCK / ADD COLUMN / DROP COLUMN / ADD INDEX）
- `references/ddl-dml-extended.md`（CREATE INDEX / DROP INDEX / RENAME TABLE / OPTIMIZE TABLE 表重建映射）
- `references/innodb-system-tables.md`（INNODB_TABLES.TOTAL_ROW_VERSIONS / INNODB_COLUMNS 元数据）
- `references/transaction-locking.md`（lock_wait_timeout / innodb_lock_wait_timeout / MDL 语义 / 死锁检测）
- `domains/innodb-locking.md`（行锁/gap 锁与 DDL 末尾独占阶段的交互）
- `domains/mvcc-concurrency.md`（一致性读与 DDL 可见性的互补）

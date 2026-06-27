# 崩溃恢复与鲁棒性 / Crash Recovery & Robustness

> 官方章节：Ch 17.6.4 Doublewrite Buffer（PDF 第 145606 行）+ 17.6.5 Redo Log（145684）+
> 17.6.6 Undo Logs（145990）+ 17.18.2 InnoDB Recovery（158652）+ 17.20.3 Forcing InnoDB Recovery（158912）。
> 系统变量见 `references/innodb-system-tables.md`；FLUSH/SET GLOBAL 见 `references/utility-statements.md`；
> 事务/XA 见 `references/transaction-locking.md`。
>
> 本域聚焦 InnoDB 在异常宕机、页撕裂、两阶段提交断裂、redo/undo 一致性等场景下的**崩溃/数据丢失/损坏**风险，
> 是 sqlancer 随机宕机注入与持久性 oracle 的回归基线。MyISAM 无崩溃恢复，单列对照。

> **风险评分**：变更率 4/5 × 缺陷密度 5/5 = 20/25（高）

## 1. 特性语义

InnoDB 的崩溃恢复建立在四道防线之上（Ch 17.6 / 17.18.2）：

1. **Redo Log（WAL，重做）**：事务提交前 redo log 先落盘；崩溃后启动 recovery 按 checkpoint 起始的
   redo point 重放 redo，使数据文件恢复到一致状态（17.6.5，PDF 145684；17.18.2，158688）。
   Redo log 物理上由 `#innodb_redo` 目录下的 `#ib_redoN` 文件表示，LSL 单调递增，
   受 `innodb_redo_log_capacity` 控制（145702）。
2. **Undo Log（回滚 + MVCC）**：每条读写事务关联一个 undo log，记录聚簇索引最新变更的回退信息；
   crash 后未提交事务由后台线程回滚，已提交但 undo 仍存的旧版本供一致性读（17.6.6，145990；
   回滚见 158707）。临时表 undo **不记 redo**（崩溃恢复不需要，145998）。
3. **Doublewrite Buffer（防页撕裂）**：buffer pool 脏页落盘前先顺序写入 doublewrite 文件再 fsync，
   崩溃中途的半页写可在恢复期从 doublewrite 取回完整副本（17.6.4，145606）。
4. **两阶段提交（InnoDB redo + binlog XID）**：8.4 中 InnoDB 对 XA 两阶段提交的支持**始终启用**
   （PDF 46793），保证 binlog 与 InnoDB redo 在 crash 后一致；`sync_binlog=1` + `innodb_flush_log_at_trx_commit=1`
   为推荐持久组合（153762）。

**InnoDB 崩溃恢复步骤**（17.18.2，PDF 158684）：
1. Tablespace discovery（依赖 `innodb_directories` 扫描，158685/158737）；
2. Redo log application（初始化期、连接接受前；脏页已全落盘或 redo 文件缺失则跳过，158688）；
3. Roll back of incomplete transactions（后台线程并行，新连接可能遇锁冲突，158707/158725）；
4. Change buffer merge（二级索引叶页合并，正常处理并行，158715）；
5. Purge（删除对活跃事务不可见的 delete-marked 记录，158718）。

**持久性权衡**（`innodb_flush_log_at_trx_commit`，PDF 153725）：
- `=1`（默认）：每次提交写并 flush 落盘，全 ACID。
- `=0`：每秒写并 flush 一次；**crash 可丢最多约 1 秒事务**（153742）。
- `=2`：每次提交写、每秒 flush；**mysqld 崩溃可丢，OS/掉电崩溃持久**（153744）。
- `innodb_flush_log_at_timeout`（1–2700 秒，默认 1）控制 flush 频率；mysqld 异常退出最多丢 N 秒（153721/153753）。
- 关键保证：InnoDB crash recovery **无论该变量取值都正常工作**——事务要么全应用、要么全抹除（153760）。

**崩溃类型（按触发点归类）**：

| 类别 | 触发点 | 典型症状 |
|------|--------|---------|
| Redo replay | redo 文件缺失/被删、redo 不回到 checkpoint、redo 容量动态调整期崩溃、disable redo logging 期间被 kill | recovery 跳过/拒绝启动 `MY-013598` / 数据丢失 / 实例损坏 |
| Undo rollback | 未提交大事务回滚、`innodb_force_recovery≥3` 跳过回滚、undo tablespace 缺失 | 长恢复时间 / 新连接锁冲突 / 数据不一致 |
| Doublewrite | 半页写（torn page）、`DETECT_ONLY` 仅检测不修复、doublewrite 被禁用 | 页损坏 / 恢复期无法取回完整页 |
| 持久性参数 | `innodb_flush_log_at_trx_commit=0/2` + crash、`sync_binlog≠1` | 已提交事务丢失 / binlog 与 InnoDB 不一致 |
| 两阶段断裂 | binlog 已写、InnoDB 未 prepare；或 InnoDB prepare、binlog 丢失 | replica 数据不一致 / crash recovery 回滚已 binlog 事务 |
| MyISAM 损坏 | MyISAM 表无 WAL，crash 即 `.MYD/.MYI` 损坏 | `Table is marked as crashed`（errno 145）/ 需 `myisamchk` 修复 |
| 大表 DDL/truncate | TRUNCATE 与 redo log 时序、ALTER TABLE 期间 crash | 表空间不一致 / recovery 卡在 tablespace discovery |

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [transaction-state](../factors/transaction-state.md)（崩溃前事务状态决定 redo 落盘与回滚面）
> - [data-volume](../factors/data-volume.md)（大表、redo 容量、change buffer merge 规模是恢复时长的前提）
> - [input-validity](../factors/input-validity.md)（损坏页/页撕裂是 doublewrite 与 `innodb_force_recovery` 的直接输入）
> - [storage-engine](../factors/storage-engine.md)（InnoDB 有恢复 / MyISAM 无恢复，引擎决定恢复语义）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)
> （崩溃类多归内部错误/启动失败，非可预期 SQLSTATE）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| Redo 持久性 | `innodb_flush_log_at_trx_commit` = 0 / 1 / 2 | 153725 |
| Flush 频率 | `innodb_flush_log_at_timeout` = 1 / N / 2700 秒 | 153715 |
| Binlog 持久性 | `sync_binlog` = 0 / 1 / N | 46776、31919 |
| Doublewrite 模式 | ON / DETECT_AND_RECOVER / DETECT_ONLY / OFF | 145620–145636 |
| Redo log 状态 | 正常 / 缺失（被删）/ 容量动态调整中 / 被禁用（DISABLE INNODB REDO_LOG）| 145689、145702、145934 |
| Tablespace 发现 | 在 `innodb_directories` 内 / 外部绝对路径未注册 / 缺失 .ibd | 158737 |
| `innodb_force_recovery` | 0 / 1 / 2 / 3 / 4 / 5 / 6 | 158936 |
| Undo tablespace | 在线 / 缺失 / 回滚段耗尽 | 145990、146036 |
| 崩溃时机 | 提交前 / 提交后落盘前 / 落盘后 / DDL 中 / TRUNCATE 中 | 158684 |
| 存储引擎 | InnoDB / MyISAM / MEMORY | Ch 17、9.6 |
| 事务状态 | （共用 transaction-state） | — |
| 数据量 | （共用 data-volume，大表 redo/undo 规模） | — |
| 输入合法性 | （共用 input-validity，损坏页） | — |

## 3. 等价类与期望行为

### 3.1 Redo 重做 / 回滚等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| Redo replay | EC1 crash 后 redo 重做已提交事务 | 事务 COMMIT 后、脏页未落盘前 mysqld 被 kill | 重启后 redo log application 重放，已提交事务不丢（158688） |
| Undo rollback | EC2 crash 后 undo 回滚未提交 | 事务未 COMMIT 时 mysqld 被 kill | 后台线程回滚未提交事务；新连接恢复期可能遇锁冲突（158707/158725） |
| Redo 缺失 | EC3 redo 文件被删后重启 | 删除 `#innodb_redo` 下文件后启动 | recovery 跳过 redo application（158691）；**不推荐**，可能数据丢失（158704） |
| Redo 不回到 checkpoint | EC4 redo 容量动态调整/截断过头 | `innodb_redo_log_capacity` 运行时改小期间崩溃 | recovery 可能无法重放到 checkpoint；需 tablespace discovery 完整（158737） |
| Disable redo 期间 kill | EC5 `ALTER INSTANCE DISABLE INNODB REDO_LOG` 后 kill | 数据加载期禁用 redo后被意外杀 | 拒绝启动 `MY-013598`，需 `innodb_force_recovery=6`（145946） |

### 3.2 Doublewrite 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 半页写防护 | EC3 doublewrite 防半页写 | 脏页落盘中途掉电/OS 崩溃 | 恢复期从 doublewrite 取回完整页（145610） |
| DETECT_ONLY | EC6 仅检测不修复 | `innodb_doublewrite=DETECT_ONLY` | 仅写元数据，recovery 不用其修复半页写（145629） |
| doublewrite 关闭 | EC7 关闭后页撕裂不可恢复 | `innodb_doublewrite=OFF` + 半页写 crash | 无完整页副本，页损坏需 `innodb_force_recovery`（145623） |
| 原子写设备 | EC8 Fusion-io 原子写自动禁用 doublewrite | 数据文件在支持原子写的 Fusion-io NVMFS | doublewrite 自动关闭，改用原子写（145637） |

### 3.3 持久性参数等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| flush=0 | EC4 `=0` 丢事务 | 提交后 1 秒内 mysqld 崩溃 | 最多丢约 1 秒事务（153742） |
| flush=1 | EC5 `=1` 持久（默认） | 提交后任意时刻 crash | 已提交事务不丢，全 ACID（153740） |
| flush=2 | EC6 `=2` OS 崩溃持久/mysqld 崩溃丢 | mysqld 被 kill vs OS/掉电 | mysqld 崩溃可丢（已写未 flush）；OS/掉电崩溃持久（已写即落盘层）（153744） |
| timeout 拉长 | EC9 `innodb_flush_log_at_timeout=N` | N 秒 flush 一次 | mysqld 异常退出最多丢 N 秒事务（153753） |
| 全或无保证 | EC10 无论 flush 取值 recovery 正常 | flush=0/2 下 crash | 事务要么全应用、要么全抹除，无半事务（153760） |

### 3.4 两阶段提交 / Binlog 一致性等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 两阶段一致 | EC7 binlog 与 InnoDB 两阶段一致 | XA 事务 prepare→binlog 写→commit 中 crash | 8.4 两阶段始终启用（46793）；crash recovery 按 binlog XID 决定重做/回滚，源/副本一致 |
| binlog 短于 InnoDB | EC11 binlog 比 InnoDB 短 | `sync_binlog≠1` 时 binlog 未落盘 crash | recovery 发现 binlog 短于预期，回滚已 prepare 事务（46804） |
| sync_binlog=1 | EC12 binlog 默认持久 | `sync_binlog=1`（8.4 默认）+ `flush=1` | 源/副本均不丢已提交事务（46776/153762） |
| sync_binlog=0/N | EC13 binlog 非 1 丢 | `sync_binlog=0` 或大 N | crash 可丢 binlog 事件，replica 不一致（46776） |

### 3.5 MyISAM / 大表 / 版本改进等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| MyISAM 损坏 | EC8 MyISAM 崩溃损坏 | MyISAM 表写入中 crash | `.MYD/.MYI` 损坏，`Table is marked as crashed`（errno 145）；需 `myisamchk`/`REPAIR TABLE` 修复（76369/76432） |
| MEMORY 全丢 | EC14 MEMORY 崩溃全丢 | MEMORY 表写入中 crash | 数据全丢（内存表，无 WAL） |
| 大表 truncate | EC9 大表 TRUNCATE 与 redo | TRUNCATE 大表期间/后紧接 crash | 表空间重建与 redo 时序一致；恢复后表为空且空间回收 |
| 大表 DDL | EC15 ALTER TABLE 期间 crash | 大表 Online DDL 重建中 crash | redo 回放使表回到一致状态；未完成 DDL 回滚 |
| 8.4 redo 改进 | EC10 8.4 redo 容量/文件改进 | `innodb_redo_log_capacity` 动态调整、32 文件维护 | 运行时改容量平滑过渡；恢复期 redo 文件遍历正确（145702/145728） |

## 4. 边界值

- **`innodb_flush_log_at_trx_commit` ∈ {0,1,2}**：仅三值，决定持久性档位（153733）。
- **`innodb_flush_log_at_timeout` ∈ [1, 2700] 秒**：拉长即扩大可丢事务窗口（153716/153753）。
- **`sync_binlog` ∈ [0, 2³¹-1]**：1 为安全默认；0 表示不主动 sync（46776/31919）。
- **`innodb_force_recovery` ∈ [0,6]**：≥4 永久损坏数据文件且只读；6 不做 redo roll-forward（158940/158962）。
- **`innodb_redo_log_capacity`**：运行时 SET GLOBAL，维护 32 文件、每文件 1/32 容量；改后短期文件大小可不等（145728）。
- **InnoDB page size ∈ {4K,8K,16K,32K,64K}**：默认 16K；决定 undo slots/page 撕裂粒度（145569/146008）。
- **doublewrite files ≥ 2**：每 buffer pool 实例 2 文件（flush list + LRU list），上限 2×实例数（145665）。
- **`.MYD/.MYI` 文件**：MyISAM 三文件（`.MYD`/`.MYI`/`.frm`），crash 后任一可损坏（76370）。
- **`innodb_directories`**：tablespace discovery 扫描目录；redo 引用的表空间文件未被发现则 recovery 终止（158748）。
- **temp table undo 不记 redo**：临时表 undo 仅运行期回滚用，crash recovery 不需要（145998）。

## 5. 组合覆盖建议

- **持久性参数 × 崩溃时机 × 事务状态**：三者正交，pairwise 取样，**危险组合必测**：
  - `flush=0/2` + 提交后 1 秒内 kill（EC4/EC6/EC9）——sqlancer 持久性 oracle 直接命中。
  - `flush=1` + 任意时机 crash（EC5/EC10）——基线持久，回归不丢。
  - `sync_binlog≠1` + 源/副本拓扑（EC12/EC13）——binlog 一致性回归。
- **doublewrite 模式 × 页撕裂输入**：
  - ON + 半页写 → 恢复取回完整页（EC3）。
  - DETECT_ONLY + 半页写 → 检测但不修复（EC6）。
  - OFF + 半页写 → 损坏需 force recovery（EC7）。
- **两阶段提交 × crash 时机**：构造 prepare→binlog→commit 各阶段 crash（EC7/EC11）。
- **redo 状态 × force recovery**：redo 缺失/被禁用后 kill + `innodb_force_recovery` 1→6 递增（EC3/EC5）。
- **存储引擎 × crash**：InnoDB 恢复 vs MyISAM 损坏 vs MEMORY 全丢（EC1/EC8/EC14）——引擎决定恢复语义。
- **大表 × DDL/TRUNCATE × crash**：规模阈值触发长恢复/表空间重建时序（EC9/EC15）。
- **危险组合禁忌**：
  - disable redo logging + kill（EC5）——需 `innodb_force_recovery=6` 才能启动，易漏。
  - redo 容量动态调整期 + crash（EC4）——需精确控制 SET GLOBAL 后立即 kill。
  - `flush=2` + OS 崩溃 vs mysqld 崩溃（EC6）——需区分两类崩溃语义。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 8.0.21 | 引入 `ALTER INSTANCE DISABLE INNODB REDO_LOG`（数据加载加速） | EC5：禁用 redo 期间 kill 拒绝启动 `MY-013598`，需 `force_recovery=6` |
| MySQL 8.0.22 | `innodb_redo_log_capacity` 替代 `innodb_log_file_size`/`innodb_log_files_in_group` | EC10/EC4：运行时动态改容量平滑过渡；旧变量兼容计算（145715） |
| MySQL 8.0 | 引入 redo log archiving（备份防 redo 被覆盖） | EC16：高活动期备份 + redo 归档不丢记录（145814） |
| MySQL 8.0 | InnoDB 对 XA 两阶段提交支持增强 | EC7：binlog 与 InnoDB 一致性基线 |
| MySQL 8.0 | 临时表引擎改用 InnoDB（on-disk internal temp） | 临时表 undo 不记 redo，crash recovery 行为变化 |
| MySQL 8.4 | InnoDB XA 两阶段提交**始终启用**（不可关闭） | EC7：无需显式配置，源/副本一致保证（46793） |
| MySQL 8.4 | `sync_binlog=1` 为默认 | EC12：默认即持久，回归默认拓扑不丢 binlog（46776） |
| MySQL 8.4 | doublewrite 文件化（`#ib_page_size_*.dblwr`），支持 DETECT_ONLY 轻量模式 | EC3/EC6：doublewrite 模式切换动态性（145618/145625） |
| MySQL 8.4 | redo log 文件维护 32 个、`#ib_redoN` 命名、spare `_tmp` 后缀 | EC10：恢复期 redo 文件遍历与 LSN 区间正确（145728） |
| MySQL 8.4 | 多个 InnoDB 默认值变更（表 1.1，PDF 1980–2018） | 默认值差异致持久性/恢复行为变化 |

## 7. 关联命令

- [references/innodb-system-tables.md](../../references/innodb-system-tables.md)（`information_schema.INNODB_TABLESPACES`/`INNODB_TABLES`、`performance_schema.innodb_redo_log_files`——redo/doublewrite/undo 元数据）
- [references/utility-statements.md](../../references/utility-statements.md)（`FLUSH`、`SET GLOBAL innodb_flush_log_at_trx_commit`/`sync_binlog`/`innodb_redo_log_capacity`、`ALTER INSTANCE DISABLE/ENABLE INNODB REDO_LOG`、`SHOW GLOBAL STATUS LIKE 'Innodb_redo_log_%'`）
- [references/transaction-locking.md](../../references/transaction-locking.md)（`BEGIN/COMMIT/ROLLBACK`、XA `PREPARE/COMMIT`——事务状态因子与两阶段提交）
- [references/ddl-dml-extended.md](../../references/ddl-dml-extended.md)（`ALTER TABLE ... ENGINE=`、`TRUNCATE TABLE`、Online DDL——EC9/EC15）
- [references/table-maintenance.md](../../references/table-maintenance.md)（`CHECK TABLE`/`REPAIR TABLE`——MyISAM EC8 修复）
- [references/replication.md](../../references/replication.md)（binlog/源-副本一致性——EC7/EC12/EC13）

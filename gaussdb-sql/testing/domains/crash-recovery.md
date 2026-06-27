# 崩溃恢复与鲁棒性（Crash Recovery & Robustness）

> 官方章节：GUC 崩溃恢复参数（guide 2026 §14，行 173374/173413/173877/173879）；WAL/redo/undo 系统函数（guide §12.2.17.x，行 55991/60656/60695/60954/61028/61582/61632）；分布式一致性（guide §13，CN/DN、synchronous_commit）。
> 本域聚焦 GaussDB 在异常输入、并发竞争、进程退出、WAL/undo replay 等场景下的**崩溃/数据损坏**风险，
> 是 sqlancer 随机损坏输入与并发 oracle 的回归基线。**GaussDB 与 PG 差异**：双引擎（Astore redo + Ustore undo）、
> doublewrite 防半页写、增量 checkpoint、分布式跨节点一致性，均非 PG 原生机制。

> **风险评分**：变更率 4/5 × 缺陷密度 5/5 = 20/25（高）

## 1. 特性语义

GaussDB 的崩溃恢复建立在四道防线之上，比 PG 多出 undo 与 doublewrite 两层：

1. **WAL（Write-Ahead Log）+ redo replay**（Astore 主路径）：事务提交前 WAL 先落盘；崩溃后启动 recovery
   按 checkpoint 起始的 redo point 重放 WAL，使数据文件恢复到一致状态（与 PG 一致，guide §14 full_page_writes）。
2. **Undo 回滚段（Ustore 主路径）**：Ustore 旧版本统一存入 undo zone（`undo/permanent/`、`undo/temporary/`），
   由 undo 回收线程统一清理；崩溃恢复用 undo record 回滚未提交事务，数据页只保留最新版本（guide 行 60954/60991）。
   undo 文件分 **undo_record**（记录页）与 **undo_slot**（事务槽页）两类。
3. **Doublewrite（双写）**：`enable_double_write=on` 时启用共享内存双写区，先写双写区再写数据页，
   防止**部分页写（partial page write）**导致恢复时页损坏（guide 行 173879）。开启 double_write 时
   **可关闭 full_page_writes**（行 173882）；两者互斥替代关系。
4. **增量 checkpoint**：`enable_incremental_checkpoint=on` 时按 `incremental_checkpoint_timeout` 周期推进 redo point，
   不再写整页；**关闭后手动 checkpoint 须依赖 full_page_writes**，否则可能产生 "xlog contains no data" 错误日志（行 173877）。

**分布式一致性**（guide §13）：CN（coordinator）+ DN（datanode）多节点；`synchronous_commit` 控制
WAL 落盘级别（`off`/`local`/`remote_write`/`remote_flush`/`remote_apply`）；CM（cluster manager，
`enable_az_auto_switchover`）接管主备切换。跨节点事务两阶段提交（2PC），DN 间通过 WAL 流复制保持一致。
崩溃恢复须保证 **CN/DN 一致性点**对齐，否则分布式事务悬挂。

**崩溃类型（按触发点归类）**：

| 类别 | 触发点 | 典型症状 |
|------|--------|---------|
| WAL replay | redo point 之前 WAL 已回收、unlogged 误发 WAL、跨版本 WAL 不兼容、checkpoint 后 xlog 无数据 | recovery 失败 "xlog contains no data" / "could not access status of transaction" / 库损坏 |
| Undo replay（Ustore） | undo zone 文件损坏/丢失、undo_slot 与 undo_record 不一致、global_recycle_xid 误推进 | Ustore 表恢复后数据不一致 / undo 回收线程崩溃 |
| doublewrite 失效 | enable_double_write=off + full_page_writes=off，部分页写发生 | 数据页 checksum 失败 / 恢复后页内容损坏 |
| snapshot / EvalPlanQual | 并发 UPDATE 命中正在被修改的行、分区表 EPQ recheck | 并发 UPDATE 下错误结果或 crash |
| 分布式一致性 | CN/DN WAL 落盘不同步、2PC悬挂、备机追赶落后 | 分布式事务悬挂 / failover 后数据丢失 |
| 进程退出 | backend 退出时共享内存段已 unmap、undo 资源未释放 | backend crash at exit / undo 泄漏 |
| 损坏/恶意输入 | 多字节字符长度校验、oidvector 维度、扩展输入、TOAST 路径 | buffer overrun / crash |
| 备份恢复 | 大表（>1 GB 段）被 VACUUM 截断于增量备份之间、base backup 不一致 | 备份不可恢复 / pg_rewind 失败 |

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [transaction-state](../factors/transaction-state.md)（崩溃前事务状态决定 WAL/undo 落盘与回滚面）
> - [data-volume](../factors/data-volume.md)（大表 1 GB 段、TOAST、并行触发是 crash 触发的规模前提）
> - [input-validity](../factors/input-validity.md)（损坏/恶意输入是 buffer overrun 类 crash 的直接输入）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（崩溃类多归 C 工具层/内部错误，非可预期 SQLSTATE）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 崩溃触发点 | WAL replay / undo replay / doublewrite 失效 / snapshot+EPQ / 分布式一致性 / 进程退出 / 损坏输入 / 备份恢复 | guide §12.2.17.x、§14、§13 |
| 存储引擎 | astore（redo 主）/ ustore（undo 主）/ 盘古 | 见 `storage-engine.md` |
| double_write | on（默认）/ off | guide 行 173879 |
| full_page_writes | on / off（与 double_write 互斥替代） | guide 行 173413/173882 |
| enable_incremental_checkpoint | on（默认）/ off | guide 行 173877 |
| synchronous_commit | off / local / remote_write / remote_flush / remote_apply | guide 行 173374 |
| 部署形态 | 集中式（单 DN）/ 分布式（多 DN + CM） | guide §13 |
| 并发场景 | 并发 UPDATE / DELETE / VACUUM / DDL / SELECT FOR UPDATE | guide §13 |
| 备份工具 | pg_basebackup / gs_build / pg_rewind / gs_ctl | guide §12.2.17.x |
| 平台 | Linux / Windows / aarch64 | guide §14 |
| 事务状态 | （共用 transaction-state） | — |
| 数据量 | （共用 data-volume，大表 1 GB 段、增量备份） | — |
| 输入合法性 | （共用 input-validity，损坏/恶意输入） | — |

## 3. 等价类与期望行为

### 3.1 WAL replay 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| WAL 完整性 | EC1 redo point 之前 WAL 已回收 | checkpoint 指示的 redo point 之前的 WAL 已被回收 | recovery 失败并给出有用错误（不应崩溃或损坏库） |
| unlogged 误发 WAL | EC2 unlogged 索引走罕用路径产生 WAL | 对 unlogged 索引触发 WAL 路径 | crash recovery replay 不应报 "file already exists" |
| 增量 checkpoint + full_page_writes=off | EC3 xlog 无数据 | enable_incremental_checkpoint=off + 手动 checkpoint + full_page_writes=off | 恢复时日志可能记 "xlog contains no data"；严重时库不可恢复（guide 行 173877） |
| 跨版本 WAL | EC4 跨版本 replay | 低版本 standby 消费高版本 primary WAL | 视兼容性：replay 失败或行为不一致 |
| full_page_writes + double_write 同时关 | EC5 半页写损坏 | 两者均 off，崩溃发生在页写一半 | 恢复后页 checksum 失败 / 数据页损坏 |

### 3.2 Undo replay（Ustore）等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| undo zone 损坏 | EC6 undo_record 文件丢失 | `undo/permanent/00000.0000009` 被删/损坏 | Ustore 表恢复后旧版本不可回滚；事务回滚报错 |
| undo_slot 不一致 | EC7 slot 与 record 不一致 | undo_slot 页与 undo_record 页事务状态不匹配 | undo 回收线程行为异常或崩溃 |
| global_recycle_xid 误推进 | EC8 回收点误推进 | undo 回收线程在事务未提交前推进 recycle_xid | 未提交事务的 undo 被回收，回滚失败 |
| Ustore crash 恢复 | EC9 kill + 重启 ustore 表 | ustore 表写入未提交时 kill 进程 | undo 回滚段回滚未提交事务，数据页恢复最新已提交版本（见 `storage-engine.md` §3.3 EC4） |
| standby redo cleanup | EC10 standby undo redo | standby_redo_cleanup_xmin 推进（guide 行 56102） | 备机 redo 清理 undo 与主机一致 |

### 3.3 doublewrite / checkpoint 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| doublewrite 防半页写 | EC11 半页写恢复 | enable_double_write=on，崩溃发生在数据页写一半 | 恢复时从双写区还原完整页，不损坏 |
| doublewrite 关闭依赖 full_page_writes | EC12 双写关 + FPW 开 | enable_double_write=off + full_page_writes=on | full_page_writes 兜底防半页写 |
| 增量 checkpoint 推进 | EC13 incremental checkpoint on | enable_incremental_checkpoint=on + 周期到 | redo point 平滑推进，不写整页；恢复时长缩短 |
| checkpoint 段边界 | EC14 大表跨 1 GB 段 VACUUM 截断 | 表 > 1 GB 段，base 与 incremental 间 VACUUM 截断 | 增量备份恢复时不应报 "truncation block length in excess of segment size" |

### 3.4 snapshot / EvalPlanQual 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| rowmark 剪枝 | EC15 非关系 rangetable 条目 rowmark 误剪枝 | 含子查询的 UPDATE 遇并发 UPDATE 触发 EPQ recheck | recheck 正确修改行，不错误结果 |
| 分区表 EPQ | EC16 分区表 EvalPlanQual recheck crash | 并发 UPDATE 分区目标表触发 EPQ | 不 crash，结果正确 |
| 外/自定义 join EPQ | EC17 外 join 无本地 EPQ 备用计划 | 外表 join 走 EPQ 但未准备 local-join plan | 不 crash，正常调用外部访问方法 |

### 3.5 分布式一致性等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| synchronous_commit 级别 | EC18 remote_flush | 主备 WAL 同步到备机落盘才提交 | failover 后已提交事务不丢 |
| synchronous_commit=local | EC19 仅本地落盘 | 仅 local，备机未收到 WAL 即 failover | 已提交事务可能丢失（预期行为） |
| 2PC 悬挂 | EC20 分布式事务悬挂 | CN 协调 2PC，DN 已 PREPARE 但 CN 崩溃未 COMMIT/ROLLBACK | 恢复后须有悬挂事务清理机制；否则锁/资源不释放 |
| CM 主备切换 | EC21 az auto switchover | enable_az_auto_switchover=on，主机崩溃 | CM 接管切换；synchronous_commit 受 CM 约束（行 173404） |
| DN 间 WAL 流复制 | EC22 DN 追赶落后 | 备 DN WAL 接收落后于主 DN | failover 时数据可能不一致；查询备机可见延迟 |

### 3.6 损坏/恶意输入等价类（buffer overrun / crash）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 多字节字符 | EC23 多字节字符长度校验不足 | 构造 SQL 使字符串函数处理非法多字节文本 | 报 "invalid byte sequence for encoding" 或不 crash |
| oidvector/int2vector | EC24 oidvector 维度异常 | 经 cast 路径产生非 1 维/含 null 的 oidvector | 加校验，依赖方不误行为 |
| TOAST 路径 | EC25 substring() on toasted data | 损坏输入经 toasted 数据路径放大 overrun | 不 overrun，行为正确 |
| 扩展输入 | EC26 扩展二进制输入 | 损坏/恶意二进制 receive 函数输入 | 不 null deref / 不 crash |

### 3.7 备份恢复 / 进程退出等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 增量备份大表 | EC27 大表 VACUUM 截断致增量备份失败 | 表 > 1 GB 段，base 与 incremental 之间 VACUUM 截断 | 增量备份恢复工具不应报段截断错误，备份可恢复 |
| pg_rewind 备机回拉 | EC28 pg_rewind 后启动 | 备机分裂后用 pg_rewind 回拉 | 回拉后能正常作为 standby 加入 |
| 进程退出锁/资源释放 | EC29 退出时已 unmap 段释放锁 | backend 退出时共享内存段已 unmap | backend 正常退出，不 crash at exit |
| undo 资源泄漏 | EC30 undo 未释放 | ustore 事务退出未释放 undo slot | undo 回收线程统一清理，不泄漏 |

## 4. 边界值

- **max_stack_depth**：递归调用或深度触发器链可触达栈溢出边界。
- **shared_buffers / 段大小（默认 1 GB）**：大表段切分是增量备份截断 bug（EC27）与 undo/redo 段文件
  "已存在" replay 失败的物理边界。
- **1 GB 段（segment size）**：表超过该值即按 GB 段切分；VACUUM 截断跨段时触发 EC27。
- **TOAST_TUPLE_THRESHOLD（~2 kB）**：损坏输入经 toasted 数据路径时放大 overrun 风险（EC25）。
- **undo_space_limit_size × 80%**：undo_threshold 触发 undo 回收线程紧急清理（guide 行 62300）；超限影响 Ustore 写入。
- **incremental_checkpoint_timeout**：增量 checkpoint 推进周期边界。
- **synchronous_commit 级别边界**：local 以下（off）允许事务丢失；remote_apply 最高一致性但延迟最大。
- **enable_double_write × full_page_writes 互斥**：两者均 off 时半页写无防护（EC5 危险边界）。
- **aarch64 + LLVM / 旧 libnuma**：平台边界，影响 JIT 编译与 undo/redo 路径可达性。

## 5. 组合覆盖建议

- **崩溃触发点 × 存储引擎 × 并发场景**：三者正交，pairwise 取样，但**危险组合必测**：
  - Ustore + undo replay + 未提交事务崩溃（EC9）：undo 回滚段正确性，sqlancer 并发 oracle 回归重点。
  - Astore + WAL replay + 增量 checkpoint（EC3/EC13）：redo point 推进与 full_page_writes 兜底。
  - doublewrite=off + full_page_writes=off + 半页写（EC5）：**最危险组合**，须强制构造半页写场景。
  - 并发 UPDATE + EvalPlanQual（EC15/EC16/EC17）：sqlancer EET oracle 的并发变形直接命中。
  - 分布式 2PC + CN 崩溃（EC20）：悬挂事务清理，GaussDB 特有。
- **WAL replay × 跨版本**：EC4 需构造 standby 消费不同版本 primary WAL 的拓扑。
- **平台 × 存储引擎**：aarch64 + ustore、Windows + Astore 为必测平台组合。
- **危险组合禁忌**：
  - unlogged 索引 + crash recovery（EC2）——易漏，需强制 unlogged 标记 + 罕用代码路径。
  - 大表 VACUUM 截断 + 增量备份窗口（EC27）——需精确控制 base→VACUUM→incremental 时序。
  - synchronous_commit=local + failover（EC19）——预期数据丢失，须验证一致性语义。
  - 增量 checkpoint off + 双写 off + 手动 checkpoint（EC3/EC5）——组合触发 "xlog contains no data" 或损坏。
- **存储引擎交叉**：见 `storage-engine.md` §3.3 崩溃恢复矩阵（Astore WAL/历史版本 vs Ustore undo 回滚）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | enable_double_write 双写区防半页写、enable_incremental_checkpoint 增量 checkpoint、两者与 full_page_writes 互斥替代 | EC11–EC14：双写/增量 checkpoint/full_page_writes 组合正确性 |
| 当前 guide 2026 | Ustore undo zone（undo_record/undo_slot）、global_recycle_xid、undo 回收线程、standby_redo_cleanup_xmin | EC6–EC10：undo replay 正确性、undo 回收边界 |
| 当前 guide 2026 | 分布式 synchronous_commit 多级别（off/local/remote_write/remote_flush/remote_apply）、CM 接管（enable_az_auto_switchover） | EC18–EC22：跨节点一致性、failover 数据丢失边界 |
| 当前 guide 2026 | gs_xlogdump_lsn/xid/tablepath/bylastlsn、gs_redo_upage、gs_undo_meta/translot、gs_stat_undo、local_double_write_stat、local_redo_stat、pg_control_checkpoint | WAL/undo/双写/checkpoint 系统函数回归 |
| 当前 guide 2026 | pg_basebackup/gs_build/pg_rewind/gs_ctl 备份恢复链路 | EC27/EC28：增量备份大表、pg_rewind 回拉 |
| 后续 | 跨版本 WAL 兼容性统一、2PC 悬挂自动清理、盘古引擎崩溃恢复 | EC4 跨版本 replay、EC20 悬挂事务、盘古恢复路径 |

## 7. 关联命令

- `ddl-syntax.md`（CREATE TABLE WITH storage_type=astore/ustore、segment/orientation —— 决定崩溃恢复走 redo 还是 undo 路径）
- `dml-syntax.md`（INSERT/UPDATE/DELETE 产生的 WAL/undo 记录、TOAST 路径触发崩溃面）
- `stored-procedures.md`（事务控制 BEGIN/COMMIT/ROLLBACK/SAVEPOINT/PREPARE TRANSACTION —— 事务状态因子、2PC 崩溃恢复）
- GUC（guide §14）：`enable_double_write`、`full_page_writes`、`enable_incremental_checkpoint`、`incremental_checkpoint_timeout`、`synchronous_commit`、`enable_az_auto_switchover`、`wal_level`、`undo_space_limit_size`
- 系统函数（guide §12.2.17.x）：`gs_xlogdump_lsn`/`gs_xlogdump_xid`/`gs_xlogdump_tablepath`/`gs_xlogdump_bylastlsn`、`gs_redo_upage`、`gs_parse_page_bypath`、`gs_undo_meta`/`gs_undo_translot`/`gs_stat_undo`、`local_double_write_stat`/`local_redo_stat`/`pg_control_checkpoint`
- 备份恢复：`pg_basebackup`、`gs_build`、`pg_rewind`、`gs_ctl`
- 关联域：[storage-engine.md](storage-engine.md)（Astore/Ustore 崩溃恢复矩阵、undo 回滚段、UBTree）、[distributed.md](distributed.md)（CN/DN 一致性、跨节点 2PC、Streaming）

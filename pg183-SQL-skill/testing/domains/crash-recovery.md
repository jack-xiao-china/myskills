# 崩溃恢复与鲁棒性（Crash Recovery & Robustness）

> 官方章节：Appendix E Release Notes（E.1/E.2/E.3，PDF 第 162556 行起）；WAL 机制见 Ch 30（可靠性）；MVCC snapshot 见 Ch 13。
> 本域聚焦 PG 在异常输入、并发竞争、进程退出、WAL replay 等场景下的**崩溃/数据损坏**风险，
> 是 sqlancer 随机损坏输入与并发 oracle 的回归基线。

> **风险评分**：变更率 4/5 × 缺陷密度 5/5 = 20/25（高）

## 1. 特性语义

PostgreSQL 的崩溃恢复与鲁棒性建立在三道防线之上：

1. **WAL（Write-Ahead Log）+ redo replay**：事务提交前 WAL 先落盘；崩溃后启动 recovery
   按 checkpoint 起始的 redo point 重放 WAL，使数据文件恢复到一致状态（Ch 30）。
2. **MVCC snapshot + EvalPlanQual**：读用快照判定可见性；并发 UPDATE 命中正在被修改的行时，
   执行器用 EvalPlanQual 对最新已提交版本做 recheck，保证 SELECT FOR UPDATE/UPDATE 的正确性（Ch 13）。
3. **共享内存段生命周期**：backend 进程退出时需在已 unmap 的共享内存段上释放锁、清理 DSM；
   时序错乱会触发 use-after-free 或段访问错。

PG18 引入 **async I/O（AIO）子系统**（E.4.1，PDF 163406），使顺序扫描/VACUUM/位图扫描走异步路径，
带来了新的 result-code 竞争面。PG18 还扩大了 PlaceHolderVar、NOT NULL 约束目录化的使用面，
间接放大了若干既有 bug 的可达性。

**崩溃类型（按触发点归类，对应 Appendix E 修复项）**：

| 类别 | 触发点 | 典型症状 |
|------|--------|---------|
| WAL replay | multixact truncation 跨版本兼容、unlogged BRIN 误发 WAL、WAL 不存在到 redo point、crash 后 multixact log 误截断 | replay 失败 "could not access status of transaction" / "file already exists" / recovery 崩溃或损坏 |
| snapshot / EvalPlanQual | rowmark 误剪枝、分区表 EPQ recheck、外/自定义 join 无本地 EPQ 备用计划 | 并发 UPDATE 下错误结果或 crash |
| AIO race | async I/O 结果码被覆盖 | 结果错乱 |
| parallel worker 生命周期 | 并行执行上下文内存上下文错位、hash right semi join 共享哈希表竞争、parallel vacuum use-after-free | crash / use-after-free |
| 内存上下文递归日志 | 信号驱动的 memory context logging 递归 | 栈溢出 |
| 锁释放顺序 | 进程退出时在已 unmap 共享内存段释放锁 | backend crash at exit |
| 损坏/恶意输入 | hstore 重复键、pg_trgm lower-casing overrun、pgcrypto PGP 超长 session key、多字节字符长度校验、oidvector 维度、intarray 选择率函数 | buffer overrun / 任意代码执行 / crash |
| 备份恢复 | 大表（>1 GB 段）被 VACUUM 截断于增量备份之间 | pg_combinebackup 失败，备份不可恢复 |
| NOTIFY | CLOG 被 unread NOTIFY 阻塞截断、处理期错误未升级 | "could not access status of transaction" / 消息丢失 |

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [transaction-state](../factors/transaction-state.md)（崩溃前事务状态决定 WAL 落盘与回滚面）
> - [data-volume](../factors/data-volume.md)（大表 1 GB 段、TOAST、并行触发是 crash 触发的规模前提）
> - [input-validity](../factors/input-validity.md)（损坏/恶意输入是 buffer overrun 类 crash 的直接输入）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（崩溃类多归 C 工具层/内部错误，非可预期 SQLSTATE）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 崩溃触发点 | WAL replay / snapshot+EvalPlanQual / AIO race / parallel worker / 内存上下文递归 / 锁释放顺序 / 损坏输入 / 备份恢复 / NOTIFY | E.1/E.2/E.3 |
| 并发场景 | 并发 UPDATE / DELETE / VACUUM / DDL / SELECT FOR UPDATE | Ch 13、E.2 |
| WAL 跨版本 | 新 standby 消费旧 primary 的 WAL / 同版本 / crash 后重启 | E.1（multixid truncation）、E.2 |
| AIO 路径 | 走 AIO 的顺序扫描 / VACUUM / 位图扫描 / 不走 AIO | E.4.1、E.2 |
| parallel 模式 | parallel seq / parallel hash join（含 right semi）/ parallel vacuum / parallel GIN build | E.2、E.3 |
| 扩展输入 | hstore / pg_trgm / pgcrypto / intarray / ltree / pg_stat_statements | E.1/E.2/E.3 |
| 平台 | Linux / Windows / aarch64（LLVM21、RHEL7 旧头文件） | E.2 |
| 事务状态 | （共用 transaction-state） | — |
| 数据量 | （共用 data-volume，大表 1 GB 段、增量备份） | — |
| 输入合法性 | （共用 input-validity，损坏/恶意输入） | — |

## 3. 等价类与期望行为

### 3.1 WAL replay 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| WAL 跨版本 | EC1 跨小版本 multixid truncation replay | 18.3 standby 消费 18.2 primary 的 multixid truncation WAL | 18.3 前报 "could not access status of transaction" replay 失败；18.3 修复后正常 replay（E.1.2） |
| unlogged 索引 | EC2 unlogged BRIN 误发 WAL | 对 unlogged BRIN 走到罕用代码路径产生 WAL | 18.2 前 crash recovery replay 报 "file already exists"；18.2 不再发 WAL（E.2.2） |
| WAL 完整性 | EC3 WAL 不回到 redo point | checkpoint 指示的 redo point 之前的 WAL 已被回收 | 18.2 前 recovery 可能崩溃或损坏库；18.2 显式预检并给出有用错误（E.2.2） |
| crash 后 multixact | EC4 crash 后 multixact log 误截断 | 崩溃后重启进入 recovery | 18.2 前可能误截断 multixact log；18.2 加守护（E.2.2） |

### 3.2 snapshot / EvalPlanQual 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| rowmark 剪枝 | EC5 非关系 rangetable 条目 rowmark 误剪枝 | 含子查询的 UPDATE 遇并发 UPDATE 触发 EvalPlanQual recheck | 18.2 前错误结果（recheck 未正确修改行）；18.2 修复剪枝逻辑（E.2.2） |
| 分区表 EPQ | EC6 分区表 EvalPlanQual recheck crash | 并发 UPDATE 分区目标表触发 EPQ | 18.1 前 crash；18.1 修复（E.3.2） |
| 外/自定义 join EPQ | EC7 外/自定义 join 无本地 EPQ 备用计划 | 外表 join 走 EPQ 但未准备 local-join plan | 18.1 前 crash；18.1 改为正常调用外部访问方法（E.3.2） |

### 3.3 AIO race 等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| AIO 结果码竞争 | EC8 async I/O 结果码被覆盖 | 走 AIO 的顺序扫描/VACUUM，结果码在 fetch 前被覆盖 | 18.2 前结果错乱；18.2 修复竞争（E.2.2） |
| AIO 缓冲分配 | EC9 io_uring_queue_init_mem 探测错 | autotools 构建，aarch64/旧 libnuma | 18.2 前 AIO 缓冲未优化、backend 退出偏慢；18.2 修正探测（E.2.2） |

### 3.4 parallel worker 生命周期等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 内存上下文生命周期 | EC10 并行上下文重初始化错位 | 重复初始化 parallel execution context，附属结构生命周期短于并行上下文 | 18.2 前 crash（核心路径不可达，扩展可触发）；18.2 修正内存上下文使用（E.2.2） |
| hash right semi join | EC11 并行 hash right semi join 竞争 | 并行 hash right semi join 更新共享哈希表 | 18.1 前不可靠（race）；18.1 禁用该路径并行（E.3.2） |
| parallel vacuum | EC12 parallel vacuum use-after-free | 并行 VACUUM 的 worker 退出路径 | 18.1 前潜在 use-after-free（标准构建无后果）；18.1 修复（E.3.2） |

### 3.5 损坏/恶意输入等价类（buffer overrun / 任意代码执行）

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| hstore | EC13 hstore 重复键 crash | 二进制输入（receive 函数）含重复键的恶意/损坏数据 | 18.3 前 null 解引用 crash；18.3 修复（E.1.2） |
| pg_trgm | EC14 pg_trgm lower-casing overrun | ICU locale + 单字节编码，lower-casing 后字符数增多，bounds 数组需扩展 | 18.2 前 buffer overrun（CVE-2026-2007）；18.3 补全 generate_trgm_only 指针返回（E.1.2） |
| pgcrypto | EC15 PGP 超长 session key buffer overrun | 构造的 PGP 消息含超长 session key | 18.2 前任意代码执行级 overrun（CVE-2026-2005）；18.2 修复（E.2.2） |
| 多字节字符 | EC16 多字节字符长度校验不足 | 构造 SQL 使字符串函数处理非法多字节文本 | 18.2 前 buffer overrun（CVE-2026-2006）；18.2 后可能报 "invalid byte sequence for encoding"（E.2.2） |
| oidvector/int2vector | EC17 oidvector/int2vector 维度异常 | 经 cast 路径产生非 1 维/含 null 的 oidvector | 18.2 前依赖方误行为（CVE-2026-2003）；18.2 加校验（E.2.2） |
| intarray 选择率 | EC18 intarray 选择率函数类型滥用 | 将非内置选择率估计器挂到接受意外类型的操作符 | 18.2 前任意代码执行（CVE-2026-2004）；18.2 要求 superuser 挂非内置选择率函数（E.2.2） |
| pg_stat_statements | EC19 IN 列表常量/非常量同位置 | IN 列表同时含常量与非常量表达式，位置号冲突 | 18.2/18.1 前 crash；18.2/18.1 修复（E.2.2/E.3.2） |

### 3.6 备份恢复 / NOTIFY / 进程退出等价类

| 因子 | 等价类 | 代表场景 | 期望 |
|------|--------|---------|------|
| 增量备份大表 | EC20 大表 VACUUM 截断致增量备份失败 | 表 > 1 GB 段，base 与 incremental 之间 VACUUM 截断 | 18.2 前 pg_combinebackup 报 "truncation block length in excess of segment size"，备份不可恢复；18.2 修复（E.2.2） |
| NOTIFY CLOG 截断 | EC21 unread NOTIFY 阻塞 CLOG 截断 | backend 慢于吸收 NOTIFY，CLOG 被提前截断 | 18.2 前 "could not access status of transaction"；18.2 阻止截断（E.2.2） |
| NOTIFY 处理错误 | EC22 NOTIFY 处理期错误升级 | backend 吸收 NOTIFY 时报错 | 18.2 前跳过消息（客户端无从感知丢失）；18.2 升级为 FATAL 关连接（E.2.2） |
| 进程退出锁释放 | EC23 退出时在已 unmap 段释放锁 | backend 退出时共享内存段已 unmap | 18.2 前 backend crash at exit；18.2 修复（E.2.2） |
| 递归内存上下文日志 | EC24 信号驱动 memory context logging 递归 | 持续信号请求 memory context logging | 18.2 前理论栈溢出；18.2 加守护（E.2.2） |
| GROUPING SETS | EC25 hashed GROUPING SETS 罕见 crash | 特定 hashed GROUPING SETS 查询 | 18.1 前 rare crash；18.1 修复（E.3.2） |

## 4. 边界值

- **max_stack_depth**：递归 memory context logging 可触达栈溢出边界（EC24）。
- **shared_buffers / 段大小（默认 1 GB）**：大表段切分是增量备份截断 bug（EC20）与 multixact 段文件
  "已存在" replay 失败的物理边界。
- **1 GB 段（segment size）**：表超过该值即按 GB 段切分；VACUUM 截断跨段时触发 EC20。
- **TOAST_TUPLE_THRESHOLD（~2 kB）**：损坏输入经 toasted 数据路径时放大 overrun 风险（CVE-2026-2006
  的 substring() on toasted data 过激报错，18.3 修正）。
- **multixact wraparound 边界**：pg_upgrade 恰在 multixact wraparound 点会失败（18.2 放宽
  pg_resetwal 允许 0 / UINT32_MAX）。
- **aarch64 + LLVM 21 / RHEL7 旧头文件**：平台边界，影响 AIO 缓冲分配与 JIT 编译路径可达性。

## 5. 组合覆盖建议

- **崩溃触发点 × 并发场景 × 事务状态**：三者正交，pairwise 取样，但**危险组合必测**：
  - 并发 UPDATE + EvalPlanQual（EC5/EC6/EC7）——sqlancer EET oracle 的并发变形直接命中。
  - AIO + 大表顺序扫描（EC8/EC9）——PG18 新增面，规模阈值 ≥ `min_parallel_table_scan_size`。
  - parallel worker + 异常退出/扩展调用（EC10/EC12）——use-after-free 回归重点。
  - 损坏输入 + 扩展（hstore/pg_trgm/pgcrypto/intarray）——sqlancer 随机损坏输入生成器目标。
- **WAL replay × 跨版本**：EC1/EC3/EC4 需构造 standby 消费旧 primary WAL 的拓扑，回归 multixid truncation。
- **平台 × AIO/JIT**：aarch64 + LLVM 21、Windows + O_CLOEXEC、旧 libnuma 为必测平台组合。
- **危险组合禁忌**：
  - unlogged BRIN + crash recovery（EC2）——易漏，需强制 unlogged 标记 + 罕用代码路径。
  - 大表 VACUUM 截断 + 增量备份窗口（EC20）——需精确控制 base→VACUUM→incremental 时序。
  - NOTIFY 慢消费 + CLOG 截断（EC21/EC22）——需控制 backend 吸收节奏。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18.3 | multixid truncation WAL 跨版本 replay 修复（E.1.2） | EC1：18.3 standby 消费 18.2 primary WAL 不再 replay 失败 |
| PG 18.3 | hstore 二进制输入重复键 crash 修复（E.1.2） | EC13：恶意/损坏 hstore 不再 null deref |
| PG 18.3 | pg_trgm CVE-2026-2007 补丁补全（generate_trgm_only 指针返回）（E.1.2） | EC14：ICU+单字节编码下 strict_word_similarity 不再 overrun/crash |
| PG 18.3 | substring() on toasted data 过激报错修正（E.1.2） | CVE-2026-2006 过激面回归 |
| PG 18.2 | unlogged BRIN 误发 WAL 修复（E.2.2） | EC2：crash recovery 不再 "file already exists" |
| PG 18.2 | rowmark 误剪枝致 EvalPlanQual 错（E.2.2） | EC5：并发 UPDATE + 子查询 recheck 正确 |
| PG 18.2 | AIO race 结果码覆盖修复（E.2.2） | EC8：AIO 顺序扫描/VACUUM 结果正确 |
| PG 18.2 | 并行上下文重初始化内存上下文修复（E.2.2） | EC10：扩展触发不再 crash |
| PG 18.2 | 退出时已 unmap 段释放锁 crash 修复（E.2.2） | EC23：backend 正常退出 |
| PG 18.2 | 递归 memory context logging 栈溢出守护（E.2.2） | EC24：持续信号不溢出 |
| PG 18.2 | WAL 不回到 redo point 显式预检（E.2.2） | EC3：recovery 不再崩溃/损坏，给出错误 |
| PG 18.2 | crash 后 multixact log 误截断守护（E.2.2） | EC4：crash 重启后 multixact log 完整 |
| PG 18.2 | 大表 VACUUM 截断致增量备份失败修复（E.2.2） | EC20：pg_combinebackup 可恢复 |
| PG 18.2 | NOTIFY CLOG 截断守护 + 处理错误升 FATAL（E.2.2） | EC21/EC22：NOTIFY 不丢/不静默错 |
| PG 18.2 | CVE-2026-2003/2004/2005/2006/2007 损坏输入硬ening（E.2.2） | EC15–EC18：buffer overrun/任意代码执行关闭 |
| PG 18.2 | pg_stat_statements IN 列表 crash 修复（E.2.2） | EC19：混合常量/非常量 IN 列表不 crash |
| PG 18.1 | 分区表 EvalPlanQual recheck crash 修复（E.3.2） | EC6：并发 UPDATE 分区表不 crash |
| PG 18.1 | 外/自定义 join 无本地 EPQ 计划 crash 修复（E.3.2） | EC7：外 join EPQ 不 crash |
| PG 18.1 | 并行 hash right semi join 竞争——禁用并行（E.3.2） | EC11：该路径不再并行 |
| PG 18.1 | parallel vacuum use-after-free 修复（E.3.2） | EC12：并行 vacuum worker 退出安全 |
| PG 18.1 | hashed GROUPING SETS rare crash 修复（E.3.2） | EC25：该查询不 crash |
| PG 18.1 | pgoutput 逻辑解码 relation sync cache UAF 修复（E.3.2） | 同会话后续逻辑解码不 crash |
| PG 18 | 引入 AIO 子系统（E.4.1） | 新增 AIO race 面（EC8/EC9），PG18 回归重点 |

## 7. 关联命令

- [references/maintenance.md](../../references/maintenance.md)（VACUUM/ANALYZE —— EC20 截断、parallel vacuum、BRIN autosummarize）
- [references/transaction-control.md](../../references/transaction-control.md)（BEGIN/COMMIT/SAVEPOINT/PREPARE TRANSACTION —— 事务状态因子、两阶段崩溃恢复）
- [references/extension-system.md](../../references/extension-system.md)（CREATE EXTENSION hstore/pg_trgm/pgcrypto/intarray/ltree —— 损坏输入扩展面）

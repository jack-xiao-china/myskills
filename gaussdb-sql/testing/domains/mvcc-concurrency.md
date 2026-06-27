# 并发控制 / MVCC（Astore·Ustore·分布式）

> 官方章节：GaussDB 事务与隔离级（guide §1.3，行 2124–2175）、PREPARE TRANSACTION（guide §7.12.17.3，行 100492）、Online DDL（guide §7.12.6）、MVCC 与快照扫描（guide 行 87438 / 2294 / 195892）。
> 命令层面见 `references/dml-syntax.md`（BEGIN/COMMIT/ROLLBACK/START TRANSACTION/SET TRANSACTION）、`references/ddl-syntax.md`（ALTER TABLE rewrite、TRUNCATE）。
> **本域为 GaussDB MVCC 合并视图**：pg183 将 MVCC 拆为 transaction-isolation / locking-deadlock / concurrent-write-conflict 三子域，GaussDB **设计选择为合并到单一域**（同 mysql8），不另建子域文件——因子/等价类/版本在此一文件闭合。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

GaussDB MVCC 语义在 PG 派生基础上叠加**双存储引擎 + 分布式事务**两类差异，是 sqlancer
并发会话下等价变形（EET/TLP）与 MR17 分布式等价的核心校验域。

- **Astore MVCC**（堆表，默认）：历史版本与当前元组同页存放（append-only 旧版本），扫描走
  **SnapshotMVCC**；旧版本由 VACUUM 回收；不支持原地更新，UPDATE 全列重写（guide 行 87438）。
- **Ustore MVCC**（undo + ubtree）：旧版本统一入 **undo 回滚段**，扫描走 **SnapshotNow**
  （读最新已提交版本，无需扫历史元组）；支持**原地更新**，数据页只留最新版本；undo 由回收线程
  统一清理（guide 行 87438 / 2294）。详见 `storage-engine.md`。
- **隔离级**（guide 行 2127–2175）：GaussDB **仅真正支持 READ COMMITTED（默认）与
  REPEATABLE READ**；**SERIALIZABLE 不真正支持**——设置该隔离级时**静默降级为 REPEATABLE READ**
  （guide 行 2174）。**GaussDB 无 SSI**（PG 有 SSI，GaussDB 未实现可串行化冲突检测）。
- **RR 下的写偏斜**：RR 基于多版本快照，不阻塞并发写，**可出现 write skew**（guide 行 2180–2186
  示例：value≤10 业务约束在两并发事务下被突破到 12）；因无 SSI，**不会触发 40001 序列化失败 abort**，
  这是与 PG(serializable+SSI) 行为分叉点。
- **分布式事务 / 两阶段提交（2PC）**：跨节点事务原子性由 **PREPARE TRANSACTION 'tid' →
  COMMIT PREPARED 'tid' / ROLLBACK PREPARED 'tid'** 保证（guide 行 76549 / 84032 / 100492 / 101577）；
  全局事务由 **GTM（Global Transaction Manager）** 分配 CSN，GTM-Lite 模式下走 gs_txn_snapshot
  快照（guide 行 56032 / 70814）；`max_prepared_transactions > 0` 方可用 PREPARE TRANSACTION。
- **非 MVCC-safe**：表 rewrite / TRUNCATE 提交后，使用提交前快照的并发事务见空表（PG 同构，
  guide 行 195892 / 34806 逻辑）；逻辑复制/重建会触发 MVCC 破坏。
- **EPQ recheck**：并发 UPDATE 命中被改行时重新评估更新计划（PG 同构，GaussDB 沿用）。
- MVCC 可见性以 **CSN** 为准；分布式下跨节点 CSN 由 GTM 统一，单节点 vs 多节点查询结果应一致（MR17）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[storage-engine](../factors/storage-engine.md)（Astore/Ustore 决定快照扫描路径） · [isolation-level](../factors/isolation-level.md)（RC/RR/Serializable降级） · [transaction-state](../factors/transaction-state.md)（事务块/保存点/prepared） · [concurrency-degree](../factors/concurrency-degree.md)（并发会话数） · [distribute-strategy](../factors/distribute-strategy.md)（单节点 vs 多节点，MR17）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（GaussDB 无 SSI，40001 极少触发，但出现即异常信号，归 B 关注点不入容忍集；40P01/55P03 同归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 存储引擎 | astore / ustore | guide 行 87438、`factors/storage-engine.md` |
| 快照扫描 | SnapshotMVCC（Astore）/ SnapshotNow（Ustore） | guide 行 87438 |
| 隔离级 | READ COMMITTED / REPEATABLE READ / SERIALIZABLE(降级RR) | guide 行 2127–2175 |
| SSI | 无（GaussDB 未实现）/ 有（PG 对比项） | guide 行 2174 |
| 写偏斜 | 可能（RR 无 SSI）/ 不可能（ Serializable+SSI，GaussDB 不可达） | guide 行 2180–2186 |
| 事务分布 | 单节点 / 跨节点（2PC） | guide §7.12.17.3 |
| 2PC 阶段 | active / prepared / committed-prepared / rolled-back-prepared | guide 行 100492–101577 |
| GTM 模式 | GTM-FREE / GTM-Lite / GTM（全量） | guide 行 56032 / 70814 |
| 并发 DML | SELECT / INSERT / UPDATE / DELETE / SELECT FOR UPDATE | guide §13.2 |
| rewrite/TRUNCATE | 是 / 否 | guide 行 195892 |
| max_prepared_transactions | 0 / >0 | guide 行 100507 |

## 3. 等价类与期望行为

### 3.1 引擎 × 快照扫描

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| Astore | EC1 SnapshotMVCC | astore 表并发 UPDATE 后 SELECT | 扫历史版本同页，VACUUM 前膨胀；可见性按快照 CSN |
| Ustore | EC2 SnapshotNow | ustore 表并发 UPDATE 后 SELECT | 读最新已提交版本，旧版本入 undo；数据页仅最新 |
| Ustore 回滚 | EC3 undo 回滚 | ustore 事务 abort 后读 | undo 回滚段恢复旧值，数据页已是最新 |

### 3.2 隔离级（GaussDB 仅 RC/RR 真正生效）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| RC | EC4 语句级快照 | `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` | 每条语句新快照；同事务内两次 SELECT 可见不同提交 |
| RR | EC5 事务级快照 | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` | 事务起始快照；同事务内 SELECT 一致 |
| SERIALIZABLE | EC6 静默降级 | `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE` | **不报错**，静默降为 RR（guide 行 2174）；**不触发 SSI abort** |

### 3.3 写偏斜（RR 无 SSI）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| write skew | EC7 RR 写偏斜不 abort | 两并发事务各自 value≤10 检查后改值，提交后总和>10 | 两事务均提交成功，**不报 40001**（GaussDB 无 SSI）；与 PG(serializable) 行为分叉 |
| lost update | EC8 RR 并发更新同行 | T1 UPDATE r, T2 UPDATE r | 一方等待；RR 下 EPQ recheck 或报错（取决于语句形态） |

### 3.4 分布式两阶段提交

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| prepared | EC9 PREPARE 成功 | `PREPARE TRANSACTION 't1'` | 事务进入 prepared 态，可跨节点持久化；后续 COMMIT PREPARED / ROLLBACK PREPARED |
| prepared 缺失 | EC10 max_prepared_transactions=0 | 同上 | 报错（prepared 不可用） |
| 跨节点原子 | EC11 2PC 提交 | 多节点 DML + PREPARE + COMMIT PREPARED | 全节点原子提交；任一节点失败则 ROLLBACK PREPARED |
| GTM-Lite | EC12 GTM-Lite 快照 | GTM-Lite 模式下分布式查询 | 走 gs_txn_snapshot；MR17 单/多节点结果一致 |

### 3.5 非 MVCC-safe（rewrite / TRUNCATE）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| rewrite 提交后旧快照 | EC13 表显空 | T1 BEGIN(RR) → T2 TRUNCATE commit → T1 SELECT | T1 见空表（非 MVCC-safe，guide 行 195892） |
| 旧快照见旧 schema | EC14 | T1 BEGIN(RR) → T2 ADD COLUMN commit → T1 SELECT | T1 见旧 schema（无新列），不阻塞 |

## 4. 边界值

- `max_prepared_transactions = 0`：PREPARE TRANSACTION 报错；>0 方可用 2PC。
- GTM 模式边界：GTM-FREE 不支持 gs_txn_snapshot 定位（guide 行 56032）。
- SERIALIZABLE 降级边界：设置后无错误、无 SSI 检测，行为等同 RR——**sqlancer 不可将 40001 列为 GaussDB 期望**。
- Ustore undo 回收阈值（global_recycle_xid）：回收前 undo 膨胀；影响 SnapshotNow 可见性窗口。
- rewrite/TRUNCATE 持锁窗口：大表 rewrite 耗时长，并发 DML 长时间阻塞。
- 分布式跨节点：单节点事务不走 2PC；跨节点 DML 自动走 2PC（GTM 协调）。

## 5. 组合覆盖建议

- **引擎 × 隔离级 × 写偏斜**：核心矩阵。必测 Ustore+RR 写偏斜不 abort（EC7×EC2，GaussDB 独有分叉点）；
  Astore+RR 同行 lost update（EC8×EC1）。
- **2PC × 跨节点 × GTM 模式**：PREPARE/COMMIT PREPARED/ROLLBACK PREPARED 全链路；GTM-Lite 快照一致性（MR17）。
- **rewrite/TRUNCATE × RR 旧快照**：表显空（EC13）是 sqlancer 假阳性/假阴性高发点，生成器须区分旧快照 vs 新语句。
- **SERIALIZABLE 降级 × 期望 SQLSTATE**：GaussDB 永不报 40001（无 SSI），与 PG oracle 等价变形时须剔除该期望。
- **Astore SnapshotMVCC vs Ustore SnapshotNow**：相同 DML 序列下可见性结果应一致（MR1–MR16 同构），差异点在 undo 回滚与膨胀行为。
- sqlancer 生成器约束：并发会话下 GaussDB 期望集须删除 40001，新增 2PC prepared 态期望。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| guide 2026（V2.0-8.x） | SERIALIZABLE 静默降级为 RR（行 2174）；无 SSI | 隔离级期望集：剔除 40001；RR 写偏斜不 abort |
| guide 2026 | Ustore SnapshotNow 扫描 + undo 回滚段（行 87438） | 引擎×快照可见性；undo 回滚正确性 |
| guide 2026 | GTM-Lite 模式 + gs_txn_snapshot（行 56032/70814） | 分布式快照一致性；MR17 单/多节点 |
| 后续 | SSI 是否引入（暂未实现） | 若引入则恢复 40001 期望与 serializable 冲突 abort |

## 7. 关联命令

- `references/dml-syntax.md`（BEGIN / START TRANSACTION / SET TRANSACTION ISOLATION LEVEL / COMMIT / ROLLBACK / SAVEPOINT / SELECT FOR UPDATE / EPQ recheck 触发路径）
- `references/dml-syntax.md`（PREPARE TRANSACTION / COMMIT PREPARED / ROLLBACK PREPARED —— 分布式 2PC）
- `references/ddl-syntax.md`（ALTER TABLE rewrite 触发条件、TRUNCATE 非 MVCC-safe）
- 系统视图：`PGXC_NODE`、`gs_txn_snapshot`、`pgxc_gtm_snapshot_status`（GTM/CSN 可见性）
- 关联域：`storage-engine.md`（Astore/Ustore 引擎差异）、`distributed.md`（跨节点 2PC/REDISTRIBUTE）

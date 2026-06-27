# 存储引擎 / Astore·Ustore·盘古（Storage Engine）

> 官方章节：CREATE TABLE WITH(storage_type=...)、UNDO 模块、UBTree 索引（guide 2026 §7.12.9、§14.3.37、§12.2.17.14）。
> 命令层面见 `references/ddl-syntax.md`（CREATE/ALTER TABLE WITH 选项、CREATE INDEX USING UBTREE）。

> **风险评分**：变更率 2/5 × 缺陷密度 4/5 = 8/25（中）

## 1. 特性语义

GaussDB 支持多种存储引擎，建表时通过 `WITH(storage_type=...)` 显式指定，或由 GUC
`enable_default_ustore_table` 决定默认引擎。引擎之间在**事务实现、MVCC、崩溃恢复、索引、压缩**
等维度语义不同，是 PG 不具备的特有能力。

- **Astore（堆表，默认）**：append-only 历史版本 + 当前元组同页存放，旧版本由 VACUUM 回收；
  索引类型 `heap`/`btree`；不支持原地更新，UPDATE 全列重写。
- **Ustore（undo + ubtree）**：旧版本统一存入 **undo 回滚段**，由 undo 回收线程统一清理；
  索引类型 `uheap`/`ubtree`；支持**原地更新**（in-place update），数据页只保留最新版本。
- **盘古引擎**：分布式存储层增强，配合 segment=on 大页式数据表，面向分析/混合负载。
- 引擎切换：`ALTER TABLE ... RESET (storage_type)` 不支持跨引擎在线转换；需重建表。
- 崩溃恢复：Astore 依赖 WAL + 历史版本；Ustore 依赖 undo 回滚段做事务回滚与一致性。
- UBTree（Ustore 专用 B-Tree）：额外维护可见性信息，支持 unique 延迟检查；目前仅 B-Tree/UBTree
  支持唯一索引（guide §14.3.37）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md)（大字段 LOB 上限随引擎变化）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 引擎类型 | astore / ustore / 盘古 | guide §7.12.9 WITH 选项 |
| 默认引擎 GUC | enable_default_ustore_table=on/off | guide 行 23094 |
| 索引类型 | btree / ubtree / hash / 其它 | guide §14.3.37 |
| 历史版本位置 | 同页（Astore）/ undo 段（Ustore） | guide §14.3.37 |
| UPDATE 方式 | 全列重写（Astore）/ 原地（Ustore） | guide 行 25864 |
| segment 选项 | segment=on / off | guide 行 59263 |
| orientation | row / column | guide 行 55792 |
| LOB 上限 | astore 32TB-1 / ustore 1GB-1 | guide 行 33322/33375 |
| VACUUM 行为 | 清理同页死元组 / undo 回收 | guide 行 2301-2303 |

## 3. 等价类与期望行为

### 3.1 引擎 × 索引兼容

| 引擎 | 索引 | 等价类代表 | 期望 |
|------|------|-----------|------|
| astore | btree | `WITH(storage_type=astore)` + `USING BTREE` | 正常 |
| astore | ubtree | `USING UBTREE` | **报错/忽略**（UBTree 仅 Ustore） |
| ustore | ubtree | `WITH(storage_type=ustore)` + `USING UBTREE` | 正常，支持可见性 |
| ustore | btree | `USING BTREE` | 视版本；多数报错（需 ubtree） |
| 盘古 | btree | segment=on + astore | 正常，大页式 |

### 3.2 UPDATE 语义差异

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 Astore UPDATE | astore 表改非键列 | 旧行保留为新版本，全列重写；VACUUM 前膨胀 |
| EC2 Ustore UPDATE | ustore 表改非键列 | 原地更新，旧版本入 undo，数据页仅最新 |
| EC3 Ustore UPDATE 键列 | 改索引列 | ubtree 同步更新；触发 unique 延迟检查 |

### 3.3 历史版本 / 崩溃恢复

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 Astore 回滚 | abort 后读 | 历史版本同页，可见性判断取旧值 |
| EC2 Ustore 回滚 | abort 后读 | undo 回滚段恢复旧值，数据页已是最新 |
| EC3 Astore 崩溃恢复 | kill + 重启 | WAL replay + 历史版本 |
| EC4 Ustore 崩溃恢复 | kill + 重启 | undo 回滚段回滚未提交事务 |

### 3.4 引擎切换 / 不支持特性

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 跨引擎 ALTER | `ALTER TABLE t RESET(storage_type)` | 报错（不支持在线切换） |
| EC2 Ustore SET 类型字段 | ustore 表含 SET 列 | 报错（guide 行 35596） |
| EC3 PBE + ustore | 预编译语句 + ustore | 视版本支持（guide 行 6394） |

### 3.5 LOB 上限差异

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 astore BLOB | astore 表 BLOB 列 | 上限 32TB-1 |
| EC2 ustore BLOB | ustore 表 BLOB 列 | 上限 1GB-1 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| LOB astore 上限 | 32TB-1 | 正常；超则报错 |
| LOB ustore 上限 | 1GB-1 | 正常；超则报错 |
| enable_default_ustore_table | on / off | 决定无显式 storage_type 时默认引擎 |
| UBTree unique 检查 | 延迟 / 即时 | Ustore 唯一索引延迟检查 |
| undo 回收阈值 | global_recycle_xid | undo 回收线程统一清理旧版本 |

## 5. 组合覆盖建议

- **引擎 × 索引类型**：核心矩阵。必测 astore+ubtree（报错）、ustore+ubtree（正常）、ustore+btree（版本差异）。
- **引擎 × UPDATE 方式**：Astore 全列重写 vs Ustore 原地，性能与可见性回归。
- **引擎 × 崩溃恢复**：Astore 历史版本 vs Ustore undo 回滚，事务回滚正确性。
- **引擎 × LOB 上限**：astore 32TB vs ustore 1GB，跨引擎大字段边界。
- **GUC 默认引擎 × 显式 storage_type**：enable_default_ustore_table=on 时无显式指定走 ustore。
- 与 `ddl-syntax.md` 的 CREATE TABLE WITH 选项交叉。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | enable_default_ustore_table、UBTree unique 延迟检查、PBE+ustore 支持 | 默认引擎切换、唯一索引语义、预编译兼容 |
| 后续 | 盘古引擎扩展、跨引擎在线转换（暂不支持） | 切换可行性、引擎特性矩阵完整性 |

## 7. 关联命令

- `references/ddl-syntax.md`（CREATE/ALTER TABLE WITH storage_type/segment/orientation/compression、CREATE INDEX USING UBTREE）
- 系统视图：`PGXC_NODE`、undo 回收相关视图（global_recycle_xid）
- 系统函数：`gs_parse_page_bypath`（heap/uheap 页解析）、`gs_xlogdump_bylastlsn`

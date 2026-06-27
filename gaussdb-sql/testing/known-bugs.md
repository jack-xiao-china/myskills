# 已知 Bug 案例库（Known Bug Cases）

> 权威源：GaussDB/openGauss 官方文档 `D:\Jack.Xiao\dbtools\docs\gaussdb-sql-guide-2026.md`。
> 互补源：sqlancer v2.7.9 真实根因（见 `domains/rls.md` §3.1、`domains/crash-recovery.md` §3）。
> 形态：`bug ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法`。
> 维护节奏：每轮 sqlancer 运行发现的新 bug 追加；从 GaussDB/openGauss Release Notes 定期提取（见 §3）。

## 1. 目的

本案例库收录 GaussDB/openGauss 在各域已确认的真实 bug 与陷阱，服务于三件事：

- **(a) 验证 oracle 有效性**——每个 bug 标注关联 oracle（NoREC/TLP/PQS/CERT/EET/FUZZER），
  证明该 oracle 在该 bug 的触发场景下能（或不能）检出差异，从而评估 oracle 对真实缺陷的覆盖力。
  若某 bug 无关联 oracle，则标 `—`，提示该缺陷超出当前 oracle 覆盖面，是 oracle/生成器扩展的候选点。
- **(b) 为 mutation testing 提供变异源**——每个 bug 提取"变异模式"（如分布式 Stream 重分布、
  Ustore undo 回滚、Oracle 空串=NULL、RLS 无 WITH CHECK），注入测试集中计算 kill rate（见 §4）。
- **(c) 为新域/新因子必要性提供证据**——当某域出现多个无 oracle 覆盖的 bug
  （如 crash-recovery / distributed / storage-engine / masking 域多为 FUZZER/—），
  即为该域需引入专用因子/等价类的直接证据。

> 与 sqlancer v2.7.9 真实根因互补：v2.7.9 根因（如 BUG-011 的 FORCE RLS 假阳性）是
> "sqlancer 自身生成器/校验逻辑缺陷"；本案例库是"被测系统（GaussDB）的真实缺陷/陷阱"。
> 两者共同构成测试知识库的完整证据链。

## 2. 案例表

> 列说明：
> - **关联域**：见 `domains/` 下对应文件（`crash-recovery.md`、`distributed.md`、`rls.md`、`masking.md`、`oracle-compat.md`、`storage-engine.md`、`indexing.md`、`mvcc-concurrency.md`、`ddl-dml-concurrency.md`、`data-integrity.md`）。
> - **关联 oracle**：NoREC（非确定性等价）/ TLP（三值逻辑分区）/ PQS（部分索引/全局索引查询）/ CERT（约束校验）/ EET（表达式等价）/ FUZZER（崩溃/损坏输入）。`—` 表示无 oracle 覆盖。
> - **关联 MR/EC**：metamorphic relation / equivalence class 编号（见各域文件等价类表；MR17 分布式等价 / MR18 Oracle 兼容等价为 GaussDB 特有）。
> - **检测方法**：该 bug 在 sqlancer 框架内可被何种手段触发/观测。

### 2.1 分布式域（distributed）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-001 | 分布式跨节点 JOIN 结果错：Stream Redistribute 重分布键选错/数据落点错，跨节点 JOIN 行数/排序与本地不一致 | openGauss/GaussDB 分布式 | distributed | NoREC | MR17（分布式等价） | 单节点 vs 多节点部署下含跨节点 JOIN 的查询结果对比；强制 NULL/重复重分布键数据 |
| BUG-009 | hash 分布键 NULL 致数据落点错：DISTRIBUTE BY HASH 列含 NULL 时落点与预期不符，致分布式查询结果错 | openGauss/GaussDB 分布式 | distributed | — | distributed §3 hash 分布 EC | 含 NULL hash 分布键的 INSERT + 跨节点查询结果对比 |
| BUG-003 | 分布式 2PC 悬挂事务：PREPARE 后节点故障致事务残留，崩溃恢复后悬挂事务未清理 | openGauss/GaussDB 分布式事务 | mvcc-concurrency / crash-recovery | — | crash-recovery §3 2PC 完整性 EC | PREPARE + 节点故障 + crash recovery；GaussDB/gtm_coord 残留事务检查 |

### 2.2 崩溃恢复域（crash-recovery）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-002 | Ustore undo 回滚错：Ustore 存储引擎 undo 链在崩溃恢复回滚时数据不一致/回滚不完整 | openGauss Ustore | crash-recovery / storage-engine | FUZZER | crash-recovery §3 undo 完整性 EC；storage-engine §3 Ustore EC | Ustore 表 + 事务中崩溃 + recovery 后数据一致性校验 |
| BUG-012 | doublewrite=off 半页写：关闭 doublewrite 时崩溃致半页写（torn page），恢复后数据页撕裂 | openGauss/GaussDB 存储引擎 | crash-recovery / storage-engine | FUZZER | crash-recovery §3 半页写 EC | doublewrite=off + 写入中崩溃 + recovery 后页完整性校验 |

### 2.3 RLS 域（rls）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-004 | RLS 无 WITH CHECK：GaussDB RLS 策略默认无 WITH CHECK，写入（INSERT/UPDATE）不按策略拦截，与 PG 行为不同 | openGauss/GaussDB RLS | rls | — | rls §3 WITH CHECK EC | RLS 策略 + INSERT/UPDATE 违反策略的行；对比 PG 行为 |
| BUG-011 | sqlancer v2.7.9 RLS FORCE 假阳性：生成器生成 `ALTER TABLE ... FORCE ROW LEVEL SECURITY` 但不生成 CREATE POLICY → "FORCE + 0 policy + owner" → default-deny，owner 写入报 42501，被误判为 oracle 假阳性；GaussDB RLS 与 PG 同构，限定读侧（生成器侧缺陷，非 GaussDB bug） | sqlancer v2.7.9 | rls | — | rls §3.1 EC3 | 生成器侧禁用 `FORCE_ROW_LEVEL_SECURITY` 动作；`PostgresAlterTableGenerator.isActionSupported` 返回 false；GaussDB 限定读侧 |

### 2.4 数据脱敏域（masking）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-005 | MASKING 策略组合泄露：多个 MASKING POLICY 叠加（行级 RLS + 列级脱敏）时互相干扰，脱敏列泄露/行级过滤失效 | GaussDB 数据脱敏 | masking | — | masking §3 策略组合 EC | RLS + MASKING 叠加；非授权用户查询脱敏列/受控行，结果对比 |

### 2.5 Oracle 兼容域（oracle-compat）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-006 | Oracle 空串=NULL 致唯一键差异：Oracle 兼容模式下空串视为 NULL，唯一键约束行为与 PG 语义不一致（空串与 NULL 在唯一键上等价） | GaussDB-A Oracle 兼容 | oracle-compat / data-integrity | CERT | MR18（Oracle 兼容等价）；data-integrity §3 唯一键 EC | Oracle 兼容模式下唯一键 + 空串/NULL 插入；对比 PG 语义 |

### 2.6 MVCC/并发域（mvcc-concurrency）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-007 | SERIALIZABLE 退化 RR：GaussDB SERIALIZABLE 隔离级退化为 RR（无 SSI），并发写不触发序列化异常 abort，隔离级推断与实际行为不符 | openGauss/GaussDB 事务 | mvcc-concurrency | TX_INFER | mvcc-concurrency §3 隔离 EC；EC 期望 40001/40P01 | SERIALIZABLE 隔离级 + 并发写冲突；对比 PG SSI 行为 |

### 2.7 索引域（indexing）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-008 | GLOBAL INDEX 与 LOCAL 不一致：分布式表上 GLOBAL INDEX 与 LOCAL INDEX 查询结果不一致，跨节点查询走错索引 | openGauss/GaussDB 分布式索引 | indexing / distributed | PQS | indexing §3 GLOBAL/LOCAL EC；MR17 | 分布式表 + GLOBAL/LOCAL INDEX + 跨节点查询结果对比 |

### 2.8 DDL×DML 并发域（ddl-dml-concurrency）

| ID | 描述 | GaussDB 版本/来源 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|------------------|--------|------------|-----------|---------|
| BUG-010 | ONLINE DDL 残留 online$$ddl$$：ONLINE DDL 中途失败/中断致中间表 `*.online$$ddl$$*` 残留，后续 DDL/DML 受影响 | openGauss/GaussDB DDL | ddl-dml-concurrency | — | ddl-dml-concurrency §3 ONLINE DDL EC | ONLINE DDL 中断 + 残留中间表检查；后续 DDL/DML 行为校验 |

## 3. 案例维护

- **追加触发**：每轮 sqlancer 运行若发现新 bug（含崩溃、错误结果、规划器失败、2PC 悬挂、脱敏泄露），
  追加一条案例，补全关联域/oracle/MR/EC 与检测方法列；无法归类的 bug 单列"待归类"小节。
- **定期提取**：从 GaussDB/openGauss Release Notes 与 commit log 定期提取已合入的修复，
  标注 `pending-release`。
- **去重**：同一根因跨版本的多次修复合并为一条，在"GaussDB 版本/来源"列标注多版本。
- **oracle 覆盖审计**：定期统计 `关联 oracle = —` 的案例比例；当前 12 条中 7 条为 `—`
  （BUG-002/003/004/005/009/010/011），比例 58%，提示 crash-recovery / distributed /
  storage-engine / masking / rls-write 侧当前 oracle 覆盖面不足，需扩展（新增 oracle 或新增生成器规则）。

## 4. 与 mutation score 的关系

案例库即 mutation testing 的**变异源**——每个 bug 对应一种"优化器/执行器/存储引擎/分布式层可能犯的错误模式"：

- 从每个 bug 提取**变异模式**（如 BUG-001 的 Stream 重分布键选错、BUG-002 的 Ustore undo 回滚不完整、
  BUG-004 的 RLS 无 WITH CHECK、BUG-006 的 Oracle 空串=NULL、BUG-007 的 SERIALIZABLE 退化 RR、
  BUG-008 的 GLOBAL/LOCAL 索引选错）。
- 将变异模式注入测试集（如对查询等价变形的中间表达式施加该错误变换），生成**变异体**。
- 用现有测试集（sqlancer 各 oracle 的等价校验用例）跑变异体，计算 **kill rate**：
  - 被 oracle 检出结果差异 → killed（oracle 有效）。
  - 未被检出 → survived（oracle 对该缺陷盲区，需扩展）。
- **目标**：kill rate ≥ 阈值的 bug 模式视为"已覆盖"；survived 的模式回填到 §2 的 `关联 oracle` 列
  标注 `survived`，并驱动新因子/等价类立项（联动 §3 的 oracle 覆盖审计）。

> 因此 §2 案例表既是"已知缺陷台账"，也是 mutation testing 的变异源种子库——
> 案例越多，变异体覆盖的错误模式越广，mutation score 对 oracle 有效性的评估越可信。
> 当前 BUG-002/003/004/005/009/010/011 共 7 条无 oracle 覆盖，是变异测试的优先扩展方向。

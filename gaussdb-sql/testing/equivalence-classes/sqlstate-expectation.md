# 共用等价类：SQLSTATE 预期分类（sqlstate-expectation）

> 跨域共用等价类分类。GaussDB（openGauss）错误码体系为 PG 派生 SQLSTATE + GaussDB 特有错误。
> 所有域 §3"期望行为/SQLSTATE"列须按本表归类。这是 sqlancer 判断"错误是否预期内"（容忍）
> vs"假阳性"（需修复）的总线。

## 分类

| 类 | 含义 | sqlancer 处置 | 代表 SQLSTATE |
|----|------|--------------|--------------|
| **A 预期容忍** | 随机生成合理触发的语义/约束错误，oracle 应放过 | 计入 `COMMON_EXPECTED_SQLSTATES`，不报 AssertionError | 22\* / 23\* / 42\*（除 42501）/ 2BP01 / 55006 / 0A000 等（PG 派生） |
| **B 关注点** | 与特定特性强相关、历史假阳性源，需单独登记等价类 | 单独等价类 + 生成器约束，避免误触 | 40001(无 SSI，极少) / 40P01(死锁) / **42501(RLS/MASKING)** / 55P03(NOWAIT) |
| **C 工具层** | 环境/连接/资源/取消类，非被测语义 | 工具脚本分类，不计 oracle 失败 | 08\* / 28\* / 53\* / 57\* / 58\* |

## GaussDB 错误码体系说明

GaussDB/openGauss 的 SQLSTATE 与 PostgreSQL 高度兼容（前 2 位类码一致），并叠加以下特有层：

1. **PG 派生 SQLSTATE**——22\*/23\*/42\* 等类码语义与 PG18 一致，可直接复用 pg183 的容忍集。
2. **GaussDB 特有错误**——分布式（CN/DN 通信）、Ustore undo、数据脱敏（MASKING）违反，
   不在 PG 标准码内，须单独登记等价类（见下表"GaussDB 特有"行）。
3. **locale 无关**——分类基于 SQLSTATE 而非错误文本（见 `factors/locale-encoding.md`）。

## 判定规则

1. 先看 SQLSTATE 类（前 2 位）→ 上表归类。
2. 类内子类例外（如 42 类下的 **42501** 归 B，非 A）。
3. 同一错误在不同域可能归不同类：42501 在 rls/masking 域是 **B（假阳性源）**，
   在其他域若无 RLS/MASKING 上下文则可能是 A（普通权限不足）。
4. **40001 特殊说明**：GaussDB 无 PostgreSQL 的 SSI（Serializable Snapshot Isolation），
   串行化隔离下 40001 极少触发；若测试中高频出现 40001，应排查是否为分布式/锁升级引起，
   归 B 关注点而非 A 容忍。
5. **locale 无关**：分类基于 SQLSTATE 而非错误文本。

## 与各域的映射

| 域 | A 容忍代表 | B 关注点 |
|----|-----------|---------|
| datatypes | 22003/22007/22012/22P02 | — |
| mvcc-concurrency | — | 40001(无 SSI，极少)/40P01(死锁回归) |
| indexing | 42P16/55006 | CONCURRENTLY 失效 |
| rls | — | **42501(default-deny)** |
| masking | — | **42501(脱敏拒绝)/GAUSS-特有脱敏违反** |
| storage-engine | — | Ustore undo 错误、Astore/Ustore 行为分歧 |
| distributed | — | **CN/DN 通信错误、Stream 计划不一致** |
| oracle-compat | — | A 模式 vs PG 模式语义分歧（空串=NULL 等） |
| partitioning | 23514/42P17 | 无 DEFAULT 无匹配 |
| functions-operators | 42P16 | IMMUTABLE 误标 |
| type-conversion | 42846/42725/42P18 | — |
| query-optimization | — | 估算偏差致计划错、分布式计划选择错 |
| error-codes | （本表自身） | locale×SQLSTATE、GaussDB 特有码 |

## GaussDB 特有错误（非 PG 标准码）

| 特有类 | 触发场景 | 归类 | 处置 |
|--------|---------|------|------|
| **分布式 CN/DN 通信错误** | Stream 计划执行中 CN↔DN 链路异常、节点不可达 | **B 关注点** | 单独等价类（见 `domains/distributed.md`），生成器约束避免误触分布式故障 |
| **Ustore undo 错误** | Ustore 引擎 undo 回滚失败、undo 元数据损坏 | **B 关注点** | 见 `domains/storage-engine.md`，避免在 undo 路径上随机生成 |
| **MASKING 脱敏违反** | 数据脱敏策略阻断查询、越权读取被屏蔽列 | **B 关注点** | 见 `domains/masking.md`，从生成器侧禁用越权路径，不入容忍集 |
| **Oracle 兼容语义违反** | A 模式下空串当 NULL、DATE 精度/函数语义偏差 | **B 关注点** | 见 `domains/oracle-compat.md`，A/PG 模式跨模式比较归 MR18 |

## 使用方式

- 写新域等价类时，"期望 SQLSTATE"列末尾标 `(A/B/C)` 指向本表。
- sqlancer 适配新特性时，先按本表判定错误归类，再决定是加 `COMMON_EXPECTED_SQLSTATES`
  还是加生成器约束。
- GaussDB 特有错误（分布式/Ustore/MASKING/Oracle 兼容）**不进 A 容忍集**，
  一律走 B 关注点 + 生成器约束路径。

## 与 sqlancer 对接

GaussDB provider 在 sqlancer 中复用 PostgreSQL 的 `SQLQueryAdapter` 路径，
`COMMON_EXPECTED_SQLSTATES` 即本表 A 类的子集实现
（22\* / 23\* / 42\* 大部分 / 2BP01 / 55006 / 0A000 …）。

- **B 类 42501 不入容忍集**：RLS/MASKING 假阳性应从生成器侧禁用
  （见 `domains/rls.md`、`domains/masking.md`）。
- **B 类 40001/40P01 不入容忍集**：并发回归与死锁单独等价类处理
  （见 `domains/mvcc-concurrency.md`）；GaussDB 无 SSI，40001 高频出现即异常信号。
- **GaussDB 特有码不入容忍集**：分布式/Ustore/MASKING/Oracle 兼容错误一律 B 关注点。

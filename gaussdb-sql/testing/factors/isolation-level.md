# 共用因子：隔离级（isolation-level）

> 跨域共用因子。被引用：`mvcc-concurrency` · `distributed` · `query-optimization`。
> 适配自 pg183；**GaussDB 未实现真正 SSI，SERIALIZABLE 退化为 RR（快照隔离），无 40001 序列化 abort**。

## 定义

事务隔离级，决定可见性与冲突 abort 行为。GaussDB 实现两级有效语义（RU≡RC、RR），
SERIALIZABLE 在内部退化为 RR（快照隔离），**不产生序列化失败**——是相对 PG SSI 的核心差异。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| Read Uncommitted | ≡ Read Committed（映射） | guide 事务章、继承 PG Ch 13.2 |
| Read Committed | 默认；每语句新快照 | guide 事务章 |
| Repeatable Read | 事务级快照；阻止 phantom | guide 事务章 |
| Serializable | **退化为 RR（快照隔离）**；无 SSI、无 40001 | guide 事务章、`mvcc-concurrency.md` |
| 分布式事务隔离 | CN 协调跨 DN 事务可见性 | `distributed.md` |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 RC 默认 | — | 不可重复读/幻读可能 |
| EC2 RR | — | 阻止 phantom（回归点） |
| EC3 SERIALIZABLE≡RR | 并发写依赖 | **不 abort 40001**；写冲突走第一更新者胜（行锁等待/死锁） |
| EC4 RC + ON CONFLICT | 并发冲突 | 行为微妙 |
| EC5 RR + ON CONFLICT | 快照不一致 | 报 40001（ON CONFLICT 路径，非 SSI） |
| EC6 分布式跨 DN | 多节点事务 | CN 协调 2PC；节点失败影响全局可见性 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，隔离×冲突矩阵（SERIALIZABLE 退化 RR） |
| distributed | `distributed.md` | 分布式事务跨 DN 隔离与可见性 |
| query-optimization | `query-optimization.md` | 隔离级与并行/向量化快照一致性 |

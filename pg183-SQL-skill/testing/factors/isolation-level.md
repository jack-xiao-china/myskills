# 共用因子：隔离级（isolation-level）

> 跨域共用因子。被引用：`mvcc-concurrency` · `logical-replication` · `parallel-query`。

## 定义

事务隔离级，决定可见性与冲突 abort 行为。PG 内部实现 3 级（RU≡RC），SSI 实现 Serializable。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| Read Uncommitted | ≡ Read Committed（PG 映射） | Ch 13.2 |
| Read Committed | 默认；每语句新快照 | Ch 13.2.1 |
| Repeatable Read | 事务级快照；阻止 phantom（PG 加强） | Ch 13.2.2 |
| Serializable | SSI；阻止序列化异常，冲突 abort 40001 | Ch 13.2.3 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 RC 默认 | — | 不可重复读/幻读可能 |
| EC2 RR | — | 阻止 phantom（回归点） |
| EC3 SSI 冲突 | 并发写依赖 | abort 40001 |
| EC4 RC + ON CONFLICT | 并发冲突 | 行为微妙（PDF 14513） |
| EC5 RR/SSI + ON CONFLICT | 快照不一致 | 40001 abort |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| mvcc-concurrency | `mvcc-concurrency.md` | 主因子，隔离×冲突矩阵 |
| logical-replication | `logical-replication.md` | 订阅事务隔离影响复制可见性 |
| parallel-query | `parallel-query.md` | 隔离级与并行快照一致性 |

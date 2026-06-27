# 共用因子：并行安全（parallel-safety）

> 跨域共用因子。被引用：`functions-operators` · `parallel-query`。

## 定义

函数/操作在并行查询中的安全分级，决定能否在 worker 执行、是否禁用整查询并行。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| PARALLEL SAFE | 可在 worker 执行 | Ch 15.4 |
| PARALLEL RESTRICTED | 仅 leader；不出现在 Gather 下 | Ch 15.4 |
| PARALLEL UNSAFE | 连 leader 也不行；出现则**整查询禁并行** | Ch 15.4 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 SAFE | `lower()` 标 SAFE | 可在 worker |
| EC2 RESTRICTED | 查询非引用表/临时序列 | 仅 leader；规划器不延迟求值 |
| EC3 UNSAFE | 写临时表/非可重入 | 整查询串行 |
| EC4 误标 SAFE | 实 UNSAFE 标 SAFE | 并行结果错误（高危） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| functions-operators | `functions-operators.md` | 函数定义属性之一（§3.x 并行标注） |
| parallel-query | `parallel-query.md` | 主因子，决定计划能否并行（§3.1） |

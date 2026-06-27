# 共用等价类：SQLSTATE 预期分类（sqlstate-expectation）

> 跨域共用等价类分类。所有域 §3"期望行为/SQLSTATE"列须按本表归类。
> 这是 sqlancer 判断"错误是否预期内"（容忍）vs"假阳性"（需修复）的总线。

## 分类

| 类 | 含义 | sqlancer 处置 | 代表 SQLSTATE |
|----|------|--------------|--------------|
| **A 预期容忍** | 随机生成合理触发的语义/约束错误，oracle 应放过 | 计入 `COMMON_EXPECTED_SQLSTATES`，不报 AssertionError | 22\* / 23\* / 42\*（除 42501）/ 2BP01 / 55006 / 0A000 |
| **B 关注点** | 与特定特性强相关、历史假阳性源，需单独登记等价类 | 单独等价类 + 生成器约束，避免误触 | 40001(mvcc) / 40P01(死锁) / **42501(rls)** / 55P03(NOWAIT) |
| **C 工具层** | 环境/连接/资源/取消类，非被测语义 | 工具脚本分类，不计 oracle 失败 | 08\* / 28\* / 53\* / 57\* / 58\* |

## 判定规则

1. 先看 SQLSTATE 类（前 2 位）→ 上表归类。
2. 类内子类例外（如 42 类下的 **42501** 归 B，非 A）。
3. 同一错误在不同域可能归不同类：42501 在 rls 域是 **B（假阳性源）**，
   在其他域若无 RLS 上下文则可能是 A（普通权限不足）。
4. **locale 无关**：分类基于 SQLSTATE 而非错误文本（见 `factors/locale-encoding.md`）。

## 与各域的映射

| 域 | A 容忍代表 | B 关注点 |
|----|-----------|---------|
| datatypes | 22003/22007/22012/22P02 | — |
| mvcc-concurrency | 40001(SSI) | 40001/40P01(并发回归) |
| indexing | 42P16/55006 | CONCURRENTLY 失效 |
| rls | — | **42501(default-deny，v2.7.9 根因)** |
| physical-storage | — | 超 1GB |
| partitioning | 23514/42P17 | 无 DEFAULT 无匹配 |
| parallel-query | — | 并行结果不等价 |
| functions-operators | 42P16 | IMMUTABLE 误标 |
| type-conversion | 42846/42725/42P18 | — |
| full-text-search | — | GiST recheck |
| logical-replication | — | RLS×复制冲突 |
| planner-stats | — | 估算偏差致计划错 |
| error-codes | （本表自身） | locale×SQLSTATE |

## 使用方式

- 写新域等价类时，"期望 SQLSTATE"列末尾标 `(A/B/C)` 指向本表。
- sqlancer 适配新特性时，先按本表判定错误归类，再决定是加 `COMMON_EXPECTED_SQLSTATES`
  还是加生成器约束。

## v2.7.9 已落地

`SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` = 本表 A 类的子集实现
（22\* / 23\* / 42\* 大部分 / 2BP01 / 55006 / 0A000 …）。
B 类 42501 未入容忍集（因 RLS 假阳性应从生成器侧禁用，见 `domains/rls.md` §3.1）。

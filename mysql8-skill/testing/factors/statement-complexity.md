# 共用因子：语句复杂度（statement-complexity）

> 跨域共用因子。被引用：`query-optimization` · `type-conversion`。

## 定义

SQL 语句的结构复杂度，影响解析器/优化器的代码路径覆盖与 bug 暴露面。
是子查询物化、谓词下推、UNION 共同类型推导、CTE/窗口函数路径触发的共同输入维度。
**与 PG 关键差异**：MySQL 8.0+ 才有 CTE/窗口函数；无 `FULL OUTER JOIN`、
无 `CUBE`/`GROUPING SETS`（仅 `ROLLUP`）、无 `INTERSECT`/`EXCEPT`（仅 `UNION`/`UNION ALL`）。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 表源 | 单表 / 多 JOIN（`INNER`/`LEFT`/`RIGHT`/`CROSS`；**无 `FULL OUTER`**） | Ch 15.2.13（JOIN） |
| 子查询 | 非相关 / 相关；`EXISTS`/`IN`/标量子查询 | Ch 14.1（Subquery） |
| CTE | `WITH`（8.0+，默认内联）/ 递归 `WITH RECURSIVE` | Ch 15.2.20（WITH） |
| 派生表 | `LATERAL` 派生表（8.0.14+） | Ch 15.2.15.5 |
| 窗口 | 单窗口 / 多窗口函数 / 嵌套窗口框架（8.0+） | Ch 14.21（Window Functions） |
| 分组 | `GROUP BY` / `ROLLUP`（**无 `CUBE`/`GROUPING SETS`**） | Ch 14.20（GROUP BY）、14.20.3 |
| 集合操作 | `UNION` / `UNION ALL`（**无 `INTERSECT`/`EXCEPT`**） | Ch 15.2.18（UNION） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 简单单表 | `SELECT ... FROM t WHERE` | 最短路径，覆盖面最低 |
| EC2 多 JOIN | N 表 JOIN（含 `LEFT`/`RIGHT`/`CROSS`） | 连接顺序搜索；nested loop vs hash join（8.0.18+） |
| EC3 相关子查询 | `WHERE EXISTS (SELECT ... WHERE c=t.c)` | 物化/半连接变换；`FirstMatch`/`Materialize` 策略 |
| EC4 递归 CTE | `WITH RECURSIVE` | 迭代求值；终止条件与 `cte_max_recursion_depth` |
| EC5 窗口+分组 | 窗口函数与 `ROLLUP` 共存 | 排序/filesort 路径切换；窗口与聚合共存 |
| EC6 深嵌套集合操作 | 多层 `UNION`/`UNION ALL` | 共同类型推导链；列数/类型推导 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，触发子查询物化/半连接/谓词下推/连接顺序搜索 |
| type-conversion | `type-conversion.md` | `UNION`/集合操作需推导共同类型；`CASE`/`COALESCE` 共同类型推导 |

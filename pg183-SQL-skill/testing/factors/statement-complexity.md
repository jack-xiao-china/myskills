# 共用因子：语句复杂度（statement-complexity）

> 跨域共用因子。被引用：`query-optimization` · `type-conversion` · `planner-stats`。

## 定义

SQL 语句的结构复杂度，影响解析器/变换器/规划器的代码路径覆盖与 bug 暴露面。
是子查询拉平、谓词下推、UNION 共同类型推导、多列统计触发的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 表源 | 单表 / 多 JOIN（含 CROSS/OUTER/ANTI） | Ch 4、7 |
| 子查询 | 非相关 / 相关 | Ch 4.2（Subqueries） |
| CTE | 内联（默认 MATERIALIZED=false）/ 物化 / 递归（WITH RECURSIVE） | Ch 7.8、7.9 |
| 窗口 | 单窗口 / 多窗口函数 / 嵌套窗口框架 | Ch 4.2.8（Window Functions） |
| 分组 | GROUP BY / GROUPING SETS / CUBE / ROLLUP 嵌套 | Ch 7.5 |
| 集合操作 | UNION / UNION ALL / INTERSECT / EXCEPT（可嵌套） | Ch 7.4 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 简单单表 | `SELECT ... FROM t WHERE` | 最短路径，覆盖面最低 |
| EC2 多 JOIN | N 表 JOIN（含 OUTER/ANTI） | 连接顺序搜索；JoinType 分支 |
| EC3 相关子查询 | `WHERE EXISTS (SELECT ... WHERE c=t.c)` | 拉平/不拉平决策；嵌套循环 vs HashJoin |
| EC4 递归 CTE | `WITH RECURSIVE` | 迭代求值；终止条件与唯一性去重 |
| EC5 窗口+分组 | 窗口函数与 GROUPING SETS 共存 | 排序/HashAgg 路径切换 |
| EC6 深嵌套集合操作 | 多层 UNION/INTERSECT/EXCEPT | 共同类型推导链；集合优先级解析 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，触发子查询拉平/谓词下推/连接顺序搜索 |
| type-conversion | `type-conversion.md` | UNION/集合操作需推导共同类型；CASE/COALESCE 共同类型 |
| planner-stats | `planner-stats.md` | 多 JOIN/相关子查询触发多列统计需求 |

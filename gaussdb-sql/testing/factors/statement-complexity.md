# 共用因子：语句复杂度（statement-complexity）

> 跨域共用因子。被引用：`query-optimization` · `type-conversion` · `oracle-compat`。
> 适配自 pg183；GaussDB 优化器变换路径与 PG 同构，叠加 Oracle 兼容语法（CONNECT BY / 外连接 `(+)`）。

## 定义

SQL 语句的结构复杂度，影响解析器/变换器/规划器的代码路径覆盖与 bug 暴露面。
是子查询拉平、谓词下推、UNION 共同类型推导、多列统计触发、Oracle 兼容语法解析的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 表源 | 单表 / 多 JOIN（含 CROSS/OUTER/ANTI） | guide 查询章、继承 PG Ch 4/7 |
| 子查询 | 非相关 / 相关 | 继承 PG Ch 4.2 |
| CTE | 内联（MATERIALIZED=false）/ 物化 / 递归（WITH RECURSIVE） | 继承 PG Ch 7.8/7.9 |
| 窗口 | 单窗口 / 多窗口函数 / 嵌套框架 | 继承 PG Ch 4.2.8 |
| 分组 | GROUP BY / GROUPING SETS / CUBE / ROLLUP | 继承 PG Ch 7.5 |
| 集合操作 | UNION / UNION ALL / INTERSECT / EXCEPT | 继承 PG Ch 7.4 |
| Oracle 递归 | CONNECT BY / START WITH（A 模式） | `oracle-compat.md`、guide Oracle 兼容章 |
| Oracle 外连接 | `t1.col(+) = t2.col`（A 模式） | `oracle-compat.md` |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 简单单表 | `SELECT ... FROM t WHERE` | 最短路径，覆盖面最低 |
| EC2 多 JOIN | N 表 JOIN（含 OUTER/ANTI） | 连接顺序搜索；JoinType 分支 |
| EC3 相关子查询 | `WHERE EXISTS (SELECT ... WHERE c=t.c)` | 拉平/不拉平决策；嵌套循环 vs HashJoin |
| EC4 递归 CTE | `WITH RECURSIVE` | 迭代求值；终止条件与唯一性去重 |
| EC5 窗口+分组 | 窗口函数与 GROUPING SETS 共存 | 排序/HashAgg 路径切换 |
| EC6 深嵌套集合操作 | 多层 UNION/INTERSECT/EXCEPT | 共同类型推导链；集合优先级解析 |
| EC7 Oracle CONNECT BY | `CONNECT BY PRIOR` | 递归求值；与 WITH RECURSIVE 语义对齐（MR18） |
| EC8 Oracle 外连接 `(+)` | `t1.x(+) = t2.x` | 转换为 RIGHT/LEFT JOIN；侧与 NULL 补齐 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，触发子查询拉平/谓词下推/连接顺序搜索 |
| type-conversion | `type-conversion.md` | UNION/集合操作需推导共同类型；CASE/COALESCE 共同类型 |
| oracle-compat | `oracle-compat.md` | CONNECT BY / `(+)` 解析与 PG 等价语义对齐 |

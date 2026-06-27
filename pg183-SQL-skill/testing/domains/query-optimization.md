# 查询优化（Query Optimization）

> 官方章节：Ch 14.2 Statistics Used by the Planner（PDF 第 14543 行起）、
> Ch 61 Genetic Query Optimization（第 59852 行起）、Ch 69 How the Planner Uses
> Statistics（第 63213 行起）；配置开关见 Ch 19（`enable_*`，第 17797 行起）。
> PG18 变更见 Appendix E.4.3.1.1 Optimizer（第 68779 行起）。
> 命令语法见 `references/select-syntax.md`；本域聚焦**变换 × 等价性**——
> 是 SQLancer NoREC/PQS/TLP/JIR/SONAR 全部 oracle 的打击面，最高风险域。

> **风险评分**：变更率 5/5 × 缺陷密度 5/5 = 25/25（最高）

## 1. 特性语义

优化器通过**变换（transformation）**将查询重写为语义等价但更优的形态，再由成本
模型选计划。等价变换是元变测试（metamorphic testing）的基础：原写法与重写形态的
结果集必须一致，任何不一致即优化器 bug。关键变换：

| 变换 | 语义 | 开关/条件 | 来源 |
|------|------|----------|------|
| 子查询拉平（pullup_sublink） | `IN/EXISTS` 子查询→半连接/反连接 | 默认开 | Ch 7.8、14.2 |
| JOIN 重排序 | 交换 join 顺序选最廉 | `< geqo_threshold` 穷举；≥ 阈值 GEQO | Ch 61、第 15547 行 |
| 常量折叠 | IMMUTABLE 函数/常量计划期求值 | 函数须 IMMUTABLE | Ch 36.7、`function-volatility` |
| 谓词下推 | WHERE 谓词推入子查询/JOIN 内表 | 受连接类型约束 | Ch 14.2 |
| OR→ANY / ScalarArrayOp | OR 列表→`x = ANY(arr)` | 默认开 | E.4.3.1.1 |
| self-join 消除 | 自连接→单次扫描 | `enable_self_join_elimination`（默认 on，第 17836 行）| E.4.3.1.1 |
| `IN(VALUES)`→`x=ANY` | VALUES 形式→ANY | 默认开 | E.4.3.1.1 |
| OR-clause→数组 | OR 子句→数组走索引 | 默认开 | E.4.3.1.1 |
| DISTINCT 键重排 | DISTINCT 键内部重排免排序 | `enable_distinct_reordering`（默认 on，第 17797 行）| E.4.3.1.1 |
| GROUP BY 冗余列忽略 | 函数依赖冗余列丢弃 | 含全唯一索引列即忽略其余同表列 | E.4.3.1.1、第 15388 行 |
| HAVING→WHERE 下推 | GROUPING SETS 的 HAVING 下推 WHERE | 默认开 | E.4.3.1.1 |
| Right Semi Join | 半连接右半计划 | 默认开 | E.4.3.1.1 |
| Merge join + incremental sort | merge join 复用前缀排序 | 默认开 | 第 14925 行、E.4.3.1.1 |
| partitionwise join | 分区表按匹配分区分别 join | `enable_partitionwise_join`（默认 off，第 17830 行）| E.4.3.1.1 |
| CTE 内联/物化 | `MATERIALIZED`/`NOT MATERIALIZED` 控制折叠 | 非递归无副作用默认内联 | 第 4137 行 |
| PlaceHolderVar 透传 | PHV 在外连接下正确传递 | — | E.4.3.1.1 |

> 危险根源：WHERE/HAVING 中布尔表达式可按布尔代数**任意重排**（第 1813 行）——
> 这是 VOLATILE 函数/副作用被错误重排的入口，也是常量折叠误标的放大器。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md)（常量折叠/预计算） · [statement-complexity](../factors/statement-complexity.md)（子查询/CTE/窗口/集合） · [data-volume](../factors/data-volume.md)（GEQO/并行触发） · [data-distribution](../factors/data-distribution.md)（选择性/函数依赖）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（等价变换结果不一致归 B；并行结果不等价归 B；IMMUTABLE 误标归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 变换类型 | 子查询拉平 / JOIN重排序 / 常量折叠 / 谓词下推 / OR→ANY / self-join消除 / DISTINCT重排 / GROUP BY冗余列 / HAVING下推 / Right Semi / Merge+inc sort / partitionwise / CTE内联 | Ch 14.2、61、E.4.3.1.1 |
| 谓词形态 | 简单 / AND / OR / NOT / IN / EXISTS / `=ANY` | Ch 4.2、9.24 |
| JOIN 形态 | inner / left / right / full / semi / anti / cross | Ch 7.2.1 |
| 子查询相关性 | 非相关 / 相关 | Ch 9.24 |
| CTE 物化 | 内联（NOT MATERIALIZED）/ 物化（MATERIALIZED）/ 递归（WITH RECURSIVE） | 第 4137 行 |
| 窗口函数 | 无 / 单窗口 / 多窗口 / 嵌套框架 | Ch 4.2.8、9.22 |
| GROUPING SETS | 无 / GROUPING SETS / CUBE / ROLLUP（可嵌套） | 第 3742 行 |
| 集合操作 | UNION / UNION ALL / INTERSECT / EXCEPT（可嵌套） | Ch 7.4 |
| 函数稳定性 | IMMUTABLE / STABLE / VOLATILE（见共用因子） | `function-volatility` |
| 语句复杂度 | 单表 / 多JOIN / 相关子查询 / 递归CTE / 窗口+分组 / 深嵌套集合（见共用因子） | `statement-complexity` |
| 数据量 | 空表 / 小 / 中 / 大（见共用因子） | `data-volume` |
| 数据分布 | 均匀 / 偏斜 / 函数依赖 / 稀疏（见共用因子） | `data-distribution` |
| GEQO 触发 | FROM 项 `< 12`（穷举）/ `≥ geqo_threshold`（GEQO） | 第 15547、17894 行 |
| 并行 | 串行 / 并行（见 `parallel-query.md`） | Ch 15 |

## 3. 等价类与期望行为

> 核心：**等价变换须结果集一致**——这是 NoREC/PQS/TLP/JIR/SONAR 元变 oracle
> 的判定基础。下列 EC1–EC8 为"须一致"正向类；EC9–EC11 为**危险反例**（bug 高发）。

### 3.1 子查询拉平

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 相关子查询 | EC1 `EXISTS`→半连接 | `WHERE EXISTS(SELECT 1 WHERE c=t.c)` | 拉平后结果一致 |
| 非相关 `IN` | EC2 `IN`→半连接/ScalarArrayOp | `WHERE x IN (SELECT y)` | 结果一致 |
| 反连接 | EC3 `NOT IN`/`NOT EXISTS`→anti-join | `WHERE NOT EXISTS(...)` | NULL 语义须保持一致 |

### 3.2 谓词下推

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 下推到子查询 | EC4 下推后一致 | `WHERE p` 推入子查询 | 结果一致 |
| 下推到内连接 | EC5 inner join 下推 | 谓词推入任一侧 | 结果一致 |
| **LEFT JOIN 内表下推** | **EC9 危险**（见 §3.6） | 左外连接谓词推入内表 | **可能丢行**（高危） |

### 3.3 OR→ANY / ScalarArrayOp

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| OR 列表→ANY | EC6 `x=1 OR x=2`→`x=ANY(ARRAY[1,2])` | OR 列表等值 | 结果一致 |
| `IN(VALUES)`→`x=ANY` | EC7 VALUES 形式等价 | `x IN (VALUES 1,2)` | 结果一致 |
| OR-clause→数组 | EC8 OR 子句走索引 | 多 OR 谓词 | 结果一致（PG18） |

### 3.4 常量折叠

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| IMMUTABLE 折叠 | EC1 `WHERE 1=1`/`lower('A')` 计划期求值 | IMMUTABLE 函数常量 | 折叠正确 |
| VOLATILE 不折叠 | EC2 `WHERE random()>0.5` | VOLATILE 函数 | 执行期每次求值 |
| **VOLATILE 误标 IMMUTABLE** | **EC10 危险**（见 §3.6） | 实 VOLATILE 标 IMMUTABLE | **常量折叠错（高危）** |

### 3.5 self-join / DISTINCT / GROUP BY 变换

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| self-join 消除 | EC1 自连接→单扫描 | `t a JOIN t b ON a.k=b.k` | 结果一致（PG18） |
| DISTINCT 键重排 | EC2 DISTINCT 顺序不变 | `SELECT DISTINCT a,b` 重排为 `b,a` | 结果一致（PG18） |
| GROUP BY 冗余列忽略 | EC3 函数依赖冗余列丢弃 | GROUP BY 含 PK+其他列 | 其他列被忽略，结果一致（PG18） |
| HAVING→WHERE 下推 | EC4 GROUPING SETS HAVING 下推 | HAVING 谓词下推 WHERE | 结果一致（PG18，**修复过往错误结果**） |

### 3.6 危险反例（bug 高发，B 类关注点）

| 等价类 | 场景 | 期望 | 归类 |
|--------|------|------|------|
| **EC9** LEFT JOIN 谓词下推到内表 | 左外连接，谓词推入内表过滤 | **可能错误丢弃左表行**——下推须保持外连接语义 | B |
| **EC10** VOLATILE 误标 IMMUTABLE | 实 VOLATILE 标 IMMUTABLE 致常量折叠 | **折叠结果错**；表达式索引亦错 | B |
| **EC11** 并行 vs 串行结果不一致 | 同一查询并行/串行执行 | **结果必须一致**；不一致即优化器 bug | B |
| EC12 CTE 物化陷阱 | `MATERIALIZED` 强制物化 vs 内联 | 语义须一致；物化阻断谓词下推致计划差异但结果同 | B |
| EC13 GEQO 非确定性 | `≥ geqo_threshold` 走 GEQO | `geqo_seed` 固定则计划可复现；不同 seed 计划可能异但结果须同 | B |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| `geqo_threshold` | 默认 12（FULL OUTER JOIN 计 1 项） | `<12` 穷举；`≥12` GEQO | 第 17894 行 |
| FROM 项数 | 跨 12 边界两侧（11/12/13） | 计划搜索策略切换点 |
| `geqo_seed` | 0（默认）~1 | 固定 seed 可复现；变动改变搜索路径 |
| 嵌套 CTE 深度 | 多层 WITH 嵌套 | 受 `max_predicate_depth`/解析栈 |
| GROUPING SETS 组合数 | `CUBE(a,b,c)` → 2³=8 集 | 笛卡尔积膨胀；并行聚合不支持 GROUPING SETS（第 15685 行） |
| OR 列表长度 | 短(2~3) / 长(>100) | 长列表→ScalarArrayOp 路径切换 |
| 布尔表达式深度 | 嵌套 AND/OR/NOT | 布尔代数重排覆盖深度 |
| self-join 别名数 | 2(自连接) / 多(≥3) | 仅 plain table 参与，视图/子查询不消除 |

## 5. 组合覆盖建议

- **变换 × 谓词形态 × JOIN 形态**：核心 pairwise 矩阵。必测：
  - 子查询拉平 × 相关/非相关 × semi/anti——`NOT IN` 的 NULL 语义是历史回归点。
  - 谓词下推 × LEFT JOIN × 内表——**EC9 危险组合**，NoREC 必覆盖。
  - OR→ANY × OR 列表长度 × 索引存在性——短/长列表路径切换。
- **危险组合（必测）**：
  - LEFT JOIN + 谓词下推到内表（EC9）——行数错误高发。
  - VOLATILE 函数误标 IMMUTABLE + 常量折叠（EC10）——结果错误高发。
  - 并行 vs 串行结果等价（EC11）——与 `parallel-query.md` 联动，TLP/NoREC 核心回归点。
  - CTE `MATERIALIZED` vs 内联 + 谓词下推（EC12）——物化阻断下推致计划差异。
  - GEQO `geqo_seed` 变动 × 多表 join（EC13）——计划可异但结果须同。
- **PG18 变换回归**：self-join 消除 / DISTINCT 重排 / GROUP BY 冗余列 / HAVING 下推
  / Right Semi / Merge+inc sort——每项构造"原写法 vs 重写形态"元变对，验证结果一致。
- sqlancer oracle：NoREC（原查询 vs 重写）/ TLP（三值逻辑分解）/ JIR（join 重排）
  / PQS（部分查询）/ SONAR 均以**等价变换结果一致**为判定，本域即其打击面。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：变换类型 × JOIN 形态 × 谓词形态 × 函数稳定性。
> 每行构造"原写法 vs 重写形态"元变对，验证结果集一致；**危险**行须重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| QO-01 | self-join 消除 × INNER × 等值 × IMMUTABLE | 重写后结果一致 | — |
| QO-02 | self-join 消除 × LEFT × AND × VOLATILE | 结果一致 | VOLATILE 在自连接消除下不得被常量折叠 |
| QO-03 | self-join 消除 × SEMI × OR × IMMUTABLE | 结果一致 | — |
| QO-04 | 谓词下推 × INNER × 等值 × IMMUTABLE | 下推后结果一致 | — |
| QO-05 | 谓词下推 × LEFT × IN × VOLATILE | 须保持外连接语义 | **EC9 危险：下推内表陷阱，可能丢弃左表行** |
| QO-06 | 谓词下推 × SEMI × AND × IMMUTABLE | 半连接下推结果一致 | — |
| QO-07 | OR→ANY × INNER × OR(等值列表) × IMMUTABLE | `x=1 OR x=2`→`x=ANY(ARRAY[1,2])` 一致 | — |
| QO-08 | OR→ANY × LEFT × 等值 × VOLATILE | 结果一致 | — |
| QO-09 | OR→ANY × SEMI × OR(范围) × IMMUTABLE | **不应变换为 ANY** | **危险：OR→ANY 对范围谓词误用，`x>1 OR x<0` 不可→ANY，误变换致结果错** |
| QO-10 | 子查询拉平 × INNER × IN × IMMUTABLE | IN→半连接结果一致 | NULL 语义须保持（NOT IN 历史回归点） |
| QO-11 | 子查询拉平 × LEFT × OR × VOLATILE | 常量折叠须禁止 | **EC10 危险：VOLATILE 误标 IMMUTABLE 致常量折叠错** |
| QO-12 | 子查询拉平 × SEMI × AND × IMMUTABLE | EXISTS→半连接结果一致 | — |

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | self-join 消除（`enable_self_join_elimination`）、`IN(VALUES)`→`x=ANY`、OR-clause→数组、DISTINCT 键重排（`enable_distinct_reordering`）、GROUP BY 函数依赖冗余列忽略、HAVING on GROUPING SETS 下推 WHERE（**修复过往错误结果**）、Right Semi Join、Merge join+incremental sort、partitionwise join 扩展+内存优化、PlaceHolderVar 透传修复、SQL 函数计划缓存改进 | 见 `version-delta/pg18-changelog.md` §1 优化器；每项构造元变对验证结果一致；HAVING 下推重点回归（曾出错误结果） |

## 7. 关联命令

- `references/select-syntax.md`（SELECT：JOIN/子查询/CTE/窗口/GROUPING SETS/集合操作）
- `references/object-definition.md`（CREATE FUNCTION ... IMMUTABLE/STABLE/VOLATILE；CREATE STATISTICS）
- `references/database-admin.md`（CREATE/ALTER STATISTICS；ANALYZE）
- `references/extension-system.md`（扩展统计、auto_explain 计划日志）
- `references/session-environment.md`（SET `enable_*` / `geqo_*` / `work_mem`）
- 与 `planner-stats.md`（统计→估算）、`parallel-query.md`（并行结果等价 EC11）、
  `functions-operators.md`（函数稳定性 EC10）联动

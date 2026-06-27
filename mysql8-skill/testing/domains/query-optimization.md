# 查询优化（Query Optimization）

> 官方章节：Ch 10.2 Optimizing SELECT Statements（PDF 第 76802 行起）、
> 10.2.2 Optimizing Subqueries, Derived Tables, View References, and Common Table
> Expressions（第 79211 行起）、10.8 Optimizing with EXPLAIN（第 76586 行起）、
> 10.9.2 Switchable Optimizations（`optimizer_switch` 标志，第 83380 行起）、
> 10.9.6 Optimizer Statistics（直方图，第 84780 行起）；降序索引见 10.3.13（第 80893 行）；
> LATERAL 派生表见 15.2.15.9（第 128070 行）。8.4 变更见 §1.4 “Features Added”（第 2235、2317、2789 行起）。
> 命令语法见 `references/utility-statements.md`（EXPLAIN）；本域聚焦**变换 × 等价性**——
> 是 SQLancer NoREC/PQS/TLP/JIR/SONAR 全部 oracle 的打击面，最高风险域。

> **风险评分**：变更率 5/5 × 缺陷密度 5/5 = 25/25（最高 — MySQL 优化器 bug 主战场）

## 1. 特性语义

MySQL 优化器通过**变换（transformation）**将查询重写为语义等价但更优的形态，再由成本
模型选计划。等价变换是元变测试（metamorphic testing）的基础：原写法与重写形态的
结果集必须一致，任何不一致即优化器 bug。关键变换（均受 `optimizer_switch` 标志控制，
默认状态见第 83259–83261 行默认串）：

| 变换 | 语义 | 开关/条件 | 来源 |
|------|------|----------|------|
| 哈希连接（Hash Join） | 等值/非等值/Cartesian/semi/anti/outer 用 hash join，替代 BNL | `hash_join=on`（默认）、`block_nested_loop`、BNL/NO_BNL 提示 | 10.2.1.4、第 77307 行 |
| 跳跃扫描（Skip Scan） | 无最左前缀条件时按前缀去重做多段 range scan | `skip_scan=on`（默认）；单表、无 GROUP BY/DISTINCT、只引索引列、A 上等值、C 上 range | 10.2.1.2、第 77087 行 |
| 常量折叠（Constant Folding） | 越界/类型不符的常量比较在优化期一次性折叠 | 非 BETWEEN/IN、非 BIT/日期时间列、PREPARE 阶段不做（仅执行优化期） | 10.2.1.14、第 78426 行 |
| WHERE 简化/常量条件消除 | 去括号、`5=6`→FALSE、HAVING 合入 WHERE（无 GROUP BY/聚合） | 默认开 | 10.2.1.1、第 76802 行 |
| 子查询→半连接/反连接（Semijoin/Antijoin） | `IN/EXISTS`→semijoin；`NOT IN/NOT EXISTS/...IS NOT TRUE`→antijoin | `semijoin=on`（默认）；策略：table pullout/duplicate weedout/firstmatch/loosescan/materialization | 10.2.2.1、第 79232 行 |
| 子查询物化（Materialization） | 子查询结果落内部临时表（含 hash 索引去重），只算一次 | `materialization=on`、`subquery_materialization_cost_based=on`（默认） | 10.2.2.2、第 79396 行 |
| IN→EXISTS 变换 + 触发条件 | `outer_expr IN(sub)`→`EXISTS(... AND outer=inner)`；NULL 用 `trigcond` 包裹 | `subquery_materialization_cost_based` 控制与物化的成本选择 | 10.2.2.3、第 79460 行 |
| 派生表/视图/CTE 合并或物化（derived_merge） | 合并入外块或物化为临时表 | `derived_merge=on`（默认）；阻断合并：聚合/窗口/DISTINCT/GROUP BY/HAVING/LIMIT/UNION/select-list 子查询/用户变量赋值/纯字面量；>61 基表→物化 | 10.2.2.4、第 79652 行 |
| 派生条件下推（Derived Condition Pushdown） | 外 WHERE 推入派生表（无聚合直推；GROUP BY 列推 WHERE、非 GROUP BY 列推 HAVING） | `derived_condition_pushdown=on`（默认，8.0 引入）；非确定表达式/子查询条件/LIMIT/外连接内表/多次引用 CTE 不推 | 10.2.2.5、第 79787 行 |
| 条件过滤（Condition Filtering） | 用访问方法未计入的 WHERE 条件改进 `filtered` 前缀行估算 | `condition_fanout_filter=on`（默认） | 10.2.1.13、第 78335 行 |
| 索引条件下推（ICP） | 索引元组先筛再取全行 | `index_condition_pushdown=on`（默认） | 10.2.1.6、第 77617 行 |
| 索引合并（Index Merge） | 多 range scan 取交/并/排序并 | `index_merge`/`index_merge_intersection`/`index_merge_union`/`index_merge_sort_union`（默认全 on） | 10.2.1.3、第 77208 行 |
| IS NULL 优化 | `col IS NULL` 同 `col=const`；`col=expr OR col IS NULL`→`ref_or_null` | NOT NULL 列 `IS NULL` 被消除；仅处理一级 IS NULL | 10.2.1.15、第 78512 行 |
| 外连接简化 | RIGHT JOIN→LEFT JOIN；`STRAIGHT_JOIN` 禁用 semijoin 变换 | 默认开 | 10.2.1.9/10、第 78000/78044 行 |
| 降序索引（Descending Index） | `DESC` 不再被忽略，正向扫描更高效 | 8.0+；change buffering 不支持含降序列的二级索引 | 10.3.13、第 80893 行 |
| 行构造器范围 | `(c1,c2) IN ((..),(..))` 走 range | 仅 IN（非 NOT IN）、左操作数仅列、右操作数仅运行时常量、>1 行构造器 | 10.2.1.22、第 79127 行 |
| MRR / BKA | 多范围读批量化、键访问批量化 | `mrr`/`batched_key_access`（BKA 默认 off） | 10.2.1.11/12、第 78155/78204 行 |
| 集合操作 hash 去重 | EXCEPT/INTERSECT 用 hash 表去重 | `hash_set_operations=on`（默认，8.4）；`set_operations_buffer_size` | 10.9.2、第 83385、2317 行 |
| LATERAL 派生表 | 派生表引用前表列，逐行再物化 | 8.0.14+；EXPLAIN 显 `Rematerialize` | 15.2.15.9、第 128070 行 |
| CTE 物化/合并 | 递归 CTE 必物化；非递归可 `MERGE`/`NO_MERGE` 提示；物化仅一次且可自动加索引 | 同派生表规则；`WITH`（8.0+） | 10.2.2.4、第 79751 行 |

> 危险根源：WHERE/HAVING/ON 中布尔表达式可按布尔代数**任意重排**（第 76813 行起）——
> 这是 VOLATILE/非确定函数被错误重排或常量折叠误标的入口；`subquery_to_derived`
> 默认 off（第 83415 行）正因常把标量子查询变 `LEFT JOIN ... ON derived` 致结果差异。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md)（常量折叠/确定性） · [statement-complexity](../factors/statement-complexity.md)（子查询/CTE/窗口/集合） · [data-volume](../factors/data-volume.md)（hash join 落盘/计划选择） · [data-distribution](../factors/data-distribution.md)（直方图选择性/条件过滤） · [predicate-shape](../factors/predicate-shape.md)（AND/OR/IN/范围/NULL） · [join-shape](../factors/join-shape.md)（inner/left/right/full/semi/anti/cross）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（等价变换结果不一致归 B；VOLATILE 误折叠归 B；并行/计划路径切换结果不等价归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 变换类型 | 哈希连接 / Skip Scan / 常量折叠 / WHERE 简化 / semijoin-antijoin / 子查询物化 / IN→EXISTS / 派生表合并 / 派生条件下推 / 条件过滤 / ICP / 索引合并 / IS NULL / 外连接简化 / 降序索引 / 行构造器范围 / MRR-BKA / hash 集合去重 / LATERAL / CTE 物化 | 10.2.1–10.2.2、10.9.2 |
| 谓词形态 | 简单 / AND / OR / NOT / IN / `NOT IN` / EXISTS / `=ANY` / 范围 / `IS [NOT] NULL` | 见 `predicate-shape` |
| JOIN 形态 | inner / left / right（→left）/ full / semi / anti / cross / LATERAL | 见 `join-shape` |
| 子查询相关性 | 非相关 / 相关（trivially correlated 可去相关） | 10.2.2.1、第 79317 行 |
| 子查询位置 | WHERE / ON / select-list / HAVING / ORDER BY | 10.2.2.2、第 79417 行 |
| CTE 物化 | 合并（`MERGE` 提示 / 默认可合并）/ 物化（`NO_MERGE` / 阻断构造 / 递归） | 10.2.2.4、第 79760 行 |
| 派生表构造 | 纯投影 / 聚合 / 窗口 / DISTINCT / GROUP BY / HAVING / LIMIT / UNION / select-list 子查询 | 10.2.2.4、第 79698 行 |
| 窗口函数 | 无 / 单窗口 / 多窗口同序 / 嵌套框架 / 逆聚合（浮点精度） | 10.2.1.21、第 79072 行 |
| 集合操作 | UNION / UNION ALL / INTERSECT / EXCEPT（hash vs 临时表去重） | 10.9.2、第 83385 行 |
| NULL 语义 | 列可空 / NOT NULL / `trigcond` 触发 / `ref_or_null` | 10.2.1.15、10.2.2.3 |
| 索引形态 | 无 / 单列 / 复合（最左前缀）/ 降序 / 覆盖 / 函数索引 | 10.2.1.2、10.3.13 |
| `optimizer_switch` 标志 | 各变换 on/off（hash_join/skip_scan/derived_merge/derived_condition_pushdown/semijoin/materialization/condition_fanout_filter/ICP/index_merge/hash_set_operations/subquery_to_derived） | 10.9.2、第 83380 行 |
| 函数稳定性 | DETERMINISTIC / NOT DETERMINISTIC（MySQL 无 IMMUTABLE/STABLE/VOLATILE 三级，按函数属性） | 见 `function-volatility` |
| 数据量 | 空表 / 小（<10 行）/ 中 / 大（hash join 落盘） | 见 `data-volume` |
| 数据分布 | 均匀 / 偏斜 / 稀疏 / 函数依赖（直方图改善估计） | 见 `data-distribution` |
| 语句复杂度 | 单表 / 多 JOIN / 相关子查询 / 递归 CTE / 窗口+分组 / 深嵌套集合 | 见 `statement-complexity` |

## 3. 等价类与期望行为

> 核心：**等价变换须结果集一致**——这是 NoREC/PQS/TLP/JIR/SONAR 元变 oracle
> 的判定基础。下列 EC1–EC8 为“须一致”正向类；EC9–EC11 为**危险反例**（bug 高发，B 类）。

### 3.1 哈希连接 / 计划路径等价

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 无索引等值连接 | EC1 hash join vs nested loop | `t1 JOIN t2 ON t1.c=t2.c`（无索引） | hash join 与 BNL 结果一致 |
| 非等值/Cartesian | EC1 hash join（无条件） | `t1 JOIN t2 ON t1.c<t2.c` / `JOIN` 无 ON | 结果一致 |
| semi/anti hash join | EC1 `IN`→Hash semijoin、`NOT EXISTS`→Hash antijoin | `WHERE c1 IN(SELECT...)` | 结果一致，NULL 语义保持 |

### 3.2 Skip Scan / 索引路径等价

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 无最左前缀 | EC2 Skip Scan 走复合索引 | `WHERE f2>40`（索引 `(f1,f2)`，无 f1 条件） | 结果与全索引扫描一致 |
| 最左前缀存在 | EC2 普通 range scan | `WHERE f1=1 AND f2>40` | 结果一致（路径不同） |

### 3.3 直方图 / 估计等价

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 非索引列直方图 | EC3 直方图改善 `filtered` 估计 | `ANALYZE TABLE t UPDATE HISTOGRAM ON col`；`WHERE col<24` | 行数估计更准；**结果集不变**（仅计划/filtered 变） |
| 直方图 vs range optimizer | EC3 range 优先 | 索引列 range 命中 | 用 range optimizer 估计，直方图不用 |

### 3.4 谓词下推 / 派生表合并等价

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 派生条件下推 | EC4 外 WHERE 推入派生表 | `SELECT * FROM (SELECT i,j FROM t) dt WHERE i>10` | 结果一致 |
| GROUP BY 派生表下推 | EC4 GROUP BY 列→WHERE、非 GROUP BY 列→HAVING | `... dt WHERE i>10 AND sum>100` | 结果一致 |
| 派生表合并 | EC6 合并 vs 物化 | `SELECT * FROM (SELECT * FROM t1) d` | 合并后结果一致 |
| 子查询物化 vs semijoin | EC5 `IN(sub)` 物化 vs 半连接 | `WHERE x IN(SELECT y FROM t2)` | 结果一致（含 NULL 语义） |

### 3.5 CTE / 窗口函数等价

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| CTE 物化 vs 内联 | EC7（MR15） `NO_MERGE` vs `MERGE` | `WITH cte AS (Q) SELECT * FROM cte` | 非递归无副作用同快照→结果一致 |
| 递归 CTE | EC7 必物化 | `WITH RECURSIVE` | 物化一次，结果确定 |
| 窗口函数等价 | EC8（MR16） 唯一排序键下 `ROW_NUMBER()` vs `RANK()` | pk 唯一、同分区 | 结果一致 |
| 窗口 + 派生表 | EC8 含窗口函数的派生表必物化（不合并） | `SELECT * FROM (SELECT ...,ROW_NUMBER() OVER(...)) d` | 物化后结果一致 |

### 3.6 危险反例（bug 高发，B 类关注点）

| 等价类 | 场景 | 期望 | 归类 |
|--------|------|------|------|
| **EC9** 谓词下推错误 | 外连接内表/非确定表达式/子查询条件下推致语义破坏 | 下推须保持外连接与 NULL 语义；`derived_condition_pushdown` 对外连接内表已禁（第 79846 行），但跨变换交互仍可错 | B |
| **EC10** VOLATILE/非确定函数误折叠 | `RAND()`/`UUID()` 等非确定函数被常量折叠或下推致每行求值丢失 | 非确定函数不得折叠；`subquery_to_derived` 对含 `RAND()` 子查询已禁（第 83420 行），交互场景仍高危 | B |
| **EC11** 计划路径切换致结果差异 | hash join vs BNL / index vs scan / skip scan vs 全扫 / `hash_set_operations` on vs off | **同一查询不同计划路径结果必须一致**；不一致即优化器 bug。注：MySQL 8.4 无 PG 式声明并行查询开关，故 PG 的“并行 vs 串行”在此退化为“计划路径切换”，核心等价性由 EC1 覆盖 | B |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 派生表合并基表数 | >61 → 强制物化 | 61/62 跨界点 | 第 79676 行 |
| Skip Scan 前缀去重值数 | 前缀不同值少→省行多；多→退化为全扫 | 前缀基数 1/N/全唯一 |
| 常量折叠类型边界 | TINYINT UNSIGNED `c<256`→`WHERE 1`；`c>=255`→`c=255` | 越界折叠正确 | 第 78426 行 |
| 常量折叠禁用项 | BETWEEN / IN / BIT / 日期时间列 / PREPARE 准备期 | 不折叠，执行期求值 | 第 78503 行 |
| `range_optimizer_max_mem_size` | 0=无限制；>0 超限弃 range→全扫（Warning 3170） | 跨界致计划切换，结果须同 | 第 77172 行 |
| `join_buffer_size` | hash join 超内存→落盘文件；超 `open_files_limit` 失败 | 落盘结果须一致；失败报错非静默错结果 | 第 77469 行 |
| IN 列表长度 | 短(2~3)/长(>1000) | 长列表→物化/范围路径切换 |
| OR 列表深度 | 嵌套 AND/OR 任意深度 | range 提取与顺序无关（第 76965 行） |
| 子查询 semijoin 资格 | 顶层 WHERE/ON 的 AND 项、单 SELECT、无 HAVING/聚合/LIMIT/UNION、无 STRAIGHT_JOIN | 不满足→走物化/EXISTS | 第 79298 行 |
| `NOT IN` NULL 语义 | inner_expr 可空且 outer 可空 | 不可下推 `outer=inner`，须 `trigcond` + `Full scan on NULL key` | 第 79533 行 |
| 行构造器索引前缀 | `(c2,c3)>(1,1)` 不覆盖前缀→仅用 c1 | 改写为 `c2>1 OR (c2=1 AND c3>1)` 用全索引 | 第 79140 行 |
| 降序索引 change buffering | 含降序列的二级索引不支持 | INSERT/UPDATE 不缓冲 | 第 80919 行 |
| CTE 多次引用 | 物化仅一次，可加多索引 | `reusing_tmp_table` 复用 | 第 79777 行 |

## 5. 组合覆盖建议

- **变换 × JOIN 形态 × 谓词形态**：核心 pairwise 矩阵。必测：
  - hash join × inner/left/right/semi/anti × 等值/非等值——`NOT EXISTS`→Hash antijoin 的 NULL 语义是回归点。
  - Skip Scan × 复合索引前缀存在/缺失 × 等值/范围——无最左前缀仍走索引（EC2）。
  - 派生条件下推 × 聚合/窗口派生表 × AND/OR 谓词——非 GROUP BY 列推 HAVING 的正确性。
- **危险组合（必测）**：
  - 外连接内表 + 派生条件下推（EC9）——`derived_condition_pushdown` 已禁此场景，但与 semijoin/物化交互仍可错。
  - 非确定函数（`RAND()`/`UUID()`）+ 常量折叠/subquery_to_derived（EC10）——误折叠致每行求值丢失。
  - hash join vs BNL / skip scan vs 全扫 / `hash_set_operations` on vs off（EC11）——计划路径切换结果须同。
  - CTE `NO_MERGE` vs `MERGE` + 谓词下推（EC7/MR15）——物化阻断下推致计划差异但结果同。
  - `NOT IN` + inner 可空 + outer 可空（§3.6 EC9 关联）——`trigcond`/`ref_or_null`/`Full scan on NULL key`。
  - 常量折叠 × 越界常量 × 各列类型（TINYINT/DECIMAL/FLOAT/字符串）——类型边界折叠正确性。
- **8.4 变换回归**：直方图 AUTO UPDATE / `hash_set_operations` / EXPLAIN JSON v2 / subquery_to_derived——每项构造“原写法 vs 重写形态”元变对，验证结果一致。
- sqlancer oracle：NoREC（原查询 vs 重写）/ TLP（三值逻辑分解）/ JIR（join 重排）/ PQS（部分查询）/ SONAR 均以**等价变换结果一致**为判定，本域即其打击面。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：变换类型 × JOIN 形态 × 谓词形态 × 函数稳定性。
> 每行构造“原写法 vs 重写形态”元变对，验证结果集一致；**危险**行须重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| QO-01 | hash join × INNER × 等值 × DETERMINISTIC | hash join 与 BNL 结果一致 | — |
| QO-02 | hash join × LEFT × AND × NOT DETERMINISTIC | 结果一致 | `RAND()` 不得被常量折叠 |
| QO-03 | hash join × SEMI × OR × DETERMINISTIC | `IN`→Hash semijoin 结果一致 | — |
| QO-04 | 派生条件下推 × INNER × AND × DETERMINISTIC | 下推后结果一致 | — |
| QO-05 | 派生条件下推 × LEFT × IN × NOT DETERMINISTIC | 须保持外连接语义 | **EC9 危险：外连接内表禁下推，交互场景可错** |
| QO-06 | 派生条件下推 × SEMI × OR × DETERMINISTIC | 半连接下推结果一致 | — |
| QO-07 | Skip Scan × INNER × 范围(无最左前缀) × DETERMINISTIC | 无 f1 条件仍走索引，结果同 | — |
| QO-08 | Skip Scan × LEFT × 等值(前缀存在) × DETERMINISTIC | 普通 range，结果一致 | — |
| QO-09 | 常量折叠 × INNER × 越界常量 × DETERMINISTIC | `c<256`→`WHERE 1` 折叠正确 | — |
| QO-10 | 子查询物化 × INNER × IN × DETERMINISTIC | 物化 vs semijoin 结果一致 | NULL 语义须保持（`NOT IN` 回归点） |
| QO-11 | 子查询物化 × LEFT × NOT IN × NOT DETERMINISTIC | `trigcond` 正确 | **EC10 危险：非确定函数误折叠 + NULL 语义** |
| QO-12 | CTE 合并 × SEMI × AND × DETERMINISTIC | `MERGE` vs `NO_MERGE` 结果一致 | **EC7/MR15：物化阻断下推致计划差异** |

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | 哈希连接（8.0.18+，替代 BNL，默认启用）、Skip Scan（8.0.13+）、直方图统计（`ANALYZE TABLE UPDATE HISTOGRAM`）、降序索引（DESC 不再忽略）、派生表合并（`derived_merge`）、派生条件下推（`derived_condition_pushdown`）、CTE（`WITH`，递归必物化）、LATERAL 派生表（8.0.14+）、窗口函数优化（`windowing_use_high_precision`/逆聚合）、`subquery_to_derived`（默认 off） | 见 `version-delta/mysql80-changelog.md` §优化器；每项构造元变对验证结果一致；哈希 join 落盘/`NOT IN` NULL 语义重点回归 |
| 8.4 | 直方图 AUTO UPDATE（`ANALYZE TABLE ... UPDATE HISTOGRAM ... AUTO UPDATE`，第 2235 行）、`hash_set_operations`（EXCEPT/INTERSECT hash 去重，`set_operations_buffer_size`，第 2317 行）、EXPLAIN `FORMAT=JSON` 版本化（`explain_json_format_version` v1/v2，第 2789 行）、`EXPLAIN FORMAT=JSON INTO @var`（第 2798 行）、`EXPLAIN FOR SCHEMA`（第 2815 行） | 见 `version-delta/mysql84-changelog.md` §优化器；AUTO UPDATE 直方图新鲜度对 `filtered` 估计的影响（结果不变，仅计划变）；`hash_set_operations` on/off 结果等价；EXPLAIN 输出格式不影响结果，仅断言计划 |

## 7. 关联命令

- `references/utility-statements.md`（EXPLAIN / EXPLAIN ANALYZE / EXPLAIN FORMAT=JSON[TREE|TRADITIONAL] / `SHOW WARNINGS` 看重写查询）
- `references/ddl-dml.md`（SELECT JOIN/子查询/CTE/窗口/集合操作；CREATE INDEX 含 DESC 降序列）
- `references/table-maintenance.md`（`ANALYZE TABLE` 更新键分布与直方图 `UPDATE/DROP HISTOGRAM`）
- `references/functions-operators.md`（函数确定性 DETERMINISTIC/NOT DETERMINISTIC — EC10）
- `references/stored-objects.md`（视图 `ALGORITHM=MERGE|TEMPTABLE` 影响派生表合并）
- 与 `factors/function-volatility`（EC10 误折叠）、`factors/predicate-shape`（NULL/IN/OR）、
  `factors/join-shape`（hash join vs nested loop EC1）、`factors/data-distribution`（直方图 EC3）联动

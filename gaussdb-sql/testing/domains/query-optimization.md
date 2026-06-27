# 查询优化（Query Optimization）

> 官方章节：优化器与统计（guide 2026 §13 查询处理、Streaming 算子 行 24998/25026/27862、
> GUC `enable_*` 行 4993/17794/22180、plan hint 行 28780/5921、bestsupport）。
> 命令语法见 `references/dml-syntax.md`（SELECT：JOIN/子查询/CTE/窗口/GROUPING SETS/集合操作）；
> 本域聚焦**变换 × 分布式计划 × 等价性**——是 SQLancer NoREC/PQS/TLP/JIR/SONAR 全部 oracle 的打击面，最高风险域。

> **风险评分**：变更率 5/5 × 缺陷密度 5/5 = 25/25（最高）

## 1. 特性语义

GaussDB 优化器在 PG 变换之上叠加**分布式计划生成**与 **plan hint** 两层。等价变换是元变测试
（metamorphic testing）的基础：原写法与重写形态、串行与并行/分布式计划的结果集必须一致，
任何不一致即优化器 bug。

**A. 继承自 PG 的等价变换**（语义同 PG，复用 pg183 等价类）：

| 变换 | 语义 | 开关/条件 | 来源 |
|------|------|----------|------|
| 子查询拉平（pullup_sublink） | `IN/EXISTS` 子查询→半连接/反连接 | 默认开 | 继承 PG |
| JOIN 重排序 | 交换 join 顺序选最廉 | `< geqo_threshold` 穷举；≥ 阈值 GEQO | 继承 PG |
| 常量折叠 | IMMUTABLE 函数/常量计划期求值 | 函数须 IMMUTABLE | 继承 PG |
| 谓词下推 | WHERE 谓词推入子查询/JOIN 内表 | 受连接类型约束 | 继承 PG |
| OR→ANY / ScalarArrayOp | OR 列表→`x = ANY(arr)` | 默认开 | 继承 PG |
| self-join 消除 | 自连接→单次扫描 | GUC（继承 PG18）| 继承 PG |
| DISTINCT 键重排 / GROUP BY 冗余列忽略 / HAVING→WHERE 下推 | 同 PG18 | 默认开 | 继承 PG |

**B. GaussDB 特有：分布式计划（Streaming 算子）**（guide 58 处匹配）：

| 算子 | 语义 | 来源 |
|------|------|------|
| REDISTRIBUTE | 中间结果按新键跨 DN 重分布 | guide 行 24998/27862 |
| LOCAL REDISTRIBUTE | DN 内多线程重分布 | guide 行 25026 |
| BROADCAST | 小表广播到所有 DN | guide 行 25002 |
| GATHER | 汇聚结果回 CN | guide Streaming |
| fast_query_shipping | 整语句下推到 DN 执行，避免 CN 汇聚 | GUC `enable_fast_query_shipping`（行 4993）|

**C. GaussDB 特有：plan hint**（guide 991 处 hint 匹配）：

- 分布式 hint：`broadcast`/`redistribute`/`local_roundrobin`/`redistribute_agg`（guide 行 28780）。
- 连接/扫描 hint：`hashjoin`/`nestloop`/`mergejoin`/`index`/`fulltable` 等。
- GUC 级开关：`enable_fast_query_shipping`、`enable_ce`（动态值查询）、`bestsupport` 等。
- hint 改变计划但不改变语义——结果须与无 hint 一致；不一致即 bug（**B 类关注点**）。

> 危险根源：WHERE/HAVING 布尔表达式可按布尔代数任意重排（继承 PG）；叠加分布式下推时，
> VOLATILE 函数被错误下推/折叠、跨 DN 数据移动改变求值次数，是结果错误的放大器。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md)（常量折叠/预计算/下推） · [statement-complexity](../factors/statement-complexity.md)（子查询/CTE/窗口/集合） · [data-volume](../factors/data-volume.md)（GEQO/并行/重分布触发） · [data-distribution](../factors/data-distribution.md)（选择性/函数依赖/倾斜）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（等价变换结果不一致归 B；分布式/并行结果不等价归 B；hint 致结果改变归 B；IMMUTABLE 误标归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| PG 变换类型 | 子查询拉平/JOIN重排序/常量折叠/谓词下推/OR→ANY/self-join消除/DISTINCT重排/GROUP BY冗余列/HAVING下推 | 继承 PG |
| 谓词形态 | 简单/AND/OR/NOT/IN/EXISTS/`=ANY` | 继承 PG |
| JOIN 形态 | inner/left/right/full/semi/anti/cross | 继承 PG |
| 子查询相关性 | 非相关/相关 | 继承 PG |
| CTE 物化 | 内联/物化/递归 | 继承 PG |
| 窗口/GROUPING SETS/集合操作 | 无/单窗口/多窗口/嵌套；UNION/INTERSECT/EXCEPT | 继承 PG |
| 函数稳定性 | IMMUTABLE/STABLE/VOLATILE | `function-volatility` |
| 语句复杂度 | 单表/多JOIN/相关子查询/递归CTE/深嵌套集合 | `statement-complexity` |
| 数据量 | 空表/小/中/大 | `data-volume` |
| 数据分布 | 均匀/偏斜/函数依赖/稀疏 | `data-distribution` |
| GEQO 触发 | FROM 项 `< geqo_threshold`（穷举）/ `≥` 阈值（GEQO）| 继承 PG |
| **集群形态** | 集中式（单 DN）/ 分布式（多 DN） | `distributed.md` |
| **分布键对齐** | join key = 分布键（同分布）/ 不对齐（需重分布） | `distributed.md` §3.2 |
| **Streaming 算子** | REDISTRIBUTE/LOCAL REDISTRIBUTE/BROADCAST/GATHER/fast_query_shipping | guide 行 24998/25026/4993 |
| **plan hint** | 无 / broadcast / redistribute / redistribute_agg / 连接/扫描 hint | guide 行 28780/5921 |
| **GUC 开关** | enable_fast_query_shipping on/off、enable_ce | guide 行 4993/17794 |

## 3. 等价类与期望行为

> 核心：**等价变换 + 分布式计划 + hint 须结果集一致**——这是 NoREC/PQS/TLP/JIR/SONAR 元变
> oracle 的判定基础。EC1–EC8 为"须一致"正向类；EC9–EC14 为**危险反例**（bug 高发）。

### 3.1 子查询拉平（继承 PG）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 相关子查询 | EC1 `EXISTS`→半连接 | `WHERE EXISTS(SELECT 1 WHERE c=t.c)` | 拉平后结果一致 |
| 非相关 `IN` | EC2 `IN`→半连接/ScalarArrayOp | `WHERE x IN (SELECT y)` | 结果一致 |
| 反连接 | EC3 `NOT IN`/`NOT EXISTS`→anti-join | `WHERE NOT EXISTS(...)` | NULL 语义须保持一致 |

### 3.2 谓词下推（继承 PG + 分布式下推）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 下推到子查询 | EC4 下推后一致 | `WHERE p` 推入子查询 | 结果一致 |
| 下推到内连接 | EC5 inner join 下推 | 谓词推入任一侧 | 结果一致 |
| 分布式谓词下推到 DN | EC6 DN 内过滤 | fast_query_shipping 下推 WHERE | 各 DN 过滤后结果一致 |
| **LEFT JOIN 内表下推** | **EC9 危险**（见 §3.6） | 左外连接谓词推入内表 | **可能丢行**（高危） |

### 3.3 OR→ANY / ScalarArrayOp（继承 PG）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| OR 列表→ANY | EC7 `x=1 OR x=2`→`x=ANY(ARRAY[1,2])` | OR 列表等值 | 结果一致 |
| OR 范围谓词 | EC8 **不可→ANY** | `x>1 OR x<0` | **不应变换**；误变换致结果错（**B 类**）|

### 3.4 常量折叠（继承 PG）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| IMMUTABLE 折叠 | EC1 `WHERE 1=1`/`lower('A')` 计划期求值 | IMMUTABLE 函数常量 | 折叠正确 |
| VOLATILE 不折叠 | EC2 `WHERE random()>0.5` | VOLATILE 函数 | 执行期每次求值 |
| **VOLATILE 误标 IMMUTABLE** | **EC10 危险**（见 §3.6） | 实 VOLATILE 标 IMMUTABLE | **常量折叠错（高危）** |

### 3.5 分布式计划等价性（GaussDB 特有）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 同分布键 JOIN | EC1 DN 内连接 | 两表 HASH(id) JOIN on id | 无重分布，结果一致 |
| 不同分布键 JOIN | EC2 REDISTRIBUTE | HASH(a) JOIN on b | 重分布后结果一致 |
| broadcast 小表 | EC3 BROADCAST | 维度表 REPLICATION JOIN 事实表 | 广播后结果一致 |
| fast_query_shipping | EC4 整语句下推 | 单 DN 可完成的查询 | 下推 DN 执行，结果一致 |
| **分布式 vs 集中式** | **EC11 危险**（见 §3.6） | 同查询集中式 vs 分布式 | **结果必须一致**；不一致即 bug |
| **REDISTRIBUTE 求值次数** | **EC12 危险**（见 §3.6） | VOLATILE 函数 + 重分布 | **求值次数改变致结果错（高危）** |

### 3.6 危险反例（bug 高发，B 类关注点）

| 等价类 | 场景 | 期望 | 归类 |
|--------|------|------|------|
| **EC9** LEFT JOIN 谓词下推到内表 | 左外连接，谓词推入内表过滤 | **可能错误丢弃左表行**——下推须保持外连接语义 | B |
| **EC10** VOLATILE 误标 IMMUTABLE | 实 VOLATILE 标 IMMUTABLE 致常量折叠 | **折叠结果错**；表达式索引亦错 | B |
| **EC11** 分布式 vs 集中式/串行结果不一致 | 同一查询集中式 vs 分布式、串行 vs 并行 | **结果必须一致**；不一致即优化器 bug | B |
| **EC12** VOLATILE + REDISTRIBUTE | VOLATILE 函数在重分布前后求值次数不同 | **结果必须一致**；求值次数改变致副作用错 | B |
| **EC13** hint 致结果改变 | 加 broadcast/redistribute hint | 计划可变但**结果须与无 hint 一致** | B |
| **EC14** GEQO 非确定性 | `≥ geqo_threshold` 走 GEQO | 固定 seed 计划可复现；结果须同 | B |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| `geqo_threshold` | 默认 12（FULL OUTER JOIN 计 1 项） | `<12` 穷举；`≥12` GEQO |
| FROM 项数 | 跨 12 边界两侧（11/12/13） | 计划搜索策略切换点 |
| DN 数量 | 1（集中式）/ N（分布式） | 决定重分布散列空间 |
| broadcast 表大小 | 小表 / 大表 | 大表 broadcast 内存爆炸 |
| 分布键基数 | 1（单值）/ 高基数 | 基数=1 全倾斜，重分布失效 |
| `enable_fast_query_shipping` | on / off | on 整语句下推；off 走完整优化 |
| OR 列表长度 | 短(2~3) / 长(>100) | 长列表→ScalarArrayOp 路径切换 |
| GROUPING SETS 组合数 | `CUBE(a,b,c)` → 2³=8 集 | 笛卡尔积膨胀 |
| 布尔表达式深度 | 嵌套 AND/OR/NOT | 布尔代数重排覆盖深度 |
| hint 数量 | 单 / 多 hint 叠加 | 冲突 hint 行为（须报错或择一）|

## 5. 组合覆盖建议

- **PG 变换 × 谓词形态 × JOIN 形态**：继承 pg183 核心矩阵。必测：
  - 子查询拉平 × 相关/非相关 × semi/anti——`NOT IN` 的 NULL 语义是历史回归点。
  - 谓词下推 × LEFT JOIN × 内表——**EC9 危险组合**，NoREC 必覆盖。
  - OR→ANY × OR 列表长度 × 索引存在性——短/长列表路径切换；OR 范围谓词不可变换（EC8）。
- **分布式计划 × 分布键对齐 × Streaming 算子**：GaussDB 核心增量。必测：
  - 同分布键 JOIN（DN 内）vs 不同分布键（REDISTRIBUTE）vs REPLICATION（BROADCAST）。
  - fast_query_shipping on/off × 单 DN 可完成 vs 需 CN 协调。
- **危险组合（必测）**：
  - LEFT JOIN + 谓词下推到内表（EC9）——行数错误高发。
  - VOLATILE 函数误标 IMMUTABLE + 常量折叠（EC10）——结果错误高发。
  - 分布式 vs 集中式结果等价（EC11）——TLP/NoREC 核心回归点。
  - VOLATILE + REDISTRIBUTE（EC12）——求值次数改变致结果错，GaussDB 独有高危。
  - hint 致结果改变（EC13）——加 hint vs 无 hint 元变对，结果须一致。
  - GEQO seed 变动 × 多表 join（EC14）——计划可异但结果须同。
- **plan hint × 分布式**：broadcast/redistribute/redistribute_agg hint 改变 Streaming 算子选择，
  构造"有 hint vs 无 hint"元变对验证结果一致。
- sqlancer oracle：NoREC（原查询 vs 重写）/ TLP（三值逻辑分解）/ JIR（join 重排）
  / PQS（部分查询）/ SONAR 均以**等价变换结果一致**为判定，本域即其打击面。

### Pairwise 矩阵（实例）

> t=2 两两组合覆盖；因子：PG 变换 × JOIN 形态 × 集群形态 × 函数稳定性。
> 每行构造"原写法 vs 重写形态 / 集中式 vs 分布式 / 有 hint vs 无 hint"元变对，验证结果集一致；**危险**行须重点回归。

| 组合ID | 因子组合 | 期望 | 危险标注 |
|--------|---------|------|---------|
| QO-01 | self-join 消除 × INNER × 集中式 × IMMUTABLE | 重写后结果一致 | — |
| QO-02 | self-join 消除 × LEFT × 分布式 × VOLATILE | 结果一致 | VOLATILE 在自连接消除下不得被常量折叠 |
| QO-03 | 谓词下推 × INNER × 集中式 × IMMUTABLE | 下推后结果一致 | — |
| QO-04 | 谓词下推 × LEFT × 分布式 × VOLATILE | 须保持外连接语义 | **EC9 危险：下推内表陷阱** |
| QO-05 | OR→ANY × INNER × 集中式 × IMMUTABLE(等值列表) | `x=1 OR x=2`→ANY 一致 | — |
| QO-06 | OR→ANY × LEFT × 分布式 × IMMUTABLE(范围) | **不应变换为 ANY** | **EC8 危险：范围谓词误变换** |
| QO-07 | 子查询拉平 × INNER × 分布式 × IMMUTABLE | IN→半连接，结果一致 | NULL 语义须保持 |
| QO-08 | 子查询拉平 × SEMI × 分布式 × VOLATILE | 常量折叠须禁止 | **EC10/EC12 危险：VOLATILE + 重分布求值次数** |
| QO-09 | REDISTRIBUTE × INNER × 分布式(不同分布键) × VOLATILE | 重分布后结果一致 | **EC12 危险：VOLATILE 求值次数改变** |
| QO-10 | broadcast hint × INNER × 分布式 × IMMUTABLE | 计划变但结果与无 hint 一致 | **EC13 危险：hint 致结果改变** |
| QO-11 | fast_query_shipping off × INNER × 分布式 × IMMUTABLE | 完整优化 vs 下推，结果一致 | — |
| QO-12 | GEQO × CROSS × 分布式 × IMMUTABLE | 固定 seed 结果一致 | **EC14：seed 变动结果须同** |

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | LOCAL REDISTRIBUTE、redistribute_agg hint、fast_query_shipping GUC、enable_ce 动态值查询、plan hint 集扩展 | 多线程重分布、聚合重分布计划、下推开关、hint 结果等价性 |
| 对比 PG18 | PG18 self-join 消除/DISTINCT 重排/GROUP BY 函数依赖/HAVING 下推等变换；GaussDB 按实际支持度继承，并叠加分布式计划与 plan hint | 每项 PG 变换构造元变对；分布式下推 × VOLATILE 求值次数（EC12）为 GaussDB 独有回归点 |

## 7. 关联命令

- `references/dml-syntax.md`（SELECT：JOIN/子查询/CTE/窗口/GROUPING SETS/集合操作；WHERE 谓词形态）
- `references/ddl-syntax.md`（CREATE TABLE DISTRIBUTE BY 决定分布式计划；CREATE FUNCTION IMMUTABLE/STABLE/VOLATILE）
- `references/functions.md`（函数稳定性判定、VOLATILE 函数清单、Oracle 函数语义）
- `references/data-types.md`（类型隐式转换 × 谓词匹配、分布键类型可 hash 性）
- GUC/系统视图：`enable_fast_query_shipping`、`enable_ce`、`geqo_*`、`bestsupport`、EXPLAIN Streaming 算子
- Hint：`broadcast`/`redistribute`/`local_roundrobin`/`redistribute_agg`/`hashjoin`/`nestloop`/`index`/`fulltable`
- 与 `distributed.md` §3.2 跨节点 JOIN×Streaming、`storage-engine.md` 引擎×计划 联动

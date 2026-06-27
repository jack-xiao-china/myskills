# 共用因子：JOIN 形态（join-shape）

> 跨域共用因子。被引用：`query-optimization` · `type-conversion` · `distributed` · `indexing`。
> 适配自 pg183 `join-shape.md`，叠加 GaussDB 分布式跨节点 JOIN 与 Stream 重分布语义。

## 定义

JOIN 的类型（INNER/LEFT/RIGHT/FULL/CROSS/SEMI/ANTI）与结构（NATURAL/USING/多 JOIN 链/自连接/LATERAL），
影响优化器的重排序、谓词下推合法性、self-join 消除与 partitionwise join。
GaussDB 分布式下，JOIN 涉及跨节点数据重分布（broadcast / redistribute / local_roundrobin），
分布列对齐与否决定能否走 NodeGraph 快捷下发 vs Stream 汇聚。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 连接类型 | INNER / LEFT / RIGHT / FULL / CROSS | §查询语法（PG 派生） |
| 半/反连接 | SEMI（EXISTS 等价）/ ANTI（NOT EXISTS 等价） | §查询语法、§优化器 |
| NATURAL | 同名列隐式 USING | §查询语法 |
| USING | 指定共同列，自动去重 | §查询语法 |
| 多 JOIN 链 | `a JOIN b JOIN c` | §查询语法 |
| 自连接 | `t AS t1 JOIN t AS t2` | §查询语法 |
| LATERAL | 子查询引用左侧表 | §查询语法 |
| Stream 重分布 | broadcast / redistribute / local_roundrobin | §6.10.7 Stream Hint |
| Stream Hint | `[no] broadcast|redistribute|local_roundrobin(@queryblock table_list)` | §6.10.7 |
| 分布列对齐 JOIN | 两表 JOIN 键即分布列 | §distributed / §查询优化 |
| 跨节点 JOIN | JOIN 键非分布列，需重分布 | §6.2.3.6.2 Stream |
| GSI 单节点计划 | 全局二级索引使非分布列查询走单节点计划 | §CREATE GLOBAL INDEX |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 INNER | `a JOIN b ON a.k=b.k` | 可交换，可重排序 |
| EC2 LEFT | `a LEFT JOIN b` | 不可随意下推 b 过滤到左侧 |
| EC3 RIGHT | `a RIGHT JOIN b` | 等价 LEFT 换序，保留右表 |
| EC4 FULL | `a FULL JOIN b` | 双向保留，谓词下推受限 |
| EC5 CROSS | `a CROSS JOIN b` | 笛卡尔积，无连接条件 |
| EC6 SEMI | `EXISTS(SELECT 1 FROM b WHERE b.k=a.k)` | semi-join，仅判存在 |
| EC7 ANTI | `NOT EXISTS(...)` | anti-join，仅判不存在 |
| EC8 自连接 | `t t1 JOIN t t2` | 优化器可尝试 self-join 消除 |
| EC9 LATERAL | `a, LATERAL(SELECT ... WHERE x=a.k)` | 子查询依赖左侧行 |
| EC10 多 JOIN 链 | `a JOIN b JOIN c` | 优化器可重排序（受外连接约束） |
| EC11 分布列对齐 JOIN | 两表 JOIN 键=分布列 | 走 NodeGraph 快捷下发，无 Stream |
| EC12 跨节点 broadcast | 小表广播至所有 DN | broadcast Stream，适合小表 |
| EC13 跨节点 redistribute | 大表按 JOIN 键 hash 重分布 | redistribute Stream，避免笛卡尔 |
| EC14 local_roundrobin | DN 内线程间轮询分布 | local_roundrobin Stream |
| EC15 GSI 单节点 JOIN | 非分布列经 GSI 走单节点计划 | 避免跨节点 Stream |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，重排序/谓词下推/self-join 消除按形态决策；分布式下叠加 Stream 选型 |
| type-conversion | `type-conversion.md` | USING/NATURAL 需对共同列求共同类型 |
| distributed | `distributed.md` | 分布列对齐决定 JOIN 走快捷下发 vs Stream 重分布 |
| indexing | `indexing.md` | GSI 使非分布列 JOIN 走单节点计划，影响 JOIN 物理选择 |

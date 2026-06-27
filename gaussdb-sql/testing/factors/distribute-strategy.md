# 共用因子：分布策略（distribute-strategy）

> GaussDB 特有因子。被引用：`distributed`(域) · `query-optimization` · `data-distribution`。

## 定义

GaussDB 分布式表的数据分布策略（DISTRIBUTE BY HASH/RANGE/LIST/REPLICATION/NONE）、
NODES 选择、REDISTRIBUTE 重分布，以及查询期 Stream 重分布方法。
决定数据物理落点、跨节点 JOIN 是否需重分布、查询能否走 NodeGraph 快捷下发 vs Stream 汇聚。
集中式实例下 `DISTRIBUTE BY` 缺省时仅发 NOTICE 并取默认分布列；分布式实例下为强约束 DDL。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| DISTRIBUTE BY HASH | 按分布列 hash 落点 | §CREATE TABLE（分布式 DDL）/ §distributed |
| DISTRIBUTE BY RANGE | 按分布列范围落点 | §CREATE TABLE（分布式 DDL） |
| DISTRIBUTE BY LIST | 按分布列列表落点 | §CREATE TABLE（分布式 DDL） |
| DISTRIBUTE BY REPLICATION | 全节点复制 | §distributed |
| DISTRIBUTE BY NONE | 不分布（单节点） | §distributed |
| NODES | 指定分布节点集 | §CREATE TABLE（分布式 DDL） |
| 默认分布列 | 集中式缺省 DISTRIBUTE BY 发 NOTICE，取首个合适列（如 `va`） | §CREATE TABLE 行 99243-99244 |
| REDISTRIBUTE | 查询期按 hash 重分布 | §6.2.3.6.2 Stream、§6.10.7 |
| broadcast | 查询期广播至所有 DN | §6.10.7 Stream Hint |
| local_roundrobin | DN 内线程间轮询分布 | §6.10.7 |
| Stream Hint | `[no] broadcast|redistribute|local_roundrobin(@queryblock table_list)` | §6.10.7 |
| GSI | 全局二级索引，非分布列可走单节点计划（集中式不支持分布式 GSI） | §CREATE GLOBAL INDEX |
| 在线扩容 | 节点扩容时平滑数据重分布 | §4 在线扩容 |
| 分布列类型变更 | char→varchar/text 同值，分布可变 | §ALTER TABLE（行 187621） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 HASH 分布 | `DISTRIBUTE BY HASH(k)` | 按列 hash 落点，等值查询可快捷下发 |
| EC2 RANGE 分布 | `DISTRIBUTE BY RANGE(k)` | 范围落点，范围查询可剪枝 |
| EC3 LIST 分布 | `DISTRIBUTE BY LIST(k)` | 列表落点，枚举值匹配 |
| EC4 REPLICATION | `DISTRIBUTE BY REPLICATION` | 全节点冗余，JOIN 免重分布 |
| EC5 NONE | `DISTRIBUTE BY NONE` | 单节点，无分布 |
| EC6 集中式缺省 | 集中式不写 DISTRIBUTE BY | 发 NOTICE 取默认列，逻辑单节点 |
| EC7 分布列对齐 JOIN | 两表 JOIN 键=分布列 | 走 NodeGraph 快捷下发，无 Stream |
| EC8 跨节点 broadcast | 小表广播 | broadcast Stream，适合小表 |
| EC9 跨节点 REDISTRIBUTE | 大表按 JOIN 键 hash 重分布 | redistribute Stream，避免笛卡尔 |
| EC10 local_roundrobin | DN 内线程轮询 | local_roundrobin Stream |
| EC11 GSI 单节点计划 | 非分布列经 GSI | 走单节点计划，免跨节点 Stream |
| EC12 分布列类型变更 | char→varchar 同值 | 分布改变，触发重分布风险 |
| EC13 在线扩容重分布 | 节点扩容 | 平滑过渡，数据重分布 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| distributed | `distributed.md` | 主域，分布策略决定数据物理落点与跨节点 JOIN 路径 |
| query-optimization | `query-optimization.md` | 分布列对齐→NodeGraph 快捷下发；否则 Stream 重分布选型 |
| data-distribution | `data-distribution.md` | 分布列选择、数据倾斜、扩容重分布的物理规划 |

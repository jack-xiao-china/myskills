# 共用因子：基数/分布（data-distribution）

> 跨域共用因子。被引用：`query-optimization` · `indexing` · `distributed`。
> 适配自 pg183；**GaussDB 新增分布式倾斜维度——DISTRIBUTE BY HASH 在哈希键分布不均时导致 DN 间数据倾斜**。

## 定义

数据值在列/列组上的分布形态，影响统计准确性、直方图与 MCV 命中、函数依赖有效性、
选择性估计、独立假设是否成立，以及分布式场景下各 DN 的数据均衡与跨节点重分布成本。
是统计建模、选择性估计、分布式路由的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 分布形态 | 均匀 / 偏斜 / 相关 / 反相关 / 常量 / 稀疏 / 空值密集 | 继承 PG Ch 14.2/69 |
| MCV（最常见值） | 偏斜时高频值进入 MCV 槽 | 继承 PG Ch 14.2/69.2 |
| 直方图边界 | 均匀/稀疏时分桶有效 | 继承 PG Ch 69.2 |
| 函数依赖 | `dependencies`/`ndistinct`/`mcv` 扩展统计 | 继承 PG Ch 69.2 |
| distinct 度 | 低（常量）/ 中 / 高（稀疏） | 继承 PG Ch 14.2 |
| 空值比例 | 无 / 中 / 高密度 NULL | 继承 PG Ch 14.2/69.2 |
| **分布式倾斜** | DN 间均衡 / 轻度倾斜 / 严重倾斜（热点 DN） | `distributed.md`、guide 分布式章 |
| 分布键分布 | HASH 键均匀 / HASH 键偏斜 / ROUND 均匀 / REPLICATION 全副本 | guide 分布式章 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 均匀 | 随机分布 | 直方图准确；选择性估计稳定 |
| EC2 偏斜 | 高频 MCV 主导 | 直方图失真；MCV 命中是估计关键 |
| EC3 相关 | 列间函数依赖 | `dependencies` 扩展统计有效；联合选择性需多列统计 |
| EC4 反相关 | 列间负依赖 | 独立假设失效；无扩展统计则高估/低估选择性 |
| EC5 常量 | 全相同，零方差 | distinct=1；直方图退化为单桶 |
| EC6 稀疏 | distinct 接近行数 | `ndistinct` 估计饱和；部分索引选择性高 |
| EC7 HASH 键偏斜（分布式） | HASH 键高频值集中 | 热点 DN 数据量远超其他；扫描/查询倾斜 |
| EC8 跨节点重分布 | JOIN/聚合触发 REDISTRIBUTE | 网络重分布成本；查询计划含网络算子 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，决定直方图/MCV/扩展统计的有效性与采样精度 |
| indexing | `indexing.md` | 偏斜/稀疏影响部分索引选择性；常量使索引退化 |
| query-optimization | `query-optimization.md` | 相关/反相关影响连接顺序与选择性估计；独立假设是否成立 |
| distributed | `distributed.md` | 分布键分布决定 DN 间均衡；倾斜触发 REDISTRIBUTE |

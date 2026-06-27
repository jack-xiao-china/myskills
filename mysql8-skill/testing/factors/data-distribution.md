# 共用因子：基数/分布（data-distribution）

> 跨域共用因子。被引用：`query-optimization` · `indexing` · `planner-stats`（MySQL 合并进 `query-optimization.md`）。

## 定义

数据值在列/列组上的分布形态，影响统计准确性、直方图命中、选择性估计、独立假设是否成立。
是统计建模与选择性估计的共同输入维度。
**与 PG 关键差异**：MySQL 无多列/函数依赖扩展统计（无 `dependencies`/`ndistinct`），
多列选择性恒用独立假设；直方图仅用于等值/范围谓词，不参与 JOIN 基数估计。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 分布形态 | 均匀 / 偏斜 / 相关 / 反相关 / 常量 / 稀疏 / 空值密集 | Ch 10.4 |
| 直方图 | `ANALYZE TABLE ... UPDATE HISTOGRAM ON col WITH N BUCKETS`（8.0+，最多 1024 桶） | Ch 15.7.1、10.4 |
| 直方图存储 | `information_schema.ANALYZE_TABLE` / 内部 `column_statistics` | Ch 28、10.4 |
| 直方图适用 | 仅等值/范围谓词；**不用于 JOIN、GROUP BY、ORDER BY** | Ch 10.4 |
| 持久统计 | `innodb_stats_persistent`（默认 ON）+ `innodb_stats_transient_sample_pages` | Ch 17.17 |
| distinct 度 | 低（常量）/ 中 / 高（稀疏，接近行数） | Ch 10.4 |
| 空值比例 | 无 / 中 / 高密度 NULL | Ch 10.4 |
| 多列统计 | **不支持**（无扩展统计；独立假设恒定） | Ch 10.4（与 PG Ch 69.2 对照） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 均匀 | 随机分布 | 直方图平坦；选择性估计稳定 |
| EC2 偏斜 | 高频值主导 | 直方图 singleton 桶命中是估计关键；无直方图则高估/低估 |
| EC3 相关 | 列间函数依赖 | MySQL 无多列统计，独立假设失效，联合选择性偏差（与 PG 关键差异） |
| EC4 反相关 | 列间负依赖 | 独立假设失效；无扩展统计则系统性低估/高估 |
| EC5 常量 | 全相同，零方差 | distinct=1；直方图退化为单桶 |
| EC6 稀疏 | distinct 接近行数 | 索引选择性高；等值命中走索引 |
| EC7 NULL 密集 | 高比例 NULL | NULL 单独计数；`IS NULL` 选择性受 NULL 比例影响 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，决定直方图有效性、选择性估计、JOIN 顺序（MySQL 直方图不参与 JOIN） |
| indexing | `indexing.md` | 偏斜/稀疏影响索引选择性；常量使索引退化；直方图影响优化器是否选索引 |
| planner-stats | `query-optimization.md` | MySQL 将 planner 统计并入优化器域；`ANALYZE TABLE` 刷新直方图/持久统计 |

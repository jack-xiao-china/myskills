# 共用因子：数据量/规模（data-volume）

> 跨域共用因子。被引用：`indexing` · `parallel-query` · `physical-storage` · `planner-stats` · `query-optimization`。

## 定义

表或结果集的行规模量级，影响优化器的计划选择、并行度决策、索引 vs 顺序扫描切换、TOAST 触发、统计采样精度。
是物理存储形态、并行触发、统计采样、扫描方式选择的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 行规模 | 空表(0 行) / 小 / 中 / 大 | Ch 14.2、15 |
| 并行触发阈值 | 表扫描数据量 ≥ `min_parallel_table_scan_size`（默认 8 MB） | Ch 20.7.2（19.7.2） |
| TOAST 触发 | 行宽 > `TOAST_TUPLE_THRESHOLD`（正常 ~2 kB），外存至 `TOAST_TUPLE_TARGET`（~2 kB，可调） | Ch 66.2 |
| 统计采样 | `default_statistics_target`（默认 100）边界；列级 `ALTER TABLE SET STATISTICS` | Ch 14.2、19.7.4 |
| 段文件分裂 | 表/索引超过 1 GB 时按 GB 段切分 | Ch 73.1（物理布局） |
| 结果集规模 | 排序/哈希溢出 `work_mem` 触发临时文件 | Ch 20.4（19.4） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空表 | 0 行 | 统计无样本；索引扫描成本估计退化为 0；plan 偏向 seq scan |
| EC2 小表 | 行数 < 并行阈值且 < TOAST 阈值 | 无并行、无 TOAST、统计可能欠采样 |
| EC3 中表触发并行 | 表 ≥ 8 MB | 优化器考虑 Parallel Seq Scan / Parallel Index Scan |
| EC4 行超 TOAST 阈值 | 单行 > ~2 kB | 触发压缩/外存；STORAGE 策略生效 |
| EC5 表超 1 GB 段 | relfilenode 分多段 | 物理布局分裂；段间定位成本变化 |
| EC6 结果集大需排序溢出 | 排序/哈希 > `work_mem` | 落临时文件；bitmap scan vs index scan 切换点 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 规模触发 Bitmap Index Scan vs Index Scan / Seq Scan 切换；小表常退化 seq scan |
| parallel-query | `parallel-query.md` | 主因子，规模 ≥ `min_parallel_table_scan_size` 才考虑并行 |
| physical-storage | `physical-storage.md` | 行宽 > TOAST 阈值触发外存；表 > 1 GB 触发段切分 |
| planner-stats | `planner-stats.md` | 规模影响采样精度与统计稳定性；空表/小表直方图退化为 MCV/无 |
| query-optimization | `query-optimization.md` | 规模影响代价模型（`seq_page_cost`/`random_page_cost`）与连接策略选择 |

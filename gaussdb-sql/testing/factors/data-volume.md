# 共用因子：数据量/规模（data-volume）

> 跨域共用因子。被引用：`indexing` · `query-optimization` · `storage-engine`。
> 适配自 pg183；GaussDB 叠加 Ustore 原地更新（无 HOT 堆表路径）与列存压缩维度。

## 定义

表或结果集的行规模量级，影响优化器的计划选择、并行度决策、索引 vs 顺序扫描切换、
TOAST 触发、统计采样精度、引擎存储形态选择。是物理存储、并行触发、统计采样、
扫描方式选择的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 行规模 | 空表(0 行) / 小 / 中 / 大 | guide 优化器章、继承 PG Ch 14.2/15 |
| 并行触发阈值 | 表扫描数据量 ≥ `min_parallel_table_scan_size`（默认 8 MB） | guide 并行章、继承 PG Ch 20.7.2 |
| TOAST 触发（Astore） | 行宽 > `TOAST_TUPLE_THRESHOLD`（~2 kB），外存至 ~2 kB | 继承 PG Ch 66.2 |
| Ustore 行宽 | Ustore 原地更新；大行影响 ubtree 膨胀 | `storage-engine.md` |
| 列存压缩 | 列存表按列压缩；块级 delta | `storage-engine.md`、guide 列存章 |
| 统计采样 | `default_statistics_target`（默认 100）；列级 `SET STATISTICS` | 继承 PG Ch 14.2/19.7.4 |
| 段文件分裂 | 表/索引超过 1 GB 时按 GB 段切分 | 继承 PG Ch 73.1 |
| 结果集规模 | 排序/哈希溢出 `work_mem` 触发临时文件 | 继承 PG Ch 20.4 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空表 | 0 行 | 统计无样本；plan 偏向 seq scan |
| EC2 小表 | 行数 < 并行阈值且 < TOAST 阈值 | 无并行、无 TOAST、统计可能欠采样 |
| EC3 中表触发并行 | 表 ≥ 8 MB | 优化器考虑 Parallel Seq/Index Scan |
| EC4 行超 TOAST 阈值（Astore） | 单行 > ~2 kB | 触发压缩/外存；STORAGE 策略生效 |
| EC5 Ustore 大行 | 单行宽 | ubtree 原地更新膨胀；无堆表 HOT |
| EC6 列存大表 | 列存压缩 | 按列压缩；扫描列裁剪；不支持行级索引 |
| EC7 表超 1 GB 段 | relfilenode 分多段 | 物理布局分裂 |
| EC8 结果集大需排序溢出 | 排序/哈希 > `work_mem` | 落临时文件；bitmap vs index scan 切换点 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 规模触发 Bitmap/Index/Seq Scan 切换；小表常退化 seq scan |
| query-optimization | `query-optimization.md` | 主因子，规模 ≥ 阈值才考虑并行/向量化 |
| storage-engine | `storage-engine.md` | Astore TOAST vs Ustore 原地更新 vs 列存压缩 |
| query-optimization | `query-optimization.md` | 规模影响代价模型与连接策略选择 |

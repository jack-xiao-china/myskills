# 共用因子：并行安全（parallel-safety）

> 跨域共用因子。被引用：`query-optimization` · `functions-operators` · `indexing`。
> 适配自 pg183 `parallel-safety.md`。GaussDB 不采用 PG worker 进程并行模型，改用向量执行引擎 + 多线程批处理。

## 定义

函数/操作在并行/批量执行中的安全分级与并行执行模型选择。
PG 用 PARALLEL SAFE/RESTRICTED/UNSAFE 三级标注决定 worker 进程能否执行；
**GaussDB 不沿用此模型**，而以**向量执行引擎**（单进程多线程、批量取行）替代，
由 GUC `try_vector_engine_strategy` 控制行执行计划是否转向量计划，并辅以表级 `parallel_workers`、
VACUUM/ALTER 的 `parallel_threads`、HTAP 列存 `enable_parallel_populate` 等多维度并行控制。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 向量执行引擎 | 行计划 ↔ 向量计划（批处理，单进程多线程） | §6.11 向量执行引擎 |
| try_vector_engine_strategy | off（默认）/ force（强制行→向量转换） | §6.11、§14 GUC |
| 向量适用范围 | 含表达式/向量兼容 JOIN/聚合的查询 | §6.11 |
| parallel_workers（表级） | [0,32]，bgworker 线程数（DDL 用，非查询并行） | §CREATE TABLE |
| parallel_threads | [1,32]，VACUUM FULL / ALTER TABLE ONLINE 多线程；默认 1 | §VACUUM、§ALTER TABLE |
| lpi_parallel_method | PARTITION（并行索引重建，需 parallel_workers>0）/ AUTO | §CREATE INDEX |
| enable_parallel_populate | off（默认）/ on，HTAP 并行列写 IMCV | §14 GUC |
| 并行列写上限 | min(max_connections/40, 100) | §14 GUC |
| 逻辑复制并行解码 | parallel-decode-num（非查询并行） | §逻辑复制 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 行执行（默认） | try_vector_engine_strategy=off | 单行执行，不转向量 |
| EC2 强制向量 | try_vector_engine_strategy=force | 行计划转向量计划，批量取行 |
| EC3 向量兼容查询 | 含表达式/向量兼容 JOIN/聚合 | 自动转向量（满足条件） |
| EC4 向量不兼容 | 不含上述特征的纯扫描 | 不转向量，保持行执行 |
| EC5 DDL parallel_workers | `WITH(parallel_workers=2)` | 表 DDL 用 2 bgworker 线程，非查询并行 |
| EC6 VACUUM FULL 多线程 | `VACUUM(FULL,parallel_threads=4)` | 4 线程清理，受 io_limits/io_priority 约束 |
| EC7 并行索引重建 | `lpi_parallel_method=PARTITION` + parallel_workers>0 | 分区级并行索引重建 |
| EC8 HTAP 并行列写 | enable_parallel_populate=on | 并行写 IMCV，列存加载 |
| EC9 向量化误用 | 不适合向量的查询强转 | 性能回退或结果异常（高危） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，向量 vs 行执行选型、批处理对计划形态的影响 |
| functions-operators | `functions-operators.md`（PG 派生） | 函数在向量计划中的兼容性（GaussDB 不用 PARALLEL SAFE 标注，改判向量兼容性） |
| indexing | `indexing.md` | 并行索引重建（lpi_parallel_method + parallel_workers）|

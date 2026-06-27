# 共用因子：数据量/规模（data-volume）

> 跨域共用因子。被引用：`indexing` · `query-optimization` · `crash-recovery` · `storage-engine`。

## 定义

表或结果集的行规模量级，影响优化器的计划选择、索引 vs 全表扫描切换、InnoDB 缓冲池命中、
行格式溢出页、`max_allowed_packet` 包上限、分区裁剪与统计采样精度。
是物理存储形态、I/O 代价、崩溃恢复日志量、扫描方式选择的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 行规模 | 空表(0 行) / 小 / 中 / 大 | Ch 10、13 |
| 缓冲池驻留 | 整表 < `innodb_buffer_pool_size`（默认 128 MB） / 超出 | Ch 7、17 |
| 行格式溢出 | 行宽超页内可用空间 → DYNAMIC/COMPRESSED 行外存（off-page） | Ch 17（Row Format） |
| 包上限 | 单语句/行/包 ≤ `max_allowed_packet`（8.4 服务器默认 64 MB） | Ch 7（sysvar） |
| 表/表空间上限 | file-per-table 表上限 64 TB；共享表空间 64 TB | Ch 17.21 |
| 分区数上限 | 最多 8192 个分区（`partition_max_part_num` 等默认 8192） | Ch 26 |
| 统计采样 | `innodb_stats_persistent_sample_pages`（默认 20）；`ANALYZE TABLE` | Ch 17.17、15 |
| 排序/哈希溢出 | 排序 > `sort_buffer_size` / 哈希 > `join_buffer_size` → 落临时文件（`tmpdir`） | Ch 7、10 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空表 | 0 行 | 统计无样本；索引扫描成本估计退化为 0；plan 偏向全表扫描 |
| EC2 小表 | 整表常驻缓冲池且 < 并行阈值 | 无磁盘 I/O；索引可能不如全表扫描，优化器偏向全表扫描 |
| EC3 中表 | 行数/页数可观但常驻缓冲池 | 热数据命中；I/O cost 估计主导索引 vs 扫描切换 |
| EC4 大表超缓冲池 | 表 > `innodb_buffer_pool_size` | disk-bound；随机 I/O 成本高；索引随机读代价上升 |
| EC5 行宽触发 off-page | 单行宽超页内可用空间（DYNAMIC 行格式） | 变长/BLOB 列溢出到 off-page 页；行 retrieval 多一次页定位 |
| EC6 包超 `max_allowed_packet` | 单行/BLOB/语句 > 64 MB（默认） | 报错 `1153`（`08S01` ER_NET_PACKET_TOO_LARGE）；连接层 |
| EC7 分区数达 8192 | RANGE/LIST/HASH 分区满 | 分区裁剪边界；分区定位成本变化 |
| EC8 排序/哈希溢出 tmpdir | 排序 > `sort_buffer_size` | 落临时文件；filesort 与临时表路径切换 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 规模触发全表扫描 vs 索引扫描 vs 覆盖索引切换；小表常退化全表扫描 |
| query-optimization | `query-optimization.md` | 规模影响代价模型（`seq_read_cost`/`random_read_cost`）、filesort 与 JOIN 策略选择 |
| crash-recovery | `crash-recovery.md` | 大表 → redo/undo 量增大；崩溃恢复时长与 binlog 体积随规模增长 |
| storage-engine | `storage-engine.md` | 行宽超页内空间触发 off-page；表/表空间 64 TB 上限；MyISAM 与 InnoDB 大表行为差异 |

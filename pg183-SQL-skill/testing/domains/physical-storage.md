# 物理存储 / TOAST（Physical Storage）

> 官方章节：Ch 66 Database Physical Storage（PDF 第 62694 行起）。
> 命令层面见 `references/table-definition.md`（STORAGE / COMPRESSION 列选项）。

> **风险评分**：变更率 2/5 × 缺陷密度 2/5 = 4/25（低）

## 1. 特性语义

PG 固定页大小（通常 8 KB），**不允许 tuple 跨页**。过大字段值由 **TOAST**
（The Oversized-Attribute Storage Technique）透明地**压缩**和/或**拆行外存**。

- 逻辑上限：任何 TOASTable 类型单值 ≤ **1 GB**（2³⁰−1 字节）。
- 仅 **varlena（变长）** 类型支持 TOAST（text/varchar/bytea/json/jsonb/array/...）。
- varlena 长度字复用 2 bit：单字节头（<127B，省对齐）、压缩标记、外存指针标记。
- 外存表 `pg_toast_<oid>`，列 `chunk_id/chunk_seq/chunk_data`，唯一索引 `(chunk_id,chunk_seq)`；
  磁盘 TOAST 指针 datum 固定 **18 字节**。
- 压缩算法按列选（`COMPRESSION`），默认 `default_toast_compression`（`pglz`；编译 `--with-lz4` 可用 `lz4`）。
- 内存态 TOAST 指针（indirect / expanded）短命、永不下盘。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md)（varlena→可 TOAST）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 存储策略 | PLAIN / EXTENDED / EXTERNAL / MAIN | Ch 66.2 |
| 压缩算法 | pglz / lz4 / 无 | Ch 66.2、CREATE TABLE |
| 值长度 | <127B / 127B 边界 / ~2KB 阈值 / ~2KB+ / 接近 1GB | Ch 66.2 |
| 阈值参数 | TOAST_TUPLE_THRESHOLD(~2KB) / TOAST_TUPLE_TARGET(~2KB，可调) / TOAST_MAX_CHUNK_SIZE(~2000B) | Ch 66.2 |
| 类型可TOAST | varlena（是）/ 定长（否） | Ch 66.2 |
| 页大小 | 8KB（默认）/ 编译时改 | Ch 66.6 |
| FSM | 有（除 hash 索引）/ 无 | Ch 66.3 |
| 可见性图 | all-visible / all-frozen / 未设 | Ch 66.4 |
| UPDATE 行外存 | 未变更外存字段（原样保留）/ 变更 | Ch 66.2 |

## 3. 等价类与期望行为

### 3.1 存储策略 × 压缩 × 外存

| 策略 | 压缩 | 外存 | 等价类代表 | 期望 |
|------|:----:|:----:|-----------|------|
| PLAIN | ❌ | ❌ | 定长类型 / 显式 PLAIN | 不压缩不外存；超页则报错 |
| EXTENDED | ✅ | ✅ | 默认，text/bytea | 先压缩，仍超则外存 |
| EXTERNAL | ❌ | ✅ | 大 text 需快速 substr | 外存不压缩；substr 可只取部分 |
| MAIN | ✅ | 仅最后手段 | 尽量行内压缩 | 行内压缩；实在放不下才外存 |

### 3.2 长度等价类（变长类型）

| 等价类 | 代表值 | 期望 |
|--------|--------|------|
| EC1 空串 | `''` | 正常，单字节头 |
| EC2 单字节 | `'a'` | 单字节头 |
| EC3 127B 边界 | 127B / 128B | 单字节头 ↔ 四字节头切换 |
| EC4 ~2KB TOAST 阈值内 | 1900B | 行内（可能压缩）|
| EC5 超 TOAST_TUPLE_THRESHOLD | ~2KB+ | 压缩；仍超则外存 |
| EC6 接近 1GB | ~1GB | 正常 |
| EC7 超 1GB | >1GB | **报错**（逻辑上限）|

### 3.3 压缩算法等价类

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 pglz 默认 | 无显式设置 | 用 `default_toast_compression` |
| EC2 lz4 列设置 | `ALTER ... SET COMPRESSION lz4` | 需 `--with-lz4`；否则报错/回退 |
| EC3 不可压缩数据 | 随机字节 | 压缩无收益，直接外存 |

### 3.4 UPDATE × 外存字段（Ch 66.2）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 未变更外存字段 | UPDATE 改其他列 | 外存字段原样保留，**无 TOAST 代价** |
| EC2 变更外存字段 | UPDATE 改大字段 | 重写外存 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 单值逻辑上限 | 1 GB（2³⁰−1） | 超则报错 |
| TOAST_TUPLE_THRESHOLD | ~2 KB | 触发 TOAST |
| TOAST_MAX_CHUNK_SIZE | ~2000B（4 chunk/页） | 外存切片 |
| 单字节头 | <127B | 单字节头 |
| 四字节头 | ≥128B | 四字节头+对齐 |
| 页大小 | 8KB（默认） | 编译时可改 |

## 5. 组合覆盖建议

- **存储策略 × 压缩算法 × 长度**：核心矩阵。必测：
  - EXTERNAL + 大 text + substr → 部分读取优化（未压缩）。
  - EXTENDED + 不可压缩 + ~2KB → 外存。
  - MAIN + 极大值 → 最后手段外存。
- **UPDATE × 外存字段变更**：性能与正确性回归。
- **类型 × 可 TOAST**：定长类型建表时 STORAGE 设非 PLAIN 应报错/忽略。
- 与 `datatypes.md` 的长度等价类交叉。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 存储相关调整？见 `version-delta/pg18-changelog.md` | 待提炼（AIO 影响扫描/vacuum） |

## 7. 关联命令

- `references/table-definition.md`（CREATE/ALTER TABLE ... SET STORAGE / COMPRESSION / toast_tuple_target）
- `references/maintenance.md`（VACUUM 与可见性图）
- 系统函数：`pg_column_toast_chunk_id()`、`pg_table_size`（含 TOAST）、`pg_total_relation_size`

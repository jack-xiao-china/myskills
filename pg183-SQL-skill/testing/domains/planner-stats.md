# 规划器统计（Planner Statistics）

> 官方章节：Ch 14.2 Statistics Used by the Planner（PDF 第 14543 行起）、
> Ch 69 How the Planner Uses Statistics（第 63213 行起）。
> 命令 `ANALYZE` / `CREATE STATISTICS` / `ALTER STATISTICS`。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

规划器依赖统计估算行数与成本，决定 join 顺序、索引选择、并行度。

- **单列统计**（`pg_statistic`）：每列 MCV（most common values）、直方图、相关度、
  `default_statistics_target`（默认 100）控制桶数。
- **扩展统计**（`pg_statistic_ext`，`CREATE STATISTICS`）：跨列，三种 kind（`stxkind`）：
  - `ndistinct`：多列去重数。
  - `dependencies`：函数依赖（一列值决定另一列）。
  - `mcv`：多列最常见值组合（`pg_mcv_list_items` 可查，PDF 11763）。
- `ALTER STATISTICS ... SET STATISTICS N` 可为扩展统计设独立 target。
- PG18：**GROUP BY 忽略函数依赖冗余列**（含全唯一索引列即忽略其余同表列，PDF E.4）。
- **统计安全**（Ch 69.3）：非 LEAKPROOF 函数的安全标签不通过统计泄漏（与 RLS 联动）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md)（常量折叠/预计算）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（估算偏差致计划错归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 统计类型 | 单列 / ndistinct / dependencies / mcv | Ch 14.2 |
| statistics target | default(100) / 高 / 低 / 0 | Ch 19 |
| 列相关性 | 独立 / 函数依赖 / 完全相关 | Ch 14.2.2 |
| 数据分布 | 均匀 / 偏斜 / 多 distinct / 常量 | Ch 14.2 |
| 采样 | auto / manual ANALYZY / 增量 | Ch 14.2 |
| 估算位置 | WHERE / JOIN / GROUP BY / ORDER BY | Ch 69 |
| 安全 | LEAKPROOF / 非 LEAKPROOF | Ch 69.3 |
| 过时统计 | 新鲜 / 过时 | Ch 14.2 |

## 3. 等价类与期望行为

### 3.1 统计类型 × 估算

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 单列 MCV | EC1 偏斜列 | 值集中 | MCV 估算准 |
| ndistinct | EC2 多列去重 | (a,b) 组合数 | 多列估算准 |
| dependencies | EC3 函数依赖 | a 决定 b | 依赖感知，估算准 |
| mcv | EC4 多列常见值 | (a,b) 组合偏斜 | mcv 估算准 |
| 无扩展统计 | EC5 多列独立假设 | 跨列独立 | **估算偏差**（高估/低估）|

### 3.2 target × 精度

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| target=0 | EC1 不统计 | `SET STATISTICS 0` | 该列不收集统计 |
| target=default | EC2 100 | 默认 | 标准 MCV/直方图 |
| target=高 | EC3 10000 | 高偏斜列 | MCV 更多桶，更准 |
| target=低 | EC4 10 | — | 估算粗 |

### 3.3 GROUP BY 函数依赖（PG18）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 含全唯一索引列 | EC1 忽略冗余 | GROUP BY 含 PK+其他列 | 其他列被忽略 |
| 函数依赖 | EC2 依赖感知 | a 决定 b，GROUP BY a,b | b 冗余 |

### 3.4 统计安全（Ch 69.3）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| LEAKPROOF | EC1 安全标签 | 非 LEAKPROOF 不通过统计泄漏 | 与 RLS 联动 |
| 非 LEAKPROOF | EC2 限制 | 安全敏感函数 | 不暴露 MCV 等 |

## 4. 边界值

- `default_statistics_target`：100 默认。
- 单列 MCV 上限：`pg_statistic` 槽位数受 target。
- 扩展统计 target：独立设置。
- 统计过时：大量 DML 后未 ANALYZE → 估算偏差。

## 5. 组合覆盖建议

- **统计类型 × 数据分布 × target**：核心矩阵。必测：
  - 多列函数依赖但无 dependencies 扩展统计 → 估算偏差（回归点）。
  - 高偏斜列 target 低 → MCV 漏掉高频值。
- **GROUP BY × 函数依赖 × 唯一索引**：PG18 行为变更，重点回归。
- **统计安全 × RLS × LEAKPROOF**：与 `rls.md`、`functions-operators.md` 联动。
- sqlancer oracle：等价变形不应改变行数估算语义。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | GROUP BY 忽略函数依赖冗余列、partitionwise join 改进、HAVING 下推 WHERE、self_join_elimination | 见 `version-delta/pg18-changelog.md` |

## 7. 关联命令

- `references/maintenance.md`（ANALYZE）
- `references/object-definition.md`（CREATE STATISTICS / ALTER STATISTICS）
- `references/database-admin.md`（CREATE/ALTER STATISTICS）
- `references/select-syntax.md`（GROUP BY / JOIN / WHERE 估算位置）

# 分区（Partitioning）

> 官方章节：Ch 5.12 Table Partitioning（PDF 第 2935 行起）。
> 声明式分区 + 继承分区两种实现。

> **风险评分**：变更率 4/5 × 缺陷密度 3/5 = 12/25（中高）

## 1. 特性语义

两种分区实现：
- **声明式分区（Declarative Partitioning）**：`CREATE TABLE ... PARTITION BY ...`，
  PG 内部 tuple routing 自动路由行到分区。分区必须与父表**列集完全一致**。
- **继承分区（Inheritance Partitioning）**：`CREATE TABLE child (...) INHERITS (parent)`
  + 手动 CHECK 约束 + 触发器路由。子表可有多余列。

关键事实（PDF 3078 限制节）：
- 分区表建 **UNIQUE/PK 约束**：分区键不能含表达式/函数调用，且约束列**必须包含全部分区键列**
  （跨分区唯一性只能靠分区结构保证）。
- **EXCLUSION 约束**必须含全部分区键列且对它们用等值比较（非 `&&`）。
- **BEFORE ROW INSERT 触发器不能改变行最终落入的分区**。
- 临时与永久关系不能混在同一分区树。
- `TRUNCATE ONLY` 分区表总是报错（分区表无自身数据）。
- `CHECK`/`NOT NULL` 约束总是被所有分区继承，不能 NO INHERIT。
- 有分区后，`ONLY` 加约束对非 UNIQUE/PK 约束报错。

分区裁剪（Partition Pruning，PDF 5.12.4）：`enable_partition_pruning=on`（默认），
规划器证明分区不可能含满足 WHERE 的行时排除该分区。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[access-method](../factors/access-method.md) · [null-handling](../factors/null-handling.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（23514/42P17 归 A；无匹配归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 分区策略 | RANGE / LIST / HASH | Ch 5.12.2 |
| DEFAULT 分区 | 有 / 无 | Ch 5.12.2 |
| 分区层级 | 单级 / 多级（子分区） | Ch 5.12.2 |
| 分区数 | 1 / 少量 / 大量 | — |
| 实现 | 声明式 / 继承 | Ch 5.12.2/5.12.3 |
| 分区键形态 | 列 / 表达式 / 函数调用 | Ch 5.12.2 |
| 约束类型 | UNIQUE / PK / FK / EXCLUSION / CHECK | Ch 5.12.2.3 |
| 裁剪 | 开 / 关 / 运行时裁剪 / 计划时裁剪 | Ch 5.12.4 |
| 索引 | 分区表级索引 / 各分区索引 | Ch 5.12 |
| 路由 | INSERT 路由命中 / 落 DEFAULT / 无匹配报错 | Ch 5.12.2 |
| 维护 | ATTACH / DETACH PARTITION | Ch 5.12.2.2 |

## 3. 等价类与期望行为

### 3.1 分区策略 × 路由

| 策略 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| RANGE | EC1 命中区间 | INSERT 值落在某分区边界 | 路由到该分区 |
| RANGE | EC2 无匹配无 DEFAULT | 值不属任何分区 | **报错 23514/no partition** |
| RANGE | EC3 无匹配有 DEFAULT | 同上但有 DEFAULT | 路由到 DEFAULT |
| LIST | EC4 值列表命中 | 值在 LIST 列表 | 路由 |
| LIST | EC5 NULL | NULL 值 | 仅有 NULL 分区或 DEFAULT 时路由；否则报错 |
| HASH | EC6 取模路由 | hash(partition key) % N | 路由到对应分区 |
| 跨分区 | EC7 UPDATE 改分区键跨分区 | 行移到另一分区 | 行迁移（PG 11+ 支持）；不满足则报错 |

### 3.2 约束 × 分区键（限制节）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| UNIQUE + 缺分区键列 | EC1 约束列不含全部分区键 | `UNIQUE(a)` 但分区键 `(a,b)` | **报错** 42P17/0A000 |
| UNIQUE + 分区键含表达式 | EC2 分区键为函数 | `PARTITION BY EXTRACT(...)` 建唯一约束 | **报错** |
| EXCLUSION + 非等值比较 | EC3 用 `&&` 比较分区键 | 排除约束用范围重叠 | **报错** |
| EXCLUSION + 等值含分区键 | EC4 合法 | `EXCLUDE USING gist (partkey WITH =, range WITH &&)` | 允许 |

### 3.3 裁剪等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 计划时裁剪 | EC1 WHERE 含常量 | `WHERE logdate='2008-01-01'` | 计划即排除无关分区 |
| 运行时裁剪 | EC2 WHERE 含参数/子查询 | 参数值运行时才知 | 执行时裁剪（Subplan) |
| 关闭裁剪 | EC3 enable_partition_pruning=off | — | 扫描所有分区 |
| DEFAULT | EC4 查询命中 DEFAULT | — | DEFAULT 分区被扫 |

### 3.4 继承分区差异（Ch 5.12.3 caveats）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 子表多余列 | 继承子表加列 | 允许（声明式不允许）|
| EC2 CHECK 不互斥 | 手动 CHECK 未保证不重叠 | 行可能命中多子表，无自动校验 |
| EC3 ON CONFLICT | INSERT ON CONFLICT | **不如预期**（仅对目标关系，非子关系）|
| EC4 UPDATE 跨分区 | 改键值跨子表 | CHECK 约束失败报错 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 分区数 | 大量 | 规划器成本上升（PG18 改进）|
| RANGE 边界 | 开/闭区间 | `FROM (a) TO (b)`：含 a 不含 b |
| HASH 分区数 | 取模分布 | 不均易回归 |
| 多级嵌套深度 | — | 受管理成本约束 |

## 5. 组合覆盖建议

- **策略 × DEFAULT × 路由命中/无匹配**：必测 EC2（无 DEFAULT 报错）vs EC3（有 DEFAULT 路由）。
- **UNIQUE/PK/EXCLUSION × 分区键形态**：限制节高发，必测 EC1–EC4 of §3.2。
- **裁剪 × WHERE 形态（常量/参数/子查询）**：与 `planner-stats.md` 联动。
- **ATTACH/DETACH × DEFAULT 锁**：ATTACH 时 DEFAULT 被扫（ACCESS EXCLUSIVE 锁），并发回归点。
- **UPDATE 跨分区迁移**：行移动正确性是 oracle 等价校验重点。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | partitionwise join 更多场景、分区查询规划成本改进、非 btree 唯一索引可作分区键 | 见 `version-delta/pg18-changelog.md` |
| PG 18 | 禁止 unlogged 分区表 | unlogged 分区表创建报错 |

## 7. 关联命令

- `references/table-definition.md`（CREATE TABLE PARTITION BY / PARTITION OF / ALTER TABLE ATTACH/DETACH PARTITION）
- `references/index-definition.md`（分区表级索引、CREATE INDEX ON ONLY）
- `references/view-sequence.md`（VIEW/MATERIALIZED VIEW/SEQUENCE）
- `references/select-syntax.md`（触发裁剪的 WHERE 形态）

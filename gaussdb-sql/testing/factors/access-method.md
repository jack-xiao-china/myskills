# 共用因子：索引访问方法（access-method）

> 跨域共用因子。被引用：`indexing` · `partitioning` · `storage-engine`。
> 适配自 pg183；**GaussDB 新增 ubtree（Ustore B-tree）与 global index（跨分区/分布式）**。

## 定义

索引的访问方法（access method），决定支持的查询形态、能否作分区键/唯一约束、
引擎适用性、分布式/分区表跨分区唯一性保证。GaussDB 在 PG 六类访问方法之上叠加
Ustore 专用 ubtree 与分区/分布式 global index。

## 取值域（带源）

| 取值 | 适用 | 来源 |
|------|------|------|
| btree | 等值/范围/排序，Astore 默认 | guide 索引章、继承 PG Ch 65 |
| **ubtree** | Ustore 表专用 B-tree；支持原地更新、CSN 快照 | guide 索引章、`storage-engine.md` |
| hash | 等值；不支持范围/UNIQUE 约束 | 继承 PG Ch 65 |
| gist | 几何/范围/近邻 | 继承 PG Ch 65 |
| gin | 数组/jsonb；fastupdate | 继承 PG Ch 65 |
| brin | 大表块级范围 | 继承 PG Ch 65 |
| spgist | 非平衡树 | 继承 PG Ch 65 |
| **psort** | 列存表专用排序索引 | guide 列存索引节、`storage-engine.md` |
| **global index** | 分区表跨分区唯一/查询；分布式 CN-DN 路由 | guide 分区索引章、`distributed.md` |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 btree 范围 | `WHERE k BETWEEN` | 走索引 |
| EC2 ubtree（Ustore） | Ustore 表 `CREATE INDEX` | 默认 ubtree；原地更新避免堆表 HOT |
| EC3 hash 范围 | `WHERE k>5` | 不走索引 |
| EC4 hash 唯一约束 | `ADD UNIQUE USING hash` | 报错 |
| EC5 gin 包含 | `arr @> ARRAY[1]` | 走索引 |
| EC6 gist 近邻 | `<->` | 走索引 |
| EC7 global index 跨分区唯一 | 分区表 `CREATE INDEX ... GLOBAL` | 跨分区唯一约束生效；非 global 仅分区局部唯一 |
| EC8 列存 psort | 列存表索引 | 仅 psort 可用；btree/gin 不可用 |
| EC9 非 btree 唯一索引作分区键 | hash/gist/gin/brin/spgist unique | 须支持等值 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| indexing | `indexing.md` | 主因子，访问方法×查询形态矩阵（含 ubtree/psort/global） |
| partitioning | `partitioning.md` | global index 支持跨分区唯一；非 btree 唯一索引可作分区键 |
| storage-engine | `storage-engine.md` | ubtree 仅 Ustore；psort 仅列存；Astore 用 btree |

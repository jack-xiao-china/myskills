# PostgreSQL 18 Changelog → 测试重点映射

> 来源：官方 Appendix E.4 Release 18（PDF 第 2752 页起，发布日期 2025-09-25）。
> 形态：`特性 | 变更类型 | 关联域 | 测试重点`。
> 变更类型：➕新增 / 🔄行为变更 / ⚠️废弃 / 🚫移除。

## 1. 新增特性（➕）—— 首测重点

| 特性 | 关联域 | 测试重点 |
|------|--------|---------|
| **AIO 异步 I/O 子系统**（`io_method`、`io_combine_limit`、`pg_aios` 视图） | server-config（待建） | 顺序扫描/bitmap heap scan/vacuum 行为与性能；`io_method` 取值等价类 |
| **btree skip scan**（多列 btree 索引，首列无限制时仍可用） | `indexing.md` | §3.5 仅索引扫描扩展；多列索引首列无约束场景；与 v2.7.x 索引 oracle 联动 |
| **`uuidv7()` 函数**（时间有序 UUID） | `datatypes.md`/functions | UUID 生成等价类；与 uuid v4 对比有序性 |
| **虚拟生成列（virtual generated columns）**，且为生成列默认 | `datatypes.md`/table-def | 生成列 STORED vs VIRTUAL 行为差异；读时计算；INSERT/UPDATE 校验 |
| **OAuth 认证**（Ch 50 OAuth Validator Modules） | security（待建） | 认证失败/令牌过期等价类 |
| **RETURNING 支持 OLD/NEW**（INSERT/UPDATE/DELETE/MERGE） | `data-modification.md` | RETURNING 语义扩展；OLD/NEW 在各 DML 的取值等价类 |
| **时态约束（temporal constraints）**——PK/UNIQUE/FK over ranges | `datatypes.md`(range)/table-def | 范围重叠/排他约束；EXCLUDE 升级为标准约束 |

### 优化器变更（➕，影响查询等价 oracle）

| 特性 | 测试重点 |
|------|---------|
| 自连接消除（`enable_self_join_elimination`） | NoREC/PQS 等价性：自连接消除后结果集须一致 |
| `IN (VALUES)` → `x = ANY` 转换 | 等价变形点，oracle 必覆盖 |
| OR-clause → 数组转换（更快索引） | OR 与 ANY 等价性 |
| INTERSECT/EXCEPT/窗口聚合/视图列别名加速 | 结果等价，仅性能变 |
| SELECT DISTINCT 键内部重排（`enable_distinct_reordering`） | DISTINCT 结果不变性 |
| GROUP BY 函数依赖冗余列忽略 | GROUP BY 行为变更，回归点 |
| HAVING on GROUPING SETS 下推 WHERE | **修复了过往错误结果**——重点回归 |
| Right Semi Join 计划 | 半连接等价性 |
| Merge join + incremental sort | 等价性 |

## 2. 行为变更 / 不兼容（🔄）—— 回归重点

| 变更 | 关联域 | 回归重点 |
|------|--------|---------|
| initdb 默认开启数据校验和（`--no-data-checksums` 可关） | server-config | 校验和启用后的存储/升级行为 |
| 时区缩写处理：优先会话时区缩写，再查 `timezone_abbreviations` | `datatypes.md`(timestamp) | 时区解析等价类；旧依赖顺序的应用回归 |
| **MD5 密码认证废弃**（CREATE/ALTER ROLE 发警告，`md5_password_warnings`） | security | MD5 角色创建警告；未来版本移除 |
| **VACUUM/ANALYZE 处理继承子表**（新 `ONLY` 选项恢复旧行为） | `mvcc-concurrency.md`/maintenance | 继承表 vacuum 行为变更；ONLY 选项 |
| **COPY FROM 不再把 `\.` 作 CSV EOF**（STDIN 仍认） | `data-modification.md` | CSV 导入等价类；`\.` 单独成行强制 |
| **禁止 unlogged 分区表**（原 ALTER SET [UN]LOGGED 对分区表无效） | partitioning（待建） | unlogged 分区表创建报错；回归 |
| **AFTER 触发器以排队时角色执行**（非 COMMIT 时角色） | `mvcc-concurrency.md`/triggers | 角色在排队与 COMMIT 间变更的触发器权限；安全回归 |
| 移除 GRANT/REVOKE 中规则权限（自 8.2 起无效） | `rls.md`/security | 规则权限语法 |
| FTS 用集群默认 collation provider（非固定 libc） | full-text-search（待建） | 升级后需 reindex FTS/pg_trgm 索引 |

## 3. 索引相关（➕，关联 `indexing.md`）

| 特性 | 测试重点 |
|------|---------|
| btree skip scan | 多列索引首列无约束仍可用 |
| 非 btree 唯一索引可作分区键/物化视图（须支持等值） | hash/gist/gin/brin/spgist 唯一索引作分区键 |
| GIN 索引并行创建 | 并行构建等价类 |
| GiST/btree 范围类型排序加速构建 | 构建结果等价 |

## 4. 待提炼（P1）

- E.4.3 其余章节（Streaming Replication / Logical Replication / 等）逐项映射到
  `logical-replication.md` 等待建域。
- 与 v2.7.9 sqlancer 适配的交叉点：AIO、skip scan、生成列、RETURNING OLD/NEW、
  时态约束均为 PG18 新特性，sqlancer 生成器与 oracle 需相应扩展。

## 5. 使用方式

- 新特性首测：从 §1/§3 取特性 → 查关联域 → 用该域因子/等价类构造用例。
- 版本回归：从 §2 取变更 → 关联域 → 验证旧应用行为是否被打破。
- 生成器扩展：sqlancer 适配 PG18 时，§1 特性需新增生成规则与 oracle 等价校验。

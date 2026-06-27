# GaussDB 版本变更 → 测试重点映射

> 来源：`docs/gaussdb-sql-guide-2026.md`（GaussDB 8.x SQL 语法与特性指南，集中式/分布式双形态）。
> 形态：`特性 | 变更类型 | 关联域 | 测试重点`。
> 变更类型：➕新增 / 🔄行为变更 / ⚠️废弃 / 🚫移除。
> GaussDB 双兼容形态：**GaussDB-M**（MySQL 兼容，集中式为主）与 **GaussDB-A**（Oracle 兼容，集中式/分布式）。
> 下方各表标注 `[A]`/`[M]`/`[通用]` 标识适用形态。

## 1. 新增特性（➕）—— 首测重点

| 特性 | 关联域 | 测试重点 |
|------|--------|---------|
| **Ustore 原生 LSM 存储引擎**（Astore 原地更新 + Ustore 追加写，`initaiostore`/`ustore` 参数切换）[通用] | `domains/storage-engine.md` | 同表 Astore vs Ustore 行为差异；CR/Ulog 持久化；崩溃恢复后可见性（联动 `domains/crash-recovery.md`） |
| **分布式形态扩展**（Hash/Range/List 分布 + 广播表 + 间隔分布 `[A]`）[通用] | `domains/distributed.md` | 分布键等值查询剪裁；跨节点 JOIN（Stream/Broadcast）；分布键 UPDATE 跨节点迁移；分布键列缺索引 |
| **Oracle 兼容模式 GaussDB-A**（NUMBER/VARCHAR2/DATE/SYSDATE/DECODE/NVL2/CONNECT BY/ROWNUM/PIVOT/UNPIVOT）[A] | `domains/oracle-compat.md`/`domains/type-conversion.md` | Oracle 语义函数与 PG 原生同名函数结果差异（`domains/type-conversion.md`）；NUMBER 精度 vs NUMERIC；DATE 含时间分量 |
| **行级安全策略 RLS**（`CREATE ROW LEVEL SECURITY POLICY`，permissive + restrictive 双类）[通用] | `domains/rls.md` | FORCE RLS + 0 policy + owner；仅 restrictive 无 permissive；非 LEAKPROOF 函数在 RLS 索引扫描下泄露（与 pg183 RLS 危险组合对齐） |
| **数据脱敏 MASKING**（`CREATE MASKING POLICY`，redact/mask/hash 三类动作）[通用] | `domains/masking.md` | 脱敏策略与 RLS 叠加；脱敏对索引/约束/JOIN 的副作用；特权角色绕过脱敏 |
| **统一审计 AUDIT**（`CREATE AUDIT POLICY`，DML/DDL/特权访问/访问路径四类）[通用] | `domains/audit-policy.md` | 审计与 RLS/MASKING 三策略叠加；审计策略自身 DDL 是否被审计（递归）；审计在分布式各节点一致性 |
| **在线 DDL**（`CREATE INDEX CONCURRENTLY`/在线扩容/在线变更分布键/在线加列 DEFAULT 不重写）[通用] | `domains/ddl-dml-concurrency.md` | 并发 DDL 与长事务冲突锁；在线扩容期间读写一致性；在线变更分布键的数据回填正确性 |
| **向量引擎**（`vector` 类型 + ivfflat/hnsw 索引 + 向量距离运算符）[通用] | `domains/datatypes.md`/`domains/indexing.md` | 向量维度边界 ±1；NULL 向量；ivfflat `lists` 参数边界；hnsw `m`/`ef_construction` 边界；距离函数等价类（L2/内积/余弦） |
| **全密态数据库**（客户端加密 + 密态列 + 密态索引）[通用] | `domains/data-integrity.md` | 密态列等值查询剪裁；密态索引 vs 明文索引结果一致性；密钥轮换后查询可见性 |
| **AI 增强特性**（`ai_time_series`/模型推理内置函数/`EXPLAIN` AI 调优建议）[通用] | `domains/query-optimization.md`（待扩展） | AI 建议不改变结果集（仅计划层），与 NoREC/TLP oracle 联动验证结果等价 |

### 优化器与执行引擎变更（➕，影响查询等价 oracle）

| 特性 | 测试重点 |
|------|---------|
| 分布式 Stream 算子（Redistribute/Broadcast/RoundRobin） | 跨节点 JOIN 结果与单节点等价；NoREC/JIR oracle 必覆盖 |
| 自适应分布键选择（统计驱动） | 同查询不同分布键下结果集一致 |
| HybridSCAN（行列混合扫描） | 行存 vs 列存 vs Hybrid 结果等价 |
| 在线计划缓存（`enable_dynamic_sql`/plan cache） | 同一 prepared statement 多次执行结果一致；参数变化下计划失效 |
| 并行扫描增强（`parallel_workers` 自适应） | 并行 vs 串行结果等价（仅性能变） |
| LLOCking 细粒度锁（Ustore 事务槽） | 高并发写同行的可见性与死锁检测 |
| 子链接提升（`IN/EXISTS` → SEMI JOIN） | 等价变形点，oracle 必覆盖 |
| 谓词下推到分布键 | 分布式剪裁后结果与不剪裁等价 |
| 分布式 Partial Aggregate 下推 | 聚合下推前后结果一致（含 NULL/空集边界） |

## 2. 行为变更 / 不兼容（🔄）—— 回归重点

| 变更 | 关联域 | 回归重点 |
|------|--------|---------|
| **Ustore 为分布式默认存储**（原 Astore）[通用] | `domains/storage-engine.md` | 存储引擎切换后 MVCC 可见性；长期未提交事务对 Ustore CR 的膨胀 |
| **NUMBER 取代 NUMERIC 为 [A] 默认数值类型**[A] | `domains/datatypes.md`/`domains/type-conversion.md` | NUMBER 精度/标度语义与 NUMERIC 差异（NUMBER 无显式标度按输入值）；隐式转换边界 |
| **DATE 含时间分量（Oracle 语义）**[A] | `domains/datatypes.md` | DATE 与 `timestamp` 截断/精度差异；`TRUNC` 行为 |
| **RLS 默认对表 owner 生效**（`ALTER TABLE ... FORCE ROW LEVEL SECURITY`）[通用] | `domains/rls.md` | owner 绕过 vs FORCE 后不绕过；与 pg183 RLS 行为差异回归 |
| **MASKING 优先级高于列默认值/视图**[通用] | `domains/masking.md` | 脱敏对 `DEFAULT` 列、视图列、物化视图的影响 |
| **审计策略命名空间独立**（不与 RLS/MASKING 共用名）[通用] | `domains/audit-policy.md` | 同名策略跨类型行为；策略依赖解析 |
| **分布式跨节点 `SELECT INTO` 改为各节点落本节点表**[通用] | `domains/distributed.md` | 旧行为（全量落 CN）回归；分布键与目标表分布键不一致 |
| **`SYSDATE` 取语句开始时刻而非函数调用时刻**[A] | `domains/oracle-compat.md` | 同语句多次 `SYSDATE` 调用一致性；与 `CURRENT_TIMESTAMP` 差异 |
| **隐式类型转换收敛**（Oracle 宽松转换收窄为告警）[A] | `domains/type-conversion.md` | 旧依赖宽松转换的应用回归；触发 SQLSTATE 类变化 |
| 全密态列禁作外键/分布键[通用] | `domains/data-integrity.md` | 全密态列约束报错；回归 |

## 3. 索引与存储相关（➕，关联 `domains/indexing.md`/`domains/storage-engine.md`）

| 特性 | 测试重点 |
|------|---------|
| Ustore UBTree（追加写 B-tree） | UBTree vs BTree 结果等价；并发 INSERT 后索引正确性 |
| 分布式全局二级索引（GSI） | GSI vs 本地索引查询结果一致；GSI 分布键剪裁 |
| 向量索引 ivfflat/hnsw | `lists`/`m`/`ef` 参数边界；近似查询召回率边界 |
| 行列混合压缩（Astore HCB） | 压缩 vs 非压缩结果等价；压缩列 UPDATE 行为 |
| 表空间在线迁移 | 迁移期间读写一致性 |
| Partial Index 在 Ustore 下的可见性 | Partial Index 谓词匹配（PQS oracle 联动） |

## 4. 待提炼（P1）

- 分布式两阶段/一阶段提交协议变更逐项映射到 `domains/distributed.md` § 提交语义。
- 全密态密钥管理与 KMS 集成行为待建 `domains/encrypted-column.md`（暂并入 `data-integrity.md`）。
- AI 时序/推理内置函数的语义等价类待补到 `domains/datatypes.md` 与 `domains/query-optimization.md`。
- 与 v2.7.x sqlancer GaussDB 适配的交叉点：Ustore、分布式形态、Oracle 兼容、RLS/MASKING/AUDIT、
  向量引擎均为 GaussDB 独有特性，sqlancer `GaussDBProvider`（走 PG 路径）生成器与 oracle 需相应扩展
  （见 `ec-generation-strategy.md` §4 与 `oracle-mapping.md`）。

## 5. 使用方式

- 新特性首测：从 §1/§3 取特性 → 查关联域 → 用该域因子/等价类构造用例。
- 版本回归：从 §2 取变更 → 关联域 → 验证旧应用行为是否被打破。
- 生成器扩展：sqlancer 适配 GaussDB 时，§1 特性需新增生成规则与 oracle 等价校验；
  GaussDB provider 走 PG 路径，新增特性以 PG 扩展形态注入（见 `ec-generation-strategy.md` §4.1）。

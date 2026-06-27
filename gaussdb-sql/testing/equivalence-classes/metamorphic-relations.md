# 共用等价类：元变关系目录（metamorphic-relations）

> 跨域共用等价类分类。与 `sqlstate-expectation`（输出驱动）互补，本表按**行为等价**分组——
> "输入满足某关系则结果应等价"。这是 sqlancer NoREC/PQS/TLP/EET/CERT 的底层方法论：
> 不知正确结果也能测 bug，只校验"源查询 ∘ 衍生查询"应满足的等价关系。
>
> GaussDB 为 PG 派生，MR1–MR16 与 pg183 同构（sqlancer oracle 复用 PG 路径）；
> 本表在 MR1–MR16 基础上新增 MR17（分布式等价）与 MR18（Oracle 兼容等价）两项 GaussDB 特有 MR。

## §1 什么是元变关系 EC

元变测试（metamorphic testing）的核心：定义**元变关系**（MR）——源查询 Qs 与衍生查询 Qd 的
结果应满足的等价关系 `R(Qs, Qd)`。即使无法知道正确结果，只要 `R` 被破坏即判 bug。

与 `sqlstate-expectation` 的分工：
- **sqlstate-expectation**（输出驱动）：判定"应报错是否报对"——错误码归类 A/B/C。
- **metamorphic-relations**（行为等价驱动）：判定"应等价却不等价"——结果集差异即假阴性/逻辑 bug。

本表归 **B 关注点**（不等价 = 假阳性源），与 sqlstate 的 A 容忍互补。

## §2 元变关系目录

| MR ID | 关系 | 源查询 Qs | 衍生查询 Qd | 等价条件 | 违反→bug 类型 | 关联 oracle |
|-------|------|----------|------------|---------|--------------|------------|
| **MR1** | 谓词三分拆 | `SELECT ... WHERE P` | `SELECT ... WHERE P AND x` ∪ `SELECT ... WHERE P AND NOT x` ∩ `SELECT ... WHERE P AND (x OR NOT x)` | 三分拆并集 ≡ 原查询；`x OR NOT x` 应为恒真 | 优化器漏行/多行、三值逻辑错误 | TLP（WHERE） |
| **MR2** | HAVING 三分拆 | `SELECT a, agg() FROM t GROUP BY a HAVING P` | 同上但 HAVING 谓词三分拆 | HAVING 三分拆并集 ≡ 原 HAVING | 聚合后谓词求值错误 | TLP-HAVING |
| **MR3** | 优化/非优化等价 | `SELECT a FROM t WHERE p`（优化路径） | `SELECT a FROM (SELECT a, p IS TRUE AS flag FROM t) WHERE flag`（强制逐行） | 结果集相同 | 优化器错误剪枝/索引误用 | NoREC |
| **MR4** | 部分索引覆盖 | `SELECT ... WHERE pred AND q`（部分索引 `WHERE pred`） | `SELECT ... WHERE q`（当表全被索引覆盖时） | 结果集相同 | 部分索引漏覆盖、谓词蕴含错误 | PQS |
| **MR5** | 约束等价 | `INSERT ... VALUES(v)` 满足约束 | 同 INSERT 应通过；违反约束应失败 | 满足↔通过，违反↔失败 | 约束未触发/误触发、CHECK 逻辑错误 | CERT |
| **MR6** | 表达式等价变形 | `expr1`（如 `a+b`） | `expr2`（如 `b+a`、`x*1`、`x+0`） | 结果相同（代数恒等） | 表达式求值 bug、类型提升错误 | EET |
| **MR7** | DML 等价变形 | `UPDATE t SET c=expr WHERE p` 的行变化 | 同表达式的 INSERT/DELETE 变形 | 受影响行集与最终状态等价 | UPDATE 谓词求值、触发器错误 | EET_UPDATE/DELETE |
| **MR8** | DISTINCT 等价 | `SELECT DISTINCT a` | `SELECT a GROUP BY a` | 结果集相同 | 去重逻辑错误、GROUP BY 实现 bug | DISTINCT oracle |
| **MR9** | AGGREGATE 等价 | `SELECT count(*) FROM t WHERE p` | `SELECT sum(c) FROM (SELECT 1 AS c FROM t WHERE p) x` | 结果相同 | 聚合实现错误、空集语义 | AGGREGATE |
| **MR10** | GROUP_BY 等价 | `SELECT a, agg(b) FROM t GROUP BY a` | 逐 a 值 `WHERE a=v` 过滤后聚合 | 逐组结果相同 | 分组边界、NULL 组处理错误 | GROUP_BY |
| **MR11** | JOIN 重排 | `t1 JOIN t2 ON p`（INNER） | `t2 JOIN t1 ON p` | 列集相同（顺序无关） | JOIN 顺序敏感 bug、嵌套循环错误 | JIR |
| **MR12** | 子查询拉平 | `SELECT ... WHERE x IN (SELECT y FROM t2)` | `SELECT ... WHERE EXISTS(SELECT 1 FROM t2 WHERE t2.y=x)` | 结果集相同 | 子查询优化错误、semi-join 实现 bug | NoREC / query-optimization |
| **MR13** | UNION 交换 | `Q1 UNION Q2` | `Q2 UNION Q1` | 结果集相同（UNION ALL 行数不变） | 集合操作实现错误、顺序敏感 | 集合操作 oracle |
| **MR14** | NULL 语义 | `WHERE x IS NULL` ∪ `WHERE x IS NOT NULL` | 全表 | 并集 ≡ 全表 | NULL 判定错误、三值逻辑 bug | CODDTEST |
| **MR15** | CTE 内联/物化等价 | `WITH cte AS MATERIALIZED (Q) SELECT * FROM cte` | `WITH cte AS NOT MATERIALIZED (Q) SELECT * FROM cte`（或直接子查询 `SELECT * FROM (Q) sub`） | Q 无副作用、非递归、无 VOLATILE 函数、同快照 | 优化器变换 bug（CTE 物化决策错误致结果差异） | NoREC / query-optimization §3 |
| **MR16** | 窗口函数等价 | `SELECT ROW_NUMBER() OVER (ORDER BY pk) FROM t` | `SELECT RANK() OVER (ORDER BY pk) FROM t` | 排序键唯一（无并列）、同分区子句 | 窗口函数优化 bug（窗口算子错误折叠/重排） | AGGREGATE 扩展 / query-optimization §3 |
| **MR17** | 分布式等价（GaussDB 特有） | 同一 SQL 在**单节点**部署下执行 | 同一 SQL 在**多节点（CN+DN Stream 计划）**部署下执行 | 同快照、同隔离级、无 VOLATILE、分布式 Stream 不改变结果 | 分布式 Stream 计划 bug：CN/DN 数据重分布错误、Join 重分布键选错、聚合两阶段结果不一致 | `domains/distributed.md` / query-optimization §3 |
| **MR18** | Oracle 兼容等价（GaussDB 特有） | 同一 SQL 在 **A 模式（Oracle 兼容）** 下执行 | 同一 SQL 在 **PG 模式** 下执行 | 语义对齐后结果一致（空串=NULL、DATE 精度、函数语义对齐） | Oracle 兼容 bug：空串当 NULL 未对齐、DATE 精度丢失、函数语义偏差 | `domains/oracle-compat.md` |

## §3 等价前提（必须满足否则假阳性）

以下前提任一不满足，MR 违反不构成 bug，应视为测试噪声：

1. **同快照、同隔离级、同 locale**——多次查询须在同一数据快照、同一隔离级别、同一 locale 下求值
   （见 `factors/mvcc-snapshot.md`、`factors/locale-encoding.md`）。跨快照/跨隔离级差异非 bug。
2. **无 VOLATILE 函数**——`random()`、`nextval()`、`now()`（事务中可变）等多求值不等价，禁止入 MR。
   STABLE 在同查询内可视为等价；IMMUTABLE 始终等价。
3. **无并发写**——或隔离级别保证可重复读（GaussDB REPEATABLE READ / SERIALIZABLE；
   注意 GaussDB 无 SSI，SERIALIZABLE 语义与 PG 不同，见 `domains/mvcc-concurrency.md`）。
   READ COMMITTED 下并发写可能破坏 MR3/MR9。
4. **表达式真正等价**——MR6 的变形须是代数恒等（`a+b`≡`b+a` 可，`a-b`≢`b-a` 不可）。
   非 bug 伪装的不等价（如用户 SQL 本身有误）不应入 MR。
5. **结果集比较方式**——无序集用 `EXCEPT` 双向为空；有序集须保序；
6. **CTE 无副作用**（MR15 专属前提）——CTE 体须为非数据修改语句（非 `INSERT/UPDATE/DELETE`）、
   非递归（`RECURSIVE`），否则 MATERIALIZED 与 NOT MATERIALIZED 的求值次数/语义可能合法分歧。
7. **分布式计划不影响结果**（MR17 专属前提）——Qs/Qd 唯一差异是分布式 Stream 计划的有无；
   若 SQL 本身含节点亲和语义（如 `EXECUTE ON NODE`、节点本地函数），或数据分布键使 Stream
   重分布合法改变结果顺序，则须先消除顺序/聚合并归一化后再比较，否则违反归噪声而非 bug。
   （见 `domains/distributed.md`、`factors/distribute-strategy.md`）
8. **Oracle 兼容模式一致**（MR18 专属前提）——Qs/Qd 仅在数据库兼容模式上不同；
   已知合法差异（A 模式空串当 NULL、DATE 不带时间、Oracle 函数语义）须在比较前显式对齐：
   - 空串：A 模式 `''` 视为 NULL，比较前将 PG 模式 `''` 归一化为 NULL；
   - DATE 精度：A 模式 DATE 无时分秒，比较前截断 PG 模式 timestamp 到日期；
   - 函数语义：使用两种模式均支持的等价函数集，禁用仅一方支持的扩展。
   未对齐的合法差异不构成 bug（见 `domains/oracle-compat.md`、`factors/oracle-compat-level.md`）。

满足前提后的 MR 违反即真 bug，归 **B 关注点**。

## §4 违反→bug 映射

| MR | 违反指向的 bug 类 |
|----|------------------|
| MR1/MR2 | 谓词三分拆漏行/多行 → 优化器 WHERE/HAVING 求值 bug、三值逻辑错误 |
| MR3 | 优化路径与逐行路径不等价 → 优化器错误剪枝、索引误用、谓词下推错误 |
| MR4 | 部分索引覆盖不全 → PQS 假阳性/假阴性、谓词蕴含分析错误 |
| MR5 | 约束未触发或误触发 → CHECK/NOT NULL/UNIQUE 实现错误、触发器缺失 |
| MR6 | 等价表达式结果不同 → 表达式求值 bug、类型提升/精度丢失 |
| MR7 | DML 变形行变化不等价 → UPDATE 谓词求值、触发器/规则错误 |
| MR8/MR9/MR10 | DISTINCT/GROUP BY/聚合不等价 → 去重、分组、空集语义 bug |
| MR11/MR12 | JOIN 重排/子查询拉平不等价 → JOIN 顺序敏感、子查询优化错误 |
| MR13 | UNION 交换不等价 → 集合操作实现 bug |
| MR14 | NULL 语义破坏 → NULL 判定、三值逻辑 bug |
| MR15 | CTE MATERIALIZED 与 NOT MATERIALIZED 结果不一致 → 优化器 CTE 物化决策错误、内联变换 bug |
| MR16 | ROW_NUMBER 与 RANK（唯一排序键下）结果不一致 → 窗口算子错误折叠/重排、并列处理 bug |
| **MR17** | 单节点与多节点结果不一致 → 分布式 Stream 计划 bug：CN/DN 数据重分布错误、Join 重分布键选错、两阶段聚合（Partial/Final）结果不一致、广播/重分布选择错误 |
| **MR18** | A 模式与 PG 模式语义对齐后仍不一致 → Oracle 兼容 bug：空串=NULL 未对齐、DATE 精度丢失、Oracle 函数语义偏差、隐式类型转换规则分歧 |

通用规则：MR 违反 → **优化器或逻辑 bug**（非数据 bug、非环境 bug）。
若 §3 前提不满足，违反归测试噪声而非 bug。

## §5 与 sqlstate-expectation 的关系

| 维度 | metamorphic-relations | sqlstate-expectation |
|------|----------------------|----------------------|
| 关注点 | "应等价却不等价" | "应报错是否报对" |
| 归类 | B 关注点（假阳性源） | A 容忍 / B 关注 / C 工具层 |
| 触发 | 结果集差异 | SQLSTATE 错误码 |
| 适用 oracle | NoREC / PQS / TLP / EET / CERT | 所有 oracle 的错误处理路径 |
| 互补 | 测逻辑/优化器正确性 | 测错误处理容忍范围 |

两者覆盖 sqlancer 的两类假阳性：metamorphic 抓"逻辑不等价"假阴性，sqlstate 抓"误报错"假阳性。
新域等价类应同时标注两者的归类。

## §6 GaussDB 特有 MR 说明

- **MR17 分布式等价**：GaussDB 分布式架构下，CN（Coordinator）将 SQL 编译为含 Stream 算子的
  计划下发 DN（Datanode）执行；Stream 的 RemoteSubplan / Broadcast / Redistribute 不应改变
  结果语义，只改变执行位置。违反即分布式计划 bug。sqlancer 适配时需双部署（单节点 + 多节点）
  或同实例下发 `SET enable_stream_operator=off/on` 切换计划形态后比较。
- **MR18 Oracle 兼容等价**：GaussDB-A（Oracle 兼容模式）与 GaussDB PG 模式对同一 SQL 的语义
  存在已知差异（空串、DATE、函数）；在 `domains/oracle-compat.md` 显式对齐后仍不一致即兼容 bug。
  sqlancer 适配时需双库（testa / testpg）同结构 schema，同 SQL 双发比较。

MR17/MR18 违反均归 **B 关注点**，与 GaussDB 特有 SQLSTATE（分布式/Ustore/MASKING/Oracle 兼容）
在 `sqlstate-expectation.md` 的 B 类一一对应。

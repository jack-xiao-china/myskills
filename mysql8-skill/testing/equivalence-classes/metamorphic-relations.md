# 共用等价类：元变关系目录（metamorphic-relations）

> 跨域共用等价类分类。与 `sqlstate-expectation`（输出驱动）互补，本表按**行为等价**分组——
> "输入满足某关系则结果应等价"。这是 sqlancer NoREC/PQS/TLP/EET/CERT 的底层方法论：
> 不知正确结果也能测 bug，只校验"源查询 ∘ 衍生查询"应满足的等价关系。
>
> 本文件复用 pg183 MR1–MR16 并适配 MySQL 8.4（sqlancer MySQL oracle 与 PG 同构），
> 新增 MR17（storage-engine 等价/不等价检测点）与 MR18（charset/collation 等价）两项 MySQL 特有 MR。

## §1 什么是元变关系 EC

元变测试（metamorphic testing）的核心：定义**元变关系**（MR）——源查询 Qs 与衍生查询 Qd 的
结果应满足的等价关系 `R(Qs, Qd)`。即使无法知道正确结果，只要 `R` 被破坏即判 bug。

与 `sqlstate-expectation` 的分工：
- **sqlstate-expectation**（输出驱动）：判定"应报错是否报对"——MySQL SQLSTATE / 错误码归类 A/B/C。
- **metamorphic-relations**（行为等价驱动）：判定"应等价却不等价"——结果集差异即假阴性/逻辑 bug。

本表归 **B 关注点**（不等价 = 假阳性源），与 sqlstate 的 A 容忍互补。

## §2 元变关系目录

| MR ID | 关系 | 源查询 Qs | 衍生查询 Qd | 等价条件 | 违反→bug 类型 | 关联 oracle |
|-------|------|----------|------------|---------|--------------|------------|
| **MR1** | 谓词三分拆 | `SELECT ... WHERE P` | `SELECT ... WHERE P AND x` ∪ `SELECT ... WHERE P AND NOT x` ∩ `SELECT ... WHERE P AND (x OR NOT x)` | 三分拆并集 ≡ 原查询；`x OR NOT x` 应为恒真 | 优化器漏行/多行、三值逻辑错误 | TLP（WHERE） |
| **MR2** | HAVING 三分拆 | `SELECT a, agg() FROM t GROUP BY a HAVING P` | 同上但 HAVING 谓词三分拆 | HAVING 三分拆并集 ≡ 原 HAVING | 聚合后谓词求值错误 | TLP-HAVING |
| **MR3** | 优化/非优化等价 | `SELECT a FROM t WHERE p`（优化路径） | `SELECT a FROM (SELECT a, p IS TRUE AS flag FROM t) tmp WHERE flag`（强制逐行） | 结果集相同 | 优化器错误剪枝/索引误用 | NoREC |
| **MR4** | 部分索引覆盖 | `SELECT ... WHERE pred AND q`（invisible 索引 `WHERE pred`） | `SELECT ... WHERE q`（当表全被索引覆盖时） | 结果集相同 | 部分索引漏覆盖、谓词蕴含错误 | PQS（MySQL invisible index 适配） |
| **MR5** | 约束等价 | `INSERT ... VALUES(v)` 满足约束 | 同 INSERT 应通过；违反约束应失败 | 满足↔通过，违反↔失败 | 约束未触发/误触发、CHECK 逻辑错误 | CERT |
| **MR6** | 表达式等价变形 | `expr1`（如 `a+b`） | `expr2`（如 `b+a`、`x*1`、`x+0`、MySQL 函数变形 `LOWER(s)`≡`LCASE(s)`） | 结果相同（代数恒等） | 表达式求值 bug、类型提升错误 | EET |
| **MR7** | DML 等价变形 | `INSERT ... ON DUPLICATE KEY UPDATE c=expr` 的行变化 | 同表达式的 `REPLACE` / `INSERT IGNORE` 变形（当无外键引用时） | 受影响行集与最终状态等价 | ON DUPLICATE KEY UPDATE 求值、触发器错误 | EET（MySQL 特有，替代 PG ON CONFLICT） |
| **MR8** | DISTINCT 等价 | `SELECT DISTINCT a` | `SELECT a GROUP BY a` | 结果集相同 | 去重逻辑错误、GROUP BY 实现 bug | DISTINCT oracle |
| **MR9** | AGGREGATE 等价 | `SELECT count(*) FROM t WHERE p` | `SELECT sum(c) FROM (SELECT 1 AS c FROM t WHERE p) x` | 结果相同 | 聚合实现错误、空集语义 | AGGREGATE |
| **MR10** | GROUP_BY 等价 | `SELECT a, agg(b) FROM t GROUP BY a` | 逐 a 值 `WHERE a=v` 过滤后聚合 | 逐组结果相同 | 分组边界、NULL 组处理错误 | GROUP_BY |
| **MR11** | JOIN 重排 | `t1 JOIN t2 ON p`（INNER） | `t2 JOIN t1 ON p` | 列集相同（顺序无关） | JOIN 顺序敏感 bug、嵌套循环/hash join 错误 | JIR（MySQL hash join 8.0.18+） |
| **MR12** | 子查询拉平 | `SELECT ... WHERE x IN (SELECT y FROM t2)` | `SELECT ... WHERE EXISTS(SELECT 1 FROM t2 WHERE t2.y=x)` | 结果集相同 | 子查询优化错误、semi-join 实现 bug | NoREC / query-optimization（MySQL semijoin） |
| **MR13** | UNION 交换 | `Q1 UNION Q2` | `Q2 UNION Q1` | 结果集相同（UNION ALL 行数不变） | 集合操作实现错误、顺序敏感 | 集合操作 oracle（MySQL 8.0+ UNION/INTERSECT/EXCEPT） |
| **MR14** | NULL 语义 | `WHERE x IS NULL` ∪ `WHERE x IS NOT NULL` | 全表；`WHERE x <=> NULL` ≡ `WHERE x IS NULL` | 并集 ≡ 全表；`<=>` 与 `IS NULL` 等价 | NULL 判定错误、三值逻辑 bug、`<=>` 实现错误 | CODDTEST（MySQL `<=>` NULL 安全等值适配） |
| **MR15** | CTE 内联/物化等价 | `WITH cte AS (Q) SELECT * FROM cte`（优化器内联） | 直接子查询 `SELECT * FROM (Q) sub` | Q 无副作用、非递归、无 NOT DETERMINISTIC 函数、同快照 | 优化器变换 bug（CTE 物化决策错误致结果差异） | NoREC / query-optimization（MySQL 8.0+ WITH，无 MATERIALIZED 关键字，靠 hint/no_merge 对比） |
| **MR16** | 窗口函数等价 | `SELECT ROW_NUMBER() OVER (ORDER BY pk) FROM t` | `SELECT RANK() OVER (ORDER BY pk) FROM t` | 排序键唯一（无并列）、同分区子句 | 窗口函数优化 bug（窗口算子错误折叠/重排） | AGGREGATE 扩展 / query-optimization（MySQL 8.0+ 窗口函数） |
| **MR17** | storage-engine 等价/不等价检测点 | 同 SQL 在 InnoDB 上执行 | 同 SQL 在 MyISAM 上执行 | **非等价**——事务/外键/崩溃恢复语义不同，差异为预期；仅在"应一致"维度（如纯查询结果、无事务上下文）比对 | 存储引擎行为差异越界（应一致却不一致）→ 存储引擎 bug | MySQL 特有 |
| **MR18** | charset/collation 等价 | `SELECT ... ORDER BY s`（collation C1） | `SELECT ... ORDER BY s`（collation C2） | 同一 charset 下不同 collation 的排序/去重差异应可解释 | 不可解释的排序/去重差异 → charset/collation 实现 bug | MySQL 特有 |

## §3 等价前提（必须满足否则假阳性）

以下前提任一不满足，MR 违反不构成 bug，应视为测试噪声：

1. **同快照、同隔离级、同 charset、同 SQL_MODE**——多次查询须在同一数据快照、同一隔离级别、
   同一 `character_set_connection`/`collation_connection`、同一 `sql_mode` 下求值
   （见 `factors/isolation-level.md`、`factors/charset-collation.md`）。跨快照/跨隔离级/跨 charset 差异非 bug。
2. **无 NOT DETERMINISTIC 函数**——`RAND()`、`UUID()`、`NOW()`（语句级可变）、`CONNECTION_ID()`、
   `ROW_COUNT()` 等多求值不等价，禁止入 MR。MySQL 标注 `DETERMINISTIC` 的存储函数可入；
   `SYSDATE()` 须设 `sql_mode=NO_BACKSLASH_ESCAPES` 外禁用（语句级即变）。
3. **无并发写**——或隔离级别保证可重复读（InnoDB REPEATABLE READ / SERIALIZABLE）。
   READ COMMITTED（MySQL 默认 RR，但 READ COMMITTED 下并发写可能破坏 MR3/MR9）。
4. **binlog_format 不影响查询结果**——`STATEMENT`/`ROW`/`MIXED` 仅影响复制，不影响查询返回值；
   若发现 binlog_format 变更导致结果差异，属 bug 而非前提破坏。
5. **表达式真正等价**——MR6 的变形须是代数恒等（`a+b`≡`b+a` 可，`a-b`≢`b-a` 不可）；
   MySQL 函数变形须确认同语义（`LOWER`≡`LCASE`、`LENGTH`≢`CHAR_LENGTH`）。
   非 bug 伪装的不等价（如用户 SQL 本身有误、`ONLY_FULL_GROUP_BY` 启用导致合法拒绝）
   不应入 MR。
6. **结果集比较方式**——无序集用 `EXCEPT` 双向为空（MySQL 8.0+ 支持 EXCEPT）；
   有序集须保序。
7. **CTE 无副作用**（MR15 专属前提）——CTE 体须为非数据修改语句（非 `INSERT/UPDATE/DELETE`）、
   非递归（`WITH RECURSIVE`），否则内联与物化的求值次数/语义可能合法分歧。
8. **storage-engine 维度可控**（MR17 专属前提）——比对 InnoDB vs MyISAM 时须保证
   表结构一致、无外键依赖（MyISAM 不支持外键）、无事务上下文（MyISAM 无事务）；
   仅在"纯 SELECT 结果应一致"维度判 bug，事务/崩溃恢复差异为预期不等价。
9. **collation 同 charset 同源**（MR18 专属前提）——比对须在同一 `character_set_connection` 下
   切换 collation（如 `utf8mb4_general_ci` vs `utf8mb4_0900_ai_ci`），
   跨 charset（如 `latin1` vs `utf8mb4`）的转换差异非 bug。

满足前提后的 MR 违反即真 bug，归 **B 关注点**。

## §4 违反→bug 映射

| MR | 违反指向的 bug 类 |
|----|------------------|
| MR1/MR2 | 谓词三分拆漏行/多行 → 优化器 WHERE/HAVING 求值 bug、三值逻辑错误 |
| MR3 | 优化路径与逐行路径不等价 → 优化器错误剪枝、索引误用、谓词下推错误 |
| MR4 | 部分索引/invisible 索引覆盖不全 → PQS 假阳性/假阴性、谓词蕴含分析错误 |
| MR5 | 约束未触发或误触发 → CHECK/NOT NULL/UNIQUE 实现错误、触发器缺失 |
| MR6 | 等价表达式结果不同 → 表达式求值 bug、类型提升/精度丢失 |
| MR7 | ON DUPLICATE KEY UPDATE 变形行变化不等价 → 触发器/复制错误、唯一键判定 bug |
| MR8/MR9/MR10 | DISTINCT/GROUP BY/聚合不等价 → 去重、分组、空集语义 bug |
| MR11/MR12 | JOIN 重排/子查询拉平不等价 → JOIN 顺序敏感、hash join、semi-join 优化错误 |
| MR13 | UNION 交换不等价 → 集合操作实现 bug（INTERSECT/EXCEPT 优先级） |
| MR14 | NULL 语义破坏 → NULL 判定、三值逻辑、`<=>` 实现 bug |
| MR15 | CTE 内联与子查询结果不一致 → 优化器 CTE 物化决策错误、内联变换 bug |
| MR16 | ROW_NUMBER 与 RANK（唯一排序键下）结果不一致 → 窗口算子错误折叠/重排、并列处理 bug |
| MR17 | storage-engine 差异越界（应一致却不一致） → **存储引擎 bug**（InnoDB/MyISAM 查询路径不一致） |
| MR18 | collation 差异不可解释 → **charset/collation 实现 bug**（排序/去重/比较算子错误） |

通用规则：MR1–MR16 违反 → **优化器或逻辑 bug**（非数据 bug、非环境 bug）；
MR17 违反 → **存储引擎 bug**；MR18 违反 → **charset/collation bug**。
若 §3 前提不满足，违反归测试噪声而非 bug。

## §5 与 sqlstate-expectation 的关系

| 维度 | metamorphic-relations | sqlstate-expectation |
|------|----------------------|----------------------|
| 关注点 | "应等价却不等价" | "应报错是否报对" |
| 归类 | B 关注点（假阳性源） | A 容忍 / B 关注 / C 工具层 |
| 触发 | 结果集差异 | MySQL SQLSTATE / 错误码 |
| 适用 oracle | NoREC / PQS / TLP / EET / CERT | 所有 oracle 的错误处理路径 |
| 互补 | 测逻辑/优化器正确性 | 测错误处理容忍范围 |
| MySQL 特有 | MR17 测存储引擎一致性、MR18 测 charset 一致性 | MySQL 错误码归类（ER_*) |

两者覆盖 sqlancer 的两类假阳性：metamorphic 抓"逻辑不等价"假阴性，sqlstate 抓"误报错"假阳性。
MySQL 域因 storage-engine 与 charset 两维额外风险，新增 MR17/MR18 补齐。
新域等价类应同时标注两者的归类。

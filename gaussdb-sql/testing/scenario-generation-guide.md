# 测试场景生成指南：语法因子 × 语义因子 × 等价类

> 目标：调用本 skill 时，**保证 GaussDB 语法/语义正确**的同时，
> 用**因子 × 等价类组合**最大化测试**广度**（覆盖面）与**深度**（边界/错误类）。
>
> 本指南是 `references/`（语法层：`ddl-syntax.md`/`dml-syntax.md`/`functions.md`/
> `stored-procedures.md`/`data-types.md`）与 `testing/`（测试层）的桥接。
>
> **适配说明**：GaussDB-A 为 PG 派生（openGauss）+ Oracle 扩展 + 分布式，本指南直接适配
> pg183 playbook 的 8 节结构，端到端示例改为 GaussDB 场景，危险组合叠加 GaussDB 特有项。

---

## 1. 三层模型与各自职责

| 层 | 载体 | 回答的问题 | 保证 |
|----|------|-----------|------|
| **L0 语法层** | `references/*.md`（命令 synopsis/约束/边界/禁止组合） | "这条 SQL 写得合法吗？" | **语法正确** |
| **L1 语义层** | `domains/*.md`（特性语义/期望行为） | "这输入触发什么行为/SQLSTATE？" | **语义正确** |
| **L2 因子层** | `factors/*.md`（跨域因子，pg183 21 + GaussDB 3） | "这个维度有哪些取值，跨哪些域？" | **复用一致** |
| **L3 等价类层** | `domains/*/§3` + `equivalence-classes/*`（含 MR1–MR18） | "每个取值域分成哪几类，代表值+期望是什么？" | **深度覆盖** |

**调用顺序**：先 L0 保证写得对 → 再 L2 选因子 → 再 L3 选等价类 → 用 L1 校验期望。

---

## 2. 语法因子 vs 语义因子 vs 等价类（对比）

这三者常被混淆，澄清如下：

| 维度 | 语法因子（L0） | 语义因子（L2） | 等价类（L3） |
|------|--------------|--------------|------------|
| **本质** | 命令参数/子句的可枚举写法 | 影响行为的输入维度 | 输入域的行为等价子集 |
| **来源** | synopsis 的产生式 | domains 的"测试因子"表 | domains 的"等价类与期望行为"表 |
| **粒度** | 单条命令内 | 跨命令/跨域 | 单因子内 |
| **问** | "能写 WITH DISTRIBUTE BY HASH(id) 吗" | "分布策略这个维度有哪些值" | "HASH 分布触发什么行为" |
| **保证** | 合法性（不报语法错） | 覆盖维度完整性 | 行为可预期性 |
| **例子（CREATE TABLE）** | `DISTRIBUTE BY { HASH \| ROUNDROBIN \| REPLICATION }` | "分布策略"因子（见 `factors/distribute-strategy.md`） | HASH=按列哈希分布；REPLICATION=全副本（见 `distributed.md` §3） |

**关系**：语法因子是"写法枚举"，语义因子是"行为维度"，等价类是"每个枚举值的期望"。
**一个语法因子通常对应一个语义因子**（如 synopsis 的 DISTRIBUTE BY 枚举 ↔ distributed 的"分布策略"因子），
但语义因子可能跨多条命令（如"存储引擎"因子在 CREATE TABLE / CREATE INDEX / ALTER TABLE 都出现）。

---

## 3. 组合方法论

### 3.1 广度策略：跨因子 pairwise（正交）

**广度** = 在有限用例数下覆盖更多因子组合。用 **pairwise（两两组合覆盖）** 而非全交叉
（全交叉 n 因子各 k 值 → kⁿ 爆炸；pairwise 只保证任两因子所有取值组合至少出现一次，用例数 ≈ k·n）。

步骤：
1. 从目标特性的 `domains/` §2 选**因子集**（含 L2 共用因子指针）。
2. 每因子取其等价类**代表值**（L3），不是全取值。
3. 用 pairwise 工具（如 AllPairs/正交表）生成组合矩阵。
4. **强制保留危险组合**（见 §3.3），即使 pairwise 未选中也要单列。

### 3.2 深度策略：每因子全等价类（含边界/错误类）

**深度** = 每个因子不只测一个代表值，而是覆盖其**全部等价类**，尤其：
- **边界类**（§4 边界值表）：分布键基数、Ustore 回滚段上限、Oracle NUMBER 精度上限。
- **错误类**（期望 SQLSTATE）：分布式路由失败、RLS default-deny 42501、Oracle 兼容函数差异。
- **特殊值类**：NaN/Infinity/NULL/空串/DUAL 单行。

每个因子的等价类应至少含：1 个正常类 + 1 个边界类 + 1 个错误类 + 1 个特殊值类（如适用）。

### 3.3 危险组合清单（必测，pairwise 之外强制覆盖）

危险组合 = 历史假阳性源或语义微妙点，从各域 §5"组合覆盖建议"汇总（PG 通用复用 + GaussDB 特有新增）：

| 危险组合 | 因子组合 | 期望 | 来源 |
|---------|---------|------|------|
| *—— PG 通用复用 ——* | | | |
| FORCE RLS + 0 policy + owner | privilege-role × rls 状态 × 策略数 | **42501 default-deny** | `rls.md` §3.1（v2.7.9 根因，GaussDB RLS 与 PG 同构）|
| 仅 restrictive 无 permissive | 策略类型组合 | default-deny | `rls.md` §3.2 |
| 表达式索引 + 非 IMMUTABLE | function-volatility × indexing | 报错 42P16 | `indexing.md` §3.2 |
| hash 索引 + 范围查询 | access-method × 查询形态 | 不走索引 | `indexing.md` §3.1 |
| UNIQUE 约束缺分区键列 | partitioning × 约束 | 报错 42P17 | `partitioning.md` §3.2 |
| 分区无匹配无 DEFAULT | partitioning × 路由 | 报错 23514 | `partitioning.md` §3.1 |
| SSI 并发写依赖 | isolation-level × 冲突 | abort 40001 | `mvcc.md` §3.1 |
| IMMUTABLE 误标 | function-volatility 误标 | 索引结果错误（高危）| `functions.md` §3.1 EC5 |
| *—— GaussDB 特有 ——* | | | |
| **分布式 REDISTRIBUTE × 跨节点 JOIN** | distribute-strategy × join-shape × data-distribution | 跨节点 JOIN 触发重分布，结果一致但性能退化；MR17 等价前提 | `distributed.md` §3.1（**B 类候选**）|
| **Ustore × btree 索引** | storage-engine × access-method | Ustore ubtree 与 Astore btree 可见性/回滚差异 | `storage-engine.md` §3.1（**B 类**）|
| **Ustore × 崩溃恢复** | storage-engine × crash-recovery | Ustore 原地更新 + undo 链回滚 vs Astore MVCC 回滚 | `storage-engine.md` §3.2（**B 类**）|
| **Oracle 兼容函数差异**（同名函数语义不同） | oracle-compat-level × function-volatility | GaussDB-A Oracle 模式 `NVL/DECODE/TO_DATE` vs PG `COALESCE/CASE/to_date` 结果差异 | `oracle-compat.md` §3.1（**MR18 等价前提，B 类**）|
| **DUAL 表 × 多行误用** | oracle-compat-level × statement-complexity | DUAL 仅单行，误用为多行源报错或结果偏差 | `oracle-compat.md` §3.2 |
| **PL/SQL PACKAGE 状态失效** | oracle-compat-level × schema-evolution | 依赖对象变更后 PACKAGE 体失效，重编译触发 | `oracle-compat.md` §3.3 |
| **MASKING POLICY × RLS 叠加** | masking × rls × privilege-role | 脱敏与行级安全同时生效，结果集双重过滤 | `masking.md` §3.1（**B 类**）|
| **AUDIT POLICY × 权限边界** | audit-policy × privilege-role | 审计策略未覆盖某操作，审计遗漏 | `audit-policy.md` §3.1 |
| **HASH 分布 × 分布键 NULL** | distribute-strategy × null-handling | 分布键含 NULL 行路由不确定 | `distributed.md` §3.2 |

---

## 4. 正确性保证机制（调用 skill 时的护栏）

生成每条用例 SQL 时，按此清单校验，**保证语法/语义正确**：

### 4.1 语法正确（L0 护栏）

1. **synopsis 对齐**：SQL 结构符合 `references/` 对应命令（`ddl-syntax.md`/`dml-syntax.md`/
   `functions.md`/`stored-procedures.md`/`data-types.md`）的 synopsis 产生式。
2. **禁止组合回避**：不触犯 `references/` 的"Forbidden Combinations"节。
3. **边界不越**：标识符长度、数值范围、Oracle NUMBER(p,s) 精度、分布键列数限制等。
4. **依赖完整**：被引用对象（表/列/类型/函数/PACKAGE/SEQUENCE/SYNONYM）已先建。
5. **Oracle 兼容语法门控**：GaussDB-A Oracle 模式专属语法（DUAL/PL/SQL PACKAGE/Oracle 函数）
   仅在 `oracle-compat-level` 因子取 Oracle 模式时使用，不与纯 PG 语法混用。

### 4.2 语义正确（L1 护栏）

1. **期望对齐**：用例的预期结果/SQLSTATE 必须能在 `domains/` §3 等价类表查到。
2. **归类判定**：期望 SQLSTATE 按 `equivalence-classes/sqlstate-expectation.md` 归 A/B/C。
   - A 容忍 → 可作"预期失败"用例。
   - B 关注点 → 须配生成器约束（不能光靠容忍，如 RLS 42501、Ustore × btree 差异、分布式重分布）。
   - C 工具层 → 不计 oracle 失败。
3. **等价前提**：等价变形类用例（NoREC/EET/TLP）须满足等价前提（同快照、同隔离级、同 locale），
   见 `mvcc-concurrency.md`；**MR17 分布式等价**须同分布键、同节点拓扑；
   **MR18 Oracle 兼容等价**须确认 Oracle 函数与 PG 同名函数语义一致（否则归 B）。

### 4.3 一致性护栏（L2）

1. 跨命令引用同一共用因子时，取值须与 `factors/` 定义一致
   （如多处用"存储引擎"，值域统一为 Astore/Ustore/盘古；
   "分布策略"统一为 HASH/ROUNDROBIN/REPLICATION/NODES）。
2. 同一 SQLSTATE 在不同域归类不同时，按 `sqlstate-expectation.md` §判定规则上下文判定
   （如 42501 在 rls 域归 B，无 RLS 上下文可归 A）。
3. **GaussDB vs PG 语义一致性**：oracle-compat 域的 Oracle 派生函数行为须与 `oracle-compat.md`
   §3 标注的语义对齐，不得用 PG 语义臆测 Oracle 模式结果（MR18 等价前提）。

---

## 5. 端到端示例：CREATE TABLE WITH DISTRIBUTE BY + RLS POLICY（GaussDB 分布式 × 行级安全）

**目标**：构造 GaussDB 分布式表 + RLS 策略组合测试，覆盖分布策略 × 权限角色 × RLS 状态，
验证 MR17 分布式等价（单节点 vs 多节点结果一致）与 RLS default-deny 假阳性根因（v2.7.9 同构）。

### Step 1 — L0 语法因子（from `ddl-syntax.md` synopsis + RLS 子句）
```
CREATE TABLE [ IF NOT EXISTS ] table_name ( column_def [, ...] )
  [ WITH ( storage_parameter = value [, ...] ) ]
  [ DISTRIBUTE BY { HASH ( column [, ...] ) | ROUNDROBIN | REPLICATION } ]
  [ TO { NODE ( node_name [, ...] ) | GROUP ( group_name ) } ]

CREATE [ OR REPLACE ] POLICY name ON table_name
  [ AS { PERMISSIVE | RESTRICTIVE } ]
  [ FOR { ALL | SELECT | INSERT | UPDATE | DELETE } ]
  [ TO { role_name | PUBLIC } [, ...] ]
  [ USING ( expression ) ] [ WITH CHECK ( expression ) ]

ALTER TABLE table_name { ENABLE ROW LEVEL SECURITY | FORCE ROW LEVEL SECURITY | NO FORCE ROW LEVEL SECURITY }
```
语法因子：DISTRIBUTE BY 类型 / TO NODE|GROUP / 存储参数 / POLICY 名 / AS 类型 / FOR 命令 / TO 角色 / USING / WITH CHECK / ALTER TABLE ENABLE|FORCE|NO FORCE。

### Step 2 — L2 语义因子（from `distributed.md` §2 + `rls.md` §2 + 共用因子指针）
- distribute-strategy（GaussDB 特有）：HASH / ROUNDROBIN / REPLICATION / NODES
- privilege-role（共用）：superuser / BYPASSRLS / table-owner / 普通角色
- rls 状态：DISABLE / ENABLE / FORCE
- 策略数：0 / 1 / 多
- 策略类型：permissive / restrictive
- storage-engine（GaussDB 特有）：Astore / Ustore（联动分布表存储参数）

### Step 3 — L3 等价类（from `distributed.md` §3 + `rls.md` §3.1/§3.2 + MR17）
| 因子组合 | 等价类 | 代表 | 期望 SQLSTATE | 归类 |
|---------|--------|------|--------------|------|
| distribute-strategy × 节点拓扑 | EC1 HASH 单节点 vs 多节点 | `DISTRIBUTE BY HASH(id)` 单节点 vs 3 节点 | 结果一致（MR17）| A |
| distribute-strategy | EC2 REPLICATION | `DISTRIBUTE BY REPLICATION` 全副本 | 各节点全量 | A |
| privilege-role × rls状态 × 策略数 | EC3 FORCE+0policy+owner | owner 表 FORCE RLS 无 policy | 42501 default-deny | **B**（v2.7.9 根因）|
| 策略类型组合 | EC3 仅 restrictive | 只有 restrictive 无 permissive | 42501 default-deny | B |
| distribute-strategy × null-handling | EC4 分布键 NULL | HASH 分布键含 NULL 行 | 路由不确定 | **B** |

### Step 4 — 广度：pairwise 矩阵（distribute-strategy × privilege-role × rls状态 × storage-engine）
取每因子代表值，pairwise 生成 ~12 组合。**强制保留危险组合**（§3.3）：
- HASH × owner × FORCE × 0 policy → 42501（v2.7.9 根因，必测反例）
- REPLICATION × 普通角色 × ENABLE × 仅 restrictive → default-deny
- HASH × superuser × FORCE × 0 policy → 成功（对照，superuser 绕过 RLS）
- Ustore × HASH × 跨节点 JOIN → 重分布触发（MR17 等价前提，B 类候选）

### Step 5 — 深度：distribute-strategy 全等价类
对"分布策略"因子单独走全 EC：EC1 HASH / EC2 REPLICATION / EC3 ROUNDROBIN / EC4 分布键 NULL（B 类）。
重点测 EC4 分布键 NULL：验证生成器侧约束分布键 NOT NULL，不进容忍集。

### Step 6 — 护栏校验
- 语法：CREATE TABLE synopsis 对齐 ✓；DISTRIBUTE BY 子句合法 ✓；RLS 子句与 PG 同构 ✓。
- 语义：42501 default-deny 在 `rls.md` §3.1 可查 ✓；**归 B 类**（关注点，非容忍集）✓。
- 生成器约束：42501 + 分布键 NULL 归 B → sqlancer 生成器侧禁用 FORCE RLS 与分布键 NULL，
  不进 `COMMON_EXPECTED_SQLSTATES` 容忍集 ✓。
- MR17 等价前提：单节点 vs 多节点须同分布键、同数据、同快照 ✓。
- 一致：distribute-strategy / storage-engine 值域与 `factors/` 一致 ✓。

**版本门控**：GaussDB 分布式版本变更见 `version-delta/gaussdb-changelog.md`；RLS 与 PG 同构，回归点同 pg183 v2.7.9。

→ 产出：覆盖 GaussDB 分布式 × RLS 假阳性根因 + 广度（4 因子 pairwise）+ 深度（distribute-strategy 全 EC 含 NULL B 类）+ MR17 等价校验。

### 5.1 端到端示例：Oracle 兼容 PL/SQL 存储过程（GaussDB-A Oracle 模式，MR18 等价）

**目标**：构造 GaussDB-A Oracle 兼容 PL/SQL 存储过程测试，验证 MR18 Oracle 兼容等价
（Oracle 语义 `NVL/DECODE` vs PG 语义 `COALESCE/CASE` 结果一致），并覆盖 PACKAGE 状态失效危险组合。

### Step 1 — L0 语法因子（from `stored-procedures.md` + `functions.md` synopsis）
```
CREATE [ OR REPLACE ] PROCEDURE proc_name [ ( argmode argname argtype [, ...] ) ]
  { IS | AS }  -- Oracle 兼容：IS/AS 替代 PG 的 AS $$
  DECLARE_section
  BEGIN
    executable_statements
  END [ proc_name ];

CREATE [ OR REPLACE ] PACKAGE package_name [ AUTHID { DEFINER | CURRENT_USER } ]
  { IS | AS } package_spec END [ package_name ];
CREATE [ OR REPLACE ] PACKAGE BODY package_name { IS | AS } package_body END [ package_name ];
```
语法因子：IS/AS / 参数模式(IN/OUT/INOUT) / PACKAGE spec vs body / AUTHID / Oracle 函数(NVL/DECODE/TO_DATE)。

### Step 2 — L2 语义因子（from `oracle-compat.md` §2 + 共用因子指针）
- oracle-compat-level（GaussDB 特有）：纯 PG 模式 / Oracle 兼容模式 / 混合
- function-volatility（共用）：IMMUTABLE / STABLE / VOLATILE
- statement-complexity（共用）：单语句 / 复合 / 含子查询
- schema-evolution（共用）：依赖对象未变 / 变更后失效 / 重编译
- null-handling（共用）：NVL vs COALESCE 语义差异

### Step 3 — L3 等价类与变形关系（from `oracle-compat.md` §3 + MR18）
| 因子 | 等价类/变形关系 | 代表 | 期望 | 归类 |
|------|---------------|------|------|------|
| oracle-compat-level | EC1 Oracle 模式 NVL | `NVL(NULL, 0)` → 0 | 成功 | A |
| 变形关系 | **MR18 Oracle 兼容等价** | `NVL(c,0)` vs `COALESCE(c,0)` | 结果一致 | A |
| 变形关系 | MR18 Oracle 函数差异 | `TO_DATE('2024-01-01')` Oracle vs PG 语义 | 格式默认值差异 | **B**（等价前提不成立）|
| schema-evolution | EC3 PACKAGE 失效 | 依赖表 ALTER 后 PACKAGE 体失效 | 重编译触发 | **B** |
| null-handling | EC2 DECODE vs CASE | `DECODE(c, 1, 'a', 'b')` vs `CASE` | 结果一致（MR18）| A |

### Step 4 — 广度：pairwise 矩阵（oracle-compat-level × function-volatility × statement-complexity）
取每因子代表值，pairwise 生成 ~10 组合。**强制保留危险组合**（§3.3）：
- Oracle 模式 × TO_DATE × 含子查询 → MR18 等价前提不成立（B 类候选）
- 混合模式 × NVL × 单语句 → 成功（基线）
- Oracle 模式 × PACKAGE 失效 × schema-evolution → 重编译触发（B 类）

### Step 5 — 深度：oracle-compat-level 全等价类
对"oracle-compat-level"因子单独走全 EC：EC1 纯 PG / EC2 Oracle 兼容 / EC3 混合 / EC4 函数差异（B 类，必测）。
重点测 EC4 函数差异：同名函数 Oracle vs PG 语义不同（如 TO_DATE 默认格式），MR18 等价前提不成立，
生成器侧须约束等价变形不跨语义差异函数。

### Step 6 — 护栏校验
- 语法：PL/SQL synopsis 对齐 `stored-procedures.md` ✓；IS/AS 仅 Oracle 模式 ✓。
- 语义：MR18 等价变形须满足"Oracle 函数与 PG 同名函数语义一致"前提 ✓；
  TO_DATE 默认格式差异 → 归 B（非容忍集）✓。
- 归类：MR18 等价成立 → 归 A；Oracle 函数语义差异 → **归 B**（生成器侧约束）✓。
- 一致：oracle-compat-level 值域与 `factors/oracle-compat-level.md` 一致 ✓。

**版本门控**：GaussDB Oracle 兼容版本变更见 `version-delta/gaussdb-changelog.md`；回归点 = 验证 Oracle 函数行为与版本 changelog 标注一致。

→ 产出：覆盖 GaussDB-A Oracle 兼容域 + 广度（oracle-compat × volatility × complexity pairwise）+ 深度（oracle-compat-level 全 EC 含函数差异 B 类）+ MR18 等价校验 + PACKAGE 失效危险组合。

### 5.2 端到端示例：query-optimization 优化器变换（NoREC oracle，PG 同构 + 分布式 MR17）

**目标**：构造 GaussDB 优化器变换 + NoREC oracle 测试，验证优化开启/关闭下结果等价（MR3），
并展示分布式部署下 MR17 单节点 vs 多节点等价。

### Step 1 — L0 语法因子（from `dml-syntax.md` SELECT synopsis）
```
[ WITH [ RECURSIVE ] cte_name AS ( query ) [, ...] ]
SELECT [ ALL | DISTINCT ] select_list
  FROM from_item [ JOIN join_item ON join_condition ] ...
  [ WHERE predicate ] [ GROUP BY ... ] [ HAVING ... ]
```
语法因子：WITH/CTE / JOIN 类型 / ON 条件 / WHERE 谓词 / 自连接（同表别名多次引用）。

### Step 2 — L2 语义因子（from `query-optimization.md` §2 + 共用因子指针）
- 变换类型（共用）：self-join 消除 / 谓词下推 / CTE 内联
- join-shape（共用）：自连接 / 普通 JOIN / 跨节点 JOIN
- predicate-shape：等值 / 范围 / 含 NULL / 函数谓词
- function-volatility（共用）：IMMUTABLE / STABLE / VOLATILE
- distribute-strategy（GaussDB 特有）：HASH / REPLICATION（联动跨节点 JOIN 重分布）

### Step 3 — L3 等价类与变形关系（from `query-optimization.md` §3 + metamorphic-relations）
| 因子 | 等价类/变形关系 | 代表 | 期望 | 归类 |
|------|---------------|------|------|------|
| 变换类型 | EC5 self-join 消除 | `SELECT * FROM t a JOIN t b ON a.id=b.id` | 消除后结果一致 | A |
| 变形关系 | MR3 NoREC 优化/非优化等价 | 优化开启 vs 关闭 | 结果集一致 | A |
| 变形关系 | **MR17 分布式等价** | 单节点 vs 多节点部署 | 结果集一致 | A（须同分布键）|
| join-shape × distribute-strategy | EC9 跨节点 JOIN 重分布 | HASH 分布表跨节点 JOIN | 触发 REDISTRIBUTE，结果一致性能退化 | **B**（候选）|
| function-volatility | EC5 误标 | 实 VOLATILE 标 IMMUTABLE | 优化后结果错误 | **B**（高危）|

### Step 4 — 广度：pairwise 矩阵（变换类型 × join-shape × predicate-shape × distribute-strategy）
取每因子代表值，pairwise 生成 ~12 组合。**强制保留危险组合**（§3.3）：
- self-join 消除 + 自连接 + 等值谓词 → EC5 基线（成功）
- 谓词下推 + LEFT JOIN + 含 NULL 谓词 → EC9 危险（下推改变语义，B 类候选）
- 跨节点 JOIN + HASH 分布 + 等值谓词 → MR17 等价前提（须同分布键，B 类候选）

### Step 5 — 深度：function-volatility 全等价类
对"function-volatility"因子单独走全 EC：EC1 IMMUTABLE / EC2 STABLE / EC3 VOLATILE / EC5 误标（B 类，高危必测）。
重点测 EC5 误标：VOLATILE 函数被标 IMMUTABLE 时，self-join 消除可能产生不一致结果（违反 MR3 等价前提）。

### Step 6 — 护栏校验
- 语法：SELECT synopsis 对齐 `dml-syntax.md` ✓；自连接用别名区分 ✓；CTE 子句合法 ✓。
- 语义：等价变形须满足 MR 等价前提（同快照、同隔离级、无 VOLATILE 函数参与）✓，见 `mvcc-concurrency.md`；
  MR17 须同分布键、同节点拓扑 ✓。
- 归类：MR3/MR17 等价变形期望一致 → 归 A；function-volatility EC5 误标 → **归 B** ✓。
- 一致：function-volatility / join-shape / distribute-strategy 值域与 `factors/` 一致 ✓。

**版本门控**：GaussDB 优化器版本变更见 `version-delta/gaussdb-changelog.md`；
回归点 = 验证 `SET enable_self_join_elimination = off` 时 NoREC MR3 等价仍成立，
及分布式部署下 MR17 单节点 vs 多节点等价。

→ 产出：覆盖 query-optimization 高风险域 + 广度（变换 × join-shape × 谓词 × 分布 pairwise）+ 深度（function-volatility 全 EC 含 EC5 误标 B 类）+ MR3/MR17 等价校验。

---

## 6. 调用清单（invocation checklist）

当用本 skill 设计/生成 GaussDB 测试用例时，按此流程：

1. **定位特性域**：在 `testing/README.md` 域索引找到目标特性 → 打开 `domains/<area>.md`。
2. **取语法骨架**：从 `references/` 对应命令（`ddl-syntax.md`/`dml-syntax.md`/`functions.md`/
   `stored-procedures.md`/`data-types.md`）取 synopsis + 禁止组合 + 边界（L0）。
3. **取语义因子**：从域 §2 取因子集，跟随"共用因子"指针到 `factors/` 取跨域值域（L2，
   含 GaussDB 特有 storage-engine / distribute-strategy / oracle-compat-level）。
4. **取等价类**：从域 §3 取每因子等价类 + 代表值 + 期望 SQLSTATE（L3）。
5. **归类**：到 `equivalence-classes/sqlstate-expectation.md` 把期望 SQLSTATE 归 A/B/C
   （Oracle 兼容错误单独标注）。
6. **广度**：pairwise 跨因子组合 + 强制保留域 §5/§3.3 危险组合（含 GaussDB 特有项）。
7. **深度**：每关键因子走全 EC（正常+边界+错误+特殊值）。
8. **护栏**：§4 三层校验（语法/语义/一致性，含 Oracle 兼容语法门控与 MR17/MR18 等价前提）。
9. **版本门控**：到 `version-delta/gaussdb-changelog.md` 查特性是否有版本变更/新增，补回归点。

---

## 7. 覆盖度量化指标

调用 skill 后可按以下指标评估用例集质量：

| 指标 | 定义 | 目标 |
|------|------|------|
| 语法合法率 | 用例 SQL 通过 L0 synopsis 校验比例 | 100% |
| 期望可查率 | 用例期望能在 domains §3 查到的比例 | 100% |
| 因子覆盖广度 | 被测特性因子被覆盖的比例（含 GaussDB 特有 3 因子） | ≥80% |
| EC 覆盖深度 | 关键因子等价类被覆盖的比例（含边界/错误类）| ≥90% |
| 危险组合命中率 | §3.3 危险组合清单被覆盖的比例（含 GaussDB 特有 9 项） | 100% |
| 归类一致率 | SQLSTATE 归类与 sqlstate-expectation 一致的比例 | 100% |
| MR 覆盖率 | MR1–MR18 中与被测域相关的元变关系被覆盖比例 | ≥90% |

---

## 8. 与 sqlancer 的对接

- **GaussDB provider 走 PG 路径**：GaussDB-A 基于 openGauss/PG 协议（libpq），sqlancer 中
  GaussDB provider 复用 PG 系生成器与 oracle 框架，oracle 同构（NoREC/TLP/CERT/SONAR/JIR）。
- **生成器**：按 §6 步骤 1–6 生成 SQL，L0 护栏即 sqlancer 的 `SQLQueryAdapter` 合法性校验。
- **oracle 容忍集**：§6 步骤 5 的 A 类 = `COMMON_EXPECTED_SQLSTATES`（PG 派生错误为主）。
- **B 类约束**：§6 步骤 5 的 B 类（如 RLS 42501、分布式重分布、Ustore × btree、Oracle 函数差异）
  → 生成器侧约束，非容忍集，与 v2.7.9 一致。
- **等价变形 oracle**（NoREC/PQS/EET/TLP）：须满足 §4.2.3 等价前提
  （含 MR17 分布式等价前提：同分布键/同节点拓扑；MR18 Oracle 兼容等价前提：同名函数语义一致），
  深度策略的"错误类"用例对应 oracle 的"预期失败"分支。
- **GaussDB 特有域 oracle 选型**：distributed → NoREC/TLP（MR17）；oracle-compat → TLP/CERT（MR18）；
  storage-engine → EET（Ustore vs Astore 回滚等价）；masking → CERT（脱敏一致性）。

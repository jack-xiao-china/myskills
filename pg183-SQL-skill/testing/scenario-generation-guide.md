# 测试场景生成指南：语法因子 × 语义因子 × 等价类

> 目标：调用本 skill 时，**保证 PostgreSQL 语法/语义正确**的同时，
> 用**因子 × 等价类组合**最大化测试**广度**（覆盖面）与**深度**（边界/错误类）。
>
> 本指南是 `references/`（语法层）与 `testing/`（测试层）的桥接。

---

## 1. 三层模型与各自职责

| 层 | 载体 | 回答的问题 | 保证 |
|----|------|-----------|------|
| **L0 语法层** | `references/*.md`（命令 synopsis/约束/边界/禁止组合） | "这条 SQL 写得合法吗？" | **语法正确** |
| **L1 语义层** | `domains/*.md`（特性语义/期望行为） | "这输入触发什么行为/SQLSTATE？" | **语义正确** |
| **L2 因子层** | `factors/*.md`（跨域因子） | "这个维度有哪些取值，跨哪些域？" | **复用一致** |
| **L3 等价类层** | `domains/*/§3` + `equivalence-classes/*` | "每个取值域分成哪几类，代表值+期望是什么？" | **深度覆盖** |

**调用顺序**：先 L0 保证写得对 → 再 L2 选因子 → 再 L3 选等价类 → 用 L1 校验期望。

---

## 2. 语法因子 vs 语义因子 vs 等价类（对比）

这三者常被混淆，澄清如下：

| 维度 | 语法因子（L0） | 语义因子（L2） | 等价类（L3） |
|------|--------------|--------------|------------|
| **本质** | 命令参数/子句的可枚举写法 | 影响行为的输入维度 | 输入域的行为等价子集 |
| **来源** | synopsis 的产生式 | domains 的"测试因子"表 | domains 的"等价类与期望行为"表 |
| **粒度** | 单条命令内 | 跨命令/跨域 | 单因子内 |
| **问** | "能写 STORAGE=EXTERNAL 吗" | "STORAGE 这个维度有哪些值" | "EXTERNAL 触发什么行为" |
| **保证** | 合法性（不报语法错） | 覆盖维度完整性 | 行为可预期性 |
| **例子（CREATE TABLE 列）** | `STORAGE {PLAIN\|EXTERNAL\|EXTENDED\|MAIN\|DEFAULT}` | "存储策略"因子（见 `factors/`） | EXTENDED=先压缩后外存；EXTERNAL=外存不压缩（见 `physical-storage.md` §3.1） |

**关系**：语法因子是"写法枚举"，语义因子是"行为维度"，等价类是"每个枚举值的期望"。
**一个语法因子通常对应一个语义因子**（如 synopsis 的 STORAGE 枚举 ↔ physical-storage 的"存储策略"因子），
但语义因子可能跨多条命令（如"访问方法"因子在 CREATE INDEX / CREATE TABLE PARTITION / CREATE INDEX for FTS 都出现）。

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
- **边界类**（§4 边界值表）：127B/2KB/1GB、±32768、precision 上限。
- **错误类**（期望 SQLSTATE）：超长 22001、超范围 22003、非法格式 22007、RLS default-deny 42501。
- **特殊值类**：NaN/Infinity/NULL/空串/unknown 字面量。

每个因子的等价类应至少含：1 个正常类 + 1 个边界类 + 1 个错误类 + 1 个特殊值类（如适用）。

### 3.3 危险组合清单（必测，pairwise 之外强制覆盖）

危险组合 = 历史假阳性源或语义微妙点，从各域 §5"组合覆盖建议"汇总：

| 危险组合 | 因子组合 | 期望 | 来源 |
|---------|---------|------|------|
| FORCE RLS + 0 policy + owner | privilege-role × rls 状态 × 策略数 | **42501 default-deny** | `rls.md` §3.1（v2.7.9 根因）|
| 仅 restrictive 无 permissive | 策略类型组合 | default-deny | `rls.md` §3.2 |
| 表达式索引 + 非 IMMUTABLE | function-volatility × indexing | 报错 42P16 | `indexing.md` §3.2 |
| hash 索引 + 范围查询 | access-method × 查询形态 | 不走索引 | `indexing.md` §3.1 |
| CONCURRENTLY + 构建中崩溃 | indexing × 失效 | invalid 索引 | `indexing.md` §3.4 |
| UNIQUE 约束缺分区键列 | partitioning × 约束 | 报错 42P17 | `partitioning.md` §3.2 |
| 分区无匹配无 DEFAULT | partitioning × 路由 | 报错 23514 | `partitioning.md` §3.1 |
| SSI 并发写依赖 | isolation-level × 冲突 | abort 40001 | `mvcc.md` §3.1 |
| RR 阻止 phantom | isolation-level × 冲突 | 不发生（PG 加强）| `mvcc.md` §3.1 |
| 中文 locale + 错误匹配 | locale-encoding × SQLSTATE | 文本匹配失效，SQLSTATE 稳定 | `error-codes.md` §5 |
| IMMUTABLE 误标 | function-volatility 误标 | 索引结果错误（高危）| `functions.md` §3.1 EC5 |
| 非 LEAKPROOF + RLS 索引扫描 | privilege-role × indexing | 不走索引 | `functions.md` §3.2 |

---

## 4. 正确性保证机制（调用 skill 时的护栏）

生成每条用例 SQL 时，按此清单校验，**保证语法/语义正确**：

### 4.1 语法正确（L0 护栏）

1. **synopsis 对齐**：SQL 结构符合 `references/` 对应命令的 synopsis 产生式。
2. **禁止组合回避**：不触犯 `references/` 的"Forbidden Combinations"节。
3. **边界不越**：标识符 ≤63B、数值在 SKILL.md 速查的范围内、列数 ≤32（索引）等。
4. **依赖完整**：被引用对象（表/列/类型/函数）已先建。

### 4.2 语义正确（L1 护栏）

1. **期望对齐**：用例的预期结果/SQLSTATE 必须能在 `domains/` §3 等价类表查到。
2. **归类判定**：期望 SQLSTATE 按 `equivalence-classes/sqlstate-expectation.md` 归 A/B/C。
   - A 容忍 → 可作"预期失败"用例。
   - B 关注点 → 须配生成器约束（不能光靠容忍，如 RLS 42501）。
   - C 工具层 → 不计 oracle 失败。
3. **等价前提**：等价变形类用例（NoREC/EET/TLP）须满足等价前提（同快照、同隔离级、同 locale），
   见 `mvcc-concurrency.md`。

### 4.3 一致性护栏（L2）

1. 跨命令引用同一共用因子时，取值须与 `factors/` 定义一致
   （如多处用"访问方法"，值域统一为 btree/hash/gist/gin/brin/spgist）。
2. 同一 SQLSTATE 在不同域归类不同时，按 `sqlstate-expectation.md` §判定规则上下文判定
   （如 42501 在 rls 域归 B，无 RLS 上下文可归 A）。

---

## 5. 端到端示例：CREATE INDEX 表达式索引

**目标**：生成表达式索引的测试用例，保证语法语义正确 + 广度深度。

### Step 1 — L0 语法因子（from `references/index-definition.md` synopsis）
```
CREATE [ UNIQUE ] INDEX [ CONCURRENTLY ] [ IF NOT EXISTS ] name
  ON table_name [ USING method ] ( { column | ( expression ) } [ opclass ] ... )
  [ INCLUDE ( column_name ... ) ] [ WITH ( storage_parameter ... ) ]
  [ TABLESPACE tablespace_name ] [ WHERE predicate ]
```
语法因子：UNIQUE / CONCURRENTLY / USING method / 表达式 vs 列 / opclass / INCLUDE / WHERE / TABLESPACE。

### Step 2 — L2 语义因子（from `indexing.md` §2 + 共用因子指针）
- access-method（共用）：btree/hash/gist/gin/brin/spgist
- function-volatility（共用）：IMMUTABLE/STABLE/VOLATILE  ← 表达式索引关键
- 表达式形态：列/表达式/函数
- 部分谓词：无/简单/含 NULL
- CONCURRENTLY：是/否

### Step 3 — L3 等价类（from `indexing.md` §3.2 + factors/function-volatility.md）
| 因子 | 等价类 | 代表 | 期望 SQLSTATE | 归类 |
|------|--------|------|--------------|------|
| function-volatility | EC1 IMMUTABLE | `lower(c)` | 成功 | A |
| function-volatility | EC2 STABLE | `now()` | 42P16 | A |
| function-volatility | EC3 VOLATILE | `random()` | 42P16 | A |
| function-volatility | EC5 误标 | 实 VOLATILE 标 IMMUTABLE | 索引结果错误 | **B** |
| 表达式 | EC3 复杂表达式 | `(a+b)` | 成功 | A |
| 谓词匹配 | EC4 查询未用同表达式 | 索引建 lower(c)，查询 c | 不走索引 | A |

### Step 4 — 广度：pairwise 矩阵（access-method × volatility × 表达式形态 × CONCURRENTLY）
取每因子代表值，pairwise 生成 ~12 组合。**强制保留危险组合**：
- IMMUTABLE + 表达式 + btree → 成功（基线）
- STABLE/VOLATILE + 表达式 + 任意方法 → 42P16（§3.3 危险组合）
- IMMUTABLE + hash + 表达式 → 成功但 hash 不支持范围（联动 `factors/access-method.md` EC2）

### Step 5 — 深度：function-volatility 全等价类
对"表达式索引"这一因子单独走全 EC：EC1–EC5，含 EC5 误标（B 类，高危必测）。

### Step 6 — 护栏校验
- 语法：synopsis 对齐 ✓；表达式须 IMMUTABLE（不触犯禁止组合）✓；标识符 ≤63B ✓。
- 语义：期望 SQLSTATE 42P16 在 `indexing.md` §3.2 可查 ✓；归 A 类（容忍）✓。
- 一致：access-method 值域与 `factors/access-method.md` 一致 ✓。

→ 产出：语法语义正确 + 广度（pairwise 覆盖 4 因子组合）+ 深度（volatility 全 5 EC 含错误类与高危误标）。

### 5.1 端到端示例：RLS 策略组合（v2.7.9 假阳性根因域）

**目标**：构造 RLS 策略组合测试用例，覆盖 FORCE + 无 policy + owner 触发 42501 default-deny 的假阳性根因，
验证 sqlancer 生成器侧已禁用 FORCE RLS（`PostgresAlterTableGenerator`，v2.7.9 修复）。

### Step 1 — L0 语法因子（from `references/security-access.md` synopsis）
```
CREATE [ OR REPLACE ] POLICY name ON table_name
  [ AS { PERMISSIVE | RESTRICTIVE } ]
  [ FOR { ALL | SELECT | INSERT | UPDATE | DELETE } ]
  [ TO { role_name | PUBLIC } [, ...] ]
  [ USING ( expression ) ] [ WITH CHECK ( expression ) ]

ALTER TABLE table_name { ENABLE ROW LEVEL SECURITY | FORCE ROW LEVEL SECURITY | NO FORCE ROW LEVEL SECURITY }
```
语法因子：POLICY 名 / AS 类型 / FOR 命令 / TO 角色 / USING / WITH CHECK / ALTER TABLE ENABLE|FORCE|NO FORCE。

### Step 2 — L2 语义因子（from `rls.md` §2 + 共用因子指针）
- privilege-role（共用）：superuser / BYPASSRLS / table-owner / 普通角色
- rls 状态：DISABLE / ENABLE / FORCE
- 策略数：0 / 1 / 多
- 策略类型：permissive / restrictive（组合：仅 permissive、仅 restrictive、permissive+restrictive）

### Step 3 — L3 等价类（from `rls.md` §3.1 + §3.2）
| 因子组合 | 等价类 | 代表 | 期望 SQLSTATE | 归类 |
|---------|--------|------|--------------|------|
| privilege-role × rls状态 × 策略数 | EC3 FORCE+0policy+owner | owner 表 FORCE RLS 无 policy | 42501 default-deny | **B**（v2.7.9 根因）|
| 策略类型组合 | EC3 仅 restrictive | 只有 restrictive 无 permissive | 42501 default-deny | B |
| privilege-role | EC1 superuser | superuser 查询 | 成功（绕过 RLS）| A |
| privilege-role | EC2 BYPASSRLS | BYPASSRLS 角色查询 | 成功 | A |

### Step 4 — 广度：pairwise 矩阵（privilege-role × rls状态 × 策略数）
取每因子代表值，pairwise 生成 ~10 组合。**强制保留危险组合**（§3.3）：
- owner × FORCE × 0 policy → 42501（v2.7.9 根因，必测反例）
- 普通角色 × ENABLE × 仅 restrictive → default-deny
- superuser × FORCE × 0 policy → 成功（对照，superuser 绕过 RLS）

### Step 5 — 深度：privilege-role 全等价类
对"privilege-role"因子单独走全 EC：EC1 superuser / EC2 BYPASSRLS / EC3 owner+FORCE+0policy（B 类，必测反例）/ EC4 普通角色+permissive 策略（成功）。重点测 EC3 必测反例，验证生成器侧禁用 FORCE RLS 后不再触发。

### Step 6 — 护栏校验
- 语法：CREATE POLICY / ALTER TABLE synopsis 对齐 ✓；FORCE RLS 仅在 ALTER TABLE 子句 ✓。
- 语义：42501 default-deny 在 `rls.md` §3.1 可查 ✓；**归 B 类**（关注点，非容忍集）✓。
- 生成器约束：42501 归 B → sqlancer 生成器侧禁用 FORCE RLS（`PostgresAlterTableGenerator`，v2.7.9 修复），不进 `COMMON_EXPECTED_SQLSTATES` 容忍集 ✓。
- 一致：privilege-role 值域与 `factors/privilege-role.md` 一致 ✓。

**版本门控**：PG18 RLS 无重大变更；v2.7.9 已修复 `PostgresAlterTableGenerator` 不再生成 FORCE RLS，回归点 = 验证生成器侧约束生效（不应再出现 FORCE+0policy 组合）。

→ 产出：覆盖 v2.7.9 假阳性根因域 + 广度（privilege-role × rls状态 × 策略数 pairwise）+ 深度（privilege-role 全 EC 含 EC3 必测反例）+ 生成器侧 B 类护栏。

### 5.2 端到端示例：query-optimization self-join 消除（PG18，NoREC oracle）

**目标**：构造 PG18 self-join elimination + NoREC oracle 测试，验证优化器开启/关闭下结果等价（MR3），
并展示 PG18 CTE 内联等价变形（MR15）的用法。

### Step 1 — L0 语法因子（from `references/select-syntax.md` synopsis）
```
[ WITH [ RECURSIVE ] cte_name AS [ [ NOT ] MATERIALIZED ] ( query ) [, ...] ]
SELECT [ ALL | DISTINCT [ ON (...) ] ] select_list
  FROM from_item [ JOIN join_item ON join_condition ] ...
  [ WHERE predicate ] [ GROUP BY ... ] [ HAVING ... ]
```
语法因子：WITH/CTE / JOIN 类型 / ON 条件 / WHERE 谓词 / 自连接（同表别名多次引用）。

### Step 2 — L2 语义因子（from `query-optimization.md` §2 + 共用因子指针）
- 变换类型（共用）：self-join 消除 / 谓词下推 / CTE 内联（PG18）
- join-shape（共用）：自连接（同表别名）/ 普通 JOIN
- predicate-shape：等值谓词 / 范围谓词 / 含 NULL / 函数谓词
- function-volatility（共用）：IMMUTABLE / STABLE / VOLATILE
- statement-complexity：单表 / 多表 / 含子查询

### Step 3 — L3 等价类与变形关系（from `query-optimization.md` §3 + metamorphic-relations）
| 因子 | 等价类/变形关系 | 代表 | 期望 | 归类 |
|------|---------------|------|------|------|
| 变换类型 | EC5 self-join 消除 | `SELECT * FROM t a JOIN t b ON a.id=b.id` | 消除后结果一致 | A |
| 变形关系 | MR3 NoREC 优化/非优化等价 | 优化开启 vs 关闭 | 结果集一致 | A |
| 变形关系 | MR15 CTE 内联等价（PG18）| CTE MATERIALIZED vs NOT MATERIALIZED | 结果一致 | A |
| function-volatility | EC5 误标 | 实 VOLATILE 标 IMMUTABLE | 优化后结果错误 | **B**（高危）|

### Step 4 — 广度：pairwise 矩阵（变换类型 × join-shape × predicate-shape）
取每因子代表值，pairwise 生成 ~12 组合。**强制保留危险组合**（§3.3 / query-optimization §5）：
- self-join 消除 + 自连接 + 等值谓词 → EC5 基线（成功）
- 谓词下推 + LEFT JOIN + 含 NULL 谓词 → EC9 危险（下推改变语义，B 类候选）
- CTE 内联（MR15）+ 多表 + 函数谓词 → PG18 新增回归点

### Step 5 — 深度：function-volatility 全等价类
对"function-volatility"因子单独走全 EC：EC1 IMMUTABLE / EC2 STABLE / EC3 VOLATILE / EC5 误标（B 类，高危必测）。
重点测 EC5 误标：VOLATILE 函数被标 IMMUTABLE 时，self-join 消除可能产生不一致结果（违反 MR3 等价前提）。

### Step 6 — 护栏校验
- 语法：SELECT synopsis 对齐 ✓；自连接用别名区分 ✓；CTE 子句合法 ✓。
- 语义：等价变形须满足 MR 等价前提（同快照、同隔离级、无 VOLATILE 函数参与等价变形）✓，见 `mvcc-concurrency.md`。
- 归类：MR3/MR15 等价变形期望一致 → 归 A；function-volatility EC5 误标 → **归 B**（非容忍集，生成器侧约束）✓。
- 一致：function-volatility / join-shape 值域与 `factors/` 一致 ✓。

**版本门控**：PG18 新增 `enable_self_join_elimination`（默认 on）与 CTE 内联增强（MR15）；
回归点 = 验证 `SET enable_self_join_elimization = off` 时 NoREC MR3 等价仍成立，及 CTE `MATERIALIZED`/`NOT MATERIALIZED` 在 PG18 下 MR15 等价。

→ 产出：覆盖 25/25 最高风险域 + 广度（变换 × join-shape × 谓词 pairwise，含 EC9 危险）+ 深度（function-volatility 全 EC 含 EC5 误标 B 类）+ PG18 新特性回归（self-join 消除 / CTE 内联）。

---

## 6. 调用清单（invocation checklist）

当用本 skill 设计/生成 PG 测试用例时，按此流程：

1. **定位特性域**：在 `testing/README.md` 域索引找到目标特性 → 打开 `domains/<area>.md`。
2. **取语法骨架**：从 `references/` 对应命令取 synopsis + 禁止组合 + 边界（L0）。
3. **取语义因子**：从域 §2 取因子集，跟随"共用因子"指针到 `factors/` 取跨域值域（L2）。
4. **取等价类**：从域 §3 取每因子等价类 + 代表值 + 期望 SQLSTATE（L3）。
5. **归类**：到 `equivalence-classes/sqlstate-expectation.md` 把期望 SQLSTATE 归 A/B/C。
6. **广度**：pairwise 跨因子组合 + 强制保留域 §5/§3.3 危险组合。
7. **深度**：每关键因子走全 EC（正常+边界+错误+特殊值）。
8. **护栏**：§4 三层校验（语法/语义/一致性）。
9. **版本门控**：到 `version-delta/` 查特性是否有版本变更/新增，补回归点。

---

## 7. 覆盖度量化指标

调用 skill 后可按以下指标评估用例集质量：

| 指标 | 定义 | 目标 |
|------|------|------|
| 语法合法率 | 用例 SQL 通过 L0 synopsis 校验比例 | 100% |
| 期望可查率 | 用例期望能在 domains §3 查到的比例 | 100% |
| 因子覆盖广度 | 被测特性因子被覆盖的比例 | ≥80% |
| EC 覆盖深度 | 关键因子等价类被覆盖的比例（含边界/错误类）| ≥90% |
| 危险组合命中率 | §3.3 危险组合清单被覆盖的比例 | 100% |
| 归类一致率 | SQLSTATE 归类与 sqlstate-expectation 一致的比例 | 100% |

---

## 8. 与 sqlancer 的对接

- **生成器**：按 §6 步骤 1–6 生成 SQL，L0 护栏即 sqlancer 的 `SQLQueryAdapter` 合法性校验。
- **oracle 容忍集**：§6 步骤 5 的 A 类 = `COMMON_EXPECTED_SQLSTATES`。
- **B 类约束**：§6 步骤 5 的 B 类（如 RLS 42501）→ 生成器侧禁用（`PostgresAlterTableGenerator`），
  非容忍集，与 v2.7.9 一致。
- **等价变形 oracle**（NoREC/PQS/EET/TLP）：须满足 §4.2.3 等价前提，
  深度策略的"错误类"用例对应 oracle 的"预期失败"分支。

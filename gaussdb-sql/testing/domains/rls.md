# 行级安全 / RLS（Row-Level Security）

> 官方章节：GaussDB SQL参考 7.12.9.40 CREATE ROW LEVEL SECURITY POLICY / 7.12.7.27 ALTER ROW LEVEL SECURITY POLICY
> / ALTER TABLE { ENABLE | DISABLE | FORCE | NO FORCE } ROW LEVEL SECURITY。
> **适配模型**：PG 同构（openGauss/PG 派生），复用 pg183 RLS 语义骨架，叠加 GaussDB 实现差异（见 §1 差异清单）。
> **种子来源**：sqlancer v2.7.9 PostgreSQL 非 superuser RLS 假阳性根因——GaussDB RLS 与 PG 同构，根因同样适用。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

RLS 让表按策略过滤可见行，对查询透明。关键事实（GaussDB SQL参考 7.12.9.40 / 7.12.7.27）：

- **生效前提**：policy 仅在表打开行级安全开关（`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`）后生效；开关关闭时 policy 存在但被忽略。
- **作用范围（GaussDB 与 PG 关键差异）**：
  - GaussDB RLS **只影响读取类操作**（SELECT / UPDATE / DELETE）的可见行，**不影响写入类操作**（INSERT / MERGE INTO）。
  - GaussDB `CREATE ROW LEVEL SECURITY POLICY` 语法**无 `FOR INSERT`、无 `WITH CHECK` 子句**（PG 有；GaussDB 命令范围仅 `ALL | SELECT | UPDATE | DELETE`）。
  - 因此 PG 的 "INSERT 新行 WITH CHECK 校验" 假阳性路径在 GaussDB **不存在**——GaussDB 写入不被 RLS 拦截。
- **角色绕过（GaussDB 与 PG 关键差异）**：
  - GaussDB **系统管理员（sysadmin / 初始用户）不受 RLS 影响**，可查看全部数据。
  - GaussDB **无 `BYPASSRLS` 角色属性**（PG 特有）；GaussDB 的绕过由 sysadmin 成员身份决定，非独立属性。
  - 表 owner 在 GaussDB 中：`ENABLE` 但未 `FORCE` 时绕过；`FORCE ROW LEVEL SECURITY` 后受约束（与 PG 一致）。
- **ENABLE vs FORCE**：
  - `ENABLE ROW LEVEL SECURITY`：开启 RLS。owner 仍绕过。
  - 若**已 ENABLE 但无任何 policy** → **default-deny**（拒绝所有行，对受约束角色）。
  - `FORCE ROW LEVEL SECURITY`：使 owner 也受策略约束。
- **策略组合**（与 PG 同构）：
  - **permissive**（默认）之间用 **OR** 组合。
  - **restrictive** 之间用 **AND** 组合。
  - 最终可见 = (任一 permissive 通过) AND (所有 restrictive 通过)。
- **USING 表达式**：返回 boolean；为 TRUE 时元组对当前用户可见，FALSE/NULL 时不可见。表达式中不可含 AGG/WINDOW，可含子查询（在写阶段拼接入执行计划）。
- **命令范围 × 可见性**（GaussDB 表 7-255）：SELECT policy 影响现有行可见性；UPDATE policy 影响可更新的现有行；DELETE policy 影响可删除的现有行；`SELECT FOR UPDATE/SHARE` 受 SELECT 与 UPDATE policy 共同约束。
- **系统视图**：`\d+ table` 显示 "Row Level Security Policies"；`enable_rowsecurity=true` 标记开关。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[privilege-role](../factors/privilege-role.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42501 归 B 关注点，v2.7.9 假阳性源）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 角色类别 | sysadmin/初始用户 / 表 owner / 普通角色 | 7.12.9.40 注 |
| RLS 状态 | DISABLE / ENABLE / FORCE | ALTER TABLE |
| 策略数 | 0（default-deny）/ 1 / 多 | CREATE POLICY |
| 策略类型 | PERMISSIVE / RESTRICTIVE | CREATE POLICY AS 子句 |
| 命令范围 | FOR ALL / SELECT / UPDATE / DELETE（**无 INSERT**） | 7.12.9.40 |
| USING 表达式 | 有 / 无（GaussDB 必须有 USING，无独立 WITH CHECK） | CREATE POLICY |
| 角色匹配 | TO role / PUBLIC / CURRENT_USER / SESSION_USER | CREATE POLICY |
| 策略组合形态 | 单 permissive / 多 permissive / +restrictive / 仅 restrictive | 7.12.9.40 |
| 写入操作 | INSERT / MERGE INTO（**不受 RLS 影响**） | 7.12.9.40 注 |
| GUC 开关 | enable_security_policy=on/off | 7.12.9.40 注 |

## 3. 等价类与期望行为

### 3.1 ★ v2.7.9 种子迁移：FORCE RLS + 无 policy + owner 写入

> **根因（PG 原始）**：sqlancer 生成 `ALTER TABLE ... FORCE ROW LEVEL SECURITY` 但**不生成 CREATE POLICY**，
> 使表处于 "FORCE + 无 policy" → default-deny。owner 的 INSERT/UPDATE/DELETE 全部失败：
> `new row violates row-level security policy for table`（**SQLSTATE 42501**），被误判为 oracle 假阳性。
>
> **GaussDB 迁移要点**：GaussDB RLS **不影响 INSERT/MERGE INTO**，故 "FORCE+0 policy+owner INSERT"
> 在 GaussDB 下**不触发 42501**（写入不受约束）；但 **UPDATE/DELETE 旧行可见性受 default-deny 约束**，
> owner 在 FORCE 下对 UPDATE/DELETE 仍可能 42501。生成器约束同样适用：产出 FORCE 必须配套 policy。

| 因子组合 | 等价类 | 代表场景 | 期望 |
|---------|--------|---------|------|
| ENABLE + 0 policy + owner | EC1 owner 默认绕过 | SELECT/UPDATE/DELETE | owner 绕过，**正常** |
| ENABLE + 0 policy + 普通角色 | EC2 default-deny | SELECT | 0 行；UPDATE/DELETE 旧行不可见 → **42501** |
| ENABLE + 0 policy + INSERT（任意角色） | EC3 写入不受 RLS | INSERT/MERGE INTO | **正常**（GaussDB 写入不被 RLS 拦截）|
| **FORCE + 0 policy + owner** | **EC4 owner 不再绕过** | UPDATE/DELETE 旧行 | **42501（default-deny）** ← v2.7.9 假阳性源（GaussDB 仅读侧）|
| FORCE + 0 policy + owner INSERT | EC5 写入豁免 | INSERT | **正常**（GaussDB 写入不受 RLS）|
| FORCE + 0 policy + sysadmin | EC6 sysadmin 绕过 | 任意 | 正常（系统管理员不受 RLS）|
| FORCE + 有 policy + owner | EC7 owner 受策略约束 | 满足策略 → 通过；否则 42501 | 按策略 |

**测试要点**：GaussDB 下 "FORCE+0 policy" 的假阳性仅在读侧（UPDATE/DELETE 旧行），INSERT 不触发；
生成器若产出 `FORCE ROW LEVEL SECURITY` 仍须配套 permissive policy，否则读侧 42501。

### 3.2 策略组合语义

| 因子组合 | 等价类 | 代表 | 期望可见性 |
|---------|--------|------|-----------|
| 多 permissive | EC1 OR 组合 | P1 OR P2 | 任一通过即可见 |
| permissive + restrictive | EC2 AND 于 permissive 之后 | P1 AND R1 | P1 通过且 R1 通过 |
| 仅 restrictive（无 permissive） | EC3 无 permissive 兜底 | 只有 R1 | **default-deny**（无 permissive 通过）|
| 多 restrictive | EC4 AND 组合 | R1 AND R2 | 全部通过 |

### 3.3 命令范围 × 可见性（GaussDB 无 INSERT/WITH CHECK）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| FOR SELECT + USING | EC1 查询过滤 | SELECT | USING 过滤可见行 |
| FOR UPDATE | EC2 旧行可见性 | UPDATE | 仅可更新 USING=TRUE 的现有行；**无新行 WITH CHECK** |
| FOR DELETE | EC3 旧行可见性 | DELETE | 仅可删除 USING=TRUE 的现有行 |
| FOR ALL | EC4 全读侧覆盖 | SELECT/UPDATE/DELETE | 三类均按 USING 过滤 |
| FOR INSERT（非法） | EC5 语法拒绝 | CREATE POLICY ... FOR INSERT | **语法错误**（GaussDB 不支持）|
| WITH CHECK 子句（非法） | EC6 语法拒绝 | CREATE POLICY ... WITH CHECK | **语法错误**（GaussDB 不支持）|

### 3.4 角色绕过矩阵

| 角色 | ENABLE RLS | FORCE RLS | 期望 |
|------|:---------:|:---------:|------|
| sysadmin/初始用户 | 任意 | 任意 | **绕过**（不受 RLS） |
| 表 owner | ENABLE | NO FORCE | **绕过** |
| 表 owner | ENABLE | FORCE | **受约束**（仅读侧）|
| 普通角色 | ENABLE | 任意 | **受约束** |
| 普通角色 | DISABLE | 任意 | 策略忽略，**正常** |
| BYPASSRLS 角色 | — | — | **N/A**（GaussDB 无此属性，区别于 PG）|

## 4. 边界值

- 策略表达式复杂度：含子查询、`current_user`、`session_user` 的策略行为边界。
- USING 表达式含 AGG/WINDOW：应被拒绝（语法/语义约束）。
- 多策略组合爆炸：N permissive + M restrictive 的组合语义。
- `TO CURRENT_USER` / `TO SESSION_USER` 的解析时点（执行时 vs 会话建立时）。
- GUC `enable_security_policy=off` 时 policy 是否被忽略（与 ENABLE 开关的叠加）。
- 临时表/非日志表/unlogged/hash 表是否支持 RLS（GaussDB 注：支持行列存/写入/非日志/hash 表）。
- 物化视图是否支持 RLS（GaussDB 注：**不支持**对物化视图建 RLS）。

## 5. 组合覆盖建议

- **角色 × RLS状态 × 策略数 × 策略类型**：核心矩阵。**必测危险组合**：
  - `FORCE + 0 policy + owner` → 读侧 42501（v2.7.9 根因 GaussDB 迁移，EC4 §3.1）。
  - `仅 restrictive 无 permissive` → default-deny（EC3 §3.2）。
  - `FOR INSERT` / `WITH CHECK` → 语法错误（GaussDB 不支持，EC5/EC6 §3.3，**PG→GaussDB 回归必测**）。
  - `INSERT/MERGE INTO + FORCE + 0 policy` → 正常（GaussDB 写入豁免，EC3/EC5 §3.1，**与 PG 行为差异点**）。
- **生成器约束**：sqlancer GaussDB provider（走 PG 路径）产出 `FORCE ROW LEVEL SECURITY` 必须配套 policy；
  且不应产出 `FOR INSERT` / `WITH CHECK`（GaussDB 语法拒绝）。
- **sysadmin 绕过 × FORCE**：验证 sysadmin 在 FORCE 下仍绕过（区别于 PG owner 在 FORCE 下受约束）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| GaussDB V2.0-8.x | RLS 语法基线（无 FOR INSERT / 无 WITH CHECK / 无 BYPASSRLS）| 命令范围仅 ALL/SELECT/UPDATE/DELETE；sysadmin 绕过 |
| 见 `version-delta/gaussdb-changelog.md` | 后续版本 RLS 调整 | 待提炼 |

## 7. 关联命令

- [references/ddl-syntax.md](../../references/ddl-syntax.md)（CREATE / ALTER / DROP ROW LEVEL SECURITY POLICY；ALTER TABLE ENABLE/FORCE ROW LEVEL SECURITY）
- pg183 域对照：`pg183-SQL-skill/testing/domains/rls.md`（PG RLS 语义骨架，GaussDB 差异见本域 §1）
- v2.7.9 代码：`PostgresAlterTableGenerator.isActionSupported(FORCE_ROW_LEVEL_SECURITY)`

# 行级安全 / RLS（Row-Level Security）

> 官方章节：Ch 5.8 Row Security Policies；CREATE POLICY（PDF 2468/41939/42520 行）。
> **种子来源：sqlancer v2.7.9 PostgreSQL 非 superuser RLS 假阳性根因**（见本域 §3.1）。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

RLS 让表按策略过滤可见行，对查询透明。关键事实（PDF 2468 / 42520 / 42522）：

- **角色绕过**：superuser 与带 `BYPASSRLS` 属性的角色**始终绕过** RLS。
- **表 owner**：默认**绕过** RLS；`ALTER TABLE ... FORCE ROW LEVEL SECURITY` 使 owner 也受策略约束。
- **ENABLE vs FORCE**：
  - `ENABLE ROW LEVEL SECURITY`：开启 RLS。owner 仍绕过。
  - 若**已 ENABLE 但无任何 policy** → **default-deny**（拒绝所有行）。
  - policy 可在 RLS 关闭时存在（被忽略）。
- **策略组合**（PDF 2472 / 2665）：
  - **permissive** 策略（默认）之间用 **OR** 组合。
  - **restrictive** 策略之间用 **AND** 组合。
  - 最终可见 = (任一 permissive 通过) AND (所有 restrictive 通过)。
- `security_barrier` 视图 / `LEAKPROOF` 操作符交互（PDF 36552）：含 RLS 的表，
  WHERE 中非 LEAKPROOF 操作符不会走索引扫描（防信息泄漏）。
- **逻辑复制**：订阅 owner 若受 RLS 约束，**无视策略是否拒绝**，复制 INSERT/UPDATE/DELETE
  均触发复制冲突（PDF 25448）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[privilege-role](../factors/privilege-role.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（**42501 归 B 关注点，v2.7.9 假阳性源**）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 角色类别 | superuser / BYPASSRLS / owner / 普通角色 | Ch 5.8 |
| RLS 状态 | DISABLE / ENABLE / FORCE | ALTER TABLE |
| 策略数 | 0（default-deny）/ 1 / 多 | CREATE POLICY |
| 策略类型 | permissive / restrictive | CREATE POLICY |
| 命令范围 | FOR ALL / SELECT / INSERT / UPDATE / DELETE | CREATE POLICY |
| USING 表达式 | 有 / 无 | 可见性过滤 |
| WITH CHECK 表达式 | 有 / 无 | 写入校验 |
| 角色匹配 | TO role / public / 多角色 | CREATE POLICY |
| 策略组合形态 | 单 permissive / 多 permissive / +restrictive / 仅 restrictive | Ch 5.8 |
| 视图/LEAKPROOF | security_barrier / LEAKPROOF 算子 | Ch 5.8、38 |

## 3. 等价类与期望行为

### 3.1 ★ v2.7.9 种子：FORCE RLS + 无 policy + owner 写入

> **根因**：sqlancer 生成 `ALTER TABLE ... FORCE ROW LEVEL SECURITY` 但**不生成 CREATE POLICY**，
> 使表处于 "FORCE + 无 policy" → default-deny。普通测试角色（owner）的 INSERT/UPDATE/DELETE
> 全部失败：`new row violates row-level security policy for table`（**SQLSTATE 42501**，
> insufficient_privilege），被误判为 oracle 假阳性。
>
> **修复**：`PostgresAlterTableGenerator.isActionSupported(FORCE_ROW_LEVEL_SECURITY)` 返回 false。

| 因子组合 | 等价类 | 代表场景 | 期望 |
|---------|--------|---------|------|
| ENABLE + 0 policy + owner | EC1 owner 默认绕过 | SELECT/写 | owner 绕过，**正常** |
| ENABLE + 0 policy + 普通角色 | EC2 default-deny | SELECT | 0 行；INSERT/UPDATE/DELETE **42501** |
| **FORCE + 0 policy + owner** | **EC3 owner 不再绕过** | INSERT/UPDATE/DELETE | **42501（default-deny）** ← v2.7.9 假阳性源 |
| FORCE + 0 policy + superuser/BYPASSRLS | EC4 仍绕过 | 任意 | 正常（绕过 RLS） |
| FORCE + 有 policy + owner | EC5 owner 受策略约束 | 满足策略 → 通过；否则 42501 | 按策略 |

**测试要点**：生成器若随机产出 `FORCE ROW LEVEL SECURITY`，必须配套产出至少一条
permissive policy，否则 owner 写入必 42501。等价类 EC3 是必测反例。

### 3.2 策略组合语义

| 因子组合 | 等价类 | 代表 | 期望可见性 |
|---------|--------|------|-----------|
| 多 permissive | EC1 OR 组合 | P1 OR P2 | 任一通过即可见 |
| permissive + restrictive | EC2 AND 于 permissive 之后 | P1 AND R1 | P1 通过且 R1 通过 |
| 仅 restrictive（无 permissive） | EC3 无 permissive 兜底 | 只有 R1 | **default-deny**（无 permissive 通过）|
| 多 restrictive | EC4 AND 组合 | R1 AND R2 | 全部通过 |

### 3.3 命令范围 × USING/WITH CHECK

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| FOR SELECT + USING | EC1 查询过滤 | SELECT | USING 过滤可见行 |
| FOR INSERT + WITH CHECK | EC2 写入校验 | INSERT 满足 CHECK | 通过；否则 **42501** |
| FOR INSERT 无 WITH CHECK | EC3 无写入校验 | INSERT | WITH CHECK 默认用 USING？否——无 CHECK 则不校验写入 |
| FOR UPDATE | EC4 旧行 USING + 新行 WITH CHECK | UPDATE | 旧行须 USING 可见，新行须 WITH CHECK（若有）|

### 3.4 角色绕过矩阵

| 角色 | ENABLE RLS | FORCE RLS | 期望 |
|------|:---------:|:---------:|------|
| superuser | 任意 | 任意 | **绕过**（不受 RLS） |
| BYPASSRLS 角色 | 任意 | 任意 | **绕过** |
| owner | ENABLE | NO FORCE | **绕过** |
| owner | ENABLE | FORCE | **受约束** |
| 普通角色 | ENABLE | 任意 | **受约束** |
| 普通角色 | DISABLE | 任意 | 策略忽略，**正常** |

### 3.5 逻辑复制 × RLS

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 订阅 owner 受 RLS | EC1 RLS 约束订阅 owner | 复制写入 | **复制冲突**（无视策略拒绝与否，PDF 25448）|

## 4. 边界值

- 策略表达式复杂度：含子查询、`current_user`、`session_user` 的策略行为边界。
- `security_barrier` + 非 LEAKPROOF 操作符：强制不走索引扫描，性能与可见性边界。
- 多策略组合爆炸：N permissive + M restrictive 的组合语义。

## 5. 组合覆盖建议

- **角色 × RLS状态 × 策略数 × 策略类型**：核心矩阵。**必测危险组合**：
  - `FORCE + 0 policy + owner` → 42501（v2.7.9 根因，EC3）。
  - `仅 restrictive 无 permissive` → default-deny（EC3 of §3.2）。
  - `FOR UPDATE` 旧行 USING 与新行 WITH CHECK 不一致 → 部分通过。
- **生成器约束**：sqlancer 产出 `FORCE ROW LEVEL SECURITY` 必须配套 policy（已落实于 v2.7.9）。
- **LEAKPROOF × security_barrier × 索引扫描**：信息泄漏与计划选择回归点。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | RLS 相关调整？见 `version-delta/pg18-changelog.md` | 待提炼 |

## 7. 关联命令

- `references/security-access.md`（CREATE POLICY / GRANT / CREATE ROLE BYPASSRLS）
- `references/table-definition.md`（ALTER TABLE ENABLE/FORCE/NO FORCE ROW LEVEL SECURITY）
- `references/system-admin.md`（ALTER SYSTEM；REASSIGN/DROP OWNED 角色清理）
- v2.7.9 代码：`PostgresAlterTableGenerator.isActionSupported(FORCE_ROW_LEVEL_SECURITY)`

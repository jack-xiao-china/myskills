# 共用因子：权限角色（privilege-role）

> 跨域共用因子。被引用：`rls` · `masking` · `audit-policy` · `functions-operators` · `error-codes`。
> 适配自 pg183；**GaussDB 无 BYPASSRLS 角色属性，sysadmin 绕过所有权限含 RLS**；叠加脱敏/审计策略。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| sysadmin | 系统管理员；绕过所有权限检查含 RLS/脱敏/审计 | guide 权限章、`rls.md` |
| 表 owner | 默认绕过 RLS；FORCE 后受约束 | guide RLS 章、继承 PG Ch 5.8 |
| 普通角色 | 受 RLS/权限/脱敏/审计约束 | guide 权限章 |
| SECURITY DEFINER | 以定义者权限运行函数 | guide 函数章、继承 PG Ch 36.3 |
| SECURITY INVOKER | 以调用者权限运行（默认） | 继承 PG Ch 36.3 |
| 脱敏策略绑定角色 | MASKING POLICY 按 role 绑定 | `masking.md`、guide 脱敏章 |
| 审计策略绑定角色 | AUDIT POLICY 按 role 绑定 | `audit-policy.md`、guide 审计章 |

> **注**：GaussDB 无 PG 的 `BYPASSRLS` 角色属性；RLS 绕过仅由 sysadmin/owner（无 FORCE）实现。

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 sysadmin | 任意操作 | 绕过 RLS/脱敏/审计 |
| EC2 owner + ENABLE RLS | — | 绕过 |
| EC3 owner + FORCE RLS + 0 policy | — | **42501 default-deny（v2.7.9 根因）** |
| EC4 普通角色 + RLS | — | 受策略约束 |
| EC5 普通角色 + 脱敏策略 | 查询脱敏列 | 返回掩码值，非真实值 |
| EC6 普通角色 + 审计策略 | 触发审计操作 | 审计日志记录，不影响结果 |
| EC7 SECURITY DEFINER | 提权运行 | search_path 注入风险 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| rls | `rls.md` | 主因子，角色×RLS 状态绕过矩阵（sysadmin/owner/普通） |
| masking | `masking.md` | 脱敏策略按角色绑定；sysadmin 绕过 |
| audit-policy | `audit-policy.md` | 审计策略按角色绑定 |
| functions-operators | `functions-operators.md` | SECURITY DEFINER/INVOKER |
| error-codes | `cross-cutting/error-codes.md` | 42501 insufficient_privilege 归类 |

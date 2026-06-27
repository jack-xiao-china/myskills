# 共用因子：权限角色（privilege-role）

> 跨域共用因子。被引用：`rls` · `logical-replication` · `functions-operators` · `error-codes`。
> **v2.7.9 核心**：普通（非 superuser）角色下 RLS default-deny 触发 42501 假阳性。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| superuser | 绕过所有权限检查含 RLS | Ch 5.8、21 |
| BYPASSRLS 角色 | 绕过 RLS | Ch 5.8 |
| 表 owner | 默认绕过 RLS；FORCE 后受约束 | Ch 5.8 |
| 普通角色 | 受 RLS/权限约束 | Ch 5.8 |
| SECURITY DEFINER | 以定义者权限运行函数 | Ch 36.3 |
| SECURITY INVOKER | 以调用者权限运行（默认） | Ch 36.3 |
| 订阅 owner | 逻辑复制以其权限执行 | Ch 29 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 superuser | 任意操作 | 绕过 RLS |
| EC2 BYPASSRLS | 任意 | 绕过 RLS |
| EC3 owner + ENABLE RLS | — | 绕过 |
| EC4 owner + FORCE RLS + 0 policy | — | **42501 default-deny（v2.7.9 根因）** |
| EC5 普通角色 + RLS | — | 受策略约束 |
| EC6 订阅 owner 受 RLS | 逻辑复制 | 复制冲突（无视策略拒绝） |
| EC7 SECURITY DEFINER | 提权运行 | search_path 注入风险 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| rls | `rls.md` | 主因子，角色×RLS 状态绕过矩阵 |
| logical-replication | `logical-replication.md` | 订阅 owner 受 RLS→复制冲突 |
| functions-operators | `functions-operators.md` | SECURITY DEFINER/INVOKER |
| error-codes | `error-codes.md` | 42501 insufficient_privilege 归类 |

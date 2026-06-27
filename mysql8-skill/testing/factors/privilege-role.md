# 共用因子：权限角色（privilege-role）

> 跨域共用因子。被引用：`privilege`（域） · `binlog-replication` · `account-management`。
> **与 PG 不同：MySQL 无 RLS（行级安全）**，故不设 RLS/BYPASSRLS 等价类。
> MySQL 权限按对象层级（GLOBAL/DB/TABLE/COLUMN/ROUTINE/PROXY）授予；8.0+ 引入角色与动态权限。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| GLOBAL | `*.*`；如 SELECT/INSERT/SUPER(已弃用)/CREATE USER | Ch 19（Access Control） |
| DATABASE | `db.*` | Ch 19 |
| TABLE | `db.table` | Ch 19 |
| COLUMN | 列级 SELECT/INSERT/UPDATE 列表 | Ch 19 |
| ROUTINE | CREATE ROUTINE/EXECUTE/ALTER ROUTINE | Ch 19 |
| PROXY | 代理用户映射；授予后登录即代理 | Ch 19、§11739 |
| 角色（8.0+） | CREATE ROLE；GRANT role TO user；mandatory_roles；activate_all_roles_on_login | Ch 19、§33970 |
| 动态权限（8.0+） | SYSTEM_VARIABLES_ADMIN/BINLOG_ADMIN/CONNECTION_ADMIN 等；仅 GLOBAL | Ch 19、§53849 |
| SUPER（已弃用） | 旧式全能；迁移至动态权限 | §19840 等 |
| SQL SECURITY | DEFINER（以定义者权限运行）/ INVOKER（默认） | Ch 27（Stored Programs） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 GLOBAL ALL | `GRANT ALL ON *.* TO u` | 全库访问 |
| EC2 DB/TABLE 限定 | `GRANT SELECT ON db.t TO u` | 仅相应对象；越权报 1142 (42000) |
| EC3 COLUMN 限定 | `GRANT SELECT(id) ON t TO u` | 仅可见 id 列 |
| EC4 PROXY | `GRANT PROXY ON a TO b` | b 登录即映射为 a |
| EC5 角色未激活 | 角色已授予但未 SET ROLE/未开 activate_all_roles_on_login | 角色权限不可用 |
| EC6 mandatory roles | 全局强制授予 | 登录时激活（受 EC5 规则） |
| EC7 动态权限 | `GRANT SYSTEM_VARIABLES_ADMIN ON *.*` | 替代 SUPER；仅 GLOBAL |
| EC8 SUPER（已弃用） | 仍可授但应迁移 | 兼容回归点 |
| EC9 SQL SECURITY DEFINER | DEFINER 子句 | 提权运行；SQL 注入风险 |
| EC10 无 RLS | — | 与 PG 不同，无行级策略；行级访问控制须用视图/列权限模拟 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| privilege | （规划） | 主因子，权限层级×对象矩阵；越权错误 1044/1142 归类 |
| binlog-replication | `binlog-replication.md` | 复制账号需 REPLICATION SLAVE/CLIENT；BINLOG_ADMIN/BINLOG_REPLAY |
| account-management | （规划） | 角色激活、mandatory roles、密码策略 |

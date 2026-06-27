# 权限系统 / Privilege System

> 官方章节：Ch 8.2 Security / Privileges（§8.2.2 Privileges Provided by MySQL PDF 1141；§8.2.3 Grant Tables 1161；§8.2.10 Using Roles 1181；§8.2.11 Account Categories 1188；§8.2.12 Partial Revokes 1191；§8.2.13 When Privilege Changes Take Effect 1197）。
> **领域定位**：MySQL **无行级安全 RLS**（与 pg183 核心差异，本域不覆盖 RLS）。MySQL 用多层级静态/动态权限 + 角色（8.0+）实现访问控制。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

MySQL 权限按**层级**和**静态/动态**两个维度组织，决定账户可执行的操作。关键事实（PDF 1141 / 1161 / 1181）：

- **权限层级**（§8.2.2，PDF 1141）：
  - **GLOBAL**（`*.*`）：管理类权限全局生效，不限定具体库。
  - **DB**（`db.*`）：库级权限覆盖库内全部对象；可全局授予覆盖所有库。
  - **TABLE**（`db.table`）：表/索引/视图级。
  - **COLUMN**：`SELECT/INSERT/UPDATE/REFERENCES` 可限定到列（`columns_priv` 表）。
  - **ROUTINE**：`EXECUTE/ALTER ROUTINE/CREATE ROUTINE` 针对存储例程（`procs_priv` 表）。
  - **PROXY**：认证代理权限（`proxies_priv` 表，见 §8.2.19 Proxy Users）。
- **静态 vs 动态**（§8.2.2，PDF 1141）：
  - **静态权限**：内建于服务器，存入 `mysql` 系统库的 grant 表列（如 `Select_priv`）。表 8.2 列出全部静态权限（ALL/ALTER/ALTER ROUTINE/CREATE/CREATE ROLE/CREATE ROUTINE/CREATE TABLESPACE/CREATE TEMPORARY TABLES/CREATE USER/CREATE VIEW/DELETE/DROP/DROP ROLE/EVENT/EXECUTE/FILE/GRANT OPTION/INDEX/INSERT/LOCK TABLES/PROCESS/PROXY/REFERENCES/RELOAD/REPLICATION CLIENT/REPLICATION SLAVE/SELECT/SHOW DATABASES/SHOW VIEW/SHUTDOWN/SUPER/TRIGGER/UPDATE/USAGE）。
  - **动态权限**（8.0+）：运行时定义，存入 `mysql.global_grants` 表，可由插件注册。表 8.3 列出（CONNECTION_ADMIN/BACKUP_ADMIN/BINLOG_ADMIN/REPLICATION_APPLIER/ROLE_ADMIN/SESSION_VARIABLES_ADMIN/SET_ANY_DEFINER/SYSTEM_USER/... 等）。
- **GRANT/REVOKE**（§15.7.1，PDF 2782）：`GRANT ... ON level TO ... [WITH GRANT OPTION]`；`REVOKE` 撤销。MySQL 与标准 SQL 差异：删表**不会**自动撤销表权限，须显式 `REVOKE`（PDF 标准兼容性章节）。
- **角色（8.0+）**（§8.2.10，PDF 1181）：
  - `CREATE ROLE`/`DROP ROLE` 创建/删除角色；角色名同账户名格式 `user@host`，但**用户部分不可为空**。
  - `GRANT role TO user` 授予；`SET DEFAULT ROLE` 设定登录默认激活角色；`SET ROLE` 在会话内切换激活角色。
  - `mandatory_roles` 系统变量定义强制角色；`activate_all_roles_on_login` 登录时自动激活全部已授予角色。
  - `CURRENT_ROLE()` 返回当前激活角色。
- **SUPER 弃用 → 动态权限**（§8.2.2 "Migrating Accounts from SUPER to Dynamic Privileges"）：SUPER 静态权限被弃用，其各项能力拆分至 BINLOG_ADMIN/CONNECTION_ADMIN/SESSION_VARIABLES_ADMIN/SYSTEM_VARIABLES_ADMIN/GROUP_REPLICATION_ADMIN 等动态权限。
- **PROXY 权限**（§8.2.3 proxies_priv，PDF 1161）：代理账户以被代理账户身份认证；`PROXY` 可经 `WITH GRANT OPTION` 传播。root 初始可对 `''@''` 授 PROXY。
- **权限变更生效**（§8.2.13，PDF 1197）：服务器启动时将 grant 表读入内存；`GRANT/REVOKE` 立即更新内存；直接改表需 `FLUSH PRIVILEGES`（8.4 新增 `FLUSH_PRIVILEGES` 动态权限专门限此语句，RELOAD 仍向后兼容）。
- **partial revokes**（§8.2.12，PDF 1191）：`REVOKE ... ON db.* FROM user` 可对全局已授予权限做库级部分撤销，`partial_revokes` 系统变量控制启用。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[privilege-role](../factors/privilege-role.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（权限不足 → **1044 / 1142**）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 权限层级 | GLOBAL / DB / TABLE / COLUMN / ROUTINE / PROXY | §8.2.2 |
| 静态 vs 动态 | 静态 / 动态 | §8.2.2 表 8.2/8.3 |
| 角色激活 | SET ROLE / SET DEFAULT ROLE / mandatory / activate_all_roles_on_login | §8.2.10 |
| GRANT OPTION 传播 | 有 / 无 WITH GRANT OPTION | GRANT |
| PROXY 代理链 | 直接授 / 代理授 / 不可传播 | §8.2.3 proxies_priv |
| partial revoke | 启用 / 禁用 | §8.2.12 |
| 变更生效路径 | GRANT/REVOKE 内存即时 / FLUSH PRIVILEGES | §8.2.13 |
| 权限不足 SQLSTATE | 1044（库级拒绝）/ 1142（表/列命令拒绝） | 错误码表 |

## 3. 等价类与期望行为

### 3.1 权限层级覆盖矩阵

| 因子组合 | 等价类 | 代表场景 | 期望 |
|---------|--------|---------|------|
| GLOBAL `*.*` SELECT | EC1 全局权限 | 任意库表 SELECT | 通过 |
| DB `db.*` SELECT | EC2 库级权限 | 仅该库 SELECT | 通过；跨库 **1044** |
| TABLE `db.t` SELECT | EC3 表级权限 | 仅该表 | 通过；同库他表 **1142** |
| COLUMN `(c1,c2)` SELECT | EC4 列级权限 | SELECT c1 | 通过；SELECT c3 **1142** |
| ROUTINE EXECUTE | EC5 例程级 | CALL proc | 通过；无权限 **1044** |
| PROXY `''@''` | EC6 代理认证 | 代理登录被代理账户 | 通过（被代理身份） |

### 3.2 静态 vs 动态权限

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| 静态 SELECT 全局 | EC1 静态全局 | SELECT 任意表 | 通过 |
| 动态 CONNECTION_ADMIN | EC2 动态权限 | KILL 他会话 | 有则通过；无 **1044** |
| SUPER（弃用路径） | EC3 SUPER 替代 | 8.0+ 应改用动态权限 | SUPER 仍可工作但告警迁移 |
| 动态权限未注册插件 | EC4 插件未加载 | 插件卸载后 GRANT 该权限 | **失败**（权限不存在） |

### 3.3 角色授予与激活

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| GRANT role 但未激活 | EC1 默认未激活 | 会话内使用 role 权限 | **1044**（权限不可用） |
| SET DEFAULT ROLE | EC2 默认激活 | 登录即生效 | 通过 |
| SET ROLE role | EC3 会话激活 | 当前会话可用 role 权限 | 通过 |
| SET ROLE NONE | EC4 全部取消 | 撤销激活 | 角色权限 **1044** |
| SET ROLE ALL | EC5 激活全部已授 | 全部角色权限 | 通过 |
| mandatory_roles | EC6 强制角色 | 不可 REVOKE/DROP | REVOKE/DROP **失败** |
| activate_all_roles_on_login=ON | EC7 自动激活 | 登录即全激活 | 通过 |
| 角色名用户部分为空 | EC8 非法角色名 | CREATE ROLE ''@'%' | **语法错误** |

### 3.4 WITH GRANT OPTION 传播

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| A 授 B 权限 + GRANT OPTION，B 授 C | EC1 可传播 | B GRANT ... TO C | 通过 |
| A 授 B 权限无 GRANT OPTION，B 授 C | EC2 不可传播 | B GRANT ... TO C | **1044**（无授权能力） |
| PROXY + WITH GRANT OPTION | EC3 代理传播 | 代理账户授 PROXY 给他人 | 通过（proxies_priv.With_grant=1） |

### 3.5 partial revokes

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| 全局 SELECT + 库级 REVOKE SELECT | EC1 部分撤销 | 该库 SELECT | **1142/1044**；他库仍通过 |
| partial_revokes=OFF 且存在部分撤销 | EC2 强制开启 | 系统变量自动 ON | 行为同 EC1 |
| 删除全部 partial revoke | EC3 清理 | partial_revokes 回退 OFF | 全局权限恢复全覆盖 |

### 3.6 权限不足等价类（oracle 关注）

| 因子 | 等价类 | 代表 | 期望 SQLSTATE |
|------|--------|------|--------------|
| 库级权限缺失 | EC1 全局拒绝 | 无权限访问库 | **1044** ER_ACCESS_DENIED_ERROR |
| 表/列命令拒绝 | EC2 对象拒绝 | 无 SELECT 查表 | **1142** ER_TABLEACCESS_DENIED_ERROR |
| 动态权限缺失 | EC3 管理拒绝 | 无 BINLOG_ADMIN | **1044** |

## 4. 边界值

- 列级权限组合：多列中部分有权限、部分无 → SELECT 投影列缺失权限列触发 1142。
- 角色激活态切换：存储例程体内 `SET ROLE` 改变激活态，与 definer 权限交互边界。
- partial revoke 跨主机：`user@host` 的 partial revoke 仅对匹配主机生效。
- 动态权限插件生命周期：运行时注册/注销与 GRANT 一致性边界。
- `FLUSH PRIVILEGES` 权限拆分：8.4 下 FLUSH_PRIVILEGES vs RELOAD 能力边界。

## 5. 组合覆盖建议

- **层级 × 静态/动态 × 角色 × GRANT OPTION**：核心矩阵。**必测危险组合**：
  - 角色已授但未激活 → 1044（EC1 of §3.3，sqlancer 易误判为 oracle 假阳性）。
  - 列级权限部分缺失 → 1142（EC2 of §3.6）。
  - partial revoke 后该库访问被拒而他库通过（EC1 of §3.5）。
  - SUPER 弃用路径与动态权限替代等价性（EC3 of §3.2）。
- **生成器约束**：随机产出 `SET ROLE` 须与已授予角色集合一致；产出 `GRANT ... WITH GRANT OPTION` 传播链须闭合。
- **PROXY 认证链**：proxies_priv.With_grant 传播回归点。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | 引入角色（CREATE ROLE/SET ROLE）、动态权限体系、SUPER 弃用迁移 | 角色激活语义；动态权限 GRANT/REVOKE；SUPER→动态等价性 |
| 8.2 | 新增 SET_ANY_DEFINER / ALLOW_NONEXISTENT_DEFINER；SET_USER_ID 弃用后移除 | definer 权限边界；SET_USER_ID 语法错误 |
| 8.4 | 新增 FLUSH_PRIVILEGES、OPTIMIZE_LOCAL_TABLE 动态权限；TRANSACTION_GTID_TAG | 8.4 新权限授权与 RELOAD/SYSTEM_USER 自动迁移 |

## 7. 关联命令

- `references/account-management.md`（CREATE USER / GRANT / REVOKE / CREATE ROLE / DROP ROLE / SET ROLE / SET DEFAULT ROLE / ALTER USER）
- `references/replication-statements.md`（REPLICATION SLAVE / REPLICATION CLIENT / BINLOG_ADMIN / REPLICATION_APPLIER 等复制相关权限）
- 错误码：1044 ER_ACCESS_DENIED_ERROR / 1142 ER_TABLEACCESS_DENIED_ERROR（见 `equivalence-classes/sqlstate-expectation.md`）

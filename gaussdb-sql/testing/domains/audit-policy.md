# 审计策略 / AUDIT POLICY

> 官方章节：GaussDB SQL参考 7.12.9.11 CREATE AUDIT POLICY / 7.12.7.3 ALTER AUDIT POLICY /
> 7.12.10.6 DROP AUDIT POLICY；系统视图 GS_AUDITING_POLICY[_ACCESS/_PRIVILEGES/_FILTERS]。
> **适配模型**：GaussDB 特有域（非 PG 同构）。统一审计策略，按权限审计（PRIVILEGES）与访问审计（ACCESS）分两类，
> 配合资源标签（LABEL）与 FILTER 限定生效范围。

> **风险评分**：变更率 2/5 × 缺陷密度 2/5 = 4/25（低）

## 1. 特性语义

GaussDB 统一审计策略（AUDIT POLICY）在数据库执行指定操作时记录审计日志。关键事实
（GaussDB SQL参考 7.12.9.11 / 7.12.7.3）：

- **执行权限**：策略的创建与维护受管理员权限控制，只有 poladmin / sysadmin / 初始用户有权执行。
- **生效前提**：在创建策略之前需确认已打开安全开关——GUC `enable_security_policy=on`，策略才生效。
- **审计分类**：
  - **权限审计（privilege_audit）**：`PRIVILEGES { DDL | ALL } [ ON LABEL(label[, ...]) ]`，
    审计 DDL 类操作。DDL 取值：`ALTER | ANALYZE | COMMENT | CREATE | DROP | GRANT | REVOKE | SET | SHOW`
    （`ANALYZE` 取值时 `ANALYZE`/`VACUUM` 均被审计）。
  - **访问审计（access_audit）**：`ACCESS { DML | ALL } [ ON LABEL(label[, ...]) ]`，
    审计 DML 类操作。DML 取值：`COPY | DEALLOCATE | DELETE | EXECUTE | INSERT | PREPARE | REINDEX | SELECT | TRUNCATE | UPDATE`。
  - `ALL` 在 PRIVILEGES 上下文指全部 DDL；在 ACCESS 上下文指全部 DML。
- **资源标签（LABEL）**：可选 `ON LABEL(...)` 限定审计作用于带标签的资源（表/列等）；省略则不限资源。
- **FILTER 限定**：`FILTER ON { APP | ROLES | IP }` 限定策略只对特定客户端应用/角色/IP 生效；可多类型组合。
- **ENABLE/DISABLE**：策略可整体启用/禁用；省略默认 ENABLE。
- **唯一性与 IF NOT EXISTS**：策略名需唯一；可用 `IF NOT EXISTS` 避免重复创建报错。
- **ALTER 操作**：ADD/REMOVE 审计子句、MODIFY filter_group、DROP FILTER、COMMENTS、ENABLE/DISABLE。
- **系统视图**：管理员可查 GS_AUDITING_POLICY / GS_AUDITING_POLICY_ACCESS / GS_AUDITING_POLICY_PRIVILEGES /
  GS_AUDITING_POLICY_FILTERS 获取已建策略；`SHOW audit_directory` 查看审计日志存放位置。
- **DATABASE LINK 注意**：经 DATABASE LINK 的请求，过滤判定以实际服务端 IP/角色为准。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[privilege-role](../factors/privilege-role.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 执行角色 | poladmin / sysadmin / 初始用户 / 普通角色 | 7.12.9.11 注 |
| 审计类型 | privilege_audit（DDL）/ access_audit（DML）/ 组合 | 7.12.9.11 |
| DDL 取值 | ALTER/ANALYZE/COMMENT/CREATE/DROP/GRANT/REVOKE/SET/SHOW/ALL | 7.12.9.11 |
| DML 取值 | COPY/DEALLOCATE/DELETE/EXECUTE/INSERT/PREPARE/REINDEX/SELECT/TRUNCATE/UPDATE/ALL | 7.12.9.11 |
| LABEL 作用域 | 无 LABEL / 单 LABEL / 多 LABEL | ON LABEL 子句 |
| FILTER 类型 | APP / ROLES / IP / 组合 / 无 | filter_group_clause |
| FILTER 值 | 单值 / 多值 / IP 段（CIDR） | 7.12.9.11 示例 |
| 策略开关 | ENABLE / DISABLE | CREATE/ALTER |
| GUC 开关 | enable_security_policy=on/off | 7.12.9.11 注 |
| IF NOT EXISTS | 有 / 无 | CREATE 语法 |
| ALTER 动作 | ADD / REMOVE / MODIFY filter / DROP FILTER / COMMENTS / ENABLE/DISABLE | 7.12.7.3 |
| 触发操作 vs 策略 | 命中审计操作 / 未命中 | 7.12.9.11 |
| 触发角色 vs FILTER | 命中 FILTER / 未命中 FILTER | 7.12.9.11 示例 |

## 3. 等价类与期望行为

### 3.1 ADD filter / REMOVE filter / MODIFY

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| ALTER ADD PRIVILEGES (DROP) | EC1 增补权限审计 | 已有 CREATE 策略，ADD DROP | DROP 操作也被审计 |
| ALTER REMOVE PRIVILEGES (DROP) | EC2 移除权限审计 | 移除 DROP | DROP 操作不再审计 |
| ALTER ADD ACCESS (SELECT) | EC3 增补访问审计 | 已有 INSERT 策略，ADD SELECT | SELECT 也被审计 |
| ALTER REMOVE ACCESS (SELECT) | EC4 移除访问审计 | 移除 SELECT | SELECT 不再审计 |
| ALTER MODIFY (FILTER ON ROLES(...)) | EC5 修改过滤 | 改 FILTER 角色 | 按新角色过滤生效 |
| ALTER DROP FILTER | EC6 移除过滤 | DROP FILTER | 变为全用户生效 |
| ALTER COMMENTS '...' | EC7 改注释 | 改 COMMENTS | GS_AUDITING_POLICY 注释更新 |
| ALTER ADD 不存在策略（IF EXISTS） | EC8 IF EXISTS 行为 | ALTER IF EXISTS 不存在策略 | 静默不报错（IF EXISTS）|

### 3.2 ENABLE / DISABLE

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| CREATE ... ENABLE（默认） | EC1 默认启用 | 省略 ENABLE | polenabled=t，审计生效 |
| CREATE ... DISABLE | EC2 创建即禁用 | 显式 DISABLE | polenabled=f，不审计 |
| ALTER ... ENABLE | EC3 启用 | DISABLE 后 ENABLE | 恢复审计 |
| ALTER ... DISABLE | EC4 禁用 | ENABLE 后 DISABLE | 停止审计 |
| DISABLE + 触发操作 | EC5 禁用不审计 | 禁用后执行 DDL/DML | 不记录审计 |
| GUC off + 策略 ENABLE | EC6 GUC 关闭 | GUC off | 策略不生效（不审计）|

### 3.3 权限审计（PRIVILEGES DDL/ALL）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| PRIVILEGES CREATE | EC1 单 DDL 审计 | 执行 CREATE | 审计记录 |
| PRIVILEGES CREATE + 执行 DROP | EC2 未命中 DDL | 策略只审 CREATE，执行 DROP | 不审计（除非 ALL）|
| PRIVILEGES ALL | EC3 全 DDL 审计 | 任意 DDL | 全部审计 |
| PRIVILEGES ANALYZE | EC4 ANALYZE/VACUUM | 执行 ANALYZE 或 VACUUM | 均审计 |
| PRIVILEGES CREATE ON LABEL(adt_lb0) | EC5 标签限定 | 命中标签资源 CREATE | 审计；非标签资源不审计 |

### 3.4 访问审计（ACCESS DML/ALL）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| ACCESS SELECT ON LABEL(...) | EC1 单 DML 审计 | 命中标签 SELECT | 审计记录 |
| ACCESS SELECT + 执行 INSERT | EC2 未命中 DML | 策略只审 SELECT | INSERT 不审计（除非 ALL）|
| ACCESS ALL | EC3 全 DML 审计 | 任意 DML | 全部审计 |
| ACCESS 多 DML 组合 | EC4 多 DML 列表 | SELECT,INSERT,DELETE ON LABEL | 三类均审计 |
| ACCESS ON LABEL + 非标签资源 | EC5 标签限定 | 非标签资源 DML | 不审计 |

### 3.5 条件过滤（FILTER）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| FILTER ON ROLES(dev_audit) | EC1 角色命中 | dev_audit 执行操作 | 审计 |
| FILTER ON ROLES + 非目标角色 | EC2 角色未命中 | 其他角色执行 | 不审计 |
| FILTER ON APP(gsql) | EC3 应用命中 | gsql 客户端操作 | 审计 |
| FILTER ON IP('10.20.30.40','127.0.0.0/24') | EC4 IP 命中/段匹配 | 命中 IP / CIDR 内 | 审计；CIDR 外不审计 |
| FILTER 多类型组合（ROLES+APP+IP） | EC5 组合 AND | 三者全命中 | 审计；任一不命中不审计 |
| 无 FILTER | EC6 全用户生效 | 任意角色操作 | 审计 |

### 3.6 权限与开关

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| 普通角色 CREATE AUDIT POLICY | EC1 权限拒绝 | 普通角色建策略 | **权限错误**（归 B）|
| poladmin/sysadmin CREATE | EC2 权限通过 | 管理员建策略 | 成功 |
| enable_security_policy=off | EC3 GUC 关闭 | 策略存在但不生效 | 不审计 |
| 策略 DISABLE | EC4 策略关闭 | DISABLE 后操作 | 不审计 |
| IF NOT EXISTS + 重名 | EC5 去重 | 已存在同名再 CREATE IF NOT EXISTS | 静默不报错 |
| 无 IF NOT EXISTS + 重名 | EC6 重名报错 | 已存在同名再 CREATE | **错误**（归 B）|

## 4. 边界值

- `ANALYZE` 取值边界：是否覆盖 `VACUUM`（GaussDB 注：覆盖）。
- `ALL` 在 PRIVILEGES vs ACCESS 上下文的差异（前者全 DDL，后者全 DML）。
- FILTER IP CIDR 边界：`127.0.0.0/24` 的 .0 / .255 命中判定。
- 多 DML 列表去重 / 顺序无关性。
- LABEL 引用不存在的资源 / 跨 schema 资源。
- 策略名长度 63 字符上限 / 大小写折叠 / 双引号保留大小写。
- 审计日志存放位置（`SHOW audit_directory`）边界。
- ALTER IF EXISTS 对不存在策略的静默行为。
- DATABASE LINK 场景：过滤判定以服务端 IP/角色为准。

## 5. 组合覆盖建议

- **审计类型 × 取值 × FILTER 命中**：核心矩阵。**必测危险组合**：
  - `PRIVILEGES CREATE + 执行 DROP`（EC2 §3.3，未命中不审计，**审计遗漏点**）。
  - `ACCESS SELECT + 执行 INSERT`（EC2 §3.4，未命中不审计）。
  - `FILTER 多类型组合 AND`（EC5 §3.5，任一不命中不审计）。
  - `GUC off / 策略 DISABLE` → 不审计（EC6 §3.2 / EC3 §3.6，**开关关闭审计失效**）。
  - `普通角色建策略` → 权限错误（EC1 §3.6）。
  - `ANALYZE 取值覆盖 VACUUM`（EC4 §3.3，语义边界）。
  - `重名 + IF NOT EXISTS` vs `重名无 IF NOT EXISTS`（EC5/EC6 §3.6）。
- **生成器约束**：sqlancer GaussDB provider 不应断言"有策略即有审计记录"——须校验 FILTER 命中与开关状态；
  审计日志属工具层（C 类），oracle 等价变形不应依赖审计记录。
- **ALTER × 策略组合**：ADD/REMOVE/MODIFY/DROP FILTER 后审计行为一致性回归。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| GaussDB V2.0-8.x | AUDIT POLICY 基线（PRIVILEGES DDL ×9 + ACCESS DML ×10 + FILTER 三类型）| DDL/DML 取值覆盖 + FILTER |
| 见 `version-delta/gaussdb-changelog.md` | 后续版本审计取值增减 | 待提炼 |

## 7. 关联命令

- [references/ddl-syntax.md](../../references/ddl-syntax.md)（CREATE / ALTER / DROP AUDIT POLICY；CREATE RESOURCE LABEL）
- 系统视图：GS_AUDITING_POLICY / GS_AUDITING_POLICY_ACCESS / GS_AUDITING_POLICY_PRIVILEGES / GS_AUDITING_POLICY_FILTERS

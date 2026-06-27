# 数据脱敏 / MASKING POLICY

> 官方章节：GaussDB SQL参考 7.12.9.29 CREATE MASKING POLICY / 7.12.7.18 ALTER MASKING POLICY /
> 7.12.10.22 DROP MASKING POLICY；系统视图 12.2.12 GS_MASKING_POLICY[_ACTIONS/_FILTERS] / 12.3.9.1 GS_MASKING。
> **适配模型**：GaussDB 特有域（非 PG 同构）。基于资源标签（RESOURCE LABEL）列级应用，按 FILTER 限定生效范围。
> **脱敏函数命名说明**：本域 §3 按脱敏强度归类（全脱敏 / 部分脱敏 / 字符脱敏），对应 GaussDB 实际函数名见 §1 函数表。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

GaussDB 数据脱敏通过 MASKING POLICY 对带资源标签（LABEL）的列在查询返回时实施数据变形，
对 SQL 透明（查询不改变，结果被脱敏）。关键事实（GaussDB SQL参考 7.12.9.29 / 7.12.7.18）：

- **执行权限**：只有 poladmin / sysadmin / 初始用户可执行 CREATE/ALTER/DROP MASKING POLICY。
- **生效前提**：需安全开关打开——GUC `enable_security_policy=on`，脱敏策略才生效。
- **作用对象**：列级。通过 `CREATE RESOURCE LABEL ... ADD COLUMN(table.col)` 标签化列，
  再 `CREATE MASKING POLICY <fn> ON LABEL(label_name)` 将脱敏函数绑定到该标签覆盖的列。
- **FILTER 限定**：`FILTER ON { APP | ROLES | IP }` 限定策略只对特定客户端应用/角色/IP 生效；
  省略 FILTER 表示对所有用户生效。FILTER 可多类型组合（逗号分隔）。
- **ENABLE/DISABLE**：策略可整体启用/禁用；省略默认 ENABLE。
- **策略组合**：同一列可被多个 policy 覆盖（不同标签/不同函数）；ALTER 支持 ADD/REMOVE/MODIFY 单个 masking_action。
- **系统视图**：GS_MASKING_POLICY（策略元信息）、GS_MASKING_POLICY_ACTIONS（脱敏动作）、
  GS_MASKING_POLICY_FILTERS（过滤条件）可查询已建策略。
- **DATABASE LINK 注意**：经 DATABASE LINK 的请求，过滤判定以实际服务端 IP/角色为准。

### 脱敏函数表（GaussDB 预置）

| 类别（本域归类） | GaussDB 函数 | 行为 |
|-----------------|-------------|------|
| 全脱敏 | `maskall` | 字符串/数字类型值全替换为 x（数字类型为默认值） |
| 部分脱敏 | `randommasking` | 字符串/数字类型值随机化，每次不同 |
| 部分脱敏 | `shufflemasking` | 字符串类型值打乱字符顺序 |
| 部分脱敏 | `alldigitsmasking` | 数字字符脱敏 |
| 部分脱敏 | `regexpmasking(pattern, repl, start, end)` | 按正则替换指定区间 |
| 字符脱敏 | `creditcardmasking` | 信用卡号格式（含 `-`），末尾 4 位保留，其余 x |
| 字符脱敏 | `basicemailmasking` | 邮箱 @ 前部分替换为 x |
| 字符脱敏 | `fullemailmasking` | 邮箱 @ 与 dot 之间全替换为 x |

## 2. 测试因子

> **共用因子**（见 `factors/`）：[privilege-role](../factors/privilege-role.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 执行角色 | poladmin / sysadmin / 初始用户 / 普通角色 | 7.12.9.29 注 |
| 脱敏函数 | maskall / randommasking / shufflemasking / alldigitsmasking / regexpmasking / creditcardmasking / basicemailmasking / fullemailmasking | 7.12.9.29 |
| 脱敏强度类别 | 全脱敏 / 部分脱敏 / 字符脱敏 | 本域归类 |
| 作用列数据类型 | text / int / 信用卡格式 / 邮箱格式 / 数字串 | 7.12.9.29 示例 |
| LABEL 作用域 | 单列 / 多列（同标签） | CREATE RESOURCE LABEL |
| FILTER 类型 | APP / ROLES / IP / 组合 / 无（全用户） | policy_filter_clause |
| FILTER 值 | 单值 / 多值 / IP 段（CIDR） | 7.12.9.29 示例 |
| 策略开关 | ENABLE / DISABLE | CREATE/ALTER |
| GUC 开关 | enable_security_policy=on/off | 7.12.9.29 注 |
| 策略数 | 1 / 多（同列多 policy） | ALTER ADD |
| ALTER 动作 | ADD / REMOVE / MODIFY masking_action | 7.12.7.18 |
| ALTER FILTER | MODIFY FILTER / DROP FILTER | 7.12.7.18 |
| 查询角色 vs FILTER | 命中 FILTER / 未命中 FILTER | 7.12.9.29 示例 |

## 3. 等价类与期望行为

### 3.1 全脱敏（maskall）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| maskall + text 列 + 命中 FILTER | EC1 全 x 化 | `SELECT col1` → `xxxxxxxxxx` | 原长度 x 串 |
| maskall + int 列 | EC2 数字默认值 | `SELECT col1` | 数字类型默认值 |
| maskall + 未命中 FILTER 角色 | EC3 不脱敏 | 非目标角色查询 | 返回原值 |
| maskall + DISABLE | EC4 策略关闭 | 查询 | 返回原值 |
| maskall + GUC off | EC5 GUC 关闭 | 查询 | 返回原值（策略不生效）|

### 3.2 部分脱敏（randommasking / shufflemasking / alldigitsmasking / regexpmasking）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| randommasking + text | EC1 随机化 | `SELECT col2` → `0e8612d9a` | 每次不同随机串，同长度 |
| randommasking 两次查询 | EC2 非确定性 | 连续 SELECT col2 | 两次结果不同 |
| shufflemasking + text | EC3 字符打乱 | `SELECT col6` | 字符顺序打乱，字符集不变 |
| alldigitsmasking + 数字串 | EC4 数字脱敏 | 数字字符变形 | 数字位被脱敏 |
| regexpmasking('[\d+]','*',2,9) | EC5 区间正则替换 | `SELECT col7` → `48**-****-*545-2525` | 指定区间字符替换 |
| 部分脱敏 + 未命中 FILTER | EC6 不脱敏 | 非目标角色 | 返回原值 |

### 3.3 字符脱敏（creditcardmasking / basicemailmasking / fullemailmasking）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| creditcardmasking + 信用卡号 | EC1 末 4 位保留 | `1234-4567-7890-0123` → `xxxx-xxxx-xxxx-0123` | 仅末 4 位可见 |
| basicemailmasking + 邮箱 | EC2 @ 前脱敏 | `abc@huawei.com` → `xxx@huawei.com` | @ 前替换为 x |
| fullemailmasking + 邮箱 | EC3 全邮箱脱敏 | `abc@huawei.com` → `xxx@xxxxxx.com` | @ 与 dot 间也脱敏 |
| 字符脱敏 + 非匹配格式 | EC4 不匹配原样 | 非邮箱/非信用卡字符串 | 行为按函数定义（可能原样）|

### 3.4 条件过滤（FILTER）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| FILTER ON ROLES(dev_mask, bob_mask) | EC1 角色命中 | dev_mask 查询 | 脱敏 |
| FILTER ON ROLES + 非目标角色 | EC2 角色未命中 | 其他角色查询 | 返回原值 |
| FILTER ON APP(gsql) | EC3 应用命中 | gsql 客户端 | 脱敏 |
| FILTER ON IP('172.31.17.160','127.0.0.0/24') | EC4 IP 命中/段匹配 | 命中 IP / CIDR 内 | 脱敏；CIDR 外原值 |
| FILTER 多类型组合 | EC5 组合 AND | ROLES+APP+IP 同时 | 全部命中才脱敏 |
| 无 FILTER | EC6 全用户生效 | 任意角色 | 脱敏 |
| ALTER ... MODIFY (FILTER ON ROLES(...)) | EC7 动态改 FILTER | ALTER 后查询 | 按新 FILTER 生效 |
| ALTER ... DROP FILTER | EC8 移除 FILTER | ALTER 后查询 | 变为全用户生效 |

### 3.5 列级应用与策略组合

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| 单 LABEL 单列 + 单 policy | EC1 单列脱敏 | col1 脱敏 | 仅 col1 变形 |
| 单 LABEL 多列 + 单 policy | EC2 多列同标签 | col1,col2 同标签 | 两列均按同函数脱敏 |
| 同列多 policy（不同函数）| EC3 多策略叠加 | ADD 第二个函数 | 按 GaussDB 多 policy 解析规则 |
| ALTER ADD masking_action | EC4 增量添加 | 新标签列脱敏 | 新列生效 |
| ALTER REMOVE masking_action | EC5 增量移除 | 移除某函数 | 该列恢复原值 |
| ALTER MODIFY masking_action | EC6 修改函数 | 换脱敏函数 | 按新函数脱敏 |

### 3.6 权限与开关

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| 普通角色 CREATE MASKING POLICY | EC1 权限拒绝 | 普通角色建策略 | **权限错误**（归 B）|
| poladmin/sysadmin CREATE | EC2 权限通过 | 管理员建策略 | 成功 |
| enable_security_policy=off | EC3 GUC 关闭 | 策略存在但不生效 | 查询返回原值 |
| 策略 DISABLE | EC4 策略关闭 | ALTER DISABLE 后查询 | 返回原值 |

## 4. 边界值

- regexpmasking 参数边界：pattern 非法 / start>end / end 超出字符串长度。
- maskall 对 NULL / 空串 / 超长字符串的行为。
- randommasking 确定性边界：同会话多次查询结果应不同（非确定性验证）。
- IP CIDR 边界：`127.0.0.0/24` 边界 IP（.0 / .255）是否命中。
- 同列多 policy 冲突：不同函数叠加时以哪个为准（GaussDB 解析顺序）。
- LABEL 引用不存在的列 / 跨 schema 列 / 系统表列。
- 策略名长度 63 字符上限 / 大小写折叠 / 双引号保留大小写。
- DATABASE LINK 场景：过滤判定以服务端 IP/角色为准的边界。

## 5. 组合覆盖建议

- **脱敏函数 × 列数据类型 × FILTER 命中**：核心矩阵。**必测危险组合**：
  - `maskall + int 列`（EC2 §3.1，数字默认值边界）。
  - `randommasking 两次查询结果不同`（EC2 §3.2，非确定性，**TLP/NoREC oracle 须排除脱敏列**）。
  - `FILTER ON IP CIDR 边界`（EC4 §3.4，.0/.255 命中判定）。
  - `GUC off / 策略 DISABLE` → 原值（EC5 §3.1 / EC4 §3.6，**oracle 假阳性源：开关关闭时脱敏失效，结果与启用时不同**）。
  - `普通角色建策略` → 权限错误（EC1 §3.6）。
- **生成器约束**：sqlancer GaussDB provider 生成含脱敏列的查询时，须确认 GUC/策略状态；
  NoREC/TLP oracle 对脱敏列的等价变形须排除（脱敏非确定性破坏等价）。
- **ALTER × 策略组合**：ADD/REMOVE/MODIFY 后查询结果一致性回归。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| GaussDB V2.0-8.x | MASKING POLICY 基线（8 预置脱敏函数 + FILTER）| 8 函数行为 + FILTER 三类型 |
| 见 `version-delta/gaussdb-changelog.md` | 后续版本脱敏函数增减 | 待提炼 |

## 7. 关联命令

- [references/ddl-syntax.md](../../references/ddl-syntax.md)（CREATE / ALTER / DROP MASKING POLICY；CREATE RESOURCE LABEL）
- 系统视图：GS_MASKING_POLICY / GS_MASKING_POLICY_ACTIONS / GS_MASKING_POLICY_FILTERS / GS_MASKING

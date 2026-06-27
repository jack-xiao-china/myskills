# 逻辑复制（Logical Replication）

> 官方章节：Ch 29 Logical Replication（出版/订阅模型，PDF 17661/24616 行起）、
> Ch 47 Logical Decoding；命令 CREATE/ALTER PUBLICATION/SUBSCRIPTION。

> **风险评分**：变更率 4/5 × 缺陷密度 3/5 = 12/25（中高）

## 1. 特性语义

出版者（publisher，`CREATE PUBLICATION`）→ 订阅者（subscriber，`CREATE SUBSCRIPTION`），
通过**逻辑复制槽（replication slot）** + **输出插件（output plugin，默认 `pgoutput`）** 传输
行级变更（INSERT/UPDATE/DELETE/TRUNCATE）。

关键事实（PDF 24639 / 24643 / 18947 / 25448 / 1969）：
- 订阅表列**按名匹配**，顺序无需一致；类型可不同（**文本表示**可转即可，如 int→bigint）；
  目标表可有额外列（用默认值填充）。**二进制模式更严格**（`binary` 选项）。
- 复制槽由 `CREATE SUBSCRIPTION` 自动创建/`DROP SUBSCRIPTION` 自动删除；可手动分离操作。
- 大事务流：`streaming` 选项；`debug_logical_replication_streaming`（immediate/buffered）；
  `logical_decoding_work_mem` 控制序列化阈值。
- **生成列**：仅 stored 生成列可复制（`publish_generated_columns` 或列清单，PDF 1969）。
- **RLS 交互**：订阅 owner 若受 RLS 约束，**无视策略是否拒绝**，复制 INSERT/UPDATE/DELETE
  均触发**复制冲突**（PDF 25448）。
- 订阅以**订阅 owner 权限**执行；目标表权限失败 → 复制冲突。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[privilege-role](../factors/privilege-role.md) · [isolation-level](../factors/isolation-level.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（RLS×复制冲突归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 发布内容 | 表 / 全库 / 列清单 / 行过滤（WHERE）| CREATE PUBLICATION |
| 发布操作 | insert/update/delete/truncate 组合 | publish 选项 |
| 订阅选项 | streaming / binary / copy_data / enabled | CREATE SUBSCRIPTION |
| 复制槽 | 自动 / 手动 / 丢失 | Ch 29 |
| 输出插件 | pgoutput / 自定义 | Ch 47 |
| 列映射 | 名匹配 / 顺序不同 / 类型不同 | Ch 29 |
| 生成列 | stored 复制 / virtual 不复制 | Ch 29 |
| RLS | 订阅 owner 受/不受约束 | PDF 25448 |
| 冲突类型 | 权限失败 / FK / 唯一 / RLS | Ch 29 |
| 双向/级联 | 单向 / 双向 / 级联 | Ch 29 |

## 3. 等价类与期望行为

### 3.1 列映射等价类（PDF 24639）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 列序 | EC1 顺序不同 | pub(a,b) sub(b,a) | 按名复制成功 |
| 类型 | EC2 文本兼容 | int→bigint | 成功（文本转）|
| 类型 | EC3 二进制严格 | binary 模式 int→bigint | 可能失败（二进制更严）|
| 额外列 | EC4 sub 多列 | sub 多 col3 default | 用默认值填充 |
| 缺列 | EC5 sub 缺 pub 列 | — | 报错/跳过 |

### 3.2 RLS × 复制（PDF 25448）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 订阅 owner 受 RLS | EC1 RLS 约束 | 订阅 owner 非 BYPASSRLS 且表 FORCE RLS | **复制冲突**（无视策略拒绝与否）|
| 订阅 owner 绕过 | EC2 BYPASSRLS/superuser | owner 绕过 | 正常复制 |
| 目标表权限失败 | EC3 无 INSERT 权限 | owner 无权 | 复制冲突 |

### 3.3 冲突等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 唯一冲突 | EC1 订阅侧重复 | INSERT 命中既有唯一键 | 复制停（需手动解）|
| FK 冲突 | EC2 引用不存在 | 订阅侧缺父行 | 复制停 |
| 权限冲突 | EC3 无权 | owner 无目标表权限 | 复制停 |
| RLS 冲突 | EC4 RLS 约束 | 见 §3.2 EC1 | 复制停 |

### 3.4 流式/序列化（PDF 18947）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| streaming | EC1 流式大事务 | streaming=on | 大事务流式传输 |
| buffered | EC2 达 mem 序列化 | logical_decoding_work_mem 达阈值 | 序列化后流式 |
| immediate | EC3 立即 | debug_logical_replication_streaming=immediate | 每变更即流/序列化 |

## 4. 边界值

- `max_replication_slots`、`max_logical_replication_workers`、`max_worker_processes`。
- `logical_decoding_work_mem` 阈值。
- 大事务/长事务对槽 WAL 保留的影响。

## 5. 组合覆盖建议

- **发布操作 × 列映射 × 类型模式**：必测 EC2（文本兼容）vs EC3（二进制严格）。
- **RLS × 订阅 owner × 复制冲突**：与 `rls.md` 联动，必测 §3.2 EC1（v2.7.9 关联点）。
- **streaming × buffered × work_mem**：大事务正确性回归。
- **生成列 × stored/virtual**：virtual 生成列不复制是 PG18 默认行为变更点。

## 6. 版本 delta

> 来源：`version-delta/pg18-changelog.md` §1/§2（E.4 + pg18-changelog）。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | **虚拟生成列默认**（生成列默认 VIRTUAL，影响复制：仅 stored 可复制） | `publish_generated_columns` 选项；VIRTUAL 生成列不复制；stored/virtual 混合表复制正确性 |
| PG 18 | **流式大事务**（`streaming` 选项增强） | §3.4 streaming=on 大事务流式传输；与 `logical_decoding_work_mem` 阈值联动序列化 |
| PG 18 | **OAuth 认证支持**（Ch 50 OAuth Validator Modules，订阅认证） | OAuth 令牌认证失败/过期等价类；与传统 scram/password 认证对照 |

## 7. 关联命令

- `references/`（CREATE/ALTER/DROP PUBLICATION/SUBSCRIPTION —— 复制类命令）
- `references/security-access.md`（订阅 owner 权限、RLS）
- `references/table-definition.md`（生成列 stored/virtual）

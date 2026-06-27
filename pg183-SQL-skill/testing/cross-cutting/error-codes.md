# 错误码 / SQLSTATE（Error Codes）

> 官方章节：Appendix A PostgreSQL Error Codes（PDF 第 2685 页起）。
> SQLSTATE 5 位：前 2 位 = 类（class），后 3 位 = 子类。**locale 无关，始终英文**，
> 是 v2.7.9 `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` locale 无关匹配的依据。

## 1. 特性语义

SQLSTATE 是 SQL 标准错误码体系，**不随 lc_messages 本地化**（PDF 26704："This field is
not localizable, and is always present"）。PG 用 SQLSTATE 做条件处理（PL/pgSQL
`EXCEPTION WHEN <condition>`，PDF 37345）。类（前 2 位）决定类别，应用可按类捕获。

与 sqlancer 的核心价值：**等价类的"期望行为"列应尽量落到 SQLSTATE**，
使生成器/校验器能 locale 无关地判断错误是否"预期内"。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[locale-encoding](../factors/locale-encoding.md) · [privilege-role](../factors/privilege-role.md)
> **等价类归类**：本域即 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md) 的 A/B/C 主分类源

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 类（class） | 00/01/02/08/0A/0Z/20/21/22/23/25/26/27/28/2B/34/38/39/3B/40/42/44/53/54/55/57/58/72/F0/P0 | App A |
| 子类（subclass） | 类内具体条件 | App A |
| locale | en / zh_CN / C | lc_messages |
| 错误来源 | SQL 语义 / 约束 / 权限 / 内部 / 连接 | App A |
| 预期性 | 预期（oracle 容忍）/ 非预期（oracle 假阳性）| sqlancer 语义 |

## 3. 等价类与期望行为（按类）

> 仅列测试高频类与子类。完整表见 Appendix A。

| Class | 类名 | 代表 SQLSTATE | 条件 | sqlancer 预期性 |
|-------|------|--------------|------|----------------|
| **00** | successful_completion | 00000 | 成功 | — |
| **01** | warning | 01000 / 01006 / 01P01 | 警告/特性警告 | 容忍 |
| **02** | no_data | 02000 | 零行 | 容忍 |
| **08** | connection_exception | 08003/08006 | 连接异常 | 工具层 |
| **0A** | feature_not_supported | 0A000 | 不支持特性 | **v2.7.9 容忍** |
| **0Z** | diagnostic_exception | 0Z000 | 诊断异常 | — |
| **20** | case_not_found | 20000 | CASE 无匹配 | — |
| **21** | cardinality_violation | 21000 | 子查询返回多行 | 容忍 |
| **22** | data_exception | 22003/22012/22007/22P02/22P05… | 数据异常（数值/类型/JSON） | **v2.7.9 容忍**（主要类）|
| **23** | integrity_constraint_violation | 23502/23503/23505/23514/23P01 | NOT NULL/FK/唯一/CHECK/排除 | **v2.7.9 容忍** |
| **25** | invalid_transaction_state | 25001/25P01/25P02/25P03 | 事务状态 | 容忍 |
| **26** | invalid_sql_statement_name | 26001 | 预编译语句不存在 | — |
| **27** | triggered_data_change_violation | 27000 | 触发器改数据 | — |
| **28** | invalid_authorization_specification | 28000 | 认证失败 | 工具层 |
| **2B** | dependent_objects_still_exist | 2BP01 | 依赖对象存在 | **v2.7.9 容忍** |
| **34** | invalid_cursor_name | 34000 | 游标不存在 | — |
| **38** | external_routine_exception | 38000 | 外部例程 | — |
| **3B** | savepoint_exception | 3B001 | 保存点不存在 | 容忍 |
| **40** | transaction_rollback | 40001/40P01 | 序列化失败/**死锁** | **v2.7.9 关注（mvcc）**|
| **42** | syntax_error_or_access_rule_violation | 42601/42701/42703/42704/42725/42803/42804/42809/42830/42846/42883/42P01/42P04/42P07/42P10/42P16/42P17/42P18/42P21/42P22 | 语法/对象未定义/重复/歧义/约束 | **v2.7.9 容忍（主要类）**|
| **44** | with_check_option_violation | 44000 | WITH CHECK 违反 | — |
| **53** | insufficient_resources | 53000/53100/53200/53300 | 资源不足/磁盘满 | 工具层 |
| **54** | program_limit_exceeded | 54000/54011 | 程序限制/列数超 | 容忍 |
| **55** | object_not_in_prerequisite_state | 55006/55P03 | 对象使用中/锁不可用(NOWAIT) | **v2.7.9 容忍（55006）**|
| **57** | operator_intervention | 57014 | 查询取消 | 工具层 |
| **58** | system_error | 58030/58P01/58P02 | 系统错误/IO | 工具层 |
| **72** | snapshot_failure | 72000 | 快照失败 | — |
| **F0** | configuration_file_error | F0000 | 配置错误 | — |
| **P0** | plpgsql_error | P0001/P0002/P0003 | PL/pgSQL 错误/raise/数据不存在 | — |
| **42501** | insufficient_privilege（class 42 子类）| 42501 | 权限不足/**RLS default-deny** | **v2.7.9 关注（rls）**|

## 4. 边界值

- SQLSTATE 固定 5 字符，class 2 字符。
- subclass 末位常为 PG 专有（`P` 后缀，如 22P02、40P01、42P18）。
- `OTHERS` 条件捕获除 `QUERY_CANCELED`、`ASSERT_FAILURE` 外全部（PDF 37345）。

## 5. 组合覆盖建议

- **locale × SQLSTATE × 错误文本**：核心回归点。中文 locale 下错误文本 mojibake，
  **SQLSTATE 仍稳定**——这正是 v2.7.9 用 SQLSTATE 替代文本匹配的根因（必测）。
- **类 × 预期性**：sqlancer 应按"预期/非预期"分类容忍。v2.7.9 已容忍 22/23/42/2B/55 类，
  关注点 40（mvcc）、42501（rls）。
- **等价类联动**：各域"期望 SQLSTATE"列应与本表对齐（datatypes→22、mvcc→40、
  rls→42501、indexing→42P16/55006、partitioning→23514/42P17）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 新特性可能引入新 SQLSTATE？见 `version-delta/pg18-changelog.md` | 待提炼 |

## 7. 关联命令与代码

- v2.7.9 代码：`SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES`（8 个新增：42701/42702/42710/23502/42830/42P04/55006/2BP01）
- `references/transaction-control.md`（EXCEPTION WHEN 条件处理）
- 各域"期望行为/SQLSTATE"列反查本表

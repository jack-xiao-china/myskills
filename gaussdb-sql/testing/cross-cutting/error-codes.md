# GaussDB 错误码总表（PG 派生 SQLSTATE + GaussDB 特有 + Oracle 兼容 ORA-xxxxx）

> 本文件为**跨切层**（cross-cutting）总表，非特性域。所有特性域 §3 期望 SQLSTATE 按
> [sqlstate-expectation.md](../equivalence-classes/sqlstate-expectation.md) 的 A/B/C 分类对齐；
> 本表给出**按 SQLSTATE 类的 GaussDB 行为摘要 + Oracle 兼容错误形态 + sqlancer 期望对齐**。
>
> 命令层面见 `references/`（各命令文件的错误条件段）；oracle×错误码映射见 `oracle-mapping.md` EDC_RADAR/EDC_DATA。

## 1. SQLSTATE 分类骨架（PG 派生）

GaussDB 错误码沿用 PG SQLSTATE 五位码骨架（guide §附录 A），GaussDB 自定义错误在 PG 类基础上扩展。

| 类（前两位） | 语义 | 典型码 | GaussDB 归类 | sqlancer 期望 |
|------|------|------|------|------|
| 00 | 成功 | 00000 | — | 不入期望集 |
| 01 | 警告 | 01000/01106/01107/01112/01115 | A 容忍 | 容忍（warning 不阻断） |
| 08 | 连接异常 | 08000/08003/08006 | A 容忍 | 容忍（连接层噪声） |
| 22 | 数据异常 | 22000/22004/22005/2200E/22012/22018/22021/22023 | A 容忍 | 容忍（数据值非法） |
| 23 | 完整性约束违反 | 23000/23502/23503/23505/23514 | B 关注点 | 单独等价类（CERT） |
| 25 | 无效事务状态 | 25001/25006/25P01/25P02/25P03 | B 关注点 | 事务状态等价类（见 `factors/transaction-state.md`） |
| 40 | 事务回滚 | 40001/40003 | **B 关注点** | GaussDB 无 SSI，40001 极少触发，出现即异常信号，不入容忍集 |
| 40 | 死锁 | 40P01 | B 关注点 | 死锁回归单独等价类 |
| 42 | 语法/对象 | 42000/42P01/42P02/42P04/42P06/42P07/42P10/42P11/42P17 | A 容忍（除 42P17 分区约束归 B） | 容忍语法噪声 |
| 43 | WITH CHECK 选项 | 44000 | B 关注点 | RLS WITH CHECK 违反（见 `domains/rls.md`） |
| 53 | 资源不足 | 53000/53100/53200/53300 | A 容忍 | 容忍资源噪声 |
| 54 | 程序限制 | 54000/54001/54011/54023 | A 容忍 | 容忍 |
| 55 | 对象不在先决条件状态 | 55000/55006/55P02/55P03 | B 关注点（55P03 锁不可用 NOWAIT） | NOWAIT 单独等价类 |
| 57 | 操作员干预 | 57000/57014/57P01/57P02/57P03/57P04 | A 容忍 | 容忍（取消/断连） |
| 58 | 系统错误 | 58030 | A 容忍 | 容忍 |
| 72 | 快照失败 | 72000 | B 关注点 | 快照获取失败（分布式 GTM） |
| F0 | 配置文件错误 | F0000 | A 容忍 | 容忍 |
| HV | 外部数据 | HV000/HV005/HV00A/HV00J/HV00P/HV00Q/HV00R | A 容忍 | 容忍（FDW 噪声） |
| P0 | PL/pgSQL | P0001/P0002 | B 关注点 | 自定义异常 |
| XX | 内部错误 | XX000 | C 工具层 | 容忍（断言/内部，归 C） |

## 2. GaussDB 特有错误形态

| 错误形态 | 触发场景 | 归类 | sqlancer 期望 |
|------|------|------|------|
| GAUSSDB-xxxxx（自定义码） | 分布式/存储引擎/GTM 特有错误 | B 关注点 | 单独标注；不入 PG 派生容忍集 |
| 分布式 2PC 悬挂 | PREPARE 后节点宕机 | B 关注点 | crash-variant 覆盖（见 `domains/crash-recovery.md`） |
| Ustore undo 回滚失败 | undo 回滚段损坏 | B 关注点 | crash-variant 覆盖 |
| GTM 快照不可用 | GTM-Lite 模式下 gs_txn_snapshot 失败 | B 关注点 | 72000 等价类 |

## 3. Oracle 兼容错误形态（GaussDB-A）

GaussDB-A Oracle 兼容模式下，Oracle 派生错误以 **ORA-xxxxx** 形态或 GaussDB 自定义码呈现，单独标注归类（见 `domains/oracle-compat.md`）。

| 错误形态 | Oracle 语义 | GaussDB 归类 | sqlancer 期望 |
|------|------|------|------|
| ORA-00904 | invalid identifier | A 容忍 | 容忍（列名错） |
| ORA-00942 | table or view does not exist | A 容忍 | 容忍（对象不存在） |
| ORA-00001 | unique constraint violated | B 关注点 | 对齐 23505（CERT） |
| ORA-02290 | check constraint violated | B 关注点 | 对齐 23514（CERT） |
| ORA-01400 | cannot insert NULL | B 关注点 | 对齐 23502（CERT） |
| ORA-01031 | insufficient privileges | B 关注点 | 对齐 42501（见 `factors/privilege-role.md`） |
| ORA-01722 | invalid number | A 容忍 | 对齐 22018（类型转换，见 `domains/type-conversion.md`） |

## 4. sqlancer 期望对齐

- **A 容忍集**：22/42（除 42P17）/01/08/53/54/57 类——进 `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` 容忍总线。
- **B 关注点集**：23/25/40/43/55P03/P0/72 + 42P17/42501——单独等价类，生成器侧约束，不入容忍集。
- **C 工具层集**：XX000（内部错误）——容忍断言/内部噪声，crash-variant 单独覆盖。
- **40001 特殊**：GaussDB 无 SSI，极少触发；若高频出现 40001，应排查分布式/锁升级引起，归 B 而非 A。
- **EDC_RADAR**：覆盖已知 SQLSTATE（本表 + sqlstate-expectation B/C 类）。
- **EDC_DATA**：挖掘新 SQLSTATE/边界（含 ORA-xxxxx 形态）。

## 5. 关联

- 分类骨架：`equivalence-classes/sqlstate-expectation.md`（A/B/C 容忍/关注/工具层）
- 各域 §3 期望：按本表归类对齐
- oracle 映射：`oracle-mapping.md`（EDC_RADAR/EDC_DATA）
- 因子：`factors/input-validity.md`（合法性决定 SQLSTATE）、`factors/transaction-state.md`（25 类）、`factors/privilege-role.md`（42501）、`factors/locale-encoding.md`（locale×SQLSTATE×文本）

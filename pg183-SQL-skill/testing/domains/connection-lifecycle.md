# 连接生命周期与会话状态（Connection Lifecycle & Session State）

> 官方章节：Ch 19 Server Configuration（连接/超时 GUC）、Ch 53 系统视图（`pg_stat_activity`）、
> Appendix E PG18 Release Notes（`log_connections` 增强 / `log_lock_failures` / `%L` 前缀）。
> 命令：`SET`/`RESET`/`DISCARD ALL`/`LISTEN`/`NOTIFY`/`DEALLOCATE`/`CLOSE`/`UNLISTEN`/
> `PREPARE`/`EXECUTE`/`DECLARE`/`CONNECT`（libpq 层）/连接池（pgbouncer）。

> **风险评分**：变更率 1/5 × 缺陷密度 2/5 = 2/25（低）

## 1. 特性语义

连接生命周期指一条客户端连接从建立到断开的状态机转换，以及在此期间会话级状态（session
GUC、临时对象、监听注册、prepared statement、cursor）的持续性/重置语义。状态转换路径：
**建立 → 活跃（active）→ 空闲（idle）→ 空闲事务内（idle in transaction）→ 断开/超时**。

- **连接状态**（`pg_stat_activity.state`）：`active`/`idle`/`idle in transaction`/
  `idle in transaction (aborted)`/`fastpath function call`/`disabled`。
- **session GUC 持续性**：`SET TimeZone`/`SET DateStyle`/`SET search_path`/`SET client_encoding`
  在会话内持续，直至 `RESET`/会话结束/`DISCARD ALL`。重连后恢复默认（见
  `references/session-environment.md`）。
- **超时机制**：
  - `idle_in_transaction_session_timeout`：会话处于事务内空闲超时，触发后中止当前事务，
    SQLSTATE **25P03**（`idle_in_transaction_session_timeout`）。
  - `idle_session_timeout`：会话空闲（非事务内）超时，触发后**关闭连接**。
  - `statement_timeout`：单语句执行超时，中止语句，SQLSTATE 57014（`query_canceled`）。
  - `lock_timeout`：获取锁超时，中止语句，SQLSTATE 55P03（`lock_not_available`）。
- **重连后状态重置**：连接断开后，会话级对象与状态失效：
  - 临时表（`TEMP TABLE`）/临时 schema 整体消失。
  - `LISTEN` 注册失效（重连后需重新 `LISTEN`，`UNLISTEN` 无需调用）。
  - prepared statement（`PREPARE`/`EXECUTE`）与 named portal 失效。
  - cursor（`DECLARE`）关闭。
  - session GUC 恢复默认。
- **`DISCARD ALL`**：主动重置会话状态，等价于重连前的清理：重置所有 GUC、
  `DEALLOCATE ALL`、`UNLISTEN *`、`CLOSE ALL`、丢弃临时表、复位 `search_path`/`TimeZone`/
  `DateStyle`/`client_encoding`、清 `sequence` 缓存。是 sqlancer 测试间隔离的标准手段。
- **连接池（pgbouncer）transaction pooling**：事务级复用连接，**session 状态不跨事务**：
  - `SET`/`LISTEN`/prepared statement/临时表 在事务结束后归还连接即丢失。
  - session GUC 需在事务内 `SET LOCAL` 或 `SET`+同事务消费。
  - sqlancer 直连与经 pgbouncer 的会话状态假设不同，是工具层错误（C 类）潜在来源。
- **`pg_stat_activity`**：反映每条连接的 `state`/`wait_event_type`/`query`/`state_change`/
  `xact_start`/`backend_start`/`client_addr`，是连接状态观测主视图。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [transaction-state](../factors/transaction-state.md)（无事务 / 事务内空闲 / 事务内活跃）
> - [locale-encoding](../factors/locale-encoding.md)（client_encoding / DateStyle / TimeZone）
>
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)
> （连接/超时错误多归 C 工具层——连接断开/超时由 sqlancer 容忍集覆盖；
> `25P03` idle_in_transaction 超时归 B，需关注事务回滚一致性）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 连接状态 | 建立 / 活跃 / 空闲 / 空闲事务内 / 断开 / 超时 | Ch 53、19 |
| session GUC | TimeZone / DateStyle / search_path / client_encoding | Ch 19、references/session-environment |
| 超时类型 | idle_in_transaction_session_timeout / idle_session_timeout / statement_timeout / lock_timeout | Ch 19 |
| 重连路径 | 直连 / pgbouncer（session pooling / transaction pooling） | Ch 19、pgbouncer 文档 |
| 临时对象 | 临时表 / 临时 schema / 临时序列 | Ch 5.6 |
| prepared statement/cursor | PREPARE/EXECUTE / DECLARE/CLOSE / DEALLOCATE | Ch 14、43 |
| 监听注册 | LISTEN / NOTIFY / UNLISTEN | Ch 9.10 |
| 会话重置 | DISCARD ALL / RESET / DEALLOCATE ALL / UNLISTEN * / CLOSE ALL | Ch 14 |
| 连接观测 | pg_stat_activity.state / pg_stat_activity.wait_event_type | Ch 53 |

## 3. 等价类与期望行为

### 3.1 正常连接与 session GUC 持久性

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| session GUC 持久 | EC1 正常连接 | `SET TimeZone='UTC'; SHOW TimeZone;` | 同会话内持续返回 UTC |
| search_path 设置 | EC1 正常连接 | `SET search_path=s; SELECT ...;` | 同会话内解析到 s |
| client_encoding | EC1 正常连接 | `SET client_encoding='UTF8';` | SHOW 返回 UTF8 |
| DateStyle | EC1 正常连接 | `SET DateStyle='ISO,MDY';` | 同会话内日期格式一致 |

### 3.2 超时行为

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| idle_in_transaction 超时 | EC2 事务空闲超时 | BEGIN; <等待> → 超时 | 中止事务，SQLSTATE **25P03**（B 类） |
| idle_session 超时 | EC3 会话空闲超时 | 空闲 → 超时 | 连接关闭（无 SQLSTATE，客户端收到 EOF） |
| statement_timeout | — | 慢查询超时 | 中止语句，SQLSTATE 57014（C 类） |
| lock_timeout | — | 阻塞加锁超时 | 中止语句，SQLSTATE 55P03（C 类） |

### 3.3 断开/重连后会话状态重置

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| 断开后临时表消失 | EC4 temp 不持久 | 断开重连后查 temp 表 | 关系不存在（C 类） |
| 断开后 UNLISTEN | EC5 监听不持久 | 断开重连后 NOTIFY | 不收到通知 |
| 断开后 prepared statement | EC9 prepared 会话级 | 断开重连后 EXECUTE | prepared statement 不存在（C 类） |
| 重连后 search_path 重置 | EC8 GUC 重置 | 重连后 SHOW search_path | 恢复默认（非上次会话值） |
| 断开后 cursor 关闭 | EC9 cursor 会话级 | 断开重连后 FETCH | cursor 不存在（C 类） |

### 3.4 DISCARD ALL 主动重置

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| DISCARD ALL 重置 GUC | EC6 会话状态重置 | `SET TimeZone='UTC'; DISCARD ALL; SHOW TimeZone;` | 恢复默认 |
| DISCARD ALL 清 temp | EC6 | 创建 temp 表后 DISCARD ALL | temp 表消失 |
| DISCARD ALL 清 prepared | EC6 | PREPARE 后 DISCARD ALL；EXECUTE | prepared 不存在（C 类） |
| DISCARD ALL 清 LISTEN | EC6 | LISTEN 后 DISCARD ALL；NOTIFY | 不收到通知 |
| DISCARD ALL 清 sequence 缓存 | EC6 | DISCARD ALL 后 nextval | 重新读序列值 |

### 3.5 连接池（pgbouncer）行为

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| txn pooling + session GUC | EC7 状态不跨事务 | SET search_path=s; COMMIT; SELECT | search_path 已恢复默认（C 类，非预期持久） |
| txn pooling + prepared statement | EC7 | PREPARE; COMMIT; EXECUTE | prepared 不存在（C 类） |
| txn pooling + temp 表 | EC7 | CREATE TEMP TABLE; COMMIT; SELECT | temp 表不存在（C 类） |
| txn pooling + LISTEN | EC7 | LISTEN; COMMIT; NOTIFY | 不收到通知 |
| session pooling | EC1 等价直连 | 同 client 复用连接 | session 状态持续（同直连） |

## 4. 边界值

- `max_connections`（默认 100）：超限新连接被拒，SQLSTATE **53300**（`too_many_connections`）。
- 超时阈值边界：`idle_in_transaction_session_timeout`/`idle_session_timeout` 设为 0 = 禁用；
  极小值（如 1ms）需精确触发；负值非法。
- `statement_timeout`/`lock_timeout`：0 = 禁用；极小值需可中断长查询。
- pgbouncer pool size：`pool_mode=transaction` 下 `default_pool_size` 边界，超出排队/拒绝。
- 临时对象数：session 内大量 temp 表/序列，连接断开统一回收。
- `LISTEN` 通道名长度：63 字节（`NAMEDATALEN-1`）。
- `PREPARE` 语句名长度：63 字节。

## 5. 组合覆盖建议

- **连接状态 × 超时类型 × 临时对象**（pairwise）：核心矩阵。必测：
  - **idle_in_transaction + 超时**（危险组合）：事务内空闲触发 25P03，事务回滚，
    临时表回滚、锁释放；sqlancer 若未预期事务中止可能误判后续查询结果（假阳性回归点）。
  - **pgbouncer + session 状态依赖**（危险组合）：txn pooling 下 `SET`/`PREPARE`/`LISTEN`/
    temp 表跨事务失效，sqlancer 直连假设被打破，结果偏差（C 类工具层错误来源）。
  - **断开 + temp 表依赖**（危险组合）：断开重连后引用 temp 表 → 关系不存在（C 类），
    sqlancer 需容忍；若测试间未 DISCARD ALL，temp 表残留可能污染下一用例。
- **重连路径 × session GUC × 重置机制**：直连重连 vs pgbouncer txn pooling vs DISCARD ALL，
  三者对 session 状态影响等价性验证。
- **超时类型 × 事务状态**：idle_in_transaction 仅在事务内触发；idle_session 仅在事务外触发；
  statement_timeout/lock_timeout 与事务无关。
- sqlancer oracle：跨用例隔离应显式 `DISCARD ALL` 或重连；对 25P03 超时需将后续查询视为
  事务已中止，避免假阳性。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | `log_connections` 增强日志粒度（连接阶段时长细化） | 日志反映连接建立各阶段时长 |
| PG 18 | `log_lock_failures`（`SELECT ... FOR UPDATE NOWAIT` 失败也记录） | NOWAIT 锁失败有日志，与 55P03 联动 |
| PG 18 | `%L` `log_line_prefix` 占位符（客户端 IP/端口） | 日志含 client addr，与 pg_stat_activity.client_addr 对齐 |
| PG 18.2 | NOTIFY 处理错误升级为 FATAL（原为 WARNING/LOG） | NOTIFY 异常致连接终止，重连后监听失效（回归点） |

> 详见 `version-delta/pg18-changelog.md`。

## 7. 关联命令

- `references/session-environment.md`（SET / RESET / DISCARD / LISTEN / NOTIFY —— 会话状态主入口）
- `references/transaction-control.md`（BEGIN / COMMIT / ROLLBACK —— 事务状态影响超时触发）
- `references/database-admin.md`（max_connections / 超时 GUC 配置）
- `domains/catalog-views.md`（pg_stat_activity 连接状态观测）
- `domains/mvcc-concurrency.md`（事务中止后可见性/锁释放）

# 连接生命周期与会话状态（Connection Lifecycle & Session State）

> 官方章节：Ch 7 Server Administration（7.1.9 系统变量 / 7.1.12 Connection Interfaces / 7.6.3 Thread Pool）、
> Ch 9 连接与连接控制（8.4.2 Connection Control Plugins）、Ch 15.5 Prepared Statements、
> Ch 15.1.20 CREATE TEMPORARY TABLE、Ch 29.12 Performance Schema processlist/threads。
> 命令：`SET`/`SET PERSIST`/`RESET PERSIST`/`FLUSH`/`KILL`/`PREPARE`/`EXECUTE`/`DEALLOCATE PREPARE`/
> `SHOW PROCESSLIST`/`CREATE TEMPORARY TABLE`/连接池（ProxySQL / MySQL Enterprise Thread Pool）。

> **风险评分**：变更率 1/5 × 缺陷密度 2/5 = 2/25（低）

## 1. 特性语义

连接生命周期指一条客户端连接从建立到断开的状态机转换，以及在此期间会话级状态（session
系统变量、用户变量、临时表、prepared statement、autocommit、当前数据库）的持续性/重置语义。
状态转换路径：**建立（Connect）→ 活跃（Query）→ 空闲（Sleep）→ 断开/超时**。

- **连接状态**（`SHOW PROCESSLIST`/`performance_schema.threads.PROCESSLIST_COMMAND`）：
  `Connect`/`Query`/`Execute`/`Prepare`/`Sleep`/`Quit`/`Shutdown`/`Binlog Dump` 等；前台线程空闲时
  `PROCESSLIST_COMMAND=Sleep`，后台线程该列为 NULL。`PROCESSLIST_TIME` 为当前状态持续秒数。
- **session 系统变量持久性**：`SET SESSION sql_mode=...`/`SET @a=...`/`SET autocommit=0`/
  `SET SESSION time_zone='+08:00'` 在会话内持续，直至显式 `SET` 复位/会话结束/重连。重连后恢复
  全局默认值（见 `references/utility-statements.md`）。
- **超时机制**：
  - `wait_timeout`（默认 28800s，即 8h，最小 1）：**非交互**连接空闲超时，服务器主动关闭连接。
    会话启动时，session `wait_timeout` 依客户端类型从全局 `wait_timeout` 或 `interactive_timeout`
    初始化（`CLIENT_INTERACTIVE` 选项决定）。超时后连接断开，客户端收到 2013/2006。
  - `interactive_timeout`（默认 28800s）：**交互**连接空闲超时，仅对带 `CLIENT_INTERACTIVE` 选项的
    连接生效。与 `wait_timeout` 互补。
  - `lock_wait_timeout`（默认 31536000s，即 1 年）：**元数据锁**等待超时，触发
    **ER_LOCK_WAIT_TIMEOUT 1205**（SQLSTATE `HY000`），作用于 DML/DDL/`LOCK TABLES`/
    `FLUSH TABLES WITH READ LOCK`/`HANDLER`，**不**作用于隐式系统表访问。
  - `innodb_lock_wait_timeout`（默认 50s）：**行锁**等待超时，触发 **ER_LOCK_WAIT_TIMEOUT 1205**，
    回滚当前语句（非整事务）。详见 `domains/innodb-locking.md`。
- **重连后状态重置**：MySQL **无 `DISCARD ALL`** 等价语句；连接断开/重连后会话级对象与状态失效
  （官方 PDF 19764 行）：
  - 临时表（`CREATE TEMPORARY TABLE`）：会话结束自动删除（PDF 124068 行），重连后不存在。
  - 用户变量（`@var`）/session 系统变量：丢失，恢复全局默认。
  - autocommit 模式：复位为全局默认。
  - prepared statement：会话级，会话结束自动 `DEALLOCATE`（PDF 131944 行），重连后不存在。
  - 当前事务：连接断开自动 `ROLLBACK`。
- **会话重置手段**（无 `DISCARD ALL`，需组合）：
  - `RESET PERSIST`：仅清除 `mysqld-auto.cnf` 中**持久化的全局变量**（不改变运行值，不影响 session
    状态）。是全局配置清理，非会话重置。
  - `FLUSH`：清缓存（`FLUSH TABLES`/`FLUSH HOSTS`/`FLUSH PRIVILEGES`），**不**重置 session 变量/
    用户变量/prepared statement。
  - `KILL <connection_id>`：终止连接，等价断开 → 会话状态全部丢失。
  - 显式 `SET SESSION <var>=DEFAULT` + `DEALLOCATE PREPARE` + `DROP TEMPORARY TABLE`：逐项复位。
  - sqlancer 测试间隔离标准手段：**重连**或逐项复位（无单语句全清）。
- **连接池**（ProxySQL / MySQL Enterprise Thread Pool）transaction pooling：事务级复用后端连接，
  **session 状态不跨事务**：
  - `SET SESSION`/用户变量/临时表/prepared statement 在事务结束归还连接后丢失。
  - session 系统变量需 `SET` 后同事务消费，或改用 `SET PERSIST`/全局变量。
  - sqlancer 直连与经连接池的会话状态假设不同，是工具层错误（C 类）潜在来源。
  - 注：MySQL Enterprise Thread Pool 是服务端线程池（`thread_handling=loaded-dynamically`），
    与 ProxySQL 等中间件连接池语义不同——前者影响线程复用而非连接复用，但 session 状态绑定
    客户端连接，仍持续。
- **`max_connections`**（默认 151，最大 100000）：服务器实际允许 `max_connections + 1`，多出的 1 个
  保留给 `CONNECTION_ADMIN`（或旧 `SUPER`）权限账户用于诊断。超限普通连接被拒
  （`Connection_errors_max_connections` 递增），错误 **ER_CON_COUNT_ERROR 1040**
  （SQLSTATE `HY000`，"Too many connections"）。
- **连接控制插件**（`CONNECTION_CONTROL`，§8.4.2）：连续失败登录后引入递增延迟，由
  `connection_control_failed_connections_threshold`/`connection_control_min_connection_delay`/
  `connection_control_max_connection_delay` 控制，影响连接建立耗时而非状态。

## 2. 测试因子

> **共用因子**（见 `factors/`）：
> - [transaction-state](../factors/transaction-state.md)（无事务 / 事务内空闲 / 事务内活跃）
> - [locale-encoding](../factors/locale-encoding.md)（time_zone / character_set_client / collation_connection）
>
> **等价类归类**：见 `equivalence-classes/`（连接/超时错误多归 C 工具层——连接断开/超时由 sqlancer
> 容忍集覆盖；`ER_LOCK_WAIT_TIMEOUT 1205` 行锁超时归 B，需关注事务回滚一致性）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 连接状态 | 建立 / 活跃 / 空闲(Sleep) / 断开 / 超时 | Ch 7.1.12、29.12 |
| session 变量 | sql_mode / time_zone / autocommit / character_set_client | Ch 7.1.9、references/utility-statements |
| 用户变量 | @a / @b（会话级） | Ch 6.2、15.7.6 |
| 超时类型 | wait_timeout / interactive_timeout / lock_wait_timeout / innodb_lock_wait_timeout | Ch 7.1.9 |
| 重连路径 | 直连 / ProxySQL（session pooling / transaction pooling）/ Enterprise Thread Pool | Ch 7.6.3、ProxySQL 文档 |
| 临时对象 | CREATE TEMPORARY TABLE / 临时表与复制格式 | Ch 15.1.20.2 |
| prepared statement | PREPARE / EXECUTE / DEALLOCATE PREPARE | Ch 15.5、references/prepared-statements |
| 会话重置 | RESET PERSIST / FLUSH / KILL / 逐项 SET DEFAULT | Ch 15.7.8、references/utility-statements |
| 连接观测 | SHOW PROCESSLIST / performance_schema.threads / PROCESSLIST_COMMAND | Ch 15.7.7.31、29.12 |
| 连接错误 | 1040(Too many) / 2002 / 2003 / 2006 / 2013 | Ch B.3.2.5、B.3.2 |

## 3. 等价类与期望行为

### 3.1 正常连接与 session 变量持久性

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| session 变量持久 | EC1 正常连接 | `SET SESSION sql_mode='STRICT_ALL_TABLES'; SELECT @@SESSION.sql_mode;` | 同会话内持续返回该值 |
| time_zone | EC1 正常连接 | `SET SESSION time_zone='+08:00'; SELECT NOW();` | 同会话内时间一致 |
| 用户变量 | EC1 正常连接 | `SET @a=1; SELECT @a;` | 同会话内返回 1 |
| autocommit | EC1 正常连接 | `SET SESSION autocommit=0;` | SHOW 返回 0 |
| character_set_client | EC1 正常连接 | `SET SESSION character_set_client=utf8mb4;` | SHOW 返回 utf8mb4 |

### 3.2 超时行为

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| wait_timeout 超时 | EC2 非交互空闲超时 | `SET SESSION wait_timeout=2; <空闲>` | 连接被服务器关闭（C 类，客户端 2013/2006） |
| interactive_timeout 超时 | EC3 交互空闲超时 | 交互客户端 + `SET SESSION interactive_timeout=2; <空闲>` | 连接被关闭（C 类） |
| lock_wait_timeout（元数据锁） | — | DDL 阻塞超时 | ER_LOCK_WAIT_TIMEOUT **1205**（C 类） |
| innodb_lock_wait_timeout（行锁） | — | 行锁等待超时 | ER_LOCK_WAIT_TIMEOUT **1205**，回滚语句（B 类，事务一致性） |

### 3.3 断开/重连后会话状态重置

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| 断开后临时表消失 | EC5 temp 不持久 | `CREATE TEMPORARY TABLE t1...;` 断开重连后查 t1 | 表不存在（C 类） |
| 断开后用户变量 | EC8 变量重置 | `SET @a=1;` 重连后 `SELECT @a;` | NULL（C 类） |
| 断开后 prepared statement | EC9 prepared 会话级 | `PREPARE s FROM ...;` 重连后 `EXECUTE s` | prepared 不存在（C 类） |
| 重连后 session 变量重置 | EC8 session 变量重置 | `SET SESSION sql_mode=...;` 重连后 `SELECT @@SESSION.sql_mode;` | 恢复全局默认（非上次会话值） |
| 断开后当前事务回滚 | — | `BEGIN; INSERT...;` 连接断开 | 事务回滚，插入不生效 |

### 3.4 会话重置手段（无 DISCARD ALL，逐项/重连）

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| SET SESSION var=DEFAULT | EC6 会话状态重置 | `SET SESSION sql_mode=...; SET SESSION sql_mode=DEFAULT;` | 恢复默认 |
| DEALLOCATE PREPARE | EC6 | `PREPARE s FROM ...; DEALLOCATE PREPARE s; EXECUTE s;` | prepared 不存在（C 类） |
| DROP TEMPORARY TABLE | EC6 | `CREATE TEMPORARY TABLE t1...; DROP TEMPORARY TABLE t1;` | 表消失 |
| KILL 连接 | EC6 等价断开 | `KILL <id>;` 后该会话状态 | 全部丢失（同重连） |
| FLUSH（不清 session 状态） | — | `SET @a=1; FLUSH TABLES; SELECT @a;` | @a 仍为 1（C 类，FLUSH 非会话重置） |
| RESET PERSIST（全局持久变量） | — | `SET PERSIST max_connections=200; RESET PERSIST max_connections;` | mysqld-auto.cnf 移除，运行值不变（非 session） |

### 3.5 连接池（ProxySQL transaction pooling）行为

| 因子 | 等价类 | 代表值 | 期望 |
|------|--------|--------|------|
| txn pooling + session 变量 | EC7 状态不跨事务 | `SET SESSION sql_mode=...; COMMIT; SELECT @@SESSION.sql_mode;` | 已恢复默认（C 类，非预期持久） |
| txn pooling + 用户变量 | EC7 | `SET @a=1; COMMIT; SELECT @a;` | NULL（C 类） |
| txn pooling + prepared statement | EC7 | `PREPARE s FROM ...; COMMIT; EXECUTE s;` | prepared 不存在（C 类） |
| txn pooling + 临时表 | EC7 | `CREATE TEMPORARY TABLE t1...; COMMIT; SELECT FROM t1;` | 表不存在（C 类） |
| session pooling | EC1 等价直连 | 同 client 复用后端连接 | session 状态持续（同直连） |
| Enterprise Thread Pool | EC1 等价直连 | `thread_handling=loaded-dynamically` | session 状态绑定客户端连接，持续 |

## 4. 边界值

- `max_connections`（默认 151，最小 1，最大 100000）：超限普通连接被拒，错误 **1040**
  （`HY000`，"Too many connections"）；`CONNECTION_ADMIN` 可用第 151+1 个保留连接。
- `wait_timeout`（默认 28800，最小 1，Windows 最大 2147483，其他 31536000s）：0 **非法**（最小 1），
  极小值（如 1s）需精确触发空闲断开。
- `interactive_timeout`（默认 28800，最小 1，最大 31536000s）：0 非法；仅对 `CLIENT_INTERACTIVE` 客户端。
- `lock_wait_timeout`（默认 31536000，最小 1，最大 31536000）：0 非法；每条元数据锁尝试单独计时，
  一条语句可能多次加锁致总等待超该值。
- `innodb_lock_wait_timeout`（默认 50s）：行锁等待超时，回滚**当前语句**而非整事务。
- 连接错误码边界：
  - **1040** ER_CON_COUNT_ERROR：达到 `max_connections`（`HY000` "Too many connections"）。
  - **2002**：本地 socket 连接失败（服务器未运行/路径不符）。
  - **2003**：TCP 连接失败（`Can't connect to MySQL server on 'host' (111)`）。
  - **2006**：`MySQL server has gone away`（连接已断，客户端重连场景）。
  - **2013**：`Lost connection to MySQL server during query`（查询中断开）。
- `max_prepared_stmt_count`：全局上限；会话级 prepared statement 过多未 `DEALLOCATE` 可能触及上限。
- 临时表名：会话级可见，同名不同会话互不可见；`DROP DATABASE` 不删除该库下的临时表。

## 5. 组合覆盖建议

- **连接状态 × 超时类型 × 临时对象**（pairwise）：核心矩阵。必测：
  - **wait_timeout 超时 + 临时表依赖**（危险组合）：空闲超时断开后引用临时表 → 表不存在（C 类），
    sqlancer 需容忍；若测试间未重连/逐项复位，临时表残留可能污染下一用例。
  - **连接池 txn pooling + session 状态依赖**（危险组合）：txn pooling 下 `SET SESSION`/`@var`/
    `PREPARE`/临时表跨事务失效，sqlancer 直连假设被打破，结果偏差（C 类工具层错误来源）。
  - **innodb_lock_wait_timeout + 事务**（危险组合）：行锁超时回滚语句，事务其余部分仍可继续，
    与 1213 死锁回滚整事务不同；sqlancer 若未区分语句回滚 vs 事务回滚可能误判（B 类假阳性点）。
- **重连路径 × session 变量 × 重置机制**：直连重连 vs ProxySQL txn pooling vs KILL/逐项复位，
  三者对 session 状态影响等价性验证。
- **超时类型 × 客户端类型**：`wait_timeout` 仅非交互、`interactive_timeout` 仅 `CLIENT_INTERACTIVE`；
  `lock_wait_timeout`/`innodb_lock_wait_timeout` 与客户端类型无关。
- **FLUSH vs RESET PERSIST vs 重连**：明确三者作用域——FLUSH 清缓存（不动 session）、RESET PERSIST
  清全局持久变量（不动 session/不动运行值）、重连清 session 全部状态。
- sqlancer oracle：跨用例隔离应**显式重连**或逐项 `SET DEFAULT`+`DEALLOCATE`+`DROP TEMPORARY TABLE`，
  MySQL 无单语句全清；对 1205 行锁超时需区分语句回滚与事务回滚，避免假阳性。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | `SET PERSIST`/`RESET PERSIST` 持久化全局变量到 `mysqld-auto.cnf` | 持久变量跨重启生效；RESET PERSIST 仅清文件不改运行值 |
| 8.0 | `CONNECTION_CONTROL` 插件引入失败登录递增延迟 | 连续失败登录耗时递增，不改变成功连接状态 |
| 8.0 | 管理接口（admin network interface）+ `CONNECTION_ADMIN` 权限保留连接 | 1040 时管理员仍可连，普通用户被拒 |
| 8.4 | TLSv1/TLSv1.1 协议**不再支持**，仅 TLSv1.2/1.3 | 旧 TLS 客户端连接失败（连接建立阶段回归点） |
| 8.4 | `admin-ssl`/`have_openssl`/`have_ssl`/`skip-ssl`/`ssl` 选项**移除** | 依赖这些选项的连接配置失效，需迁移到 `--ssl-mode` 等 |
| 8.4 | Enterprise Thread Pool 系统变量调整（`thread_handling=loaded-dynamically`） | 线程池启用观测点，session 状态仍绑定客户端连接 |

> 详见 `version-delta/mysql84-changelog.md`。

## 7. 关联命令

- `references/utility-statements.md`（SET / SET PERSIST / RESET PERSIST / FLUSH / KILL —— 会话与全局状态主入口）
- `references/prepared-statements.md`（PREPARE / EXECUTE / DEALLOCATE PREPARE —— 会话级 prepared 语义）
- `references/transaction-locking.md`（BEGIN / COMMIT / ROLLBACK —— 事务状态影响超时回滚范围）
- `references/show-statements.md`（SHOW PROCESSLIST —— 连接状态观测）
- `references/account-management.md`（CONNECTION_ADMIN 权限 / 连接控制插件配置）
- `domains/innodb-locking.md`（innodb_lock_wait_timeout 行锁超时 / 1213 死锁回滚）
- `domains/mvcc-concurrency.md`（事务中止后可见性/锁释放）
- `domains/charset-collation.md`（character_set_client / collation_connection 会话级字符集状态）

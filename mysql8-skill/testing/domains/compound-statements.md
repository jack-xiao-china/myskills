# 复合语句与存储程序（Compound Statements & Stored Programs）

> 官方章节：Ch 15.6 Compound Statement Syntax（PDF 第 2748 行起）、Ch 27 Stored Objects（PDF 第 4583 行起）。
> 命令语法见 `references/compound-statements.md` / `references/stored-objects.md`。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（中低）

## 1. 特性语义

复合语句是 `BEGIN ... END` 块，可嵌套，可含变量/条件/handler/游标声明与流程控制构造，出现在存储过程、函数、触发器、事件体中（PDF 2748）。

**BEGIN ... END（§15.6.1）**：
- `statement_list` 可选，故空块 `BEGIN END` 合法；块可嵌套。
- `[NOT] ATOMIC` **不支持**——块起始不设保存点，不影响当前事务（PDF 2748）。
- 在存储程序内，解析器把 `BEGIN [WORK]` 视为复合块起始而非事务；开事务须用 `START TRANSACTION`。

**语句标签（§15.6.2）**：`BEGIN/LOOP/REPEAT/WHILE` 可带标签。规则：begin_label 后须跟冒号；可无 end_label，若有须与 begin_label 相同；end_label 不得脱离 begin_label 单独出现；同层标签须唯一；标签最长 **16 字符**。`ITERATE/LEAVE` 引用标签。

**DECLARE 顺序（§15.6.3）**：仅在 `BEGIN ... END` 起始处、其他语句之前。**强制顺序：变量/条件 → 游标 → handler**（PDF 2749）。违反 → 1064 语法错。

**变量（§15.6.4）**：`DECLARE var [, var] ... type [DEFAULT expr]`；无 DEFAULT 初值 NULL；局部变量名不区分大小写；作用域为声明所在 `BEGIN ... END` 块，可被内层块引用（除非内层同名遮蔽）。**列与变量同名时 MySQL 解析为变量**（PDF 2750，`SELECT ... INTO`、游标 SELECT 均受影响）。局部变量不能用于存储程序内创建的预编译语句（预编译作用域为会话而非程序）。**MySQL 8.4：对参数或局部变量赋 `DEFAULT` 值为语法错**（PDF 2749）。

**流程控制（§15.6.5）**：`IF/CASE/ITERATE/LEAVE/LOOP/WHILE/REPEAT` + 存储函数内 `RETURN`。**不支持 FOR 循环**。`CASE` 语句以 `END CASE` 结束（区别于 `CASE` 操作符的 `END`），不得有 `ELSE NULL`；无 WHEN 匹配且无 ELSE → "Case not found" 错误。`IF/CASE` 内 `statement_list` 不得为空。`RETURN` 仅用于存储函数（至少一条），不用于过程/触发器/事件（后者用 `LEAVE` 退出）。

**游标（§15.6.6）**：asensitive、read-only、nonscrollable。`DECLARE cur CURSOR FOR select`（SELECT **不得有 INTO**）；`FETCH [[NEXT] FROM] cur INTO var_list`（列数须匹配）；无行 → SQLSTATE `02000`（NOT FOUND）。`CLOSE` 未打开游标报错；未显式关闭则在声明块结束时关闭。游标物化为内部临时表（MEMORY→MyISAM 超阈值）；nonholdable（提交后关闭）；每预编译语句仅一个打开游标；无 `WHERE CURRENT OF`。

**条件处理（§15.6.7）**：
- `DECLARE cond CONDITION FOR {mysql_err_code | SQLSTATE [VALUE] val}`；SIGNAL/RESIGNAL 中引用的条件名**必须关联 SQLSTATE 而非 MySQL 错误码**；不得用错误码 0 或以 `00` 开头的 SQLSTATE。
- `DECLARE {CONTINUE|EXIT|UNDO} HANDLER FOR cond_value[, ...] statement`；`UNDO` 不支持。cond_value：错误码 / SQLSTATE / 条件名 / `SQLWARNING`(`01`) / `NOT FOUND`(`02`) / `SQLEXCEPTION`(非 `00/01/02`)。
- **无 handler 时的默认动作**：SQLEXCEPTION→EXIT（终止）；SQLWARNING→CONTINUE；NOT FOUND→CONTINUE（若由 SIGNAL/RESIGNAL 抛出则 EXIT）。
- **handler 作用域**：块标签的作用域**不包含**块内 handler 的代码，故 handler 内不得 `ITERATE/LEAVE` 引用外层块标签（PDF 2760）。
- `GET [CURRENT|STACKED] DIAGNOSTICS`：`STACKED` 仅在 handler 上下文合法；可取 `NUMBER/ROW_COUNT` 及 `CONDITION n` 的 `MYSQL_ERRNO/MESSAGE_TEXT/RETURNED_SQLSTATE` 等。
- `SIGNAL` 抛条件；`RESIGNAL` 仅在 handler 上下文合法（否则 "RESIGNAL when handler not active"），可不改信息直传、可 `SET` 改信息、可带条件值。

**存储程序特性（§15.1.17）**：`[NOT] DETERMINISTIC`、`CONTAINS SQL|NO SQL|READS SQL DATA|MODIFIES SQL DATA`、`SQL SECURITY {DEFINER|INVOKER}`。过程参数可 `IN/OUT/INOUT`；函数参数恒为 `IN`。binlog 开启时 `CREATE FUNCTION` 可能需 `SUPER`，受 `log_bin_trust_function_creators` 影响（§27.7）。

**触发器（§27.3）**：`BEFORE/AFTER × INSERT/UPDATE/DELETE`，`FOR EACH ROW`。`INSERT ... ON DUPLICATE KEY UPDATE` 触发顺序：先 BEFORE INSERT，再视情况触发 AFTER INSERT 或 BEFORE/AFTER UPDATE（PDF 第 123790 行）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[transaction-state](../factors/transaction-state.md) · [statement-complexity](../factors/statement-complexity.md) · [privilege-role](../factors/privilege-role.md) · [null-handling](../factors/null-handling.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（1064 语法/顺序错归 A；1305 未找到例程归 A；1146 缺表归 A）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 语句类型 | BEGIN/DECLARE/IF/CASE/LOOP/WHILE/REPEAT/ITERATE/LEAVE/RETURN/游标/handler | §15.6 |
| handler 动作 | CONTINUE / EXIT / (UNDO 不支持) | §15.6.7.2 |
| 条件值 | mysql_err_code / SQLSTATE / 条件名 / SQLWARNING / NOT FOUND / SQLEXCEPTION | §15.6.7.2 |
| 游标生命周期 | DECLARE / OPEN / FETCH / CLOSE / 未打开 CLOSE / 越界 FETCH | §15.6.6 |
| 存储程序类型 | 过程 / 函数 / 触发器 / 事件 | §27 |
| 触发器时序 | BEFORE/AFTER × INSERT/UPDATE/DELETE | §27.3 |
| 例程特性 | DETERMINISTIC / NOT DETERMINISTIC × CONTAINS/NO/READS/MODIFIES SQL DATA | §15.1.17 |
| 安全上下文 | SQL SECURITY DEFINER / INVOKER | §15.1.17 |
| 诊断获取 | GET CURRENT / GET STACKED（handler 外非法） | §15.6.7.3 |
| 抛错方式 | SIGNAL / RESIGNAL（handler 外非法）/ 无 handler 默认 | §15.6.7.4-5 |
| 块嵌套/标签 | 单层 / 嵌套 / 同层重名 / 标签 16 字符 / 无 begin_label 配 end_label | §15.6.2 |
| binlog | 开启 × 函数 DETERMINISTIC 标注 / log_bin_trust_function_creators | §27.7 |

## 3. 等价类与期望行为

### 3.1 DECLARE 顺序与块结构等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 嵌套块 | EC1 BEGIN...END 嵌套 | 内层 `BEGIN ... END` | 合法，内层变量作用域内层块 |
| 空块 | EC2 BEGIN END | `BEGIN END` | 合法 |
| DECLARE 顺序 | EC3 变量→条件→游标→handler | 依序声明 | 合法 |
| 顺序违反 | EC4 handler 在变量前 | `DECLARE ... HANDLER` 先于变量 | **报错** 1064 |
| 标签同层重名 | EC5 同层两 label 同名 | 两 LOOP 同名 | **报错** 1064 |
| 标签长度 | EC6 16 字符 | 标签恰 16 字符 | 合法；>16 截断/报错 |
| 无 begin 有 end | EC7 end_label 无 begin | `END lab` 无 `lab:` | **报错** 1064 |

### 3.2 流程控制等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| IF | EC1 多分支 | IF/ELSEIF/ELSE | 按条件分支 |
| CASE 无匹配无 ELSE | EC2 Case not found | `CASE v WHEN 2 ... END CASE`（v≠2） | **报错** Case not found |
| CASE 空 list | EC3 WHEN THEN 空 | `WHEN 1 THEN ;` | **报错** 1064（空 list 非法）|
| LOOP 无 LEAVE | EC4 无限循环 | LOOP 无终止 | 死循环（须有 LEAVE/RETURN）|
| ITERATE 非 loop | EC5 ITERATE 在 IF 内 | `IF ... THEN ITERATE l;` | **报错** 1064（仅 LOOP/REPEAT/WHILE）|
| REPEAT 至少一次 | EC6 先执行后判 | `REPEAT ... UNTIL TRUE` | 体至少执行一次 |
| RETURN 在过程 | EC7 过程内 RETURN | `CREATE PROCEDURE ... RETURN` | **报错** 1064 |

### 3.3 游标等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 正常遍历 | EC1 OPEN/FETCH/CLOSE | NOT FOUND handler 设 done | 正常遍历结束 |
| 越界 FETCH | EC2 无行可取 | FETCH 到末尾后 | SQLSTATE 02000，触发 NOT FOUND |
| 未打开 CLOSE | EC3 CLOSE 未 OPEN | `CLOSE cur`（未 OPEN） | **报错** |
| DECLARE 带 INTO | EC4 游标 SELECT 含 INTO | `DECLARE cur CURSOR FOR SELECT ... INTO` | **报错** 1064 |
| 列数不匹配 | EC5 FETCH 列数 | SELECT 2 列 INTO 1 变量 | **报错** |
| 同块重名游标 | EC6 重名 | 同块两 `DECLARE cur1` | **报错** 1064 |
| 列名=变量名 | EC7 名字遮蔽 | `SELECT xname ... ` 与变量同名 | 解析为变量，结果错（PDF 2750）|

### 3.4 handler / 条件处理等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| CONTINUE | EC1 继续执行 | 重复键 CONTINUE handler | 错误后继续，@x=3 |
| EXIT | EC2 退出块 | 重复键 EXIT handler | 退出所在块 |
| SQLSTATE 具体值 | EC3 '23000' | 重复键 SQLSTATE '23000' | 匹配并触发 |
| MySQL 错误码 | EC4 1051 | `HANDLER FOR 1051` | 匹配并触发 |
| SQLWARNING | EC5 '01' 类 | `HANDLER FOR SQLWARNING` | 警告类触发 |
| NOT FOUND | EC6 '02' 类 | 游标末尾 | 触发，常用于循环退出 |
| SQLEXCEPTION | EC7 非 00/01/02 | `HANDLER FOR SQLEXCEPTION` | 异常类触发 |
| 无 handler SQLEXCEPTION | EC8 默认 EXIT | 无 handler 抛异常 | 程序终止（EXIT）|
| 无 handler SQLWARNING | EC9 默认 CONTINUE | 无 handler 抛警告 | 继续（CONTINUE）|
| handler 引用外层标签 | EC10 ITERATE 外层 | handler 内 `ITERATE retry` | **报错** 1064（非法）|
| 错误码 0 / '00' SQLSTATE | EC11 成功值误用 | `CONDITION FOR 0` | **报错** 1064 |

### 3.5 SIGNAL / RESIGNAL / GET DIAGNOSTICS 等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| SIGNAL 抛错 | EC1 主动抛 | `SIGNAL cond SET MESSAGE_TEXT=...` | 抛出指定条件 |
| RESIGNAL 直传 | EC2 handler 内 `RESIGNAL` | 不改信息直传 | 透传原条件 |
| RESIGNAL 改信息 | EC3 `RESIGNAL SET ...` | 改 MESSAGE_TEXT | 透传并改信息 |
| RESIGNAL 无 handler | EC4 handler 外 | 顶层 `RESIGNAL` | **报错** "RESIGNAL when handler not active" |
| 条件名关联错误码 | EC5 SIGNAL 用错误码条件 | 条件名 FOR mysql_err_code 后 SIGNAL | **报错** 1064（须 SQLSTATE）|
| GET CURRENT | EC6 取当前诊断 | `GET CURRENT DIAGNOSTICS @n=NUMBER` | 返回条件数 |
| GET STACKED 在 handler | EC7 取栈诊断 | handler 内 `GET STACKED DIAGNOSTICS` | 返回原条件信息 |
| GET STACKED 在 handler 外 | EC8 非法上下文 | handler 外 `GET STACKED DIAGNOSTICS` | **报错** "GET STACKED DIAGNOSTICS when handler not active" |

### 3.6 存储程序类型与特性等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 过程 OUT/INOUT | EC1 过程参数 | `CREATE PROCEDURE p(OUT x INT)` | 合法，CALL 回传 |
| 函数 IN-only | EC2 函数 OUT 参数 | `CREATE FUNCTION f(OUT x INT)` | **报错** 1064（函数参数恒 IN）|
| 函数无 RETURN | EC3 缺 RETURN | 函数体无 RETURN | **报错** |
| 函数 DETERMINISTIC + binlog | EC4 安全标注 | `DETERMINISTIC` + binlog 开 | 允许创建（无需 SUPER）|
| 函数 NOT DETERMINISTIC + binlog | EC5 不安全 | `NOT DETERMINISTIC` + binlog 开 + trust 关 | 需 SUPER，否则 **报错** 1418 |
| SQL SECURITY DEFINER | EC6 提权 | definer 有权、invoker 无 | invoker 调用成功（提权）|
| 触发器 BEFORE INSERT | EC7 行前 | BEFORE INSERT FOR EACH ROW | INSERT 前触发 |
| 触发器 AFTER UPDATE | EC8 行后 | AFTER UPDATE FOR EACH ROW | UPDATE 后触发 |
| ON DUPLICATE 触发顺序 | EC9 混合时序 | INSERT...ON DUPLICATE KEY UPDATE | BEFORE INSERT → AFTER INSERT 或 BEFORE/AFTER UPDATE |
| 事件 | EC10 定时 | `CREATE EVENT ... DO` | 按调度执行 |

## 4. 边界值

- 标签长度上限 **16 字符**（§15.6.2）。
- `statement_list` 在 IF/CASE 内不得为空（至少一语句）。
- 局部变量作用域限于声明块；与列同名时解析为变量（PDF 2750）。
- 游标结果集物化为内部临时表，受 `max_heap_table_size`/`tmp_table_size` 阈值（MEMORY→MyISAM 转换）；大结果集游标遍历慢。
- 游标 nonholdable：提交后关闭；每预编译语句仅一个打开游标。
- `max_error_count` 决定诊断区条件区上限（GET DIAGNOSTICS 可见条件数）。
- 存储程序递归/嵌套调用受 `max_execution_time` 与连接超时约束；无显式 C 栈深度变量（区别于 PG `max_stack_depth`）。

## 5. 组合覆盖建议

- **DECLARE 顺序 × 嵌套块 × 标签**：核心回归点。顺序错位或同层重名 → 1064；空块/嵌套须合法。**必测**。
- **handler 动作 × 条件值 × 默认行为**：CONTINUE/EXIT 与 SQLWARNING/NOT FOUND/SQLEXCEPTION 的默认动作差异是高频假阳性来源，与 `sqlstate-expectation.md` 联动。
- **游标生命周期 × NOT FOUND handler**：FETCH 越界触发 02000，handler 须正确捕获并退出循环；与 `cursor.md`（若有）联动。
- **SIGNAL/RESIGNAL × GET DIAGNOSTICS × handler 上下文**：RESIGNAL/GET STACKED 仅在 handler 内合法，越界 → 报错；条件名须关联 SQLSTATE。
- **存储函数 DETERMINISTIC × binlog × log_bin_trust_function_creators**：不安全函数在 binlog 开启时的 1418 错误回归，与 `replication.md` 联动。
- **触发器时序 × ON DUPLICATE KEY UPDATE**：BEFORE/AFTER 与 INSERT/UPDATE 的混合触发顺序，与 `dml.md` 联动。
- **SQL SECURITY DEFINER × 权限**：提权行为，与 `privilege-role` 因子联动。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | 存储程序元数据迁入数据字典（原 .frm）；`automatic_sp_privileges` 默认授予 ALTER ROUTINE/EXECUTE | 元数据查询、权限自动授予 |
| 8.4 | 对存储过程/函数参数或局部变量赋 `DEFAULT` 值为**语法错**（PDF 2749） | `SET var = DEFAULT` 须报 1064 |
| 8.4 | binlog 相关：`binlog_expire_logs_seconds` 取代 `expire_logs_days`；存储程序二进制日志行为见 §27.7 | 函数 DETERMINISTIC 标注 × binlog 1418 回归 |

## 7. 关联命令

- `references/compound-statements.md`（BEGIN...END / DECLARE / 流程控制 / 游标 / 条件处理 / SIGNAL / RESIGNAL / GET DIAGNOSTICS）
- `references/stored-objects.md`（CREATE PROCEDURE/FUNCTION/TRIGGER/EVENT、CALL、存储程序元数据与权限）
- `references/prepared-statements.md`（PREPARE：局部变量/参数不得用于存储程序内预编译语句）
- `references/transaction-locking.md`（START TRANSACTION vs BEGIN...END；存储程序内事务控制）

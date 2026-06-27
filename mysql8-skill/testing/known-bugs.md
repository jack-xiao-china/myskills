# 已知 Bug 案例库（Known Bug Cases）

> 权威源：MySQL 8.0–8.4 官方发行说明与 bug 追踪系统（MySQL Bug Database / Release Notes，
> `https://dev.mysql.com/doc/relnotes/`、`https://bugs.mysql.com/`）。
> 互补源：sqlancer 历史根因（见各 `domains/` 下文件的根因小节，如 `domains/innodb-locking.md`、
> `domains/crash-recovery.md`、`domains/charset-collation.md`）。
> 形态：`bug ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法`。
> 维护节奏：每轮 sqlancer 运行发现的新 bug 追加；从 MySQL commit log / release notes 定期提取（见 §3）。

## 1. 目的

本案例库收录 MySQL 8.0–8.4 在各域已确认的真实 bug，服务于三件事：

- **(a) 验证 oracle 有效性**——每个 bug 标注关联 oracle（NoREC/TLP/PQS/CERT/FUZZER），
  证明该 oracle 在该 bug 的触发场景下能（或不能）检出差异，从而评估 oracle 对真实缺陷的覆盖力。
  若某 bug 无关联 oracle，则标 `—`，提示该缺陷超出当前 oracle 覆盖面，是 oracle/生成器扩展的候选点。
- **(b) 为 mutation testing 提供变异源**——每个 bug 提取"变异模式"（如 hash join 计划选择、
  skip scan 命中、派生表合并、CTE 物化决策、gap lock 死锁），注入测试集中计算 kill rate（见 §4）。
- **(c) 为新域/新因子必要性提供证据**——当某域出现多个无 oracle 覆盖的 bug（如 InnoDB 锁、
  崩溃恢复域多为 FUZZER/—），即为该域需引入专用因子/等价类的直接证据。

> 与 sqlancer 历史根因互补：sqlancer 根因（如生成器侧缺陷、校验逻辑缺陷）是
> "sqlancer 自身生成器/校验逻辑缺陷"；本案例库是"被测系统（MySQL）的真实缺陷"。
> 两者共同构成测试知识库的完整证据链。

## 2. 案例表

> 列说明：
> - **关联域**：见 `domains/` 下对应文件（`query-optimization.md`、`innodb-locking.md`、`crash-recovery.md`、`charset-collation.md` 等）。
> - **关联 oracle**：NoREC（非确定性等价）/ TLP（三值逻辑分区）/ PQS（部分索引查询）/ CERT（证书/约束校验）/ FUZZER（崩溃/损坏输入）。
> - **关联 MR/EC**：metamorphic relation / equivalence class 编号（见各域文件等价类表）。
> - **检测方法**：该 bug 在 sqlancer 框架内可被何种手段触发/观测。

### 2.1 查询优化器域（query-optimization）

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-001 | hash join 计划选择错误致结果错：8.0.x 多次修复 hash join 代价估算与连接顺序选择缺陷，特定谓词/列序下选错 join 方式导致结果集与 nested loop 不一致 | 8.0.x（多次修复） | query-optimization | NoREC | MR3（等价变形违反） | 结果集对比：强制 hash join 与默认 nested loop 结果不一致；含外连接/下推谓词的查询等价变形 |
| BUG-002 | skip scan 未命中：8.0.13 引入 skip scan 后，特定多列索引与谓词组合下优化器未选 skip scan，本应命中索引扫描却退化为全表扫描 | 8.0.13 引入后修复 | indexing / query-optimization | PQS | MR4（索引选择等价） | 索引选择：多列索引 + 跳跃前导列谓词是否走 skip scan；EXPLAIN 计划对比 |
| BUG-003 | 派生表合并错误：8.0 `derived_merge` 优化器开关下，派生表合并到外查询时丢失 GROUP BY/HAVING 语义或列引用，致聚合结果错 | 8.0（derived_merge） | query-optimization | NoREC | MR6（派生表合并等价） | 关闭/开启 `derived_merge` 后聚合查询结果对比；含 GROUP BY 的派生表与等价内联查询结果不一致 |
| BUG-004 | CTE 物化决策错：8.0 WITH 子句（CTE）物化与内联合并决策不一致，特定递归/多引用 CTE 下结果错或性能退化 | 8.0（WITH 支持） | query-optimization | NoREC | MR15（CTE 物化等价） | CTE 物化开关前后结果对比；递归 CTE + 多次引用的结果一致性校验 |

### 2.2 InnoDB 锁域（innodb-locking）

> 完整等价类见 `domains/innodb-locking.md` §3。本表仅列 bug 与等价类编号的映射。

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-005 | gap lock 死锁：REPEATABLE READ 隔离级别下范围查询持有 gap lock，并发 DELETE/UPDATE 命中相邻 gap 触发死锁，报 SQLSTATE 1213（ER_LOCK_DEADLOCK） | 8.0.x | innodb-locking | — | innodb-locking §3 EC7（gap lock 死锁） | RR × 范围查询 + 并发 DML；`SHOW ENGINE INNODB STATUS` 死锁日志 + 1213 错误码 |
| BUG-006 | 无索引 DML 全表锁：UPDATE/DELETE 无索引匹配时 InnoDB 对全表加锁，并发会话退化为串行甚至死锁（性能/锁等待超时） | 8.0.x | innodb-locking | — | EC4（无索引 DML 全表锁） | 无索引列上的并发 UPDATE；`innodb_row_lock_waits`/锁等待超时观测 |
| BUG-007 | AUTO-INC 锁批量插入：`innodb_autoinc_lock_mode` 在批量 INSERT（INSERT...SELECT/LOAD）下持有表级 AUTO-INC 锁，并发插入被阻塞或产生不连续自增值 | 8.0.x | innodb-locking | — | EC10（AUTO-INC 锁批量插入） | 批量插入并发场景；`innodb_autoinc_lock_mode` 切换 + 自增值连续性校验 |

### 2.3 崩溃恢复域（crash-recovery）

> 完整等价类见 `domains/crash-recovery.md` §3。本表仅列 bug 与等价类编号的映射。

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-008 | `innodb_flush_log_at_trx_commit=0` 丢事务：崩溃时未刷盘的 redo log 致已提交事务丢失（crash safety 与 `=1` 不等价） | 8.0.x | crash-recovery | FUZZER | EC4（flush 策略崩溃丢事务） | `=0` 下注入崩溃 → 重启 → 已提交行可见性校验；与 `=1` 对比 |
| BUG-009 | doublewrite 防页撕裂：禁用 `innodb_doublewrite` 后崩溃可能产生半页写（torn page），重启时页校验失败致数据损坏 | 8.0.x | crash-recovery | FUZZER | EC3（doublewrite 防半页写） | 禁用 doublewrite + 写入中途崩溃 → 重启页校验；`innodb_doublewrite` 开关对比 |
| BUG-010 | 两阶段提交 binlog/redo 不一致：XA 提交崩溃窗口内 binlog 已写但 InnoDB 未提交（或反之），主从数据不一致 | 8.0.x | crash-recovery / binlog-replication | FUZZER | EC7（两阶段提交不一致） | crash 注入于 binlog 写入与 InnoDB commit 之间 → 重启 → binlog 与引擎层一致性校验 + 从库 replay |

### 2.4 字符集/排序域（charset-collation）

> 完整等价类见 `domains/charset-collation.md` §3。本表仅列 bug 与等价类编号的映射。

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-011 | utf8（3 字节）不支持 emoji：`utf8`（即 `utf8mb3`）无法存储 4 字节字符（emoji/部分 CJK 扩展），报 SQLSTATE 1366（ER_INCORRECT_STRING_VALUE）；需用 `utf8mb4` | 8.0.x | charset-collation | — | EC9（utf8mb3 不支持 4 字节） | `utf8` 列插入 4 字节字符 → 1366 错误码；`utf8mb4` 列成功对比 |
| BUG-012 | `_ci` collation 唯一键大小写重复未检出：`_ci`（case-insensitive）排序规则下唯一键对仅大小写不同的值未触发 1062（ER_DUP_ENTRY），与排序规则的等价语义不一致 | 8.0.x | charset-collation | CERT | MR18（唯一键 collation 等价） | `_ci` 唯一键插入 'Abc'/'abc' → 是否报 1062；collation 等价类集合对比 |
| BUG-013 | 连接 charset 转换乱码：客户端连接字符集与服务端表字符集不一致时，隐式转换产生乱码或丢失字符（如 `SET NAMES` 与列 charset 不匹配） | 8.0.x | charset-collation | — | EC8（连接 charset 转换） | 连接 charset 与列 charset 不匹配 → 写入回读对比；`SET NAMES` 切换前后内容校验 |

### 2.5 存储引擎域（storage-engine）

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-014 | MyISAM 无事务 ROLLBACK 无效：MyISAM 不支持事务，`BEGIN`/`ROLLBACK` 对已执行 DML 无回滚效果，数据已持久化 | 8.0.x | storage-engine | — | EC2（非事务引擎回滚无效） | MyISAM 表 BEGIN + INSERT + ROLLBACK → 行仍存在；与 InnoDB 对比 |
| BUG-015 | MEMORY 表重启丢失：MEMORY 引擎数据存于内存，服务重启后表结构保留但数据丢失，与 InnoDB 持久性不等价 | 8.0.x | storage-engine | — | EC7（MEMORY 表重启丢数据） | 写入 MEMORY 表 → 重启 mysqld → 行数归零校验；与 InnoDB 对比 |

### 2.6 复制域（binlog-replication）

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-016 | STATEMENT binlog + 非确定函数主从不一致：`binlog_format=STATEMENT` 下 `NOW()`/`UUID()`/`RAND()` 等非确定函数在从库重放结果与主库不同，致主从数据漂移 | 8.0.x | binlog-replication | — | EC2（STATEMENT + 非确定函数不一致） | 主从架构下 STATEMENT 格式 + 非确定函数写入 → 主从行对比；与 ROW 格式对比 |
| BUG-017 | 半同步超时降级异步丢事务：半同步复制（semisync）ack 超时后自动降级为异步，主库崩溃时未 ack 的事务丢失 | 8.0.x | binlog-replication | — | EC7（半同步降级丢事务） | 半同步超时注入 + 主库崩溃 → 从库已提交事务集合对比 |

### 2.7 DDL×DML 并发域（ddl-dml-concurrency）

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-018 | Online DDL INPLACE 失败回滚：8.0 `ALGORITHM=INPLACE` 的 Online DDL 中途失败时回滚不彻底，残留元数据/锁状态，需重启或手动修复 | 8.0（Online DDL） | ddl-dml-concurrency | — | EC7（INPLACE 失败回滚） | 并发 DML 期间触发 INPLACE DDL 失败 → 元数据/锁状态校验；`ALGORITHM=INPLACE` vs `INSTANT` 对比 |
| BUG-019 | INSTANT ADD COLUMN 限制：8.0.12 引入 INSTANT ADD COLUMN，但对添加列顺序、默认值、列数有严格限制，超限静默退化为 INPLACE/COPY，性能/锁行为与预期不符 | 8.0.12 引入 | ddl-dml-concurrency | — | EC1（INSTANT 限制与退化） | 触发 INSTANT 限制条件 → EXPLAIN/`information_schema` 确认是否真 INSTANT；锁行为对比 |

### 2.8 数据完整性域（data-integrity）

| ID | 描述 | MySQL 版本/修复 | 关联域 | 关联 oracle | 关联 MR/EC | 检测方法 |
|----|------|----------------|--------|------------|-----------|---------|
| BUG-020 | CHECK 约束 8.0.16 前忽略：8.0.16 前的 MySQL 静默忽略 `CHECK` 约束（仅解析不执行），违反约束的行可成功插入；8.0.16 起强制执行 | 8.0.16（强制执行） | data-integrity | CERT | — | 8.0.16 前后插入违反 CHECK 的行 → 是否报错；约束执行行为对比 |
| BUG-021 | FK 级联不激活触发器：外键 `ON UPDATE/DELETE CASCADE` 级联修改的行不触发 BEFORE/AFTER 触发器，与显式 DML 触发器激活语义不一致 | 8.0.x | data-integrity | — | EC3（FK 级联不激活触发器） | FK CASCADE + 目标表触发器 → 触发器是否被激活；显式 UPDATE 与 CASCADE 结果对比 |

## 3. 案例维护

- **追加触发**：每轮 sqlancer 运行若发现新 bug（含崩溃、错误结果、锁等待/死锁、复制不一致），追加一条案例，
  补全关联域/oracle/MR/EC 与检测方法列；无法归类的 bug 单列"待归类"小节。
- **定期提取**：从 MySQL release notes（`dev.mysql.com/doc/relnotes/mysql/8.0/en/`、`8.4/en/`）
  与 bug database（`bugs.mysql.com`）定期提取已修复但未随 sqlancer 测试覆盖的缺陷，
  标注 `pending-test`；跨小版本回归的 bug 标注 `regression`。
- **去重**：同一根因跨小版本的多次修复（如 BUG-001 的 hash join 8.0.x 多次修复）
  合并为一条，在"MySQL 版本/修复"列标注多版本范围。
- **oracle 覆盖审计**：定期统计 `关联 oracle = —` 的案例比例；比例上升即提示当前 oracle 覆盖面不足，
  需扩展（新增 oracle 或新增生成器规则）。当前 InnoDB 锁、崩溃恢复、复制、DDL×DML 域多为 `—`，
  是 oracle 扩展与专用因子立项的重点。

## 4. 与 mutation score 的关系

案例库即 mutation testing 的**变异源**——每个 bug 对应一种"优化器/执行器/存储引擎可能犯的错误模式"：

- 从每个 bug 提取**变异模式**（如 BUG-001 的 hash join 计划选择、BUG-003 的派生表合并丢语义、
  BUG-005 的 gap lock 死锁、BUG-012 的 `_ci` collation 唯一键等价、BUG-020 的 CHECK 约束忽略）。
- 将变异模式注入测试集（如对查询等价变形的中间表达式施加该错误变换，或对 DML/并发场景施加错误锁/事务行为），生成**变异体**。
- 用现有测试集（sqlancer 各 oracle 的等价校验用例）跑变异体，计算 **kill rate**：
  - 被 oracle 检出结果差异 → killed（oracle 有效）。
  - 未被检出 → survived（oracle 对该缺陷盲区，需扩展）。
- **目标**：kill rate ≥ 阈值的 bug 模式视为"已覆盖"；survived 的模式回填到 §2 的 `关联 oracle` 列
  标注 `survived`，并驱动新因子/等价类立项（联动 §3 的 oracle 覆盖审计）。

> 因此 §2 案例表既是"已知缺陷台账"，也是 mutation testing 的变异源种子库——
> 案例越多，变异体覆盖的错误模式越广，mutation score 对 oracle 有效性的评估越可信。

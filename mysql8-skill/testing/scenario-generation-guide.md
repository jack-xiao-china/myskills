# 测试场景生成指南：语法因子 × 语义因子 × 等价类

> 目标：调用本 skill 时，**保证 MySQL 8.4 语法/语义正确**的同时，
> 用**因子 × 等价类组合**最大化测试**广度**（覆盖面）与**深度**（边界/错误类）。
>
> 本指南是 `references/`（语法层）与 `testing/`（测试层）的桥接。

---

## 1. 三层模型与各自职责

| 层 | 载体 | 回答的问题 | 保证 |
|----|------|-----------|------|
| **L0 语法层** | `references/*.md`（命令 synopsis/约束/边界/禁止组合） | "这条 SQL 写得合法吗？" | **语法正确** |
| **L1 语义层** | `domains/*.md`（特性语义/期望行为） | "这输入触发什么行为/MySQL error code？" | **语义正确** |
| **L2 因子层** | `factors/*.md`（跨域因子） | "这个维度有哪些取值，跨哪些域？" | **复用一致** |
| **L3 等价类层** | `domains/*/§3` + `equivalence-classes/*` | "每个取值域分成哪几类，代表值+期望是什么？" | **深度覆盖** |

**调用顺序**：先 L0 保证写得对 → 再 L2 选因子 → 再 L3 选等价类 → 用 L1 校验期望。

**MySQL 特有提示**：MySQL 错误码为**双轨制**——SQLSTATE（5 位 SQL 标准）与 MySQL error number（4 位数字，如 1213/1062/1452）并存。L1/L3 期望须同时标注两者，见 §4.2。

---

## 2. 语法因子 vs 语义因子 vs 等价类（对比）

这三者常被混淆，澄清如下：

| 维度 | 语法因子（L0） | 语义因子（L2） | 等价类（L3） |
|------|--------------|--------------|------------|
| **本质** | 命令参数/子句的可枚举写法 | 影响行为的输入维度 | 输入域的行为等价子集 |
| **来源** | synopsis 的产生式 | domains 的"测试因子"表 | domains 的"等价类与期望行为"表 |
| **粒度** | 单条命令内 | 跨命令/跨域 | 单因子内 |
| **问** | "能写 `ENGINE=InnoDB` 吗" | "storage-engine 这个维度有哪些值" | "InnoDB 触发什么行为" |
| **保证** | 合法性（不报语法错） | 覆盖维度完整性 | 行为可预期性 |
| **例子（CREATE TABLE）** | `[ENGINE={InnoDB\|MyISAM\|...}]` | "storage-engine"因子（见 `factors/`） | InnoDB=行锁+gap lock+外键；MyISAM=表锁无事务（见 `storage-engine.md` §3.1） |

**关系**：语法因子是"写法枚举"，语义因子是"行为维度"，等价类是"每个枚举值的期望"。
**一个语法因子通常对应一个语义因子**（如 synopsis 的 ENGINE 枚举 ↔ storage-engine 因子），
但语义因子可能跨多条命令（如"charset-collation"因子在 CREATE TABLE / CREATE DATABASE / COLLATE 比较 / 索引列排序 都出现）。

---

## 3. 组合方法论

### 3.1 广度策略：跨因子 pairwise（正交）

**广度** = 在有限用例数下覆盖更多因子组合。用 **pairwise（两两组合覆盖）** 而非全交叉
（全交叉 n 因子各 k 值 → kⁿ 爆炸；pairwise 只保证任两因子所有取值组合至少出现一次，用例数 ≈ k·n）。

步骤：
1. 从目标特性的 `domains/` §2 选**因子集**（含 L2 共用因子指针）。
2. 每因子取其等价类**代表值**（L3），不是全取值。
3. 用 pairwise 工具（如 AllPairs/正交表）生成组合矩阵。
4. **强制保留危险组合**（见 §3.3），即使 pairwise 未选中也要单列。

### 3.2 深度策略：每因子全等价类（含边界/错误类）

**深度** = 每个因子不只测一个代表值，而是覆盖其**全部等价类**，尤其：
- **边界类**（§4 边界值表）：VARCHAR 长度上限（65535 行总长）、INT ±2147483648、`datetime` 上限 9999-12-31 23:59:59、`utf8mb4` 4 字节字符。
- **错误类**（期望 MySQL error code）：唯一键冲突 1062（SQLSTATE 23000）、死锁 1213（40001）、锁等待超时 1205（HY000）、外键约束 1452（23000）、NOT NULL 无默认 1364（HY000）、数据超长 1406（22001）。
- **特殊值类**：NaN/NULL/空串/零日期 `'0000-00-00'`/`utf8mb4` 表情符号。

每个因子的等价类应至少含：1 个正常类 + 1 个边界类 + 1 个错误类 + 1 个特殊值类（如适用）。

### 3.3 危险组合清单（必测，pairwise 之外强制覆盖）

危险组合 = 历史假阳性源或语义微妙点，从各域 §5"组合覆盖建议"汇总（MySQL 特有）：

| 危险组合 | 因子组合 | 期望 | 来源 |
|---------|---------|------|------|
| InnoDB gap lock × RR × 范围查询 | storage-engine × isolation-level × 查询形态 | **1213 死锁**（两事务各持 gap lock 互等）| `innodb-locking.md` §3.1 |
| gap lock × RR × `INSERT ... SELECT` | isolation-level × 语句形态 | gap 阻塞 → 1205 锁等待超时 | `innodb-locking.md` §3.2 |
| MyISAM × FULLTEXT 索引 | storage-engine × index-type | MyISAM 无事务，FULLTEXT 可建但并发写锁表 | `indexing.md` §3.3 |
| InnoDB × FULLTEXT × 中文无 `ngram` | index-type × charset-collation | 分词失败，查询不命中 | `indexing.md` §3.4 |
| charset × collation × 列间比较 | charset-collation × 比较 | `utf8mb4_general_ci` vs `utf8mb4_bin` 结果不同 | `type-conversion.md` §3.1 |
| generated column × 索引 × 表达式可变 | schema-evolution × index-type × function-volatility | STORED/VIRTUAL 列索引行为差异 | `indexing.md` §3.5 |
| `XA` 事务 × 崩溃恢复 | transaction-state × crash-recovery | XA PREPARE 后崩溃 → 重新连接可 `XA COMMIT` | `crash-recovery.md` §3.2 |
| 隐式类型转换 × 索引列 | type-conversion × index-type | 字符串列 `WHERE col=123` 不走索引 | `query-optimization.md` §3.3 |
| `STORAGE DISK` × 临时表 × 大结果集 | physical-storage × statement-complexity | Memory 引擎溢出转 Disk | `physical-storage.md` §3.1 |
| `autocommit` × DDL × 隐式提交 | transaction-state × ddl-dml | DDL 隐式 COMMIT 提交未完成事务 | `mvcc-concurrency.md` §3.4 |
| binlog-format=STATEMENT × 非确定性函数 | binlog-format × function-volatility | 主从不一致（`UUID()`/`NOW()`）| `logical-replication.md` §3.1 |
| `READ COMMITTED` × 范围查询 × 无索引 | isolation-level × data-distribution | 不可重复读 + 全表扫描锁 | `mvcc-concurrency.md` §3.2 |
| 唯一索引 × NULL × 多行 | index-type × null-handling | InnoDB 允许多个 NULL（非唯一冲突）| `indexing.md` §3.6 |
| `INSERT IGNORE` × 唯一键 × 死锁 | input-validity × index-type × isolation-level | 1213 而非 1062（锁优先于约束检测）| `innodb-locking.md` §3.3 |
| 级联外键 × 多层 × 自引用 | schema-evolution × null-handling | 深度级联触发隐式锁/性能退化 | `data-integrity.md` §3.2 |
| 分区表 × 唯一索引缺分区键 | partitioning × index-type | 报错 4A9F（ER_UNI_CANT_USE_NO_TABLE）| `partitioning.md` §3.2 |
| 生成列二级索引 × VIRTUAL × 写密集 | index-type × statement-complexity | 写放大 + 隐式计算 | `indexing.md` §3.7 |

---

## 4. 正确性保证机制（调用 skill 时的护栏）

生成每条用例 SQL 时，按此清单校验，**保证语法/语义正确**：

### 4.1 语法正确（L0 护栏）

1. **synopsis 对齐**：SQL 结构符合 `references/` 对应命令的 synopsis 产生式（20 个文件，见 §8）。
2. **禁止组合回避**：不触犯 `references/` 的"Forbidden Combinations"节（如 MyISAM 表不能建外键、`CHECK` 约束在 8.0.16 前被忽略）。
3. **边界不越**：标识符 ≤64B、行总长度 ≤65535、`datetime` 范围、`utf8mb4` 字符字节数、`TEXT`/`BLOB` 大小档位。
4. **依赖完整**：被引用对象（表/列/类型/函数/触发器/事件）已先建；存储引擎支持的目标特性已满足（如外键须 InnoDB）。
5. **SQL mode 对齐**：`STRICT_TRANS_TABLES` 下超长/无默认值会报错而非截断/填默认；`ONLY_FULL_GROUP_BY` 影响 GROUP BY 合法性。

### 4.2 语义正确（L1 护栏）

1. **期望对齐**：用例的预期结果/MySQL error code 必须能在 `domains/` §3 等价类表查到。
2. **双轨归类**：期望 MySQL error code 按 `equivalence-classes/sqlstate-expectation.md` 归 A/B/C，**SQLSTATE + MySQL error number 双轨标注**：
   - **A 容忍** → 可作"预期失败"用例，进 `COMMON_EXPECTED_SQLSTATES`。
   - **B 关注点** → 须配生成器约束（不能光靠容忍，如死锁 1213、锁等待 1205）。
   - **C 工具层** → 不计 oracle 失败（如连接断开、客户端超时）。
   - 常见归类锚点：
     | MySQL error | SQLSTATE | 含义 | 典型归类 |
     |------------|---------|------|---------|
     | 1062 | 23000 | 唯一键冲突 | A（约束冲突，预期可重现）|
     | 1213 | 40001 | 死锁回滚 | **B**（并发根因，生成器须控制并发度）|
     | 1205 | HY000 | 锁等待超时 | **B**（与 `innodb_lock_wait_timeout` 联动）|
     | 1452 | 23000 | 外键约束失败 | A |
     | 1364 | HY000 | NOT NULL 无默认（非 STRICT 下为警告）| B（受 SQL mode 影响）|
     | 1406 | 22001 | 数据超长 | A（STRICT 下）/ 截断（非 STRICT）|
     | 1048 | 23000 | 列不能为 NULL | A |
     | 1264 | 22003 | 数值超范围 | A |
3. **等价前提**：等价变形类用例（NoREC/EET/TLP）须满足等价前提（同快照、同隔离级、同 `sql_mode`、同 `charset/collation`），见 `mvcc-concurrency.md`。

### 4.3 一致性护栏（L2）

1. 跨命令引用同一共用因子时，取值须与 `factors/` 定义一致（如多处用"storage-engine"，值域统一为 InnoDB/MyISAM/Memory/CSV/Archive/NDB；"index-type"统一为 clustered/secondary/fulltext/spatial/desc-index/function-based/invisible）。
2. 同一 MySQL error code 在不同域归类不同时，按 `sqlstate-expectation.md` §判定规则上下文判定
   （如 1213 在 innodb-locking 域归 B，单线程无并发上下文不适用）。
3. **binlog-format 因子联动**：`STATEMENT` 模式下非确定性函数（`UUID()`/`RAND()`/`NOW()`）触发生成器侧约束（不进等价变形 oracle）。

---

## 5. 端到端示例：CREATE INDEX（MySQL 索引类型组合）

**目标**：生成 MySQL CREATE INDEX 测试用例，覆盖 clustered/secondary/fulltext/spatial/DESC/函数/invisible 全索引类型，保证语法语义正确 + 广度深度。

### Step 1 — L0 语法因子（from `references/ddl-dml.md` + `ddl-dml-extended.md` synopsis）
```
CREATE [UNIQUE | FULLTEXT | SPATIAL] INDEX index_name
  [index_type] ON tbl_name (key_part,...)
  [index_option]
  [algorithm_option | lock_option | algorithm_and_lock_option] ...

key_part: col_name [(length)] [ASC | DESC]
index_type: USING {BTREE | HASH}        -- 仅语法保留，InnoDB 实际只 BTREE
index_option: {
    KEY_BLOCK_SIZE [=] value
  | index_type                            -- 重复语法位
  | WITH PARSER parser_name               -- FULLTEXT 专用
  | COMMENT 'string'
  | {VISIBLE | INVISIBLE}
  | ENGINE_ATTRIBUTE [=] 'string'
}
algorithm_option: ALGORITHM [=] {DEFAULT | INPLACE | COPY}
lock_option: LOCK [=] {DEFAULT | NONE | SHARED | EXCLUSIVE}
```
语法因子：UNIQUE/FULLTEXT/SPATIAL / key_part 形态（列/列前缀/表达式/DESC）/ USING / WITH PARSER / VISIBLE-INVISIBLE / ALGORITHM / LOCK。

### Step 2 — L2 语义因子（from `indexing.md` §2 + 共用因子指针）
- index-type（共用）：clustered（PK）/secondary/fulltext/spatial/desc-index/function-based/invisible
- storage-engine（共用，MySQL 特有）：InnoDB / MyISAM / Memory
- charset-collation（共用，MySQL 特有）：`utf8mb4_general_ci` / `utf8mb4_bin` / `latin1_swedish_ci`
- function-volatility（共用）：DETERMINISTIC / NOT DETERMINISTIC（MySQL 函数稳定性，等价 PG IMMUTABLE/STABLE/VOLATILE）
- null-handling（共用）：NULL 允许 / NOT NULL / 多 NULL 行

### Step 3 — L3 等价类（from `indexing.md` §3 + factors/index-type.md）
| 因子 | 等价类 | 代表 | 期望 MySQL error | 归类 |
|------|--------|------|-----------------|------|
| index-type | EC1 clustered（PK）| `PRIMARY KEY(id)` InnoDB | 聚簇存储，成功 | A |
| index-type | EC2 secondary BTREE | `INDEX(c)` | 成功 | A |
| index-type | EC3 fulltext | `FULLTEXT INDEX(body)` InnoDB+`ngram` | 成功（需 `ngram` parser 支持中文）| A |
| index-type | EC4 spatial | `SPATIAL INDEX(g)`（列须 `NOT NULL`）| 成功 | A |
| index-type | EC5 DESC index | `INDEX(c DESC)` 8.0+ | 降序存储，成功 | A |
| index-type | EC6 function-based | `INDEX(LOWER(name))` 8.0+ | 成功（须 DETERMINISTIC）| A |
| index-type | EC7 invisible | `INDEX(c) INVISIBLE` | 建成功但优化器不用 | A |
| index-type | EC8 fulltext × MyISAM × 中文无 ngram | MyISAM `FULLTEXT(body)` 无 `ngram` | 分词失败，查询不命中（语义错）| **B** |
| function-volatility | EC5 误标（NOT DETERMINISTIC 标 DETERMINISTIC）| `RAND()` 列入函数索引 | 索引结果错误（高危）| **B** |
| null-handling | EC 多 NULL + UNIQUE | `UNIQUE(c)` 列允许 NULL，多行 NULL | InnoDB 允许多 NULL（不报 1062）| A |

### Step 4 — 广度：pairwise 矩阵（index-type × storage-engine × charset-collation × null-handling）
取每因子代表值，pairwise 生成 ~14 组合。**强制保留危险组合**（§3.3）：
- fulltext × MyISAM × `utf8mb4` × 无 `ngram` → 分词失败（B 类，必测反例）
- fulltext × InnoDB × `utf8mb4` × `ngram` → 成功（对照）
- function-based × InnoDB × `utf8mb4_bin` × NOT NULL → 成功（基线）
- invisible × InnoDB × 任意 → 建成功但不用（验证 `optimizer_switch`）

### Step 5 — 深度：function-volatility 全等价类
对"函数索引"这一因子单独走全 EC：EC1 DETERMINISTIC 纯函数（`LOWER`）/ EC2 含 `NOW()`（NOT DETERMINISTIC）/ EC3 含 `RAND()`（NOT DETERMINISTIC）/ EC5 误标（B 类，高危必测）。重点测 EC5：MySQL 8.0+ 函数索引要求表达式确定性，若实际非确定却强制索引，查询结果可能不一致（违反 MR3 等价前提）。

### Step 6 — 护栏校验
- 语法：CREATE INDEX synopsis 对齐 ✓；`SPATIAL` 列须 `NOT NULL` ✓；`FULLTEXT ... WITH PARSER ngram` 仅 InnoDB/MyISAM ✓；标识符 ≤64B ✓。
- 语义：期望 MySQL error 1062/1213 在 `indexing.md` §3 可查 ✓；双轨标注 SQLSTATE 23000/40001 ✓；归 A/B 类 ✓。
- 一致：index-type / storage-engine / charset-collation 值域与 `factors/` 一致 ✓。
- SQL mode：`STRICT_TRANS_TABLES` 下不涉及超长截断 ✓；`ONLY_FULL_GROUP_BY` 不影响 CREATE INDEX ✓。

→ 产出：语法语义正确 + 广度（pairwise 覆盖 4 因子组合）+ 深度（function-volatility 全 EC 含错误类与高危误标）+ MySQL 特有 fulltext × ngram × storage-engine 危险组合。

### 5.1 端到端示例：InnoDB gap lock 死锁（MySQL 特有，B 类根因域）

**目标**：构造 InnoDB 在 REPEATABLE READ 下范围查询产生 gap lock，两事务互相持有对方需要的 gap lock，触发 1213 死锁。
验证 sqlancer 生成器侧已控制并发度与隔离级（`MySQLExpressionGenerator` + `COMMON_EXPECTED_SQLSTATES` 不容忍 1213）。

### Step 1 — L0 语法因子（from `references/transaction-locking.md` synopsis）
```
BEGIN | START TRANSACTION;
SELECT ... WHERE range_predicate FOR UPDATE;   -- 触发 gap lock（RR + 范围 + 行锁）
INSERT INTO t ... ;                              -- 落入对方 gap lock 区间
COMMIT | ROLLBACK;
SET TRANSACTION ISOLATION LEVEL {READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE};
SET innodb_lock_wait_timeout = N;
```
语法因子：`BEGIN`/`START TRANSACTION` / `FOR UPDATE` / 范围谓词形态 / `INSERT` 目标区间 / `SET TRANSACTION ISOLATION LEVEL` / `innodb_lock_wait_timeout`。

### Step 2 — L2 语义因子（from `innodb-locking.md` §2 + 共用因子指针）
- storage-engine（共用）：InnoDB（gap lock 仅 InnoDB）/ MyISAM（表锁，对照）
- isolation-level（共用）：REPEATABLE READ（默认，gap lock 生效）/ READ COMMITTED（无 gap lock，对照）
- lock-mode（共用）：next-key lock / gap lock / record lock
- concurrency-degree（共用）：2 事务并发 / 单线程对照
- data-distribution（共用）：连续区间 / 稀疏区间（gap 大小不同）
- predicate-shape（共用）：等值（命中记录）/ 范围（`BETWEEN`/`>`/`<`，触发 gap lock）

### Step 3 — L3 等价类（from `innodb-locking.md` §3.1 + §3.2）
| 因子组合 | 等价类 | 代表 | 期望 MySQL error | 归类 |
|---------|--------|------|-----------------|------|
| storage-engine × isolation × predicate | EC1 InnoDB×RR×范围 | `SELECT ... WHERE id BETWEEN 10 AND 20 FOR UPDATE` | 持 gap lock [10,20) | A（行为正常）|
| EC1 × concurrency | EC2 两事务互持 gap | T1 锁 [10,20)，T2 锁 [15,25)，各 INSERT 落对方 gap | **1213 死锁**（一事务被选为 victim 回滚）| **B**（v2.7.x 根因域）|
| isolation × predicate | EC3 RC×范围 | READ COMMITTED 下相同范围查询 | 无 gap lock，无死锁（对照）| A |
| storage-engine | EC4 MyISAM | MyISAM 表相同操作 | 表锁，无死锁（并发退化）| A |
| EC2 × timeout | EC5 锁等待超时 | 单向 gap 阻塞 + `innodb_lock_wait_timeout=1` | **1205** Lock wait timeout | **B** |

### Step 4 — 广度：pairwise 矩阵（storage-engine × isolation × predicate × concurrency）
取每因子代表值，pairwise 生成 ~10 组合。**强制保留危险组合**（§3.3）：
- InnoDB × RR × 范围 × 2 事务 → 1213 死锁（B 类，必测反例）
- InnoDB × RR × 等值命中 × 2 事务 → record lock，无死锁（对照）
- InnoDB × RC × 范围 × 2 事务 → 无 gap lock，无死锁（对照，验证隔离级影响）
- MyISAM × 任意 × 任意 × 2 事务 → 表锁串行（对照，验证 storage-engine 影响）

### Step 5 — 深度：isolation-level 全等价类
对"isolation-level"因子单独走全 EC：RR（gap lock）/ RC（无 gap lock）/ SERIALIZABLE（隐式加锁）/ READ UNCOMMITTED（无锁读，脏读）。重点测 RR × 范围 = gap lock 这一 B 类根因，验证生成器侧隔离级约束生效。

### Step 6 — 护栏校验
- 语法：`BEGIN`/`SELECT ... FOR UPDATE`/`SET TRANSACTION ISOLATION LEVEL` synopsis 对齐 ✓；`FOR UPDATE` 须在事务内 ✓。
- 语义：1213 死锁在 `innodb-locking.md` §3.1 可查 ✓；**双轨标注** SQLSTATE 40001 / MySQL error 1213 ✓；**归 B 类**（关注点，非容忍集）✓。
- 生成器约束：1213 归 B → sqlancer 生成器侧控制并发度（`concurrency-degree` 因子受限）+ 隔离级约束，**不进 `COMMON_EXPECTED_SQLSTATES`** 容忍集 ✓。
- 一致：storage-engine / isolation-level / lock-mode 值域与 `factors/` 一致 ✓。
- 等价前提：死锁场景**不进** NoREC/TLP 等价变形 oracle（并发场景违反"同快照"前提）✓。

**版本门控**：MySQL 8.4 默认隔离级仍为 REPEATABLE READ，gap lock 行为未变；`innodb_lock_wait_timeout` 默认 50s。回归点 = 验证生成器侧 `concurrency-degree` 与隔离级约束生效（不应在单线程 oracle 中出现 1213）。

→ 产出：覆盖 MySQL 特有 B 类根因域（InnoDB gap lock 死锁）+ 广度（storage-engine × isolation × predicate × concurrency pairwise）+ 深度（isolation-level 全 EC）+ 生成器侧 B 类护栏 + 双轨 error code 标注。

---

## 6. 调用清单（invocation checklist）

当用本 skill 设计/生成 MySQL 测试用例时，按此流程：

1. **定位特性域**：在 `testing/README.md` 域索引找到目标特性 → 打开 `domains/<area>.md`。
2. **取语法骨架**：从 `references/`（20 文件，见 §8）对应命令取 synopsis + 禁止组合 + 边界（L0）。
3. **取语义因子**：从域 §2 取因子集，跟随"共用因子"指针到 `factors/`（25 因子）取跨域值域（L2）。
4. **取等价类**：从域 §3 取每因子等价类 + 代表值 + 期望 MySQL error code（L3）。
5. **双轨归类**：到 `equivalence-classes/sqlstate-expectation.md` 把期望 **SQLSTATE + MySQL error number 双轨** 归 A/B/C。
6. **广度**：pairwise 跨因子组合 + 强制保留域 §5/§3.3 危险组合（含 gap lock 死锁/fulltext×ngram/charset×collation 等 MySQL 特有组合）。
7. **深度**：每关键因子走全 EC（正常+边界+错误+特殊值，含 `'0000-00-00'`/`utf8mb4` 表情符号/`RAND()` 等 MySQL 特殊值）。
8. **护栏**：§4 三层校验（语法/语义/一致性），含 SQL mode 对齐与双轨 error code 标注。
9. **版本门控**：到 `version-delta/` 查 MySQL 8.4 特性变更（如降序索引 8.0+、函数索引 8.0+、`CHECK` 约束 8.0.16+ 强制、`utf8mb3`→`utf8mb4` 迁移），补回归点。

---

## 7. 覆盖度量化指标

调用 skill 后可按以下指标评估用例集质量：

| 指标 | 定义 | 目标 |
|------|------|------|
| 语法合法率 | 用例 SQL 通过 L0 synopsis 校验比例 | 100% |
| 期望可查率 | 用例期望能在 domains §3 查到的比例 | 100% |
| 双轨标注率 | 期望同时标注 SQLSTATE + MySQL error number 的比例 | 100% |
| 因子覆盖广度 | 被测特性因子被覆盖的比例 | ≥80% |
| EC 覆盖深度 | 关键因子等价类被覆盖的比例（含边界/错误类）| ≥90% |
| 危险组合命中率 | §3.3 危险组合清单被覆盖的比例 | 100% |
| 归类一致率 | MySQL error code 归类与 sqlstate-expectation 一致的比例 | 100% |
| SQL mode 对齐率 | 用例 `sql_mode` 显式声明且与期望一致的比例 | 100% |

---

## 8. 与 sqlancer 的对接

- **生成器**：按 §6 步骤 1–6 生成 SQL，L0 护栏即 sqlancer 的 `SQLQueryAdapter` 合法性校验；
  MySQL 侧由 `MySQLExpressionGenerator` / `MySQLTableGenerator` / `MySQLInsertGenerator` 等生成器产出，须遵守 B 类约束（不生成死锁场景于单线程 oracle、不生成非确定函数索引）。
- **oracle 容忍集**：§6 步骤 5 的 A 类 = `COMMON_EXPECTED_SQLSTATES`
  （MySQL 侧包含 1062/23000、1452/23000、1048/23000、1264/22003、1406/22001 等约束冲突类）。
- **B 类约束**：§6 步骤 5 的 B 类（如死锁 1213/40001、锁等待 1205/HY000、NOT NULL 受 SQL mode 影响 1364）→
  生成器侧控制（`concurrency-degree` 受限、隔离级约束、`sql_mode` 显式 SET），**非容忍集**。
- **MySQL oracle 类型**：
  - **NoREC**：优化器开启/关闭等价（MR3），MySQL 侧 `SET optimizer_switch='...=off'` 对照，须满足等价前提。
  - **TLP**：谓词拆分等价（MR4–MR6），`WHERE p AND q` vs `WHERE p INTERSECT WHERE q` 等，须无 VOLATILE 函数参与。
  - **CERT**（Cardinality Estimation）：基数估计对照，MySQL 侧 `EXPLAIN` rows 估算。
  - **.mysqltLC / 事务 oracle**：MySQL 特有的事务/复制等价 oracle，须 `binlog-format` 因子对齐。
- **等价变形 oracle**（NoREC/TLP/CERT）：须满足 §4.2.3 等价前提（同快照、同隔离级、同 `sql_mode`、同 `charset/collation`、无非确定函数），
  深度策略的"错误类"用例对应 oracle 的"预期失败"分支（A 类进容忍集，B 类不进）。
- **references/ 20 文件清单**（L0 语法层覆盖范围）：
  1. `account-management.md` 2. `show-statements.md` 3. `table-maintenance.md` 4. `transaction-locking.md`
  5. `prepared-statements.md` 6. `compound-statements.md` 7. `utility-statements.md` 8. `replication-statements.md`
  9. `resource-group.md` 10. `component-plugin-clone.md` 11. `ddl-dml-extended.md`
  12. `ddl-dml.md` 13. `data-types.md` 14. `functions-operators.md` 15. `language-structure.md`
  16. `partitioning.md` 17. `replication.md` 18. `stored-objects.md` 19. `character-sets.md` 20. `innodb-system-tables.md`
- **factors/ 25 因子清单**（pg183 21 + MySQL 4）：
  - 复用 pg183 21：access-method / concurrency-degree / data-distribution / data-type-category / data-volume /
    function-volatility / input-validity / isolation-level / join-shape / locale-encoding / lock-mode / null-handling /
    numeric-precision / parallel-safety / predicate-shape / privilege-role / schema-evolution / statement-complexity /
    text-encoding / timestamp-timezone / transaction-state
  - MySQL 新增 4：**storage-engine**（InnoDB/MyISAM/Memory/CSV/Archive/NDB）/ **binlog-format**（STATEMENT/ROW/MIXED）/
    **charset-collation**（`utf8mb4_general_ci`/`utf8mb4_bin`/`latin1_swedish_ci` 等）/ **index-type**（clustered/secondary/fulltext/spatial/desc-index/function-based/invisible）

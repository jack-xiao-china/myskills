# 数据完整性约束（Data Integrity Constraints）

> 官方章节：§1.7.3 How MySQL Deals with Constraints（PDF 第 3781 行起，含 PK/UNIQUE §1.7.3.1、
> FK §1.7.3.2、ENUM/SET §1.7.3.3）；CREATE TABLE 约束语法见 §15.1.20.5 FOREIGN KEY Constraints
>（PDF 第 121892 行起）与 §15.1.20.6 CHECK Constraints（PDF 第 122242 行起）；原子 DDL 见
> §15.1.1 Atomic Data Definition Statement Support（PDF 第 116803 行起）。命令层面见
> `references/ddl-dml.md`（CREATE/ALTER TABLE 约束子句）。
> 约束 = 列级/表级声明，对写入/更新行强制校验；违反时按 MySQL 错误码（23000 SQLSTATE 类）报错。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

MySQL 8.4 约束体系与 PG 差异显著：FK 仅 InnoDB/NDB、CHECK 8.0.16+ 真正强制、MATCH 子句无效化、
无 DEFERRABLE 时序控制、ENUM/SET 值约束依赖 SQL mode、原子 DDL（8.0+）。

- **PRIMARY KEY（§1.7.3.1 / §15.1.20）**：InnoDB 下 PK 即**聚簇索引**（数据按 PK 物理排序）；
  非显式声明 NOT NULL 的 PK 列被**静默改为 NOT NULL**（§15.1.20.7，PDF 122350）。一表至多一个 PK。
  违反（重复/NULL）→ **错误 1062 ER_DUP_ENTRY** / 1048。InnoDB 自动回滚语句；非事务引擎停在出错行。
- **UNIQUE（§1.7.3.1 / §15.1.20）**：InnoDB 下为**二级唯一索引**（与 PK 聚簇区分）。默认两 NULL 不
  视为相等（允许多个含 NULL 的重复行）——**MySQL 无 `NULLS NOT DISTINCT` 等价物**。违反 → **1062**。
  `INSERT IGNORE` 跳过违反行并继续（§1.7.3.1，PDF 3858）。
- **FOREIGN KEY（§1.7.3.2 / §15.1.20.5）**：**仅 InnoDB 与 NDB 支持**（§1.7.3.1，PDF 3865）。
  语法：`[CONSTRAINT [symbol]] FOREIGN KEY [index_name] (col,...) REFERENCES tbl (col,...)
  [ON DELETE/UPDATE option]`，option = `RESTRICT | CASCADE | SET NULL | NO ACTION | SET DEFAULT`。
  - **MATCH 子句无效**：`MATCH FULL/PARTIAL/SIMPLE` 语法接受但被忽略，**恒为 MATCH SIMPLE 语义**
    （任一引用列 NULL 即豁免）；且会导致 ON DELETE/UPDATE 子句被忽略（§1.7.3.2，PDF 3876–3879）。
  - **NO ACTION = RESTRICT**：MySQL 不支持推迟检查，NO ACTION 即时拒绝，等同 RESTRICT
    （§1.7.3.2，PDF 3873；§15.1.20.5，PDF 122004）。NDB 例外：NO ACTION 为推迟检查。
  - **SET DEFAULT 被解析但 InnoDB/NDB 拒绝**：建表即报错（§15.1.20.5，PDF 122009）。
  - **引用列须有索引**：MySQL 自动在子表创建索引（若不存在）；前缀索引不支持 → BLOB/TEXT 不可作 FK 列
    （§15.1.20.5，PDF 121966）。
  - **引用非唯一键已废弃**：需 `restrict_fk_on_non_standard_key` 启用，未来移除（PDF 121956–121963）。
  - 父子表须同引擎、不可临时表；自引用 FK 允许（但不可自列引用）；FK 不可引用虚拟生成列；
    InnoDB 用户分区表不支持 FK；有 FK 关系的表不可换引擎（须先删 FK）。
  - **级联 FK 动作不激活触发器**（§15.1.20.5，PDF 121996）。
  - 违反：子表插引用不存在值 → **1452**；删/改父表被引用行 → **1451**。
- **CHECK（§15.1.20.6）**：`[CONSTRAINT [symbol]] CHECK (expr) [[NOT] ENFORCED]`。
  - **8.0.16+ 真正强制**（之前版本解析但忽略）。expr 须为 TRUE **或 UNKNOWN（NULL 视为通过）**，
    FALSE 即违反 → **错误 3819**（8.0.16+）。IGNORE 语句下变为警告并跳过该行（PDF 122329）。
  - 命名：省略则生成 `<table>_chk_<N>`（1,2,3…）；最长 64 字符；大小写敏感、重音不敏感；
    **每 schema 内唯一**（不同表不可同名 CHECK，§15.1.20.6，PDF 122299–122305）。
  - expr 限制：可用非生成列与生成列（除 AUTO_INCREMENT 列与他表列）；仅确定性内置函数
    （`NOW()`/`CONNECTION_ID()`/`CURRENT_USER()` 等非确定性被禁）；禁存储/可加载函数、参数、
    变量、子查询（PDF 122309–122321）。
  - **FK 参照动作列不可用于 CHECK，反之亦然**（PDF 122322）。
  - `NOT ENFORCED`：仅元数据，不校验；`ENFORCED`（默认）校验。
  - 求值时机：INSERT/UPDATE/REPLACE/LOAD DATA/LOAD XML；类型隐式转换按 MySQL 规则；
    求值使用当时的 SQL mode（PDF 122325–122340）。
- **NOT NULL**：列须非 NULL。**与 PG 不同**：MySQL NOT NULL 列在**非 STRICT 模式**下插入缺失值时
  取**隐式默认值**（数值=0、字符串=''、日期='0000-00-00'）并告警，而非报错；**STRICT 模式**下
  缺值 → **错误 1364 ER_NO_DEFAULT_FOR_FIELD**（或 1048）。PK 列强制 NOT NULL（§15.1.20.7）。
- **DEFAULT（§15.1.20）**：含字面量与 `CURRENT_TIMESTAMP`（用于 TIMESTAMP/DATETIME 列）、
  `CURRENT_DATE`、表达式默认值（8.0.13+，须用括号包裹且为确定性）。BLOB/TEXT 8.0.13+ 可有默认值。
  DEFAULT 序列（`NEXT VALUE FOR`）8.0 起 removed，改用 `AUTO_INCREMENT`。
- **AUTO_INCREMENT（§5.6.9 / §15.1.20）**：列须为整数/浮点（浮点已废弃警告）键列；一表至多一个；
  自动生成唯一递增值。InnoDB 下取值基于 AUTO_INCREMENT 计数器（`AUTO_INCREMENT` 表选项），
  单调性受 `innodb_autoinc_lock_mode` 影响。重复利用受 `AUTO_INCREMENT` 起始值与重启行为约束。
  不可用于 CHECK expr、不可为生成列。
- **ENUM 值约束（§1.7.3.3 / §13.3.5）**：`ENUM('a','b','c')` 限定取值集合。**STRICT 模式**下非法值
  （如 `'d'`、`'ax'`、空串）→ 错误；非 STRICT → 插入**错误成员（0 / 空串）**并告警。
  `INSERT IGNORE` 强制走非 STRICT 路径：ENUM 非法值变为 0（§1.7.3.3，PDF 3907–3916）。
- **SET 值约束（§1.7.3.3 / §13.3.6）**：`SET('a','b','c')` 限定子集组合。STRICT 下非法子串 → 错误；
  非 STRICT / IGNORE → 删除非法子串保留合法部分（如 `'a,x,b,y'` → `'a,b'`）并告警
  （PDF 3910–3916）。空串为合法 SET 值。
- **原子 DDL（§15.1.1，8.0+）**：DDL 语句将数据字典更新、存储引擎操作、binlog 写入合并为**单一原子操作**，
  要么全提交要么全回滚（即使服务器中途停机）。**仅 InnoDB 支持**；非 InnoDB 表的 DDL 不原子。
  - **非事务 DDL**：DDL（原子或非）隐式提交当前事务，**不可在事务内执行**（PDF 116813）。
  - DROP TABLE：所有表均原子引擎则全原子，否则非原子引擎表先删；**表不存在即报错且无变更**
    （PDF 116865）。DROP DATABASE 原子（目录删除不在原子操作内，PDF 116867）。
  - InnoDB 通过 `mysql.innodb_ddl_log` 隐藏表实现 redo/rollback（PDF 116901）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[input-validity](../factors/input-validity.md)（约束违反触发） ·
> [null-handling](../factors/null-handling.md)（MATCH SIMPLE / ENUM 错误成员） ·
> [storage-engine](../factors/storage-engine.md)（FK 仅 InnoDB） ·
> [transaction-state](../factors/transaction-state.md)（原子 DDL 隐式提交 / IGNORE 行为）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)
>（23000 类归 A 容忍；隐式提交/非事务 DDL 归 C 顺序）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 约束类型 | NOT NULL / CHECK / UNIQUE / PRIMARY KEY / FOREIGN KEY / DEFAULT / AUTO_INCREMENT / ENUM / SET | §1.7.3、§15.1.20 |
| 存储引擎 | InnoDB / MyISAM / MEMORY / NDB（FK 仅 InnoDB+NDB） | §1.7.3.1、§15.1.20.5 |
| SQL mode（STRICT） | STRICT_TRANS_TABLES 启用 / 禁用 | §1.7.3.3、§7.1.11 |
| referential action（仅 FK） | RESTRICT / CASCADE / SET NULL / NO ACTION / SET DEFAULT（InnoDB 拒绝） | §15.1.20.5 |
| MATCH（仅 FK，无效） | MATCH FULL / MATCH PARTIAL / MATCH SIMPLE（恒 SIMPLE） | §1.7.3.2 |
| CHECK ENFORCED | ENFORCED（默认）/ NOT ENFORCED | §15.1.20.6 |
| IGNORE 修饰 | 无 / INSERT IGNORE / UPDATE IGNORE / LOAD DATA IGNORE | §1.7.3.1、§15.1.20.6 |
| NULL 语义（UNIQUE） | NULLS DISTINCT（默认，MySQL 无 NOT DISTINCT） | §1.7.3.1 |
| AUTO_INCREMENT 锁模式 | innodb_autoinc_lock_mode=0/1/2 | §5.6.9、§17.6 |
| 原子 DDL | InnoDB（原子）/ 非 InnoDB（不原子） | §15.1.1 |
| 表形态 | 普通 / 临时 / 分区（InnoDB 分区表无 FK） | §15.1.20.5 |

## 3. 等价类与期望行为

### 3.1 PRIMARY KEY / UNIQUE

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 PK/UNIQUE 重复 | 插入与已有行完全相同的约束列值 | **报错 1062 ER_DUP_ENTRY** `(A)` |
| EC1b PK 列静默 NOT NULL | `PRIMARY KEY(c)` 未显式 NOT NULL，插 NULL | 列被静默改 NOT NULL → **报错 1048** |
| EC1c UNIQUE 多 NULL | `UNIQUE(a)` 插两行 a=NULL | **不报错**（NULLS DISTINCT，MySQL 默认） |

### 3.2 FOREIGN KEY

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC2 FK 引用不存在 | 子表插引用列值不在父表 | **报错 1452** `(A)` |
| EC2b 删父被引用行 | 删父表中被子表引用的行（RESTRICT/NO ACTION） | **报错 1451** |
| EC3 ON DELETE CASCADE | 删父行 | 子表引用行级联删除 |
| EC3b ON UPDATE CASCADE | 改父键 | 子表引用列同步更新 |
| EC3c ON DELETE SET NULL | 删父行（子列非 NOT NULL） | 子引用列置 NULL |
| EC3d SET DEFAULT 被拒 | `ON DELETE SET DEFAULT` 建表 | InnoDB/NDB **建表报错**（解析但拒绝） |
| EC3e NO ACTION=RESTRICT | NO ACTION 删父行 | 立即拒绝，等同 RESTRICT（无推迟） |
| EC3f MATCH 子句无效 | `MATCH FULL` + ON DELETE CASCADE + 部分 NULL 引用 | MATCH 被忽略 → 恒 SIMPLE；**ON DELETE 子句可能被忽略** |
| EC3g 非 InnoDB 无 FK | MyISAM 表建 FK | 静默忽略（不报错，不强制） |
| EC3h 分区表无 FK | InnoDB 用户分区表建 FK | **报错** |

### 3.3 CHECK

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC4 CHECK 违反（8.0.16+） | `CHECK(price>0)` 插 price=-1 | **报错 3819** `(A)`（8.0.16+） |
| EC4b CHECK NULL 通过 | `CHECK(price>0)` 插 price=NULL | NULL 视为 UNKNOWN，**不报错** |
| EC4c NOT ENFORCED | `CHECK(c) NOT ENFORCED` 插违反行 | 不校验，正常插入 |
| EC4d 非确定性函数 | `CHECK(NOW() > '2020')` | **建表报错**（NOW 非确定性） |
| EC4e 子查询禁用 | `CHECK((SELECT 1)>0)` | **建表报错** |
| EC4f IGNORE 降级 | INSERT IGNORE 违反 CHECK | 警告 + 跳过该行（非错误） |
| EC4g CHECK+FK 动作互斥 | FK ON DELETE CASCADE 列用于 CHECK expr | **建表报错** |

### 3.4 NOT NULL / DEFAULT

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC5 NOT NULL STRICT | STRICT 模式插 NOT NULL 列缺值 | **报错 1364 / 1048** `(A)` |
| EC5b NOT NULL 非 STRICT | 非 STRICT 插 NOT NULL 列缺值 | 取隐式默认（0/''/0000-00-00）+ 告警 |
| EC6 DEFAULT CURRENT_TIMESTAMP | `DEFAULT CURRENT_TIMESTAMP` 插行不指定该列 | 自动填当前时间戳 |
| EC6b 表达式默认值 | `DEFAULT (expr)`（8.0.13+） | 求值并填入；非确定性 expr 报错 |

### 3.5 AUTO_INCREMENT

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC7 AUTO_INCREMENT 唯一性 | 连续插入后查值 | 唯一递增；重复利用受锁模式影响 |
| EC7b 一表多个 AUTO_INCREMENT | 两列声明 AUTO_INCREMENT | **报错** |
| EC7c AUTO_INCREMENT 非 键列 | 非键列声明 AUTO_INCREMENT | **报错**（须为键列） |

### 3.6 ENUM / SET

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC8 ENUM 非法值 STRICT | `ENUM('a','b')` 插 'd'（STRICT） | **报错** |
| EC8b ENUM 非法值非 STRICT | `ENUM('a','b')` 插 'd'（非 STRICT） | 插入错误成员 0/空串 + 告警 |
| EC8c ENUM IGNORE | INSERT IGNORE 插 'd' | 强制非 STRICT 路径 → 值为 0 |
| EC10 SET 非法子串 STRICT | `SET('a','b')` 插 'a,d'（STRICT） | **报错** |
| EC10b SET 非法子串非 STRICT | `SET('a','b')` 插 'a,x,b,y'（非 STRICT） | 删非法子串 → 'a,b' + 告警 |

### 3.7 原子 DDL（8.0+）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC9 DDL 回滚 | DROP TABLE 中途失败（表不存在） | 无变更，原子回滚 |
| EC9b DROP TABLE 全原子 | 多表全 InnoDB，其一不存在 | 整体报错，**无任何表被删** |
| EC9c DDL 隐式提交 | 事务内执行 CREATE TABLE | DDL 隐式 COMMIT 前置事务 |
| EC9d 非 InnoDB 不原子 | MyISAM 表 DDL 中断 | 可能留下不一致状态 |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 约束名长度 | 64 字符（CHECK 命名；超长） | 报错 |
| FK 约束名唯一性 | 同库内 CONSTRAINT symbol 重复 | **报错 1005 (errno 121)** |
| FK 引用列类型 | 整数大小/符号须一致；串类型长度可异但字符集/collation 须同 | 不匹配 → 报错 |
| FK 引用 BLOB/TEXT | 前缀索引不支持 | **报错**（不可作 FK 列） |
| AUTO_INCREMENT 浮点 | FLOAT/DOUBLE 列声明 AUTO_INCREMENT | 废弃警告（8.0+） |
| 一表 AUTO_INCREMENT 数 | 上限 1 | 多于一个 → 报错 |
| UNIQUE 列数 | 索引列上限（约 16 列 / 3072 字节） | 超出 → 报错 |
| CHECK expr 引用 AUTO_INCREMENT 列 | CHECK 引用 AUTO_INCREMENT 列 | **报错** |
| SET 成员数 | 64 成员上限 | 超出 → 报错 |
| MATCH 子句 | 语法接受但无效 | 恒 SIMPLE 语义，不可依赖 |
| 表达式 DEFAULT 确定性 | `DEFAULT (NOW())` | **报错**（非确定性） |

## 5. 组合覆盖建议

- **约束类型 × 存储引擎 × SQL mode** pairwise：FK 仅 InnoDB 维度有 MATCH/action；
  NOT NULL/ENUM/SET 维度有 STRICT；用正交表覆盖 EC1–EC10 主路径。
- **危险组合**：
  - `ON DELETE CASCADE` + 多层 FK 链：级联深度与触发器不激活（PDF 121996），锁/死锁风险
    （归 B），见 `innodb-locking.md`。
  - `MATCH FULL` + ON DELETE CASCADE（EC3f）：MATCH 致 ON 子句被忽略，行为反直觉，等价校验重点。
  - `NO ACTION` vs `RESTRICT`（EC3e）：MySQL 无推迟语义，二者等价，与 PG 行为相反。
  - STRICT × ENUM/SET（EC8/EC10）：同值在不同 SQL mode 下行为分裂（错误 vs 隐式默认/截断）。
  - `INSERT IGNORE` × CHECK/UNIQUE（EC4f/EC1）：错误降级为警告，oracle 易漏警告路径。
  - 非 InnoDB 表建 FK（EC3g）：静默忽略不报错，与 PG 全引擎支持差异大。
  - 原子 DDL × 隐式提交（EC9c）：DDL 在事务内隐式 COMMIT，破坏事务边界，见 `mvcc-concurrency.md`。
- **表形态 × 约束**：InnoDB 用户分区表不支持 FK（EC3h）；临时表不可 FK；
  PK 列静默 NOT NULL（EC1b）跨表形态一致。
- **AUTO_INCREMENT × 锁模式**：`innodb_autoinc_lock_mode` 影响 "INSERT ... SELECT" 大批量插入的
  连续性与并发，见 `innodb-locking.md`。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 8.0.16 | CHECK 约束真正强制（之前解析但忽略） | 8.0.16+ 违反报 3819；<8.0.16 不校验（EC4） |
| MySQL 8.0 | 原子 DDL（InnoDB，数据字典事务化） | DROP TABLE 全原子、DDL 隐式提交、中断回滚（EC9） |
| MySQL 8.0.13 | 表达式默认值 `DEFAULT (expr)`、BLOB/TEXT 默认值 | 表达式默认确定性校验（EC6b） |
| MySQL 8.0 | DEFAULT 序列（`NEXT VALUE FOR`）移除，改 AUTO_INCREMENT | 旧语法迁移回归 |
| MySQL 8.0 | 引用非唯一键 FK 废弃 + `restrict_fk_on_non_standard_key` | 非 STD 键 FK 行为/迁移 |
| MySQL 8.4 | `innodb_print_ddl_logs` 等可观测性增强；AUTO_INCREMENT 浮点列废弃警告 | DDL 日志可见性、浮点 AI 警告 |

## 7. 关联命令

- `references/ddl-dml.md`（CREATE/ALTER TABLE 约束子句：CONSTRAINT、PRIMARY KEY/UNIQUE KEY、
  FOREIGN KEY ... REFERENCES ... ON DELETE/UPDATE、CHECK ... [NOT] ENFORCED、AUTO_INCREMENT、
  DEFAULT、ADD/DROP CONSTRAINT、ALTER TABLE ... ENGINE=）
- `innodb-system-tables.md`（`mysql.innodb_ddl_log` 原子 DDL 日志、`information_schema.CHECK_CONSTRAINTS`、
  `information_schema.KEY_COLUMN_USAGE`/`REFERENTIAL_CONSTRAINTS` FK 元数据）
- `factors/storage-engine.md`（FK 仅 InnoDB+NDB、引擎能力矩阵）
- `factors/transaction-state.md`（DDL 隐式提交、IGNORE 行为、非事务引擎停在出错行）
- `equivalence-classes/sqlstate-expectation.md`（23000 类归类、1062/1452/1451/3819/1364 映射）

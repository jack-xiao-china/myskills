# 数据完整性约束（Data Integrity Constraints）

> 官方章节：Ch 5.5 Constraints（PDF 第 5822 行起）；CREATE TABLE 约束语法见
> `references/table-definition.md`（PDF 第 102632 行起）；SET CONSTRAINTS 见
> `references/transaction-control.md`（PDF 第 2094 页）。
> 约束 = 列级/表级声明，对写入/更新行强制校验；违反时按 SQLSTATE 23 类报错。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

六类约束 + 时序控制 + PG18 时态/NOT ENFORCED 扩展：

- **CHECK（5.5.1）**：`CHECK (expr)`，表达式须为 immutable（不可引用子查询/其他行）。
  满足条件 = true **或 NULL**（NULL 视为通过，故 CHECK 不阻止 NULL）。
  可 `NO INHERIT`（仅本表，不继承到子表）。**CHECK 不可 DEFERRABLE**。
- **NOT NULL（5.5.2）**：列须非 NULL。功能等价于 `CHECK (col IS NOT NULL)` 但更高效。
  **PG18 起**：NOT NULL 有完整 `pg_constraint` 条目，**需命名**；可 `NO INHERIT`；
  可 `NOT VALID`；`ALTER TABLE ... ALTER CONSTRAINT ... [NO] INHERIT` 修改继承性。
  一列至多一个显式 NOT NULL。`NULL` 约束是其反向（仅取默认行为，非标准）。
- **UNIQUE（5.5.3）**：列/列组唯一。自动建唯一 B-tree 索引。默认两 NULL 不视为相等
  （即允许多个含 NULL 的重复行）；`NULLS NOT DISTINCT`（PG15+）令 NULL 视为相等。
  部分行唯一性只能用**唯一部分索引**，不能写成 UNIQUE 约束。可 DEFERRABLE。
- **PRIMARY KEY（5.5.4）**：= UNIQUE + NOT NULL。自动建唯一 B-tree 索引并强制列标 NOT NULL。
  一表至多一个 PK。**PG18 起**：`PRIMARY KEY (col [, ...] WITHOUT OVERLAPS)` 时态 PK
  （最后一列为 PERIOD/范围列）。
- **FOREIGN KEY（5.5.5）**：引用列须是 PK/UNIQUE 约束/非部分唯一索引的列。
  - `MATCH FULL`：引用列全 NULL 才豁免；**部分 NULL 必失败**。
    `MATCH PARTIAL`：未真正实现（仅语法接受）。`MATCH SIMPLE`（默认）：任一引用列 NULL 即豁免。
  - `ON DELETE/UPDATE`：`NO ACTION`（默认，可推迟检查）/ `RESTRICT`（不可推迟，立即拒绝）/
    `CASCADE` / `SET NULL`（可带列子集）/ `SET DEFAULT`。
    ON UPDATE 的 SET NULL/SET DEFAULT **不可带列列表**。
  - 自引用 FK（self-referential）允许。可 DEFERRABLE。
  - **PG18 起**：FK 可 `NOT ENFORCED`；`PERIOD` 时态 FK；`NOT VALID` FK 允许于分区表；
    PK/FK 须用确定性 collation 或相同非确定性 collation。
- **EXCLUSION（5.5.6）**：`EXCLUDE USING gist/btree (col WITH op, ...)`，任两行在指定列
  用指定算子比较时至少一个返回 false/NULL。自动建对应类型索引。典型：范围重叠 `&&` 排他
  （日程冲突）、citext 大小写不敏感唯一。gist 适合范围，btree 适合 `=` 排他。
- **DEFERRABLE / INITIALLY DEFERRED / INITIALLY IMMEDIATE（5.5 + SET CONSTRAINTS）**：
  UNIQUE/PK/FK/EXCLUSION 可声明 DEFERRABLE。INITIALLY DEFERRED = 事务提交时才检查；
  INITIALLY IMMEDIATE = 每语句结束检查（默认）。`SET CONSTRAINTS {ALL|name} {IMMEDIATE|DEFERRED}`
  在事务内切换。**CHECK/NOT NULL 不可 DEFERRABLE**。
- **ENFORCED / NOT ENFORCED（PG18）**：CHECK 与 FK 可声明 NOT ENFORCED（仅元数据，
  不校验）；`pg_constraint.conenforced` 列记录。`ALTER TABLE ... VALIDATE CONSTRAINT`
  对 NOT ENFORCED 约束报错。
- **生成列约束（5.4）**：`GENERATED ALWAYS AS (expr) [STORED|VIRTUAL]`。
  **PG18 起 VIRTUAL 为默认**。生成表达式须 immutable、不可引用其他生成列/系统列（除 tableoid）、
  不可有 default/identity。virtual 生成列不可用用户定义函数/类型。生成列**不可作分区键**（18.1 强化），
  **不可用于 COPY FROM WHERE**（18.1，因 WHERE 时未计算）。
- **时态约束（PG18 新增）**：PK/UNIQUE 加 `WITHOUT OVERLAPS`、FK 加 `PERIOD`，
  实现基于范围/时段的唯一性与引用完整性（system-versioned/temporal table 语义）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[transaction-state](../factors/transaction-state.md)（约束时序/保存点） · [input-validity](../factors/input-validity.md)（约束违反触发） · [null-handling](../factors/null-handling.md)（NULLS NOT DISTINCT/MATCH）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（23\* 类归 A 容忍；40P01 死锁归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 约束类型 | NOT NULL / CHECK / UNIQUE / PRIMARY KEY / FOREIGN KEY / EXCLUSION | Ch 5.5.1–5.5.6 |
| DEFERRABLE | NOT DEFERRABLE / DEFERRABLE INITIALLY IMMEDIATE / DEFERRABLE INITIALLY DEFERRED | Ch 5.5、SET CONSTRAINTS |
| MATCH（仅 FK） | MATCH FULL / MATCH PARTIAL（未实现）/ MATCH SIMPLE | Ch 5.5.5 |
| referential action（仅 FK） | NO ACTION / RESTRICT / CASCADE / SET NULL / SET DEFAULT | Ch 5.5.5 |
| NULL 语义（仅 UNIQUE） | NULLS DISTINCT（默认）/ NULLS NOT DISTINCT | Ch 5.5.3 |
| NO INHERIT | 有 / 无（CHECK、NOT NULL 可） | Ch 5.5、CREATE TABLE |
| ENFORCED | ENFORCED / NOT ENFORCED（PG18，CHECK+FK） | E.4.3.2.1 |
| 时态 | 无 / WITHOUT OVERLAPS PK/UNIQUE / PERIOD FK（PG18） | E.4.3.2.1 |
| 表形态 | 普通 / 分区表 / 继承表 | Ch 5.11、5.12 |
| SET CONSTRAINTS | 未调用 / IMMEDIATE / DEFERRED | Ch 13、SET CONSTRAINTS |
| 生成列参与 | 无 / STORED / VIRTUAL（PG18 默认） | Ch 5.4 |

## 3. 等价类与期望行为

### 3.1 NOT NULL

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 PG18 命名冲突（18.3 修复） | 单条 CREATE TABLE 内用户约束名与自动 NOT NULL 名撞名 | PG18.0–18.2 撞名报错；**18.3 避免冲突**正常建表 `(A)` |
| EC2 插入 NULL | INSERT 显式 NULL 到 NOT NULL 列 | **报错 23502 not_null_violation** `(A)` |
| EC3 NOT VALID | `ADD NOT NULL NOT VALID` 后未校验存量 | 加约束不扫表；`VALIDATE` 时扫表报错 |
| EC4 NO INHERIT | NOT NULL NO INHERIT 于继承父表 | 子表不继承该 NOT NULL |

### 3.2 CHECK

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC2 表达式 false | `CHECK (price>0)` 插 price=-1 | **报错 23514 check_violation** `(A)` |
| EC3 表达式 NULL | `CHECK (price>0)` 插 price=NULL | NULL 视为通过，**不报错**（除非另有 NOT NULL） |
| EC4 NO INHERIT | `CHECK (c) NO INHERIT` | 仅父表校验，子表不继承 |

### 3.3 UNIQUE / PRIMARY KEY

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC5 重复值 | 插入与已有行完全相同的约束列值 | **报错 23505 unique_violation** `(A)` |
| EC6 NULLS NOT DISTINCT | `UNIQUE NULLS NOT DISTINCT (a)` 插两行 a=NULL | **报错 23505**（NULL 视为相等） |
| EC7 多列部分 NULL | `UNIQUE(a,b)` 默认 NULLS DISTINCT，两行 (1,NULL) | **不报错**（部分 NULL 不算重复） |
| EC8 多 PK 重叠 | 二次 `ADD PRIMARY KEY` | **报错 42P16**（一表至多一 PK） |

### 3.4 FOREIGN KEY

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC9 引用不存在 | 插引用列值不在被引用表 | **报错 23503 foreign_key_violation** `(A)` |
| EC10 ON DELETE CASCADE | 删被引用行 | 引用行级联删除 |
| EC11 ON DELETE SET NULL | 删被引用行 | 引用列置 NULL（可带列子集，PG18） |
| EC12 MATCH FULL 部分 NULL | `MATCH FULL` 引用列 (1,NULL) | **报错 23503**（部分 NULL 必失败） |
| EC13 ON DELETE SET DEFAULT 默认值非法 | SET DEFAULT 但默认值违反 FK | **报错 23503** |
| EC14 RESTRICT vs NO ACTION 推迟 | DEFERRABLE+NO ACTION 删后同事务内补行 | NO ACTION 可推迟通过；RESTRICT 立即拒绝 |
| EC15 ON UPDATE RESTRICT 等值改 | collation 下不同大小写比较为相等时 UPDATE | RESTRICT 拒绝；NO ACTION 放行 |

### 3.5 EXCLUSION

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC16 范围重叠 | `EXCLUDE USING gist (range WITH &&)` 插重叠区间 | **报错 23P01 exclusion_violation** `(A)` |
| EC17 USING btree 等值排他 | `EXCLUDE USING btree (c WITH =)` 重复 | 等价 UNIQUE，报 23P01 |

### 3.6 DEFERRABLE / 时序

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC18 INITIALLY DEFERRED 提交检查 | 事务内先违反 FK 再修复，提交时满足 | 提交通过；未修复则提交报 23503 |
| EC19 SET CONSTRAINTS IMMEDIATE 回溯 | DEFERRED 约束中途 `SET CONSTRAINTS ALL IMMEDIATE` | **立即回溯检查**存量违反 → 报错 |
| EC20 保存点回滚时序 | 违反约束后 ROLLBACK TO savepoint | 回滚消除违反，不报错 |
| EC21 CHECK DEFERRABLE 非法 | `CHECK (c) DEFERRABLE` | **报错 42P17**（CHECK 不可 DEFERRABLE） |

### 3.7 时态 / NOT ENFORCED（PG18）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC22 时态 PK | `PRIMARY KEY (id, PERIOD valid_at WITHOUT OVERLAPS)` | 同时段不重叠唯一；重叠插入报 23505 |
| EC23 NOT ENFORCED | `CHECK(c) NOT ENFORCED` 插违反行 | 不校验，正常插入；`conenforced=false` |
| EC24 VALIDATE NOT ENFORCED | `VALIDATE CONSTRAINT` 对 NOT ENFORCED | **报错** |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 约束名长度 | 63 字节（NAMEDATALEN-1，超长截断） | 截断后撞名 → 报错 42P17 |
| FK 引用列数 | 多列 FK 列数与被引用一致 | 数量/类型不匹配 → 报错 42830 |
| EXCLUSION 算子集 | `&&` / `=` / `<->` 等 | 算子须在 opclass 中可索引；否则报错 |
| 多列 UNIQUE 列数 | 索引列上限（约 32） | 超出 → 报错 |
| MATCH PARTIAL | 语法接受但未实现 | 建表接受，行为等同 SIMPLE（不可依赖） |
| 生成表达式 immutable | 引用 volatile 函数 | 报错（如 `CHECK(now() > ...)` / 生成列用 now()） |

## 5. 组合覆盖建议

- **约束类型 × DEFERRABLE × MATCH × referential action** pairwise：仅 FK 维度有 MATCH/action，
  UNIQUE/PK/EXCLUSION 维度有 DEFERRABLE；用正交表覆盖 EC9–EC19 主路径。
- **危险组合**：
  - `DEFERRABLE INITIALLY DEFERRED` + 保存点回滚（EC20）：约束时序与子事务边界交互，oracle 易漏。
  - `ON DELETE CASCADE` + 多层 FK 链：级联深度与触发顺序，锁/死锁风险（40P01 归 B）。
  - `MATCH FULL` + 部分 NULL（EC12）：与 MATCH SIMPLE 行为差异，等价校验重点。
  - `EXCLUSION USING gist` + 范围重叠（EC16）：依赖 gist recheck，见 `indexing.md`。
  - `NULLS NOT DISTINCT` + 多列部分 NULL（EC6 vs EC7）：NULL 语义边界。
  - PG18 NOT NULL 自动命名 × 用户同名约束（EC1）：仅 18.3 正常，跨版本回归点。
- **表形态 × 约束**：分区表 UNIQUE/PK 须含全部分区键列（见 `partitioning.md` §3.2）；
  继承表 CHECK/NOT NULL 默认继承，NO INHERIT 控制传播。
- **生成列 × 约束**：生成列不可作分区键、不可入 COPY FROM WHERE（18.1）；生成表达式 immutable。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18.3 | 修复 NOT NULL 自动命名与用户约束撞名（EC1） | 单 CREATE TABLE 内同名约束：18.3 正常，<18.3 报错 |
| PG 18.3 | 修复 LATERAL UNION ALL 子查询 NOT NULL 跳过错误 | 查询输出正确性回归 |
| PG 18 | NOT NULL 存入 `pg_constraint`、可命名/NO INHERIT/NOT VALID；`ALTER CONSTRAINT ... [NO] INHERIT` | NOT NULL 元数据可见性、继承控制、`conenforced` 列 |
| PG 18 | CHECK/FK 可 `NOT ENFORCED`（`pg_constraint.conenforced`） | NOT ENFORCED 不校验、VALIDATE 报错（EC23/EC24） |
| PG 18 | 时态约束：PK/UNIQUE `WITHOUT OVERLAPS`、FK `PERIOD` | 时段唯一性与引用完整性（EC22） |
| PG 18 | FK `NOT VALID` 允许于分区表；`DROP CONSTRAINT ... ONLY` 分区表允许 | 分区表约束维护 |
| PG 18 | PK/FK 须确定性 collation 或相同非确定性 collation | pg_upgrade/restore 校验，不满足则失败 |
| PG 18 | 虚拟生成列（VIRTUAL）为默认 | 默认 STORED→VIRTUAL 行为变化、表达式只读时计算 |
| PG 18.1 | 生成列不可作分区键（补全检查，含 whole-row 引用） | 分区键含生成列建表报错 |
| PG 18.1 | 生成列不可用于 COPY FROM WHERE | WHERE 引用生成列报错/行为修正 |

## 7. 关联命令

- `references/table-definition.md`（CREATE TABLE 约束子句、ALTER TABLE ADD/DROP/VALIDATE CONSTRAINT、SET/DROP NOT NULL、ALTER CONSTRAINT [NO] INHERIT）
- `references/transaction-control.md`（SET CONSTRAINTS IMMEDIATE/DEFERRED、SAVEPOINT——约束时序与子事务）
- `references/index-definition.md`（EXCLUSION USING gist/btree 自动建索引、唯一部分索引替代部分 UNIQUE）
- `references/procedural.md`（BEFORE 触发器与生成列/约束时序；触发器实现跨行约束的 dump/restore 差异）

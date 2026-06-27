# 数据完整性约束（Data Integrity Constraints）

> 官方章节：CREATE TABLE 约束子句、ALTER TABLE ADD/DROP/VALIDATE CONSTRAINT（guide 2026 §7.12.9，行 80296/90414/91894/93156）；SET CONSTRAINTS（guide §7.12.8.x，行 93810/103998）。
> 约束 = 列级/表级声明，对写入/更新行强制校验；违反时按 SQLSTATE 23 类报错。
> **GaussDB 与 PG 差异**：不支持 EXCLUDE 约束与 gist/gin/brin 索引方法；不支持 NULLS NOT DISTINCT、时态 `WITHOUT OVERLAPS`/`PERIOD`；NOT ENFORCED 语义为"信息约束"（仅元数据供优化器，不校验），适用于 UNIQUE/PK/FK，而非 PG18 的 CHECK+FK。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

GaussDB 支持五类约束 + 时序控制 + 信息约束扩展；**EXCLUDE 不支持**（关键字为非保留，仅词法层面接受）：

- **CHECK**：`CHECK (expr)`，表达式须为 immutable（不可引用子查询/其他行）。满足条件 = true **或 NULL**（NULL 视为通过，故 CHECK 不阻止 NULL）。可 `NO INHERIT`（仅本表，不继承到子表）。**CHECK 不可 DEFERRABLE**。
- **NOT NULL**：列须非 NULL。功能等价于 `CHECK (col IS NOT NULL)` 但更高效。一列至多一个显式 NOT NULL。继承表默认继承，`NO INHERIT` 控制传播。
- **UNIQUE**：列/列组唯一。自动建唯一 B-tree（Astore）或 UBTree（Ustore）索引。默认两 NULL 不视为相等（即允许多个含 NULL 的重复行）；**`NULLS NOT DISTINCT` 不支持**（PG15+ 特性）。部分行唯一性只能用**唯一部分索引**，不能写成 UNIQUE 约束。可 DEFERRABLE。
- **PRIMARY KEY**：= UNIQUE + NOT NULL。自动建唯一索引并强制列标 NOT NULL。一表至多一个 PK。**时态 `WITHOUT OVERLAPS` 不支持**（PG18 特性）。
- **FOREIGN KEY**：引用列须是 PK/UNIQUE 约束/非部分唯一索引的列。
  - `MATCH FULL`：引用列全 NULL 才豁免；**部分 NULL 必失败**。`MATCH SIMPLE`（默认）：任一引用列 NULL 即豁免。**`MATCH PARTIAL` 不支持**（语法接受但行为等同 SIMPLE，不可依赖）。
  - `ON DELETE/UPDATE`：`NO ACTION`（默认，可推迟检查）/ `RESTRICT`（不可推迟，立即拒绝）/ `CASCADE` / `SET NULL` / `SET DEFAULT`。
  - 自引用 FK（self-referential）允许。可 DEFERRABLE。
  - **分布式 FK 限制**：分布式部署下，跨 DN 的 FK 不强制校验；要求被引用表为 `DISTRIBUTE BY REPLICATION` 或引用表与被引用表**分布键对齐同 DN**，否则 FK 退化为信息约束或建表报错。集中式（单 DN）无此限制。
- **EXCLUSION（不支持）**：`EXCLUDE USING gist/btree` 在 GaussDB 中**不接受**（无 gist 索引方法，EXCLUDE 仅为非保留关键字）。范围重叠排他需求须改用触发器 + 应用层校验。
- **DEFERRABLE / INITIALLY DEFERRED / INITIALLY IMMEDIATE**：UNIQUE/FK 可声明 DEFERRABLE（guide 明确"目前对唯一约束、外键约束、排他约束可进行设置"，但排他约束本身不支持，故实际仅 UNIQUE/FK）。INITIALLY DEFERRED = 事务提交时才检查；INITIALLY IMMEDIATE = 每语句结束检查（默认）。`SET CONSTRAINTS {ALL|name} {IMMEDIATE|DEFERRED}` 在事务内切换。**CHECK/NOT NULL 不可 DEFERRABLE**。
- **NOT ENFORCED（信息约束）**：UNIQUE/PK/FK 可声明 NOT ENFORCED（guide §7.12.9 行 80341）。语义为**信息约束**：数据库只记录约束元数据，**不校验数据**，主要为优化器提供优化信息。**与 PG18 的 NOT ENFORCED 语义不同**（PG 仅 CHECK+FK）。`ALTER TABLE ... VALIDATE CONSTRAINT` 对 NOT ENFORCED 约束行为需校验（视版本：报错或跳过）。
- **生成列约束**：`GENERATED ALWAYS AS (expr) [STORED]`（VIRTUAL 不支持，guide 仅 STORED）。生成表达式须 immutable、不可引用其他生成列/系统列。生成列不可作分区键、不可用于 COPY FROM WHERE。
- **DEFERRABLE 与 NOT ENFORCED 互斥**：NOT ENFORCED 信息约束不参与运行期校验，故 DEFERRABLE 时序对 NOT ENFORCED 无意义。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[transaction-state](../factors/transaction-state.md)（约束时序/保存点） · [input-validity](../factors/input-validity.md)（约束违反触发） · [null-handling](../factors/null-handling.md)（MATCH 语义、UNIQUE NULLS DISTINCT）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（23\* 类归 A 容忍；40P01 死锁归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 约束类型 | NOT NULL / CHECK / UNIQUE / PRIMARY KEY / FOREIGN KEY（EXCLUDE 不支持） | guide §7.12.9 |
| DEFERRABLE | NOT DEFERRABLE / DEFERRABLE INITIALLY IMMEDIATE / DEFERRABLE INITIALLY DEFERRED（仅 UNIQUE/FK） | guide §7.12.9、§7.12.8.x |
| MATCH（仅 FK） | MATCH FULL / MATCH SIMPLE（MATCH PARTIAL 不支持，等同 SIMPLE） | guide 行 80847–80850 |
| referential action（仅 FK） | NO ACTION / RESTRICT / CASCADE / SET NULL / SET DEFAULT | guide 行 80855–80863 |
| NULL 语义（仅 UNIQUE） | NULLS DISTINCT（默认，且唯一支持） | guide §7.12.9 |
| NO INHERIT | 有 / 无（CHECK、NOT NULL 可） | guide §7.12.9 |
| ENFORCED | ENFORCED / NOT ENFORCED（信息约束，UNIQUE/PK/FK） | guide 行 80341 |
| 表形态 | 普通 / 分区表 / 继承表 | guide §7.12.9 |
| 部署形态 | 集中式（单 DN）/ 分布式（多 DN） | guide §13 |
| 分布式 FK 兼容 | 同 DN 同分布键 / 被引用表 REPLICATION / 跨 DN 不对齐 | 分布式 FK 限制 |
| SET CONSTRAINTS | 未调用 / IMMEDIATE / DEFERRED | guide §7.12.8.x |
| 生成列参与 | 无 / STORED | guide §7.12.9 |
| 存储引擎 | astore / ustore（影响唯一索引方法 btree/ubtree） | 见 `storage-engine.md` |

## 3. 等价类与期望行为

### 3.1 NOT NULL

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 插入 NULL | INSERT 显式 NULL 到 NOT NULL 列 | **报错 23502 not_null_violation** `(A)` |
| EC2 NO INHERIT | NOT NULL NO INHERIT 于继承父表 | 子表不继承该 NOT NULL |
| EC3 多个 NOT NULL 同列 | 一列两个显式 NOT NULL | **报错**（一列至多一个） |

### 3.2 CHECK

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC2 表达式 false | `CHECK (price>0)` 插 price=-1 | **报错 23514 check_violation** `(A)` |
| EC3 表达式 NULL | `CHECK (price>0)` 插 price=NULL | NULL 视为通过，**不报错**（除非另有 NOT NULL） |
| EC4 NO INHERIT | `CHECK (c) NO INHERIT` | 仅父表校验，子表不继承 |
| EC5 volatile 表达式 | `CHECK (now() > ...)` | **报错**（表达式须 immutable） |
| EC6 DEFERRABLE 非法 | `CHECK (c) DEFERRABLE` | **报错 42P17**（CHECK 不可 DEFERRABLE） |

### 3.3 UNIQUE / PRIMARY KEY

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC7 重复值 | 插入与已有行完全相同的约束列值 | **报错 23505 unique_violation** `(A)` |
| EC8 多列部分 NULL | `UNIQUE(a,b)` 两行 (1,NULL) | **不报错**（部分 NULL 不算重复；NULLS NOT DISTINCT 不支持） |
| EC9 多 PK 重叠 | 二次 `ADD PRIMARY KEY` | **报错 42P16**（一表至多一 PK） |
| EC10 NULLS NOT DISTINCT 不支持 | `UNIQUE NULLS NOT DISTINCT (a)` | **报错**（语法不接受） |
| EC11 astore vs ustore 唯一索引 | astore 建 btree / ustore 建 ubtree | 唯一索引方法随引擎；UBTree 延迟检查 |

### 3.4 FOREIGN KEY

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC12 引用不存在 | 插引用列值不在被引用表 | **报错 23503 foreign_key_violation** `(A)` |
| EC13 ON DELETE CASCADE | 删被引用行 | 引用行级联删除 |
| EC14 ON DELETE SET NULL | 删被引用行 | 引用列置 NULL |
| EC15 MATCH FULL 部分 NULL | `MATCH FULL` 引用列 (1,NULL) | **报错 23503**（部分 NULL 必失败） |
| EC16 ON DELETE SET DEFAULT 默认值非法 | SET DEFAULT 但默认值违反 FK | **报错 23503** |
| EC17 RESTRICT vs NO ACTION 推迟 | DEFERRABLE+NO ACTION 删后同事务内补行 | NO ACTION 可推迟通过；RESTRICT 立即拒绝 |
| EC18 MATCH PARTIAL 不支持 | `MATCH PARTIAL` | 语法接受但行为等同 SIMPLE（不可依赖） |
| EC19 分布式跨 DN FK | 两表 DISTRIBUTE BY HASH 不同键，无 REPLICATION | 建表报错或 FK 退化为信息约束（不校验） |
| EC20 分布式 REPLICATION 被引用表 | 被引用表 DISTRIBUTE BY REPLICATION | FK 可在引用表所在 DN 本地校验，正常 |

### 3.5 DEFERRABLE / 时序

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC21 INITIALLY DEFERRED 提交检查 | 事务内先违反 FK 再修复，提交时满足 | 提交通过；未修复则提交报 23503 |
| EC22 SET CONSTRAINTS IMMEDIATE 回溯 | DEFERRED 约束中途 `SET CONSTRAINTS ALL IMMEDIATE` | **立即回溯检查**存量违反 → 报错 |
| EC23 保存点回滚时序 | 违反约束后 ROLLBACK TO savepoint | 回滚消除违反，不报错 |
| EC24 CHECK DEFERRABLE 非法 | `CHECK (c) DEFERRABLE` | **报错 42P17**（见 §3.2 EC6） |
| EC25 NOT NULL DEFERRABLE 非法 | `col ... NOT NULL DEFERRABLE` | **报错**（NOT NULL 不可 DEFERRABLE） |

### 3.6 NOT ENFORCED（信息约束）

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC26 NOT ENFORCED 不校验 | `UNIQUE (a) NOT ENFORCED` 插重复行 | 不校验，正常插入；元数据 conenforced=false |
| EC27 NOT ENFORCED FK | `FOREIGN KEY ... NOT ENFORCED` 插违反行 | 不校验，正常插入；优化器可用作连接消除提示 |
| EC28 VALIDATE NOT ENFORCED | `VALIDATE CONSTRAINT` 对 NOT ENFORCED | 视版本：报错或跳过（与 PG18 不同，PG 仅 CHECK/FK） |
| EC29 NOT ENFORCED + DEFERRABLE | `UNIQUE (a) NOT ENFORCED DEFERRABLE` | 互斥语义；DEFERRABLE 无意义，行为同 NOT ENFORCED |

### 3.7 EXCLUDE 不支持

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC30 EXCLUDE 语法 | `EXCLUDE USING gist (r WITH &&)` | **报错**（gist 不支持，EXCLUDE 约束不可建） |
| EC31 EXCLUDE USING btree | `EXCLUDE USING btree (c WITH =)` | **报错**（EXCLUDE 约束不可建） |

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 约束名长度 | 63 字节（NAMEDATALEN-1，超长截断） | 截断后撞名 → 报错 42P17 |
| FK 引用列数 | 多列 FK 列数与被引用一致 | 数量/类型不匹配 → 报错 42830 |
| 多列 UNIQUE 列数 | 索引列上限（约 32） | 超出 → 报错 |
| MATCH PARTIAL | 语法接受但未实现 | 建表接受，行为等同 SIMPLE（不可依赖） |
| NULLS NOT DISTINCT | 语法不接受 | 报错（PG15+ 特性，GaussDB 无） |
| WITHOUT OVERLAPS / PERIOD | 时态约束语法不接受 | 报错（PG18 特性，GaussDB 无） |
| 生成表达式 immutable | 引用 volatile 函数 | 报错（如生成列用 now()） |
| 分布式 FK 分布键对齐 | 引用表/被引用表分布键一致或被引用 REPLICATION | 不一致 → 建表报错或退化信息约束 |
| index_name 命名 | B 兼容模式（sql_compatibility='B'）支持 | 非 B 模式指定 index_name → 忽略或报错 |

## 5. 组合覆盖建议

- **约束类型 × DEFERRABLE × MATCH × referential action** pairwise：仅 FK 维度有 MATCH/action，UNIQUE/PK 维度有 DEFERRABLE；用正交表覆盖 EC12–EC23 主路径。
- **危险组合**：
  - `DEFERRABLE INITIALLY DEFERRED` + 保存点回滚（EC23）：约束时序与子事务边界交互，oracle 易漏。
  - `ON DELETE CASCADE` + 多层 FK 链：级联深度与触发顺序，锁/死锁风险（40P01 归 B）。
  - `MATCH FULL` + 部分 NULL（EC15）：与 MATCH SIMPLE 行为差异，等价校验重点。
  - `NULLS NOT DISTINCT` 不支持（EC10）：与 PG 行为差异，跨数据库 oracle 必测。
  - NOT ENFORCED 信息约束 + 优化器（EC26/EC27）：元数据可见性、连接消除正确性。
  - 分布式 FK + 跨 DN 不对齐（EC19）：GaussDB 特有，集中式无此限制。
- **表形态 × 约束**：分区表 UNIQUE/PK 须含全部分区键列（见 `partitioning.md` §3.2）；继承表 CHECK/NOT NULL 默认继承，NO INHERIT 控制传播。
- **存储引擎 × 唯一索引方法**：astore+btree vs ustore+ubtree（延迟检查），见 `storage-engine.md` §3.2。
- **生成列 × 约束**：生成列不可作分区键、不可入 COPY FROM WHERE；生成表达式 immutable；VIRTUAL 不支持（仅 STORED）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 当前 guide 2026 | NOT ENFORCED 信息约束（UNIQUE/PK/FK）、DEFERRABLE 仅 UNIQUE/FK、MATCH PARTIAL 不支持、生成列仅 STORED | 信息约束元数据、DEFERRABLE 适用范围、MATCH 行为一致性 |
| 当前 guide 2026 | 分布式 FK 限制（同 DN/REPLICATION） | 分布式下 FK 退化或报错，集中式无限制 |
| 当前 guide 2026 | EXCLUDE 约束不支持、NULLS NOT DISTINCT 不支持、时态约束不支持 | 与 PG 行为差异回归（跨数据库 oracle 必测） |
| 后续 | NOT ENFORCED + VALIDATE 语义统一、VIRTUAL 生成列、时态约束 | VALIDATE 行为、生成列默认、WITHOUT OVERLAPS |

## 7. 关联命令

- `ddl-syntax.md`（CREATE TABLE 约束子句、ALTER TABLE ADD/DROP/VALIDATE CONSTRAINT、SET/DROP NOT NULL、DEFERRABLE/NOT ENFORCED）
- `dml-syntax.md`（INSERT/UPDATE/DELETE 触发约束校验、ON CONFLICT 与 UNIQUE 仲裁）
- `stored-procedures.md`（BEFORE 触发器与约束时序、触发器实现跨行约束替代 EXCLUDE）
- 系统目录：`pg_constraint`（contype/conname/conrelid/conenforced/condeferrable）、`pg_class` reloptions
- 关联域：[storage-engine.md](storage-engine.md)（astore/ustore 唯一索引方法）、[distributed.md](distributed.md)（分布式 FK 限制、DISTRIBUTE BY 与约束交互）

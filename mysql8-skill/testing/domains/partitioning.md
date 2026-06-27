# 分区 / Partitioning

> 官方章节：Ch 26 Partitioning（PDF 第 215555 行起；§26.1–§26.6）。
> 命令层面见 `references/partitioning.md`（CREATE TABLE PARTITION BY / ALTER TABLE PARTITION），
> 以及 `references/ddl-dml.md`、`references/ddl-dml-extended.md`。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

MySQL 8.4 的分区是**用户自定义水平分区**：由 `CREATE TABLE ... PARTITION BY ...` 定义规则，
服务器将行路由到对应物理分区。不同行可落入不同分区，但**不支持垂直分区**（PDF 215661）。
分区与表的全部数据和索引绑定——不能只分区数据不分区索引，反之亦然（PDF 215695）。

**支持的分区类型**（§26.2，PDF 215753）：

- **RANGE / LIST**：分区表达式须为**整数列或返回整数的表达式**；`VALUES LESS THAN` / `VALUES IN`
  分别定义连续区间（按升序声明）/ 离散值列表（顺序无关）。RANGE 用 `MAXVALUE` 作上界兜底；
  **LIST 无 MAXVALUE 兜底**，未覆盖的值插入报错。
- **RANGE COLUMNS / LIST COLUMNS**（§26.2.3）：仅接受**列名列表**（不接受表达式），
  支持**多列元组比较**；分区列类型扩展到所有整数、`DATE`/`DATETIME`、`CHAR`/`VARCHAR`/
  `BINARY`/`VARBINARY`（**不支持 DECIMAL/FLOAT/TEXT/BLOB**，PDF 216216）。
- **HASH / LINEAR HASH**（§26.2.4）：用户表达式返回整数，按取模（LINEAR 用 2 的幂线性哈希）
  路由。`PARTITIONS N` 指定分区数。
- **KEY / LINEAR KEY**（§26.2.5）：类似 HASH，但哈希函数由 **MySQL 服务器内部提供**，
  分区列可以是**任意类型**（除 TEXT/BLOB），不限于整数。`PARTITION BY KEY()` 省略列名时
  默认用主键列。

**子分区（Subpartitioning，§26.2.6）**：只有 RANGE/LIST 分区可再分子分区，子分区必须是
HASH 或 KEY。`SUBPARTITION BY KEY()` **必须显式列出列**（不可像 `PARTITION BY KEY()` 那样省略，
Bug #51470，PDF 218944）。所有分区必须拥有相同数量的子分区，**建表后不可更改子分区方案**
（PDF 217228）。

**分区裁剪（Partition Pruning，§26.4）**：规划器证明分区不可能含满足 WHERE 的行时自动排除该分区，
无需配置开关（MySQL 优化器内置）。`EXPLAIN` 可观察裁剪后的扫描分区集。

**分区选择（Partition Selection，§26.5）**：`SELECT/DELETE/INSERT/REPLACE/UPDATE/LOAD DATA ...
PARTITION(p0,p1)` 显式限定操作分区，其余分区不参与。

**分区维护（§26.3）**：`ALTER TABLE` 的分区子句——`ADD/DROP/REORGANIZE/COALESCE/EXCHANGE/
TRUNCATE/REBUILD/ANALYZE/CHECK/OPTIMIZE/REPAIR PARTITION`。**单条 ALTER TABLE 只能含一个分区子句**
（PDF 217254）。`REMOVE PARTITIONING` 取消分区；`PARTITION BY` 重新分区（触发数据重组）。

**关键限制**（§26.6）：

- **存储引擎**：8.4 仅 InnoDB 与 NDB 支持分区；MyISAM/MERGE/CSV/FEDERATED 等不支持，
  尝试建分区表失败报 `ER_CHECK_NOT_IMPLEMENTED`（PDF 215585）。同一分区表所有分区须同引擎。
- **分区数上限 8192**（含子分区，非 NDB 表，PDF 218820）。
- **外键**：8.0 起 **InnoDB 分区表不支持外键**——分区表定义不可含 FK 引用，也不可被其他表的 FK
  引用（双向限制，PDF 218833）。
- **唯一键/PK 与分区键**：分区表达式涉及的全部列**必须属于表的每个唯一键（含主键）**
  （§26.6.1，PDF 215707）。否则报错（如 1503）。
- **分区键数据类型**：须为整数列或返回整数的表达式；例外：`KEY` 可用任意类型（除 TEXT/BLOB），
  `RANGE/LIST COLUMNS` 可用 string/DATE/DATETIME。**TIMESTAMP 列仅能通过 `UNIX_TIMESTAMP()`
  作分区表达式**，其他 TIMESTAMP 表达式被禁（Bug #42849，PDF 215997）。
- **KEY 分区不支持列前缀**（如 `a(10)`），报错 6123（PDF 218900）。
- 分区名**大小写不敏感**，重名报 `ERROR 1488`（PDF 215839）。
- **FULLTEXT 索引、空间列（POINT/GEOMETRY）、临时表、日志表**均不可分区（PDF 218853–218862）。
- `ADD COLUMN ... ALGORITHM=INSTANT` 后**不能再 EXCHANGE PARTITION**（PDF 218845）。
- INSERT 命中未覆盖值：`ERROR 1525 (HY000): Table has no partition for value`；
  `INSERT IGNORE` 则发 warning 1526 并丢弃该行（PDF 216169）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-volume](../factors/data-volume.md)、[storage-engine](../factors/storage-engine.md)（须 InnoDB）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（分区错误 1503/1505/1507/1488/1525/1563 归 A；无匹配归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 分区策略 | RANGE / LIST / RANGE COLUMNS / LIST COLUMNS / HASH / LINEAR HASH / KEY / LINEAR KEY | §26.2 |
| 子分区 | 无 / HASH 子分区 / KEY 子分区（仅 RANGE/LIST 父级）| §26.2.6 |
| 分区键形态 | 整数列 / 整数表达式 / 多列元组 / 非整数列（KEY、COLUMNS 例外）| §26.2/§26.6.3 |
| 分区数 | 1 / 少量 / 大量（趋近 8192）/ 超 8192 | §26.6 |
| 唯一键形态 | 无 PK/UK / PK 含分区键列 / PK 缺分区键列 / 多 UK 无交集 | §26.6.1 |
| 路由命中 | 命中区间 / 命中列表值 / 命中 MAXVALUE 兜底 / 无匹配（RANGE 无 MAXVALUE、LIST 未覆盖）| §26.2.1/§26.2.2 |
| NULL 处理 | HASH/KEY 视作 0 / RANGE 视作小于任何非 NULL / LIST 显式含 NULL 分区 | §26.2.7 |
| 裁剪 | WHERE 含分区列常量 / 含函数表达式 / 跨分区范围 / 关闭优化器假设 | §26.4 |
| 分区选择 | `PARTITION(p0,p1)` 显式限定 / 未限定 | §26.5 |
| 维护操作 | ADD / DROP / REORGANIZE / COALESCE / EXCHANGE / TRUNCATE / REBUILD / REMOVE PARTITIONING | §26.3 |
| 维护原子性 | 单 ALTER 多分区子句（非法）/ 合法单子句 | §26.3 |
| 外键交互 | 分区表含 FK 引用 / 被其他表 FK 引用 | §26.6 |
| 引擎 | InnoDB（支持）/ NDB（仅 KEY）/ MyISAM（不支持）| §26.6.2 |

## 3. 等价类与期望行为

### 3.1 分区策略 × 路由

| 策略 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| RANGE | EC1 命中区间 | `store_id=13` 落 `LESS THAN (16)` 分区 | 路由到 p2 |
| RANGE | EC2 无 MAXVALUE 兜底 | 值大于最高 `LESS THAN` 上界 | **报错 1525** Table has no partition for value |
| RANGE | EC3 有 MAXVALUE 兜底 | 同上但末分区 `LESS THAN MAXVALUE` | 路由到兜底分区 |
| LIST | EC4 值列表命中 | 值在 `VALUES IN (...)` 集合 | 路由到对应分区 |
| LIST | EC5 无匹配无兜底 | 值不在任一列表（LIST 无 MAXVALUE）| **报错 1525**；`INSERT IGNORE` → warning 1526 丢行 |
| HASH | EC6 取模路由 | `expr % N` 命中某分区 | 路由到对应分区编号 |
| KEY | EC7 内置哈希路由 | MySQL 内部哈希函数 | 路由到对应分区（任意类型列）|
| 跨分区 | EC8 UPDATE 改分区键 | 新值落入另一分区 | 行迁移到目标分区（自动）|

### 3.2 COLUMNS 分区差异

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| RANGE COLUMNS 多列 | EC1 元组比较 | `RANGE COLUMNS(a,b)` 用 `(x,y)` 边界 | 按元组字典序路由 |
| RANGE COLUMNS 非整数 | EC2 DATE 列分区 | `RANGE COLUMNS(joined)` 用日期边界 | 直接用 DATE/DATETIME，无需函数 |
| RANGE COLUMNS 拒表达式 | EC3 传入表达式 | `RANGE COLUMNS(YEAR(d))` | **报错**（只接受列名）|
| LIST COLUMNS 非整数 | EC4 string 列分区 | `LIST COLUMNS(c2 CHAR(1))` | 路由按字符成员 |
| COLUMNS 类型越界 | EC5 用 DECIMAL/TEXT | 分区列为 DECIMAL 或 TEXT | **报错**（不支持类型）|

### 3.3 唯一键/PK × 分区键限制（§26.6.1）

| 因子组合 | 等价类 | 代表 | 期望 |
|---------|--------|------|------|
| PK 缺分区键列 | EC1 | `PRIMARY KEY(id)` 但 `PARTITION BY RANGE(name)` | **报错 1503** |
| 多 UK 无交集 | EC2 | PK 与 UK 无公共列，无可选分区列 | **报错**（无可用分区列）|
| KEY 省略列名 | EC3 | `PARTITION BY KEY()` 用默认 PK | 允许（用主键列）|
| KEY 列前缀 | EC4 | `PARTITION BY KEY()` 但 PK 含 `a(10)` 前缀 | **报错 6123** |
| 唯一键含全部分区键 | EC5 合法 | UK 包含分区表达式所有列 | 允许建表 |

### 3.4 子分区等价类

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 RANGE+HASH 子分区 | `PARTITION BY RANGE ... SUBPARTITION BY HASH ... SUBPARTITIONS 2` | 合法，复合分区 |
| EC2 LIST+KEY 子分区 | `SUBPARTITION BY KEY(col)` 显式列 | 合法 |
| EC3 HASH/KEY 父级子分区 | 对 HASH/KEY 分区表再 SUBPARTITION | **报错**（只 RANGE/LIST 可子分区）|
| EC4 SUBPARTITION BY KEY() 省列 | 省略子分区列 | **报错 1064**（须显式列，Bug #51470）|
| EC5 子分区数不一致 | 不同分区含不同数量子分区 | **报错**（须全相同）|
| EC6 建后改子分区 | `ALTER TABLE` 试图修改子分区方案 | **报错**（不可改）|

### 3.5 裁剪与分区选择等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 裁剪 | EC1 WHERE 含分区列常量 | `WHERE store_id=13` | `EXPLAIN` 仅扫命中分区 |
| 裁剪 | EC2 WHERE 含函数表达式 | `WHERE YEAR(joined)=2000` | 仅扫覆盖该函数值的分区 |
| 裁剪 | EC3 跨分区范围 | `WHERE store_id BETWEEN 1 AND 20` | 扫多个相关分区 |
| 分区选择 | EC4 显式 PARTITION(p0,p1) | `SELECT ... PARTITION(p0,p1)` | 不扫其余分区 |
| 分区选择 | EC5 DML 限定分区 | `DELETE ... PARTITION(pWest)` | 仅作用于指定分区 |

### 3.6 分区维护与外键等价类

| 等价类 | 代表 | 期望 |
|--------|------|------|
| EC1 ADD PARTITION（RANGE）| `ALTER TABLE t ADD PARTITION (... LESS THAN (N))` | 追加分区（须在上界之下）|
| EC2 DROP PARTITION | `ALTER TABLE t DROP PARTITION p0` | 删分区并删其数据 |
| EC3 TRUNCATE PARTITION | `ALTER TABLE t TRUNCATE PARTITION p0` | 清数据保留分区定义 |
| EC4 REORGANIZE PARTITION | `REORGANIZE PARTITION p0 INTO (...)` | 重组为多个新分区 |
| EC5 COALESCE PARTITION | `COALESCE PARTITION N`（HASH/KEY）减少分区数 | 合并分区，N 须小于当前 |
| EC6 EXCHANGE PARTITION | `ALTER TABLE t EXCHANGE PARTITION p0 WITH TABLE nt` | 与非分区表交换（须结构一致、nt 无 FK）|
| EC7 EXCHANGE 在 INSTANT ADD 后 | 先 `ADD COLUMN ALGORITHM=INSTANT` 再 EXCHANGE | **报错**（PDF 218845）|
| EC8 单 ALTER 多分区子句 | 一条 ALTER 含 DROP + REORGANIZE | **报错**（只允许一个分区子句）|
| EC9 分区表含 FK 引用 | 分区表 `REFERENCES` 他表 | **报错 1507**（FK 不支持）|
| EC10 被他表 FK 引用 | 非分区表 FK 指向分区表 | **报错 1507** |
| EC11 分区数超 8192 | `PARTITIONS 8193` | **报错**（超上限）|

## 4. 边界值

| 项 | 边界 | 期望 |
|----|------|------|
| 分区数上限 | 8192（含子分区）| 达上限合法；8193 报错 |
| HASH 分区数 | 取模分布 | 分布不均易回归，需多 seed |
| RANGE 边界 | `LESS THAN (N)` 含 N-1 不含 N | 上界开区间语义 |
| MAXVALUE 兜底 | 末分区 `LESS THAN MAXVALUE` | 接收一切大于上界的值 |
| LIST 值列表重复 | 同值出现在多分区 | **报错**（值不可属多分区）|
| 分区名大小写 | `mypart` vs `MyPart` | 视为重名 → **报错 1488** |
| NULL（HASH/KEY）| 分区键为 NULL | 视作 0 路由 |
| NULL（RANGE）| 分区键为 NULL | 视作小于任何非 NULL 值（落最低分区或报错）|
| NULL（LIST）| 显式 `VALUES IN (NULL)` | 路由到含 NULL 的分区；否则报错 1525 |
| TIMESTAMP 分区 | 非 `UNIX_TIMESTAMP()` 的 TIMESTAMP 表达式 | **报错**（Bug #42849）|
| 子分区列省略 | `SUBPARTITION BY KEY()` | **报错 1064** |

## 5. 组合覆盖建议

- **策略 × 路由命中/无匹配**：必测 EC2（RANGE 无 MAXVALUE 报错 1525）vs EC3（有 MAXVALUE 兜底）、
  EC5（LIST 无匹配 1525 / IGNORE→1526）。
- **COLUMNS × 多列元组 × 非整数类型**：与 `datatypes.md` 联动，必测 EC1–EC5 of §3.2，
  重点 string/DATE 列与整数语义差异。
- **唯一键/PK × 分区键形态**：限制节高发，必测 §3.3 EC1–EC5（1503 / 6123）。
- **子分区合法性矩阵**：父策略（RANGE/LIST vs HASH/KEY）× 子策略（HASH/KEY）× 列省略，
  必测 §3.4 EC3/EC4。
- **裁剪 × WHERE 形态（常量/函数/范围）**：与 `query-optimization.md` 联动，用 `EXPLAIN` 验扫描集。
- **维护操作 × 原子性 × EXCHANGE 前置条件**：必测 §3.6 EC6–EC8（EXCHANGE 与 INSTANT ADD 冲突、
  单 ALTER 单分区子句）。
- **外键 × 分区表（双向）**：必测 EC9/EC10（1507），8.0+ 强限制回归点。
- **分区数趋近 8192 × 引擎 InnoDB**：边界与 `storage-engine.md` 联动；MyISAM 建分区表须报
  `ER_CHECK_NOT_IMPLEMENTED`。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | **InnoDB only**——移除 MyISAM 等引擎的分区支持；分区表**不支持外键**（双向）| MyISAM 分区表建表报 `ER_CHECK_NOT_IMPLEMENTED`；分区表含/被 FK 报 1507 |
| 8.0 | 移除旧版分区语法兼容；`ALGORITHM=INSTANT` 引入，INSTANT ADD COLUMN 后禁止 EXCHANGE PARTITION | 见 `version-delta/mysql8-changelog.md` |
| 8.4 | 分区由 InnoDB 与 NDB 提供；`SUBPARTITION BY KEY` 仍须显式列（Bug #51470 未修）；TIMESTAMP 仍仅 `UNIX_TIMESTAMP()` 可用 | 与 8.0 行为一致，作回归基线 |

## 7. 关联命令

- `references/partitioning.md`（CREATE TABLE PARTITION BY / ALTER TABLE ADD/DROP/REORGANIZE/COALESCE/EXCHANGE/TRUNCATE/REBUILD PARTITION / REMOVE PARTITIONING / 子分区语法）
- `references/ddl-dml.md`（CREATE TABLE 分区选项、ALTER TABLE 分区子句入口）
- `references/ddl-dml-extended.md`（分区维护子句细节、PARTITION 子句选项 DATA DIRECTORY/ENGINE）
- `references/innodb-system-tables.md`（`INFORMATION_SCHEMA.PARTITIONS` 查询分区元数据，§26.3.5）
- `references/show-statements.md`（`SHOW CREATE TABLE` 含分区定义、`EXPLAIN` 观察裁剪）

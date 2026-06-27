# 25 因子目录（跨域输入维度）

> 配套：`playbook.md` §4 / `four-layer-architecture.md` L2 / `domain-template.md` §2。
> 空模板见 `templates/factor-template.md`。
> 验证：pg183 21 因子 / mysql8 25（21+4）/ gaussdb-sql 24（21+3）。
> 抽离标准：≥2 域反复出现 → 抽到 factors/ 单点维护；域 §2 改为引用指针。

## 0. 因子文件四段结构（粒度一致）

每因子一文件，四段：
1. **定义**（一句话）+ 适用 DBMS 标注（通用/MySQL/GaussDB）。
2. **取值域**（带源：官方章节/手册锚点）。
3. **等价类**（四类：正常/边界±1/错误/特殊值）。
4. **跨域表现表**（引用本因子的域 + 各域典型取值）。

## 1. 通用 21 因子（PG 验证，跨 DBMS 复用）

### 类型类（4）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 1 | `data-type-category` | 表达式/列的数据类型大类（数值/文本/时间/布尔/二进制/枚举/复合/JSON） | PG Ch 8 全类型树；MySQL Ch 11；GaussDB 数据类型章 | 通用 |
| 2 | `numeric-precision` | 数值类型的精度/标度（DECIMAL(p,s)、FLOAT/DOUBLE 精度极限） | PG numeric(p,s)/float8；MySQL DECIMAL(65,30)；GaussDB NUMBER | 通用 |
| 3 | `text-encoding` | 字符串字节级编码（UTF-8/UTF-16/Latin1/多字节边界字符） | PG Ch 8 字节编码；MySQL charset 字节层 | 通用（字节级，与 locale-encoding 会话级区分） |
| 4 | `timestamp-timezone` | 时间类型的时区语义（TIMESTAMP WITH TZ / WITHOUT TZ / timestamptz） | PG Ch 8.5；MySQL DATETIME/TIMESTAMP 会话时区；GaussDB | 通用 |

### 输入类（2）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 5 | `input-validity` | 输入合法性（合法值/超界/格式错/类型不符/空串） | 各类型约束边界 | 通用 |
| 6 | `null-handling` | NULL 语义（NULL/NOT NULL/NULL 参与运算/空集） | PG NULL 三值逻辑；MySQL NULL；Oracle NULL/空串等价 | 通用 |

### 函数类（2）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 7 | `function-volatility` | 函数稳定性分类（IMMUTABLE/STABLE/VOLATILE；MySQL DETERMINISTIC/READS SQL DATA） | PG Ch 9；MySQL Ch 14 | 通用 |
| 8 | `parallel-safety` | 函数并行安全（PARALLEL SAFE/UNSAFE/RESTRICTED；MySQL 8.0+ 并行查询无标记） | PG Ch 15；MySQL 并行 | 通用（PG 显式标记，MySQL 无） |

### 索引类（1）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 9 | `access-method` | 索引/表的访问方法（btree/hash/brin/gin/gist；MySQL BTREE/HASH/FULLTEXT/SPATIAL；GaussDB Ustore 索引差异） | PG Ch 11/65；MySQL Ch 10.3；GaussDB | 通用 |

### 并发类（4）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 10 | `isolation-level` | 事务隔离级（RU/RC/RR/SERIALIZABLE；PG 有 SSI，MySQL 无 SSI 用锁实现） | PG Ch 13.2；MySQL 4 级；GaussDB | 通用（MySQL 去 SSI 分支） |
| 11 | `lock-mode` | 锁模式（PG 8 级表锁/行锁；MySQL InnoDB 记录/间隙/next-key/意向锁；GaussDB） | PG Ch 13.3；MySQL InnoDB Locking | 通用 |
| 12 | `transaction-state` | 事务状态（未开始/进行中/已提交/已回滚/prepared/中间保存点） | PG Ch 13；MySQL InnoDB | 通用 |
| 13 | `concurrency-degree` | 并发度（串行/低并发/高并发/连接池复用） | 通用 | 通用 |

### 数据类（2）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 14 | `data-volume` | 数据量/规模（空表/小表/大表/超表分区裁剪边界） | PG Ch 14.2；MySQL ANALYZE TABLE | 通用 |
| 15 | `data-distribution` | 基数/分布（均匀/倾斜/空值密集/直方图覆盖） | PG Ch 14.2/69；MySQL 直方图 8.0+ | 通用 |

### 语句类（4）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 16 | `statement-complexity` | 语句复杂度（单表/多 JOIN/子查询/CTE/窗口/UNION 嵌套深度） | 通用 | 通用 |
| 17 | `predicate-shape` | 谓词形态（等值/范围/IN/LIKE/IS NULL/复合 AND/OR/NOT 三值逻辑） | 通用 | 通用 |
| 18 | `join-shape` | JOIN 形态（INNER/LEFT/RIGHT/FULL/CROSS/自连接/SEMI/ANTI；分布式跨节点 JOIN） | PG Ch 7；GaussDB 分布式 | 通用 |
| 19 | `schema-evolution` | Schema 演进（ALTER TABLE 加列/改类型/加索引/在线 DDL 阻塞 DML 程度） | PG Ch 5；MySQL Online DDL INSTANT/INPLACE/COPY | 通用 |

### 环境类（2）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 20 | `locale-encoding` | 会话级 locale/编码（lc_collate/lc_ctype/客户端编码；MySQL 会话 charset/collation 连接级） | PG Ch 22/24；MySQL Ch 17 会话级 | 通用（会话级，与 text-encoding 字节级区分，双向交叉引用） |
| 21 | `privilege-role` | 权限角色（PG 表/列/例程级 + RLS；MySQL 全局/DB/表/列/例程级 GRANT，无 RLS；GaussDB + masking/audit） | PG Ch 5.8/21；MySQL Ch 6；GaussDB | 通用（PG 有 RLS，MySQL 无，以层级权限替代） |

## 2. MySQL 特有 4 因子（mysql8-skill 增量）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 22 | `storage-engine` | 存储引擎（InnoDB/MyISAM/MEMORY/TEMPORARY；引擎特性差异：事务/外键/索引/崩溃恢复） | MySQL Ch 9/10 | MySQL |
| 23 | `binlog-format` | binlog 格式（STATEMENT/ROW/MIXED）影响复制一致性 crash-safe | MySQL Ch 5.4/8 | MySQL |
| 24 | `charset-collation` | 字符集×排序规则（utf8mb4/utf8mb3/utf16/32 × collation 强弱） | MySQL Ch 17 | MySQL |
| 25 | `index-type` | 索引类型（BTREE cluster/secondary/HASH/FULLTEXT/SPATIAL R-Tree/DESC/函数/invisible 8.0+） | MySQL Ch 10.3/9 | MySQL |

## 3. GaussDB 特有 3 因子（gaussdb-sql 增量，PG 派生叠加）

| # | 因子 | 定义 | 取值域 | 适用 |
|---|------|------|--------|------|
| 26 | `distribute-strategy` | 分布策略（HASH/ROUND/REPLICATION/NODES；REDISTRIBUTE 跨节点） | GaussDB 分布式章 | GaussDB |
| 27 | `oracle-compat-level` | Oracle 兼容级别（PL/SQL/DUAL/SYNONYM/PACKAGE/序列/隐式转换程度） | GaussDB Oracle 兼容章 | GaussDB-A |
| 28 | `storage-engine`（GaussDB 变体） | 存储引擎（Astore/Ustore/盘古 Pangea；Ustore btree 回滚差异） | GaussDB 存储引擎章 | GaussDB |

> GaussDB `storage-engine` 与 MySQL `storage-engine` 同名但取值域不同（Astore/Ustore vs InnoDB/MyISAM），
> 各自独立维护文件，跨 DBMS 不复用文件本身，只复用"存储引擎"这一维度概念。

## 4. 因子正交性标注

因子间非完全正交，重叠/耦合需显式注明（playbook 经验 4）：

| 耦合对 | 关系 | 处理 |
|--------|------|------|
| `text-encoding` × `locale-encoding` | 字节级 vs 会话级层次差异 | 双向交叉引用，各自定义边界 |
| `function-volatility` × `parallel-safety` | VOLATILE 通常 UNSAFE | 注明相关，不合并 |
| `privilege-role` × `isolation-level` | RLS 可见性受隔离级影响 | 注明耦合，分别测 |
| `lock-mode` × `isolation-level` | RR 用 next-key 锁，Serializable(PG SSI) 用谓词锁 | 注明隔离级决定锁类型 |
| `storage-engine` × `access-method` | 引擎决定可用索引类型 | 注明引擎→索引类型映射 |
| `binlog-format` × `isolation-level` | STATEMENT 格式受隔离级影响可复现性 | 注明复制一致性耦合 |

## 5. 因子复用矩阵（跨 DBMS）

| 因子 | PG | MySQL | GaussDB-A | GaussDB-M(兼容) |
|------|----|----|----------|----------------|
| 通用 21 | ✓ 21 | ✓ 21（isolation 去 SSI） | ✓ 21 | ~10 子集（compat-factors） |
| storage-engine | — | ✓ MySQL 变体 | ✓ GaussDB 变体 | — |
| binlog-format | — | ✓ | — | — |
| charset-collation | — | ✓ | — | — |
| index-type | — | ✓ | — | — |
| distribute-strategy | — | — | ✓ | — |
| oracle-compat-level | — | — | ✓ | — |
| **合计** | 21 | 25 | 24 | ~10 |

GaussDB-M 兼容降维模型不用通用 21 全集，只取影响兼容性结论的 ~10 因子
（如 sql_mode / m_format_dev_version / charset / 引擎映射）。

## 6. 抽离决策树

```
某因子在多少域出现？
├─ ≥2 域 → 抽到 factors/<factor>.md，域 §2 改引用指针
├─ 1 域  → 留在域 §2 就地定义，不抽离
└─ 0 域（构思阶段） → 不建文件，等真正出现再抽
```

抽离后必须更新所有引用域的 §2 指针，并做悬空引用检查（0 dangling）。

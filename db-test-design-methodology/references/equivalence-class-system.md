# 双等价类体系（SQLSTATE 期望 + 元变关系）

> 配套：`playbook.md` §5 / `four-layer-architecture.md` L3 / `domain-template.md` §3。
> 验证：pg183 MR1–16 / mysql8 MR1–18（含 MR17 storage-engine / MR18 charset）/
> gaussdb-sql MR1–18（含 MR17 分布式 / MR18 Oracle 兼容）。
> 双体系缺一不可——输出驱动管"误报错"，行为驱动管"逻辑不等价"（playbook 经验 3）。

## 0. 一句话

两体系互补：**sqlstate-expectation（输出驱动，locale 无关）管"应报错是否报对"，
metamorphic-relations（行为驱动）管"应等价却不等价"**。违反前者=误报错/漏报错，
违反后者=逻辑不等价=真 bug。

## 1. 体系一：sqlstate-expectation（输出驱动）

### 1.1 三类分类（locale 无关）

| 类 | 含义 | sqlancer 处理 | 典型 |
|----|------|--------------|------|
| **A 容忍** | 工具层应吞掉的错误（非被测逻辑错） | 进容忍集，不计 oracle 失败 | 死锁 40001/1213、锁等待 40001/1205、查询中断 HY000/1317 |
| **B 关注** | 假阳性热点（被测逻辑应报对的错） | 不进容忍集，违反=待查 | 唯一键 23000/1062、FK 23000/1452、语法 42000/1064、数据过长 22001/1406 |
| **C 工具层** | 不应触发的错误（基础设施故障） | 视为环境问题，重试或终止 | 连接丢失 HY000/2013、网络 08S01/1153 |

### 1.2 双轨错误码适配

| DBMS | 错误码体系 | sqlstate-expectation 处理 |
|------|----------|--------------------------|
| PostgreSQL | SQLSTATE（5 字符）单轨 | 单轨 A/B/C |
| GaussDB-A | PG 派生 SQLSTATE + Oracle ORA-xxxxx | 双标注，oracle-compat 域 ORA 单独归类 |
| MySQL | SQLSTATE + MySQL error number 双轨 | 双轨同时登记（如 23000/1062、40001/1213） |
| GaussDB-M | MySQL error number 为主 | compat-EC 模型内联 |

MySQL 双轨原因：部分错误仅 MySQL error number 有语义，无标准 SQLSTATE（如 1213 死锁
仅有 SQLSTATE 40001 但语义靠 1213）。sqlancer MySQL provider 需同时登记两套。

### 1.3 用途
- 所有域 §3 "期望行为/SQLSTATE" 列按 A/B/C 归类。
- sqlancer `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` 容忍集总线（A 类进容忍集）。
- 错误码总表（非特性域）收在 cross-cutting 或本文件内（mysql8 设计选择）。

## 2. 体系二：metamorphic-relations（行为驱动，MR1–MR18）

### 2.1 MR 结构（每条必备四要素）

```
MRn 名称
- 源查询 Qs ≡ 衍生查询 Qd
- 等价前提：同快照/隔离级/locale、无 VOLATILE、无并发写、表达式真等价
- 违反 → bug 映射：Qs 与 Qd 结果不一致 = 逻辑 bug
- 关联 oracle：NoREC / TLP / PQS / CERT / EET / ...
```

等价前提强制——不满足前提的"不一致"不是 bug（如 VOLATILE 函数跨调用必变）。

### 2.2 核心 MR1–MR16（pg183 验证，跨 DBMS 复用）

| MR | 名称 | 等价关系 | 关联 oracle |
|----|------|---------|------------|
| MR1 | TLP 谓词三拆 | `WHERE p` ≡ `(WHERE p AND TRUE) ∪ (WHERE NOT p) ∪ (WHERE p IS NULL)` 三分支并集 | TLP |
| MR2 | NoREC 优化非优化 | 优化器执行结果 ≡ 手动展开非优化结果 | NoREC |
| MR3 | PQS 部分索引 | 部分索引匹配查询 ≡ 全表扫描 + 谓词过滤 | PQS |
| MR4 | CERT 约束 | 约束违反报错 ≡ 显式 CHECK 等价谓词报错 | CERT |
| MR5 | EET 表达式 | 复杂表达式 ≡ 拆解后逐步表达式 | EET |
| MR6 | JOIN 重排 | `A JOIN B` ≡ `B JOIN A`（LEFT/RIGHT 需调换） | NoREC/TLP |
| MR7 | 子查询拉平 | 相关子查询 ≡ JOIN 形态 | NoREC |
| MR8 | UNION 交换 | `Q1 UNION Q2` ≡ `Q2 UNION Q1`（UNION ALL 顺序敏感除外） | TLP |
| MR9 | NULL 三值逻辑 | `x = NULL` ≡ `x IS NULL`（IS NULL 形态）；NOT NULL 表达式传播 | TLP |
| MR10 | CTE 内联 | `WITH cte AS (Q) SELECT ... cte` ≡ 内联 Q | NoREC |
| MR11 | 窗口函数 | 窗口函数 ≡ 自连接 + 聚合子查询 | NoREC/TLP |
| MR12 | DML RETURNING | `UPDATE ... RETURNING` ≡ 先 SELECT 再 UPDATE 同行 | — |
| MR13 | 聚合下推 | `SELECT agg FROM (SELECT ...)` ≡ 直接聚合 | HAVING/AGGREGATE |
| MR14 | DISTINCT 去重 | `SELECT DISTINCT` ≡ `GROUP BY` 全列 | DISTINCT/GROUP_BY |
| MR15 | HAVING 过滤 | `HAVING p` ≡ 外层包一层 WHERE p | HAVING |
| MR16 | 类型转换等价 | 隐式 CAST ≡ 显式 CAST 同结果 | — |

### 2.3 扩展 MR17–MR18（DB 特有）

| MR | 名称 | 等价关系 | 适用 DBMS |
|----|------|---------|----------|
| MR17a | 分布式等价 | 单节点部署结果 ≡ 多节点部署结果（同数据同分布） | GaussDB-A |
| MR17b | 存储引擎等价 | 同 SQL 在 InnoDB ≡ MyISAM（行为一致部分；事务/外键差异域除外） | MySQL |
| MR18a | Oracle 兼容等价 | Oracle 语义函数 ≡ PG 语义同函数结果（差异域除外） | GaussDB-A |
| MR18b | 字符集 collation 等价 | utf8mb4_bin vs utf8mb4_0900_ai_ci 影响比较/DISTINCT/GROUP BY 等价性 | MySQL |

### 2.4 等价前提清单（强制，违反前提的"不一致"不是 bug）
- 同快照（同事务可见性）
- 同隔离级
- 同 locale/charset
- 无 VOLATILE 函数（或显式登记 VOLATILE 并期望差异）
- 无并发写（或显式测并发分支）
- 表达式真等价（如 CAST 隐式 vs 显式同结果，而非语义不等价的改写）

## 3. 两体系互补关系

| 维度 | sqlstate-expectation | metamorphic-relations |
|------|---------------------|----------------------|
| 驱动 | 输出（错误码） | 行为（结果一致性） |
| 判定 | 应报错是否报对 | 应等价却不等价 |
| 违反含义 | 误报错/漏报错 | 逻辑不等价 |
| 适用 | 所有 oracle 错误处理路径 | NoREC/PQS/TLP/EET/CERT |
| locale 相关 | 否（A/B/C locale 无关） | 是（MR 等价前提含 locale） |
| 缺失后果 | 误报错漏判 | 逻辑 bug 漏判 |

**缺一不可**：只用 sqlstate-expectation 会漏掉"不报错但结果错"的逻辑 bug；
只用 metamorphic-relations 会漏掉"该报错却没报/报错码错"的错误处理 bug。

## 4. EC 表四类覆盖（每因子必备）

每因子的 EC 表须含四类（domain-template §3）：

| 类 | 内容 | 示例（null-handling） |
|----|------|----------------------|
| ① 正常 | 合法取值 | NOT NULL 列插入合法值 → 成功 |
| ② 边界(±1) | 极限值±1 | VARCHAR(10) 插入 10 字符 vs 11 字符 |
| ③ 错误(SQLSTATE) | 违反约束 | NOT NULL 列插 NULL → 23502/1048 |
| ④ 特殊值 | NULL/NaN/空 | `NULL = NULL` → NULL（非 TRUE） |

## 5. 违反 → bug 映射

| 违反位置 | 含义 | sqlancer 动作 |
|---------|------|--------------|
| A 类错误被报 | 工具层应吞却报了 | 检查容忍集登记 |
| B 类错误未报 | 应报错却没报 | 标记 oracle 失败 → 待查 bug |
| B 类错误码错 | 报错但码不对 | 标记 oracle 失败 → 待查 |
| C 类错误触发 | 基础设施故障 | 重试或终止，非 bug |
| MR 违反（Qs≠Qd） | 应等价却不等价 | 标记 oracle 失败 → 真 bug |

## 6. 与 sqlancer 联动

- sqlstate-expectation A 类 ↔ `SQLQueryAdapter.COMMON_EXPECTED_SQLSTATES` 容忍集总线。
- MR1–MR16 ↔ sqlancer oracle（NoREC/TLP/PQS/CERT/EET/HAVING/AGGREGATE/DISTINCT/GROUP_BY）的底层方法论。
- MySQL 双轨 ↔ sqlancer MySQL provider 需同时登记 SQLSTATE 与 error number。
- GaussDB-A MR17/MR18 ↔ NoREC/TLP 在单/多节点部署、Oracle vs PG 语义下的结果一致性校验。
- GaussDB-M compat-EC（EC1–EC5）↔ 兼容降维模型（见 §7）。

## 7. 兼容降维变体（GaussDB-M）

兼容模式 DBMS 不用 A/B/C + MR 双体系，用 5 类 compat-EC：

| EC | 定义 | sqlancer 处理 |
|----|------|--------------|
| EC1 完全支持 | 行为同参照 DB | oracle 应通过，失败=真 bug |
| EC2 部分支持 | 子集/限制 | 子集外期望报错，oracle 容忍该错误 |
| EC3 不支持 | 报错或忽略 | sqlancer 容忍，不计失败 |
| EC4 行为差异 | 同语法不同结果 | 假阳性源，生成器侧规避或加期望 |
| EC5 替代方案 | 需改写才等价 | 迁移评估点，非 oracle 测试对象 |

判断用全 4 层双体系还是兼容降维 5 类：**测试目标是"DB 自身正确性"还是
"与参照 DB 的兼容性边界"**（详见 `four-layer-architecture.md` §6）。

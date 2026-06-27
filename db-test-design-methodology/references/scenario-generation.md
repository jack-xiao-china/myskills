# 场景生成方法论

> 配套：`playbook.md` §6 / `four-layer-architecture.md` 桥梁层 / `domain-template.md` §5 /
> `equivalence-class-system.md`。载体：`testing/scenario-generation-guide.md`。
> 验证：pg183/mysql8/gaussdb-sql 均建此桥梁文件。

## 0. 一句话

**语法因子 × 语义因子 × 等价类组合**：广度走 pairwise（t=2）跨因子，
深度走全 EC（正常+边界+错误+特殊值），危险组合强制保留，正确性护栏三层把关。

## 1. 三层因子澄清（概念去重）

测试设计师常混淆"语法因子/语义因子/等价类"，先去重：

| 层 | 来源 | 回答 | 示例 |
|----|------|------|------|
| 语法因子 | L0 references synopsis | "这条 SQL 合法吗？哪些子句可选？" | SELECT 的 WHERE/GROUP BY/HAVING/ORDER BY/LIMIT 各子句存在性 |
| 语义因子 | L2 factors | "哪些输入维度改变行为？" | data-type-category / null-handling / isolation-level |
| 等价类 | L3 EC + 域 §3 | "每因子输入域怎么划分？代表值是什么？" | null-handling 的 4 类（正常/边界/错误/特殊值） |

**组合逻辑**：语法因子定"语句骨架"→ 语义因子填"输入维度"→ 等价类定"每维度取代表值"。

## 2. 广度：pairwise（t=2）

### 2.1 为什么不用全组合
全组合（n 因子 × m 取值）爆炸；pairwise（t=2）用最少的用例覆盖所有因子对，
工业界证明能 catch 70%+ 的交互 bug。

### 2.2 实例化要求（playbook 经验 5）
**pairwise 不能只描述"建议做 pairwise"，必须实例化真表**——否则测试设计师仍要自建。
每域 §5 给出 t=2 正交表，或指向 factors/ 的实例化表。

### 2.3 pairwise 实例化示例（pg183 indexing 域，因子×取值）

| 用例 | access-method | null-handling | data-distribution | predicate-shape |
|------|--------------|---------------|-------------------|----------------|
| 1 | btree | NOT NULL | 均匀 | 等值 |
| 2 | btree | NULL | 倾斜 | 范围 |
| 3 | hash | NOT NULL | 倾斜 | 等值 |
| 4 | hash | NULL | 均匀 | 范围 |
| ... | ... | ... | ... | ... |

（正交表 L16(2^4) 等设计，按域因子数选表）

### 2.4 pairwise 不负责的部分
- 高阶交互（t≥3）——靠危险组合强制保留 + 全 EC 深度覆盖补。
- 单因子边界——靠 EC 边界类（±1）补。

## 3. 深度：全 EC（正常+边界+错误+特殊值）

每关键因子走全 4 类 EC（domain-template §3 / equivalence-class-system §4）：

| 类 | 内容 | 抓的 bug |
|----|------|---------|
| ① 正常 | 合法取值 | 基本功能 |
| ② 边界(±1) | 极限值±1 | off-by-one、溢出 |
| ③ 错误(SQLSTATE) | 违反约束 | 错误处理路径、错误码正确性 |
| ④ 特殊值 | NULL/NaN/空串/空集 | NULL 语义、空集语义 |

**关键因子**判定：风险评分高（domain-template 风险评分）+ 跨域复用因子（factors/）。

## 4. 危险组合强制保留

pairwise 可能漏掉高频假阳性组合——必须强制单列，不靠 pairwise 选中：

| DBMS | 危险组合 | 假阳性源 |
|------|---------|---------|
| MySQL | RR + 间隙锁 + 范围扫描 | 死锁 1213 |
| MySQL | utf8mb4_bin vs utf8mb4_0900_ai_ci + DISTINCT/GROUP BY | 去重不等价 |
| MySQL | STATEMENT binlog + 非确定性函数 + 复制 | 主从不一致 |
| PG/GaussDB | SSI + 并发写 + 谓词锁 | 40001 序列化失败 |
| GaussDB-A | REDISTRIBUTE + 跨节点 JOIN + 分布键变更 | 结果不一致 |
| GaussDB-A | Oracle 函数 vs PG 同名函数语义差异 | MR18a 违反 |
| 通用 | VOLATILE 函数 + NoREC oracle | MR 等价前提不满足（非 bug） |

危险组合登记在域 §5 + `known-bugs.md`，生成器侧加约束规则规避。

## 5. 正确性护栏（三层）

生成场景时必须过三层护栏，否则生成无效用例：

### 护栏 L0：语法合法
- 场景的 SQL 骨架必须通过 L0 references synopsis 校验。
- 子句组合必须在语法允许范围内（如 MySQL `LIMIT` 不能在 UPDATE 直接用）。

### 护栏 L1：语义自洽
- 因子取值组合不矛盾（如 `isolation-level=SERIALIZABLE` + MySQL 无 SSI → 走锁实现，
  不生成 SSI 谓词锁分支）。
- 数据类型与谓词匹配（如数值列不生成 LIKE）。
- NULL 语义一致（如 NOT NULL 列不生成 IS NULL 期望 TRUE）。

### 护栏 L2：一致性（MR 等价前提）
- 若场景用于 MR oracle，必须满足等价前提（同快照/隔离级/locale、无 VOLATILE、无并发写）。
- 不满足前提的场景不用于 MR 配对，降级为单点测试。

护栏不满足的场景要么丢弃，要么降级为非 oracle 测试（如 VOLATILE 函数单点行为测试）。

## 6. 端到端示例（pg183 query-optimization 域）

```
目标：测 NoREC oracle（MR2 优化器执行 ≡ 手动展开非优化）

1. 选语法因子骨架：
   SELECT cols FROM t WHERE p [GROUP BY g] [HAVING h] [ORDER BY o] [LIMIT l]

2. 选语义因子（factors/）：
   - predicate-shape = 范围（BETWEEN）
   - null-handling = NULL（列可空）
   - data-distribution = 倾斜
   - access-method = btree（范围扫描走索引）
   - statement-complexity = 单表

3. 选等价类（域 §3）：
   - predicate-shape 范围类：代表值 [1,10]，边界 [1,1] 和 [10,10]，错误（类型不符），特殊值 NULL
   - null-handling 特殊值类：列含 NULL 行

4. 生成场景（pairwise t=2 + 危险组合）：
   用例 A：SELECT * FROM t WHERE x BETWEEN 1 AND 10  （btree 范围扫描）
   用例 B：SELECT * FROM t WHERE x>=1 AND x<=10       （手动展开，NoREC Qd）
   用例 C（危险组合）：x 可空 + BETWEEN NULL AND 10 → 三值逻辑边界

5. 护栏检查：
   L0 语法：✓ BETWEEN 合法
   L1 语义：✓ 数值列 + 数值谓词
   L2 一致性：✓ 同快照、无 VOLATILE、无并发写 → 可用于 MR2 配对

6. oracle 配对：
   Qs（优化器执行用例 A） ≡ Qd（手动展开用例 B）
   违反（结果不一致）→ NoREC bug
```

## 7. 覆盖度指标

场景生成后用 `coverage-measurement.md` 量 5 维：

| 维度 | 指标 | 目标 |
|------|------|------|
| 因子广度 | 跨因子 t=2 覆盖率 | 100%（pairwise 全因子对） |
| EC 深度 | 关键因子全 4 类 EC 覆盖 | 100% |
| 危险组合 | 强制保留清单命中 | 100% |
| MR 覆盖 | MR1–MR18 各至少 1 场景 | ≥80% |
| mutation score | 变异测试 kill 率 | ≥80%（终极证据） |

mutation score + known-bugs 是终极证据——前面 4 维是过程指标，mutation 是结果指标。

## 8. 生成流程清单

- [ ] 选语法因子骨架（L0 synopsis 定语句结构）。
- [ ] 选语义因子（factors/，按风险评分排序）。
- [ ] 每因子选等价类（域 §3，4 类全覆盖）。
- [ ] pairwise t=2 实例化真表（不能只描述）。
- [ ] 危险组合强制单列（不靠 pairwise 选中）。
- [ ] 三层护栏检查（L0 语法/L1 语义/L2 一致性）。
- [ ] oracle 配对（MR1–MR18 选适用者）。
- [ ] 覆盖度 5 维测量 + 反馈闭环。

## 9. 兼容降维变体（GaussDB-M）

兼容模式场景生成简化为：
1. 查约束（constraints/ 取支持状态）。
2. 定 EC（compat-ec-matrix 归 EC1–EC5）。
3. 选 compat-factors（影响兼容结论的维度）。
4. 避危险组合（dangerous-combos）。
5. 查已知兼容 bug（known-compat-bugs）。

不走 pairwise/MR——兼容测试复杂度在于"差异分类"而非"组合爆炸"。

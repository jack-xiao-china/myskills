# 函数与操作符（PG 派生 + Oracle 兼容扩展）

> 官方章节：GaussDB 函数与操作符（guide §4，PG Ch 9/36 适配 + Oracle 兼容函数）。
> 命令层面见 `references/functions.md`（内置函数 synopsis）、`references/oracle-compat-syntax.md`（NVL/DECODE/TO_DATE 等 Oracle 兼容函数）。
> **本域为 EET / CODDTEST / EDC 双模式的核心校验域**：函数稳定性 × Oracle 兼容语义差异是等价变形高危点。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

GaussDB 函数体系在 PG 派生内置函数之上叠加 **Oracle 兼容函数** 与 **分布式下推约束**，是 sqlancer
表达式等价（EET/TLP）与 NULL 三值逻辑（CODDTEST）的核心校验域。

- **PG 派生内置函数**：数学（abs/ceil/floor/round）、字符串（length/substr/trim/concat）、
  日期（now/current_date/extract）、聚合（sum/count/avg/min/max）、窗口（row_number/rank/lag），
  语义与 PG 同构（guide §4）。
- **函数稳定性分类**（PG 同构）：IMMUTABLE / STABLE / VOLATILE；STABLE 以上方可进索引条件与 EET 等价变形；
  VOLATILE（random/nextval/currval）副作用不可重放，等价变形后结果发散。
- **STRICT（RETURNS NULL ON NULL INPUT）**：入参 NULL 短路返回 NULL；与非 STRICT 函数在 NULL 传播上行为分叉。
- **Oracle 兼容函数**（GaussDB-A，guide Oracle 兼容章）：`NVL(a,b)` / `NVL2(a,b,c)` / `DECODE(...)` /
  `TO_DATE` / `TO_NUMBER` / `TO_CHAR`；与 PG 同名函数语义差异走 MR18（见 `oracle-compat.md`）。
- **SECURITY DEFINER/INVOKER**：函数执行权限上下文；DEFINER 函数是权限绕过高危点（见 `factors/privilege-role.md`）。
- **并行/向量兼容性**：GaussDB 不使用 PG 的 PARALLEL SAFE 标注，改判向量计划兼容性（见 `factors/parallel-safety.md`）。
- **分布式下推**：函数是否可下推到数据节点决定分布式查询结果；不可下推函数走协调节点重算（MR17 一致性校验点）。
- **操作符**：算术/比较/逻辑/字符串拼接（`||`，Oracle 模式下语义为 NULL 拼接传播）。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md)（IMMUTABLE/STABLE/VOLATILE） · [data-type-category](../factors/data-type-category.md)（多态伪类型推导） · [null-handling](../factors/null-handling.md)（STRICT 短路） · [type-conversion](../domains/type-conversion.md)（隐式转换） · [oracle-compat-level](../factors/oracle-compat-level.md)（Oracle 函数语义差异） · [privilege-role](../factors/privilege-role.md)（SECURITY DEFINER） · [parallel-safety](../factors/parallel-safety.md)（向量兼容）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（22/23 类语法/类型错误归 A 容忍；42501 权限归 B；Oracle ORA-xxxxx 形态单独标注）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 函数稳定性 | IMMUTABLE / STABLE / VOLATILE | guide §4、`factors/function-volatility.md` |
| STRICT | 是 / 否 | guide §4 |
| Oracle 兼容函数 | 是（NVL/DECODE/TO_DATE…）/ 否（PG 派生） | guide Oracle 兼容章 |
| SECURITY | INVOKER / DEFINER | guide §4、`factors/privilege-role.md` |
| 向量兼容 | 是 / 否 | guide §4、`factors/parallel-safety.md` |
| 分布式下推 | 可下推 / 不可下推 | guide 分布式章 |
| 操作符 | 算术 / 比较 / 逻辑 / `||`拼接 | guide §4 |
| NULL 入参 | NULL / 非 NULL | `factors/null-handling.md` |

## 3. 等价类与期望行为

### 3.1 函数稳定性 × 等价变形

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| IMMUTABLE | EC1 可等价变形 | `abs(x)+1` vs `1+abs(x)` | STABLE 以上方可进 EET；结果一致 |
| STABLE | EC2 事务内一致 | `now()` 同事务两次调用 | 事务内一致；可进索引条件 |
| VOLATILE | EC3 不可等价变形 | `random()` 等价变形后 | 结果发散；EET 须剔除；副作用不可重放 |

### 3.2 STRICT × NULL 传播

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| STRICT + NULL 入参 | EC4 短路 NULL | `concat_strict(NULL,'a')` | 返回 NULL（短路） |
| 非 STRICT + NULL 入参 | EC5 传播 | `concat(NULL,'a')` | 按 NULL 传播规则（PG 派生） |

### 3.3 Oracle 兼容函数 × PG 同名函数语义差异（MR18）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| NVL | EC6 Oracle 语义 | `NVL(NULL,0)` → 0 | 与 PG `COALESCE` 同形但空串语义差异（Oracle 空串=NULL） |
| DECODE | EC7 Oracle 语义 | `DECODE(x,1,'a',2,'b','c')` | 与 CASE WHEN 等价但 NULL 比较语义差异 |
| TO_DATE | EC8 Oracle 格式 | `TO_DATE('20240101','YYYYMMDD')` | 格式串与 PG `to_date` 差异 |

### 3.4 SECURITY DEFINER 权限上下文

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| DEFINER | EC9 调用者权限绕过 | 调用者无基表权限但 DEFINER 有 | 函数可访问基表（权限绕过点，归 B） |
| INVOKER | EC10 调用者权限 | 同上 | 报 42501（权限不足，归 B） |

## 4. 边界值

- VOLATILE 函数进 EET：等价变形必发散（EC3），生成器须剔除。
- Oracle 兼容函数空串=NULL：`NVL('','x')` 在 Oracle 模式下返回 'x'，PG 模式下返回 ''（MR18 分叉点）。
- STRICT 函数全 NULL 入参：短路返回 NULL，不执行函数体。
- DEFINER 函数无显式权限校验：权限绕过高危（EC9）。
- 不可下推函数在分布式下走协调节点重算：单节点 vs 多节点结果应一致（MR17），但性能差异显著。

## 5. 组合覆盖建议

- **稳定性 × EET 等价变形**：核心矩阵。必测 IMMUTABLE/STABLE 可变形（EC1/EC2），VOLATILE 不可变形（EC3）。
- **Oracle 兼容函数 × oracle-compat-level × MR18**：NVL/DECODE/TO_DATE 两态（PG/Oracle）结果发散（EC6–EC8）。
- **STRICT × NULL × CODDTEST**：短路 vs 传播（EC4/EC5），NULL 三值逻辑高危。
- **DEFINER × privilege-role**：权限绕过（EC9/EC10），归 B 不入容忍集。
- **下推 × distribute-strategy × MR17**：不可下推函数单/多节点结果一致性。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| guide 2026（V2.0-8.x） | Oracle 兼容函数族（NVL/DECODE/TO_DATE/TO_NUMBER） | MR18 两态语义差异；空串=NULL |
| guide 2026 | 向量计划兼容性替代 PARALLEL SAFE 标注 | 向量兼容判定；`factors/parallel-safety.md` |
| 后续 | 新增 PG 派生函数 / Oracle 兼容函数 | 等价类扩充；EET/CODDTEST 种子 |

## 7. 关联命令

- `references/functions.md`（内置函数 synopsis：数学/字符串/日期/聚合/窗口）
- `references/oracle-compat-syntax.md`（NVL/NVL2/DECODE/TO_DATE/TO_NUMBER/TO_CHAR、`||`拼接）
- `references/stored-procedures.md`（CREATE FUNCTION SECURITY DEFINER/INVOKER、LANGUAGE plpgsql）
- 关联域：`type-conversion.md`（隐式转换）、`oracle-compat.md`（MR18 Oracle 语义等价）、`query-optimization.md`（EET/TLP oracle）

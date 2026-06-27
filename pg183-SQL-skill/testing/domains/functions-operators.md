# 函数与操作符（Functions & Operators）

> 官方章节：Ch 9 Functions and Operators（PDF 第 6547 行起）、Ch 36 Extending SQL。
> 命令语法见 `references/object-definition.md`。

> **风险评分**：变更率 3/5 × 缺陷密度 3/5 = 9/25（中）

## 1. 特性语义

函数按**稳定性（volatility）**与**安全性**分类，二者直接影响优化器、索引、并行、RLS 行为。
稳定性（PDF 1822）：
- **IMMUTABLE**：输入相同结果恒同，无副作用，**可在计划期求值**（索引/常量折叠）。
- **STABLE**：事务内同输入同结果（如 `now()` 在事务内固定）。
- **VOLATILE**：默认。每次结果可能不同（如 `random()`、`nextval()`）。

安全性：
- **SECURITY DEFINER**：以定义者权限运行（提权风险，需严格控制 search_path）。
- **SECURITY INVOKER**（默认）：以调用者权限运行。
- **LEAKPROOF**：对相同输入恒同且无副作用；RLS 表上仅 LEAKPROOF 算子可用于索引扫描（PDF 36560）。
- **STRICT**（`RETURNS NULL ON NULL INPUT`）：任一参数 NULL 直接返回 NULL。

多态伪类型（PDF 6498）：`anyelement/anyarray/anynonarray/anyenum/anyrange/anymultirange/anycompatible`。
变参：`VARIADIC`（PDF 6927）。返回集合：`RETURNS setof` / `RETURNS TABLE`。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[function-volatility](../factors/function-volatility.md) · [parallel-safety](../factors/parallel-safety.md) · [privilege-role](../factors/privilege-role.md) · [null-handling](../factors/null-handling.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42P16 归 A；IMMUTABLE 误标归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| volatility | IMMUTABLE / STABLE / VOLATILE | Ch 36.7 |
| 安全性 | SECURITY INVOKER / DEFINER | Ch 36.3 |
| LEAKPROOF | 是 / 否 | Ch 36 |
| STRICT | 是 / 否 | Ch 36 |
| 参数形态 | 普通 / VARIADIC / 默认值 / 命名参数 | Ch 36.5 |
| 多态 | 无 / anyelement 系 / anycompatible | Ch 36.2.5 |
| 返回 | 标量 / setof / TABLE / record | Ch 36.5.9-10 |
| 语言 | sql / plpgsql / c / 其他 PL | Ch 36 |
| 并行标注 | PARALLEL SAFE / RESTRICTED / UNSAFE | Ch 15.4 |
| 函数类别 | 逻辑/比较/数学/字符串/二进制/位/序列/UUID/枚举/几何/网络/日期/JSON/数组/范围/JSON-path/FTS/聚合/窗口 | Ch 9 |

## 3. 等价类与期望行为

### 3.1 volatility × 使用场景

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| IMMUTABLE | EC1 索引表达式 | `CREATE INDEX ON t (lower(c))` | 允许（须 IMMUTABLE）|
| STABLE | EC2 索引表达式 | `now()` 建索引 | **报错** 42P16 |
| VOLATILE | EC3 索引表达式 | `random()` 建索引 | **报错** 42P16 |
| IMMUTABLE | EC4 常量折叠 | `WHERE 1=1` 或常量子表达式 | 计划期求值 |
| VOLATILE | EC5 不折叠 | `WHERE random()>0.5` | 执行期每次求值 |

### 3.2 安全性等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| SECURITY DEFINER | EC1 提权运行 | definer 有权限，invoker 无 | invoker 调用成功（提权）|
| SECURITY DEFINER | EC2 search_path 注入 | 未固定 search_path | 安全漏洞（Trojan horse，PDF 20091）|
| LEAKPROOF | EC3 RLS 索引扫描 | RLS 表 WHERE 用 LEAKPROOF 算子 | 允许索引扫描 |
| 非 LEAKPROOF | EC4 RLS 强制不走索引 | RLS 表 WHERE 用非 LEAKPROOF | **不走索引扫描**（防泄漏）|

### 3.3 多态/变参等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| anyelement | EC1 类型推导 | `f(anyelement)→anyelement`，入 int | 返回 int |
| VARIADIC | EC2 数组展开 | `concat(VARIADIC arr)` | 元素当独立参数 |
| VARIADIC NULL | EC3 NULL 变参 | `concat(VARIADIC NULL::text[])` | 返回 NULL |
| setof | EC4 集合返回 | `unnest(array)` | 多行 |
| setof FROM | EC5 FROM 子句多参 | `unnest(a,b)` 不等长 | 短的补 NULL（PDF 9913）|

### 3.4 STRICT 等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| STRICT + NULL 入参 | EC1 短路 | 任一参 NULL | 直接返回 NULL，不执行体 |
| 非 STRICT + NULL | EC2 执行体 | 体需自处理 NULL | 按体逻辑 |

## 4. 边界值

- 函数名/参数数：标识符 63B；参数数上限受 `FUNC_MAX_ARGS`（默认 100）。
- setof 返回大结果集：受内存。
- 递归/嵌套调用：受 C 栈（`max_stack_depth`）。

## 5. 组合覆盖建议

- **volatility × 索引/常量折叠/并行**：核心回归点。IMMUTABLE 误标 VOLATILE → 索引建不出；
  VOLATILE 误标 IMMUTABLE → 索引结果错误（**高危，必测**）。
- **SECURITY DEFINER × search_path × RLS**：提权与注入回归。
- **LEAKPROOF × RLS × 索引扫描**：与 `rls.md` 联动。
- **多态 × 函数重载解析**：与 `type-conversion.md` 联动。
- **PARALLEL 标注**：与 `parallel-query.md` 联动（UNSAFE 整查询禁并行）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | uuidv7() 新增、AFTER 触发器以排队角色执行 | 见 `version-delta/pg18-changelog.md` |

## 7. 关联命令

- `references/object-definition.md`（CREATE FUNCTION/PROCEDURE/AGGREGATE/OPERATOR）
- `references/procedural.md`（CALL/DO；procedure 内事务控制）
- `references/index-definition.md`（表达式索引需 IMMUTABLE）
- `references/select-syntax.md`（函数调用、setof in FROM）

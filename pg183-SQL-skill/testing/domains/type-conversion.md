# 类型转换（Type Conversion）

> 官方章节：Ch 10 Type Conversion（PDF 第 11785 行起）。
> 系统目录 `pg_cast`（castcontext: i=implicit, a=assignment, e=explicit）。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

PG 类型转换三种上下文（PDF 1716 / 11809）：
- **implicit cast（隐式）**：自动应用，用于值表达式、UNION 等。
- **assignment cast（赋值）**：赋值给列/变量时自动应用（如 `text`→列类型）。
- **explicit cast（显式）**：必须用 `::type` / `CAST(x AS t)` / 函数语法。

**preferred types**（PDF 11809）：类型分若干类别（boolean/numeric/string/bitstring/
datetime/timespan/geometric/network/user-defined），每类可选 1+ 个 preferred 类型。
重载解析优先选 preferred 类型。

**函数重载解析算法**（PDF 11830）：四步——精确匹配 → 选最佳候选 → preferred 类型
筛选 → unknown 字面量按 string 类别偏好。

**域（domain）**（PDF 6363）：域值应用底层类型操作时**自动 down-cast** 到底层类型；
显式 `::domain` 回转时**重检约束**。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md) · [function-volatility](../factors/function-volatility.md) · [null-handling](../factors/null-handling.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42846/42725/42P18 归 A）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| cast 上下文 | implicit / assignment / explicit | Ch 10.4 |
| 类型类别 | numeric/string/datetime/bitstring/... | Ch 10 / Table 52.65 |
| preferred | 是 / 否 | Ch 10 |
| 字面量类型 | unknown / 已知 | Ch 10.1 |
| 表达式位置 | UNION/CASE/值/赋值/函数参 | Ch 10.5 |
| 函数重载 | 唯一 / 多候选 / 歧义 | Ch 10.4 |
| 域 | 涉及 / 不涉及 | Ch 8.14 |
| cast 方向 | text→type / type→text / 互转 | pg_cast |

## 3. 等价类与期望行为

### 3.1 cast 上下文等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| implicit | EC1 自动转 | `1 + 1.0`（int→numeric）| 自动 |
| assignment | EC2 赋值转 | `INSERT t(textcol) VALUES (42)` | text 列接受 int（赋值 cast）|
| explicit-only | EC3 需显式 | text→int 无隐式路径 | 隐式报错 42846，需 `::int` |
| 无路径 | EC4 不可转 | `bool::int`（无 cast）| **报错** 42846/42883 |

### 3.2 函数重载解析（PDF 11830）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 精确匹配 | EC1 唯一精确 | `f(int)` 入 int | 选该候选 |
| preferred 筛选 | EC2 多候选含 preferred | `f(int4)` vs `f(int8)` 入 int4 | 选 int4 |
| unknown 字面量 | EC3 字面量类别 | `f('x')` 有 text 候选 | 偏向 string 类别 |
| 歧义 | EC4 无法解析 | 两候选同级无偏好 | **报错** 42725（ambiguous function）|
| indeterminate | EC5 avg(unknown) | `SELECT avg(NULL)` | **报错** 42P18 |

### 3.3 UNION/CASE 共同类型（Ch 10.5）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| UNION 共同类型 | EC1 有 preferred | int ∪ numeric | 选 numeric |
| UNION 无共同 | EC2 不兼容 | text ∪ int 无路径 | 报错 42846 |
| CASE 分支 | EC3 分支类型一致 | 同类型 | 该类型 |
| CASE 分支 | EC4 分支类型不同 | int / text | 选共同类型或报错 |

### 3.4 域转换（PDF 6363）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 域→底层 | EC1 自动 down-cast | `posint - 1` | 结果 int（非 posint）|
| 底层→域 | EC2 赋值 | `col posint = 5` | 约束校验 |
| 显式 ::domain | EC3 重检约束 | `(id-1)::posint`，id=1 → 0 | **报错**（约束违反 23514）|

## 4. 边界值

- 类型类别数有限但可自定义。
- 嵌套 cast 链：`a::b::c`，每步须有路径。
- ALTER COLUMN TYPE（PDF 2213）：须有 implicit cast 或 USING 子句。

## 5. 组合覆盖建议

- **cast 上下文 × 类型对 × 表达式位置**：核心矩阵。必测：
  - text↔int 隐式（应报错）vs 显式（成功）。
  - UNION 分支含 preferred（选 preferred）。
  - 函数重载歧义（42725）。
- **域 × 约束 × 转换方向**：down-cast 失约束、回转重检。
- **unknown 字面量 × 重载**：string 偏好是回归热点。
- sqlancer 等价 oracle：等价变形须保证 cast 语义一致。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | 时区缩写处理变更影响 cast | 见 `version-delta/pg18-changelog.md` |

## 7. 关联命令

- `references/type-definition.md`（CREATE TYPE / DOMAIN / CAST）
- `references/select-syntax.md`（`::type`、CAST、函数调用）
- `references/data-modification.md`（INSERT 赋值 cast、ALTER COLUMN TYPE USING）

# 类型转换（Type Conversion）

> 官方章节：GaussDB 类型转换（guide 行 32544 PG_CAST）、Oracle 兼容转换函数 TO_DATE/TO_NUMBER/TO_CHAR/TO_TIMESTAMP（guide §9.x，行 44204–44577）、str_to_date 等（guide 行 43061）。
> 命令层面见 `references/data-types.md`（类型体系/CAST 语法）、`references/functions.md`（TO_DATE/TO_NUMBER/TO_CHAR）、`references/dml-syntax.md`（INSERT 赋值 cast、ALTER COLUMN TYPE USING）。
> 本域是 sqlancer 生成器构造表达式等价变形时 cast 语义一致性的依据。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（低）

## 1. 特性语义

GaussDB 类型转换在 **PG cast 体系**（implicit/assignment/explicit 三上下文 + `pg_cast` 系统视图）
基础上叠加 **Oracle 兼容转换函数**，是 GaussDB-A（Oracle 兼容模式）与标准 PG 语义分叉点之一。

- **三上下文 cast**（PG 派生，guide 行 32544）：
  - **implicit**：自动应用，用于值表达式、UNION 等。
  - **assignment**：赋值给列/变量时自动应用（如 `text` → 列类型）。
  - **explicit**：必须用 `::type` / `CAST(x AS t)` / 函数语法。
- **`PG_CAST` 系统视图**（guide 行 32544 / 1224）：GaussDB 支持的隐式/显式转换关系登记于此，
  `castcontext`：i=implicit / a=assignment / e=explicit；与 PG `pg_cast` 同构。
- **Oracle 兼容转换函数**（guide 行 44204–44577）：
  - `TO_DATE(string [,fmt])` / `TO_TIMESTAMP(string [,fmt])` / `TO_TIMESTAMP_TZ(string [,fmt])`
    —— 字符串按 fmt 转日期/时间戳；**支持 FX 模式**（精确匹配）与 X 模式（小数秒，guide 行 44204）。
  - `TO_NUMBER(expr [,fmt])` —— 数值/日期按 fmt 转数值（guide 行 44247–44249）。
  - `TO_CHAR(datetime/interval [,fmt])` / `TO_CHAR(number [,fmt])` —— 反向格式化（guide 行 44534–44577）。
  - `str_to_date(str, format)` —— MySQL 派生风格格式串（guide 行 43061）。
- **函数重载解析**（PG 派生）：精确匹配 → 选最佳候选 → preferred 类型筛选 → unknown 字面量按
  string 类别偏好；GaussDB 类型类别含 Oracle 扩展类型（NUMBER/VARCHAR2/DATE 等）。
- **域（domain）**：域值应用底层类型操作时自动 down-cast；显式 `::domain` 回转时重检约束（PG 同构）。
- **Oracle 隐式转换**：GaussDB-A 下部分上下文允许 Oracle 风格隐式转换（如字符串↔数值在比较中），
  语义宽于标准 PG——是 MR18 Oracle 兼容等价的重点校验对象。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md)（PG 类型 + Oracle 扩展类型） · [function-volatility](../factors/function-volatility.md) · [null-handling](../factors/null-handling.md) · [oracle-compat-level](../factors/oracle-compat-level.md)（A 模式 Oracle 隐式转换开关） · [numeric-precision](../factors/numeric-precision.md) · [timestamp-timezone](../factors/timestamp-timezone.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（42846/42725/42P18 归 A 容忍；Oracle 派生错误单独标注）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| cast 上下文 | implicit / assignment / explicit | guide 行 32544、PG Ch 10.4 |
| 类型类别 | numeric/string/datetime/bitstring/Oracle(NUMBER/VARCHAR2/DATE) | guide §8/§9 |
| preferred | 是 / 否 | PG Ch 10 |
| 字面量类型 | unknown / 已知 | PG Ch 10.1 |
| 表达式位置 | UNION/CASE/值/赋值/函数参 | PG Ch 10.5 |
| 函数重载 | 唯一 / 多候选 / 歧义 | PG Ch 10.4 |
| 域 | 涉及 / 不涉及 | PG Ch 8.14 |
| Oracle 转换函数 | TO_DATE / TO_NUMBER / TO_CHAR / TO_TIMESTAMP / TO_TIMESTAMP_TZ / str_to_date | guide 行 44204–44577 |
| fmt 模式 | FX 严格 / X 小数秒 / 缺省 | guide 行 44204 |
| Oracle 隐式转换 | 开 / 关（A 模式） | `factors/oracle-compat-level.md` |
| cast 方向 | text→type / type→text / 互转 | PG_CAST |

## 3. 等价类与期望行为

### 3.1 cast 上下文等价类

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| implicit | EC1 自动转 | `1 + 1.0`（int→numeric） | 自动 |
| assignment | EC2 赋值转 | `INSERT t(textcol) VALUES (42)` | text 列接受 int（赋值 cast） |
| explicit-only | EC3 需显式 | text→int 无隐式路径 | 隐式报错 42846，需 `::int` |
| 无路径 | EC4 不可转 | `bool::int`（无 cast） | **报错** 42846/42883 |

### 3.2 Oracle 兼容转换函数

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| TO_DATE | EC5 fmt 解析 | `to_date('2017-01-01','YYYY-MM-DD')` | 正确日期；FX 模式严格匹配（guide 行 44204/42053） |
| TO_NUMBER | EC6 数值/日期转数值 | `to_number('123.45')` | 数值；fmt 缺省按 expr 推断（guide 行 44247） |
| TO_CHAR | EC7 格式化 | `to_char(1485,'9,999')` | 字符串 '1,485'（guide 行 44577） |
| TO_TIMESTAMP | EC8 FX/X 模式 | `to_timestamp('10-Sep-02 14:10:10.123','DD-Mon-RR HH24:MI:SS.FF')` | 支持小数秒 X 模式（guide 行 44204/41875） |
| str_to_date | EC9 MySQL 风格 | `str_to_date('May 1, 2013','%M %d,%Y')` | 2013-05-01（guide 行 43113） |
| fmt 不匹配 | EC10 格式错 | `to_date('2017/01/01','YYYY-MM-DD')` | **报错**（数据格式不匹配，A 容忍） |

### 3.3 函数重载解析

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 精确匹配 | EC11 唯一精确 | `f(int)` 入 int | 选该候选 |
| preferred 筛选 | EC12 多候选含 preferred | `f(int4)` vs `f(int8)` 入 int4 | 选 int4 |
| unknown 字面量 | EC13 字面量类别 | `f('x')` 有 text 候选 | 偏向 string 类别 |
| 歧义 | EC14 无法解析 | 两候选同级无偏好 | **报错** 42725（ambiguous function） |
| indeterminate | EC15 avg(unknown) | `SELECT avg(NULL)` | **报错** 42P18 |

### 3.4 UNION/CASE 共同类型

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| UNION 共同类型 | EC16 有 preferred | int ∪ numeric | 选 numeric |
| UNION 无共同 | EC17 不兼容 | text ∪ int 无路径 | 报错 42846 |
| CASE 分支 | EC18 分支类型不同 | int / text | 选共同类型或报错 |

### 3.5 域转换

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 域→底层 | EC19 自动 down-cast | `posint - 1` | 结果 int（非 posint） |
| 显式 ::domain | EC20 重检约束 | `(id-1)::posint`，id=1→0 | **报错** 23514（约束违反） |

### 3.6 Oracle 隐式转换（A 模式）

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| Oracle 隐式 | EC21 串↔数值比较 | `'10' = 10`（A 模式） | Oracle 语义隐式转换，返回 true；标准 PG 报 42846（MR18 分叉点） |
| Oracle 日期隐式 | EC22 串↔DATE | `WHERE col = '2026-01-01'`（DATE 列） | A 模式按 NLS 隐式转换；行为宽于 PG |

## 4. 边界值

- 类型类别数有限但 Oracle 扩展类型（NUMBER/VARCHAR2/DATE）增加组合维度。
- 嵌套 cast 链：`a::b::c`，每步须有路径。
- `ALTER COLUMN TYPE`：须有 implicit cast 或 `USING` 子句（PG 同构）。
- TO_DATE fmt 边界：FX 模式要求精确匹配（含分隔符）；X 模式小数秒位数边界。
- TO_NUMBER fmt 边界：分组/小数/货币符号；与 `numeric-precision` 因子交叉。
- Oracle 隐式转换边界：仅在 GaussDB-A（Oracle 兼容模式）启用；标准 PG 模式下报 42846。

## 5. 组合覆盖建议

- **cast 上下文 × 类型对 × 表达式位置**：核心矩阵。必测 text↔int 隐式（应报错）vs 显式（成功）；
  UNION 分支含 preferred（选 preferred）；函数重载歧义（42725）。
- **Oracle 转换函数 × fmt 模式 × 数据合法性**：TO_DATE FX 严格、X 小数秒、fmt 不匹配（EC5–EC10）。
- **Oracle 隐式转换 × 兼容级别**：A 模式串↔数值/日期（EC21/EC22，MR18 分叉点）；标准 PG 模式对照。
- **域 × 约束 × 转换方向**：down-cast 失约束、回转重检（EC19/EC20）。
- **unknown 字面量 × 重载**：string 偏好是回归热点。
- sqlancer 等价 oracle：等价变形须保证 cast 语义一致；MR18 校验 Oracle 语义 vs PG 语义结果一致。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| guide 2026 | TO_DATE/TO_TIMESTAMP 支持 FX/X 模式（行 44204） | fmt 严格匹配与小数秒边界 |
| guide 2026 | Oracle 隐式转换在 A 模式启用 | MR18 串↔数值/日期隐式转换分叉 |
| 后续 | Oracle 扩展类型与 PG 类型互转路径完善 | PG_CAST 关系表完整性 |

## 7. 关联命令

- `references/data-types.md`（类型体系 / CAST 语法 / DOMAIN / `::type` / `CAST(x AS t)`）
- `references/functions.md`（TO_DATE / TO_NUMBER / TO_CHAR / TO_TIMESTAMP / TO_TIMESTAMP_TZ / str_to_date）
- `references/dml-syntax.md`（INSERT 赋值 cast、ALTER COLUMN TYPE USING、UNION/CASE 共同类型）
- 系统视图：`PG_CAST`（castcontext: i/a/e，guide 行 32544/1224）
- 关联域：`oracle-compat.md`（Oracle 隐式转换 / NLS）、`datatypes.md`（Oracle 扩展类型）

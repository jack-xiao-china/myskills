# 共用因子：函数稳定性（function-volatility）

> 跨域共用因子。被引用：`functions-operators` · `indexing` · `type-conversion` · `oracle-compat`。
> 适配自 pg183；GaussDB 继承 PG IMMUTABLE/STABLE/VOLATILE 三级分类。

## 定义

函数/表达式的 volatility 分类，决定能否在计划期求值、能否建表达式索引、是否参与常量折叠、
是否可被统计预计算。是优化器决策的核心输入。GaussDB 继承 PG 语义，Oracle 兼容模式下
另叠加 DETERMINISTIC/PARALLEL_ENABLE 标注的映射差异。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| IMMUTABLE | 同输入恒同结果、无副作用；**可计划期求值** | guide 函数章、继承 PG Ch 36.7 |
| STABLE | 事务内同输入同结果（如 `now()` 事务内固定） | 继承 PG Ch 36.7 |
| VOLATILE | 默认；每次可能不同（`random()`/`nextval()`） | 继承 PG Ch 36.7 |
| Oracle DETERMINISTIC | Oracle 兼容函数确定性标注（映射 IMMUTABLE 语义） | `oracle-compat.md`、guide Oracle 兼容章 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 IMMUTABLE 建表达式索引 | `lower(c)` | 允许 |
| EC2 STABLE/VOLATILE 建表达式索引 | `now()`/`random()` | 报错 42P16 |
| EC3 IMMUTABLE 常量折叠 | `WHERE 1=1` | 计划期求值 |
| EC4 VOLATILE 不折叠 | `WHERE random()>0.5` | 执行期每次求值 |
| EC5 IMMUTABLE 误标 | 实 VOLATILE 标 IMMUTABLE | **索引结果错误（高危）** |
| EC6 Oracle DETERMINISTC 标注 | A 模式 DETERMINISTC 函数 | 语义≈IMMUTABLE；跨模式行为需对齐 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| functions-operators | `functions-operators.md` | 主因子，定义函数稳定性等价类 |
| indexing | `indexing.md` | 表达式索引须 IMMUTABLE（含 Ustore 表表达式索引差异） |
| type-conversion | `type-conversion.md` | IMMUTABLE cast 可计划期求值 |
| oracle-compat | `oracle-compat.md` | Oracle DETERMINISTC/PARALLEL_ENABLE 与 PG volatility 的映射对齐 |

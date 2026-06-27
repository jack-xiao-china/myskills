# 共用因子：NULL 处理（null-handling）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `functions-operators` · `indexing` · `oracle-compat`。
> 适配自 pg183；**GaussDB Oracle 兼容模式下空串 `''` IS NULL，是相对 PG 的核心语义边界**。

## 定义

NULL/空值/unknown 字面量在各语义下的处理方式，影响约束、cast 解析、函数短路、索引项、
分区路由。GaussDB PG 语义下 `''` ≠ NULL；A 模式 Oracle 语义下 `''` IS NULL。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 值形态 | NULL / 空串 / 空集合 / unknown 字面量 | guide §12.3、继承 PG Ch 8/10 |
| 兼容模式空串语义 | 空串 IS NULL（A 模式 Oracle）/ 空串非 NULL（PG 语义） | guide Oracle 兼容章、`oracle-compat.md` |
| STRICT | 是（NULL 入→NULL 出）/ 否 | 继承 PG Ch 36 |
| 索引 NULL | 含 NULL 项 / NULLS FIRST/LAST | CREATE INDEX、继承 PG |
| 分区 NULL | 命中 NULL 分区 / DEFAULT / 报错 | guide 分区章、继承 PG Ch 5.12 |
| 约束 NULL | NOT NULL / NULL 可空 | guide 约束章 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 NULL 入 STRICT | 任一参 NULL | 直接返 NULL，不执行体 |
| EC2 NULL 入非 STRICT | 体自处理 | 按体逻辑 |
| EC3 unknown 字面量 | `f('x')` | 偏向 string 类别（type-conversion） |
| EC4 索引 NULL | `WHERE col IS NULL` 部分索引 | 索引 NULL 子集 |
| EC5 分区 NULL 无 NULL 分区/DEFAULT | LIST 分区 NULL | 报错 |
| EC6 空串 vs NULL（PG 语义） | `''` ≠ `NULL` | 行为不同；`'' = ''` 为 true |
| EC7 空串=NULL（A 模式 Oracle） | `''` IS NULL | `'' = ''` 为 NULL；NOT NULL 列插 `''` 报 23502 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 空串 vs NULL、NaN 等特殊值（含 Oracle 语义边界） |
| type-conversion | `type-conversion.md` | unknown 字面量类别偏好 |
| functions-operators | `functions-operators.md` | STRICT 短路 |
| indexing | `indexing.md` | 部分索引 `IS NULL`、NULLS 排序 |
| oracle-compat | `oracle-compat.md` | A 模式空串=NULL 语义边界；`||` 与 NULL 拼接差异 |

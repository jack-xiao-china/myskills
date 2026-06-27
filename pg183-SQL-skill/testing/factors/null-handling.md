# 共用因子：NULL 处理（null-handling）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `functions-operators` · `indexing` · `partitioning`。

## 定义

NULL/空值/unknown 字面量在各语义下的处理方式，影响约束、cast 解析、函数短路、索引项、分区路由。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 值形态 | NULL / 空串 / 空集合 / unknown 字面量 | Ch 8/10 |
| STRICT | 是（NULL 入→NULL 出）/ 否 | Ch 36 |
| 索引 NULL | 含 NULL 项 / NULLS FIRST/LAST | CREATE INDEX |
| 分区 NULL | 命中 NULL 分区 / DEFAULT / 报错 | Ch 5.12 |
| 约束 NULL | NOT NULL / NULL 可空 | Ch 5.5 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 NULL 入 STRICT | 任一参 NULL | 直接返 NULL，不执行体 |
| EC2 NULL 入非 STRICT | 体自处理 | 按体逻辑 |
| EC3 unknown 字面量 | `f('x')` | 偏向 string 类别（type-conversion） |
| EC4 索引 NULL | `WHERE col IS NULL` 部分索引 | 索引 NULL 子集 |
| EC5 分区 NULL 无 NULL 分区/DEFAULT | LIST 分区 NULL | 报错 |
| EC6 空串 vs NULL | `''` ≠ `NULL` | 行为不同 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 空串 vs NULL、NaN 等特殊值 |
| type-conversion | `type-conversion.md` | unknown 字面量类别偏好 |
| functions-operators | `functions-operators.md` | STRICT 短路 |
| indexing | `indexing.md` | 部分索引 `IS NULL`、NULLS 排序 |
| partitioning | `partitioning.md` | LIST 分区 NULL 路由 |

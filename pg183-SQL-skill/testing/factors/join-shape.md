# 共用因子：JOIN 形态（join-shape）

> 跨域共用因子。被引用：`query-optimization` · `type-conversion` · `partitioning`。

## 定义

JOIN 的类型（INNER/LEFT/RIGHT/FULL/CROSS/SEMI/ANTI）与结构（NATURAL/USING/多 JOIN 链/自连接/LATERAL），
影响优化器的重排序、谓词下推合法性、self-join 消除与 partitionwise join。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 连接类型 | INNER / LEFT / RIGHT / FULL / CROSS | Ch 7.2 |
| 半/反连接 | SEMI（EXISTS 等价）/ ANTI（NOT EXISTS 等价） | Ch 7.2、14.4 |
| NATURAL | 同名列隐式 USING | Ch 7.2 |
| USING | 指定共同列，自动去重 | Ch 7.2 |
| 多 JOIN 链 | `a JOIN b JOIN c` | Ch 7.2 |
| 自连接 | `t AS t1 JOIN t AS t2` | Ch 7.2 |
| LATERAL | 子查询引用左侧表 | Ch 7.2.1.5 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 INNER | `a JOIN b ON a.k=b.k` | 可交换，可重排序 |
| EC2 LEFT | `a LEFT JOIN b` | 不可随意下推 b 过滤到左侧 |
| EC3 RIGHT | `a RIGHT JOIN b` | 等价 LEFT 换序，保留右表 |
| EC4 FULL | `a FULL JOIN b` | 双向保留，谓词下推受限 |
| EC5 CROSS | `a CROSS JOIN b` | 笛卡尔积，无连接条件 |
| EC6 SEMI | `EXISTS(SELECT 1 FROM b WHERE b.k=a.k)` | semi-join，仅判存在 |
| EC7 ANTI | `NOT EXISTS(...)` | anti-join，仅判不存在 |
| EC8 自连接 | `t t1 JOIN t t2` | 优化器可尝试 self-join 消除 |
| EC9 LATERAL | `a, LATERAL(SELECT ... WHERE x=a.k)` | 子查询依赖左侧行 |
| EC10 多 JOIN 链 | `a JOIN b JOIN c` | 优化器可重排序（受外连接约束） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，重排序/谓词下推陷阱/self-join 消除按形态决策 |
| type-conversion | `type-conversion.md` | USING/NATURAL 需对共同列求共同类型 |
| partitioning | `partitioning.md` | 分区表间可 partitionwise join，按 JOIN 形态启用 |

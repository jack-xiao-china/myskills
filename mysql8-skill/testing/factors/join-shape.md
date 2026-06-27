# 共用因子：JOIN 形态（join-shape）

> 跨域共用因子。被引用：`query-optimization` · `type-conversion`。

## 定义

JOIN 的类型（INNER / LEFT / RIGHT / CROSS / NATURAL / STRAIGHT_JOIN）与结构（USING / 多 JOIN 链 / 自连接 / 派生表 / LATERAL 派生表），
影响优化器的连接顺序、hash join（8.0.18+ 默认）选择、谓词下推合法性。MySQL 无 FULL JOIN / SEMI / ANTI 关键字（以子查询/UNION 模拟）。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 连接类型 | INNER / LEFT / RIGHT / CROSS | §15.2.13（JOIN） |
| STRAIGHT_JOIN | 强制左表为驱动表、固定顺序 | §15.2.10 |
| NATURAL | 同名列隐式 USING | §15.2.13 |
| USING | 指定共同列，结果合并为一列 | §15.2.13 |
| 多 JOIN 链 | `a JOIN b JOIN c` | §15.2.13 |
| 自连接 | `t AS t1 JOIN t AS t2` | §15.2.13 |
| 派生表 | `(SELECT ...) AS d` | §15.2.15 |
| LATERAL 派生表 | `JOIN LATERAL(SELECT ... WHERE x=t1.k)` | §15.2.13（8.0.14+） |
| hash join | 等值连接默认 hash join（8.0.18+） | §10.2.1.4 |
| straight/bnl | `STRAIGHT_JOIN` / BNL hint | §10.2.1.4 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 INNER | `a JOIN b ON a.k=b.k` | 可交换，可重排序；hash join 默认 |
| EC2 LEFT | `a LEFT JOIN b ON ...` | 不可随意下推 b 过滤到左侧；NULL 扩展行 |
| EC3 RIGHT | `a RIGHT JOIN b ON ...` | 等价 LEFT 换序，保留右表 |
| EC4 CROSS | `a CROSS JOIN b` / `a, b` | 笛卡尔积；hash join 无条件形态 |
| EC5 STRAIGHT_JOIN | `a STRAIGHT_JOIN b` | 强制左驱动，禁用重排序 |
| EC6 NATURAL/USING | `a NATURAL JOIN b` | 同名列合并；类型须兼容 |
| EC7 自连接 | `t t1 JOIN t t2` | 需别名；自连接可走 hash join 或索引 |
| EC8 LATERAL | `a JOIN LATERAL(SELECT ... WHERE x=a.k)` | 派生表依赖左侧行，逐行求值 |
| EC9 多 JOIN 链 | `a JOIN b JOIN c` | 优化器重排序（受外连接与 STRAIGHT_JOIN 约束） |
| EC10 子查询连接 | `a JOIN (SELECT...) d` | 派生表物化（merged 时下推） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，连接顺序/hash join/谓词下推按形态决策 |
| type-conversion | `type-conversion.md` | USING/NATURAL 同名列需求共同类型；连接列隐式转换 |

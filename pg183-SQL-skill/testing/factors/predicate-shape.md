# 共用因子：谓词形态（predicate-shape）

> 跨域共用因子。被引用：`query-optimization` · `indexing` · `null-handling` · `data-integrity`。

## 定义

WHERE / HAVING / ON 谓词的结构形态（合取/析取/IN/EXISTS/范围/IS NULL/表达式），
影响优化器的 OR→ANY 转换、谓词下推、子查询拉平与索引匹配。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 简单 | `列 op 常量`（=,>,<,>=,<=,<>） | Ch 4、7 |
| 合取 | `p1 AND p2` | Ch 7 |
| 析取 | `p1 OR p2` | Ch 7 |
| 否定 | `NOT p` | Ch 7 |
| 列表 | `x IN (list)` / `x NOT IN (list)` | Ch 7 |
| 存在 | `EXISTS (subq)` / `NOT EXISTS` | Ch 7.4 |
| 范围 | `x BETWEEN a AND b` | Ch 7 |
| 模式匹配 | `LIKE` / `SIMILAR TO` / `~ 正则` | Ch 7 |
| NULL 判定 | `IS NULL` / `IS NOT NULL` | Ch 7 |
| 表达式 | `f(x) op 常量` / `expr op expr` | Ch 7 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 简单等值 | `k = 1` | 可直接匹配 btree 等值 |
| EC2 AND 合取 | `k=1 AND v>5` | 多条件合取，可多索引/下推 |
| EC3 OR 析取 | `k=1 OR k=2` | 优化器尝试 OR→ANY/BitmapOR |
| EC4 NOT | `NOT (k=1)` | 否定，索引匹配受限 |
| EC5 IN 列表 | `k IN (1,2,3)` | 等价于多 OR，可走 ANY |
| EC6 相关 EXISTS | `EXISTS(SELECT 1 FROM t2 WHERE t2.k=t1.k)` | 优化器尝试 semi-join 拉平 |
| EC7 范围 | `k BETWEEN 1 AND 10` | btree 范围扫描 |
| EC8 IS NULL | `k IS NULL` | NULL 语义，需索引含 NULL |
| EC9 表达式谓词 | `lower(k)='abc'` | 需表达式索引匹配 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，OR→ANY/谓词下推/子查询拉平按形态决策 |
| indexing | `indexing.md` | 谓词形态决定能否匹配索引（等值/范围/表达式索引） |
| null-handling | `null-handling.md` | IS NULL / NOT IN(NULL) 的三值逻辑特例 |
| data-integrity | `data-integrity.md` | CHECK 约束体即谓词，形态影响可下推/简化 |

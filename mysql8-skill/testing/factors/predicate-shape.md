# 共用因子：谓词形态（predicate-shape）

> 跨域共用因子。被引用：`query-optimization` · `indexing` · `data-integrity`。

## 定义

WHERE / HAVING / ON 谓词的结构形态（合取/析取/IN/EXISTS/范围/IS NULL/表达式/全文匹配），
影响优化器的索引选择、range access、index merge、谓词下推与子查询物化。MySQL 无 `SIMILAR TO` / 正则仅 `REGEXP`（无索引）。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 简单 | `列 op 常量`（=,>,<,>=,<=,<>,!=） | §14.4 |
| 合取 | `p1 AND p2` | §14.4 |
| 析取 | `p1 OR p2` | §14.4 |
| 否定 | `NOT p` / `NOT IN` | §14.4 |
| 列表 | `x IN (list)` / `x NOT IN (list)` | §14.4 |
| 存在 | `EXISTS (subq)` / `NOT EXISTS` | §15.2.15 |
| 子查询 | `x = (subq)` / `x op ANY/ALL (subq)` | §15.2.15 |
| 范围 | `x BETWEEN a AND b` | §14.4 |
| 模式匹配 | `LIKE` / `NOT LIKE`（`%`/`_` 通配，前缀可走索引） | §14.8.1 |
| 正则 | `REGEXP` / `RLIKE`（全表扫，不索引） | §14.8.2 |
| NULL 判定 | `IS NULL` / `IS NOT NULL` / `<=>`（NULL 安全等值） | §14.4 |
| 表达式 | `f(x) op 常量` / `expr op expr` | §14.3 |
| 全文匹配 | `MATCH(col) AGAINST(expr [IN NATURAL LANGUAGE MODE\|IN BOOLEAN MODE\|WITH QUERY EXPANSION])` | §14.9 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 简单等值 | `k = 1` | 可匹配等值索引 ref access |
| EC2 AND 合取 | `k=1 AND v>5` | 多条件合取，可走组合索引；最左前缀 |
| EC3 OR 析取 | `k=1 OR k=2` | index merge（union）或全表扫 |
| EC4 NOT | `NOT (k=1)` / `k NOT IN (...)` | 否定，索引匹配受限；NOT IN 含 NULL 致空集 |
| EC5 IN 列表 | `k IN (1,2,3)` | 等价多 OR，可走 range access |
| EC6 相关 EXISTS | `EXISTS(SELECT 1 FROM t2 WHERE t2.k=t1.k)` | 优化器尝试半连接物化/firstmatch |
| EC7 范围 | `k BETWEEN 1 AND 10` | range 扫描；组合索引范围列后失效 |
| EC8 LIKE 前缀 | `k LIKE 'abc%'` | 可走索引范围；`%abc` / `_abc` 不可 |
| EC9 IS NULL | `k IS NULL` | 索引含 NULL 行；`<=>` 兼容 NULL |
| EC10 表达式谓词 | `LOWER(k)='abc'` | 普通索引失效；需函数索引（8.0.13+） |
| EC11 全文匹配 | `MATCH(t) AGAINST('+mysql -oracle' IN BOOLEAN MODE)` | 走 FULLTEXT 索引，非 btree 语义 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| query-optimization | `query-optimization.md` | 主因子，index merge/谓词下推/子查询物化按形态决策 |
| indexing | `indexing.md` | 谓词形态决定能否匹配索引（等值/范围/前缀/函数索引/FULLTEXT） |
| data-integrity | `data-integrity.md` | CHECK 约束体即谓词（8.0.16+ 强制）；形态影响可下推 |

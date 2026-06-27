# JSON 域（JSON Data Type & Functions）

> 官方章节：Ch 13.5 The JSON Data Type + Ch 14.17 JSON Functions（doc §13.5/§14.17.2–14.17.5）。
> 本域聚焦 MySQL 原生 JSON 类型的“形态/路径/函数/生成列/索引”等价类与 SQLSTATE，而非逐函数语法。
> 与 PG jsonb 实现差异：MySQL JSON 为二进制内部格式（非 PG jsonb），无 `@>`/`?` 操作符族，统一用
> `JSON_*()` 函数与 `->`/`->>` 路径操作符；JSON 列不可直接建索引，须经生成列或函数索引或 multi-valued index。

> **风险评分**：变更率 2/5 × 缺陷密度 3/5 = 6/25（中低）

## 1. 特性语义

MySQL `JSON` 是 RFC 8259 原生类型，存储为内部二进制格式（允许按 key/数组下标直查，免文本解析）。
关键语义点：

- **自动校验**：写入 `JSON` 列或传入 `json_doc` 形参时，非法 JSON 报错 3140/3141/3146（SQLSTATE 22032）。
- **归一化**：解析时丢弃重复键（“last duplicate key wins”，RFC 7159），并排序对象键；`JSON_*()` 构造函数恒返回归一化值。
- **字符集**：JSON 字符串以 `utf8mb4` / `utf8mb4_bin` 处理，比较大小写敏感；`null`/`true`/`false` 字面量必须小写。
- **路径表达式**：`$` 为文档根；`.key`/`[N]`/`[M to N]`/`[*]`/`.*`/`prefix**suffix`/`last[-N]`。路径不存在 → `NULL`。
- **操作符**：`col->path` ≡ `JSON_EXTRACT(col,path)`；`col->>path` ≡ `JSON_UNQUOTE(JSON_EXTRACT(...))`。
- **部分更新**：仅 `JSON_SET()`/`JSON_REPLACE()`/`JSON_REMOVE()` 且输入列=目标列、替换不增元素、新值不大于旧值时，可 in-place 部分更新（`JSON_STORAGE_FREE()` 观测空闲）。
- **比较排序**：`=,<=>,<,<=,>,>=,<>,!=` 支持；`BETWEEN/IN()/GREATEST()/LEAST()` 不支持 JSON。比较先按 JSON 类型优先级（BLOB>BIT>OPAQUE>DATETIME>TIME>DATE>BOOLEAN>ARRAY>OBJECT>STRING>INTEGER,DOUBLE>NULL），同类再按类型规则。
- **索引**：JSON 列不可直接索引；三路径——①生成列（VIRTUAL/STORED）+ 普通索引（字符串结果需包 `JSON_UNQUOTE()`）；②函数索引 `INDEX ((JSON_VALUE(j,'$.k' RETURNING T)))` 或 `((CAST(j->'$.k' AS CHAR(n))))`；③InnoDB multi-valued index on JSON array（`CAST(... AS UNSIGNED ARRAY)`）。
- **聚合展开**：`JSON_TABLE()` 把 JSON 展为关系表（`FOR ORDINALITY`/`PATH`/`EXISTS PATH`/`NESTED PATH`，`ON EMPTY`/`ON ERROR`）。
- **存储上限**：JSON 文档大小受 `max_allowed_packet` 限制（内存中可更大，落盘时受限）；存储体积约等于 `LONGBLOB`，`JSON_STORAGE_SIZE()` 可查。
- **NDB 限制**：NDB Cluster 每表最多 3 个 JSON 列。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[data-type-category](../factors/data-type-category.md) · [input-validity](../factors/input-validity.md)
> **等价类归类**：非法 JSON 多落 22032（3140/3141/3146）；非法路径报 3143（22032）。

| 因子 | 取值域 | 来源 |
|------|--------|------|
| JSON 形态 | scalar / object / array / 嵌套深 / 空对象 `{}` / 空数组 `[]` / `null` | §13.5 Creating JSON Values |
| 路径表达式 | 简单 `$.a.b` / 数组 `[N]` / 范围 `[M to N]` / `last[-N]` / 通配 `[*]`/`.*`/`$**.b` | §13.5 JSON Path Syntax |
| 函数类别 | 构造（JSON_ARRAY/OBJECT）/ 提取（JSON_EXTRACT/JSON_UNQUOTE/JSON_VALUE/JSON_TABLE）/ 修改（SET/INSERT/REPLACE/REMOVE/MERGE）/ 查询（CONTAINS/CONTAINS_PATH/SEARCH/MEMBER OF/JSON_TYPE/JSON_VALID）/ 聚合/元信息（DEPTH/LENGTH/KEYS/STORAGE_SIZE/STORAGE_FREE） | §14.17.2–14.17.5 |
| 合并算法 | JSON_MERGE_PRESERVE（保重复键为数组）/ JSON_MERGE_PATCH（last-wins）/ autowrap | §13.5 Merging |
| 生成列 | VIRTUAL（读时计算）/ STORED（落盘）/ 无生成列 | §13.1.20, §13.5 |
| 索引 | 生成列+索引 / 函数索引（JSON_VALUE|CAST 表达式）/ multi-valued index / 无索引 | §13.5, §15.1.15, Multi-Valued Indexes |
| 比较上下文 | `=`/`<=>`/`<...>` / `BETWEEN`（不支持）/ `IN()`（不支持）/ ORDER BY / CAST 后比较 | §13.5 Comparison |
| 合法性 | 合法 JSON / 非法 JSON / 非法路径 / 大小写字面量违规（`Null`/`NULL`） | §13.5 |

## 3. 等价类与期望行为

### 3.1 形态与合法性

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| 形态 | EC1 标量 JSON | `CAST('1' AS JSON)` / `'true'::JSON` | 正常；`JSON_TYPE` 返回 INTEGER/DOUBLE/STRING/BOOLEAN/NULL |
| 形态 | EC2 对象 | `'{"a":1}'` | 正常；归一化、键排序 |
| 形态 | EC3 数组 | `'[1,2,3]'` | 正常 |
| 形态 | EC4 嵌套深 | `{"a":{"b":[1,{"c":2}]}}` | 正常；受内存/max_allowed_packet |
| 形态 | EC5 空容器 | `'{}'` / `'[]'` | 正常 |
| 合法性 | EC6 非法 JSON（写入列） | `'[1, 2,'` | 报错 3140 (22032) Invalid JSON text |
| 合法性 | EC7 非法 JSON（CAST） | `CAST('NULL' AS JSON)` | 报错 3141 (22032) |
| 合法性 | EC8 非法 JSON（函数实参） | `JSON_TYPE('hello')` | 报错 3146 (22032) Invalid data type for JSON |
| 字面量 | EC9 大小写字面量 | `JSON_VALID('Null')` → 0；`CAST('NULL' AS JSON)` → 3141 | 字面量必须小写，区别于 SQL `NULL` |
| 重复键 | EC10 对象重复键 | `'{"x":17,"x":"red"}'` | 归一化为 `{"x":"red"}`（last-wins） |

### 3.2 路径表达式

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 路径 | EC11 简单成员 | `$.name` | 提取标量；不存在→NULL |
| 路径 | EC12 数组下标 | `$[1]` / `$[1].a[1]` | 越界→NULL（不报错） |
| 路径 | EC13 范围 | `$[1 to 3]` / `$[last-3 to last-1]` | 返回子集数组 |
| 路径 | EC14 通配 `[*]`/`.*` | `$.*` / `$.c[*]` | 返回多值数组 |
| 路径 | EC15 递归 `**` | `$**.b` | 返回所有匹配路径值数组；不可结尾为 `**`，不可含 `***` |
| 路径 | EC16 非法路径 | `$.a..b` / `$**`（结尾） | 报错 3143 (22032) Invalid JSON path |
| 操作符 | EC17 `->` vs `->>` | `j->'$.k'`（带引号） / `j->>'$.k'`（去引号） | `->>` ≡ `JSON_UNQUOTE(JSON_EXTRACT())` |

### 3.3 函数类别

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 构造 | EC18 JSON_ARRAY/OBJECT | `JSON_ARRAY('a',1,NOW())` | 归一化输出；时间转字符串 |
| 修改 | EC19 JSON_SET/INSERT/REPLACE 语义差异 | SET=存在则替换+不存在则新增；INSERT=仅新增；REPLACE=仅替换 | 左到右逐对求值 |
| 修改 | EC20 JSON_REMOVE 多路径 | `JSON_REMOVE(@j,'$[2]','$[1].b[1]')` | 后续路径基于前序结果 |
| 合并 | EC21 PRESERVE vs PATCH | `JSON_MERGE_PATCH('1','2')`→`2`；PRESERVE→`[1,2]` | autowrap + last-wins vs 保重复 |
| 查询 | EC22 JSON_CONTAINS / MEMBER OF | `17 MEMBER OF '[23,17]'`→1 | 标量自动视作数组元素；multi-valued index 可加速 |
| 查询 | EC23 JSON_CONTAINS_PATH / JSON_SEARCH | `one`/`all` 模式 | SEARCH 返回路径或 NULL |
| 元信息 | EC24 JSON_TYPE/VALID/DEPTH/LENGTH/KEYS | `JSON_DEPTH('{}')`→1 | 标量 depth=1 |
| 元信息 | EC25 JSON_STORAGE_SIZE/JSON_STORAGE_FREE | 部分更新后 `JSON_STORAGE_FREE()`>0 | 反映 in-place 部分更新 |

### 3.4 生成列与索引

| 因子 | 等价类 | 代表值 / 场景 | 期望行为 |
|------|--------|--------------|---------|
| 生成列 | EC26 VIRTUAL | `g INT AS (j->'$.id') VIRTUAL` | 读时计算，不占存储；不可作 PK（仅 STORED 可） |
| 生成列 | EC27 STORED | `g INT AS (j->'$.id') STORED` | 落盘；可索引/可作 PK |
| 索引 | EC28 生成列+索引（字符串需 UNQUOTE） | `doc_name TEXT AS (JSON_UNQUOTE(JSON_EXTRACT(jdoc,'$.name'))) STORED` + INDEX | 不带 UNQUOTE 仅匹配带引号比较；带 UNQUOTE 两种比较均命中 |
| 索引 | EC29 函数索引（JSON_VALUE） | `INDEX i1 ((JSON_VALUE(j,'$.id' RETURNING UNSIGNED)))` | WHERE 同表达式可走索引 |
| 索引 | EC30 函数索引（CAST 表达式） | `INDEX ((CAST(j->'$.k' AS CHAR(10))))` | 表达式需严格匹配 |
| 索引 | EC31 multi-valued index | `INDEX ((CAST(j->'$.tags' AS UNSIGNED ARRAY)))` | 加速 `MEMBER OF`/`JSON_CONTAINS` |
| 索引 | EC32 无索引（全表+函数） | `WHERE j->>'$.k'='v'` | 全表扫描；行为正确但慢 |
| 部分更新 | EC33 部分更新触发条件 | `UPDATE t SET j=JSON_SET(j,'$.a',1)` 且新值≤旧值 | in-place；`JSON_STORAGE_FREE()>0` |
| 部分更新 | EC34 不可部分更新 | `UPDATE t SET j='{"a":1}'`（直接赋值）/ 新值更大 | 整文档重写 |

### 3.5 JSON_TABLE 展开

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 展开 | EC35 FOR ORDINALITY | `id FOR ORDINALITY` | 行号自增（UNSIGNED INT，从 1） |
| 展开 | EC36 PATH 提取+类型强转 | `c1 INT PATH '$.c1'` | 取值转列类型；类型错→ON ERROR |
| 展开 | EC37 EXISTS PATH | `c2 INT EXISTS PATH '$.x'` | 存在→1，否则→0 |
| 展开 | EC38 NESTED PATH | `NESTED PATH '$.b[*]' COLUMNS(...)` | 扁平化嵌套；父无匹配→NULL 补行 |
| 容错 | EC39 ON EMPTY / ON ERROR | `NULL/DEFAULT/ERROR` | 默认 NULL；ERROR 抛错 |
| 容错 | EC40 JSON null → SQL NULL | `'[{"c1":null}]'` 路径 `$.c1` | 返回 SQL NULL（非报错） |

## 4. 边界值

| 维度 | 边界 | 期望 |
|------|------|------|
| JSON 文档大小 | 受 `max_allowed_packet`（默认 4MB→可调） | 超限写入报错；内存内可更大 |
| 数组长度 | 越界下标 `$[N]` | 返回 NULL（不报错） |
| 路径深度 | 嵌套层级 | 无硬限，受内存/max_allowed_packet |
| 范围 `$[M to N]` | N≤M / M<0 | 报错（N 须大于 M，M≥0） |
| `**` 通配 | 结尾为 `**` / 含 `***` | 报错 3143 |
| 字面量大小写 | `null`/`true`/`false` | 必须小写；`Null`/`NULL` 非法 |
| NDB JSON 列数 | 每表 3 列 | 第 4 列报错 |

## 5. 组合覆盖建议

- **形态 × 路径 × 函数类别**：pairwise 选取（形态 × 路径类别 × 函数类别）。
  重点危险组合：嵌套深 × 通配 `**` × JSON_REMOVE（路径左到右求值顺序敏感）；数组 × 范围 `to` × JSON_TABLE NESTED。
- **生成列(VIRTUAL/STORED) × 索引类型 × 比较形式**：
  危险组合——STORED 生成列字符串结果未包 `JSON_UNQUOTE()` 时，函数索引对 `->>` 比较不命中（已知陷阱）；
  multi-valued index × `MEMBER OF` × 标量自动包装。
- **合法性 × 入口点**：非法 JSON 经列写入(3140)/CAST(3141)/函数实参(3146) 三入口，SQLSTATE 同为 22032 但 errno 不同。
- **部分更新 × binlog**：`binlog_row_value_options=PARTIAL_JSON` 时部分更新走紧凑格式；直接赋值不触发部分更新。
- **JSON_TABLE × ON EMPTY/ON ERROR × 类型强转**：对象/数组存入标量列触发 ON ERROR；截断发 warning 不论 ON ERROR。

## 6. 版本 delta

> 来源：MySQL 8.4 官方“Features Added/Changed/Removed”+ §13.5/§14.17。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| 8.0 | 引入原生 JSON 类型、`JSON_TABLE`（8.0.17 GA）、partial update、multi-valued index（8.0.17） | 形态/路径/JSON_TABLE 基线；部分更新触发条件 |
| 8.0.17 | `JSON_TABLE()`、multi-valued indexes、`->>` 操作符 | EC17/EC31/EC35–EC40 回归 |
| 8.4 | `JSON_VALUE(... RETURNING type)` 简化函数索引；`binlog_row_value_options=PARTIAL_JSON` 部分更新紧凑日志；EXPLAIN FORMAT=JSON v2 + INTO（可被 JSON 函数处理） | EC29 函数索引替代生成列；EC33 部分更新+binlog；JSON 函数消费 EXPLAIN 输出 |
| 8.4 | `last`/`to`/相对寻址路径已稳定 | EC13/EC15 路径范围与递归 |

## 7. 关联命令

- [references/data-types.md](../../references/data-types.md)（JSON 类型定义、CAST AS JSON）
- [references/functions-operators.md](../../references/functions-operators.md)（JSON 函数、`->`/`->>`、`MEMBER OF`）
- [references/ddl-dml.md](../../references/ddl-dml.md)（生成列 VIRTUAL/STORED、函数索引、multi-valued index、JSON_TABLE）

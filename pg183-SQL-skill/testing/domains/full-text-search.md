# 全文检索（Full Text Search）

> 官方章节：Ch 12 Full Text Search（PDF 第 12375 行起）。
> 命令见 `references/object-definition.md`（TEXT SEARCH CONFIGURATION/DICTIONARY/PARSER/TEMPLATE）。

> **风险评分**：变更率 3/5 × 缺陷密度 2/5 = 6/25（低）

## 1. 特性语义

FTS 流水线：文档 → **解析器（parser）**分词 → **字典（dictionary）**归约词元（lexeme）→
`tsvector`（lexeme + 位置 + 权重）；查询文本 → `tsquery`（lexeme + `&`/`|`/`!`/`<->`）；
匹配用 `@@` 操作符。

核心对象（PDF 5423 / 8448 / 8473）：
- `to_tsvector([config,] text)`：文档→tsvector，去停用词、词干化。
- `to_tsquery` / `plainto_tsquery` / `phraseto_tsquery` / `websearch_to_tsquery`：查询构造。
  - `phraseto_tsquery`：短语，`<->`（相邻）/ `<N>`（N 词距）。
  - `websearch_to_tsquery`：引号短语、`or`、`-`（NOT）。
- `setweight(vector, 'A'..'D')`：权重，影响 `ts_rank`。
- `ts_rank` / `ts_rank_cd`：相关度排序；`ts_headline`：高亮片段。
- 索引：**GIN**（首选，支持 `@@`）/ GiST（`tsvector` 签名）。

配置（configuration）= 解析器 + 若干字典映射。默认配置由 `default_text_search_config` 决定。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[access-method](../factors/access-method.md)（GIN/GiST） · [locale-encoding](../factors/locale-encoding.md)（PG18 collation provider 变更）
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（GiST recheck 归 B）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| 文档形态 | 纯文本 / 含标点 / 多语言 / HTML | Ch 12.4 |
| 配置 | default / 指定 regconfig / 自定义 | Ch 12.3 |
| 解析器 | default / 自定义 | Ch 12.5 |
| 字典 | simple/synonym/thesaurus/ispell/snowball | Ch 12.6 |
| 停用词 | 有 / 无 | Ch 12.6.1 |
| 权重 | A/B/C/D | setweight |
| 查询构造 | to_tsquery / plainto / phraseto / websearch | Ch 9.13 |
| 算子 | `&` / `|` / `!` / `<->` / `<N>` | tsquery |
| 索引 | GIN / GiST / 无 | Ch 12.2.2 |
| 排序 | ts_rank / ts_rank_cd / 无 | Ch 9.13 |

## 3. 等价类与期望行为

### 3.1 tsvector 构造

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 词干化 | EC1 英文复数 | `'cats'::tsvector` → 'cat' | snowball 归约 |
| 停用词 | EC2 去停用词 | 'the fat rats' → 'fat' 'rat' | 'the' 被去 |
| 标点 | EC3 标点忽略 | 'a,b' | 两 lexeme |
| 空文档 | EC4 空串 | `to_tsvector('')` | 空 tsvector |
| 权重 | EC5 setweight A | `setweight(v,'A')` | 全 lexeme 加 A |

### 3.2 tsquery 构造与匹配

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 布尔 | EC1 AND/OR/NOT | `'cat & rat'` | 同时含两词 |
| 短语 | EC2 相邻 | `phraseto_tsquery('fat rat')` → 'fat' <-> 'rat' | 相邻才匹配 |
| 词距 | EC3 N 词距 | `'cat' <2> 'rat'` | 间隔≤2 |
| websearch | EC4 引号/or/- | `'"fat rat" or cat -dog'` | 短语或 cat 排除 dog |
| 匹配 | EC5 `@@` | `to_tsvector('fat cats') @@ 'cat'::tsquery` | true |
| 不匹配 | EC6 无词元 | `@@` 无交集 | false |

### 3.3 索引等价类

| 因子 | 等类 | 代表 | 期望 |
|------|------|------|------|
| GIN | EC1 GIN tsvector | `CREATE INDEX USING gin(to_tsvector(...))` | `@@` 走索引 |
| GiST | EC2 GiST 签名 | `USING gist(to_tsvector(...))` | 有损，需 recheck |
| 无索引 | EC3 顺序扫描 | — | 全表 to_tsvector |
| fastupdate | EC4 GIN pending | 大量插入 | 队列达阈值清理 |

### 3.4 配置/词典/解析器行为 EC

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| 词典差异 | EC1 默认 vs snowball vs ispell | 同一文档 `to_tsvector('english', doc)` vs `to_tsvector(自定义 snowball, doc)` | 不同 config 产生不同 lexeme（词干化策略不同） |
| 停用词 | EC2 短语间距变化 | `'the fat rats'` 去 'the' → 'fat' 'rat'；`phraseto_tsquery('the fat')` | 停用词被去后短语间距收缩/查询形态变化 |
| 多语言 config | EC3 english vs simple vs 自定义 | `to_tsvector('simple', 'running')` 不词干化 vs `to_tsvector('english', 'running')` → 'run' | simple 仅小写不去词干；english snowball 归约 |
| 自定义解析器 | EC4 分词边界 | 自定义 parser 对 'foo-bar' 拆分 vs default 整体 | 边界差异致 lexeme 集合不同 |
| 词典配置错 | EC5 synonym/thesaurus 配置错 | synonym 文件路径错/格式非法 CREATE TEXT SEARCH DICTIONARY | 查询/构造报错或静默失败 |

### 3.5 GIN vs GiST recheck EC

| 因子 | 等价类 | 代表 | 期望 |
|------|--------|------|------|
| GIN 精确 | EC1 无 recheck | `WHERE v @@ q` 走 GIN | 直接命中，无假阳性 |
| GiST 有损 | EC2 需 recheck | GiST 签名命中但实际不匹配 | 索引返回假阳性，recheck 过滤后 `@@` 为 false |
| GIN fastupdate | EC3 pending list | 大量插入后 pending list 未清理 | 查询须合并 pending 结果；`gin_pending_list_limit` 达阈值清理 |
| 索引缺失 | EC4 顺序扫描 | 无索引 `WHERE to_tsvector(col) @@ q` | 全表 to_tsvector，顺序扫描 |

## 4. 边界值

- tsvector lexeme 数：受 `tsvector` 大小（变长，可 TOAST）。
- `ts_rank` 权重 4 级（A=4,B=2,C=1,D=1/8）。
- GIN fastupdate 队列：`gin_pending_list_limit`。
- 多语言配置切换。

## 5. 组合覆盖建议

- **配置 × 解析器 × 字典 × 停用词**：核心矩阵。必测：
  - 不同配置下同一文档 lexeme 不同（回归点）。
  - 停用词导致短语查询失败（间距变化）。
- **查询构造器 × 算子 × 匹配**：`<->` vs `<N>` vs websearch 等价性。
- **GIN vs GiST × `@@` × recheck**：GiST 有损 recheck 是正确性回归点。
- **PG18 行为变更**：FTS 用集群默认 collation provider（非固定 libc），升级需 reindex（见 version-delta）。

## 6. 版本 delta

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| PG 18 | FTS 改用**集群默认 collation provider**（非固定 libc）读取配置/字典文件（pg_trgm 同受影响） | 升级后 FTS/pg_trgm 词干化、trigram 匹配行为可能变化；**须 REINDEX 所有 FTS（GIN/GiST on tsvector）与 pg_trgm 索引**，除非集群为 libc + 单字节编码可豁免。来源：Appendix E.4。回归重点：升级前后同一文档/查询的 lexeme 集合与 `@@` 匹配结果一致性。 |

**关联**：
- 变更明细见 `version-delta/pg18-changelog.md`。
- collation provider × 编码矩阵见 `factors/locale-encoding.md` EC5。

## 7. 关联命令

- `references/object-definition.md`（CREATE TEXT SEARCH CONFIGURATION/DICTIONARY/PARSER/TEMPLATE）
- `references/index-definition.md`（GIN/GiST on tsvector）
- `references/select-syntax.md`（`@@`、`to_tsvector` in WHERE）

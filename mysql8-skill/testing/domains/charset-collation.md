# 字符集与排序规则（Character Sets & Collations）

> 官方章节：Ch 12 Character Sets, Collations, Unicode（PDF 第 90605 行起；§12.3 起各级别设置，§12.4 连接 charset，§12.8 collation 问题）。
> 本域聚焦"charset × collation × 级别 → 比较/排序/去重行为/SQLSTATE"，而非语法。
> MySQL 字符集/排序是强特有维度：collation 直接决定 `=`/`ORDER BY`/`GROUP BY`/`DISTINCT`/`JOIN` 语义，是 MySQL 高频 bug 源。

> **风险评分**：变更率 3/5 × 缺陷密度 4/5 = 12/25（中高）

## 1. 特性语义

MySQL 字符集（charset）与排序规则（collation）是两个正交但绑定的维度：

- **charset**：决定字节如何编码为字符。常用：`utf8mb4`（4 字节 UTF-8，8.0+ 默认）、`utf8mb3`/`utf8`（3 字节 UTF-8，**弃用**，不支持 emoji 等 4 字节字符）、`latin1`（cp1252 西欧）、`ascii`、`binary`（原始字节）、`ucs2`/`utf16`/`utf32`/`utf16le`。
- **collation**：决定字符如何比较/排序。命名约定（§12.3.1）：`<charset>_<uca?>_<ai|as><ci|cs|ks>[_<locale>]` 或 `<charset>_<lang>_<ci|cs>` 或 `<charset>_bin`。
  - 后缀语义（Table 12.1）：`_ai` 重音不敏感、`_as` 重音敏感、`_ci` 大小写不敏感、`_cs` 大小写敏感、`_ks` 假名敏感、`_bin` 二进制。
  - 隐式规则：不含 `_ai`/`_as` 时，`_ci` 隐含 `_ai`，`_cs` 隐含 `_as`。
  - UCA 版本：`utf8mb4_0900_*` 基于 UCA 9.0.0；`utf8mb4_unicode_520_ci` 基于 UCA 5.2.0；`utf8mb4_unicode_ci`（无版本号）基于 UCA 4.0.0。
- **默认值**（MySQL 8.0+）：server charset = `utf8mb4`，server collation = `utf8mb4_0900_ai_ci`。`latin1` 默认 collation 为 `latin1_swedish_ci`。`binary` charset 仅有一个同名 collation `binary`，无后缀。

**级别层次**（§12.3.2–12.3.6）：server → database → table → column → literal，逐级覆盖默认。
- 列级规则：同时指定 `CHARACTER SET`+`COLLATE` 用指定值；只指定 charset 用其默认 collation；只指定 COLLATE 用该 collation 所属 charset；都不指定用表级默认。
- 字面量可用 introducer 指定 charset/collation：`_utf8mb4'abc'`、`'abc' COLLATE utf8mb4_0900_as_cs`。

**collation 影响的操作**：`=`（相等比较）、`ORDER BY`、`GROUP BY`、`DISTINCT`、`JOIN ... ON`/`USING`、`UNION`（去重）、聚合（`MIN`/`MAX`）、`LIKE`（依赖 collation 的大小写敏感性）、唯一键（重复判定）。`_ci` collation 下 `'A'='a'` 为真，唯一键上插入 `'a'` 后再插 `'A'` 触发 1062 重复键。

**repertoire（字符集曲目）机制**（§12.2.1）：字符串实际内容可能窄于其 charset（如 `_utf8mb4'abc'` 实为 ASCII repertoire）。subset→superset 转换（ascii→latin1）允许，否则跨 charset 比较报 1267。

## 2. 测试因子

> **共用因子**（见 `factors/`）：[locale-encoding](../factors/locale-encoding.md)
> **等价类归类**：见 [sqlstate-expectation](../equivalence-classes/sqlstate-expectation.md)（charset 不兼容报错 1267/1115；4 字节溢出 1366）

| 因子 | 取值域 | 来源 |
|------|--------|------|
| charset | utf8mb4 / utf8mb3(=utf8,弃用) / latin1 / ascii / binary / ucs2 / utf16 / utf32 | §12.9, §12.10 |
| collation 后缀 | _ai / _as / _ci / _cs / _ks / _bin | §12.3.1 Table 12.1 |
| UCA 版本 | 0900 / unicode_520 / unicode(4.0.0) / mysql500 | §12.3.1 |
| 语言特定 collation | _tr_ / _hu_ / _polish_ / _japanese_ / _german2_ / ... | §12.3.1 |
| 设置级别 | server / database / table / column / literal(introducer) | §12.3.2–12.3.6, §12.3.8 |
| 连接 charset | character_set_client / character_set_connection / character_set_results / collation_connection | §12.4 |
| PAD 属性 | NO PAD / PAD SPACE | §12.10（utf8mb4_0900_* 为 NO PAD） |
| repertoire | ASCII / UNICODE（依字符串实际内容） | §12.2.1 |
| 操作上下文 | = / ORDER BY / GROUP BY / DISTINCT / JOIN ON / UNION / LIKE / 唯一键 | §12.8.6 |
| 字符内容 | ASCII / 重音字符(é,ü) / 大小写对(A,a) / 4 字节字符(emoji 𝒜) / 多字节 CJK | §12.9 |

## 3. 等价类与期望行为

### 3.1 默认与大小写/重音敏感性

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| collation | EC1 utf8mb4 默认(_0900_ai_ci) | `'A' = 'a'` | 真（大小写+重音均不敏感）|
| collation | EC2 _ci 大小写不敏感 | `'A' = 'a'` COLLATE utf8mb4_0900_as_ci | 真（_as 重音敏感但 _ci 仍大小写不敏感）|
| collation | EC3 _cs 大小写敏感 | `'A' = 'a'` COLLATE utf8mb4_0900_as_cs | 假 |
| collation | EC4 _ai 重音不敏感 | `'é' = 'e'` COLLATE utf8mb4_0900_ai_ci | 真 |
| collation | EC5 _as 重音敏感 | `'é' = 'e'` COLLATE utf8mb4_0900_as_cs | 假 |
| collation | EC6 _bin 二进制比较 | `'A' = 'a'` COLLATE utf8mb4_0900_bin | 假（按字符码值）|
| collation | EC7 binary charset | `BINARY 'A' = BINARY 'a'` | 假（按字节值，与 _bin 不同）|

### 3.2 charset 不兼容与转换

| 因子 | 等价类 | 代表值 | 期望行为 / SQLSTATE |
|------|--------|--------|---------------------|
| 跨 charset | EC8 不兼容混合（无 repertoire 收窄） | `CONCAT(latin1_col, ascii_col)` 全 ASCII 内容 | 正常（ascii→latin1 subset→superset）|
| 跨 charset | EC9 不兼容混合（超 subset） | latin1 列与 ascii 列含非 ASCII 比较 | 报错 1267（Illegal mix of collations）|
| charset | EC10 utf8mb3 不支持 4 字节 | `INSERT` emoji 到 utf8mb3 列 | 报错 1366（Incorrect string value）|
| charset | EC11 utf8mb4 支持 4 字节 | emoji 到 utf8mb4 列 | 正常 |
| charset | EC12 不存在的 charset | `CHARACTER SET foo` | 报错 1115（Unknown character set）|
| charset | EC13 不存在的 collation | `COLLATE foo_bar_ci` | 报错 1273（Unknown collation）|

### 3.3 collation 对操作语义的影响

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| ORDER BY | EC14 _ci 排序 | `'b','A','a','B'` ORDER BY | A,a,b,B（大小写交错）|
| ORDER BY | EC15 _cs/_bin 排序 | 同上 COLLATE _as_cs | A,B,a,b（大写优先）|
| GROUP BY | EC16 _ci 分组 | `'A'`,`'a'` 同组 | 1 组 |
| GROUP BY | EC17 _cs 分组 | `'A'`,`'a'` 不同组 | 2 组 |
| DISTINCT | EC18 _ci 去重 | DISTINCT 'A','a' | 1 行 |
| DISTINCT | EC19 _bin 去重 | DISTINCT 'A','a' | 2 行 |
| 唯一键 | EC20 _ci 唯一键重复 | INSERT 'A' 后 INSERT 'a' | 报错 1062（Duplicate entry）|
| 唯一键 | EC21 _bin 唯一键不重复 | 同上 | 正常 |
| JOIN | EC22 跨 collation JOIN | JOIN ON utf8mb4_0900_ai_ci = utf8mb4_0900_as_cs 列 | 报错 1267（Illegal mix）|
| LIKE | EC23 _ci 下大小写 | `'a' LIKE 'A'` | 真 |
| LIKE | EC24 PAD SPACE collation | trailing space 比较 | PAD SPACE 忽略尾空格；NO PAD 不忽略 |

### 3.4 连接 charset（client↔server）

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 连接 | EC25 SET NAMES 转换 | `SET NAMES latin1` 后插 utf8mb4 内容 | client→connection 按 latin1 解释字节 |
| 连接 | EC26 character_set_results | 结果集返回编码 | 按 results charset 编码字节流 |
| 连接 | EC27 不允许的 client charset | `SET character_set_client=ucs2` | 报错（Impermissible Client Character Sets，§12.4）|
| 连接 | EC28 连接 charset 不可表示字符 | server 数据含 emoji，results=latin1 | 替换为 `?` 或报错 |
| 连接 | EC29 collation_connection 影响 | 字面量比较用 collation_connection | `_utf8mb4'a' = _utf8mb4'A'` 依 collation_connection |

### 3.5 级别覆盖与列级冲突

| 因子 | 等价类 | 代表值 | 期望行为 |
|------|--------|--------|---------|
| 级别 | EC30 表级 collation 覆盖 db | `CREATE TABLE ... COLLATE latin1_bin` | 表用 latin1_bin |
| 级别 | EC31 列级覆盖表级 | 列 `CHARACTER SET utf8mb4` 覆盖 latin1 表 | 列用 utf8mb4 + 默认 collation |
| 级别 | EC32 只指定列 COLLATE | `COLLATE utf8mb4_polish_ci` | charset 取 collation 所属 = utf8mb4 |
| 级别 | EC33 introducer 字面量 | `_latin1'Müller'` | 字面量为 latin1，coercibility=COERCIBLE |
| 级别 | EC34 CONVERT TO 转换 | `ALTER TABLE t CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_as_ci` | 全列转换（§12.7）|

## 4. 边界值

| 维度 | 边界 | 期望 |
|------|------|------|
| charset 名长度 | 最长 charset 名（如 `utf16le`/`utf8mb4`）| 正常 |
| collation 名长度 | 含 locale+uca 最长（如 `utf8mb4_japanese_0900_as_cs_ks`）| 正常 |
| utf8 vs utf8mb4 字节边界 | 3 字节字符（CJK）vs 4 字节字符（emoji 𝒜,U+1D4A0）| utf8mb3 接受 3 字节；4 字节报 1366 |
| utf8mb4 最大字符 | U+10FFFF | 正常 |
| latin1 字节范围 | 0x00–0xFF | 0x00–0x7F ASCII；0x80–0xFF 按 cp1252 |
| binary 字节范围 | 0x00–0xFF | 全部原样 |
| PAD SPACE vs NO PAD | 尾空格比较 | `_0900_*` NO PAD：`'a ' = 'a'` 假；`_swedish_ci` PAD SPACE：真 |
| collation ID | 1–1024+ | SHOW COLLATION 可见 |
| charset 所含字符数 | ascii=128 / latin1=256 / utf8mb4=全 Unicode | repertoire 边界 |

## 5. 组合覆盖建议

- **charset × collation × 级别**：pairwise 选取（charset 取值 × collation 后缀 × 设置级别）。重点覆盖 utf8mb4×_ci/_cs/_bin×column 级、latin1×_swedish_ci×table 级、binary×binary×column 级。
- **危险组合**：
  - `utf8mb3 × emoji` → 报错 1366（ Incorrect string value）。
  - `_ci × 唯一键` → `'A'`/`'a'` 被判重复（1062），业务若假设大小写敏感则数据丢失。
  - `连接 charset 转换 × 多字节字符` → results charset 不可表示时替换为 `?`（乱码静默）。
  - `跨 collation JOIN ON` → 1267 Illegal mix，需显式 `COLLATE` 强制统一。
  - `PAD SPACE × 尾空格` → `'a' = 'a '` 在不同 collation 下结果不同，影响唯一键/JOIN。
  - `_ai × 重音` → `'é'='e'` 为真，影响姓名去重/搜索。
- **操作 × collation 敏感性**：`=`/ORDER BY/GROUP BY/DISTINCT/LIKE/唯一键 在 _ci/_cs/_bin 下行为矩阵，是 MySQL 行为差异最密集处。
- **repertoire × subset→superset**：ascii→latin1 / utf8mb3→utf8mb4 子集转换允许；超集内容触发 1267。

## 6. 版本 delta

> 来源：MySQL 8.0 / 8.4 变更；§12.3.2 默认值、§12.9 utf8mb3 弃用。

| 版本 | 变更 | 测试重点 |
|------|------|---------|
| MySQL 8.0 | **默认 server charset/collation 改为 `utf8mb4` / `utf8mb4_0900_ai_ci`**（5.7 为 latin1/latin1_swedish_ci）| 升级后默认 collation 变更导致 ORDER BY/唯一键行为变化；回归 _ci 大小写敏感性 |
| MySQL 8.0 | **`utf8mb3` 别名化为 `utf8`**，`utf8` 指向 utf8mb3，标记弃用 | `utf8` 列插入 4 字节字符报 1366；迁移到 utf8mb4 的回归 |
| MySQL 8.0 | **UCA 9.0.0 collation**（`_0900_*` 系列）引入 | 与旧 `_unicode_ci`/`_general_ci` 排序结果差异；版本切换回归 |
| MySQL 8.0 | **`utf8mb4_0900_*` 为 NO PAD**（旧 collation 多为 PAD SPACE）| 尾空格比较行为变化；唯一键/`=` 受影响 |
| MySQL 8.0 | **`_cs` 后缀的真大小写敏感 collation** 真实可用（5.7 多数 _cs 为非真实）| `_cs` 下 `'A'='a'` 为假的回归 |
| MySQL 8.4 | **collation 默认与性能调整**；`utf8mb4` 相关 collation ID 稳定 | 默认 collation 回归；SHOW COLLATION 输出 |
| MySQL 8.4 | **`utf8`（utf8mb3）继续弃用，计划未来移除** | 仍在用的 `utf8` 列/连接迁移到 utf8mb4；4 字节字符兼容性 |

## 7. 关联命令

- `references/character-sets.md`（CHARACTER SET / COLLATE / SET NAMES / introducer，§12.3, §12.4）
- `references/ddl-dml.md`（CREATE DATABASE/TABLE 列级 `CHARACTER SET`/`COLLATE`，ALTER TABLE CONVERT TO，§12.3.3–12.3.5, §12.7）
- `references/language-structure.md`（字符串字面量 introducer `_charset'literal'`，§12.3.6, §12.3.8）
- `references/functions-operators.md`（CONCAT/UPPER/LOWER 受 collation 影响，§12.8.4 coercibility）

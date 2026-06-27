# 共用因子：文本编码/字符集（text-encoding）

> 跨域共用因子。被引用：`datatypes` · `charset-collation` · `storage-engine` · `json`。

## 定义

字符串值的字符集（charset）、字节长度与字符数差异、非法字节序列、行格式 off-page 阈值与上限。
决定字符串存储形态、off-page 溢出、字符集与 collation 的交互、字符串比较/排序语义。
**与 PG 差异**：MySQL charset 与 collation 显式绑定（`utf8mb4_0900_ai_ci` 等），
collation 直接决定 `=`/`ORDER BY`/`DISTINCT` 语义；`CHAR(N)`/`VARCHAR(N)` 的 N 是**字符数**而非字节数。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 服务端 charset | `utf8mb4`（默认，4 字节）/ `utf8mb3`（`utf8` 别名，3 字节，弃用）/ `latin1` / `binary` / `utf16` / `utf32` | Ch 12 |
| 长度-空 | `''`（0 字节） | Ch 13.3 |
| `CHAR(N)` | N 为**字符数**；字节 = N × `mbmaxlen`（`utf8mb4` 即 4N） | Ch 13.3 |
| `VARCHAR(N)` | N 为字符数；行内总长 ≤ 65535 字节（行共享） | Ch 13.3 |
| `BLOB`/`TEXT` | `TINYTEXT`/`TEXT`/`MEDIUMTEXT`/`LONGTEXT`（≤ 4 GB） | Ch 13.3 |
| 字符 vs 字节 | `CHAR_LENGTH()`（字符数）/ `LENGTH()`（字节数） | Ch 14 |
| 行格式 off-page | DYNAMIC/COMPRESSED 行格式：长 `VARCHAR`/`BLOB` 溢出 off-page 页 | Ch 17（Row Format） |
| 非法字节 | 非法字节序列（如 `utf8mb4` 截断的多字节首字节） | Ch 12、A.11.8 |
| charset 不兼容 | `latin1` 列存 4 字节 emoji / `utf8mb3` 列存 4 字节字符 | Ch 12 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空串 | `''` | 长度 0，与 `NULL` 区分 |
| EC2 单字节 | `'abc'`（latin1/ascii） | `CHAR_LENGTH` = `LENGTH` |
| EC3 多字节 | 中文/emoji（utf8mb4） | `CHAR_LENGTH` ≠ `LENGTH`（emoji 1 字符 4 字节） |
| EC4 `CHAR(N)` 边界 | N 字符 vs N×`mbmaxlen` 字节 | 定长补空格；`utf8mb4` 下 CHAR(10) 占 40 字节 |
| EC5 `VARCHAR` 行上限 | 行内总长超 65535 字节 | 报 `1118`（`42000` Row size too large） |
| EC6 非法字节序列 | `utf8mb4` 列存 `'\xF0\x9F'` 截断序列 | 报 `1366`（`HY000` Incorrect string value） |
| EC7 charset 不兼容 | `utf8mb3` 列存 4 字节 emoji | 报 `1366`（`HY000`）或乱码透传 |
| EC8 大字段 off-page | `LONGTEXT`/大 `BLOB` | DYNAMIC 行格式溢出 off-page 页（与 `data-volume` EC5 联动） |
| EC9 `utf8mb3` vs `utf8mb4` | `utf8`（=utf8mb3）无法存 4 字节字符 | 8.4 收敛：`utf8` 别名仍指 utf8mb3，建议显式 utf8mb4 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，字符串类型长度/编码等价类按此展开 |
| charset-collation | `charset-collation.md` | charset × collation 决定比较/排序/去重/JOIN 语义；`utf8mb4_bin` vs `utf8mb4_0900_ai_ci` |
| storage-engine | `storage-engine.md` | 行格式（DYNAMIC/COMPRESSED）决定长字段 off-page 溢出 |
| json | `json.md` | JSON 文本始终 `utf8mb4`/`utf8mb4_bin`；非法字节破坏 JSON 解析 |

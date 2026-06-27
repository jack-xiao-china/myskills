# 共用因子：文本编码/字符集（text-encoding）

> 跨域共用因子。被引用：`datatypes` · `storage-engine` · `oracle-compat` · `type-conversion`。
> 适配自 pg183 `text-encoding.md`，叠加 GaussDB Oracle 兼容 `VARCHAR2`/`NVARCHAR2`/`CLOB` 与空串=NULL 语义。

## 定义

字符串值的编码、字节长度、字符数与字节数的差异、非法字节序列，TOAST 阈值与上限，
以及 GaussDB-A 下的 Oracle 兼容字符类型（`VARCHAR2`/`NVARCHAR2`/`CLOB`）与 A 模式空串转 NULL 行为。
决定字符串存储形态、TOAST 压缩触发、大对象存储上限、字符集与 locale/兼容模式的交互。
（字节级：关注值本身的字节序列合法性。与会话级 locale-encoding / oracle-compat 互补——
后者关注 GUC/兼容模式对空串、字符计数语义的影响。）

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 服务端编码 | UTF8 / SQL_ASCII / EUC_JP / EUC_CN / LATIN1 等 | §7.3.4 字符类型 |
| 长度-空 | `''`（0 字节） | §7.3.4 |
| 长度-TOAST 阈值 | ~2KB 触发压缩/外存 | §7.3.4 / 物理存储 |
| 长度-上限 | 1GB（text 上限） | §7.3.4 |
| 字符 vs 字节 | char_length（字符数）/ octet_length（字节数） | §7.3.4 |
| 非法字节 | 非法 UTF8 序列 | §7.3.4 |
| VARCHAR2(n) | VARCHAR 别名；n∈[1,10485760]（~10MB），无参至 ~1GB | §7.3.4 |
| NVARCHAR2(n) | SQL_ASCII 下 n=字节数；非 SQL_ASCII 下 n=字符数；上限同 VARCHAR2 | §7.3.4 |
| CLOB 上限（Astore） | < 32TB-1（受元组与元数据开销约束） | §7.3.4 |
| CLOB 上限（Ustore） | < 1GB-1 | §7.3.4 |
| CLOB 超 1GB | 仅经 `dbe_lob` PL 逻辑支持；系统列不支持 >1GB CLOB | §7.3.4 |
| A 模式空串 | A 兼容模式默认空串→NULL | §7.3.4、§CREATE DATABASE |
| support_zero_character | on 时 CHAR/VARCHAR/VARCHAR2/NVARCHAR2/TEXT/CLOB 可存空串 | GUC §14 |
| CHAR/VARCHAR 计数 | PG 模式按字符；A/B/C 模式按字节 | §CREATE DATABASE DBCOMPATIBILITY |
| EMPTY_CLOB() | 初始化空 CLOB；需 a_format_version=10c、a_format_dev_version=s1 | §函数 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空串 | `''` | 长度 0，与 NULL 区分（PG/默认模式） |
| EC2 单字节头 | `'abc'`(<127B) | varlena 单字节头，内联存储 |
| EC3 2KB TOAST 阈值 | text ~2KB | 触发压缩/外存 |
| EC4 1GB 上限 | text 接近 1GB | 超限报错 |
| EC5 非法 UTF8 | `'\xC0\x80'` | 报错 22P02（invalid byte sequence）/ 22021 |
| EC6 字符集不兼容 | SQL_ASCII 库存中文 | 字节透传，比较异常 |
| EC7 多字节字符 | 中文/emoji | char_length ≠ octet_length |
| EC8 A 模式空串=NULL | A 库 `INSERT t VALUES('')` | 空串被转 NULL（Oracle 兼容） |
| EC9 support_zero_character=on | A 库 + GUC on | 空串可正确存取，不再转 NULL |
| EC10 VARCHAR2 别名 | `c VARCHAR2(10)` | 等价 VARCHAR(10)，无独立语义 |
| EC11 NVARCHAR2 字符计数 | 非 SQL_ASCII 下 NVARCHAR2(3) 存 3 中文字符 | 按字符计，区别于 A 模式 CHAR 按字节 |
| EC12 CLOB 大对象(Astore) | CLOB 列 ~32TB 量级 | astore 上限 32TB-1 |
| EC13 CLOB 大对象(Ustore) | CLOB 列 ~1GB 量级 | ustore 上限 1GB-1，超 1GB 须 dbe_lob |
| EC14 EMPTY_CLOB() | `INSERT ... EMPTY_CLOB()` | 需 10c/s1，初始化空 CLOB |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，文本类型长度/编码/Oracle 别名等价类按此展开 |
| storage-engine | `storage-engine.md` | CLOB 上限随 Astore/Ustore 引擎不同（32TB vs 1GB） |
| oracle-compat | `oracle-compat.md` | A 模式空串=NULL、CHAR 按字节计数由兼容模式决定 |
| type-conversion | `type-conversion.md` | Oracle 兼容 CHAR/VARCHAR2/CLOB→NUMBER 近似转换链 |

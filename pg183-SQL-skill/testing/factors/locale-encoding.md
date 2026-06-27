# 共用因子：locale / 编码（locale-encoding）

> 跨域共用因子。被引用：`error-codes` · `datatypes` · `full-text-search`。
> **v2.7.9 核心**：中文 locale 下错误文本 mojibake，SQLSTATE 仍稳定——催生 locale 无关匹配。
（会话级：关注 GUC 设置（lc_messages/collation provider/DateStyle/TimeZone）对行为的影响。与字节级 text-encoding 互补——后者关注值本身的字节序列。）

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| lc_messages | en / zh_CN / C | Ch 22.1 |
| server 编码 | UTF8 / SQL_ASCII / EUC_CN / ... | Ch 22.3 |
| collation provider | libc / icu / builtin | Ch 22.2、PG18 变更 |
| 错误文本 | 本地化 / 英文 | lc_messages |
| SQLSTATE | **始终英文，不本地化** | App A、PDF 26704 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 en locale | lc_messages=en | 错误文本可英文子串匹配 |
| EC2 zh_CN locale | lc_messages=zh_CN | 错误文本 mojibake/中文，**文本匹配失效** |
| EC3 SQLSTATE 稳定 | 任意 locale | SQLSTATE 不变 → locale 无关匹配（v2.7.9 方案） |
| EC4 非法 UTF8 | `'\x80'` | 报错 22P02/22021（字节级字节序列合法性见 text-encoding.md） |
| EC5 collation provider 变更 | PG18 FTS 改用默认 provider | 升级需 reindex FTS/pg_trgm |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| error-codes | `error-codes.md` | 主因子，locale×SQLSTATE×文本是核心回归点 |
| datatypes | `datatypes.md` | 字符编码等价类（非法 UTF8、字符集不兼容） |
| full-text-search | `full-text-search.md` | PG18 collation provider 变更影响 FTS |

# 共用因子：locale / 编码（locale-encoding）

> 跨域共用因子。被引用：`error-codes` · `datatypes` · `oracle-compat`。
> 适配自 pg183；**v2.7.9 核心**：中文 locale 下错误文本 mojibake，SQLSTATE 仍稳定——催生 locale 无关匹配。
> GaussDB 错误文本多为 PG 派生（lc_messages 本地化），Oracle 兼容模式另叠加 NLS 参数。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| lc_messages | en / zh_CN / C | guide 事务/客户端章、继承 PG Ch 22.1 |
| server 编码 | UTF8 / SQL_ASCII / EUC_CN / GBK / ... | guide 字符集章、继承 PG Ch 22.3 |
| collation provider | libc / icu / builtin | 继承 PG Ch 22.2 |
| Oracle NLS 参数 | NLS_LANG / NLS_DATE_FORMAT / NLS_TIMESTAMP_FORMAT（A 模式） | `oracle-compat.md`、guide Oracle 兼容章 |
| 错误文本 | 本地化 / 英文 | lc_messages |
| SQLSTATE | **始终英文，不本地化** | 继承 PG App A |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 en locale | lc_messages=en | 错误文本可英文子串匹配 |
| EC2 zh_CN locale | lc_messages=zh_CN | 错误文本 mojibake/中文，**文本匹配失效** |
| EC3 SQLSTATE 稳定 | 任意 locale | SQLSTATE 不变 → locale 无关匹配（v2.7.9 方案） |
| EC4 非法 UTF8 | `'\x80'` | 报错 22P02/22021（字节级见 text-encoding.md） |
| EC5 Oracle NLS 影响 | A 模式 NLS_DATE_FORMAT | 日期/时间显示格式随 NLS 变；语义不变 |
| EC6 collation provider 变更 | libc↔icu | 排序顺序变化；索引可能需 reindex |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| error-codes | `cross-cutting/error-codes.md` | 主因子，locale×SQLSTATE×文本是核心回归点 |
| datatypes | `datatypes.md` | 字符编码等价类（非法 UTF8、字符集不兼容） |
| oracle-compat | `oracle-compat.md` | Oracle NLS 参数影响日期/时间显示格式 |

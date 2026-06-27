# 共用因子：文本编码/字符集（text-encoding）

> 跨域共用因子。被引用：`datatypes` · `physical-storage` · `full-text-search` · `locale-encoding`。

## 定义

字符串值的编码、字节长度、字符数与字节数的差异、非法字节序列，以及 TOAST 阈值与上限。
决定字符串存储形态、TOAST 压缩触发、全文检索分词、字符集与 locale 的交互。
（字节级：关注值本身的字节序列合法性，如多字节字符首字节、BOM、字符集兼容性。与会话级 locale-encoding 互补——后者关注 GUC 设置对行为的影响。）

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 服务端编码 | UTF8 / SQL_ASCII / EUC_JP / EUC_CN / LATIN1 等 | Ch 22.3、66.2 |
| 长度-空 | `''`（0 字节） | Ch 8.4 |
| 长度-单字节头 | varlena < 127B（单字节头） | Ch 66.2 |
| 长度-四字节头边界 | varlena ≥ 127B（四字节头） | Ch 66.2 |
| 长度-TOAST 阈值 | ~2KB 触发压缩/外存 | Ch 66.2 |
| 长度-上限 | 1GB（text 上限） | Ch 8.4 |
| 字符 vs 字节 | char_length（字符数）/ octet_length（字节数） | Ch 8.4 |
| 非法字节 | 非法 UTF8 序列 | Ch 22.3 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 空串 | `''` | 长度 0，与 NULL 区分 |
| EC2 单字节头 | `'abc'`(<127B) | varlena 单字节头，内联存储 |
| EC3 127B 边界 | text 恰 127B | 头格式由单字节切四字节 |
| EC4 2KB TOAST 阈值 | text ~2KB | 触发压缩/外存 |
| EC5 1GB 上限 | text 接近 1GB | 超限报错 |
| EC6 非法 UTF8 | `'\xC0\x80'` | 报错 22P02（invalid byte sequence）/ 22021（会话级 locale 设置影响见 locale-encoding.md） |
| EC7 字符集不兼容 | SQL_ASCII 库存中文 | 字节透传，比较异常 |
| EC8 多字节字符 | 中文/emoji | char_length ≠ octet_length |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，文本类型长度/编码等价类按此展开 |
| physical-storage | `physical-storage.md` | varlena 长度阈值决定 TOAST 压缩/外存 |
| full-text-search | `full-text-search.md` | 多字节字符影响分词与 tsvector token |
| locale-encoding | `locale-encoding.md` | 编码 × locale 决定排序/比较与字符集兼容性 |

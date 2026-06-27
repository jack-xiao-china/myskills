# 共用因子：数据类型类别（data-type-category）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `indexing` · `physical-storage` · `functions-operators`。

## 定义

值的数据类型所属类别，决定可 TOAST 性、可索引性、隐式转换路径、函数多态推导。
是类型行为、转换、存储、索引的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 大类 | numeric/int/浮点/char/text/bytea/timestamp/json/jsonb/uuid/array/range/枚举/几何/网络/位串/布尔 | Ch 8 |
| 长度形态 | 定长 / varlena（变长） | Ch 8、66.2 |
| TOASTable | 是（varlena）/ 否（定长） | Ch 66.2 |
| type category | boolean/numeric/string/bitstring/datetime/timespan/geometric/network/user-defined | Ch 10、Table 52.65 |
| preferred | 是 / 否（类别内） | Ch 10 |
| 多态伪类型 | anyelement/anyarray/.../anycompatible | Ch 36.2.5 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 定长 | int/date/bool | 不可 TOAST；STORAGE 只能 PLAIN |
| EC2 varlena 短值 | text<127B | 单字节头 |
| EC3 varlena TOAST 阈值 | text~2KB | 触发压缩/外存 |
| EC4 preferred 类型 | numeric(string 类别 preferred? 实际 numeric 类别) | 重载解析优先 |
| EC5 多态 | anyelement | 入参类型推导返回类型 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，类型行为等价类按此展开 |
| type-conversion | `type-conversion.md` | category+preferred 决定隐式 cast 路径与重载解析 |
| indexing | `indexing.md` | 定长/varlena 影响索引存储；类型决定可用访问方法 |
| physical-storage | `physical-storage.md` | varlena→可 TOAST；定长→PLAIN only |
| functions-operators | `functions-operators.md` | 多态伪类型决定函数类型推导 |

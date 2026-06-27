# 共用因子：数据类型类别（data-type-category）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `indexing` · `functions-operators` · `oracle-compat`。
> 适配自 pg183；GaussDB SQL 为 PG 派生，叠加 Oracle 兼容类型与列存/引擎维度。

## 定义

值的数据类型所属类别，决定可 TOAST 性、可索引性、隐式转换路径、函数多态推导、
列存可用性、Oracle 兼容语义边界。是类型行为、转换、存储、索引、兼容模式的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 大类 | numeric/int/浮点/char/text/bytea/timestamp/json/jsonb/uuid/array/range/枚举/几何/网络/位串/布尔 | guide 2026 §12.3、继承 PG Ch 8 |
| Oracle 兼容类型 | NUMBER(p,s)/VARCHAR2/NVARCHAR2/DATE/CLOB/BLOB（A 模式） | guide 2026 §12.3、行 4411/4685/4761 |
| 长度形态 | 定长 / varlena（变长） | 继承 PG Ch 8、66.2 |
| TOASTable | 是（varlena，Astore 继承 PG）/ 否（定长） | 继承 PG Ch 66.2；Ustore 差异见 `storage-engine.md` |
| 列存可用性 | 标量（数值/字符/日期/布尔/BYTEA）/ 不可（ARRAY/JSON/JSONB/复合/范围/几何/网络） | guide 列存节、`references/data-types.md` |
| type category | boolean/numeric/string/bitstring/datetime/timespan/geometric/network/user-defined | 继承 PG Ch 10、Table 52.65 |
| preferred | 是 / 否（类别内） | 继承 PG Ch 10 |
| 多态伪类型 | anyelement/anyarray/.../anycompatible | 继承 PG Ch 36.2.5 |
| 引擎相关 LOB 上限 | Astore BLOB/TEXT 32TB-1；Ustore 1GB-1 | `storage-engine.md` §3.5 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 定长 | int/date/bool | 不可 TOAST；STORAGE 只能 PLAIN |
| EC2 varlena 短值 | text<127B | 单字节头（Astore） |
| EC3 varlena TOAST 阈值 | text~2KB | 触发压缩/外存（Astore 继承 PG） |
| EC4 Oracle 兼容类型 | NUMBER/VARCHAR2/DATE | A 模式语义边界：空串=NULL、DATE 精度、`||` 拼接 |
| EC5 列存不可用类型 | ARRAY/JSON/JSONB/复合/范围 | 列存表建表报错；须用行存 |
| EC6 preferred 类型 | numeric | 重载解析优先 |
| EC7 多态 | anyelement | 入参类型推导返回类型 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，类型行为等价类按此展开（含 Oracle 类型/列存限制） |
| type-conversion | `type-conversion.md` | category+preferred 决定隐式 cast 路径与重载解析；Oracle 隐式转换链 |
| indexing | `indexing.md` | 定长/varlena 影响索引存储；类型决定可用访问方法；列存用 psort |
| functions-operators | `functions-operators.md` | 多态伪类型决定函数类型推导 |
| oracle-compat | `oracle-compat.md` | Oracle 兼容类型语义边界（空串/DATE/`||`） |

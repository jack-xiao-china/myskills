# 共用因子：输入合法性（input-validity）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `error-codes` · `data-integrity`。

## 定义

输入值相对声明约束、类型、语法的合法性，是最基础的测试维度。
是类型边界、cast 路径可达性、SQLSTATE 错误分类、约束违反触发的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 合法性 | valid / boundary / invalid / malformed | Ch 8、10、App A |
| 类型匹配 | 类型一致 / 可隐式 cast / 无 cast 路径 | Ch 10（CREATE CAST）、8 |
| 约束 | NOT NULL / UNIQUE / FOREIGN KEY / CHECK | Ch 11.2、11.3 |
| 数值边界 | 上下限 / 溢出 / 精度损失 | Ch 8.1（Numeric） |
| 文本边界 | 长度边界 / 空 / 非法 UTF-8 | Ch 8.3、24.3 |
| 语法 | 合法 / 语法错 / 编码损坏 | Ch 4、43（Lexing） |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 valid 正常 | 类型一致、约束满足、语法合法 | 正常执行路径 |
| EC2 boundary 边界 | 数值上下限 / 长度边界 / 空字符串 / NULL | 边界行为：精度、截断、空处理 |
| EC3 invalid 约束/类型违反 | 类型不匹配 / NOT NULL/UNIQUE/FK/CHECK 违反 | 报约束/类型错 |
| EC4 malformed | 非法 UTF-8 / 语法错 / 编码损坏 | 解析期或执行期报错 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，类型边界与零宽值行为按此展开 |
| type-conversion | `type-conversion.md` | invalid/malformed 触发无 cast 路径或编码错 |
| error-codes | `error-codes.md` | 合法性决定 SQLSTATE 分类（22/23 类等） |
| data-integrity | `data-integrity.md` | 约束违反触发 `23502 not_null_violation` / `23503 foreign_key_violation` / `23505 unique_violation` / `23514 check_violation` |

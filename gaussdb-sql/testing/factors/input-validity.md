# 共用因子：输入合法性（input-validity）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `error-codes` · `data-integrity`。
> 适配自 pg183；GaussDB SQL 为 PG 派生，合法性边界与 SQLSTATE 分类沿用 PG 骨架。

## 定义

输入值相对声明约束、类型、语法的合法性，是最基础的测试维度。
是类型边界、cast 路径可达性、SQLSTATE 错误分类、约束违反触发的共同输入维度。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 合法性 | valid / boundary / invalid / malformed | guide §12.3、继承 PG Ch 8/10/App A |
| 类型匹配 | 类型一致 / 可隐式 cast / 无 cast 路径 | 继承 PG Ch 10/8 |
| 约束 | NOT NULL / UNIQUE / FOREIGN KEY / CHECK | guide 约束章、继承 PG Ch 11.2/11.3 |
| 数值边界 | 上下限 / 溢出 / 精度损失；NUMBER p=1..38 | guide §12.3、继承 PG Ch 8.1 |
| 文本边界 | 长度边界 / 空 / 非法 UTF-8 | 继承 PG Ch 8.3/24.3 |
| Oracle 语义边界 | 空串=NULL（A 模式）/ DATE 精度 | `oracle-compat.md` |
| 语法 | 合法 / 语法错 / 编码损坏 | guide 查询章、继承 PG Ch 4/43 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 valid 正常 | 类型一致、约束满足、语法合法 | 正常执行路径 |
| EC2 boundary 边界 | 数值上下限 / 长度边界 / 空字符串 / NULL | 边界行为：精度、截断、空处理 |
| EC3 invalid 约束/类型违反 | 类型不匹配 / NOT NULL/UNIQUE/FK/CHECK 违反 | 报约束/类型错 |
| EC4 malformed | 非法 UTF-8 / 语法错 / 编码损坏 | 解析期或执行期报错 |
| EC5 Oracle 语义边界 | A 模式空串插 NOT NULL 列 | 报 23502（空串被视为 NULL） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，类型边界与零宽值行为按此展开 |
| type-conversion | `type-conversion.md` | invalid/malformed 触发无 cast 路径或编码错 |
| error-codes | `cross-cutting/error-codes.md` | 合法性决定 SQLSTATE 分类（22/23 类等） |
| data-integrity | `data-integrity.md` | 约束违反触发 `23502`/`23503`/`23505`/`23514` |

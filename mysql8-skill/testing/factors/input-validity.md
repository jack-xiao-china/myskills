# 共用因子：输入合法性（input-validity）

> 跨域共用因子。被引用：`datatypes` · `type-conversion` · `data-integrity` · `error-codes`。

## 定义

输入值相对声明约束、类型、语法的合法性，是最基础的测试维度。
是类型边界、隐式 cast 可达性、约束违反触发、双轨错误码（SQLSTATE + MySQL error number）分类的共同输入维度。
**MySQL 特性**：同一"非法值"的期望行为随 `sql_mode`（strict vs 非 strict）切换——
strict 报错、非 strict 截断/置零值并告警，等价类期望需按 `sql_mode` 双轨判定。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| 合法性 | valid / boundary / invalid / malformed | Ch 7、13、15 |
| `sql_mode` 严格性 | strict（`STRICT_ALL_TABLES`/`STRICT_TRANS_TABLES`）/ 非 strict | Ch 7（sql_mode） |
| 类型匹配 | 类型一致 / 可隐式 cast / 不可隐式 cast | Ch 14.2（Type Conversion） |
| 约束 | `NOT NULL` / `PRIMARY KEY`/`UNIQUE` / `FOREIGN KEY` / `CHECK`（8.0.16+） | Ch 15.1.4 |
| 数值边界 | 上下限 / 溢出 / 精度损失 | Ch 13.1（Numeric） |
| 文本边界 | 长度边界 / 空 / 非法字节序列 | Ch 13.3（String）、Ch 12 |
| 日期边界 | 非法日期 / 零值 / 越界 | Ch 13.2（Date and Time）、Ch 7（`NO_ZERO_DATE`） |
| 语法 | 合法 / 语法错 / 编码损坏 | Ch 11、15 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 valid 正常 | 类型一致、约束满足、语法合法 | 正常执行路径 |
| EC2 boundary 边界 | 数值上下限 / 长度边界 / 空字符串 / NULL | 边界行为：精度、截断、空处理 |
| EC3 invalid（strict）约束/类型违反 | 类型不匹配 / NOT NULL / UNIQUE / FK / CHECK / 数值越界 | strict 报错：`1366`（`HY000`）/`1264`（`22003`）/`1048`（`23000`）/`1062`（`23000`）/`1452`（`23000`）/`3819`（`23000`） |
| EC4 invalid（非 strict）→ 截断/零值+告警 | 非法 DATE→`'0000-00-00'`；数值越界→截断；串过长→截断 | 非 strict 不报错，截断/置零值并告警 `1292`/`1264`/`1265`（期望随 `sql_mode` 切换） |
| EC5 malformed | 非法字节序列 / 语法错 / 编码损坏 | 解析期或执行期报错：`1064`（`42000` 语法）/`1366`（`HY000` incorrect string value） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| datatypes | `datatypes.md` | 主因子，类型边界与零值行为按此展开；`sql_mode` 决定 error vs warning |
| type-conversion | `type-conversion.md` | invalid/malformed 触发不可隐式 cast 或编码转换错（`1366`） |
| data-integrity | `data-integrity.md` | 约束违反触发 `1048`/`1062`/`1452`/`3819`（均 `23000`）；CHECK 8.0.16+ |
| error-codes | `error-codes.md` | 合法性 × `sql_mode` 决定双轨错误码分类（B 关注点：`23000`/1062、`22001`/1406） |

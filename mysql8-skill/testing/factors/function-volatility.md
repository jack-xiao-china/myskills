# 共用因子：函数稳定性（function-volatility）

> 跨域共用因子。被引用：`functions-operators` · `indexing` · `query-optimization`。

## 定义

函数/表达式的确定性分类（DETERMINISTIC / NOT DETERMINISTIC），决定存储函数能否在 binlog 启用时创建、
functional key index 表达式是否可索引、是否可常量折叠/单次求值、是否每行求值。是优化器与 binlog 决策的核心输入。

## 取值域（带源）

| 取值 | 语义 | 来源 |
|------|------|------|
| DETERMINISTIC | 同输入恒同结果、无副作用；可计划期/单次求值 | Ch 27.1（Stored Programs） |
| NOT DETERMINISTIC | 默认；每次可能不同（RAND()/UUID()） | Ch 27.1 |
| log_bin_trust_function_creators | =1 放宽 binlog 对 DETERMINISTIC 的强制检查 | Ch 7.4（Binary Log） |
| functional index 表达式 | 须确定性（实现为隐藏虚拟生成列）；RAND()/UUID() 不可索引 | Ch 10.3（Index）、§79016 |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 DETERMINISTIC + binlog | `CREATE FUNCTION f(i INT) RETURNS INT DETERMINISTIC ...` | 接受 |
| EC2 NOT DETERMINISTIC + binlog STATEMENT | 函数声明缺 DETERMINISTIC/NO SQL/READS SQL DATA | 报错 1418 (HY000) |
| EC3 log_bin_trust_function_creators=1 | 同 EC2 但放宽 | 跳过检查（不安全） |
| EC4 确定性表达式 functional index | `INDEX((LOWER(c)))` | 可建索引、可走索引 |
| EC5 非确定性表达式 functional index | `INDEX((RAND()))`/`UUID()` 表达式 | 不可索引优化；每行求值 |
| EC6 DETERMINISTIC 误标 | 实含 UUID() 却标 DETERMINISTIC | **复制数据不一致（高危）**——MySQL 不校验真实性 |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| functions-operators | （规划） | 主因子，定义函数确定性等价类 |
| indexing | `indexing.md` | functional key index 须确定性表达式（Ch 10.3） |
| query-optimization | `query-optimization.md` | 确定性→常量折叠/单次求值；非确定性→每行求值（§79019） |

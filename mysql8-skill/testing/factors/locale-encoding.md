# 共用因子：连接字符集 / 客户端编码（locale-encoding）

> 跨域共用因子。被引用：`charset-collation` · `datatypes` · `error-codes`。
> MySQL 无 PG 式 locale（无 lc_messages 影响行为语义；仅有错误消息本地化目录 lc_messages_dir）。
> 本因子聚焦**连接字符集/客户端编码**三件套（client/connection/results）与 SET NAMES。
> 字节级 collation 比较见 `charset-collation` 因子。

## 取值域（带源）

| 维度 | 取值 | 来源 |
|------|------|------|
| character_set_client | 客户端发送语句所用字符集 | Ch 7.1（系统变量） |
| character_set_connection | 解释器字符集；字符串字面量转换到此 | Ch 7.1 |
| collation_connection | 连接默认排序规则 | Ch 7.1 |
| character_set_results | 服务器返回结果所用字符集 | Ch 7.1 |
| SET NAMES | 同时设置 client/connection/results（不改 collation_connection 默认） | Ch 15.7.4（SET） |
| character_set_database | 默认库字符集 | Ch 7.1 |
| 错误消息本地化 | lc_messages_dir / lc_time_names；错误号稳定不变 | Ch 7.x |

## 等价类

| 等价类 | 代表 | 关键行为 |
|--------|------|---------|
| EC1 三件套对齐 | `SET NAMES utf8mb4` | 无 mojibake；字面量按 utf8mb4 解释 |
| EC2 client≠connection | client latin1、connection utf8mb4 | 插入时隐式转换；字节非法→报错 1366 (HY000) Incorrect string value |
| EC3 非法 UTF8 字节 | `0x80` 插 utf8mb4 列 | 报错 1366 (§244260) |
| EC4 results≠客户端期望 | results utf8mb4 但客户端按 latin1 解码 | 显示乱码（非服务器错误） |
| EC5 错误号稳定 | 任意 lc_messages_dir | MySQL 错误号/locale 无关 → locale 无关匹配 |
| EC6 SET NAMES 不改 collation | `SET NAMES utf8mb4` | collation_connection 取 utf8mb4 默认（≠指定 0900_ai_ci 等） |

## 跨域表现

| 域 | 文件 | 该因子在当地的角色 |
|----|------|------------------|
| charset-collation | `charset-collation.md` | 字节级 collation 比较、索引 collation、_utf8mb4 引导符 |
| datatypes | `datatypes.md` | 字符串列 charset；JSON 必须 utf8mb4；TEXT/BLOB 无 charset |
| error-codes | （规划） | 错误号 locale 无关；错误文本可能本地化（lc_messages_dir） |

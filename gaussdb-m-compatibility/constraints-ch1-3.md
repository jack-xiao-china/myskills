# 交付B（第1~3章）：系统/创建与接入开发 关键约束与使用场景（引用式摘要）

> 说明：该文件覆盖第 1~3 章（系统概述、创建库与用户、应用开发教程）。这些内容更偏“系统能力/接入规范/驱动接口”，并非纯 SQL 语法树，但属于整本 PDF 的兼容性范围。
>
> 说明：以下结论以“最小可用约束点”为主（偏接入/运维/开发规范），不替代第 4 章 SQL 语法参考。

## 第 1 章：系统概述（能力边界）

- **典型使用场景**：理解请求处理链路、识别“为何语法/行为与预期不一致”的系统层原因。
- **典型约束点**：
  - M-Compatibility 数据库当前暂不支持部分 GaussDB 特性（能力边界）。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》1.2 M-Compatibility 数据库不支持的 GaussDB 特性，p3`
    - **不支持项（列举）**：物化视图、全密态数据库相关特性（部分子能力）、SPM 计划管理、DB4AI 特性。

## 第 2 章：创建数据库及用户

- **典型使用场景**：环境初始化、创建兼容模式数据库与用户，支撑后续 DDL/DML 执行与权限控制。
- **典型约束点**：
  - 创建 M-Compatibility 数据库需要在 **非 M-Compatibility 数据库** 下进行，且环境中需存在 `templatem` 模板库。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》2 创建 M-Compatibility 数据库及用户，p4`
  - 从 505.1.0 之前版本升级到最新版本时，若基础包中 `templatem` 未创建，升级后也不会自动创建（需提前检查/处理）。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》2 创建 M-Compatibility 数据库及用户，p4`
  - 示例（创建库/用户/授权）属于推荐流程的一部分（脚本化落地时注意密码与权限最小化）。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》2 创建 M-Compatibility 数据库及用户，p4`

## 第 3 章：应用程序开发教程（驱动/路由/规范）

- **典型使用场景**：
  - 应用从 MySQL 迁移到 M-Compatibility 的连接串、驱动选择、SSL、事务、结果集处理。
- **典型约束点**：
  - 数据访问路由与“Database/Schema 设计”有关；建议团队在迁移前先统一 Database/Schema 的访问与切换策略。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》3.1 数据库访问路由，p5`
  - 若应用使用连接池：归还连接前需清理会话状态（`SET SESSION AUTHORIZATION DEFAULT; RESET ALL;`）；若使用临时表，归还连接前需删除临时表，否则连接池连接将“有状态”并影响正确性。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》3.2 开发规范，p5`
  - 应用连接前提：需开启 M 兼容端口；且建议使用 SSL 安全连接或使用 RSA 加密登录密码的方式通信。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》3.2 开发规范，p5`
  - pymysql 开发：安装版本建议为 1.0.2 及以上；若使用 RSA，还需安装 `cryptography` 并将 `plat_compat_allow_public_key_retrieval` 置为 `on`。
    - **引用**：`《云数据库 GaussDB M-Compatibility 开发指南（集中式）》3.3.2 开发步骤，p7`

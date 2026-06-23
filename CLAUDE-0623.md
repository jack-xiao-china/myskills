# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

##沟通方式：
- 默认中文，代码，命令，变量名等用英文。
- 结论先行，再给出理由。
- 遇到模糊的诉求，先给出建议的最合理方案，在问是否补充或调整，禁止直接执行。

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 0. 目标数据库范围 (强制规则)

**所有项目仅适配以下 4 款数据库，不做其他数据库的兼容适配：**

| 数据库 | 协议 | 说明 |
|--------|------|------|
| **MySQL** | MySQL 协议 | 含 MySQL 8.x |
| **PostgreSQL** | libpq | 含 PostgreSQL 16+ |
| **GaussDB-M** | libpq | GaussDB MySQL 兼容模式 |
| **GaussDB-A** | libpq | GaussDB Oracle 兼容模式 |

**禁止事项**：
- 不为 MariaDB、TiDB、OceanBase、YugabyteDB、CockroachDB、SQLite、ClickHouse 等其他数据库做新增适配或功能开发
- 不修复仅在其他数据库上出现的 Bug
- 不为其他数据库编写测试用例或文档
- 如用户请求添加新数据库支持，主动提醒此规则并确认是否调整

**已有代码中的其他数据库驱动**（如 dbfuzz 中的 MariaDB/TiDB/SQLite/ClickHouse 驱动）保持现状，不做修改或删除，除非用户明确要求。


## 0. Release & Documentation Update (强制规则)

**每次完成新功能、修复或重要变更后，必须同步更新以下全部文档：**

| 文档 | 更新内容 |
|------|----------|
| `docs/release_notes.md` | 新增版本条目（变更描述） |
| `pom.xml` | `<revision>` 与版本号同步（不含 `v` 前缀） |
| `README.md` | 版本号、jar 名、功能描述、Key Features 表、链接 |
| `docs/USER_GUIDE.md` | 版本号、jar 名、功能描述、Version Highlights |
| `docs/USER_GUIDE_CN.md` | 中文版同步 USER_GUIDE.md 所有变更 |
| `docs/README_NEW_FEATURES.md` | 新功能描述、Oracle 表、Recent Feature Highlights |
| `agents.md` | jar 名、oracle 列表、DBMS provider、近期变更 |
| `lib/README.md` | jar 名 |
| 其他 `docs/` 相关文档 | 视变更范围更新（如 oracle-inventory、gap-analysis 等） |

操作步骤：
1. 读取现有 `docs/release_notes.md`（若不存在则新建）
2. 解析当前版本号（格式：`vX.Y.Z`，每位 1~2 位数字，范围 0~99，不足 2 位不补零）
3. 递增最后一位：`v2.7.6` → `v2.7.7`；当 Z=99 时进位：`v2.7.99` → `v2.8.00`；同理 Y=99 时 X 进位：`v2.99.99` → `v3.00.00`
4. 在 `docs/release_notes.md` 最上方追加新条目：
   ```markdown
   ## v2.7.7 | 2025-03-19
   - 新增/修复/优化 [模块]：[具体变更描述]
   ```
5. 同步更新 `pom.xml` 版本号（`<revision>` 值与 release_notes 版本号一致，不含 `v` 前缀）
6. 同步更新上述文档表中所有文档（版本号、jar 名、功能描述、新特性列表等）

**Red Flags - 必须先更新全部文档：**
- 完成新功能实现
- 修复 Bug
- 重要代码变更
- 架构调整

**不更新全部文档 = 任务未完成**

---

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

## 5. Credential Security (强制规则)

**所有会提交到 Git 仓库的内容（代码、配置文件、文档、注释、示例、测试），必须使用占位符替代真实凭证，禁止硬编码真实值。**

本地私有环境变量（如本文件底部的测试数据库参考信息）不在此规则约束范围内。

**占位符规范**：
- 用户名：`your_username`（或上下文相关的 `DB_USER`、`APP_USER` 等）
- 密码：`your_password`（或 `DB_PASSWORD`、`APP_SECRET` 等）
- 主机地址：`your_host` / `localhost`（外部 IP 必须替换为 `your_host`）
- Token / API Key：`your_api_key` / `your_token`

**真实凭证的传递方式**：
- 环境变量（首选）：`os.Getenv("DB_PASSWORD")`，用户在 `.env` 或 shell 中自行设定
- 命令行参数：`--password` flag，运行时传入
- 配置文件模板：仅提交 `*.template.json` / `*.example.yml`，真实配置文件加入 `.gitignore`
- KMS / Secrets Manager：生产环境通过密钥管理服务注入

**Red Flags - 出现以下情况必须立即拦截**：
- 代码中出现硬编码密码字符串（包括常见弱密码 `123456`、`admin`、`root`）
- 配置文件、文档、README 中写有真实 IP / 用户名 / 密码
- 测试代码中使用真实生产凭证
- Docker 命令示例中 `-e MYSQL_ROOT_PASSWORD=真实密码`
- Git 历史中已存在泄露凭证 → 提醒用户使用 `git filter-repo` 清理

**已有真实凭证暴露时的处理流程**：
1. 替换为占位符
2. 提醒用户轮换已泄露的密码
3. 建议使用 `git filter-repo` 或 BFG 清理 Git 历史
4. 确保真实配置文件已在 `.gitignore` 中排除

## 6. Technical Documentation (强制规则)

**所有技术分析、架构决策、重构方案及相关计划，必须保存到相关项目 `docs/` 目录下的 Markdown 文件中。**

**适用场景**：

**A. 重构与架构调整**
- 模块/子系统重构方案
- 架构调整计划
- 技术债清理路线图
- 跨模块迁移方案
- 任何涉及"为什么改、改什么、怎么改"的决策文档

**B. 架构对比分析**
- 不同项目/框架/工具之间的架构对比
- 设计方案选型分析（如 MySQL vs PostgreSQL vs GaussDB 的实现差异）
- 现有实现与理论模型/论文设计的差距分析
- 多版本架构演进对比（如 v0.3 → v0.5 → v0.7 的架构变化）

**C. 论文与学术研究分析**
- 学术论文的核心思想解读与工程实现映射
- 论文方法论与实际代码实现的对照分析
- 算法正确性验证与实现偏差报告
- 研究论文的局限性分析与改进方案

**D. 复杂模块深度分析**
- 涉及 3 个以上文件的模块深度审查报告
- 跨模块交互链路的完整分析
- 系统级问题排查与根因分析（如假阳性/假阴性系统性分析）
- 性能瓶颈分析与优化方案设计

**文件规范**：
- 存放路径：相关项目的 `docs/`（若不存在则新建）
- 文件格式：Markdown（`.md`）
- 命名建议：
  - 重构类：`docs/<模块名>-refactoring-plan.md`
  - 架构对比：`docs/<主题>-architecture-comparison.md`
  - 论文分析：`docs/<论文名>-analysis.md` 或 `docs/<主题>-paper-implementation-gap.md`
  - 深度分析：`docs/<模块名>-deep-analysis.md`
  - 优化方案：`docs/<主题>-optimization-plan.md`
- 必须包含（根据类型）：
  - **重构类**：背景与动机、方案概述、实施步骤、风险评估、验收标准
  - **对比类**：对比维度、各方优劣、结论与建议、适用场景
  - **论文类**：论文核心思想、实现现状、差距分析、改进方向
  - **分析类**：问题描述、根因分析、数据支撑、解决方案

**Red Flags - 必须先写文档再动手**：
- 重构涉及 3 个以上文件
- 重构涉及架构层变更（如引入新抽象、改变调用链路）
- 用户要求进行架构对比或论文分析
- 分析结果会影响后续多个模块的设计决策
- 需要系统性验证假设或对比多个方案
- 用户明确要求输出方案文档

**不保存技术分析文档 = 分析未落地，决策缺乏依据**

---

#  Test Database Environments
# This file contains sensitive information - DO NOT commit to repository

# MySQL (Local)
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USERNAME=your_username
MYSQL_PASSWORD=your_password

# PostgreSQL (Local)
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USERNAME=your_username
POSTGRES_PASSWORD=your_password

# GaussDB (Remote - same instance, different compatibility modes when creating database)
# GaussDB-M: MySQL Compatibility Mode (dbms: gaussdb_m, dbname: testm)
# GaussDB-A: Oracle Compatibility Mode (dbms: gaussdb_a, dbname: testa)
GAUSSDB_HOST=your_host
GAUSSDB_PORT=xxxxx
GAUSSDB_USERNAME=your_username
GAUSSDB_PASSWORD=your_password
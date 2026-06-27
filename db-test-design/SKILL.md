---
name: db-test-design
description: Use when designing database feature test cases, generating regression tests from known bugs, verifying cross-DB consistency, or checking test coverage completeness. TRIGGER when: writing test cases for MySQL/GaussDB-M/GaussDB-A/PostgreSQL features; designing compatibility tests between databases; converting known bugs into regression tests; reviewing test coverage gaps against feature lists; generating SQL test scenarios for database kernel testing. Integrates wiki knowledge base (957 articles on bugs/features/comparisons) with SQL syntax skills to produce structured test designs with executable SQL.
---

# Database Feature Test Design Skill

结合阿里月报知识库与 SQL 语法 skill，生成高质量的数据库特性测试设计。

## 适用范围（硬边界）

**仅适配以下 4 款数据库：**

| 数据库 | 协议 | 对应 SQL Skill |
|--------|------|---------------|
| MySQL | MySQL 协议 | `mysql8-skill` |
| GaussDB-M | libpq (MySQL兼容模式) | `gaussdb-m-compatibility` + `gaussdb-sql` |
| GaussDB-A | libpq (Oracle兼容模式) | `gaussdb-sql` |
| PostgreSQL | libpq | `pg183-SQL-skill` |

**禁止为其他数据库生成测试用例。**

## 三阶段工作流

```
阶段1: 知识检索          阶段2: 语法验证          阶段3: 测试生成
/wiki-query ──────→  SQL skill ──────→  结构化测试设计文档
  Bug/特性/对比        语法约束/边界值        测试目标+SQL+预期+验证
```

### 阶段1：知识检索（/wiki-query）

从知识库提取测试素材：

| 知识库内容 | 测试价值 | 查询模板 |
|-----------|---------|---------|
| Bug与诊断 (56篇) | 回归测试用例 | `/wiki-query "{子域} 有哪些已知 Bug"` |
| 特性分析 (228篇) | 功能测试覆盖 | `/wiki-query "{子域} 有哪些特性需要测试覆盖"` |
| 对比页 (5篇) | 跨DB一致性 | `/wiki-query "MVCC/复制/锁/优化器/WAL 的跨DB差异"` |
| 源码剖析 (39篇) | 边界条件发现 | `/wiki-query "{子域} 源码层面的边界条件"` |
| 最佳实践 (17篇) | 生产场景测试 | `/wiki-query "{子域} 最佳实践和常见问题"` |
| 时效性标注 | 版本适配 | 检查 year_range/version_range 选择对应版本策略 |

**知识库路径**：`D:\Jack.Xiao\Obsidian\db-monthly\wiki`

### 阶段2：语法验证（SQL Skill）

根据目标数据库调用对应 skill，确保生成的测试 SQL 合法：

| 目标DB | 调用 Skill | 验证要点 |
|--------|-----------|---------|
| MySQL | `/mysql8-skill` | 语法结构、数据类型范围、约束限制 |
| GaussDB-M | `/gaussdb-m-compatibility` | 兼容性约束、`m_format_dev_version` 影响、不支持项 |
| GaussDB-A | `/gaussdb-sql` | PL/pgSQL语法、包/游标、Oracle兼容函数 |
| PostgreSQL | `/pg183-SQL-skill` | 标识符长度63字节、事务隔离、MVCC行为 |

**交叉验证**：跨DB一致性测试需同时调用2个以上 skill，对比语法差异。

### 阶段3：测试生成

为每个测试点生成结构化文档：

```markdown
## TC-{编号}: {测试名称}

**目标**: 一句话描述测试目标
**来源**: [[wiki-article-slug]] | [[对比页]]
**优先级**: P1(回归) / P2(功能) / P3(一致性)
**版本**: {version_range}

### 测试SQL
```sql
-- Setup
CREATE TABLE ...

-- Trigger
{触发Bug/验证特性的SQL}

-- Cleanup
DROP TABLE ...
```

### 预期行为
| DB | 预期结果 |
|----|---------|
| MySQL | ... |
| GaussDB-M | ... (标注兼容差异) |
| GaussDB-A | ... |
| PostgreSQL | ... |

### 验证步骤
1. 执行 Setup
2. 执行 Trigger
3. 检查结果是否匹配预期
4. 执行 Cleanup
```

## 常见任务

### 任务：从 Bug 文章生成回归测试

1. `/wiki-query "{模块} 已知 Bug"` → 获取 Bug 列表
2. 阅读每篇 Bug 文章详情，提取触发条件和错误表现
3. 调用对应 SQL skill 验证触发 SQL 的语法合法性
4. 按测试模板生成回归测试用例
5. 标注 GaussDB-M 是否需要专项验证（兼容性差异）

### 任务：设计跨DB一致性测试

1. `/wiki-query "{主题} 跨DB差异"` → 获取对比页差异表
2. 为每个差异维度设计1-3条测试SQL
3. 分别调用2个以上 SQL skill 验证各DB语法
4. 生成预期行为对比表
5. 标注 GaussDB-M 兼容性约束（参考 `gaussdb-m-compatibility`）

### 任务：补全测试覆盖度

1. `/wiki-query "{子域} 特性列表"` → 获取全量特性文章
2. 对照现有测试计划，标记 已覆盖/未覆盖/部分覆盖
3. 对未覆盖特性，调用 SQL skill 设计基础测试用例
4. 输出覆盖度矩阵（特性 vs 测试状态）

### 任务：从源码剖析提取边界条件

1. `/wiki-query "{模块} 源码边界条件"` → 获取源码分析文章
2. 从源码实现细节中提取隐含边界条件
3. 设计压力/极限测试场景
4. 调用 SQL skill 验证测试SQL的合法性

## 测试用例优先级

| 优先级 | 来源 | 说明 |
|--------|------|------|
| **P0** | Bug与诊断 | 已知Bug的回归测试，必须覆盖 |
| **P1** | 对比页差异 | 跨DB行为差异，兼容性风险 |
| **P2** | 特性分析 | 功能特性验证，常规覆盖 |
| **P3** | 源码剖析 | 边界条件/极限场景，深度覆盖 |

## GaussDB-M 专项标注

GaussDB-M 是 MySQL 兼容模式，需额外关注：

1. **兼容性差距**：调用 `gaussdb-m-compatibility` 查询不支持/部分支持的特性
2. **行为差异**：即使语法兼容，行为可能不同（如锁机制、MVCC 实现）
3. **参数影响**：`m_format_dev_version`、`sql_mode` 等参数改变行为
4. **标注格式**：在预期行为表中标注 `(兼容差异)` 或 `(不支持)`

## 参考文档

渐进式披露，按需读取：

| 层级 | 文件 | 内容 |
|------|------|------|
| L1 | `SKILL.md` | 本文件：工作流、优先级、模板 |
| L2 | `references/test-design-methodology.md` | 测试设计方法论、映射表、用例模板 |
| L3 | `references/cross-db-checklist.md` | 跨DB一致性检查清单、差异SQL |

## 禁止事项

- 不为 MariaDB/TiDB/OceanBase/SQLite/ClickHouse 等生成测试用例
- 不虚构知识库中没有的 Bug 或特性（所有测试点必须有 wiki 来源引用）
- 不跳过语法验证步骤直接生成 SQL（必须经过 SQL skill 校验）
- 不生成不可执行的测试SQL（每条 SQL 必须可实际运行）

## 相关 Skill

- `mysql8-skill` — MySQL 8.4 语法参考
- `gaussdb-sql` — GaussDB/openGauss SQL 语法参考
- `pg183-SQL-skill` — PostgreSQL 18.3 语法参考
- `gaussdb-m-compatibility` — GaussDB M兼容性约束参考
- `llm-wiki:wiki-query` — 知识库查询
- `llm-wiki:wiki-ingest` — 新文章入库（发现新Bug时可补充知识库）

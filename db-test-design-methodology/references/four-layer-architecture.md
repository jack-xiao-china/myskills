# 四层模型详解（L0–L4 + 跨切层 + 桥梁层）

> 配套：`playbook.md` §2 / `domain-template.md` / `factor-catalog.md` / `equivalence-class-system.md`。
> 验证基线：pg183（全 4 层 21 域）/ mysql8（全 4 层 18 域）/ gaussdb-sql（PG 派生 16 域）/
> gaussdb-m-compatibility（3 层兼容降维，例外形态）。

## 0. 一句话分层

四层互补不重复：**语法层管"合法"，特性域管"可预期"，因子管"维度完整"，
等价类管"深度覆盖"**。版本 delta 是横切时间轴，跨切层收纳非特性域的总表，
桥梁层把等价类接到生成器与 oracle。

## 1. 各层职责

### L0 语法层 `references/`
- **职责**：保证"写得对"——命令 synopsis + 约束 + 边界 + 示例。
- **载体**：每文件一个命令族（如 `select-syntax.md` / `ddl-dml.md`）。
- **内容**：Synopsis（语法骨架）+ 参数语义 + 约束/限制 + 边界值 + 官方示例 +
  `See Also` 正查域。
- **来源**：官方手册（PDF/HTML）逐条比对，Codex 抽查 10 条样本。
- **粒度**：按官方手册章节切分（PG 按 Ch，MySQL 按 Manual 章，GaussDB 按文档章节）。
- **不入 L0**：行为语义、因子、等价类——这些是 L1+ 职责。

### L1 特性域 `testing/domains/<area>.md`
- **职责**：保证"可预期"——行为语义 + 因子 + EC + 边界 + 组合 + 版本 + 关联命令，
  一文件闭合。
- **载体**：每文件一个行为域（如 `indexing.md` / `mvcc-concurrency.md`）。
- **内容**：7 节（详见 `domain-template.md`）。
- **粒度**：按 bug profile 切分（同主题但 bug profile 不同 → 拆多域）。
- **关联**：§2 引用 L2 共用因子指针；§3 期望 SQLSTATE 按 L3 A/B/C 归类；
  §7 反查 L0 references。

### L2 因子 `testing/factors/<factor>.md`
- **职责**：保证"维度完整"——跨域输入维度单点维护。
- **载体**：每因子一文件（如 `data-type-category.md` / `lock-mode.md`）。
- **抽离标准**：在 ≥2 域反复出现 → 抽到 factors/；域 §2 改为引用指针。
- **内容**：四段——定义 + 取值域（带源）+ 等价类 + 跨域表现表。
- **粒度**：一因子一文件，禁止合并（保证可被多域引用）。
- **正交性**：重叠因子显式标注层次差异（如 text-encoding 字节级 vs
  locale-encoding 会话级，双向交叉引用）。

### L3 等价类 `testing/equivalence-classes/`
- **职责**：保证"深度覆盖"——双体系互补。
- **载体**：
  - `sqlstate-expectation.md`：输出驱动，SQLSTATE A/B/C 分类（locale 无关）。
  - `metamorphic-relations.md`：行为驱动，MR1–MR18 元变关系。
- **内容**：详见 `equivalence-class-system.md`。
- **不入 L3**：单因子局部 EC——留在域 §3 表内（按因子×EC×代表值×期望行为）。

### L4 版本delta `testing/version-delta/<db>-changelog.md`
- **职责**：横切时间轴——changelog → 域 → 测试重点。
- **载体**：每版本一文件（如 `pg18-changelog.md` / `mysql84-changelog.md`）。
- **内容**：版本 | 特性 | 变更类型 | 测试重点 | 关联域。
- **约束**：不能留"待提炼"占位——占位 = 域 §6 与 version-delta 脱节，必须回流填实。

## 2. 跨切层 `testing/cross-cutting/`
- **职责**：收纳非特性域的总表（如错误码总表）。
- **载体**：`cross-cutting/error-codes.md`（SQLSTATE 分类总表）。
- **为何独立**：错误码不是单一特性域的语义，跨所有域；伪装成特性域会破坏
  "一域一文件闭合"原则。
- **变体**：mysql8 把错误码双轨总表直接收在 `equivalence-classes/sqlstate-expectation.md`
  内（设计选择，文档说明）；gaussdb-sql 用 `cross-cutting/error-codes.md`
  + oracle-compat 域单独标注 ORA 形态。

## 3. 桥梁层 `testing/`（非子目录）
- **职责**：把 L3 等价类接到生成器与 oracle，闭环到覆盖率与已知 bug。
- **载体**（5 文件）：
  - `scenario-generation-guide.md`：语法×因子×等价类组合方法论（广度 pairwise +
    深度全 EC）+ 正确性护栏。详见 `scenario-generation.md`。
  - `oracle-mapping.md`：oracle×域×因子×EC 映射矩阵 + 按 bug 类型选 oracle + 危险搭配。
  - `ec-generation-strategy.md`：EC→生成器采样策略（6 策略：边界±1/加权/错误定向/
    特殊值枚举/组合/MR 配对），桥接 sqlancer 生成器。
  - `coverage-measurement.md`：覆盖率实测 5 维（因子广度/EC深度/危险组合/MR覆盖/
    mutation score）+ 反馈闭环。
  - `known-bugs.md`：真实 bug 归档，验证 oracle 有效性 + mutation 变异源。
- **为何独立于层**：桥梁层不是输入维度也不是等价类，是"接线层"，
  单独成层会与 L1/L2/L3 重叠。

## 4. 渐进式披露顺序

调用一个 DB skill 时的查阅路径（从轻到重）：

```
SKILL.md 速查（命令索引 + testing 入口）
  → references/<cmd>.md synopsis（写对语法）
    → testing/domains/<area>.md §1（理解行为语义）
      → testing/domains §2/§3（取因子与等价类）
        → testing/factors/<factor>.md（深挖跨域维度）
          → testing/equivalence-classes/（A/B/C + MR）
            → scenario-generation-guide（构造用例）
              → PDF/HTML 兜底（Codex 已抽查的权威源）
```

每层只在前层不够时才展开；前层回答不了的疑问才下沉。

## 5. 双向引用闭合（0 dangling）

引用是双向的，单靠正查或反查都不算闭合：

| 方向 | 起点 | 终点 | 实现 |
|------|------|------|------|
| 正查 | references `<cmd>.md` See Also | testing/domains `<area>.md` | references 文件末尾 See Also 段 |
| 反查 | domains §7 关联命令 | references `<cmd>.md` | 域文件 §7 表 |
| 因子引用 | domains §2 因子表 | factors/<factor>.md | 域 §2 "因子 | 来源"列指向 factors/ |
| EC 引用 | domains §3 期望 SQLSTATE | equivalence-classes/sqlstate-expectation.md | 域 §3 期望列按 A/B/C 归类 |
| 版本引用 | domains §6 版本delta | version-delta/<db>-changelog.md | 域 §6 表行 |
| 桥梁引用 | scenario-guide / oracle-mapping | domains + factors + EC | 桥梁文件矩阵行 |

**校验**：重命名/移动后用脚本做悬空引用检查（grep 目标文件名 + sed 全量替换），
**0 dangling 才算闭环**。pg183 mvcc 拆 3 子域时保留原文件为索引兼容既有引用，
避免大规模改引用（playbook 经验 6）。

## 6. 形态变体（全 4 层 vs 兼容降维）

| 形态 | 适用 DBMS | 层数 | 域 | 因子 | EC |
|------|----------|------|----|------|-----|
| 全 4 层 | 原生 SQL（PG）/ PG 派生（GaussDB-A） | L0–L4 + 跨切 + 桥梁 | 16–21 | 21–24 | A/B/C + MR1–18 |
| 兼容降维 | 兼容模式（GaussDB-M） | L0 兼容约束 + L1 compat-EC + L2 compat-factors | — | ~10 | 5 类（EC1–EC5） |

兼容降维模型不建 factors/equivalence-classes/standard 7 节域——
复杂度在于"差异分类"而非"特性语义深挖"，单文件即可闭合。
判断标准：**测试目标是"DB 自身正确性"还是"与参照 DB 的兼容性边界"**——
前者用全 4 层，后者用兼容降维。

## 7. 不变量（架构红线）

- L0 不含行为语义；L1 不含命令 synopsis——层职责不混。
- L2 因子必须 ≥2 域复用才抽离；单域因子留在域 §2 内。
- L3 双体系并存——输出驱动与行为驱动缺一不可（playbook 经验 3）。
- 跨切层不伪装成特性域；桥梁层不伪装成输入维度。
- 版本 delta 不留占位；引用 0 dangling。

# P0–P3 执行协议

> 配套：`playbook.md` §7.2 / `codex-audit-loop.md`。载体：subagent 并行调度（Agent 工具）。
> 验证：pg183/mysql8/gaussdb-sql 全 P0–P3 落地 + 0 dangling。
> 红线：**每批内文件独立 → subagent 并行；批间顺序；每 subagent 给五件套 +
> "不修改其他文件"约束**（playbook §7.2）。

## 0. 一句话

按**投入产出比 × 风险缺口**排 P0/P1/P2/P3 批次；批内文件独立用 subagent 并行，
批间顺序执行；每 subagent 拿五件套（权威源+目标文件+清单+格式范本+不越界约束），
最后用脚本校验 0 悬空引用。

## 1. 优先级排序原则

P0–P3 不是按时间排，是按"投入产出比 × 风险缺口"排：

| 级 | 投入产出比 | 风险缺口 | 内容 |
|----|----------|---------|------|
| **P0** | 极高（必修否则 skill 不可用） | 事实错误/核心覆盖 | 语法层核心命令族 + 事实错误修复 + 四层骨架 |
| **P1** | 高 | 缺域/缺因子 | risk-driven 高风险域 + DB 特有因子 + EC 双体系 |
| **P2** | 中 | 结构/桥梁 | 桥梁层文件 + 版本 delta + pairwise 实例化 |
| **P3** | 低 | 优化 | 危险组合补充 + MR 扩展 + 已知 bug 归档 |

**原则**：P0 不清零不做 P1；P1 不清零不做 P2（除非 P2 文件独立无依赖）。
风险评分高的域/因子优先排进对应批次。

## 2. 批次内并行条件

同一批内多个文件可并行的前提：
- 文件**独立**：无引用依赖（A 不引用 B 的内容）。
- 文件**格式一致**：用同一模板（domain-template / factor-template）。
- 文件**源不同**：各 subagent 读不同 PDF 页/手册章节，无读冲突。

不满足任一条件 → 串行或合并到同 subagent。

示例（pg183 P0 批）：
- references 补建：select-syntax / table-definition / data-modification / index-definition
  各读不同官方章节 → 4 subagent 并行 ✓
- testing 骨架：README / scenario-guide 互相引用 → 同 subagent 串行 ✗

## 3. 批间顺序

```
P0 批（语法层核心 + 四层骨架）
  → P1 批（risk-driven 域 + DB 特有因子 + EC 双体系）
    → P2 批（桥梁层 + 版本 delta + pairwise）
      → P3 批（危险组合 + MR 扩展 + known-bugs）
        → Codex 复审 + 0 dangling 校验
```

批间顺序原因：后批依赖前批产出（P1 域引用 P0 references；P2 桥梁引用 P1 域/因子）。

## 4. 每 subagent 五件套

调度每个 subagent 时必须给齐五件套：

| 件 | 内容 | 作用 |
|----|------|------|
| ① 权威源 | PDF 路径+页码 / HTML URL / 手册章节 | 让 subagent 不凭记忆，有证据 |
| ② 目标文件 | 绝对路径 | 锁定输出位置 |
| ③ 命令/因子清单 | 要覆盖的命令名或因子名 | 锁定覆盖范围 |
| ④ 格式范本 | 指向既有同构文件（如同 skill 的另一个域文件） | 保证风格一致 |
| ⑤ 不越界约束 | "只写目标文件，不修改其他文件；引用其他文件用相对路径但不改其内容" | 防止并行冲突 |

第五件是硬约束——并行 subagent 若互相改文件会冲突，必须各自只写自己的目标文件。

### 五件套示例（mysql8 P0 补建 binlog 命令族）

```
① 权威源：MySQL 8.4 Reference Manual Ch 8（Replication）+ Ch 5.4（Binary Log）
   URL: https://dev.mysql.com/doc/refman/8.4/en/replication.html
② 目标文件：C:\...\mysql8-skill\references\replication-statements.md
③ 命令清单：CHANGE REPLICATION SOURCE TO / START REPLICA / STOP REPLICA /
   RESET REPLICA / SHOW REPLICA STATUS / PURGE BINARY LOGS / FLUSH BINARY LOGS /
   SET PERSIST binlog_format / XA（binlog XA）
④ 格式范本：C:\...\mysql8-skill\references\ddl-dml.md（同 skill 既有 references 风格）
⑤ 约束：只写 replication-statements.md，不改其他 references 或 testing 文件；
   引用 testing/binlog-replication 域用相对路径但不创建/修改它。
```

## 5. subagent 调度模式（Agent 工具）

```
单批多文件并行：
  一条消息内多个 Agent 工具调用（run_in_background 可选），
  每个 subagent 拿一个文件的五件套。
  等所有 subagent 完成 → 收集结果 → 进 Codex 复审。

单文件多步串行：
  一个 subagent 内串行读源→写文件→自检，
  适合有引用依赖的桥梁层文件。
```

并行度建议：同批 3–5 subagent（太多会读源冲突 + 上下文膨胀）。
背景运行（run_in_background: true）适合长任务，主线程继续排下一批。

## 6. 权威源提取方法

| DBMS | 源形态 | 提取方法 |
|------|--------|---------|
| PostgreSQL | 单一 PDF | pdftotext 全量到 /tmp 缓存，grep + sed 定位 |
| MySQL | 官方手册 HTML | WebFetch 或本地镜像，按章抓 |
| GaussDB | 文档 HTML | WebFetch 或本地镜像 |
| GaussDB-M | 兼容约束文档 | constraints/ 已有条目索引 |

命令清单提取：从 TOC 正则提取命令名。**注意短命令**——DO/SET 等被
`len>=4` 过滤漏掉，提取脚本要放宽（playbook 经验 9）。

Synopsis 抽查：与 PDF/HTML 原文逐项比对（Codex 做 10 条样本）。

## 7. 引用闭合校验（0 dangling）

重命名/移动/补建后必做悬空引用检查：

```bash
# 收集所有目标文件名（不含扩展名）
files=$(ls references/*.md testing/**/*.md | sed 's/\.md$//' | xargs -n1 basename)
# 对每个文件名，grep 全 skill 是否有引用；被引用但文件不存在 = dangling
for f in $files; do
  grep -rl "\b$f\b" . --include='*.md' >/dev/null || echo "ORPHAN: $f 未被引用"
done
# 反向：grep 所有引用目标，目标文件不存在 = dangling
grep -rhoE '\[[^]]+\]\([^)]+\.md\)' . --include='*.md' | \
  sed -E 's/.*\(([^)]+)\).*/\1/' | sort -u | while read p; do
    [ -f "$p" ] || echo "DANGLING: $p"
  done
```

重命名时用 `sed -i` 全量替换引用；保留旧文件为索引兼容既有引用
（pg183 mvcc 拆 3 子域时的做法，playbook 经验 6）。
**0 dangling 才算闭环**。

## 8. 批次执行清单（通用模板）

按 skill 类型选模板：

### 全 4 层 skill（PG/MySQL/GaussDB-A）

| 批 | 内容 | subagent 数 |
|----|------|------------|
| P0 | 语法层核心命令族补建 + 四层骨架（README/scenario-guide） | 4–6 并行 |
| P0 | 事实错误修复（Codex 一审 P0） | 2–3 并行 |
| P1 | risk-driven 4 域（优化器/崩溃/DDL并发/完整性） | 4 并行 |
| P1 | DB 特有因子（MySQL 4 / GaussDB 3） | 各 1 |
| P1 | EC 双体系（sqlstate-expectation + metamorphic-relations） | 2 串行 |
| P2 | 桥梁层 5 文件（oracle-mapping/ec-strategy/coverage/known-bugs/scenario-guide） | 3–5 |
| P2 | 版本 delta + pairwise 实例化 | 2–3 |
| P3 | 危险组合补充 + MR 扩展 + known-bugs 归档 | 2–3 |
| 闭环 | Codex 复审 + 0 dangling 校验 | 1 |

### 兼容降维 skill（GaussDB-M）

| 批 | 内容 | subagent 数 |
|----|------|------------|
| P0 | 兼容约束条目覆盖（88 语句 A–V 段） | 3–5 并行 |
| P1 | compat-ec-matrix 5 类 + compat-factors | 2 |
| P2 | dangerous-combos + known-compat-bugs | 2 |
| 闭环 | Codex 复审 | 1 |

## 9. 风险评分驱动批次内排序

同一批内多个文件，按域风险评分（domain-template §1）排序先做高危：
- 高危（≥16/25）：query-optimization / crash-recovery / ddl-dml-concurrency
- 中危（9–15）：data-integrity / mvcc / innodb-locking
- 低危（≤8）：catalog-views / connection-lifecycle

高危域先建 → 其因子先 populate → pairwise 实例化优先选高危域。

## 10. 自检清单

- [ ] 批次按 P0→P1→P2→P3 顺序，P0 清零才进下一批。
- [ ] 同批文件独立（无引用依赖）才并行。
- [ ] 每 subagent 给齐五件套（源+目标+清单+范本+不越界）。
- [ ] subagent 只写自己的目标文件，不改其他文件。
- [ ] 权威源有证据（PDF 页/HTML URL），不凭记忆。
- [ ] 命令清单提取放宽短命令过滤（DO/SET）。
- [ ] 重命名/移动用 sed 全量替换引用 + 保留旧文件索引兼容。
- [ ] 最后用脚本校验 0 dangling。
- [ ] Codex 复审 0 P0 才算闭环。

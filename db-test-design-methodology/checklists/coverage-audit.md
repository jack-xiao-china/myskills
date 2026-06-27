# 覆盖审计清单（Coverage Audit）

> 目标：验证 `references/` 是否 100% 覆盖官方文档命令清单，`testing/` 四层是否就位，无悬空引用。
> 适用阶段：skill 建成后 / 每次新增命令或域后回归。

## 审计步骤

### 步骤 1：提取官方命令清单

1. 打开官方文档（URL 或本地 PDF），定位 SQL 命令总览页（如 PG 的 https://www.postgresql.org/docs/18/sql.html）。
2. 提取全部命令名（按字母序），写入 `references/_official-commands.txt`（每行一条，大写）。
3. 记录命令总数 `N_official`。

### 步骤 2：提取 references/ 已覆盖命令

1. 遍历 `references/*.md`，提取每个文件 H1/H2 标题或命令表格中的命令名。
2. 汇总去重，写入 `references/_covered-commands.txt`。
3. 记录已覆盖命令总数 `N_covered`。

### 步骤 3：diff 对照

1. 运行下方 diff 脚本骨架，输出三类：
   - **MISSING**：官方有、references 无（必须补建）
   - **EXTRA**：references 有、官方无（多为别名/历史命令，登记即可）
   - **COVERED**：双方都有
2. 覆盖率 = `COVERED / N_official`，目标 100%。

### 步骤 4：testing/ 四层就位检查

1. `domains/`：每个域文件含 §1-§7 七节（见 domain-template.md）。
2. `factors/`：每个因子文件含 定义/取值域带源/等价类/跨域表现 四段。
3. `equivalence-classes/`：`sqlstate-expectation.md` + `metamorphic-relations.md` 两文件就位。
4. `version-delta/`：至少一个 changelog 文件。

### 步骤 5：悬空引用检查

1. 提取 `domains/*.md` §2/§7 中对 `factors/`、`references/`、`equivalence-classes/` 的链接。
2. 提取 `testing/README.md` 域索引表、因子表中的文件引用。
3. 提取 `SKILL.md` testing/ Directory 节的文件引用。
4. 校验每个引用目标文件是否存在；输出 `DANGLING` 列表（必须修复）。

### 步骤 6：覆盖率矩阵输出

生成 `references/_coverage-matrix.md`：

| 命令 | references 文件 | testing 域 | 等价类 | 版本delta | 状态 |
|------|---------------|----------|--------|----------|------|
| {CMD} | {file.md} | {domain.md 或 —} | {EC 文件 或 —} | {delta 行 或 —} | OK / GAP |

状态规则：`GAP` = testing 域或等价类缺失（非阻塞，登记待补）；references 缺失则阻塞。

## diff 脚本骨架（Python）

```python
#!/usr/bin/env python3
"""references/ 覆盖审计 diff 脚本。
用法: python coverage_audit.py <skill_root>
输出: MISSING / EXTRA / COVERED 三类 + 覆盖率。
"""
import sys, os, re
from pathlib import Path

def load_lines(p):
    return set(l.strip().upper() for l in Path(p).read_text(encoding="utf-8").splitlines() if l.strip())

def extract_from_refs(refs_dir):
    """从 references/*.md 标题/表格提取命令名（大写）。"""
    cmds = set()
    pat = re.compile(r"\b([A-Z][A-Z ]{2,}(?:\s+[A-Z]+)*)\b")
    for f in Path(refs_dir).glob("*.md"):
        if f.name.startswith("_"):
            continue
        text = f.read_text(encoding="utf-8")
        # 标题行 + 表格命令单元格
        for line in text.splitlines():
            if line.startswith("#") or "|" in line:
                for m in pat.findall(line):
                    name = m.strip()
                    if 2 <= len(name) <= 40 and not name.startswith("ALTER ") or name.startswith(("ALTER ", "CREATE ", "DROP ")):
                        cmds.add(name)
    return cmds

def main(skill_root):
    skill = Path(skill_root)
    refs = skill / "references"
    official = load_lines(refs / "_official-commands.txt") if (refs / "_official-commands.txt").exists() else set()
    if not official:
        print("[WARN] _official-commands.txt 不存在，请先执行步骤1。", file=sys.stderr)
        return 2
    covered = extract_from_refs(refs)
    # 兼容：若已生成 _covered-commands.txt 则合并
    if (refs / "_covered-commands.txt").exists():
        covered |= load_lines(refs / "_covered-commands.txt")

    missing = official - covered
    extra = covered - official
    both = official & covered
    rate = len(both) / len(official) * 100 if official else 0

    print(f"官方命令总数: {len(official)}")
    print(f"已覆盖: {len(both)}  覆盖率: {rate:.1f}%")
    print(f"\n=== MISSING ({len(missing)}) ===")
    for c in sorted(missing): print(f"  - {c}")
    print(f"\n=== EXTRA ({len(extra)}) ===")
    for c in sorted(extra): print(f"  + {c}")
    return 0 if not missing else 1

if __name__ == "__main__":
    sys.exit(main(sys.argv[1] if len(sys.argv) > 1 else "."))
```

## 验收门槛

- [ ] MISSING = 0（references 100% 覆盖官方命令）
- [ ] DANGLING = 0（无悬空引用）
- [ ] 覆盖率矩阵中 references 列无空缺
- [ ] testing 四层文件结构就位（步骤 4 全勾）

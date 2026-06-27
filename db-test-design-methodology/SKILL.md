---
name: db-test-design-methodology
description: Use when building or optimizing a database testing skill (references + testing knowledge base), or designing DBMS test scenarios with factors/equivalence classes/oracles. Provides the 9-stage optimization playbook, 4-layer architecture, 25-factor catalog, dual equivalence-class system (SQLSTATE + metamorphic relations), scenario-generation methodology, Codex audit loop, and P0-P3 execution protocol. Validated on pg183/mysql8/gaussdb-m/gaussdb-sql skills.
---

# DB Test Design Methodology Skill

Build or optimize a **database testing skill** (syntax reference + test design knowledge base) for any DBMS, using the methodology validated on PostgreSQL/MySQL/GaussDB-A/GaussDB-M skills.

## When to Use

- Building a new DB testing skill from scratch (e.g., for a new DBMS)
- Optimizing an existing DB skill (extending coverage, adding testing layer)
- Designing DBMS test scenarios with factors × equivalence classes × oracles
- Auditing a DB skill's coverage completeness
- Bridging sqlancer (or other DB fuzzers) oracles to test design

## Core Methodology: 9-Stage Model

```
Stage 1  语法覆盖审计    Extract official command list → diff references → gap matrix
Stage 2  测试层搭建      Build testing/ four-layer (domains/factors/equivalence-classes/version-delta)
Stage 3  跨域复用        Extract ≥2-domain factors to factors/; shared EC to equivalence-classes/
Stage 4  场景生成方法论  Syntax×factor×EC combination (pairwise breadth + full-EC depth + guardrails)
Stage 5  Codex 独立审计  Read-only Codex audit → P0-P3 defect list
Stage 6  风险驱动转身    doc-driven → risk-driven; add high-risk domains + critical factors
Stage 7  因子 populate   Lift domain-§2 factors to factors/; pairwise instantiation; risk scores
Stage 8  策略+覆盖层     EC→generator sampling strategy; coverage measurement + feedback loop
Stage 9  二轮 Codex+落地 Re-audit → fix all P0-P3 → 0 dangling
```

## 4-Layer Architecture

```
L0 语法层 references/       Command synopsis + constraints + boundaries + examples
L1 特性域 testing/domains/  7-section: semantics/factors/EC/boundary/combo/version/refs
L2 因子 testing/factors/    Cross-domain input dimensions (≥2 domains → extract)
L3 等价类 testing/equivalence-classes/  Dual: SQLSTATE A/B/C (output) + MR1-MR18 (behavior)
L4 版本delta testing/version-delta/    Changelog → domain → test focus
跨切层 testing/cross-cutting/          Error code catalog (not a feature domain)
桥梁层 scenario-guide / oracle-mapping / ec-strategy / coverage / known-bugs
```

## Invocation Flow (build a new DB skill)

1. **Locate sources**: official manual (PDF/HTML) + existing skill structure.
2. **Stage 1 audit**: extract full command list → diff coverage → write audit report (see `references/playbook.md`).
3. **Build references** to ~100% command coverage (P0 batches, subagents per command family).
4. **Build testing/ skeleton**: README + scenario-generation-guide (see `templates/`).
5. **Build domains**: doc-driven (align manual chapters) + risk-driven (high bug-density: optimizer/crash-recovery/ddl-concurrency/data-integrity) (see `references/domain-template.md`).
6. **Build factors**: reuse 25-factor catalog + DB-specific (see `references/factor-catalog.md`).
7. **Build equivalence-classes**: sqlstate-expectation (error code A/B/C) + metamorphic-relations (MR1-18) (see `references/equivalence-class-system.md`).
8. **Build bridges**: oracle-mapping + ec-strategy + coverage + known-bugs.
9. **Codex audit** → fix P0-P3 → 0 dangling (see `references/codex-audit-loop.md`).

## Key References

- `references/playbook.md` — Full 9-stage methodology + 10 lessons learned
- `references/four-layer-architecture.md` — Layer responsibilities + cross-ref closure
- `references/domain-template.md` — 7-section domain template + risk scoring
- `references/factor-catalog.md` — 25 reusable cross-domain factors
- `references/equivalence-class-system.md` — SQLSTATE A/B/C + MR1-MR18 dual system
- `references/scenario-generation.md` — Pairwise + full-EC + dangerous combos + guardrails
- `references/codex-audit-loop.md` — Codex prompt template + P0-P3 fix protocol
- `references/execution-protocol.md` — P0-P3 priority + subagent dispatch patterns

## Templates

- `templates/domain-template.md` — Blank 7-section domain file
- `templates/factor-template.md` — Blank 4-section factor file
- `templates/readme-template.md` — Blank testing/README
- `templates/skill-md-template.md` — SKILL.md testing/ section

## Checklists

- `checklists/coverage-audit.md` — Coverage audit steps + diff script
- `checklists/codex-audit-prompt.md` — Codex audit prompt template
- `checklists/completion-checklist.md` — Completion self-check (0 dangling, 100% coverage, etc.)

## Validated On

| Skill | DBMS | Outcome |
|-------|------|---------|
| pg183-SQL-skill | PostgreSQL 18.3 | 20 refs + testing 27 files, Codex 8.7/10 (2 rounds) |
| mysql8-skill | MySQL 8.4 | 20 refs + testing 31 files, Codex 8.7/10 |
| gaussdb-m-compatibility | GaussDB-M | 18 files (compat model), Codex 9/10 |
| gaussdb-sql | GaussDB-A | 11 refs + testing 29 files, Codex 8.1/10 |

## Adaptation Notes

- **PG-derived DBMS** (GaussDB-A/openGauss): pg183 playbook directly applies.
- **Compat-mode DBMS** (GaussDB-M MySQL compat): use compat-EC model (supported/partial/unsupported/behavior-diff/alternative), not full testing 4-layer.
- **Native SQL DBMS**: full 4-layer + 25 factors + MR1-18.
- **Error code system**: PG uses SQLSTATE; MySQL uses SQLSTATE + error number (double-track); GaussDB uses PG-derived SQLSTATE; Oracle uses ORA-xxxxx. Adapt sqlstate-expectation accordingly.

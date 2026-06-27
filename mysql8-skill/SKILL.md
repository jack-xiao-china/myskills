---
name: mysql8-skill
description: Use when working with MySQL 8.4 SQL syntax, data types, functions, DDL/DML statements, InnoDB features, replication, partitioning, or stored objects. TRIGGER when: generating MySQL-compatible SQL; debugging MySQL syntax errors; designing MySQL schemas; implementing MySQL features; comparing MySQL with other databases; reviewing MySQL-related code; creating MySQL test cases. Provides comprehensive reference for MySQL 8.4 language structure, constraints, and feature boundaries.
---

# MySQL 8.4 SQL Skill

This skill provides comprehensive reference for MySQL 8.4 SQL syntax, constraints, and features. Use it when generating MySQL-compatible SQL, debugging syntax errors, designing schemas, or implementing MySQL-specific features.

## Quick Reference Index

| Topic | Reference File | Key Use Cases |
|-------|----------------|---------------|
| Language Structure | `references/language-structure.md` | Literals, identifiers, variables, keywords, comments |
| Character Sets | `references/character-sets.md` | Charset/collation selection, encoding, conversion |
| Data Types | `references/data-types.md` | Type selection, ranges, constraints, storage |
| Functions & Operators | `references/functions-operators.md` | Built-in functions, operator behavior, precedence |
| DDL/DML Statements | `references/ddl-dml.md` | CREATE, ALTER, SELECT, INSERT, UPDATE, DELETE syntax |
| InnoDB & System Tables | `references/innodb-system-tables.md` | Storage engine, locking, transactions, system tables |
| Replication | `references/replication.md` | Binary log, GTID, master-slave, group replication |
| Partitioning | `references/partitioning.md` | Range, list, hash, key partitioning, maintenance |
| Stored Objects | `references/stored-objects.md` | Procedures, functions, triggers, events |

## Common Tasks

### Generate Valid MySQL SQL

1. Check `language-structure.md` for literal syntax, identifier rules
2. Check `data-types.md` for appropriate type selection
3. Check `ddl-dml.md` for statement syntax and constraints
4. Check `functions-operators.md` for function signatures and behavior

### Debug Syntax Errors

1. Check reserved words in `language-structure.md` section 11.5
2. Check identifier quoting rules in section 11.2
3. Check type conversion rules in `functions-operators.md` section 14.3
4. Check statement-specific constraints in `ddl-dml.md`

### Design Schema

1. Select appropriate data types from `data-types.md`
2. Configure character sets from `character-sets.md`
3. Plan indexes considering InnoDB limitations from `innodb-system-tables.md`
4. Consider partitioning strategy from `partitioning.md` if needed

### Implement MySQL-Specific Features

1. Check InnoDB features and limitations from `innodb-system-tables.md`
2. Check transaction isolation levels and locking behavior
3. Check replication configuration from `replication.md`
4. Check stored object creation from `stored-objects.md`

## MySQL 8.4 Key Changes

**Removed Features:**
- `utf8` (3-byte) deprecated, use `utf8mb4`
- ZEROFILL and display width (M) for integers deprecated
- Legacy replication terminology (MASTER/SLAVE replaced with SOURCE/REPLICA)
- `query_cache` removed

**New Features:**
- JSON functions enhanced
- Window functions fully supported
- LATERAL derived tables (8.0.14+)
- Multi-valued indexes for JSON arrays
- Improved hash join optimization
- Instant ALTER TABLE for some operations

**Default Changes:**
- Default character set: utf8mb4
- Default collation: utf8mb4_0900_ai_ci
- Default authentication: caching_sha2_password

## Common Constraint Checklist

Before generating MySQL SQL, verify:

1. **Identifiers**: Max 64 chars, must quote reserved words with backticks
2. **Primary Keys**: Required for partitioned tables, must include partition key
3. **Foreign Keys**: Same column types on both sides, InnoDB only
4. **Data Types**: utf8mb4 for Unicode, DECIMAL for exact numeric, TIMESTAMP limited to 2038
5. **String Length**: VARCHAR limited by row size (65,535 bytes total)
6. **Index Length**: Max 3072 bytes key length (InnoDB)
7. **AUTO_INCREMENT**: One per table, must be primary key part
8. **NULL Handling**: UNIQUE allows one NULL, PRIMARY KEY cannot be NULL

## Reference Loading Guide

Read specific reference files based on your task:

```
For syntax validation:        Read references/language-structure.md
For type selection:           Read references/data-types.md
For function usage:           Read references/functions-operators.md
For table creation:           Read references/ddl-dml.md
For query tuning:             Read references/innodb-system-tables.md
For replication setup:        Read references/replication.md
For large table design:       Read references/partitioning.md
For stored routines:          Read references/stored-objects.md
For charset issues:           Read references/character-sets.md
```

## Error Prevention Tips

**Common MySQL Errors:**

1. **ERROR 1054 Unknown column**: Check column exists, verify alias usage
2. **ERROR 1064 Syntax error**: Check reserved words, quoting, statement structure
3. **ERROR 1071 Specified key too long**: Check index length vs charset bytes
4. **ERROR 1118 Row size too large**: Check total column bytes (65,535 limit)
5. **ERROR 1215 Cannot add foreign key**: Check column types match, InnoDB engine
6. **ERROR 1292 Incorrect datetime value**: Check date format, SQL mode settings
7. **ERROR 1366 Incorrect string value**: Check character set compatibility

## When to Use This Skill

Invoke this skill when:
- Writing or reviewing MySQL-specific SQL code
- Debugging MySQL syntax or constraint errors
- Designing MySQL database schemas
- Implementing MySQL features (partitioning, replication, stored objects)
- Comparing MySQL syntax with other databases (PostgreSQL, GaussDB)
- Creating MySQL test cases or validation queries
- Generating MySQL-compatible SQL for testing frameworks (like SQLancer)

## Integration with SQLancer

This skill is particularly useful for SQLancer-related MySQL work:
- Generate valid MySQL test queries
- Understand MySQL syntax constraints for oracle generation
- Validate MySQL-specific expressions and predicates
- Check MySQL error handling and expected behaviors
- Compare MySQL behavior with other database targets

## testing/ Directory (Test Design Knowledge Base)

> Bridges syntax (`references/`) with test design. Start from `testing/scenario-generation-guide.md`.

- `testing/README.md` — Four-layer model overview & domain index
- `testing/scenario-generation-guide.md` — Syntax×factor×EC combination methodology (breadth pairwise + depth full EC), correctness guardrails, end-to-end examples
- `testing/domains/` — 19 feature domains (storage-engine / innodb-locking / charset-collation / binlog-replication / json / datatypes / indexing / query-optimization / mvcc-concurrency / type-conversion / ddl-dml-concurrency / data-integrity / crash-recovery / privilege / functions-operators / partitioning / compound-statements / catalog-views / connection-lifecycle)
- `testing/factors/` — 25 cross-domain factors (21 adapted from pg183 + storage-engine / binlog-format / charset-collation / index-type)
- `testing/equivalence-classes/` — Dual system: `sqlstate-expectation` (MySQL error code double-track: SQLSTATE + MySQL error number, A tolerate/B watch/C tool) + `metamorphic-relations` (MR1–MR18, incl. MySQL-specific MR17 storage-engine / MR18 charset)
- `testing/version-delta/mysql84-changelog.md` — MySQL 8.0→8.4 feature/behavior changes → test focus
- `testing/oracle-mapping.md` — MySQL oracle × domain × factor matrix + dangerous combos
- `testing/ec-generation-strategy.md` — EC→generator sampling (boundary±1/weighted/error-directed/special-value/MR-pair)
- `testing/coverage-measurement.md` — Coverage measurement (5 dims + mutation score + fuzzer feedback)
- `testing/known-bugs.md` — 21 known MySQL bug cases (regression seed bank)
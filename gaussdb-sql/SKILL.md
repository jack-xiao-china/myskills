---
name: gaussdb-sql
description: Use when writing, validating, or generating SQL for GaussDB/openGauss databases. Covers DDL, DML, DCL, functions, stored procedures, data types, and syntax validation.
type: reference
---

# GaussDB SQL Reference

## Overview

Comprehensive reference for GaussDB/openGauss SQL syntax. Provides quick lookup for:
- Syntax validation and correction
- SQL use case generation
- Feature testing patterns
- Data type and function reference

**Documentation Source:** `D:\Jack.Xiao\dbtools\docs\docs-master-docs\docs-master-docs\docs\en\sql_reference`

## Quick Navigation

| Category | Reference File | Use Case |
|----------|---------------|----------|
| Data Types | [data-types.md](data-types.md) | Column definition, type conversion |
| DDL Syntax | [ddl-syntax.md](ddl-syntax.md) | CREATE/ALTER/DROP objects |
| DML Syntax | [dml-syntax.md](dml-syntax.md) | INSERT/UPDATE/DELETE/SELECT |
| Functions | [functions.md](functions.md) | Built-in functions, operators |
| Stored Procedures | [stored-procedures.md](stored-procedures.md) | PL/pgSQL, packages, cursors |
| Keywords | [keywords.md](keywords-ref.md) | Reserved words, identifier rules |

## Syntax Format Notation

| Symbol | Meaning |
|--------|---------|
| `[ ]` | Optional item |
| `...` | Preceding element can repeat |
| `[ x | y ]` | Optional: select one or none |
| `{ x | y }` | Required: select exactly one |
| `[ x | y ] [ ... ]` | Multiple or none, space-separated |
| `[ x | y ] [ ,... ]` | Multiple or none, comma-separated |
| `{ x | y } [ ... ]` | At least one, space-separated |
| `{ x | y } [ ,... ]` | At least one, comma-separated |

## Common Validation Tasks

### Syntax Validation Workflow

```dot
digraph validation_flow {
    "Receive SQL statement" [shape=doublecircle];
    "Identify statement type" [shape=box];
    "DDL?" [shape=diamond];
    "DML?" [shape=diamond];
    "DCL?" [shape=diamond];
    "Check DDL syntax" [shape=box];
    "Check DML syntax" [shape=box];
    "Check DCL syntax" [shape=box];
    "Validate data types" [shape=box];
    "Validate functions" [shape=box];
    "Report issues" [shape=box];

    "Receive SQL statement" -> "Identify statement type";
    "Identify statement type" -> "DDL?";
    "DDL?" -> "Check DDL syntax" [label="yes"];
    "DDL?" -> "DML?" [label="no"];
    "DML?" -> "Check DML syntax" [label="yes"];
    "DML?" -> "DCL?" [label="no"];
    "DCL?" -> "Check DCL syntax" [label="yes"];
    "DCL?" -> "Report issues" [label="unknown"];
    "Check DDL syntax" -> "Validate data types";
    "Check DML syntax" -> "Validate functions";
    "Check DCL syntax" -> "Report issues";
    "Validate data types" -> "Report issues";
    "Validate functions" -> "Report issues";
}
```

### Common Syntax Errors

| Error Type | Example | Fix |
|------------|---------|-----|
| Reserved keyword as identifier | `CREATE TABLE select (...)` | Use quoted identifier: `"select"` |
| Invalid data type | `col VARCHAR2(100)` | Use GaussDB type: `col VARCHAR(100)` |
| Missing schema qualification | `SELECT * FROM table` | `SELECT * FROM schema.table` |
| Invalid function name | `DATEDIFF(...)` | Check: GaussDB uses different date functions |

## Feature Testing Patterns

### DDL Test Template

```sql
-- Create test table
CREATE TABLE test_schema.test_table (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Verify creation
SELECT * FROM pg_tables WHERE tablename = 'test_table';

-- Cleanup
DROP TABLE test_schema.test_table;
```

### DML Test Template

```sql
-- Insert test
INSERT INTO test_table (id, name) VALUES (1, 'test');

-- Update test
UPDATE test_table SET name = 'updated' WHERE id = 1;

-- Select test
SELECT * FROM test_table WHERE id = 1;

-- Delete test
DELETE FROM test_table WHERE id = 1;
```

## Key GaussDB Features

### Supported Data Types (Quick Reference)

| Category | Types |
|----------|-------|
| Numeric | INTEGER, BIGINT, SMALLINT, DECIMAL, NUMERIC, REAL, DOUBLE |
| Character | CHAR, VARCHAR, TEXT, BPCHAR |
| Date/Time | DATE, TIME, TIMESTAMP, TIMESTAMPTZ, INTERVAL |
| Boolean | BOOLEAN |
| Binary | BYTEA |
| JSON | JSON, JSONB |
| UUID | UUID |
| Network | INET, CIDR, MACADDR |
| Array | type[] (e.g., INTEGER[]) |
| Range | int4range, numrange, tsrange, tstzrange, daterange |

### Reserved Keywords (Partial List)

**Cannot use as identifiers without quotes:**
- ALL, AND, ANY, AS, ASC, BETWEEN, CASE, CAST
- CREATE, DEFAULT, DELETE, DESC, DISTINCT, DROP
- EXCEPT, EXISTS, FROM, GROUP, HAVING, IN, INSERT
- INTO, IS, JOIN, LIKE, LIMIT, NOT, NULL, OR, ORDER
- SELECT, SET, TABLE, THEN, UNION, UPDATE, VALUES
- WHERE, WITH

**See [keywords-ref.md](keywords-ref.md) for complete list.**

## Common Tasks

### Task: Validate CREATE TABLE Syntax

1. Check table name format (max 63 chars, no reserved keywords)
2. Validate column data types
3. Check constraint syntax (PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK)
4. Verify partition syntax if used

### Task: Generate Test SQL

1. Identify operation type (DDL/DML/DCL)
2. Use appropriate template
3. Adjust for specific features (partitioning, indexing)
4. Add cleanup statements

### Task: Check Function Compatibility

1. Look up function in [functions.md](functions.md)
2. Check parameter types
3. Verify return type
4. Check for GaussDB-specific syntax differences

## When NOT to Use

- MySQL-specific syntax (use mysql8-skill instead)
- PostgreSQL-specific syntax (use pg183-SQL-skill instead)
- Non-SQL operations (DDL tool calls, connection management)

## Related Skills

- `mysql8-skill` - MySQL 8.4 syntax
- `pg183-SQL-skill` - PostgreSQL 18.3 syntax
- `superpowers:gaussdb-m-compatibility` - GaussDB M-Compatibility mode
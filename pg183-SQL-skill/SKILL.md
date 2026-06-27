---
name: pg183-SQL-skill
description: Use when working with PostgreSQL 18.3 SQL syntax, generating SQL queries, designing tests, or verifying SQL correctness. Reference skill for PostgreSQL 18.3 official SQL command documentation with progressive disclosure.
---

# PostgreSQL 18.3 SQL Syntax Reference Skill

## Overview

This skill provides a comprehensive reference for PostgreSQL 18.3 SQL syntax, following the official documentation classification at https://www.postgresql.org/docs/18/sql.html. Use this for SQL generation, syntax verification, and test design.

**Core Principle**: Strict adherence to PostgreSQL 18.3 documentation classification. No arbitrary additions or deletions.

## When to Use

- Generating PostgreSQL SQL queries
- Verifying SQL syntax correctness
- Designing SQL-based tests
- Checking syntax constraints and limitations
- Referencing boundary value constraints

## SQL Command Classification (PostgreSQL 18.3 Official)

PostgreSQL 18.3 documentation organizes SQL commands alphabetically. For progressive disclosure, commands are grouped by functional category:

### 1. Transaction Control Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `ABORT` | Abort current transaction | Identical to ROLLBACK (historical) |
| `BEGIN` | Start a transaction block | Must be followed by COMMIT/ROLLBACK |
| `COMMIT` | Commit current transaction | Cannot commit inside subtransaction |
| `COMMIT PREPARED` | Commit prepared transaction | Requires max_prepared_transactions > 0 |
| `END` | Commit current transaction | Same as COMMIT |
| `ROLLBACK` | Abort current transaction | Discards all updates |
| `ROLLBACK PREPARED` | Rollback prepared transaction | Requires transaction identifier |
| `ROLLBACK TO SAVEPOINT` | Rollback to savepoint | Savepoint must exist |
| `SAVEPOINT` | Define savepoint | Only inside transaction block |
| `START TRANSACTION` | Start transaction | Same as BEGIN |
| `SET TRANSACTION` | Set transaction characteristics | Must be first statement in transaction |
| `PREPARE TRANSACTION` | Prepare transaction for later commit | Requires max_prepared_transactions |

### 2. Data Query Commands (DQL)
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `SELECT` | Query data from tables | See select-syntax.md for details |
| `SELECT INTO` | Create table from query result | Creates a new table |
| `VALUES` | Compute row values | Returns a result set |
| `FETCH` | Retrieve rows from cursor | Cursor must be opened |
| `EXPLAIN` | Show execution plan | Does not execute query |
| `MOVE` | Move cursor position | Without retrieving rows |

### 3. Data Modification Commands (DML)
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `INSERT` | Insert new rows | Column count must match values |
| `UPDATE` | Modify existing rows | WHERE clause optional (affects all if omitted) |
| `DELETE` | Remove rows | WHERE clause optional (deletes all if omitted) |
| `MERGE` | Insert, update, or delete conditionally | Since PG15; enhanced in PG18 (RETURNING OLD/NEW, WHEN NOT MATCHED BY SOURCE) |
| `COPY` | Transfer data | File permissions required |
| `TRUNCATE` | Empty table | Faster than DELETE, transaction-safe (rolls back if tx aborts), not MVCC-safe |

### 4. Schema Definition Commands (DDL)
| Category | Commands |
|----------|----------|
| **Database** | `CREATE DATABASE`, `ALTER DATABASE`, `DROP DATABASE` |
| **Table** | `CREATE TABLE`, `CREATE TABLE AS`, `ALTER TABLE`, `DROP TABLE` |
| **Tablespace** | `CREATE TABLESPACE`, `ALTER TABLESPACE`, `DROP TABLESPACE` |
| **View** | `CREATE VIEW`, `ALTER VIEW`, `DROP VIEW` |
| **Materialized View** | `CREATE MATERIALIZED VIEW`, `ALTER MATERIALIZED VIEW`, `DROP MATERIALIZED VIEW`, `REFRESH MATERIALIZED VIEW` |
| **Index** | `CREATE INDEX`, `ALTER INDEX`, `DROP INDEX`, `REINDEX` |
| **Sequence** | `CREATE SEQUENCE`, `ALTER SEQUENCE`, `DROP SEQUENCE` |
| **Domain** | `CREATE DOMAIN`, `ALTER DOMAIN`, `DROP DOMAIN` |
| **Type** | `CREATE TYPE`, `ALTER TYPE`, `DROP TYPE` |
| **Schema** | `CREATE SCHEMA`, `ALTER SCHEMA`, `DROP SCHEMA` |
| **Function/Procedure** | `CREATE FUNCTION`, `CREATE PROCEDURE`, `ALTER FUNCTION`, `ALTER PROCEDURE`, `DROP FUNCTION`, `DROP PROCEDURE` |
| **Aggregate** | `CREATE AGGREGATE`, `ALTER AGGREGATE`, `DROP AGGREGATE` |
| **Operator** | `CREATE OPERATOR`, `ALTER OPERATOR`, `DROP OPERATOR` |
| **Operator Class** | `CREATE OPERATOR CLASS`, `ALTER OPERATOR CLASS`, `DROP OPERATOR CLASS` |
| **Operator Family** | `CREATE OPERATOR FAMILY`, `ALTER OPERATOR FAMILY`, `DROP OPERATOR FAMILY` |
| **Trigger** | `CREATE TRIGGER`, `ALTER TRIGGER`, `DROP TRIGGER` |
| **Rule** | `CREATE RULE`, `ALTER RULE`, `DROP RULE` |
| **Constraint** | Defined within CREATE/ALTER TABLE |
| **Collation** | `CREATE COLLATION`, `ALTER COLLATION`, `DROP COLLATION` |
| **Conversion** | `CREATE CONVERSION`, `ALTER CONVERSION`, `DROP CONVERSION` |
| **Cast** | `CREATE CAST`, `DROP CAST` |
| **Statistics** | `CREATE STATISTICS`, `ALTER STATISTICS`, `DROP STATISTICS` |
| **Policy** | `CREATE POLICY`, `ALTER POLICY`, `DROP POLICY` |

### 5. Foreign Data Commands
| Category | Commands |
|----------|----------|
| **Foreign Data Wrapper** | `CREATE FOREIGN DATA WRAPPER`, `ALTER FOREIGN DATA WRAPPER`, `DROP FOREIGN DATA WRAPPER` |
| **Foreign Server** | `CREATE SERVER`, `ALTER SERVER`, `DROP SERVER` |
| **Foreign Table** | `CREATE FOREIGN TABLE`, `ALTER FOREIGN TABLE`, `DROP FOREIGN TABLE` |
| **User Mapping** | `CREATE USER MAPPING`, `ALTER USER MAPPING`, `DROP USER MAPPING` |
| **Import** | `IMPORT FOREIGN SCHEMA` |

### 6. Replication Commands
| Category | Commands |
|----------|----------|
| **Publication** | `CREATE PUBLICATION`, `ALTER PUBLICATION`, `DROP PUBLICATION` |
| **Subscription** | `CREATE SUBSCRIPTION`, `ALTER SUBSCRIPTION`, `DROP SUBSCRIPTION` |

### 7. Security/Access Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `GRANT` | Grant privileges | Must have GRANT OPTION |
| `REVOKE` | Remove privileges | Must have privilege to revoke |
| `ALTER DEFAULT PRIVILEGES` | Modify default privileges | Schema-scoped |
| `CREATE ROLE` | Create database role | Superuser for superuser role |
| `ALTER ROLE` | Modify role attributes | Must have CREATE ROLE privilege |
| `DROP ROLE` | Remove role | Cannot drop role with dependencies |
| `CREATE USER` | Create user (role with LOGIN) | Same as CREATE ROLE with LOGIN |
| `ALTER USER` | Modify user | Same as ALTER ROLE |
| `DROP USER` | Remove user | Same as DROP ROLE |
| `CREATE GROUP` | Create group (role without LOGIN) | Same as CREATE ROLE |
| `ALTER GROUP` | Modify group | Same as ALTER ROLE |
| `DROP GROUP` | Remove group | Same as DROP ROLE |
| `SECURITY LABEL` | Set security label | Requires security label provider |

### 8. Extension/System Commands
| Category | Commands |
|----------|----------|
| **Extension** | `CREATE EXTENSION`, `ALTER EXTENSION`, `DROP EXTENSION` |
| **Event Trigger** | `CREATE EVENT TRIGGER`, `ALTER EVENT TRIGGER`, `DROP EVENT TRIGGER` |
| **Access Method** | `CREATE ACCESS METHOD`, `DROP ACCESS METHOD` |
| **Language** | `CREATE LANGUAGE`, `ALTER LANGUAGE`, `DROP LANGUAGE` |
| **Large Object** | `ALTER LARGE OBJECT` |
| **Transform** | `CREATE TRANSFORM`, `DROP TRANSFORM` |
| **Text Search** | `CREATE TEXT SEARCH CONFIGURATION`, `ALTER TEXT SEARCH CONFIGURATION`, `DROP TEXT SEARCH CONFIGURATION`, `CREATE TEXT SEARCH DICTIONARY`, `ALTER TEXT SEARCH DICTIONARY`, `DROP TEXT SEARCH DICTIONARY`, `CREATE TEXT SEARCH PARSER`, `ALTER TEXT SEARCH PARSER`, `DROP TEXT SEARCH PARSER`, `CREATE TEXT SEARCH TEMPLATE`, `ALTER TEXT SEARCH TEMPLATE`, `DROP TEXT SEARCH TEMPLATE` |

### 9. Session/Environment Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `SET` | Set parameter value | Session or local scope |
| `RESET` | Reset parameter to default | All or specific parameter |
| `SHOW` | Show parameter value | Returns result set |
| `SET CONSTRAINTS` | Set constraint mode | IMMEDIATE or DEFERRED |
| `SET ROLE` | Set current role | Role must be member |
| `SET SESSION AUTHORIZATION` | Set session user | Superuser for other users |
| `LISTEN` | Listen for notification | Channel name required |
| `NOTIFY` | Send notification | Channel name required |
| `UNLISTEN` | Stop listening | Channel name or ALL |

### 10. Maintenance Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `ANALYZE` | Collect statistics | Can be table-specific |
| `VACUUM` | Reclaim storage | Cannot run in transaction |
| `REINDEX` | Rebuild index | Can be concurrent |
| `CLUSTER` | Cluster table | Orders by index |
| `CHECKPOINT` | Force checkpoint | Superuser only |
| `LOAD` | Load shared library | Library must exist |

### 11. Prepared Statement Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `PREPARE` | Create prepared statement | Statement name required |
| `EXECUTE` | Execute prepared statement | Parameters must match |
| `DEALLOCATE` | Remove prepared statement | Statement must exist |

### 12. Cursor Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `DECLARE` | Define cursor | WITH HOLD for persistent |
| `CLOSE` | Close cursor | Cursor must be open |
| `FETCH` | Retrieve from cursor | Direction specified |
| `MOVE` | Move cursor position | Without fetching |

### 13. Procedural Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `CALL` | Call procedure | Procedure must exist |
| `DO` | Execute anonymous code block | Language must be installed |

### 14. System Administration Commands
| Command | Purpose | Key Constraints |
|---------|---------|-----------------|
| `ALTER SYSTEM` | Change system parameter | Requires restart for some |
| `DISCARD` | Discard session state | ALL, PLANS, SEQUENCES, TEMP |
| `REASSIGN OWNED` | Change ownership | Role must exist |
| `DROP OWNED` | Remove owned objects | Cascade behavior |

## Quick Reference: Complete Command List (Alphabetical)

```
ABORT                ALTER AGGREGATE       ALTER COLLATION       ALTER CONVERSION
ALTER DATABASE       ALTER DEFAULT         ALTER DOMAIN          ALTER EVENT TRIGGER
ALTER EXTENSION      ALTER FOREIGN         ALTER FOREIGN TABLE   ALTER FUNCTION
ALTER GROUP          ALTER INDEX           ALTER LANGUAGE        ALTER LARGE OBJECT
ALTER MATERIALIZED   ALTER OPERATOR        ALTER OPERATOR CLASS  ALTER OPERATOR FAMILY
ALTER POLICY         ALTER PROCEDURE       ALTER PUBLICATION     ALTER ROLE
ALTER ROUTINE        ALTER RULE            ALTER SCHEMA          ALTER SEQUENCE
ALTER SERVER         ALTER STATISTICS      ALTER SUBSCRIPTION    ALTER SYSTEM
ALTER TABLE          ALTER TABLESPACE      ALTER TEXT SEARCH     ALTER TRIGGER
ALTER TYPE           ALTER USER            ALTER USER MAPPING    ALTER VIEW
ANALYZE              BEGIN                 CALL                  CHECKPOINT
CLOSE                CLUSTER               COMMENT               COMMIT
COMMIT PREPARED      COPY                  CREATE ACCESS METHOD  CREATE AGGREGATE
CREATE CAST          CREATE COLLATION      CREATE CONVERSION     CREATE DATABASE
CREATE DOMAIN        CREATE EVENT TRIGGER  CREATE EXTENSION      CREATE FOREIGN
CREATE FOREIGN TABLE CREATE FUNCTION       CREATE GROUP          CREATE INDEX
CREATE LANGUAGE      CREATE MATERIALIZED   CREATE OPERATOR       CREATE OPERATOR CLASS
CREATE OPERATOR      CREATE POLICY         CREATE PROCEDURE      CREATE PUBLICATION
CREATE ROLE          CREATE RULE           CREATE SCHEMA         CREATE SEQUENCE
CREATE SERVER        CREATE STATISTICS     CREATE SUBSCRIPTION   CREATE TABLE
CREATE TABLE AS      CREATE TABLESPACE     CREATE TEXT SEARCH    CREATE TRANSFORM
CREATE TRIGGER       CREATE TYPE           CREATE USER           CREATE USER MAPPING
CREATE VIEW          DEALLOCATE            DECLARE               DELETE
DISCARD              DO                    DROP ACCESS METHOD    DROP AGGREGATE
DROP CAST            DROP COLLATION        DROP CONVERSION       DROP DATABASE
DROP DOMAIN          DROP EVENT TRIGGER    DROP EXTENSION        DROP FOREIGN
DROP FOREIGN TABLE   DROP FUNCTION         DROP GROUP            DROP INDEX
DROP LANGUAGE        DROP MATERIALIZED     DROP OPERATOR         DROP OPERATOR CLASS
DROP OPERATOR        DROP OWNED            DROP POLICY           DROP PROCEDURE
DROP PUBLICATION     DROP ROLE             DROP ROUTINE          DROP RULE
DROP SCHEMA          DROP SEQUENCE         DROP SERVER           DROP STATISTICS
DROP SUBSCRIPTION    DROP TABLE            DROP TABLESPACE       DROP TEXT SEARCH
DROP TRANSFORM       DROP TRIGGER          DROP TYPE             DROP USER
DROP USER MAPPING    DROP VIEW             END                   EXECUTE
EXPLAIN              FETCH                 GRANT                 IMPORT FOREIGN SCHEMA
INSERT               LISTEN                LOAD                  LOCK
MERGE                MOVE                  NOTIFY                PREPARE
PREPARE TRANSACTION  REASSIGN OWNED        REFRESH MATERIALIZED  REINDEX
RELEASE SAVEPOINT    RESET                 REVOKE                ROLLBACK
ROLLBACK PREPARED    ROLLBACK TO SAVEPOINT SAVEPOINT             SECURITY LABEL
SELECT               SELECT INTO           SET                   SET CONSTRAINTS
SET ROLE             SET SESSION           SET TRANSACTION       SHOW
START TRANSACTION    TRUNCATE              UNLISTEN              UPDATE
VACUUM               VALUES
```

## Key Syntax Constraints

### Identifier Limits
- **Maximum identifier length**: 63 bytes (NAMEDATALEN - 1)
- **Valid characters**: Letters, digits, underscores
- **Case sensitivity**: Unquoted identifiers are case-insensitive (folded to lowercase)
- **Quoted identifiers**: Preserve case, can contain special characters

### Name Length Limits
| Object Type | Maximum Length |
|-------------|---------------|
| Database name | 63 bytes |
| Role name | 63 bytes |
| Table name | 63 bytes |
| Column name | 63 bytes |
| Index name | 63 bytes |
| Constraint name | 63 bytes |
| Function name | 63 bytes |

### Numeric Limits
| Type | Range |
|------|-------|
| `smallint` | -32768 to +32767 |
| `integer` | -2147483648 to +2147483647 |
| `bigint` | -9223372036854775808 to +9223372036854775807 |
| `decimal/numeric` | Up to 131072 digits before decimal point; up to 16383 digits after |
| `real` | 6 decimal digits precision |
| `double precision` | 15 decimal digits precision |

### String Limits
| Type | Maximum Length |
|------|---------------|
| `character(n)` | n characters (padded) |
| `character varying(n)` | n characters |
| `text` | Unlimited (1GB max in practice) |
| `char` | 1 character |

### Array Limits
- **Maximum dimensions**: 6
- **Maximum elements**: Limited by memory

### Transaction Limits
- **Maximum nested subtransactions**: Limited by memory (practical limit ~1000)
- **Prepared transactions**: max_prepared_transactions setting

### Query Limits
- **Maximum columns in result**: Limited by memory
- **Maximum tables in query**: Limited by memory
- **Maximum JOIN depth**: Limited by memory
- **Maximum subquery nesting**: Limited by memory

## Official Documentation Reference

For detailed syntax of each command, refer to:
- **PostgreSQL 18.3 Documentation**: https://www.postgresql.org/docs/18/sql.html
- **Local PDF Reference**: D:\Jack.Xiao\dbtools\docs\postgresql-18.3-doc-A4.pdf

## Common Mistakes

| Mistake | Correct Approach |
|---------|-----------------|
| Using reserved words as identifiers without quotes | Quote identifiers: `"select"` |
| Exceeding identifier length limits | Use shorter names or abbreviations |
| Mixing quoted and unquoted identifier cases | Consistent quoting strategy |
| Omitting WHERE clause in UPDATE/DELETE | Always include WHERE unless intentional |
| Using MERGE without proper conditions | Ensure ON clause covers all cases |
| Ignoring transaction isolation effects | Consider READ COMMITTED vs REPEATABLE READ |

## Progressive Disclosure Usage

When using this skill:

1. **First level**: Check command category to find relevant commands
2. **Second level**: Review quick reference table for syntax summary
3. **Third level**: Consult constraint limits for boundary values
4. **Fourth level**: Reference official documentation for complete syntax
5. **Fifth level**: Search local PDF for detailed examples and notes

## Important Notes

- **Strict Adherence**: Only use PostgreSQL 18.3 documented syntax
- **No Extensions**: Do not add commands not in official documentation
- **Boundary Values**: Always check limits before generating SQL
- **Constraint Checks**: Verify all constraints are satisfied
- **Official Source**: https://www.postgresql.org/docs/18/index.html is authoritative

## See Also

### references/ Directory (Detailed Syntax by Category) — 20 files, 183/183 commands covered
- `select-syntax.md` - Data Query Language (SELECT, SELECT INTO, VALUES, EXPLAIN)
- `transaction-control.md` - Transaction control (BEGIN, COMMIT, ROLLBACK, SAVEPOINT, ABORT, END, SET CONSTRAINTS, two-phase)
- `data-modification.md` - Data modification (INSERT, UPDATE, DELETE, MERGE, COPY, TRUNCATE)
- `table-definition.md` - Table DDL (CREATE/ALTER/DROP TABLE, CREATE TABLE AS)
- `view-sequence.md` - Relation DDL (CREATE/ALTER/DROP VIEW, MATERIALIZED VIEW, REFRESH, SEQUENCE)
- `index-definition.md` - Index DDL (CREATE/ALTER/DROP INDEX, REINDEX)
- `type-definition.md` - Type DDL (CREATE/ALTER/DROP TYPE, DOMAIN, CAST)
- `object-definition.md` - Object DDL (FUNCTION/PROCEDURE/AGGREGATE/ROUTINE/OPERATOR/OPERATOR CLASS+FAMILY/TRIGGER/RULE/COLLATION/CONVERSION/TRANSFORM and ALTER/DROP)
- `security-access.md` - Security (GRANT, REVOKE, ROLE/USER/GROUP, POLICY, ALTER DEFAULT PRIVILEGES, SECURITY LABEL)
- `maintenance.md` - Maintenance (ANALYZE, VACUUM, REINDEX, CLUSTER, CHECKPOINT, LOCK)
- `database-admin.md` - Database admin (CREATE/ALTER/DROP DATABASE, SCHEMA, TABLESPACE, STATISTICS, COMMENT)
- `session-environment.md` - Session (SET, RESET, SHOW, SET ROLE, SET SESSION AUTHORIZATION, LISTEN, NOTIFY, UNLISTEN, DISCARD, LOAD)
- `cursor.md` - Cursor (DECLARE, CLOSE, FETCH, MOVE)
- `prepared-statement.md` - Prepared statements (PREPARE, EXECUTE, DEALLOCATE)
- `procedural.md` - Procedural (CALL, DO)
- `foreign-data.md` - Foreign data (FDW, SERVER, FOREIGN TABLE, USER MAPPING, IMPORT FOREIGN SCHEMA)
- `replication.md` - Replication (CREATE/ALTER/DROP PUBLICATION, SUBSCRIPTION)
- `text-search.md` - Text search (CREATE/ALTER/DROP TEXT SEARCH CONFIGURATION/DICTIONARY/PARSER/TEMPLATE)
- `extension-system.md` - Extension/system (EXTENSION, EVENT TRIGGER, ACCESS METHOD, LANGUAGE, ALTER LARGE OBJECT)
- `system-admin.md` - System admin (ALTER SYSTEM, REASSIGN OWNED, DROP OWNED)

### testing/ Directory (Test Design Knowledge Base)
> Bridges syntax (references/) with test design. Start from `testing/scenario-generation-guide.md`.
- `testing/README.md` - Four-layer model overview & domain index
- `testing/domains/` - 20 behavior domains + 1 index (mvcc-concurrency): 13 doc-driven + 4 risk-driven (query-optimization / crash-recovery / ddl-dml-concurrency / data-integrity) + 3 mvcc split (transaction-isolation / locking-deadlock / concurrent-write-conflict) + catalog-views
- `testing/factors/` - 21 cross-domain factors (8 original + P0 five: data-volume / data-distribution / statement-complexity / transaction-state / input-validity + P2 six: numeric-precision / text-encoding / timestamp-timezone / lock-mode / predicate-shape / join-shape + concurrency-degree + schema-evolution)
- `testing/equivalence-classes/` - 2 files: `sqlstate-expectation.md` (SQLSTATE A tolerate / B watch / C tool) + `metamorphic-relations.md` (MR1–MR16)
- `testing/cross-cutting/error-codes.md` - SQLSTATE classification master table (cross-cutting layer)
- `testing/version-delta/pg18-changelog.md` - PG18 feature/behavior changes → test focus
- Execution design bridges (root-level strategy files): `scenario-generation-guide.md` + `oracle-mapping.md` + `ec-generation-strategy.md` + `coverage-measurement.md` + `known-bugs.md`
# Index Definition Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-createindex.html

---

## CREATE INDEX

**Purpose**: Define a new index

### Synopsis
```sql
CREATE [ UNIQUE ] INDEX [ CONCURRENTLY ] [ [ IF NOT EXISTS ] name ]
    ON [ ONLY ] table_name [ USING method ]
    ( { column_name | ( expression ) } [ COLLATE collation ]
        [ opclass [ ( opclass_parameter = value [, ... ] ) ] ]
        [ ASC | DESC ] [ NULLS { FIRST | LAST } ] [, ...] )
    [ INCLUDE ( column_name [, ...] ) ]
    [ NULLS [ NOT ] DISTINCT ]
    [ WITH ( storage_parameter [= value] [, ... ] ) ]
    [ TABLESPACE tablespace_name ]
    [ WHERE predicate ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `UNIQUE` | Check for duplicate values; error if duplicates exist |
| `CONCURRENTLY` | Build without locking out writes (slower but allows concurrent operations) |
| `IF NOT EXISTS` | Don't error if index already exists |
| `name` | Index name (omitted: PostgreSQL generates from table + column) |
| `ONLY` | Don't recurse to partitions |
| `table_name` | Table to index (can be schema-qualified) |
| `method` | Index method: btree (default), hash, gist, spgist, gin, brin |
| `column_name` | Column to index |
| `expression` | Expression-based index (must be immutable) |
| `collation` | Collation for the index |
| `opclass` | Operator class name |
| `ASC/DESC` | Sort order (default: ASC) |
| `NULLS FIRST/LAST` | NULL ordering (default: FIRST for DESC, LAST for ASC) |
| `NULLS DISTINCT/NOT DISTINCT` | Whether NULLs are distinct in unique index (default: DISTINCT) |
| `INCLUDE` | Non-key columns for index-only scans |
| `TABLESPACE` | Tablespace for index storage |
| `WHERE predicate` | Partial index condition |

### Index Methods
| Method | Description | Use Case |
|--------|-------------|----------|
| `btree` | B-tree index (default) | Equality and range queries, sorting |
| `hash` | Hash index | Equality queries only |
| `gist` | Generalized Search Tree | Geometric, full-text, custom types |
| `spgist` | Space-partitioned GiST | Similar to GiST, different internal structure |
| `gin` | Generalized Inverted Index | Arrays, full-text, JSONB |
| `brin` | Block Range Index | Very large tables, correlated data |

### Storage Parameters
| Method | Parameter | Description |
|--------|-----------|-------------|
| B-tree, hash, GiST, SP-GiST | `fillfactor` | Page fill percentage (10-100, default: 90) |
| B-tree | `deduplicate_items` | Enable deduplication (default: ON) |
| GiST | `buffering` | Buffered build: OFF, ON, AUTO (default: AUTO) |
| GIN | `fastupdate` | Enable fast update (default: ON) |
| GIN | `gin_pending_list_limit` | Pending list size in KB |
| BRIN | `pages_per_range` | Blocks per range (default: 128) |
| BRIN | `autosummarize` | Auto-summarize (default: OFF) |

### Key Constraints
- Functions/operators in index definition must be **immutable**
- Expression indexes: expression cannot contain subqueries or aggregates
- Partial index WHERE clause: cannot contain subqueries or aggregates
- Unique index on partitioned table: must include partition key columns
- CONCURRENTLY: cannot be used in transaction block
- INCLUDE columns: B-tree, GiST, SP-GiST only; expressions not supported

---

## ALTER INDEX

**Purpose**: Change the definition of an index

### Synopsis
```sql
ALTER INDEX [ IF EXISTS ] name RENAME TO new_name
ALTER INDEX [ IF EXISTS ] name SET TABLESPACE tablespace_name
ALTER INDEX name ATTACH PARTITION index_name
ALTER INDEX name DETACH PARTITION index_name [ CONCURRENTLY ]
ALTER INDEX [ IF EXISTS ] name DEPENDS ON EXTENSION extension_name
ALTER INDEX [ IF EXISTS ] name SET ( storage_parameter [= value] [, ... ] )
ALTER INDEX [ IF EXISTS ] name RESET ( storage_parameter [, ... ] )
ALTER INDEX ALL IN TABLESPACE name [ OWNED BY role_name [, ... ] ]
    SET TABLESPACE new_tablespace [ NOWAIT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if index doesn't exist |
| `name` | Index name to alter |
| `new_name` | New name for the index |
| `tablespace_name` | Target tablespace |
| `index_name` | Partition index name |
| `extension_name` | Extension the index depends on |
| `storage_parameter` | Storage parameter to set/reset |

### Key Constraints
- RENAME requires exclusive lock on the index
- SET TABLESPACE requires exclusive lock
- ATTACH PARTITION: index must match parent's definition
- Cannot change index method after creation

---

## DROP INDEX

**Purpose**: Remove an index

### Synopsis
```sql
DROP INDEX [ CONCURRENTLY ] [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `CONCURRENTLY` | Drop without locking out writes |
| `IF EXISTS` | Don't error if index doesn't exist |
| `name` | Index name to drop |
| `CASCADE` | Automatically drop dependent objects |
| `RESTRICT` | Refuse if dependent objects exist (default) |

### Key Constraints
- CONCURRENTLY: cannot be used in transaction block
- Must own the index or have DROP privilege

---

## REINDEX

**Purpose**: Rebuild indexes

### Synopsis
```sql
REINDEX [ ( option [, ...] ) ] { INDEX | TABLE | SCHEMA } [ CONCURRENTLY ] name
REINDEX [ ( option [, ...] ) ] { DATABASE | SYSTEM } [ CONCURRENTLY ] [ name ]

where option can be one of:
    CONCURRENTLY [ boolean ]
    TABLESPACE new_tablespace
    VERBOSE [ boolean ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `INDEX` | Rebuild specified index |
| `TABLE` | Rebuild all indexes on table (includes TOAST) |
| `SCHEMA` | Rebuild all indexes in schema |
| `DATABASE` | Rebuild all indexes in database (except system catalogs) |
| `SYSTEM` | Rebuild system catalog indexes only |
| `name` | Target object name |
| `CONCURRENTLY` | Rebuild without locking writes |
| `TABLESPACE` | Move indexes to new tablespace |
| `VERBOSE` | Print progress messages |

### Key Constraints
- INDEX/TABLE on partitioned objects: cannot be in transaction block
- SCHEMA/DATABASE/SYSTEM: cannot be in transaction block
- SYSTEM: does not support CONCURRENTLY
- Exclusion constraint indexes: cannot be reindexed concurrently
- Requires MAINTAIN privilege on table (INDEX/TABLE)
- Requires ownership or pg_maintain for SCHEMA/DATABASE

---

## Examples

### Basic B-tree Index
```sql
CREATE INDEX idx_name ON table_name (column_name);
```

### Unique Index
```sql
CREATE UNIQUE INDEX idx_unique ON employees (email);
```

### Expression Index
```sql
CREATE INDEX idx_lower_name ON users (lower(name));
```

### Partial Index
```sql
CREATE INDEX idx_active_users ON users (email) WHERE active = true;
```

### Index with INCLUDE (covering index)
```sql
CREATE INDEX idx_covering ON orders (order_id) INCLUDE (customer_id, order_date);
```

### NULLS NOT DISTINCT Unique Index
```sql
CREATE UNIQUE INDEX idx_single_null ON table_name (column_name)
    NULLS NOT DISTINCT;
```

### Concurrent Index Build
```sql
CREATE INDEX CONCURRENTLY idx_concurrent ON large_table (column);
```

### Alter Index
```sql
-- Rename index
ALTER INDEX idx_old RENAME TO idx_new;

-- Move to different tablespace
ALTER INDEX idx_name SET TABLESPACE fast_space;

-- Set storage parameter
ALTER INDEX idx_name SET (fillfactor = 70);
```

### Drop Index
```sql
DROP INDEX IF EXISTS idx_name;
DROP INDEX CONCURRENTLY idx_name;  -- Non-blocking drop
```

### Reindex
```sql
-- Rebuild single index
REINDEX INDEX idx_name;

-- Rebuild all indexes on table concurrently
REINDEX TABLE CONCURRENTLY my_table;

-- Rebuild all indexes in database
REINDEX DATABASE my_database;
```

---

## Key Limits and Constraints Summary

| Constraint | Limit/Value |
|------------|-------------|
| Index name length | 63 bytes max |
| Max columns in index | Limited by index method |
| B-tree max columns | 32 |
| Expression must be | Immutable function |
| CONCURRENTLY | Cannot use in transaction block |
| fillfactor range | 10 to 100 (B-tree default: 90) |

---

## See Also

- table-definition.md (for CREATE TABLE constraints)
- select-syntax.md (for index usage in queries)
- `../testing/domains/indexing.md` (access-method × factor × equivalence class, CONCURRENTLY failure)
- `../testing/factors/access-method.md` (btree/hash/gist/gin/brin/spgist cross-domain)
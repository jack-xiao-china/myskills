---
name: table-maintenance
description: MySQL 8.4 SQL Statements - Table Maintenance Statements (Chapter 15.7.3)
type: reference
---

# MySQL 8.4 Table Maintenance Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.7.3

---

## 15.7.3 Table Maintenance Statements

### ANALYZE TABLE

```sql
-- Key distribution analysis
ANALYZE [NO_WRITE_TO_BINLOG | LOCAL]
    TABLE tbl_name [, tbl_name] ...

-- Histogram management (MySQL 8.0+)
ANALYZE [NO_WRITE_TO_BINLOG | LOCAL]
    TABLE tbl_name
    UPDATE HISTOGRAM ON col_name [, col_name] ...
    [WITH N BUCKETS]
    [{MANUAL | AUTO} UPDATE]

ANALYZE [NO_WRITE_TO_BINLOG | LOCAL]
    TABLE tbl_name
    UPDATE HISTOGRAM ON col_name [USING DATA 'json_data']

ANALYZE [NO_WRITE_TO_BINLOG | LOCAL]
    TABLE tbl_name
    DROP HISTOGRAM ON col_name [, col_name] ...
```

**Options:**
- `NO_WRITE_TO_BINLOG | LOCAL`: suppress binary logging / replication
- `UPDATE HISTOGRAM ON cols [WITH N BUCKETS]`: create/replace column histograms; N in 1..1024, default 100
- `AUTO UPDATE`: enable automatic histogram updates on the table (also refreshed by the InnoDB background stats thread)
- `MANUAL UPDATE`: disable automatic updates (default)
- `UPDATE HISTOGRAM ... USING DATA 'json'`: set a column's histogram to a user-supplied JSON value (one column only; same format as `information_schema.COLUMN_STATISTICS.HISTOGRAM`)
- `DROP HISTOGRAM ON cols`: remove column histograms from the data dictionary

**Constraints:**
- Requires SELECT and INSERT privileges for the table
- Works with InnoDB, NDB, MyISAM tables; does not work with views
- Only one table name permitted with the HISTOGRAM clauses
- Histograms not supported for: encrypted tables, TEMPORARY tables, geometry/spatial types, JSON columns, columns covered by single-column unique indexes
- Histograms can be generated for stored and virtual generated columns
- With `innodb_read_only` enabled, ANALYZE TABLE may fail (data-dictionary stats tables are InnoDB)
- During analysis the table is locked with a read lock (InnoDB and MyISAM)
- Histograms affected by DDL: DROP TABLE/DROP DATABASE remove them; RENAME TABLE renames them; ALTER TABLE column drop/modify removes that column's histogram; CONVERT TO CHARACTER SET removes histograms for character columns
- `histogram_generation_max_mem_size` bounds memory for histogram generation; oversize data triggers SYSTEM (page-level) sampling; `sampling-rate` in COLUMN_STATISTICS records the fraction read (1.0 = no sampling)
- InnoDB provides its own sampling implementation (avoids full table scan); monitor via `sampled_pages_read` / `sampled_pages_skipped` INNODB_METRICS counters
- Key-distribution analysis skipped if table unchanged since last analysis
- InnoDB: index cardinality estimated via random dives (fast, not 100% accurate, may vary between runs); enable `innodb_stats_persistent` for more precise/stable stats, and tune `innodb_stats_persistent_sample_pages` (or `innodb_stats_transient_sample_pages` when not persistent)

**Examples:**
```sql
-- Refresh key distribution for multiple tables
ANALYZE TABLE t1, t2;

-- Suppress replication
ANALYZE LOCAL TABLE t1;

-- Build histograms with explicit bucket count and auto-update
ANALYZE TABLE employees UPDATE HISTOGRAM ON birth_date WITH 16 BUCKETS AUTO UPDATE;

-- Drop a single column's histogram
ANALYZE TABLE t DROP HISTOGRAM ON c2;

-- Restore a histogram from previously captured JSON
ANALYZE TABLE t UPDATE HISTOGRAM ON c1
  USING DATA '{"buckets": [], "data-type": "int", "auto-update": false,
               "null-values": 0.0, "collation-id": 8,
               "last-updated": "2024-03-26 16:54:43.674995",
               "sampling-rate": 1.0, "histogram-type": "singleton",
               "number-of-buckets-specified": 100}';

-- Inspect stored histograms
TABLE information_schema.column_statistics;
```

---

### CHECK TABLE

```sql
CHECK TABLE tbl_name [, tbl_name] ... [option] ...

option: {
    FOR UPGRADE
  | QUICK
  | FAST
  | MEDIUM
  | EXTENDED
  | CHANGED
}
```

**Options:**
- `FOR UPGRADE`: check version compatibility (data type / index storage / sort-order changes since the table was created); runs a full check if a possible incompatibility is found
- `QUICK`: do not scan rows for incorrect links (applies to InnoDB and MyISAM, and views)
- `FAST`: check only tables not closed properly (ignored for InnoDB; MyISAM/views only)
- `CHANGED`: check only tables changed since last check or not closed properly (ignored for InnoDB; MyISAM/views only)
- `MEDIUM`: scan rows to verify deleted links are valid; compute key checksum for rows and compare with key checksum (ignored for InnoDB; MyISAM/views only)
- `EXTENDED`: full key lookup for all keys per row; 100% consistency but slow (ignored for InnoDB; MyISAM/views only)
- Options may be combined, e.g. `CHECK TABLE test_table FAST QUICK;`

**Constraints:**
- Requires some privilege for the table
- Works for InnoDB, MyISAM, ARCHIVE, CSV tables; also checks views for missing referenced tables
- Supported for partitioned tables (or use `ALTER TABLE ... CHECK PARTITION`)
- Ignores virtual generated columns that are not indexed
- Default check type for MyISAM: MEDIUM (static-format defaults to QUICK when CHANGED/FAST specified)
- CHECK TABLE updates key statistics for MyISAM tables
- If output is not `OK` or `Table is already up to date`, run a repair for MyISAM
- `EXTENDED` may influence optimizer execution plans
- Some problems cannot be auto-corrected (e.g. an AUTO_INCREMENT column row containing 0)
- Clears "corrupted"/"not closed properly" mark if no problems found

**InnoDB-specific notes:**
- A corrupt page encountered during CHECK TABLE causes the server to exit to prevent error propagation (even if corruption is in a secondary index and table data is readable)
- A corrupted `DB_TRX_ID` / `DB_ROLL_PTR` in the clustered index can cause an MVCC-related server exit via an invalid undo log record
- Errors in InnoDB tables/indexes are reported; the index (and sometimes the table) is marked corrupted, preventing further use
- Surveys index page structure and each key entry; does not validate the key pointer to the clustered record nor follow BLOB pointers
- Does not detect header-only inconsistencies in `.ibd` files (first 3 pages); use `innochecksum` to verify the entire `.ibd`
- Semaphore wait threshold extended by 2 hours (7200s) for CHECK TABLE; to avoid timeouts run `CHECK TABLE ... QUICK`
- SPATIAL indexes: R-tree validity check + R-tree row count vs clustered index check
- Supports secondary indexes on virtual generated columns
- Parallel clustered index reads available: set `innodb_parallel_read_threads > 1`; InnoDB reads the clustered index twice, the second read can run in parallel

**Example:**
```sql
CHECK TABLE t1, t2 QUICK;
CHECK TABLE test_table FAST QUICK;
CHECK TABLE old_table FOR UPGRADE;
```

---

### CHECKSUM TABLE

```sql
CHECKSUM TABLE tbl_name [, tbl_name] ... [QUICK | EXTENDED]
```

**Options:**
- `QUICK`: return the live table checksum (only for MyISAM tables created with `CHECKSUM=1`); returns NULL otherwise. Not supported with InnoDB.
- `EXTENDED`: read the entire table row by row and compute the checksum (default behavior). Used for InnoDB and all engines other than MyISAM, and for MyISAM tables not created with `CHECKSUM=1`.

**Constraints:**
- Requires SELECT privilege for the table
- Not supported for views (returns NULL with a warning)
- Nonexistent table: returns NULL and generates a warning
- Table is locked with a read lock during the operation (InnoDB and MyISAM)
- Checksum depends on row format; storage-format changes (e.g. temporal types TIME/DATETIME/TIMESTAMP pre-5.6.5) can change the value
- Different checksums almost certainly mean different tables; identical checksums are not a guaranteed collision-free match

**Example:**
```sql
CHECKSUM TABLE t1 EXTENDED;
CHECKSUM TABLE myisam_tbl QUICK;
```

---

### OPTIMIZE TABLE

```sql
OPTIMIZE [NO_WRITE_TO_BINLOG | LOCAL]
    TABLE tbl_name [, tbl_name] ...
```

**Options:**
- `NO_WRITE_TO_BINLOG | LOCAL`: suppress binary logging / replication (requires the `OPTIMIZE_LOCAL_TABLE` privilege)

**Constraints:**
- Requires SELECT and INSERT privileges for the table
- Works for InnoDB, MyISAM, ARCHIVE tables; also supported for dynamic columns of in-memory NDB tables (not fixed-width in-memory columns nor Disk Data tables). For other engines, by default returns "not supported" unless the server is started with `--skip-new` (then mapped to `ALTER TABLE`).
- Does not work with views
- Supported for partitioned tables
- Does not sort R-tree (spatial) indexes

**InnoDB behavior:**
- Mapped to `ALTER TABLE ... FORCE`: rebuilds the table, updates index statistics, frees unused space in the clustered index (output shows `note: Table does not support optimize, doing recreate + analyze instead`)
- Uses online DDL for regular and partitioned InnoDB tables; rebuild is in place; exclusive lock taken only briefly during prepare and commit phases
- Falls back to table-copy method when `old_alter_table` is enabled, when started with `--skip-new`, or for InnoDB tables containing FULLTEXT indexes
- Useful after substantial INSERT/UPDATE/DELETE on `innodb_file_per_table` tables, or for FULLTEXT index columns (set `innodb_optimize_fulltext_only=1`, tune `innodb_ft_num_word_optimize`, run repeatedly until the search index is fully updated)

**MyISAM / ARCHIVE behavior:**
- Repairs deleted/split rows; sorts index pages if unsorted; updates statistics if still stale
- Useful after deleting a large part of the table or many changes to variable-length rows (VARCHAR, VARBINARY, BLOB, TEXT); reclaims unused space and defragments the data file

**Example:**
```sql
OPTIMIZE TABLE t1, t2;
OPTIMIZE LOCAL TABLE innodb_tbl;
```

---

### REPAIR TABLE

```sql
REPAIR [NO_WRITE_TO_BINLOG | LOCAL]
    TABLE tbl_name [, tbl_name] ...
    [QUICK] [EXTENDED] [USE_FRM]
```

**Options:**
- `NO_WRITE_TO_BINLOG | LOCAL`: suppress binary logging / replication
- `QUICK`: repair only the index file, not the data file (like `myisamchk --recover --quick`)
- `EXTENDED`: create the index row by row instead of via sorting (like `myisamchk --safe-recover`)
- `USE_FRM`: re-create the `.MYI` index header from the data dictionary when the `.MYI` is missing or its header is corrupted (cannot be done with myisamchk)

**Constraints:**
- Requires SELECT and INSERT privileges for the table
- Works for MyISAM, ARCHIVE, CSV tables; equivalent to `myisamchk --recover tbl_name` by default for MyISAM
- **InnoDB is not supported** (InnoDB does not suffer from the same corruption model; use `innochecksum` / force-instruct recovery instead)
- Does not work with views
- Supported for partitioned tables, but `USE_FRM` cannot be used on a partitioned table
- Use `ALTER TABLE ... REPAIR PARTITION` to repair specific partitions
- Checks whether an upgrade is required and performs it (same rules as `CHECK TABLE ... FOR UPGRADE`), unless `USE_FRM` is specified
- **Important / cautions:**
  - Back up the table before repairing; file system errors may cause data loss
  - If the server exits during REPAIR TABLE, immediately run another REPAIR TABLE before any other operation on the table (a clean index file without data-file info could cause the next operation to overwrite the data file)
  - Changes from REPAIR TABLE on a source are not propagated to replicas
  - `USE_FRM` should be used only when regular REPAIR modes fail: it discards `.MYI` metadata, losing the current AUTO_INCREMENT value and the deleted-record link list; must not be used with compressed tables; for tables created by a different MySQL version, returns `Failed repairing incompatible .FRM file` and does not attempt repair

**Example:**
```sql
REPAIR TABLE t1;
REPAIR TABLE t1 QUICK;
REPAIR LOCAL TABLE myisam_tbl EXTENDED;
REPAIR TABLE t1 USE_FRM;  -- last resort only
```

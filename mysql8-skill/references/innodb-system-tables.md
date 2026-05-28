---
name: innodb-system-tables
description: MySQL 8.4 InnoDB Storage Engine, Data Dictionary, System Tables, and Transaction Management
type: reference
---

# MySQL 8.4 InnoDB and System Tables Reference

## Table of Contents
- [16 Data Dictionary](#16-data-dictionary)
- [17.1 InnoDB Architecture](#17-1-innodb-architecture)
- [17.2 InnoDB Locking](#17-2-innodb-locking)
- [17.3 InnoDB Transaction Model](#17-3-innodb-transaction-model)
- [17.4 InnoDB Indexes](#17-4-innodb-indexes)
- [17.5 InnoDB Configuration](#17-5-innodb-configuration)
- [17.6 InnoDB Limitations](#17-6-innodb-limitations)
- [System Tables](#system-tables)

---

## 16 Data Dictionary

### Overview

MySQL 8.0+ uses a transactional data dictionary stored in InnoDB tables:
- `mysql.ibd`: data dictionary tablespace
- Information stored in tables, not .frm files

### Data Dictionary Tables

**Core Tables (in mysql schema):**
- `catalogs`: database catalogs
- `character_sets`: character set metadata
- `collations`: collation metadata
- `columns`: column definitions
- `column_statistics`: column statistics
- `column_type_elements`: ENUM/SET values
- `events`: event definitions
- `foreign_keys`: foreign key metadata
- `foreign_key_column_usage`: FK column references
- `indexes`: index metadata
- `index_column_usage`: index column references
- `index_partitions`: partition index info
- `tables`: table metadata
- `table_partitions`: partition metadata
- `tablespaces`: tablespace definitions
- `triggers`: trigger definitions
- `view_table_usage`: view dependencies
- `views`: view definitions

**Hidden Tables:**
- Tables prefixed with innodb_ in mysql schema
- Not visible in SHOW TABLES
- Query through INFORMATION_SCHEMA

---

## 17.1 InnoDB Architecture

### Memory Structures

**Buffer Pool:**
- Caches table and index data
- Size: `innodb_buffer_pool_size` (recommend 50-80% of RAM)
- Instances: `innodb_buffer_pool_instances`
- LRU algorithm with midpoint insertion

**Change Buffer:**
- Caches changes to secondary indexes
- Types: INSERT, DELETE, PURGE
- Merged when pages read into buffer pool

**Log Buffer:**
- Caches redo log data
- Size: `innodb_log_buffer_size`
- Flushed to redo log files periodically

**Adaptive Hash Index:**
- Automatic hash index for frequently accessed pages
- Can improve point queries
- May cause contention in some cases

### Disk Structures

**System Tablespace:**
- Contains data dictionary, doublewrite buffer, change buffer
- `ibdata1` file by default
- Size: `innodb_data_file_path`

**File-Per-Table Tablespaces:**
- `.ibd` file for each InnoDB table
- Default since MySQL 5.6.6
- `innodb_file_per_table=ON`

**General Tablespaces:**
- Created with CREATE TABLESPACE
- Can contain multiple tables
- Portable between servers

**Undo Tablespaces:**
- Contains undo logs
- `innodb_undo_tablespaces` (MySQL 8.0+: default 2)

**Temporary Tablespaces:**
- `ibtmp1`: global temporary tablespace
- Session temporary tablespaces for internal operations

**Redo Log Files:**
- `ib_logfile0`, `ib_logfile1` (default)
- Circular write for recovery
- Size: `innodb_log_file_size`

**Doublewrite Buffer:**
- Safety mechanism for page writes
- Prevents torn pages on crash
- In system tablespace

---

## 17.2 InnoDB Locking

### Lock Types

**Shared Locks (S):**
- Permit reads, block writes
- SELECT ... FOR SHARE, LOCK IN SHARE MODE

**Exclusive Locks (X):**
- Block both reads and writes
- SELECT ... FOR UPDATE, INSERT, UPDATE, DELETE

**Intention Locks:**
- Table-level locks indicating row-level lock intention
- IS: intention shared
- IX: intention exclusive

**Record Locks:**
- Lock on single index record
- Always on index record (primary key or secondary)

**Gap Locks:**
- Lock on gap between index records
- Prevents phantom reads in REPEATABLE READ
- Does not block gap inserts in READ COMMITTED

**Next-Key Locks:**
- Record lock + gap lock before record
- Default for searches and scans in REPEATABLE READ

**Insert Intention Locks:**
- Gap lock set by INSERT operations
- Multiple inserts can wait in same gap

**Auto-Inc Locks:**
- Special table-level lock for AUTO_INCREMENT
- Modes: traditional (hold until end), lightweight, interleaved

### Lock Compatibility Matrix

| Requested | IS | IX | S | X |
|-----------|----|----|---|---|
| IS | ✓ | ✓ | ✓ | ✗ |
| IX | ✓ | ✓ | ✗ | ✗ |
| S | ✓ | ✗ | ✓ | ✗ |
| X | ✗ | ✗ | ✗ | ✗ |

---

## 17.3 InnoDB Transaction Model

### Isolation Levels

| Level | Description | Locking |
|-------|-------------|---------|
| READ UNCOMMITTED | Can read uncommitted changes | No locks on reads |
| READ COMMITTED | Only committed data visible | Record locks, no gap locks |
| REPEATABLE READ | Consistent read view | Record + gap locks (next-key) |
| SERIALIZABLE | Full isolation | Locks all reads, blocks phantom |

**Default:** REPEATABLE READ

### MVCC (Multi-Version Concurrency Control)

**Read Views:**
- Each transaction sees snapshot at start (REPEATABLE READ)
- Or at each statement start (READ COMMITTED)

**Undo Logs:**
- Previous versions stored in undo log
- Used for MVCC and rollback

### Consistent Read

```sql
-- Non-locking read
SELECT * FROM t1;  -- Uses MVCC snapshot

-- Locking read
SELECT * FROM t1 FOR UPDATE;  -- Blocks until locks acquired
SELECT * FROM t1 FOR SHARE;  -- Acquires shared locks
```

### Locking Read Options

```sql
-- NOWAIT: error if row locked
SELECT * FROM t1 FOR UPDATE NOWAIT;

-- SKIP LOCKED: skip locked rows
SELECT * FROM t1 FOR UPDATE SKIP LOCKED;
```

### Deadlock Detection

**Automatic Detection:**
- InnoDB detects deadlocks automatically
- Rolls back one transaction (smallest undo log)

**Prevention:**
- Access tables in same order
- Use NOWAIT/SKIP LOCKED
- Keep transactions short

---

## 17.4 InnoDB Indexes

### Clustered Index (Primary Key)

**Behavior:**
- Primary key is clustered index
- Table data stored in B+ tree with PK
- All secondary indexes contain PK value

**If no PK:**
- First UNIQUE NOT NULL index used
- Otherwise: 6-byte hidden row ID (GEN_CLUST_INDEX)

**Constraints:**
- Should be short, static, sequential
- Long PK increases secondary index size

### Secondary Indexes

**Structure:**
- B+ tree with key + primary key value
- Two lookups: secondary index → PK → clustered index

**Covering Index:**
- Index containing all columns needed by query
- Avoids second lookup

### Index Types

| Type | Description |
|------|-------------|
| B-tree | Default, for all data types |
| Hash | MEMORY engine, InnoDB adaptive hash |
| R-tree | Spatial indexes |
| Full-text | TEXT indexing for search |

### Index Statistics

- InnoDB uses sampled statistics
- `innodb_stats_persistent`: persistent statistics (ON default)
- `innodb_stats_auto_recalc`: auto update (ON default)
- ANALYZE TABLE updates statistics

---

## 17.5 InnoDB Configuration

### Key Options

**Buffer Pool:**
```ini
innodb_buffer_pool_size = 4G  # 50-80% of RAM recommended
innodb_buffer_pool_instances = 4  # Multiple instances for large buffer
innodb_buffer_pool_chunk_size = 128M  # Resize unit
```

**Redo Log:**
```ini
innodb_log_file_size = 1G  # Larger reduces checkpoint writes
innodb_log_files_in_group = 2  # Number of log files
innodb_log_buffer_size = 64M  # Log buffer size
```

**File Configuration:**
```ini
innodb_file_per_table = ON  # File-per-table tablespaces
innodb_data_file_path = ibdata1:12M:autoextend  # System tablespace
```

**Flush Settings:**
```ini
innodb_flush_log_at_trx_commit = 1  # ACID: 1, 2 for performance
innodb_flush_method = O_DIRECT  # Avoid OS buffering
```

**Concurrency:**
```ini
innodb_thread_concurrency = 0  # Auto-adjust (recommended)
innodb_read_io_threads = 4
innodb_write_io_threads = 4
```

---

## 17.6 InnoDB Limitations

### Maximum Values

| Limit | Value |
|-------|-------|
| Maximum table size | 64TB (16KB page) |
| Maximum columns | 1017 |
| Maximum row size | ~8KB (half page, variable with format) |
| Maximum index columns | 16 |
| Maximum index key length | 3072 bytes |
| Maximum undo log size | 1GB per undo segment |

### Row Size Limitations

**65,535 byte limit (MySQL internal):**
- Applies to all engines
- Variable-length columns stored off-page

**InnoDB page size limits:**
- 4KB pages: ~8KB row limit (2 pages)
- 8KB pages: ~16KB row limit
- 16KB pages: ~32KB row limit
- 32KB pages: ~64KB row limit
- 64KB pages: ~128KB row limit

### Foreign Key Limitations

- No cascade to self-referencing FK
- Cannot define FK on temporary table
- Multi-column FK must match column types exactly
- Maximum FK per table: not enforced but practical limit

### Index Limitations

- No fulltext on partitioned table (MySQL 5.6 limitation, fixed in 8.0)
- No spatial index on partitioned table
- Prefix index on TEXT/BLOB only

---

## System Tables

### mysql Schema Tables

**User and Privilege Tables:**
- `user`: user accounts, global privileges
- `db`: database-level privileges
- `tables_priv`: table-level privileges
- `columns_priv`: column-level privileges
- `procs_priv`: stored procedure privileges
- `password_history`: password history (8.0+)
- `global_grants`: dynamic privileges

**SSL/Authentication:**
- `default_roles`: default roles for users
- `role_edges`: role hierarchy

**Time Zone:**
- `time_zone`: time zone definitions
- `time_zone_leap_second`: leap seconds
- `time_zone_name`: time zone names
- `time_zone_transition`: transitions
- `time_zone_transition_type`: transition types

**Server Help:**
- `help_topic`: help topics
- `help_category`: help categories
- `help_relation`: topic-category relations
- `help_keyword`: help keywords

**Other:**
- `audit_log_filter`: audit filters (Enterprise)
- `audit_log_user`: audit user mappings
- `component`: component registry
- `firewall_group_allowlist`: firewall allowlist
- `firewall_groups`: firewall groups
- `firewall_memebership`: firewall membership
- `firewall_users`: firewall users
- `firewall_whitelist`: firewall whitelist
- `general_log`: general query log table
- `slow_log`: slow query log table

### INFORMATION_SCHEMA Tables

**Table Information:**
- `INNODB_TABLES`: InnoDB table metadata
- `INNODB_COLUMNS`: InnoDB column metadata
- `INNODB_TABLESPACES`: InnoDB tablespaces
- `INNODB_TABLESPACES_BRIEF`: Brief tablespace info

**Index Information:**
- `INNODB_INDEXES`: InnoDB index metadata
- `INNODB_COLUMNS`: Index column info

**Lock Information:**
- `INNODB_LOCKS`: Current locks (deprecated in 8.0)
- `INNODB_LOCK_WAITS`: Lock waits (deprecated in 8.0)
- `performance_schema.data_locks`: Current locks (8.0+)
- `performance_schema.data_lock_waits`: Lock waits (8.0+)

**Transaction Information:**
- `INNODB_TRX`: Active transactions

**Buffer Pool:**
- `INNODB_BUFFER_PAGE`: Buffer pool pages
- `INNODB_BUFFER_PAGE_LRU`: LRU list
- `INNODB_BUFFER_POOL_STATS`: Statistics

**Other:**
- `INNODB_TEMP_TABLE_INFO`: Temporary tables
- `INNODB_METRICS`: Metrics counters

### Performance Schema Tables

**Key Tables:**
- `events_waits_current`: Current waits
- `events_waits_history`: Recent waits
- `events_waits_history_long`: Long wait history
- `events_statements_current`: Current statements
- `events_statements_history`: Recent statements
- `file_summary_by_instance`: File I/O statistics
- `memory_summary_global_by_event_name`: Memory usage
- `data_locks`: Lock details
- `data_lock_waits`: Lock waits
- `metadata_locks`: Metadata locks
- `table_handles`: Table handles
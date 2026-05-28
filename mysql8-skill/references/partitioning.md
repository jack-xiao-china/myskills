---
name: partitioning
description: MySQL 8.4 Partitioning - types, syntax, constraints, maintenance operations
type: reference
---

# MySQL 8.4 Partitioning Reference

## Table of Contents
- [26.1 Partitioning Overview](#26-1-partitioning-overview)
- [26.2 Partition Types](#26-2-partition-types)
- [26.3 Partition Syntax](#26-3-partition-syntax)
- [26.4 Partition Pruning](#26-4-partition-pruning)
- [26.5 Partition Maintenance](#26-5-partition-maintenance)
- [26.6 Partitioning Limitations](#26-6-partitioning-limitations)

---

## 26.1 Partitioning Overview

### Purpose

- Split large tables into smaller, manageable pieces
- Improve query performance on subset of data
- Simplify data management (archive old data)
- Distribute I/O across multiple disks

### Key Concepts

**Partition:**
- Physical subdivision of table data
- Each partition can be stored separately
- Queries can target specific partitions

**Partition Key:**
- Column(s) used to determine partition
- Must be part of primary key and unique keys
- Can be expression (limited)

---

## 26.2 Partition Types

### RANGE Partitioning

**Description:**
- Data distributed by range of values
- Most common for date-based partitioning

**Syntax:**
```sql
CREATE TABLE t1 (
    id INT,
    created_date DATE,
    data VARCHAR(100),
    PRIMARY KEY (id, created_date)
) PARTITION BY RANGE (YEAR(created_date)) (
    PARTITION p2020 VALUES LESS THAN (2021),
    PARTITION p2021 VALUES LESS THAN (2022),
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Use Cases:**
- Date-based archiving
- Sequential IDs
- Time-series data

### LIST Partitioning

**Description:**
- Data distributed by discrete list of values
- Explicit mapping of values to partitions

**Syntax:**
```sql
CREATE TABLE t1 (
    id INT,
    region_code INT,
    name VARCHAR(100),
    PRIMARY KEY (id, region_code)
) PARTITION BY LIST (region_code) (
    PARTITION p_north VALUES IN (1, 2, 3),
    PARTITION p_south VALUES IN (4, 5, 6),
    PARTITION p_east VALUES IN (7, 8, 9),
    PARTITION p_west VALUES IN (10, 11, 12),
    PARTITION p_default VALUES IN (DEFAULT)
);
```

**Use Cases:**
- Geographic data (regions)
- Category-based distribution
- Fixed value sets

### HASH Partitioning

**Description:**
- Data distributed by hash of partition key
- Even distribution across partitions
- No explicit range definition

**Syntax:**
```sql
CREATE TABLE t1 (
    id INT,
    name VARCHAR(100),
    PRIMARY KEY (id)
) PARTITION BY HASH (id)
PARTITIONS 4;
```

**Linear HASH:**
```sql
PARTITION BY LINEAR HASH (id) PARTITIONS 4;
```
- Uses power-of-two algorithm
- Easier partition split/merge

### KEY Partitioning

**Description:**
- Similar to HASH but uses MySQL's internal key function
- Can use multiple columns
- Works with non-integer columns

**Syntax:**
```sql
CREATE TABLE t1 (
    id INT,
    name VARCHAR(100),
    PRIMARY KEY (id, name)
) PARTITION BY KEY (id, name)
PARTITIONS 4;
```

### COLUMNS Partitioning

**RANGE COLUMNS:**
```sql
CREATE TABLE t1 (
    a INT,
    b INT,
    c VARCHAR(20),
    PRIMARY KEY (a, b)
) PARTITION BY RANGE COLUMNS (a, b) (
    PARTITION p0 VALUES LESS THAN (10, 10),
    PARTITION p1 VALUES LESS THAN (20, 20),
    PARTITION p2 VALUES LESS THAN (30, MAXVALUE),
    PARTITION p3 VALUES LESS THAN (MAXVALUE, MAXVALUE)
);
```

**LIST COLUMNS:**
```sql
CREATE TABLE t1 (
    region VARCHAR(20),
    city VARCHAR(50)
) PARTITION BY LIST COLUMNS (region) (
    PARTITION p_north VALUES IN ('North', 'Northeast'),
    PARTITION p_south VALUES IN ('South', 'Southeast'),
    PARTITION p_west VALUES IN ('West', 'Northwest')
);
```

### Subpartitioning (Composite Partitioning)

**Syntax:**
```sql
CREATE TABLE t1 (
    id INT,
    created_date DATE
) PARTITION BY RANGE (YEAR(created_date))
    SUBPARTITION BY HASH (id)
    SUBPARTITIONS 2 (
        PARTITION p2020 VALUES LESS THAN (2021) (
            SUBPARTITION s0,
            SUBPARTITION s1
        ),
        PARTITION p2021 VALUES LESS THAN (2022) (
            SUBPARTITION s2,
            SUBPARTITION s3
        )
    );
```

---

## 26.3 Partition Syntax

### CREATE TABLE with Partitioning

```sql
CREATE TABLE [IF NOT EXISTS] tbl_name (
    col_definitions,
    [constraints]
) [table_options]
PARTITION BY partition_type (partition_expr)
    [partitions_clause]
    [subpartition_clause];
```

**Partition Expression Rules:**
- Integer expression for RANGE, LIST, HASH
- Column list for RANGE COLUMNS, LIST COLUMNS, KEY
- Can use: column names, simple expressions, SQL functions
- Not allowed: stored functions, user variables, subqueries

### ALTER TABLE Partition Operations

**Add Partition:**
```sql
ALTER TABLE t1 ADD PARTITION (
    PARTITION p2023 VALUES LESS THAN (2024)
);
ALTER TABLE t1 ADD PARTITION PARTITIONS 3;  -- For HASH/KEY
```

**Drop Partition:**
```sql
ALTER TABLE t1 DROP PARTITION p2020;  -- Deletes data!
ALTER TABLE t1 DROP PARTITION p2020, p2021;
```

**Reorganize Partition:**
```sql
ALTER TABLE t1 REORGANIZE PARTITION p2020, p2021 INTO (
    PARTITION p20_21 VALUES LESS THAN (2022)
);
```

**Truncate Partition:**
```sql
ALTER TABLE t1 TRUNCATE PARTITION p2020;  -- Empty partition
```

**Exchange Partition:**
```sql
-- Exchange partition with non-partitioned table
ALTER TABLE t1 EXCHANGE PARTITION p2020 WITH TABLE t2;
```

**Coalesce Partitions:**
```sql
ALTER TABLE t1 COALESCE PARTITION 2;  -- Reduce HASH/KEY partitions
```

**Analyze/Check/Optimize/Repair:**
```sql
ALTER TABLE t1 ANALYZE PARTITION p2020;
ALTER TABLE t1 CHECK PARTITION p2020;
ALTER TABLE t1 OPTIMIZE PARTITION p2020;
ALTER TABLE t1 REBUILD PARTITION p2020;
ALTER TABLE t1 REPAIR PARTITION p2020;
```

---

## 26.4 Partition Pruning

### Concept

- Optimizer automatically selects relevant partitions
- No explicit partition specification needed
- Reduces scan to subset of partitions

### Pruning Conditions

**Works with:**
- `WHERE partition_key = value`
- `WHERE partition_key BETWEEN a AND b`
- `WHERE partition_key IN (list)`
- `WHERE partition_key > a AND partition_key < b`
- `WHERE YEAR(date_col) = 2023` (for RANGE by YEAR)

**Example:**
```sql
-- Only scans p2021 partition
SELECT * FROM t1 WHERE created_date BETWEEN '2021-01-01' AND '2021-12-31';
```

### Explicit Partition Selection

```sql
SELECT * FROM t1 PARTITION (p2021, p2022);
DELETE FROM t1 PARTITION (p2020);
UPDATE t1 PARTITION (p2021) SET status = 'active';
INSERT INTO t1 PARTITION (p2023) VALUES (...);
```

---

## 26.5 Partition Maintenance

### Managing Partitions

**Add new partition for future data:**
```sql
ALTER TABLE orders ADD PARTITION (
    PARTITION p2024 VALUES LESS THAN (2025)
);
```

**Archive old data:**
```sql
-- Create archive table
CREATE TABLE orders_archive LIKE orders;
ALTER TABLE orders_archive REMOVE PARTITIONING;

-- Exchange partition
ALTER TABLE orders EXCHANGE PARTITION p2019 WITH TABLE orders_archive;

-- Drop empty partition
ALTER TABLE orders DROP PARTITION p2019;
```

**Merge partitions:**
```sql
ALTER TABLE t1 REORGANIZE PARTITION p2019, p2020 INTO (
    PARTITION p19_20 VALUES LESS THAN (2021)
);
```

**Split partition:**
```sql
ALTER TABLE t1 REORGANIZE PARTITION p19_20 INTO (
    PARTITION p2019 VALUES LESS THAN (2020),
    PARTITION p2020 VALUES LESS THAN (2021)
);
```

### Monitoring Partitions

```sql
-- Show partition information
SELECT * FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_NAME = 't1';

-- Show CREATE TABLE with partitions
SHOW CREATE TABLE t1;
```

---

## 26.6 Partitioning Limitations

### General Limitations

**Primary Key and Unique Keys:**
- Partition key must be part of every unique key
- All UNIQUE indexes must include partition columns

```sql
-- Invalid: id is unique but not partition key
CREATE TABLE t1 (
    id INT UNIQUE,
    created_date DATE
) PARTITION BY RANGE (YEAR(created_date)) (...);

-- Valid: partition key included in unique key
CREATE TABLE t1 (
    id INT,
    created_date DATE,
    PRIMARY KEY (id, created_date)
) PARTITION BY RANGE (YEAR(created_date)) (...);
```

**Foreign Keys:**
- Foreign keys not supported on partitioned tables
- Cannot reference partitioned tables from FK

### Engine Limitations

**Supported Engines:**
- InnoDB
- MyISAM (deprecated in MySQL 8.0)

**Unsupported Engines:**
- NDB (Cluster)
- MEMORY

### Function Limitations

**Partition expression restrictions:**
- Only specific functions allowed: YEAR(), TO_DAYS(), TO_SECONDS(), UNIX_TIMESTAMP(), MONTH(), DAY(), HOUR(), MINUTE(), SECOND()
- No stored functions, UDFs
- No user variables, subqueries

**Date functions:**
- YEAR(date): returns year
- TO_DAYS(date): days since year 0
- UNIX_TIMESTAMP(timestamp): seconds since epoch

### Index Limitations

- Fulltext indexes not supported (MySQL 5.6 limitation, fixed in 8.0)
- Spatial indexes not supported on partitioned tables
- Prefix indexes on TEXT/BLOB have length limits

### Query Limitations

**Not supported:**
- Query cache (deprecated/removed in 8.0)
- HANDLER statements
- INSERT DELAYED
- LOAD DATA with REPLACE
- SELECT ... FOR UPDATE with partition pruning in transaction

**Temporary tables:**
- Cannot partition temporary tables

### Performance Considerations

**Large number of partitions:**
- Performance may degrade with many partitions (>1000)
- Memory usage for partition metadata
- File handle limits

**Partition selection:**
- Partition pruning not always perfect
- Complex conditions may scan all partitions
- Use EXPLAIN to verify pruning

### Row Movement

**Update that changes partition key:**
```sql
-- Error if row moves between partitions without ROW_FORMAT=DYNAMIC
UPDATE t1 SET created_date = '2021-01-01' WHERE id = 1;
```

**Solution:**
- DELETE old row, INSERT new row
- Use UPDATE on partitioned table with proper handling
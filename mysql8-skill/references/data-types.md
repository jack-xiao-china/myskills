---
name: data-types
description: MySQL 8.4 Data Types - numeric, date/time, string, JSON, spatial types with constraints
type: reference
---

# MySQL 8.4 Data Types Reference

## Table of Contents
- [13.1 Numeric Data Types](#13-1-numeric-data-types)
- [13.2 Date and Time Data Types](#13-2-date-and-time-data-types)
- [13.3 String Data Types](#13-3-string-data-types)
- [13.4 Spatial Data Types](#13-4-spatial-data-types)
- [13.5 JSON Data Type](#13-5-json-data-type)
- [13.6 Data Type Storage Requirements](#13-6-storage-requirements)
- [13.7 Choosing Data Types](#13-7-choosing-data-types)

---

## 13.1 Numeric Data Types

### Integer Types

| Type | Storage | Signed Range | Unsigned Range |
|------|---------|--------------|----------------|
| TINYINT | 1 byte | -128 to 127 | 0 to 255 |
| SMALLINT | 2 bytes | -32768 to 32767 | 0 to 65535 |
| MEDIUMINT | 3 bytes | -8388608 to 8388607 | 0 to 16777215 |
| INT/INTEGER | 4 bytes | -2147483648 to 2147483647 | 0 to 4294967295 |
| BIGINT | 8 bytes | -9223372036854775808 to 9223372036854775807 | 0 to 18446744073709551615 |

**Syntax:**
```sql
col_name INT                    -- Standard
col_name INT UNSIGNED           -- Unsigned (no negative values)
col_name INT(11)                -- Display width (deprecated in 8.0.17+)
col_name INT ZEROFILL           -- Zero-fill (deprecated in 8.0.17+)
```

**Constraints:**
- UNSIGNED: disallows negative values, doubles positive range
- ZEROFILL: deprecated since 8.0.17; use application formatting
- Display width (M): deprecated since 8.0.17; no effect on range

**BOOL/BOOLEAN:**
- Synonyms for TINYINT(1)
- TRUE = 1, FALSE = 0

---

### Fixed-Point Types (Exact Values)

**DECIMAL/NUMERIC:**
```sql
col_name DECIMAL               -- Default DECIMAL(10,0)
col_name DECIMAL(M)            -- M digits total, 0 decimal places
col_name DECIMAL(M,D)          -- M total, D decimal places
col_name DECIMAL(M,D) UNSIGNED -- Unsigned, no negative
```

**Constraints:**
- M (precision): 1 to 65 (default 10)
- D (scale): 0 to 30, must be ≤ M (default 0)
- Storage: varies (approx. 4-5 bytes per 9 digits)
- Exact arithmetic (no rounding errors)

**Storage Calculation:**
- Left of decimal: ⌈(M-D)/9⌉ × 4 + remainder bytes
- Right of decimal: ⌈D/9⌉ × 4 + remainder bytes

---

### Floating-Point Types (Approximate Values)

**FLOAT:**
```sql
col_name FLOAT                 -- 4 bytes, single precision
col_name FLOAT(M,D)            -- Deprecated syntax (M,D)
col_name FLOAT(p)              -- p: precision (0-53)
```

- p ≤ 24: FLOAT (4 bytes)
- p > 24: DOUBLE (8 bytes)
- Range: ±3.402823466E38 to ±1.175494351E-38

**DOUBLE/REAL:**
```sql
col_name DOUBLE                -- 8 bytes, double precision
col_name DOUBLE PRECISION      -- Synonym
col_name REAL                  -- Synonym (unless REAL_AS_FLOAT SQL mode)
```

- Range: ±1.7976931348623157E308 to ±2.2250738585072014E-308

**Constraints:**
- Approximate values (rounding errors possible)
- Not suitable for financial calculations
- IEEE 754 format

---

### Bit-Value Type

**BIT:**
```sql
col_name BIT                   -- BIT(1) default
col_name BIT(M)                -- M bits (1 to 64)
```

**Constraints:**
- M range: 1 to 64
- Storage: ⌈M/8⌉ bytes
- Display: binary value (0b101...)
- Bit functions: &, |, ^, ~, <<, >>

---

## 13.2 Date and Time Data Types

### DATE

```sql
col_name DATE
```

- Format: 'YYYY-MM-DD'
- Range: '1000-01-01' to '9999-12-31'
- Storage: 3 bytes
- Zero date: '0000-00-00' (depends on NO_ZERO_DATE mode)

---

### TIME

```sql
col_name TIME
col_name TIME(fsp)            -- Fractional seconds precision
```

- Format: 'HH:MM:SS[.fraction]'
- Range: '-838:59:59' to '838:59:59' (extended for time arithmetic)
- Storage: 3 bytes + (fsp > 0: 1-3 bytes)
- fsp: 0 to 6 (default 0)
- Note: Not limited to 24-hour range (can represent time differences)

---

### DATETIME

```sql
col_name DATETIME
col_name DATETIME(fsp)        -- Fractional seconds precision
```

- Format: 'YYYY-MM-DD HH:MM:SS[.fraction]'
- Range: '1000-01-01 00:00:00' to '9999-12-31 23:59:59'
- Storage: 5 bytes + (fsp > 0: 0-3 bytes)
- fsp: 0 to 6 (default 0)

---

### TIMESTAMP

```sql
col_name TIMESTAMP
col_name TIMESTAMP(fsp)       -- Fractional seconds precision
col_name TIMESTAMP DEFAULT CURRENT_TIMESTAMP  -- Auto-set on insert
col_name TIMESTAMP ON UPDATE CURRENT_TIMESTAMP -- Auto-update
```

- Format: 'YYYY-MM-DD HH:MM:SS[.fraction]'
- Range: '1970-01-01 00:00:01' UTC to '2038-01-19 03:14:07' UTC
- Storage: 4 bytes + (fsp > 0: 0-3 bytes)
- fsp: 0 to 6 (default 0)

**Special Behavior:**
- Stored as UTC, converted to/from session time zone
- Auto-initialization: DEFAULT CURRENT_TIMESTAMP
- Auto-update: ON UPDATE CURRENT_TIMESTAMP
- First TIMESTAMP column gets DEFAULT CURRENT_TIMESTAMP implicitly (pre-8.0)
- MySQL 8.0+: explicit DEFAULT required

**Constraints:**
- Limited range (ends in 2038 - "Year 2038 problem")
- Time zone dependent
- Not suitable for dates before 1970 or after 2038

---

### YEAR

```sql
col_name YEAR
col_name YEAR(4)              -- Deprecated (4 is implicit)
```

- Format: YYYY (display), 1-byte internal
- Range: 1901 to 2155, plus 0000
- Storage: 1 byte
- Two-digit input: 70-99 → 1970-1999, 00-69 → 2000-2069

---

### Date/Time SQL Mode Constraints

**Modes affecting date handling:**
- `ALLOW_INVALID_DATES`: allows invalid dates like '2024-02-30'
- `NO_ZERO_DATE`: disallows '0000-00-00' dates
- `NO_ZERO_IN_DATE`: disallows dates with zero parts like '2024-00-01'
- `INVALID_DATES`: treats invalid dates as error (strict mode)

---

## 13.3 String Data Types

### Fixed-Length String: CHAR

```sql
col_name CHAR                  -- CHAR(1) default
col_name CHAR(M)               -- M characters (0 to 255)
col_name CHAR(M) CHARACTER SET charset
col_name NATIONAL CHAR(M)      -- NCHAR, uses utf8mb4
```

**Constraints:**
- M range: 0 to 255 characters
- Storage: M × w bytes (w = max bytes per character)
- Right-padded with spaces to full length
- Trailing spaces removed on retrieval (unless PAD_CHAR_TO_FULL_LENGTH mode)
- Storage: M bytes for latin1, M×4 bytes for utf8mb4

---

### Variable-Length String: VARCHAR

```sql
col_name VARCHAR(M)            -- M characters maximum
col_name VARCHAR(M) CHARACTER SET charset
col_name NATIONAL VARCHAR(M)   -- NVARCHAR, uses utf8mb4
```

**Constraints:**
- M range: 0 to 65,535 (subject to row size limits)
- Storage: L + 1-2 bytes (L = actual string length in bytes)
- 1 byte overhead if L ≤ 255, 2 bytes if L > 255
- Trailing spaces NOT removed on storage
- Effective max depends on row size limit (65,535 bytes total)

**Row Size Considerations:**
- All columns combined must fit in row size limit
- For utf8mb4: VARCHAR(16383) max per column if no other columns
- VARCHAR > 255 may require 2-byte length prefix

---

### TEXT Types

| Type | Max Length (bytes) | Storage |
|------|-------------------|---------|
| TINYTEXT | 255 | L + 1 byte |
| TEXT | 65,535 | L + 2 bytes |
| MEDIUMTEXT | 16,777,215 (~16MB) | L + 3 bytes |
| LONGTEXT | 4,294,967,295 (~4GB) | L + 4 bytes |

**Syntax:**
```sql
col_name TEXT
col_name TEXT CHARACTER SET charset
col_name MEDIUMTEXT
col_name LONGTEXT
```

**Constraints:**
- TEXT cannot have DEFAULT value (MySQL 8.0+: BLOB/TEXT can have DEFAULT)
- TEXT columns stored off-row when large
- TEXT can have character set and collation
- Cannot be full primary key (can be part of index)
- Index requires prefix length specification

---

### Binary Types: BINARY, VARBINARY, BLOB

**BINARY:**
```sql
col_name BINARY(M)             -- M bytes fixed-length
```
- M range: 0 to 255
- Similar to CHAR but stores binary bytes
- Right-padded with 0x00 bytes

**VARBINARY:**
```sql
col_name VARBINARY(M)          -- M bytes maximum
```
- M range: 0 to 65,535 (subject to row limits)

**BLOB Types:**
| Type | Max Length (bytes) | Storage |
|------|-------------------|---------|
| TINYBLOB | 255 | L + 1 byte |
| BLOB | 65,535 (~64KB) | L + 2 bytes |
| MEDIUMBLOB | 16,777,215 (~16MB) | L + 3 bytes |
| LONGBLOB | 4,294,967,295 (~4GB) | L + 4 bytes |

**Constraints:**
- No character set or collation
- Binary comparison (byte-by-byte)
- Cannot have DEFAULT in MySQL < 8.0
- Often stored off-row

---

### ENUM Type

```sql
col_name ENUM('value1','value2','value3',...)
```

**Constraints:**
- Maximum 65,535 distinct values
- Storage: 1-2 bytes depending on count
- Values stored as integer index (1-based)
- Invalid values stored as 0 (empty string if strict mode)
- Sorts by index order, not alphabetical
- Case-insensitive comparison (unless _bin collation)

**Example:**
```sql
CREATE TABLE t1 (
    status ENUM('active', 'pending', 'inactive')
);
INSERT INTO t1 VALUES ('active'), (1);  -- Both store 'active'
```

---

### SET Type

```sql
col_name SET('val1','val2','val3',...)
```

**Constraints:**
- Maximum 64 distinct members
- Storage: 1-8 bytes depending on count
- Values stored as bitmap (each member = one bit)
- Stores multiple values: 'val1,val2'
- Duplicate values ignored
- Order doesn't matter

**Example:**
```sql
CREATE TABLE t1 (
    permissions SET('read', 'write', 'execute', 'admin')
);
INSERT INTO t1 VALUES ('read,write'), ('admin');
```

---

## 13.4 Spatial Data Types

### Geometry Types

```sql
col_name GEOMETRY              -- Generic spatial type
col_name POINT                 -- Single point
col_name LINESTRING            -- Line path
col_name POLYGON               -- Area
col_name MULTIPOINT            -- Collection of points
col_name MULTILINESTRING       -- Collection of lines
col_name MULTIPOLYGON          -- Collection of polygons
col_name GEOMETRYCOLLECTION    -- Mixed collection
```

**Constraints:**
- Based on OpenGIS standards
- Requires SPATIAL index for efficiency
- Coordinate storage: double precision
- SRID (Spatial Reference System Identifier): default 0
- MySQL 8.0+: supports multiple SRIDs

---

## 13.5 JSON Data Type

### JSON Type

```sql
col_name JSON
```

**Constraints:**
- Stores JSON documents
- Validated on insert (invalid JSON rejected)
- Storage: similar to LONGBLOB (up to ~4GB)
- Binary internal format (not plain text)
- Cannot have DEFAULT value (MySQL 8.0+: can have DEFAULT)

**JSON Functions:**
- `JSON_EXTRACT()`: extract value
- `JSON_ARRAY()`, `JSON_OBJECT()`: create JSON
- `JSON_MERGE()`, `JSON_MERGE_PRESERVE()`: merge documents
- `JSON_SET()`, `JSON_INSERT()`, `JSON_REPLACE()`: modify
- `JSON_REMOVE()`: remove elements
- `JSON_CONTAINS()`, `JSON_SEARCH()`: search
- `JSON_TYPE()`, `JSON_VALID()`: validation
- `->` and `->>` operators: shorthand extraction

---

## 13.6 Data Type Storage Requirements

### Summary Table

| Type | Storage |
|------|---------|
| TINYINT | 1 byte |
| SMALLINT | 2 bytes |
| MEDIUMINT | 3 bytes |
| INT | 4 bytes |
| BIGINT | 8 bytes |
| FLOAT | 4 bytes |
| DOUBLE | 8 bytes |
| DECIMAL | Variable (depends on precision) |
| BIT(M) | ⌈M/8⌉ bytes |
| DATE | 3 bytes |
| TIME | 3 bytes + fractional storage |
| DATETIME | 5 bytes + fractional storage |
| TIMESTAMP | 4 bytes + fractional storage |
| YEAR | 1 byte |
| CHAR(M) | M × max_bytes_per_char |
| VARCHAR(M) | L + 1-2 bytes |
| TEXT | L + 1-4 bytes |
| BLOB | L + 1-4 bytes |
| ENUM | 1-2 bytes |
| SET | 1-8 bytes |
| JSON | Similar to LONGBLOB |
| GEOMETRY | Variable |

---

## 13.7 Choosing Data Types

### Best Practices

**Integers:**
- Use smallest type that fits your range
- UNSIGNED when no negative values needed
- BIGINT for auto_increment primary keys

**Decimals:**
- DECIMAL for exact values (money, measurements)
- FLOAT/DOUBLE for approximate values (scientific)

**Strings:**
- CHAR for fixed-length (codes, flags)
- VARCHAR for variable-length (names, descriptions)
- TEXT for large content
- Use utf8mb4 character set

**Dates:**
- DATE for dates only
- TIME for time only
- DATETIME for full timestamp (large range)
- TIMESTAMP for auto-tracking (limited range)

**JSON:**
- Use for flexible/document-style data
- Not for structured data that can be normalized

**Spatial:**
- GEOMETRY for generic spatial data
- Specific types when you know the shape
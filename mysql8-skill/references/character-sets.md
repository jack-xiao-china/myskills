---
name: character-sets
description: MySQL 8.4 Character Sets, Collations, and Unicode support
type: reference
---

# MySQL 8.4 Character Sets and Collations Reference

## Table of Contents
- [12.1 General Concepts](#12-1-general-concepts)
- [12.2 Character Sets in MySQL](#12-2-character-sets-in-mysql)
- [12.3 Specifying Character Sets](#12-3-specifying-character-sets)
- [12.4 Connection Character Sets](#12-4-connection-character-sets)
- [12.5 Collation Selection](#12-5-collation-selection)
- [12.6 Supported Character Sets](#12-6-supported-character-sets)
- [12.7 Restrictions](#12-7-restrictions)

---

## 12.1 General Concepts

### Character Set
- Set of symbols and encodings
- Each character mapped to numeric code

### Collation
- Set of rules for comparing characters in a character set
- Determines sort order and equality comparison

### Key Terms
- **Charset**: Character set name (e.g., utf8mb4)
- **Collation**: Collation name (e.g., utf8mb4_general_ci)
- **_ci**: Case-insensitive collation
- **_cs**: Case-sensitive collation
- **_bin**: Binary collation (compares by code value)

---

## 12.2 Character Sets in MySQL

### Default Character Sets

**Server Level:**
- `character_set_server`: default for databases and tables
- Default in MySQL 8.0+: `utf8mb4`

**Database Level:**
- `character_set_database`: database default
- Specified in CREATE DATABASE, inherited by tables

**Table Level:**
- Specified in CREATE TABLE
- Inherits database default if not specified

**Column Level:**
- Specified in column definition
- Inherits table default if not specified

### Character Set Information

```sql
-- Show available character sets
SHOW CHARACTER SET;
SHOW CHARSET;

-- Show available collations
SHOW COLLATION;

-- Information Schema queries
SELECT * FROM INFORMATION_SCHEMA.CHARACTER_SETS;
SELECT * FROM INFORMATION_SCHEMA.COLLATIONS;
SELECT * FROM INFORMATION_SCHEMA.COLLATION_CHARACTER_SET_APPLICABILITY;
```

---

## 12.3 Specifying Character Sets

### Server Level

**Configuration File:**
```ini
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_0900_ai_ci
```

**Runtime:**
```sql
SET GLOBAL character_set_server = utf8mb4;
SET GLOBAL collation_server = utf8mb4_0900_ai_ci;
```

### Database Level

```sql
CREATE DATABASE db_name
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

ALTER DATABASE db_name
    CHARACTER SET latin1
    COLLATE latin1_swedish_ci;
```

### Table Level

```sql
CREATE TABLE t1 (
    col1 VARCHAR(100)
) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

ALTER TABLE t1 CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE t1 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Column Level

```sql
CREATE TABLE t1 (
    col1 VARCHAR(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci,
    col2 TEXT CHARACTER SET latin1,
    col3 ENUM('a','b') CHARACTER SET utf8mb3
);
```

### String Literal Level

```sql
-- Using introducer syntax
SELECT _utf8mb4'Unicode string';
SELECT _latin1'Latin string';
SELECT _binary'Binary string';

-- National character set (N prefix)
SELECT N'National string';  -- Same as _utf8mb4
```

---

## 12.4 Connection Character Sets

### Connection Variables

| Variable | Purpose |
|----------|---------|
| character_set_client | Character set for statements sent from client |
| character_set_connection | Character set for literals without introducer |
| character_set_results | Character set for results sent to client |
| character_set_database | Default database character set |

### Setting Connection Character Sets

**Multiple methods:**
```sql
SET NAMES 'utf8mb4';
SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci;

SET CHARACTER SET utf8mb4;

-- Individual variables
SET character_set_client = utf8mb4;
SET character_set_connection = utf8mb4;
SET character_set_results = utf8mb4;
```

### Impermissible Client Character Sets

Cannot be used as `character_set_client`:
- utf16
- utf16le
- utf32
- ucs2

These cannot represent all client-sent characters (e.g., NULL byte).

---

## 12.5 Collation Selection

### Collation Naming Convention

Format: `charset_collation_suffix`

**Suffixes:**
- `_ai`: Accent-insensitive (default for Unicode)
- `_as`: Accent-sensitive
- `_ci`: Case-insensitive
- `_cs`: Case-sensitive
- `_bin`: Binary comparison
- `_0900`: Based on UCA 9.0.0 (Unicode Collation Algorithm)

### Default Collation

Each character set has a default collation:
- utf8mb4: utf8mb4_0900_ai_ci (MySQL 8.0+)
- latin1: latin1_swedish_ci

### Collation Precedence

1. Explicit COLLATE clause
2. Column collation
3. Table default collation
4. Database default collation
5. Server default collation

### Using COLLATE Clause

```sql
-- In ORDER BY
SELECT * FROM t1 ORDER BY col1 COLLATE utf8mb4_general_ci;

-- In WHERE clause
SELECT * FROM t1 WHERE col1 COLLATE utf8mb4_bin = 'ABC';

-- In aggregate functions
SELECT MAX(col1 COLLATE utf8mb4_unicode_ci) FROM t1;

-- In table creation
CREATE TABLE t1 (col1 VARCHAR(10) COLLATE utf8mb4_general_ci);
```

---

## 12.6 Supported Character Sets

### Unicode Character Sets

**utf8mb4 (Recommended)**
- Full UTF-8 encoding (4 bytes max)
- Supports all Unicode characters
- Default in MySQL 8.0+
- Collations: utf8mb4_0900_ai_ci, utf8mb4_general_ci, utf8mb4_unicode_ci, utf8mb4_bin

**utf8mb3 (Deprecated alias: utf8)**
- 3-byte UTF-8 encoding
- Does NOT support supplementary characters (above U+FFFF)
- Deprecated in MySQL 8.0

**utf16, utf16le, utf32**
- Fixed-length encoding
- Cannot be used as client character set

### Western European Character Sets

**latin1 (cp1252)**
- Windows Western European
- Default in MySQL 5.7 and earlier
- Collations: latin1_swedish_ci, latin1_general_ci, latin1_bin

**ascii**
- 7-bit ASCII only
- Collations: ascii_general_ci, ascii_bin

### Other Character Sets

**CJK (Chinese, Japanese, Korean):**
- gb18030: Chinese national standard
- gbk: Simplified Chinese
- big5: Traditional Chinese
- euckr: Korean
- sjis, cp932: Japanese

**Central European:**
- latin2: ISO 8859-2
- cp1250: Windows Central European

**Cyrillic:**
- koi8r, koi8u: Russian/Ukrainian
- cp1251: Windows Cyrillic

---

## 12.7 Restrictions

### Index Length Restrictions

**Maximum index length calculation:**
- Index bytes = column length × max bytes per character
- Character sets with variable encoding: utf8mb4 can use up to 4 bytes per char

**InnoDB limits:**
- Maximum index key length: 3072 bytes (MySQL 8.0+)
- For utf8mb4: VARCHAR(768) indexed fully (768 × 4 = 3072)

### Conversion Restrictions

**Cannot convert to/from:**
- utf16/utf16le/utf32 ↔ latin1 or other single-byte charset (may lose characters)

**TEXT/BLOB restrictions:**
- TEXT columns have character set
- BLOB columns have no character set (binary)
- Cannot specify collation for BLOB

### ALTER TABLE Conversion

```sql
-- Convert table to new character set
ALTER TABLE t1 CONVERT TO CHARACTER SET utf8mb4;

-- Warning: may truncate data if new charset uses more bytes
-- Check with SHOW CREATE TABLE first
```

### Restrictions on Identifiers

- Database names: always stored in utf8mb3 (3-byte)
- Table/column names: use character set specified at creation
- Maximum identifier length: 64 characters (not bytes)

---

## 12.8 Character Set Configuration Best Practices

### Migration from utf8mb3 to utf8mb4

**Steps:**
1. Backup databases
2. Check column widths (may need expansion)
3. Convert character set
4. Verify data integrity

```sql
-- Check for truncation risk
SELECT TABLE_NAME, COLUMN_NAME, CHARACTER_SET_NAME,
       COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS
WHERE CHARACTER_SET_NAME = 'utf8mb3';

-- Convert
ALTER DATABASE db_name CHARACTER SET utf8mb4;
ALTER TABLE t1 CONVERT TO CHARACTER SET utf8mb4;
```

### Connection Character Set Configuration

**Recommended settings:**
```ini
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_0900_ai_ci

[client]
default-character-set=utf8mb4
```

### Application Considerations

- Use utf8mb4 for all new tables/databases
- Set connection character set at connection start
- Handle character set properly in application layer
- Consider collation for proper sorting/comparison
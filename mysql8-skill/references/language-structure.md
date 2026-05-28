---
name: language-structure
description: MySQL 8.4 Language Structure - SQL literals, identifiers, variables, keywords, and comments
type: reference
---

# MySQL 8.4 Language Structure Reference

## Table of Contents
- [11.1 Literal Values](#11-1-literal-values)
- [11.2 Schema Object Names](#11-2-schema-object-names)
- [11.3 User-Defined Variables](#11-3-user-defined-variables)
- [11.4 System Variables](#11-4-system-variables)
- [11.5 Keywords and Reserved Words](#11-5-keywords-and-reserved-words)
- [11.6 Comments](#11-6-comments)

---

## 11.1 Literal Values

### 11.1.1 String Literals

**Syntax:**
- Single quotes: `'string'`
- Double quotes: `"string"` (when ANSI_QUOTES SQL mode is NOT enabled)
- Alternative: `{'string'}` for compatibility with ESQL

**Escape Sequences:**
| Sequence | Meaning |
|----------|---------|
| `\0` | ASCII NUL (0x00) |
| `\'` | Single quote |
| `\"` | Double quote |
| `\b` | Backspace |
| `\n` | Newline (linefeed) |
| `\r` | Carriage return |
| `\t` | Tab |
| `\\` | Backslash |
| `\%` | Percent sign (LIKE wildcard escape) |
| `\_` | Underscore (LIKE wildcard escape) |

**Constraints:**
- Maximum length: depends on `max_allowed_packet` system variable
- If ANSI_QUOTES mode enabled, double quotes are for identifiers only
- String concatenation: use `CONCAT()` function, not `+` operator

**Character Set Handling:**
- Default character set: `character_set_client` system variable
- Introducer syntax: `_charset_name'string'` or `N'string'` (for national character set)
- Supported introducers: `_utf8mb4`, `_utf8mb3`, `_latin1`, `_binary`, etc.

**Examples:**
```sql
'This is a string'
"Another string"  -- only when ANSI_QUOTES is OFF
_utf8mb4'Unicode string'
N'National character string'
```

---

### 11.1.2 Numeric Literals

**Integer Literals:**
- Exact-value integers: `123`, `-456`
- Hexadecimal: `0x1A`, `X'1A'` (treated as string by default, number with +0)
- Bit-value: `0b101`, `b'101'` (MySQL 8.0+)

**Decimal Literals:**
- Format: `123.45`, `.45`, `-123.456`
- Scientific notation: `1.23E10`, `-1.2e-5`

**Numeric Type Constraints:**
| Type | Range |
|------|-------|
| TINYINT | -128 to 127 (signed), 0 to 255 (unsigned) |
| SMALLINT | -32768 to 32767 (signed), 0 to 65535 (unsigned) |
| MEDIUMINT | -8388608 to 8388607 (signed), 0 to 16777215 (unsigned) |
| INT | -2147483648 to 2147483647 (signed), 0 to 4294967295 (unsigned) |
| BIGINT | -9223372036854775808 to 9223372036854775807 (signed), 0 to 18446744073709551615 (unsigned) |

**Decimal Precision:**
- DECIMAL(M,D): M = total digits (1-65), D = decimal places (0-30, D ≤ M)
- Default: DECIMAL(10,0) if M/D omitted

**Floating Point:**
- FLOAT: approximate single precision (4 bytes)
- DOUBLE: approximate double precision (8 bytes)
- Note: floating point arithmetic is approximate, not exact

---

### 11.1.3 Date and Time Literals

**DATE Literal:**
- Format: `'YYYY-MM-DD'` or `'YYYYMMDD'` as string
- Range: '1000-01-01' to '9999-12-31'
- Zero value: '0000-00-00' (allowed only if NO_ZERO_DATE SQL mode is OFF)

**TIME Literal:**
- Format: `'HH:MM:SS'`, `'HH:MM'`, `'HH'`, `'HHMMSS'`, etc.
- Range: '-838:59:59' to '838:59:59'
- Fractional seconds: `'HH:MM:SS.fraction'` (up to 6 digits)

**DATETIME Literal:**
- Format: `'YYYY-MM-DD HH:MM:SS'`
- Range: '1000-01-01 00:00:00' to '9999-12-31 23:59:59'
- Fractional seconds: up to 6 digits

**TIMESTAMP Literal:**
- Range: '1970-01-01 00:00:01' UTC to '2038-01-19 03:14:07' UTC
- Converted from current time zone to UTC for storage, converted back for retrieval
- Fractional seconds: up to 6 digits

**YEAR Literal:**
- Format: 'YYYY' or YYYY as number
- Range: 1901 to 2155, plus 0000

**Constraints:**
- Two-digit year interpretation: 70-99 → 1970-1999, 00-69 → 2000-2069
- SQL modes affecting date handling: NO_ZERO_DATE, NO_ZERO_IN_DATE, INVALID_DATES
- Allow_invalid_dates mode allows dates like '2024-02-30'

---

### 11.1.4 Hexadecimal Literals

**Syntax:**
- `0xHHHH` format: `0x1A`, `0xFFFF`
- `X'HHHH'` format: `X'1A'`, `X'FFFF'` (MySQL 8.0+)

**Behavior:**
- In numeric context: treated as integers (`0x1A + 0` → 26)
- In string context: treated as binary strings (`0x4D7953514C` → 'MySQL')
- X'...' format always produces string

**Constraints:**
- Odd number of hex digits: last digit treated as '0' prefix (X'A' = X'0A')
- Hex strings are binary type, not character type

---

### 11.1.5 Bit-Value Literals

**Syntax:**
- `0bBBBB` format: `0b101`, `0b11110000`
- `b'BBBB'` format: `b'101'`, `b'11110000'`

**Behavior:**
- In numeric context: treated as integers (`0b101 + 0` → 5)
- In string context: treated as binary strings

**Constraints:**
- MySQL 8.0+ feature
- Maximum bits: 64 (BIGINT range)

---

### 11.1.6 Boolean Literals

**Values:**
- TRUE: equivalent to 1
- FALSE: equivalent to 0

**Usage:**
- `SELECT TRUE, FALSE;` → 1, 0
- `WHERE col = TRUE` matches col = 1
- BOOL/BOOLEAN type synonyms for TINYINT(1)

---

### 11.1.7 NULL Values

**Meaning:**
- Represents "no data" or "unknown value"
- Different from zero or empty string

**Behavior:**
- Arithmetic with NULL: NULL (`NULL + 1` = NULL)
- Comparison with NULL: NULL (`NULL = NULL` is NULL, not TRUE)
- `IS NULL` / `IS NOT NULL`: proper NULL checks
- `IFNULL(expr1, expr2)` / `COALESCE()`: NULL handling functions

**Constraints:**
- PRIMARY KEY columns cannot be NULL
- UNIQUE columns can have one NULL (unless explicitly NOT NULL)
- Foreign key NULL handling depends on definition
- GROUP BY treats all NULLs as equal
- ORDER BY treats NULLs as equal, sorted before non-NULLs by default

---

## 11.2 Schema Object Names (Identifiers)

### Naming Rules

**Permitted Characters:**
- Unquoted identifiers: ASCII letters (a-z, A-Z), digits (0-9), underscore (_), dollar sign ($)
- First character: must be letter or underscore (not digit)
- Quoted identifiers: any character including spaces, Unicode

**Quoting Identifiers:**
- Backtick: `identifier` (MySQL standard)
- Double quote: "identifier" (when ANSI_QUOTES mode is ON)
- Quote escaping: ``ident``ifier`` or `ident\`ifier`

**Maximum Lengths:**
| Object Type | Max Length (characters) |
|-------------|------------------------|
| Database | 64 |
| Table | 64 |
| Column | 64 |
| Index | 64 |
| Constraint | 64 |
| View | 64 |
| Stored routine | 64 |
| Trigger | 64 |
| Event | 64 |
| User account | 32 (before 8.0), 80 (8.0+) |
| Alias | 256 |

**Case Sensitivity:**
- Depends on `lower_case_table_names` system variable:
  - 0: case-sensitive (Linux default)
  - 1: case-insensitive, stored lowercase (Windows default)
  - 2: case-insensitive, stored as-is (macOS default)
- Column names are case-insensitive regardless of setting

**Reserved Word Handling:**
- Reserved words as identifiers must be quoted
- Non-reserved keywords may be unquoted
- Example: `SELECT` is reserved, `SELECT` as column name must be ``SELECT``

**Constraints:**
- Dollar sign ($) as initial character: restricted in MySQL 8.1+ for unquoted identifiers containing multiple $
- No embedded NULL characters (0x00)
- No trailing spaces in unquoted identifiers

---

## 11.3 User-Defined Variables

**Syntax:**
- `@var_name` format
- Assignment: `SET @var = value`, `SELECT @var := value`

**Types:**
- Dynamic: type determined by assigned value
- Can be integer, decimal, floating-point, string, or NULL

**Scope:**
- Session-level: persists for connection duration
- Not visible to other sessions

**Usage Constraints:**
- Cannot be used in prepared statements as direct substitution
- Expression evaluation order is undefined (don't reference same variable in expression and assignment)
- NULL until first assignment

**Examples:**
```sql
SET @x = 1, @y = 2;
SELECT @x := @x + 1;
SELECT @total := SUM(price) FROM orders;
```

---

## 11.4 System Variables

### Global vs Session Variables

**Global Variables:**
- Affect overall server operation
- Set with: `SET GLOBAL var_name = value` or `SET @@global.var_name = value`
- Requires SUPER privilege
- Persist across restarts if set in configuration file

**Session Variables:**
- Affect current connection only
- Set with: `SET SESSION var_name = value` or `SET @@session.var_name = value`
- Default to global values at connection start

**Persisted Variables:**
- MySQL 8.0+: `SET PERSIST var_name = value` survives restarts
- Stored in `mysqld-auto.cnf` in data directory

### Key System Variables

**SQL Mode (`sql_mode`):**
- Controls server SQL behavior
- Common values: STRICT_TRANS_TABLES, NO_ZERO_DATE, ANSI_QUOTES, etc.
- Multiple modes: comma-separated list

**Character Set Variables:**
- `character_set_server`: server default character set
- `character_set_client`: client sent data character set
- `character_set_connection`: connection character set
- `character_set_results`: result character set
- `character_set_database`: database default

**Other Important Variables:**
- `max_allowed_packet`: max packet size (default 64MB in 8.4)
- `auto_increment_increment`, `auto_increment_offset`: for replication
- `default_storage_engine`: default table type (InnoDB)
- `foreign_key_checks`: enable/disable FK constraint checks

---

## 11.5 Keywords and Reserved Words

### Reserved Words (Must Be Quoted as Identifiers)

Major reserved words in MySQL 8.4 include:
- SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, TABLE, INDEX
- WHERE, FROM, JOIN, ON, GROUP, ORDER, HAVING, LIMIT, OFFSET
- AND, OR, NOT, IN, EXISTS, BETWEEN, LIKE, IS, NULL, TRUE, FALSE
- PRIMARY, UNIQUE, FOREIGN, KEY, REFERENCES, CONSTRAINT
- FUNCTION, PROCEDURE, TRIGGER, EVENT, VIEW
- REPLICATION, MASTER, SLAVE (deprecated), SOURCE, REPLICA
- GROUP, RANK, DENSE_RANK, ROW_NUMBER (window functions)
- JSON, ARRAY (8.0+)
- And many more...

### Non-Reserved Keywords

Keywords that can be used as unquoted identifiers:
- ACTION, AFTER, BEFORE, CASCADE, CHARSET, COLLATION
- DATA, DATABASES, ENGINES, FIELDS, FIRST, LAST
- OPTION, OPTIONS, PRIVILEGES, PROCESSLIST, STATUS
- TEMPORARY, UNDO, USAGE, VALUE, VALUES, WARNINGS

### New Reserved Words in MySQL 8.0/8.4

- GROUP (as window function qualifier)
- LATERAL (lateral derived tables)
- ARRAY, MEMBER (JSON/array operators)
- PERSIST, PERSIST_ONLY (SET command)

---

## 11.6 Comments

### Comment Syntax

**Single-Line Comments:**
- `# comment` until end of line
- `-- comment` (note: requires space after --)

**Multi-Line Comments:**
- `/* comment */` standard C-style
- Can span multiple lines
- Cannot be nested

**Conditional Comments:**
- `/*! MySQL code */`: executed by MySQL only
- `/*!12345 MySQL code */`: executed if MySQL version >= 12345
- Example: `/*!50110 KEY_BLOCK_SIZE=1024 */`

**Optimizer Hints:**
- `/*+ hint_name(@name ...) */`
- Example: `/*+ INDEX(t1 idx1) */`
- Affects query optimizer behavior

**Constraints:**
- Comments within strings are part of the string
- `--` comment requires space after (prevents issues with negative numbers like `5--3`)
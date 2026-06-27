# Cursor Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-declare.html

---

## DECLARE

**Purpose**: Define a cursor for retrieving a small number of rows at a time out of a larger query

### Synopsis
```sql
DECLARE name [ BINARY ] [ ASENSITIVE | INSENSITIVE ] [ [ NO ] SCROLL ]
    CURSOR [ { WITH | WITHOUT } HOLD ] FOR query
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Cursor name; must differ from any other active cursor in the session |
| `BINARY` | Return data in binary rather than text format |
| `ASENSITIVE` / `INSENSITIVE` | Cursor sensitivity; in PostgreSQL all cursors are insensitive, so these have no effect (accepted for SQL standard compatibility) |
| `SCROLL` | Cursor can retrieve rows non-sequentially (e.g., backward) |
| `NO SCROLL` | Cursor cannot retrieve rows non-sequentially |
| `WITH HOLD` | Cursor can continue to be used after the creating transaction commits |
| `WITHOUT HOLD` | Cursor cannot be used outside the creating transaction (default) |
| `query` | A SELECT or VALUES command providing the rows |

### Key Constraints
- **Transaction scope**: Unless `WITH HOLD` is specified, the cursor can only be used within the current transaction. DECLARE without WITH HOLD is useless outside a transaction block — PostgreSQL raises an error if used outside a transaction block. Use BEGIN/COMMIT (or ROLLBACK) to define a transaction block.
- **WITH HOLD**: If the creating transaction commits successfully, the cursor remains accessible by subsequent transactions in the same session. If the creating transaction aborts (ROLLBACK), the cursor is removed. Held cursor rows are copied into a temporary file or memory area. A held cursor is closed by an explicit CLOSE or when the session ends.
- **WITH HOLD + FOR UPDATE/SHARE**: WITH HOLD may NOT be specified when the query includes FOR UPDATE or FOR SHARE.
- **SCROLL**: Required by the SQL standard for backward fetches. PostgreSQL allows backward fetches without SCROLL for simple plans (compatibility with older versions), but this should not be relied on. NO SCROLL disallows backward fetches in any case.
- **FOR UPDATE/SHARE + SCROLL**: Backward fetches are disallowed when the query includes FOR UPDATE or FOR SHARE; therefore SCROLL may not be specified in this case.
- **INSENSITIVE + FOR UPDATE/SHARE**: Specifying INSENSITIVE together with FOR UPDATE or FOR SHARE is an error.
- **No OPEN statement**: PostgreSQL has no explicit OPEN cursor statement; a cursor is considered open when declared. (ECPG, the embedded SQL preprocessor, supports standard OPEN.)
- **Volatile functions**: Scrollable cursors may give unexpected results if they invoke volatile functions — re-fetched rows may re-execute functions. Use NO SCROLL, or declare SCROLL WITH HOLD and commit before reading to materialize output.
- **Binary cursors**: Many applications (including psql) are not prepared for binary cursors. Under the extended query protocol, the Bind message overrides text/binary choice, making the BINARY concept obsolete there.
- **Portal**: The server data structure underlying an open cursor is called a portal; the portal name equals the cursor name. Open cursors are visible in the pg_cursors system view.

### Examples
```sql
-- Declare a basic cursor (within a transaction block)
BEGIN;
DECLARE liahona CURSOR FOR SELECT * FROM films;
FETCH FORWARD 5 FROM liahona;
CLOSE liahona;
COMMIT;

-- Scrollable cursor
DECLARE liahona SCROLL CURSOR FOR SELECT * FROM films;

-- Holdable cursor (survives commit)
BEGIN;
DECLARE c HOLD CURSOR WITH HOLD FOR SELECT * FROM big_table;
COMMIT;
-- Cursor remains open in a subsequent transaction
FETCH 10 FROM c;
CLOSE c;
```

---

## CLOSE

**Purpose**: Free the resources associated with an open cursor

### Synopsis
```sql
CLOSE { name | ALL }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | The name of an open cursor to close |
| `ALL` | Close all open cursors (PostgreSQL extension) |

### Key Constraints
- After a cursor is closed, no subsequent operations are allowed on it.
- **Non-holdable cursors** are implicitly closed when a transaction is terminated by COMMIT or ROLLBACK.
- **Holdable cursors (WITH HOLD)**: implicitly closed if the creating transaction aborts via ROLLBACK. If the creating transaction commits successfully, the held cursor remains open until an explicit CLOSE is executed, or the client disconnects.
- **Savepoint interaction**: If a cursor is closed after a savepoint which is later rolled back, the CLOSE is NOT rolled back — the cursor remains closed.
- CLOSE ALL is a PostgreSQL extension (not in the SQL standard).
- Open cursors can be listed by querying the pg_cursors system view.

### Examples
```sql
-- Close a named cursor
CLOSE liahona;

-- Close all open cursors
CLOSE ALL;
```

---

## FETCH

**Purpose**: Retrieve rows from a query using a previously-created cursor

### Synopsis
```sql
FETCH [ direction ] [ FROM | IN ] cursor_name

where direction can be one of:

    NEXT
    PRIOR
    FIRST
    LAST
    ABSOLUTE count
    RELATIVE count
    count
    ALL
    FORWARD
    FORWARD count
    FORWARD ALL
    BACKWARD
    BACKWARD count
    BACKWARD ALL
```

### Key Parameters
| Direction | Description |
|-----------|-------------|
| `NEXT` | Fetch the next row (default when direction omitted) |
| `PRIOR` | Fetch the prior row |
| `FIRST` | Fetch the first row of the query (same as ABSOLUTE 1) |
| `LAST` | Fetch the last row of the query (same as ABSOLUTE -1) |
| `ABSOLUTE count` | Fetch the count'th row, or abs(count)'th row from the end if negative; ABSOLUTE 0 positions before the first row |
| `RELATIVE count` | Fetch the count'th succeeding row, or abs(count)'th prior row if negative; RELATIVE 0 re-fetches the current row |
| `count` | Fetch the next count rows (same as FORWARD count) |
| `ALL` | Fetch all remaining rows (same as FORWARD ALL) |
| `FORWARD` | Fetch the next row (same as NEXT) |
| `FORWARD count` | Fetch the next count rows; FORWARD 0 re-fetches the current row |
| `FORWARD ALL` | Fetch all remaining rows |
| `BACKWARD` | Fetch the prior row (same as PRIOR) |
| `BACKWARD count` | Fetch the prior count rows (scanning backwards); BACKWARD 0 re-fetches the current row |
| `BACKWARD ALL` | Fetch all prior rows (scanning backwards) |

| Parameter | Description |
|-----------|-------------|
| `count` | A possibly-signed integer constant determining location or number of rows. For FORWARD/BACKWARD, a negative count reverses the sense of the direction. |
| `cursor_name` | An open cursor's name |
| `FROM` / `IN` | Optional keywords preceding cursor name (IN, or omitting both, are PostgreSQL extensions) |

### Key Constraints
- **Cursor position**: A cursor is positioned before the first row when created. After fetching, it sits on the most recently retrieved row. Running off the end leaves it after the last row (or before the first row when fetching backward). FETCH ALL / FETCH BACKWARD ALL always leave the cursor positioned after the last row / before the first row.
- **Single-row forms**: NEXT, PRIOR, FIRST, LAST, ABSOLUTE, RELATIVE fetch a single row. If no such row exists, an empty result is returned and the cursor is positioned before the first row or after the last row as appropriate.
- **Re-fetch current row**: RELATIVE 0, FORWARD 0, and BACKWARD 0 re-fetch the most recently fetched row without moving the cursor. This fails (returns no row) if the cursor is positioned before the first row or after the last row.
- **SCROLL requirement**: Use any variant other than FETCH NEXT or FETCH FORWARD with a positive count only on cursors declared with SCROLL. PostgreSQL allows backwards fetch from non-SCROLL cursors for simple queries, but this is not guaranteed. NO SCROLL cursors disallow backward fetches entirely.
- **ABSOLUTE performance**: ABSOLUTE fetches are not faster than relative navigation — the implementation must traverse all intermediate rows. Negative absolute fetches are worse: the query must be read to the end first. Rewinding to the start (FETCH ABSOLUTE 0) is fast.
- **Output tag**: Returns command tag `FETCH count` where count is the number of rows fetched (possibly zero). In psql the tag is not displayed; the fetched rows are shown instead.
- **Compatibility**: The SQL standard defines FETCH for embedded SQL only. The FORWARD/BACKWARD forms, FETCH count, and FETCH ALL (where FORWARD is implicit) are PostgreSQL extensions. The standard allows only FROM before the cursor name; IN, or omitting both, are extensions.

### Examples
```sql
BEGIN WORK;

-- Set up a scrollable cursor:
DECLARE liahona SCROLL CURSOR FOR SELECT * FROM films;

-- Fetch the first 5 rows:
FETCH FORWARD 5 FROM liahona;

-- Fetch the previous row:
FETCH PRIOR FROM liahona;

-- Fetch the 6th row absolutely:
FETCH ABSOLUTE 6 FROM liahona;

-- Fetch all remaining rows:
FETCH ALL FROM liahona;

-- Close the cursor and end the transaction:
CLOSE liahona;
COMMIT WORK;
```

---

## MOVE

**Purpose**: Reposition a cursor without retrieving any data

### Synopsis
```sql
MOVE [ direction ] [ FROM | IN ] cursor_name

where direction can be one of:

    NEXT
    PRIOR
    FIRST
    LAST
    ABSOLUTE count
    RELATIVE count
    count
    ALL
    FORWARD
    FORWARD count
    FORWARD ALL
    BACKWARD
    BACKWARD count
    BACKWARD ALL
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `direction` | Identical set of directions as FETCH (NEXT/PRIOR/FIRST/LAST/ABSOLUTE/RELATIVE/count/ALL/FORWARD/FORWARD count/FORWARD ALL/BACKWARD/BACKWARD count/BACKWARD ALL) |
| `count` | A possibly-signed integer constant, same semantics as in FETCH |
| `cursor_name` | An open cursor's name |

### Key Constraints
- **No rows returned**: MOVE works exactly like FETCH, except it only repositions the cursor and does not return rows.
- **Same parameters**: All parameters and direction semantics are identical to FETCH; refer to FETCH for details.
- **Output tag**: Returns command tag `MOVE count` where count is the number of rows that a FETCH with the same parameters would have returned (possibly zero).
- **SCROLL requirement**: Same as FETCH — backward moves require the cursor to be declared with SCROLL; NO SCROLL disallows backward moves.
- **Not in SQL standard**: There is no MOVE statement in the SQL standard.

### Examples
```sql
BEGIN WORK;
DECLARE liahona CURSOR FOR SELECT * FROM films;

-- Skip the first 5 rows:
MOVE FORWARD 5 IN liahona;
-- Returns: MOVE 5

-- Fetch the 6th row from the cursor:
FETCH 1 FROM liahona;

-- Close the cursor and end the transaction:
CLOSE liahona;
COMMIT WORK;
```

---

## Cursor Lifecycle and Transaction Interaction

| Stage | Non-HOLD cursor | WITH HOLD cursor |
|-------|-----------------|------------------|
| DECLARE | Must be inside a transaction block (error otherwise) | Must be inside a transaction block |
| FETCH / MOVE | Allowed within creating transaction | Allowed within creating transaction AND after commit, in subsequent transactions of the same session |
| Implicit close on COMMIT | Closed | Remains open |
| Implicit close on ROLLBACK | Closed | Closed (held cursor removed if creating transaction aborts) |
| Explicit CLOSE | Closes immediately | Closes immediately |
| Session end | Closed | Closed |

### Key Constraints
- Non-WITH HOLD cursors exist only for the duration of the creating transaction; DECLARE without WITH HOLD outside a transaction block raises an error (the cursor would survive only to statement completion).
- A WITH HOLD cursor combined with FOR UPDATE / FOR SHARE is not allowed.
- Cursors visible via the `pg_cursors` system view.
- The portal name (server data structure underlying an open cursor) equals the cursor name; the extended query protocol lets a client fetch rows directly from an open portal by portal name.

---

## Parallel Query Interaction

See `testing/domains/parallel-query.md` for the full parallel-query factor model. Key cross-reference:

- **Extended protocol + non-zero fetch count disables parallelism**: When a client uses the extended query protocol to issue a FETCH with a non-zero row count (i.e., the portal is executed with a finite Execute count rather than run to completion), the planner does not produce a parallel plan. This affects cursor-driven workloads — a cursor that fetches in batches will run serially even when the underlying SELECT would otherwise be eligible for parallel execution.
- A cursor declared and drained via FETCH ALL (or run to completion in a single Execute) does not carry this restriction; the parallel eligibility of the underlying query applies normally.
- This is a regression-relevant equivalence point: sqlancer NoREC oracles comparing parallel vs serial execution must account for cursor fetch-count effects — results must remain equivalent, but the plan shape may differ.

---

## See Also

- DECLARE, CLOSE, FETCH, MOVE (this document)
- SELECT (cursor query, FOR UPDATE / FOR SHARE, WHERE CURRENT OF)
- UPDATE / DELETE (WHERE CURRENT OF cursor_name)
- pg_cursors system view
- `testing/domains/parallel-query.md` (extended-protocol fetch-count parallel interaction)

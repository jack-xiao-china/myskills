---
name: compound-statements
description: MySQL 8.4 Compound Statement Syntax - BEGIN...END, DECLARE, flow control, cursors, condition handling
type: reference
---

# MySQL 8.4 Compound Statement Syntax Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.6

## Table of Contents
- [15.6.1 BEGIN ... END Compound Statement](#15-6-1-begin--end-compound-statement)
- [15.6.2 Statement Labels](#15-6-2-statement-labels)
- [15.6.3 DECLARE Statement](#15-6-3-declare-statement)
- [15.6.4 Variables in Stored Programs](#15-6-4-variables-in-stored-programs)
- [15.6.5 Flow Control Statements](#15-6-5-flow-control-statements)
- [15.6.6 Cursors](#15-6-6-cursors)
- [15.6.7 Condition Handling](#15-6-7-condition-handling)
- [15.6.8 Restrictions on Condition Handling](#15-6-8-restrictions-on-condition-handling)

---

## 15.6.1 BEGIN ... END Compound Statement

```sql
[begin_label:] BEGIN
    [statement_list]
END [end_label]
```

Defines a compound statement usable within stored programs (stored procedures and functions, triggers, and events). A compound statement can contain multiple statements, each terminated by a semicolon (`;`) statement delimiter. The `statement_list` is optional, so the empty compound statement (`BEGIN END`) is legal. `BEGIN ... END` blocks can be nested.

**Parameters/Options:**
- `begin_label`: Optional label prefixing the block (see 15.6.2).
- `statement_list`: One or more SQL statements, each terminated by `;`.
- `end_label`: Optional closing label; if present, must match `begin_label`.

**Constraints:**
- Multiple statements require a client capable of sending statement strings containing the `;` delimiter. In the `mysql` command-line client, use the `delimiter` command (e.g. `delimiter //`) to permit `;` inside a program body.
- The optional `[NOT] ATOMIC` clause is **not supported**. No transactional savepoint is set at the start of the block, and `BEGIN` in this context has no effect on the current transaction.
- Within all stored programs, the parser treats `BEGIN [WORK]` as the start of a `BEGIN ... END` block. To begin a transaction in this context, use `START TRANSACTION` instead.

**Example:**
```sql
DELIMITER //
CREATE PROCEDURE block_demo()
BEGIN
    DECLARE v INT DEFAULT 1;
    SET v = v + 1;
    SELECT v;
END //
DELIMITER ;
```

---

## 15.6.2 Statement Labels

```sql
-- Labels are permitted for BEGIN ... END, LOOP, REPEAT, and WHILE.

[begin_label:] BEGIN
    [statement_list]
END [end_label]

[begin_label:] LOOP
    statement_list
END LOOP [end_label]

[begin_label:] REPEAT
    statement_list
    UNTIL search_condition
END REPEAT [end_label]

[begin_label:] WHILE search_condition DO
    statement_list
END WHILE [end_label]
```

Labels are permitted for `BEGIN ... END` blocks and for the `LOOP`, `REPEAT`, and `WHILE` statements. To refer to a label within the labeled construct, use an `ITERATE` or `LEAVE` statement.

**Constraints (label rules):**
- `begin_label` must be followed by a colon (`:`).
- `begin_label` can be given without `end_label`. If `end_label` is present, it must be the same as `begin_label`.
- `end_label` cannot be given without `begin_label`.
- Labels at the same nesting level must be distinct.
- Labels can be up to 16 characters long.
- The scope of a block label does **not** include the code for handlers declared within the block. Therefore, a handler statement cannot use `ITERATE` or `LEAVE` to refer to enclosing block labels (see 15.6.7.2).

**Example:**
```sql
CREATE PROCEDURE doiterate(p1 INT)
BEGIN
    label1: LOOP
        SET p1 = p1 + 1;
        IF p1 < 10 THEN ITERATE label1; END IF;
        LEAVE label1;
    END LOOP label1;
END;
```

---

## 15.6.3 DECLARE Statement

The `DECLARE` statement is used to define various items local to a stored program:
- **Local variables** — see 15.6.4.
- **Conditions and handlers** — see 15.6.7.
- **Cursors** — see 15.6.6.

**Constraints:**
- `DECLARE` is permitted only inside a `BEGIN ... END` compound statement and must be at its start, before any other statements.
- Declarations must follow a certain order:
  1. Variable and condition declarations (any order among themselves, but before cursors/handlers).
  2. Cursor declarations must appear before handler declarations.
  3. Handler declarations must appear after variable or condition declarations.
- In summary, the required order is: **variables/conditions → cursors → handlers**.

---

## 15.6.4 Variables in Stored Programs

System variables and user-defined variables can be used in stored programs, just as they can be used outside stored-program context. In addition, stored programs can use `DECLARE` to define local variables, and stored routines (procedures and functions) can be declared to take parameters that communicate values between the routine and its caller.

**Ways to set variables:**
- Declare local variables with `DECLARE` (see 15.6.4.1).
- Set variables directly with `SET`.
- Retrieve query results into local variables using `SELECT ... INTO var_list` or by opening a cursor and using `FETCH ... INTO var_list`.

**Constraints:**
- It is not permitted to assign the value `DEFAULT` to stored procedure or function parameters or stored program local variables (for example with `SET var_name = DEFAULT`). In MySQL 8.4, this results in a syntax error.

### 15.6.4.1 Local Variable DECLARE Statement

```sql
DECLARE var_name [, var_name] ... type [DEFAULT value]
```

Declares local variables within stored programs.

**Parameters/Options:**
- `var_name`: One or more variable names (names are not case-sensitive; same identifier rules as other schema objects).
- `type`: A MySQL data type.
- `DEFAULT value`: Optional default value; `value` can be an expression and need not be a constant. If the `DEFAULT` clause is missing, the initial value is `NULL`.

**Constraints:**
- Local variables are treated like stored routine parameters with respect to data type and overflow checking.
- Variable declarations must appear before cursor or handler declarations.
- The scope of a local variable is the `BEGIN ... END` block within which it is declared. The variable can be referred to in blocks nested within the declaring block, except those blocks that declare a variable with the same name.
- References to local variables are **not** permitted in prepared statements created within a stored program (prepared statement scope is the current session, not the stored program). This also applies to stored procedure and function parameters. For example, `SELECT ... INTO local_var` cannot be used as a prepared statement.

### 15.6.4.2 Local Variable Scope and Resolution

```sql
-- A local variable should not share a name with a table column.
-- If a column and a declared local variable share a name, MySQL interprets
-- the reference as the variable name, not the column.
CREATE PROCEDURE sp1 (x VARCHAR(5))
BEGIN
    DECLARE xname VARCHAR(5) DEFAULT 'bob';
    DECLARE newname VARCHAR(5);
    DECLARE xid INT;
    SELECT xname, id INTO newname, xid
    FROM table1 WHERE xname = xname;  -- xname resolves to the variable
    SELECT newname;
END;
```

**Constraints:**
- Because local variables are in scope only during stored program execution, references to them are not permitted in prepared statements created within a stored program. This restriction also applies to stored procedure and function parameters.
- A local variable should not have the same name as a table column. If a statement (such as `SELECT ... INTO`) references both a column and a local variable with the same name, MySQL interprets the reference as the variable name. The same applies to a cursor's `SELECT` referencing a name shared with a variable.

---

## 15.6.5 Flow Control Statements

MySQL supports the `IF`, `CASE`, `ITERATE`, `LEAVE`, `LOOP`, `WHILE`, and `REPEAT` constructs for flow control within stored programs. It also supports `RETURN` within stored functions. Many of these constructs contain other statements and may be nested.

**Constraints:**
- MySQL does **not** support `FOR` loops.

### 15.6.5.1 CASE Statement

```sql
-- Simple CASE
CASE case_value
    WHEN when_value THEN statement_list
    [WHEN when_value THEN statement_list] ...
    [ELSE statement_list]
END CASE

-- Searched CASE
CASE
    WHEN search_condition THEN statement_list
    [WHEN search_condition THEN statement_list] ...
    [ELSE statement_list]
END CASE
```

**Parameters/Options:**
- `case_value` / `when_value`: Expressions. For the simple form, `case_value` is compared to each `when_value` until equal; the matching `THEN` clause executes.
- `search_condition`: Boolean expression. For the searched form, each `search_condition` is evaluated until one is true; the matching `THEN` clause executes.
- `ELSE statement_list`: Executes when no `WHEN` matches. If absent and no match is found, a *Case not found for CASE statement* error results.

**Constraints:**
- The `CASE` statement differs from the `CASE` operator: it cannot have an `ELSE NULL` clause and is terminated with `END CASE` (not `END`).
- Simple `CASE` cannot test for equality with `NULL` because `NULL = NULL` is false.
- Each `statement_list` consists of one or more SQL statements; an empty `statement_list` is not permitted. To handle "no match" with an empty body, use `ELSE BEGIN END`.

**Example:**
```sql
DELIMITER |
CREATE PROCEDURE p()
BEGIN
    DECLARE v INT DEFAULT 1;
    CASE v
        WHEN 2 THEN SELECT v;
        WHEN 3 THEN SELECT 0;
        ELSE
            BEGIN
            END;
    END CASE;
END;
|
```

### 15.6.5.2 IF Statement

```sql
IF search_condition THEN statement_list
    [ELSEIF search_condition THEN statement_list] ...
    [ELSE statement_list]
END IF
```

**Parameters/Options:**
- `search_condition`: Boolean expression. If true, the corresponding `THEN` (or `ELSEIF`) clause's `statement_list` executes.
- `ELSE statement_list`: Executes when no `search_condition` matches.

**Constraints:**
- The `IF` statement differs from the `IF()` function: it can have `THEN`, `ELSE`, and `ELSEIF` clauses and is terminated with `END IF`.
- Each `statement_list` consists of one or more SQL statements; an empty `statement_list` is not permitted.
- An `IF ... END IF` block must be terminated with a semicolon. Each `IF` must be terminated by its own `END IF` followed by a semicolon. `IF ... END IF` blocks may be nested within other flow-control constructs, including other `IF` statements.

**Example:**
```sql
DELIMITER //
CREATE FUNCTION SimpleCompare(n INT, m INT)
RETURNS VARCHAR(20)
BEGIN
    DECLARE s VARCHAR(20);
    IF n > m THEN SET s = '>';
    ELSEIF n = m THEN SET s = '=';
    ELSE SET s = '<';
    END IF;
    SET s = CONCAT(n, ' ', s, ' ', m);
    RETURN s;
END //
DELIMITER ;
```

### 15.6.5.3 ITERATE Statement

```sql
ITERATE label
```

Appears only within `LOOP`, `REPEAT`, and `WHILE` statements. `ITERATE` means "start the loop again."

**Constraints:**
- Can appear only within `LOOP`, `REPEAT`, and `WHILE` constructs.
- Cannot be used inside a handler body to refer to a label of an enclosing block (handler label scope does not include enclosing block labels).

### 15.6.5.4 LEAVE Statement

```sql
LEAVE label
```

Exits the flow control construct that has the given label. If the label is for the outermost stored program block, `LEAVE` exits the program.

**Constraints:**
- Can be used within `BEGIN ... END` or loop constructs (`LOOP`, `REPEAT`, `WHILE`).
- Cannot be used inside a handler body to refer to a label of an enclosing block.

### 15.6.5.5 LOOP Statement

```sql
[begin_label:] LOOP
    statement_list
END LOOP [end_label]
```

Implements a simple loop construct enabling repeated execution of the `statement_list`, which consists of one or more statements each terminated by `;`. The loop is repeated until terminated, usually with a `LEAVE` statement. Within a stored function, `RETURN` can also be used (which exits the function entirely).

**Constraints:**
- Neglecting to include a loop-termination statement results in an infinite loop.
- A `LOOP` statement can be labeled (see 15.6.2 for label rules).

**Example:**
```sql
CREATE PROCEDURE doiterate(p1 INT)
BEGIN
    label1: LOOP
        SET p1 = p1 + 1;
        IF p1 < 10 THEN
            ITERATE label1;
        END IF;
        LEAVE label1;
    END LOOP label1;
    SET @x = p1;
END;
```

### 15.6.5.6 REPEAT Statement

```sql
[begin_label:] REPEAT
    statement_list
    UNTIL search_condition
END REPEAT [end_label]
```

The `statement_list` is repeated until `search_condition` is true. Thus, a `REPEAT` always enters the loop at least once. `statement_list` consists of one or more statements each terminated by `;`.

**Constraints:**
- A `REPEAT` statement can be labeled (see 15.6.2 for label rules).
- Always executes the body at least once (post-test loop).

**Example:**
```sql
DELIMITER //
CREATE PROCEDURE dorepeat(p1 INT)
BEGIN
    SET @x = 0;
    REPEAT
        SET @x = @x + 1;
    UNTIL @x > p1 END REPEAT;
END
//
DELIMITER ;
```

### 15.6.5.7 RETURN Statement

```sql
RETURN expr
```

Terminates execution of a stored function and returns the value `expr` to the function caller.

**Constraints:**
- There must be at least one `RETURN` statement in a stored function; there may be more than one if the function has multiple exit points.
- This statement is **not** used in stored procedures, triggers, or events. Use `LEAVE` to exit a stored program of those types.

### 15.6.5.8 WHILE Statement

```sql
[begin_label:] WHILE search_condition DO
    statement_list
END WHILE [end_label]
```

The `statement_list` is repeated as long as `search_condition` is true. `statement_list` consists of one or more SQL statements each terminated by `;`.

**Constraints:**
- A `WHILE` statement can be labeled (see 15.6.2 for label rules).
- Pre-test loop: the condition is evaluated before each iteration; the body may execute zero times.

**Example:**
```sql
CREATE PROCEDURE dowhile()
BEGIN
    DECLARE v1 INT DEFAULT 5;
    WHILE v1 > 0 DO
        SET v1 = v1 - 1;
    END WHILE;
END;
```

---

## 15.6.6 Cursors

MySQL supports cursors inside stored programs. The syntax is as in embedded SQL.

**Cursor properties:**
- **Asensitive**: The server may or may not make a copy of its result table.
- **Read only**: Not updatable.
- **Nonscrollable**: Can be traversed only in one direction and cannot skip rows.

**Constraints:**
- Cursor declarations must appear before handler declarations and after variable and condition declarations (order: variables/conditions → cursors → handlers).

**Example:**
```sql
CREATE PROCEDURE curdemo()
BEGIN
    DECLARE done INT DEFAULT FALSE;
    DECLARE a CHAR(16);
    DECLARE b, c INT;
    DECLARE cur1 CURSOR FOR SELECT id, data FROM test.t1;
    DECLARE cur2 CURSOR FOR SELECT i FROM test.t2;
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;

    OPEN cur1;
    OPEN cur2;
    read_loop: LOOP
        FETCH cur1 INTO a, b;
        FETCH cur2 INTO c;
        IF done THEN
            LEAVE read_loop;
        END IF;
        IF b < c THEN
            INSERT INTO test.t3 VALUES (a, b);
        ELSE
            INSERT INTO test.t3 VALUES (a, c);
        END IF;
    END LOOP;
    CLOSE cur1;
    CLOSE cur2;
END;
```

### 15.6.6.1 Cursor CLOSE Statement

```sql
CLOSE cursor_name
```

Closes a previously opened cursor.

**Constraints:**
- An error occurs if the cursor is not open.
- If not closed explicitly, a cursor is closed at the end of the `BEGIN ... END` block in which it was declared.

### 15.6.6.2 Cursor DECLARE Statement

```sql
DECLARE cursor_name CURSOR FOR select_statement
```

Declares a cursor and associates it with a `SELECT` statement that retrieves the rows to be traversed by the cursor. To fetch rows later, use a `FETCH` statement.

**Parameters/Options:**
- `cursor_name`: Cursor identifier; each cursor declared in a given block must have a unique name.
- `select_statement`: A `SELECT` statement. The number of columns retrieved must match the number of output variables specified in the `FETCH` statement.

**Constraints:**
- The `SELECT` statement cannot have an `INTO` clause.
- Cursor declarations must appear before handler declarations and after variable and condition declarations.
- A stored program may contain multiple cursor declarations, but each cursor declared in a given block must have a unique name.

### 15.6.6.3 Cursor FETCH Statement

```sql
FETCH [[NEXT] FROM] cursor_name INTO var_name [, var_name] ...
```

Fetches the next row for the `SELECT` statement associated with the specified cursor (which must be open) and advances the cursor pointer. If a row exists, the fetched columns are stored in the named variables.

**Parameters/Options:**
- `NEXT FROM`: Optional keyword; `NEXT` is the only fetch direction (cursors are nonscrollable).
- `var_name`: Output variables; the count must match the number of columns retrieved by the cursor's `SELECT`.

**Constraints:**
- The cursor must be open.
- If no more rows are available, a *No Data* condition occurs with SQLSTATE value `'02000'`. To detect this, set up a handler for it (or for a `NOT FOUND` condition).
- Another operation, such as a `SELECT` or another `FETCH`, may also cause the handler to execute by raising the same condition. To distinguish which operation raised the condition, place the operation within its own `BEGIN ... END` block so that it can be associated with its own handler.

### 15.6.6.4 Cursor OPEN Statement

```sql
OPEN cursor_name
```

Opens a previously declared cursor.

### 15.6.6.5 Restrictions on Server-Side Cursors

Server-side cursors are implemented in the C API using `mysql_stmt_attr_set()`. The same implementation is used for cursors in stored routines. A server-side cursor enables a result set to be generated on the server side, but not transferred to the client except for those rows the client requests.

**Constraints:**
- A server-side cursor is materialized into an internal temporary table. Initially this is a `MEMORY` table, but it is converted to a `MyISAM` table when its size exceeds the minimum of the `max_heap_table_size` and `tmp_table_size` system variables. The same restrictions apply as for other internal temporary tables.
- For a large result set, retrieving rows through a cursor might be slow.
- Cursors are read only; you cannot use a cursor to update rows.
- `UPDATE WHERE CURRENT OF` and `DELETE WHERE CURRENT OF` are **not** implemented (updatable cursors are not supported).
- Cursors are nonholdable (not held open after a commit).
- Cursors are asensitive.
- Cursors are nonscrollable.
- Cursors are not named. The statement handler acts as the cursor ID.
- You can have open only a single cursor per prepared statement. If you need several cursors, you must prepare several statements.
- You cannot use a cursor for a statement that generates a result set if the statement is not supported in prepared mode (e.g. `CHECK TABLE`, `HANDLER READ`, `SHOW BINLOG EVENTS`).

---

## 15.6.7 Condition Handling

Conditions may arise during stored program execution that require special handling, such as exiting the current program block or continuing execution. Handlers can be defined for general conditions such as warnings or exceptions, or for specific conditions such as a particular error code. Specific conditions can be assigned names and referred to that way in handlers.

- To name a condition, use `DECLARE ... CONDITION`.
- To declare a handler, use `DECLARE ... HANDLER`.
- To raise a condition, use `SIGNAL`.
- To modify condition information within a handler, use `RESIGNAL`.
- To retrieve information from the diagnostics area, use `GET DIAGNOSTICS`.

### 15.6.7.1 DECLARE ... CONDITION Statement

```sql
DECLARE condition_name CONDITION FOR condition_value

condition_value: {
    mysql_error_code
  | SQLSTATE [VALUE] sqlstate_value
}
```

Declares a named error condition, associating a name with a condition that needs specific handling. The name can be referred to in a subsequent `DECLARE ... HANDLER` statement.

**Parameters/Options:**
- `condition_name`: The name to assign.
- `mysql_error_code`: An integer literal indicating a MySQL error code. Do not use MySQL error code 0 (that indicates success).
- `SQLSTATE [VALUE] sqlstate_value`: A 5-character string literal indicating an SQLSTATE value. Do not use SQLSTATE values that begin with `'00'` (those indicate success).

**Constraints:**
- Condition declarations must appear before cursor or handler declarations.
- Condition names referred to in `SIGNAL` or `RESIGNAL` statements must be associated with SQLSTATE values, **not** MySQL error codes.

**Example:**
```sql
DECLARE no_such_table CONDITION FOR 1051;
DECLARE CONTINUE HANDLER FOR no_such_table
BEGIN
    -- body of handler
END;

-- Same condition based on SQLSTATE value:
DECLARE no_such_table CONDITION FOR SQLSTATE '42S02';
DECLARE CONTINUE HANDLER FOR no_such_table
BEGIN
    -- body of handler
END;
```

### 15.6.7.2 DECLARE ... HANDLER Statement

```sql
DECLARE handler_action HANDLER
    FOR condition_value [, condition_value] ...
    statement

handler_action: {
    CONTINUE
  | EXIT
  | UNDO
}

condition_value: {
    mysql_error_code
  | SQLSTATE [VALUE] sqlstate_value
  | condition_name
  | SQLWARNING
  | NOT FOUND
  | SQLEXCEPTION
}
```

Specifies a handler that deals with one or more conditions. If one of these conditions occurs, the specified `statement` executes. `statement` can be a simple statement (such as `SET var_name = value`) or a compound statement written using `BEGIN` and `END`.

**Handler actions:**
- `CONTINUE`: Execution of the current program continues.
- `EXIT`: Execution terminates for the `BEGIN ... END` compound statement in which the handler is declared. This is true even if the condition occurs in an inner block.
- `UNDO`: **Not supported.**

**Condition values:**
- `mysql_error_code`: An integer literal indicating a MySQL error code (e.g. `1051` for "unknown table"). Do not use error code 0.
- `SQLSTATE [VALUE] sqlstate_value`: A 5-character string literal indicating an SQLSTATE value (e.g. `'42S02'`). Do not use SQLSTATE values beginning with `'00'`.
- `condition_name`: A condition name previously specified with `DECLARE ... CONDITION`.
- `SQLWARNING`: Shorthand for the class of SQLSTATE values that begin with `'01'`.
- `NOT FOUND`: Shorthand for the class of SQLSTATE values that begin with `'02'`. Relevant within the context of cursors (a *No Data* condition with SQLSTATE `'02000'` occurs when no more rows are available) and for `SELECT ... INTO var_list` statements that retrieve no rows.
- `SQLEXCEPTION`: Shorthand for the class of SQLSTATE values that do not begin with `'00'`, `'01'`, or `'02'`.

**Constraints:**
- Handler declarations must appear after variable or condition declarations.
- The scope of a block label does **not** include the code for handlers declared within the block. Therefore, the statement associated with a handler cannot use `ITERATE` or `LEAVE` to refer to labels for blocks that enclose the handler declaration. Referencing such a label results in `ERROR 1308 (42000): LEAVE/ITERATE with no matching label`.

**Default action when no handler is declared:**
- `SQLEXCEPTION` conditions: the stored program terminates at the statement that raised the condition, as if there were an `EXIT` handler. If called by another stored program, the calling program handles the condition using its own handlers.
- `SQLWARNING` conditions: the program continues executing, as if there were a `CONTINUE` handler.
- `NOT FOUND` conditions: if raised normally, the action is `CONTINUE`; if raised by `SIGNAL` or `RESIGNAL`, the action is `EXIT`.

**Strategies to avoid referencing outer labels in handlers:**
- To leave the block, use an `EXIT` handler (with an empty `BEGIN ... END` body if no cleanup is needed).
- To continue execution, set a status variable in a `CONTINUE` handler and check it in the enclosing block.

**Examples:**
```sql
-- Ignore a condition:
DECLARE CONTINUE HANDLER FOR SQLWARNING BEGIN END;

-- Handle duplicate-key error (SQLSTATE '23000'):
DECLARE CONTINUE HANDLER FOR SQLSTATE '23000' SET @x2 = 1;

-- Using a status variable to continue safely:
CREATE PROCEDURE p ()
BEGIN
    DECLARE i INT DEFAULT 3;
    DECLARE done INT DEFAULT FALSE;
    retry:
    REPEAT
        BEGIN
            DECLARE CONTINUE HANDLER FOR SQLWARNING
            BEGIN
                SET done = TRUE;
            END;
            IF done OR i < 0 THEN
                LEAVE retry;
            END IF;
            SET i = i - 1;
        END;
    UNTIL FALSE END REPEAT;
END;
```

### 15.6.7.3 GET DIAGNOSTICS Statement

```sql
GET [CURRENT | STACKED] DIAGNOSTICS {
    statement_information_item
      [, statement_information_item] ...
  | CONDITION condition_number
    condition_information_item
      [, condition_information_item] ...
}

statement_information_item:
    target = statement_information_item_name

condition_information_item:
    target = condition_information_item_name

statement_information_item_name: {
    NUMBER
  | ROW_COUNT
}

condition_information_item_name: {
    CLASS_ORIGIN
  | SUBCLASS_ORIGIN
  | RETURNED_SQLSTATE
  | MESSAGE_TEXT
  | MYSQL_ERRNO
  | CONSTRAINT_CATALOG
  | CONSTRAINT_SCHEMA
  | CONSTRAINT_NAME
  | CATALOG_NAME
  | SCHEMA_NAME
  | TABLE_NAME
  | COLUMN_NAME
  | CURSOR_NAME
}
```

Enables applications to inspect diagnostic information produced by SQL statements. No special privileges are required.

**Parameters/Options:**
- `CURRENT`: Retrieve information from the current diagnostics area (default if neither keyword is given).
- `STACKED`: Retrieve information from the second diagnostics area, available only if the current context is a condition handler. `GET STACKED DIAGNOSTICS` outside handler context results in a *GET STACKED DIAGNOSTICS when handler not active* error.
- `statement_information_item_name`: `NUMBER` (number of condition areas that have information) or `ROW_COUNT` (rows affected by the statement; same as `ROW_COUNT()` function).
- `condition_information_item_name`: One of the condition items listed above (e.g. `RETURNED_SQLSTATE`, `MESSAGE_TEXT`, `MYSQL_ERRNO`).
- `target`: A stored procedure/function parameter, a local variable declared with `DECLARE`, or a user-defined variable.
- `condition_number`: A parameter, local variable, user-defined variable, system variable, or literal (a character literal may include a `_charset` introducer). A warning occurs if the condition number is not in the range 1 to the number of populated condition areas.

**Constraints:**
- `GET DIAGNOSTICS` can obtain either statement or condition information, but not both in the same statement.
- `GET [CURRENT] DIAGNOSTICS` is a MySQL extension permitted outside handler context to check the execution of any SQL statement. `GET STACKED DIAGNOSTICS` is permitted only within a condition handler.
- When a condition occurs, MySQL does not populate all condition items recognized by `GET DIAGNOSTICS` (e.g. `SCHEMA_NAME` and `TABLE_NAME` may be empty).
- In standard SQL, the first condition relates to the SQLSTATE value returned for the previous SQL statement. In MySQL, this is **not guaranteed**. To get the main error, do not use `CONDITION 1` directly; instead retrieve the condition count first, then use it as the condition number.

**Example (retrieving condition count then the main error):**
```sql
GET DIAGNOSTICS @cno = NUMBER;
GET DIAGNOSTICS CONDITION @cno @errno = MYSQL_ERRNO;
```

**Example (in a handler):**
```sql
CREATE PROCEDURE do_insert(value INT)
BEGIN
    DECLARE code CHAR(5) DEFAULT '00000';
    DECLARE msg TEXT;
    DECLARE nrows INT;
    DECLARE result TEXT;
    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION
    BEGIN
        GET DIAGNOSTICS CONDITION 1
            code = RETURNED_SQLSTATE, msg = MESSAGE_TEXT;
    END;
    INSERT INTO t1 (int_col) VALUES(value);
    IF code = '00000' THEN
        GET DIAGNOSTICS nrows = ROW_COUNT;
        SET result = CONCAT('insert succeeded, row count = ', nrows);
    ELSE
        SET result = CONCAT('insert failed, error = ', code, ', message = ', msg);
    END IF;
    -- ...
END;
```

### 15.6.7.4 RESIGNAL Statement

```sql
RESIGNAL [condition_value]
    [SET signal_information_item
         [, signal_information_item] ...]

condition_value: {
    SQLSTATE [VALUE] sqlstate_value
  | condition_name
}

signal_information_item:
    condition_information_item_name = simple_value_specification

condition_information_item_name: {
    CLASS_ORIGIN
  | SUBCLASS_ORIGIN
  | MESSAGE_TEXT
  | MYSQL_ERRNO
  | CONSTRAINT_CATALOG
  | CONSTRAINT_SCHEMA
  | CONSTRAINT_NAME
  | CATALOG_NAME
  | SCHEMA_NAME
  | TABLE_NAME
  | COLUMN_NAME
  | CURSOR_NAME
}
```

Passes on the error condition information that is available during execution of a condition handler within a compound statement inside a stored procedure or function, trigger, or event. `RESIGNAL` may change some or all information before passing it on. `RESIGNAL` is related to `SIGNAL`, but instead of originating a condition, it relays existing condition information, possibly after modifying it.

**Forms:**
- `RESIGNAL;` — pass on the error with no change (restores the last diagnostics area and makes it the current diagnostics area; "pops" the diagnostics area stack).
- `RESIGNAL SET signal_information_item [, ...];` — pass on the error with changes to the specified items.
- `RESIGNAL condition_value [SET ...];` — push a condition into the current diagnostics area (restores the last diagnostics area and makes it the current one), optionally modifying items via `SET`. Using a condition value **adds** a new condition area rather than replacing the existing one.

**Parameters/Options:**
- `condition_value`: An SQLSTATE value (5-character string literal) or a `condition_name` previously defined with `DECLARE ... CONDITION` (must be associated with an SQLSTATE value, not a MySQL error code).
- `signal_information_item`: `condition_information_item_name = simple_value_specification`. `simple_value_specification` can be a stored procedure/function parameter, a local variable declared with `DECLARE`, a user-defined variable, a system variable, or a literal (a character literal may include a `_charset` introducer).

**Constraints:**
- No privileges are required to execute `RESIGNAL`.
- All forms of `RESIGNAL` require that the current context be a condition handler. Otherwise, `RESIGNAL` is illegal and a *RESIGNAL when handler not active* error occurs.
- `RESIGNAL` within a stored function invoked from a handler is **not** handler context (the function has its own context), so it results in the *handler not active* error.
- Condition names referred to in `RESIGNAL` must be associated with SQLSTATE values, not MySQL error codes.
- The maximum number of condition areas in a diagnostics area is determined by the `max_error_count` system variable.

**Example:**
```sql
CREATE PROCEDURE p ()
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        SET @error_count = @error_count + 1;
        IF @a = 0 THEN RESIGNAL SET MYSQL_ERRNO = 5; END IF;
    END;
    DROP TABLE xx;
END;
```

### 15.6.7.5 SIGNAL Statement

```sql
SIGNAL condition_value
    [SET signal_information_item
         [, signal_information_item] ...]

condition_value: {
    SQLSTATE [VALUE] sqlstate_value
  | condition_name
}

signal_information_item:
    condition_information_item_name = simple_value_specification

condition_information_item_name: {
    CLASS_ORIGIN
  | SUBCLASS_ORIGIN
  | MESSAGE_TEXT
  | MYSQL_ERRNO
  | CONSTRAINT_CATALOG
  | CONSTRAINT_SCHEMA
  | CONSTRAINT_NAME
  | CATALOG_NAME
  | SCHEMA_NAME
  | TABLE_NAME
  | COLUMN_NAME
  | CURSOR_NAME
}
```

`SIGNAL` is the way to "return" an error. It provides error information to a handler, to an outer portion of the application, or to the client, with control over the error's characteristics (error number, SQLSTATE value, message).

**Parameters/Options:**
- `condition_value`: An SQLSTATE value (5-character string literal) or a `condition_name` previously defined with `DECLARE ... CONDITION`.
- `signal_information_item`: `condition_information_item_name = simple_value_specification`. `simple_value_specification` can be a stored procedure/function parameter, a local variable declared with `DECLARE`, a user-defined variable, a system variable, or a literal (a character literal may include a `_charset` introducer).
- Each `condition_information_item_name` may be specified only once in the `SET` clause; otherwise a *Duplicate condition information item* error occurs.

**Signal condition information items (data types):**

| Item Name | Definition |
|-----------|------------|
| `CLASS_ORIGIN` | VARCHAR(64) |
| `SUBCLASS_ORIGIN` | VARCHAR(64) |
| `CONSTRAINT_CATALOG` | VARCHAR(64) |
| `CONSTRAINT_SCHEMA` | VARCHAR(64) |
| `CONSTRAINT_NAME` | VARCHAR(64) |
| `CATALOG_NAME` | VARCHAR(64) |
| `SCHEMA_NAME` | VARCHAR(64) |
| `TABLE_NAME` | VARCHAR(64) |
| `COLUMN_NAME` | VARCHAR(64) |
| `CURSOR_NAME` | VARCHAR(64) |
| `MESSAGE_TEXT` | VARCHAR(128) |
| `MYSQL_ERRNO` | SMALLINT UNSIGNED (MySQL extension) |

The character set for character items is UTF-8. All items are standard SQL except `MYSQL_ERRNO`, which is a MySQL extension.

**Constraints:**
- No privileges are required to execute `SIGNAL`.
- The SQLSTATE value for a `SIGNAL` statement should **not** start with `'00'` (such values indicate success). If invalid, a *Bad SQLSTATE* error occurs. This applies whether the SQLSTATE is specified directly or via a named condition.
- To signal a generic SQLSTATE value, use `'45000'` ("unhandled user-defined exception").
- It is illegal to assign `NULL` to a condition information item in a `SIGNAL` statement.
- If `SIGNAL` uses a named condition, the condition must be declared in some scope that applies to the `SIGNAL` statement and must be defined using an SQLSTATE value, not a MySQL error number. Otherwise a *SIGNAL/RESIGNAL can only use a CONDITION defined with SQLSTATE* error occurs. If the named condition does not exist in scope, an *Undefined CONDITION* error occurs.
- If a condition with a given name is declared multiple times in different scopes, the declaration with the most local scope applies.
- `SIGNAL` is typically used within stored programs, but it is a MySQL extension that it is permitted outside handler context (e.g. directly in the `mysql` client, in triggers, in events).

**Default condition information item values by SQLSTATE class:**
- Class `'00'` (success): Illegal — not valid for `SIGNAL`.
- Class `'01'` (warning): `MESSAGE_TEXT = 'Unhandled user-defined warning condition'`; `MYSQL_ERRNO = ER_SIGNAL_WARN`.
- Class `'02'` (not found): `MESSAGE_TEXT = 'Unhandled user-defined not found condition'`; `MYSQL_ERRNO = ER_SIGNAL_NOT_FOUND`.
- Class > `'02'` (exception): `MESSAGE_TEXT = 'Unhandled user-defined exception condition'`; `MYSQL_ERRNO = ER_SIGNAL_EXCEPTION`.

For legal classes, the other condition information items are set to the empty string (`CLASS_ORIGIN = SUBCLASS_ORIGIN = ''`, `CONSTRAINT_CATALOG = CONSTRAINT_SCHEMA = CONSTRAINT_NAME = ''`, `CATALOG_NAME = SCHEMA_NAME = TABLE_NAME = COLUMN_NAME = ''`, `CURSOR_NAME = ''`).

**Effect of signals on handlers, cursors, and statements:**
- MySQL ignores the value of the `sql_mode` system variable; strict SQL mode does not matter.
- MySQL also ignores `IGNORE`: a signal is never ignored.
- Class `'01'` (warning): `warning_count` goes up; `SHOW WARNINGS` shows the signal; `SQLWARNING` handlers catch it. Warnings cannot be returned from stored functions because the `RETURN` statement clears the diagnostic area.
- Class `'02'` (not found): `NOT FOUND` handlers catch the signal; no effect on cursors; if unhandled in a stored function, statements end.
- Class > `'02'` (exception): `SQLEXCEPTION` handlers catch the signal; if unhandled in a stored function, statements end.
- Class `'40'`: treated as an ordinary exception.

**Example:**
```sql
CREATE PROCEDURE p (pval INT)
BEGIN
    DECLARE specialty CONDITION FOR SQLSTATE '45000';
    IF pval = 0 THEN
        SIGNAL SQLSTATE '01000';
    ELSEIF pval = 1 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'An error occurred';
    ELSEIF pval = 2 THEN
        SIGNAL specialty
            SET MESSAGE_TEXT = 'An error occurred';
    ELSE
        SIGNAL SQLSTATE '01000'
            SET MESSAGE_TEXT = 'A warning occurred', MYSQL_ERRNO = 1000;
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'An error occurred', MYSQL_ERRNO = 1001;
    END IF;
END;
```

### 15.6.7.6 Scope Rules for Handlers

The applicability of each handler depends on its location within the program definition and on the condition(s) it handles.

**Scope rules:**
- A handler declared in a `BEGIN ... END` block is in scope only for the SQL statements following the handler declarations in that block. If the handler itself raises a condition, it cannot handle that condition, nor can any other handlers declared in the same block.
- A handler is in scope only for the block in which it is declared; it cannot be activated for conditions occurring outside that block.

**Handler selection (when a condition occurs):**
The server searches for applicable handlers in the current scope (current `BEGIN ... END` block). If none are found, the search continues outward with the handlers in each successive containing scope. When one or more applicable handlers are found at a given scope, the server chooses based on condition precedence:
- A MySQL error code handler takes precedence over an SQLSTATE value handler.
- An SQLSTATE value handler takes precedence over general `SQLWARNING`, `SQLEXCEPTION`, or `NOT FOUND` handlers.
- An `SQLEXCEPTION` handler takes precedence over an `SQLWARNING` handler.
- Several applicable handlers with the same precedence may exist; in this case the choice is nondeterministic.
- If multiple applicable handlers occur in different scopes, handlers with the most local scope take precedence over handlers in outer scopes, even over those for more specific conditions.

**Default action when no handler matches** (same as in 15.6.7.2):
- `SQLEXCEPTION`: program terminates at the raising statement (as `EXIT`); caller handles via its own handlers.
- `SQLWARNING`: program continues (as `CONTINUE`).
- `NOT FOUND`: `CONTINUE` if raised normally; `EXIT` if raised by `SIGNAL` or `RESIGNAL`.

### 15.6.7.7 The MySQL Diagnostics Area

SQL statements produce diagnostic information that populates the diagnostics area. Standard SQL has a diagnostics area stack, with a diagnostics area for each nested execution context, and supports `GET STACKED DIAGNOSTICS` during condition handler execution.

**Diagnostics area structure:**
- **Statement information**: `NUMBER` (count of condition areas with information), `ROW_COUNT` (rows affected; same as `ROW_COUNT()` function).
- **Condition information**: A condition area for each condition, numbered from 1 to `NUMBER`. If `NUMBER` is 0, there are no condition areas.

**Condition information items** (per condition area; all standard SQL except `MYSQL_ERRNO`):
- `CLASS_ORIGIN`: `'ISO 9075'` if the RETURNED_SQLSTATE class is defined in ISO 9075-2, otherwise `'MySQL'`.
- `SUBCLASS_ORIGIN`: `'ISO 9075'` if `CLASS_ORIGIN` is `'ISO 9075'` or RETURNED_SQLSTATE ends with `'000'`, otherwise `'MySQL'`.
- `RETURNED_SQLSTATE`: The SQLSTATE value for the condition.
- `MESSAGE_TEXT`: The error message.
- `MYSQL_ERRNO`: The MySQL error code (integer).
- `CONSTRAINT_CATALOG`, `CONSTRAINT_SCHEMA`, `CONSTRAINT_NAME`: Always empty.
- `CATALOG_NAME`, `SCHEMA_NAME`, `TABLE_NAME`, `COLUMN_NAME`: Always empty.
- `CURSOR_NAME`: Always empty.

**Constraints:**
- Numeric items are integers; the character set for character items is UTF-8. No item can be `NULL`. If not set by a statement, the value is 0 or the empty string depending on the item data type.
- For nonsignal conditions, MySQL populates only those condition items not described as always empty.
- If a `SIGNAL` (or `RESIGNAL`) populates the diagnostics area, its `SET` clause can assign to any condition information item except `RETURNED_SQLSTATE` any value legal for the item data type. `RETURNED_SQLSTATE` is set from the `SIGNAL` statement's SQLSTATE argument, not directly in the `SET` clause.
- `SIGNAL` sets `NUMBER` to 1 and `ROW_COUNT` to −1 for errors and 0 otherwise.
- The maximum number of condition areas in a diagnostics area is determined by the `max_error_count` system variable.

**Diagnostics area stack behavior during handler execution:**
- When a handler takes control, it pushes a diagnostics area onto the top of the stack, so there are two diagnostics areas during handler execution: the first (current) diagnostics area, which starts as a copy of the last diagnostics area but is overwritten by the first statement in the handler that changes the current diagnostics area; and the last (stacked) diagnostics area, which has the condition areas set up before the handler took control.
- Usually a procedure statement clears the first diagnostics area. `BEGIN` is an exception: it does not clear and does nothing. `SET` clears, performs the operation, and produces a "success" result.
- `RESIGNAL` alone pops the diagnostics area stack (restoring the last diagnostics area as current). `RESIGNAL` with a condition value pushes a new condition area.

### 15.6.7.8 Condition Handling and OUT or INOUT Parameters

(See MySQL 8.4 Reference Manual for full discussion.) Condition handling interacts with `OUT` and `INOUT` parameters of stored procedures: values assigned to such parameters within a handler are visible to the caller according to the handler's action (`CONTINUE` vs `EXIT`) and the point at which the condition was raised.

---

## 15.6.8 Restrictions on Condition Handling

**Constraints:**
- `SIGNAL`, `RESIGNAL`, and `GET DIAGNOSTICS` are **not** permissible as prepared statements. For example, this is invalid:
  ```sql
  PREPARE stmt1 FROM 'SIGNAL SQLSTATE "02000"';
  ```
- SQLSTATE values in class `'04'` are not treated specially. They are handled the same as other exceptions.
- In standard SQL, the first condition relates to the SQLSTATE value returned for the previous SQL statement. In MySQL, this is not guaranteed. To get the main error, retrieve the condition count first, then use it as the condition number:
  ```sql
  GET DIAGNOSTICS @cno = NUMBER;
  GET DIAGNOSTICS CONDITION @cno @errno = MYSQL_ERRNO;
  ```

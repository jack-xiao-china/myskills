---
name: gaussdb-stored-procedures
description: GaussDB/openGauss stored procedure, PL/pgSQL, package, and cursor reference
type: reference
---

# GaussDB Stored Procedures Reference

## PL/pgSQL Basics

### Block Structure
```sql
[ DECLARE
    declarations ]
BEGIN
    statements
[ EXCEPTION
    WHEN exception_condition THEN
        handler_statements
    [ ... ] ]
END;
```

### Anonymous Block Example
```sql
DO $$
DECLARE
    counter INTEGER := 0;
BEGIN
    counter := counter + 1;
    RAISE NOTICE 'Counter: %', counter;
END;
$$ LANGUAGE plpgsql;
```

## Variable Declarations

### Basic Types
```sql
DECLARE
    -- Scalar types
    var_name INTEGER := 0;
    var_name VARCHAR(100) := 'default';
    var_name BOOLEAN := TRUE;
    var_name DATE := CURRENT_DATE;
    var_name DECIMAL(10,2);
    
    -- With default
    var_name INTEGER DEFAULT 10;
    var_name INTEGER NOT NULL DEFAULT 0;
    
    -- Constant
    constant_name CONSTANT INTEGER := 100;
    
    -- Copy table column type
    var_name users.email%TYPE;
    
    -- Row type
    row_var users%ROWTYPE;
    
    -- Array
    arr_var INTEGER[];
    arr_var INTEGER[] := ARRAY[1, 2, 3];
    
    -- Record
    rec_var RECORD;
```

## Control Statements

### Conditional
```sql
-- IF-THEN
IF condition THEN
    statements;
END IF;

-- IF-THEN-ELSE
IF condition THEN
    statements;
ELSE
    statements;
END IF;

-- IF-THEN-ELSEIF-ELSE
IF condition1 THEN
    statements;
ELSEIF condition2 THEN
    statements;
ELSE
    statements;
END IF;

-- CASE (simple)
CASE expression
    WHEN value1 THEN statements;
    WHEN value2 THEN statements;
    ELSE statements;
END CASE;

-- CASE (searched)
CASE
    WHEN condition1 THEN statements;
    WHEN condition2 THEN statements;
    ELSE statements;
END CASE;
```

### Loops
```sql
-- Simple LOOP
LOOP
    statements;
    EXIT WHEN condition;
    CONTINUE WHEN condition;
END LOOP;

-- WHILE loop
WHILE condition LOOP
    statements;
END LOOP;

-- FOR (numeric)
FOR i IN 1..10 LOOP
    statements;
END LOOP;

FOR i IN REVERSE 10..1 LOOP
    statements;
END LOOP;

-- FOR (query)
FOR row IN SELECT * FROM users LOOP
    statements;  -- Access row.column_name
END LOOP;

-- FOR (dynamic query)
FOR row IN EXECUTE 'SELECT * FROM ' || table_name LOOP
    statements;
END LOOP;

-- FOREACH (array)
FOREACH element IN ARRAY arr_var LOOP
    statements;
END LOOP;
```

### GOTO
```sql
-- Label and GOTO
<<label_name>>
statements;

GOTO label_name;
```

## RETURN Statements

```sql
-- Function return
RETURN expression;

-- Procedure return (no value)
RETURN;

-- Return next (for set-returning functions)
RETURN NEXT expression;

-- Return query
RETURN QUERY SELECT ...;
```

## Dynamic SQL

### EXECUTE
```sql
-- Execute with result
EXECUTE 'SELECT * FROM ' || table_name;

-- Execute with parameters
EXECUTE 'UPDATE users SET name = $1 WHERE id = $2'
    USING new_name, user_id;

-- Get result into variable
EXECUTE 'SELECT count(*) FROM ' || table_name INTO count_var;
```

### Dynamic Statement Functions
```sql
-- DBE_SQL package for complex dynamic queries
-- See Advanced Packages section
```

## Exception Handling

### Basic Structure
```sql
BEGIN
    statements;
EXCEPTION
    WHEN exception_name THEN
        handler;
    WHEN OTHERS THEN
        handler;
END;
```

### Common Exceptions
| Exception | Description |
|-----------|-------------|
| OTHERS | Catch-all |
| NO_DATA_FOUND | SELECT returned no rows |
| TOO_MANY_ROWS | SELECT returned multiple rows |
| UNIQUE_VIOLATION | Duplicate key |
| FOREIGN_KEY_VIOLATION | FK constraint violation |
| CHECK_VIOLATION | Check constraint violation |
| NOT_NULL_VIOLATION | NULL in NOT NULL column |
| INVALID_PARAMETER_VALUE | Invalid parameter |
| DIVISION_BY_ZERO | Division by zero |
| TRANSACTION_ABORTED | Transaction failed |

### RAISE
```sql
-- Raise notice (non-error)
RAISE NOTICE 'Message: %', variable;

-- Raise warning
RAISE WARNING 'Warning message';

-- Raise exception
RAISE EXCEPTION 'Error message';

-- Raise custom exception
RAISE EXCEPTION 'Custom error: %' USING ERRCODE = 'P0001';

-- Re-raise current exception
RAISE;
```

### SQLERRM and SQLSTATE
```sql
EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Error: % (SQLSTATE: %)', SQLERRM, SQLSTATE;
```

## Cursors

### Declare Cursor
```sql
-- Explicit cursor
DECLARE
    cursor_name CURSOR FOR SELECT ...;
    
    -- With parameters
    cursor_name CURSOR (param_type) FOR SELECT ... WHERE col = param;
```

### Cursor Operations
```sql
-- Open cursor
OPEN cursor_name;
OPEN cursor_name(param_value);

-- Fetch
FETCH cursor_name INTO var1, var2, ...;
FETCH cursor_name INTO row_var;
FETCH NEXT FROM cursor_name INTO var1, var2;
FETCH PRIOR FROM cursor_name INTO var1, var2;
FETCH FIRST FROM cursor_name INTO var1, var2;
FETCH LAST FROM cursor_name INTO var1, var2;
FETCH ABSOLUTE n FROM cursor_name INTO var1, var2;
FETCH RELATIVE n FROM cursor_name INTO var1, var2;

-- Check cursor status
FOUND (TRUE if fetch returned row)
NOT FOUND (TRUE if fetch returned no row)

-- Close cursor
CLOSE cursor_name;
```

### Cursor Loop
```sql
-- Cursor FOR loop (auto open/close)
FOR row_var IN cursor_name LOOP
    statements;
END LOOP;

-- Manual cursor loop
OPEN cursor_name;
LOOP
    FETCH cursor_name INTO row_var;
    EXIT WHEN NOT FOUND;
    statements;
END LOOP;
CLOSE cursor_name;
```

### Implicit Cursor
```sql
-- SQL cursor (for SELECT INTO)
SELECT * INTO row_var FROM users WHERE id = 1;

-- Check implicit cursor
IF FOUND THEN
    statements;
END IF;
```

## Transactions

### Transaction Control
```sql
-- Begin transaction
BEGIN;
START TRANSACTION;

-- Commit
COMMIT;
END;  -- Same as COMMIT

-- Rollback
ROLLBACK;

-- Savepoint
SAVEPOINT savepoint_name;
ROLLBACK TO savepoint_name;
RELEASE savepoint_name;

-- Set transaction
SET TRANSACTION { ISOLATION LEVEL level | READ ONLY | READ WRITE };
-- Levels: READ COMMITTED, REPEATABLE READ, SERIALIZABLE
```

### Autonomous Transaction
```sql
-- Procedure with autonomous transaction
CREATE PROCEDURE proc_name()
AS $$
DECLARE
    -- PRAGMA autonomous_transaction;  -- Declaration
BEGIN
    -- Autonomous transaction starts here
    -- Main transaction is suspended
    COMMIT;  -- Only affects autonomous transaction
    -- Return to main transaction
END;
$$ LANGUAGE plpgsql;
```

## Triggers

### Trigger Function Template
```sql
CREATE OR REPLACE FUNCTION trigger_function()
RETURNS TRIGGER AS $$
DECLARE
    -- Variables
BEGIN
    -- NEW: new row (INSERT/UPDATE)
    -- OLD: old row (UPDATE/DELETE)
    -- TG_OP: 'INSERT', 'UPDATE', 'DELETE', 'TRUNCATE'
    -- TG_TABLE_NAME: table name
    
    IF TG_OP = 'INSERT' THEN
        statements;
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        statements;
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        statements;
        RETURN OLD;
    END IF;
    
    RETURN NULL;  -- Skip operation
END;
$$ LANGUAGE plpgsql;
```

### Trigger Creation
```sql
-- Before trigger
CREATE TRIGGER trigger_name
    BEFORE INSERT OR UPDATE ON table_name
    FOR EACH ROW
    EXECUTE FUNCTION trigger_function();

-- After trigger
CREATE TRIGGER trigger_name
    AFTER INSERT ON table_name
    FOR EACH ROW
    EXECUTE FUNCTION trigger_function();

-- Statement trigger (once per statement)
CREATE TRIGGER trigger_name
    AFTER INSERT ON table_name
    FOR EACH STATEMENT
    EXECUTE FUNCTION trigger_function();

-- Conditional trigger
CREATE TRIGGER trigger_name
    BEFORE UPDATE ON table_name
    FOR EACH ROW
    WHEN (OLD.status IS DISTINCT FROM NEW.status)
    EXECUTE FUNCTION trigger_function();
```

## Packages

### Package Specification
```sql
CREATE OR REPLACE PACKAGE package_name AS
    -- Public variables
    public_var INTEGER;
    
    -- Public procedures
    PROCEDURE proc_name(param_name param_type);
    
    -- Public functions
    FUNCTION func_name(param_name param_type) RETURN return_type;
END package_name;
```

### Package Body
```sql
CREATE OR REPLACE PACKAGE BODY package_name AS
    -- Private variables
    private_var INTEGER;
    
    -- Private procedures (not in spec)
    PROCEDURE private_proc AS
    BEGIN
        statements;
    END;
    
    -- Public procedure implementation
    PROCEDURE proc_name(param_name param_type) AS
    BEGIN
        statements;
    END;
    
    -- Public function implementation
    FUNCTION func_name(param_name param_type) RETURN return_type AS
    BEGIN
        RETURN expression;
    END;
END package_name;
```

### Package Usage
```sql
-- Call package procedure
CALL package_name.proc_name(param_value);

-- Call package function
SELECT package_name.func_name(param_value);

-- Access package variable
-- (Only in PL/pgSQL context)
var := package_name.public_var;
```

## Advanced Packages (PKG_SERVICE)

### Basic Interfaces
```sql
-- SQL execution
PKG_SERVICE.SQL_SET_CONTEXT(context_handle, SQL_text);
PKG_SERVICE.SQL_RUN(context_handle);
PKG_SERVICE.SQL_NEXT_ROW(context_handle);
PKG_SERVICE.SQL_GET_VALUE(context_handle, col_index);
PKG_SERVICE.SQL_CLOSE(context_handle);
```

## Common Validation Issues

| Issue | Example | Fix |
|-------|---------|-----|
| Missing LANGUAGE clause | `AS $$ ... $$` | Add `LANGUAGE plpgsql` |
| Wrong loop syntax | `FOR i IN 0..10` (includes 0 and 10) | Use correct range semantics |
| Missing RETURN | Function without RETURN | Add `RETURN expression;` |
| Cursor not closed | OPEN without CLOSE | Use FOR loop or add CLOSE |
| Wrong exception name | EXCEPTION WHEN SQL_ERROR | Use GaussDB exception names |

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\docs-master-docs\docs-master-docs\docs\en\sql_reference\`
- stored_procedures.md
- pl_pgsql_functions.md
- triggers.md
- cursors.md
- package.md
- basic_statements.md
- control_statements.md
- dynamic_statements.md
- transaction_management.md
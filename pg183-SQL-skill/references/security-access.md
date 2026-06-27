# Security/Access Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-grant.html

---

## GRANT

**Purpose**: Define access privileges

### Synopsis

#### Privileges on Tables/Views
```sql
GRANT { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | TRIGGER | MAINTAIN }
    [, ...] | ALL [ PRIVILEGES ] }
    ON { [ TABLE ] table_name [, ...] | ALL TABLES IN SCHEMA schema_name [, ...] }
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Column-level Privileges
```sql
GRANT { { SELECT | INSERT | UPDATE | REFERENCES } ( column_name [, ...] )
    [, ...] | ALL [ PRIVILEGES ] ( column_name [, ...] ) }
    ON [ TABLE ] table_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Sequences
```sql
GRANT { { USAGE | SELECT | UPDATE } [, ...] | ALL [ PRIVILEGES ] }
    ON { SEQUENCE sequence_name [, ...] | ALL SEQUENCES IN SCHEMA schema_name [, ...] }
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Databases
```sql
GRANT { { CREATE | CONNECT | TEMPORARY | TEMP } [, ...] | ALL [ PRIVILEGES ] }
    ON DATABASE database_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Schemas
```sql
GRANT { { CREATE | USAGE } [, ...] | ALL [ PRIVILEGES ] }
    ON SCHEMA schema_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Functions/Procedures
```sql
GRANT { EXECUTE | ALL [ PRIVILEGES ] }
    ON { { FUNCTION | PROCEDURE | ROUTINE } routine_name
        [ ( [ [ argmode ] [ arg_name ] arg_type [, ...] ] ) ] [, ...]
        | ALL { FUNCTIONS | PROCEDURES | ROUTINES } IN SCHEMA schema_name [, ...] }
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Types
```sql
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON TYPE type_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Other Objects
```sql
-- Foreign Data Wrapper
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON FOREIGN DATA WRAPPER fdw_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Foreign Server
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON FOREIGN SERVER server_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Domain
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON DOMAIN domain_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Language
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON LANGUAGE lang_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Large Object
GRANT { { SELECT | UPDATE } [, ...] | ALL [ PRIVILEGES ] }
    ON LARGE OBJECT loid [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Parameter
GRANT { { SET | ALTER SYSTEM } [, ...] | ALL [ PRIVILEGES ] }
    ON PARAMETER configuration_parameter [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Tablespace
GRANT { CREATE | ALL [ PRIVILEGES ] }
    ON TABLESPACE tablespace_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]
```

#### Role Membership
```sql
GRANT role_name [, ...]
    TO role_specification [, ...]
    [ WITH { ADMIN | INHERIT | SET } { OPTION | TRUE | FALSE } ]
    [ GRANTED BY role_specification ]

where role_specification can be:
    [ GROUP ] role_name | PUBLIC | CURRENT_ROLE | CURRENT_USER | SESSION_USER
```

### Privilege Types
| Privilege | Object Types | Description |
|-----------|--------------|-------------|
| `SELECT` | Table, Sequence, Large Object, Column | Read data |
| `INSERT` | Table, Column | Insert data |
| `UPDATE` | Table, Sequence, Large Object, Column | Modify data |
| `DELETE` | Table | Remove rows |
| `TRUNCATE` | Table | Truncate table |
| `REFERENCES` | Table, Column | Create foreign key reference |
| `TRIGGER` | Table | Create trigger |
| `MAINTAIN` | Table | Run VACUUM, ANALYZE, REINDEX, CLUSTER |
| `CREATE` | Database, Schema, Tablespace | Create objects |
| `CONNECT` | Database | Connect to database |
| `TEMPORARY/TEMP` | Database | Create temporary tables |
| `EXECUTE` | Function, Procedure, Routine | Execute function/procedure |
| `USAGE` | Schema, Sequence, Domain, Type, FDW, Server, Language, Parameter | Use object |
| `SET` | Parameter | SET parameter value |
| `ALTER SYSTEM` | Parameter | ALTER SYSTEM SET parameter |
| `ALL PRIVILEGES` | All | All available privileges for object type |

### Role Membership Options
| Option | Description |
|--------|-------------|
| `ADMIN` | Can grant membership to others (default: FALSE) |
| `INHERIT` | Inherits privileges of granted role (default: from new member) |
| `SET` | Can use SET ROLE to change to granted role (default: TRUE) |

### Key Constraints
- `PUBLIC` represents all roles (including future ones)
- `WITH GRANT OPTION`: Recipient can grant to others (cannot grant to PUBLIC)
- Owner has all privileges by default (no need to grant)
- Dropping/altering objects is not grantable (inherent in ownership)
- `ALL TABLES` includes views and foreign tables
- `ALL FUNCTIONS` includes aggregate/window functions (not procedures)
- Use `ALL ROUTINES` to include procedures

---

## REVOKE

**Purpose**: Remove access privileges

### Synopsis
```sql
REVOKE [ GRANT OPTION FOR ]
    { privileges | ALL [ PRIVILEGES ] }
    ON object_type object_name [, ...]
    FROM role_specification [, ...]
    [ GRANTED BY role_specification ]
    [ CASCADE | RESTRICT ]

REVOKE [ { ADMIN | INHERIT | SET } OPTION FOR ]
    role_name [, ...]
    FROM role_specification [, ...]
    [ GRANTED BY role_specification ]
    [ CASCADE | RESTRICT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `GRANT OPTION FOR` | Remove only grant option, keep privilege |
| `CASCADE` | Automatically revoke dependent privileges |
| `RESTRICT` | Refuse if dependent privileges exist (default) |

### Key Behavior
- Revoking from PUBLIC doesn't remove direct or role-granted privileges
- User can only revoke privileges they granted directly
- Dependent privileges: chain of grants through grant options
- `CASCADE` removes entire dependency chain

---

## CREATE ROLE

**Purpose**: Define a new database role

### Synopsis
```sql
CREATE ROLE name [ [ WITH ] option [ ... ] ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'
    | IN ROLE role_name [, ...]
    | ROLE role_name [, ...]
    | ADMIN role_name [, ...]
    | SYSID uid
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Role name (63 bytes max) |
| `SUPERUSER` | Bypass all access checks (default: NOSUPERUSER) |
| `CREATEDB` | Can create databases (default: NOCREATEDB) |
| `CREATEROLE` | Can create/alter/drop other roles (default: NOCREATEROLE) |
| `INHERIT` | Inherits privileges of member roles (default: INHERIT) |
| `LOGIN` | Can log in (default: NOLOGIN; CREATE USER implies LOGIN) |
| `REPLICATION` | Can connect in replication mode (default: NOREPLICATION) |
| `BYPASSRLS` | Bypasses row-level security (default: NOBYPASSRLS) |
| `CONNECTION LIMIT` | Max concurrent connections (-1 = unlimited, default) |
| `PASSWORD` | Password (stored encrypted; ENCRYPTED keyword has no effect) |
| `VALID UNTIL` | Password expiration timestamp (not role expiration) |
| `IN ROLE` | Add new role as member of existing roles |
| `ROLE` | Add existing roles as members of new role |
| `ADMIN` | Add existing roles as admins of new role |

### Key Notes
- Roles are cluster-level (valid in all databases)
- `CREATE USER` = `CREATE ROLE` with LOGIN implied
- Passwords stored per `password_encryption` setting (SCRAM-SHA-256 default)
- MD5 password support deprecated
- Role attributes are non-inheritable
- Must have CREATEROLE privilege or be superuser

---

## ALTER ROLE

**Purpose**: Change a database role

### Synopsis
```sql
ALTER ROLE role_specification [ WITH ] option [ ... ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'

ALTER ROLE name RENAME TO new_name

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    SET configuration_parameter { TO | = } { value | DEFAULT }

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    SET configuration_parameter FROM CURRENT

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    RESET configuration_parameter

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    RESET ALL

where role_specification can be:
    role_name | CURRENT_ROLE | CURRENT_USER | SESSION_USER
```

### Key Constraints
- Cannot change SUPERUSER property for bootstrap superuser
- Non-superusers with CREATEROLE: can only alter non-superuser/non-replication roles
- Current session user cannot be renamed
- Renaming clears MD5-encrypted passwords
- Settings take effect at login, not during SET ROLE
- `ALL` with `IN DATABASE` = `ALTER DATABASE ... SET`

---

## DROP ROLE

**Purpose**: Remove a database role

### Synopsis
```sql
DROP ROLE [ IF EXISTS ] name [, ...]
```

### Key Constraints
- Cannot drop role with dependencies (owned objects, memberships)
- Use `DROP OWNED BY` to remove owned objects first
- Use `REASSIGN OWNED` to transfer ownership first

---

## Examples

### Grant Table Privileges
```sql
-- Grant select to public
GRANT SELECT ON films TO PUBLIC;

-- Grant all privileges
GRANT ALL PRIVILEGES ON kinds TO manuel;

-- Grant with grant option
GRANT SELECT, INSERT ON films TO bob WITH GRANT OPTION;
```

### Grant Column Privileges
```sql
GRANT SELECT (name), UPDATE (name) ON employees TO analyst;
```

### Grant Role Membership
```sql
-- Grant membership
GRANT admins TO joe;

-- Grant with admin option
GRANT admins TO alice WITH ADMIN OPTION;

-- Grant with specific options
GRANT wheel TO bob WITH INHERIT TRUE, SET FALSE;
```

### Revoke Privileges
```sql
REVOKE INSERT ON films FROM PUBLIC;
REVOKE ALL PRIVILEGES ON kinds FROM manuel;
REVOKE admins FROM joe;
```

### Create Role
```sql
-- Create login role (user)
CREATE ROLE jonathan LOGIN;

-- Create role with password
CREATE USER davide WITH PASSWORD 'jw8s0F4';

-- Create role with password expiration
CREATE ROLE miriam WITH LOGIN PASSWORD 'jw8s0F4'
    VALID UNTIL '2005-01-01';

-- Create administrative role
CREATE ROLE admin WITH CREATEDB CREATEROLE;

-- Create replication role
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'secret';
```

### Alter Role
```sql
-- Change password
ALTER ROLE davide WITH PASSWORD 'hu8jmn3';

-- Remove password
ALTER ROLE davide WITH PASSWORD NULL;

-- Set password expiration
ALTER ROLE chris VALID UNTIL 'May 4 12:00:00 2015 +1';

-- Grant privileges
ALTER ROLE miriam CREATEROLE CREATEDB;

-- Set session default
ALTER ROLE worker_bee SET maintenance_work_mem = 100000;

-- Set database-specific parameter
ALTER ROLE fred IN DATABASE devel SET client_min_messages = DEBUG;
```

---

## Key Limits and Constraints Summary

| Constraint | Limit/Value |
|------------|-------------|
| Role name length | 63 bytes max |
| Role attributes | Non-inheritable |
| Password encryption | SCRAM-SHA-256 (default), MD5 (deprecated) |
| CONNECTION LIMIT | -1 = unlimited |
| VALID UNTIL | Password expiration only |
| GRANT OPTION | Cannot grant to PUBLIC |
| ADMIN OPTION | Required to grant membership |

---

## See Also

- table-definition.md (for table ownership)
- transaction-control.md (for session settings)
- `../testing/domains/rls.md` (policy OR/AND combination, FORCE+0 policy 42501 — v2.7.9 root cause)
- `../testing/factors/privilege-role.md` (superuser/BYPASSRLS/owner/role bypass matrix)

---

## CREATE POLICY

**Purpose**: Define a new row-level security (RLS) policy for a table

### Synopsis
```sql
CREATE POLICY name ON table_name
    [ AS { PERMISSIVE | RESTRICTIVE } ]
    [ FOR { ALL | SELECT | INSERT | UPDATE | DELETE } ]
    [ TO { role_name | PUBLIC | CURRENT_ROLE | CURRENT_USER | SESSION_USER } [, ...] ]
    [ USING ( using_expression ) ]
    [ WITH CHECK ( check_expression ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Policy name; must be distinct per table (names are per-table, not global) |
| `table_name` | Target table (optionally schema-qualified) |
| `AS PERMISSIVE` | Permissive policy (default); all permissive policies combined with Boolean OR |
| `AS RESTRICTIVE` | Restrictive policy; all restrictive policies combined with Boolean AND; a row is accessible only if at least one permissive policy passes AND all restrictive policies pass |
| `FOR ALL` | Apply to all commands (default) |
| `FOR SELECT` | Apply to SELECT and queries requiring SELECT privilege (UPDATE/DELETE/MERGE also see these rows) |
| `FOR INSERT` | Apply to INSERT and MERGE INSERT actions; cannot have a USING expression |
| `FOR UPDATE` | Apply to UPDATE, SELECT FOR UPDATE/SHARE, ON CONFLICT DO UPDATE, MERGE UPDATE; accepts both USING and WITH CHECK |
| `FOR DELETE` | Apply to DELETE and MERGE DELETE actions; cannot have a WITH CHECK expression |
| `TO role_name` | Roles the policy applies to (default: PUBLIC = all roles) |
| `USING (expr)` | Boolean conditional expression for filtering existing rows; no aggregate/window functions; false/null rows are silently suppressed (filter) |
| `WITH CHECK (expr)` | Boolean expression checked against proposed new row contents (INSERT/UPDATE); false/null throws an error (check); enforced after BEFORE triggers, before other constraints |

### Key Constraints
- **RLS must be enabled**: Policies apply only when `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` has been run on the table. Creating a policy alone has no effect until RLS is enabled.
- **Default-deny semantics**: If RLS is enabled but no applicable policy exists for a query, a "default deny" policy is assumed — no rows are visible or updatable. This is the most common source of false positives in test oracles: a query returning zero rows under RLS is correct behavior, not a bug.
- **ENABLE + no policy = default-deny** (rows invisible). This is the root cause of sqlancer v2.7.9 RLS false positives: tests enabled RLS and/or created policies but did not account for default-deny or permissive/restrictive combination rules, misclassifying correct empty results as bugs.
- **FORCE ROW LEVEL SECURITY**: `ALTER TABLE ... FORCE ROW LEVEL SECURITY` makes the table owner subject to RLS policies (by default the owner bypasses RLS). Without FORCE, the table owner sees all rows even when RLS is enabled. Test harnesses that compare owner vs. non-owner results must account for this.
- **Policy combination**: For a given command, all applicable PERMISSIVE policy expressions are OR-ed, all RESTRICTIVE policy expressions are AND-ed, and the two results are AND-ed. If no PERMISSIVE policy exists, access is denied (restrictive policies alone cannot grant access).
- **ALL policies**: Treated as having the same type as whichever other policy type is being applied for combination purposes. An ALL policy with only a USING expression uses USING for both filtering and WITH CHECK.
- **WITH CHECK defaults to USING**: For ALL/UPDATE policies, if no WITH CHECK is defined, the USING expression is used for the check.
- **Owner requirement**: Must own the table to create/alter policies.
- **USING vs WITH CHECK enforcement**: WITH CHECK is enforced after BEFORE triggers fire and before any other constraints; a BEFORE ROW trigger can modify inserted data and affect the policy check outcome.
- **RETURNING / ON CONFLICT**: SELECT policies are enforced on rows returned via RETURNING and on rows proposed for insertion under ON CONFLICT arbiter checks; failures throw errors (never silently skipped).
- **MERGE**: No separate MERGE policy; SELECT/INSERT/UPDATE/DELETE policies are applied per action.
- **Not applied to**: internal referential integrity checks and constraint validation (indirect information leakage possible via unique/FK violations).
- **Leakproof**: Functions marked LEAKPROOF may be evaluated before policy expressions.
- **Expression execution context**: Policy expressions run with the invoking user's rights; the user must have access to any tables/functions referenced in the expression. Views use the view owner's rights unless `security_invoker` is set.
- **CREATE POLICY is a PostgreSQL extension** (not in SQL standard).

### Examples
```sql
-- Enable RLS, then create a permissive policy: users see their own rows
ALTER TABLE accounts ENABLE ROW LEVEL SECURITY;

CREATE POLICY account_policy ON accounts
    USING (owner = current_user);

-- Restrictive policy: AND-ed with permissive; only active rows visible
CREATE POLICY account_active_policy ON accounts
    AS RESTRICTIVE
    USING (status = 'active');

-- INSERT policy with WITH CHECK: new rows must belong to the user
CREATE POLICY account_insert_policy ON accounts
    FOR INSERT
    WITH CHECK (owner = current_user);

-- UPDATE policy: USING filters which rows can be updated, WITH CHECK validates new values
CREATE POLICY account_update_policy ON accounts
    FOR UPDATE
    USING (owner = current_user)
    WITH CHECK (owner = current_user);

-- Policy for a specific role only
CREATE POLICY manager_policy ON accounts
    TO managers
    USING (true);
```

---

## ALTER POLICY

**Purpose**: Change the definition of an existing row-level security policy

### Synopsis
```sql
ALTER POLICY name ON table_name RENAME TO new_name

ALTER POLICY name ON table_name
    [ TO { role_name | PUBLIC | CURRENT_ROLE | CURRENT_USER | SESSION_USER } [, ...] ]
    [ USING ( using_expression ) ]
    [ WITH CHECK ( check_expression ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the existing policy to alter |
| `table_name` | Table the policy is on (optionally schema-qualified) |
| `new_name` | New name for the policy |
| `TO role_name` | Role(s) the policy applies to; use PUBLIC for all roles |
| `USING (expr)` | New USING expression (see CREATE POLICY) |
| `WITH CHECK (expr)` | New WITH CHECK expression (see CREATE POLICY) |

### Key Constraints
- Only the role list, USING expression, and WITH CHECK expression can be modified. To change the command type (FOR clause) or permissive/restrictive nature, drop and recreate the policy.
- In the second form, each clause is replaced independently; an omitted clause leaves the corresponding part of the policy unchanged.
- Must own the table to alter its policies.
- ALTER POLICY is a PostgreSQL extension.

### Examples
```sql
-- Rename a policy
ALTER POLICY account_policy ON accounts RENAME TO account_select_policy;

-- Change the applicable roles and USING expression
ALTER POLICY account_policy ON accounts
    TO managers
    USING (manager = current_user);

-- Update only the WITH CHECK expression
ALTER POLICY account_insert_policy ON accounts
    WITH CHECK (owner = current_user AND balance >= 0);
```

---

## DROP POLICY

**Purpose**: Remove a row-level security policy from a table

### Synopsis
```sql
DROP POLICY [ IF EXISTS ] name ON table_name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the policy does not exist (issue a notice instead) |
| `name` | Name of the policy to drop |
| `table_name` | Table the policy is on (optionally schema-qualified) |
| `CASCADE` / `RESTRICT` | No effect — policies have no dependencies |

### Key Constraints
- **Default-deny after last policy removed**: If the last policy is removed from a table that still has RLS enabled via `ALTER TABLE`, the default-deny policy applies (no rows visible/updatable). Use `ALTER TABLE ... DISABLE ROW LEVEL SECURITY` to fully disable RLS.
- This default-deny behavior is a common source of false positives in RLS test oracles (see CREATE POLICY constraints).
- `CASCADE`/`RESTRICT` have no effect because there are no dependencies on policies.
- DROP POLICY is a PostgreSQL extension.

### Examples
```sql
-- Drop a policy (table retains RLS enabled → default-deny if no policies remain)
DROP POLICY p1 ON my_table;

-- Drop if exists
DROP POLICY IF EXISTS old_policy ON accounts;
```

---

## ALTER DEFAULT PRIVILEGES

**Purpose**: Define default access privileges for objects created in the future

### Synopsis
```sql
ALTER DEFAULT PRIVILEGES
    [ FOR { ROLE | USER } target_role [, ...] ]
    [ IN SCHEMA schema_name [, ...] ]
    abbreviated_grant_or_revoke

where abbreviated_grant_or_revoke is one of:

GRANT { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | TRIGGER | MAINTAIN }
    [, ...] | ALL [ PRIVILEGES ] }
    ON TABLES
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ]

GRANT { { USAGE | SELECT | UPDATE } [, ...] | ALL [ PRIVILEGES ] }
    ON SEQUENCES
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ]

GRANT { EXECUTE | ALL [ PRIVILEGES ] }
    ON { FUNCTIONS | ROUTINES }
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ]

GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON TYPES
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ]

GRANT { { USAGE | CREATE } [, ...] | ALL [ PRIVILEGES ] }
    ON SCHEMAS
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ]

GRANT { { SELECT | UPDATE } [, ...] | ALL [ PRIVILEGES ] }
    ON LARGE OBJECTS
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ]

REVOKE [ GRANT OPTION FOR ]
    { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | TRIGGER | MAINTAIN }
    [, ...] | ALL [ PRIVILEGES ] }
    ON TABLES
    FROM { [ GROUP ] role_name | PUBLIC } [, ...] [ CASCADE | RESTRICT ]

-- (equivalent REVOKE forms exist for SEQUENCES, FUNCTIONS/ROUTINES,
--  TYPES, SCHEMAS, and LARGE OBJECTS)
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `target_role` | Role whose default privileges are changed; defaults to current role. Can be a role the current user is a member of. |
| `schema_name` | Schema scope; if omitted, global defaults for the current database are altered |
| `role_name` | Recipient role of the default grant/revoke (acts as in GRANT/REVOKE) |
| `ON TABLES` | Applies to tables, views, and foreign tables created in future |
| `ON SEQUENCES` | Applies to sequences created in future |
| `ON FUNCTIONS` / `ON ROUTINES` | Equivalent; applies to functions and procedures (ROUTINES preferred) |
| `ON TYPES` | Applies to types and domains created in future |
| `ON SCHEMAS` | Applies to schemas created in future |
| `ON LARGE OBJECTS` | Applies to large objects created in future |

### Key Constraints
- Affects only objects created **after** the command; existing objects are unchanged.
- At object creation time, only the **current role's** default privileges apply — defaults are NOT inherited from roles the current role is a member of.
- Per-schema defaults are **added to** global defaults; per-schema REVOKE cannot remove privileges granted globally (it only reverses a matching per-schema GRANT).
- `IN SCHEMA` is not allowed when setting defaults for schemas (schemas can't nest) or large objects (no schema membership).
- Only schemas, tables (incl. views/foreign tables), sequences, functions, types (incl. domains), and large objects can have default privileges altered.
- `FUNCTIONS` and `ROUTINES` are equivalent in this command; default privileges cannot be set separately for functions vs procedures.
- To drop a role whose defaults were altered, reverse the changes or use `DROP OWNED BY`.
- Use psql `\ddp` to inspect default privilege assignments.
- Not in the SQL standard.

### Examples
```sql
-- All future tables in myschema: PUBLIC gets SELECT, webuser gets INSERT
ALTER DEFAULT PRIVILEGES IN SCHEMA myschema GRANT SELECT ON TABLES TO PUBLIC;
ALTER DEFAULT PRIVILEGES IN SCHEMA myschema GRANT INSERT ON TABLES TO webuser;

-- Undo the above
ALTER DEFAULT PRIVILEGES IN SCHEMA myschema REVOKE SELECT ON TABLES FROM PUBLIC;
ALTER DEFAULT PRIVILEGES IN SCHEMA myschema REVOKE INSERT ON TABLES FROM webuser;

-- Remove default PUBLIC EXECUTE on functions created by role admin
ALTER DEFAULT PRIVILEGES FOR ROLE admin REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
```

---

## CREATE USER

**Purpose**: Define a new database role (alias for CREATE ROLE with LOGIN implied)

### Synopsis
```sql
CREATE USER name [ [ WITH ] option [ ... ] ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'
    | IN ROLE role_name [, ...]
    | IN GROUP role_name [, ...]
    | ROLE role_name [, ...]
    | ADMIN role_name [, ...]
    | USER role_name [, ...]
    | SYSID uid
```

### Key Constraints
- `CREATE USER` is now an **alias for CREATE ROLE**. The only difference: when spelled `CREATE USER`, `LOGIN` is assumed by default; when spelled `CREATE ROLE`, `NOLOGIN` is assumed.
- All other options and behavior are identical to CREATE ROLE — see the CREATE ROLE section above for the full parameter table and notes.
- The `IN GROUP` and `USER` clauses (not present in CREATE ROLE's modern form) are accepted for backwards compatibility.
- CREATE USER is a PostgreSQL extension; the SQL standard leaves user definition to the implementation.

### See Also
- CREATE ROLE (this file, above) — canonical form with full parameter reference

---

## ALTER USER

**Purpose**: Change a database role (alias for ALTER ROLE)

### Synopsis
```sql
ALTER USER role_specification [ WITH ] option [ ... ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'

ALTER USER name RENAME TO new_name

ALTER USER { role_specification | ALL }
    [ IN DATABASE database_name ]
    SET configuration_parameter { TO | = } { value | DEFAULT }

ALTER USER { role_specification | ALL }
    [ IN DATABASE database_name ]
    SET configuration_parameter FROM CURRENT

ALTER USER { role_specification | ALL }
    [ IN DATABASE database_name ]
    RESET configuration_parameter

ALTER USER { role_specification | ALL }
    [ IN DATABASE database_name ]
    RESET ALL

where role_specification can be:
    role_name | CURRENT_ROLE | CURRENT_USER | SESSION_USER
```

### Key Constraints
- `ALTER USER` is now an **alias for ALTER ROLE** — behavior and constraints are identical.
- See the ALTER ROLE section above for the full constraints (bootstrap superuser, CREATEROLE limits, session-user rename restriction, MD5 password clearing, SET/RESET semantics).
- ALTER USER is a PostgreSQL extension.

### See Also
- ALTER ROLE (this file, above) — canonical form with full constraint reference

---

## DROP USER

**Purpose**: Remove a database role (alternate spelling of DROP ROLE)

### Synopsis
```sql
DROP USER [ IF EXISTS ] name [, ...]
```

### Key Constraints
- `DROP USER` is simply an **alternate spelling of DROP ROLE** — identical behavior.
- Cannot drop a role with dependencies (owned objects, memberships); use `DROP OWNED BY` / `REASSIGN OWNED` first. See DROP ROLE above.
- DROP USER is a PostgreSQL extension.

### See Also
- DROP ROLE (this file, above) — canonical form

---

## CREATE GROUP

**Purpose**: Define a new database role (alias for CREATE ROLE)

### Synopsis
```sql
CREATE GROUP name [ [ WITH ] option [ ... ] ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'
    | IN ROLE role_name [, ...]
    | IN GROUP role_name [, ...]
    | ROLE role_name [, ...]
    | ADMIN role_name [, ...]
    | USER role_name [, ...]
    | SYSID uid
```

### Key Constraints
- `CREATE GROUP` is now an **alias for CREATE ROLE** (unlike CREATE USER, no LOGIN default difference — CREATE GROUP does not imply LOGIN).
- All options and behavior are identical to CREATE ROLE — see the CREATE ROLE section above.
- There is no CREATE GROUP statement in the SQL standard.

### See Also
- CREATE ROLE (this file, above) — canonical form with full parameter reference

---

## ALTER GROUP

**Purpose**: Change role name or membership (obsolete; superseded by roles)

### Synopsis
```sql
ALTER GROUP role_specification ADD USER user_name [, ... ]
ALTER GROUP role_specification DROP USER user_name [, ... ]

where role_specification can be:
    role_name | CURRENT_ROLE | CURRENT_USER | SESSION_USER

ALTER GROUP group_name RENAME TO new_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `group_name` | Name of the group (role) to modify |
| `user_name` | Users (roles) to add/remove; must already exist (ALTER GROUP does not create/drop users) |
| `new_name` | New name of the group |

### Key Constraints
- **Obsolete**: `ALTER GROUP` is accepted only for backwards compatibility; groups (and users) have been superseded by the general concept of roles.
- `ADD USER` / `DROP USER` are effectively equivalent to `GRANT` / `REVOKE` of role membership. Prefer GRANT/REVOKE, which support ADMIN OPTION and grantor specification not available here.
- The `RENAME` variant is exactly equivalent to `ALTER ROLE ... RENAME TO`.
- There is no ALTER GROUP statement in the SQL standard.

### Examples
```sql
-- Add users to a group (prefer: GRANT staff TO karl, john;)
ALTER GROUP staff ADD USER karl, john;

-- Remove a user from a group (prefer: REVOKE staff FROM beth;)
ALTER GROUP workers DROP USER beth;
```

### See Also
- GRANT, REVOKE (this file, above)
- ALTER ROLE (this file, above)

---

## DROP GROUP

**Purpose**: Remove a database role (alias for DROP ROLE)

### Synopsis
```sql
DROP GROUP [ IF EXISTS ] name [, ...]
```

### Key Constraints
- `DROP GROUP` is now an **alias for DROP ROLE** — identical behavior.
- See DROP ROLE above for dependency handling (`DROP OWNED BY` / `REASSIGN OWNED`).
- There is no DROP GROUP statement in the SQL standard.

### See Also
- DROP ROLE (this file, above) — canonical form

---

## SECURITY LABEL

**Purpose**: Define or change a security label applied to a database object

### Synopsis
```sql
SECURITY LABEL [ FOR provider ] ON
{
    TABLE object_name
    | COLUMN table_name.column_name
    | AGGREGATE aggregate_name ( aggregate_signature )
    | DATABASE object_name
    | DOMAIN object_name
    | EVENT TRIGGER object_name
    | FOREIGN TABLE object_name
    | FUNCTION function_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ]
    | LARGE OBJECT large_object_oid
    | MATERIALIZED VIEW object_name
    | [ PROCEDURAL ] LANGUAGE object_name
    | PROCEDURE procedure_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ]
    | PUBLICATION object_name
    | ROLE object_name
    | ROUTINE routine_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ]
    | SCHEMA object_name
    | SEQUENCE object_name
    | SUBSCRIPTION object_name
    | TABLESPACE object_name
    | TYPE object_name
    | VIEW object_name
} IS { string_literal | NULL }

where aggregate_signature is:
    *
    | [ argmode ] [ argname ] argtype [ , ... ]
    | [ [ argmode ] [ argname ] argtype [ , ... ] ] ORDER BY [ argmode ] [ argname ] argtype [ , ... ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `provider` | Label provider name; must be loaded and must consent to the labeling. If exactly one provider is loaded, the name may be omitted. |
| `object_name` | Name of the object to label; schema-qualifiable for objects in schemas |
| `table_name.column_name` | Column to label |
| `aggregate_name` / `function_name` / `procedure_name` / `routine_name` | Routine-like object to label; identity determined by argument data types |
| `argmode` | Argument mode: IN (default), OUT, INOUT, VARIADIC. OUT args are ignored for identity. |
| `argname` | Argument name (ignored for identity; only arg types matter) |
| `argtype` | Argument data type |
| `large_object_oid` | OID of the large object |
| `PROCEDURAL` | Noise word (for LANGUAGE) |
| `string_literal` | New security label value (string literal) |
| `NULL` | Drop the security label for this provider/object |

### Key Constraints
- An arbitrary number of security labels (one per label provider) can be attached to a given object.
- Label providers are loadable C modules that register themselves via `register_label_provider` (a C function, not SQL).
- The provider determines label validity and whether a label may be assigned; PostgreSQL merely stores labels and places no restrictions on their meaning.
- Intended for integration with label-based mandatory access control (MAC) systems such as SELinux (sepgsql), which make access decisions based on object labels rather than DAC users/groups.
- **Ownership required**: Must own the database object to apply SECURITY LABEL.
- `IS NULL` removes the label.
- Not in the SQL standard.

### Examples
```sql
-- Set a security label on a table via the selinux provider
SECURITY LABEL FOR selinux ON TABLE mytable IS
    'system_u:object_r:sepgsql_table_t:s0';

-- Remove the label
SECURITY LABEL FOR selinux ON TABLE mytable IS NULL;

-- Label a schema and a role
SECURITY LABEL ON SCHEMA secure_schema IS 'confidential';
SECURITY LABEL ON ROLE analyst IS ' clearance:secret ';
```

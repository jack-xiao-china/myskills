---
name: gaussdb-dcl-security
description: GaussDB/openGauss DCL and security statements reference (GRANT, REVOKE, CREATE/ALTER/DROP ROLE/USER, SET ROLE, ALTER DEFAULT PRIVILEGES, ROW LEVEL SECURITY, MASKING, AUDIT, RESOURCE LABEL, SECURITY LABEL)
type: reference
---

# GaussDB DCL & Security Syntax Reference

Source: GaussDB SQL Reference Guide V2.0-8.x, sections 7.12.7.3 (ALTER AUDIT POLICY), 7.12.7.7 (ALTER DEFAULT PRIVILEGES), 7.12.7.18 (ALTER MASKING POLICY), 7.12.7.24 (ALTER RESOURCE LABEL), 7.12.7.26 (ALTER ROLE), 7.12.7.27 (ALTER ROW LEVEL SECURITY POLICY), 7.12.7.41 (ALTER USER), 7.12.9.11 (CREATE AUDIT POLICY), 7.12.9.29 (CREATE MASKING POLICY), 7.12.9.37 (CREATE RESOURCE LABEL), 7.12.9.39 (CREATE ROLE), 7.12.9.40 (CREATE ROW LEVEL SECURITY POLICY), 7.12.9.43 (CREATE SECURITY LABEL), 7.12.9.56 (CREATE USER), 7.12.10.22 (DROP MASKING POLICY), 7.12.10.30 (DROP RESOURCE LABEL), 7.12.10.32 (DROP ROLE), 7.12.10.33 (DROP ROW LEVEL SECURITY POLICY), 7.12.10.36 (DROP SECURITY LABEL), 7.12.10.45 (DROP USER), 7.12.13.1 (GRANT), 7.12.16.3 (MOVE — n/a), 7.12.18.9 (REVOKE), 7.12.19.2 (SECURITY LABEL ON), 7.12.19.7 (SET ROLE).

## GaussDB-Specific Security Notes (read first)

- **No `BYPASSRLS`**: GaussDB does **not** implement the PostgreSQL `BYPASSRLS` / `NOBYPASSRLS` role attribute. Row-level security is bypassed only by **sysadmin** roles and the table owner. There is no per-role RLS-bypass flag — do not emit `BYPASSRLS` in `CREATE ROLE`/`ALTER ROLE`.
- **sysadmin bypasses RLS**: a role with `SYSADMIN` (set via `CREATE/ALTER ROLE ... SYSADMIN`) automatically bypasses all RLS policies; the table owner also bypasses RLS unless `ALTER TABLE ... FORCE ROW LEVEL SECURITY` is set.
- **RLS activation is a two-step**: `CREATE ROW LEVEL SECURITY POLICY` defines the policy, but it takes effect only after `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`. `FORCE ROW LEVEL SECURITY` extends enforcement to the table owner.
- **MASKING built-in functions — exactly 8**: `maskall`, `randommasking`, `creditcardmasking`, `basicemailmasking`, `fullemailmasking`, `shufflemasking`, `alldigitsmasking`, `regexpmasking`. A masking policy references a resource label and applies exactly one of these per clause.
- **AUDIT DDL/DML enumerations**:
  - DDL operations audited: `ALTER`, `ANYZE`, `COMMENT`, `CREATE`, `DROP`, `GRANT`, `REVOKE`, `SET`, `SHOW`.
  - DML operations audited: `COPY`, `DEALLOCATE`, `DELETE`, `EXECUTE`, `REINDEX`, `INSERT`, `PREPARE`, `SELECT`, `TRUNCATE`, `UPDATE`.
  - `ALL` in the DDL slot means all DDL; `ALL` in the DML slot means all DML.
- **Role vs User**: `CREATE USER` and `CREATE ROLE` share the same option set in GaussDB; the distinction is conventional (a "user" typically has `LOGIN`). `ALTER USER` and `ALTER ROLE` likewise share options.
- **Password complexity**: passwords must be ≥ 8 chars, differ from the username, and contain uppercase + lowercase + digit + special char from `~!@#$%^&*()-_=+\|[{}];:,<.>/?`. `UNENCRYPTED` passwords are forbidden.
- **`POLADMIN`**: a GaussDB-specific role attribute — security-policy administrator, authorized to manage RLS/masking/audit/resource-label/security-label policies.

## GRANT

```sql
-- Table/view privileges
GRANT { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | TRIGGER | ALTER | DROP |
          COMMENT | INDEX | VACUUM } [, ...]
        | ALL [ PRIVILEGES ] }
    ON { [ TABLE ] table_name [, ...]
        | ALL TABLES IN SCHEMA schema_name [, ...] }
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Column-level privileges
GRANT { { { SELECT | INSERT | UPDATE | REFERENCES | COMMENT } ( column_name [, ...] ) } [, ...]
        | ALL [ PRIVILEGES ] ( column_name [, ...] ) }
    ON [ TABLE ] table_name [, ...]
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Sequence privileges
GRANT { { SELECT | UPDATE | USAGE | ALTER | DROP | COMMENT } [, ...]
        | ALL [ PRIVILEGES ] }
    ON { [ [ LARGE ] SEQUENCE ] sequence_name [, ...]
        | ALL SEQUENCES IN SCHEMA schema_name [, ...] }
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Database privileges
GRANT { { CREATE | CONNECT | TEMPORARY | TEMP | ALTER | DROP | COMMENT } [, ...]
        | ALL [ PRIVILEGES ] }
    ON DATABASE database_name [, ...]
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Domain privileges
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON DOMAIN domain_name [, ...]
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Foreign data wrapper / foreign server privileges
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON FOREIGN DATA WRAPPER fdw_name [, ...]
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

GRANT { { USAGE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON FOREIGN SERVER server_name [, ...]
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Function / procedure privileges
GRANT { { EXECUTE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON { FUNCTION function_name ( [ [ argmode ] [ arg_name ] arg_type [, ...] ] ) [, ...]
        | ALL FUNCTIONS IN SCHEMA schema_name [, ...] }
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

GRANT { { EXECUTE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON PROCEDURE proc_name ( [ [ argmode ] [ arg_name ] arg_type [, ...] ] ) [, ...]
    TO { [ GROUP ] role_name | PUBLIC } [, ...]
    [ WITH GRANT OPTION ];

-- Language / schema / tablespace / type / directory / package privileges
GRANT { { EXECUTE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON LANGUAGE lang_name [, ...]  TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

GRANT { { CREATE | USAGE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON SCHEMA schema_name [, ...]  TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

GRANT { { CREATE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON TABLESPACE tablespace_name [, ...]  TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

GRANT { { USAGE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON TYPE type_name [, ...]  TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

GRANT { { READ | WRITE | ALTER | DROP } [, ...] | ALL [ PRIVILEGES ] }
    ON DIRECTORY directory_name [, ...]  TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

GRANT { { EXECUTE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON { PACKAGE package_name [, ...] | ALL PACKAGES IN SCHEMA schema_name [, ...] }
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

-- Client master key / column encryption key (GaussDB全密态)
GRANT { { USAGE | DROP } [, ...] | ALL [ PRIVILEGES ] }
    ON CLIENT_MASTER_KEY client_master_key
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

GRANT { { USAGE | DROP } [, ...] | ALL [ PRIVILEGES ] }
    ON COLUMN_ENCRYPTION_KEY column_encryption_key
    TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

-- Role-to-role grant
GRANT role_name [, ...]
    TO role_name [, ...]
    [ WITH ADMIN OPTION ];

-- SYSADMIN grant (gives the role all privileges)
GRANT ALL { PRIVILEGES | PRIVILEGE }
    TO role_name;

-- ANY privileges (GaussDB Oracle-style ANY system privileges)
GRANT { CREATE ANY TABLE | ALTER ANY TABLE | DROP ANY TABLE | SELECT ANY TABLE |
         INSERT ANY TABLE | UPDATE ANY TABLE | DELETE ANY TABLE |
         CREATE ANY SEQUENCE | ALTER ANY SEQUENCE | DROP ANY SEQUENCE | SELECT ANY SEQUENCE |
         CREATE ANY INDEX | ALTER ANY INDEX | DROP ANY INDEX |
         CREATE ANY FUNCTION | EXECUTE ANY FUNCTION |
         CREATE ANY PACKAGE | EXECUTE ANY PACKAGE |
         CREATE ANY TYPE | ALTER ANY TYPE | DROP ANY TYPE |
         CREATE ANY SYNONYM | DROP ANY SYNONYM |
         CREATE ANY TRIGGER | ALTER ANY TRIGGER | DROP ANY TRIGGER } [, ...]
    TO [ GROUP ] role_name [, ...]
    [ WITH ADMIN OPTION ];

-- DATABASE LINK / PUBLIC SYNONYM privileges
GRANT { CREATE | ALTER | DROP } [ PUBLIC ] DATABASE LINK TO role_name;
GRANT { CREATE | DROP } PUBLIC SYNONYM TO role_name [ WITH ADMIN OPTION ];
-- equivalent predefined roles:
GRANT gs_role_public_synonym_create TO role_name;
GRANT gs_role_public_synonym_drop   TO role_name;
```

**Parameters:**
- `role_name` / `table_name` / `column_name` / `schema_name` / `database_name` / `function_name` / `sequence_name` / `domain_name` / `fdw_name` / `lang_name` / `type_name` / `tablespace_name` / `directory_name` / `package_name` — existing object of the named kind.
- `PUBLIC` — the group containing every role.
- `WITH GRANT OPTION` — grantee may re-grant the privilege (cannot be used to grant to `PUBLIC`).
- `WITH ADMIN OPTION` — grantee may re-grant the role / `ANY` privilege to others.

**Constraints:**
- `ALL PRIVILEGES` is object-kind-specific: for a table it means the table privilege set, for a function the function set, etc.
- `WITH GRANT OPTION` cannot be combined with a grant to `PUBLIC`.
- `argmode` ∈ {`IN`, `OUT`, `INOUT`, `VARIADIC`}.

**Example:**
```sql
CREATE USER joe PASSWORD '********';
GRANT ALL PRIVILEGES TO joe;
CREATE SCHEMA tpcds;
CREATE TABLE tpcds.reason (r_reason_sk INTEGER NOT NULL, r_reason_id CHAR(16) NOT NULL,
                           r_reason_desc VARCHAR(20));
REVOKE ALL PRIVILEGES FROM joe;
GRANT USAGE ON SCHEMA tpcds TO joe;
GRANT ALL PRIVILEGES ON tpcds.reason TO joe;
GRANT SELECT (r_reason_sk, r_reason_id, r_reason_desc), UPDATE (r_reason_desc) ON tpcds.reason TO joe;
GRANT SELECT (r_reason_sk, r_reason_id) ON tpcds.reason TO joe WITH GRANT OPTION;
GRANT CREATE, CONNECT ON DATABASE testdb TO joe WITH GRANT OPTION;
CREATE ROLE manager PASSWORD '********';
GRANT joe TO manager WITH ADMIN OPTION;
GRANT CREATE ANY TABLE TO manager WITH ADMIN OPTION;
```

## REVOKE

```sql
-- Revoke table/view privileges
REVOKE [ GRANT OPTION FOR ]
    { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | ALTER | DROP | COMMENT |
        INDEX | VACUUM } [, ...] | ALL [ PRIVILEGES ] }
    ON { [ TABLE ] table_name [, ...] | ALL TABLES IN SCHEMA schema_name [, ...] }
    FROM { [ GROUP ] role_name | PUBLIC } [, ...]
    [ CASCADE | RESTRICT ];

-- Revoke column-level privileges
REVOKE [ GRANT OPTION FOR ]
    { { { SELECT | INSERT | UPDATE | REFERENCES | COMMENT } ( column_name [, ...] ) } [, ...]
      | ALL [ PRIVILEGES ] ( column_name [, ...] ) }
    ON [ TABLE ] table_name [, ...]
    FROM { [ GROUP ] role_name | PUBLIC } [, ...]
    [ CASCADE | RESTRICT ];

-- Revoke sequence / database / domain / FDW / server / function / procedure /
-- language / schema / tablespace / type / directory / package / CMK / CEK privileges
-- (same privilege sets as GRANT, each preceded by `REVOKE [ GRANT OPTION FOR ]` and
--  terminated with `FROM { [GROUP] role_name | PUBLIC } [, ...] [ CASCADE | RESTRICT ];`)

-- Revoke role from role
REVOKE [ ADMIN OPTION FOR ] role_name [, ...]
    FROM role_name [, ...]
    [ CASCADE | RESTRICT ];

-- Revoke SYSADMIN
REVOKE ALL { PRIVILEGES | PRIVILEGE } FROM role_name;

-- Revoke ANY privileges
REVOKE [ ADMIN OPTION FOR ]
    { CREATE ANY TABLE | ... | DROP ANY TRIGGER } [, ...]
    FROM [ GROUP ] role_name [, ...];

-- Revoke DATABASE LINK / PUBLIC SYNONYM privileges
REVOKE { CREATE | ALTER | DROP } [ PUBLIC ] DATABASE LINK FROM role_name;
REVOKE { CREATE | DROP } PUBLIC SYNONYM FROM role_name;
```

**Parameters:**
- `GRANT OPTION FOR` — revoke only the grant-option, not the privilege itself.
- `ADMIN OPTION FOR` — revoke only the admin-option for role / `ANY` grants.
- `CASCADE` — also revoke from users who received the privilege via the grant-option.

**Example:**
```sql
GRANT SELECT ON tpcds.reason TO joe;
REVOKE SELECT ON TABLE tpcds.reason FROM joe;
GRANT CONNECT ON DATABASE testdb TO joe WITH GRANT OPTION;
REVOKE CONNECT ON DATABASE testdb FROM joe;
REVOKE CREATE ANY TABLE FROM jerry;
```

## ALTER DEFAULT PRIVILEGES

```sql
ALTER DEFAULT PRIVILEGES
    [ FOR { ROLE | USER } target_role [, ...] ]
    [ IN SCHEMA schema_name [, ...] ]
    abbreviated_grant_or_revoke;
```

`abbreviated_grant_or_revoke` is one of:

```sql
-- tables
GRANT { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | ALTER | DROP |
          COMMENT | INDEX | VACUUM } [, ...] | ALL [ PRIVILEGES ] }
    ON TABLES TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];
REVOKE [ GRANT OPTION FOR ] { ... | ALL [ PRIVILEGES ] } ON TABLES
    FROM { [ GROUP ] role_name | PUBLIC } [, ...] [ CASCADE | RESTRICT | CASCADE CONSTRAINTS ];

-- sequences
GRANT { { SELECT | UPDATE | USAGE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON SEQUENCES TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

-- functions
GRANT { { EXECUTE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON FUNCTIONS TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

-- types
GRANT { { USAGE | ALTER | DROP | COMMENT } [, ...] | ALL [ PRIVILEGES ] }
    ON TYPES TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];

-- client master keys / column encryption keys (GaussDB全密态)
GRANT { { USAGE | DROP } [, ...] | ALL [ PRIVILEGES ] }
    ON CLIENT_MASTER_KEYS TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];
GRANT { { USAGE | DROP } [, ...] | ALL [ PRIVILEGES ] }
    ON COLUMN_ENCRYPTION_KEYS TO { [ GROUP ] role_name | PUBLIC } [, ...] [ WITH GRANT OPTION ];
```

**Parameters:**
- `target_role` — role whose future-created objects get the default privilege. Omitting `FOR ROLE/USER` defaults to the current role/user.
- `schema_name` — `target_role` must hold `CREATE` on it.
- `role_name` — grantee/revokee role.

**Constraints:**
- Currently supports only tables, sequences, functions, types, client master keys, and column encryption keys as default-privilege targets.
- Only modifies default privileges for **future** objects; existing objects are unaffected.
- To clean up a deleted role's default-privilege records use `DROP OWNED BY`.

**Example:**
```sql
CREATE SCHEMA tpcds;
ALTER DEFAULT PRIVILEGES IN SCHEMA tpcds GRANT SELECT ON TABLES TO PUBLIC;
CREATE USER jack PASSWORD '********';
ALTER DEFAULT PRIVILEGES IN SCHEMA tpcds GRANT INSERT ON TABLES TO jack;
ALTER DEFAULT PRIVILEGES FOR ROLE jack IN SCHEMA tpcds GRANT INSERT ON TABLES TO jake;
ALTER DEFAULT PRIVILEGES IN SCHEMA tpcds REVOKE SELECT ON TABLES FROM PUBLIC;
```

## CREATE ROLE

```sql
CREATE ROLE role_name [ [ WITH ] option [ ... ] ]
    [ ENCRYPTED | UNENCRYPTED ] { PASSWORD | IDENTIFIED BY }
        { 'password' [ EXPIRED ] | DISABLE };

option:
    { SYSADMIN | NOSYSADMIN }
  | { MONADMIN | NOMONADMIN }
  | { OPRADMIN | NOOPRADMIN }
  | { POLADMIN | NOPOLADMIN }
  | { AUDITADMIN | NOAUDITADMIN }
  | { CREATEDB | NOCREATEDB }
  | { USEFT | NOUSEFT }
  | { CREATEROLE | NOCREATEROLE }
  | { INHERIT | NOINHERIT }
  | { LOGIN | NOLOGIN }
  | { REPLICATION | NOREPLICATION }
  | { PERSISTENCE | NOPERSISTENCE }
  | CONNECTION LIMIT connlimit
  | VALID BEGIN 'timestamp'
  | VALID UNTIL 'timestamp'
  | RESOURCE POOL 'respool'
  | USER GROUP 'groupuser'
  | PERM SPACE 'spacelimit'
  | TEMP SPACE 'tmpspacelimit'
  | SPILL SPACE 'spillspacelimit'
  | NODE GROUP logic_cluster_name
  | IN ROLE role_name [, ...]
  | IN GROUP role_name [, ...]
  | ROLE role_name [, ...]
  | ADMIN role_name [, ...]
  | USER role_name [, ...]
  | SYSID uid
  | DEFAULT TABLESPACE tablespace_name
  | PROFILE DEFAULT
  | PROFILE profile_name
  | PGUSER
```

**Parameters:**
- `role_name` — max 63 characters.
- `password` — must meet the complexity rules (see GaussDB-Specific Notes).
- `EXPIRED` — mark the password expired at creation (user can log in but cannot run queries until the password is changed).
- `DISABLE` — disable password login; the user can only authenticate via external auth (e.g. kerberos).
- `SYSADMIN`/`MONADMIN`/`OPRADMIN`/`POLADMIN`/`AUDITADMIN` — GaussDB-specific administrative role flags (default the `NO*` form).
- `CREATEDB`/`CREATEROLE`/`REPLICATION`/`LOGIN`/`INHERIT`/`PERSISTENCE` — standard flags.
- `CONNECTION LIMIT connlimit` — max concurrent connections.
- `VALID BEGIN`/`VALID UNTIL 'timestamp'` — password validity window.
- `RESOURCE POOL`/`USER GROUP`/`PERM|TEMP|SPILL SPACE`/`NODE GROUP` — GaussDB resource-control attributes.
- `IN ROLE`/`ROLE`/`ADMIN`/`USER role_name` — membership wiring.
- `PGUSER` — sets the PG-user attribute.

**Constraints:**
- `UNENCRYPTED` is forbidden in GaussDB; passwords are always stored encrypted.
- No `BYPASSRLS`/`NOBYPASSRLS` option exists.
- `POLADMIN` is the role attribute that authorizes managing RLS/masking/audit/resource-label/security-label policies.

**Example:**
```sql
CREATE ROLE app_role PASSWORD '********';
CREATE ROLE app_admin WITH SYSADMIN CREATEDB CREATEROLE LOGIN PASSWORD '********';
CREATE ROLE expired_role PASSWORD '********' EXPIRED;
```

## ALTER ROLE

```sql
-- Modify role attributes
ALTER ROLE role_name [ [ WITH ] option [ ... ] ];
-- option set is the same as CREATE ROLE, plus:
--   ACCOUNT { LOCK | UNLOCK }
--   [ ENCRYPTED | UNENCRYPTED ] PASSWORD { 'password' [EXPIRED] | DISABLE | EXPIRED }
--   [ ENCRYPTED | UNENCRYPTED ] IDENTIFIED BY { 'password' [ REPLACE 'old_password' | EXPIRED ] | DISABLE }

-- Rename
ALTER ROLE role_name RENAME TO new_name;

-- Account lock/unlock
ALTER ROLE role_name ACCOUNT { LOCK | UNLOCK };

-- Set / reset per-role session parameter
ALTER ROLE role_name [ IN DATABASE database_name ]
    SET configuration_parameter { { TO | = } { value | DEFAULT } | FROM CURRENT };
ALTER ROLE role_name [ IN DATABASE database_name ]
    RESET { configuration_parameter | ALL };
```

**Parameters:**
- `role_name` — existing role; quote if it contains uppercase letters.
- `ACCOUNT LOCK`/`UNLOCK` — forbid/permit login.
- `IN DATABASE database_name` — scope the parameter override to one database.
- `IDENTIFIED BY 'password' REPLACE 'old_password'` — change password given the correct current password (non-admin users).
- `PGUSER` — cannot be modified in the current version.

**Constraints:**
- Does not support `ALTER ROLE IN DATABASE` inside a PDB.
- Multi-node distributed deployments do not support renaming a role to `redisuser`.
- Only the initial user, system administrator, or a `CREATEROLE` user may modify another role's password; non-admin users changing their own password must supply the correct old password.

**Example:**
```sql
CREATE ROLE test_role PASSWORD '********';
ALTER ROLE test_role WITH LOGIN;
ALTER ROLE test_role IN DATABASE testdb1 SET search_path = DEFAULT;
ALTER ROLE test_role ACCOUNT LOCK;
ALTER ROLE test_role RENAME TO test_role2;
ALTER ROLE test_role2 SYSADMIN;
DROP ROLE test_role2;
```

## DROP ROLE

```sql
DROP ROLE [ IF EXISTS ] role_name [, ...];
```

**Parameters:**
- `IF EXISTS` — emit a notice instead of an error if the role is absent.
- `role_name` — role(s) to drop.

**Constraints:**
- Cannot drop a role that still owns objects or has privileges; remove them first (`DROP OWNED BY`, or revoke privileges, or drop the objects).
- `CASCADE` is **not** supported for `DROP ROLE` (unlike `DROP USER`).

**Example:**
```sql
CREATE ROLE role11 PASSWORD '********';
DROP ROLE IF EXISTS role11;          -- ok
DROP ROLE IF EXISTS role12;          -- NOTICE: role "role12" does not exist, skipping
```

## SET ROLE

```sql
-- Assume a role for the current session
SET [ SESSION | LOCAL ] ROLE role_name PASSWORD 'password';

-- Return to the session user identity
RESET ROLE;
```

**Parameters:**
- `SESSION` — affect the current session (default).
- `LOCAL` — effective only within the current transaction.
- `role_name` — must be an existing database user.
- `password` — the role's password (required).

**Constraints:**
- `SET ROLE` requires the role's password even if the caller is already a member of that role.
- `RESET ROLE` returns `CURRENT_USER` to the original session user.
- Privileges of the assumed role are subject to `INHERIT`/`NOINHERIT`; after `SET ROLE` the session-user privileges are suspended.

**Example:**
```sql
CREATE ROLE paul PASSWORD '********';
SET ROLE paul PASSWORD '********';
SELECT SESSION_USER, CURRENT_USER;   -- omm | paul
RESET ROLE;
DROP USER paul;
```

## CREATE USER

```sql
CREATE USER user_name [ [ WITH ] option [ ... ] ]
    [ ENCRYPTED | UNENCRYPTED ] { PASSWORD | IDENTIFIED BY }
        { 'password' [ EXPIRED ] | DISABLE };
-- option set is identical to CREATE ROLE
```

**Parameters:** same as `CREATE ROLE`; `user_name` max 63 characters. By convention a *user* carries `LOGIN`.

**Constraints:** same as `CREATE ROLE` (no `UNENCRYPTED`, no `BYPASSRLS`, password complexity enforced).

**Example:**
```sql
CREATE USER jim PASSWORD '********';
CREATE USER kim IDENTIFIED BY '********';
CREATE USER dim CREATEDB PASSWORD '********';
```

## ALTER USER

```sql
-- Modify user attributes (option set as ALTER ROLE, plus ACCOUNT LOCK|UNLOCK)
ALTER USER user_name [ [ WITH ] option [ ... ] ];

-- Rename
ALTER USER user_name RENAME TO new_name;

-- Set / reset per-user session parameter
ALTER USER user_name [ IN DATABASE database_name ]
    SET configuration_parameter { { TO | = } { value | DEFAULT } | FROM CURRENT };
ALTER USER user_name [ IN DATABASE database_name ]
    RESET { configuration_parameter | ALL };
```

**Parameters / Constraints:** same as `ALTER ROLE`. `PGUSER` cannot be modified.

**Example:**
```sql
CREATE USER jim PASSWORD '********';
ALTER USER jim IDENTIFIED BY '**********' REPLACE '********';
ALTER USER jim CREATEROLE;
ALTER USER jim IN DATABASE testdb1 SET enable_seqscan = on;
ALTER USER jim ACCOUNT LOCK;
ALTER USER jim ACCOUNT UNLOCK;
```

## DROP USER

```sql
DROP USER [ IF EXISTS ] user_name [, ...] [ CASCADE | RESTRICT ];
```

**Parameters:**
- `CASCADE` — drop objects owned by the user and revoke the user's privileges.
- `RESTRICT` (default) — refuse if the user owns objects or has privileges.

**Constraints:** unlike `DROP ROLE`, `DROP USER` accepts `CASCADE`/`RESTRICT`.

**Example:**
```sql
CREATE USER jim PASSWORD '********';
DROP USER IF EXISTS tom;     -- NOTICE: role "tom" does not exist, skipping
DROP USER jim CASCADE;
```

## CREATE ROW LEVEL SECURITY POLICY

```sql
CREATE [ ROW LEVEL SECURITY ] POLICY policy_name ON table_name
    [ AS { PERMISSIVE | RESTRICTIVE } ]
    [ FOR { ALL | SELECT | UPDATE | DELETE } ]
    [ TO { role_name | PUBLIC | CURRENT_USER | SESSION_USER } [, ...] ]
    USING ( using_expression );
```

**Parameters:**
- `policy_name` — unique on the same table.
- `table_name` — target table.
- `PERMISSIVE` (default) — policies of this kind are OR-combined; `RESTRICTIVE` policies are AND-combined. The effective filter is `(permissive_1 OR permissive_2 OR ...) AND (restrictive_1 AND restrictive_2 AND ...)`.
- `ALL` (default) / `SELECT` / `UPDATE` / `DELETE` — the command(s) the policy applies to.
- `role_name` — affected user; `PUBLIC` (default) means all users; `CURRENT_USER`/`SESSION_USER` supported.
- `using_expression` — boolean expression evaluated as a row filter; cannot contain aggregate, window, or subquery functions.

**Constraints:**
- A policy takes effect only after `ALTER TABLE table_name ENABLE ROW LEVEL SECURITY`.
- **sysadmin roles and the table owner bypass RLS**; use `ALTER TABLE ... FORCE ROW LEVEL SECURITY` to extend enforcement to the owner (sysadmin still bypasses).
- No `BYPASSRLS` role attribute exists.

**Example:**
```sql
CREATE USER alice PASSWORD '********';
CREATE USER bob   PASSWORD '********';
CREATE TABLE public.all_data(id int, role varchar(100), data varchar(100));
INSERT INTO all_data VALUES(1,'alice','alice data'),(2,'bob','bob data'),(3,'peter','peter data');
GRANT SELECT ON all_data TO alice, bob;
ALTER TABLE all_data ENABLE ROW LEVEL SECURITY;
CREATE ROW LEVEL SECURITY POLICY all_data_rls ON all_data USING (role = CURRENT_USER);
SET ROLE alice PASSWORD '********';
SELECT * FROM all_data;            -- only alice's row
RESET ROLE;
DROP ROW LEVEL SECURITY POLICY all_data_rls ON all_data;
DROP TABLE public.all_data;
DROP USER alice, bob;
```

### ENABLE / FORCE ROW LEVEL SECURITY (ALTER TABLE sub-clauses)

```sql
ALTER TABLE table_name ENABLE ROW LEVEL SECURITY;
ALTER TABLE table_name DISABLE ROW LEVEL SECURITY;
ALTER TABLE table_name FORCE ROW LEVEL SECURITY;
ALTER TABLE table_name NO FORCE ROW LEVEL SECURITY;
```

**Constraints:**
- `ENABLE ROW LEVEL SECURITY` is required for any `CREATE ROW LEVEL SECURITY POLICY` to take effect.
- `FORCE ROW LEVEL SECURITY` makes the owner subject to RLS; sysadmin still bypasses.

## ALTER ROW LEVEL SECURITY POLICY

```sql
-- Rename
ALTER [ ROW LEVEL SECURITY ] POLICY policy_name ON table_name
    RENAME TO new_policy_name;

-- Modify target users and/or expression
ALTER [ ROW LEVEL SECURITY ] POLICY policy_name ON table_name
    [ TO { role_name | PUBLIC } [, ...] ]
    [ USING ( using_expression ) ];
```

**Parameters:**
- `policy_name` / `table_name` — existing policy and table.
- `new_policy_name` — new name.
- `role_name` — `PUBLIC` means all users.

**Constraints:** table owner or member of `POLADMIN`/`SYSADMIN` required.

**Example:**
```sql
CREATE ROW LEVEL SECURITY POLICY all_data_rls ON all_data USING (role = CURRENT_USER);
ALTER ROW LEVEL SECURITY POLICY all_data_rls ON all_data RENAME TO all_data_new_rls;
ALTER ROW LEVEL SECURITY POLICY all_data_new_rls ON all_data TO alice, bob;
ALTER ROW LEVEL SECURITY POLICY all_data_new_rls ON all_data USING (id > 100 AND role = current_user);
DROP ROW LEVEL SECURITY POLICY all_data_new_rls ON all_data;
```

## DROP ROW LEVEL SECURITY POLICY

```sql
DROP [ ROW LEVEL SECURITY ] POLICY [ IF EXISTS ] policy_name ON table_name
    [ CASCADE | RESTRICT ];
```

**Constraints:** `CASCADE` and `RESTRICT` have the same effect for RLS policies.

**Example:**
```sql
CREATE ROW LEVEL SECURITY POLICY all_data_rls ON all_data USING (role = CURRENT_USER);
DROP ROW LEVEL SECURITY POLICY all_data_rls ON all_data;
```

## CREATE MASKING POLICY

```sql
CREATE MASKING POLICY policy_name masking_clause [, ...]
    [ policy_filter_clause ] [ ENABLE | DISABLE ];

masking_clause:
    masking_function ON LABEL ( label_name [, ...] )

masking_function:    -- exactly one of these 8 built-in functions
    { maskall | randommasking | creditcardmasking | basicemailmasking |
      fullemailmasking | shufflemasking | alldigitsmasking | regexpmasking }

policy_filter_clause:
    FILTER ON { FILTER_TYPE ( filter_value [, ...] ) } [, ...]

FILTER_TYPE:
    { APP | ROLES | IP }
```

**Parameters:**
- `policy_name` — unique, max 63 characters.
- `label_name` — a previously-created resource label (see CREATE RESOURCE LABEL).
- `masking_function` — one of the 8 built-in masking functions; supports `schema.function` notation for custom functions.
- `FILTER_TYPE` — `IP` (client IP), `ROLES` (database user), `APP` (application name).
- `filter_value` — IP address/CIDR, app name, or username.
- `ENABLE` (default) / `DISABLE`.

**Constraints:**
- A masking policy applies only to resources tagged via a resource label; you must create the label first.
- The 8 built-in masking functions are the only supported built-ins.
- An empty filter clause means the masking applies to all users.

**Example:**
```sql
CREATE TABLE tb_for_masking(idx int, col1 text, col2 text, col3 text);
INSERT INTO tb_for_masking VALUES(1,'9876543210','usr321usr','abc@huawei.com');
CREATE RESOURCE LABEL mask_lb1 ADD COLUMN(tb_for_masking.col1);
CREATE MASKING POLICY maskpol1 maskall ON LABEL(mask_lb1);
SELECT col1 FROM tb_for_masking;          -- masked
CREATE RESOURCE LABEL mask_lb2 ADD COLUMN(tb_for_masking.col2);
CREATE MASKING POLICY maskpol2 randommasking ON LABEL(mask_lb2) FILTER ON ROLES(app_user);
```

## ALTER MASKING POLICY

```sql
-- Comments
ALTER MASKING POLICY policy_name COMMENTS policy_comments;

-- Add / remove / modify masking actions
ALTER MASKING POLICY policy_name { ADD | REMOVE | MODIFY } masking_actions [, ...];
-- masking_actions:  masking_function ON LABEL(label_name [, ...])

-- Modify / drop filter
ALTER MASKING POLICY policy_name MODIFY ( filter_group_clause );
ALTER MASKING POLICY policy_name DROP FILTER;

-- Enable / disable
ALTER MASKING POLICY policy_name { ENABLE | DISABLE };

filter_group_clause:
    FILTER ON { ( FILTER_TYPE ( filter_value [, ...] ) ) [, ...] }
```

**Parameters:** `policy_name`, `masking_function` (one of the 8 built-ins), `label_name`, `FILTER_TYPE` ∈ {`IP`,`ROLES`,`APP`}, `policy_comments`.

**Constraints:** `POLADMIN`/`SYSADMIN` or the policy owner required.

**Example:**
```sql
ALTER MASKING POLICY maskpol1 COMMENTS 'masking policy for tb_for_masking.col1';
CREATE RESOURCE LABEL mask_lb2 ADD COLUMN(tb_for_masking.col2);
ALTER MASKING POLICY maskpol1 ADD randommasking ON LABEL(mask_lb2);
ALTER MASKING POLICY maskpol1 REMOVE randommasking ON LABEL(mask_lb2);
ALTER MASKING POLICY maskpol1 MODIFY (FILTER ON (ROLES(app_user)));
ALTER MASKING POLICY maskpol1 DROP FILTER;
ALTER MASKING POLICY maskpol1 DISABLE;
```

## DROP MASKING POLICY

```sql
DROP MASKING POLICY [ IF EXISTS ] policy_name;
```

**Example:**
```sql
DROP MASKING POLICY IF EXISTS maskpol1;
DROP MASKING POLICY IF EXISTS maskpol2, maskpol3;
```

## CREATE AUDIT POLICY

```sql
CREATE AUDIT POLICY [ IF NOT EXISTS ] policy_name
    { { privilege_audit_clause | access_audit_clause } [, ...]
      [ filter_group_clause ] [ ENABLE | DISABLE ] };

privilege_audit_clause:
    PRIVILEGES { DDL | ALL } [ ON LABEL ( resource_label_name [, ...] ) ]

access_audit_clause:
    ACCESS { DML | ALL } [ ON LABEL ( resource_label_name [, ...] ) ]

filter_group_clause:
    FILTER ON { FILTER_TYPE ( filter_value [, ...] ) } [, ...]

DDL:  { ALTER | ANALYZE | COMMENT | CREATE | DROP | GRANT | REVOKE | SET | SHOW }
DML:  { COPY | DEALLOCATE | DELETE | EXECUTE | REINDEX | INSERT |
        PREPARE | SELECT | TRUNCATE | UPDATE }
FILTER_TYPE:  { APP | ROLES | IP }
```

**Parameters:**
- `policy_name` — unique, max 63 characters.
- `resource_label_name` — a resource label scoping the audited operation to specific objects.
- `DDL` / `DML` — the enumeration above; `ALL` means all DDL or all DML respectively.
- `FILTER_TYPE` ∈ {`APP`, `ROLES`, `IP`}.
- `ENABLE` (default) / `DISABLE`.

**Constraints:**
- A privilege audit (`PRIVILEGES DDL`) and an access audit (`ACCESS DML`) can be combined in one policy.
- The DDL/DML keyword lists are fixed enumerations — only the listed operation names are valid.

**Example:**
```sql
CREATE AUDIT POLICY adt1 PRIVILEGES CREATE;
CREATE USER dev_audit PASSWORD '********';
CREATE TABLE tb_for_audit(col1 text, col2 text);
CREATE RESOURCE LABEL adt_lb0 ADD TABLE(public.tb_for_audit);
CREATE AUDIT POLICY adt2 PRIVILEGES CREATE ON LABEL(adt_lb0) FILTER ON ROLES(dev_audit);
CREATE AUDIT POLICY adt3 ACCESS SELECT ON LABEL(adt_lb0), INSERT ON LABEL(adt_lb0), DELETE
    FILTER ON ROLES(dev_audit), APP(gsql), IP('10.20.30.40','127.0.0.0/24');
DROP AUDIT POLICY adt3;
```

## ALTER AUDIT POLICY

```sql
-- Add / remove audit types
ALTER AUDIT POLICY [ IF EXISTS ] policy_name
    { ADD | REMOVE } { [ privilege_audit_clause ] [ access_audit_clause ] };

-- Modify filter
ALTER AUDIT POLICY [ IF EXISTS ] policy_name MODIFY ( filter_group_clause );

-- Drop filter
ALTER AUDIT POLICY [ IF EXISTS ] policy_name DROP FILTER;

-- Comments
ALTER AUDIT POLICY [ IF EXISTS ] policy_name COMMENTS policy_comments;

-- Enable / disable
ALTER AUDIT POLICY [ IF EXISTS ] policy_name { ENABLE | DISABLE };
```

`privilege_audit_clause` / `access_audit_clause` / `filter_group_clause` are as in CREATE AUDIT POLICY.

**Example:**
```sql
CREATE AUDIT POLICY adt1 PRIVILEGES CREATE;
ALTER AUDIT POLICY adt1 ADD PRIVILEGES (DROP);
ALTER AUDIT POLICY adt1 REMOVE PRIVILEGES (DROP);
ALTER AUDIT POLICY adt1 COMMENTS 'adt1_comments';
ALTER AUDIT POLICY adt1 MODIFY (FILTER ON (ROLES(bob_audit)));
ALTER AUDIT POLICY adt1 DROP FILTER;
ALTER AUDIT POLICY adt1 DISABLE;
DROP AUDIT POLICY adt1;
```

## DROP AUDIT POLICY

```sql
DROP AUDIT POLICY [ IF EXISTS ] policy_name [, ...];
```

**Example:**
```sql
DROP AUDIT POLICY IF EXISTS adt1;
```

## CREATE RESOURCE LABEL

```sql
CREATE RESOURCE LABEL [ IF NOT EXISTS ] label_name ADD label_item_list [, ...];

label_item_list:
    resource_type ( resource_path [, ...] )

resource_type:
    { TABLE | COLUMN | SCHEMA | VIEW | FUNCTION }
```

**Parameters:**
- `IF NOT EXISTS` — issue a notice instead of an error if the label already exists.
- `label_name` — max 63 characters.
- `resource_type` — `TABLE`, `COLUMN`, `SCHEMA`, `VIEW`, or `FUNCTION`.
- `resource_path` — schema-qualified path, e.g. `public.tb.col1` for a column.

**Constraints:** a resource label is the attachment point for masking and audit policies.

**Example:**
```sql
CREATE TABLE tb_for_label(col1 text, col2 text);
CREATE RESOURCE LABEL IF NOT EXISTS table_label  ADD TABLE(public.tb_for_label);
CREATE RESOURCE LABEL IF NOT EXISTS column_label ADD COLUMN(public.tb_for_label.col1);
CREATE SCHEMA schema_for_label;
CREATE RESOURCE LABEL IF NOT EXISTS schema_label ADD SCHEMA(schema_for_label);
CREATE VIEW view_for_label AS SELECT 1;
CREATE RESOURCE LABEL IF NOT EXISTS view_label ADD VIEW(view_for_label);
```

## ALTER RESOURCE LABEL

```sql
ALTER RESOURCE LABEL label_name { ADD | REMOVE } label_item_list [, ...];

label_item_list:
    resource_type ( resource_path [, ...] )

resource_type:
    { TABLE | COLUMN | SCHEMA | VIEW | FUNCTION }
```

**Example:**
```sql
CREATE RESOURCE LABEL table_label ADD COLUMN(table_for_label.col1);
ALTER RESOURCE LABEL table_label ADD COLUMN(table_for_label.col2);
ALTER RESOURCE LABEL table_label REMOVE COLUMN(table_for_label.col1);
```

## DROP RESOURCE LABEL

```sql
DROP RESOURCE LABEL [ IF EXISTS ] label_name [, ...];
```

**Example:**
```sql
DROP RESOURCE LABEL IF EXISTS table_label, column_label;
```

## CREATE SECURITY LABEL

```sql
CREATE SECURITY LABEL label_name 'label_content';
```

**Parameters:**
- `label_name` — unique within the database, max 63 characters.
- `label_content` — format `level:scope`, e.g. `'L1:G4'`, `'L1:G2,G4'`, `'L3:G1-G5'`.
  - Level: `Li`, `1 ≤ i ≤ 1024` (e.g. `L1` < `L3`).
  - Scope: `Gi`, `1 ≤ i ≤ 1024`; ranges allowed: `G2-G5` = `{G2,G3,G4,G5}`.
  - Separated by a colon.

**Example:**
```sql
CREATE SECURITY LABEL sec_label  'L1:G4';
CREATE SECURITY LABEL sec_label1 'L1:G2,G4';
CREATE SECURITY LABEL sec_label2 'L3:G1-G5';
```

## SECURITY LABEL ON

```sql
SECURITY LABEL ON { ROLE | USER | TABLE | COLUMN } objname
    IS { 'label_name' | NULL };
```

**Parameters:**
- `objname` — for `ROLE`/`USER`: the role/user name; for `TABLE`: a table in the current visible schema; for `COLUMN`: `table.column` in the current visible schema.
- `label_name` — a previously-created security label.
- `NULL` — remove the security label from the object.

**Example:**
```sql
CREATE SECURITY LABEL sec_label 'L1:G4';
CREATE TABLE tbl(c1 int, c2 int);
CREATE USER bob WITH PASSWORD '********';
SECURITY LABEL ON ROLE   bob     IS 'sec_label';
SECURITY LABEL ON TABLE  tbl     IS 'sec_label';
SECURITY LABEL ON COLUMN tbl.c1  IS 'sec_label';
SECURITY LABEL ON ROLE   bob     IS NULL;
SECURITY LABEL ON TABLE  tbl     IS NULL;
SECURITY LABEL ON COLUMN tbl.c1  IS NULL;
```

## DROP SECURITY LABEL

```sql
DROP SECURITY LABEL label_name;
```

**Constraints:** the label must exist in the current database.

**Example:**
```sql
CREATE SECURITY LABEL sec_label 'L1:G4';
DROP SECURITY LABEL sec_label;
```

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\gaussdb-sql-guide-2026.md`
- 7.12.7.3  ALTER AUDIT POLICY
- 7.12.7.7  ALTER DEFAULT PRIVILEGES
- 7.12.7.18 ALTER MASKING POLICY
- 7.12.7.24 ALTER RESOURCE LABEL
- 7.12.7.26 ALTER ROLE
- 7.12.7.27 ALTER ROW LEVEL SECURITY POLICY
- 7.12.7.41 ALTER USER
- 7.12.9.11 CREATE AUDIT POLICY
- 7.12.9.29 CREATE MASKING POLICY
- 7.12.9.37 CREATE RESOURCE LABEL
- 7.12.9.39 CREATE ROLE
- 7.12.9.40 CREATE ROW LEVEL SECURITY POLICY
- 7.12.9.43 CREATE SECURITY LABEL
- 7.12.9.56 CREATE USER
- 7.12.10.22 DROP MASKING POLICY
- 7.12.10.30 DROP RESOURCE LABEL
- 7.12.10.32 DROP ROLE
- 7.12.10.33 DROP ROW LEVEL SECURITY POLICY
- 7.12.10.36 DROP SECURITY LABEL
- 7.12.10.45 DROP USER
- 7.12.13.1 GRANT
- 7.12.18.9 REVOKE
- 7.12.19.2 SECURITY LABEL ON
- 7.12.19.7 SET ROLE

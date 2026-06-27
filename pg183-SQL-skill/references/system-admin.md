# System Administration Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-altersystem.html

---

## ALTER SYSTEM

**Purpose**: Change a server configuration parameter across the entire database cluster

### Synopsis
```sql
ALTER SYSTEM SET configuration_parameter { TO | = } { value [, ...] | DEFAULT }
ALTER SYSTEM RESET configuration_parameter
ALTER SYSTEM RESET ALL
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `configuration_parameter` | Name of a settable configuration parameter (see Chapter 19) |
| `value` | New value: string constant, identifier, number, or comma-separated list. Non-number/non-identifier values must be quoted. `DEFAULT` removes the entry |
| `RESET configuration_parameter` | Remove a single parameter entry from `postgresql.auto.conf`, restoring `postgresql.conf` value |
| `RESET ALL` | Remove all configuration entries stored via `ALTER SYSTEM` |

### Key Constraints
- **Privilege**: Only superusers, and users granted `ALTER SYSTEM` privilege on the parameter, may execute it. (The `ALTER SYSTEM` privilege on individual parameters is grantable; see `has_parameter_privilege`.)
- **Persistence**: Writes the setting to `postgresql.auto.conf` (not `postgresql.conf`). Settings in `postgresql.auto.conf` override `postgresql.conf`.
- **Effect timing**: Takes effect after the next configuration reload (`pg_reload_conf()`, `pg_ctl reload`, or `SIGHUP`). Parameters that can only be changed at server start require a **full server restart**.
- **Not transactional**: Acts directly on the file system and **cannot be rolled back**; therefore it is **not allowed inside a transaction block or function**.
- **Excluded parameters**: Cannot set `data_directory`, `allow_alter_system`, nor any parameter not allowed in `postgresql.conf` (e.g., preset options).
- **`allow_alter_system = off`**: Disables the command (returns an error). This is **not a security feature** — a superuser can still edit `postgresql.auto.conf` directly via OS-level access. Intended only to prevent well-intentioned misuse in externally managed configurations.
- **RESET behavior**: `SET ... = DEFAULT` and `RESET` remove the entry from `postgresql.auto.conf`, so the effective value reverts to whatever is in `postgresql.conf`. `RESET ALL` clears every `ALTER SYSTEM`-stored entry.
- PostgreSQL extension (not standard SQL).

### Examples
```sql
-- Set wal_level (effective after reload; some params need restart)
ALTER SYSTEM SET wal_level = replica;

-- Undo, restoring the postgresql.conf value
ALTER SYSTEM RESET wal_level;

-- Clear all ALTER SYSTEM-stored settings
ALTER SYSTEM RESET ALL;
```

### Testing Notes
- For SQLancer privilege/role factors: `ALTER SYSTEM` is one of the grantable privileges (`ALTER SYSTEM` privilege on a configuration parameter). Test role-based denial: a non-superuser without the grant should receive a permission error. See `testing/factors/privilege-role.md`.
- Transaction-block rejection is a useful negative-test target: wrapping `ALTER SYSTEM` in `BEGIN ... ; ALTER SYSTEM ...; COMMIT` must error.

---

## REASSIGN OWNED

**Purpose**: Change the ownership of database objects owned by a database role to another role

### Synopsis
```sql
REASSIGN OWNED BY { old_role | CURRENT_ROLE | CURRENT_USER | SESSION_USER } [, ...]
    TO { new_role | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `old_role` | Name of a role whose owned objects will be reassigned. Ownership of all objects in the current database **and of all shared objects** (databases, tablespaces) owned by this role is moved to `new_role` |
| `new_role` | The role that becomes the new owner of the affected objects |
| `CURRENT_ROLE` / `CURRENT_USER` / `SESSION_USER` | Resolves to the corresponding current role keyword |

### Key Constraints
- **Scope**: Reassigns ownership of objects **within the current database** plus **shared objects** (databases, tablespaces). It does **not** affect objects in other databases — to fully migrate a role's objects, run this command in **each** database that contains objects owned by the role.
- **Privilege**: Requires **membership in both the source role(s) and the target role**.
- **Privileges not touched**: Does **not** affect privileges granted to `old_role` on objects it does **not** own. Likewise does not affect default privileges created with `ALTER DEFAULT PRIVILEGES`. Use `DROP OWNED` to revoke such privileges.
- **Shared objects**: Databases and tablespaces owned by the old role are reassigned (ownership transferred), **not dropped**.
- **Typical use**: Preparing for `DROP ROLE` — transfer ownership instead of destroying objects.
- PostgreSQL extension (not standard SQL).

### Examples
```sql
-- Move everything owned by role 'legacy' to role 'successor' (run in each DB)
REASSIGN OWNED BY legacy TO successor;

-- Reassign multiple source roles at once
REASSIGN OWNED BY r1, r2, r3 TO r_new;
```

### Testing Notes
- Cross-database scope is a key factor: reassigning in DB A leaves DB B objects still owned by `old_role`. SQLancer privilege/role tests should verify ownership transfer via `pg_shdepend` / `information_schema` owner columns. See `testing/factors/privilege-role.md`.
- Membership requirement: a role without membership in source or target should error with a privilege violation.

---

## DROP OWNED

**Purpose**: Remove database objects owned by a database role, and revoke privileges granted to that role

### Synopsis
```sql
DROP OWNED BY { name | CURRENT_ROLE | CURRENT_USER | SESSION_USER } [, ...]
    [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of a role whose objects will be dropped and whose privileges will be revoked |
| `CASCADE` | Automatically drop objects that depend on affected objects, and in turn all objects depending on those (Section 5.15). May recurse to objects owned by **other** users |
| `RESTRICT` | Refuse to drop if other database objects depend on an affected object. This is the **default** |

### Key Constraints
- **Scope**: Drops all objects **within the current database** owned by the specified role(s). Any privileges granted to the given roles on objects in the current database **or on shared objects** (databases, tablespaces, configuration parameters) are also **revoked**.
- **Current database only**: Does not affect objects in other databases — run in **each** database that contains objects owned by a role slated for removal.
- **Shared objects not dropped**: Databases and tablespaces owned by the role are **not removed** by `DROP OWNED` (their ownership is also not reassigned by this command; use `REASSIGN OWNED` for that).
- **CASCADE behavior**: Recursively drops dependent objects, which can reach objects owned by **other** roles — use with caution.
- **Privileges vs. ownership**: Unlike `REASSIGN OWNED`, `DROP OWNED` also revokes privileges the role was granted on objects it does **not** own, and removes the role's `ALTER DEFAULT PRIVILEGES` entries.
- **Typical use**: The standard preparation step before `DROP ROLE`. Often paired with `REASSIGN OWNED` (reassign valuable objects, then `DROP OWNED` to clear remaining objects + privileges, then `DROP ROLE`).
- PostgreSQL extension (not standard SQL).

### Examples
```sql
-- Drop all objects owned by 'oldrole' and revoke its privileges (default RESTRICT)
DROP OWNED BY oldrole;

-- Cascade to dependent objects (may affect other owners' objects)
DROP OWNED BY oldrole CASCADE;

-- Prepare for DROP ROLE: reassign valuable objects, then drop the rest + privileges
REASSIGN OWNED BY oldrole TO newowner;
DROP OWNED BY oldrole;
DROP ROLE oldrole;
```

### Testing Notes
- RESTRICT (default) must error when a foreign-key or view dependency exists on an object owned by the target role; CASCADE must remove the dependents. Good SQLancer dependency/DDL test target.
- Shared-object privilege revocation (e.g., `CONNECT` on a database, `CREATE` on a tablespace) should be verified via `information_schema` / `pg_shdepend`. See `testing/factors/privilege-role.md`.

---

## See Also

- `DROP ROLE` — removes a role; `REASSIGN OWNED` and `DROP OWNED` are the standard precursors.
- `ALTER DEFAULT PRIVILEGES` — default privilege entries; only `DROP OWNED` clears them.
- `SET`, `SHOW` — runtime parameter access (vs. `ALTER SYSTEM` for cluster-wide defaults).
- `pg_shdepend` — system catalog tracking shared-object dependencies used by these commands.
- Section 21.4 of the PostgreSQL documentation for the role-removal workflow.

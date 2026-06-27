# Session & Environment Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-<cmd>.html

---

## SET

**Purpose**: Change a run-time configuration parameter for the current session

### Synopsis
```sql
SET [ SESSION | LOCAL ] configuration_parameter { TO | = } { value | 'value' | DEFAULT }
SET [ SESSION | LOCAL ] TIME ZONE { value | 'value' | LOCAL | DEFAULT }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `SESSION` | Takes effect for current session (default if neither SESSION nor LOCAL) |
| `LOCAL` | Takes effect only for current transaction; after COMMIT/ROLLBACK session-level setting resumes. Outside a transaction block emits a warning and has no effect |
| `configuration_parameter` | Name of a settable run-time parameter (see Chapter 19) |
| `value` | New value: string constant, identifier, number, or comma-separated list. `DEFAULT` resets to default |
| `TIME ZONE` | Special syntax alias for `SET timezone TO 'value'`; allows flexible time-zone specs |

#### Special SET-only parameters
| Parameter | Description |
|-----------|-------------|
| `SCHEMA` | `SET SCHEMA 'value'` is alias for `SET search_path TO value` (single schema only) |
| `NAMES` | `SET NAMES 'value'` is alias for `SET client_encoding TO value` |
| `SEED` | Sets internal seed for `random()`; floating-point between -1 and 1 |
| `TIME ZONE` | Allows `'America/Los_Angeles'`, `-7` (numeric offset), `INTERVAL '-08:00' HOUR TO MINUTE`, `LOCAL`, `DEFAULT` |

### Key Constraints
- SET only affects the value used by the current session; it is not cluster-wide.
- If SET (or SET SESSION) is issued within a transaction that is later aborted, the effects disappear on rollback. Once the surrounding transaction is committed, the effects persist until end of session unless overridden.
- SET LOCAL lasts only till end of current transaction, whether committed or not. SET followed by SET LOCAL in one transaction: LOCAL value seen until end of transaction, then SET value takes effect after commit.
- Effects of SET/SET LOCAL are also canceled by rolling back to a savepoint earlier than the command.
- SET LOCAL used inside a function with a SET option for the same variable: effects disappear at function exit (caller's value restored). A regular SET overrides any surrounding function's SET option.
- Some parameters can only be changed by superusers or users granted SET privilege on that parameter; some cannot be changed after server/session start. Parameters that require server restart or `ALTER SYSTEM` cannot be set via SET (e.g., `shared_buffers`, `max_connections`).
- SET TIME ZONE extends the SQL standard (which allows only numeric offsets) with more flexible specifications. All other SET features are PostgreSQL extensions.
- Time zone abbreviations are not supported by SET (use full zone names).
- Equivalent functionality: `set_config()` function, or `UPDATE pg_settings`.

### Examples
```sql
-- Set schema search path
SET search_path TO my_schema, public;

-- Set date style to traditional POSTGRES with day-before-month input
SET datestyle TO postgres, dmy;

-- Set time zone for Berkeley, California
SET TIME ZONE 'America/Los_Angeles';

-- Set time zone for Italy
SET TIME ZONE 'Europe/Rome';

-- Numeric offset (7 hours west of UTC, equivalent to PDT)
SET TIME ZONE -7;

-- Reset to default
SET timezone TO DEFAULT;
```

---

## RESET

**Purpose**: Restore a run-time parameter to its default value

### Synopsis
```sql
RESET configuration_parameter
RESET ALL
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `configuration_parameter` | Name of a settable run-time parameter (Chapter 19 / SET reference page) |
| `ALL` | Reset all settable run-time parameters to default values |

### Key Constraints
- RESET is an alternative spelling for `SET configuration_parameter TO DEFAULT`.
- The default value is defined as the value the parameter would have had if no SET had ever been issued in the current session. The actual source may be a compiled-in default, the configuration file, command-line options, or per-database/per-user default settings.
- Subtly different from "the value at session start": if the value came from the configuration file, it resets to whatever the config file specifies now (not the session-start value).
- Transactional behavior is the same as SET: effects undone by transaction rollback.
- RESET is a PostgreSQL extension (not in the SQL standard).

### Examples
```sql
-- Reset timezone to default
RESET timezone;

-- Reset all settable parameters
RESET ALL;
```

---

## SHOW

**Purpose**: Display the current value of a run-time parameter

### Synopsis
```sql
SHOW name
SHOW ALL
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of a run-time parameter (Chapter 19 / SET reference page) |
| `ALL` | Show values of all configuration parameters, with descriptions |

#### Show-only parameters (cannot be SET)
| Parameter | Description |
|-----------|-------------|
| `SERVER_VERSION` | Server's version number |
| `SERVER_ENCODING` | Server-side character set encoding (determined at database creation time; show-only) |
| `IS_SUPERUSER` | True if the current role has superuser privileges |

### Key Constraints
- Parameters can be set via SET, `postgresql.conf`, `PGOPTIONS` env var (libpq-based apps), or command-line flags at server start.
- Equivalent output available from `current_setting()` function and the `pg_settings` system view.
- Some parameters are show-only (e.g., `SERVER_VERSION`, `SERVER_ENCODING`, `IS_SUPERUSER`) because they reflect immutable server state.

### Examples
```sql
-- Show current DateStyle
SHOW DateStyle;
--  ISO, MDY

-- Show current geqo setting
SHOW geqo;
--  on

-- Show all settings
SHOW ALL;
```

---

## SET ROLE

**Purpose**: Set the current user identifier of the current session

### Synopsis
```sql
SET [ SESSION | LOCAL ] ROLE role_name
SET [ SESSION | LOCAL ] ROLE NONE
RESET ROLE
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `role_name` | Target role name (identifier or string literal). After SET ROLE, permission checks treat the named role as the originally-logged-in user |
| `NONE` | Sets current user identifier to the current session user identifier (`session_user`) |
| `RESET ROLE` | Sets current user identifier to the connection-time setting (command-line options, ALTER ROLE, or ALTER DATABASE); if none, falls back to session user identifier |
| `SESSION` | Takes effect for current session (default) |
| `LOCAL` | Takes effect only for current transaction |

### Key Constraints
- The current session user must have the `SET` option for the specified `role_name`, directly or indirectly via a chain of memberships with the SET option. A superuser may select any role.
- SET ROLE affects `current_user` but does **not** change `session_user` (the authenticated login user). Contrast with SET SESSION AUTHORIZATION which changes both.
- SET ROLE and SET SESSION AUTHORIZATION are exceptions: permission checks for those two commands continue to use the current session user and the initial session user (the authenticated user) respectively.
- Can either add or restrict privileges depending on grant options (`WITH INHERIT TRUE/FALSE`, `WITH SET TRUE/FALSE`):
  - If session user has memberships `WITH INHERIT TRUE`, it auto-inherits those privileges; SET ROLE effectively drops all privileges except those the target role directly possesses or inherits.
  - If granted `WITH INHERIT FALSE`, the granted role's privileges are not accessible by default; `WITH SET TRUE` allows SET ROLE to acquire them.
  - If granted `WITH INHERIT FALSE, SET FALSE`, the role's privileges cannot be exercised with or without SET ROLE.
- SET SESSION AUTHORIZATION determines which roles are allowable for later SET ROLE commands; changing roles with SET ROLE does **not** change the set of roles allowed to a later SET ROLE.
- SET ROLE does **not** process session variables from the role's ALTER ROLE settings (that only happens at login).
- SET ROLE cannot be used within a SECURITY DEFINER function.
- PostgreSQL allows identifier syntax (`rolename`); SQL standard requires a string literal. SQL disallows this command during a transaction; PostgreSQL does not. SESSION/LOCAL modifiers and RESET syntax are PostgreSQL extensions.

### RLS Interaction (testing/rls.md)
- Row Security Policies evaluate against `current_user` (or the invoking role). Because SET ROLE changes `current_user` without changing `session_user`, it can alter which RLS policies apply and whether the table owner / `BYPASSRLS` attribute is in effect.
- Switching to a role without `BYPASSRLS` can expose the session to RLS restrictions that the original superuser/table-owner role bypassed; this is the standard mechanism for testing RLS as an unprivileged user.
- `RESET ROLE` restores the connection-time role and its RLS posture.

### Examples
```sql
SELECT SESSION_USER, CURRENT_USER;
--  session_user | current_user
--  --------------+--------------
--  peter         | peter

SET ROLE 'paul';

SELECT SESSION_USER, CURRENT_USER;
--  session_user | current_user
--  --------------+--------------
--  peter         | paul

RESET ROLE;
```

---

## SET SESSION AUTHORIZATION

**Purpose**: Set the session user identifier and the current user identifier of the current session

### Synopsis
```sql
SET [ SESSION | LOCAL ] SESSION AUTHORIZATION user_name
SET [ SESSION | LOCAL ] SESSION AUTHORIZATION DEFAULT
RESET SESSION AUTHORIZATION
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `user_name` | Target user name (identifier or string literal). Sets both session user and current user to this name |
| `DEFAULT` | Reset both session and current user identifiers to the originally authenticated user name |
| `RESET SESSION AUTHORIZATION` | Same as DEFAULT form |
| `SESSION` | Takes effect for current session (default) |
| `LOCAL` | Takes effect only for current transaction |

### Key Constraints
- The session user identifier can be changed **only if the initial session user (the authenticated user) has superuser privilege**. Otherwise, the command is accepted only if it specifies the authenticated user name (i.e., a non-superuser can only "set" to themselves).
- Unlike SET ROLE, this command changes **both** `session_user` and `current_user`. The session user identifier is initially the (possibly authenticated) user name from the client; the current user identifier is normally equal to session user but may change in SECURITY DEFINER functions or via SET ROLE.
- The current user identifier is relevant for permission checking.
- Useful for temporarily becoming an unprivileged user and later switching back to superuser.
- SET SESSION AUTHORIZATION determines which roles are allowable for later SET ROLE commands.
- Cannot be used within a SECURITY DEFINER function.
- The DEFAULT and RESET forms can be executed by any user (they reset to the originally authenticated user).
- SQL standard allows some other expressions in place of the literal `user_name` (not practically important). PostgreSQL allows identifier syntax (SQL does not). SQL disallows this command during a transaction; PostgreSQL does not. SESSION/LOCAL modifiers and RESET syntax are PostgreSQL extensions. Privileges to execute are implementation-defined by the standard.

### Examples
```sql
SELECT SESSION_USER, CURRENT_USER;
--  session_user | current_user
--  --------------+--------------
--  peter         | peter

SET SESSION AUTHORIZATION 'paul';

SELECT SESSION_USER, CURRENT_USER;
--  session_user | current_user
--  --------------+--------------
--  paul          | paul

RESET SESSION AUTHORIZATION;
```

---

## LISTEN

**Purpose**: Register the current session as a listener on a notification channel

### Synopsis
```sql
LISTEN channel
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `channel` | Name of a notification channel (any identifier) |

### Key Constraints
- LISTEN registers the current session as a listener on the named notification channel. If already registered, nothing is done.
- Whenever `NOTIFY channel` is invoked (by this session or another connected to the same database), all sessions currently listening on that channel are notified, and each notifies its connected client application.
- LISTEN takes effect at **transaction commit**. If LISTEN (or UNLISTEN) is executed within a transaction that later rolls back, the set of notification channels being listened to is unchanged.
- A transaction that has executed LISTEN **cannot be prepared for two-phase commit** (`PREPARE TRANSACTION`).
- Race condition on first setup: the newly listening session receives all events committed after an instant during the transaction's commit step, which is slightly later than any database state the transaction could have observed in queries. Recommended pattern: first execute (and commit!) LISTEN, then in a new transaction inspect database state, then rely on notifications for subsequent changes.
- A session's listen registrations are automatically cleared when the session ends. Use UNLISTEN to unregister earlier.
- Client-side detection depends on the API: with libpq, issue LISTEN as ordinary SQL, then periodically call `PQnotifies`.
- No LISTEN statement in the SQL standard.

### Examples
```sql
LISTEN virtual;
NOTIFY virtual;
-- Asynchronous notification "virtual" received from server process with PID 8448.
```

---

## NOTIFY

**Purpose**: Generate a notification event with an optional payload to listening clients

### Synopsis
```sql
NOTIFY channel [ , payload ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `channel` | Name of the notification channel to be signaled (any identifier) |
| `payload` | "Payload" string to communicate with the notification. Must be a simple string literal. In default config must be shorter than 8000 bytes |

### Key Constraints
- Sends a notification event together with an optional payload string to each client application that has previously executed `LISTEN channel` for the specified channel in the current database. Notifications are visible to all users.
- The information passed to the client includes: the notification channel name, the notifying session's server process PID, and the payload string (empty string if not specified).
- NOTIFY interacts with SQL transactions in important ways:
  - If NOTIFY is executed inside a transaction, the notify events are **not delivered until and unless the transaction is committed**. If the transaction is aborted, NOTIFY has no effect.
  - If a listening session receives a notification signal while it is within a transaction, the notification event is **not delivered to its connected client until just after the transaction completes** (committed or aborted). Notification events are only delivered between transactions.
  - Applications using NOTIFY for real-time signaling should keep their transactions short.
- If the same channel name is signaled multiple times with **identical payload strings within the same transaction**, only one instance of the notification event is delivered to listeners. Notifications with distinct payload strings are always delivered as distinct. Notifications from different transactions are never folded together.
- NOTIFY guarantees notifications from the same transaction are delivered in the order they were sent; messages from different transactions are delivered in the order the transactions committed.
- A common pattern: a client executing NOTIFY may be listening on the same channel and get its own notification back. This can be detected by comparing the notifying session's server PID with one's own session PID.
- There is a queue holding notifications sent but not yet processed by all listening sessions. If it becomes full, transactions calling NOTIFY fail at commit. The queue is large (8GB standard) but no cleanup can occur if a session executes LISTEN and then enters a very long transaction. Once half full, warnings appear in the log. Use `pg_notification_queue_usage()` to check the fraction occupied.
- A transaction that has executed NOTIFY **cannot be prepared for two-phase commit**.
- The function `pg_notify(text, text)` is easier to use when channel name/payload are non-constant.
- No NOTIFY statement in the SQL standard.

### Examples
```sql
LISTEN virtual;
NOTIFY virtual;
-- Asynchronous notification "virtual" received from server process with PID 8448.

NOTIFY virtual, 'This is the payload';
-- Asynchronous notification "virtual" with payload "This is the payload" received from server process with PID 8448.

-- Using pg_notify() for dynamic channel/payload
LISTEN foo;
SELECT pg_notify('fo' || 'o', 'pay' || 'load');
-- Asynchronous notification "foo" with payload "payload" received from server process with PID 14728.
```

---

## UNLISTEN

**Purpose**: Stop listening for a notification

### Synopsis
```sql
UNLISTEN { channel | * }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `channel` | Name of the notification channel to stop listening to |
| `*` | Wildcard: cancel all listener registrations for the current session |

### Key Constraints
- UNLISTEN removes an existing registration for NOTIFY events on the named channel for the current session. The wildcard `*` cancels all listener registrations for the current session.
- You can unlisten something you were not listening for; no warning or error will appear.
- At the end of each session, `UNLISTEN *` is automatically executed.
- Like LISTEN, UNLISTEN takes effect at transaction commit; if executed within a transaction that later rolls back, the set of channels being listened to is unchanged.
- A transaction that has executed UNLISTEN **cannot be prepared for two-phase commit**.
- No UNLISTEN command in the SQL standard.

### Examples
```sql
LISTEN virtual;
NOTIFY virtual;
-- Asynchronous notification "virtual" received from server process with PID 8448.

UNLISTEN virtual;
NOTIFY virtual;  -- no NOTIFY event is received

-- Cancel all listener registrations for this session
UNLISTEN *;
```

---

## DISCARD

**Purpose**: Discard internal session state associated with a database session

### Synopsis
```sql
DISCARD { ALL | PLANS | SEQUENCES | TEMPORARY | TEMP }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `PLANS` | Releases all cached query plans, forcing re-planning next time the associated prepared statement is used |
| `SEQUENCES` | Discards all cached sequence-related state, including `currval()`/`lastval()` information and any preallocated sequence values not yet returned by `nextval()` |
| `TEMPORARY` or `TEMP` | Drops all temporary tables created in the current session |
| `ALL` | Releases all temporary resources and resets the session to its initial state. Subsumes all other variants plus additional state |

### Key Constraints
- DISCARD releases internal resources associated with a database session; useful for partially or fully resetting the session's state.
- `DISCARD ALL` is currently equivalent to executing the following sequence:
  ```sql
  CLOSE ALL;
  SET SESSION AUTHORIZATION DEFAULT;
  RESET ALL;
  DEALLOCATE ALL;
  UNLISTEN *;
  SELECT pg_advisory_unlock_all();
  DISCARD PLANS;
  DISCARD TEMP;
  DISCARD SEQUENCES;
  ```
- `DISCARD ALL` **cannot be executed inside a transaction block**.
- DISCARD is a PostgreSQL extension (not in the SQL standard).

### Examples
```sql
-- Discard cached query plans only
DISCARD PLANS;

-- Discard cached sequence state
DISCARD SEQUENCES;

-- Drop all temporary tables
DISCARD TEMP;

-- Full session reset
DISCARD ALL;
```

---

## LOAD

**Purpose**: Load a shared library file into the PostgreSQL server's address space

### Synopsis
```sql
LOAD 'filename'
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `filename` | Shared library file name. Typically a bare file name sought in the server's library search path (`dynamic_library_path`), or a full path. The platform's standard shared library extension may be omitted |

### Key Constraints
- Loads a shared library file into the PostgreSQL server's address space. If the file has been loaded already, the command does nothing.
- Shared library files containing C functions are automatically loaded whenever one of their functions is called. Therefore an explicit LOAD is usually only needed to load a library that modifies server behavior through "hooks" rather than providing a set of functions.
- Non-superusers can only apply LOAD to library files located in `$libdir/plugins/` — the specified filename must begin with exactly that string. (It is the database administrator's responsibility to ensure only "safe" libraries are installed there.)
- Superusers can load from arbitrary paths (subject to `dynamic_library_path` resolution).
- LOAD is a PostgreSQL extension.

### Examples
```sql
-- Load a library by bare name (sought in dynamic_library_path)
LOAD 'my_plugin';

-- Load from $libdir/plugins (non-superuser allowed)
LOAD '$libdir/plugins/safe_hook';

-- Load from a full path (superuser only)
LOAD '/usr/local/pgsql/lib/custom_hook';
```

---

## Locale & Encoding Interplay (testing/factors/locale-encoding.md)

Several session parameters govern locale, encoding, and text-search behavior. These are set via `SET` / `RESET` and inspected via `SHOW`, and they interact with the locale/encoding test matrix:

| Parameter | Scope | Notes |
|-----------|-------|-------|
| `lc_messages` | Session | Language of server messages. Settable per session; affects log and client-facing error text. Pair with `testing/factors/locale-encoding.md` to verify error-message assertions across locales |
| `lc_monetary` / `lc_numeric` / `lc_time` | Session | Locale for money/number/date formatting in server-side functions |
| `client_encoding` | Session | Encoding the server uses to communicate with the client. `SET NAMES 'value'` is an alias. Must be compatible with the client's actual encoding; mismatch corrupts non-ASCII data |
| `server_encoding` | Show-only | Determined at database creation time; cannot be SET — verify with `SHOW SERVER_ENCODING` |
| `default_text_search_config` | Session | Default text-search configuration used by `to_tsvector`/`to_tsquery` without an explicit config argument. Changing it alters stemming/dictionary behavior for full-text tests |
| `DateStyle` | Session | Date input/output convention, e.g. `postgres, dmy` vs `ISO, MDY` |
| `timezone` | Session | Session time zone; `SET TIME ZONE` is the special-syntax alias. Affects `timestamptz` display and literal interpretation |

### Key Constraints
- Locale parameters (`lc_messages`, `lc_monetary`, etc.) can be changed per session only if the named locale was built into the cluster at `initdb` time; otherwise SET fails. The available locales are a build-time property captured in `testing/factors/locale-encoding.md`.
- `server_encoding` and `SERVER_VERSION` are immutable for the life of the database and can only be shown, not set.
- `client_encoding` must be a valid server-side encoding; setting it to an encoding the server cannot transcode to/from the server encoding raises an error.

### Examples
```sql
-- Switch server messages to German for locale-aware testing
SET lc_messages TO 'de_DE.UTF-8';
SHOW lc_messages;

-- Set client encoding for a UTF-8 client
SET client_encoding TO 'UTF8';
-- equivalent:
SET NAMES 'UTF8';

-- Use a French text-search configuration
SET default_text_search_config TO 'pg_catalog.french';
SHOW default_text_search_config;

-- Inspect immutable server encoding
SHOW SERVER_ENCODING;

-- Reset to defaults
RESET lc_messages;
RESET default_text_search_config;
```

---

## See Also

- SET CONSTRAINTS, SET TRANSACTION (see `transaction-control.md`)
- Chapter 19: Server Configuration (run-time parameters)
- `pg_settings` system view, `set_config()` / `current_setting()` functions
- `pg_notify(text, text)` function, `pg_notification_queue_usage()`
- CREATE FUNCTION (SET options, SECURITY DEFINER)
- `testing/rls.md` (SET ROLE RLS interaction)
- `testing/factors/locale-encoding.md` (locale/encoding parameters)

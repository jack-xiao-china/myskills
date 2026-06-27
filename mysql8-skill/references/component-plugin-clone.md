# MySQL 8.4 Component, Plugin, Loadable Function, and Clone Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.7.4, 15.7.5

## Table of Contents
- [15.7.4 Component, Plugin, and Loadable Function Statements](#15-7-4-component-plugin-and-loadable-function-statements)
  - [15.7.4.1 CREATE FUNCTION (Loadable)](#15-7-4-1-create-function-loadable)
  - [15.7.4.2 DROP FUNCTION (Loadable)](#15-7-4-2-drop-function-loadable)
  - [15.7.4.3 INSTALL COMPONENT](#15-7-4-3-install-component)
  - [15.7.4.4 INSTALL PLUGIN](#15-7-4-4-install-plugin)
  - [15.7.4.5 UNINSTALL COMPONENT](#15-7-4-5-uninstall-component)
  - [15.7.4.6 UNINSTALL PLUGIN](#15-7-4-6-uninstall-plugin)
- [15.7.5 CLONE Statement](#15-7-5-clone-statement)

---

## 15.7.4 Component, Plugin, and Loadable Function Statements

### 15.7.4.1 CREATE FUNCTION (Loadable)

```sql
CREATE [AGGREGATE] FUNCTION [IF NOT EXISTS] function_name
    RETURNS {STRING|INTEGER|REAL|DECIMAL}
    SONAME shared_library_name;
```

Loads a **loadable function** (UDF) from a shared library, extending MySQL with a new function that works like a native built-in function (e.g. `ABS()`, `CONCAT()`).

**Options:**
- `AGGREGATE`: signifies the function is an aggregate (group) function, working like `SUM()` or `COUNT()`
- `IF NOT EXISTS`: prevents an error if a loadable function with the same name already exists; does **not** prevent an error if a built-in function has the same name
- `function_name`: name used in SQL statements to invoke the function
- `RETURNS {STRING|INTEGER|REAL|DECIMAL}`: return type. `DECIMAL` is legal but currently returns string values and should be written like `STRING` functions
- `SONAME shared_library_name`: base name of the shared library file implementing the function; the file must be in the plugin directory (`plugin_dir` system variable), without platform suffix (`.so` / `.dll` / `.dylib`)

**Constraints:**
- Requires the **INSERT** privilege for the `mysql` system schema (adds a row to `mysql.func`)
- Also registers the function in the Performance Schema `user_defined_functions` table
- Distinct from the **stored function** `CREATE FUNCTION` (Chapter 15.1.17) — this statement has `SONAME` and no body; a stored function has a `BEGIN ... END` body and no `SONAME`
- During normal startup, the server loads functions registered in `mysql.func`; with `--skip-grant-tables`, registered functions are **not** loaded
- To upgrade the shared library: `DROP FUNCTION` first, replace the library, then `CREATE FUNCTION` again. Replacing the library before `DROP FUNCTION` may cause the server to shut down unexpectedly
- `IF NOT EXISTS` is also supported for the stored-function form of `CREATE FUNCTION`

**Example:**
```sql
CREATE FUNCTION myudf RETURNS STRING SONAME 'myudf.so';

CREATE AGGREGATE FUNCTION myagg RETURNS INTEGER SONAME 'myagg.so';

CREATE FUNCTION IF NOT EXISTS myudf RETURNS STRING SONAME 'myudf.so';
```

---

### 15.7.4.2 DROP FUNCTION (Loadable)

```sql
DROP FUNCTION [IF EXISTS] function_name;
```

Drops a **loadable function** registered by `CREATE FUNCTION ... SONAME`.

**Options:**
- `IF EXISTS`: avoid an error if the function does not exist
- `function_name`: name of the loadable function to drop

**Constraints:**
- Requires the **DELETE** privilege for the `mysql` system schema (removes the row from `mysql.func`)
- Also removes the function from the Performance Schema `user_defined_functions` table
- Cannot drop a loadable function installed **automatically** by a component or plugin — such functions are dropped automatically when the owning component/plugin is uninstalled
- Because `DROP FUNCTION` removes the `mysql.func` row, the server does not load the function on subsequent restarts
- Distinct from the stored-function `DROP FUNCTION` (Chapter 15.1.29), which drops a stored function
- To upgrade a shared library: `DROP FUNCTION` first, then replace the library, then `CREATE FUNCTION` (reverse order risks server shutdown)

**Example:**
```sql
DROP FUNCTION myudf;

DROP FUNCTION IF EXISTS myudf;
```

---

### 15.7.4.3 INSTALL COMPONENT

```sql
INSTALL COMPONENT component_name [, component_name] ...
    [SET variable = expr [, variable = expr] ...];

variable:
    {GLOBAL | @@GLOBAL.} [component_prefix.]system_var_name
  | {PERSIST | @@PERSIST.} [component_prefix.]system_var_name
```

Installs one or more server **components**, which become active immediately. A component provides services available to the server and other components.

**Options:**
- `component_name`: a URN beginning with `file://` indicating the base name of the component library file in the `plugin_dir` directory. Component names do **not** include platform suffixes (`.so`, `.dll`)
- `SET` clause: set component system variables at install time. Applies values only to components in this statement, not to future installations
  - `GLOBAL` / `@@GLOBAL.` — set globally (default if prefix omitted)
  - `PERSIST` / `@@PERSIST.` — persist to `mysqld-auto.cnf`; silently executes `SET PERSIST_ONLY` after loading but before updating `mysql.component`
  - `component_prefix.` — variable name prefix; unnecessary when installing a single component
  - Works for all variable types including read-only variables, without a server restart
  - A value set via `INSTALL COMPONENT ... SET` takes precedence over conflicting command-line / option-file values

**Constraints:**
- Requires the **INSERT** privilege for the `mysql.component` system table (adds a registration row)
- A loader service adds installed components to `mysql.component`; on subsequent restarts, listed components are loaded automatically — **even with `--skip-grant-tables`**
- The `SET` clause accepts only valid variable names of the component being installed; invalid names emit an error
- Subqueries, stored functions, and aggregate functions are **not** permitted in the value expression
- If any error occurs (bad component name, already installed, initialization failure, unsatisfied service dependency), the statement fails and has **no effect**
- Service dependency error example: `ERROR 3527 (HY000): Cannot satisfy dependency for service 'component_a' required by 'component_b'.` — install dependent components together or in dependency order
- **Keyring components**: do **not** use `INSTALL COMPONENT`; configure keyring component loading via a manifest file (Section 8.4.4.2)
- Boolean variable handling differs from the command line: `SET` clause treats `11` as true; command line treats `11` as false (not `ON` or `1`)

**Examples:**
```sql
INSTALL COMPONENT 'file://component1', 'file://component2';

INSTALL COMPONENT 'file://component1', 'file://component2'
    SET GLOBAL component1.var1 = 12 + 3, PERSIST component2.var2 = 'strings';

-- Single component: no prefix needed
INSTALL COMPONENT 'file://component1' SET var1 = 5;
```

---

### 15.7.4.4 INSTALL PLUGIN

```sql
INSTALL PLUGIN plugin_name SONAME 'shared_library_name';
```

Installs a server **plugin** from a shared library.

**Options:**
- `plugin_name`: name of the plugin as defined in the plugin descriptor structure in the library file. Not case-sensitive; for maximal compatibility, limit to ASCII letters, digits, and underscore
- `SONAME 'shared_library_name'`: name of the shared library **including** the file extension (e.g. `libmyplugin.so`, `libmyplugin.dll`, `libmyplugin.dylib`); the library must be directly in the `plugin_dir` directory, not a subdirectory

**Constraints:**
- Requires the **INSERT** privilege for the `mysql.plugin` system table (adds a registration row)
- `INSTALL PLUGIN` loads and initializes the plugin code immediately (runs the plugin's initialization function); on shutdown the deinitialization function runs
- Registered in `mysql.plugin`; on subsequent normal startups the server loads and initializes listed plugins. With `--skip-grant-tables`, registered plugins are **not** loaded (use `--plugin-load` for a single startup in that mode)
- A plugin library can contain multiple plugins — issue a separate `INSTALL PLUGIN` for each, all naming the same library
- `INSTALL PLUGIN` causes the server to re-read option (`my.cnf`) files as during startup, so the plugin picks up relevant options (a `loose` prefix lets you add plugin options before loading)
- To reinstall a recompiled library: either `UNINSTALL PLUGIN` each plugin, replace the file, then `INSTALL PLUGIN` each (no server stop); or stop the server, replace the file, restart
- Distinct from `INSTALL COMPONENT`: plugins use `SONAME 'lib.so'` (with extension) and `mysql.plugin`; components use URNs `file://...` (no extension) and `mysql.component`
- In MySQL 8.4, the **plugin** infrastructure is the older mechanism; the preferred, modern extension mechanism is the **component** infrastructure. Existing plugins remain supported, but new server extensions should be implemented as components where possible
- To see installed plugins: `SHOW PLUGINS` or query `INFORMATION_SCHEMA.PLUGINS`

**Example:**
```sql
INSTALL PLUGIN myplugin SONAME 'libmyplugin.so';

-- Multiple plugins from one library: separate statements
INSTALL PLUGIN p1 SONAME 'libmulti.so';
INSTALL PLUGIN p2 SONAME 'libmulti.so';
```

---

### 15.7.4.5 UNINSTALL COMPONENT

```sql
UNINSTALL COMPONENT component_name [, component_name] ...;
```

Deactivates and uninstalls one or more components. Complement of `INSTALL COMPONENT`.

**Options:**
- `component_name`: URN of the component (same `file://...` form as `INSTALL COMPONENT`, no platform suffix)

**Constraints:**
- Requires the **DELETE** privilege for the `mysql.component` system table (removes the registration row)
- Does **not** undo persisted variables, including those persisted via `INSTALL COMPONENT ... SET PERSIST`
- If any error occurs (bad name, not installed, or cannot uninstall because other installed components depend on it), the statement fails and has **no effect**
- A loader service removes uninstalled components from `mysql.component`; they are not loaded on subsequent restarts
- **Keyring components**: this statement has **no effect** — keyring components are loaded via a manifest file and cannot be uninstalled (Section 8.4.4.2)

**Example:**
```sql
UNINSTALL COMPONENT 'file://component1', 'file://component2';
```

---

### 15.7.4.6 UNINSTALL PLUGIN

```sql
UNINSTALL PLUGIN plugin_name;
```

Removes an installed server plugin. Complement of `INSTALL PLUGIN`.

**Options:**
- `plugin_name`: name of a plugin listed in the `mysql.plugin` table

**Constraints:**
- Requires the **DELETE** privilege for the `mysql.plugin` system table (removes the registration row)
- The server executes the plugin's deinitialization function and removes the `mysql.plugin` row, so subsequent restarts do not load the plugin
- Does **not** remove the plugin's shared library file from disk
- Cannot uninstall a plugin if any table that uses it is **open**
- Uninstalling a plugin associated with a `FULLTEXT` index (via `WITH PARSER`) makes the table unusable — it cannot even be opened, so the index cannot be dropped afterward. If you care about the table contents, dump it with `mysqldump` and remove the `WITH PARSER` clause before reloading; if you do not care, `DROP TABLE` works even with the plugin missing
- To reinstall: `UNINSTALL PLUGIN`, replace the library file, `INSTALL PLUGIN` again (or stop the server, replace the file, restart)

**Example:**
```sql
UNINSTALL PLUGIN myplugin;
```

---

## 15.7.5 CLONE Statement

### CLONE

```sql
CLONE clone_action;

clone_action: {
    LOCAL DATA DIRECTORY [=] 'clone_dir';
  | INSTANCE FROM 'user'@'host':port
      IDENTIFIED BY 'password'
      [DATA DIRECTORY [=] 'clone_dir']
      [REQUIRE [NO] SSL]
}
```

Clones data locally or from a remote MySQL server instance. The **clone plugin** must be installed (Section 7.6.7).

**Forms:**

**1. CLONE LOCAL DATA DIRECTORY** — clones data from the local MySQL data directory to a directory on the same server/node where the MySQL instance runs.
- `'clone_dir'`: full path of the local target directory. An **absolute path** is required
- The specified directory must **not** exist, but the specified path must be an existent path
- The MySQL server must have the necessary write access to create the directory

**2. CLONE INSTANCE FROM** — clones data from a remote donor MySQL instance to the recipient where the operation was initiated.
- `'user'@'host':port` — the clone user on the donor, the donor hostname, and the donor port
  - `host`: IPv6 address format is **not** supported (use an alias to an IPv6 address); an IPv4 address can be used as-is
  - `port`: the donor MySQL port. The X Protocol port (`mysqlx_port`) is **not** supported; connecting through MySQL Router is **not** supported
- `IDENTIFIED BY 'password'` — password of the clone user on the donor
- `DATA DIRECTORY [=] 'clone_dir'` (optional) — specifies a directory on the recipient for the cloned data when you do **not** want to remove existing data in the recipient data directory. An absolute path is required and the directory must not exist; the server must have write access to create it
- `REQUIRE [NO] SSL` (optional) — explicitly requires or forbids an encrypted connection for transferring cloned data
  - Without an SSL clause: clone attempts an encrypted connection by default, falling back to an insecure connection if the secure attempt fails
  - An error is returned if the explicit requirement cannot be satisfied
  - A secure connection is **always required** when cloning encrypted data, regardless of this clause

**Behavior without DATA DIRECTORY (remote clone):**
- A cloning operation removes existing data in the recipient data directory, replaces it with the cloned data, and **automatically restarts the server** afterward

**Constraints (prerequisites and privileges):**
- The clone plugin must be installed on the recipient (and, for remote clone, on the donor)
- **CLONE LOCAL DATA DIRECTORY**: the user executing the statement requires the **BACKUP_ADMIN** privilege (global, `ON *.*`)
- **CLONE INSTANCE FROM (remote)**:
  - On the **donor**: the clone user requires the **BACKUP_ADMIN** privilege to access and transfer data
  - On the **recipient**: the clone user requires the **CLONE_ADMIN** privilege to replace recipient data, clean up, and restart. `CLONE_ADMIN` implicitly includes `BACKUP_ADMIN` and `SHUTDOWN`
- Grant examples:
  - `GRANT BACKUP_ADMIN ON *.* TO 'clone_user';` (local and donor)
  - `GRANT CLONE_ADMIN ON *.* TO 'recipient_clone_user'@'...';` (recipient)
- The clone user on the donor must also be allowed to connect from the recipient host (standard account-host matching)

**Note on CLONE syntax scope:** The MySQL 8.4 `CLONE` statement grammar defines only the `LOCAL DATA DIRECTORY` and `INSTANCE FROM ... IDENTIFIED BY 'password' [REQUIRE [NO] SSL` forms. There is no separate `CLONE ... PUBLIC KEY` clause; public-key / password authentication for the donor connection is governed by the clone plugin's SSL configuration and the standard account credentials above, not by a dedicated `PUBLIC KEY` keyword in the `CLONE` syntax.

**Examples:**
```sql
-- Local clone to a specific directory
CLONE LOCAL DATA DIRECTORY = '/clone_data/clone1';

-- Remote clone replacing recipient data (auto-restarts the server)
CLONE INSTANCE FROM 'clone_user'@'donor.example.com':3306
    IDENTIFIED BY 'password';

-- Remote clone to a specific directory (keeps existing recipient data)
CLONE INSTANCE FROM 'clone_user'@'donor.example.com':3306
    IDENTIFIED BY 'password'
    DATA DIRECTORY = '/clone_data/from_donor';

-- Remote clone requiring SSL
CLONE INSTANCE FROM 'clone_user'@'donor.example.com':3306
    IDENTIFIED BY 'password'
    REQUIRE SSL;

-- Remote clone forbidding SSL
CLONE INSTANCE FROM 'clone_user'@'donor.example.com':3306
    IDENTIFIED BY 'password'
    REQUIRE NO SSL;
```

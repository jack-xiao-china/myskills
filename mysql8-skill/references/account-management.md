---
name: account-management
description: MySQL 8.4 SQL Statements - Account Management (Chapter 15.7.1)
type: reference
---

# MySQL 8.4 Account Management Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.7.1

---

## Table of Contents
- [15.7.1.1 ALTER USER](#15711-alter-user)
- [15.7.1.2 CREATE ROLE](#15712-create-role)
- [15.7.1.3 CREATE USER](#15713-create-user)
- [15.7.1.4 DROP ROLE](#15714-drop-role)
- [15.7.1.5 DROP USER](#15715-drop-user)
- [15.7.1.6 GRANT](#15716-grant)
- [15.7.1.7 RENAME USER](#15717-rename-user)
- [15.7.1.8 REVOKE](#15718-revoke)
- [15.7.1.9 SET DEFAULT ROLE](#15719-set-default-role)
- [15.7.1.10 SET PASSWORD](#157110-set-password)
- [15.7.1.11 SET ROLE](#157111-set-role)

---

## 15.7.1.1 ALTER USER

### ALTER USER

```sql
ALTER USER [IF EXISTS]
    user [auth_option] [, user [auth_option]] ...
    [REQUIRE {NONE | tls_option [[AND] tls_option] ...}]
    [WITH resource_option [resource_option] ...]
    [password_option | lock_option] ...

ALTER USER [IF EXISTS]
    USER() user_func_auth_option

ALTER USER [IF EXISTS]
    user DEFAULT ROLE {NONE | ALL | role [, role] ...}

auth_option: {
    IDENTIFIED BY 'auth_string'
      [REPLACE 'current_auth_string'] [RETAIN CURRENT PASSWORD]
  | IDENTIFIED BY RANDOM PASSWORD
      [REPLACE 'current_auth_string'] [RETAIN CURRENT PASSWORD]
  | IDENTIFIED WITH auth_plugin
  | IDENTIFIED WITH auth_plugin BY 'auth_string'
      [REPLACE 'current_auth_string'] [RETAIN CURRENT PASSWORD]
  | IDENTIFIED WITH auth_plugin BY RANDOM PASSWORD
      [REPLACE 'current_auth_string'] [RETAIN CURRENT PASSWORD]
  | IDENTIFIED WITH auth_plugin AS 'auth_string'
  | DISCARD OLD PASSWORD
  | ADD factor factor_auth_option [ADD factor factor_auth_option]
  | MODIFY factor factor_auth_option [MODIFY factor factor_auth_option]
  | DROP factor [DROP factor]
}

tls_option: {
    SSL | X509
  | CIPHER 'cipher' | ISSUER 'issuer' | SUBJECT 'subject'
}

resource_option: {
    MAX_QUERIES_PER_HOUR count
  | MAX_UPDATES_PER_HOUR count
  | MAX_CONNECTIONS_PER_HOUR count
  | MAX_USER_CONNECTIONS count
}

password_option: {
    PASSWORD EXPIRE [DEFAULT | NEVER | INTERVAL N DAY]
  | PASSWORD HISTORY {DEFAULT | N}
  | PASSWORD REUSE INTERVAL {DEFAULT | N DAY}
  | PASSWORD REQUIRE CURRENT [DEFAULT | OPTIONAL]
  | FAILED_LOGIN_ATTEMPTS N
  | PASSWORD_LOCK_TIME {N | UNBOUNDED}
}

lock_option: { ACCOUNT LOCK | ACCOUNT UNLOCK }

factor: {2 | 3} FACTOR
```

**参数/选项:**
- `IF EXISTS`: 对不存在的用户产生 warning 而非 error
- `auth_option`: 设置认证插件/凭证；`BY 'auth_string'` 传明文给插件哈希；`BY RANDOM PASSWORD` 服务端生成随机密码并返回明文结果集；`AS 'auth_string'` 直接存储（假定已按插件格式哈希）；`IDENTIFIED WITH auth_plugin`（不带凭证）会清空凭证并标记密码过期
- `REPLACE 'current_auth_string'`: 密码验证，仅当修改当前用户自身密码时可指定
- `RETAIN CURRENT PASSWORD` / `DISCARD OLD PASSWORD`: 双密码（主/副）管理；需 `APPLICATION_PASSWORD_ADMIN`（自己）或 `CREATE USER`（所有账户）
- `ADD/MODIFY/DROP factor`: 多因子认证（2FA/3FA）因子操作；factor 为 `2 FACTOR` 或 `3 FACTOR`
- `DEFAULT ROLE`: 等价于 SET DEFAULT ROLE，但仅限单用户；可指定 `CURRENT_USER`
- `REQUIRE`: SSL/TLS 选项；`NONE` 无要求、`SSL` 强制加密、`X509` 需有效证书、`ISSUER/SUBJECT/CIPHER` 可组合（AND 可选）
- `WITH resource_option`: 资源限制；count=0 表示无限制
- `PASSWORD EXPIRE`: 立即过期；`DEFAULT` 用全局策略；`NEVER`；`INTERVAL N DAY`
- `PASSWORD HISTORY {DEFAULT|N}`: 按次数限制复用
- `PASSWORD REUSE INTERVAL {DEFAULT|N DAY}`: 按时间限制复用
- `PASSWORD REQUIRE CURRENT [DEFAULT|OPTIONAL]`: 修改密码是否需提供当前密码
- `FAILED_LOGIN_ATTEMPTS N` / `PASSWORD_LOCK_TIME {N|UNBOUNDED}`: 失败登录跟踪与临时锁定（两者均非 0 才生效）
- `ACCOUNT LOCK` / `ACCOUNT UNLOCK`: 账户锁定/解锁；UNLOCK 可解除因失败登录过多导致的临时锁定
- `COMMENT 'comment_string'` / `ATTRIBUTE 'json_object'`: 用户注释/属性，二者不可同句使用；ATTRIBUTE 用 JSON_MERGE_PATCH 语义合并

**约束/注意:**
- 通常需全局 `CREATE USER` 权限或 mysql 系统库的 `UPDATE` 权限；任何非匿名账户可改自身密码
- 设置他人默认角色需 `CREATE USER` 或 mysql.default_roles 的 `UPDATE`；设自身默认角色无特殊权限（角色须已授予）
- `read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- `authentication_policy` 系统变量约束认证相关子句（持有 `AUTHENTICATION_POLICY_ADMIN` 可豁免）
- 修改无密码认证账户需 `PASSWORDLESS_USER_ADMIN`
- 主机名部分省略时默认为 `'%'`；可用 `CURRENT_USER`/`CURRENT_USER()` 指代当前会话账户
- 同类多个选项以最后一个为准
- 成功时写入二进制日志（含所有命名用户，即使 IF EXISTS 中不存在的用户）；MFA 语句除 `INITIATE REGISTRATION` 外均写入
- 明文密码可能进入服务器日志或客户端历史文件，参见 Passwords and Logging

**示例:**
```sql
-- 改密并立即过期
ALTER USER 'jeffrey'@'localhost'
    IDENTIFIED BY 'new_password' PASSWORD EXPIRE;

-- 指定插件 + 密码过期策略 + 失败登录锁定
ALTER USER 'jeffrey'@'localhost'
    IDENTIFIED WITH caching_sha2_password BY 'new_password'
    PASSWORD EXPIRE INTERVAL 180 DAY
    FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LOCK_TIME 2;

-- 锁定/解锁
ALTER USER 'jeffrey'@'localhost' ACCOUNT LOCK;
ALTER USER 'jeffrey'@'localhost' ACCOUNT UNLOCK;

-- SSL 要求 + 资源限制
ALTER USER 'jeffrey'@'localhost'
    REQUIRE SSL WITH MAX_CONNECTIONS_PER_HOUR 20;

-- 多账户：部分按账户、部分全局
ALTER USER
    'jeffrey'@'localhost' IDENTIFIED BY 'jeffrey_new_password',
    'jeanne'@'localhost',
    'josh'@'localhost' IDENTIFIED BY 'josh_new_password'
    REPLACE 'josh_current_password' RETAIN CURRENT PASSWORD
    REQUIRE SSL WITH MAX_USER_CONNECTIONS 2 PASSWORD HISTORY 5;

-- 丢弃副密码
ALTER USER 'josh'@'localhost' DISCARD OLD PASSWORD;

-- 设置默认角色
ALTER USER 'joe'@'10.0.0.1' DEFAULT ROLE administrator, developer;

-- 修改用户属性
ALTER USER 'bill'@'localhost' ATTRIBUTE '{"baz": "faz", "foo": "moo"}';
ALTER USER 'bill'@'localhost' COMMENT 'Something about Bill';
```

---

## 15.7.1.2 CREATE ROLE

### CREATE ROLE

```sql
CREATE ROLE [IF NOT EXISTS] role [, role] ...
```

**参数/选项:**
- `IF NOT EXISTS`: 对已存在角色产生 warning 而非 error
- `role`: 角色名，格式见 Specifying Role Names；主机名部分省略时默认为 `'%'`

**约束/注意:**
- 需全局 `CREATE ROLE` 或 `CREATE USER` 权限
- `read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- 新建角色处于锁定状态、无密码、使用默认认证插件（可用 ALTER USER 修改）
- 角色本质上是特权集合；可视为不带 LOGIN 的用户
- 原子性：全部成功或全部回滚
- 成功时写入二进制日志（含所有命名角色，含 IF NOT EXISTS 中已存在的）

**示例:**
```sql
CREATE ROLE 'admin', 'developer';
CREATE ROLE 'webapp'@'localhost';
```

---

## 15.7.1.3 CREATE USER

### CREATE USER

```sql
CREATE USER [IF NOT EXISTS]
    user [auth_option] [, user [auth_option]] ...
    [DEFAULT ROLE role [, role] ...]
    [REQUIRE {NONE | tls_option [[AND] tls_option] ...}]
    [WITH resource_option [resource_option] ...]
    [password_option | lock_option] ...
    [COMMENT 'comment_string' | ATTRIBUTE 'json_object']

auth_option: {
    IDENTIFIED BY 'auth_string' [AND 2fa_auth_option]
  | IDENTIFIED BY RANDOM PASSWORD [AND 2fa_auth_option]
  | IDENTIFIED WITH auth_plugin [AND 2fa_auth_option]
  | IDENTIFIED WITH auth_plugin BY 'auth_string' [AND 2fa_auth_option]
  | IDENTIFIED WITH auth_plugin BY RANDOM PASSWORD [AND 2fa_auth_option]
  | IDENTIFIED WITH auth_plugin AS 'auth_string' [AND 2fa_auth_option]
  | IDENTIFIED WITH auth_plugin [initial_auth_option]
}

-- 多因子认证链：2fa_auth_option 后可跟 3fa_auth_option
initial_auth_option: {
    INITIAL AUTHENTICATION IDENTIFIED BY {RANDOM PASSWORD | 'auth_string'}
  | INITIAL AUTHENTICATION IDENTIFIED WITH auth_plugin AS 'auth_string'
}

tls_option:   { SSL | X509 | CIPHER 'cipher' | ISSUER 'issuer' | SUBJECT 'subject' }
resource_option: { MAX_QUERIES_PER_HOUR count | MAX_UPDATES_PER_HOUR count
                 | MAX_CONNECTIONS_PER_HOUR count | MAX_USER_CONNECTIONS count }
password_option:  { PASSWORD EXPIRE [DEFAULT|NEVER|INTERVAL N DAY]
                 | PASSWORD HISTORY {DEFAULT|N}
                 | PASSWORD REUSE INTERVAL {DEFAULT|N DAY}
                 | PASSWORD REQUIRE CURRENT [DEFAULT|OPTIONAL]
                 | FAILED_LOGIN_ATTEMPTS N
                 | PASSWORD_LOCK_TIME {N|UNBOUNDED} }
lock_option:      { ACCOUNT LOCK | ACCOUNT UNLOCK }
```

**参数/选项:**
- `IF NOT EXISTS`: 对已存在用户产生 warning 而非 error
- `auth_option`: 与 ALTER USER 同义；支持最多三因子认证（1FA/2FA/3FA），用 `AND` 链接
- `DEFAULT ROLE`: 连接认证或 SET ROLE DEFAULT 时激活的角色；角色须在执行时已存在并已授予（否则报 ER_USER_DOES_NOT_EXIST，用户不创建）
- `REQUIRE`: SSL/TLS 选项；默认 `NONE`
- `WITH resource_option`: 资源限制，默认无限制
- `password_option`: 密码管理策略，默认 `PASSWORD EXPIRE DEFAULT / PASSWORD HISTORY DEFAULT / PASSWORD REUSE INTERVAL DEFAULT / PASSWORD REQUIRE CURRENT DEFAULT`，失败登录跟踪关闭
- `ACCOUNT LOCK` / `ACCOUNT UNLOCK`: 默认 UNLOCK
- `COMMENT 'comment_string'`: 用户注释（内部存为 ATTRIBUTE 中 comment 键）
- `ATTRIBUTE 'json_object'`: 用户属性 JSON 对象；与 COMMENT 不可同句使用
- `INITIAL AUTHENTICATION`: 为 WebAuthn 无密码认证配置临时认证

**约束/注意:**
- 需全局 `CREATE USER` 权限或 mysql 系统库的 `INSERT` 权限
- `read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- `authentication_policy` 约束认证子句（`AUTHENTICATION_POLICY_ADMIN` 豁免）；创建无密码认证账户需 `PASSWORDLESS_USER_ADMIN`
- 若待创建账户名是某存储对象的 DEFINER（将"领养"孤立对象），语句失败；需 `SET_ANY_DEFINER` 或 `ALLOW_NONEXISTENT_DEFINER` 才以 warning 继续
- 默认属性：默认认证插件 + 空凭证、默认角色 NONE、SSL/TLS NONE、资源无限制、ACCOUNT UNLOCK
- 新建账户无任何权限；用 GRANT 授予
- 省略主机名默认 `'%'`；将 `'user'@'%'` 的特权同步给 `'user'@'localhost'` 的行为已弃用
- 原子性：全部成功或全部回滚
- 明文密码可能进入日志/历史文件
- 用户名最长 32 字符；主机名最长 255 字符；库名/表名/列名/例程名最长 64 字符
- 成功时写入二进制日志，每个用户指定认证插件（未指定则用默认插件并写 warning 到错误日志）

**示例:**
```sql
-- 默认插件 + 立即过期
CREATE USER 'jeffrey'@'localhost'
    IDENTIFIED BY 'new_password' PASSWORD EXPIRE;

-- 指定插件 + 过期策略 + 失败锁定
CREATE USER 'jeffrey'@'localhost'
    IDENTIFIED WITH caching_sha2_password BY 'new_password'
    PASSWORD EXPIRE INTERVAL 180 DAY
    FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LOCK_TIME 2;

-- 多账户 + 全局属性
CREATE USER
    'jeffrey'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new_password1',
    'jeanne'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'new_password2'
    REQUIRE X509 WITH MAX_QUERIES_PER_HOUR 60
    PASSWORD HISTORY 5 ACCOUNT LOCK;

-- 用户属性
CREATE USER 'jim'@'localhost'
    ATTRIBUTE '{"fname": "James", "lname": "Scott", "phone": "123-456-7890"}';

-- 默认角色
CREATE USER 'joe'@'10.0.0.1' DEFAULT ROLE administrator, developer;
```

---

## 15.7.1.4 DROP ROLE

### DROP ROLE

```sql
DROP ROLE [IF EXISTS] role [, role] ...
```

**参数/选项:**
- `IF EXISTS`: 对不存在的角色产生 warning 而非 error
- `role`: 角色名；主机名部分省略时默认为 `'%'`

**约束/注意:**
- 需全局 `DROP ROLE` 或 `CREATE USER` 权限；`read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- 持有 `CREATE USER` 可删锁定或未锁定账户；仅持有 `DROP ROLE` 只能删锁定账户
- `mandatory_roles` 中的角色不可删除
- 原子性：全部成功或全部回滚
- 被删角色自动从所有曾授予它的用户/角色撤销；当前会话自下一条语句起生效
- 成功时写入二进制日志（含所有命名角色，含 IF EXISTS 中不存在的）

**示例:**
```sql
DROP ROLE 'admin', 'developer';
DROP ROLE 'webapp'@'localhost';
```

---

## 15.7.1.5 DROP USER

### DROP USER

```sql
DROP USER [IF EXISTS] user [, user] ...
```

**参数/选项:**
- `IF EXISTS`: 对不存在的用户产生 warning 而非 error
- `user`: 账户名；主机名部分省略时默认为 `'%'`

**约束/注意:**
- 需全局 `CREATE USER` 权限或 mysql 系统库的 `DELETE` 权限；`read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- `mandatory_roles` 中的角色不可删除
- 若待删账户名是某存储对象的 DEFINER（将产生孤立对象），语句失败；需 `SET_ANY_DEFINER` 或 `ALLOW_NONEXISTENT_DEFINER` 才以 warning 继续
- 删除账户及其在所有授权表中的特权行
- 不会自动关闭已打开的用户会话；待该会话关闭后才生效，下次登录失败
- 不会自动删除/失效该用户创建的数据库或对象（含 DEFINER 指向该用户的存储程序/视图）；definer 安全上下文执行可能报错
- 原子性：全部成功或全部回滚
- 成功时写入二进制日志（含所有命名用户，含 IF EXISTS 中不存在的）

**示例:**
```sql
DROP USER 'jeffrey'@'localhost';
DROP USER IF EXISTS 'bob'@'%.example.org';
```

---

## 15.7.1.6 GRANT

### GRANT

```sql
-- 授予特权
GRANT
    priv_type [(column_list)] [, priv_type [(column_list)]] ...
    ON [object_type] priv_level
    TO user_or_role [, user_or_role] ...
    [WITH GRANT OPTION]
    [AS user [WITH ROLE {DEFAULT | NONE | ALL | ALL EXCEPT role [, role] ... | role [, role] ...}]]

-- 授予 PROXY 特权
GRANT PROXY ON user_or_role
    TO user_or_role [, user_or_role] ...
    [WITH GRANT OPTION]

-- 授予角色
GRANT role [, role] ...
    TO user_or_role [, user_or_role] ...
    [WITH ADMIN OPTION]

object_type: { TABLE | FUNCTION | PROCEDURE }
priv_level: {
    *           -- 默认库的库级（无默认库则报错）
  | *.*         -- 全局
  | db_name.*
  | db_name.tbl_name
  | tbl_name    -- 默认库的表
  | db_name.routine_name
}
user_or_role: { user | role }
```

**参数/选项:**
- `priv_type`: 静态特权（ALL [PRIVILEGES]、ALTER、ALTER ROUTINE、CREATE、CREATE ROLE、CREATE ROUTINE、CREATE TABLESPACE、CREATE TEMPORARY TABLES、CREATE USER、CREATE VIEW、DELETE、DROP、DROP ROLE、EVENT、EXECUTE、FILE、FLUSH_PRIVILEGES、GRANT OPTION、INDEX、INSERT、LOCK TABLES、OPTIMIZE_LOCAL_TABLE、PROCESS、PROXY、REFERENCES、RELOAD、REPLICATION CLIENT、REPLICATION SLAVE、SELECT、SHOW DATABASES、SHOW VIEW、SHUTDOWN、SUPER、TRIGGER、UPDATE、USAGE）或动态特权（APPLICATION_PASSWORD_ADMIN、AUDIT_ADMIN、BACKUP_ADMIN、BINLOG_ADMIN、CLONE_ADMIN、CONNECTION_ADMIN、GROUP_REPLICATION_ADMIN、ROLE_ADMIN、SESSION_VARIABLES_ADMIN、SYSTEM_USER、SYSTEM_VARIABLES_ADMIN 等，均为全局级）
- `object_type`: TABLE/FUNCTION/PROCEDURE，指定后续对象类型
- `priv_level`: 特权级别；`*` 用默认库；`*.*` 全局；`db.*` 库级；`db.tbl` 表级；`db.routine` 例程级
- `column_list`: 列级特权（仅 INSERT/REFERENCES/SELECT/UPDATE），如 `SELECT (col1), INSERT (col1, col2)`
- `WITH GRANT OPTION`: 允许授予者将该级别自身拥有的特权再授予他人
- `AS user [WITH ROLE ...]`: 指定特权上下文用于复制 partial revokes 限制；只能限制不能提权；仅支持全局特权（`ON *.*`）；不支持 PROXY
- `WITH ADMIN OPTION`（角色授予）: 允许授予者将该角色再授予/撤销他人
- `ALL [PRIVILEGES]` / `PROXY`: 必须单独命名，不可与其他特权同列；ALL 不含 GRANT OPTION 和 PROXY

**约束/注意:**
- 同一 GRANT 不可混合授予特权与角色；有 ON 授特权，无 ON 授角色
- 授特权需 `GRANT OPTION` + 自身拥有该特权（或 mysql 授权表 `UPDATE`）；`read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- 授角色需 `ROLE_ADMIN`（或已弃用的 `SUPER`）；或被以 `WITH ADMIN OPTION` 授予该角色（角色须当时活跃）；授予含 `SYSTEM_USER` 特权的角色需自身持有 `SYSTEM_USER`
- 数据库名中 `_` 与 `%` 通配符已弃用；用 `\_`/`\%` 转义；partial_revokes 开启时未转义通配符按字面量处理
- 账户名/角色名省略主机名默认 `'%'`；`'user'@'%'` 特权同步给 `'user'@'localhost'` 的行为已弃用；用户名不支持通配符，匿名用户用空名 `''@'localhost'`
- 全局级 `GRANT ALL` 授予所有静态全局特权 + 当前已注册动态特权（后续注册的动态特权不追溯授予）；动态特权的 GRANT OPTION 仅对单个动态特权生效
- 可对不存在的库/表授权（表级须含 CREATE），便于预先准备权限
- 删库/表不自动撤销特权；删例程会撤销该例程级特权
- `REPLICATION SLAVE`/`REPLICATION CLIENT` 等仅全局；注意术语已由 MASTER/SLAVE 改为 SOURCE/REPLICA（参见 CHANGE REPLICATION SOURCE TO）
- 原子性：全部成功或全部回滚；仅成功时写二进制日志
- 用户名最长 32、主机名最长 255、对象名最长 64；勿改 mysql.user 结构

**示例:**
```sql
GRANT ALL ON db1.* TO 'jeffrey'@'localhost';
GRANT SELECT, INSERT ON *.* TO u1;
GRANT SELECT (col1), INSERT (col1, col2) ON mydb.mytbl TO 'someuser'@'somehost';
GRANT EXECUTE ON PROCEDURE mydb.myproc TO 'someuser'@'somehost';
GRANT PROXY ON 'localuser'@'localhost' TO 'externaluser'@'somehost';
GRANT 'role1', 'role2' TO 'user1'@'localhost', 'user2'@'localhost';
GRANT SELECT ON world.* TO 'role3';
GRANT USAGE ON *.* TO 'someuser'@'somehost' WITH GRANT OPTION;
GRANT SELECT, INSERT, UPDATE ON *.* TO u4 AS u1 WITH ROLE r1;
```

---

## 15.7.1.7 RENAME USER

### RENAME USER

```sql
RENAME USER old_user TO new_user [, old_user TO new_user] ...
```

**参数/选项:**
- `old_user TO new_user`: 旧账户名 → 新账户名；省略主机名默认 `'%'`

**约束/注意:**
- 需全局 `CREATE USER` 权限或 mysql 系统库的 `UPDATE` 权限；`read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- 旧账户不存在或新账户已存在时报错
- 若待重命名账户是某存储对象的 DEFINER（将产生孤立对象），语句失败；需 `SET_ANY_DEFINER` 或 `ALLOW_NONEXISTENT_DEFINER` 才以 warning 继续
- 旧用户的特权转移给新用户
- 不自动删除/失效该用户创建的数据库或对象（DEFINER 仍指向旧名，definer 安全上下文执行可能报错）
- 特权变更生效时机参见 When Privilege Changes Take Effect

**示例:**
```sql
RENAME USER 'jeffrey'@'localhost' TO 'jeff'@'127.0.0.1';
```

---

## 15.7.1.8 REVOKE

### REVOKE

```sql
-- 撤销指定特权
REVOKE [IF EXISTS]
    priv_type [(column_list)] [, priv_type [(column_list)]] ...
    ON [object_type] priv_level
    FROM user_or_role [, user_or_role] ...
    [IGNORE UNKNOWN USER]

-- 撤销所有特权与 GRANT OPTION
REVOKE [IF EXISTS] ALL [PRIVILEGES], GRANT OPTION
    FROM user_or_role [, user_or_role] ...
    [IGNORE UNKNOWN USER]

-- 撤销 PROXY 特权
REVOKE [IF EXISTS] PROXY ON user_or_role
    FROM user_or_role [, user_or_role] ...
    [IGNORE UNKNOWN USER]

-- 撤销角色
REVOKE [IF EXISTS] role [, role] ...
    FROM user_or_role [, user_or_role] ...
    [IGNORE UNKNOWN USER]

object_type: { TABLE | FUNCTION | PROCEDURE }
priv_level:  { * | *.* | db_name.* | db_name.tbl_name | tbl_name | db_name.routine_name }
user_or_role: { user | role }
```

**参数/选项:**
- `IF EXISTS`: 目标存在但无对应特权/角色时降级为 warning；目标用户不存在仍报错
- `IGNORE UNKNOWN USER`: 对未找到的目标用户/角色产生 warning；无目标存在则语句无实际效果但成功
- `IF EXISTS` + `IGNORE UNKNOWN USER` 组合：对未知目标/未分配特权永不报错，整体成功，能撤则撤，不能撤则 NOOP + warning
- `ALL [PRIVILEGES], GRANT OPTION`: 撤销所有全局/库/表/列/例程特权与 GRANT OPTION；不撤销角色
- `ALL ON *.*`（全局级）: 撤销所有已授予的静态全局特权 + 所有已授予的动态特权
- `role [, role]`: 撤销角色本身，而非角色所代表的特权

**约束/注意:**
- 第一种语法需 `GRANT OPTION` + 自身持有被撤销特权
- `REVOKE ALL PRIVILEGES, GRANT OPTION` / `REVOKE ALL ON *.*` 需全局 `CREATE USER` 或 mysql 系统库 `UPDATE`
- 撤销角色需相应权限（与授予角色对称：`ROLE_ADMIN` 或 `WITH ADMIN OPTION`）
- `read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- `mandatory_roles` 中的角色不可撤销；与 IF EXISTS + IGNORE UNKNOWN USER 同用时将报错降级为 warning 但不改动
- 撤销角色对当前会话自下一条语句起生效
- 若账户同时通过多角色或显式特权持有某特权，撤销一个角色不剥夺该特权
- 撤销已授予但服务端未知的特权（如组件卸载后的动态特权）会产生 warning
- REVOKE 仅删特权，不从 mysql.user 删行；彻底删除账户用 DROP USER
- grant 表中含混合大小写对象名且 `lower_case_table_names` 非 0 时无法用 REVOKE 撤销，需直接改授权表
- 原子性：无 IF EXISTS/IGNORE UNKNOWN USER 时全部成功或全部回滚；仅成功时写二进制日志

**示例:**
```sql
REVOKE INSERT ON *.* FROM 'jeffrey'@'localhost';
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'jeffrey'@'localhost';
REVOKE ALL ON *.* FROM 'u1'@'localhost';
REVOKE 'role1', 'role2' FROM 'user1'@'localhost', 'user2'@'localhost';
REVOKE SELECT ON world.* FROM 'role3';
REVOKE IF EXISTS SELECT ON test.t1 FROM 'jerry'@'localhost';
REVOKE SELECT ON test.t1 FROM 'jerry'@'localhost' IGNORE UNKNOWN USER;
```

---

## 15.7.1.9 SET DEFAULT ROLE

### SET DEFAULT ROLE

```sql
SET DEFAULT ROLE
    {NONE | ALL | role [, role] ...}
    TO user [, user] ...
```

**参数/选项:**
- `NONE`: 默认角色设为无
- `ALL`: 默认角色设为已授予该账户的所有角色
- `role [, role] ...`: 默认角色设为指定角色；角色须存在且在执行时已授予该账户
- `user`: 目标用户；主机名部分省略默认 `'%'`

**约束/注意:**
- 为他人设默认角色需全局 `CREATE USER` 或 mysql.default_roles 的 `UPDATE`；为自身设无特殊权限（角色须已授予自身）
- 是 `ALTER USER ... DEFAULT ROLE` 的替代语法；ALTER USER 仅限单用户但可用 `CURRENT_USER`，本语句可设多用户但不可用 `CURRENT_USER`
- `SET DEFAULT ROLE`（定义账户默认角色）与 `SET ROLE DEFAULT`（激活当前会话默认角色）是不同语句
- 成功时写入二进制日志

**示例:**
```sql
SET DEFAULT ROLE 'admin', 'developer' TO 'joe'@'10.0.0.1';
SET DEFAULT ROLE ALL TO 'jeffrey'@'localhost';
SET DEFAULT ROLE NONE TO 'jeffrey'@'localhost';
```

---

## 15.7.1.10 SET PASSWORD

### SET PASSWORD

```sql
SET PASSWORD [FOR user] auth_option
    [REPLACE 'current_auth_string']
    [RETAIN CURRENT PASSWORD]

auth_option: { = 'auth_string' | TO RANDOM }
```

**参数/选项:**
- `FOR user`: 指定账户；省略则改当前用户。账户名省略主机名默认 `'%'`
- `= 'auth_string'`: 显式指定明文密码
- `TO RANDOM`: 服务端生成随机密码并在结果集返回明文
- `REPLACE 'current_auth_string'`: 密码验证（仅改自身密码时可指定）
- `RETAIN CURRENT PASSWORD`: 保留当前密码为副密码（双密码）

**约束/注意:**
- MySQL 8.4 推荐使用 `ALTER USER user IDENTIFIED BY 'auth_string'` 代替 SET PASSWORD
- 改命名账户（带 FOR）需 mysql 系统库 `UPDATE`；改自身（无 FOR，非匿名账户）无特殊权限
- `RETAIN CURRENT PASSWORD` 改自身需 `APPLICATION_PASSWORD_ADMIN`；改所有账户副密码应授予 `CREATE USER`
- `read_only` 开启时另需 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）
- 随机密码/密码验证/副密码子句仅适用于内部凭证存储型认证插件；外部认证需外部处理
- 明文密码可能进入日志/历史文件
- 密码传给账户关联认证插件做哈希后存入 mysql.user

**示例:**
```sql
-- 改自身
SET PASSWORD = 'auth_string';

-- 改命名账户
SET PASSWORD FOR 'jeffrey'@'localhost' = 'auth_string';

-- 随机密码
SET PASSWORD FOR 'bob'@'%.example.org' TO RANDOM;

-- 推荐：用 ALTER USER 代替
ALTER USER 'jeffrey'@'localhost' IDENTIFIED BY 'auth_string';
```

---

## 15.7.1.11 SET ROLE

### SET ROLE

```sql
SET ROLE {
    DEFAULT
  | NONE
  | ALL
  | ALL EXCEPT role [, role] ...
  | role [, role] ...
}
```

**参数/选项:**
- `DEFAULT`: 激活账户默认角色（由 SET DEFAULT ROLE 定义）
- `NONE`: 不激活任何角色
- `ALL`: 激活已授予账户的所有角色
- `ALL EXCEPT role [, role] ...`: 激活除指定外的所有已授予角色；指定角色不必存在或已授予
- `role [, role] ...`: 激活指定角色；须已授予该账户
- `role`: 角色名；省略主机名默认 `'%'`

**约束/注意:**
- 修改当前会话的有效特权（仅影响通过角色获得的特权；直接授予的特权不受影响）
- 已授予角色包括显式授予 + `mandatory_roles` 中的角色
- 连接认证时：若 `activate_all_roles_on_login` 开启则激活所有已授予角色；否则隐式执行 `SET ROLE DEFAULT`；无法激活的默认角色写错误日志 warning（客户端不收）
- 会话中执行 `SET ROLE DEFAULT` 时若任一默认角色无法激活（不存在/未授予）则报错且当前活跃角色不变
- `SET DEFAULT ROLE`（定义账户默认角色）与 `SET ROLE DEFAULT`（激活当前会话默认角色）是不同语句

**示例:**
```sql
SET ROLE DEFAULT;
SET ROLE 'role1', 'role2';
SET ROLE ALL;
SET ROLE ALL EXCEPT 'role1', 'role2';
SET ROLE NONE;
```

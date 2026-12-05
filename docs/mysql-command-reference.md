# MySQL Command Reference

## 1. MySQL Connection Commands

### Connect as root

```bash
mysql -u root -p
```

- `mysql`: Starts MySQL command-line client.
- `-u`: Specifies username.
- `root`: MySQL administrative account.
- `-p`: Prompts for password.

### Connect using application user

```bash
mysql -u sql_lab_app -p -h localhost sql_engineering_lab
```

- `-h`: Specifies the MySQL host.
- `sql_engineering_lab`: Database selected after login.

## 2. Database Management

### Create database

```sql
CREATE DATABASE sql_engineering_lab
CHARACTER SET utf8mb4
COLLATE utf8mb4_0900_ai_ci;
```

- `CREATE DATABASE`: Creates a database.
- `CHARACTER SET utf8mb4`: Supports Unicode characters.
- `COLLATE`: Defines comparison and sorting rules.
- `ai`: Accent-insensitive.
- `ci`: Case-insensitive.

### List matching databases

```sql
SHOW DATABASES LIKE 'sql_engineering_lab';
```

### Show database definition

```sql
SHOW CREATE DATABASE sql_engineering_lab;
```

## 3. User and Privilege Management

### Create user

```sql
CREATE USER 'sql_lab_app'@'localhost'
IDENTIFIED BY 'your_strong_password';
```

- `CREATE USER`: Creates a MySQL account.
- `'sql_lab_app'`: Username.
- `'localhost'`: Permitted connection host.
- `IDENTIFIED BY`: Sets the password.

Never commit actual passwords to Git.

### Grant privileges

```sql
GRANT SELECT, INSERT, UPDATE, DELETE,
CREATE, ALTER, INDEX, DROP
ON sql_engineering_lab.*
TO 'sql_lab_app'@'localhost';
```

| Privilege | Purpose |
|---|---|
| SELECT | Read records |
| INSERT | Add records |
| UPDATE | Modify records |
| DELETE | Delete records |
| CREATE | Create database objects |
| ALTER | Modify object structures |
| INDEX | Create or remove indexes |
| DROP | Remove database objects |

`sql_engineering_lab.*` means all tables within this database.

### Verify privileges

```sql
SHOW GRANTS FOR 'sql_lab_app'@'localhost';
```

`USAGE ON *.*` indicates that the account exists but does not grant additional privileges.

## 4. Session and Identity Commands

### Exit MySQL

```sql
EXIT;
```

### Check connection identity

```sql
SELECT USER(), CURRENT_USER(), DATABASE();
```

- `USER()`: Client login identity.
- `CURRENT_USER()`: Account used for privilege checking.
- `DATABASE()`: Currently selected database.

## 5. Table Management

### Create table

```sql
CREATE TABLE lab_permission_test (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

- `CREATE TABLE`: Creates a table.
- `INT`: Integer data type.
- `PRIMARY KEY`: Uniquely identifies each row.
- `AUTO_INCREMENT`: Generates the next integer automatically.
- `VARCHAR(100)`: Variable-length string, maximum 100 characters.
- `NOT NULL`: Prevents NULL values.
- `DEFAULT CURRENT_TIMESTAMP`: Assigns the current timestamp by default.

### Inspect table structure

```sql
DESCRIBE lab_permission_test;
```

Short form:

```sql
DESC lab_permission_test;
```

Key indicators:

- `PRI`: Primary key.
- `UNI`: Unique index.
- `MUL`: Column participates in a non-unique index.

### Add a column

```sql
ALTER TABLE lab_permission_test
ADD COLUMN status VARCHAR(20) DEFAULT 'ACTIVE';
```

- `ALTER TABLE`: Changes an existing table.
- `ADD COLUMN`: Adds a new column.
- `DEFAULT`: Defines a default value.

### List tables

```sql
SHOW TABLES;
```

## 6. CRUD Operations

### Insert records

```sql
INSERT INTO lab_permission_test (name)
VALUES
    ('MySQL Engineering'),
    ('Database Development');
```

`INSERT INTO` adds records. Multiple rows can be inserted in one statement.

### Read records

```sql
SELECT * FROM lab_permission_test;
```

- `SELECT`: Retrieves data.
- `*`: Selects all columns.
- `FROM`: Specifies the source table.

### Update records

```sql
UPDATE lab_permission_test
SET name = 'Advanced MySQL Engineering'
WHERE id = 1;
```

- `UPDATE`: Modifies existing records.
- `SET`: Specifies new column values.
- `WHERE`: Restricts which records are updated.

**Warning:** Omitting `WHERE` can update every row.

### Delete records

```sql
DELETE FROM lab_permission_test
WHERE id = 2;
```

`DELETE` removes matching records.

**Warning:** Omitting `WHERE` can delete every row.

## 7. Index Management

### Create a non-unique index

```sql
CREATE INDEX idx_lab_test_name
ON lab_permission_test(name);
```

Creates a non-unique index on `name`. Duplicate values are allowed.

### Inspect indexes

```sql
SHOW INDEX FROM lab_permission_test;
```

Important columns:

- `Non_unique`: 0 means unique; 1 means non-unique.
- `Key_name`: Index name.
- `Column_name`: Indexed column.
- `Cardinality`: Estimated number of distinct index values.
- `Index_type`: Index structure, such as BTREE.

A primary key automatically creates a unique index.

### Primary, unique and non-unique indexes

| Index | Duplicate values |
|---|---|
| PRIMARY KEY | Not allowed |
| UNIQUE INDEX | Not allowed for non-NULL values |
| Non-unique INDEX | Allowed |

`MUL` in DESCRIBE output generally indicates participation in a non-unique index. It does not necessarily mean a foreign key.

## 8. Query Execution Analysis

### EXPLAIN

```sql
EXPLAIN
SELECT *
FROM lab_permission_test
WHERE name = 'Advanced MySQL Engineering';
```

`EXPLAIN` displays the execution plan selected by MySQL.

Important columns:

- `type`: Access method.
- `possible_keys`: Indexes MySQL considers applicable.
- `key`: Index selected by the optimizer.
- `rows`: Estimated rows examined.
- `filtered`: Estimated percentage passing the condition.
- `Extra`: Additional execution information.

Examples observed:

- `const`: Lookup using a constant condition on a unique index.
- `ref`: Lookup using a non-unique index.

An available index is not guaranteed to be used. The optimizer selects a plan based on estimated cost.

### Cardinality

Cardinality estimates the number of distinct values in an index. It is not the total number of index entries.

## 9. Remove a Table

```sql
DROP TABLE lab_permission_test;
```

Permanently removes the table and its data.

## 10. Common Safety Practices

- Use a dedicated application account instead of root.
- Grant only required privileges.
- Never commit `.env` or passwords.
- Use `WHERE` carefully with UPDATE and DELETE.
- Review execution plans with EXPLAIN.
- Remember that DROP TABLE permanently removes a table.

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

#######

# MySQL Engineering Lab – Day 02
## Server, Database and Table Fundamentals

**Environment:** MySQL 8.0.46 / Ubuntu 24.04  
**Database:** `sql_engineering_lab`  
**Session:** Day 02

---

## 1. MySQL Server Inspection

### Check MySQL version

```sql
SELECT VERSION();
```

**Purpose:** Returns the installed MySQL server version.

**Observed output:**
`8.0.46-0ubuntu0.24.04.5`

### Check current user

```sql
SELECT USER(), CURRENT_USER();
```

- `USER()` – client account presented during connection.
- `CURRENT_USER()` – account used by MySQL for privilege checking.

### Check server port

```sql
SELECT @@port;
```

**Purpose:** Retrieves the configured MySQL server port.

**Observed output:** `3306`

`@@` is used to access MySQL system variables.

### Check connection status

```sql
STATUS;
```

Displays connection information, server version, protocol, character sets, uptime and other session details.

**Note:** `STATUS` is a MySQL client command, not a standard SQL statement.

---

## 2. Database Inspection

### List databases

```sql
SHOW DATABASES;
```

Displays databases accessible to the current account.

### Select a database

```sql
USE sql_engineering_lab;
```

Selects the database for the current session.

Expected output:

```text
Database changed
```

### Check selected database

```sql
SELECT DATABASE();
```

Returns the currently selected database.

If no database is selected, it returns `NULL`.

### List tables

```sql
SHOW TABLES;
```

Lists tables in the selected database.

### Inspect database definition

```sql
SHOW CREATE DATABASE sql_engineering_lab;
```

Displays the database creation statement, including its default character set and collation.

### Vertical output

```sql
SHOW CREATE DATABASE sql_engineering_lab\G
```

`\G` displays results vertically instead of horizontally. Useful for wide outputs.

---

## 3. MySQL Character Sets and Collation

Observed database collation:

```text
utf8mb4_0900_ai_ci
```

| Component | Meaning |
|---|---|
| utf8mb4 | Unicode character set |
| 0900 | Unicode Collation Algorithm version 9.0 |
| ai | Accent insensitive |
| ci | Case insensitive |

This collation generally treats uppercase and lowercase equivalents as equal during comparisons.

---

## 4. Table Creation – DDL

### Create employees table

```sql
CREATE TABLE employees (
    employee_id INT UNSIGNED AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    department VARCHAR(60),
    salary DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (employee_id),
    UNIQUE KEY uq_employees_email (email)
);
```

**Purpose:** Creates an employee table with six columns.

### SQL concepts

| Element | Explanation |
|---|---|
| CREATE TABLE | Creates a new table |
| INT | Integer data type |
| UNSIGNED | Disallows negative values |
| AUTO_INCREMENT | Generates sequential IDs automatically |
| VARCHAR(100) | Variable-length text, maximum 100 characters |
| NOT NULL | Disallows NULL values |
| DECIMAL(10,2) | Exact numeric value with 10 total digits and 2 decimal places |
| TIMESTAMP | Stores date and time |
| DEFAULT CURRENT_TIMESTAMP | Supplies the current timestamp when omitted |
| PRIMARY KEY | Uniquely identifies each row |
| UNIQUE KEY | Prevents duplicate values in the indexed column |

### Expected output

```text
Query OK, 0 rows affected
```

### Inspect table names

```sql
SHOW TABLES;
```

### Describe table structure

```sql
DESCRIBE employees;
```

Also available:

```sql
DESC employees;
```

The output contains:

- Field – column name
- Type – data type
- Null – whether NULL is permitted
- Key – key information
- Default – default value
- Extra – additional attributes

Key indicators:

- PRI – Primary Key
- UNI – Unique Key
- MUL – Non-unique indexed column

### Inspect complete table definition

```sql
SHOW CREATE TABLE employees;
```

Vertical alternative:

```sql
SHOW CREATE TABLE employees\G
```

This displays the complete DDL, including indexes, constraints, storage engine, character set and collation.

**Observed table properties:**

- Engine: InnoDB
- Charset: utf8mb4
- Collation: utf8mb4_0900_ai_ci

---

## 5. Common Mistakes and Best Practices

1. Use one semicolon to terminate SQL statements.
2. Select the intended database before creating tables.
3. Use DECIMAL instead of FLOAT for exact financial values.
4. Remember that UNIQUE does not automatically mean NOT NULL.
5. Use PRIMARY KEY to establish row identity.
6. Use DESCRIBE to inspect column definitions.
7. Use SHOW CREATE TABLE to inspect the complete table definition.
8. Use \G when horizontal output becomes difficult to read.

---

## 6. Commands Practised

| Command | Category |
|---|---|
| SELECT VERSION() | Server inspection |
| SELECT USER(), CURRENT_USER() | Account inspection |
| SELECT @@port | System variable |
| STATUS | Client inspection |
| SHOW DATABASES | Database inspection |
| USE | Database selection |
| SELECT DATABASE() | Session inspection |
| SHOW TABLES | Table inspection |
| SHOW CREATE DATABASE | Database DDL inspection |
| CREATE TABLE | DDL |
| DESCRIBE | Table inspection |
| SHOW CREATE TABLE | Table DDL inspection |

---

## 7. Lab Progress

- [x] MySQL connection and server inspection
- [x] Database discovery and selection
- [x] Database character set and collation
- [x] Table creation
- [x] Primary key and unique constraint
- [x] Table structure inspection
- [ ] Insert employee records
- [ ] Retrieve employee records
- [ ] Validate constraints practically
- [ ] Review and Git commit

**Next lesson:** INSERT and SELECT – Practical DML exercises.

## 8. Data Insertion and Retrieval – DML

### INSERT – Single or Multiple Records

**Purpose:** Inserts new records into an existing table.

Syntax:

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
```

Multi-row insertion:

```sql
INSERT INTO employees
    (full_name, email, department, salary)
VALUES
    ('Amit Sharma', 'amit@example.com', 'Engineering', 75000.00),
    ('Priya Verma', 'priya@example.com', 'HR', 65000.00);
```

**Observed output:**

```text
Query OK, 2 rows affected
Records: 2
Duplicates: 0
Warnings: 0
```

**Important concepts:**

- `INSERT INTO` specifies the target table.
- Column names identify where values should be stored.
- `VALUES` provides the actual data.
- Each parenthesized group represents one row.
- String values use single quotes.
- Numeric values normally do not require quotes.
- Column order must match the corresponding value order.

**Important:** Columns omitted from INSERT must permit NULL, have a default value, or be automatically generated.

### SELECT – Retrieve Records

**Purpose:** Retrieves data from a table.

```sql
SELECT * FROM employees;
```

- `SELECT` retrieves data.
- `*` means all columns.
- `FROM` specifies the source table.

**Observed output:**

| employee_id | full_name | department | salary |
|---:|---|---|---:|
| 1 | Amit Sharma | Engineering | 75000.00 |
| 2 | Priya Verma | HR | 65000.00 |

Both records also received automatically generated timestamps.

### AUTO_INCREMENT in Practice

The INSERT statement omitted `employee_id`.

MySQL automatically generated:

- Amit Sharma: 1
- Priya Verma: 2

### DEFAULT CURRENT_TIMESTAMP in Practice

The INSERT statement omitted `created_at`.

MySQL automatically supplied the current timestamp for both records.

### Useful variations

Retrieve selected columns:

```sql
SELECT employee_id, full_name, salary
FROM employees;
```

Count records:

```sql
SELECT COUNT(*) FROM employees;
```

Retrieve all records:

```sql
SELECT * FROM employees;
```

### Common mistakes

1. Mismatching the number of columns and values.
2. Forgetting commas between multiple rows.
3. Using double quotes inconsistently for string literals; prefer single quotes.
4. Inserting duplicate values into a UNIQUE column.
5. Assuming omitted columns always receive automatic values.
6. Using `SELECT *` in production queries when only a few columns are required.

### Lab execution record

| Operation | Result |
|---|---|
| Multi-row INSERT | Successful |
| Records inserted | 2 |
| SELECT all columns | Successful |
| AUTO_INCREMENT | Verified |
| DEFAULT CURRENT_TIMESTAMP | Verified |


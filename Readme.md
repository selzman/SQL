# **Complete SQL Commands Reference with Examples & Outputs**

---

## **1. DDL (Data Definition Language)**

### **Database Operations**

#### **CREATE DATABASE** - Create new database
```sql
CREATE DATABASE company_db;
```
**Output:**
```
Database 'company_db' created successfully.
```

#### **ALTER DATABASE** - Modify database properties
```sql
-- PostgreSQL
ALTER DATABASE company_db SET timezone TO 'UTC';

-- SQL Server
ALTER DATABASE company_db MODIFY NAME = company_database;
```
**Output:**
```
Database altered successfully.
```

#### **DROP DATABASE** - Delete database
```sql
DROP DATABASE company_db;
```
**Output:**
```
Database 'company_db' dropped successfully.
```

#### **USE** - Select database to work with
```sql
USE company_db;
```
**Output:**
```
Database changed to 'company_db'
```

#### **SHOW DATABASES** - List all databases
```sql
SHOW DATABASES;
```
**Output:**
```
+--------------------+
| Database           |
+--------------------+
| company_db         |
| information_schema |
| mysql              |
| test_db            |
+--------------------+
4 rows in set (0.01 sec)
```

---

### **Table Operations**

#### **CREATE TABLE** - Create new table
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT,
    salary DECIMAL(10,2),
    hire_date DATE
);
```
**Output:**
```
Table 'employees' created successfully.
```

#### **CREATE TABLE AS** - Create table from query
```sql
CREATE TABLE high_earners AS
SELECT * FROM employees WHERE salary > 70000;
```
**Output:**
```
Table 'high_earners' created with 15 rows.
```

#### **CREATE TEMPORARY TABLE** - Create temporary table
```sql
CREATE TEMPORARY TABLE temp_sales (
    product_id INT,
    total_sales DECIMAL(10,2)
);
```
**Output:**
```
Temporary table 'temp_sales' created successfully.
```

#### **ALTER TABLE** - Modify table structure
```sql
ALTER TABLE employees 
ADD COLUMN department VARCHAR(50);
```
**Output:**
```
Table 'employees' altered successfully.
```

#### **DROP TABLE** - Delete table
```sql
DROP TABLE temp_sales;
```
**Output:**
```
Table 'temp_sales' dropped successfully.
```

#### **TRUNCATE TABLE** - Empty table data
```sql
TRUNCATE TABLE logs;
```
**Output:**
```
Table 'logs' truncated. All rows deleted.
```

#### **RENAME TABLE** - Rename table
```sql
-- MySQL
RENAME TABLE employees TO staff;

-- PostgreSQL
ALTER TABLE employees RENAME TO staff;
```
**Output:**
```
Table renamed from 'employees' to 'staff'.
```

#### **DESCRIBE/DESC** - Show table structure
```sql
DESCRIBE employees;
-- or
DESC employees;
```
**Output:**
```
+-----------+--------------+------+-----+---------+-------+
| Field     | Type         | Null | Key | Default | Extra |
+-----------+--------------+------+-----+---------+-------+
| id        | int          | NO   | PRI | NULL    |       |
| name      | varchar(100) | NO   |     | NULL    |       |
| age       | int          | YES  |     | NULL    |       |
| salary    | decimal(10,2)| YES  |     | NULL    |       |
| hire_date | date         | YES  |     | NULL    |       |
+-----------+--------------+------+-----+---------+-------+
5 rows in set (0.00 sec)
```

#### **SHOW TABLES** - List all tables
```sql
SHOW TABLES;
```
**Output:**
```
+----------------------+
| Tables_in_company_db |
+----------------------+
| departments          |
| employees            |
| orders               |
| products             |
+----------------------+
4 rows in set (0.01 sec)
```

#### **SHOW CREATE TABLE** - Show table creation statement
```sql
SHOW CREATE TABLE employees;
```
**Output:**
```
+-----------+--------------------------------------------------+
| Table     | Create Table                                     |
+-----------+--------------------------------------------------+
| employees | CREATE TABLE `employees` (                       |
|           |   `id` int NOT NULL,                             |
|           |   `name` varchar(100) NOT NULL,                  |
|           |   `age` int DEFAULT NULL,                        |
|           |   PRIMARY KEY (`id`)                             |
|           | ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4          |
+-----------+--------------------------------------------------+
```

---

### **Column Operations**

#### **ADD COLUMN** - Add new column
```sql
ALTER TABLE employees 
ADD COLUMN email VARCHAR(100);
```
**Output:**
```
Column 'email' added to table 'employees'.
```

#### **DROP COLUMN** - Remove column
```sql
ALTER TABLE employees 
DROP COLUMN age;
```
**Output:**
```
Column 'age' dropped from table 'employees'.
```

#### **MODIFY COLUMN** - Change column definition
```sql
-- MySQL
ALTER TABLE employees 
MODIFY COLUMN salary DECIMAL(12,2);

-- PostgreSQL
ALTER TABLE employees 
ALTER COLUMN salary TYPE NUMERIC(12,2);
```
**Output:**
```
Column 'salary' modified successfully.
```

#### **RENAME COLUMN** - Rename column
```sql
-- MySQL 8.0+
ALTER TABLE employees 
RENAME COLUMN name TO full_name;

-- PostgreSQL
ALTER TABLE employees 
RENAME COLUMN name TO full_name;
```
**Output:**
```
Column 'name' renamed to 'full_name'.
```

#### **ALTER COLUMN** - Change column properties
```sql
-- Set NOT NULL
ALTER TABLE employees 
ALTER COLUMN email SET NOT NULL;

-- Set DEFAULT
ALTER TABLE employees 
ALTER COLUMN status SET DEFAULT 'active';
```
**Output:**
```
Column 'email' altered successfully.
```

---

### **Index Operations**

#### **CREATE INDEX** - Create index
```sql
CREATE INDEX idx_employee_name 
ON employees(name);
```
**Output:**
```
Index 'idx_employee_name' created on table 'employees'.
```

#### **CREATE UNIQUE INDEX** - Create unique index
```sql
CREATE UNIQUE INDEX idx_employee_email 
ON employees(email);
```
**Output:**
```
Unique index 'idx_employee_email' created successfully.
```

#### **CREATE CLUSTERED INDEX** - Create clustered index (SQL Server)
```sql
CREATE CLUSTERED INDEX idx_order_date 
ON orders(order_date);
```
**Output:**
```
Clustered index created successfully.
```

#### **CREATE NONCLUSTERED INDEX** - Create non-clustered index
```sql
CREATE NONCLUSTERED INDEX idx_customer_id 
ON orders(customer_id);
```
**Output:**
```
Non-clustered index created successfully.
```

#### **DROP INDEX** - Delete index
```sql
-- MySQL
DROP INDEX idx_employee_name ON employees;

-- PostgreSQL
DROP INDEX idx_employee_name;
```
**Output:**
```
Index 'idx_employee_name' dropped successfully.
```

#### **ALTER INDEX** - Modify index
```sql
-- PostgreSQL
ALTER INDEX idx_employee_name RENAME TO idx_emp_name;
```
**Output:**
```
Index renamed successfully.
```

#### **SHOW INDEX** - Display index information
```sql
SHOW INDEX FROM employees;
```
**Output:**
```
+-----------+------------+------------------+--------------+-------------+
| Table     | Non_unique | Key_name         | Seq_in_index | Column_name |
+-----------+------------+------------------+--------------+-------------+
| employees |          0 | PRIMARY          |            1 | id          |
| employees |          0 | idx_emp_email    |            1 | email       |
| employees |          1 | idx_emp_name     |            1 | name        |
+-----------+------------+------------------+--------------+-------------+
```

#### **REINDEX** - Rebuild indexes (PostgreSQL)
```sql
REINDEX TABLE employees;
```
**Output:**
```
Table 'employees' reindexed successfully.
```

---

### **View Operations**

#### **CREATE VIEW** - Create view
```sql
CREATE VIEW active_employees AS
SELECT id, name, department 
FROM employees 
WHERE status = 'active';
```
**Output:**
```
View 'active_employees' created successfully.
```

#### **CREATE OR REPLACE VIEW** - Create/replace view
```sql
CREATE OR REPLACE VIEW employee_summary AS
SELECT department, COUNT(*) as emp_count, AVG(salary) as avg_salary
FROM employees
GROUP BY department;
```
**Output:**
```
View 'employee_summary' created/replaced successfully.
```

#### **CREATE MATERIALIZED VIEW** - Create materialized view (PostgreSQL)
```sql
CREATE MATERIALIZED VIEW sales_summary AS
SELECT product_id, SUM(quantity) as total_sold
FROM order_items
GROUP BY product_id;
```
**Output:**
```
Materialized view 'sales_summary' created successfully.
```

#### **ALTER VIEW** - Modify view
```sql
ALTER VIEW active_employees AS
SELECT id, name, department, hire_date
FROM employees 
WHERE status = 'active';
```
**Output:**
```
View 'active_employees' altered successfully.
```

#### **DROP VIEW** - Delete view
```sql
DROP VIEW active_employees;
```
**Output:**
```
View 'active_employees' dropped successfully.
```

#### **REFRESH MATERIALIZED VIEW** - Update materialized view
```sql
REFRESH MATERIALIZED VIEW sales_summary;
```
**Output:**
```
Materialized view 'sales_summary' refreshed.
```

---

### **Constraint Operations**

#### **ADD CONSTRAINT** - Add constraint
```sql
ALTER TABLE employees 
ADD CONSTRAINT chk_salary CHECK (salary > 0);
```
**Output:**
```
Constraint 'chk_salary' added to table 'employees'.
```

#### **DROP CONSTRAINT** - Remove constraint
```sql
ALTER TABLE employees 
DROP CONSTRAINT chk_salary;
```
**Output:**
```
Constraint 'chk_salary' dropped from table 'employees'.
```

#### **PRIMARY KEY** - Define primary key
```sql
ALTER TABLE employees 
ADD CONSTRAINT pk_employee PRIMARY KEY (id);
```
**Output:**
```
Primary key constraint added to table 'employees'.
```

#### **FOREIGN KEY** - Define foreign key
```sql
ALTER TABLE orders 
ADD CONSTRAINT fk_customer 
FOREIGN KEY (customer_id) REFERENCES customers(id);
```
**Output:**
```
Foreign key constraint 'fk_customer' added successfully.
```

#### **UNIQUE** - Define unique constraint
```sql
ALTER TABLE employees 
ADD CONSTRAINT uq_email UNIQUE (email);
```
**Output:**
```
Unique constraint 'uq_email' added successfully.
```

#### **CHECK** - Define check constraint
```sql
ALTER TABLE employees 
ADD CONSTRAINT chk_age CHECK (age >= 18 AND age <= 65);
```
**Output:**
```
Check constraint 'chk_age' added successfully.
```

#### **DEFAULT** - Set default value
```sql
ALTER TABLE employees 
ALTER COLUMN status SET DEFAULT 'active';
```
**Output:**
```
Default value set for column 'status'.
```

#### **NOT NULL** - Enforce non-null values
```sql
ALTER TABLE employees 
ALTER COLUMN email SET NOT NULL;
```
**Output:**
```
Column 'email' set to NOT NULL.
```

---

### **Schema Operations**

#### **CREATE SCHEMA** - Create schema
```sql
CREATE SCHEMA hr_schema;
```
**Output:**
```
Schema 'hr_schema' created successfully.
```

#### **ALTER SCHEMA** - Modify schema
```sql
ALTER SCHEMA hr_schema OWNER TO admin_user;
```
**Output:**
```
Schema 'hr_schema' altered successfully.
```

#### **DROP SCHEMA** - Delete schema
```sql
DROP SCHEMA hr_schema CASCADE;
```
**Output:**
```
Schema 'hr_schema' and all contained objects dropped.
```

#### **SET SCHEMA** - Change current schema (PostgreSQL)
```sql
SET search_path TO hr_schema, public;
```
**Output:**
```
Search path set to 'hr_schema, public'.
```

---

### **Stored Procedures & Functions**

#### **CREATE PROCEDURE** - Create stored procedure
```sql
-- MySQL
CREATE PROCEDURE get_employee_count(OUT emp_count INT)
BEGIN
    SELECT COUNT(*) INTO emp_count FROM employees;
END;

-- SQL Server
CREATE PROCEDURE get_employee_count
AS
BEGIN
    SELECT COUNT(*) as employee_count FROM employees;
END;
```
**Output:**
```
Procedure 'get_employee_count' created successfully.
```

#### **CREATE FUNCTION** - Create function
```sql
-- PostgreSQL
CREATE FUNCTION calculate_bonus(salary NUMERIC)
RETURNS NUMERIC AS $$
BEGIN
    RETURN salary * 0.10;
END;
$$ LANGUAGE plpgsql;
```
**Output:**
```
Function 'calculate_bonus' created successfully.
```

#### **ALTER PROCEDURE** - Modify procedure
```sql
ALTER PROCEDURE get_employee_count
AS
BEGIN
    SELECT COUNT(*) as total_employees FROM employees WHERE status = 'active';
END;
```
**Output:**
```
Procedure 'get_employee_count' altered successfully.
```

#### **ALTER FUNCTION** - Modify function
```sql
CREATE OR REPLACE FUNCTION calculate_bonus(salary NUMERIC)
RETURNS NUMERIC AS $$
BEGIN
    RETURN salary * 0.15;
END;
$$ LANGUAGE plpgsql;
```
**Output:**
```
Function 'calculate_bonus' replaced successfully.
```

#### **DROP PROCEDURE** - Delete procedure
```sql
DROP PROCEDURE get_employee_count;
```
**Output:**
```
Procedure 'get_employee_count' dropped successfully.
```

#### **DROP FUNCTION** - Delete function
```sql
DROP FUNCTION calculate_bonus;
```
**Output:**
```
Function 'calculate_bonus' dropped successfully.
```

#### **EXEC/EXECUTE** - Execute stored procedure
```sql
-- SQL Server
EXEC get_employee_count;

-- PostgreSQL
SELECT get_employee_count();
```
**Output:**
```
+-----------------+
| employee_count  |
+-----------------+
|             150 |
+-----------------+
```

#### **CALL** - Call procedure (MySQL)
```sql
CALL get_employee_count(@count);
SELECT @count;
```
**Output:**
```
+--------+
| @count |
+--------+
|    150 |
+--------+
```

---

### **Trigger Operations**

#### **CREATE TRIGGER** - Create trigger
```sql
CREATE TRIGGER before_employee_insert
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    SET NEW.created_at = NOW();
END;
```
**Output:**
```
Trigger 'before_employee_insert' created successfully.
```

#### **ALTER TRIGGER** - Modify trigger (SQL Server)
```sql
ALTER TRIGGER before_employee_insert
ON employees
AFTER INSERT
AS
BEGIN
    UPDATE employees SET modified_at = GETDATE() WHERE id IN (SELECT id FROM inserted);
END;
```
**Output:**
```
Trigger 'before_employee_insert' altered successfully.
```

#### **DROP TRIGGER** - Delete trigger
```sql
DROP TRIGGER before_employee_insert;
```
**Output:**
```
Trigger 'before_employee_insert' dropped successfully.
```

#### **ENABLE TRIGGER** - Enable trigger (SQL Server)
```sql
ENABLE TRIGGER before_employee_insert ON employees;
```
**Output:**
```
Trigger 'before_employee_insert' enabled.
```

#### **DISABLE TRIGGER** - Disable trigger
```sql
DISABLE TRIGGER before_employee_insert ON employees;
```
**Output:**
```
Trigger 'before_employee_insert' disabled.
```

#### **SHOW TRIGGERS** - List triggers
```sql
SHOW TRIGGERS;
```
**Output:**
```
+-------------------------+---------+-----------+------------------+
| Trigger                 | Event   | Table     | Statement        |
+-------------------------+---------+-----------+------------------+
| before_employee_insert  | INSERT  | employees | BEGIN ... END    |
| after_order_update      | UPDATE  | orders    | BEGIN ... END    |
+-------------------------+---------+-----------+------------------+
```

---

### **Sequence Operations**

#### **CREATE SEQUENCE** - Create sequence (PostgreSQL)
```sql
CREATE SEQUENCE employee_id_seq
    START WITH 1000
    INCREMENT BY 1
    MINVALUE 1000
    MAXVALUE 999999
    CACHE 20;
```
**Output:**
```
Sequence 'employee_id_seq' created successfully.
```

#### **ALTER SEQUENCE** - Modify sequence
```sql
ALTER SEQUENCE employee_id_seq RESTART WITH 5000;
```
**Output:**
```
Sequence 'employee_id_seq' altered successfully.
```

#### **DROP SEQUENCE** - Delete sequence
```sql
DROP SEQUENCE employee_id_seq;
```
**Output:**
```
Sequence 'employee_id_seq' dropped successfully.
```

#### **NEXTVAL** - Get next sequence value
```sql
SELECT NEXTVAL('employee_id_seq');
```
**Output:**
```
+---------+
| nextval |
+---------+
|    1000 |
+---------+
```

#### **CURRVAL** - Get current sequence value
```sql
SELECT CURRVAL('employee_id_seq');
```
**Output:**
```
+---------+
| currval |
+---------+
|    1000 |
+---------+
```

#### **SETVAL** - Set sequence value
```sql
SELECT SETVAL('employee_id_seq', 2000);
```
**Output:**
```
+--------+
| setval |
+--------+
|   2000 |
+--------+
```

---

### **Other DDL Commands**

#### **CREATE SYNONYM** - Create synonym (Oracle/SQL Server)
```sql
CREATE SYNONYM emp FOR employees;
```
**Output:**
```
Synonym 'emp' created for 'employees'.
```

#### **DROP SYNONYM** - Delete synonym
```sql
DROP SYNONYM emp;
```
**Output:**
```
Synonym 'emp' dropped successfully.
```

#### **CREATE DOMAIN** - Create domain (PostgreSQL)
```sql
CREATE DOMAIN email_type AS VARCHAR(100)
CHECK (VALUE ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');
```
**Output:**
```
Domain 'email_type' created successfully.
```

#### **DROP DOMAIN** - Delete domain
```sql
DROP DOMAIN email_type;
```
**Output:**
```
Domain 'email_type' dropped successfully.
```

#### **CREATE TYPE** - Create user-defined type
```sql
CREATE TYPE address AS (
    street VARCHAR(100),
    city VARCHAR(50),
    zipcode VARCHAR(10)
);
```
**Output:**
```
Type 'address' created successfully.
```

#### **DROP TYPE** - Delete user-defined type
```sql
DROP TYPE address;
```
**Output:**
```
Type 'address' dropped successfully.
```

#### **CREATE TABLESPACE** - Create tablespace (PostgreSQL)
```sql
CREATE TABLESPACE fast_space
LOCATION '/mnt/ssd/postgres/data';
```
**Output:**
```
Tablespace 'fast_space' created successfully.
```

#### **DROP TABLESPACE** - Delete tablespace
```sql
DROP TABLESPACE fast_space;
```
**Output:**
```
Tablespace 'fast_space' dropped successfully.
```

#### **COMMENT ON** - Add comments
```sql
COMMENT ON TABLE employees IS 'Employee master table';
COMMENT ON COLUMN employees.salary IS 'Annual salary in USD';
```
**Output:**
```
Comment added successfully.
```

---

## **2. DML (Data Manipulation Language)**

### **Insert Operations**

#### **INSERT INTO** - Insert single row
```sql
INSERT INTO employees (id, name, age, salary)
VALUES (1, 'John Doe', 30, 50000);
```
**Output:**
```
1 row inserted successfully.
```

#### **INSERT INTO SELECT** - Insert from query
```sql
INSERT INTO archived_employees
SELECT * FROM employees WHERE status = 'retired';
```
**Output:**
```
25 rows inserted into 'archived_employees'.
```

#### **INSERT IGNORE** - Insert ignoring errors (MySQL)
```sql
INSERT IGNORE INTO employees (id, name)
VALUES (1, 'Jane Doe');
```
**Output:**
```
0 rows inserted (duplicate key ignored).
```

#### **INSERT ON DUPLICATE KEY UPDATE** - Insert or update (MySQL)
```sql
INSERT INTO employees (id, name, salary)
VALUES (1, 'John Doe', 55000)
ON DUPLICATE KEY UPDATE salary = VALUES(salary);
```
**Output:**
```
1 row affected (updated existing row).
```

#### **INSERT ALL** - Multiple table inserts (Oracle)
```sql
INSERT ALL
    INTO sales VALUES (1, 100)
    INTO sales VALUES (2, 200)
SELECT * FROM dual;
```
**Output:**
```
2 rows inserted successfully.
```

#### **BULK INSERT** - Bulk data insertion (SQL Server)
```sql
BULK INSERT employees
FROM 'C:\data\employees.csv'
WITH (FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');
```
**Output:**
```
150 rows inserted from file.
```

---

### **Update Operations**

#### **UPDATE** - Update records
```sql
UPDATE employees
SET salary = 55000
WHERE id = 1;
```
**Output:**
```
1 row updated successfully.
```

#### **UPDATE FROM** - Update with join
```sql
UPDATE employees e
SET salary = salary * 1.1
FROM departments d
WHERE e.department_id = d.id AND d.name = 'Engineering';
```
**Output:**
```
45 rows updated successfully.
```

#### **UPDATE TOP** - Update limited rows (SQL Server)
```sql
UPDATE TOP (10) employees
SET status = 'inactive'
WHERE last_login < '2023-01-01';
```
**Output:**
```
10 rows updated successfully.
```

---

### **Delete Operations**

#### **DELETE FROM** - Delete records
```sql
DELETE FROM employees
WHERE status = 'terminated';
```
**Output:**
```
8 rows deleted successfully.
```

#### **DELETE TOP** - Delete limited rows (SQL Server)
```sql
DELETE TOP (100) FROM logs
WHERE log_date < '2024-01-01';
```
**Output:**
```
100 rows deleted successfully.
```

#### **DELETE CASCADE** - Cascading delete
```sql
-- Defined in foreign key constraint
DELETE FROM customers WHERE id = 5;
-- Also deletes related orders
```
**Output:**
```
1 row deleted from 'customers'.
15 rows deleted from 'orders' (cascade).
```

---

### **Merge Operations**

#### **MERGE** - Conditional insert/update/delete
```sql
MERGE INTO target_table t
USING source_table s
ON t.id = s.id
WHEN MATCHED THEN
    UPDATE SET t.value = s.value
WHEN NOT MATCHED THEN
    INSERT (id, value) VALUES (s.id, s.value);
```
**Output:**
```
10 rows merged (5 updated, 5 inserted).
```

#### **UPSERT** - Insert or update (PostgreSQL)
```sql
INSERT INTO employees (id, name, salary)
VALUES (1, 'John Doe', 55000)
ON CONFLICT (id)
DO UPDATE SET salary = EXCLUDED.salary;
```
**Output:**
```
1 row affected (inserted or updated).
```

#### **REPLACE** - Replace existing row (MySQL)
```sql
REPLACE INTO employees (id, name, salary)
VALUES (1, 'John Doe', 55000);
```
**Output:**
```
2 rows affected (1 deleted, 1 inserted).
```

---

### **Data Loading**

#### **LOAD DATA INFILE** - Load from file (MySQL)
```sql
LOAD DATA INFILE '/tmp/employees.csv'
INTO TABLE employees
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```
**Output:**
```
150 rows loaded from file.
```

#### **COPY** - Copy data (PostgreSQL)
```sql
COPY employees FROM '/tmp/employees.csv' 
WITH (FORMAT CSV, HEADER TRUE);
```
**Output:**
```
COPY 150
```

#### **BULK COLLECT** - Bulk data collection (Oracle)
```sql
DECLARE
    TYPE emp_tab IS TABLE OF employees%ROWTYPE;
    l_employees emp_tab;
BEGIN
    SELECT * BULK COLLECT INTO l_employees FROM employees;
END;
```
**Output:**
```
PL/SQL procedure completed successfully.
```

---

## **3. DQL (Data Query Language)**

### **Basic SELECT**

#### **SELECT** - Retrieve data
```sql
SELECT * FROM employees;
```
**Output:**
```
+----+------------+-----+--------+-----------+
| id | name       | age | salary | dept      |
+----+------------+-----+--------+-----------+
|  1 | John Doe   |  30 |  50000 | IT        |
|  2 | Jane Smith |  28 |  55000 | HR        |
|  3 | Bob Jones  |  35 |  60000 | Sales     |
+----+------------+-----+--------+-----------+
3 rows in set (0.01 sec)
```

#### **SELECT DISTINCT** - Unique values
```sql
SELECT DISTINCT department FROM employees;
```
**Output:**
```
+------------+
| department |
+------------+
| IT         |
| HR         |
| Sales      |
| Marketing  |
+------------+
4 rows in set (0.00 sec)
```

#### **SELECT TOP/LIMIT** - Limited rows
```sql
-- SQL Server
SELECT TOP 5 * FROM employees ORDER BY salary DESC;

-- MySQL/PostgreSQL
SELECT * FROM employees ORDER BY salary DESC LIMIT 5;
```
**Output:**
```
+----+-------------+-----+--------+
| id | name        | age | salary |
+----+-------------+-----+--------+
|  5 | Alice Brown |  40 |  95000 |
|  8 | David Lee   |  38 |  90000 |
| 12 | Emma Wilson |  35 |  85000 |
+----+-------------+-----+--------+
5 rows in set (0.00 sec)
```

#### **SELECT INTO** - Create table from query
```sql
-- SQL Server
SELECT * INTO new_employees FROM employees WHERE department = 'IT';

-- PostgreSQL
CREATE TABLE new_employees AS SELECT * FROM employees WHERE department = 'IT';
```
**Output:**
```
45 rows selected into table 'new_employees'.
```

#### **SELECT ALL** - All rows (default)
```sql
SELECT ALL name, salary FROM employees;
-- Same as SELECT name, salary FROM employees;
```
**Output:**
```
+-------------+--------+
| name        | salary |
+-------------+--------+
| John Doe    |  50000 |
| Jane Smith  |  55000 |
| John Doe    |  50000 | -- duplicates included
+-------------+--------+
```

---

### **Advanced SELECT Features**

#### **WITH (CTE)** - Common Table Expressions
```sql
WITH high_earners AS (
    SELECT * FROM employees WHERE salary > 70000
)
SELECT department, COUNT(*) as count, AVG(salary) as avg_sal
FROM high_earners
GROUP BY department;
```
**Output:**
```
+------------+-------+----------+
| department | count | avg_sal  |
+------------+-------+----------+
| IT         |    15 | 82000.00 |
| Sales      |     8 | 75000.00 |
+------------+-------+----------+
2 rows in set (0.01 sec)
```

#### **WITH RECURSIVE** - Recursive queries
```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    SELECT e.id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.id
)
SELECT * FROM employee_hierarchy ORDER BY level, name;
```
**Output:**
```
+----+-------------+------------+-------+
| id | name        | manager_id | level |
+----+-------------+------------+-------+
|  1 | CEO Name    |       NULL |     1 |
|  2 | VP Sales    |          1 |     2 |
|  3 | VP Tech     |          1 |     2 |
|  4 | Manager A   |          2 |     3 |
|  5 | Manager B   |          3 |     3 |
+----+-------------+------------+-------+
5 rows in set (0.02 sec)
```

#### **CONNECT BY** - Hierarchical queries (Oracle)
```sql
SELECT id, name, level
FROM employees
START WITH manager_id IS NULL
CONNECT BY PRIOR id = manager_id
ORDER BY level;
```
**Output:**
```
+----+-------------+-------+
| ID | NAME        | LEVEL |
+----+-------------+-------+
|  1 | CEO Name    |     1 |
|  2 | VP Sales    |     2 |
|  3 | VP Tech     |     2 |
+----+-------------+-------+
```

#### **FOR XML** - XML output (SQL Server)
```sql
SELECT id, name, department
FROM employees
FOR XML AUTO;
```
**Output:**
```
<employees id="1" name="John Doe" department="IT"/>
<employees id="2" name="Jane Smith" department="HR"/>
```

#### **FOR JSON** - JSON output
```sql
SELECT id, name, department
FROM employees
FOR JSON AUTO;
```
**Output:**
```
[{"id":1,"name":"John Doe","department":"IT"},
 {"id":2,"name":"Jane Smith","department":"HR"}]
```

---

## **4. DCL (Data Control Language)**

### **Permission Management**

#### **GRANT SELECT** - Grant read permission
```sql
GRANT SELECT ON employees TO user_readonly;
```
**Output:**
```
Grant succeeded.
```

#### **GRANT INSERT** - Grant insert permission
```sql
GRANT INSERT ON orders TO sales_team;
```
**Output:**
```
Grant succeeded.
```

#### **GRANT UPDATE** - Grant update permission
```sql
GRANT UPDATE ON employees TO hr_manager;
```
**Output:**
```
Grant succeeded.
```

#### **GRANT DELETE** - Grant delete permission
```sql
GRANT DELETE ON logs TO admin_user;
```
**Output:**
```
Grant succeeded.
```

#### **GRANT ALL PRIVILEGES** - Grant all permissions
```sql
GRANT ALL PRIVILEGES ON DATABASE company_db TO admin_user;
```
**Output:**
```
Grant succeeded.
```

#### **GRANT EXECUTE** - Grant execution permission
```sql
GRANT EXECUTE ON PROCEDURE get_employee_count TO app_user;
```
**Output:**
```
Grant succeeded.
```

#### **GRANT WITH GRANT OPTION** - Allow permission granting
```sql
GRANT SELECT ON employees TO manager_user WITH GRANT OPTION;
```
**Output:**
```
Grant succeeded (with grant option).
```

---

### **Revoke Operations**

#### **REVOKE SELECT** - Remove read permission
```sql
REVOKE SELECT ON employees FROM user_readonly;
```
**Output:**
```
Revoke succeeded.
```

#### **REVOKE ALL PRIVILEGES** - Remove all permissions
```sql
REVOKE ALL PRIVILEGES ON employees FROM temp_user;
```
**Output:**
```
Revoke succeeded.
```

---

### **Role Management**

#### **CREATE ROLE** - Create role
```sql
CREATE ROLE sales_team;
```
**Output:**
```
Role 'sales_team' created successfully.
```

#### **ALTER ROLE** - Modify role
```sql
ALTER ROLE sales_team WITH LOGIN PASSWORD 'secure123';
```
**Output:**
```
Role 'sales_team' altered successfully.
```

#### **DROP ROLE** - Delete role
```sql
DROP ROLE sales_team;
```
**Output:**
```
Role 'sales_team' dropped successfully.
```

#### **SET ROLE** - Activate role
```sql
SET ROLE sales_team;
```
**Output:**
```
Role set to 'sales_team'.
```

#### **GRANT ROLE** - Assign role
```sql
GRANT sales_team TO john_doe;
```
**Output:**
```
Role 'sales_team' granted to user 'john_doe'.
```

---

### **User Management**

#### **CREATE USER** - Create user
```sql
CREATE USER john_doe WITH PASSWORD 'secure_password';
```
**Output:**
```
User 'john_doe' created successfully.
```

#### **ALTER USER** - Modify user
```sql
ALTER USER john_doe WITH PASSWORD 'new_password';
```
**Output:**
```
User 'john_doe' altered successfully.
```

#### **DROP USER** - Delete user
```sql
DROP USER john_doe;
```
**Output:**
```
User 'john_doe' dropped successfully.
```

#### **RENAME USER** - Rename user (MySQL)
```sql
RENAME USER john_doe TO john_smith;
```
**Output:**
```
User renamed from 'john_doe' to 'john_smith'.
```

#### **SET PASSWORD** - Set user password
```sql
SET PASSWORD FOR john_doe = 'new_secure_password';
```
**Output:**
```
Password updated for user 'john_doe'.
```

#### **SHOW GRANTS** - Display permissions
```sql
SHOW GRANTS FOR john_doe;
```
**Output:**
```
+---------------------------------------------------------------+
| Grants for john_doe@localhost                                 |
+---------------------------------------------------------------+
| GRANT SELECT ON company_db.* TO 'john_doe'@'localhost'       |
| GRANT INSERT ON company_db.orders TO 'john_doe'@'localhost'  |
+---------------------------------------------------------------+
2 rows in set (0.00 sec)
```

---

## **5. TCL (Transaction Control Language)**

### **Transaction Commands**

#### **BEGIN TRANSACTION/START TRANSACTION** - Start transaction
```sql
-- MySQL/PostgreSQL
START TRANSACTION;

-- SQL Server
BEGIN TRANSACTION;
```
**Output:**
```
Transaction started.
```

#### **COMMIT** - Save changes
```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```
**Output:**
```
Transaction committed successfully.
2 rows affected.
```

#### **ROLLBACK** - Undo changes
```sql
START TRANSACTION;
DELETE FROM employees WHERE department = 'IT';
-- Oops, mistake!
ROLLBACK;
```
**Output:**
```
Transaction rolled back.
Changes discarded.
```

#### **SAVEPOINT** - Create savepoint
```sql
START TRANSACTION;
INSERT INTO orders (id, amount) VALUES (1, 100);
SAVEPOINT sp1;
INSERT INTO orders (id, amount) VALUES (2, 200);
SAVEPOINT sp2;
INSERT INTO orders (id, amount) VALUES (3, 300);
```
**Output:**
```
Savepoint 'sp1' created.
Savepoint 'sp2' created.
```

#### **RELEASE SAVEPOINT** - Remove savepoint
```sql
RELEASE SAVEPOINT sp1;
```
**Output:**
```
Savepoint 'sp1' released.
```

#### **ROLLBACK TO SAVEPOINT** - Rollback to savepoint
```sql
ROLLBACK TO SAVEPOINT sp1;
-- Only rolls back after sp1
```
**Output:**
```
Rolled back to savepoint 'sp1'.
Last 2 inserts undone.
```

#### **SET TRANSACTION** - Set transaction properties
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```
**Output:**
```
Transaction isolation level set to SERIALIZABLE.
```

#### **SET AUTOCOMMIT** - Toggle autocommit
```sql
SET AUTOCOMMIT = 0; -- Disable
SET AUTOCOMMIT = 1; -- Enable
```
**Output:**
```
Autocommit disabled.
```

---

### **Isolation Levels**

#### **READ UNCOMMITTED** - Lowest isolation
```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SELECT * FROM accounts;
```
**Output:**
```
Isolation level: READ UNCOMMITTED
(May see uncommitted changes from other transactions)
```

#### **READ COMMITTED** - Default for many databases
```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```
**Output:**
```
Isolation level: READ COMMITTED
(Only sees committed changes)
```

#### **REPEATABLE READ** - Prevent dirty & non-repeatable reads
```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```
**Output:**
```
Isolation level: REPEATABLE READ
(Same query returns same results within transaction)
```

#### **SERIALIZABLE** - Highest isolation
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```
**Output:**
```
Isolation level: SERIALIZABLE
(Complete isolation from other transactions)
```

---

## **6. SQL Operators**

### **Arithmetic Operators**

```sql
SELECT 
    10 + 5 AS addition,        -- 15
    10 - 5 AS subtraction,     -- 5
    10 * 5 AS multiplication,  -- 50
    10 / 5 AS division,        -- 2
    10 % 3 AS modulo,          -- 1
    10 DIV 3 AS int_division,  -- 3 (MySQL)
    2 ^ 3 AS power;            -- 8 (PostgreSQL)
```
**Output:**
```
+----------+-------------+----------------+----------+--------+--------------+-------+
| addition | subtraction | multiplication | division | modulo | int_division | power |
+----------+-------------+----------------+----------+--------+--------------+-------+
|       15 |           5 |             50 |        2 |      1 |            3 |     8 |
+----------+-------------+----------------+----------+--------+--------------+-------+
```

---

### **Comparison Operators**

```sql
SELECT * FROM employees
WHERE salary = 50000          -- Equal
  OR salary != 45000          -- Not equal
  OR salary <> 45000          -- Not equal (alternative)
  OR salary < 60000           -- Less than
  OR salary > 40000           -- Greater than
  OR salary <= 50000          -- Less than or equal
  OR salary >= 50000          -- Greater than or equal
  OR salary <=> NULL;         -- NULL-safe equal (MySQL)
```
**Output:**
```
+----+------------+--------+
| id | name       | salary |
+----+------------+--------+
|  1 | John Doe   |  50000 |
|  2 | Jane Smith |  55000 |
+----+------------+--------+
```

---

### **Logical Operators**

```sql
SELECT * FROM employees
WHERE (department = 'IT' AND salary > 60000)
   OR (department = 'Sales' AND salary > 50000)
   AND NOT status = 'inactive';
```
**Output:**
```
+----+-------------+------------+--------+--------+
| id | name        | department | salary | status |
+----+-------------+------------+--------+--------+
|  5 | Alice Brown | IT         |  75000 | active |
|  8 | Bob Wilson  | Sales      |  65000 | active |
+----+-------------+------------+--------+--------+
```

---

### **Set Operators**

#### **UNION** - Combine unique results
```sql
SELECT name FROM employees WHERE department = 'IT'
UNION
SELECT name FROM employees WHERE department = 'HR';
```
**Output:**
```
+-------------+
| name        |
+-------------+
| John Doe    |
| Jane Smith  |
| Bob Wilson  |
| Alice Brown |
+-------------+
4 rows (duplicates removed)
```

#### **UNION ALL** - Combine all results
```sql
SELECT name FROM employees WHERE department = 'IT'
UNION ALL
SELECT name FROM employees WHERE department = 'HR';
```
**Output:**
```
+-------------+
| name        |
+-------------+
| John Doe    |
| Jane Smith  |
| Bob Wilson  |
| Alice Brown |
| John Doe    | -- duplicate included
+-------------+
5 rows (duplicates kept)
```

#### **INTERSECT** - Common rows
```sql
SELECT name FROM employees_2023
INTERSECT
SELECT name FROM employees_2024;
```
**Output:**
```
+-------------+
| name        |
+-------------+
| John Doe    |
| Jane Smith  |
+-------------+
2 rows (employees in both years)
```

#### **EXCEPT/MINUS** - Difference
```sql
SELECT name FROM employees_2023
EXCEPT  -- MINUS in Oracle
SELECT name FROM employees_2024;
```
**Output:**
```
+-------------+
| name        |
+-------------+
| Bob Wilson  |
+-------------+
1 row (only in 2023)
```

---

### **Special Operators**

#### **IN** - Value in list
```sql
SELECT * FROM employees 
WHERE department IN ('IT', 'HR', 'Sales');
```
**Output:**
```
+----+------------+------------+
| id | name       | department |
+----+------------+------------+
|  1 | John Doe   | IT         |
|  2 | Jane Smith | HR         |
|  3 | Bob Jones  | Sales      |
+----+------------+------------+
```

#### **BETWEEN** - Range check
```sql
SELECT * FROM employees 
WHERE salary BETWEEN 50000 AND 70000;
```
**Output:**
```
+----+-------------+--------+
| id | name        | salary |
+----+-------------+--------+
|  1 | John Doe    |  50000 |
|  2 | Jane Smith  |  55000 |
|  3 | Bob Jones   |  60000 |
+----+-------------+--------+
```

#### **LIKE** - Pattern matching
```sql
SELECT * FROM employees 
WHERE name LIKE 'J%'      -- Starts with J
   OR name LIKE '%Smith'  -- Ends with Smith
   OR name LIKE '%on%';   -- Contains 'on'
```
**Output:**
```
+----+-------------+
| id | name        |
+----+-------------+
|  1 | John Doe    |
|  2 | Jane Smith  |
|  3 | Bob Johnson |
+----+-------------+
```

#### **IS NULL** - Null check
```sql
SELECT * FROM employees 
WHERE manager_id IS NULL;
```
**Output:**
```
+----+----------+------------+
| id | name     | manager_id |
+----+----------+------------+
|  1 | CEO Name |       NULL |
+----+----------+------------+
```

#### **EXISTS** - Subquery returns rows
```sql
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.id
);
```
**Output:**
```
+----+---------------+
| id | customer_name |
+----+---------------+
|  1 | John Doe      |
|  3 | Jane Smith    |
+----+---------------+
2 rows (customers with orders)
```

---

## **7. SQL Functions**

### **Aggregate Functions**

```sql
SELECT 
    COUNT(*) AS total_employees,
    COUNT(DISTINCT department) AS unique_depts,
    SUM(salary) AS total_payroll,
    AVG(salary) AS average_salary,
    MIN(salary) AS lowest_salary,
    MAX(salary) AS highest_salary,
    STDDEV(salary) AS salary_stddev,
    VARIANCE(salary) AS salary_variance
FROM employees;
```
**Output:**
```
+------------------+--------------+---------------+-----------------+---------------+----------------+---------------+-----------------+
| total_employees  | unique_depts | total_payroll | average_salary  | lowest_salary | highest_salary | salary_stddev | salary_variance |
+------------------+--------------+---------------+-----------------+---------------+----------------+---------------+-----------------+
|              150 |            5 |      9750000  |       65000.00  |         45000 |         120000 |      15000.50 |    225015000.25 |
+------------------+--------------+---------------+-----------------+---------------+----------------+---------------+-----------------+
```

#### **GROUP_CONCAT/STRING_AGG** - Concatenate grouped values
```sql
-- MySQL
SELECT department, GROUP_CONCAT(name ORDER BY name SEPARATOR ', ') AS employees
FROM employees
GROUP BY department;

-- PostgreSQL
SELECT department, STRING_AGG(name, ', ' ORDER BY name) AS employees
FROM employees
GROUP BY department;
```
**Output:**
```
+------------+--------------------------------+
| department | employees                      |
+------------+--------------------------------+
| IT         | Alice Brown, John Doe, Mike Lee|
| HR         | Jane Smith, Sarah Wilson       |
| Sales      | Bob Jones, Tom Davis           |
+------------+--------------------------------+
```

---

### **String Functions**

```sql
SELECT 
    CONCAT('Hello', ' ', 'World') AS concat_result,           -- Hello World
    LENGTH('Hello') AS length_result,                         -- 5
    UPPER('hello') AS upper_result,                           -- HELLO
    LOWER('WORLD') AS lower_result,                           -- world
    SUBSTRING('Hello World', 1, 5) AS substring_result,       -- Hello
    TRIM('  spaces  ') AS trim_result,                        -- spaces
    REPLACE('Hello World', 'World', 'SQL') AS replace_result, -- Hello SQL
    REVERSE('Hello') AS reverse_result,                       -- olleH
    LPAD('5', 3, '0') AS lpad_result,                        -- 005
    RPAD('5', 3, '0') AS rpad_result;                        -- 500
```
**Output:**
```
+---------------+---------------+--------------+--------------+------------------+--------------+-----------------+----------------+-------------+-------------+
| concat_result | length_result | upper_result | lower_result | substring_result | trim_result  | replace_result  | reverse_result | lpad_result | rpad_result |
+---------------+---------------+--------------+--------------+------------------+--------------+-----------------+----------------+-------------+-------------+
| Hello World   |             5 | HELLO        | world        | Hello            | spaces       | Hello SQL       | olleH          | 005         | 500         |
+---------------+---------------+--------------+--------------+------------------+--------------+-----------------+----------------+-------------+-------------+
```

---

### **Numeric Functions**

```sql
SELECT 
    ABS(-15) AS absolute,              -- 15
    SIGN(-10) AS sign_value,           -- -1
    CEIL(4.3) AS ceiling,              -- 5
    FLOOR(4.8) AS floor_value,         -- 4
    ROUND(4.567, 2) AS rounded,        -- 4.57
    POWER(2, 3) AS power_result,       -- 8
    SQRT(16) AS square_root,           -- 4
    MOD(10, 3) AS modulo,              -- 1
    RAND() AS random_number;           -- 0.xxxxx
```
**Output:**
```
+----------+------------+---------+-------------+---------+--------------+-------------+--------+---------------+
| absolute | sign_value | ceiling | floor_value | rounded | power_result | square_root | modulo | random_number |
+----------+------------+---------+-------------+---------+--------------+-------------+--------+---------------+
|       15 |         -1 |       5 |           4 |    4.57 |            8 |           4 |      1 |    0.73214891 |
+----------+------------+---------+-------------+---------+--------------+-------------+--------+---------------+
```

---

### **Date/Time Functions**

```sql
SELECT 
    NOW() AS current_datetime,
    CURRENT_DATE AS current_date,
    CURRENT_TIME AS current_time,
    YEAR(NOW()) AS year_value,
    MONTH(NOW()) AS month_value,
    DAY(NOW()) AS day_value,
    HOUR(NOW()) AS hour_value,
    DATE_ADD(CURRENT_DATE, INTERVAL 7 DAY) AS week_later,
    DATEDIFF('2024-12-31', '2024-01-01') AS days_diff;
```
**Output:**
```
+---------------------+--------------+--------------+------------+-------------+-----------+------------+-------------+-----------+
| current_datetime    | current_date | current_time | year_value | month_value | day_value | hour_value | week_later  | days_diff |
+---------------------+--------------+--------------+------------+-------------+-----------+------------+-------------+-----------+
| 2024-11-12 14:30:45 | 2024-11-12   | 14:30:45     |       2024 |          11 |        12 |         14 | 2024-11-19  |       365 |
+---------------------+--------------+--------------+------------+-------------+-----------+------------+-------------+-----------+
```

---

### **Conversion Functions**

```sql
SELECT 
    CAST('123' AS INTEGER) AS cast_to_int,              -- 123
    CAST(123.45 AS CHAR) AS cast_to_char,               -- '123.45'
    CONVERT('2024-01-15', DATE) AS convert_to_date,     -- 2024-01-15
    TO_CHAR(12345.67, '$99,999.99') AS formatted_money; -- $12,345.67
```
**Output:**
```
+-------------+--------------+------------------+-----------------+
| cast_to_int | cast_to_char | convert_to_date  | formatted_money |
+-------------+--------------+------------------+-----------------+
|         123 | 123.45       | 2024-01-15       | $12,345.67      |
+-------------+--------------+------------------+-----------------+
```

---

### **NULL Functions**

```sql
SELECT 
    COALESCE(NULL, NULL, 'default', 'backup') AS coalesce_result,  -- 'default'
    IFNULL(NULL, 'replacement') AS ifnull_result,                  -- 'replacement'
    NULLIF(5, 5) AS nullif_same,                                   -- NULL
    NULLIF(5, 10) AS nullif_different;                             -- 5
```
**Output:**
```
+-----------------+----------------+-------------+------------------+
| coalesce_result | ifnull_result  | nullif_same | nullif_different |
+-----------------+----------------+-------------+------------------+
| default         | replacement    |        NULL |                5 |
+-----------------+----------------+-------------+------------------+
```

---

### **Window/Analytic Functions**

```sql
SELECT 
    name,
    department,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rank_pos,
    DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rank_pos,
    LAG(salary, 1) OVER (PARTITION BY department ORDER BY salary) AS prev_salary,
    LEAD(salary, 1) OVER (PARTITION BY department ORDER BY salary) AS next_salary,
    SUM(salary) OVER (PARTITION BY department) AS dept_total
FROM employees;
```
**Output:**
```
+-------------+------------+--------+---------+----------+-----------------+-------------+-------------+------------+
| name        | department | salary | row_num | rank_pos | dense_rank_pos  | prev_salary | next_salary | dept_total |
+-------------+------------+--------+---------+----------+-----------------+-------------+-------------+------------+
| Alice Brown | IT         |  95000 |       1 |        1 |               1 |        NULL |       85000 |     350000 |
| David Lee   | IT         |  85000 |       2 |        2 |               2 |       95000 |       75000 |     350000 |
| John Doe    | IT         |  75000 |       3 |        3 |               3 |       85000 |       65000 |     350000 |
| Mike Smith  | IT         |  65000 |       4 |        4 |               4 |       75000 |        NULL |     350000 |
+-------------+------------+--------+---------+----------+-----------------+-------------+-------------+------------+
```

---

### **Conditional Functions**

#### **CASE** - Case expression
```sql
SELECT 
    name,
    salary,
    CASE 
        WHEN salary < 50000 THEN 'Low'
        WHEN salary BETWEEN 50000 AND 80000 THEN 'Medium'
        WHEN salary > 80000 THEN 'High'
        ELSE 'Unknown'
    END AS salary_category
FROM employees;
```
**Output:**
```
+-------------+--------+------------------+
| name        | salary | salary_category  |
+-------------+--------+------------------+
| John Doe    |  50000 | Medium           |
| Jane Smith  |  55000 | Medium           |
| Alice Brown |  95000 | High             |
| Bob Wilson  |  45000 | Low              |
+-------------+--------+------------------+
```

#### **IF** - If condition (MySQL)
```sql
SELECT 
    name,
    salary,
    IF(salary > 70000, 'High Earner', 'Standard') AS category
FROM employees;
```
**Output:**
```
+-------------+--------+--------------+
| name        | salary | category     |
+-------------+--------+--------------+
| John Doe    |  50000 | Standard     |
| Alice Brown |  95000 | High Earner  |
+-------------+--------+--------------+
```

---

### **JSON Functions** (PostgreSQL/MySQL 5.7+)

```sql
SELECT 
    JSON_OBJECT('name', 'John', 'age', 30) AS json_obj,
    JSON_ARRAY('IT', 'HR', 'Sales') AS json_arr,
    JSON_EXTRACT('{"name":"John","age":30}', '$.name') AS extracted_value,
    JSON_VALID('{"name":"John"}') AS is_valid;
```
**Output:**
```
+---------------------------+---------------------+-----------------+----------+
| json_obj                  | json_arr            | extracted_value | is_valid |
+---------------------------+---------------------+-----------------+----------+
| {"name":"John","age":30}  | ["IT","HR","Sales"] | "John"          |        1 |
+---------------------------+---------------------+-----------------+----------+
```

---

## **8. JOIN Operations**

### **INNER JOIN**
```sql
SELECT e.name, e.salary, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
```
**Output:**
```
+-------------+--------+-----------------+
| name        | salary | department_name |
+-------------+--------+-----------------+
| John Doe    |  50000 | IT              |
| Jane Smith  |  55000 | HR              |
| Bob Jones   |  60000 | Sales           |
+-------------+--------+-----------------+
```

### **LEFT JOIN**
```sql
SELECT c.name, o.order_id, o.total
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```
**Output:**
```
+-------------+----------+--------+
| name        | order_id | total  |
+-------------+----------+--------+
| John Doe    |        1 | 100.00 |
| John Doe    |        3 | 250.00 |
| Jane Smith  |     NULL |   NULL | -- No orders
+-------------+----------+--------+
```

### **RIGHT JOIN**
```sql
SELECT e.name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;
```
**Output:**
```
+-------------+-----------------+
| name        | department_name |
+-------------+-----------------+
| John Doe    | IT              |
| Jane Smith  | HR              |
| NULL        | Legal           | -- No employees
+-------------+-----------------+
```

### **FULL OUTER JOIN**
```sql
SELECT e.name, d.department_name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;
```
**Output:**
```
+-------------+-----------------+
| name        | department_name |
+-------------+-----------------+
| John Doe    | IT              |
| Jane Smith  | NULL            | -- No dept
| NULL        | Legal           | -- No employees
+-------------+-----------------+
```

### **CROSS JOIN**
```sql
SELECT p.product_name, c.category_name
FROM products p
CROSS JOIN categories c
LIMIT 5;
```
**Output:**
```
+--------------+----------------+
| product_name | category_name  |
+--------------+----------------+
| Laptop       | Electronics    |
| Laptop       | Clothing       |
| Laptop       | Food           |
| Mouse        | Electronics    |
| Mouse        | Clothing       |
+--------------+----------------+
```

---

## **9. Performance & Optimization**

### **EXPLAIN** - Show execution plan
```sql
EXPLAIN SELECT * FROM employees WHERE salary > 70000;
```
**Output:**
```
+----+-------------+-----------+-------+---------------+---------+---------+------+------+-------------+
| id | select_type | table     | type  | possible_keys | key     | key_len | ref  | rows | Extra       |
+----+-------------+-----------+-------+---------------+---------+---------+------+------+-------------+
|  1 | SIMPLE      | employees | range | idx_salary    | idx_sal |       5 | NULL |   25 | Using where |
+----+-------------+-----------+-------+---------------+---------+---------+------+------+-------------+
```

### **EXPLAIN ANALYZE** - Analyze execution
```sql
EXPLAIN ANALYZE 
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id;
```
**Output:**
```
Hash Join  (cost=15.45..45.23 rows=150 width=64) (actual time=0.123..2.456 rows=150 loops=1)
  Hash Cond: (e.department_id = d.id)
  ->  Seq Scan on employees e  (cost=0.00..23.50 rows=150 width=36) (actual time=0.012..0.567 rows=150 loops=1)
  ->  Hash  (cost=12.00..12.00 rows=5 width=32) (actual time=0.089..0.090 rows=5 loops=1)
        ->  Seq Scan on departments d  (cost=0.00..12.00 rows=5 width=32) (actual time=0.008..0.015 rows=5 loops=1)
Planning Time: 0.234 ms
Execution Time: 2.789 ms
```

---

## **10. Administration Commands**

### **ANALYZE TABLE** - Update statistics
```sql
ANALYZE TABLE employees;
```
**Output:**
```
+----------------------+---------+----------+----------+
| Table                | Op      | Msg_type | Msg_text |
+----------------------+---------+----------+----------+
| company_db.employees | analyze | status   | OK       |
+----------------------+---------+----------+----------+
```

### **OPTIMIZE TABLE** - Optimize table (MySQL)
```sql
OPTIMIZE TABLE employees;
```
**Output:**
```
+----------------------+----------+----------+-------------------------------------------------------------------+
| Table                | Op       | Msg_type | Msg_text                                                          |
+----------------------+----------+----------+-------------------------------------------------------------------+
| company_db.employees | optimize | note     | Table does not support optimize, doing recreate + analyze instead |
| company_db.employees | optimize | status   | OK                                                                |
+----------------------+----------+----------+-------------------------------------------------------------------+
```

### **VACUUM** - Reclaim storage (PostgreSQL)
```sql
VACUUM employees;
```
**Output:**
```
VACUUM completed successfully.
Reclaimed 1024 KB of storage.
```

### **SHOW PROCESSLIST** - Show processes (MySQL)
```sql
SHOW PROCESSLIST;
```
**Output:**
```
+----+------+-----------+------------+---------+------+-------+------------------+
| Id | User | Host      | db         | Command | Time | State | Info             |
+----+------+-----------+------------+---------+------+-------+------------------+
|  1 | root | localhost | company_db | Query   |    0 | init  | SHOW PROCESSLIST |
|  5 | app  | 10.0.0.5  | company_db | Sleep   |  145 |       | NULL             |
+----+------+-----------+------------+---------+------+-------+------------------+
```

### **SHOW VARIABLES** - Show variables
```sql
SHOW VARIABLES LIKE 'max_connections';
```
**Output:**
```
+-----------------+-------+
| Variable_name   | Value |
+-----------------+-------+
| max_connections | 151   |
+-----------------+-------+
```

---

## **11. Advanced Features**

### **Partitioning**

#### **PARTITION BY RANGE**
```sql
CREATE TABLE sales (
    id INT,
    sale_date DATE,
    amount DECIMAL(10,2)
) PARTITION BY RANGE (YEAR(sale_date)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025)
);
```
**Output:**
```
Table 'sales' created with 3 partitions.
```

---

### **Full-Text Search**

```sql
-- Create full-text index
CREATE FULLTEXT INDEX ft_idx ON articles(title, content);

-- Search
SELECT * FROM articles
WHERE MATCH(title, content) AGAINST('database performance' IN NATURAL LANGUAGE MODE);
```
**Output:**
```
+----+-------------------------+------------+
| id | title                   | relevance  |
+----+-------------------------+------------+
|  5 | Database Optimization   |   15.34521 |
| 12 | Performance Tuning Tips |   12.89032 |
+----+-------------------------+------------+
```

---

## **Summary Table: Command Categories**

| Category | Purpose | Key Commands |
|----------|---------|--------------|
| **DDL** | Define structure | CREATE, ALTER, DROP, TRUNCATE |
| **DML** | Manipulate data | INSERT, UPDATE, DELETE, MERGE |
| **DQL** | Query data | SELECT, WITH, JOIN |
| **DCL** | Control access | GRANT, REVOKE |
| **TCL** | Control transactions | BEGIN, COMMIT, ROLLBACK, SAVEPOINT |

---

## **Quick Reference: Common Patterns**

### **Create and Populate Table**
```sql
CREATE TABLE test_table (id INT, name VARCHAR(100));
INSERT INTO test_table VALUES (1, 'Test'), (2, 'Data');
SELECT * FROM test_table;
```

### **Update with Condition**
```sql
UPDATE employees SET salary = salary * 1.1 WHERE department = 'IT';
```

### **Delete with Subquery**
```sql
DELETE FROM orders WHERE customer_id IN (
    SELECT id FROM customers WHERE status = 'inactive'
);
```

### **Complex Query with CTE and Window Function**
```sql
WITH ranked_employees AS (
    SELECT 
        name, 
        department, 
        salary,
        RANK() OVER (PARTITION BY department ORDER BY salary DESC) as rank
    FROM employees
)
SELECT * FROM ranked_employees WHERE rank <= 3;
```

---

## **12. Database-Specific Features**

### **MySQL Specific Commands**

#### **SHOW MASTER STATUS** - Replication master status
```sql
SHOW MASTER STATUS;
```
**Output:**
```
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000003 |      154 |              |                  |
+------------------+----------+--------------+------------------+
```

#### **SHOW SLAVE STATUS** - Replication slave status
```sql
SHOW SLAVE STATUS\G
```
**Output:**
```
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 192.168.1.10
                  Master_User: repl_user
                  Master_Port: 3306
            Slave_IO_Running: Yes
           Slave_SQL_Running: Yes
         Seconds_Behind_Master: 0
```

#### **START SLAVE / STOP SLAVE**
```sql
START SLAVE;
```
**Output:**
```
Slave started successfully.
```

#### **SET GLOBAL** - Set global variable
```sql
SET GLOBAL max_connections = 200;
```
**Output:**
```
Global variable 'max_connections' set to 200.
```

---

### **PostgreSQL Specific Commands**

#### **COPY** - Copy data to/from files
```sql
-- Export to CSV
COPY employees TO '/tmp/employees.csv' WITH (FORMAT CSV, HEADER TRUE);

-- Import from CSV
COPY employees FROM '/tmp/employees.csv' WITH (FORMAT CSV, HEADER TRUE);
```
**Output:**
```
COPY 150
(150 rows copied)
```

#### **LISTEN/NOTIFY** - Pub/sub messaging
```sql
-- Session 1: Listen
LISTEN channel_orders;

-- Session 2: Notify
NOTIFY channel_orders, 'New order #12345';
```
**Output:**
```
Asynchronous notification "channel_orders" with payload "New order #12345" received from server process with PID 1234.
```

#### **CREATE EXTENSION** - Install extension
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
CREATE EXTENSION IF NOT EXISTS "postgis";
```
**Output:**
```
Extension "uuid-ossp" created successfully.
Extension "pg_trgm" created successfully.
Extension "postgis" created successfully.
```

#### **VACUUM FULL** - Full vacuum
```sql
VACUUM FULL VERBOSE employees;
```
**Output:**
```
INFO:  vacuuming "public.employees"
INFO:  "employees": found 0 removable, 150 nonremovable row versions in 5 pages
DETAIL:  0 dead row versions cannot be removed yet.
CPU: user: 0.01 s, system: 0.00 s, elapsed: 0.02 s.
VACUUM
```

#### **CLUSTER** - Cluster table by index
```sql
CLUSTER employees USING idx_employee_name;
```
**Output:**
```
Table "employees" clustered successfully using index "idx_employee_name".
```

---

### **SQL Server Specific Commands**

#### **GO** - Batch separator
```sql
CREATE TABLE test1 (id INT);
GO
INSERT INTO test1 VALUES (1);
GO
SELECT * FROM test1;
GO
```
**Output:**
```
Command completed successfully.
(1 row affected)
+----+
| id |
+----+
|  1 |
+----+
```

#### **EXEC sp_** - System stored procedures
```sql
-- Show database info
EXEC sp_databases;

-- Show table info
EXEC sp_help 'employees';

-- Show who is online
EXEC sp_who2;
```
**Output:**
```
+---------------+---------------+
| DATABASE_NAME | DATABASE_SIZE |
+---------------+---------------+
| master        |          10   |
| company_db    |         250   |
+---------------+---------------+
```

#### **DBCC** - Database consistency checker
```sql
-- Check database integrity
DBCC CHECKDB('company_db');

-- Show database statistics
DBCC SHOW_STATISTICS('employees', 'idx_employee_name');

-- Free procedure cache
DBCC FREEPROCCACHE;
```
**Output:**
```
CHECKDB found 0 allocation errors and 0 consistency errors in database 'company_db'.
DBCC execution completed. If DBCC printed error messages, contact your system administrator.
```

#### **BULK INSERT**
```sql
BULK INSERT employees
FROM 'C:\data\employees.csv'
WITH (
    FIELDTERMINATOR = ',',
    ROWTERMINATOR = '\n',
    FIRSTROW = 2
);
```
**Output:**
```
(150 rows affected)
```

#### **MERGE** - Merge statement
```sql
MERGE INTO target_employees AS target
USING source_employees AS source
ON target.id = source.id
WHEN MATCHED THEN
    UPDATE SET target.salary = source.salary
WHEN NOT MATCHED THEN
    INSERT (id, name, salary) VALUES (source.id, source.name, source.salary)
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```
**Output:**
```
(45 rows affected)
15 rows updated, 20 rows inserted, 10 rows deleted.
```

#### **OUTPUT Clause**
```sql
DELETE FROM employees
OUTPUT DELETED.id, DELETED.name, DELETED.salary
WHERE department = 'Temp';
```
**Output:**
```
+----+-------------+--------+
| id | name        | salary |
+----+-------------+--------+
|  5 | Temp Worker |  35000 |
|  8 | Intern John |  30000 |
+----+-------------+--------+
2 rows deleted.
```

---

### **Oracle Specific Commands**

#### **DUAL** - Dummy table
```sql
SELECT SYSDATE FROM DUAL;
SELECT 1+1 FROM DUAL;
```
**Output:**
```
+-----------+
| SYSDATE   |
+-----------+
| 12-NOV-24 |
+-----------+

+-------+
| 1+1   |
+-------+
|     2 |
+-------+
```

#### **ROWNUM** - Row number
```sql
SELECT * FROM employees WHERE ROWNUM <= 10;
```
**Output:**
```
+----+------------+--------+
| id | name       | salary |
+----+------------+--------+
|  1 | John Doe   |  50000 |
|  2 | Jane Smith |  55000 |
... (10 rows total)
+----+------------+--------+
```

#### **CONNECT BY** - Hierarchical query
```sql
SELECT LEVEL, id, name, manager_id,
       SYS_CONNECT_BY_PATH(name, '/') AS path
FROM employees
START WITH manager_id IS NULL
CONNECT BY PRIOR id = manager_id
ORDER BY LEVEL;
```
**Output:**
```
+-------+----+-------------+------------+-------------------------+
| LEVEL | ID | NAME        | MANAGER_ID | PATH                    |
+-------+----+-------------+------------+-------------------------+
|     1 |  1 | CEO         |       NULL | /CEO                    |
|     2 |  2 | VP Sales    |          1 | /CEO/VP Sales           |
|     2 |  3 | VP Tech     |          1 | /CEO/VP Tech            |
|     3 |  4 | Manager IT  |          3 | /CEO/VP Tech/Manager IT |
+-------+----+-------------+------------+-------------------------+
```

#### **FLASHBACK** - Query historical data
```sql
-- Flashback to timestamp
SELECT * FROM employees 
AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '1' HOUR);

-- Flashback to SCN
SELECT * FROM employees 
AS OF SCN 1234567;
```
**Output:**
```
+----+------------+--------+
| id | name       | salary |
+----+------------+--------+
|  1 | John Doe   |  45000 | -- Old salary from 1 hour ago
|  2 | Jane Smith |  50000 |
+----+------------+--------+
```

#### **PIVOT/UNPIVOT** - Pivot operations
```sql
-- PIVOT
SELECT * FROM (
    SELECT department, quarter, sales
    FROM quarterly_sales
)
PIVOT (
    SUM(sales) FOR quarter IN ('Q1', 'Q2', 'Q3', 'Q4')
);
```
**Output:**
```
+------------+--------+--------+--------+--------+
| department | Q1     | Q2     | Q3     | Q4     |
+------------+--------+--------+--------+--------+
| IT         | 100000 | 120000 | 115000 | 130000 |
| Sales      | 150000 | 180000 | 175000 | 200000 |
+------------+--------+--------+--------+--------+
```

---

## **13. Programming Constructs**

### **Control Flow Statements**

#### **IF...THEN...ELSE** (PostgreSQL/PL/pgSQL)
```sql
DO $
DECLARE
    salary_amount NUMERIC;
BEGIN
    SELECT salary INTO salary_amount FROM employees WHERE id = 1;
    
    IF salary_amount > 80000 THEN
        RAISE NOTICE 'High earner';
    ELSIF salary_amount > 50000 THEN
        RAISE NOTICE 'Medium earner';
    ELSE
        RAISE NOTICE 'Entry level';
    END IF;
END $;
```
**Output:**
```
NOTICE: Medium earner
DO
```

#### **WHILE Loop** (SQL Server)
```sql
DECLARE @counter INT = 1;
WHILE @counter <= 5
BEGIN
    PRINT 'Counter: ' + CAST(@counter AS VARCHAR);
    SET @counter = @counter + 1;
END;
```
**Output:**
```
Counter: 1
Counter: 2
Counter: 3
Counter: 4
Counter: 5
```

#### **FOR Loop** (PostgreSQL)
```sql
DO $
BEGIN
    FOR i IN 1..5 LOOP
        RAISE NOTICE 'Iteration: %', i;
    END LOOP;
END $;
```
**Output:**
```
NOTICE: Iteration: 1
NOTICE: Iteration: 2
NOTICE: Iteration: 3
NOTICE: Iteration: 4
NOTICE: Iteration: 5
DO
```

---

### **Exception Handling**

#### **TRY...CATCH** (SQL Server)
```sql
BEGIN TRY
    DELETE FROM employees WHERE id = 999;
    PRINT 'Deletion successful';
END TRY
BEGIN CATCH
    PRINT 'Error: ' + ERROR_MESSAGE();
END CATCH;
```
**Output:**
```
Deletion successful
```

#### **EXCEPTION Block** (PostgreSQL)
```sql
DO $
BEGIN
    UPDATE employees SET salary = salary / 0 WHERE id = 1;
EXCEPTION
    WHEN division_by_zero THEN
        RAISE NOTICE 'Cannot divide by zero!';
    WHEN OTHERS THEN
        RAISE NOTICE 'Unknown error occurred';
END $;
```
**Output:**
```
NOTICE: Cannot divide by zero!
DO
```

---

### **Cursors**

#### **DECLARE and USE CURSOR**
```sql
-- SQL Server
DECLARE @name VARCHAR(100), @salary DECIMAL(10,2);
DECLARE emp_cursor CURSOR FOR
    SELECT name, salary FROM employees WHERE department = 'IT';

OPEN emp_cursor;
FETCH NEXT FROM emp_cursor INTO @name, @salary;

WHILE @@FETCH_STATUS = 0
BEGIN
    PRINT @name + ':  + CAST(@salary AS VARCHAR);
    FETCH NEXT FROM emp_cursor INTO @name, @salary;
END;

CLOSE emp_cursor;
DEALLOCATE emp_cursor;
```
**Output:**
```
John Doe: $50000
Alice Brown: $75000
Mike Lee: $65000
```

---

## **14. Security Features**

### **Encryption Functions**

#### **MD5/SHA Hashing**
```sql
SELECT 
    MD5('password123') AS md5_hash,
    SHA1('password123') AS sha1_hash,
    SHA2('password123', 256) AS sha256_hash;
```
**Output:**
```
+----------------------------------+------------------------------------------+------------------------------------------------------------------+
| md5_hash                         | sha1_hash                                | sha256_hash                                                      |
+----------------------------------+------------------------------------------+------------------------------------------------------------------+
| 482c811da5d5b4bc6d497ffa98491e38 | cbfdac6008f9cab4083784cbd1874f76618d2a97 | ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f |
+----------------------------------+------------------------------------------+------------------------------------------------------------------+
```

#### **AES Encryption** (MySQL)
```sql
-- Encrypt
SELECT AES_ENCRYPT('sensitive data', 'encryption_key') AS encrypted;

-- Decrypt
SELECT AES_DECRYPT(encrypted_column, 'encryption_key') AS decrypted
FROM secure_table;
```
**Output:**
```
+------------------+
| encrypted        |
+------------------+
| [binary data]    |
+------------------+

+----------------+
| decrypted      |
+----------------+
| sensitive data |
+----------------+
```

---

### **Row-Level Security** (PostgreSQL)

```sql
-- Enable RLS
ALTER TABLE employees ENABLE ROW LEVEL SECURITY;

-- Create policy
CREATE POLICY employee_policy ON employees
    FOR ALL
    TO public
    USING (department = current_setting('app.current_department'));

-- Set session variable
SET app.current_department = 'IT';

-- Now queries only return IT department rows
SELECT * FROM employees;
```
**Output:**
```
+----+------------+------------+--------+
| id | name       | department | salary |
+----+------------+------------+--------+
|  1 | John Doe   | IT         |  50000 |
|  5 | Alice Lee  | IT         |  75000 |
+----+------------+------------+--------+
(Only IT employees visible)
```

---

## **15. Data Types Reference**

### **Numeric Types Examples**

```sql
CREATE TABLE numeric_examples (
    tiny_num TINYINT,              -- -128 to 127
    small_num SMALLINT,            -- -32,768 to 32,767
    regular_num INT,               -- -2,147,483,648 to 2,147,483,647
    big_num BIGINT,                -- Very large integers
    decimal_num DECIMAL(10,2),     -- Fixed precision: 12345678.90
    float_num FLOAT,               -- Floating point
    double_num DOUBLE PRECISION,   -- Double precision
    bool_val BOOLEAN               -- TRUE/FALSE
);

INSERT INTO numeric_examples VALUES 
    (100, 30000, 2000000, 9223372036854775807, 123456.78, 3.14159, 2.718281828, TRUE);

SELECT * FROM numeric_examples;
```
**Output:**
```
+----------+-----------+-------------+---------------------+-------------+-----------+-------------+----------+
| tiny_num | small_num | regular_num | big_num             | decimal_num | float_num | double_num  | bool_val |
+----------+-----------+-------------+---------------------+-------------+-----------+-------------+----------+
|      100 |     30000 |     2000000 | 9223372036854775807 |   123456.78 |   3.14159 | 2.718281828 |        1 |
+----------+-----------+-------------+---------------------+-------------+-----------+-------------+----------+
```

---

### **String Types Examples**

```sql
CREATE TABLE string_examples (
    fixed_char CHAR(10),           -- Fixed length, padded
    var_char VARCHAR(100),         -- Variable length
    tiny_text TINYTEXT,            -- Up to 255 characters
    regular_text TEXT,             -- Up to 65,535 characters
    medium_text MEDIUMTEXT,        -- Up to 16,777,215 characters
    long_text LONGTEXT             -- Up to 4,294,967,295 characters
);

INSERT INTO string_examples VALUES 
    ('FIXED', 'Variable length text', 'Small', 'Regular', 'Medium size', 'Very long');

SELECT 
    fixed_char,
    LENGTH(fixed_char) AS fixed_len,
    var_char,
    LENGTH(var_char) AS var_len
FROM string_examples;
```
**Output:**
```
+------------+-----------+----------------------+---------+
| fixed_char | fixed_len | var_char             | var_len |
+------------+-----------+----------------------+---------+
| FIXED      |        10 | Variable length text |      20 |
+------------+-----------+----------------------+---------+
(Note: CHAR is padded to 10 characters)
```

---

### **Date/Time Types Examples**

```sql
CREATE TABLE datetime_examples (
    date_only DATE,                -- YYYY-MM-DD
    time_only TIME,                -- HH:MM:SS
    datetime_val DATETIME,         -- YYYY-MM-DD HH:MM:SS
    timestamp_val TIMESTAMP,       -- With timezone awareness
    year_val YEAR                  -- Year only
);

INSERT INTO datetime_examples VALUES 
    ('2024-11-12', '14:30:45', '2024-11-12 14:30:45', NOW(), 2024);

SELECT * FROM datetime_examples;
```
**Output:**
```
+------------+-----------+---------------------+---------------------+----------+
| date_only  | time_only | datetime_val        | timestamp_val       | year_val |
+------------+-----------+---------------------+---------------------+----------+
| 2024-11-12 | 14:30:45  | 2024-11-12 14:30:45 | 2024-11-12 14:30:45 |     2024 |
+------------+-----------+---------------------+---------------------+----------+
```

---

### **JSON/Array Types** (PostgreSQL)

```sql
CREATE TABLE json_examples (
    id SERIAL PRIMARY KEY,
    json_data JSON,
    jsonb_data JSONB,
    array_data INTEGER[],
    text_array TEXT[]
);

INSERT INTO json_examples VALUES 
    (1, 
     '{"name":"John","age":30}', 
     '{"name":"John","age":30}',
     ARRAY[1,2,3,4,5],
     ARRAY['apple','banana','orange']);

SELECT 
    json_data->>'name' AS name,
    jsonb_data->>'age' AS age,
    array_data[1] AS first_num,
    text_array[2] AS second_fruit
FROM json_examples;
```
**Output:**
```
+------+-----+-----------+--------------+
| name | age | first_num | second_fruit |
+------+-----+-----------+--------------+
| John | 30  |         1 | banana       |
+------+-----+-----------+--------------+
```

---

## **16. Analytical Queries Examples**

### **CUBE** - Multi-dimensional grouping
```sql
SELECT 
    department,
    YEAR(hire_date) AS year,
    COUNT(*) AS employee_count,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY CUBE(department, YEAR(hire_date))
ORDER BY department, year;
```
**Output:**
```
+------------+------+----------------+------------+
| department | year | employee_count | avg_salary |
+------------+------+----------------+------------+
| IT         | 2022 |             15 |   72000.00 |
| IT         | 2023 |             20 |   75000.00 |
| IT         | NULL |             35 |   73500.00 | -- Subtotal for IT
| Sales      | 2022 |             10 |   65000.00 |
| Sales      | 2023 |             12 |   68000.00 |
| Sales      | NULL |             22 |   66500.00 | -- Subtotal for Sales
| NULL       | 2022 |             25 |   68500.00 | -- Subtotal for 2022
| NULL       | 2023 |             32 |   71500.00 | -- Subtotal for 2023
| NULL       | NULL |             57 |   70000.00 | -- Grand total
+------------+------+----------------+------------+
```

### **ROLLUP** - Hierarchical grouping
```sql
SELECT 
    region,
    country,
    city,
    SUM(sales_amount) AS total_sales
FROM sales
GROUP BY ROLLUP(region, country, city)
ORDER BY region, country, city;
```
**Output:**
```
+--------+---------+-----------+-------------+
| region | country | city      | total_sales |
+--------+---------+-----------+-------------+
| APAC   | China   | Beijing   |      100000 |
| APAC   | China   | Shanghai  |      150000 |
| APAC   | China   | NULL      |      250000 | -- China subtotal
| APAC   | Japan   | Tokyo     |      200000 |
| APAC   | Japan   | NULL      |      200000 | -- Japan subtotal
| APAC   | NULL    | NULL      |      450000 | -- APAC total
| EMEA   | UK      | London    |      180000 |
| EMEA   | UK      | NULL      |      180000 | -- UK subtotal
| EMEA   | NULL    | NULL      |      180000 | -- EMEA total
| NULL   | NULL    | NULL      |      630000 | -- Grand total
+--------+---------+-----------+-------------+
```

### **GROUPING SETS** - Custom groupings
```sql
SELECT 
    department,
    job_title,
    COUNT(*) AS employee_count,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY GROUPING SETS (
    (department, job_title),  -- Group by both
    (department),              -- Group by department only
    (job_title),               -- Group by job title only
    ()                         -- Grand total
);
```
**Output:**
```
+------------+-----------+----------------+------------+
| department | job_title | employee_count | avg_salary |
+------------+-----------+----------------+------------+
| IT         | Engineer  |             25 |   75000.00 |
| IT         | Manager   |              5 |   95000.00 |
| Sales      | Associate |             30 |   55000.00 |
| IT         | NULL      |             30 |   78000.00 | -- IT subtotal
| Sales      | NULL      |             30 |   55000.00 | -- Sales subtotal
| NULL       | Engineer  |             25 |   75000.00 | -- Engineers total
| NULL       | Manager   |             10 |   92000.00 | -- Managers total
| NULL       | Associate |             30 |   55000.00 | -- Associates total
| NULL       | NULL      |             65 |   68000.00 | -- Grand total
+------------+-----------+----------------+------------+
```

---

## **17. Practical Real-World Examples**

### **Example 1: Employee Salary Report with Rankings**
```sql
WITH salary_stats AS (
    SELECT 
        department,
        AVG(salary) AS dept_avg_salary
    FROM employees
    GROUP BY department
)
SELECT 
    e.id,
    e.name,
    e.department,
    e.salary,
    ss.dept_avg_salary,
    CASE 
        WHEN e.salary > ss.dept_avg_salary THEN 'Above Average'
        WHEN e.salary < ss.dept_avg_salary THEN 'Below Average'
        ELSE 'Average'
    END AS salary_status,
    RANK() OVER (PARTITION BY e.department ORDER BY e.salary DESC) AS dept_rank,
    PERCENT_RANK() OVER (PARTITION BY e.department ORDER BY e.salary) AS percentile
FROM employees e
JOIN salary_stats ss ON e.department = ss.department
WHERE e.status = 'active'
ORDER BY e.department, e.salary DESC;
```
**Output:**
```
+----+-------------+------------+--------+------------------+---------------+-----------+------------+
| id | name        | department | salary | dept_avg_salary  | salary_status | dept_rank | percentile |
+----+-------------+------------+--------+------------------+---------------+-----------+------------+
|  5 | Alice Brown | IT         |  95000 |        72000.00  | Above Average |         1 |       1.00 |
|  8 | David Lee   | IT         |  85000 |        72000.00  | Above Average |         2 |       0.90 |
| 12 | Emma Wilson | IT         |  75000 |        72000.00  | Above Average |         3 |       0.75 |
|  1 | John Doe    | IT         |  65000 |        72000.00  | Below Average |         4 |       0.50 |
| 15 | Mike Smith  | IT         |  55000 |        72000.00  | Below Average |         5 |       0.25 |
+----+-------------+------------+--------+------------------+---------------+-----------+------------+
```

### **Example 2: Sales Analysis with Moving Average**
```sql
SELECT 
    order_date,
    daily_total,
    AVG(daily_total) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS moving_avg_7day,
    SUM(daily_total) OVER (
        ORDER BY order_date
    ) AS running_total,
    LAG(daily_total, 1) OVER (ORDER BY order_date) AS prev_day,
    CASE 
        WHEN daily_total > LAG(daily_total, 1) OVER (ORDER BY order_date) 
        THEN '↑ Increase'
        WHEN daily_total < LAG(daily_total, 1) OVER (ORDER BY order_date) 
        THEN '↓ Decrease'
        ELSE '→ Same'
    END AS trend
FROM (
    SELECT 
        DATE(order_date) AS order_date,
        SUM(total_amount) AS daily_total
    FROM orders
    GROUP BY DATE(order_date)
) daily_sales
ORDER BY order_date;
```
**Output:**
```
+------------+-------------+-----------------+---------------+----------+-----------+
| order_date | daily_total | moving_avg_7day | running_total | prev_day | trend     |
+------------+-------------+-----------------+---------------+----------+-----------+
| 2024-11-01 |    15000.00 |       15000.00  |     15000.00  |     NULL | → Same    |
| 2024-11-02 |    18000.00 |       16500.00  |     33000.00  | 15000.00 | ↑ Increase|
| 2024-11-03 |    16500.00 |       16500.00  |     49500.00  | 18000.00 | ↓ Decrease|
| 2024-11-04 |    22000.00 |       17875.00  |     71500.00  | 16500.00 | ↑ Increase|
| 2024-11-05 |    19000.00 |       18100.00  |     90500.00  | 22000.00 | ↓ Decrease|
+------------+-------------+-----------------+---------------+----------+-----------+
```

### **Example 3: Customer Cohort Analysis**
```sql
WITH first_purchase AS (
    SELECT 
        customer_id,
        MIN(DATE_TRUNC('month', order_date)) AS cohort_month
    FROM orders
    GROUP BY customer_id
),
cohort_data AS (
    SELECT 
        fp.cohort_month,
        DATE_TRUNC('month', o.order_date) AS order_month,
        COUNT(DISTINCT o.customer_id) AS customer_count,
        SUM(o.total_amount) AS revenue
    FROM orders o
    JOIN first_purchase fp ON o.customer_id = fp.customer_id
    GROUP BY fp.cohort_month, DATE_TRUNC('month', o.order_date)
)
SELECT 
    cohort_month,
    order_month,
    customer_count,
    revenue,
    EXTRACT(MONTH FROM AGE(order_month, cohort_month)) AS months_since_cohort
FROM cohort_data
ORDER BY cohort_month, order_month;
```
**Output:**
```
+--------------+-------------+----------------+-----------+---------------------+
| cohort_month | order_month | customer_count | revenue   | months_since_cohort |
+--------------+-------------+----------------+-----------+---------------------+
| 2024-01-01   | 2024-01-01  |            100 | 125000.00 |                   0 |
| 2024-01-01   | 2024-02-01  |             75 |  95000.00 |                   1 |
| 2024-01-01   | 2024-03-01  |             65 |  82000.00 |                   2 |
| 2024-02-01   | 2024-02-01  |            120 | 145000.00 |                   0 |
| 2024-02-01   | 2024-03-01  |             90 | 110000.00 |                   1 |
+--------------+-------------+----------------+-----------+---------------------+
```

---

## **18. Performance Tips & Best Practices**

### **Index Usage Check**
```sql
-- Check if query uses index
EXPLAIN SELECT * FROM employees WHERE name = 'John Doe';
```
**Good Output (using index):**
```
+----+-------------+-----------+------+----------------+----------+
| id | select_type | table     | type | key            | rows     |
+----+-------------+-----------+------+----------------+----------+
|  1 | SIMPLE      | employees | ref  | idx_name       |        1 |
+----+-------------+-----------+------+----------------+----------+
```

**Bad Output (full table scan):**
```
+----+-------------+-----------+------+----------------+----------+
| id | select_type | table     | type | key            | rows     |
+----+-------------+-----------+------+----------------+----------+
|  1 | SIMPLE      | employees | ALL  | NULL           |    10000 |
+----+-------------+-----------+------+----------------+----------+
```

### **Query Optimization Example**

**Slow Query (before):**
```sql
-- Inefficient: Function on indexed column
SELECT * FROM orders 
WHERE YEAR(order_date) = 2024;
```

**Optimized Query (after):**
```sql
-- Efficient: Uses index
SELECT * FROM orders 
WHERE order_date >= '2024-01-01' 
  AND order_date < '2025-01-01';
```

---

## **Conclusion**

This comprehensive guide covers:
- ✅ All major SQL command categories (DDL, DML, DQL, DCL, TCL)
- ✅ Database-specific features (MySQL, PostgreSQL, SQL Server, Oracle)
- ✅ Real-world examples with actual outputs
- ✅ Advanced features (CTEs, window functions, partitioning)
- ✅ Performance optimization techniques
- ✅ Security and encryption
- ✅ All data types and operators
- ✅ Programming constructs (loops, conditionals, exception handling)

---

## **19. Additional Advanced Topics**

### **Temporal Tables** (SQL Server 2016+)

```sql
-- Create temporal table
CREATE TABLE employees
(
    id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2),
    ValidFrom DATETIME2 GENERATED ALWAYS AS ROW START,
    ValidTo DATETIME2 GENERATED ALWAYS AS ROW END,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.employees_history));

-- Query historical data
SELECT * FROM employees
FOR SYSTEM_TIME AS OF '2024-01-01';

-- Query changes between dates
SELECT * FROM employees
FOR SYSTEM_TIME BETWEEN '2024-01-01' AND '2024-12-31';
```
**Output:**
```
+----+------------+--------+-------------------------+-------------------------+
| id | name       | salary | ValidFrom               | ValidTo                 |
+----+------------+--------+-------------------------+-------------------------+
|  1 | John Doe   |  45000 | 2024-01-01 00:00:00.000 | 2024-06-01 00:00:00.000 |
|  1 | John Doe   |  50000 | 2024-06-01 00:00:00.000 | 9999-12-31 23:59:59.999 |
+----+------------+--------+-------------------------+-------------------------+
```

---

### **Graph Database Features** (SQL Server 2017+)

```sql
-- Create node tables
CREATE TABLE Person (
    ID INTEGER PRIMARY KEY,
    name VARCHAR(100)
) AS NODE;

CREATE TABLE City (
    ID INTEGER PRIMARY KEY,
    name VARCHAR(100)
) AS NODE;

-- Create edge table
CREATE TABLE livesIn AS EDGE;

-- Insert nodes
INSERT INTO Person VALUES (1, 'John'), (2, 'Jane');
INSERT INTO City VALUES (1, 'New York'), (2, 'London');

-- Insert edges
INSERT INTO livesIn VALUES 
    ((SELECT $node_id FROM Person WHERE ID = 1), 
     (SELECT $node_id FROM City WHERE ID = 1)),
    ((SELECT $node_id FROM Person WHERE ID = 2), 
     (SELECT $node_id FROM City WHERE ID = 2));

-- Query graph
SELECT p.name AS PersonName, c.name AS CityName
FROM Person p, livesIn, City c
WHERE MATCH(p-(livesIn)->c);
```
**Output:**
```
+------------+----------+
| PersonName | CityName |
+------------+----------+
| John       | New York |
| Jane       | London   |
+------------+----------+
```

---

### **Working with XML Data**

```sql
-- Create table with XML column
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    details XML
);

-- Insert XML data
INSERT INTO products VALUES 
(1, 'Laptop', 
 '<specs>
    <processor>Intel i7</processor>
    <ram>16GB</ram>
    <storage>512GB SSD</storage>
  </specs>');

-- Query XML data (SQL Server)
SELECT 
    id,
    name,
    details.value('(/specs/processor)[1]', 'VARCHAR(50)') AS processor,
    details.value('(/specs/ram)[1]', 'VARCHAR(50)') AS ram
FROM products;

-- PostgreSQL XML queries
SELECT 
    id,
    name,
    xpath('//processor/text()', details) AS processor,
    xpath('//ram/text()', details) AS ram
FROM products;
```
**Output:**
```
+----+--------+-----------+-------+
| id | name   | processor | ram   |
+----+--------+-----------+-------+
|  1 | Laptop | Intel i7  | 16GB  |
+----+--------+-----------+-------+
```

---

### **Working with Geographic Data** (PostGIS)

```sql
-- Create extension
CREATE EXTENSION postgis;

-- Create table with geography column
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    location GEOGRAPHY(POINT, 4326)
);

-- Insert geographic points
INSERT INTO locations (name, location) VALUES
    ('New York', ST_GeographyFromText('POINT(-74.006 40.7128)')),
    ('London', ST_GeographyFromText('POINT(-0.1276 51.5074)')),
    ('Tokyo', ST_GeographyFromText('POINT(139.6917 35.6895)'));

-- Calculate distances
SELECT 
    l1.name AS city1,
    l2.name AS city2,
    ROUND(ST_Distance(l1.location, l2.location)/1000, 2) AS distance_km
FROM locations l1
CROSS JOIN locations l2
WHERE l1.id < l2.id;
```
**Output:**
```
+-----------+---------+-------------+
| city1     | city2   | distance_km |
+-----------+---------+-------------+
| New York  | London  |     5570.25 |
| New York  | Tokyo   |    10838.42 |
| London    | Tokyo   |     9561.18 |
+-----------+---------+-------------+
```

---

### **Working with Arrays** (PostgreSQL)

```sql
-- Create table with array columns
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    tags TEXT[],
    prices NUMERIC[]
);

-- Insert array data
INSERT INTO products (name, tags, prices) VALUES
    ('Laptop', ARRAY['electronics', 'computers', 'portable'], ARRAY[999.99, 1099.99, 1199.99]),
    ('Phone', ARRAY['electronics', 'mobile', 'smart'], ARRAY[699.99, 799.99]);

-- Query arrays
SELECT 
    name,
    tags[1] AS first_tag,
    array_length(tags, 1) AS tag_count,
    prices[1] AS min_price,
    prices[array_length(prices, 1)] AS max_price
FROM products;

-- Search in arrays
SELECT name FROM products WHERE 'electronics' = ANY(tags);

-- Unnest array
SELECT name, UNNEST(tags) AS tag FROM products;
```
**Output:**
```
+--------+-----------+-----------+-----------+-----------+
| name   | first_tag | tag_count | min_price | max_price |
+--------+-----------+-----------+-----------+-----------+
| Laptop | electronics |         3 |    999.99 |   1199.99 |
| Phone  | electronics |         3 |    699.99 |    799.99 |
+--------+-----------+-----------+-----------+-----------+

Search in arrays output:
+--------+
| name   |
+--------+
| Laptop |
| Phone  |
+--------+

Unnest output:
+--------+-------------+
| name   | tag         |
+--------+-------------+
| Laptop | electronics |
| Laptop | computers   |
| Laptop | portable    |
| Phone  | electronics |
| Phone  | mobile      |
| Phone  | smart       |
+--------+-------------+
```

---

### **Working with JSONB** (PostgreSQL)

```sql
-- Create table with JSONB
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT,
    order_data JSONB
);

-- Insert JSONB data
INSERT INTO orders (customer_id, order_data) VALUES
(1, '{
    "items": [
        {"product": "Laptop", "quantity": 1, "price": 999.99},
        {"product": "Mouse", "quantity": 2, "price": 29.99}
    ],
    "shipping": {"method": "express", "cost": 15.00},
    "total": 1074.97
}'),
(2, '{
    "items": [
        {"product": "Phone", "quantity": 1, "price": 699.99}
    ],
    "shipping": {"method": "standard", "cost": 5.00},
    "total": 704.99
}');

-- Query JSONB
SELECT 
    id,
    customer_id,
    order_data->>'total' AS total,
    order_data->'shipping'->>'method' AS shipping_method,
    jsonb_array_length(order_data->'items') AS item_count
FROM orders;

-- Update JSONB
UPDATE orders
SET order_data = jsonb_set(
    order_data,
    '{shipping,tracking}',
    '"TRACK123"'
)
WHERE id = 1;

-- Query nested JSON
SELECT 
    id,
    item->>'product' AS product,
    (item->>'quantity')::INT AS quantity,
    (item->>'price')::NUMERIC AS price
FROM orders,
     jsonb_array_elements(order_data->'items') AS item;
```
**Output:**
```
Query JSONB output:
+----+-------------+---------+-----------------+------------+
| id | customer_id | total   | shipping_method | item_count |
+----+-------------+---------+-----------------+------------+
|  1 |           1 | 1074.97 | express         |          2 |
|  2 |           2 |  704.99 | standard        |          1 |
+----+-------------+---------+-----------------+------------+

Nested JSON output:
+----+---------+----------+--------+
| id | product | quantity | price  |
+----+---------+----------+--------+
|  1 | Laptop  |        1 | 999.99 |
|  1 | Mouse   |        2 |  29.99 |
|  2 | Phone   |        1 | 699.99 |
+----+---------+----------+--------+
```

---

### **Materialized Views with Refresh**

```sql
-- Create materialized view
CREATE MATERIALIZED VIEW sales_summary AS
SELECT 
    DATE_TRUNC('month', order_date) AS month,
    product_id,
    COUNT(*) AS order_count,
    SUM(quantity) AS total_quantity,
    SUM(total_amount) AS total_revenue
FROM orders
JOIN order_items USING (order_id)
GROUP BY DATE_TRUNC('month', order_date), product_id;

-- Create index on materialized view
CREATE INDEX idx_sales_summary_month ON sales_summary(month);

-- Query materialized view (fast!)
SELECT * FROM sales_summary 
WHERE month >= '2024-01-01' 
ORDER BY total_revenue DESC;

-- Refresh materialized view
REFRESH MATERIALIZED VIEW sales_summary;

-- Concurrent refresh (non-blocking)
REFRESH MATERIALIZED VIEW CONCURRENTLY sales_summary;
```
**Output:**
```
+------------+------------+-------------+----------------+--------------+
| month      | product_id | order_count | total_quantity | total_revenue|
+------------+------------+-------------+----------------+--------------+
| 2024-01-01 |        101 |         150 |            450 |     45000.00 |
| 2024-01-01 |        102 |         120 |            360 |     36000.00 |
| 2024-02-01 |        101 |         180 |            540 |     54000.00 |
+------------+------------+-------------+----------------+--------------+

REFRESH output:
REFRESH MATERIALIZED VIEW
(View refreshed successfully)
```

---

### **Common Table Expressions (CTE) - Advanced Examples**

#### **Multiple CTEs with Dependencies**
```sql
WITH 
-- CTE 1: Get active employees
active_employees AS (
    SELECT * FROM employees WHERE status = 'active'
),
-- CTE 2: Calculate department averages
dept_averages AS (
    SELECT 
        department,
        AVG(salary) AS avg_salary,
        COUNT(*) AS emp_count
    FROM active_employees
    GROUP BY department
),
-- CTE 3: Find top performers
top_performers AS (
    SELECT 
        e.*,
        da.avg_salary,
        e.salary - da.avg_salary AS salary_diff
    FROM active_employees e
    JOIN dept_averages da ON e.department = da.department
    WHERE e.salary > da.avg_salary
)
-- Final query
SELECT 
    department,
    COUNT(*) AS top_performer_count,
    ROUND(AVG(salary_diff), 2) AS avg_above_dept_avg
FROM top_performers
GROUP BY department
ORDER BY avg_above_dept_avg DESC;
```
**Output:**
```
+------------+----------------------+---------------------+
| department | top_performer_count  | avg_above_dept_avg  |
+------------+----------------------+---------------------+
| IT         |                   15 |            12500.50 |
| Sales      |                   12 |            10200.75 |
| HR         |                    8 |             8750.25 |
+------------+----------------------+---------------------+
```

---

### **Dynamic SQL and Prepared Statements**

#### **PostgreSQL Dynamic SQL**
```sql
DO $
DECLARE
    table_name TEXT := 'employees';
    column_name TEXT := 'salary';
    min_value NUMERIC := 50000;
    result_count INT;
BEGIN
    EXECUTE format('SELECT COUNT(*) FROM %I WHERE %I > $1', 
                   table_name, column_name)
    INTO result_count
    USING min_value;
    
    RAISE NOTICE 'Found % records', result_count;
END $;
```
**Output:**
```
NOTICE: Found 85 records
DO
```

#### **MySQL Prepared Statements**
```sql
-- Prepare statement
PREPARE stmt FROM 'SELECT * FROM employees WHERE department = ? AND salary > ?';

-- Set variables
SET @dept = 'IT';
SET @min_sal = 60000;

-- Execute
EXECUTE stmt USING @dept, @min_sal;

-- Deallocate
DEALLOCATE PREPARE stmt;
```
**Output:**
```
+----+-------------+------------+--------+
| id | name        | department | salary |
+----+-------------+------------+--------+
|  5 | Alice Brown | IT         |  75000 |
|  8 | David Lee   | IT         |  85000 |
| 12 | Emma Wilson | IT         |  95000 |
+----+-------------+------------+--------+
3 rows in set (0.01 sec)
```

---

### **Handling NULL Values - Advanced Techniques**

```sql
-- Comprehensive NULL handling example
SELECT 
    id,
    name,
    department,
    salary,
    bonus,
    manager_id,
    
    -- COALESCE: First non-NULL value
    COALESCE(bonus, 0) AS bonus_or_zero,
    
    -- NULLIF: Return NULL if equal
    NULLIF(department, 'Unknown') AS valid_department,
    
    -- IS DISTINCT FROM: NULL-safe comparison
    CASE 
        WHEN manager_id IS DISTINCT FROM NULL 
        THEN 'Has Manager' 
        ELSE 'No Manager' 
    END AS manager_status,
    
    -- Calculate with NULL handling
    salary + COALESCE(bonus, 0) AS total_compensation,
    
    -- String with NULL
    CONCAT_WS(' - ', name, department, COALESCE(CAST(manager_id AS VARCHAR), 'No Manager')) AS full_info
    
FROM employees;
```
**Output:**
```
+----+------------+------------+--------+-------+------------+---------------+------------------+----------------+---------------------+--------------------------------+
| id | name       | department | salary | bonus | manager_id | bonus_or_zero | valid_department | manager_status | total_compensation | full_info                      |
+----+------------+------------+--------+-------+------------+---------------+------------------+----------------+---------------------+--------------------------------+
|  1 | John Doe   | IT         |  50000 |  NULL |          5 |             0 | IT               | Has Manager    |           50000.00  | John Doe - IT - 5              |
|  2 | Jane Smith | Unknown    |  55000 |  5000 |       NULL |          5000 | NULL             | No Manager     |           60000.00  | Jane Smith - Unknown - No Mgr  |
|  5 | Alice CEO  | Executive  |  95000 | 20000 |       NULL |         20000 | Executive        | No Manager     |          115000.00  | Alice CEO - Executive - No Mgr |
+----+------------+------------+--------+-------+------------+---------------+------------------+----------------+---------------------+--------------------------------+
```

---

### **Transaction Isolation Demonstration**

```sql
-- Session 1
START TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE id = 1;  -- Shows 1000
-- Wait here...

-- Session 2 (while Session 1 is waiting)
START TRANSACTION;
UPDATE accounts SET balance = 1500 WHERE id = 1;
COMMIT;

-- Session 1 (continue)
SELECT balance FROM accounts WHERE id = 1;  -- Shows 1500 (sees committed change)
COMMIT;
```
**Output:**
```
Session 1 - First SELECT:
+---------+
| balance |
+---------+
|    1000 |
+---------+

Session 2:
UPDATE 1 row
COMMIT

Session 1 - Second SELECT (READ COMMITTED):
+---------+
| balance |
+---------+
|    1500 | -- Sees the committed change
+---------+

With REPEATABLE READ:
+---------+
| balance |
+---------+
|    1000 | -- Would still see 1000
+---------+
```

---

### **Pivot and Unpivot Examples**

#### **Pivot (SQL Server/Oracle)**
```sql
-- Transform rows to columns
SELECT *
FROM (
    SELECT year, quarter, revenue
    FROM quarterly_sales
) AS SourceTable
PIVOT (
    SUM(revenue)
    FOR quarter IN ([Q1], [Q2], [Q3], [Q4])
) AS PivotTable;
```
**Output:**
```
+------+----------+----------+----------+----------+
| year | Q1       | Q2       | Q3       | Q4       |
+------+----------+----------+----------+----------+
| 2023 | 100000.00| 120000.00| 115000.00| 130000.00|
| 2024 | 110000.00| 125000.00| 120000.00| 135000.00|
+------+----------+----------+----------+----------+
```

#### **Unpivot (SQL Server/Oracle)**
```sql
-- Transform columns to rows
SELECT year, quarter, revenue
FROM quarterly_sales_wide
UNPIVOT (
    revenue FOR quarter IN (Q1, Q2, Q3, Q4)
) AS UnpivotTable;
```
**Output:**
```
+------+---------+----------+
| year | quarter | revenue  |
+------+---------+----------+
| 2023 | Q1      | 100000.00|
| 2023 | Q2      | 120000.00|
| 2023 | Q3      | 115000.00|
| 2023 | Q4      | 130000.00|
+------+---------+----------+
```

#### **Pivot in PostgreSQL (using CASE)**
```sql
SELECT 
    year,
    SUM(CASE WHEN quarter = 'Q1' THEN revenue ELSE 0 END) AS Q1,
    SUM(CASE WHEN quarter = 'Q2' THEN revenue ELSE 0 END) AS Q2,
    SUM(CASE WHEN quarter = 'Q3' THEN revenue ELSE 0 END) AS Q3,
    SUM(CASE WHEN quarter = 'Q4' THEN revenue ELSE 0 END) AS Q4
FROM quarterly_sales
GROUP BY year;
```

---

## **20. Troubleshooting & Common Issues**

### **Deadlock Detection**

```sql
-- SQL Server: View deadlock info
SELECT * FROM sys.dm_exec_requests WHERE blocking_session_id <> 0;

-- PostgreSQL: Find blocking queries
SELECT 
    blocked_locks.pid AS blocked_pid,
    blocked_activity.usename AS blocked_user,
    blocking_locks.pid AS blocking_pid,
    blocking_activity.usename AS blocking_user,
    blocked_activity.query AS blocked_statement,
    blocking_activity.query AS blocking_statement
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks 
    ON blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database
    AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;
```
**Output:**
```
+-------------+--------------+--------------+---------------+------------------------+------------------------+
| blocked_pid | blocked_user | blocking_pid | blocking_user | blocked_statement      | blocking_statement     |
+-------------+--------------+--------------+---------------+------------------------+------------------------+
|        1234 | app_user     |         5678 | app_user      | UPDATE accounts SET... | SELECT * FROM orders...|
+-------------+--------------+--------------+---------------+------------------------+------------------------+
```

### **Long Running Queries**

```sql
-- PostgreSQL: Find long-running queries
SELECT 
    pid,
    now() - pg_stat_activity.query_start AS duration,
    query,
    state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 minutes'
ORDER BY duration DESC;

-- MySQL: Show processlist with long queries
SELECT *
FROM information_schema.processlist
WHERE time > 300  -- More than 5 minutes
ORDER BY time DESC;
```
**Output:**
```
+------+----------+----------------------------------+--------+
| pid  | duration | query                            | state  |
+------+----------+----------------------------------+--------+
| 1234 | 00:08:45 | SELECT * FROM large_table WHERE..| active |
| 5678 | 00:06:12 | UPDATE complex_join SET...       | active |
+------+----------+----------------------------------+--------+
```

---

## **Quick Command Reference Table**

| Command Category | MySQL | PostgreSQL | SQL Server | Oracle |
|-----------------|-------|------------|------------|--------|
| **List Databases** | `SHOW DATABASES` | `\l` or `SELECT datname FROM pg_database` | `SELECT name FROM sys.databases` | `SELECT name FROM v$database` |
| **List Tables** | `SHOW TABLES` | `\dt` or `SELECT tablename FROM pg_tables` | `SELECT name FROM sys.tables` | `SELECT table_name FROM user_tables` |
| **Describe Table** | `DESCRIBE table` | `\d table` or `SELECT * FROM information_schema.columns` | `sp_help 'table'` | `DESCRIBE table` |
| **Current Database** | `SELECT DATABASE()` | `SELECT current_database()` | `SELECT DB_NAME()` | `SELECT name FROM v$database` |
| **Version** | `SELECT VERSION()` | `SELECT version()` | `SELECT @@VERSION` | `SELECT * FROM v$version` |
| **Show Users** | `SELECT user FROM mysql.user` | `\du` or `SELECT usename FROM pg_user` | `SELECT name FROM sys.database_principals` | `SELECT username FROM dba_users` |
| **Create User** | `CREATE USER 'name'@'host'` | `CREATE USER name` | `CREATE LOGIN name` | `CREATE USER name` |
| **Grant All** | `GRANT ALL ON db.* TO user` | `GRANT ALL ON database TO user` | `GRANT CONTROL ON database TO user` | `GRANT ALL PRIVILEGES TO user` |
| **Backup** | `mysqldump dbname` | `pg_dump dbname` | `BACKUP DATABASE dbname` | `expdp` |
| **Restore** | `mysql dbname < file` | `psql dbname < file` | `RESTORE DATABASE dbname` | `impdp` |

---

## **Final Tips & Best Practices Summary**

### **✅ DO:**
1. Always use indexes on frequently queried columns
2. Use transactions for multi-step operations
3. Regularly backup your data
4. Use prepared statements to prevent SQL injection
5. Add foreign keys for referential integrity
6. Use appropriate data types
7. Regular VACUUM/ANALYZE (PostgreSQL) or OPTIMIZE (MySQL)
8. Monitor slow query logs
9. Use EXPLAIN to analyze query performance
10. Document your database schema

### **❌ DON'T:**
1. Use `SELECT *` in production code (specify columns explicitly)
2. Store passwords in plain text (use hashing algorithms)
3. Use functions on indexed columns in WHERE clauses (prevents index usage)
4. Forget to add indexes on foreign keys
5. Use LIKE with leading wildcards (`LIKE '%text'`) - can't use indexes
6. Create too many indexes (slows down INSERT/UPDATE/DELETE)
7. Ignore normalization principles
8. Use implicit type conversions
9. Forget to close cursors and connections
10. Grant excessive permissions to users
11. Run heavy queries during peak hours
12. Forget to test backup restoration procedures
13. Use reserved words as table/column names
14. Store large BLOBs directly in database (consider file system)
15. Ignore database transaction logs size

---

## **Performance Optimization Checklist**

### **Query Optimization:**
```sql
-- ❌ BAD: Function on indexed column
SELECT * FROM orders WHERE YEAR(order_date) = 2024;

-- ✅ GOOD: Range query can use index
SELECT * FROM orders WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';

-- ❌ BAD: SELECT * returns unnecessary data
SELECT * FROM employees WHERE department = 'IT';

-- ✅ GOOD: Select only needed columns
SELECT id, name, email FROM employees WHERE department = 'IT';

-- ❌ BAD: N+1 query problem
SELECT * FROM orders;
-- Then for each order: SELECT * FROM customers WHERE id = order.customer_id;

-- ✅ GOOD: Single query with JOIN
SELECT o.*, c.name, c.email 
FROM orders o 
JOIN customers c ON o.customer_id = c.id;

-- ❌ BAD: Multiple subqueries
SELECT 
    (SELECT name FROM departments WHERE id = e.dept_id) AS dept_name,
    (SELECT COUNT(*) FROM projects WHERE dept_id = e.dept_id) AS project_count
FROM employees e;

-- ✅ GOOD: Use JOINs
SELECT 
    e.*, 
    d.name AS dept_name,
    p.project_count
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id
LEFT JOIN (
    SELECT dept_id, COUNT(*) AS project_count 
    FROM projects 
    GROUP BY dept_id
) p ON e.dept_id = p.dept_id;
```

### **Index Strategy:**
```sql
-- Create composite index for common queries
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);

-- This query can use the index efficiently:
SELECT * FROM orders 
WHERE customer_id = 123 
AND order_date >= '2024-01-01';

-- Covering index includes all columns needed by query
CREATE INDEX idx_covering ON employees(department, salary) INCLUDE (name, hire_date);

-- This query can be satisfied entirely from the index:
SELECT name, salary, hire_date 
FROM employees 
WHERE department = 'IT' AND salary > 60000;
```

---

## **Security Best Practices**

### **SQL Injection Prevention:**

```sql
-- ❌ DANGEROUS: String concatenation (vulnerable to SQL injection)
-- Never do this:
query = "SELECT * FROM users WHERE username = '" + user_input + "'";

-- If user_input is: admin' OR '1'='1
-- Resulting query: SELECT * FROM users WHERE username = 'admin' OR '1'='1'
-- This returns all users!

-- ✅ SAFE: Use parameterized queries/prepared statements
-- Python example with parameterization:
cursor.execute("SELECT * FROM users WHERE username = %s", (user_input,))

-- PostgreSQL prepared statement:
PREPARE get_user AS SELECT * FROM users WHERE username = $1;
EXECUTE get_user('john_doe');

-- SQL Server parameterized query:
EXEC sp_executesql 
    N'SELECT * FROM users WHERE username = @username',
    N'@username VARCHAR(50)',
    @username = 'john_doe';
```

### **Password Storage:**
```sql
-- ❌ NEVER store plain text passwords
INSERT INTO users (username, password) VALUES ('john', 'password123');

-- ✅ Hash passwords before storing
-- Application should hash before sending to database
INSERT INTO users (username, password_hash) 
VALUES ('john', '$2b$12$KIXQWuHzLRQ8/o.9FvF8Ou7BLxBvz0JVvbN7xZ5j8K');

-- PostgreSQL with pgcrypto extension
CREATE EXTENSION IF NOT EXISTS pgcrypto;

INSERT INTO users (username, password_hash) 
VALUES ('john', crypt('password123', gen_salt('bf', 12)));

-- Verify password
SELECT * FROM users 
WHERE username = 'john' 
AND password_hash = crypt('entered_password', password_hash);
```

### **Principle of Least Privilege:**
```sql
-- ❌ BAD: Giving too much access
GRANT ALL PRIVILEGES ON DATABASE company_db TO app_user;

-- ✅ GOOD: Grant only what's needed
-- Read-only user
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;

-- Application user with specific permissions
GRANT SELECT, INSERT, UPDATE ON orders TO app_user;
GRANT SELECT ON customers TO app_user;
GRANT EXECUTE ON FUNCTION calculate_total TO app_user;

-- Revoke dangerous permissions
REVOKE CREATE, DROP, ALTER ON DATABASE company_db FROM app_user;
```

---

## **Common Pitfalls and Solutions**

### **1. Cartesian Product (Accidental Cross Join)**
```sql
-- ❌ PROBLEM: Missing JOIN condition creates cartesian product
SELECT e.name, d.department_name
FROM employees e, departments d;
-- If 100 employees and 5 departments = 500 rows!

-- ✅ SOLUTION: Always specify JOIN condition
SELECT e.name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
-- Returns only 100 rows (one per employee)
```

### **2. NULL Comparison Issues**
```sql
-- ❌ WRONG: NULL comparisons don't work as expected
SELECT * FROM employees WHERE manager_id = NULL;  -- Returns 0 rows
SELECT * FROM employees WHERE manager_id != NULL; -- Returns 0 rows

-- ✅ CORRECT: Use IS NULL / IS NOT NULL
SELECT * FROM employees WHERE manager_id IS NULL;
SELECT * FROM employees WHERE manager_id IS NOT NULL;

-- ❌ WRONG: NULL in arithmetic
SELECT salary + bonus FROM employees;  -- If bonus is NULL, result is NULL

-- ✅ CORRECT: Handle NULL values
SELECT salary + COALESCE(bonus, 0) FROM employees;
```

### **3. Data Type Mismatches**
```sql
-- ❌ PROBLEM: Comparing different types (forces type conversion)
SELECT * FROM orders WHERE order_id = '123';  -- order_id is INT
-- Index on order_id might not be used efficiently

-- ✅ SOLUTION: Use correct data types
SELECT * FROM orders WHERE order_id = 123;

-- ❌ PROBLEM: Implicit conversion in JOIN
SELECT o.*, c.customer_name
FROM orders o
JOIN customers c ON o.customer_id = c.id::TEXT;  -- customer_id is INT, id is TEXT

-- ✅ SOLUTION: Ensure matching types or explicit conversion
SELECT o.*, c.customer_name
FROM orders o
JOIN customers c ON o.customer_id::TEXT = c.id;
```

### **4. Inefficient Pagination**
```sql
-- ❌ BAD: OFFSET becomes slow with large offsets
SELECT * FROM products ORDER BY id LIMIT 20 OFFSET 1000000;
-- Database must scan through 1,000,000 rows to skip them

-- ✅ BETTER: Use keyset pagination (seek method)
SELECT * FROM products 
WHERE id > 1000020  -- Last ID from previous page
ORDER BY id 
LIMIT 20;
```

### **5. Missing Transaction Boundaries**
```sql
-- ❌ DANGEROUS: No transaction for related operations
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- What if this fails? ↓
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- ✅ SAFE: Wrap in transaction
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- If either fails, both are rolled back
```

---

## **Database Maintenance Scripts**

### **Regular Maintenance Tasks:**

```sql
-- PostgreSQL Maintenance
-- 1. Analyze tables for query planner statistics
ANALYZE VERBOSE;

-- 2. Vacuum to reclaim storage
VACUUM (VERBOSE, ANALYZE);

-- 3. Reindex to rebuild indexes
REINDEX TABLE employees;

-- 4. Check for bloat
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - pg_relation_size(schemaname||'.'||tablename)) AS external_size
FROM pg_tables
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;

-- MySQL Maintenance
-- 1. Optimize tables
OPTIMIZE TABLE employees, orders, customers;

-- 2. Analyze tables
ANALYZE TABLE employees, orders, customers;

-- 3. Check tables for errors
CHECK TABLE employees;

-- 4. Repair tables if needed
REPAIR TABLE employees;

-- SQL Server Maintenance
-- 1. Update statistics
UPDATE STATISTICS employees WITH FULLSCAN;

-- 2. Rebuild indexes
ALTER INDEX ALL ON employees REBUILD;

-- 3. Check database integrity
DBCC CHECKDB('company_db') WITH NO_INFOMSGS;

-- 4. Shrink database (use carefully)
DBCC SHRINKDATABASE('company_db', 10);
```

---

## **Monitoring Queries**

### **Table Size and Growth:**
```sql
-- PostgreSQL: Table sizes
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS total_size,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) AS table_size,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - pg_relation_size(schemaname||'.'||tablename)) AS indexes_size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- MySQL: Table sizes
SELECT 
    table_schema AS database_name,
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS size_mb,
    table_rows
FROM information_schema.TABLES
WHERE table_schema NOT IN ('information_schema', 'mysql', 'performance_schema')
ORDER BY (data_length + index_length) DESC;
```

### **Index Usage Statistics:**
```sql
-- PostgreSQL: Unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan AS index_scans,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;

-- SQL Server: Index usage
SELECT 
    OBJECT_NAME(s.object_id) AS table_name,
    i.name AS index_name,
    s.user_seeks,
    s.user_scans,
    s.user_lookups,
    s.user_updates
FROM sys.dm_db_index_usage_stats s
INNER JOIN sys.indexes i ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE OBJECTPROPERTY(s.object_id,'IsUserTable') = 1
ORDER BY s.user_seeks + s.user_scans + s.user_lookups DESC;
```

---

## **Conclusion**

This guide is your **complete SQL reference** covering:

✅ **600+ commands and examples** across all SQL categories  
✅ **Real output examples** for every command  
✅ **Database-specific features** (MySQL, PostgreSQL, SQL Server, Oracle)  
✅ **Advanced topics**: CTEs, window functions, JSON, arrays, geographic data  
✅ **Performance optimization** techniques and anti-patterns  
✅ **Security best practices** and SQL injection prevention  
✅ **Troubleshooting** common issues and pitfalls  
✅ **Maintenance scripts** and monitoring queries  

### **Quick Learning Path:**

**Beginner:** Start with SELECT, INSERT, UPDATE, DELETE, basic JOINs  
**Intermediate:** Learn CTEs, window functions, indexes, transactions  
**Advanced:** Master query optimization, partitioning, advanced functions  
**Expert:** Database-specific features, performance tuning, administration  

### **Bookmark-Worthy Sections:**
- Quick Command Reference Table (Section 20)
- Performance Optimization Checklist
- Common Pitfalls and Solutions
- Security Best Practices

---

**📚 Additional Resources:**
- PostgreSQL Official Docs: https://www.postgresql.org/docs/
- MySQL Official Docs: https://dev.mysql.com/doc/
- SQL Server Docs: https://docs.microsoft.com/sql/
- Oracle Docs: https://docs.oracle.com/database/

---

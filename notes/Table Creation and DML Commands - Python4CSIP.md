---
created: 2025-11-01 10:48
tags:
  - Study/CS
  - Programming/SQL
status: Done
---
# Source Notes
## SQL Queries
### Creating Table from Existing Table
```sql
CREATE TABLE <table_name> AS SELECT <col1>, <col2>, ... FROM <existing_table> [CONDTION]
```

#### Applying Foreign Key in SQL
- Can be applied when Creating Table

```sql
CREATE TABLE <table1> (
    id_of_table1 int PRIMARY KEY,
    ...
)

CREATE TABLE <table2> (
    ...,
    fk_in_table2,
    CONSTRAINT <key_name> FOREIGN KEY (fk_in_table2) REFERENCES <table1>(id_of_table1) [OPTIONS]
);
```

- **Behavior**:
    - Cannot Insert a Record if the Foreign Key Value does not exist in the Parent Table
    - Cannot Delete/Update a Primary Key vale in the Master Table if its referenced in the Foreign Key Table

- **Foreign Key Options**
    - `{sql}ON DELETE CASCADE`: If a record is Deleted from the Master Table, *related Records in the Foreign Table are also Deleted*
    
    - `{sql}ON UPDATE CASCADE`: If a Primary Key value in the Master Table is updated, *it is updated automatically in the Foreign Table*

- **\*** Naming is done for the *easier Error identification*

### Insertion Records into Table
```sql
INSERT INTO <table_name> VALUES (<value1>, <value2>, ...); -- In all the Columns in same Order

INSERT INTO <table_name> (<col1>, <col3>, ...) VALUES (<value1>, <value3>, ...); -- Into Selective Columns
```

- `CHAR`, `VARCHAR`, `DATE` values must be in *Single Quotes*

### Deletion of Records from Table
```sql
DELETE FROM <table_name> [WHERE <conditions>]

-- If no condition, entire Table is wiped clean
```

### ALTER Queries for Table
```sql
ALTER TABLE <table_name> ADD <col_name> <col_type>; -- Adding New Column
ALTER TABLE <table_name> DROP <col_name>; -- Dropping Column

-- Modifying Column (primarily for DataTypes)
ALTER TABLE <table_name> MODIFY <col_name> <col_type>;

ALTER TABLE <table_name> CHANGE <col_name> <new_name> <col_type>; -- Changing Name of Column | Can be the same

ALTER TABLE <table_name> MODIFY <col_name> <col_type> <FIRST | AFTER <any_col>> -- Changing Order of Column
```

### Dropping Table
```sql
DROP TABLE <table_name>

-- OR, Better way to do it

DROP TABLE <table_name> IF EXISTS <table_name>
```

## SQL Viewing Table Structure
- Shows *Field Name, Type, Null, Key, Default and Extra*

```sql
DESC <table_name>

-- OR

DESCRIBE <table_name>
```

```txt
MariaDB [musicians]> describe guitar_brands;
+------------+--------------+------+-----+---------+-------+
| Field      | Type         | Null | Key | Default | Extra |
+------------+--------------+------+-----+---------+-------+
| brand_name | varchar(100) | NO   | PRI | NULL    |       |
+------------+--------------+------+-----+---------+-------+
```

## SQL Constraints
- "*Constraints are rules applied to Table Columns to enforce Data Integrity — they ensure that only Valid and Consistent Data is entered in the Database*"

- **In MySQL**, Constraints can be applied when:
    - At the *time of Table Creation*
    - *After Table Creation* (using `{sql}ALTER`)

### Type of Constraints
- 1) `{sql} PRIMARY KEY` -> Primary Key | Can be applied to *only 1 Column*
    - Ensures *Unique Values* in a Column
    - Also, makes the Column `{sql}NOT NULL` so, *Mandatory Data Entry*
    - Only *1* Primary Key per Table

- 2) `{sql}UNIQUE`
    - Ensures *Unique Values* in a Column
    - Allows `{sql} NULL` Values

- 3) `{sql}NOT NULL`
    - Makes the Column *Mandatory Data Entry*
    - `{sql}NULL` values aren't allowed in this Column

- 4) `{sql} DEFAULT`
    - Sets a *Default Value* for a Column if no Value is specified during insertion
    - Useful to avoid `{sql}NULL` values

- 5) `{sql}CHECK`
    - Allows *the defining of a Condition allowed* for that Column
    - Ensures Validity & Integrity
    - **\*** Some Older MySQL versions ignores this constraint ;-;

- 6) `FOREIGN KEY` -> Foreign Key
    - Establishes *Relation* between 2 Tables
    - It must *reference* the `{sql} PRIMARY KEY` of another Table
    - Ensures *Referential Integrity* - A `FOREIGN KEY` Value must exist in the Parent Table

    - -> "Applying Foreign Key in SQL"

### Column & Table Level Constraints
- **Column-Level Constraints**: *Written within Column definition*
    - **Ex**: `{sql}create table visitor(vid int primary key, vname varchar(20));`

- **Table-Level Constraints**: *Written after all Columns are defined*
    - **Ex**: `{sql}create table visitor(vid int, vname varchar(20), primary key(vid));`

### ALTER Queries for Constraints
```sql
ALTER TABLE <table_name> ADD PRIMARY KEY (<col_name>); -- Adding Constraints
ALTER TABLE <table_name> DROP PRIMARY KEY [CASCADE];
```

---
# Permanent Notes
- -> [[SQL Creating & Inserting & Dropping Table]]
- -> [[SQL ALTER Query]]
- -> [[SQL Viewing Table Structure]]
- -> [[SQL Constraints]]
- -> [[Applying Foreign Key in SQL]]
- -> [[Column & Table Level Constraints]]
- -> [[Type of Constraints]]
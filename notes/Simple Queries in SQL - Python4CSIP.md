---
created: 2025-11-01 10:24
tags:
  - Study/CS
  - Programming/SQL
status: Done
---
# Source Notes
## SQL DataTypes
- These are the Programming DataTypes for *SQL*

### Numeric Types
- **INT**
    - Whole numbers (no decimal)
    - Range: -2147483648 to 2147483647
    - Stores up to 11 digits

- **TINYINT** Small Integer (Range: 0 – 255 (4 digits))

- **SMALLINT** Range: -32768 to 32767 (5 digits)

- **MEDIUMINT** Integer values up to *9 digits*

- **BIGINT** Very large Integers | Stores up to 11 digits

- **FLOAT(M,D)**
    - Real Numbers with Decimal
    - `M` = total length, `D` = digits after decimal

    - **Example**: `FLOAT(8,2)` -> 5 integer digits, 1 decimal point, 2 fractional digits = total 8
    - Works up to 24 digits after decimal

- **DOUBLE(M,D)**
    - Like `FLOAT` but with higher precision
    - Supports up to 53 digits after decimal

- **DECIMAL(P,D)**
    - Stores exact numeric values (e.g. money)
    - `P` = total significant digits (1–65), `D` = digits after decimal (0–30)
    - Example: `DECIMAL(6,2)` -> max 9999.99

### Date & Time Types
- **DATE**
    - Format: `YYYY-MM-DD`
    - Range: 1000-01-01 to 9999-12-31
    - Oracle format: `DD-MON-YYYY` (e.g. `10-SEP-2019`)

- **DATETIME**
    - *Combination of date and time*
    - Format: `YYYY-MM-DD HH:MM:SS`
    - Example: `2018-12-04 15:30:00`

- **TIMESTAMP**
    - Like `DATETIME` but without separators
    - Example: `20181204153000`

- **TIME**: Format: `HH:MM:SS`

- **YEAR(M)**
    - Stores year only
    - `M` can be 2 (e.g. `18`) or 4 (e.g. `2018`)

### String Types
- **CHAR(M)**
    - *Fixed-length string (1–255)*
    - Always takes `M` space (padded with spaces)
    - *Best for fixed-size data* (e.g. Grade, EmpCode)

    - Faster but Takes more Memory

    - **Example**: `CHAR(20)` with "MOBILE" -> occupies 20 bytes

- **VARCHAR(M)**
    - Variable-length string (1–65535, from MySQL 5.0.3; earlier max 255)
    - Takes only Required Size
    - *Best for variable data* (e.g. name, address)

    - Slower but Takes less Memory

    - **Example**: `VARCHAR(20)` with "MOBILE" -> occupies 6 bytes

- **VARCHAR2** (*Oracle* only)
    - Similar to `VARCHAR`
    - Difference: treats **Empty String** and **NULL** as the same

### No-Value Type
- **NULL** = *Missing Information*
    - Can appear in any column unless restricted by `NOT NULL` or `PRIMARY KEY`
    - NULL != 0, NULL != space
    - Represents *nothing*

    - **Example**: If email is not available, insert `NULL`

## SQL Command Syntax
- **Keywords**: *Have Special Meaning* | Programming Tokens

- **Clause**: *These Support "Keywords"* | Ex: `FROM`, `WHERE`, etc.

- **Arguments**: *Values passed to "Clause"s*

- **Comments**: `# Single-Line`, `-- Single-Line`, `/* Multi-Line */`

### Example
```sql
SELECT * FROM employee WHERE salary > 12000;
```

- `SELECT` -> *Keyword*
- `FROM`, `WHERE` -> *Clause*
- `employee` -> *Argument* to `FROM`
- `SALARY > 12000` -> *Argument* to `WHERE`

### SQL Queries
#### SQL Creating & Using & Dropping Database
```sql
CREATE DATABASE <db_name>; -- Creation of Database

SHOW DATABASES; -- Showing Database

USE MYDB; -- Using Database

DROP DATABASE <db_name> [IF EXISTS <db_name>] -- Dropping Database
```

#### SQL Creating & Inserting & Dropping Table
##### Creation of Table
```sql
CREATE TABLE <table_name> (
    <ColumnName> <datatype(size)> [Constraint],
    <ColumnName> <datatype(size)> [Constraint], ...
);
```

#### SQL Performing Calculations
- *SQL allows performing simple Arithmetic Operations directly in Queries*

##### Example
```sql
SELECT 100 + 200 * 300; -- 60100
```

#### SQL Selecting Record
- "*Used to Query Tables and Fetch desired Records*"

```sql
SELECT <* | col1, col2, ...> FROM <table_name> ...;
```

- **\*** The Heading of the Output Table will be based *exactly* on the Select List

##### DISTINCT Keyword
- *Removes duplicates Rows from the Result*

```sql
SELECT DISTINCT <* | col1, col2, ...> FROM <table_name>;
```

##### Column Alias
- *A Label can given to a column for display in the output*

```sql
SELECT <col1>, <col2> AS <alias>, ... FROM <table_name>;
```

##### Handling `{sql}NULL`
```sql
SELECT <col1>, IFNULL(<col2>, "<placeholder>"), ... FROM <table_name>;
```

##### Putting Text in Query Output
```sql
SELECT <col1>, concat("<text>", <col2>), ... FROM <table_name>;

SELECT <col1>, "<text>", <col2>, ... FROM <table_name>; -- Adds Column with all Rows = "<text>"
```

##### Sorting Output
```sql
SELECT <col1>, <col2>, ... FROM <table_name> ORDER BY <col1> <ASC | DESC>, <col2> <DESC | ASC>;
-- Sort by <col1> and within it, sort by <col2>
```

##### Conditional Clauses (MOC)
###### SQL WHERE Clause
- *Used to Select Specific Rows*

```sql
SELECT <* | col1, col2, ...> FROM <table_name> WHERE <condition>;

-- Example
SELECT * FROM emp WHERE dept = 'Sales' AND salary BETWEEN 18000 AND 30000;
```

- Operators can be used in the Conditional -> Programming Operators and SQL Operators

###### SQL GROUP BY Clause
- *Used to Divide the Table into Groups based on a Column, and then apply Aggregate Functions on each Group*

- **\*** When using `{sql}GROUP BY`, the `{sql}SELECT` list can only include:
    - The Aggregate Functions of *any* Column
    - The *Column(s)* grouped by unless Aggregates used

    - Any other Column will give an Error

```sql
SELECT <col1>, <AGGREGATE(<col2>)>, ... FROM <table_name> GROUP BY <col1>;

-- ❌ Error: '<col3>' is not part of GROUP BY
SELECT <col1>, <AGGREGATE(<col2>)>, <col3>, ... FROM <table_name> GROUP BY <col1>;
```

- -> "SQL HAVING Clause"

###### SQL HAVING Clause
- *Used to Filter Groups formed by `{sql}GROUP BY`*

- **Difference with WHERE Clause:
    - `{sql}WHERE`:
        - Used for *Individual Rows*
        - Applied *before* Grouping
        - Can't use Aggregate Functions
    - `{sql}HAVING`:
        - Used for *Groups*
        - Applied *after* Grouping
        - Can use Aggregate Functions

```sql
SELECT <col1>, <AGGREGATE(<col2>)>, ... FROM <table_name> GROUP BY <col1> HAVING ...;
```
- Operators can be used in the Conditional -> Programming Operators and SQL Operators

## SQL Operators
- These are *additional special* Programming Operators for *SQL*

- **BETWEEN**: *Check for Values within a Range (Inclusive)* 
    - Equivalent to `<= x <=`
    - -> `{sql}WHERE <val> BETWEEN <val1> AND <val2>`

- **IN**: *Check if a Value matches any Value from a List*
    - -> `{sql}WHERE <val> IN (2, 4, 5)`

- **LIKE**: *Check for Pattern Matching in Text Columns*
    - **Wildcards**:
        - *%* -> Multiple Characters
        - *_* -> Single Character
    - -> `{sql}WHERE <val> LIKE <condition>`
    - **Example**: `{sql}SELECT * FROM emp WHERE name LIKE '%s____' -- Letters Ending with "s" + 5 letters`

- **IS NULL / IS NOT NULL**: *Check for Null Values*
    - -> `{sql}WHERE <val> IS [NOT] NULL;`

## SQL Functions
- These are Functions for *SQL*

- **Parameters**: *Values which are Retrieved in the function's Definition*
- **Arguments**: *Values which are Passed in the function Call*

### SQL Aggregate Functions
- "*Perform Calculations on a Group of Rows and return a Single Value as the Result*"

- **The Aggregate Functions**
    - `{sql} SUM(<col>)`: *Returns the Sum of all non-NULL values in the Column*
    - `{sql} AVG(<col>)`: *Returns the Average of all non-NULL values in the Column*
    
    - `{sql} COUNT(<col>)`: *Counts all non-NULL values in the Column*
    - `{sql} COUNT(*)`: *Counts all Rows, including those with NULL values*
    
    - `{sql} MAX(<col>)`: *Returns the Maximum value in the Column*
    - `{sql} MIN(<col>)`: *Returns the Minimum value in the Column*

- **\*** These ignore `{sql} NULL` values, except `{sql} COUNT(*)`

### SQL Date & Time Functions
- On *Date* and Time

- `{sql} NOW() / CURRENT_TIMESTAMP()`: *Current date and time*
- `{sql} CURDATE() / CURRENT_DATE()`: *Current date*
- `{sql} CURTIME() / CURRENT_TIME()`: *Current time*
- `{sql} DATE(<expr>)`: *Extracts date part from datetime*
- `{sql} TIME(<expr>)`: *Extracts time part from datetime*
- `{sql} YEAR(<date>)`: *Returns year*
- `{sql} MONTH(<date>)`: *Returns month (1–12)*
- `{sql} DAY(<date>) / DAYOFMONTH(<date>)`: *Returns day of month*
- `{sql} DAYNAME(<date>)`: *Returns weekday name*
- `{sql} MONTHNAME(<date>)`: *Returns month name*
- `{sql} HOUR(<time>)`: *Returns hour (0–23)*
- `{sql} MINUTE(<time>)`: *Returns minutes*
- `{sql} SECOND(<time>)`: *Returns seconds*
- `{sql} DATEDIFF(<date1>, <date2>)`: *Difference in days*
- `{sql} TIMEDIFF(<time1>, <time2>)`: *Difference in time*
- `{sql} ADDDATE(<date>, INTERVAL <n> <unit>)`: *Adds interval to date*
- `{sql} SUBDATE(<date>, INTERVAL <n> <unit>)`: *Subtracts interval from date*

### SQL Numeric Functions
- `{sql} ABS(<x>)`: -> Modulus
- `{sql} POWER(<x>, <y>) / POW(<x>, <y>)`: $\large x^y$ | Exponential Function
- `{sql} SQRT(<x>)`: $\large \sqrt{ x }$
- `{sql} MOD(<x>, <y>)`: *Remainder of $\large \frac{x}{y}$*
- `{sql} ROUND(<x>, <d>)`: *Rounds $\large x$ to $\large d$ decimal places*
- `{sql} TRUNCATE(<x>, <d>)`: *Truncates $\large x$ to $\large d$ decimal places*
- `{sql} CEIL(<x>) / CEILING(<x>)`: -> Ceiling Function
- `{sql} FLOOR(<x>)`: -> Floor Function
- `{sql} RAND()`: *Random number between $\large 0$ and $\large 1$*
- `{sql} SIGN(<x>)`: -> Signum Function

### SQL String Functions
- `{sql} LCASE(<str>) / LOWER(<str>)`: *Converts string to lowercase*
- `{sql} UCASE(<str>) / UPPER(<str>)`: *Converts string to uppercase*
- `{sql} LENGTH(<str>)`: *Returns length of string in bytes*
- `{sql} CHAR_LENGTH(<str>)`: *Returns number of characters*
- `{sql} CONCAT(<str1>, <str2>, …)`: *Concatenates two or more strings*
- `{sql} CONCAT_WS(<sep>, <str1>, <str2>, …)`: *Concatenates with a separator*
- `{sql} LEFT(<str>, <n>)`: *Returns leftmost $\large n$ characters*
- `{sql} RIGHT(<str>, <n>)`: *Returns rightmost $\large n$ characters*
- `{sql} SUBSTRING(<str>, <start>, <length>)`: *Extracts part of a string*
- `{sql} LOCATE(<substr>, <str>) / POSITION(<substr> IN <str>)`: *Returns position of substring*
- `{sql} INSTR(<str>, <substr>)`: *Returns first occurrence position of substring*
- `{sql} REPLACE(<str>, <from_str>, <to_str>)`: *Replaces all occurrences*
- `{sql} TRIM(<str>)`: *Removes leading and trailing spaces*
- `{sql} LTRIM(<str>)`: *Removes leading spaces*
- `{sql} RTRIM(<str>)`: *Removes trailing spaces*
- `{sql} REVERSE(<str>)`: *Reverses the string*

---
# Permanent Notes
- -> [[Structured Query Language]]
- -> [[SQL DataTypes]]
- -> [[SQL Command Syntax]]
- -> [[SQL Queries]]
- -> [[SQL Creating & Using & Dropping Database]]
- -> [[SQL Creating & Inserting & Dropping Table]]
- -> [[SQL Selecting Record]]
- -> [[SQL Performing Calculations]]
- -> [[SQL Operators]]
- -> [[SQL Functions]]
- -> [[SQL Aggregate Functions]]
- -> [[SQL Date & Time Functions]]
- -> [[SQL Numeric Functions]]
- -> [[SQL String Functions]]
- -> [[SQL GROUP BY Clause]]
- -> [[SQL WHERE Clause]]
- -> [[SQL HAVING Clause]]
- -> [[SQL Starter Script]]
---
created: 2025-11-01 11:07
tags:
  - Study/CS
  - Programming/SQL
status: Done
---
# Source Notes
## SQL Table Joins
- "*A Join combines Rows from 2 or more Tables*"

- **\*** In these Queries, *more than 1 Table is listed* in the `{sql}FROM` Clause

### SQL Cross Join
- It is Cartesian Product (or, Cross Product)

- "*Returns all Possible Combinations of all Rows from both Tables*", each Row of 1st Table is joined with every Row of 2nd Table

- $\large \text{Total Rows after Cross} = \text{Cardinality of 1st Table} \times \text{Cardinality of 2nd Table}$

```sql
SELECT ..., alias_for_2.<col_of_2> FROM <table1>, <table2> alias_for_2;
-- or
SELECT ... FROM <table1> JOIN <table2>;
-- or
SELECT ... FROM <table1> CROSS JOIN <table2>; -- MySQL Specific
```

- **\*** If the Select List includes a Column Name that is same in both Tables, it will throw an `Ambiguity` Error

### SQL Equi Join
- "*Returns only the Rows where the Values of specified Columns in both Tables are equal, combining matching Rows based on that common Column*"

- **Important Points**:
    - **\*** It is SQL Cross Join but with a Equality Condition

    - `*` is generally put in the Select List, leading to *common columns appearing twice*

- **Non-Equi Join**: Uses a *Non-Equality Condition*

```sql
SELECT * FROM <table1>, <table2> WHERE <Equality Condition + Other Conditions>;

SELECT * FROM <table1> JOIN <table2> ON <Equality Condition> [OTHER CONDITION] -- MySQL
```

### SQL Natural Join
- "*Returns only the Rows with matching Values in the common Columns, but removes Duplicate Columns from the Output*"

- **Important Points**:
    - **\*** It is SQL Cross Join but it *removes Duplicate Columns*
    - Similar to SQL Equi Join but *auto-matches Columns with same Name and shows them only once*

    - Don't use `*` but, Specify the Columns in the Select List
    - **\*** In the MySQL Specific way, if you use `*` and there are same Named Columns in both Table, MySQL will throw an error of `Ambiguity`

```sql
SELECT <col1>, <col2> FROM <table1>, <table2> WHERE <Equality Condition + Other Conditions>;

SELECT * FROM <table1> NATURAL JOIN <table2>; -- MySQL Specific
```

---
# Permanent Notes
- -> [[SQL Table Joins]]
- -> [[SQL Cross Join]]
- -> [[SQL Equi Join]]
- -> [[SQL Natural Join]]
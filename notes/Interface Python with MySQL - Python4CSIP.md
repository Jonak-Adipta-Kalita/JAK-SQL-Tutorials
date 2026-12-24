---
created: 2025-11-01 11:19
tags:
  - Study/CS
  - Programming/SQL
  - Programming/Python
status: Done
---
# Source Notes
- Connecting Python and MySQL

- **\*** Will be using the `{python}mysql.connector` package

```python
import mysql.connector as mys

connection = mys.connect(host="<HOST_NAME>", user="<USER_NAME>", passwd="<PASSWORD>", database="<DATABASE_NAME>") # Establishing Connection

if connection.is_connected(): # Checking Connection
    pass

cursor = connection.cursor() # Creating Cursor

cursor.execute("<SQL Query>") # Executing a SQL Query
```

## Fetching SQL DB in Python
- The following functions can be utilized
    - `{python} fetchall()` - It will return all Record in Tuple
    - `{python} fetchone()` - It will return the Records One-by-One until None remains
    - `{python} fetchmany(<n>)` - It will return $\large n$ number of Records in Tuple; Empty if there is no more
    - `{python} rowcount` - It will return the *Number of Rows retrieved so far* with Cursor

```python
cursor.execute("<SQL Query>")

data = cursor.fetchall()

while True:
    curr_data = cursor.fetchone()
    retrieved_till_now = cursor.rowcount

data = cursor.fetchmany(n)
```

- **\*** To pass on Variables from Python to the Query String, we can use String Formatting
```python
query = "SELECT * FROM employer WHERE dept='%s' AND salary >= %s" % (d, s)
query = "SELECT * FROM employer WHERE dept='{0}' AND salary >= {1}".format(d, s)
query = "SELECT * FROM employer WHERE dept='{dept}' AND salary >= {salary}".format(dept=d, salary=s)
```

## Manipulate SQL DB in Python
```python
query = "<Query using INSERT or UPDATE>"

cursor.execute(query)
connection.commit()
```

---
# Permanent Notes
- -> [[Python + MySQL]]
- -> [[Fetching SQL DB in Python]]
- -> [[Manipulate SQL DB in Python]]
---
created: 2025-11-01 10:05
tags:
  - Study/CS
  - Programming/DB
status: Done
---
# Source Notes
- **Database**: "*It is a collection of interrelated data, stored together to serve multiple purposes in the same organization. It is independent of the programs utilizing its data*"

- **Database System**: A Database along with DBMS

## Database Management System
- "*It is a Software that is responsible for storing, maintaining and utilizing Databases*"

- **Data Redundancy**: *Duplication of Data*
- **Data Inconsistency**: *Mismatched multiple copies of same data*

- **Purpose for DBMS**:
    - Provides a *centralized* control of the Data
    - Minimizes a lot of issues like Redundancy, Inconsistency, Non-Standardization in Data

    - Database *reduces Redundancy*
    - Database *controls Inconsistency*
    - Database *facilitate Sharing of Data*
    - Database *ensures Security*
    - Database *maintains Integrity*
    - Database *enforces Standard*

## Relational Database
### Components of Relational DB Table
- **Byte**: You know the Deal :)
- **Data Item**: *It is the smallest unit of named Data*
- **Field**: *Represents one type of Information*, These are the Columns in a Table
- **Record**: *Represents a complete unit of information*, These are the Rows in a Table
- **Table**: *It is the collection of all Occurrences of a given type of Logical Record*

![[Components of a R DB Table.png]]

### Relational DBMS Common Examples
- Oracle Database
- Microsoft SQL Server
- IBM DB2, IBM Informix
- SAP Sybase Adaptive Server Enterprise, SAP Sybase IQ
- Teradata, etc.

#### OpenSource
- -> **MySQL**: *It is a Relational Database Management System that can virtually run on anything. Popular for Web-based online Publishing. It is a part of LAMP Stack*

- -> **SQLite**: *Instead of a Client-Server DB Engine, it is Embedded into the End Program. Most widely deployed DB Engine, and used by many softwares*

- -> **PostgreSQL**: *It is a General Purpose and Object-Relational Database Management System. This is the most advanced out there. Its source available and free*

### Relational Model Terminology
- Introduced by *E.F. Codd* of *IBM*

- Relation Table in RDBMS

- **Domain**: "*It is the Pool of Values from which the values in a Column are drawn from*"

- **Tuples**: "*The Rows of a Relation are generally referred to as Tuples*"
    - **Cardinality**: "*It is the Total Number of Tuples in a Relation*"

- **Attributes**: "*The Columns of a Relation are generally referred to as Attributes*"
    - **Degree**: "*It is the Total Number of Attributes in a Relation*"

#### Relation Table in RDBMS
- "*It is the Table*", based on Relation

- **Properties**:
    - 1) *All Items of the same Column are of the same Programming DataTypes kind*
    - 2) *For a Row, each column must be Atomic and, not more than 1 value*
    - 3) *All Rows of a Relation are distinct. Therefore, no 2 Rows are ever similar in all of its Columns*
    - 4) *Order is defined with both Row and Order combined, like a Coordinate System*
    - 5) *The Ordering of the Columns is immaterial*

#### View Table
- "*It is a Relation Table in RDBMS that does not exists in its own, but is derived from a Base Table with certain conditions*"

- Example with SQL
```sql
CREATE VIEW GoodItems AS
SELECT * FROM Items
WHERE Price > 12
```

#### Relational Database Keys
- "*These are important to be able to specify how Rows in a Relational Database is distinguished conceptually*"

- **Candidate Key**: "*Any Attribute in a Relation that possesses Uniqueness*"
- Primary Key
- **Alternate Key**: "*Any Candidate Key, which isn't Primary*"
- Foreign Key

- **Important Points**
    - All Primary Key and Alternate Keys are Candidate Keys
    - If Multiple Candidate Keys are there, One is chosen to be Primary Key and rest are Alternate Keys

![[Relational Database Keys.png]]

##### Primary Key
- "*It is one or more Attributes that can uniquely identify Tuples within a Relation*"
- **Composite Primary Key**: When a Primary Key is made up of 2 or more Attributes

- It is *Non-Redundant* and, *doesn't have Duplicates* in the same Relation
- Cannot have a `NULL` value

- **Primary Table**: The Table with the Primary Key

##### Foreign Key
- "*It is a Non-Key Attribute in a Relation Table whose values are derived from the Primary Key of another Relation Table in relation with*"

- **Foreign Table**: The Table with the Foreign Key

#### Referential Integrity
- "*These are a System of Rules that a DBMS uses to ensure that relationships between records in related Tables are valid; Aswell as, takes measures so that client cannot change related Data*"

- **Important Conditions**:
    - 1) The Matching Field from the Primary Table is a Primary Key, or has an unique Index
    - 2) Related Fields have the same Programming DataTypes
    - 3) Both Tables belong to the same Database. If the Tables are linked, they must have same DBMS format, and the Database in which they are stored must be open to se Referential Integrity

- **Rules to Observe** if it is Enforced:
    - For Foreign Key Field:
        - Can't add something that isn't a Primary Key in the related Table
        - However, a `NULL` Value can be used for showing no Relation
    - Can't Delete a Record from Primary Table if matching records exist in a related Table
    - Can't change a Primary Key in the Primary Table if there exists a Relation with it

## Structured Query Language
### MySQL
- **Site**: https://www.mysql.com/

- **Characteristics**:
    - *Free*ly available *Open Source* Relational Database
    - Info is stored in *Tables*
    - Supports *Secure Environment* for managing Data
    - It is a *Multiuser* system

- **History**:
    - Chief Inventor: "*Michael Widenius* (aka *Monty*)"
    - Logo: *Sakila* | Named after Monty's Daughter *My*

- **The Server**: Listens for Client Requests coming on over the Network and access the Database as per the requirements and provide the requested information to the Client

- **The Client**: Programs that connect to the Server and sends requests and receives response
    - Can be a CLI, or a Frontend Connection like Python or JS

- **Features of MySQL**:
    - *It runs very Fast*
    - *Ease of Use*: Can be managed from *CLI* or *GUI*
    - *Open Source & Free*
    - *Is Portable, can be run Anywhere*
    - *Has DataTypes*
    - *Is Scalable and can handle Large Databases (Millions of Records)*
    - *Localization*: Server can provide Errors in multiple Languages

    - **\*** Exporting and Importing of Database is possible
    - **\*** Uses Structured Query Language

### SQL
- It is a **Data Sublanguage** - *Its purpose is only to interact with Database*

- **Transaction**: One complete unit of a Work

- **Features**:
    - Allows *Creation* and *Modification* of a DB's *Structure and Contents*
    - Allows *Changing Security Settings* for System
    - *Permitting Users* for working on Tables or DBs
    - *Querying Database*

#### SQL Statement Classifications
- **\*** SQL Statements can be classified into 5 Parts, we will be studying 3 of those parts

##### Data Definition Language
- *Used to define or modify the structure of Schema Objects*

- **1) Create, Alter and Drop Schema Objects**:
    - Using `CREATE`, `ALTER`, `DROP`, `RENAME`, `TRUNCATE`, etc.

- **2) Data Control Language**: 
    - Used to *Grant or Revoke* permissions to work upon Schema Objects
    - Usable by the Owner of the table
    - Using `GRANT`, `REVOKE`, etc.

- **3) Maintenance Commands**:
    - Used to *Analyze* Information on a Table, with the aim of maintaining it
    - Using `ANALYZE TABLE`, `CHECK TABLE`, `REPAIR TABLE`, `RESTORE TABLE`, etc.

##### Data Manipulation Language
- *These are Commands that help in manipulating the Database*

- **Procedural DMLs**: *Requires the specification* of *method of retrieval* of the Data required
- **Non-Procedural DMLs**: *No need to mention* the *retrieval method* of the Data required

- Using `INSERT INTO`, `UPDATE`, `DELETE`, `SELECT`, etc.

- **Embedded DML**: *Embedded form of SQL is designed for use within General-Purpose Programming*

##### Transaction Control Language
- *Deals and manages Transactions to ensure Data integrity*

- `COMMIT`: *Makes the changes made by statements issued, permanent*
- `ROLLBACK`: *Undoes all changes since the beginning of a Transaction or a SAVEPOINT*
- `SAVEPOINT`: *Marks a point in Transaction, in case ROLLBACK is required*
- `SET Transaction`: *Establishes properties for the current Transactions*

---
# Permanent Notes
- -> [[Database]]
- -> [[Database Management System]]
- -> [[Relational Database]]
- -> [[Relational DBMS Common Examples]]
- -> [[Components of Relational DB Table]]
- -> [[Relational Model Terminology]]
- -> [[View Table]]
- -> [[Relational Database Keys]]
- -> [[Referential Integrity]]
- -> [[Primary Key]]
- -> [[Foreign Key]]
- -> [[Relation Table in RDBMS]]
- -> [[Structured Query Language]]
- -> [[MySQL]]
- -> [[SQL Statement Classifications]]
- -> [[Data Definition Language]]
- -> [[Data Manipulation Language]]
- -> [[Transaction Control Language]]
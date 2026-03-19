# Experiment 1: Table Creation and Basic Operations

## Aim
To create tables with given constraints, insert values, and perform basic SQL operations such as DELETE, UPDATE, ALTER, and DROP.

## Theory
A database table is a structured collection of data organized in rows and columns. In DBMS, constraints are rules applied to table columns to ensure data integrity.

Primary Key:
A column that uniquely identifies each record in a table.

Foreign Key:
A column that establishes a relationship between two tables.

Basic SQL Operations:
- CREATE: Used to create tables.
- INSERT: Used to add data into tables.
- DELETE: Used to remove records.
- UPDATE: Used to modify existing data.
- ALTER: Used to modify table structure.
- DROP: Used to delete a table.

These operations are essential for managing and manipulating data in relational databases.

## Questions
1. What is a primary key?
2. What is a foreign key?
3. Difference between DELETE and DROP.
4. What is the purpose of ALTER command?
5. What are constraints in DBMS?

## Query

### 1. Create EMPLOYEE Table
```sql
CREATE TABLE EMPLOYEE (
    EMPNO NUMBER(4) PRIMARY KEY,
    ENAME VARCHAR2(20) NOT NULL,
    JOB VARCHAR2(20),
    MGR NUMBER(4),
    HIREDATE DATE,
    SAL NUMBER(10),
    COMM NUMBER(7),
    DEPTNO NUMBER(2)
);
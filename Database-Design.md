# Database Design

## Database Overview

The application uses PostgreSQL to store
and manage student records.

The database schema is defined in:

database/schema.sql

## Students Table

| Column | Data Type | Constraint |
|--------|-----------|------------|
| student_id | VARCHAR(20) | Primary Key |
| first_name | VARCHAR(100) | NOT NULL |
| last_name | VARCHAR(100) | NOT NULL |
| department | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | NOT NULL, UNIQUE |

## SQL Schema

```sql
CREATE TABLE IF NOT EXISTS students (
    student_id VARCHAR(20) PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    department VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

## Database Initialization

The application automatically creates the students
table during startup if it does not already exist.

This allows the system to start with an empty
database after installation or reset.

## CRUD Operations

- CREATE: Insert a new student.
- READ: Retrieve stored student records.
- UPDATE: Modify existing student information.
- DELETE: Remove a student record.

## Transaction Management

The application uses pqxx::work to manage
database transactions.

Successful operations are committed.
Uncommitted changes are rolled back when
an exception occurs.

## Parameterized Queries

Parameterized SQL queries are used to pass
student information safely to PostgreSQL.

## Data Integrity

The primary key prevents duplicate student IDs.

The unique email constraint prevents duplicate
email addresses.

Input validation is performed before database
operations.

## Data Persistence

PostgreSQL data is stored in the sis-db-data
Docker volume.

Stopping the system preserves student records.

Resetting the system removes the database volume
and permanently deletes stored records.
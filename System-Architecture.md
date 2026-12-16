# System Architecture

## Overview

The system consists of two Docker containers:
a C++ application container and a PostgreSQL
database container.

Both containers communicate through a private
Docker bridge network.

## Architecture Diagram

```mermaid
flowchart TD
    U[User] --> A[C++ CLI Application]
    B[Bash Scripts] --> A
    B --> D[PostgreSQL Container]
    A --> N[Private Bridge Network]
    N --> D
    D --> V[Database Volume]
    A --> L[Host Log Directory]
```

## Application Container

- Container name: sis-app
- Base image: Ubuntu 24.04
- Programming language: C++17
- Database library: libpqxx
- Build tool: Makefile

The application provides a command-line interface
for managing student records.

## Database Container

- Container name: sis-postgres
- Image: postgres:latest
- Database: sis_db
- Port: 5432

PostgreSQL stores student information and handles
database transactions.

## Docker Network

The sis-network bridge network allows the application
to communicate with PostgreSQL using the database
container name.

The database port is not published to the host.

## Persistent Storage

The sis-db-data named volume stores PostgreSQL data.

The logs directory is mounted from the host into
the application container.

Student records and error logs remain available
when containers are removed or recreated.

## Orchestration

Bash scripts manage the Docker resources.
Docker Compose is not used in this project.

## Configuration

Database connection settings are provided through
environment variables in the .env file.

Sensitive information is excluded from Git.
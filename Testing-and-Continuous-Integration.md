# Testing and Continuous Integration

## Testing Overview

The project contains 18 automated tests.

The tests are divided into unit tests
and database integration tests.

## Unit Tests

File: tests/validation_test.cpp

| Test | Result |
|------|--------|
| Valid student ID | Passed |
| Invalid student ID | Passed |
| Valid student name | Passed |
| Invalid student name | Passed |
| Valid department | Passed |
| Empty department | Passed |
| Valid email address | Passed |
| Invalid email address | Passed |

Total: 8 passed, 0 failed.

## Integration Tests

File: tests/crud_test.cpp

| Test | Result |
|------|--------|
| Initialize empty student table | Passed |
| Insert student | Passed |
| List student records | Passed |
| Update student | Passed |
| Reject duplicate student ID | Passed |
| Reject duplicate email address | Passed |
| Rollback failed insert operations | Passed |
| Update non-existing student | Passed |
| Delete non-existing student | Passed |
| Delete student | Passed |

Total: 10 passed, 0 failed.

## Test Environment

Integration tests use a separate PostgreSQL
database called sis_test_db.

The test environment has its own Docker
container and network.

This protects existing student records
during automated testing.

## Makefile Commands

| Command | Purpose |
|---------|---------|
| make | Build the application |
| make unit-test | Run unit tests |
| make integration-test | Run database integration tests |
| make test | Run all automated tests |
| make clean | Remove build files |

Integration tests require the isolated
PostgreSQL test environment.

## Manual System Tests

The following operations were tested manually:

- Student CRUD operations
- Invalid input handling
- Duplicate record handling
- Error logging
- Interactive Docker terminal
- Start, stop and reset idempotency
- Database persistence
- Log persistence
- Database initialization after reset
- Startup failure and resource cleanup

## GitHub Actions

Workflow file:

.github/workflows/ci.yml

The CI workflow runs on Ubuntu 24.04.

It is triggered by pushes and pull requests
for the configured branches.

## CI Workflow Steps

1. Checkout the repository.
2. Install ShellCheck.
3. Validate Bash scripts.
4. Build the Docker image.
5. Create an isolated test network.
6. Start PostgreSQL.
7. Check database readiness.
8. Run all 18 automated tests.
9. Clean up test resources.

## CI Error Resolution

A YAML syntax error occurred while adding
ShellCheck validation to the workflow.

The workflow file was corrected and the fix
was recorded in a separate commit.

The updated workflow completed successfully.

## Test Results

- Unit tests: 8/8 passed
- Integration tests: 10/10 passed
- Total automated tests: 18/18 passed
- ShellCheck: Passed
- GitHub Actions: Passed

## References

- [GitHub Actions Results](https://github.com/Cerendfbu/student-information-system/actions)
- [Installation and Testing Guide](https://github.com/Cerendfbu/student-information-system/blob/develop/INSTALL.md)
# Week 3 Progress Report

## Student Information

- Student: Ceren Duvarci
- Student ID: 230304014
- Course: System Programming
- Project: Student Information System with Docker Containers

## Weekly Objectives

- Implement student database operations.
- Develop an interactive CLI application.
- Add input validation and error handling.
- Implement automated tests.
- Configure continuous integration.
- Complete Bash scripts.
- Prepare project documentation.
- Prepare the final project release.

## Completed Tasks

### C++ Application

- Created the student database schema.
- Implemented all four CRUD operations.
- Developed the interactive CLI menu.
- Added student input validation.
- Added duplicate record handling.
- Implemented database transactions.
- Added exception handling and error logging.

### Testing

- Implemented 8 unit tests.
- Implemented 10 integration tests.
- Verified failed insert rollback behavior.
- Tested database initialization.
- Tested all CRUD operations manually.
- Automated testing through the Makefile.

All 18 automated tests passed successfully.

### Docker and Bash

- Improved the startup script.
- Added interactive container support.
- Added persistent error logging.
- Implemented reset.sh.
- Implemented push.sh.
- Verified start, stop and reset idempotency.
- Verified student data persistence.
- Verified log persistence.
- Tested startup failure cleanup.

All five Bash scripts passed ShellCheck validation.

### Continuous Integration

- Created the GitHub Actions workflow.
- Automated Docker image builds.
- Configured an isolated PostgreSQL test environment.
- Automated unit and integration tests.
- Added ShellCheck validation.
- Verified successful CI results.

### Documentation

- Updated README.md.
- Created INSTALL.md.
- Created MANUAL.md.
- Added a system architecture diagram.
- Added technical references.
- Updated the project Wiki.

## Challenges and Solutions

### Interactive Docker Application

The application required interactive input.

The startup script was updated to use interactive
terminal support while running in detached mode.

### Persistent Logging

Error logs were initially stored inside
the temporary application container.

A host directory was mounted into the container
to preserve log files.

### CI Configuration Error

A YAML syntax error occurred while adding
ShellCheck to the workflow.

The workflow was corrected and successfully
tested again.

## GitHub Activity

During Week 3:

- 17 meaningful commits were created so far.
- 6 new issues were created.
- 5 feature pull requests were completed.
- Self-reviews were performed.
- Project Board statuses were updated.
- Technical Wiki documentation was expanded.

## Remaining Tasks

- Perform the final clean installation test.
- Complete the final project verification.
- Merge develop into main through a pull request.
- Publish Docker Hub v1.0 and latest images.
- Create GitHub Release v1.0.
- Prepare presentation and live demonstration.
- Prepare the final submission ZIP file.

## Weekly Summary

The main application development, automated testing,
Docker orchestration and documentation are complete.

The system successfully manages student records
using C++, PostgreSQL and Docker.

The remaining work focuses on final verification,
release preparation and project submission.

## Final Release Update - December 18, 2026

- Completed the final application tests.
- Added direct command-line support and improved logging.
- Verified the existing interactive menu.
- Published Docker Hub v1.0 and latest images.
- Merged develop into main through pull request #27.
- Published GitHub Release v1.0.
- Prepared the live demo guide and final submission ZIP file.

The final project version is ready for submission.
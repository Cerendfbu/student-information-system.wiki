## Week 2 - Docker Containers and Bash Orchestration

### Completed Tasks

- Configured the PostgreSQL container.
- Created a private bridge network and named volume.
- Added environment variable configuration.
- Developed the C++ application Dockerfile and Makefile.
- Implemented start.sh, stop.sh and status.sh.
- Added database readiness checks using pg_isready.
- Implemented error handling and cleanup using trap.
- Connected the C++ application to PostgreSQL using libpqxx.
- Published the initial application image on Docker Hub.
- Updated README.md with the Docker Hub link.

### Testing

- Docker image build and execution: Passed
- PostgreSQL connection: Passed
- Container communication: Passed
- Start and stop script idempotency: Passed
- Error handling and resource cleanup: Passed
- Data persistence: Passed
- ShellCheck: Passed
- Docker Hub public access: Passed

### GitHub Activity

- 8 new commits
- 4 pull requests
- 4 self-reviews
- 4 completed issues
- Project board updated

### Docker Hub

https://hub.docker.com/r/cerendfbu/sis-project-app

Current image tag: latest

### Next Week

- Implement student CRUD operations.
- Add input validation and transaction management.
- Improve error handling and logging.
- Implement unit and integration tests.
- Configure GitHub Actions.
- Complete reset.sh and push.sh.
- Complete project documentation.
- Publish the final Docker image with the v1.0 tag.
- Prepare presentation and live demo.
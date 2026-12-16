# Docker and Bash Scripts

## Overview

The project uses Bash scripts to manage Docker
containers, networks and persistent storage.

Docker Compose is not used.

## Docker Resources

| Resource | Name |
|----------|------|
| Application container | sis-app |
| Database container | sis-postgres |
| Bridge network | sis-network |
| Database volume | sis-db-data |
| Application image | sis-project-app:dev |

## Bash Scripts

### start.sh

```bash
sudo ./scripts/start.sh
```

Creates the required Docker resources, starts
PostgreSQL, checks database readiness, builds
the application image and starts the application.

### stop.sh

```bash
sudo ./scripts/stop.sh
```

Stops and removes the containers and network.
Student records and error logs are preserved.

### status.sh

```bash
sudo ./scripts/status.sh
```

Displays container, network and volume status.

### reset.sh

```bash
sudo ./scripts/reset.sh
```

Removes the containers, network and database volume.

Warning: This operation permanently deletes
all stored student records.

### push.sh

```bash
sudo ./scripts/push.sh
```

Builds and tags the application image for Docker Hub.

The configured release tags are v1.0 and latest.

The final publishing operation will be performed
during the release stage.

## Interactive Application

The application container uses interactive
terminal support with Docker's -dit options.

Connect to the application using:

```bash
sudo docker attach sis-app
```

Press Enter if the menu is not visible.

Use Ctrl+P followed by Ctrl+Q to detach.

## Error Handling

The scripts use set -euo pipefail and trap
to handle errors.

The startup script removes newly created
containers and network resources if startup fails.

The database volume is preserved.

## Idempotency

The start, stop and reset scripts were executed
multiple times to verify that repeated operations
do not cause resource conflicts.

## Persistent Storage

Student records are stored in the named Docker volume.

Error logs are stored in the host logs directory
using a bind mount.

Both were tested after container recreation.

## ShellCheck

All five Bash scripts passed ShellCheck validation.

```bash
shellcheck scripts/*.sh
```

ShellCheck validation is also included
in the GitHub Actions workflow.
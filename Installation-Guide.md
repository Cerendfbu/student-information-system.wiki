# Installation Guide

## Requirements

- Linux environment with Bash support
- Git
- Docker Engine
- Internet connection

The application uses Ubuntu 24.04 inside Docker.
C++ and PostgreSQL dependencies are installed
inside the containers.

## Clone the Repository

```bash
git clone https://github.com/Cerendfbu/student-information-system.git
cd student-information-system
```

## Environment Configuration

Create the environment file:

```bash
cp .env.example .env
chmod 600 .env
```

Edit the .env file and replace the example
database password with a secure password.

The .env file must not be committed to GitHub.

## Start the System

```bash
sudo ./scripts/start.sh
```

The script creates the Docker network and volume,
starts PostgreSQL, builds the application image
and starts the application container.

## Check System Status

```bash
sudo ./scripts/status.sh
```

Both containers should be running.

## Access the Application

```bash
sudo docker attach sis-app
```

Press Enter if the menu is not visible.

Use Ctrl+P followed by Ctrl+Q to detach
without stopping the container.

## Stop the System

```bash
sudo ./scripts/stop.sh
```

Student records and error logs are preserved.

## Reset the System

```bash
sudo ./scripts/reset.sh
```

Warning: Reset permanently deletes all
stored student records.

## Detailed Installation Instructions

See the complete installation guide:

[INSTALL.md](https://github.com/Cerendfbu/student-information-system/blob/develop/INSTALL.md)
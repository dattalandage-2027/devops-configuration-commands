# Docker Container Commands

## Create and run

```bash
# Run in the foreground using the image's default command.
docker run <image-name>:<tag>

# Run in the background and assign a stable container name.
docker run --detach --name <container-name> <image-name>:<tag>

# Publish host traffic to the application's container port.
docker run --detach --name <container-name> --publish <host-port>:<container-port> <image-name>:<tag>

# Automatically remove the container after it exits.
docker run --rm <image-name>:<tag>

# Override one runtime environment variable.
docker run --env <variable-name>=<value> <image-name>:<tag>

# Load runtime variables from a file that is not copied into the image.
docker run --env-file <path-to-env-file> <image-name>:<tag>

# Set a restart policy for a long-running container.
docker run --detach --restart unless-stopped --name <container-name> <image-name>:<tag>

# Override the image's default CMD with another command and arguments.
docker run <image-name>:<tag> <command> <argument>
```

Quote values that contain shell-special characters. Prefer an env file or secret
manager so credentials do not remain in shell history.

## List containers

```bash
# List running containers.
docker container ls

# List running and stopped containers.
docker container ls --all

# Print only container IDs that match a name filter.
docker container ls --all --quiet --filter name=<name-pattern>
```

## Start, stop, and restart

```bash
# Start an existing stopped container.
docker container start <container-name>

# Request graceful shutdown and wait for the default timeout.
docker container stop <container-name>

# Allow a custom number of seconds for graceful shutdown.
docker container stop --time <seconds> <container-name>

# Restart an existing container.
docker container restart <container-name>

# Pause and resume all processes in a running container.
docker container pause <container-name>
docker container unpause <container-name>
```

## Run commands inside a container

```bash
# Start an interactive shell when the image contains /bin/sh.
docker container exec --interactive --tty <container-name> /bin/sh

# Run one non-interactive diagnostic command.
docker container exec <container-name> <command> <argument>

# Show processes running inside the container.
docker container top <container-name>
```

Distroless images normally have no shell, so use logs, inspection, application
debug endpoints, or orchestrator debugging tools instead.

## Logs and statistics

```bash
# Show container logs.
docker container logs <container-name>

# Follow new logs and include timestamps.
docker container logs --follow --timestamps <container-name>

# Show only the most recent log lines.
docker container logs --tail <line-count> <container-name>

# Stream CPU, memory, network, and process statistics.
docker container stats <container-name>
```

## Remove containers

```bash
# Remove a stopped container permanently.
docker container rm <container-name>

# Force-remove a running container only after confirming the target.
docker container rm --force <container-name>
```

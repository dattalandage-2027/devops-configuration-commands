# Docker Inspection, Troubleshooting, and Cleanup

## Container state and exit reason

```bash
# Show running and stopped containers.
docker container ls --all

# Show complete container configuration and state.
docker container inspect <container-name>

# Print only status, exit code, OOM flag, and error.
docker container inspect --format 'status={{.State.Status}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}} error={{.State.Error}}' <container-name>

# Read timestamped startup and failure logs.
docker container logs --timestamps <container-name>

# Show filesystem files changed after the image started.
docker container diff <container-name>
```

## Ports, processes, and connectivity

```bash
# Show published container ports.
docker container port <container-name>

# Show processes running inside the container.
docker container top <container-name>

# Show resource usage.
docker container stats <container-name>

# Inspect attached Docker networks.
docker container inspect --format '{{json .NetworkSettings.Networks}}' <container-name>

# Test name resolution or connectivity from a temporary diagnostic container.
docker run --rm --network <network-name> <diagnostic-image>:<tag> <diagnostic-command>
```

Use only a trusted diagnostic image and remove it after the check.

## Disk usage

```bash
# Show Docker disk usage summary.
docker system df

# Show detailed image, container, volume, and build-cache usage.
docker system df --verbose

# Show image layer history and approximate layer sizes.
docker image history <image-name>:<tag>
```

## Events and daemon information

```bash
# Stream Docker lifecycle events for live diagnosis.
docker system events

# Display Docker client, server, storage driver, and runtime information.
docker info

# Show client and server versions.
docker version
```

## Cleanup commands

Always list and inspect targets before deletion.

```bash
# Remove one stopped container.
docker container rm <container-name>

# Remove one unused image reference.
docker image rm <image-name>:<tag>

# Remove one unused network.
docker network rm <network-name>

# Remove one unused volume permanently.
docker volume rm <volume-name>

# Remove stopped containers after interactive confirmation.
docker container prune

# Remove unused image data after interactive confirmation.
docker image prune

# Remove unused build cache after interactive confirmation.
docker builder prune

# Remove unused networks after interactive confirmation.
docker network prune

# Remove unused volumes after interactive confirmation; data loss is possible.
docker volume prune

# Remove multiple categories of unused Docker data.
docker system prune
```

Avoid adding `--force`, `--all`, or `--volumes` until you understand the exact
scope. Prune commands determine “unused” from Docker references, not from whether
the data remains valuable to a person.

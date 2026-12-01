# Docker Volumes and Bind Mounts

## Named volumes

```bash
# Create a Docker-managed named volume.
docker volume create <volume-name>

# List named volumes.
docker volume ls

# Inspect the volume's driver, labels, mountpoint, and options.
docker volume inspect <volume-name>

# Mount a named volume at a path inside the container.
docker run --mount type=volume,source=<volume-name>,target=<container-path> <image-name>:<tag>

# Equivalent shorter volume syntax.
docker run --volume <volume-name>:<container-path> <image-name>:<tag>

# Mount the named volume as read-only.
docker run --mount type=volume,source=<volume-name>,target=<container-path>,readonly <image-name>:<tag>
```

Use named volumes for persistent application or database data that Docker should
manage. A volume survives normal container removal.

## Bind mounts

```bash
# Mount an existing absolute host directory inside the container.
docker run --mount type=bind,source=<absolute-host-path>,target=<container-path> <image-name>:<tag>

# Mount a single host configuration file as read-only.
docker run --mount type=bind,source=<absolute-host-file>,target=<container-file>,readonly <image-name>:<tag>

# Equivalent shorter bind-mount syntax.
docker run --volume <absolute-host-path>:<container-path> <image-name>:<tag>
```

`--mount` is clearer and fails when a bind source does not exist. The short
`--volume` syntax may create a missing host directory, which can hide mistakes.

## Inspect container mounts

```bash
# Display all container metadata, including Mounts.
docker container inspect <container-name>

# Print only the mount list.
docker container inspect --format '{{json .Mounts}}' <container-name>
```

## Remove volumes carefully

```bash
# Remove one unused named volume permanently.
docker volume rm <volume-name>

# List volumes not referenced by any container.
docker volume ls --filter dangling=true

# Remove all unused local volumes after reviewing what is unused.
docker volume prune
```

Removing a volume can permanently delete application data. Verify the exact
volume and a tested backup before removal. A filesystem copy of a live database
is not automatically a consistent backup.

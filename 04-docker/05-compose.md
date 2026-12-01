# Docker Compose Commands and Syntax

## Ideal generic Compose structure

Replace every placeholder before using this example.

```yaml
services:
  <application-service>:
    build:
      context: <application-directory>
      dockerfile: <dockerfile-name>
    image: <image-name>:<tag>
    ports:
      - "<host-port>:<container-port>"
    environment:
      DATABASE_URL: ${DATABASE_URL}
    depends_on:
      <database-service>:
        condition: service_healthy
    networks:
      - <network-name>
    restart: unless-stopped

  <database-service>:
    image: <database-image>:<tag>
    volumes:
      - <volume-name>:<database-data-path>
    healthcheck:
      test: ["CMD", "<database-health-command>"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - <network-name>

volumes:
  <volume-name>:

networks:
  <network-name>:
    driver: bridge
```

`depends_on` with a health condition improves initial ordering, but the
application should still retry database connections after startup.

## Validate and view configuration

```bash
# Parse, merge, interpolate, and print the final Compose configuration.
docker compose --file <compose-file> config

# List services defined by the Compose project.
docker compose --file <compose-file> config --services

# List images referenced by the resolved configuration.
docker compose --file <compose-file> config --images
```

## Build and start

```bash
# Build all services that contain a build section.
docker compose --file <compose-file> build

# Rebuild one service.
docker compose --file <compose-file> build <service-name>

# Create and start services in the foreground.
docker compose --file <compose-file> up

# Create and start services in the background.
docker compose --file <compose-file> up --detach

# Build changed images before starting.
docker compose --file <compose-file> up --detach --build

# Start only selected services and their required dependencies.
docker compose --file <compose-file> up --detach <service-name>
```

## Inspect and operate

```bash
# Show Compose containers and current state.
docker compose --file <compose-file> ps

# Follow logs from all services.
docker compose --file <compose-file> logs --follow

# Follow logs from one service.
docker compose --file <compose-file> logs --follow <service-name>

# Run a command inside an already running service container.
docker compose --file <compose-file> exec <service-name> <command>

# Run a temporary one-off container and remove it afterward.
docker compose --file <compose-file> run --rm <service-name> <command>

# Restart one service.
docker compose --file <compose-file> restart <service-name>

# Scale a stateless service when its port configuration permits it.
docker compose --file <compose-file> up --detach --scale <service-name>=<count>
```

## Stop and remove

```bash
# Stop services without removing containers.
docker compose --file <compose-file> stop

# Stop and remove project containers and default networks.
docker compose --file <compose-file> down

# Also remove project-created images.
docker compose --file <compose-file> down --rmi local

# Also remove named and anonymous project volumes; this can permanently delete data.
docker compose --file <compose-file> down --volumes
```

Review volumes and backups before using `down --volumes`.

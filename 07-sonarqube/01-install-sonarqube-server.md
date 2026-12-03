# Install SonarQube Server on the Jenkins Ubuntu Machine

This guide runs SonarQube Community Build and PostgreSQL in Docker containers on
the same Ubuntu machine that runs Jenkins. The database and SonarQube data use
persistent Docker volumes.

SonarQube is available on port `9000`. Jenkins remains on port `8080`.

## Step 1: Check the machine

```bash
# Show the number of CPU cores.
nproc

# Show available and used memory.
free -h

# Show available disk space.
df -h

# Confirm that Docker is running.
docker version

# Confirm that Docker Compose v2 is available.
docker compose version
```

For a small SonarQube installation, plan for at least 2 CPU cores, 4 GB RAM, and
30 GB disk space. Jenkins, Docker builds, PostgreSQL, and SonarQube share the
same machine, so more memory is strongly preferred.

Do not continue if the disk is almost full.

## Step 2: Configure the Linux limits required by SonarQube

SonarQube uses Elasticsearch internally. Check the required kernel values:

```bash
# Display the current maximum number of memory-map areas.
sysctl vm.max_map_count

# Display the current system-wide open-file limit.
sysctl fs.file-max
```

Create a persistent SonarQube kernel configuration:

```bash
# Open a dedicated sysctl configuration file.
sudo nano /etc/sysctl.d/99-sonarqube.conf
```

Add these lines:

```text
vm.max_map_count=524288
fs.file-max=131072
```

Save the file, then apply it:

```bash
# Load all sysctl configuration files without rebooting.
sudo sysctl --system

# Confirm that the new values are active.
sysctl vm.max_map_count
sysctl fs.file-max
```

Expected minimum values:

```text
vm.max_map_count = 524288
fs.file-max = 131072
```

## Step 3: Create the SonarQube configuration directory

```bash
# Create a directory owned by the current Ubuntu user.
mkdir -p /home/hipal/sonarqube

# Enter the directory before creating the Compose files.
cd /home/hipal/sonarqube
```

This directory stores configuration only. Application and database data are
stored in Docker volumes.

## Step 4: Create a strong PostgreSQL password

```bash
# Generate a random password. Copy the output and keep it private.
openssl rand -base64 32
```

Create the environment file:

```bash
# Restrict newly created files so only your user can read them.
umask 077

# Create the private Compose environment file.
nano /home/hipal/sonarqube/.env
```

Add the generated password:

```dotenv
SONAR_DB_PASSWORD=<paste-the-generated-password>
```

Do not commit or share this file.

Confirm its permissions:

```bash
# The expected permission is -rw-------.
ls -l /home/hipal/sonarqube/.env
```

If necessary, correct the permission:

```bash
# Allow only the owner to read and write the password file.
chmod 600 /home/hipal/sonarqube/.env
```

## Step 5: Create the Docker Compose configuration

```bash
# Create the Compose file.
nano /home/hipal/sonarqube/docker-compose.yml
```

Add this configuration:

```yaml
services:
  db:
    image: postgres:17
    container_name: sonarqube-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: ${SONAR_DB_PASSWORD:?SONAR_DB_PASSWORD is required}
      POSTGRES_DB: sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d sonar -U sonar"]
      interval: 10s
      timeout: 5s
      retries: 10
    networks:
      - sonarqube-network

  sonarqube:
    image: sonarqube:26.11.0.134175-community
    container_name: sonarqube
    restart: unless-stopped
    read_only: true
    depends_on:
      db:
        condition: service_healthy
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: ${SONAR_DB_PASSWORD:?SONAR_DB_PASSWORD is required}
    ports:
      - "9000:9000"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
      - sonarqube_temp:/opt/sonarqube/temp
    tmpfs:
      - /tmp:size=256M,mode=1777
    ulimits:
      nofile:
        soft: 131072
        hard: 131072
      nproc: 8192
    networks:
      - sonarqube-network

volumes:
  postgresql_data:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  sonarqube_temp:

networks:
  sonarqube-network:
    name: sonarqube-network
    driver: bridge
```

What this configuration does:

| Configuration | Purpose |
|---|---|
| `postgres:17` | Runs the permanent SonarQube database |
| `sonarqube:26.11.0.134175-community` | Runs the pinned Community Build server |
| `restart: unless-stopped` | Restarts both containers after an Ubuntu reboot |
| `read_only: true` | Makes the SonarQube container filesystem read-only |
| Named volumes | Preserve database, analysis, plugins, and logs |
| Port `9000` | Makes the SonarQube UI available from the Ubuntu machine |
| Health check | Starts SonarQube only after PostgreSQL is ready |

## Step 6: Validate the configuration

```bash
# Enter the directory containing docker-compose.yml and .env.
cd /home/hipal/sonarqube

# Render and validate the Compose configuration.
docker compose config
```

Do not continue until this command finishes without an error.

## Step 7: Download and start SonarQube

```bash
# Download the pinned SonarQube and PostgreSQL images.
docker compose pull

# Start PostgreSQL and SonarQube in the background.
docker compose up -d

# Display container health and status.
docker compose ps
```

SonarQube can take several minutes to start the first time.

Follow the startup log:

```bash
# Show SonarQube logs continuously. Press Ctrl+C to stop viewing logs.
docker compose logs -f sonarqube
```

`Ctrl+C` stops log viewing; it does not stop the container.

## Step 8: Confirm that SonarQube is ready

```bash
# Ask SonarQube for its current system status.
curl --fail http://127.0.0.1:9000/api/system/status
```

Wait until the response contains:

```json
{"status":"UP"}
```

Also confirm that port `9000` is listening:

```bash
# Display the process listening on the SonarQube port.
sudo ss -lntp | grep ':9000'
```

## Step 9: Open SonarQube and change the default password

Find the Ubuntu machine's LAN IP:

```bash
# Display IP addresses assigned to the Ubuntu machine.
hostname -I
```

Open this URL in a browser:

```text
http://<ubuntu-lan-ip>:9000
```

First login:

```text
Username: admin
Password: admin
```

SonarQube requires you to change the administrator password immediately. Use a
strong password and store it securely.

Do not expose port `9000` directly to the public internet. This same-machine
learning setup should be reachable only from your trusted local network.

## Step 10: Useful management commands

Run these commands from `/home/hipal/sonarqube`:

```bash
# Show the current container status.
docker compose ps

# Show recent SonarQube logs.
docker compose logs --tail=200 sonarqube

# Show recent PostgreSQL logs.
docker compose logs --tail=200 db

# Restart only SonarQube.
docker compose restart sonarqube

# Stop the containers without deleting their data volumes.
docker compose stop

# Start previously stopped containers.
docker compose start

# Recreate containers after a configuration change.
docker compose up -d
```

Do not use `docker compose down --volumes` unless you intentionally want to
delete the SonarQube database and all analysis history.

## Troubleshooting

### SonarQube repeatedly restarts

```bash
# Check container state and exit codes.
docker compose ps -a

# Read the first clear startup error.
docker compose logs --tail=300 sonarqube
```

Check the kernel values again:

```bash
sysctl vm.max_map_count
sysctl fs.file-max
```

### Port 9000 is already used

```bash
# Identify the process or container using port 9000.
sudo ss -lntp | grep ':9000'
docker ps --filter publish=9000
```

Stop or reconfigure the conflicting service. Do not randomly kill system
processes.

### SonarQube cannot connect to PostgreSQL

```bash
# Confirm that PostgreSQL is healthy.
docker compose ps db

# Read the database log.
docker compose logs --tail=200 db

# Confirm that both containers are on the expected network.
docker network inspect sonarqube-network
```

The password in `.env` must match the password used when the PostgreSQL volume
was first created. Changing `.env` later does not automatically change the
existing database user's password.

### Browser cannot open SonarQube

```bash
# Test the server locally first.
curl --fail http://127.0.0.1:9000/api/system/status

# Check whether port 9000 is listening.
sudo ss -lntp | grep ':9000'
```

If local access works, check the Ubuntu firewall and use the correct LAN IP.

## Official references

- [SonarQube Community Build host requirements](https://docs.sonarsource.com/sonarqube-community-build/server-installation/server-host-requirements)
- [Linux pre-installation requirements](https://docs.sonarsource.com/sonarqube-community-build/server-installation/pre-installation/linux)
- [Start SonarQube using Docker](https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/set-up-and-start-container)
- [Official SonarQube Docker image](https://hub.docker.com/_/sonarqube)

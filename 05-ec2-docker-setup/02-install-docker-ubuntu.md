# Install Docker Engine on Ubuntu

This guide follows Docker's official Ubuntu installation method. It configures
Docker's `apt` repository and installs the latest stable Docker Engine packages.

Run the commands after connecting to the Ubuntu machine through SSH.

## Step 1: Check the Ubuntu version and architecture

```bash
# Display the Ubuntu version and release codename.
cat /etc/os-release

# Display the machine architecture, such as amd64 or arm64.
dpkg --print-architecture
```

Docker Engine requires a supported 64-bit Ubuntu release. These commands only
display information; they do not change the machine.

## Step 2: Remove conflicting Docker packages

```bash
# Find and remove Ubuntu-provided Docker packages that can conflict with
# Docker CE, containerd.io, and the official Docker plugins.
sudo apt remove $(dpkg --get-selections \
  docker.io docker-compose docker-compose-v2 docker-doc docker-buildx \
  podman-docker containerd runc | cut -f1)
```

What this step does:

- removes older or unofficial Docker packages if they are installed;
- prevents conflicts with Docker's official `containerd.io` package;
- does not automatically delete images, containers, networks, or volumes stored
  under `/var/lib/docker`.

It is normal for `apt` to report that none of these packages are installed on a
new machine.

## Step 3: Install repository requirements

```bash
# Download the latest Ubuntu package information.
sudo apt update

# Install certificates for HTTPS and curl for downloading Docker's signing key.
sudo apt install -y ca-certificates curl
```

`ca-certificates` allows Ubuntu to verify HTTPS connections. `curl` downloads
Docker's official signing key in the next step.

## Step 4: Add Docker's official GPG key

```bash
# Create the standard directory used for apt repository keys.
sudo install -m 0755 -d /etc/apt/keyrings

# Download Docker's official Ubuntu repository signing key.
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

# Allow apt to read the signing key.
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

The GPG key allows `apt` to verify that Docker packages were signed by Docker and
were not replaced by an untrusted package.

## Step 5: Add Docker's official `apt` repository

```bash
# Create the Docker repository configuration.
# Ubuntu codename and CPU architecture are detected automatically.
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Download package information from the newly added Docker repository.
sudo apt update
```

What the repository fields mean:

| Field | Purpose |
|---|---|
| `URIs` | Location of Docker's Ubuntu package repository |
| `Suites` | Selects the repository matching the Ubuntu release codename |
| `Components` | Uses Docker's stable release channel |
| `Architectures` | Selects packages for the current CPU architecture |
| `Signed-By` | Tells `apt` which key must validate the packages |

## Step 6: Install Docker Engine

```bash
# Install Docker Engine, the Docker CLI, the container runtime,
# Buildx, and the Docker Compose plugin.
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

Installed packages:

| Package | What it provides |
|---|---|
| `docker-ce` | Docker Engine daemon |
| `docker-ce-cli` | The `docker` command |
| `containerd.io` | Container runtime used by Docker Engine |
| `docker-buildx-plugin` | The `docker buildx` image builder |
| `docker-compose-plugin` | The `docker compose` command |

## Step 7: Check the Docker service

```bash
# Show whether Docker is running.
sudo systemctl status docker --no-pager
```

Docker normally starts automatically after installation. If it is not running:

```bash
# Start Docker now and configure it to start after every reboot.
sudo systemctl enable --now docker
```

## Step 8: Verify the installation

```bash
# Display the Docker Engine and client versions.
sudo docker version

# Display the installed Docker Compose version.
sudo docker compose version

# Download and run Docker's test container.
sudo docker run --rm hello-world
```

`hello-world` downloads a small image, starts a container, prints a success
message, and exits. A successful message confirms that the Docker CLI can
communicate with the Docker Engine.

## Step 9: Optional—run Docker without `sudo`

```bash
# Add the current user to the docker group.
sudo usermod -aG docker "$USER"
```

Exit the SSH session and reconnect so the new group is applied:

```bash
exit
```

After reconnecting, verify access:

```bash
docker run --rm hello-world
```

> Membership in the `docker` group grants root-level privileges on the machine.
> Add only trusted administrators.

## Complete installation commands

Run each command one at a time:

```bash
sudo apt remove $(dpkg --get-selections \
  docker.io docker-compose docker-compose-v2 docker-doc docker-buildx \
  podman-docker containerd runc | cut -f1)

sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
```

## Troubleshooting

### Docker service is not running

```bash
# Start Docker and enable automatic startup.
sudo systemctl enable --now docker

# Display recent Docker service errors.
sudo journalctl -u docker --since "30 minutes ago" --no-pager
```

### `Unable to locate package docker-ce`

Check the Docker repository file:

```bash
cat /etc/apt/sources.list.d/docker.sources
```

Check that the signing key exists:

```bash
ls -l /etc/apt/keyrings/docker.asc
```

Reload package information:

```bash
sudo apt update
apt-cache policy docker-ce
```

If `apt update` shows a repository or GPG error, correct that error before trying
to install Docker again.

### Permission denied when running `docker`

Use `sudo`:

```bash
sudo docker run --rm hello-world
```

Or add the trusted user to the Docker group, exit SSH, and reconnect:

```bash
sudo usermod -aG docker "$USER"
exit
```

### Image download fails

```bash
# Check HTTPS and DNS connectivity to Docker's registry.
curl -I https://registry-1.docker.io

# Check available disk space.
df -h

# Retry the image download.
sudo docker pull hello-world
```

### Firewall warning

Docker-published container ports can bypass rules managed by `ufw` or
`firewalld`. Review Docker's firewall documentation before exposing ports on a
production EC2 instance. Also restrict inbound ports in the EC2 security group.

## Official references

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

# Install Jenkins LTS on Ubuntu

This guide installs the Jenkins Long-Term Support release from Jenkins' official
Ubuntu repository. LTS is the recommended starting point because it prioritizes
stability over weekly feature releases.

Run these commands on the Ubuntu machine. This guide documents the commands; it
does not install Jenkins automatically.

## Step 1: Check the machine

```bash
# Show the Ubuntu version.
cat /etc/os-release

# Show available memory.
free -h

# Show available disk space.
df -h
```

Jenkins officially lists 256 MB RAM and 1 GB disk as minimum requirements. For a
small team, Jenkins recommends at least 4 GB RAM and 50 GB disk. A learning server
can start smaller, but builds need additional memory and storage.

## Step 2: Update Ubuntu and install `wget`

```bash
# Download the latest Ubuntu package information.
sudo apt update

# Install wget for downloading the Jenkins repository signing key.
sudo apt install -y wget
```

This step does not install Jenkins. It prepares the command used to add Jenkins'
official repository.

## Step 3: Install Java 21

```bash
# Install the font library and Java 21 runtime required by Jenkins.
sudo apt install -y fontconfig openjdk-21-jre

# Verify the Java installation.
java -version
```

Jenkins runs as a Java application. Install Java before Jenkins so the Jenkins
service can find a valid Java runtime during its first startup.

Expected output contains a Java 21 version:

```text
openjdk version "21..."
```

## Step 4: Add the Jenkins LTS signing key

```bash
# Create the standard apt keyring directory if it does not exist.
sudo install -m 0755 -d /etc/apt/keyrings

# Download the current Jenkins LTS repository signing key.
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

The signing key allows Ubuntu to verify that Jenkins packages came from the
official Jenkins repository and were not replaced by an untrusted package.

## Step 5: Add the Jenkins LTS repository

```bash
# Add the official Jenkins LTS repository to Ubuntu's apt sources.
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Download package information from the Jenkins repository.
sudo apt update
```

The `debian-stable` repository contains Jenkins LTS releases. Do not change it to
the weekly `debian` repository when the goal is a stable learning or production
installation.

## Step 6: Install Jenkins

```bash
# Install the latest Jenkins LTS package from the configured repository.
sudo apt install -y jenkins
```

The package installation:

- creates the `jenkins` Linux user;
- installs Jenkins as a systemd service;
- creates Jenkins home at `/var/lib/jenkins`;
- configures logs through `systemd-journald`;
- configures Jenkins to listen on port `8080`.

## Step 7: Start and enable Jenkins

```bash
# Start Jenkins now and automatically after every reboot.
sudo systemctl enable --now jenkins

# Check whether Jenkins started successfully.
sudo systemctl status jenkins --no-pager
```

The service status should show `active (running)`.

## Step 8: Confirm that Jenkins is listening on port 8080

```bash
# Display the process listening on TCP port 8080.
sudo ss -lntp | grep ':8080'
```

The default Jenkins URL is:

```text
http://<server-public-ip>:8080
```

## Step 9: Allow port 8080 only from your IP

For an AWS EC2 instance, add an inbound security-group rule:

```text
Type: Custom TCP
Port: 8080
Source: <your-public-ip>/32
```

Do not use `0.0.0.0/0` for a learning Jenkins server unless public access is
intended and properly secured.

If Ubuntu UFW is enabled:

```bash
# Check whether UFW is active.
sudo ufw status

# Allow Jenkins only from your public IP.
sudo ufw allow from <your-public-ip> to any port 8080 proto tcp
```

For production, place Jenkins behind HTTPS and an authenticated reverse proxy or
private network instead of exposing port 8080 directly to the internet.

## Step 10: Get the initial administrator password

```bash
# Print the one-time password used to unlock a new Jenkins installation.
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password, open `http://<server-public-ip>:8080`, and paste it into the
**Unlock Jenkins** page.

Then complete the setup wizard:

1. Select **Install suggested plugins**.
2. Wait for plugin installation to finish.
3. Create the first administrator user.
4. Confirm the Jenkins URL.
5. Open the Jenkins dashboard.

Do not share or commit the initial administrator password.

## Complete installation commands

Run each command one at a time:

```bash
sudo apt update
sudo apt install -y wget
sudo apt install -y fontconfig openjdk-21-jre
java -version

sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
sudo ss -lntp | grep ':8080'
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

## Troubleshooting

### Jenkins service fails to start

```bash
# Show the current service failure.
sudo systemctl status jenkins --no-pager -l

# Show Jenkins logs from the current boot.
sudo journalctl -u jenkins.service -b --no-pager
```

Read the first clear error in the log before changing the configuration.

### `jenkins: failed to find a valid Java installation`

```bash
# Install the required Java runtime.
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre

# Confirm Java is available.
java -version

# Restart Jenkins after Java is installed.
sudo systemctl restart jenkins
```

### `Unable to locate package jenkins`

Check the repository and signing key:

```bash
cat /etc/apt/sources.list.d/jenkins.list
ls -l /etc/apt/keyrings/jenkins-keyring.asc
```

Reload package information:

```bash
sudo apt update
apt-cache policy jenkins
```

Fix any signing-key, repository, DNS, or HTTPS error reported by `apt update`.

### Jenkins is running but the browser cannot connect

```bash
# Confirm Jenkins is listening locally.
sudo ss -lntp | grep ':8080'

# Test Jenkins from the Ubuntu machine.
curl -I http://127.0.0.1:8080
```

If the local request works, check the EC2 security group, subnet routing, public
IP address, network ACL, and UFW rule.

### Port 8080 is already in use

Find the process using the port:

```bash
sudo ss -lntp | grep ':8080'
```

Create a systemd override:

```bash
sudo systemctl edit jenkins
```

Add:

```ini
[Service]
Environment="JENKINS_PORT=8081"
```

Apply the configuration:

```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
sudo systemctl status jenkins --no-pager
```

Then allow and open the selected port instead of 8080.

### Initial administrator password file is missing

```bash
# Confirm Jenkins has completed its first startup.
sudo systemctl status jenkins --no-pager

# Read startup errors.
sudo journalctl -u jenkins.service -b --no-pager

# Check the secrets directory.
sudo ls -la /var/lib/jenkins/secrets
```

The password file is created during the first successful Jenkins initialization.

## Important Jenkins locations

| Location | Purpose |
|---|---|
| `/var/lib/jenkins` | Jenkins home, jobs, plugins, configuration, and build history |
| `/var/lib/jenkins/secrets/initialAdminPassword` | Initial unlock password |
| `/lib/systemd/system/jenkins.service` | Package-provided systemd service definition |
| `/etc/apt/sources.list.d/jenkins.list` | Jenkins LTS repository configuration |
| `/etc/apt/keyrings/jenkins-keyring.asc` | Jenkins repository signing key |

Do not edit the package-provided service file directly. Use
`sudo systemctl edit jenkins` for service overrides.

## Official references

- [Jenkins installation on Linux](https://www.jenkins.io/doc/book/installing/linux/)
- [Jenkins post-installation setup wizard](https://www.jenkins.io/doc/book/installing/linux/#post-installation-setup-wizard)

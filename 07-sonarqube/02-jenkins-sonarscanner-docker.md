# Configure Jenkins to Run SonarScanner in Docker

Complete the SonarQube Server installation first. The server must report
`{"status":"UP"}` before Jenkins runs a scanner.

This guide does not install SonarScanner on Ubuntu. Jenkins starts the pinned
scanner container during CI and removes it when the scan finishes.

## How the connection works

```text
Jenkins pipeline
      |
      v
SonarScanner container
      |
      | sends code analysis and coverage
      v
http://<ubuntu-lan-ip>:9000
      |
      v
SonarQube computes the Quality Gate
      |
      | webhook result
      v
http://<ubuntu-lan-ip>:8080/sonarqube-webhook/
      |
      v
Jenkins continues or fails the pipeline
```

Do not use `localhost:9000` as the scanner's server URL. Inside a scanner
container, `localhost` means that scanner container, not the Ubuntu host.

## Step 1: Confirm the network addresses

```bash
# Display the Ubuntu machine's LAN addresses.
hostname -I

# Confirm Jenkins is available on the host.
curl -I http://127.0.0.1:8080/login

# Confirm SonarQube is ready on the host.
curl --fail http://127.0.0.1:9000/api/system/status
```

Select the LAN IP that your browser and Docker containers can reach. The
examples below use:

```text
http://<ubuntu-lan-ip>:9000
http://<ubuntu-lan-ip>:8080
```

## Step 2: Create projects in SonarQube

Open:

```text
http://<ubuntu-lan-ip>:9000
```

Create two local projects:

| Project name | Project key |
|---|---|
| Food Frontend | `food-frontend` |
| Food Backend | `food-backend` |

Project keys are stable identifiers used by SonarScanner. Do not change them on
every build.

## Step 3: Create a SonarQube token for Jenkins

In SonarQube, open:

```text
User menu -> My Account -> Security -> Generate Tokens
```

Create a token named:

```text
jenkins-ci
```

Copy the token immediately. SonarQube does not display it again.

For this learning setup, one Jenkins token can analyse both projects. A larger
environment should use a dedicated service account and more restricted tokens.

## Step 4: Install the Jenkins SonarQube plugin

In Jenkins, open:

```text
Dashboard -> Manage Jenkins -> Plugins -> Available plugins
```

Install:

```text
SonarQube Scanner for Jenkins
```

Restart Jenkins if the plugin page requests it.

The plugin provides the Pipeline steps:

```text
withSonarQubeEnv
waitForQualityGate
```

SonarScanner itself will still run through Docker, not through a host
installation.

## Step 5: Store the SonarQube token in Jenkins

Open:

```text
Manage Jenkins
-> Credentials
-> System
-> Global credentials
-> Add Credentials
```

Configure:

| Field | Value |
|---|---|
| Kind | Secret text |
| Secret | Paste the SonarQube token |
| ID | `sonarqube-jenkins-token` |
| Description | SonarQube token for Jenkins CI |

Never place the token in a Jenkinsfile, `sonar-project.properties`, GitHub, or
console command.

## Step 6: Register the SonarQube Server in Jenkins

Open:

```text
Manage Jenkins -> System -> SonarQube servers
```

Select **Add SonarQube** and configure:

| Field | Value |
|---|---|
| Name | `local-sonarqube` |
| Server URL | `http://<ubuntu-lan-ip>:9000` |
| Server authentication token | `sonarqube-jenkins-token` |

Select **Save**.

Use the LAN IP, not `localhost`, because the scanner runs inside Docker.

## Step 7: Create and configure a webhook secret

Generate a secret on Ubuntu:

```bash
# Generate a webhook secret longer than 16 characters.
openssl rand -hex 24
```

Add the value to Jenkins as another **Secret text** credential:

| Field | Value |
|---|---|
| Kind | Secret text |
| Secret | Paste the generated value |
| ID | `sonarqube-webhook-secret` |
| Description | Verifies SonarQube Quality Gate callbacks |

Open:

```text
Manage Jenkins -> System -> SonarQube servers -> local-sonarqube -> Advanced
```

Select `sonarqube-webhook-secret` as the webhook secret and save.

## Step 8: Add the webhook in SonarQube

In SonarQube, open:

```text
Administration -> Configuration -> Webhooks -> Create
```

Configure:

| Field | Value |
|---|---|
| Name | `jenkins-quality-gate` |
| URL | `http://<ubuntu-lan-ip>:8080/sonarqube-webhook/` |
| Secret | Use the same generated webhook secret |

The trailing slash in `/sonarqube-webhook/` is required.

This webhook is different from the GitHub webhook:

```text
GitHub webhook:    /github-webhook/
SonarQube webhook: /sonarqube-webhook/
```

## Step 9: Download the scanner image as the Jenkins user

```bash
# Pull the pinned scanner image using the same account that runs pipelines.
sudo -u jenkins -H docker pull \
  sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0

# Confirm that the image exists locally.
sudo -u jenkins -H docker image ls sonarsource/sonar-scanner-cli
```

The scanner image is created by SonarSource. A pinned version prevents an
unexpected scanner update from changing the pipeline.

## Step 10: Prepare each repository for analysis

Each repository will need a `sonar-project.properties` file.

Frontend example:

```properties
sonar.projectKey=food-frontend
sonar.projectName=Food Frontend
sonar.sources=src
sonar.tests=src
sonar.test.inclusions=src/**/*.test.ts,src/**/*.test.tsx
sonar.exclusions=coverage/**,dist/**,node_modules/**
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.sourceEncoding=UTF-8
```

Backend example:

```properties
sonar.projectKey=food-backend
sonar.projectName=Food Backend
sonar.sources=src
sonar.tests=src
sonar.test.inclusions=src/**/*.test.ts
sonar.exclusions=coverage/**,dist/**,node_modules/**
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.sourceEncoding=UTF-8
```

SonarQube does not run the unit tests or create coverage. The existing CI command
must run first:

```bash
# Run the application's tests and create coverage/lcov.info.
bun run test:ci
```

## Step 11: Planned Jenkins pipeline stages

After the configuration above is verified, add these stages to each Jenkinsfile:

```text
Checkout
-> Trivy source scan
-> Install dependencies
-> Unit tests and coverage
-> Type check
-> SonarQube analysis using the scanner container
-> SonarQube Quality Gate
-> Docker build
-> Trivy image scan
-> Docker retention
```

The scanner stage will use:

```text
sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0
```

The Quality Gate stage will use:

```groovy
waitForQualityGate abortPipeline: true
```

Do not add these stages until:

1. SonarQube reports `UP`.
2. Both projects exist.
3. Jenkins contains the token.
4. Jenkins contains the SonarQube Server configuration.
5. The SonarQube webhook is configured.

## Troubleshooting

### Scanner cannot connect to SonarQube

If the error mentions `localhost:9000`, the scanner is trying to connect to
itself.

Use this Jenkins server URL instead:

```text
http://<ubuntu-lan-ip>:9000
```

Test the URL from a temporary container:

```bash
# Verify that a Docker container can reach SonarQube through the host LAN IP.
docker run --rm curlimages/curl:8.17.0 \
  --fail http://<ubuntu-lan-ip>:9000/api/system/status
```

### Quality Gate stage waits forever

Check the SonarQube webhook:

```text
Administration -> Configuration -> Webhooks
```

Open the latest delivery and confirm that Jenkins returned a successful HTTP
response. Verify that the URL ends with `/sonarqube-webhook/` and uses the same
secret configured in Jenkins.

### Scanner cannot write `.scannerwork`

The scanner must be able to write temporary analysis files in the Jenkins
workspace. The final Jenkins stage should run the container with the Jenkins
user ID or clean `.scannerwork` using the same workspace cleanup method already
used for Docker-owned build files.

### Coverage is missing in SonarQube

```bash
# Confirm that tests generated the LCOV report before the scanner starts.
ls -l coverage/lcov.info
```

Confirm this property exists:

```properties
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

## Official references

- [SonarScanner CLI and Docker usage](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/scanners/sonarscanner)
- [Jenkins integration setup](https://docs.sonarsource.com/sonarqube-server/2026.1/analyzing-source-code/ci-integration/jenkins-integration/global-setup)
- [Jenkins Quality Gate pause](https://docs.sonarsource.com/sonarqube-server/2026.1/analyzing-source-code/ci-integration/jenkins-integration/pipeline-pause)
- [JavaScript and TypeScript coverage](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/test-coverage/javascript-typescript-test-coverage)

# Basic Jenkins CI Pipeline for the Food Applications

Two separate Jenkins Pipeline jobs build the two repositories:

| Jenkins job | GitHub repository | Branch | Jenkinsfile |
|---|---|---|---|
| `food-frontend-dev-ci` | `https://github.com/dattalandage-2027/food-frontend.git` | `dev` | `Jenkinsfile` |
| `food-backend-dev-ci` | `https://github.com/dattalandage-2027/food-backend.git` | `dev` | `Jenkinsfile` |

The Jenkinsfiles are stored at:

- `/home/hipal/cloudarchitect/food-frontend/Jenkinsfile`
- `/home/hipal/cloudarchitect/food-backend/Jenkinsfile`

## Pipeline flow

```text
GitHub push to dev
        |
        v
Checkout
        |
        v
Install dependencies -> Unit tests -> Lint -> TypeScript checks -> App build
        |
        v
Dependency scan -> Secret scan -> Docker build -> Container image scan
```

The pipeline builds a local Docker image tagged with the Git commit ID. It does
not push an image to a registry and does not deploy the application.

## What each stage does

| Stage | Purpose |
|---|---|
| Checkout | Checks out the exact `dev` commit and creates the image tag |
| Install Dependencies | Runs `bun install --frozen-lockfile` in a Bun container |
| Unit Tests | Runs the repository's coverage test command |
| Lint | Runs `bun run lint` when a lint script exists |
| Code Quality | Runs the existing TypeScript type-check command |
| Build Application | Builds the frontend or backend application |
| Dependency Scan | Uses Trivy to find high and critical dependency vulnerabilities |
| Secret Scan | Uses Trivy to detect secrets in the workspace |
| Docker Build | Builds `Dockerfile.multistage` locally |
| Container Image Scan | Uses Trivy to scan the final local image |

Neither repository currently defines a `lint` script. The Lint stage prints a
clear skip message until ESLint or another linter is added. Type checking still
runs as a separate code-quality gate.

## Step 1: Install the required Jenkins plugins

Open:

```text
Manage Jenkins -> Plugins -> Available plugins
```

Install these plugins if they are not already installed:

- Pipeline
- Git
- GitHub
- Credentials Binding
- Docker Pipeline

`Docker Pipeline` provides the declarative `agent { docker { ... } }` syntax used
by the Bun stages.

Restart Jenkins if the plugin page requests it.

## Step 2: Allow Jenkins to run Docker

Run on the Jenkins Ubuntu machine:

```bash
# Add the Jenkins service account to the Docker group.
sudo usermod -aG docker jenkins

# Restart Jenkins so its process receives the new group membership.
sudo systemctl restart jenkins

# Verify that the Jenkins user can communicate with Docker.
sudo -u jenkins -H docker version
```

The dependency, test, lint, type-check, and application-build stages use the
`oven/bun:1.4.4` image as a Jenkins Docker agent. Trivy runs through its official
container image. Bun and Trivy do not need to be installed directly on Ubuntu.

The pipeline uses the Jenkins node label `docker-ci`. Configure the built-in node:

```text
Manage Jenkins -> Nodes -> Built-In Node -> Configure
```

Set:

```text
Labels: docker-ci
Number of executors: 1
```

The Docker-agent stages use `reuseNode true`, so they share the checked-out
workspace on the same Ubuntu machine. Generated dependency, coverage, and build
directories are removed after Jenkins archives the reports.

> The Docker group grants root-level access to the machine. Use a dedicated
> Jenkins build node and allow only trusted pipelines.

Optionally download the required images before the first build:

```bash
sudo -u jenkins -H docker pull oven/bun:1.4.4
sudo -u jenkins -H docker pull aquasec/trivy:0.76.2
```

## Step 3: Add the frontend `.env` to Jenkins

Do not add the real `.env` file to GitHub.

Create a local file containing the frontend build environment:

```dotenv
VITE_API_URL=https://<backend-domain>
```

In Jenkins, open:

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
| Kind | Secret file |
| File | Upload the frontend `.env` file |
| ID | `food-frontend-env` |
| Description | Frontend dev build environment |

The frontend Jenkinsfile uses this file only while building. Jenkins deletes its
temporary credential file after the step. BuildKit mounts it as a build secret;
the `.env` file is not copied into the Docker image.

`VITE_API_URL` is included in the compiled frontend JavaScript because Vite
variables are build-time browser configuration. Never place passwords, database
credentials, or private API keys in a `VITE_` variable.

The backend pipeline currently uses an in-memory database for tests and does not
need a production `.env` file to build its image.

## Step 4: Create the frontend Pipeline job

From the page shown in the screenshot:

1. Open **New Item**.
2. Enter `food-frontend-dev-ci`.
3. Select **Pipeline**.
4. Select **OK**.
5. Under **Pipeline**, set **Definition** to **Pipeline script from SCM**.
6. Set **SCM** to **Git**.
7. Set **Repository URL** to:

   ```text
   https://github.com/dattalandage-2027/food-frontend.git
   ```

8. Leave credentials empty if the repository is public. Select a Jenkins GitHub
   credential if it is private.
9. Set **Branch Specifier** to:

   ```text
   */dev
   ```

10. Set **Script Path** to:

    ```text
    Jenkinsfile
    ```

11. Select **Save**.
12. Select **Build Now** once so Jenkins loads the Jenkinsfile and registers the
    `githubPush()` trigger.

## Step 5: Create the backend Pipeline job

Repeat the same process with these values:

| Field | Value |
|---|---|
| Item name | `food-backend-dev-ci` |
| Item type | Pipeline |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/dattalandage-2027/food-backend.git` |
| Branch Specifier | `*/dev` |
| Script Path | `Jenkinsfile` |

Select **Build Now** once after saving.

## Step 6: Add a GitHub webhook to each repository

Jenkins must have a URL that GitHub can reach. Use HTTPS for a real environment.

In each GitHub repository, open:

```text
Settings -> Webhooks -> Add webhook
```

Configure:

| Field | Value |
|---|---|
| Payload URL | `https://<jenkins-domain>/github-webhook/` |
| Content type | `application/json` |
| Events | Just the push event |
| Active | Enabled |

The trailing slash in `/github-webhook/` is required.

Create the webhook in both:

- `dattalandage-2027/food-frontend`
- `dattalandage-2027/food-backend`

The webhook notifies Jenkins about pushes. Because each Jenkins job is configured
with `*/dev`, only changes detected on the `dev` branch run that job.

## Step 7: Test the trigger

Push a small commit to the frontend `dev` branch:

```bash
git switch dev
git add <changed-file>
git commit -m "Test frontend Jenkins webhook"
git push origin dev
```

Jenkins should start `food-frontend-dev-ci` automatically.

Repeat with the backend repository. In GitHub, the webhook delivery should return
a successful response. In Jenkins, the build cause should say it was started by a
GitHub push.

## Expected local image names

The final image tag uses the first 12 characters of the Git commit ID:

```text
food-frontend:<commit-id>
food-backend:<commit-id>
```

List the images on the Jenkins node:

```bash
sudo -u jenkins -H docker image ls food-frontend
sudo -u jenkins -H docker image ls food-backend
```

## Troubleshooting

### Jenkins cannot use Docker

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins -H docker version
```

### Frontend fails with missing credential

Confirm that Jenkins contains a **Secret file** credential with the exact ID:

```text
food-frontend-env
```

Confirm the uploaded file contains:

```dotenv
VITE_API_URL=<frontend-backend-url>
```

### Webhook does not trigger the job

Check:

1. Jenkins is reachable from GitHub.
2. The webhook URL ends with `/github-webhook/`.
3. The GitHub plugin is installed.
4. The job has completed one manual build.
5. The job SCM URL exactly matches the GitHub repository.
6. The job branch is `*/dev`.
7. GitHub **Recent Deliveries** shows the response from Jenkins.

### Dependency or image scan fails

The pipeline intentionally fails when Trivy finds an unfixed high or critical
vulnerability. Read the Trivy table in the console log, update the affected
dependency or base image, rebuild, and scan again.

### Lint stage is skipped

This is expected until the repository defines a `lint` script in `package.json`.
Add and configure a linter before changing this stage into a required quality gate.

## Official references

- [Jenkins: Pipeline from source control](https://www.jenkins.io/doc/book/pipeline/getting-started/)
- [Jenkins GitHub plugin and webhook](https://plugins.jenkins.io/github/)
- [Trivy installation and container usage](https://trivy.dev/docs/latest/getting-started/installation/)

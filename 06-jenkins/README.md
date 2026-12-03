# Jenkins Learning and Command Reference

Learn Jenkins step by step. Start with installation and initial setup before
creating jobs or pipelines.

1. [Install Jenkins LTS on Ubuntu](01-install-jenkins-ubuntu.md)
2. [Create the basic frontend and backend CI pipelines](02-basic-ci-pipeline.md)

## What is Jenkins?

Jenkins is an automation server commonly used for continuous integration and
continuous delivery.

```text
Developer pushes code
        |
        v
Git repository -> Jenkins pipeline -> build -> test -> image -> deployment
```

Jenkins does not replace Git, Docker, testing tools, or deployment tools. It
coordinates those tools by running commands in the correct order.

## How Jenkins runs on Ubuntu

```text
Browser
   |
   | HTTP port 8080
   v
Jenkins controller (Java process managed by systemd)
   |
   |-- jobs and pipelines
   |-- plugins
   |-- credentials
   |-- build history
   `-- agents that perform build work
```

The Ubuntu package installation:

- installs the Jenkins application;
- creates a Linux user named `jenkins`;
- creates a `jenkins.service` systemd service;
- stores Jenkins data under `/var/lib/jenkins`;
- sends service logs to `systemd-journald`;
- listens on TCP port `8080` by default.

## Recommended learning order

```text
1. Install Jenkins
2. Unlock Jenkins and create the administrator
3. Understand dashboard, jobs, builds, and workspaces
4. Connect a Git repository
5. Create a basic freestyle job
6. Learn Jenkinsfile and Pipeline syntax
7. Build and test an application
8. Build a Docker image
9. Add credentials safely
10. Add agents, webhooks, security, backup, and deployment
```

This folder currently starts with installation. Add pipeline implementation only
after Jenkins starts correctly and the initial setup is complete.

## Practical learning setup on AWS

| Setting | Recommended starting choice |
|---|---|
| Operating system | Ubuntu 24.04 LTS, 64-bit |
| Instance size | At least 4 GB RAM for a comfortable small setup |
| Storage | 30–50 GB gp3, depending on build artifacts |
| SSH port 22 | Allow only from your public IP |
| Jenkins port 8080 | Allow only from your public IP while learning |
| Jenkins release | Long-Term Support (LTS) |
| Java | OpenJDK 21 runtime |

For a real production system, keep Jenkins private where possible, use HTTPS,
back up `JENKINS_HOME`, restrict administrator access, and run builds on agents
instead of overloading the controller.

# SonarQube Server and Jenkins Scanner

This section uses one Ubuntu machine for learning:

```text
Ubuntu machine
├── Jenkins service
├── SonarQube Server container
├── PostgreSQL container
└── Temporary SonarScanner container started by Jenkins
```

Follow the guides in this order:

1. [Install SonarQube Server with PostgreSQL](01-install-sonarqube-server.md)
2. [Configure Jenkins and the SonarScanner container](02-jenkins-sonarscanner-docker.md)

SonarQube Server and PostgreSQL remain running. SonarScanner is not installed on
Ubuntu; Jenkins creates its container only when a CI pipeline needs to analyse a
project.

The pinned images used by these guides are:

```text
sonarqube:26.11.0.134175-community
postgres:17
sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0
```

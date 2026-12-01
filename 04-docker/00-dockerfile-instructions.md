# Dockerfile Instruction Syntax

This file explains active Dockerfile instructions. Replace placeholders inside
`<...>`. Not every Dockerfile needs every instruction.

## Parser directive

```dockerfile
# Select the Dockerfile frontend syntax before the first instruction.
# syntax=docker/dockerfile:1
```

## `FROM`

```dockerfile
# Select a base image and optionally name this stage.
FROM <base-image>:<tag> AS <stage-name>

# Copy a build artifact later with COPY --from=<stage-name>.
```

Every stage begins with `FROM`. A globally declared `ARG` may appear before it.

## `ARG`

```dockerfile
# Declare a build-time variable with an optional default.
ARG <argument-name>=<default-value>

# Use it only during the image build.
RUN <command> "$<argument-name>"
```

Do not use `ARG` for credentials.

## `ENV`

```dockerfile
# Set a value that persists in image metadata and runtime environment.
ENV <variable-name>=<value>
```

Prefer runtime configuration for environment-specific values. Do not store
secrets in `ENV`.

## `WORKDIR`

```dockerfile
# Create/select the directory used by following instructions.
WORKDIR <absolute-container-path>
```

Prefer `WORKDIR` instead of repeating `cd` inside multiple commands.

## `COPY`

```dockerfile
# Copy files from the build context into the image.
COPY <source-path> <destination-path>

# Copy an artifact from a named build stage.
COPY --from=<stage-name> <artifact-path> <runtime-path>
```

Sources must be available from the selected build context or stage.

## `ADD`

```dockerfile
# Copy with additional ADD behavior, such as local tar extraction.
ADD <source-path> <destination-path>
```

Prefer `COPY` for ordinary files because its behavior is simpler.

## `RUN`

```dockerfile
# Execute a command while building and create a filesystem layer.
RUN <build-command> <argument>

# Exec form avoids the default shell.
RUN ["<executable>", "<argument>"]
```

Use `RUN` for package installation, compilation, or other build-time work.

## `LABEL`

```dockerfile
# Add searchable image metadata.
LABEL <label-key>="<label-value>"
```

Use `LABEL` instead of the deprecated `MAINTAINER` instruction.

## `USER`

```dockerfile
# Select the user/group for following instructions and container runtime.
USER <user-name-or-uid>:<group-name-or-gid>
```

The selected user must be able to read the application and write only to required
paths.

## `EXPOSE`

```dockerfile
# Document the port and optional protocol used by the application.
EXPOSE <container-port>/tcp
```

This does not publish the port. Publish at runtime with `docker run --publish` or
through Compose/orchestrator configuration.

## `VOLUME`

```dockerfile
# Declare a path intended for externally managed persistent data.
VOLUME ["<container-data-path>"]
```

Runtime or Compose declarations are often clearer because they explicitly select
the named volume or bind source.

## `CMD`

```dockerfile
# Define the default runtime executable and arguments using exec form.
CMD ["<executable>", "<argument>"]
```

Only the final effective `CMD` is used. Runtime arguments can replace it.

## `ENTRYPOINT`

```dockerfile
# Define the fixed primary runtime executable.
ENTRYPOINT ["<executable>"]

# Supply default arguments that users may replace.
CMD ["<default-argument>"]
```

Exec form helps the application receive signals directly.

## `HEALTHCHECK`

```dockerfile
# Periodically check application health inside the container.
HEALTHCHECK --interval=<duration> --timeout=<duration> --retries=<count> \
  CMD <health-command> || exit 1

# Explicitly disable an inherited health check.
HEALTHCHECK NONE
```

The required health utility must exist in the runtime image.

## `STOPSIGNAL`

```dockerfile
# Select the signal Docker sends to request graceful shutdown.
STOPSIGNAL <signal-name-or-number>
```

The application must handle the selected signal correctly.

## `SHELL`

```dockerfile
# Change the default shell used by shell-form RUN, CMD, and ENTRYPOINT.
SHELL ["<shell-path>", "<shell-option>"]
```

This is uncommon and platform-specific. Exec-form runtime commands do not use it.

## `ONBUILD`

```dockerfile
# Save an instruction that runs when another image uses this image as its base.
ONBUILD COPY <source-path> <destination-path>
```

Use carefully because downstream builds execute it implicitly.

## Simple single-stage pattern

```dockerfile
# Use one image for both building and running.
FROM <build-and-runtime-image>:<tag>
WORKDIR /app
COPY <dependency-files> ./
RUN <install-command>
COPY <source-directory> ./<source-directory>
RUN <build-command>
EXPOSE <container-port>
CMD ["<runtime-executable>", "<runtime-artifact>"]
```

## Simple multi-stage pattern

```dockerfile
# Build stage creates the runtime artifact.
FROM <build-image>:<tag> AS build
WORKDIR /build
COPY <dependency-files> ./
RUN <install-command>
COPY <source-directory> ./<source-directory>
RUN <build-command>

# Runtime stage receives only what it needs.
FROM <runtime-image>:<tag> AS runtime
WORKDIR /app
COPY --from=build /build/<artifact-path> ./<artifact-name>
EXPOSE <container-port>
CMD ["<runtime-executable>", "<artifact-name>"]
```

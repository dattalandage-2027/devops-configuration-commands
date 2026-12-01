# Docker Build and Image Commands

## Build using the default `Dockerfile`

```bash
# Build from the current directory and add a name and tag.
docker build --tag <image-name>:<tag> .
```

## Build using a specific Dockerfile

```bash
# Build a single-stage Dockerfile.
docker build --file <path-to-single-dockerfile> --tag <image-name>:<tag> .

# Build a multi-stage Dockerfile.
docker build --file <path-to-multistage-dockerfile> --tag <image-name>:<tag> .
```

The final `.` is the build context. `COPY` can access files only inside that
context unless another supported context is explicitly configured.

## Build options

```bash
# Show detailed BuildKit output during troubleshooting.
docker build --progress=plain --tag <image-name>:<tag> .

# Build without using cached layers.
docker build --no-cache --tag <image-name>:<tag> .

# Pull a newer version of the selected base image before building.
docker build --pull --tag <image-name>:<tag> .

# Supply a non-secret build argument declared with ARG in the Dockerfile.
docker build --build-arg <argument-name>=<value> --tag <image-name>:<tag> .

# Build only up to a named Dockerfile stage.
docker build --target <stage-name> --tag <image-name>:<tag> .

# Build for a specified platform when the builder supports it.
docker build --platform <os>/<architecture> --tag <image-name>:<tag> .
```

Do not pass passwords or tokens through ordinary build arguments because they may
be exposed through metadata, cache, logs, or image history.

## List and inspect images

```bash
# List local images.
docker image ls

# Include intermediate and untagged images.
docker image ls --all

# Display detailed image configuration and metadata.
docker image inspect <image-name>:<tag>

# Show the commands and sizes that created image layers.
docker image history <image-name>:<tag>

# Display immutable local image IDs/digests in a compact format.
docker image ls --digests
```

## Tag, push, and pull

```bash
# Add another repository/tag reference to an existing image.
docker image tag <source-image>:<source-tag> <registry>/<repository>:<tag>

# Authenticate to a registry interactively or through a secure credential flow.
docker login <registry>

# Push a tagged image to its registry.
docker image push <registry>/<repository>:<tag>

# Download an image from a registry.
docker image pull <registry>/<repository>:<tag>
```

## Remove an image

```bash
# Permanently remove one local image reference when no container requires it.
docker image rm <image-name>:<tag>

# Force removal only after confirming the exact image and dependent containers.
docker image rm --force <image-id>
```

Image deletion is local and does not delete the image from a remote registry.

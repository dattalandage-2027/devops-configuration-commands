# Docker Command Reference

Commands in this folder are syntax examples only. Replace values inside angle
brackets, such as `<image-name>`, before running a command.

1. [Dockerfile instruction syntax](00-dockerfile-instructions.md)
2. [Build and image commands](01-build-and-images.md)
3. [Container commands](02-containers.md)
4. [Volumes and bind mounts](03-storage.md)
5. [Docker networking](04-networking.md)
6. [Docker Compose](05-compose.md)
7. [Inspection, troubleshooting, and cleanup](06-troubleshooting-cleanup.md)

## Placeholder rules

```text
<image-name>       replace with an image repository/name
<tag>              replace with a version or Git SHA
<container-name>   replace with a container name
<host-port>        replace with a port on the computer
<container-port>   replace with the application port inside the container
<volume-name>      replace with a Docker volume name
<network-name>     replace with a Docker network name
<host-path>        replace with an absolute host directory or file
<container-path>   replace with a path inside the container
```

Do not include the `<` and `>` characters in the real command.

## Official references

- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [Docker Compose CLI reference](https://docs.docker.com/reference/cli/docker/compose/)

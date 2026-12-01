# Docker Networking Commands

## Inspect networks

```bash
# List Docker networks.
docker network ls

# Inspect connected containers, IPAM, driver, and options.
docker network inspect <network-name>

# Show a container's network settings.
docker container inspect --format '{{json .NetworkSettings.Networks}}' <container-name>
```

## User-defined bridge network

Use bridge networking for containers that communicate on one Docker host.

```bash
# Create a user-defined bridge network.
docker network create --driver bridge <network-name>

# Start a container attached to that network.
docker run --detach --name <container-name> --network <network-name> <image-name>:<tag>

# Connect an existing container to another network.
docker network connect <network-name> <container-name>

# Disconnect a container from a network.
docker network disconnect <network-name> <container-name>
```

Containers on the same user-defined bridge should communicate with
`<container-name>:<container-port>`, not with a changing container IP.

## Publish ports

```bash
# Publish on all host interfaces.
docker run --publish <host-port>:<container-port> <image-name>:<tag>

# Publish only on the host loopback interface.
docker run --publish 127.0.0.1:<host-port>:<container-port> <image-name>:<tag>

# Let Docker select an available host port for one container port.
docker run --publish <container-port> <image-name>:<tag>
```

## Host networking

```bash
# Share the host network namespace on a supported platform.
docker run --network host <image-name>:<tag>
```

With host networking, `--publish` is ignored because the application binds
directly to host ports. Check for port conflicts and understand the reduced
network isolation before using it.

## Overlay networking

Overlay networks are mainly for services across multiple Docker Swarm nodes.

```bash
# Initialize a new Swarm manager only when intentionally creating a Swarm.
docker swarm init --advertise-addr <manager-ip-address>

# Create an attachable overlay network across Swarm nodes.
docker network create --driver overlay --attachable <overlay-network-name>

# Create a Swarm service attached to the overlay network.
docker service create --name <service-name> --network <overlay-network-name> <image-name>:<tag>

# List service tasks and the nodes where they run.
docker service ps <service-name>
```

Do not initialize Swarm merely to run ordinary single-host Compose workloads.
Overlay networking also requires the correct inter-node firewall and routing.

## Remove a network

```bash
# Remove an unused network after disconnecting containers and services.
docker network rm <network-name>
```

# EC2 Ubuntu and Docker Setup

Use these guides when preparing an Ubuntu EC2 instance for Docker workloads.

1. [Connect to an EC2 Linux instance with SSH](01-connect-ec2-ssh.md)
2. [Install Docker Engine on Ubuntu](02-install-docker-ubuntu.md)

Replace every value inside `<...>` before running a command. Do not type the
angle brackets in the real command.

## Recommended order

```text
Launch EC2 -> allow SSH from your IP -> connect with SSH -> install Docker -> verify
```

Never commit `.pem` private keys, passwords, tokens, or other credentials to Git.

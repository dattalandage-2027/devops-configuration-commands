# Connect to an EC2 Linux Instance with SSH

## Required information

Before connecting, confirm that:

- the EC2 instance is running and has passed its status checks;
- the instance has a public IPv4 address or public DNS name;
- its security group allows inbound TCP port `22` from your public IP address;
- you have the `.pem` private key selected when the instance was launched;
- you know the correct username for the instance AMI.

Do not open SSH to `0.0.0.0/0` unless there is a specific, reviewed reason. Use
your public IP with a `/32` suffix whenever possible.

If AWS CLI is configured, add a restricted security-group rule with:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id <security-group-id> \
  --protocol tcp \
  --port 22 \
  --cidr <your-public-ip>/32
```

Example CIDR: a public IP of `198.51.100.25` becomes `198.51.100.25/32`.

## Set private-key permissions

Run this command on your local Linux, macOS, or WSL computer:

```bash
# Allow only your user to read the private key.
chmod 400 <key-file>.pem
```

Example:

```bash
chmod 400 food-app-key.pem
```

SSH rejects a private key when its permissions allow other users to read it.

## Connect to an Ubuntu EC2 instance

Using the public IPv4 address:

```bash
ssh -i <path-to-key>.pem ubuntu@<public-ip-address>
```

Using the public DNS name:

```bash
ssh -i <path-to-key>.pem ubuntu@<public-dns-name>
```

Example:

```bash
ssh -i ./food-app-key.pem ubuntu@203.0.113.10
```

On the first connection, SSH displays the instance host-key fingerprint. Verify
the fingerprint when required, then type `yes` to add it to `known_hosts`.

## Common AMI usernames

| AMI | Default username |
|---|---|
| Ubuntu | `ubuntu` |
| Amazon Linux 2 or AL2023 | `ec2-user` |
| Debian | `admin` |
| RHEL | `ec2-user` or `root` |
| CentOS | `centos` or `ec2-user` |
| Rocky Linux | `rocky` |
| Bitnami | `bitnami` |

Example for Amazon Linux:

```bash
ssh -i <path-to-key>.pem ec2-user@<public-ip-address>
```

## Use an SSH configuration entry

Add an entry to `~/.ssh/config` on your local computer:

```sshconfig
Host food-ec2
    HostName <public-ip-address-or-dns-name>
    User ubuntu
    IdentityFile <absolute-path-to-key>.pem
    IdentitiesOnly yes
```

Then connect with:

```bash
ssh food-ec2
```

## Copy a file to the EC2 instance

```bash
scp -i <path-to-key>.pem <local-file> ubuntu@<public-ip-address>:<remote-path>
```

Example:

```bash
scp -i ./food-app-key.pem compose.yaml ubuntu@203.0.113.10:/home/ubuntu/
```

## Troubleshooting commands

Show detailed SSH connection information:

```bash
ssh -vvv -i <path-to-key>.pem ubuntu@<public-ip-address>
```

Test whether port 22 is reachable:

```bash
nc -vz <public-ip-address> 22
```

Common failures:

| Error | Check |
|---|---|
| `Permission denied (publickey)` | Correct `.pem` file and AMI username |
| `UNPROTECTED PRIVATE KEY FILE` | Run `chmod 400 <key-file>.pem` |
| Connection timeout | Public IP, route table, internet gateway, NACL, and security-group port 22 rule |
| Host-key warning after instance replacement | Confirm the instance changed before removing the old `known_hosts` entry |

## Official reference

- [AWS: Connect to a Linux instance using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
- [AWS: Authorize security-group ingress](https://docs.aws.amazon.com/cli/latest/reference/ec2/authorize-security-group-ingress.html)

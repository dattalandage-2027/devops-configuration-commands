# Install Terraform on Ubuntu

Run these steps in your Ubuntu terminal. HashiCorp provides the Terraform
package through its own APT repository. You add that repository once, then use
`apt` to install and update Terraform.

## Step 1. Check your Ubuntu release and architecture

```bash
# Show the Ubuntu release and codename, such as noble or jammy.
lsb_release -a

# Show the package architecture, such as amd64 or arm64.
dpkg --print-architecture
```

## Step 2. Install the tools needed to add the repository

```bash
# Refresh the package list from your current repositories.
sudo apt update

# Install curl for downloads, GPG for the signing key, and HTTPS certificates.
sudo apt install -y curl gnupg ca-certificates lsb-release
```

## Step 3. Add the HashiCorp signing key

```bash
# Download the public signing key and save it in a format APT can use.
curl -fsSL https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --batch --yes --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

APT uses this key to verify the HashiCorp repository. If this step prints an
error, resolve it before continuing.

## Step 4. Add the official HashiCorp repository

```bash
# Use your machine's architecture and Ubuntu codename in the repository entry.
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list > /dev/null

# Download the package list, including packages from HashiCorp.
sudo apt update
```

## Step 5. Install Terraform and check the version

```bash
# Install Terraform from the configured repository.
sudo apt install -y terraform

# Confirm that your shell can run Terraform.
terraform version
```

The first line should show `Terraform v...`. You can run this check without AWS
credentials.

## Troubleshooting

### `Unable to locate package terraform`

```bash
# Check that the HashiCorp repository entry exists.
cat /etc/apt/sources.list.d/hashicorp.list

# Read any errors from the HashiCorp repository during the update.
sudo apt update

# Check whether APT found a Terraform package to install.
apt-cache policy terraform
```

If the file is missing, repeat Steps 3 and 4. If the update reports an error,
fix it before trying the install again.

### `NO_PUBKEY` or a signature error

Check that `signed-by` in the repository entry matches the key path in Step 3.
Repeat Step 3 to refresh the key, then run `sudo apt update`. Keep signature
verification enabled.

### `404` or `does not have a Release file`

Run `lsb_release -cs` and compare it with the codename in `hashicorp.list`.
If they differ, repeat Step 4. If they match and the repository still has no
release for that codename, use HashiCorp's official binary download for your
architecture or use an Ubuntu release supported by the repository.

### `Could not resolve apt.releases.hashicorp.com`

Run `getent hosts apt.releases.hashicorp.com`. If it returns no address,
check your network and DNS. If your network requires a proxy, check your APT
proxy settings before retrying `sudo apt update`.

### `terraform: command not found` or an older version appears

```bash
# Show the installed APT package and all Terraform commands on your PATH.
dpkg -s terraform
type -a terraform
```

If the package is missing, repeat Step 5. If an older copy appears first in the
list, run `/usr/bin/terraform version` to check the APT copy and review your
`PATH`.

[Official HashiCorp Terraform installation guide](https://developer.hashicorp.com/terraform/install)

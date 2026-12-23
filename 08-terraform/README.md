# Terraform on Ubuntu: from first command to Jenkins

Follow these notes in order. The example creates one Ubuntu EC2 instance in
AWS. AWS may charge for the instance, its root disk, and public IPv4 address.

1. [Install Terraform on Ubuntu](01-install-terraform-ubuntu.md)
2. [Create, plan, apply, change, and destroy an EC2 instance](02-ec2-from-scratch.md)
3. [Store state in S3 and lock it](03-s3-remote-state.md)
4. [Run the same workflow from Jenkins](04-jenkins-terraform.md)

For the existing project, see
[`terraform-infrastructure`](../../terraform-infrastructure/README.md). It
currently declares two EC2 instances, so its plan can create two instances.

## The key idea

```text
Terraform files (desired resources)
        + state (resources Terraform tracks)
        + AWS (resources that exist now)
        -> plan (proposed changes)
        -> approval
        -> apply (make the changes)
```

`terraform init` prepares providers and the backend. `terraform plan` previews
changes. Only `terraform apply` makes the planned changes. Deleting a managed
instance directly in AWS creates drift; the next plan normally proposes to
create it again because the code still requests it.

[Terraform CLI workflow](https://developer.hashicorp.com/terraform/cli/commands)


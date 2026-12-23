# Move Terraform state to S3

Local state is useful for learning, but a team and Jenkins need one shared
state location. An S3 backend stores the state object; S3 lockfiles prevent
two Terraform runs from changing it at the same time. Create the bucket **before**
initializing the configuration that uses it.

## 1. Prepare the S3 bucket

In AWS Console, create a bucket in the region you will configure for the
backend. Give it a globally unique name such as
`my-terraform-state-ACCOUNT_ID`. Keep **Block all public access** on, enable
**Bucket Versioning**, and use bucket encryption. Give only the Terraform
operator/Jenkins identity the needed access to the state object and lockfile.
Versioning helps recover from accidental state changes or deletion.

Your existing infrastructure project uses the bucket
`cloudarchitect-tfstate-751605535878` and the state key
`terraform-infrastructure/ec2/terraform.tfstate`. Verify that bucket versioning
and public access blocking are enabled on it.

## 2. Configure the backend

In the Terraform root directory, create or edit `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state-ACCOUNT_ID"
    key          = "terraform-demo/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Replace the bucket name with your own bucket. The `key` is the object's path
inside the bucket; use a distinct key for each independent environment or
project. `use_lockfile = true` writes a temporary `.tflock` object while a
run holds the state lock. Backend arguments cannot use `var.*` values.

If you keep the bucket name outside Git, leave `bucket` out of `backend.tf`,
put it in an ignored `backend.hcl`, and initialize with:

```bash
terraform init -backend-config=backend.hcl
```

For example, `backend.hcl` can contain just
`bucket = "my-terraform-state-ACCOUNT_ID"`. Do not put AWS access keys in
backend files. The AWS CLI/profile or Jenkins credentials provide identity.

## 3. Initialize or migrate existing local state

For a **new** directory with no state:

```bash
terraform init
terraform plan
```

For a directory that **already has local state and live resources**:

```bash
terraform init -migrate-state
terraform state list
terraform plan
```

Read Terraform's migration prompt carefully. `terraform state list` should
still show your managed resources. A normal plan should not propose to
recreate all existing resources. Do not proceed with apply if it does.

For a backend change after initialization, run `terraform init` again; use
`-migrate-state` when moving existing state. Keep the same backend key across
your terminal and Jenkins for the **same** managed infrastructure. Running
two independent states against the same EC2 resources causes conflicts.

## DynamoDB note

Older projects, including the current `terraform-infrastructure` project,
use `dynamodb_table` for locking. Terraform now marks that setting deprecated.
For a planned migration, add `use_lockfile = true`, ensure Jenkins and local
Terraform have S3 lockfile permissions, reinitialize, then remove the
`dynamodb_table` setting after all runners use a Terraform version that
supports S3 lockfiles. Do not delete the DynamoDB table while any runner still
uses it. The S3 lockfile requires `s3:GetObject`, `s3:PutObject`, and
`s3:DeleteObject` on the `.tflock` object.

[Official S3 backend and locking documentation](https://developer.hashicorp.com/terraform/language/backend/s3).


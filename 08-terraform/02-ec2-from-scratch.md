# Run the existing Terraform project from your terminal

## 1. Check AWS access

Run: aws sts get-caller-identity

This should show your AWS account information. If it fails, configure your
AWS credentials first.

## 2. Create the EC2 key pair if you have not already

Run these commands only once. The key pair name must match the value in
terraform.tfvars. If the key pair already exists in AWS, do not create it
again. Keep the private PEM file secret.

First run: mkdir -p ~/.ssh

Then run: umask 077

Then run: aws ec2 create-key-pair --region ap-south-1 --key-name cloudarchitect-ubuntu --key-type rsa --key-format pem --query KeyMaterial --output text > ~/.ssh/cloudarchitect-ubuntu.pem

Finally run: chmod 400 ~/.ssh/cloudarchitect-ubuntu.pem

Before running the create-key-pair command, confirm that
~/.ssh/cloudarchitect-ubuntu.pem does not already exist. Shell redirection
would overwrite that file. If the key pair exists in AWS but its private
key is lost, AWS cannot return the old private key; create a new key pair
with a different name instead.

## 3. Open the Terraform folder

Run: cd /home/hipal/cloudarchitect/terraform-infrastructure

## 4. Initialize Terraform

Run: terraform init -backend-config=backend.hcl

This connects Terraform to your S3 state bucket and DynamoDB lock table.

## 5. Check the configuration

Run: terraform fmt -check -recursive

Then run: terraform validate

The first command checks formatting. The second checks configuration
structure. Neither creates an EC2 instance.

## 6. Preview the EC2 changes

Run: terraform plan

Read the plan before continuing. Your current project defines two EC2
instances. If the plan shows unexpected changes or deletions, stop.

## 7. Apply the changes

Run: terraform apply

Terraform creates a new plan and asks for confirmation. Read this plan too,
then type yes only if the changes are correct. After it succeeds, run:
terraform output. This shows the instance IDs and IP addresses.

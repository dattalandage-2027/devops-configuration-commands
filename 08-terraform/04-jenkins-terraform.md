# Run Terraform through Jenkins

Use the [local workflow](02-ec2-from-scratch.md) first so `init`, `plan`, and
`apply` are familiar. Jenkins runs the same commands for a Git commit.

## 1. Prepare Git and the Jenkins agent

Keep `.tf` files, `.terraform.lock.hcl`, and `Jenkinsfile` in Git. Exclude
`.terraform/`, `*.tfstate*`, saved plans, private keys, and files containing
secrets. Confirm Jenkins can check out the repository's `dev` branch. Its
agent must have Git, Terraform, network access to the provider registry and
AWS, and an executor with the label used in `Jenkinsfile`. A missing label
causes a build to sit in the queue.

## 2. Store credentials in Jenkins

In **Manage Jenkins → Credentials**, store:

- AWS access as a Jenkins AWS credential or, preferably, an appropriately
  scoped role available to the agent. Keep it out of Git and console output.
- The backend configuration if you do not commit its non-secret values.
- Variable values as a secret file only when they are actually sensitive;
  ordinary non-secret values can be reviewed in Git.

The existing [`Jenkinsfile`](../../terraform-infrastructure/Jenkinsfile)
expects credential IDs `aws-terraform-credentials`, `terraform-backend-hcl`,
and `terraform-tfvars`. A Jenkins credential **ID** must match exactly.

## 3. Configure a Pipeline job

Choose **New Item → Pipeline**. Under **Pipeline**, select **Pipeline script
from SCM**, choose Git, enter the repository URL, select the `dev` branch,
and set Script Path to `Jenkinsfile`. For a private repository, add a Git
credential with read access. A public repository can usually be read without
a Git credential.

For automatic runs, enable the GitHub hook trigger in the job and add a
GitHub **push** webhook pointing to:

```text
https://YOUR-JENKINS-HOST/github-webhook/
```

The final slash matters. Inspect GitHub's webhook delivery history and the
Jenkins GitHub Hook Log if pushes do not start builds. The Jenkins URL must
be reachable from GitHub.

## 4. What a successful build does

```text
Git push to dev
  -> checkout exact commit
  -> terraform fmt -check
  -> terraform init and validate
  -> terraform plan -out=tfplan
  -> human reviews the plan
  -> Jenkins build's "Paused for Input" page: Apply
  -> terraform apply tfplan
  -> terraform output
```

Review additions, replacements, and destroys **before** approving. Open the
build's **Paused for Input** page to approve; the console's `Apply` link may
not be the clearest place to complete the input step. `Finished: SUCCESS`
confirms Jenkins completed. Save the instance ID and public IP from outputs.
The public IP can change after replacement.

The current pipeline uses a 30-minute build timeout, including time spent
waiting for approval. If approval takes longer, Jenkins aborts the build;
start a new build and review its new plan. It also disables concurrent builds
for that job, preventing two runs from racing for the same state.

## 5. How a team requests another instance

Have the requester propose a reviewed Git change describing the desired EC2
instance and access requirements. The webhook starts a plan. A person with
appropriate Jenkins permissions approves it. Jenkins uses its own AWS
identity; the requester never receives AWS credentials or your private SSH
key. Give the requester the instance ID/IP and arrange their own SSH key or
approved access method. A Git URL alone does not create an EC2 instance.

For production, use separate state keys and appropriately restricted AWS
identities for each environment. Avoid routine changes directly in the AWS
console: Terraform will detect drift and plan to restore what the code says.

[Terraform automation workflow](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform)
and [Jenkins Pipeline input step](https://www.jenkins.io/doc/pipeline/steps/pipeline-input-step/).


# Day 79/100 — Terraform Best Practices

## Objective

Move from Terraform configurations that merely work to infrastructure code that is secure, maintainable, reviewable, repeatable, and safe to operate in production.

This lesson uses AWS-flavoured examples, but most practices apply to Azure, Google Cloud, and other providers.

## 1. Why best practices matter

In a real environment, Terraform may be maintained by several engineers and executed by CI/CD pipelines. Poor practices can cause inconsistent deployments, leaked credentials, state corruption, accidental deletion, configuration drift, and unnecessary cloud costs.

A good Terraform workflow should make changes predictable and auditable:

1. Write and format code.
2. Validate configuration and provider requirements.
3. Run static/security checks.
4. Create and review a plan.
5. Obtain the required approval.
6. Apply the reviewed plan.
7. Monitor the result and retain an audit trail.

## 2. Use a clear project structure

Example for separate environment root configurations and reusable modules:

```text
terraform-project/
├── environments/
│   ├── dev/
│   │   ├── backend.tf
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── dev.tfvars
│   ├── staging/
│   └── production/
├── modules/
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── compute/
├── .gitignore
├── README.md
└── .terraform.lock.hcl
```

This is an example, not a mandatory layout. Keep each root module focused. Separate environment roots with separate state, credentials/roles, and deployment permissions when isolation matters. Avoid copying large amounts of code between environments; use reviewed modules and environment-specific inputs.

## 3. Pin Terraform and provider versions

Declare compatible version ranges and commit `.terraform.lock.hcl`.

```hcl
terraform {
  required_version = ">= 1.9.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

`~> 6.0` permits compatible 6.x versions and excludes 7.x. The lock file records the selected provider versions and checksums for reproducible initialization. Upgrade deliberately, review release notes, run tests, and commit reviewed lock-file changes. Do not blindly run `terraform init -upgrade` in production.

## 4. Use variables and validation instead of hardcoding

```hcl
variable "environment" {
  description = "Deployment environment name"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "environment must be dev, staging, or production."
  }
}

variable "instance_type" {
  description = "Approved EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "ami_id" {
  description = "Approved AMI ID for the selected AWS region"
  type        = string
}
```

Example `dev.tfvars`:

```hcl
environment  = "dev"
instance_type = "t3.micro"
ami_id       = "ami-replace-with-a-valid-region-specific-id"
```

Keep environment-specific values outside reusable module code. Do not assume an AMI ID is portable across AWS regions. For dynamic AMI selection, use a carefully constrained data source and test the selection criteria.

## 5. Protect secrets and sensitive data

Never hardcode or commit access keys, passwords, API tokens, private keys, or client secrets.

```hcl
variable "db_password" {
  description = "Database password supplied securely at runtime"
  type        = string
  sensitive   = true
}
```

The `sensitive` flag redacts values in normal CLI presentation; it does not encrypt, remove, or prevent the value from being stored in state or saved plan files. Protect state and plans as sensitive data.

Prefer short-lived credentials and workload identity where supported. On AWS, use IAM roles/STS-based credentials, and use a managed secret store such as AWS Secrets Manager or Systems Manager Parameter Store for application secrets. Restrict who can read secrets and state.

## 6. Manage state remotely and safely

For team environments, use a supported remote backend with access controls, encryption, backups/versioning where available, and state locking where supported. For example, an S3 backend can be configured with bucket versioning and lock-file support:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "dev/network/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Create the bucket before initializing this backend. Enable bucket versioning, block public access, enforce least-privilege IAM, and ensure the Terraform identity has the permissions required for state and lock-file operations. The example is not a complete bucket-hardening configuration.

Do not commit state files. Do not manually edit production state. Do not use `terraform force-unlock` unless you have verified that the lock is stale and understand the consequences. Separate state keys for environments and independent stacks.

## 7. Build reusable modules with clear contracts

Modules should have a focused responsibility, typed inputs, useful descriptions, validation where appropriate, and outputs that expose only what callers need.

Example root-module usage:

```hcl
module "network" {
  source      = "../../modules/network"
  environment = var.environment
  vpc_cidr    = var.vpc_cidr
}
```

Good module practices:

- Keep modules small and single-purpose.
- Pin registry module versions or Git tags/commit references.
- Document required inputs, outputs, and assumptions.
- Avoid hidden dependencies on a developer's local machine.
- Avoid excessive abstraction for resources used only once.
- Test module changes before publishing or reusing them.

Remember: child modules normally share the calling root module's state. A module is a code-reuse boundary, not automatically a separate state boundary.

## 8. Use data sources and resource references correctly

Prefer references to resource attributes over hardcoded IDs when resources are created in the same configuration.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.20.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.20.1.0/24"
}
```

Use data sources to look up existing infrastructure that is managed elsewhere. Be explicit about filters and ownership boundaries. Avoid creating hidden dependencies on resources that another team may change without coordination.

## 9. Keep plans small, reviewed, and intentional

Use the standard workflow:

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

Review what will be created, changed, or destroyed. Investigate unexpected replacements and deletions. A saved plan can become stale if the state or remote infrastructure changes; Terraform will reject plans it can no longer safely apply, so regenerate and review a fresh plan when necessary.

For production, require peer review and an approval gate. Do not automatically apply every change from an untrusted branch. Restrict who can approve and apply production plans.

## 10. Use CI/CD for consistent execution

A typical pipeline:

```text
Pull request
    |
    v
Format + Validate
    |
    v
Lint + Security / Policy checks
    |
    v
Terraform Plan (reviewable output)
    |
    v
Peer approval
    |
    v
Apply approved plan
    |
    v
Post-deployment verification
```

Use a controlled runner, short-lived credentials, least-privilege roles, protected branches, and approval rules. Keep plan artifacts protected because they can contain sensitive values. Ensure the apply stage uses the reviewed plan artifact and the correct workspace/backend/state context. Avoid concurrent applies to the same state.

## 11. Add formatting, linting, security, and policy checks

Useful checks include:

```bash
terraform fmt -check -recursive
terraform validate
```

Tools commonly used alongside Terraform include:

- TFLint — catches provider-specific and Terraform configuration issues.
- Trivy config or Checkov — scans infrastructure-as-code for common security misconfigurations.
- Terraform test — supports tests for Terraform modules and configurations.
- OPA/Conftest or Sentinel — policy-as-code controls where adopted.

Treat tool findings as signals to investigate, not as a replacement for design review. Pin tool versions in CI and maintain documented exceptions.

## 12. Use lifecycle rules carefully

Lifecycle meta-arguments can protect critical resources, but they can also hide problems.

```hcl
resource "aws_s3_bucket" "important" {
  bucket = var.bucket_name

  lifecycle {
    prevent_destroy = true
  }
}
```

`prevent_destroy` can block plans that would destroy the resource while the rule remains in configuration. It is not a backup, access-control mechanism, or substitute for recovery testing. Use it selectively and understand that removing the lifecycle rule removes that protection.

Use `create_before_destroy`, `ignore_changes`, and `replace_triggered_by` only when their effects are understood. In particular, broad `ignore_changes` rules can conceal drift.

## 13. Tag resources consistently

Tags help with ownership, cost allocation, automation, and operations.

```hcl
variable "environment" {
  type = string
}

locals {
  common_tags = {
    ManagedBy   = "Terraform"
    Environment = var.environment
    Project     = "platform-demo"
    Owner       = "cloud-team"
  }
}

resource "aws_s3_bucket" "logs" {
  bucket = var.bucket_name
  tags   = local.common_tags
}
```

Use your organisation's approved tag keys and values. Do not put secrets or personal data in tags. Configure provider-level default tags when appropriate, while understanding resource-specific tag behaviour.

## 14. Naming, documentation, and code quality

- Use meaningful resource labels such as `aws_vpc.main` rather than ambiguous names.
- Use `snake_case` for Terraform identifiers.
- Add descriptions to variables and outputs.
- Keep comments focused on why a non-obvious choice exists, not merely what the code says.
- Document prerequisites, backend setup, deployment steps, ownership, and cleanup.
- Keep formatting consistent with `terraform fmt`.
- Avoid enormous root modules and unnecessary abstraction.

## 15. Common mistakes and safer alternatives

| Risky practice | Better practice |
|---|---|
| Hardcoded credentials | Short-lived identity and managed secrets |
| Committing state files | Protected remote state |
| No provider constraints | Version constraints plus committed lock file |
| Applying without reviewing | Saved plan, review, approval, controlled apply |
| One shared state for everything | Separate state boundaries by environment/stack |
| Public SSH from anywhere | Restrict source IP or use a managed session service |
| Unpinned third-party modules | Pin versions/tags and review source |
| Ignoring all changes | Investigate drift; narrowly justify ignore rules |
| Blind force-unlock | Verify stale lock and follow recovery procedure |
| Unreviewed production apply | Protected pipeline and approval gates |

## 16. Hands-on practice: create a safe local project

This exercise practices workflow and Git hygiene without provisioning billable cloud resources.

Create a directory:

```bash
mkdir terraform-best-practices-lab
cd terraform-best-practices-lab
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.9.0, < 2.0.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

variable "environment" {
  description = "Name of the lab environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "test"], var.environment)
    error_message = "Use dev or test for this lab."
  }
}

locals {
  common_tags = {
    ManagedBy   = "Terraform"
    Environment = var.environment
  }
}

resource "local_file" "deployment_note" {
  filename = "${path.module}/${var.environment}-deployment.txt"
  content  = "Created by Terraform. Environment: ${local.common_tags.Environment}\n"
}

output "created_file" {
  description = "Path of the generated lab file"
  value       = local_file.deployment_note.filename
}
```

Run:

```bash
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply
terraform output
cat dev-deployment.txt
```

Try changing `environment` to `test` using:

```bash
terraform apply -var="environment=test"
```

Observe the plan and the generated file. Then clean up:

```bash
terraform destroy -var="environment=test"
```

Note: Terraform's state may still record resources from a prior variable value. Review the plan carefully; changing the input can cause Terraform to create or replace objects. This lab intentionally keeps the resource simple.

## 17. Recommended `.gitignore`

```gitignore
# Terraform working directory
.terraform/

# State files
*.tfstate
*.tfstate.*

# Crash logs
crash.log
crash.*.log

# Variable files may contain environment-specific or sensitive values
*.tfvars
*.tfvars.json

# Saved plans can contain sensitive data
*.tfplan
plan.out

# Local override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

This is a conservative example. If your team intentionally versions non-sensitive `.tfvars` files, use targeted ignore rules instead of ignoring every variable file. **Do commit `.terraform.lock.hcl`.**

## 18. Troubleshooting checklist

| Symptom | What to check |
|---|---|
| Provider initialization fails | Provider source, version constraints, network access, lock file |
| Credentials error | Active identity, credential chain, role trust, permissions |
| State lock error | Whether another operation is running; backend lock status |
| Unexpected replacement | Force-new attributes, provider changes, AMI or subnet changes |
| Drift detected | Compare actual infrastructure, state, and configuration |
| Access denied | IAM permissions and resource policies |
| Wrong region | Provider region and region-specific IDs such as AMIs |
| Plan wants to destroy many resources | Correct directory, backend, workspace, variables, and state key |

Before any destructive action, confirm the working directory, account, region, backend, workspace, and plan.

## 19. Interview questions and answers

1. **Why pin provider versions?** To control upgrades and reduce unexpected behaviour across developer and CI environments.
2. **Why commit `.terraform.lock.hcl`?** It records selected provider versions and checksums for consistent initialization.
3. **Should state be committed to Git?** No. State can contain sensitive values and should be protected in an appropriately secured backend.
4. **Does `sensitive = true` encrypt a value?** No. It mainly redacts normal CLI display; state and plans still require protection.
5. **Why use remote state?** To support team workflows with central access control, backup/versioning options, and locking where supported.
6. **What is state locking?** A mechanism that helps prevent simultaneous operations from modifying the same state.
7. **Why use modules?** To package reusable infrastructure patterns with clear inputs and outputs.
8. **Are modules separate state files?** Not by default. Child modules normally share the root module's state.
9. **What does `terraform fmt` do?** It formats Terraform files consistently.
10. **What does `terraform validate` do?** It checks configuration syntax and internal consistency; it does not prove the deployment will succeed.
11. **Why review a plan?** To identify unexpected changes, replacements, or deletions before applying.
12. **What is drift?** A difference between the real infrastructure and what Terraform configuration/state describe.
13. **Why separate environments?** To isolate state, access, blast radius, and deployment controls.
14. **What is `prevent_destroy`?** A lifecycle guard that rejects plans which would destroy a resource while the rule remains configured.
15. **How should Terraform run in CI/CD?** With controlled runners, short-lived credentials, least privilege, validation/security checks, reviewed plans, approvals, and auditable applies.

## 20. Hands-on challenge

Build a small Terraform repository with:

- Separate `dev` and `production` root configurations.
- A reusable network module.
- Provider version constraints and a committed lock file.
- Separate remote state keys for each environment.
- Consistent tags and input validation.
- A CI pipeline that runs formatting, validation, lint/security checks, and plan on pull requests.
- A protected approval step before production apply.
- A README explaining bootstrap, deployment, rollback/recovery considerations, and cleanup.

Do not deploy to production just to complete the exercise. Demonstrate the workflow in a sandbox account or with a local provider first.

## 21. Official documentation

- Terraform best practices: https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices
- Terraform style conventions: https://developer.hashicorp.com/terraform/language/style
- Terraform CLI commands: https://developer.hashicorp.com/terraform/cli/commands
- Terraform state: https://developer.hashicorp.com/terraform/language/state
- Terraform modules: https://developer.hashicorp.com/terraform/language/modules
- AWS provider documentation: https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- AWS IAM best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## Key takeaways

- Treat Terraform code like application code: version it, review it, test it, and document it.
- Pin providers and commit the dependency lock file.
- Protect state, plans, credentials, and secrets.
- Use modules thoughtfully and isolate environments with appropriate state and access boundaries.
- Review plans and require approval for sensitive environments.
- Automate quality and security checks in CI/CD.
- Understand lifecycle rules and never ignore unexpected destructive changes.

**Day 79 complete.** Next in the sequence: **Day 80/100 — Terraform Mini Project.**

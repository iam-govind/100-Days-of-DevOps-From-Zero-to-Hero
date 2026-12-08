# Day 72/100 — Introduction to Terraform

## Learning objectives
By the end of this lesson, you should be able to explain Terraform and IaC, describe providers/resources/state, use the basic Terraform workflow, install Terraform, and create a local resource safely.

## 1. What is Terraform?
Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp. It lets you define, provision and manage infrastructure through configuration files rather than manually creating each resource in a console. Terraform configurations are generally written in HCL (HashiCorp Configuration Language).

Terraform can manage AWS, Azure, Google Cloud, Kubernetes and many other platforms through providers.

For example, if a team needs virtual machines, networks, subnets, load balancers and storage across development, testing and production, manual creation can be repetitive and inconsistent. Terraform lets the team describe infrastructure as code, review proposed changes and apply repeatable configurations.

## 2. Why DevOps engineers use Terraform

| Without Terraform | With Terraform |
|---|---|
| Manual resource creation | Infrastructure defined as code |
| Repetitive work | Repeatable deployments |
| Difficult to track changes | Configuration stored in Git |
| Environment inconsistencies | Standardized configuration |
| Manual change tracking | Execution plans |
| Difficult environment recreation | Reusable configurations |

Common use cases: cloud provisioning, environment creation, network automation, Kubernetes resource management and infrastructure recovery.

## 3. Terraform workflow

![Terraform workflow](images/terraform-workflow.svg)

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory and downloads providers |
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Checks configuration structure and consistency |
| `terraform plan` | Previews proposed changes |
| `terraform apply` | Executes approved changes |
| `terraform show` | Displays state information |
| `terraform destroy` | Destroys resources managed by Terraform |

Remember: **Write → Init → Format → Validate → Plan → Apply → Verify**. Review plans before applying changes, especially in production.

## 4. Terraform architecture

![Terraform architecture](images/terraform-architecture.svg)

- **Configuration:** `.tf` files describing desired infrastructure.
- **Terraform Core:** Reads configuration, compares it with state, builds plans and coordinates changes.
- **Provider:** A plugin that communicates with a platform or service.
- **State:** Records resources Terraform manages and maps configuration to real objects.

## 5. Important terminology

| Term | Meaning |
|---|---|
| Provider | Plugin connecting Terraform to a platform |
| Resource | Object Terraform manages |
| Data source | Reads information about an existing object |
| Variable | Input value used in configuration |
| Output | Value displayed after execution |
| Module | Reusable collection of configuration |
| State | Record of resources managed by Terraform |
| Backend | Where Terraform state is stored |
| Plan | Preview of proposed changes |

## 6. Install Terraform

### macOS (including Apple Silicon M1)
```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
terraform version
```

### Windows (Chocolatey)
```powershell
choco install terraform
terraform version
```

Alternatively, use the official guide: https://developer.hashicorp.com/terraform/install

If the command is not recognised, reopen the terminal and verify that Terraform's installation directory is in `PATH`.

## 7. Hands-on lab: create a local file

This lab uses the Local provider. It requires no AWS/Azure account and does not provision paid cloud infrastructure.

### Step 1 — Create a directory
```bash
mkdir terraform-day72
cd terraform-day72
```

### Step 2 — Create `main.tf`
```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "devops_notes" {
  filename = "${path.module}/devops.txt"
  content  = "Learning Terraform - Day 72"
}
```

Explanation:
- `terraform` declares Terraform settings.
- `required_providers` declares provider dependencies.
- `source` identifies the provider in the Terraform Registry.
- `version` constrains the acceptable provider version.
- `resource` declares an object Terraform should manage.
- `local_file` is the resource type; `devops_notes` is its local name.
- `filename` specifies the output path; `content` specifies its content.
- `path.module` refers to the directory containing this module's configuration.

The full resource address is `local_file.devops_notes`.

### Step 3 — Initialize
```bash
terraform init
```
Terraform downloads the Local provider, creates the `.terraform` working directory and writes `.terraform.lock.hcl`. A successful run displays an initialization success message.

### Step 4 — Format and validate
```bash
terraform fmt
terraform validate
```
Expected validation result:
```text
Success! The configuration is valid.
```
Validation checks configuration consistency; it does not guarantee every future operation will succeed.

### Step 5 — Preview
```bash
terraform plan
```
You should see a plan similar to:
```text
Plan: 1 to add, 0 to change, 0 to destroy.
```
The `+` marker indicates a resource Terraform intends to create.

### Step 6 — Apply
```bash
terraform apply
```
Review the plan and type `yes` when prompted. Terraform creates `devops.txt`.

### Step 7 — Verify
```bash
cat devops.txt
```
Expected content:
```text
Learning Terraform - Day 72
```

### Step 8 — Inspect state
```bash
terraform state list
terraform state show local_file.devops_notes
terraform show
```
The resource list should include:
```text
local_file.devops_notes
```

### Step 9 — Change the resource
Change the content in `main.tf`:
```hcl
content = "Learning Terraform - Day 72 - Infrastructure as Code"
```
Then run:
```bash
terraform plan
terraform apply
cat devops.txt
```
Terraform detects the difference. The Local provider may represent the file change as a replacement rather than an in-place update.

### Step 10 — Clean up
```bash
terraform destroy
```
Review the destroy plan and type `yes`. Confirm that `devops.txt` has been removed. `terraform destroy` can delete real cloud infrastructure, so check the target environment and proposed changes before approval.

## 8. Understanding Terraform state

![Terraform state relationship](images/terraform-state.svg)

State records information Terraform uses to manage resources and understand the relationship between configuration and real infrastructure. By default, Terraform stores local state in `terraform.tfstate`.

### Local state vs remote state

| Local state | Remote state |
|---|---|
| Stored on your machine | Stored in a remote backend |
| Convenient for learning | Better suited to team workflows |
| Hard to share safely | Supports shared access |
| Can be lost with the machine | Can support backups and locking, depending on backend |

Remote state options include Amazon S3, Azure Storage, Google Cloud Storage and Terraform Cloud. Configure access controls, encryption and locking where supported.

**Security warning:** State can contain sensitive values. Do not commit real state files to public repositories. Restrict access and protect state as sensitive data.

## 9. Terraform vs Ansible

| Terraform | Ansible |
|---|---|
| Primarily provisions and manages infrastructure | Primarily configures systems and automates tasks |
| Uses HCL | Uses YAML playbooks |
| Tracks managed resources using state | Does not use Terraform-style infrastructure state |
| Uses providers | Uses modules |
| Often creates VMs, networks and cloud resources | Often installs packages and configures services |

They complement each other: Terraform can create an Azure VM, then Ansible can install Nginx and configure the application.

## 10. Real-world DevOps scenario
A company needs development, testing and production environments. Manually creating each can lead to inconsistent settings. A Terraform-based workflow:

1. Engineer updates Terraform code.
2. Code is pushed to Git.
3. A pull request is created.
4. CI runs formatting and validation.
5. Terraform generates a plan.
6. The team reviews and approves changes.
7. An authorised deployment process applies changes.
8. The team verifies infrastructure.

This makes infrastructure changes reviewable, repeatable and easier to audit.

## 11. Production best practices
1. Store Terraform configuration in Git.
2. Use a secure remote backend for shared state.
3. Treat state as sensitive and restrict access.
4. Review plans before applying changes.
5. Pin provider versions and commit `.terraform.lock.hcl`.
6. Use modules to reduce duplication.
7. Adopt a deliberate environment separation strategy.
8. Never hardcode credentials or secrets in configuration.
9. Apply least-privilege permissions to Terraform identities.
10. Review destructive plans carefully.

## 12. Troubleshooting

| Problem | What to check |
|---|---|
| `terraform: command not found` | Installation and `PATH` |
| Provider installation fails | Internet, registry, proxy and version constraint |
| Invalid configuration | HCL syntax, braces, quotes and arguments |
| `terraform init` fails | Provider source and version |
| File is not created | Apply result, path and directory permissions |
| Unexpected plan | Configuration, state and actual resource condition |
| State appears missing | Working directory and backend configuration |

Useful diagnostics:
```bash
terraform version
terraform fmt -check
terraform validate
terraform providers
terraform state list
terraform show
```

## 13. Interview questions

**1. What is Terraform?** An Infrastructure as Code tool used to define, provision and manage infrastructure through configuration files.

**2. What language does Terraform use?** HCL, or HashiCorp Configuration Language.

**3. What is a provider?** A plugin that lets Terraform interact with an external platform or service, such as AWS, Azure or Kubernetes.

**4. What is a resource?** An infrastructure object Terraform manages, such as a virtual machine, network or local file.

**5. What is Terraform state?** A record of resources Terraform manages, used to determine what changes are required.

**6. What does `terraform init` do?** Initializes the working directory and installs required providers.

**7. Difference between `plan` and `apply`?** `plan` previews proposed changes; `apply` executes them after approval or through an authorised automation workflow.

**8. What is a module?** A reusable collection of Terraform configuration files.

**9. What is a backend?** A backend determines where Terraform stores and manages state.

**10. Why should state not be committed to a public Git repository?** It can expose sensitive values and infrastructure details. Store it securely with appropriate access controls.

## 14. Hands-on assignment

Create a project that provisions three local files:
- `linux.txt`
- `docker.txt`
- `kubernetes.txt`

Requirements:
1. Store a different learning message in each file.
2. Initialise Terraform.
3. Format and validate the configuration.
4. Preview and apply the changes.
5. Verify all three files.
6. Inspect Terraform state.
7. Change one file's content and observe the plan.
8. Destroy the resources when finished.

**Bonus:** Keep the configuration clean by using Terraform variables for file content.

## 15. Official resources
- Terraform documentation: https://developer.hashicorp.com/terraform/docs
- Terraform tutorials: https://developer.hashicorp.com/terraform/tutorials
- Provider registry: https://registry.terraform.io/
- Terraform language: https://developer.hashicorp.com/terraform/language

## Key takeaways
- Terraform is an Infrastructure as Code tool.
- HCL is used to describe infrastructure.
- Providers connect Terraform to platforms and services.
- Resources represent objects Terraform manages.
- State helps Terraform track managed resources.
- `init`, `plan` and `apply` are essential workflow commands.
- Always review changes and protect state.

**Next lesson: Day 73/100 — Terraform Providers and Resources.**

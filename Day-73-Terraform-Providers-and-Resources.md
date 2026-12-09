# Day 73/100 — Terraform Providers and Resources

## Learning objectives
Understand providers, resources, resource lifecycle, dependencies, provider aliases and data sources. Complete a local lab that creates and manages multiple Terraform resources.

## 1. What is a Terraform provider?
A provider is a plugin that lets Terraform communicate with an external platform, service or API. Terraform Core does not itself know how to create an AWS EC2 instance, Azure VM or Kubernetes Deployment. Providers supply platform-specific functionality.

Examples: AWS (`hashicorp/aws`), AzureRM (`hashicorp/azurerm`), Google (`hashicorp/google`), Kubernetes (`hashicorp/kubernetes`) and Local (`hashicorp/local`).

![Provider architecture](images/provider-architecture.svg)

Think of Terraform Core as the manager, the provider as the specialist, and the resource as the work to be performed.

## 2. How providers work
1. Declare the provider dependency in a `.tf` file.
2. Run `terraform init`.
3. Terraform downloads the provider plugin.
4. Terraform uses it to communicate with the platform.
5. The provider performs the requested resource operations.

Example dependency declaration:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

This declares the local name `aws`, the Registry source and a version constraint. `~> 6.0` allows compatible 6.x versions below 7.0. Treat this as an example; check the Registry for a version supported by your project.

## 3. Provider dependency vs provider configuration
These are different concepts.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

`required_providers` declares the dependency. The `provider` block configures how Terraform connects to AWS. `ap-south-1` is the AWS Mumbai region. Avoid hardcoding access keys or secret keys in `.tf` files; use supported credential chains, environment variables, IAM roles or workload identity mechanisms.

## 4. Popular providers

| Provider | Common resources |
|---|---|
| AWS | EC2, S3, VPC, IAM, security groups |
| AzureRM | VMs, VNets, resource groups, storage |
| Google | Compute Engine, VPC, Cloud Storage |
| Kubernetes | Namespaces, Deployments, Services |
| Local | Local files and directories |

Registry: https://registry.terraform.io/

## 5. What is a Terraform resource?
A resource is an object Terraform manages: for example, an EC2 instance, S3 bucket, Azure VM, virtual network, Kubernetes Deployment or local file.

Syntax:

```hcl
resource "RESOURCE_TYPE" "RESOURCE_NAME" {
  argument = "value"
}
```

Example:

```hcl
resource "local_file" "devops_notes" {
  filename = "devops.txt"
  content  = "Learning Terraform"
}
```

| Element | Explanation |
|---|---|
| `resource` | Declares a managed object |
| `local_file` | Resource type |
| `devops_notes` | Local resource name |
| `filename` | File path |
| `content` | File content |

The resource address is `local_file.devops_notes`.

## 6. Resource lifecycle

![Resource lifecycle](images/resource-lifecycle.svg)

Terraform manages operations such as:
- Create a resource that does not exist.
- Read resource information.
- Update an existing resource.
- Delete a managed resource.
- Replace a resource when an in-place update is not possible or appropriate.

Not every configuration change causes replacement. The provider and the specific argument determine whether a change can happen in place. Inspect the plan before applying.

## 7. Resource dependencies
Infrastructure resources often depend on each other. A VM might need a subnet; the subnet belongs to a virtual network; the VM may also need security rules.

![Dependency graph](images/dependency-graph.svg)

### Implicit dependency
When one resource references another resource's attribute, Terraform automatically infers a dependency.

Illustrative example (these resource types are placeholders, not deployable provider resources):

```hcl
resource "example_network" "main" {
  name = "production-network"
}

resource "example_subnet" "app" {
  network_id = example_network.main.id
}
```

The subnet references the network ID, so Terraform knows the network must be created first.

### Explicit dependency
When Terraform cannot infer a required ordering from references, use `depends_on`:

```hcl
resource "example_instance" "app" {
  name = "application-server"
  depends_on = [example_network.main]
}
```

Use explicit dependencies only when needed. Prefer implicit dependencies because they make relationships clearer.

## 8. Provider aliases
A project may manage resources in multiple regions or accounts. Provider aliases let you define multiple configurations of the same provider.

```hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}
```

Select an alias in a resource:

```hcl
resource "aws_s3_bucket" "singapore" {
  provider = aws.singapore
  bucket   = "my-unique-singapore-bucket"
}
```

This is an illustrative example. Bucket names must be globally unique, and applying it creates a real cloud resource that may incur charges.

## 9. Provider vs resource vs data source

| Concept | Purpose | Example |
|---|---|---|
| Provider | Connects Terraform to a platform | AWS provider |
| Resource | Creates or manages an object | EC2 instance |
| Data source | Reads information about an existing object | Existing AWS VPC |

Resource example:

```hcl
resource "local_file" "notes" {
  filename = "notes.txt"
  content  = "Terraform resource"
}
```

Data source example:

```hcl
data "aws_caller_identity" "current" {}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}
```

The caller identity data source reads the identity associated with Terraform's AWS credentials. It does not create an AWS resource.

Remember: **Resource = manage an object. Data source = read information about an object.**

## 10. Hands-on lab — create multiple resources
This lab uses the Local provider and creates local files only. No cloud account or paid cloud resources are required.

### Step 1 — Create a project

```bash
mkdir terraform-day73
cd terraform-day73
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

resource "local_file" "linux" {
  filename = "${path.module}/linux.txt"
  content  = "Linux is the foundation of DevOps"
}

resource "local_file" "docker" {
  filename = "${path.module}/docker.txt"
  content  = "Docker helps package applications"
}

resource "local_file" "kubernetes" {
  filename = "${path.module}/kubernetes.txt"
  content  = "Kubernetes orchestrates containers"
}
```

You have declared one provider dependency and three independent resources.

### Step 3 — Initialize

```bash
terraform init
```

Terraform downloads the Local provider and initializes the working directory.

### Step 4 — Format and validate

```bash
terraform fmt
terraform validate
```

Expected validation message:

```text
Success! The configuration is valid.
```

### Step 5 — Review the plan

```bash
terraform plan
```

Expected summary:

```text
Plan: 3 to add, 0 to change, 0 to destroy.
```

### Step 6 — Apply

```bash
terraform apply
```

Review the plan and type `yes` when prompted.

### Step 7 — Verify

```bash
ls -l
cat linux.txt
cat docker.txt
cat kubernetes.txt
```

Expected contents:

```text
Linux is the foundation of DevOps
Docker helps package applications
Kubernetes orchestrates containers
```

### Step 8 — Inspect state

```bash
terraform state list
terraform state show local_file.linux
```

The resource list should include:

```text
local_file.docker
local_file.kubernetes
local_file.linux
```

### Step 9 — Modify one resource
Change the Docker content in `main.tf`:

```hcl
content = "Docker packages applications into portable containers"
```

Run:

```bash
terraform plan
terraform apply
cat docker.txt
```

Observe how Terraform identifies the change. The Local provider may replace the file rather than update it in place.

### Step 10 — Destroy

```bash
terraform destroy
```

Review the proposed changes and type `yes`. Verify the three generated files have been removed.

## 11. Real-world DevOps scenario
Imagine an Azure application needs a resource group, virtual network, two subnets, a network security group and two virtual machines. Terraform declares the AzureRM provider and resources. The workflow is:
1. Connect through the AzureRM provider.
2. Read the infrastructure configuration.
3. Evaluate resource dependencies.
4. Generate an execution plan.
5. Review the plan with the team.
6. Apply the approved plan.
7. Record managed resources in state.
8. Verify deployed infrastructure.

This makes deployments consistent and repeatable.

## 12. Production best practices
1. Pin provider versions to avoid uncontrolled upgrades.
2. Commit `.terraform.lock.hcl` to Git.
3. Use secure authentication such as managed identity, workload identity or supported credential chains.
4. Never store cloud access keys in Terraform files.
5. Use meaningful resource names.
6. Prefer implicit dependencies; use `depends_on` only when needed.
7. Review replacement operations because they can cause downtime or data loss.
8. Use modules to reuse infrastructure definitions.
9. Read provider documentation before deployment.
10. Apply least-privilege permissions to Terraform identities.

## 13. Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Provider not found | Incorrect provider source | Check `source` in `required_providers` |
| Version conflict | Incompatible constraint | Review constraints and lock file |
| Authentication failure | Missing or invalid credentials | Check provider authentication |
| Resource already exists | Created outside Terraform | Investigate import or existing-resource management |
| Resource replacement | Changed argument requires recreation | Review plan and downtime impact |
| Dependency error | Incorrect reference | Check resource addresses and dependencies |
| Permission denied | Insufficient cloud permissions | Review identity access policy |
| Unexpected changes | Configuration and real infrastructure differ | Inspect plan, state and actual resource |

Useful commands:

```bash
terraform init
terraform providers
terraform validate
terraform plan
terraform state list
terraform state show local_file.linux
terraform show
```

## 14. Interview questions and answers

**1. What is a Terraform provider?** A plugin that enables Terraform to communicate with an external platform or service.

**2. Difference between provider and resource?** A provider connects Terraform to a platform. A resource represents an object Terraform manages.

**3. What is `required_providers`?** It declares provider dependencies, source addresses and version constraints.

**4. What does `terraform init` do?** It initializes the working directory and installs required provider plugins.

**5. What is a resource block?** A declaration of an infrastructure object Terraform should manage.

**6. What is a resource address?** The identifier Terraform uses for a resource, such as `local_file.linux`.

**7. What is a data source?** A declaration that reads information about an existing object rather than creating that object.

**8. What is an implicit dependency?** A dependency Terraform identifies automatically through references between resources.

**9. What is `depends_on`?** A meta-argument that explicitly declares a dependency when Terraform cannot infer the required ordering.

**10. What is a provider alias?** A way to define multiple configurations of the same provider, such as different cloud regions.

**11. Can Terraform manage multiple cloud providers?** Yes. A configuration can use multiple providers, subject to their configuration and authentication requirements.

**12. What happens if a resource argument requires replacement?** Terraform plans to destroy and recreate the resource. Review the plan because replacement can cause downtime or data loss.

## 15. Hands-on challenge
Create a Terraform project with these requirements:
- Declare the Local provider.
- Create `linux.txt`, `docker.txt`, `kubernetes.txt` and `terraform.txt`.
- Give each file meaningful content.
- Run `terraform init`, `terraform fmt` and `terraform validate`.
- Review the plan and apply it.
- Inspect all four resource addresses using `terraform state list`.
- Change one resource's content and observe the plan.
- Apply the update and verify the file.
- Destroy the resources after verification.

**Bonus:** Create a fifth file containing a summary of the other four topics.

## 16. Official documentation
- Providers: https://developer.hashicorp.com/terraform/language/providers
- Resources: https://developer.hashicorp.com/terraform/language/resources
- Data sources: https://developer.hashicorp.com/terraform/language/data-sources
- `depends_on`: https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on
- Terraform Registry: https://registry.terraform.io/
- Provider configuration: https://developer.hashicorp.com/terraform/language/providers/configuration

## Key takeaways
- Providers connect Terraform to external platforms.
- Resources represent infrastructure objects Terraform manages.
- `required_providers` declares provider dependencies.
- `terraform init` downloads and installs provider plugins.
- Terraform understands resource dependencies and execution order.
- Data sources read existing information.
- Provider aliases support multiple provider configurations.
- Always review plans before applying changes.

**Next lesson: Day 74/100 — Terraform Variables.**

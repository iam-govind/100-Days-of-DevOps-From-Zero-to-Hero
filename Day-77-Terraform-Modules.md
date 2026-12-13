# Day 77/100 — Terraform Modules

**100 Days of DevOps — From Zero to Hero**

## Learning objectives

- Explain root and child modules.
- Organize Terraform projects into reusable components.
- Pass input variables to modules and consume module outputs.
- Reuse a module for multiple environments.
- Use `for_each` with module blocks.
- Understand local, registry and Git module sources.
- Apply module versioning, provider and production design practices.

## 1. What are Terraform modules?

A Terraform module is a collection of Terraform configuration files in a directory. Modules package related configuration into reusable units.

Every Terraform configuration has at least one module: the **root module**, which is the directory where Terraform commands are run. Modules called by the root module are **child modules**.

Modules help reduce duplicated code, standardize infrastructure and separate responsibilities such as networking, compute, storage and monitoring.

![Terraform module architecture](images/module-architecture.svg)

## 2. Why use modules?

Imagine an organization deploying ten applications. Each requires networks, subnets, security rules, compute, storage and monitoring. Copying the same configuration ten times creates duplication and inconsistent maintenance.

A reusable module lets a platform team implement a standard component once and let application teams configure it through inputs.

Benefits:
- Reuse infrastructure logic.
- Standardize deployments across environments.
- Separate infrastructure into logical components.
- Improve readability, testing and code review.
- Reduce copy-and-paste errors.

## 3. Types of modules

### Root module

The root module is the main configuration from which Terraform commands are run.

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── providers.tf
```

### Local child module

A module stored in a directory within the project:

```hcl
module "network" {
  source = "./modules/network"
}
```

### Registry module

A module downloaded from a module registry:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"
}
```

This version is an example; check the registry for the current compatible release before adopting it.

## 4. Common project structure

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tf
├── environments/
│   ├── dev.tfvars
│   ├── test.tfvars
│   └── prod.tfvars
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── compute/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── storage/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

These filenames are conventions, not mandatory names. Terraform loads `.tf` files in a directory together as one module.

| File | Responsibility |
|---|---|
| `main.tf` | Resources and module calls |
| `variables.tf` | Input variable declarations |
| `outputs.tf` | Exposed values |
| `providers.tf` | Provider configurations |
| `terraform.tf` | Terraform and provider version constraints |
| `modules/` | Reusable child modules |

## 5. Hands-on lab: first local module

This lab uses the Local provider, so it does not require AWS or Azure credentials.

Create the project:

```bash
mkdir terraform-module-lab
cd terraform-module-lab
mkdir -p modules/file-generator
```

Create root `main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

module "dev_file" {
  source = "./modules/file-generator"

  filename    = "dev.txt"
  environment = "development"
}
```

Create `modules/file-generator/variables.tf`:

```hcl
variable "filename" {
  description = "Name of the file to create"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
}
```

Create `modules/file-generator/main.tf`:

```hcl
resource "local_file" "generated" {
  filename = "${path.root}/${var.filename}"

  content = <<-EOT
    Terraform Module Lab
    Environment: ${var.environment}
  EOT
}
```

Create `modules/file-generator/outputs.tf`:

```hcl
output "file_path" {
  description = "Path of the generated file"
  value       = local_file.generated.filename
}
```

Create root `outputs.tf`:

```hcl
output "generated_file_path" {
  description = "File path returned by the child module"
  value       = module.dev_file.file_path
}
```

Run:

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

Enter `yes` when prompted.

Inspect the root output:

```bash
terraform output
```

Expected output resembles:

```text
generated_file_path = "./dev.txt"
```

The path can vary by operating system and working directory. Verify the file:

```bash
cat dev.txt
```

Expected content:

```text
Terraform Module Lab
Environment: development
```

## 6. How module inputs and outputs work

The parent module passes arguments to a child module. The child declares corresponding variables. The child returns values using output blocks, and the parent reads them using the module reference.

![Module inputs and outputs](images/module-data-flow.svg)

The syntax is:

```hcl
module.<module_name>.<output_name>
```

For example:

```hcl
module.dev_file.file_path
```

A child module's outputs are not automatically root outputs. Define a root output if the value should appear when running `terraform output` from the root configuration.

## 7. Reuse the same module for multiple environments

Add calls to root `main.tf`:

```hcl
module "dev_file" {
  source = "./modules/file-generator"
  filename = "dev.txt"
  environment = "development"
}

module "test_file" {
  source = "./modules/file-generator"
  filename = "test.txt"
  environment = "testing"
}

module "prod_file" {
  source = "./modules/file-generator"
  filename = "prod.txt"
  environment = "production"
}
```

Expose their paths from root `outputs.tf`:

```hcl
output "environment_files" {
  value = {
    development = module.dev_file.file_path
    testing     = module.test_file.file_path
    production  = module.prod_file.file_path
  }
}
```

Each instance uses the same implementation with different inputs. When trying this extension, replace the earlier single `dev_file` block rather than leaving duplicate module labels in the same root module.

## 8. Use `for_each` with modules

For a collection of named environments:

```hcl
variable "environments" {
  type = map(string)

  default = {
    dev  = "development"
    test = "testing"
    prod = "production"
  }
}

module "environment_files" {
  for_each = var.environments

  source = "./modules/file-generator"

  filename    = "${each.key}.txt"
  environment = each.value
}
```

Expose the paths:

```hcl
output "environment_file_paths" {
  value = {
    for name, instance in module.environment_files :
    name => instance.file_path
  }
}
```

`for_each` creates one named module instance per map entry. Stable, meaningful keys make changes easier to manage than index-based addressing when collections change.

## 9. Registry modules

You can consume modules published in the Terraform Registry rather than writing every component yourself.

Example AWS VPC module:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"

  name = "devops-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
}
```

Before adopting a public module:
1. Check its source and maintainers.
2. Read inputs, outputs and examples.
3. Review its Terraform and provider requirements.
4. Pin a compatible version.
5. Inspect security implications and resource behavior.

Official registry: https://registry.terraform.io/

## 10. Module sources and versioning

| Source | Example |
|---|---|
| Local directory | `./modules/network` |
| Registry | `terraform-aws-modules/vpc/aws` |
| Git repository | `git::https://github.com/example/network-module.git` |
| Git subdirectory | `git::https://github.com/example/infra.git//modules/network` |

Example with a Git tag:

```hcl
module "network" {
  source = "git::https://github.com/example/infra.git//modules/network?ref=v1.2.0"
}
```

Use a release tag or commit reference for predictable deployments. For registry modules, use the `version` argument. A module source or version change generally requires `terraform init` to install or update the module.

## 11. Modules vs workspaces

| Feature | Modules | Workspaces |
|---|---|---|
| Main purpose | Reuse and organize configuration | Separate state instances for one configuration |
| Code reuse | Yes | Not their primary purpose |
| State | Child modules share their root's state | Each workspace has its own state |
| Common use | Network, compute and storage components | Simple state separation |

Child modules do not create independent state files. They are part of the root configuration and its state.

Workspaces are not a complete substitute for environment isolation. Separate root configurations with appropriately separated state, permissions and deployment pipelines are often preferable for production.

## 12. Real-world project layout

```text
company-infrastructure/
├── modules/
│   ├── network/
│   ├── compute/
│   ├── storage/
│   ├── security/
│   └── monitoring/
└── environments/
    ├── dev/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── test/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── prod/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Environment roots can call shared modules with different values. This supports consistent infrastructure while allowing environment-specific policies and state boundaries.

![Reusable modules in environments](images/environment-reuse.svg)

## 13. Troubleshooting

| Problem | Likely reason | Solution |
|---|---|---|
| Module not found | Incorrect source path | Check directory and relative path |
| Missing required argument | Child variable has no default | Pass the required input |
| Unsupported argument | Parent passed an undeclared input | Declare the variable in the child |
| Output not found | Child output missing or misspelled | Check child `outputs.tf` |
| Provider configuration error | Required provider configuration unavailable | Review provider requirements and aliases |
| Version conflict | Incompatible module/provider constraints | Review constraints and lock file |
| Changes not reflected | Source or configuration changed | Run `terraform init` when needed, then plan |
| Unexpected replacement | Input affects immutable resource attributes | Inspect plan before applying |

Useful commands:

```bash
terraform init
terraform get
terraform fmt -recursive
terraform validate
terraform providers
terraform plan
```

## 14. Production best practices

1. Keep modules focused on a clear responsibility.
2. Use meaningful input and output names.
3. Define variable types, descriptions and sensible validation.
4. Use defaults only when they represent safe, intentional behavior.
5. Pin registry module versions and use stable Git references.
6. Keep provider configuration primarily in the root module; pass configurations to child modules when needed.
7. Avoid embedding environment-specific values in reusable modules.
8. Never hardcode credentials or secrets.
9. Document required inputs, outputs, dependencies and examples.
10. Test module changes before promoting them to production.
11. Review plans for unexpected replacement or deletion.
12. Maintain appropriate production state and access boundaries.

## 15. Interview questions and answers

1. **What is a Terraform module?** A collection of Terraform configuration files used as a reusable unit.
2. **What is the root module?** The module in the working directory from which Terraform commands are run.
3. **What is a child module?** A module called by another module using a `module` block.
4. **Why use modules?** To reduce duplication, standardize infrastructure and improve maintainability.
5. **How do you call a local module?** Use a module block with a local `source`, such as `./modules/network`.
6. **How does a parent pass data to a child?** By setting arguments corresponding to the child's input variables.
7. **How does a child return data?** Through output blocks.
8. **How do you access a child output?** `module.<module_name>.<output_name>`.
9. **Do child modules have independent Terraform states?** No. They share the calling root module's state.
10. **What is the Terraform Registry?** A service for discovering and consuming reusable Terraform modules and providers.
11. **Why pin module versions?** To make deployments predictable and avoid unexpected upstream changes.
12. **What is `for_each` used for in a module block?** To create multiple named module instances from a map or set.
13. **Can one module call another?** Yes. Modules can be composed with sensible dependency management.
14. **What happens when a module input changes?** Terraform plans any required infrastructure changes, which may update or replace resources.
15. **How is a module different from a workspace?** Modules package reusable configuration; workspaces provide separate state instances.

## 16. Hands-on challenge

Build a reusable infrastructure project using the Local provider.

Requirements:
- Create a child module named `file-generator`.
- Accept `filename`, `environment` and `owner` as input variables.
- Generate a file containing those values.
- Expose the generated file path and content through child outputs.
- Call the module for development, testing and production.
- Use `for_each` to avoid repeating module calls.
- Expose a map of all generated file paths from the root module.
- Verify using `terraform output -json`.
- Destroy resources after testing.

Bonus: Add validation so `environment` accepts only `development`, `testing` or `production`.

## 17. Key takeaways

- Modules make Terraform configurations reusable and maintainable.
- Every Terraform configuration has a root module.
- Child modules receive inputs through variables and return values through outputs.
- Local, registry and Git sources can be used.
- `for_each` supports multiple named module instances.
- Child modules share the root module's state.
- Versioning, testing, documentation and security reviews are essential for production modules.

## Official documentation

- [Terraform modules overview](https://developer.hashicorp.com/terraform/language/modules)
- [Module syntax](https://developer.hashicorp.com/terraform/language/modules/syntax)
- [Module sources](https://developer.hashicorp.com/terraform/language/modules/sources)
- [Module composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)
- [Terraform Registry](https://registry.terraform.io/)

---

**Next in sequence:** Day 78/100 — Provisioning Cloud Infrastructure.

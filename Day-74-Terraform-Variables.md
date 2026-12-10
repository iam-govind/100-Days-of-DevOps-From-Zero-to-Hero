# Day 74/100 — Terraform Variables

## Learning objectives
Understand why variables are used, declare typed inputs, pass values through different mechanisms, validate inputs, protect sensitive values and build reusable configurations.

## 1. What are Terraform variables?
Terraform variables are inputs that customize infrastructure configuration. Instead of hardcoding values, use placeholders and supply different values for different environments.

Hardcoded:
```hcl
resource "local_file" "devops" {
  filename = "devops.txt"
  content  = "Learning Terraform"
}
```

Variable-based:
```hcl
resource "local_file" "devops" {
  filename = var.filename
  content  = var.content
}
```

One configuration can now be reused with different inputs.

## 2. Why use variables?

| Without variables | With variables |
|---|---|
| Hardcoded values | Dynamic inputs |
| Repeated configuration | Reusable configuration |
| Difficult environment changes | Easy customization |
| More maintenance | Less duplication |

Examples include VM sizes, regions, application names, replica counts and monitoring settings.

## 3. Variable syntax

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"
  default     = "development"
}
```

| Attribute | Purpose |
|---|---|
| `variable` | Declares an input |
| `environment` | Variable name |
| `type` | Expected data type |
| `description` | Documents the variable |
| `default` | Default value |

Reference it using `var.environment`.

## 4. Terraform variable types

![Terraform variable types](images/variable-types.svg)

String:
```hcl
variable "region" {
  type    = string
  default = "ap-south-1"
}
```

Number:
```hcl
variable "instance_count" {
  type    = number
  default = 2
}
```

Boolean:
```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}
```

List:
```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["ap-south-1a", "ap-south-1b"]
}
```
Access with `var.availability_zones[0]`.

Map:
```hcl
variable "instance_types" {
  type = map(string)
  default = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}
```
Access with `var.instance_types["dev"]`.

Object:
```hcl
variable "server" {
  type = object({
    name   = string
    size   = string
    backup = bool
  })
  default = {
    name   = "app-server"
    size   = "small"
    backup = true
  }
}
```
Access with `var.server.name`.

## 5. How to pass values

### Default
```hcl
variable "environment" {
  type    = string
  default = "development"
}
```

### `terraform.tfvars`
```hcl
environment = "production"
region      = "ap-south-1"
```
Terraform automatically loads this conventional filename in the working directory.

### CLI `-var`
```bash
terraform apply -var="environment=production"
```

### Explicit variable file
Create `production.tfvars`:
```hcl
environment = "production"
region      = "ap-south-1"
```
Run:
```bash
terraform apply -var-file="production.tfvars"
```

### Environment variables
macOS/Linux:
```bash
export TF_VAR_environment="production"
```
Windows PowerShell:
```powershell
$env:TF_VAR_environment = "production"
```

Then run `terraform plan`.

## 6. Variable precedence
From lower to higher precedence:
1. Variable defaults.
2. `TF_VAR_` environment variables.
3. `terraform.tfvars`.
4. `*.auto.tfvars` and `*.auto.tfvars.json`.
5. Explicit `-var` and `-var-file` command-line options. Later command-line assignments take precedence when repeated.

Example:
```hcl
variable "environment" {
  type    = string
  default = "development"
}
```
If `terraform.tfvars` sets `testing`, this command overrides it:
```bash
terraform plan -var="environment=production"
```
Effective value: `production`.

## 7. Required and optional variables
A variable without a default is required unless supplied by another input mechanism:
```hcl
variable "project_name" {
  type        = string
  description = "Name of the project"
}
```

A variable with a default is optional:
```hcl
variable "environment" {
  type    = string
  default = "development"
}
```
For automated pipelines, supply all required inputs explicitly rather than relying on interactive prompts.

## 8. Variable validation
```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}
```
Validation helps enforce naming and configuration standards.

## 9. Sensitive variables
```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```
`sensitive = true` tells Terraform to redact the value in many normal CLI displays. It does **not** encrypt or remove the value from state. Use secure secret-management practices and protected state storage. Never commit credentials or secret-bearing variable files to Git.

## 10. Hands-on lab — reusable Terraform configuration
This lab creates local files only. No cloud account or paid resources are required.

### Step 1 — Create project
```bash
mkdir terraform-day74
cd terraform-day74
```
Create:
```text
terraform-day74/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── outputs.tf
```

### Step 2 — `variables.tf`
```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}

variable "project_name" {
  description = "Name of the DevOps project"
  type        = string
  default     = "terraform-learning"
}

variable "topics" {
  description = "Topics to create as local files"
  type        = list(string)
  default     = ["linux", "docker", "kubernetes"]
}
```

### Step 3 — `terraform.tfvars`
```hcl
environment  = "development"
project_name = "devops-training"
topics       = ["linux", "docker", "kubernetes", "terraform"]
```

### Step 4 — `main.tf`
```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "topic_files" {
  for_each = toset(var.topics)

  filename = "${path.module}/${each.key}.txt"
  content = <<-EOT
    Project: ${var.project_name}
    Environment: ${var.environment}
    Topic: ${each.key}
  EOT
}
```

| Code | Explanation |
|---|---|
| `var.topics` | Reads the input variable |
| `toset()` | Converts the list into a set |
| `for_each` | Creates one resource instance per set element |
| `each.key` | Gets the current topic name |
| `var.project_name` | Reads the project name |
| `var.environment` | Reads the environment |

One resource definition creates multiple resource instances.

### Step 5 — `outputs.tf`
```hcl
output "environment" {
  value = var.environment
}

output "created_files" {
  value = [
    for file in local_file.topic_files :
    file.filename
  ]
}
```

### Step 6 — Initialize
```bash
terraform init
```

### Step 7 — Format and validate
```bash
terraform fmt -recursive
terraform validate
```
Expected:
```text
Success! The configuration is valid.
```

### Step 8 — Plan
```bash
terraform plan
```
Expected summary:
```text
Plan: 4 to add, 0 to change, 0 to destroy.
```

### Step 9 — Apply
```bash
terraform apply
```
Review the plan and type `yes`.

### Step 10 — Verify
```bash
ls -l
cat linux.txt
```
Expected:
```text
Project: devops-training
Environment: development
Topic: linux
```
The directory should contain `linux.txt`, `docker.txt`, `kubernetes.txt` and `terraform.txt`.

### Step 11 — Inspect outputs
```bash
terraform output
```
You should see the environment and generated file paths.

### Step 12 — Change environment
Edit `terraform.tfvars`:
```hcl
environment  = "production"
project_name = "devops-training"
topics       = ["linux", "docker", "kubernetes", "terraform"]
```
Run:
```bash
terraform plan
terraform apply
cat linux.txt
```
Terraform detects changes to file contents. The Local provider may replace affected files.

### Step 13 — Clean up
```bash
terraform destroy
```
Review the plan and type `yes`. Managed files are removed; your `.tf` and `.tfvars` files remain.

## 11. Environment-specific configuration

![Environment-specific inputs](images/environment-pattern.svg)

One shared configuration can be used with separate environment inputs.

| Configuration | Development | Testing | Production |
|---|---|---|---|
| Environment | dev | test | prod |
| VM size | Small | Medium | Large |
| Monitoring | Basic | Enabled | Enabled |
| Backup | Optional | Enabled | Enabled |
| Replicas | 1 | 2 | 3 |

`dev.tfvars`:
```hcl
environment    = "dev"
instance_type  = "small"
instance_count = 1
```

`prod.tfvars`:
```hcl
environment    = "prod"
instance_type  = "large"
instance_count = 3
```

Run:
```bash
terraform plan -var-file="dev.tfvars"
terraform plan -var-file="prod.tfvars"
```

## 12. Production best practices
1. Use descriptive variable names.
2. Define types to make inputs predictable.
3. Add descriptions.
4. Validate environment names and supported values.
5. Separate environment inputs into appropriate files.
6. Never commit passwords, API keys or secret-bearing `.tfvars`.
7. Remember sensitive variables can still be stored in state.
8. Avoid variables for values that do not need to vary.
9. Choose safe defaults.
10. Review plans because different values can create, change or destroy infrastructure.

## 13. Troubleshooting

| Problem | Possible reason | Solution |
|---|---|---|
| Missing required variable | No value supplied | Provide it through a supported input method |
| Incorrect variable type | Value does not match type | Check declaration and input |
| Invalid environment | Validation failed | Use an allowed value |
| Variable file not loaded | Wrong filename or path | Use `terraform.tfvars` or `-var-file` |
| Unexpected value | Higher-precedence source overrides it | Check environment variables and CLI options |
| Secret in state | Sensitive marking is not encryption | Secure backend and secret management |
| Unexpected resource changes | Different inputs | Run plan with intended variable file |

Useful commands:
```bash
terraform validate
terraform plan
terraform plan -var="environment=prod"
terraform plan -var-file="prod.tfvars"
terraform output
terraform console
```

## 14. Interview questions and answers

**1. What are Terraform variables?** Inputs that customize configurations without hardcoding values.

**2. Why use variables?** To make configurations reusable and easier to maintain across environments.

**3. How do you declare a variable?** With a `variable` block in a `.tf` file.

**4. Difference between variable and output?** A variable supplies an input; an output exposes a value from the configuration.

**5. What is `terraform.tfvars`?** A conventional variable-values file automatically loaded when present in the working directory.

**6. What is `TF_VAR_`?** The environment variable prefix Terraform recognizes for supplying input variables.

**7. What does `sensitive = true` do?** Redacts a value in many CLI displays but does not encrypt it in state.

**8. What is variable validation?** A way to enforce conditions on input values.

**9. Difference between list and map?** A list is ordered; a map stores key-value pairs.

**10. What is variable precedence?** The order Terraform uses when the same variable is assigned from multiple sources.

**11. Can variables be passed through CLI?** Yes, using `-var` or `-var-file`.

**12. How do you manage different environments?** Use reusable configuration with environment-specific variable files such as `dev.tfvars` and `prod.tfvars`.

## 15. Hands-on challenge
Create a project with:
- `project_name` as a string.
- `environment` as a string.
- `instance_count` as a number.
- `enable_monitoring` as a boolean.
- `topics` as a list of strings.
- Use the variables to create local files.
- Add descriptions and validation.
- Supply values using `terraform.tfvars`.
- Run a plan with a different variable file.
- Inspect outputs.
- Destroy resources after verification.

**Bonus:** Create separate `dev.tfvars` and `prod.tfvars` and use the same Terraform configuration for both.

## 16. Official documentation
- Input variables: https://developer.hashicorp.com/terraform/language/values/variables
- Variable precedence: https://developer.hashicorp.com/terraform/language/values/variables#variable-definition-precedence
- Outputs: https://developer.hashicorp.com/terraform/language/values/outputs
- `for_each`: https://developer.hashicorp.com/terraform/language/meta-arguments/for_each
- Type constraints: https://developer.hashicorp.com/terraform/language/expressions/type-constraints

## Key takeaways
- Variables make Terraform configurations reusable.
- Terraform supports strings, numbers, booleans, lists, maps and objects.
- `terraform.tfvars` supplies input values.
- `-var` and `-var-file` override values.
- Validation helps enforce standards.
- Sensitive variables are not automatically encrypted in state.
- Variables make environment-specific deployments easier.

**Next lesson: Day 75/100 — Terraform State.**

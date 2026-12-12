# Day 76/100 — Terraform Outputs

**100 Days of DevOps — From Zero to Hero**

## Learning objectives

- Explain Terraform output values and when to use them.
- Define outputs for strings, numbers, booleans, lists, maps and objects.
- Read outputs using the Terraform CLI and consume them in scripts.
- Mark sensitive outputs and understand the limits of redaction.
- Pass values from child modules to root modules.
- Understand output dependencies and remote-state output access.

## 1. What are Terraform outputs?

Terraform outputs are named values that expose information from a module after Terraform evaluates its configuration. Common examples include a VM public IP, resource ID, DNS name, load-balancer hostname or application URL.

Outputs make useful infrastructure information available to people, shell scripts, CI/CD systems and parent modules. They do not create infrastructure; resources and data sources provide the values that outputs expose.

![Terraform output flow](images/output-flow.svg)

## 2. Output block syntax

```hcl
output "output_name" {
  description = "What this value represents"
  value       = expression
  sensitive   = false
}
```

- `value` is required and contains an expression.
- `description` is optional documentation.
- `sensitive` is optional and marks a value for redaction in normal CLI display.
- `depends_on` can declare an additional dependency when the expression alone does not express it.

An output block belongs to a module. Root-module outputs are shown by `terraform output`; child-module outputs are consumed by their parent through the module call.

## 3. First hands-on lab: Local provider

This lab creates a local file and exposes its filename and content. It needs no cloud account.

```bash
mkdir terraform-output-lab
cd terraform-output-lab
```

Create `main.tf`:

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
  content  = "Learning Terraform Outputs - Day 76"
}

output "file_name" {
  description = "Name of the generated file"
  value       = local_file.devops_notes.filename
}

output "file_content" {
  description = "Content written into the file"
  value       = local_file.devops_notes.content
}
```

Run:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Type `yes` when prompted. Terraform creates `devops.txt` and prints root outputs at the end of the apply. Typical output (path varies by operating system and working directory):

```text
file_content = "Learning Terraform Outputs - Day 76"
file_name = "./devops.txt"
```

Verify the file:

```bash
cat devops.txt
```

Expected content:

```text
Learning Terraform Outputs - Day 76
```

## 4. Reading outputs

```bash
terraform output                 # all root outputs
terraform output file_name       # one named output
terraform output -raw file_name  # simple scalar without normal formatting
terraform output -json           # machine-readable JSON
```

`-raw` is intended for simple scalar values; use `-json` for complex objects and collections.

Example shell use:

```bash
FILE_PATH=$(terraform output -raw file_name)
printf 'Generated file: %s\\n' "$FILE_PATH"
```

Avoid enabling shell tracing (`set -x`) around commands that might reveal secrets.

## 5. Output data types

```hcl
output "environment" { value = "production" }
output "instance_count" { value = 3 }
output "deployment_enabled" { value = true }
output "availability_zones" {
  value = ["ap-south-1a", "ap-south-1b"]
}
output "application_ports" {
  value = {
    frontend = 443
    backend  = 8080
    metrics  = 9090
  }
}
output "application_details" {
  value = {
    name        = "devops-app"
    environment = "production"
    port        = 8080
  }
}
```

Inspect structured values using `terraform output -json`.

## 6. Outputs from cloud resources

These snippets assume the resources exist under the shown Terraform addresses.

AWS EC2:

```hcl
output "ec2_public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.web.public_ip
}
output "ec2_instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}
```

Azure:

```hcl
output "vm_id" {
  description = "Azure VM resource ID"
  value       = azurerm_linux_virtual_machine.vm.id
}
output "public_ip" {
  description = "Public IP assigned to the VM"
  value       = azurerm_public_ip.vm.ip_address
}
```

Confirm resource names and attributes against the provider documentation for the version in use.

## 7. Sensitive outputs

```hcl
output "database_password" {
  description = "Database password"
  value       = var.db_password
  sensitive   = true
}
```

`sensitive = true` redacts the value in normal CLI presentation. It is not encryption: sensitive values can still be stored in Terraform state and plan files. Users or processes with sufficient state access may retrieve them. Do not print secrets into CI/CD logs or shell traces. Prefer a secrets manager and restrict access to state, plans, logs and pipeline variables.

## 8. Child-module outputs

Example layout:

```text
terraform-project/
├── main.tf
├── outputs.tf
└── modules/
    └── network/
        ├── main.tf
        └── outputs.tf
```

In `modules/network/outputs.tf`:

```hcl
output "network_id" {
  description = "ID of the created network"
  value       = aws_vpc.main.id
}
```

In root `main.tf`:

```hcl
module "network" {
  source = "./modules/network"
}
```

In root `outputs.tf`:

```hcl
output "vpc_id" {
  description = "VPC ID returned by the network module"
  value       = module.network.network_id
}
```

![Module output flow](images/module-outputs.svg)

A parent accesses a child output as `module.<module_name>.<output_name>`. Child outputs are not automatically root outputs. Define a root output if operators or automation should see the value using `terraform output` from the root module.

## 9. Output dependencies

A reference in an output expression normally creates the dependency Terraform needs:

```hcl
output "generated_file" {
  value = local_file.devops_notes.filename
}
```

An explicit dependency is possible when a dependency is not represented by the value expression:

```hcl
output "application_status" {
  value = "Application resources configured"
  depends_on = [local_file.devops_notes]
}
```

Use `depends_on` sparingly. Prefer direct references because they communicate dependencies more clearly.

## 10. Variables, resources, data sources and outputs

| Concept | Role | Example |
|---|---|---|
| Variable | Input to a module | Region, VM size |
| Resource | Creates or manages an object | EC2, VPC, Azure VM |
| Data source | Reads an existing object | Existing VPC |
| Output | Exposes a value from a module | VM IP, resource ID |

Memory aid: variables are inputs; resources manage infrastructure; data sources read existing information; outputs expose selected information.

## 11. Reading outputs from remote state

A Terraform configuration can read root outputs from another configuration using `terraform_remote_state`. Example using S3:

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "company-terraform-state"
    key    = "network/terraform.tfstate"
    region = "ap-south-1"
  }
}

output "network_vpc_id" {
  value = data.terraform_remote_state.network.outputs.vpc_id
}
```

The upstream network configuration must define a root output named `vpc_id`. Access to remote state can expose more than the particular output being consumed. Treat the underlying state as sensitive, restrict backend permissions, and consider a dedicated configuration store or service-discovery mechanism when appropriate.

## 12. Real-world DevOps workflow

1. A platform pipeline provisions network, compute and load-balancing resources.
2. The root module exposes useful values such as resource IDs and service endpoints.
3. The pipeline reads machine-readable outputs.
4. Deployment or test stages consume the endpoint or identifier.
5. Access to state and logs is restricted; secrets are not casually printed.

![Outputs in a pipeline](images/pipeline-outputs.svg)

Example pipeline shell step:

```bash
terraform init
terraform apply -auto-approve
APP_URL=$(terraform output -raw application_url)
printf 'Deployment endpoint is available for the next stage.\\n'
```

This assumes a simple string root output named `application_url`. Use the CI system's secret masking and logging controls.

## 13. Troubleshooting

| Problem | Likely cause | What to check |
|---|---|---|
| `No outputs found` | No root outputs are defined, or apply has not recorded them | Check root output blocks and apply |
| Output is `null` | Expression evaluates to null or resource attribute is not populated | Inspect resource and plan |
| Unsupported attribute | Wrong resource or module output name | Check resource schema and child outputs |
| Child output cannot be found | Output is not declared in child module | Define it in child module |
| Output not visible at root | Child outputs are not automatically promoted | Add a root output referencing `module.name.output` |
| Sensitive value is redacted | Output is marked sensitive | Review secret handling; do not casually remove redaction |
| Script parsing fails | Structured value read as plain text | Use `terraform output -json` and parse JSON |

Useful commands:

```bash
terraform validate
terraform plan
terraform output
terraform output -json
terraform state list
```

## 14. Production best practices

1. Give outputs descriptive, stable names.
2. Add descriptions so users know what each value represents.
3. Expose only values downstream users actually need.
4. Mark sensitive outputs and still protect state, plan files and logs.
5. Never commit state files or secret-bearing plan files to source control.
6. Use JSON for structured automation rather than parsing human-readable output.
7. Keep child-module outputs intentional and document their contract.
8. Avoid changing output names casually if other modules or pipelines depend on them.
9. Restrict remote-state access using least privilege.
10. Review output changes in code review and pipeline testing.

## 15. Interview questions and answers

**1. What is a Terraform output?** A named value that exposes information from a module, such as a resource ID or endpoint.

**2. Why are outputs useful?** They make deployment results available to users, automation and parent modules.

**3. Which argument is mandatory in an output block?** `value`.

**4. How do you display all root outputs?** `terraform output`.

**5. How do you display one output?** `terraform output <name>`.

**6. What does `terraform output -raw` do?** Prints a simple scalar without normal formatting, useful in shell scripts.

**7. How do you get outputs in machine-readable form?** `terraform output -json`.

**8. What does `sensitive = true` do?** Redacts the value in normal CLI presentation; it does not encrypt or remove it from state.

**9. How does a parent access a child output?** `module.<module_name>.<output_name>`.

**10. Are child outputs automatically visible from the root CLI?** No. The root module must expose a corresponding root output.

**11. Can outputs contain lists and maps?** Yes, as well as strings, numbers, booleans and objects.

**12. What is `terraform_remote_state` used for?** It reads root outputs from another Terraform state; access to that underlying state is sensitive.

**13. Do outputs create infrastructure?** No. They expose values computed from resources, data sources, variables and expressions.

**14. When should you use `depends_on` in an output?** When an additional dependency is needed but is not already expressed through the output value reference.

**15. Is it safe to put passwords in outputs if they are sensitive?** Not automatically. They can still exist in state and plans. Use a secrets manager and restrict access.

## 16. Hands-on challenge

Extend the Local provider lab:

1. Add a second `local_file` resource named `deployment_summary`.
2. Create an output called `summary_file_path`.
3. Create a list output called `created_files` containing both file paths.
4. Create a map output called `deployment_metadata` with environment, owner and day.
5. Run `terraform fmt`, `terraform validate`, `terraform plan` and `terraform apply`.
6. Inspect values using `terraform output` and `terraform output -json`.
7. Use `terraform output -raw summary_file_path` in a shell variable.
8. Add a README explaining what each output is used for.

Example collection outputs:

```hcl
output "created_files" {
  value = [
    local_file.devops_notes.filename,
    local_file.deployment_summary.filename
  ]
}

output "deployment_metadata" {
  value = {
    environment = "learning"
    owner       = "devops-team"
    day         = 76
  }
}
```

Clean up when finished:

```bash
terraform destroy
```

Confirm the resources are no longer managed by this lab before removing the working directory.

## 17. Key takeaways

- Outputs expose useful values from Terraform modules.
- The `value` argument is required.
- Use `terraform output`, `-raw` and `-json` for different consumption needs.
- Child module outputs are accessed through the module call and must be re-exposed at the root if needed there.
- Sensitive outputs are redacted in normal display but can still be present in state.
- Outputs form an important interface between infrastructure provisioning and downstream automation.

## Official documentation

- [Terraform output block reference](https://developer.hashicorp.com/terraform/language/block/output)
- [Terraform output command](https://developer.hashicorp.com/terraform/cli/commands/output)
- [Module composition](https://developer.hashicorp.com/terraform/language/modules)
- [Remote state data source](https://developer.hashicorp.com/terraform/language/state/remote-state-data)
- [Sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data)

---

**Next in sequence:** Day 77/100 — Terraform Modules.

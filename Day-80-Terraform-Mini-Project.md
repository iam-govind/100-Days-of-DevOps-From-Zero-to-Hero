# Day 80/100 — Terraform Mini Project: AWS Web Server Infrastructure

## Project objective

Build a small AWS web-server environment with Terraform. This capstone combines providers, resources, variables, outputs, modules, state, security and the plan/apply workflow.

**Provider:** AWS | **Region:** `ap-south-1` | **OS:** Ubuntu 24.04 LTS | **Web server:** Nginx

> **Cost and safety:** This creates real AWS resources and may incur charges. Check current regional pricing, use a sandbox account, configure a budget alert and destroy the environment after testing. Public IPv4 addresses and running EC2 instances can incur charges. SSH is intentionally not opened to the internet.

## 1. Architecture

- VPC: `10.0.0.0/16`
- Public subnet: `10.0.1.0/24`
- Internet Gateway and public route table
- Security group allowing inbound HTTP on TCP 80
- Ubuntu EC2 instance with a public IPv4 address
- Nginx installed by EC2 user data

![AWS mini project architecture](images/aws-mini-project-architecture.svg)

This is a learning environment, not a highly available production design. Production systems usually need multiple Availability Zones, private subnets, a load balancer, managed access, monitoring, backups and controlled deployments.

## 2. Prerequisites

```bash
terraform version
aws --version
aws configure --profile dev-lab
aws sts get-caller-identity --profile dev-lab
```

Use an IAM identity with only the permissions needed for this lab. Do not put credentials in `.tf` files or commit them to Git.

Set the profile and region in Bash/Zsh:

```bash
export AWS_PROFILE=dev-lab
export AWS_REGION=ap-south-1
```

PowerShell:

```powershell
$env:AWS_PROFILE = "dev-lab"
$env:AWS_REGION = "ap-south-1"
```

## 3. Project structure

```text
terraform-aws-mini-project/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── .gitignore
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── compute/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Create directories:

```bash
mkdir -p terraform-aws-mini-project/modules/{network,compute}
cd terraform-aws-mini-project
```

## 4. Root configuration

### `providers.tf`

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

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = var.project_name
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }
}
```

This constraint allows compatible AWS provider 6.x releases. `terraform init` selects a version and records its checksums in `.terraform.lock.hcl`. Commit the lock file.

### `variables.tf`

```hcl
variable "aws_region" {
  description = "AWS region for this deployment"
  type        = string
  default     = "ap-south-1"
}

variable "project_name" {
  description = "Short project identifier"
  type        = string
  default     = "terraform-mini"
}

variable "environment" {
  description = "Lab environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "test"], var.environment)
    error_message = "For this lab, environment must be dev or test."
  }
}

variable "instance_type" {
  description = "EC2 instance type; verify current regional pricing"
  type        = string
  default     = "t3.micro"
}

variable "vpc_cidr" {
  description = "VPC address range"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidr" {
  description = "Public subnet address range"
  type        = string
  default     = "10.0.1.0/24"
}
```

### `main.tf`

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }
}

module "network" {
  source             = "./modules/network"
  project_name       = var.project_name
  environment        = var.environment
  vpc_cidr           = var.vpc_cidr
  public_subnet_cidr = var.public_subnet_cidr
  availability_zone  = data.aws_availability_zones.available.names[0]
}

module "compute" {
  source            = "./modules/compute"
  project_name      = var.project_name
  environment       = var.environment
  instance_type     = var.instance_type
  ami_id            = data.aws_ami.ubuntu.id
  subnet_id         = module.network.public_subnet_id
  security_group_id = module.network.web_security_group_id
}
```

The AMI is discovered dynamically from Canonical's published Ubuntu images instead of hardcoding a region-specific AMI ID. Review the selected AMI in the plan.

### `outputs.tf`

```hcl
output "instance_id" {
  description = "Web server EC2 instance ID"
  value       = module.compute.instance_id
}

output "public_ip" {
  description = "Web server public IPv4 address"
  value       = module.compute.public_ip
}

output "website_url" {
  description = "Nginx website URL"
  value       = "http://${module.compute.public_ip}"
}
```

## 5. Network module

### `modules/network/variables.tf`

```hcl
variable "project_name" { type = string }
variable "environment" { type = string }
variable "vpc_cidr" { type = string }
variable "public_subnet_cidr" { type = string }
variable "availability_zone" { type = string }
```

### `modules/network/main.tf`

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "${var.project_name}-${var.environment}-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = var.availability_zone
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-${var.environment}-public-subnet"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project_name}-${var.environment}-igw"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.project_name}-${var.environment}-public-rt"
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name        = "${var.project_name}-${var.environment}-web-sg"
  description = "Allow inbound HTTP to the demo web server"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP from the internet"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "Outbound traffic for package installation and responses"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project_name}-${var.environment}-web-sg"
  }
}
```

### `modules/network/outputs.tf`

```hcl
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "public_subnet_id" {
  description = "Public subnet ID"
  value       = aws_subnet.public.id
}

output "web_security_group_id" {
  description = "Web security group ID"
  value       = aws_security_group.web.id
}
```

A subnet is public because its route table directs internet-bound traffic to an Internet Gateway. The security group separately controls which traffic is allowed to the instance.

## 6. Compute module

### `modules/compute/variables.tf`

```hcl
variable "project_name" { type = string }
variable "environment" { type = string }
variable "instance_type" { type = string }
variable "ami_id" { type = string }
variable "subnet_id" { type = string }
variable "security_group_id" { type = string }
```

### `modules/compute/main.tf`

```hcl
resource "aws_instance" "web" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = var.subnet_id
  vpc_security_group_ids      = [var.security_group_id]
  associate_public_ip_address = true

  user_data = <<-EOF
    #!/bin/bash
    set -eux
    apt-get update
    apt-get install -y nginx
    systemctl enable nginx
    systemctl start nginx
    cat > /var/www/html/index.html <<'HTML'
    <!doctype html>
    <html>
      <head><title>Terraform Mini Project</title></head>
      <body>
        <h1>Deployment successful!</h1>
        <p>This Ubuntu web server was provisioned using Terraform.</p>
      </body>
    </html>
    HTML
  EOF

  user_data_replace_on_change = true

  tags = {
    Name = "${var.project_name}-${var.environment}-web"
    Role = "web-server"
  }
}
```

### `modules/compute/outputs.tf`

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "EC2 public IPv4 address"
  value       = aws_instance.web.public_ip
}
```

SSH is intentionally not enabled. For administration, use Systems Manager Session Manager after configuring the required instance IAM role and network connectivity. Do not open SSH to `0.0.0.0/0`.

## 7. Example `terraform.tfvars`

```hcl
aws_region         = "ap-south-1"
project_name       = "terraform-mini"
environment        = "dev"
instance_type      = "t3.micro"
vpc_cidr           = "10.0.0.0/16"
public_subnet_cidr = "10.0.1.0/24"
```

This example contains no credentials. Keep real secrets out of variable files and source control.

## 8. Initialize, validate and deploy

Run from the root directory:

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
```

Check the AWS account, region, selected AMI, instance type, security rules, planned resource changes and cost implications. Then:

```bash
terraform apply tfplan
```

![Terraform deployment workflow](images/terraform-deployment-workflow.svg)

## 9. Verify the deployment

```bash
terraform output
terraform output -raw instance_id
terraform output -raw public_ip
terraform output -raw website_url
```

Check the EC2 instance:

```bash
aws ec2 describe-instances \
  --instance-ids "$(terraform output -raw instance_id)" \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,PublicIpAddress]' \
  --output table
```

Open the `website_url` output in a browser. Wait a few minutes after the instance reaches `running` while cloud-init installs and starts Nginx.

If it does not load, check instance status checks, public IP assignment, subnet route table, Internet Gateway attachment, inbound TCP 80, and cloud-init/system logs.

## 10. Inspect state

```bash
terraform state list
terraform state show module.compute.aws_instance.web
terraform show
```

The root and child modules share the same root state. Modules organize code; they do not automatically create independent state files.

For team/production use, configure a secured remote backend with access controls, versioning, encryption and locking where supported.

## 11. Make a controlled change

Change `instance_type` in `terraform.tfvars` to another supported size and run:

```bash
terraform plan
```

Review whether Terraform proposes an in-place update or replacement. Restore the original value if you do not want a larger instance or additional cost.

## 12. Clean up

Do not skip cleanup:

```bash
terraform plan -destroy
terraform destroy
```

Review the resources and confirm. Then check the AWS console for leftovers and billing activity. Terraform destroys resources tracked in the current state, not unrelated resources created outside this configuration.

## 13. Git version control

Create `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
plan.out
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

Initialize Git:

```bash
git init
git add .
git status
git commit -m "Build AWS web infrastructure with Terraform"
```

Commit `.terraform.lock.hcl`. Do not commit state files, saved plans, credentials or secret-bearing variable files. Adjust ignore rules if you intentionally version non-sensitive `.tfvars` files.

## 14. Production improvements

- Use private subnets for application instances and a load balancer for ingress.
- Design for multiple Availability Zones where required.
- Use Systems Manager Session Manager rather than public SSH.
- Apply least-privilege IAM roles and policies.
- Use remote state with encryption, versioning, locking and restricted access.
- Separate state and permissions by environment.
- Pin and review providers and third-party modules.
- Add CI checks for formatting, validation, linting, security and policy.
- Require pull-request review and approval before production apply.
- Add monitoring, logging, patching, backups and recovery.
- Use cost allocation tags and budget alerts.

## 15. Troubleshooting

| Symptom | Check |
|---|---|
| Unable to locate credentials | AWS profile, environment variables and identity |
| Unauthorized operation | IAM permissions and permission boundaries |
| No matching Ubuntu AMI | Region, Canonical owner ID and filters |
| Availability Zone error | Selected region and available AZs |
| Website timeout | Route table, Internet Gateway, public IP and port 80 |
| Nginx not ready | Wait for cloud-init; inspect instance logs |
| State lock error | Other Terraform operations or stale backend lock |
| Unexpected replacement | Review plan and changed attributes |

## 16. Interview questions

1. What does Terraform manage in this project?
2. Why split network and compute into modules?
3. How is the subnet ID passed to the compute module?
4. Why discover the Ubuntu AMI with a data source?
5. What makes a subnet public?
6. Difference between a route table and security group?
7. Why is SSH not open in this lab?
8. What is EC2 user data?
9. What does `terraform init` do?
10. Difference between `plan` and `apply`?
11. Why protect Terraform state?
12. Do child modules have independent state files?
13. How would you separate dev and production?
14. How would you add a load balancer and multiple instances?
15. How would you implement this in CI/CD?

## 17. Hands-on challenges

**Challenge A — Environment support**
- Deploy dev and test using separate state boundaries.
- Apply distinct resource tags.
- Keep environment-specific inputs separate.

**Challenge B — Add a load balancer**
- Create an Application Load Balancer, target group and listener.
- Register the web server as a target.
- Restrict direct instance ingress to the load balancer.

**Challenge C — CI/CD**
- Store the project in GitHub.
- Run formatting, validation and security checks on pull requests.
- Publish a plan for review.
- Require approval before production apply.

## 18. Official references

- [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)
- [Terraform state](https://developer.hashicorp.com/terraform/language/state)
- [AWS VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS EC2 documentation](https://docs.aws.amazon.com/ec2/)
- [Ubuntu cloud images on AWS](https://cloud-images.ubuntu.com/locator/ec2/)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

## Key takeaways

- Terraform can provision a complete cloud environment from code.
- Modules make infrastructure reusable and maintainable.
- Variables and outputs make configurations flexible and observable.
- Review plans before applying.
- Protect state, credentials and saved plans.
- Security and cost control are part of infrastructure engineering.
- Verify and clean up temporary cloud resources.

**Day 80 complete — Terraform mini project.** You have now completed the Terraform learning track in this 100-day series.

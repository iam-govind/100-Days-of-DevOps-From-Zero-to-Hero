# Day 78/100 — Provisioning Cloud Infrastructure with Terraform

## Learning objectives
By the end of this lesson, you will be able to:
- Explain infrastructure provisioning and the Terraform deployment lifecycle.
- Provision an AWS VPC, public subnet, internet gateway, route table, security group and EC2 instance.
- Review a plan before applying it, verify the deployment, and destroy the lab safely.
- Apply basic security and cost-control practices.

> **Lab scope:** This lesson uses AWS and Terraform. It creates real billable cloud resources. Check current AWS pricing for your selected region and instance type, set a budget alert, and destroy the resources immediately after the lab. Free-tier eligibility is account-, region- and date-dependent; do not assume this lab is free.

## 1. What is cloud infrastructure provisioning?

Cloud infrastructure provisioning is the creation and configuration of cloud resources such as virtual machines, networks, subnets, firewalls, load balancers, storage and databases. Terraform allows us to describe the desired infrastructure in configuration files and provision it through a cloud provider API.

Instead of manually clicking through a cloud console, we define infrastructure as code (IaC), review the proposed changes, and apply them consistently.

## 2. Architecture for this lab

We will create:

| Resource | Purpose |
|---|---|
| VPC (`10.0.0.0/16`) | Isolated virtual network |
| Public subnet (`10.0.1.0/24`) | Subnet for the test VM |
| Internet gateway | Connects the VPC to the internet |
| Route table | Routes internet-bound traffic through the gateway |
| Security group | Controls traffic to the instance |
| EC2 instance | Ubuntu Linux virtual machine |

![AWS Terraform lab architecture](images/aws-terraform-architecture.svg)

The subnet is public because its route table sends internet-bound traffic to an internet gateway. The instance also receives a public IPv4 address. The security group restricts inbound SSH to the public IP/CIDR you provide. For production systems, prefer AWS Systems Manager Session Manager over opening SSH where practical.

## 3. Prerequisites

Install Terraform and AWS CLI, then check:

```bash
terraform version
aws --version
```

Configure credentials using an IAM identity with appropriately scoped permissions:

```bash
aws configure
aws sts get-caller-identity
```

Do not put access keys in `.tf` files, `.tfvars` files, shell scripts committed to Git, or source control. Prefer IAM Identity Center / SSO or another short-lived credential method where available.

You need an AWS region and your current public IPv4 address in CIDR notation, normally `/32`. For example, `203.0.113.10/32` is a documentation-only example, not your actual address.

## 4. Project structure

Create a directory:

```bash
mkdir terraform-aws-web-lab
cd terraform-aws-web-lab
```

Create these files:

```text
terraform-aws-web-lab/
├── versions.tf
├── variables.tf
├── main.tf
├── outputs.tf
└── terraform.tfvars
```

Terraform loads all `.tf` files in the directory as one root module; splitting files is for readability.

## 5. Define Terraform and AWS provider versions

Create `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

The version constraint selects the AWS provider 5.x series. For a new production project, review current provider releases and pin/test an appropriate version. Commit `.terraform.lock.hcl` after initialization so the selected provider package versions are reproducible.

## 6. Define input variables

Create `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS region for the lab"
  type        = string
  default     = "ap-south-1"
}

variable "project_name" {
  description = "Prefix used for resource names"
  type        = string
  default     = "day78-terraform-lab"
}

variable "ssh_allowed_cidr" {
  description = "Your public IPv4 address in CIDR notation, e.g. x.x.x.x/32"
  type        = string

  validation {
    condition     = can(cidrnetmask(var.ssh_allowed_cidr))
    error_message = "Provide a valid IPv4 CIDR, ideally your public IP with /32."
  }
}

variable "instance_type" {
  description = "EC2 instance type for the test VM"
  type        = string
  default     = "t3.micro"
}
```

Create `terraform.tfvars` and replace the example with your actual public IP/CIDR:

```hcl
aws_region       = "ap-south-1"
project_name     = "day78-terraform-lab"
ssh_allowed_cidr = "203.0.113.10/32" # Replace this documentation IP!
instance_type    = "t3.micro"
```

Do not apply until you have replaced the documentation IP with your own public IP. Keep `terraform.tfvars` out of Git if it contains environment-specific or sensitive values.

## 7. Create the AWS infrastructure

Create `main.tf`:

```hcl
# Find a current Canonical Ubuntu 24.04 LTS AMI in the selected region.
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "root-device-type"
    values = ["ebs"]
  }
}

resource "aws_vpc" "lab" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = { Name = "${var.project_name}-vpc" }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.lab.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = { Name = "${var.project_name}-public-subnet" }
}

resource "aws_internet_gateway" "lab" {
  vpc_id = aws_vpc.lab.id
  tags   = { Name = "${var.project_name}-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.lab.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.lab.id
  }

  tags = { Name = "${var.project_name}-public-rt" }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name        = "${var.project_name}-sg"
  description = "Restricted SSH and HTTP access for the lab"
  vpc_id      = aws_vpc.lab.id

  ingress {
    description = "SSH only from the configured public IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.ssh_allowed_cidr]
  }

  ingress {
    description = "HTTP for the test web page"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "${var.project_name}-sg" }
}

resource "aws_instance" "web" {
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.web.id]
  associate_public_ip_address = true

  user_data = <<-USERDATA
              #!/bin/bash
              set -eux
              apt-get update
              apt-get install -y nginx
              systemctl enable nginx
              systemctl start nginx
              echo '<h1>Day 78 - Terraform provisioned this server!</h1>' > /var/www/html/index.html
              USERDATA

  tags = { Name = "${var.project_name}-ubuntu-web" }
}
```

### Understand the dependencies

Terraform infers dependencies from references. For example, the subnet references the VPC ID, so Terraform creates the VPC first. The route table references the internet gateway, and the instance references the subnet and security group.

![Terraform dependency flow](images/terraform-dependency-flow.svg)

### Security notes

- SSH (`22/tcp`) is restricted to the CIDR you configure. Never use `0.0.0.0/0` for SSH.
- HTTP (`80/tcp`) is open to the internet so the demo page can be tested. Remove this rule if you do not need public HTTP access.
- The default security-group egress rule here allows outbound traffic. Tighten it for production according to application requirements.
- No SSH key pair is configured by this example. For administration, consider Systems Manager Session Manager. If you choose SSH, deliberately create/use a key pair and protect the private key.
- `user_data` runs during initial instance boot. Check cloud-init logs if setup fails.

## 8. Export useful outputs

Create `outputs.tf`:

```hcl
output "vpc_id" {
  description = "ID of the lab VPC"
  value       = aws_vpc.lab.id
}

output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}

output "instance_public_ip" {
  description = "Public IPv4 address of the instance"
  value       = aws_instance.web.public_ip
}

output "website_url" {
  description = "HTTP URL for the test page"
  value       = "http://${aws_instance.web.public_ip}"
}
```

## 9. Initialize, validate and plan

Run these commands from the project directory:

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
```

What they do:

| Command | Purpose |
|---|---|
| `terraform fmt` | Formats configuration |
| `terraform init` | Initializes the directory and downloads providers |
| `terraform validate` | Checks configuration syntax and consistency |
| `terraform plan` | Previews proposed infrastructure changes |
| `-out=tfplan` | Saves the reviewed plan for applying |

Read the plan carefully. Confirm the region, instance type, network ranges, ingress CIDRs and resources. A plan is not a cost estimate and does not guarantee zero charges.

## 10. Apply the configuration

Only after reviewing the plan:

```bash
terraform apply tfplan
```

Terraform calls AWS APIs and creates the resources. Save the output values. If the apply fails partway through, inspect the error and run `terraform plan` again after fixing the cause; Terraform state tracks resources successfully created.

![Terraform deployment lifecycle](images/terraform-deployment-lifecycle.svg)

## 11. Verify the deployment

Display the outputs:

```bash
terraform output
terraform output -raw instance_public_ip
terraform output -raw website_url
```

Check the EC2 instance using AWS CLI:

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=day78-terraform-lab-ubuntu-web" \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' \
  --output table
```

Open the `website_url` output in a browser. It may take a few minutes for the instance boot process and Nginx installation to finish. If it does not respond, check the instance state, subnet route, internet gateway attachment, public IP, security-group HTTP rule, network ACLs and cloud-init logs.

## 12. Make a change and observe Terraform

Change the `project_name` or add a tag to the EC2 instance, then run:

```bash
terraform plan
```

Observe the proposed change. Apply only after reviewing it:

```bash
terraform apply
```

This demonstrates the declarative workflow: describe the desired state, inspect the difference, then apply.

## 13. Clean up — destroy the lab

This lab creates real AWS resources. When finished, remove them:

```bash
terraform destroy
```

Review the destroy plan and confirm. Then verify in the AWS console or CLI that the instance, VPC and associated resources are gone. Check the billing console for any remaining charges or unrelated resources. Deleting the EC2 instance does not necessarily remove separately created resources outside this Terraform configuration.

## 14. Common troubleshooting

| Problem | Likely cause | What to check |
|---|---|---|
| `NoCredentialProviders` / credentials error | Credentials missing or expired | `aws sts get-caller-identity`; refresh SSO/session credentials |
| `UnauthorizedOperation` | IAM permissions insufficient | Review the exact denied action and least-privilege policy |
| No matching AMI | AMI filter/region mismatch | Check Canonical owner, image name and selected region |
| SSH timeout | Wrong CIDR, route, public IP or SSH not configured | Check security group, route table, instance status and access method |
| HTTP page unavailable | User data still running or port 80 blocked | Check instance status, security group and cloud-init logs |
| `InvalidParameter` for instance type | Type unavailable in region/AZ or unsupported | Choose an available type and re-plan |
| Resource already exists / name conflict | Naming collision or resources created outside state | Inspect AWS and Terraform state before importing or changing names |
| Apply partially failed | One or more API operations failed | Read the error, fix the cause, then run a fresh plan |

Useful checks:

```bash
terraform state list
terraform show
aws ec2 describe-instances --region ap-south-1
```

On Ubuntu, cloud-init logs commonly help diagnose user-data failures:

```bash
sudo cloud-init status --long
sudo tail -n 100 /var/log/cloud-init-output.log
```

## 15. Production best practices

1. Use remote state with access controls, encryption and locking for team workflows.
2. Separate development, test and production state and deployment permissions.
3. Use least-privilege IAM roles and short-lived credentials.
4. Review every plan before applying; protect production applies with approvals.
5. Pin provider versions and commit `.terraform.lock.hcl`.
6. Keep secrets out of source control and Terraform configuration. Remember that sensitive values can still be stored in state.
7. Use private subnets for workloads that do not need direct inbound internet access.
8. Prefer Systems Manager Session Manager or a controlled access path over public SSH.
9. Add cost tags, budget alerts, monitoring, backups and policy checks.
10. Use reusable modules after the infrastructure design is understood and tested.
11. Run `terraform fmt`, `validate`, security scanning and plan review in CI.
12. Never delete or manually edit production state as a troubleshooting shortcut.

## 16. Interview questions and answers

**1. What is infrastructure provisioning?**  
Creating and configuring infrastructure resources such as networks, compute, storage and security controls.

**2. What is the benefit of Terraform for provisioning?**  
It defines infrastructure declaratively, supports repeatable changes and provides a reviewable plan.

**3. What is a VPC?**  
An isolated virtual network in AWS where you define IP ranges, subnets, routing and connectivity.

**4. What makes a subnet public?**  
A route table associated with the subnet has a route to an internet gateway. Instances also need suitable addressing and security rules for internet communication.

**5. What is an internet gateway?**  
A horizontally scaled, redundant VPC component that enables internet connectivity for eligible resources through routing.

**6. What is a security group?**  
A stateful virtual firewall associated with network interfaces or instances.

**7. What is a Terraform data source?**  
A way to query information about an existing object, such as finding an appropriate AMI.

**8. What is the difference between a resource and a data source?**  
A resource manages an object; a data source reads information about an object.

**9. What does `terraform plan` do?**  
It calculates and displays the changes Terraform proposes to make.

**10. Does `terraform apply` always create everything from scratch?**  
No. Terraform compares configuration, state and observed remote objects to determine required changes.

**11. What is user data in EC2?**  
A bootstrap mechanism commonly used to run initial setup commands when an instance launches.

**12. Why restrict SSH to a `/32` CIDR?**  
It limits inbound SSH to one IPv4 address instead of exposing the port to the entire internet.

**13. What is Terraform state?**  
The mapping Terraform maintains between configuration addresses and real infrastructure objects, along with tracked attributes.

**14. How do you remove lab infrastructure?**  
Use `terraform destroy` from the correct configuration and review the proposed deletions before confirming.

**15. Why is a successful plan not a cost guarantee?**  
Terraform plans infrastructure changes, not a complete bill. Pricing depends on resource usage, region, data transfer, storage and account-specific pricing.

## 17. Hands-on challenge

Try these tasks after completing the main lab:

- Add a `Name` and `Environment` tag to every resource.
- Change the VPC CIDR to `10.20.0.0/16` and adjust the subnet to `10.20.1.0/24`.
- Add an output for the selected Ubuntu AMI ID.
- Remove HTTP ingress and observe the plan.
- Research how to replace public SSH with AWS Systems Manager Session Manager.
- Create a second subnet and compare its route table with the public subnet.

Do not leave challenge resources running when you finish. Run and review `terraform destroy`.

## 18. Official documentation

- [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform language documentation](https://developer.hashicorp.com/terraform/language)
- [AWS VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon EC2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS pricing](https://aws.amazon.com/pricing/)

## Key takeaways

- Terraform can provision complete cloud environments, not just individual resources.
- Resource references create an implicit dependency graph.
- A public subnet requires correct routing; a public IP alone is not enough.
- Security groups should allow only the traffic the workload needs.
- Always inspect the plan before applying and destroy temporary lab infrastructure afterwards.

**Next lesson: Day 79/100 — Terraform Best Practices.**

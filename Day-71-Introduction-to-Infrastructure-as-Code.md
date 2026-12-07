# Day 71/100 — Introduction to Infrastructure as Code (IaC)

## Learning objectives
Understand IaC, why DevOps teams use it, declarative vs imperative approaches, popular tools, configuration drift, and how Terraform fits into the workflow.

## 1. What is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of provisioning and managing infrastructure through machine-readable definition files rather than configuring every resource manually.

Infrastructure includes virtual machines, networks, subnets, firewalls, load balancers, databases, storage, Kubernetes clusters, DNS records, IAM roles and policies.

Instead of creating each resource manually through a cloud console, engineers describe the desired infrastructure in code and use an IaC tool to create or update it.

**Manual approach:** Log in to a cloud console, select a VM image, configure CPU and memory, networking, storage and security rules, create the VM, then repeat for each environment.

**IaC approach:** Write an infrastructure definition, store it in Git, validate it, review the proposed changes, apply it and verify the resources.

## 2. Why do we need IaC?

Imagine an organization maintaining development, testing and production environments. Each requires VMs, networks, load balancers, databases and storage. Manual creation is slow and can lead to configuration differences.

Common problems:
- Human errors and inconsistent settings
- Configuration drift
- Repetitive manual work
- Slow provisioning
- Difficult disaster recovery
- Limited auditability
- Dependency on individual engineers
- Difficult collaboration and change review

IaC makes infrastructure definitions repeatable, reviewable and version-controlled.

## 3. How IaC works

![Infrastructure as Code workflow](images/workflow.svg)

1. **Write:** Define infrastructure in code.
2. **Version:** Store code in Git.
3. **Validate:** Check syntax and configuration.
4. **Plan:** Review proposed infrastructure changes.
5. **Review:** Have changes inspected and approved.
6. **Apply:** Provision or modify resources.
7. **Verify:** Confirm resources and application behavior.
8. **Maintain:** Update code as requirements evolve.

The exact workflow depends on the tool and team's release process.

## 4. Types of Infrastructure as Code

### Declarative approach
You describe **what the desired infrastructure should look like**. The tool determines the actions needed to reach that state.

Illustrative HCL-like example:

```hcl
resource "example_server" "web" {
  name = "web-server"
  size = "small"
}
```

You describe the desired resource; the IaC engine determines how to create or update it. Terraform is primarily declarative.

### Imperative approach
You define **the sequence of steps** required to create or configure infrastructure.

```bash
create-server web-server
attach-network web-server
configure-firewall web-server
start-server web-server
```

This illustrates a command-by-command workflow. Shell and automation scripts commonly use imperative patterns.

![Declarative versus imperative approaches](images/approaches.svg)

| Declarative | Imperative |
|---|---|
| Defines desired state | Defines sequence of actions |
| Tool determines required changes | User specifies actions |
| Focuses on final result | Focuses on execution steps |
| Example: Terraform | Example: shell scripts |

These are conceptual distinctions; real tools may combine aspects of both approaches.

## 5. Popular IaC tools

- **Terraform:** Multi-platform IaC tool using HCL and providers to manage resources across cloud platforms and other services.
- **AWS CloudFormation:** AWS-native service for provisioning AWS resources using templates.
- **Azure Bicep:** Declarative language for deploying Azure resources; it compiles to ARM templates.
- **Pulumi:** Infrastructure platform using supported general-purpose programming languages.
- **Ansible:** Primarily configuration management, application deployment and IT automation; it can also provision some infrastructure.

## 6. Terraform vs Ansible

| Terraform | Ansible |
|---|---|
| Primarily provisions infrastructure | Primarily configures systems and automates tasks |
| Declarative resource definitions | Task-based playbooks |
| Tracks managed resources using state | Does not use Terraform-style resource state |
| Creates VMs, networks and cloud resources | Installs packages, configures services and deploys applications |
| Uses providers | Uses modules and collections |

**Real-world example:**
1. Terraform creates an Azure VM.
2. Terraform creates its network and security configuration.
3. Ansible connects to the VM.
4. Ansible installs Docker.
5. Ansible configures the application environment.
6. A CI/CD pipeline deploys the application.

These tools complement each other.

## 7. Benefits of IaC

1. **Automation:** Reduce repetitive manual infrastructure work.
2. **Consistency:** Reuse definitions across environments.
3. **Version control:** Track changes using Git.
4. **Repeatability:** Recreate supported infrastructure from maintained code.
5. **Faster provisioning:** Create environments more efficiently.
6. **Collaboration:** Review and approve infrastructure changes.
7. **Disaster recovery:** Rebuild supported resources using code and recovery procedures.
8. **Auditability:** Trace changes through version-control and deployment records.

IaC alone does not guarantee security, availability or disaster recovery. Those outcomes depend on sound design, testing, backups, access controls and operational practices.

## 8. What is configuration drift?

Configuration drift occurs when actual infrastructure differs from the intended configuration.

Example:
- Terraform code defines a VM with a small size.
- Someone manually changes the VM size in the cloud console.
- The actual environment no longer matches the code.

![Configuration drift](images/drift.svg)

Terraform can detect many differences between configuration, state and real infrastructure during planning. Detection depends on provider behavior and available resource attributes. Review plans carefully; do not blindly apply changes to production.

## 9. What is Terraform?

Terraform is an Infrastructure as Code tool developed by HashiCorp. It allows engineers to define, provision and manage infrastructure using configuration files written in **HashiCorp Configuration Language (HCL)**.

Terraform communicates with platforms through **providers**, such as AWS, AzureRM, Google Cloud, Kubernetes and GitHub.

A typical workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

We will study each command in upcoming lessons.

## 10. Practical demonstration: IaC thinking

Manual process:

```text
Login to cloud console
       |
       v
Create virtual network
       |
       v
Create subnet
       |
       v
Create security rules
       |
       v
Create virtual machine
       |
       v
Configure storage
```

IaC process:

```text
Infrastructure configuration
          |
          v
        Git repo
          |
          v
    Validate and Plan
          |
          v
        Review
          |
          v
        Apply
          |
          v
  Infrastructure created
```

The infrastructure definition becomes a reusable, reviewable artifact.

## 11. Hands-on exercise: create your first IaC repository

This exercise does not create cloud resources. It prepares a repository for the Terraform lessons.

```bash
mkdir day71-iac-introduction
cd day71-iac-introduction

mkdir docs examples
touch README.md
touch docs/iac-notes.md
touch examples/README.md

git init
git status
```

Add this content to `README.md`:

```markdown
# Day 71 — Introduction to Infrastructure as Code

## Objective
Learn the principles of Infrastructure as Code and prepare for Terraform.

## Topics
- What is IaC?
- Declarative vs imperative
- IaC tools
- Terraform vs Ansible
- Configuration drift

## Next
Day 72 — Introduction to Terraform
```

Commit:

```bash
git add .
git commit -m "Day 71: introduction to infrastructure as code"
```

If Git asks for your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use your own Git identity values. Never commit credentials or access tokens.

## 12. Real-world DevOps scenario

A company has separate AWS development, testing and production environments. The team provisions resources manually. Over time, the environments become inconsistent, and recreating an environment after a failure takes too long.

An IaC improvement:
1. Define networks, subnets, security rules and compute resources as code.
2. Store definitions in Git.
3. Review infrastructure changes through pull requests.
4. Run validation and planning in a CI pipeline.
5. Require appropriate approval before production changes.
6. Monitor for drift and investigate unexpected changes.
7. Protect state, credentials and recovery procedures.

This creates a more controlled and repeatable infrastructure lifecycle.

## 13. Production best practices

1. Store IaC in version control.
2. Use pull requests and peer reviews.
3. Separate environments and use clear variable/configuration boundaries.
4. Never hardcode credentials in source files.
5. Protect Terraform state; it can contain sensitive values.
6. Use remote state with appropriate access controls and locking for team workflows.
7. Restrict who can plan and apply production changes.
8. Review plans before applying.
9. Test changes in lower environments first.
10. Pin and manage provider and module versions deliberately.
11. Use reusable modules for consistent patterns.
12. Document ownership, dependencies and recovery procedures.
13. Detect and investigate configuration drift.
14. Avoid untracked manual changes to managed infrastructure.

## 14. Interview questions and answers

**1. What is Infrastructure as Code?**  
The practice of defining and managing infrastructure through machine-readable files instead of manual configuration.

**2. Why is IaC important in DevOps?**  
It makes provisioning more repeatable, reviewable, consistent and automatable.

**3. Declarative vs imperative IaC?**  
Declarative describes the desired final state; imperative describes the steps to execute.

**4. Name some IaC tools.**  
Terraform, AWS CloudFormation, Azure Bicep and Pulumi. Ansible is commonly used for configuration management and automation and can also provision some infrastructure.

**5. What is Terraform?**  
An IaC tool using HCL configuration and providers to manage infrastructure resources.

**6. What is configuration drift?**  
The difference between intended configuration and actual infrastructure.

**7. Terraform vs Ansible?**  
Terraform commonly provisions and manages infrastructure resources; Ansible commonly configures systems and automates tasks.

**8. What is declarative configuration?**  
Configuration that describes the desired end state rather than listing every action needed to reach it.

**9. Why store IaC in Git?**  
Git provides change history, collaboration, review, branching and traceability.

**10. Does IaC automatically make infrastructure secure?**  
No. Security requires sound architecture, least privilege, secret management, reviews, patching and monitoring.

**11. What is the benefit of reusable infrastructure code?**  
It helps teams apply consistent patterns and reduces duplicated configuration.

**12. What should be reviewed before applying infrastructure changes?**  
The plan, resource replacements/deletions, security implications, cost impact, dependencies and target environment.

## 15. Hands-on challenge

1. Explain IaC in your own words.
2. List five infrastructure resources that can be managed using IaC.
3. Explain declarative vs imperative with your own examples.
4. Compare Terraform and Ansible.
5. Explain configuration drift using an AWS or Azure example.
6. Create the `day71-iac-introduction` Git repository.
7. Add your notes and commit them.
8. Explain how you would introduce peer review before a production infrastructure change.

## 16. Key takeaways

- IaC means managing infrastructure through code.
- Declarative tools describe the desired state.
- Terraform is a widely used multi-platform IaC tool.
- Ansible commonly complements Terraform by configuring systems.
- Git makes infrastructure changes reviewable and traceable.
- Configuration drift occurs when real infrastructure differs from intended configuration.
- State, credentials and production approvals need careful protection.

## 17. Official documentation

- Terraform documentation: https://developer.hashicorp.com/terraform/docs
- Terraform introduction: https://developer.hashicorp.com/terraform/intro
- AWS CloudFormation: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
- Azure Bicep: https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview
- Pulumi documentation: https://www.pulumi.com/docs/
- Ansible documentation: https://docs.ansible.com/

---

**100 Days of DevOps — Day 71/100**

Next: **Day 72 — Introduction to Terraform**

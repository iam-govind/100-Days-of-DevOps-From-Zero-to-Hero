# Day 75/100 — Terraform State Management

## Learning objectives
Understand Terraform state, local and remote backends, state locking, drift, state commands, backups and safe state operations.

## 1. What is Terraform State?
Terraform State is a record Terraform maintains about the infrastructure resources it manages. By default, it is stored in `terraform.tfstate`.

State helps Terraform map configuration addresses to real infrastructure objects, record identifiers and attributes, and determine what changes are needed.

Example:
```hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```
After creation, Terraform records information about the managed instance. The AMI value above is illustrative, not deployable.

State is not an infrastructure backup. It is Terraform's record of managed resources and their attributes.

## 2. Why state is required
State helps Terraform understand which real-world resources correspond to declared resources, what identifiers they have, and what changes may be needed.

| Without state | With state |
|---|---|
| Harder to track resources | Resources are tracked |
| Difficult to map code to real objects | Addresses map to objects |
| Lifecycle management is harder | Terraform can manage changes |
| Separate team copies can diverge | Remote state supports shared workflows |

## 3. How Terraform state works

![Terraform state workflow](images/state-workflow.svg)

1. Write Terraform configuration.
2. Terraform reads current state.
3. During planning, Terraform refreshes or checks managed resource information.
4. It compares desired configuration with recorded and observed information.
5. Terraform creates an execution plan.
6. You review and apply changes.
7. Terraform updates the state snapshot.

Manual changes to cloud resources can be detected by a subsequent plan, depending on provider behaviour and what Terraform can observe.

## 4. What does a state file contain?
After `terraform apply`, the default local backend creates `terraform.tfstate`.

Inspect it:
```bash
cat terraform.tfstate
terraform show
```

Simplified illustrative structure:
```json
{
  "version": 4,
  "terraform_version": "1.x",
  "serial": 1,
  "lineage": "example-lineage-id",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "local_file",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/hashicorp/local\"]"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `version` | State format version |
| `terraform_version` | Terraform version associated with state |
| `serial` | State snapshot sequence |
| `lineage` | State lineage identifier |
| `outputs` | Recorded outputs |
| `resources` | Managed resource records |

Actual structure varies by Terraform version and provider.

**Security:** State can contain passwords, tokens and other sensitive values. Treat it as sensitive even if variables are marked `sensitive`.

## 5. Local state vs remote state

### Local state
By default, state is stored in the working directory.

```text
terraform-project/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── terraform.tfstate
```

Advantages: simple, no remote setup, suitable for learning and individual experiments.

Disadvantages: difficult to share safely, can be lost with the machine, and separate copies can diverge.

### Remote state
Remote state is stored in a configured backend.

![Local versus remote state](images/local-remote-state.svg)

Examples include Amazon S3, Azure Storage, Google Cloud Storage and HCP Terraform. Remote state supports shared workflows and may support locking, versioning and recovery depending on backend configuration.

For production, use a secured remote backend with encryption, restricted access, backups/versioning and locking where supported.

## 6. What is a Terraform backend?
A backend determines where Terraform stores state and how state operations are handled. The default local backend stores state in the working directory.

Simplified S3 example:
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
This assumes the bucket exists and the Terraform identity has required permissions. `use_lockfile` enables S3 lock-file-based locking. For real use, configure bucket versioning, encryption, restricted IAM permissions and recovery. Do not store credentials in backend configuration.

Documentation: https://developer.hashicorp.com/terraform/language/backend/s3

## 7. What is state locking?
State locking helps prevent concurrent state-changing operations from modifying the same state simultaneously when the backend supports it.

![State locking flow](images/state-locking.svg)

1. Engineer A starts a state-changing operation.
2. Terraform acquires a lock.
3. Engineer B tries an operation requiring the same lock.
4. B waits or receives a lock error.
5. A completes the operation.
6. Terraform releases the lock.
7. B can proceed.

Not all backends support locking. Check backend documentation. Never force-unlock simply because a lock is reported. Verify no legitimate operation is running. Use `terraform force-unlock` only when a lock is confirmed stale and you understand the consequences.

## 8. Important Terraform state commands

| Command | Purpose |
|---|---|
| `terraform state list` | Lists managed resources |
| `terraform state show` | Displays one resource's state |
| `terraform state mv` | Moves a resource address |
| `terraform state rm` | Removes tracking without destroying the object |
| `terraform state pull` | Retrieves the current state snapshot |
| `terraform state push` | Writes a state snapshot, subject to safety checks |
| `terraform show` | Displays state or a saved plan |
| `terraform plan -refresh-only` | Previews state refresh changes |

List:
```bash
terraform state list
```
Example:
```text
local_file.topic_files["docker"]
local_file.topic_files["kubernetes"]
local_file.topic_files["linux"]
```

Inspect:
```bash
terraform state show 'local_file.topic_files["linux"]'
```

Move an address after a resource rename:
```bash
terraform state mv local_file.notes local_file.devops_notes
```
This changes the address recorded in state, not the underlying object. A Terraform `moved` block is another maintainable refactoring option.

Remove a resource from state:
```bash
terraform state rm local_file.notes
```
This removes the tracking entry, not the actual file or infrastructure. If it remains in configuration, a later plan may propose creating it again.

Pull:
```bash
terraform state pull
```
This prints the current snapshot. Output may contain secrets.

Push:
```bash
terraform state push state-backup.tfstate
```
This writes a snapshot subject to Terraform safety checks. Do not experiment against production state.

## 9. What is Terraform state drift?
Drift occurs when real infrastructure changes outside Terraform's normal configuration and state-management workflow.

Examples:
- Manual changes in a cloud portal.
- Changes using CLI tools.
- Another automation system modifies resources.
- Emergency production fixes.
- Changes made by another team.

Detect drift:
```bash
terraform plan -refresh-only
```
This previews updates to recorded state based on observed infrastructure, without proposing normal configuration-driven resource changes.

To record refreshed information:
```bash
terraform apply -refresh-only
terraform plan
```

Refresh-only does not make infrastructure match configuration. It updates state to reflect what Terraform observes. To correct drift, decide whether to revert the manual change or update configuration to reflect the intended value.

## 10. State backup and recovery
For local state:
```bash
cp terraform.tfstate terraform.tfstate.backup
ls -l terraform.tfstate*
```

For remote state:
- Enable backend versioning where available.
- Restrict access to state objects.
- Establish backup and restore procedures.
- Test recovery.
- Audit state access and changes.

Do not manually edit production state unless following a carefully reviewed recovery or migration procedure. Prefer Terraform state commands and supported migration workflows.

## 11. Hands-on lab — understand Terraform state
This lab uses the Local provider and creates local files only. No cloud account or paid resources are required.

### Step 1 — Create project
```bash
mkdir terraform-day75
cd terraform-day75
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
  content  = "Linux is important for DevOps"
}

resource "local_file" "docker" {
  filename = "${path.module}/docker.txt"
  content  = "Docker packages applications"
}

resource "local_file" "kubernetes" {
  filename = "${path.module}/kubernetes.txt"
  content  = "Kubernetes orchestrates containers"
}
```

### Step 3 — Initialize and validate
```bash
terraform init
terraform fmt
terraform validate
```
Expected:
```text
Success! The configuration is valid.
```

### Step 4 — Create resources
```bash
terraform plan
terraform apply
```
Confirm with `yes`.

### Step 5 — Inspect state
```bash
terraform state list
terraform state show local_file.linux
```
Expected addresses:
```text
local_file.docker
local_file.kubernetes
local_file.linux
```

### Step 6 — Inspect state file
```bash
cat terraform.tfstate
```
If `jq` is installed:
```bash
jq . terraform.tfstate
```

### Step 7 — Back up state
```bash
cp terraform.tfstate terraform.tfstate.backup
ls -l terraform.tfstate*
```

### Step 8 — Change configuration
Change the Linux content:
```hcl
content = "Linux is the foundation of DevOps and Cloud"
```
Then:
```bash
terraform plan
terraform apply
```

### Step 9 — Inspect state again
```bash
terraform state list
terraform state show local_file.linux
```

### Step 10 — Experiment with state removal
Only in this disposable lab:
```bash
terraform state rm local_file.linux
terraform state list
ls -l linux.txt
```
The file should still exist although its state entry has been removed.

Restore tracking by importing:
```bash
terraform import local_file.linux "$(pwd)/linux.txt"
```
The Local provider supports importing an existing local file using its path as the import ID. Check provider documentation for import requirements.

Verify:
```bash
terraform state list
```

### Step 11 — Clean up
```bash
terraform destroy
```
Review and confirm with `yes`. The managed files should be removed.

## 12. Real-world DevOps team workflow
Separate local state copies can diverge and cause conflicting operations. A shared workflow:
1. Engineers update Terraform code in Git.
2. A pull request is created.
3. CI validates Terraform.
4. Terraform generates a plan.
5. The team reviews and approves the plan.
6. An authorised pipeline applies changes.
7. Terraform updates remote state.
8. Other engineers work from shared state.

Use separate state boundaries for independent environments and projects. Do not casually share one state file across unrelated teams.

## 13. Production best practices
1. Use remote state for team-managed infrastructure.
2. Enable locking where supported.
3. Enable backend versioning and recovery mechanisms.
4. Encrypt state at rest and protect it in transit.
5. Restrict state access with least-privilege permissions.
6. Never commit `terraform.tfstate` to Git.
7. Never expose state in public CI logs or shared folders.
8. Back up state before migrations and risky operations.
9. Avoid manual state-file editing.
10. Investigate drift rather than blindly applying changes.
11. Use separate state for independent environments and projects.
12. Document recovery and ownership procedures.

Example `.gitignore`:
```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```
Commit `.terraform.lock.hcl` to Git. Do not ignore it. Do not blindly ignore all `.tfvars` if your team intentionally versions non-sensitive environment configuration.

## 14. Troubleshooting

| Problem | Possible reason | What to check |
|---|---|---|
| State file missing | Wrong directory or backend | Check working directory and backend |
| State lock error | Another operation running | Check active operations |
| State differs from infrastructure | Manual changes or drift | Run refresh-only plan |
| Resource already exists | Resource not tracked | Investigate import |
| State push rejected | Lineage or serial mismatch | Investigate state history |
| State contains secrets | Sensitive values stored | Restrict access and secure backend |
| Resource unexpectedly recreated | Configuration or address changed | Review plan and resource address |
| Remote access denied | Missing backend permissions | Review IAM/storage policies |

Useful:
```bash
terraform state list
terraform state show RESOURCE_ADDRESS
terraform state pull
terraform plan
terraform plan -refresh-only
terraform validate
terraform show
```

## 15. Interview questions and answers

**1. What is Terraform State?** A record of resources Terraform manages and the information used to map configuration to real infrastructure.

**2. Why is state required?** It helps Terraform track managed resources, compare infrastructure information and determine changes.

**3. Default state filename?** `terraform.tfstate`.

**4. Local vs remote state?** Local is stored in the working directory; remote is stored in a configured backend for shared workflows.

**5. What is a backend?** It determines where Terraform stores and manages state.

**6. What is state locking?** It prevents concurrent state-changing operations from modifying the same state simultaneously when supported.

**7. What is drift?** Actual infrastructure changing outside Terraform's normal configuration and state workflow.

**8. What does `terraform state list` do?** Lists resource addresses recorded in state.

**9. What does `terraform state rm` do?** Removes a resource from state without destroying the object.

**10. What does `terraform state mv` do?** Moves a resource address in state.

**11. What does `terraform state pull` do?** Retrieves the current state snapshot.

**12. Why not commit state to Git?** It can contain sensitive information and infrastructure details.

**13. Refresh-only plan vs apply?** Plan previews state refresh changes; apply performs the refresh and updates state.

**14. How do you protect production state?** Secure remote storage, encryption, access controls, locking where supported, versioning and tested recovery.

**15. What if state is lost?** Infrastructure may still exist, but Terraform loses its normal tracking record. Recover a backup or carefully reconstruct tracking through import and reconciliation.

## 16. Hands-on challenge
1. Create three local files using Terraform.
2. Apply and inspect state.
3. Inspect one resource using `terraform state show`.
4. Back up the state file.
5. Change a resource and inspect the plan.
6. Experiment with `terraform state rm`.
7. Verify the actual file still exists.
8. Restore tracking with `terraform import`.
9. Destroy the resources after verification.

**Bonus:** Research an S3 remote backend with locking and versioning. You do not need to create AWS resources for this lab.

## 17. Official documentation
- State: https://developer.hashicorp.com/terraform/language/state
- State commands: https://developer.hashicorp.com/terraform/cli/commands/state
- Backends: https://developer.hashicorp.com/terraform/language/backend
- State locking: https://developer.hashicorp.com/terraform/language/state/locking
- Plan and refresh-only: https://developer.hashicorp.com/terraform/cli/commands/plan
- S3 backend: https://developer.hashicorp.com/terraform/language/backend/s3

## Key takeaways
- Terraform State tracks resources managed by Terraform.
- The default state file is `terraform.tfstate`.
- Remote state supports team collaboration.
- State locking helps prevent concurrent modifications.
- Drift occurs when infrastructure changes outside the normal Terraform workflow.
- `terraform state` commands help manage resource tracking.
- `terraform state rm` does not destroy the actual resource.
- State files must be protected because they may contain secrets.

**Next lesson: Day 76/100 — Terraform Outputs.**

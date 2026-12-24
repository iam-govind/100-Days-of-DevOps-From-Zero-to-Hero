# Day 81/100 — Introduction to Ansible

## Objective
Learn configuration management, Ansible architecture, agentless automation, installation, SSH connectivity, inventory and ad-hoc commands.

## 1. What is Ansible?
Ansible is an open-source automation engine used for configuration management, application deployment, orchestration and routine IT operations. It uses readable YAML playbooks to describe tasks for managed machines.

Example: Instead of manually logging in to 30 Ubuntu servers to install Git and Nginx, define the work once and execute it against an inventory group.

## 2. Why Ansible?
| Operational challenge | Ansible benefit |
|---|---|
| Manual server configuration | Repeatable automation |
| Inconsistent environments | Standardized desired configuration |
| Repeated package installation | Reusable tasks and playbooks |
| Slow application deployment | Automated deployment |
| Many servers to manage | Centralized execution |

## 3. Terraform vs Ansible
| Feature | Terraform | Ansible |
|---|---|---|
| Primary use | Infrastructure provisioning | Configuration management and automation |
| Language | HCL | YAML |
| Typical work | Create VPC, EC2, storage | Install packages, configure services |
| State | Maintains infrastructure state | No Terraform-like resource state |
| Relationship | Creates the machine | Configures the machine |

They complement each other: Terraform can create an EC2 instance, then Ansible can configure its operating system and application.

## 4. Ansible architecture
![Ansible architecture](images/ansible-architecture.svg)

- **Control node:** Machine where Ansible is installed and commands are run.
- **Managed nodes:** Machines Ansible configures.
- **Inventory:** Hosts and groups Ansible can target.
- **Modules:** Units of work, such as `ping`, `apt`, `copy`, `service` and `user`.
- **Playbooks:** YAML files containing plays and tasks.
- **Plugins:** Extend inventory, connection, callback and other capabilities.

For typical Linux management, Ansible connects over SSH and does not require a persistent agent on each managed node. Most POSIX modules require a suitable Python interpreter on the managed host.

## 5. How Ansible works
![Ansible workflow](images/ansible-automation-flow.svg)

1. Engineer writes a playbook or ad-hoc command.
2. Ansible reads inventory and selects hosts.
3. Ansible connects to managed nodes, typically over SSH.
4. Modules perform the requested operations.
5. Ansible reports success, changes or failures.

## 6. Install Ansible

### Ubuntu control node
```bash
sudo apt update
sudo apt install -y software-properties-common
sudo apt install -y ansible
ansible --version
```

### macOS with Homebrew
```bash
brew update
brew install ansible
ansible --version
```

Package availability and versions vary by OS. For production, use a controlled installation source or Python environment and pin tested Ansible and collection versions.

## 7. Prepare Ubuntu managed nodes
Use one or two Ubuntu Server VMs. Your control node must be able to reach them over the network.

On each managed node:
```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
ip addr
```

Record the correct reachable IP address. In Parallels, select a network mode that permits the control node to reach the guest VM.

## 8. Configure SSH key authentication
On the control node:
```bash
ssh-keygen -t ed25519 -C "ansible-lab"
```

Copy the public key to the managed host:
```bash
ssh-copy-id ubuntu@192.168.1.50
```

Replace username and IP with your actual values. Test:
```bash
ssh ubuntu@192.168.1.50
exit
```

Keep the private key on the control node. Never commit it to Git or copy it to managed hosts. Use a dedicated automation account with appropriately restricted privileges.

## 9. Create an inventory
Create a project and inventory:
```bash
mkdir ansible-day81
cd ansible-day81
```

`inventory.ini`:
```ini
[web]
web1 ansible_host=192.168.1.50 ansible_user=ubuntu
web2 ansible_host=192.168.1.51 ansible_user=ubuntu
```

If you only have one VM, remove the `web2` line. Check inventory:
```bash
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --graph
```

Expected graph shape:
```text
@all:
  |--@ungrouped:
  |--@web:
     |--web1
     |--web2
```

The actual hosts depend on your inventory.

## 10. First Ansible command — ping
```bash
ansible -i inventory.ini web -m ansible.builtin.ping
```

Expected output includes:
```text
web1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

The Ansible ping module is not an ICMP network ping. It tests Ansible connectivity and the ability to execute the module on the managed host.

## 11. Understand ad-hoc commands
General syntax:
```bash
ansible <host-pattern> -m <module> -a "<arguments>"
```

| Option | Meaning |
|---|---|
| `-i` | Inventory path |
| `web` | Host pattern or group |
| `-m` | Module |
| `-a` | Module arguments |
| `-b` | Become / privilege escalation |
| `-K` | Prompt for become password |
| `-v` | Increase verbosity |

### Practical commands
Hostname:
```bash
ansible -i inventory.ini web -m ansible.builtin.command -a "hostname"
```

Uptime:
```bash
ansible -i inventory.ini web -m ansible.builtin.command -a "uptime"
```

Disk:
```bash
ansible -i inventory.ini web -m ansible.builtin.command -a "df -h"
```

Memory:
```bash
ansible -i inventory.ini web -m ansible.builtin.command -a "free -m"
```

Gather system facts:
```bash
ansible -i inventory.ini web -m ansible.builtin.setup
```

The setup module gathers operating system, memory, processor and network facts.

## 12. Install Git using Ansible
```bash
ansible -i inventory.ini web \
  -b -m ansible.builtin.apt \
  -a "name=git state=present update_cache=yes"
```

`-b` requests privilege escalation. The remote user must have sudo permissions. If sudo prompts for a password, add `-K`.

Verify:
```bash
ansible -i inventory.ini web \
  -m ansible.builtin.command -a "git --version"
```

## 13. Useful commands
```bash
ansible --version
ansible-inventory -i inventory.ini --graph
ansible -i inventory.ini all -m ansible.builtin.ping
ansible -i inventory.ini all -m ansible.builtin.setup
ansible -i inventory.ini web -m ansible.builtin.command -a "uptime"
ansible-config dump --only-changed
```

## 14. Troubleshooting
| Problem | What to check |
|---|---|
| UNREACHABLE | IP, routing, firewall and SSH service |
| Permission denied | SSH username, public key and key selection |
| sudo failure | `become`, sudo policy and `-K` if needed |
| Python interpreter error | Python installed on managed host |
| No hosts matched | Inventory path, group name and syntax |
| Connection timeout | Firewall, route and SSH port 22 |
| Host key warning | Verify host identity before updating known_hosts |

Debug:
```bash
ansible -i inventory.ini web -m ansible.builtin.ping -vvv
```

Do not routinely disable host-key checking to bypass warnings. Verify server fingerprints and manage `known_hosts` securely.

## 15. Hands-on challenge
- [ ] Install Ansible on the control node.
- [ ] Prepare one or two Ubuntu managed VMs.
- [ ] Enable SSH and configure key authentication.
- [ ] Create `inventory.ini`.
- [ ] Run the Ansible ping module.
- [ ] Retrieve hostname, uptime, disk and memory.
- [ ] Gather system facts.
- [ ] Install Git using the Ansible apt module.
- [ ] Verify the Git installation.

## 16. Interview questions
1. What is Ansible?
2. What is configuration management?
3. What does agentless automation mean?
4. What is a control node?
5. What is a managed node?
6. What is an inventory?
7. What is an Ansible module?
8. What is an ad-hoc command?
9. Difference between Terraform and Ansible?
10. How does Ansible connect to Linux servers?
11. What is SSH key authentication?
12. What does the Ansible ping module test?
13. What is privilege escalation?
14. What is the setup module used for?
15. Can Ansible manage multiple servers simultaneously?

## 17. Real-world DevOps scenario
Your organization has 30 Ubuntu servers. The operations team needs Git installed across the fleet. Add the servers to inventory, group them by environment or application, create a package-install task, execute it against the appropriate group, and verify the result. This is a common configuration-management workflow.

## 18. Official documentation
- [Ansible Getting Started](https://docs.ansible.com/ansible/latest/getting_started/index.html)
- [Ansible Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
- [Ansible Inventory Guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)
- [Ansible Command Line Tools](https://docs.ansible.com/ansible/latest/command_guide/command_line_tools.html)
- [Ansible Built-in Modules](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/)

## Key takeaways
- Ansible automates configuration and operational tasks.
- A control node manages remote hosts through inventory.
- SSH is the common connection method for Linux hosts.
- Ad-hoc commands execute one-off tasks.
- Modules perform specific operations.
- Ansible can manage multiple servers consistently.

**Day 81 complete.** Next: Day 82 — Ansible Inventory and Configuration.

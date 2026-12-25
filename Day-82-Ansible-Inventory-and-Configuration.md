# Day 82/100 — Ansible Inventory and Configuration

## Learning objectives
- Create static inventories in INI and YAML formats.
- Organize hosts into groups and child groups.
- Use host and group variables.
- Configure Ansible with `ansible.cfg`.
- Test SSH connectivity and target selected hosts.
- Understand dynamic inventory and safe operating practices.

## 1. What is Ansible inventory?
An inventory is a list or source of hosts Ansible manages. Hosts can be organized into groups so automation can target one machine, a group, or a parent group.

Example lab addresses (replace these with your own):

| Machine | Role | Example IP |
|---|---|---|
| Control node | Runs Ansible | 192.168.1.10 |
| web1 | Managed node | 192.168.1.20 |
| web2 | Managed node | 192.168.1.21 |
| app1 | Managed node | 192.168.1.30 |
| db1 | Managed node | 192.168.1.40 |

![Ansible inventory architecture](images/ansible-inventory-architecture.svg)

## 2. Prepare the project

```bash
mkdir -p ~/ansible-day82
cd ~/ansible-day82
```

Create `inventory.ini`:

```ini
[web]
web1 ansible_host=192.168.1.20 ansible_user=ubuntu
web2 ansible_host=192.168.1.21 ansible_user=ubuntu

[app]
app1 ansible_host=192.168.1.30 ansible_user=ubuntu

[database]
db1 ansible_host=192.168.1.40 ansible_user=ubuntu

[production:children]
web
app
database

[web:vars]
ansible_port=22
ansible_python_interpreter=/usr/bin/python3
```

- `[web]` defines a group.
- `web1` is the inventory hostname.
- `ansible_host` is the address Ansible connects to.
- `ansible_user` is the SSH account.
- `[production:children]` makes `production` a parent group.

## 3. Host and group variables

Host variables apply to one host; group variables apply to all hosts in a group.

Suggested layout:

```text
ansible-day82/
├── ansible.cfg
├── inventory.ini
├── group_vars/
│   ├── web.yml
│   └── app.yml
└── host_vars/
    └── web1.yml
```

`group_vars/web.yml`:

```yaml
---
http_port: 80
environment: production
ansible_user: ubuntu
```

`host_vars/web1.yml`:

```yaml
---
server_role: primary
```

Keep secrets out of plain-text inventory and variable files. Use Ansible Vault or an approved secrets manager for sensitive values.

## 4. YAML inventory

Create `inventory.yml`:

```yaml
all:
  children:
    web:
      hosts:
        web1:
          ansible_host: 192.168.1.20
          ansible_user: ubuntu
        web2:
          ansible_host: 192.168.1.21
          ansible_user: ubuntu
    app:
      hosts:
        app1:
          ansible_host: 192.168.1.30
          ansible_user: ubuntu
    production:
      children:
        web:
        app:
```

INI and YAML are both supported. Use one consistent format for each inventory source.

## 5. Inspect inventory

```bash
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --host web1
```

Example graph:

```text
@all:
  |--@production:
  |  |--@web:
  |  |  |--web1
  |  |  |--web2
  |  |--@app:
  |  |  |--app1
  |  |--@database:
  |  |  |--db1
```

## 6. Configure Ansible with ansible.cfg

Create `ansible.cfg` in the project directory:

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ubuntu
host_key_checking = True
timeout = 30
forks = 10
interpreter_python = auto_silent

[privilege_escalation]
become = False
```

| Setting | Purpose |
|---|---|
| `inventory` | Default inventory path |
| `remote_user` | Default SSH username |
| `host_key_checking` | Verifies SSH host identity |
| `timeout` | Connection timeout |
| `forks` | Maximum parallel worker processes |
| `interpreter_python` | Python interpreter discovery |
| `become` | Default privilege escalation behavior |

Check the active configuration:

```bash
ansible --version
ansible-config dump --only-changed
```

Configuration precedence matters: command-line options and environment/configuration sources can override defaults. Verify effective settings rather than assuming a file is active.

## 7. SSH connectivity

Test SSH from the control node:

```bash
ssh ubuntu@192.168.1.20
```

Example inventory entry with a key:

```ini
web1 ansible_host=192.168.1.20 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

Alternatively, configure `private_key_file` in `[defaults]`. Protect private keys and never commit them to Git.

Keep SSH host-key checking enabled. If verification fails, validate the server fingerprint and investigate changes to `known_hosts`; do not routinely disable checking.

## 8. Test Ansible connectivity

```bash
ansible web -m ansible.builtin.ping
```

Expected successful response resembles:

```text
web1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Ansible ping is not ICMP. It verifies Ansible connectivity and module execution on the managed host. Most POSIX modules require Python on the managed node.

## 9. Target hosts and groups

```bash
# All web servers
ansible web -m ansible.builtin.ping

# One host
ansible web1 -m ansible.builtin.ping

# All production hosts
ansible production -m ansible.builtin.ping

# Restrict a broader target to one host
ansible production --limit web1 -m ansible.builtin.ping

# Run a read-only command
ansible web -m ansible.builtin.command -a "uptime"
```

Use `--limit` to test a change on a small subset before expanding rollout.

## 10. Privilege escalation

Install Nginx on Ubuntu/Debian web nodes:

```bash
ansible web -b -m ansible.builtin.apt \
  -a "name=nginx state=present update_cache=yes"
```

If sudo requires a password, add `-K` to prompt for the become password. Use a dedicated automation account with appropriately restricted sudo permissions.

Verify the service:

```bash
ansible web -b -m ansible.builtin.service \
  -a "name=nginx state=started"
```

## 11. Dynamic inventory

Static inventory requires manual updates when hosts change. Dynamic inventory discovers hosts from an external source such as AWS, Azure, VMware, or Kubernetes.

![Dynamic inventory discovery](images/ansible-dynamic-inventory.svg)

Illustrative AWS EC2 inventory plugin configuration:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
keyed_groups:
  - key: tags.Environment
    prefix: env
```

To use it, install the `amazon.aws` collection, configure AWS credentials and permissions, and save the plugin configuration with a supported inventory-plugin filename. Consult the plugin documentation for current requirements.

## 12. Suggested project structure

```text
ansible-project/
├── ansible.cfg
├── inventory/
│   ├── production.ini
│   └── staging.ini
├── group_vars/
│   ├── web.yml
│   └── app.yml
├── host_vars/
│   └── web1.yml
├── playbooks/
│   └── site.yml
└── README.md
```

Keep environment credentials separate. Do not store passwords, private keys, or cloud secrets in plain-text inventory files.

## 13. Hands-on lab checklist

1. Create an INI inventory with two web hosts.
2. Add an `app` group and a `production` parent group.
3. Create `group_vars/web.yml` and `host_vars/web1.yml`.
4. Create `ansible.cfg` and confirm it is loaded with `ansible --version`.
5. Inspect the inventory using `ansible-inventory --graph`.
6. Ping the web group.
7. Run `uptime` only on `web1` using `--limit`.
8. Install and start Nginx using privilege escalation.

If your lab only has two managed nodes, remove example app/database hosts until those machines exist.

## 14. Troubleshooting

| Problem | Possible cause | Check |
|---|---|---|
| UNREACHABLE | SSH/network issue | IP, port, firewall, SSH service |
| Permission denied | Wrong user or key | `ansible_user`, key path and permissions |
| Missing Python | Python absent on managed node | Install Python 3 |
| Sudo failure | Insufficient sudo access | `become`, sudo policy, `-K` |
| Host-key verification failed | Host identity mismatch | Verify fingerprint and `known_hosts` |
| No hosts matched | Wrong group or inventory | `ansible-inventory --graph` |
| Unexpected settings | Different config loaded | `ansible --version` |

For verbose diagnostics:

```bash
ansible web -m ansible.builtin.ping -vvv
```

## 15. Best practices

1. Use meaningful group names such as `web`, `app`, `database`, and `monitoring`.
2. Keep staging and production inventories separate.
3. Put reusable values in `group_vars` and `host_vars`.
4. Protect private keys and secrets.
5. Use dedicated automation accounts and least-privilege sudo.
6. Keep SSH host-key checking enabled.
7. Use dynamic inventory when infrastructure changes frequently.
8. Test with `--limit` before broad execution.
9. Keep `ansible.cfg` with the project and verify it is active.
10. Review inventory changes like code.

## 16. Interview questions and answers

1. **What is Ansible inventory?** A file or source defining the hosts and groups Ansible manages.
2. **What are common static inventory formats?** INI and YAML.
3. **What is `ansible_host`?** The address Ansible uses to connect to an inventory host.
4. **What are host variables?** Variables assigned to an individual host.
5. **What are group variables?** Variables shared by hosts in a group.
6. **What is a parent group?** A group containing other groups as children.
7. **What is `ansible.cfg`?** The configuration file defining Ansible defaults.
8. **How do you check the active config file?** Run `ansible --version`.
9. **What does `ansible-inventory --graph` show?** Inventory groups and host relationships.
10. **What is dynamic inventory?** Host discovery from an external source such as a cloud provider.
11. **What does `--limit` do?** Restricts execution to selected inventory hosts.
12. **What does `become` do?** Enables privilege escalation, commonly through sudo.
13. **Is Ansible ping an ICMP ping?** No; it tests Ansible connectivity and module execution.
14. **Why keep host-key checking enabled?** It helps verify the remote SSH host identity.
15. **Where do reusable host/group variables live?** In `host_vars` and `group_vars`.

## 17. Day 82 challenge

Build an inventory for a small production environment:
- Two web servers in `web`.
- Two application servers in `app`.
- A parent group named `production`.
- `group_vars/web.yml` defining the HTTP port.
- `host_vars/web1.yml` defining its server role.
- `ansible.cfg` defining the default inventory and SSH user.

Demonstrate that you can display the inventory tree, ping production, run `uptime` only on `web1`, and install Nginx on the web group with privilege escalation.

## 18. Official documentation

- [Ansible inventory introduction](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)
- [Ansible configuration settings](https://docs.ansible.com/ansible/latest/reference_appendices/config.html)
- [Connection plugins](https://docs.ansible.com/ansible/latest/plugins/connection.html)
- [AWS EC2 dynamic inventory](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html)

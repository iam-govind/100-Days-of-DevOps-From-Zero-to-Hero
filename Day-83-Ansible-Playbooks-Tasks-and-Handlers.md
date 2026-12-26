# Day 83/100 — Ansible Playbooks, Tasks and Handlers

## Learning objectives
- Understand playbooks, plays, tasks and modules.
- Write YAML automation.
- Use variables, loops, conditions and registered results.
- Trigger handlers with `notify`.
- Understand idempotency and safe execution.

## 1. What is an Ansible Playbook?
A playbook is a YAML file that defines automation for managed hosts. A **play** maps hosts to tasks and settings; a **task** invokes a module to perform an operation; a **handler** runs when notified by a task that reports a change.

![Playbook architecture](images/ansible-playbook-architecture.svg)

## 2. Prepare your lab

Continue from Day 82:

```bash
cd ~/ansible-day82
mkdir -p playbooks
ansible web -m ansible.builtin.ping
```

Use your actual managed-node IP addresses. You can write and syntax-check playbooks without reachable nodes, but execution requires accessible hosts.

## 3. Your first playbook

Create `playbooks/first-playbook.yml`:

```yaml
---
- name: My first Ansible playbook
  hosts: web
  become: true

  tasks:
    - name: Display server hostname
      ansible.builtin.command: hostname
      register: hostname_result
      changed_when: false

    - name: Display hostname output
      ansible.builtin.debug:
        msg: "Managed server hostname is {{ hostname_result.stdout }}"
```

Run:

```bash
ansible-playbook playbooks/first-playbook.yml
```

`hosts` selects inventory targets; `become` enables privilege escalation; `register` saves a task result; `debug` displays it; `changed_when: false` marks this read-only command as not changing the host.

## 4. YAML essentials

```yaml
---
- name: Install Nginx
  hosts: web

  tasks:
    - name: Install package
      ansible.builtin.apt:
        name: nginx
        state: present
```

Use spaces, not tabs. Keep indentation consistent. List items start with `-`; mappings use `key: value`.

## 5. Common Ansible modules

| Module | Purpose |
|---|---|
| `ansible.builtin.apt` | Packages on Debian/Ubuntu |
| `ansible.builtin.yum` | Packages on supported RPM systems |
| `ansible.builtin.service` | Manage services |
| `ansible.builtin.copy` | Copy files/content |
| `ansible.builtin.file` | Manage files/directories |
| `ansible.builtin.command` | Run commands without shell processing |
| `ansible.builtin.shell` | Run commands through a shell |
| `ansible.builtin.debug` | Display messages/variables |
| `ansible.builtin.template` | Deploy Jinja2 templates |

Prefer purpose-built modules over shell commands when a suitable module exists.

## 6. Install Nginx with a playbook

Create `playbooks/install-nginx.yml`:

```yaml
---
- name: Install and start Nginx
  hosts: web
  become: true

  tasks:
    - name: Update package cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run:

```bash
ansible-playbook playbooks/install-nginx.yml
```

Verify:

```bash
ansible web -b -m ansible.builtin.command -a "systemctl is-active nginx"
```

Expected output: `active`.

## 7. Variables

```yaml
---
- name: Install a web server
  hosts: web
  become: true

  vars:
    package_name: nginx
    service_name: nginx

  tasks:
    - name: Install web server
      ansible.builtin.apt:
        name: "{{ package_name }}"
        state: present

    - name: Start web server
      ansible.builtin.service:
        name: "{{ service_name }}"
        state: started
```

`vars` defines play-level variables; `{{ variable_name }}` references one. Variables can also live in `group_vars` and `host_vars` (Day 82).

## 8. Loops

A list can be passed directly to APT:

```yaml
vars:
  packages:
    - nginx
    - git
    - curl
    - unzip

tasks:
  - name: Install packages
    ansible.builtin.apt:
      name: "{{ packages }}"
      state: present
      update_cache: true
```

Or use an explicit loop:

```yaml
- name: Install packages one by one
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
    - curl
```

`item` represents the current loop value.

## 9. Conditions

```yaml
---
- name: Install Nginx on Ubuntu
  hosts: web
  become: true

  tasks:
    - name: Install Nginx on Ubuntu systems
      ansible.builtin.apt:
        name: nginx
        state: present
      when: ansible_facts['distribution'] == "Ubuntu"
```

Ansible gathers facts by default unless fact gathering is disabled. Another example:

```yaml
when: ansible_facts['os_family'] == "Debian"
```

## 10. Handlers and notify

Handlers are special tasks that run when notified by a task that reports a change. They are useful for reloading a service after its configuration changes.

![Handler notification flow](images/ansible-handler-notify.svg)

Create `playbooks/nginx-handler.yml`:

```yaml
---
- name: Configure Nginx with handler
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Deploy Nginx configuration
      ansible.builtin.copy:
        dest: /etc/nginx/conf.d/custom.conf
        content: |
          server {
              listen 8080;
              server_name _;
              location / {
                  return 200 "Hello from Ansible!\n";
              }
          }
        owner: root
        group: root
        mode: "0644"
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

Run:

```bash
ansible-playbook playbooks/nginx-handler.yml
```

If the file changes, the copy task reports `changed` and notifies the handler. The handler reloads Nginx. Run the playbook again without changing the file: the copy task should report `ok`, and the handler should not run.

Handler facts:
- A handler runs only when notified by a task reporting a change.
- Multiple notifications to the same handler in a play normally result in one execution.
- Handlers normally run at the end of the play.
- `meta: flush_handlers` can run pending handlers earlier.
- The notification target must match the handler name.

## 11. Idempotency

Idempotency means repeated runs converge on the desired state without unnecessary changes.

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

The first run may report `changed`; a later run should report `ok` if no further change is needed.

Not every module or arbitrary shell command is automatically idempotent. For commands, consider `creates`, `removes`, or explicit `changed_when` logic.

![Idempotency concept](images/ansible-idempotency.svg)

## 12. Register task output

```yaml
---
- name: Capture server information
  hosts: web

  tasks:
    - name: Get uptime
      ansible.builtin.command: uptime
      register: uptime_result
      changed_when: false

    - name: Print uptime
      ansible.builtin.debug:
        var: uptime_result.stdout
```

## 13. Validate and execute safely

Syntax check:

```bash
ansible-playbook playbooks/install-nginx.yml --syntax-check
```

Preview changes where supported:

```bash
ansible-playbook playbooks/install-nginx.yml --check
```

Check mode is a simulation, not a guarantee. Some modules do not fully support it, and dependent tasks may behave differently.

Test one server first:

```bash
ansible-playbook playbooks/install-nginx.yml --limit web1
```

Then target the web group:

```bash
ansible-playbook playbooks/install-nginx.yml
```

## 14. Troubleshooting

| Error | Possible reason | Check |
|---|---|---|
| YAML syntax error | Indentation/formatting | Spaces, colons, list structure |
| UNREACHABLE | SSH problem | Inventory, key, firewall |
| Permission denied | Insufficient privileges | `become: true`, sudo access |
| Package not found | Wrong name or stale cache | Package manager/repositories |
| Handler not running | Task did not report change | `notify` name and task result |
| Service failed | Invalid configuration | `systemctl status nginx` |
| Undefined variable | Wrong name or scope | `vars`, `group_vars`, `host_vars` |

Verbose output:

```bash
ansible-playbook playbooks/nginx-handler.yml -vvv
```

Validate Nginx configuration:

```bash
ansible web -b -m ansible.builtin.command -a "nginx -t" --changed-when false
```

## 15. Best practices
1. Give every play and task a meaningful name.
2. Use fully qualified module names such as `ansible.builtin.apt`.
3. Use variables instead of repeating hardcoded values.
4. Prefer modules over shell commands.
5. Make tasks idempotent.
6. Use handlers for reloads/restarts after configuration changes.
7. Validate syntax before execution.
8. Use check mode where supported.
9. Test on one host before broad rollout.
10. Keep secrets in Ansible Vault or an approved secrets manager.
11. Store playbooks in Git and review production changes.
12. Separate staging and production inventories and access controls.

## 16. Interview questions and answers
1. **What is an Ansible Playbook?** A YAML file defining automation for managed hosts.
2. **What is a play?** A section mapping target hosts to tasks and execution settings.
3. **What is a task?** An individual unit of work, usually invoking a module.
4. **What is a module?** A reusable component that performs an operation.
5. **What is a handler?** A special task that runs when notified by a task reporting a change.
6. **What does `notify` do?** Triggers a named handler when a task changes something.
7. **What is idempotency?** Repeated runs converge on desired state without unnecessary changes.
8. **What does `register` do?** Stores a task result in a variable.
9. **What does `when` do?** Runs a task only when a condition is true.
10. **What is a loop?** Repeats a task for multiple items.
11. **Difference between `command` and `shell`?** `command` does not use a shell; `shell` does and supports shell features.
12. **What is `become: true`?** Enables privilege escalation, commonly using sudo.
13. **How do you validate syntax?** `ansible-playbook playbook.yml --syntax-check`.
14. **What is check mode?** A simulation previewing potential changes where supported.
15. **When should you use handlers?** When an action should happen only after a related task changes something.

## 17. Day 83 hands-on challenge
Build a playbook that:
- Installs Nginx and Git.
- Ensures Nginx is started and enabled.
- Deploys a custom HTML page.
- Deploys an Nginx configuration listening on port 8080.
- Notifies a handler to reload Nginx when configuration changes.
- Uses variables for page title and listening port.
- Passes a syntax check.
- Runs against one server first, then the web group.
- Runs a second time without unnecessary changes.

**Success criteria:** Repeated runs maintain the desired configuration, and the handler runs only when its configuration changes.

## 18. Official documentation
- [Ansible Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)
- [Ansible Tasks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_tasks.html)
- [Ansible Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)
- [Ansible Variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html)
- [Ansible Loops](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_loops.html)
- [Ansible Conditionals](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_conditionals.html)
- [Ansible Check Mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)

## Key takeaway
Inventory tells Ansible **where** to work. Playbooks tell it **what** to do. Tasks perform the work, and handlers respond to meaningful changes.

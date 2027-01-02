# Day 84/100 — Ansible Roles, Templates, Variables and Vault

## Learning objectives
- Organize reusable automation with roles.
- Render configuration using Jinja2 templates.
- Understand variable sources and precedence.
- Encrypt sensitive data using Ansible Vault.
- Build and validate a reusable Nginx role.

## 1. Ansible Roles
A role is a reusable structure that organizes tasks, handlers, templates, files and variables.

![Role structure](images/ansible-role-structure.svg)

| Directory | Purpose |
|---|---|
| `tasks/` | Main automation tasks |
| `handlers/` | Tasks triggered by notifications |
| `templates/` | Jinja2 templates rendered on the controller |
| `files/` | Static files copied as-is |
| `vars/` | Role variables with relatively high precedence |
| `defaults/` | Role defaults with low precedence |
| `meta/` | Role metadata and dependencies |

## 2. Initialize a role

```bash
cd ~/ansible-day82
ansible-galaxy role init roles/nginx
```

This creates a role skeleton. Optional directories can be added or removed as needed.

## 3. Role defaults

Edit `roles/nginx/defaults/main.yml`:

```yaml
---
nginx_package_name: nginx
nginx_service_name: nginx
nginx_listen_port: 8080
nginx_document_root: /var/www/html
website_title: "Ansible DevOps Lab"
environment_name: development
```

Role defaults are intended to be easy to override.

## 4. Role tasks

Edit `roles/nginx/tasks/main.yml`:

```yaml
---
- name: Update APT package cache
  ansible.builtin.apt:
    update_cache: true
    cache_valid_time: 3600

- name: Install Nginx
  ansible.builtin.apt:
    name: "{{ nginx_package_name }}"
    state: present

- name: Create website directory
  ansible.builtin.file:
    path: "{{ nginx_document_root }}"
    state: directory
    owner: www-data
    group: www-data
    mode: "0755"

- name: Deploy website
  ansible.builtin.template:
    src: index.html.j2
    dest: "{{ nginx_document_root }}/index.html"
    owner: www-data
    group: www-data
    mode: "0644"

- name: Deploy Nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/ansible-site.conf
    owner: root
    group: root
    mode: "0644"
  notify: Validate and reload Nginx

- name: Ensure Nginx is started and enabled
  ansible.builtin.service:
    name: "{{ nginx_service_name }}"
    state: started
    enabled: true
```

## 5. Jinja2 templates

Create `roles/nginx/templates/index.html.j2`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ website_title }}</title>
</head>
<body>
    <h1>Welcome to {{ website_title }}</h1>
    <p>Environment: {{ environment_name }}</p>
    <p>Managed using Ansible</p>
</body>
</html>
```

Create `roles/nginx/templates/nginx.conf.j2`:

```nginx
server {
    listen {{ nginx_listen_port }};
    server_name _;

    root {{ nginx_document_root }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Jinja2 variables are rendered into the generated files. The same template can produce different configurations when variable values differ.

## 6. Handlers: validate before reload

Edit `roles/nginx/handlers/main.yml`:

```yaml
---
- name: Validate Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
  listen: Validate and reload Nginx

- name: Reload Nginx after validation
  ansible.builtin.service:
    name: nginx
    state: reloaded
  listen: Validate and reload Nginx
```

Both handlers listen to the same notification topic. They run in handler definition order: validate first, then reload. If validation fails, the play fails and the reload handler is not reached.

The template task notifies this topic only when its rendered file changes. Handlers normally run at the end of the play, and a notified handler normally runs once even if notified multiple times.

## 7. Use the role in a playbook

Create `playbooks/site.yml`:

```yaml
---
- name: Configure Nginx web servers
  hosts: web
  become: true

  roles:
    - nginx
```

Run:

```bash
ansible-playbook playbooks/site.yml
```

## 8. Variables and environments

Variables can be defined in role defaults, inventory group/host variables, play variables, role vars, extra vars and other supported sources.

Example `group_vars/web.yml`:

```yaml
---
nginx_listen_port: 8080
website_title: "Development Website"
environment_name: development
```

For production, use a separate inventory and corresponding group variables:

```text
inventory/
├── development/
│   ├── hosts.ini
│   └── group_vars/web.yml
└── production/
    ├── hosts.ini
    └── group_vars/web.yml
```

Production `group_vars/web.yml`:

```yaml
---
nginx_listen_port: 80
website_title: "Production Website"
environment_name: production
```

Override a variable for one run:

```bash
ansible-playbook playbooks/site.yml -e "nginx_listen_port=9090"
```

Extra variables have very high precedence. For the complete order, consult the official precedence documentation linked below.

## 9. Ansible Vault

Vault encrypts sensitive data used by Ansible, such as database passwords, API tokens and application secrets.

![Vault workflow](images/ansible-vault-workflow.svg)

Create an encrypted file:

```bash
ansible-vault create secrets.yml
```

Enter example content in the editor:

```yaml
---
db_username: appuser
db_password: "ReplaceWithAUniqueStrongSecret"
api_token: "ReplaceWithARealToken"
```

The saved file is encrypted. `cat secrets.yml` shows encrypted content rather than readable YAML.

## 10. Useful Vault commands

| Command | Purpose |
|---|---|
| `ansible-vault create` | Create encrypted file |
| `ansible-vault encrypt` | Encrypt an existing file |
| `ansible-vault decrypt` | Decrypt a file |
| `ansible-vault view` | View decrypted content |
| `ansible-vault edit` | Edit encrypted file |
| `ansible-vault rekey` | Change vault password |
| `ansible-vault encrypt_string` | Encrypt an individual value |

Examples:

```bash
ansible-vault encrypt existing-secrets.yml
ansible-vault view secrets.yml
ansible-vault edit secrets.yml
ansible-vault rekey secrets.yml
ansible-vault encrypt_string 'ExampleSecret' --name 'db_password'
```

Put the generated encrypted YAML value into a variables file.

## 11. Use Vault variables in a playbook

Create `playbooks/vault-demo.yml`:

```yaml
---
- name: Demonstrate encrypted variables
  hosts: web
  vars_files:
    - ../secrets.yml

  tasks:
    - name: Confirm secret variables are loaded
      ansible.builtin.assert:
        that:
          - db_username is defined
          - db_password is defined
        quiet: true
```

Run:

```bash
ansible-playbook playbooks/vault-demo.yml --ask-vault-pass
```

Ansible prompts for the vault password. Avoid printing secret values with `debug` or exposing them in CI/CD logs.

For automated pipelines, use a protected vault password file or configured vault password client. Never commit that password file to Git.

Vault protects encrypted content at rest; it does not remove the need to protect passwords, logs, decrypted runtime data or access to the controller.

## 12. Suggested project structure

```text
ansible-day82/
├── ansible.cfg
├── inventory.ini
├── group_vars/
│   └── web.yml
├── secrets.yml
├── playbooks/
│   ├── site.yml
│   └── vault-demo.yml
└── roles/
    └── nginx/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── tasks/main.yml
        ├── templates/
        │   ├── index.html.j2
        │   └── nginx.conf.j2
        ├── files/
        ├── meta/
        └── vars/
```

Commit the encrypted Vault file only if team policy permits it. Never commit the vault password or unencrypted secret files.

## 13. Validate and run

```bash
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml --limit web1
ansible-playbook playbooks/site.yml
```

Validate Nginx:

```bash
ansible web -b -m ansible.builtin.command -a "nginx -t" --changed-when false
```

Test from a machine that can reach the server:

```bash
curl http://192.168.1.20:8080
```

Replace the IP and port with your actual values. Ensure the firewall allows the port and check for conflicts with the default Nginx site.

## 14. Troubleshooting

| Problem | Possible reason | Solution |
|---|---|---|
| Role not found | Incorrect role path | Check `roles/` and `roles_path` |
| Template not found | Wrong filename/location | Check role `templates/` |
| Undefined variable | Missing or misspelled variable | Check defaults and group vars |
| Vault password error | Wrong password | Verify password or vault identity |
| Permission denied | Missing privilege escalation | Use `become: true` appropriately |
| Nginx reload fails | Invalid configuration | Run `nginx -t` |
| Unexpected port | Variable overridden | Inspect inventory and extra vars |

Useful diagnostics:

```bash
ansible-playbook playbooks/site.yml -vvv
ansible-inventory -i inventory.ini --host web1
ansible-config dump --only-changed
```

## 15. Best practices
1. Use roles to organize reusable automation.
2. Keep role defaults configurable.
3. Use templates for environment-specific configuration.
4. Store static assets in `files/`.
5. Protect secrets with Vault or an approved secrets manager.
6. Never commit vault passwords or private keys.
7. Avoid printing secrets in debug messages.
8. Validate generated configuration before reloading services.
9. Test roles in development before production.
10. Pin and review third-party roles and collections.
11. Use separate inventories and access controls for environments.

## 16. Interview questions and answers
1. **What is an Ansible Role?** A reusable structure organizing tasks, handlers, templates, files and variables.
2. **What is `defaults/main.yml`?** Role default variables with low precedence.
3. **What is `vars/main.yml`?** Role variables with higher precedence than role defaults.
4. **Difference between `files` and `templates`?** Files are copied as-is; templates are rendered using Jinja2.
5. **What is Jinja2?** A templating language used to generate dynamic configuration and files.
6. **How do you initialize a role?** `ansible-galaxy role init role_name`.
7. **How do you include a role?** Use the `roles:` section or role-related task mechanisms.
8. **What is Ansible Vault?** A feature for encrypting sensitive data used by Ansible.
9. **How do you create an encrypted file?** `ansible-vault create filename.yml`.
10. **How do you view an encrypted file?** `ansible-vault view filename.yml`.
11. **What is variable precedence?** Rules determining which value wins when a variable is defined in multiple places.
12. **How do you override a variable from the command line?** Use `-e`, for example `-e "nginx_listen_port=9090"`.
13. **Can you encrypt one variable?** Yes, with `ansible-vault encrypt_string`.
14. **Why use roles instead of one large playbook?** They improve reuse, organization, testing and maintenance.
15. **Why validate Nginx configuration before reload?** To avoid applying an invalid configuration.

## 17. Day 84 challenge
Build a reusable Nginx role that:
- Installs Nginx on Ubuntu managed nodes.
- Creates an HTML page using a Jinja2 template.
- Uses variables for website title, environment and port.
- Deploys an Nginx configuration template.
- Validates configuration before reload.
- Reloads only after configuration changes.
- Stores a sample database password in an Ansible Vault file.
- Runs against one server and then the web group.
- Runs a second time and observes idempotency.

**Success criteria:** One reusable role deploys different website configurations to different environments while sensitive data stays encrypted.

## 18. Official documentation
- [Ansible Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Ansible Galaxy](https://docs.ansible.com/ansible/latest/galaxy/user_guide.html)
- [Ansible Templates](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_templating.html)
- [Ansible Variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html)
- [Variable Precedence](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence)
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)

## Key takeaway
Roles make automation reusable, templates make configuration dynamic, variables make it flexible, and Vault helps protect secrets.

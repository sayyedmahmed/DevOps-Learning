# Ansible Configuration Management — Three-Node AlmaLinux Deployment Guide

**Document version:** 1.0  
**Target environment:** Hyper-V, AlmaLinux 10.3 (RHEL 10 family)  
**Operational model:** root SSH with ed25519 key authentication  
**Control node:** `ansible-control` (`10.10.10.125`)  
**Managed nodes:** `node1` (`10.10.10.126`), `node2` (`10.10.10.127`)

---

## 1. Reference Architecture

| Host | Role | Address | Operating System |
|---|---|---|---|
| `ansible-control` | Control node (Ansible CLI, inventory, playbooks, collections, SSH private key) | `10.10.10.125/24` | AlmaLinux 10.3 |
| `node1` | Managed node (web tier) | `10.10.10.126/24` | AlmaLinux 10.3 |
| `node2` | Managed node (web + database tier) | `10.10.10.127/24` | AlmaLinux 10.3 |

```
ansible-control 10.10.10.125
  ├── ansible CLI
  ├── ansible.cfg
  ├── inventory.ini
  ├── playbooks / roles / group_vars
  ├── collections (/root/.ansible/collections)
  └── SSH private key (/root/.ssh/id_ed25519)
          │
          │  SSH (root, key-based)
          ├──────────────────────────────► node1 10.10.10.126
          │                                   sshd + python3
          │
          └──────────────────────────────► node2 10.10.10.127
                                              sshd + python3 + PostgreSQL
```

**Operational note:** This deployment uses `root` as the SSH and execution account on all three nodes. The dedicated `ansible` service account and `sudoers` configuration are not used. `become: true` in playbooks is retained for portability; because the connecting user is already root, it is functionally redundant and requires `sudo` to be installed on managed nodes.

---

## 2. Operational Model and Communication Path

### 2.1 Control plane

The control node executes the `ansible` and `ansible-playbook` binaries. It stores:

- configuration (`ansible.cfg`)
- topology (`inventory.ini`)
- orchestration (`*.yml` playbooks)
- reusable components (`roles/`)
- scoped variables (`group_vars/`, `host_vars/`)
- collections (`/root/.ansible/collections`)
- the SSH private key

No permanent agent is installed on managed nodes.

### 2.2 Managed plane

Managed nodes expose only:

- `sshd` for transport
- `python3` for module execution
- system services and package management (`dnf`, `systemd`, `firewalld`, `SELinux`)

### 2.3 Playbook execution sequence

1. `ansible-playbook` reads `ansible.cfg` from the current working directory.
2. It loads `inventory.ini` and resolves groups, hosts, and connection variables.
3. It parses the playbook and maps each play to a host pattern.
4. For each targeted host, it opens an SSH connection as `ansible_user` using `ansible_ssh_private_key_file`.
5. It gathers facts by executing the `setup` module on the managed node.
6. For each task, it transfers a small Python module to a temporary directory, executes it with `python3`, and collects a JSON result.
7. The module compares current state with desired state and changes the system only when required.
8. `notify` causes handlers to run once at the end of the play if a task reported `changed`.
9. The control node prints per-host results and the `PLAY RECAP`.

### 2.4 Idempotency

Ansible modules are state-aware. Re-running the same playbook against an already-configured host produces `changed=0`. This is the basis for safe repeated execution.

### 2.5 Collections

Collections contain modules, plugins, and roles that are not part of `ansible-core`. They are installed **on the control node only**. When a task uses `ansible.posix.firewalld`, the module code is read from the control node's collection path and executed remotely over SSH.

### 2.6 Privilege model

- SSH login: `root`
- Key: `/root/.ssh/id_ed25519`
- Remote interpreter: `/usr/bin/python3`
- `sudo` is installed on managed nodes so that playbooks containing `become: true` execute without error.

---

## 3. Configuration Artifacts and Responsibilities

| Artifact | Responsibility |
|---|---|
| `ansible.cfg` | CLI defaults: inventory location, parallelism, host key checking, privilege escalation defaults, interpreter behavior |
| `inventory.ini` | Host and group topology plus connection variables (`ansible_host`, `ansible_user`, key path, interpreter) |
| `*.yml` playbook | Orchestration: maps plays to host patterns and orders tasks/roles |
| `roles/<name>/tasks/main.yml` | Reusable task sequence |
| `roles/<name>/defaults/main.yml` | Lowest-precedence role variables intended for override |
| `roles/<name>/vars/main.yml` | Higher-precedence role variables |
| `roles/<name>/handlers/main.yml` | Handlers notified by tasks |
| `roles/<name>/templates/*.j2` | Jinja2 templates rendered per host |
| `roles/<name>/files/` | Static files copied without rendering |
| `group_vars/all/` | Variables applied to every host |
| `group_vars/<group>.yml` | Variables applied to a group |
| `host_vars/<host>.yml` | Variables applied to a single host |
| `group_vars/all/vault.yml` | Ansible Vault encrypted secrets |
| `requirements.yml` | Declarative collection/role dependency manifest |

### 3.1 Resolution chain

```
ansible.cfg
   └── inventory.ini
          └── playbook (hosts pattern)
                 └── roles / tasks
                        └── modules (ansible.builtin.*, ansible.posix.*, community.*)
```

### 3.2 Variable precedence (lowest to highest, simplified)

1. Role `defaults/main.yml`
2. Inventory group variables
3. `group_vars/all`
4. `group_vars/<group>`
5. Inventory host variables
6. `host_vars/<host>`
7. Play `vars:`
8. Role `vars/main.yml`
9. Task/block `vars:`
10. `set_fact` and `register`
11. Extra vars (`-e`) — highest

---

## 4. Baseline Provisioning of All Nodes

Execute on `ansible-control`, `node1`, and `node2`.

### 4.1 Static hostname

```bash
hostnamectl set-hostname ansible-control    # node1 / node2 on the other hosts
hostnamectl
```

### 4.2 Network configuration

Identify the NetworkManager connection:

```bash
nmcli connection show
```

Configure the static address (example for `ansible-control`):

```bash
nmcli connection modify "<connection-name>" \
  ipv4.method manual \
  ipv4.addresses 10.10.10.125/24 \
  ipv4.gateway 10.10.10.1 \
  ipv4.dns "8.8.8.8 1.1.1.1"
nmcli connection up "<connection-name>"
```

Use `.126` on `node1` and `.127` on `node2`.

### 4.3 Name resolution

On all three hosts:

```bash
printf '10.10.10.125 ansible-control control\n10.10.10.126 node1\n10.10.10.127 node2\n' >> /etc/hosts
```

Verify:

```bash
cat /etc/hosts
getent hosts node1 node2
ping -c 2 node1
ping -c 2 node2
```

### 4.4 Package baseline

```bash
dnf -y update
dnf -y install sudo firewalld curl
```

### 4.5 SSH service

```bash
systemctl enable --now sshd
systemctl status sshd
```

Verify that root key authentication is permitted:

```bash
sshd -T | grep -i permitrootlogin
```

`prohibit-password` or `yes` is acceptable for key-based root login. If the value is `no`, set `PermitRootLogin prohibit-password` in `/etc/ssh/sshd_config` or an included drop-in, then:

```bash
systemctl restart sshd
```

### 4.6 Verification

```bash
ping -c 2 node1
ping -c 2 node2
sudo -n true
```

---

## 5. Control Node: Ansible Installation and Collections

Execute on `ansible-control` only.

### 5.1 Install `ansible-core`

```bash
dnf -y install ansible-core
ansible --version
```

### 5.2 Install required collections

```bash
ansible-galaxy collection install ansible.posix community.general community.postgresql
```

Installed path:

```text
/root/.ansible/collections/ansible_collections/
```

Verify:

```bash
ansible-galaxy collection list
```

### 5.3 Optional tooling

```bash
dnf -y install python3-pip git
pip3 install --user ansible-lint yamllint
```

Add the user binary path if required:

```bash
echo 'export PATH=$HOME/.local/bin:$PATH' >> /root/.bashrc
source /root/.bashrc
```

### 5.4 Verification

```bash
ansible --version
ansible-galaxy collection list | grep -E 'ansible.posix|community.general|community.postgresql'
```

---

## 6. SSH Trust Establishment

Execute on `ansible-control`.

### 6.1 Generate the key pair

```bash
ssh-keygen -t ed25519 -N "" -f /root/.ssh/id_ed25519
```

Result:

- Private key: `/root/.ssh/id_ed25519`
- Public key: `/root/.ssh/id_ed25519.pub`

### 6.2 Distribute the public key

```bash
ssh-copy-id -i /root/.ssh/id_ed25519.pub root@10.10.10.126
ssh-copy-id -i /root/.ssh/id_ed25519.pub root@10.10.10.127
```

### 6.3 Verify passwordless login

```bash
ssh root@10.10.10.126 hostname
ssh root@10.10.10.127 hostname
```

Expected output:

```text
node1
node2
```

### 6.4 Permission check on managed nodes

```bash
ls -ld /root/.ssh
ls -l /root/.ssh/authorized_keys
```

Expected:

```text
drwx------  /root/.ssh
-rw-------  /root/.ssh/authorized_keys
```

If incorrect:

```bash
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
```

---

## 7. Project Layout and Configuration

Create the project directory on `ansible-control`:

```bash
mkdir -p /root/ansible-project
cd /root/ansible-project
```

Recommended layout:

```text
/root/ansible-project/
├── ansible.cfg
├── inventory.ini
├── requirements.yml
├── site.yml
├── webserver-setup.yml
├── db-backed-web.yml
├── templates/
│   ├── app.conf.j2
│   └── index.php.j2
├── group_vars/
│   ├── all/
│   │   ├── main.yml
│   │   └── vault.yml
│   ├── web.yml
│   └── db.yml
├── host_vars/
│   └── node1.yml
└── roles/
    ├── common/
    ├── webserver/
    └── database/
```

### 7.1 `inventory.ini`

```ini
[web]
node1 ansible_host=10.10.10.126
node2 ansible_host=10.10.10.127

[db]
node2

[all:vars]
ansible_user=root
ansible_ssh_private_key_file=/root/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
```

**Explanation of connection variables**

| Variable | Purpose |
|---|---|
| `ansible_host` | Reachable IP address for the inventory hostname |
| `ansible_user` | Remote SSH account; `root` in this deployment |
| `ansible_ssh_private_key_file` | Absolute path to the private key; deterministic under root |
| `ansible_python_interpreter` | Remote Python interpreter used for module execution |

`node2` is a member of both `[web]` and `[db]`. Host pattern `web:&db` resolves to `node2`.

### 7.2 `ansible.cfg`

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
retry_files_enabled = False
forks = 10
interpreter_python = auto_silent
roles_path = ./roles

[privilege_escalation]
become = False
become_method = sudo
become_user = root
become_ask_pass = False
```

| Setting | Function |
|---|---|
| `inventory` | Inventory file loaded by default |
| `host_key_checking` | Disables SSH host key verification in the lab; enable in production |
| `retry_files_enabled` | Prevents `.retry` file creation |
| `forks` | Number of hosts processed in parallel |
| `interpreter_python` | Suppresses interpreter discovery warnings |
| `roles_path` | Search path for role directories |
| `become = False` | Playbook-level `become: true` controls escalation explicitly |

### 7.3 `requirements.yml`

```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
  - name: community.postgresql
```

Install from manifest:

```bash
ansible-galaxy collection install -r requirements.yml
```

### 7.4 Inventory validation

```bash
ansible-inventory --graph
ansible all --list-hosts
ansible-inventory --host node1
```

---

## 8. YAML and Playbook Semantics

### 8.1 Data model

YAML represents three structures:

- **Mapping (dictionary):** `key: value`
- **Sequence (list):** `- item`
- **Scalar:** string, number, boolean, null

```yaml
---
service_name: nginx
service_port: 80
enabled: true
packages:
  - nginx
  - firewalld
database:
  name: appdb
  user: appuser
```

### 8.2 Indentation and quoting

- Indentation must use spaces; tabs are invalid.
- Two spaces per level is the convention.
- Strings beginning with `{{` must be quoted:
  ```yaml
  msg: "{{ inventory_hostname }}"
  ```
- Strings containing `:` must be quoted.
- Comments begin with `#`.

### 8.3 Multi-line scalars

```yaml
literal_block: |
  line one
  line two

folded_block: >
  this text is folded
  into one line
```

### 8.4 Playbook structure

A playbook is a YAML sequence of plays. Each play is a mapping.

```yaml
---
- name: Play description
  hosts: web
  become: true
  vars:
    key: value
  roles:
    - role_name
  tasks:
    - name: Task description
      ansible.builtin.module_name:
        argument: value
      when: condition
      notify: handler_name
      tags: [tag_name]
  handlers:
    - name: handler_name
      ansible.builtin.service:
        name: nginx
        state: restarted
```

| Key | Meaning |
|---|---|
| `name` | Human-readable label |
| `hosts` | Inventory group or host pattern |
| `become` | Enable privilege escalation for the play |
| `vars` | Play-scoped variables |
| `roles` | Role list executed before tasks |
| `tasks` | Ordered task list |
| `handlers` | Tasks executed only when notified |
| `when` | Conditional expression; no `{{ }}` |
| `notify` | Handler name triggered on `changed` |
| `tags` | Selective execution labels |

### 8.5 Jinja2 expressions

- `{{ expression }}` — value substitution
- `{% if condition %}...{% endif %}` — control flow
- `{% for item in list %}...{% endfor %}` — iteration

Common filters:

```jinja
{{ value | default("unknown") }}
{{ list | join(", ") }}
{{ name | upper }}
{{ path | basename }}
```

### 8.6 Common syntax failures

| Symptom | Cause | Correction |
|---|---|---|
| `mapping values are not allowed here` | Bad indentation or unquoted colon | Re-indent with spaces; quote value |
| `couldn't resolve module/action` | Missing collection or misspelled module | Install collection; use FQCN |
| Tabs present | YAML forbids tabs | Replace with spaces |
| `{{` at start of scalar | Unquoted template | Wrap in double quotes |

---

## 9. Ad-hoc Operations

Syntax:

```bash
ansible <host-pattern> -m <module> -a "<arguments>"
```

### 9.1 Connectivity

```bash
ansible all -m ping
```

Expected: `"ping": "pong"` for `node1` and `node2`.

### 9.2 Command execution

```bash
ansible all -m command -a "uptime"
ansible web -m shell -a "df -h | head -5"
ansible db -m command -a "hostname"
```

Use `command` for simple execution; use `shell` only when pipes or redirections are required.

### 9.3 Package management

```bash
ansible web -m ansible.builtin.dnf -a "name=tree state=present"
ansible web -m ansible.builtin.dnf -a "name=tree state=absent"
```

Running the install command twice demonstrates idempotency: first run `CHANGED`, second run `SUCCESS`.

### 9.4 Facts

```bash
ansible node1 -m setup -a "filter=ansible_distribution*"
ansible all -m setup -a "filter=ansible_memtotal_mb"
```

### 9.5 Flags

| Flag | Function |
|---|---|
| `-i FILE` | Explicit inventory |
| `-m MODULE` | Module selection |
| `-a "ARGS"` | Module arguments |
| `-b` | Enable become |
| `-u USER` | Remote user override |
| `-l PATTERN` | Host limit |
| `-v` / `-vvv` | Verbosity |
| `--list-hosts` | Display target hosts |

---

## 10. First Playbook: `webserver-setup.yml`

### 10.1 Playbook content

```yaml
---
- name: Install and start nginx on web servers
  hosts: web
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

    - name: Start nginx and enable it at boot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Ensure firewalld is running
      ansible.builtin.service:
        name: firewalld
        state: started
        enabled: true

    - name: Open HTTP in the firewall
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled
```

### 10.2 Execution flow

1. The play targets the `web` group (`node1`, `node2`).
2. Facts are gathered from both hosts.
3. `ansible.builtin.dnf` installs `nginx` if absent.
4. `ansible.builtin.service` starts and enables `nginx`.
5. `ansible.builtin.service` starts and enables `firewalld`.
6. `ansible.posix.firewalld` adds the `http` service to the permanent configuration and applies it immediately.

### 10.3 Prerequisite

`ansible.posix` must be installed:

```bash
ansible-galaxy collection install ansible.posix
```

### 10.4 Validation and execution

```bash
cd /root/ansible-project
ansible-playbook webserver-setup.yml --syntax-check
ansible-playbook webserver-setup.yml
```

Expected first-run summary:

```text
PLAY RECAP
node1 : ok=5 changed=4 unreachable=0 failed=0
node2 : ok=5 changed=4 unreachable=0 failed=0
```

Second run:

```bash
ansible-playbook webserver-setup.yml
```

Expected: `changed=0`, demonstrating idempotency.

### 10.5 Verification

```bash
curl -s http://10.10.10.126 | head
curl -s http://10.10.10.127 | head
ansible web -m command -a "firewall-cmd --list-services"
```

---

## 11. Web and Database Stack

### 11.1 Role creation

```bash
cd /root/ansible-project
mkdir -p roles
cd roles
ansible-galaxy init common
ansible-galaxy init webserver
ansible-galaxy init database
cd ..
```

### 11.2 `common` role

`roles/common/defaults/main.yml`:

```yaml
---
common_packages:
  - git
  - curl
  - vim-enhanced
  - tar
  - bind-utils
  - net-tools
  - firewalld
  - sudo
common_timezone: UTC
```

`roles/common/tasks/main.yml`:

```yaml
---
- name: Install base packages
  ansible.builtin.dnf:
    name: "{{ common_packages }}"
    state: present

- name: Ensure firewalld is running
  ansible.builtin.service:
    name: firewalld
    state: started
    enabled: true

- name: Set timezone
  community.general.timezone:
    name: "{{ common_timezone }}"

- name: Create operational user
  ansible.builtin.user:
    name: ops
    groups: wheel
    append: true
    shell: /bin/bash
    state: present

- name: Install login banner
  ansible.builtin.template:
    src: motd.j2
    dest: /etc/motd
    mode: "0644"
```

`roles/common/templates/motd.j2`:

```jinja
*** {{ inventory_hostname }} — managed by Ansible ***
Groups: {{ group_names | join(", ") }}
Do not modify system configuration manually.
```

### 11.3 `webserver` role

`roles/webserver/defaults/main.yml`:

```yaml
---
webserver_port: 80
webserver_title: "Ansible Managed Web Service"
```

`roles/webserver/tasks/main.yml`:

```yaml
---
- name: Install nginx
  ansible.builtin.dnf:
    name: nginx
    state: present

- name: Deploy site configuration
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/conf.d/ansible-site.conf
    mode: "0644"
  notify: Reload nginx

- name: Deploy index page
  ansible.builtin.template:
    src: index.html.j2
    dest: /usr/share/nginx/html/index.html
    mode: "0644"

- name: Ensure nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true

- name: Ensure firewalld is running
  ansible.builtin.service:
    name: firewalld
    state: started
    enabled: true

- name: Open web port in firewall
  ansible.posix.firewalld:
    port: "{{ webserver_port }}/tcp"
    permanent: true
    immediate: true
    state: enabled
```

`roles/webserver/handlers/main.yml`:

```yaml
---
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

`roles/webserver/templates/site.conf.j2`:

```nginx
# Managed by Ansible — do not edit manually
server {
    listen {{ webserver_port }} default_server;
    server_name {{ inventory_hostname }};
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

`roles/webserver/templates/index.html.j2`:

```html
<h1>{{ webserver_title }}</h1>
<p>Host: {{ inventory_hostname }}</p>
<p>OS: {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
<p>Address: {{ ansible_default_ipv4.address }}</p>
```

### 11.4 `database` role

`roles/database/defaults/main.yml`:

```yaml
---
db_name: appdb
db_user: appuser
db_port: 5432
db_allowed_cidr: 10.10.10.0/24
db_allow_remote: true
```

`roles/database/tasks/main.yml`:

```yaml
---
- name: Install PostgreSQL, Python driver and acl
  ansible.builtin.dnf:
    name:
      - postgresql-server
      - postgresql
      - python3-psycopg2
      - acl
    state: present

- name: Initialize PostgreSQL cluster
  ansible.builtin.command: postgresql-setup --initdb
  args:
    creates: /var/lib/pgsql/data/PG_VERSION

- name: Ensure PostgreSQL is running
  ansible.builtin.service:
    name: postgresql
    state: started
    enabled: true

- name: Create application database
  community.postgresql.postgresql_db:
    name: "{{ db_name }}"
    state: present
  become_user: postgres

- name: Create application user
  community.postgresql.postgresql_user:
    db: "{{ db_name }}"
    name: "{{ db_user }}"
    password: "{{ db_password }}"
    priv: ALL
    state: present
  become_user: postgres
  no_log: true

- name: Configure PostgreSQL listen_addresses
  ansible.builtin.lineinfile:
    path: /var/lib/pgsql/data/postgresql.conf
    regexp: '^#?listen_addresses\s*='
    line: "listen_addresses = '*'"
  become_user: postgres
  when: db_allow_remote | bool
  notify: Restart postgresql

- name: Allow application subnet in pg_hba.conf
  ansible.builtin.lineinfile:
    path: /var/lib/pgsql/data/pg_hba.conf
    insertafter: '^# TYPE'
    line: "host    {{ db_name }}    {{ db_user }}    {{ db_allowed_cidr }}    scram-sha-256"
  become_user: postgres
  when: db_allow_remote | bool
  notify: Restart postgresql

- name: Allow PostgreSQL from application subnet in firewall
  ansible.posix.firewalld:
    rich_rule: 'rule family="ipv4" source address="{{ db_allowed_cidr }}" port port="{{ db_port }}" protocol="tcp" accept'
    permanent: true
    immediate: true
    state: enabled
  when: db_allow_remote | bool
```

`roles/database/handlers/main.yml`:

```yaml
---
- name: Restart postgresql
  ansible.builtin.service:
    name: postgresql
    state: restarted
```

**Package compatibility note:** On AlmaLinux 10, verify availability of `python3-psycopg2`:

```bash
dnf list available python3-psycopg2
```

If the package is unavailable, install a compatible Python PostgreSQL driver provided by the distribution or install `psycopg2` via `pip3` on the database node. The `community.postgresql` collection requires a Python PostgreSQL driver on the managed node.

### 11.5 Group variables and Vault

`group_vars/all/main.yml`:

```yaml
---
ntp_server: pool.ntp.org
admin_email: admin@example.com
db_name: appdb
db_user: appuser
db_host: 10.10.10.127
db_port: 5432
db_password: "{{ vault_db_password }}"
```

Create the encrypted vault file:

```bash
ansible-vault create group_vars/all/vault.yml
```

Vault content:

```yaml
---
vault_db_password: "ReplaceWithStrongPassword"
```

`group_vars/web.yml`:

```yaml
---
webserver_title: "Ansible Managed Web Service"
```

`host_vars/node1.yml`:

```yaml
---
webserver_title: "node1 Web Service"
```

Variable resolution:

- `node1` receives `webserver_title` from `host_vars/node1.yml` (higher precedence than `group_vars/web.yml`).
- `node2` receives `webserver_title` from `group_vars/web.yml`.
- `db_password` resolves to the decrypted `vault_db_password` when the vault password is supplied.

### 11.6 `site.yml`

```yaml
---
- name: Baseline configuration for all managed nodes
  hosts: all
  become: true
  roles:
    - common

- name: Web tier configuration
  hosts: web
  become: true
  roles:
    - webserver

- name: Database tier configuration
  hosts: db
  become: true
  roles:
    - database
```

### 11.7 Execution and verification

```bash
cd /root/ansible-project
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --ask-vault-pass --check --diff
ansible-playbook site.yml --ask-vault-pass
```

Verification:

```bash
ansible all -m command -a "cat /etc/motd"
ansible db -m command -a "systemctl is-active postgresql"
ansible db -b --become-user postgres -m command -a "psql -l"
curl -s http://10.10.10.126 | head
curl -s http://10.10.10.127 | head
```

Expected:

- `/etc/motd` contains the managed-host banner.
- PostgreSQL service reports `active`.
- `psql -l` lists `appdb`.
- Both web nodes return the rendered index page.

### 11.8 Optional: database-backed PHP page

This section deploys a PHP page on port `8080` that connects to PostgreSQL on `node2`. The static site on port `80` remains unchanged.

`templates/app.conf.j2`:

```nginx
server {
    listen {{ app_port }};
    server_name {{ inventory_hostname }};
    root /usr/share/nginx/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php-fpm/www.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

`templates/index.php.j2`:

```php
<?php
$host = '{{ db_host }}';
$port = '{{ db_port }}';
$dbname = '{{ db_name }}';
$user = '{{ db_user }}';
$pass = '{{ db_password }}';

try {
    $dsn = "pgsql:host=$host;port=$port;dbname=$dbname";
    $pdo = new PDO($dsn, $user, $pass, [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
    echo "<h1>{{ webserver_title }}</h1>";
    echo "<p>Served by {{ inventory_hostname }}</p>";
    $stmt = $pdo->query("SELECT version()");
    $row = $stmt->fetch(PDO::FETCH_NUM);
    echo "<p>PostgreSQL: " . htmlspecialchars($row[0]) . "</p>";
} catch (Exception $e) {
    echo "<p>Database connection failed: " . htmlspecialchars($e->getMessage()) . "</p>";
}
?>
```

`db-backed-web.yml`:

```yaml
---
- name: Deploy database-backed PHP application on web tier
  hosts: web
  become: true

  vars:
    app_port: 8080

  tasks:
    - name: Install PHP and PostgreSQL driver
      ansible.builtin.dnf:
        name:
          - php
          - php-fpm
          - php-pgsql
        state: present

    - name: Configure PHP-FPM socket ownership for nginx
      ansible.builtin.lineinfile:
        path: /etc/php-fpm.d/www.conf
        regexp: '^;?listen\.{{ item.key }}\s*='
        line: "listen.{{ item.key }} = {{ item.value }}"
      loop:
        - { key: owner, value: nginx }
        - { key: group, value: nginx }
        - { key: mode, value: "0660" }
      notify: Restart php-fpm

    - name: Ensure php-fpm is running
      ansible.builtin.service:
        name: php-fpm
        state: started
        enabled: true

    - name: Allow PHP to connect to PostgreSQL over the network
      ansible.posix.seboolean:
        name: httpd_can_network_connect_db
        state: true
        persistent: true

    - name: Deploy nginx PHP server block
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/nginx/conf.d/app.conf
        mode: "0644"
      notify: Reload nginx

    - name: Deploy database-backed index page
      ansible.builtin.template:
        src: index.php.j2
        dest: /usr/share/nginx/html/index.php
        mode: "0644"
      no_log: true

    - name: Open application port in firewall
      ansible.posix.firewalld:
        port: "{{ app_port }}/tcp"
        permanent: true
        immediate: true
        state: enabled

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded

    - name: Restart php-fpm
      ansible.builtin.service:
        name: php-fpm
        state: restarted
```

Execution:

```bash
ansible-playbook db-backed-web.yml --ask-vault-pass
```

Verification:

```bash
curl -s http://10.10.10.126:8080 | head
curl -s http://10.10.10.127:8080 | head
```

If the page returns a database connection error, verify:

- PostgreSQL is listening on `10.10.10.127:5432`.
- The `pg_hba.conf` rule for `10.10.10.0/24` is present.
- The firewalld rich rule permits `5432/tcp` from `10.10.10.0/24`.
- SELinux boolean `httpd_can_network_connect_db` is enabled on the web nodes.
- The PHP-FPM socket is accessible by nginx (`/run/php-fpm/www.sock`).

---

## 12. Troubleshooting Matrix

| Symptom | Cause | Resolution |
|---|---|---|
| `Permission denied (publickey)` | Key not copied to remote root or wrong user/path | Run `ssh-copy-id -i /root/.ssh/id_ed25519.pub root@<ip>`; verify `inventory.ini` |
| `couldn't resolve module/action 'ansible.posix.firewalld'` | Collection missing | `ansible-galaxy collection install ansible.posix` |
| `FirewallD is not running` | Service not started | Ensure task starts `firewalld` before firewall module tasks |
| `Missing sudo password` or `sudo: command not found` | `sudo` absent or playbook uses `become` without sudo | Install `sudo` on managed nodes; or remove `become: true` under root model |
| `Host key verification failed` | SSH host key changed | Lab: `host_key_checking = False`; production: update `known_hosts` |
| `Failed to set permissions on temporary files` | `acl` missing for `become_user` | Install `acl` on managed node |
| PostgreSQL driver import failure | `python3-psycopg2` unavailable or module cannot import driver | Verify package availability; install compatible driver |
| `psql: error: connection ...` | `pg_hba.conf` or `listen_addresses` not configured | Verify database role tasks; restart PostgreSQL handler |
| Nginx 502 on PHP page | PHP-FPM socket permissions or SELinux | Verify socket ownership, `php-fpm` status, and `ausearch -m avc -ts recent` |
| YAML parse error | Tabs, indentation, unquoted `:` or `{{` | Re-indent with spaces; quote template strings |
| Vault password file not found | `vault_password_file` configured but absent | Use `--ask-vault-pass` or create the file with mode `600` |
| dnf lock error | Concurrent package transaction | Wait for the other `dnf` process to finish |

Diagnostic commands:

```bash
ansible-playbook site.yml -vvv
ansible-playbook site.yml --step
ansible-playbook site.yml --start-at-task "Install nginx"
ansible db -m command -a "systemctl status postgresql --no-pager"
ansible web -m command -a "tail -50 /var/log/nginx/error.log"
ansible web -m command -a "ausearch -m avc -ts recent"
```

---

## 13. Operational Cheat Sheet

```bash
# Inventory
ansible-inventory --graph
ansible all --list-hosts
ansible-inventory --host node1

# Connectivity
ansible all -m ping

# Ad-hoc package and service operations
ansible web -m ansible.builtin.dnf -a "name=nginx state=present"
ansible web -m ansible.builtin.service -a "name=nginx state=started"

# Playbook execution
ansible-playbook webserver-setup.yml
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --limit node1
ansible-playbook site.yml --tags config
ansible-playbook site.yml -e "var=value" -vvv

# Documentation and configuration
ansible-doc ansible.builtin.template
ansible-doc ansible.posix.firewalld
ansible-config dump --only-changed

# Collections and roles
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection list
ansible-galaxy init <role-name>

# Vault
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
ansible-vault view group_vars/all/vault.yml
ansible-vault encrypt_string 'secret' --name 'variable_name'

# Verification
curl -s http://10.10.10.126 | head
curl -s http://10.10.10.127 | head
ansible db -b --become-user postgres -m command -a "psql -l"
```

### Playbook skeleton

```yaml
---
- name: Play description
  hosts: group_name
  become: true
  vars:
    key: value
  roles:
    - role_name
  tasks:
    - name: Task description
      ansible.builtin.module_name:
        argument: value
      when: condition
      notify: handler_name
      tags: [tag_name]
  handlers:
    - name: handler_name
      ansible.builtin.service:
        name: service_name
        state: restarted
```

### System command reference

```bash
dnf install <package>
dnf remove <package>
dnf search <package>
systemctl status|start|stop|restart|enable --now <service>
firewall-cmd --list-all
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
getenforce
journalctl -u <service> -e
```

---

## Appendix A — Variable Precedence Reference

From lowest to highest priority:

1. Role `defaults/main.yml`
2. Inventory group variables
3. `group_vars/all`
4. `group_vars/<group>`
5. Inventory host variables
6. `host_vars/<host>`
7. Play `vars:`
8. Role `vars/main.yml`
9. Task and block `vars:`
10. `set_fact` and `register`
11. Extra vars via `-e`

Operational rule: place overridable defaults in role `defaults/`, environment-specific values in `group_vars/`, secrets in Vault, and one-off overrides on the command line with `-e`.

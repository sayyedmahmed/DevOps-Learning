# Ansible from Zero on CentOS: 3 Servers, Step by Step

A complete beginner-to-advanced guide. You build **3 CentOS servers** on your own hypervisor (Hyper-V, VMware, Proxmox, VirtualBox, KVM, any of them), make one the **control node**, and learn Ansible by managing the other two.

You do **not** need Vagrant. Everything is done inside the Linux servers.

---

## Table of Contents

1. [What is Ansible?](#1-what-is-ansible)
2. [Architecture and How It Works](#2-architecture-and-how-it-works)
3. [Create the 3 CentOS VMs](#3-create-the-3-centos-vms)
4. [Prepare All 3 Servers](#4-prepare-all-3-servers)
5. [Install Ansible on the Control Node](#5-install-ansible-on-the-control-node)
6. [Set Up Passwordless SSH](#6-set-up-passwordless-ssh)
7. [Project Setup: ansible.cfg and Inventory](#7-project-setup-ansiblecfg-and-inventory)
8. [Core Concepts](#8-core-concepts)
9. [Ad-hoc Commands](#9-ad-hoc-commands)
10. [Your First Playbook](#10-your-first-playbook)
11. [Variables, Facts, Conditions, Loops](#11-variables-facts-conditions-loops)
12. [Handlers](#12-handlers)
13. [Templates (Jinja2)](#13-templates-jinja2)
14. [group_vars and host_vars](#14-group_vars-and-host_vars)
15. [Roles](#15-roles)
16. [Ansible Vault (Secrets)](#16-ansible-vault-secrets)
17. [Tags, Check Mode, Error Handling, Blocks](#17-tags-check-mode-error-handling-blocks)
18. [Configuration Deep Dive](#18-configuration-deep-dive)
19. [Variable Precedence](#19-variable-precedence)
20. [Collections and Best Practices](#20-collections-and-best-practices)
21. [Mini Project: Web + Database Stack](#21-mini-project-web--database-stack)
22. [Troubleshooting](#22-troubleshooting)
23. [Cheat Sheet](#23-cheat-sheet)
24. [Practice Exercises and Next Steps](#24-practice-exercises-and-next-steps)

---

## 1. What is Ansible?

Ansible is an **automation tool**. Instead of logging in to many servers and typing commands by hand, you write what you want in a YAML file and Ansible makes it true on all servers.

- **Agentless**: nothing to install on the managed servers. It uses **SSH** and the **Python** already on the server.
- **Declarative**: you say "nginx must be installed", not "run dnf install nginx".
- **Idempotent**: running it twice is safe. If nothing needs changing, nothing changes.
- **Push model**: you run Ansible on one machine (control node) and it pushes changes out.

---

## 2. Architecture and How It Works

### 2.1 The lab

| VM name   | Role                              | IP address     |
|-----------|-----------------------------------|----------------|
| `control` | Control node (Ansible installed)  | `10.10.10.125` |
| `node1`   | Managed node (web server)         | `10.10.10.126` |
| `node2`   | Managed node (web + database)     | `10.10.10.127` |

All run **CentOS Stream 9**. (CentOS 7 and CentOS Linux 8 are end-of-life, so Stream 9 is the right choice. The same steps also work on Rocky Linux and AlmaLinux.)

### 2.2 Architecture diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                  YOUR PC  (Hypervisor: Hyper-V / VMware / ...)       │
│                                                                      │
│        Virtual network / switch   10.10.10.0/24                      │
│   ┌──────────────────┬──────────────────────┬──────────────────┐     │
│   │                  │                      │                  │     │
│   ▼                  ▼                      ▼                  │     │
│ ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │     │
│ │ VM 1: control│  │ VM 2: node1  │  │ VM 3: node2  │           │     │
│ │ 10.10.10.125 │  │ 10.10.10.126 │  │ 10.10.10.127 │           │     │
│ │              │  │              │  │              │           │     │
│ │ • ansible    │  │ • sshd       │  │ • sshd       │           │     │
│ │ • inventory  │SSH • python3    │  │ • python3    │           │     │
│ │ • playbooks  ├─►│ • nginx      │  │ • nginx      │           │     │
│ │ • roles      │  │ • firewalld  │  │ • PostgreSQL │           │     │
│ │ • vault      │  │              │  │ • firewalld  │           │     │
│ │ • SSH private├──┼──────────────┼─►│              │           │     │
│ │   key        │  │ has control's│  │ has control's│           │     │
│ └──────────────┘  │ public key   │  │ public key   │           │     │
│  CONTROL NODE     └──────────────┘  └──────────────┘           │     │
│                      MANAGED NODES (no Ansible installed)            │
└──────────────────────────────────────────────────────────────────────┘
```

### 2.3 What each part does

| Part | Purpose |
|------|---------|
| **Hypervisor** | Runs the virtual machines on your PC |
| **Virtual network `10.10.10.0/24`** | Lets the VMs reach each other on fixed IPs |
| **Control node** | The "boss". Holds Ansible, your playbooks, and the SSH private key |
| **Managed nodes** | The "workers". Receive configuration, run no Ansible software |
| **SSH** | The secure channel Ansible uses to reach managed nodes |
| **Python 3 on nodes** | Ansible copies tiny Python modules there and runs them |
| **sudo** | Lets Ansible do admin tasks (install packages, edit system files) |

### 2.4 What happens when you run a playbook

```
 You type: ansible-playbook site.yml
        │
        ▼
 ┌───────────────────────── CONTROL NODE 10.10.10.125 ─────────────────┐
 │ 1. Read ansible.cfg   (settings)                                    │
 │ 2. Read inventory     (which hosts, groups, variables)              │
 │ 3. Read playbook      (which tasks, in what order)                  │
 │ 4. For each host, in parallel:  open an SSH connection ───────┐     │
 └───────────────────────────────────────────────────────────────┼─────┘
                                                                 ▼
 ┌──────────────────── MANAGED NODE 10.10.10.126 / .127 ───────────────┐
 │ a. Gather facts (OS, IP, RAM) with the "setup" module               │
 │ b. For each task:                                                   │
 │      - copy a small Python module to a temp folder                  │
 │      - run it with the task's arguments                             │
 │      - module compares current state vs desired state               │
 │      - changes things ONLY if they differ                           │
 │      - returns JSON: ok / changed / failed                          │
 │      - delete the temp files                                        │
 └─────────────────────────────────────────────────────────────────────┘
        │
        ▼
 Control node prints results and the PLAY RECAP
```

Remember:
- Nothing permanent is installed on managed nodes by Ansible.
- Each task runs on **all hosts** before the next task starts.
- Hosts are handled **in parallel** (the `forks` setting).

---

## 3. Create the 3 CentOS VMs

### 3.1 Download the ISO

Download **CentOS Stream 9** (x86_64, the "boot" or "dvd" ISO) from https://www.centos.org/download/.

### 3.2 Create three VMs in your hypervisor

| Setting | Value |
|---------|-------|
| Names | `control`, `node1`, `node2` |
| CPU | 1-2 vCPU |
| RAM | 2 GB each (1.5 GB minimum) |
| Disk | 20 GB each |
| Network | All three on the **same virtual network/switch**, with internet access (to download packages) |

Hypervisor notes:

- **Hyper-V**: use an *External* switch (bridged), or an *Internal* switch plus NAT. Generation 2 VMs need Secure Boot set to *Microsoft UEFI Certificate Authority* (or disabled) to boot Linux.
- **VMware / VirtualBox**: use *Bridged* or *NAT Network* (not plain NAT, because plain NAT isolates the VMs from each other).
- **Proxmox / KVM**: attach all VMs to the same bridge (for example `vmbr0`).

### 3.3 Install CentOS on each VM

In the installer:

1. Language and keyboard: your choice.
2. **Software Selection**: *Minimal Install*.
3. **Installation Destination**: automatic partitioning is fine.
4. **Network**: turn it **On** (you will set the static IP in the next section).
5. **Root password**: set one.
6. **Create user**: username `ansible` on **all three servers**, tick *Make this user administrator*, set a password.
7. Install, reboot, and log in.

> Use the **same username (`ansible`)** on all three. This keeps the setup simple.

---

## 4. Prepare All 3 Servers

Do these steps on **each** server (`control`, `node1`, `node2`). Change the values marked in the table.

| Server  | Hostname  | IP               |
|---------|-----------|------------------|
| control | `control` | `10.10.10.125/24`|
| node1   | `node1`   | `10.10.10.126/24`|
| node2   | `node2`   | `10.10.10.127/24`|

> Replace `10.10.10.1` below with **your real gateway** (the router/NAT address of your virtual network). If your virtual network is not `10.10.10.0/24`, tell your hypervisor to use it or adapt the IPs.

### 4.1 Set the hostname

```bash
sudo hostnamectl set-hostname control      # use node1 / node2 on the others
```

### 4.2 Set a static IP with NetworkManager

Find the connection name:

```bash
nmcli con show
```

You will see something like `ens160`, `ens33`, or `enp0s3`. Then (example for `control`):

```bash
sudo nmcli con mod "ens160" \
  ipv4.method manual \
  ipv4.addresses 10.10.10.125/24 \
  ipv4.gateway 10.10.10.1 \
  ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli con up "ens160"
```

Use `.126` on node1 and `.127` on node2. Check:

```bash
ip a
ping -c 2 10.10.10.1
ping -c 2 google.com
```

### 4.3 Add hostnames to `/etc/hosts`

```bash
sudo tee -a /etc/hosts <<'EOF'
10.10.10.125 control
10.10.10.126 node1
10.10.10.127 node2
EOF
```

### 4.4 Update the system

```bash
sudo dnf -y update
```

### 4.5 Make sure SSH is running

```bash
sudo systemctl enable --now sshd
systemctl status sshd
```

### 4.6 Allow `ansible` to use sudo without a password

Ansible runs many commands with sudo and cannot type a password for each. Only on the **managed nodes** (node1, node2) it is required; doing it on all three is fine for a lab:

```bash
echo "ansible ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/ansible
sudo chmod 440 /etc/sudoers.d/ansible
```

### 4.7 Check connectivity from `control`

```bash
ping -c 2 node1
ping -c 2 node2
```

Both must reply before you continue.

---

## 5. Install Ansible on the Control Node

Only on `control`, logged in as `ansible`:

```bash
sudo dnf -y install ansible-core
ansible --version
```

`ansible-core` is the engine. Extra modules come as **collections**. Install the ones we use in this guide:

```bash
ansible-galaxy collection install ansible.posix community.general community.postgresql
```

(Needs internet access. Collections install into `~/.ansible/collections`.)

Optional tools:

```bash
sudo dnf -y install python3-pip git
pip3 install --user ansible-lint yamllint
```

---

## 6. Set Up Passwordless SSH

On `control` as user `ansible`:

### 6.1 Create a key pair

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
```

- `~/.ssh/id_ed25519` is the **private key** (never share it).
- `~/.ssh/id_ed25519.pub` is the **public key** (goes on the nodes).

### 6.2 Copy the public key to the nodes

```bash
ssh-copy-id ansible@10.10.10.126
ssh-copy-id ansible@10.10.10.127
```

Type `yes` for the fingerprint and enter the `ansible` password once.

### 6.3 Test

```bash
ssh ansible@10.10.10.126 hostname
ssh ansible@10.10.10.127 hostname
```

You should see `node1` and `node2` with **no password prompt**. This is exactly what Ansible depends on.

| Check | What it proves |
|-------|----------------|
| `ansible --version` | Ansible is installed |
| `ssh ... hostname` works without password | Network + key-based login are correct |
| Output `node1` / `node2` | You really ran a command on the other servers |

---

## 7. Project Setup: ansible.cfg and Inventory

```bash
mkdir -p ~/ansible-project
cd ~/ansible-project
```

### 7.1 Inventory (`inventory.ini`)

```ini
[web]
node1 ansible_host=10.10.10.126
node2 ansible_host=10.10.10.127

[db]
node2

[all:vars]
ansible_user=ansible
ansible_ssh_private_key_file=~/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
```

- `[web]` and `[db]` are **groups**. A host can be in several groups (`node2` is in both).
- `ansible_host` gives the real IP for a short name.
- `[all:vars]` applies to every host.

### 7.2 `ansible.cfg`

Ansible reads this automatically from the current directory:

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
retry_files_enabled = False
forks = 10
interpreter_python = auto_silent

[privilege_escalation]
become = False
become_method = sudo
become_user = root
become_ask_pass = False
```

### 7.3 Test the inventory

```bash
ansible-inventory --graph
ansible all --list-hosts
```

Expected:

```
@all:
  |--@ungrouped:
  |--@web:
  |  |--node1
  |  |--node2
  |--@db:
  |  |--node2
```

---

## 8. Core Concepts

| Term          | Meaning                                                              |
|---------------|----------------------------------------------------------------------|
| Control node  | The machine where you run Ansible                                    |
| Managed node  | A server Ansible configures                                          |
| Inventory     | File listing hosts and groups                                        |
| Module        | A small tool that does one job (install package, copy file, ...)     |
| Task          | One call to one module with arguments                                |
| Play          | A set of tasks applied to a group of hosts                           |
| Playbook      | A YAML file with one or more plays                                   |
| Role          | A reusable, structured bundle of tasks, files, templates, variables  |
| Handler       | A task that runs only when notified (for example restart a service)  |
| Facts         | Information Ansible gathers about each host (OS, IP, RAM, ...)       |
| Collection    | A package of modules, roles, and plugins                             |
| Vault         | Encryption for secrets                                               |

### YAML in 60 seconds

- Indent with **spaces, never tabs** (use 2).
- `key: value` is a dictionary item.
- `- item` is a list item.

```yaml
name: Alice
age: 30
fruits:
  - apple
  - banana
address:
  city: Paris
  zip: "75001"
```

---

## 9. Ad-hoc Commands

One-off commands without a playbook:

```
ansible <hosts> -m <module> -a "<arguments>"
```

### 9.1 Ping

```bash
ansible all -m ping
```

Green `"ping": "pong"` on both nodes means Ansible works end to end.

### 9.2 Run commands

```bash
ansible all -m command -a "uptime"
ansible web -m shell -a "df -h | head -5"
ansible db  -m command -a "hostname"
```

Use `command` normally; use `shell` only when you need pipes or redirects.

### 9.3 Become root (`-b`)

```bash
ansible web -b -m ansible.builtin.dnf -a "name=tree state=present"
```

Run it again. The result changes from **CHANGED** (yellow) to **SUCCESS** (green). That is idempotency.

### 9.4 More examples

```bash
# Copy a file
echo "Hello from Ansible" > hello.txt
ansible all -m copy -a "src=hello.txt dest=/tmp/hello.txt"

# Create a directory
ansible all -m file -a "path=/tmp/mydir state=directory mode=0755"

# Facts
ansible node1 -m setup -a "filter=ansible_distribution*"

# Services
ansible web -b -m service -a "name=sshd state=started"

# Remove a package
ansible web -b -m dnf -a "name=tree state=absent"
```

### 9.5 Useful flags

| Flag            | Meaning                              |
|-----------------|--------------------------------------|
| `-i FILE`       | Use a specific inventory             |
| `-m MODULE`     | Module to run                        |
| `-a "ARGS"`     | Module arguments                     |
| `-b`            | Become root (sudo)                   |
| `-u USER`       | Remote user                          |
| `-l PATTERN`    | Limit to matching hosts              |
| `-v` / `-vvv`   | More verbose output                  |
| `--list-hosts`  | Show which hosts would be targeted   |

---

## 10. Your First Playbook

Create `first-playbook.yml`:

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

    - name: Make sure firewalld is running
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

### 10.1 Anatomy

- `- name:` at the top is the **play**.
- `hosts: web` is the target group from the inventory.
- `become: true` uses sudo for all tasks.
- `tasks:` is the ordered list; each task has a `name` and one module.

### 10.2 Run it

```bash
ansible-playbook first-playbook.yml
```

Output meanings:

- `ok` = already correct
- `changed` = Ansible changed something
- `failed` = error
- `PLAY RECAP` = summary per host

Run it **again**: `changed=0`.

Test from the control node:

```bash
curl http://10.10.10.126
curl http://10.10.10.127
```

You should see the nginx test page.

### 10.3 What just happened

1. Ansible read `inventory.ini`, found `node1` and `node2` in `web`.
2. It connected over SSH as `ansible` using the private key.
3. **Gathering Facts**: collected OS, IP, memory.
4. **Install nginx**: the `dnf` module saw nginx was missing, installed it -> `changed`.
5. **Start nginx**: the `service` module started and enabled it -> `changed`.
6. **Firewall**: opened port 80 permanently and immediately -> `changed`.
7. Second run: everything already matched -> `changed=0`.

### 10.4 Syntax check

```bash
ansible-playbook first-playbook.yml --syntax-check
```

### 10.5 Common modules

| Module                                    | Purpose                              |
|-------------------------------------------|--------------------------------------|
| `ansible.builtin.dnf`                     | Install packages (CentOS/RHEL)       |
| `ansible.builtin.package`                 | Install packages (any OS)            |
| `ansible.builtin.service` / `systemd`     | Manage services                      |
| `ansible.posix.firewalld`                 | Manage firewalld rules               |
| `ansible.posix.selinux`                   | Set SELinux mode                     |
| `ansible.posix.seboolean`                 | Toggle SELinux booleans              |
| `ansible.builtin.copy`                    | Copy files                           |
| `ansible.builtin.template`                | Render Jinja2 template to a file     |
| `ansible.builtin.file`                    | Files, directories, permissions      |
| `ansible.builtin.lineinfile`              | Ensure a line exists in a file       |
| `ansible.builtin.user` / `group`          | Manage users and groups              |
| `ansible.builtin.command` / `shell`       | Run commands                         |
| `ansible.builtin.get_url`                 | Download files                       |
| `ansible.builtin.debug`                   | Print messages or variables          |
| `ansible.builtin.reboot`                  | Reboot and wait                      |

Read docs offline:

```bash
ansible-doc ansible.builtin.dnf
ansible-doc ansible.posix.firewalld
```

---

## 11. Variables, Facts, Conditions, Loops

### 11.1 Variables

`vars-demo.yml`:

```yaml
---
- name: Variables demo
  hosts: all
  become: true
  vars:
    app_name: myapp
    packages:
      - git
      - curl
      - vim-enhanced

  tasks:
    - name: Show a variable
      ansible.builtin.debug:
        msg: "Application name is {{ app_name }}"

    - name: Install packages from a list
      ansible.builtin.dnf:
        name: "{{ packages }}"
        state: present
```

Use `{{ variable }}`. If a value **starts** with `{{`, wrap it in quotes. Override from the command line (highest priority):

```bash
ansible-playbook vars-demo.yml -e "app_name=otherapp"
```

### 11.2 Facts

Collected automatically at the start of each play.

```yaml
---
- name: Facts demo
  hosts: all
  tasks:
    - name: Print some facts
      ansible.builtin.debug:
        msg: >
          {{ inventory_hostname }} runs {{ ansible_distribution }}
          {{ ansible_distribution_version }} (family {{ ansible_os_family }})
          with {{ ansible_memtotal_mb }} MB RAM and IP
          {{ ansible_default_ipv4.address }}
```

On CentOS: `ansible_distribution` is `CentOS`, `ansible_os_family` is `RedHat`. Disable fact gathering for speed with `gather_facts: false`.

### 11.3 Registering results

```yaml
    - name: Check disk space
      ansible.builtin.command: df -h /
      register: disk_result
      changed_when: false

    - name: Show result
      ansible.builtin.debug:
        var: disk_result.stdout_lines
```

### 11.4 Conditionals (`when`)

```yaml
    - name: Only on RedHat family
      ansible.builtin.debug:
        msg: "This is a RedHat-family system"
      when: ansible_os_family == "RedHat"

    - name: Only with more than 900 MB RAM
      ansible.builtin.debug:
        msg: "Enough memory"
      when: ansible_memtotal_mb > 900

    - name: Combine conditions (AND)
      ansible.builtin.debug:
        msg: "CentOS 9"
      when:
        - ansible_distribution == "CentOS"
        - ansible_distribution_major_version == "9"
```

(No `{{ }}` inside `when`.)

### 11.5 Loops

```yaml
    - name: Create several users
      ansible.builtin.user:
        name: "{{ item }}"
        state: present
        shell: /bin/bash
      loop:
        - alice
        - bob
        - carol
      become: true

    - name: Loop over dictionaries
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        append: true
      loop:
        - { name: dave, groups: wheel }
        - { name: erin, groups: users }
      become: true
```

---

## 12. Handlers

A **handler** runs only when notified by a task that reported `changed`, and runs **once at the end** of the play.

```yaml
---
- name: Handler demo
  hosts: web
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Change the default page
      ansible.builtin.copy:
        content: "<h1>Hello from {{ inventory_hostname }}</h1>\n"
        dest: /usr/share/nginx/html/index.html
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Run twice. The first run restarts nginx, the second does not.

Force handlers to run mid-play: `- ansible.builtin.meta: flush_handlers`.

---

## 13. Templates (Jinja2)

Templates are files with variables inside. Ansible fills them in per host.

```bash
mkdir templates
```

`templates/index.html.j2`:

```html
<!DOCTYPE html>
<html>
<head><title>{{ site_title }}</title></head>
<body>
  <h1>{{ site_title }}</h1>
  <p>Served by <strong>{{ inventory_hostname }}</strong></p>
  <p>OS: {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
  <p>IP: {{ ansible_default_ipv4.address }}</p>

  {% if show_packages %}
  <h2>Packages we manage</h2>
  <ul>
  {% for pkg in managed_packages %}
    <li>{{ pkg }}</li>
  {% endfor %}
  </ul>
  {% endif %}
</body>
</html>
```

`template-playbook.yml`:

```yaml
---
- name: Deploy a templated web page
  hosts: web
  become: true
  vars:
    site_title: "My Ansible Lab"
    show_packages: true
    managed_packages: [nginx, git, curl]

  tasks:
    - name: Install nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Deploy index page from template
      ansible.builtin.template:
        src: index.html.j2
        dest: /usr/share/nginx/html/index.html
        owner: root
        group: root
        mode: "0644"
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

Run it and `curl` both nodes. Each page shows its own hostname and IP.

Handy Jinja2 filters:

```jinja
{{ name | upper }}
{{ name | default("unknown") }}
{{ list | join(", ") }}
{{ number | int + 5 }}
{{ path | basename }}
{{ some_dict | to_nice_json }}
```

---

## 14. group_vars and host_vars

```
ansible-project/
├── ansible.cfg
├── inventory.ini
├── group_vars/
│   ├── all.yml        # every host
│   └── web.yml        # group "web"
└── host_vars/
    └── node1.yml      # only node1
```

```bash
mkdir group_vars host_vars
```

`group_vars/all.yml`:

```yaml
---
ntp_server: pool.ntp.org
admin_email: admin@example.com
```

`group_vars/web.yml`:

```yaml
---
site_title: "Web Group Site"
```

`host_vars/node1.yml`:

```yaml
---
site_title: "Special node1 Site"
```

Ansible loads these automatically. host_vars beat group_vars:

```bash
ansible node1 -m debug -a "var=site_title"
ansible node2 -m debug -a "var=site_title"
```

---

## 15. Roles

Roles split large projects into reusable pieces.

### 15.1 Create a role

```bash
mkdir roles
cd roles
ansible-galaxy init webserver
cd ..
```

Layout:

```
roles/webserver/
├── defaults/main.yml    # default variables (lowest priority, easy to override)
├── files/               # static files
├── handlers/main.yml    # handlers
├── meta/main.yml        # metadata, dependencies
├── tasks/main.yml       # the tasks
├── templates/           # Jinja2 templates
├── tests/
└── vars/main.yml        # role variables (high priority)
```

### 15.2 Fill the role

`roles/webserver/defaults/main.yml`:

```yaml
---
webserver_port: 80
webserver_title: "Default Title"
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

- name: Open the web port in the firewall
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
# Managed by Ansible - do not edit by hand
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
```

> SELinux note: ports 80, 443, 8080, 8008, 8009 and 8443 are already allowed for web servers. For other ports use `community.general.seport` or `semanage port -a -t http_port_t -p tcp PORT`.

### 15.3 Use the role

`site.yml`:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true
  roles:
    - role: webserver
      vars:
        webserver_title: "Hello from a role!"
```

```bash
ansible-playbook site.yml
```

### 15.4 Ansible Galaxy (community roles)

```bash
ansible-galaxy search nginx
ansible-galaxy role list
```

Dependencies in `requirements.yml`:

```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
  - name: community.postgresql
```

```bash
ansible-galaxy install -r requirements.yml
```

---

## 16. Ansible Vault (Secrets)

Never store passwords in plain text.

### 16.1 Encrypt a file

```bash
mkdir -p group_vars/db
ansible-vault create group_vars/db/vault.yml
```

Choose a password, then enter:

```yaml
vault_db_password: "SuperSecret123"
```

Other commands:

```bash
ansible-vault view group_vars/db/vault.yml
ansible-vault edit group_vars/db/vault.yml
ansible-vault encrypt somefile.yml
ansible-vault decrypt somefile.yml
ansible-vault rekey group_vars/db/vault.yml
```

### 16.2 Encrypt one string

```bash
ansible-vault encrypt_string 'SuperSecret123' --name 'db_password'
```

### 16.3 Use it

```bash
ansible-playbook site.yml --ask-vault-pass

# or with a password file (keep it out of git!)
echo "mypassword" > ~/.vault_pass
chmod 600 ~/.vault_pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass
```

Or in `ansible.cfg`:

```ini
[defaults]
vault_password_file = ~/.vault_pass
```

### 16.4 Best practice

Create a plain file that points to the vaulted variable:

```yaml
# group_vars/db/main.yml
db_password: "{{ vault_db_password }}"
```

Now you can see which variables exist without exposing the values.

---

## 17. Tags, Check Mode, Error Handling, Blocks

### 17.1 Tags

```yaml
  tasks:
    - name: Install packages
      ansible.builtin.dnf:
        name: [git, curl]
        state: present
      tags: [packages]

    - name: Deploy config
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/app.conf
      tags: [config]
```

```bash
ansible-playbook site.yml --tags config
ansible-playbook site.yml --skip-tags packages
ansible-playbook site.yml --list-tags
```

### 17.2 Dry run

```bash
ansible-playbook site.yml --check          # simulate, change nothing
ansible-playbook site.yml --check --diff   # also show file differences
```

### 17.3 Limit hosts

```bash
ansible-playbook site.yml --limit node1
ansible-playbook site.yml --list-hosts
```

### 17.4 Error handling

```yaml
    - name: This might fail but we continue
      ansible.builtin.command: /bin/false
      ignore_errors: true

    - name: Retry until it works
      ansible.builtin.uri:
        url: http://localhost
      register: result
      until: result.status == 200
      retries: 5
      delay: 3

    - name: Custom failure rule
      ansible.builtin.command: echo "ERROR found"
      register: out
      failed_when: "'ERROR' in out.stdout"
```

### 17.5 Blocks: rescue and always (try / catch / finally)

```yaml
    - name: Safe deployment
      block:
        - name: Try something risky
          ansible.builtin.command: /bin/false
      rescue:
        - name: Runs if the block failed
          ansible.builtin.debug:
            msg: "Recovering..."
      always:
        - name: Always runs
          ansible.builtin.debug:
            msg: "Cleanup done"
```

### 17.6 Rolling updates

```yaml
- hosts: web
  serial: 1            # one host at a time
  max_fail_percentage: 0
```

---

## 18. Configuration Deep Dive

### 18.1 Where Ansible looks for config (first found wins)

1. `ANSIBLE_CONFIG` environment variable
2. `./ansible.cfg` (current directory)
3. `~/.ansible.cfg`
4. `/etc/ansible/ansible.cfg`

```bash
ansible --version                       # shows the config file in use
ansible-config dump --only-changed
ansible-config list | head -50
```

### 18.2 A richer config

```ini
[defaults]
inventory            = ./inventory.ini
roles_path           = ./roles
remote_user          = ansible
private_key_file     = ~/.ssh/id_ed25519
host_key_checking    = False
forks                = 20
timeout              = 30
gathering            = smart
fact_caching         = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600
retry_files_enabled  = False
callbacks_enabled    = ansible.posix.profile_tasks, ansible.posix.timer
interpreter_python   = auto_silent
vault_password_file  = ~/.vault_pass

[privilege_escalation]
become               = True
become_method        = sudo
become_user          = root
become_ask_pass      = False

[ssh_connection]
pipelining           = True
ssh_args             = -o ControlMaster=auto -o ControlPersist=60s
```

| Setting              | Effect                                                        |
|----------------------|---------------------------------------------------------------|
| `forks`              | How many hosts are handled in parallel                        |
| `gathering = smart`  | Gather facts once and reuse cached ones                       |
| `fact_caching`       | Store facts between runs for speed                            |
| `pipelining`         | Fewer SSH operations, faster runs                             |
| `ControlPersist`     | Reuse SSH connections                                         |
| `callbacks_enabled`  | `profile_tasks` shows time per task                           |
| `host_key_checking`  | Disable only in labs; keep **True** in production             |
| `vault_password_file`| Remove this line if you do not have the file, or runs fail    |

Environment variables work too: `ANSIBLE_FORKS=10 ansible-playbook site.yml`.

### 18.3 Inventory in YAML format

`inventory.yml`:

```yaml
all:
  vars:
    ansible_user: ansible
    ansible_ssh_private_key_file: ~/.ssh/id_ed25519
  children:
    web:
      hosts:
        node1:
          ansible_host: 10.10.10.126
        node2:
          ansible_host: 10.10.10.127
    db:
      hosts:
        node2:
```

Host patterns:

```bash
ansible 'web' -m ping            # group
ansible 'web:db' -m ping         # union
ansible 'web:&db' -m ping        # intersection
ansible 'web:!db' -m ping        # exclusion
ansible 'node*' -m ping          # wildcard
```

### 18.4 Connection variables

```ini
ansible_host=IP
ansible_port=22
ansible_user=ansible
ansible_password=...                 # use vault!
ansible_ssh_private_key_file=~/.ssh/key
ansible_become=true
ansible_become_password=...          # use vault!
ansible_python_interpreter=/usr/bin/python3
ansible_connection=ssh               # or local, winrm, docker
```

---

## 19. Variable Precedence

When the same variable is defined in several places, the **higher** one wins. Simplified, lowest to highest:

1. Role `defaults/main.yml` (lowest, made to be overridden)
2. Inventory group vars
3. `group_vars/all`
4. `group_vars/<group>`
5. Inventory host vars
6. `host_vars/<host>`
7. Play `vars:`
8. Role `vars/main.yml`
9. Task and block `vars:`
10. `set_fact` and `register`
11. Extra vars `-e` (**always wins**)

Rule of thumb: defaults in role `defaults/`, environment-specific values in `group_vars/`, secrets in Vault, one-off overrides with `-e`.

---

## 20. Collections and Best Practices

### 20.1 Collections

Modules live in collections. Use **fully qualified names (FQCN)**:

```yaml
ansible.builtin.copy:
ansible.posix.firewalld:
community.general.timezone:
community.postgresql.postgresql_db:
```

```bash
ansible-galaxy collection install community.general
ansible-galaxy collection list
```

### 20.2 Best practices checklist

- Name every task clearly; the name is your log message.
- Prefer modules over `command` / `shell` (modules are idempotent).
- If you must use `command` / `shell`, add `changed_when`, `creates`, or `removes`.
- Always set `state:` explicitly.
- Use roles and `group_vars` to avoid repetition.
- Keep secrets in Vault; never commit plain passwords.
- Put everything in **git**.
- Lint: `ansible-lint site.yml` and `yamllint .`
- Test with `--check --diff`, then run on one host with `--limit`.
- Keep SELinux **enforcing**; fix with proper contexts and booleans instead of disabling it.
- Use separate inventories for dev, staging, and production.

### 20.3 Recommended project layout

```
ansible-project/
├── ansible.cfg
├── inventories/
│   ├── dev/
│   │   ├── hosts.ini
│   │   └── group_vars/
│   └── prod/
│       ├── hosts.ini
│       └── group_vars/
├── playbooks/
│   ├── site.yml
│   └── webservers.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   └── database/
├── requirements.yml
└── README.md
```

---

## 21. Mini Project: Web + Database Stack

Goal: apply everything. A `common` role for all servers, `webserver` on `web`, PostgreSQL on `db`.

### 21.1 Common role

```bash
cd roles && ansible-galaxy init common && cd ..
```

`roles/common/defaults/main.yml`:

```yaml
---
common_packages: [git, curl, vim-enhanced, tar, bind-utils, net-tools, firewalld]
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

- name: Create an ops user in the wheel group
  ansible.builtin.user:
    name: ops
    groups: wheel
    append: true
    shell: /bin/bash
    state: present

- name: Install a login banner
  ansible.builtin.template:
    src: motd.j2
    dest: /etc/motd
    mode: "0644"
```

`roles/common/templates/motd.j2`:

```
*** {{ inventory_hostname }} - managed by Ansible ***
Groups: {{ group_names | join(", ") }}
Do not change settings by hand.
```

### 21.2 Database role

```bash
cd roles && ansible-galaxy init database && cd ..
```

`roles/database/defaults/main.yml`:

```yaml
---
db_name: appdb
db_user: appuser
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

- name: Initialize the PostgreSQL database cluster (only once)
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
```

`db_password` comes from the Vault file in Section 16 (`group_vars/db/main.yml` points to `vault_db_password`).

The `acl` package is needed so Ansible can switch to the unprivileged `postgres` user with `become_user`.

### 21.3 Top-level playbook

`site.yml`:

```yaml
---
- name: Baseline for every server
  hosts: all
  become: true
  roles:
    - common

- name: Web servers
  hosts: web
  become: true
  roles:
    - role: webserver
      vars:
        webserver_title: "Production-like Site"

- name: Database servers
  hosts: db
  become: true
  roles:
    - database
```

### 21.4 Run safely

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff     # some tasks may show errors in check mode on a fresh host; that is normal
ansible-playbook site.yml --ask-vault-pass
```

### 21.5 Verify

```bash
ansible all -m command -a "cat /etc/motd"
ansible db -b -m command -a "systemctl is-active postgresql"
ansible db -b --become-user postgres -m command -a "psql -l"
curl http://10.10.10.126
curl http://10.10.10.127
```

---

## 22. Troubleshooting

| Problem | Fix |
|---------|-----|
| `UNREACHABLE! Permission denied (publickey)` | Check `ansible_user`, key path, and that you ran `ssh-copy-id` to that node. |
| `Connection timed out` / cannot ping | Wrong IP, gateway, or the VMs are on different virtual networks. |
| `Host key verification failed` | Set `host_key_checking = False` in the lab. |
| `Missing sudo password` | Add `become: true` and create `/etc/sudoers.d/ansible` with `NOPASSWD` (Section 4.6). |
| `couldn't resolve module/action 'ansible.posix.firewalld'` | Install collections: `ansible-galaxy collection install ansible.posix community.general community.postgresql` |
| `FirewallD is not running` | Start it: `systemctl enable --now firewalld` (or add the service task before the firewalld task). |
| Website works locally but not from control | Firewall not opened, or wrong port. Check `sudo firewall-cmd --list-all` on the node. |
| nginx fails to start | `sudo nginx -t` and `journalctl -u nginx`. Check SELinux: `sudo ausearch -m avc -ts recent`. |
| `Failed to set permissions on the temporary files` (become_user) | Install `acl` on the node. |
| YAML error "mapping values are not allowed here" | Fix indentation; spaces not tabs; quote values containing `:` or `{{`. |
| dnf lock / slow | Wait a minute; another dnf process may be running. |
| `The vault password file ... was not found` | Create `~/.vault_pass` or remove `vault_password_file` from `ansible.cfg`. |
| Weird behavior | Add `-vvv` for full debug output. |

Helpers:

```bash
ansible-playbook site.yml -vvv
ansible-playbook site.yml --step                          # confirm each task
ansible-playbook site.yml --start-at-task "Install nginx"
```

Debug a variable:

```yaml
- ansible.builtin.debug:
    var: some_variable
```

SELinux quick commands:

```bash
getenforce
sudo ausearch -m avc -ts recent
sudo setsebool -P httpd_can_network_connect 1
```

---

## 23. Cheat Sheet

```bash
# Inventory
ansible-inventory --graph
ansible all --list-hosts

# Ad-hoc
ansible all -m ping
ansible web -b -m dnf -a "name=nginx state=present"
ansible all -m setup -a "filter=ansible_os_family"

# Playbooks
ansible-playbook site.yml
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --limit node1 --tags config
ansible-playbook site.yml -e "var=value" -vvv

# Docs and config
ansible-doc ansible.builtin.template
ansible-config dump --only-changed

# Roles and collections
ansible-galaxy init myrole
ansible-galaxy install -r requirements.yml

# Vault
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-vault encrypt_string 'value' --name 'var_name'
```

Playbook skeleton:

```yaml
---
- name: What this play does
  hosts: group_name
  become: true
  vars:
    key: value
  roles:
    - some_role
  tasks:
    - name: What this task does
      ansible.builtin.module_name:
        arg: value
      when: condition
      notify: handler name
      tags: [tag]
  handlers:
    - name: handler name
      ansible.builtin.service:
        name: x
        state: restarted
```

CentOS commands worth knowing:

```bash
sudo dnf install PKG        sudo dnf remove PKG        dnf search PKG
sudo systemctl status|start|stop|restart|enable --now SERVICE
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload
getenforce                  journalctl -u SERVICE -e
```

---

## 24. Practice Exercises and Next Steps

### Exercises

1. Use ad-hoc commands to check free disk space and memory on all servers.
2. Write a playbook that creates a user `student` with a home directory on all nodes.
3. Write a playbook that opens ports 80 and 443 with `ansible.posix.firewalld` on `web` hosts.
4. Create a template for `/etc/motd` showing hostname, OS, and RAM from facts.
5. Change the nginx port to `8080` using a variable in `group_vars/web.yml` and confirm with `curl`. Verify the handler only runs when needed.
6. Store a password in Vault and use it in a task that writes a config file with `no_log: true`.
7. Add a rolling update with `serial: 1` to your web play.
8. Use `block` / `rescue` to try a deployment and roll back on failure.
9. Convert the INI inventory to YAML and split into `dev` and `prod` inventories.
10. Use `ansible.posix.selinux` to confirm SELinux is `enforcing`, and `ansible.posix.seboolean` to set a boolean.
11. Run `ansible-lint` and fix every warning.

### Next steps

- **Multi-OS roles**: support CentOS and Ubuntu using `ansible_os_family` (`dnf` vs `apt`).
- **Dynamic inventory**: cloud providers via inventory plugins.
- **Custom modules and filters**: write your own in Python.
- **Testing**: learn **Molecule** to test roles automatically.
- **CI/CD**: run playbooks from GitHub Actions or GitLab CI.
- **AWX / Ansible Automation Platform**: web UI, RBAC, scheduling.
- Docs: https://docs.ansible.com and the book *Ansible for DevOps* by Jeff Geerling.

### Tip: snapshots

Take a hypervisor **snapshot** of all 3 VMs right after Section 6 (clean base). If you break something, restore it and try again. This is the fastest way to learn.

---

**Happy automating!** Run everything several times, break things on purpose, and restore from snapshots.

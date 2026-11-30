# Ansible Quick Reference

Agentless configuration management, provisioning, and automation tool using YAML playbooks over SSH.

---

## 1. Essential CLI, Ad-Hoc & Vault Commands

```bash
# Ad-hoc commands
ansible all -i inventory.ini -m ping
ansible webservers -i inventory.ini -m shell -a "uptime" --become

# Playbook execution
ansible-playbook playbook.yml -i inventory.ini
ansible-playbook playbook.yml --extra-vars "version=1.2.3 env=prod"
ansible-playbook playbook.yml --tags "packages,configuration"
ansible-playbook playbook.yml --check --diff        # dry-run + file diff
ansible-playbook playbook.yml -vvv                  # verbose logging (-v to -vvvv)
ansible-playbook playbook.yml -kK                   # -k SSH pass, -K sudo/become pass
ansible-playbook playbook.yml --ask-become-pass     # prompt for sudo password (replaces deprecated --ask-sudo-pass)

# Roles & Linting
ansible-galaxy init my_role
ansible-galaxy install -r requirements.yml
ansible-lint playbook.yml

# Ansible Vault (encrypt secrets)
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-vault view secrets.yml
ansible-vault encrypt sensitive.txt --vault-password-file=vaultpass.txt
ansible-vault encrypt_string 'SuperSecret' --name 'db_password'
ansible-playbook playbook.yml --vault-password-file=vaultpass.txt
```

---

## 2. Inventory & `ansible.cfg`

### Static Inventory (`inventory.ini`)

```ini
[webservers]
web1.example.com ansible_host=10.0.1.10 ansible_user=ubuntu
web2.example.com ansible_host=10.0.1.11 ansible_user=ubuntu

[webservers:vars]
http_port=80
```

### Dynamic Inventory (`azure_rm.yml`)

```yaml
plugin: azure.azcollection.azure_rm
include_vm_resource_groups:
  - prod-rg
auth_source: auto
conditional_groups:
  webservers: "'web' in name"
hostvar_expressions:
  ansible_host: public_ipv4_addresses[0] | default(private_ipv4_addresses[0])
  ansible_user: "'azureuser'"
```

### `ansible.cfg` (Precedence: `ANSIBLE_CONFIG` env -> `./ansible.cfg` -> `~/.ansible.cfg` -> `/etc/ansible/ansible.cfg`)

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ansible
private_key_file = ~/.ssh/id_rsa
host_key_checking = False
retry_files_enabled = False
forks = 10
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400
roles_path = ./roles
callbacks_enabled = profile_tasks, timer

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

---

## 3. Core Concepts, Boilerplate & Idempotency

- **Idempotency**: Running the same playbook multiple times converges to the exact same state without unintended changes.
- **Facts (`ansible_facts`)**: Host metadata (OS, IP, CPU, memory) gathered automatically unless `gather_facts: false` is set.
- **`become` vs `become_user`**: `become: true` escalates privileges (default `root`); `become_user: someone` runs as that specific user.

### Playbook Boilerplate

```yaml
---
- name: Configure web tier
  hosts: webservers
  become: true
  gather_facts: true
  vars:
    app_port: 8080

  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
      when: ansible_facts['os_family'] == 'Debian'
      tags: packages

    - name: Deploy nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

> **Handlers** run only once at the end of a play, and only if notified by a task that reported `changed`.

---

## 4. Roles & Variable Precedence

### Role Directory Structure

```text
my_role/
├── tasks/main.yml      # Primary task list
├── handlers/main.yml   # Handlers triggered via notify
├── templates/*.j2      # Jinja2 dynamic templates
├── files/              # Static files copied via copy module
├── vars/main.yml       # High-precedence role variables
├── defaults/main.yml   # Lowest-precedence overridable defaults
├── meta/main.yml       # Role metadata & dependencies
└── tests/test.yml      # Test playbook
```

### Variable Precedence (Highest -> Lowest Summary)

1. `--extra-vars` (`-e`) on CLI *(highest)*
2. Task / Block / Role params (`include_role` vars)
3. `set_fact` / `register` vars
4. Role `vars/main.yml`
5. Playbook `vars:` / `vars_files:`
6. Host & Group Inventory variables (`host_vars/`, `group_vars/`)
7. Role `defaults/main.yml` *(lowest)*

### `include_role` vs `import_role`

- **`include_role`** (dynamic, runtime): Evaluates loops/conditionals per iteration; tags only apply if on the include itself.
- **`import_role`** (static, parse-time): Pre-processed before execution; tags propagate to all inner tasks.

---

## 5. Frequently Used `ansible.builtin` Modules

| Category | Modules |
| :--- | :--- |
| **Files** | `copy`, `file` (`state: directory\|absent`), `fetch`, `template`, `lineinfile`, `blockinfile`, `stat`, `get_url`, `synchronize` |
| **Packages** | `apt`, `yum`/`dnf`, `pip`, `gem` |
| **Services & Users** | `service`, `systemd`, `user`, `group`, `cron` |
| **Commands** | `command` (no shell), `shell` (supports pipes/redirects, `|` for multiline), `raw` (no Python needed) |
| **Flow & Debug** | `debug`, `set_fact`, `assert`, `wait_for`, `uri`, `add_host`, `ping`, `setup` |

---

## 6. Loops, `register`, `lookup`, `delegate_to` & `add_host`

```yaml
# Loop over list of dicts + multiline shell + register
- name: Run build steps
  ansible.builtin.command: "{{ item }}"
  args:
    chdir: /src/package
  loop:
    - ./configure
    - make
    - make install

# Capture output & set dynamic fact
- name: Check processes
  ansible.builtin.shell: "ps -eo pcpu,user,args | sort -r -k1 | head -n 5"
  register: ps_out
  changed_when: false

- ansible.builtin.debug:
    var: ps_out.stdout_lines

# Lookups (env, file, template) & fileglob
- ansible.builtin.set_fact:
    my_home: "{{ lookup('env', 'HOME') }}"

- ansible.builtin.copy:
    src: "{{ item }}"
    dest: /etc/fooapp/
    mode: '0600'
  with_fileglob:
    - "/playbooks/files/fooapp/*"

# Nested iteration (subelements)
- ansible.builtin.debug:
    msg: "Family={{ item.0.surname }} Child={{ item.1.name }}"
  loop: "{{ families | subelements('children') }}"

# Delegate to control node once
- ansible.builtin.command: uptime
  delegate_to: localhost
  run_once: true
```

### Dynamic Host Registration (`add_host`)

```yaml
- hosts: localhost
  gather_facts: false
  tasks:
    - ansible.builtin.add_host:
        name: 10.0.1.50
        groups: dynamic_group
        ansible_user: ubuntu

- hosts: dynamic_group
  tasks:
    - ansible.builtin.ping:
```

---

## 7. Error Handling (`block` / `rescue` / `always`) & Debugging

- `ignore_errors: true`: Continue even if task fails.
- `failed_when: "'inactive' in result.stdout"`: Custom failure condition.
- `changed_when: false`: Mark read-only `shell`/`command` tasks as `ok` instead of `changed`.
- `export ANSIBLE_KEEP_REMOTE_FILES=1`: Retain temporary remote Python scripts for debugging.

```yaml
- name: Safe deployment with rollback
  block:
    - ansible.builtin.command: /opt/deploy.sh
  rescue:
    - ansible.builtin.debug:
        msg: "Deploy failed — running rollback!"
  always:
    - ansible.builtin.debug:
        msg: "Cleanup always runs"
```

### Performance Tuning

- Increase `forks` and enable `pipelining = True` in `ansible.cfg`.
- Use `gather_facts: false` (or fact caching) when facts aren't needed.
- Use `async: 300` and `poll: 0` (with `async_status`) for long-running parallel tasks.

---

## 8. Infrastructure Examples (SSH Bootstrap, Kubernetes, WebLogic, AKS DR)

### SSH Key Distribution & `known_hosts`

```yaml
- hosts: all
  tasks:
    - name: Scan SSH host keys locally
      ansible.builtin.command: "ssh-keyscan -H {{ inventory_hostname }}"
      delegate_to: localhost
      register: host_key
      changed_when: false

    - name: Add to local known_hosts
      ansible.builtin.known_hosts:
        name: "{{ inventory_hostname }}"
        key: "{{ host_key.stdout }}"
      delegate_to: localhost

    - name: Push authorized_key
      ansible.posix.authorized_key:
        user: "{{ ansible_user }}"
        state: present
        key: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
```

### Kubernetes Resource (`kubernetes.core.k8s`)

```yaml
- name: Expose application service
  kubernetes.core.k8s:
    state: present
    definition:
      apiVersion: v1
      kind: Service
      metadata:
        name: my-app-service
        namespace: my-app
      spec:
        type: LoadBalancer
        selector:
          app: my-app
        ports:
          - port: 80
            targetPort: 80
```

### Oracle WebLogic OPatch Automation (Outline)

1. Stop WebLogic (`stopWebLogic.sh`).
2. Verify OPatch version & inventory (`opatch version`, `opatch lsinventory`).
3. Check conflicts (`opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir {{ patch_dir }} -report`).
4. Apply patch (`opatch apply -silent {{ patch_dir }}/{{ patch_id }}`), verify `lsinventory`, and restart WebLogic (`startWebLogic.sh`).

### AKS Backup to Azure Blob Storage (Outline)

1. Microsoft manages the AKS control-plane `etcd`; use **Azure Backup for AKS** or **Velero** (`velero-plugin-for-microsoft-azure`) to back up namespaces and persistent volumes.
2. Upload custom cluster manifest archives to Blob Storage via `azure.azcollection.azure_rm_storageblob` (`container`, `blob`, `src`).
3. Apply retention policies via Blob Lifecycle Management and test restores into a secondary DR AKS cluster.

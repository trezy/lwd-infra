# littlewolfdigital.com WordPress Platform — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Provision, harden, and populate a clean WordPress server (`167.172.157.50`) entirely from Ansible, migrate content from the compromised old box without carrying malware, and drive it all from GitHub Actions with secrets in GitHub Secrets.

**Architecture:** Apache 2 (event MPM) + PHP-FPM 8.3 + MariaDB on Ubuntu 26.04, tuned to fit ~956MB RAM with 2GB swap. Six Ansible roles (`common`, `security`, `mariadb`, `php`, `apache`, `wordpress`) composed by three playbooks (`provision`, `migrate`, `deploy`). GitHub Actions runs the playbooks over SSH as a dedicated `deploy` user; migration copies data (DB + uploads) not code (plugins/theme reinstalled fresh).

**Tech Stack:** Ansible (community.general, community.mysql, ansible.posix collections), Apache 2.4 event MPM, PHP-FPM 8.3, MariaDB 10.11+, WP-CLI, certbot, GitHub Actions, ufw, fail2ban.

## Global Constraints

- **Target host:** `167.172.157.50`, Ubuntu 26.04 LTS, 1 vCPU / ~956MB RAM.
- **Web stack:** Apache event MPM + PHP-FPM 8.3 + MariaDB. Never mod_php.
- **PHP version:** 8.3 exactly.
- **Memory caps (hard):** PHP-FPM `pm=ondemand`, `pm.max_children=6`, `memory_limit=256M`; MariaDB `innodb_buffer_pool_size=128M`, `performance_schema=OFF`; Apache event modest limits; 2GB swap, `vm.swappiness=20`.
- **Secrets:** GitHub Secrets only (no Ansible Vault); injected as extra-vars at runtime. Never commit secrets or generated `wp-config.php`.
- **SSH:** dedicated sudo `deploy` user; `PermitRootLogin no`, `PasswordAuthentication no`. Bootstrap (first provision) connects as root to create `deploy`.
- **Migration is data-not-code:** import 12MB DB (scanned), rsync 8.5MB uploads (verified no `.php`); reinstall all plugins fresh from wordpress.org at pinned versions; Ixion theme treated as stock. Never copy the 4 malware folders.
- **Old (compromised) host:** `137.184.31.220`, WP path `/var/www/littlewolfdigital.com`, DB `wordpress`.
- **Domain:** `littlewolfdigital.com` (+ `www`). DNS cutover is manual/out-of-scope; TLS issued post-cutover.
- **Idempotence:** every role must report `changed=0` on a second consecutive run.
- `disable_functions` applies to the **FPM pool ini only**, never the CLI ini (wp-cli must keep working).

---

## File Structure

```
lwd-infra/
├── ansible.cfg
├── requirements.yml
├── .gitignore
├── README.md
├── inventory/
│   └── production.yml
├── group_vars/
│   └── all.yml
├── playbooks/
│   ├── provision.yml
│   ├── migrate.yml
│   └── deploy.yml
├── roles/
│   ├── common/{tasks/main.yml, handlers/main.yml, templates/}
│   ├── security/{tasks/main.yml, handlers/main.yml, templates/, files/}
│   ├── mariadb/{tasks/main.yml, handlers/main.yml, templates/}
│   ├── php/{tasks/main.yml, handlers/main.yml, templates/}
│   ├── apache/{tasks/main.yml, handlers/main.yml, templates/}
│   └── wordpress/{tasks/main.yml, handlers/main.yml, templates/}
└── .github/workflows/
    ├── provision.yml
    └── deploy.yml
```

Responsibilities: `common` = base OS + swap + auto-updates; `security` = deploy user, sshd, ufw, fail2ban, sysctl; `mariadb` = DB engine + tuning + db/user; `php` = FPM 8.3 + pool + hardening; `apache` = event MPM + FPM proxy + vhost + web hardening + certbot; `wordpress` = wp-cli + core + plugins + theme + WP hardening.

---

## Task 1: Repo skeleton, inventory, and connectivity

**Files:**
- Create: `lwd-infra/ansible.cfg`, `lwd-infra/requirements.yml`, `lwd-infra/.gitignore`, `lwd-infra/README.md`
- Create: `lwd-infra/inventory/production.yml`
- Create: `lwd-infra/group_vars/all.yml`

**Interfaces:**
- Produces: inventory group `web` containing host `newbox` (`ansible_host=167.172.157.50`); vars namespace in `group_vars/all.yml` used by every role (`php_version`, `wp_domain`, `wp_plugins`, `wp_theme`, memory-cap vars).

- [ ] **Step 1: Create `ansible.cfg`**

```ini
[defaults]
inventory = inventory/production.yml
roles_path = roles
host_key_checking = True
retry_files_enabled = False
stdout_callback = yaml
interpreter_python = auto_silent
collections_path = ./.galaxy

[privilege_escalation]
become = True
become_method = sudo
```

- [ ] **Step 2: Create `requirements.yml`**

```yaml
collections:
  - name: community.general
    version: ">=8.0.0"
  - name: community.mysql
    version: ">=3.9.0"
  - name: ansible.posix
    version: ">=1.5.0"
```

- [ ] **Step 3: Create `.gitignore`**

```gitignore
*.retry
.galaxy/
*.pyc
__pycache__/
# never commit secrets or fetched content
secrets.yml
*.sql
*.sql.gz
fetched/
```

- [ ] **Step 4: Create `inventory/production.yml`**

```yaml
web:
  hosts:
    newbox:
      ansible_host: 167.172.157.50
  vars:
    ansible_user: deploy          # overridden to root at bootstrap (Task 3)
    ansible_python_interpreter: /usr/bin/python3
```

- [ ] **Step 5: Create `group_vars/all.yml`** (non-secret vars; pinned plugin list from the live audit)

```yaml
# --- platform ---
php_version: "8.3"
timezone: "UTC"
swap_size_mb: 2048
swappiness: 20

# --- site ---
wp_domain: "littlewolfdigital.com"
wp_aliases: ["www.littlewolfdigital.com"]
wp_docroot: "/var/www/littlewolfdigital.com"
wp_db_name: "wordpress"
wp_db_user: "wp"
wp_admin_email: "webmaster@littlewolfdigital.com"

# --- memory caps ---
fpm_pm: "ondemand"
fpm_max_children: 6
fpm_process_idle_timeout: "10s"
php_memory_limit: "256M"
mariadb_innodb_buffer_pool_mb: 128

# --- old box (migration source) ---
old_host: "137.184.31.220"
old_wp_path: "/var/www/littlewolfdigital.com"

# --- WordPress content (reinstalled fresh, pinned) ---
wp_theme: "ixion"           # treated as stock; installed from repo/zip
wp_plugins:                 # slug: version  (from live audit 2026-07-08)
  - { slug: "contact-form-7",              version: "6.1.6",     status: active }
  - { slug: "cf7-conditional-fields",      version: "2.7.10",    status: active }
  - { slug: "duplicator",                  version: "1.5.16.1",  status: active }
  - { slug: "duracelltomi-google-tag-manager", version: "1.22.3", status: active }
  - { slug: "nitropack",                   version: "1.19.8",    status: active }
  - { slug: "wordpress-importer",          version: "0.9.5",     status: active }
  - { slug: "insert-headers-and-footers",  version: "2.3.7",     status: active }
  - { slug: "wpforms-lite",                version: "1.10.2.1",  status: active }
  - { slug: "wp-mail-smtp",                version: "4.9.0",     status: active }
  - { slug: "wp-health",                   version: "2.25.0",    status: active }
  - { slug: "wordpress-seo",               version: "28.0",      status: active }
  - { slug: "autoptimize",                 version: "3.1.15.1",  status: inactive }
  - { slug: "ewww-image-optimizer",        version: "8.7.2",     status: inactive }
  - { slug: "jetpack",                     version: "15.9.1",    status: inactive }
  - { slug: "migrate-guru",                version: "6.28",      status: inactive }
  - { slug: "user-registration",           version: "5.2.4",     status: inactive }
```

- [ ] **Step 6: Create `README.md`** (short: purpose, how to run, required secrets — list the secret names from the spec §6).

- [ ] **Step 7: Install collections and verify inventory**

Run: `cd lwd-infra && ansible-galaxy collection install -r requirements.yml && ansible-inventory --list`
Expected: JSON showing group `web` → host `newbox` with `ansible_host: 167.172.157.50`. No errors.

- [ ] **Step 8: Verify raw connectivity as root (pre-deploy-user bootstrap)**

Run: `ansible web -m ping -u root --private-key ~/.ssh/<key> -e ansible_user=root`
Expected: `newbox | SUCCESS => { ... "ping": "pong" }`

- [ ] **Step 9: Commit**

```bash
git add ansible.cfg requirements.yml .gitignore README.md inventory/ group_vars/
git commit -m "chore: ansible repo skeleton, inventory, and vars"
```

---

## Task 2: `common` role — base OS, swap, auto-updates

**Files:**
- Create: `roles/common/tasks/main.yml`, `roles/common/handlers/main.yml`

**Interfaces:**
- Consumes: `swap_size_mb`, `swappiness`, `timezone` from `group_vars/all.yml`.
- Produces: an active 2GB swapfile; `unattended-upgrades` enabled; base packages (`curl`, `rsync`, `unzip`, `python3-pymysql`, `acl`) present for later roles (`python3-pymysql` is required by `community.mysql`; `acl` for `become` file ops).

- [ ] **Step 1: Write `roles/common/tasks/main.yml`**

```yaml
---
- name: Set timezone
  community.general.timezone:
    name: "{{ timezone }}"

- name: Install base packages
  ansible.builtin.apt:
    name: [curl, rsync, unzip, ca-certificates, python3-pymysql, acl, unattended-upgrades]
    update_cache: true
    cache_valid_time: 3600
    state: present

- name: Create swapfile
  ansible.builtin.command:
    cmd: "fallocate -l {{ swap_size_mb }}M /swapfile"
    creates: /swapfile

- name: Secure swapfile permissions
  ansible.builtin.file:
    path: /swapfile
    mode: "0600"

- name: Format swapfile
  ansible.builtin.command:
    cmd: mkswap /swapfile
  register: mkswap
  changed_when: "'already' not in mkswap.stderr | default('')"
  failed_when: mkswap.rc != 0 and 'already' not in mkswap.stderr | default('')

- name: Enable swap in fstab and activate
  ansible.posix.mount:
    path: none
    src: /swapfile
    fstype: swap
    opts: sw
    state: present

- name: Activate swap now
  ansible.builtin.command: swapon /swapfile
  register: swapon
  changed_when: "'already' not in swapon.stderr | default('')"
  failed_when: swapon.rc != 0 and 'already' not in swapon.stderr | default('')

- name: Persist swappiness
  ansible.posix.sysctl:
    name: vm.swappiness
    value: "{{ swappiness }}"
    state: present
    reload: true

- name: Enable unattended-upgrades
  ansible.builtin.copy:
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    content: |
      APT::Periodic::Update-Package-Lists "1";
      APT::Periodic::Unattended-Upgrade "1";
    mode: "0644"
```

- [ ] **Step 2: Create empty `roles/common/handlers/main.yml`** with `---\n[]` (no handlers yet; keeps role structure valid).

- [ ] **Step 3: Syntax check**

Run: `ansible-playbook playbooks/provision.yml --syntax-check` *(after Task 10 exists; until then use a temp one-role play)*
Interim run: `ansible web -u root -e ansible_user=root -m include_role -a name=common --check` is not valid; instead create a scratch `playbooks/_scratch.yml` with only `roles: [common]` and run `--syntax-check`. Delete after.
Expected: `playbook: ... ` with no syntax errors.

- [ ] **Step 4: Apply the role and verify swap**

Run (scratch play as root bootstrap): `ansible-playbook playbooks/_scratch.yml -u root -e ansible_user=root`
Then: `ansible web -u root -e ansible_user=root -m shell -a "swapon --show; sysctl vm.swappiness"`
Expected: `/swapfile file 2G ...` and `vm.swappiness = 20`.

- [ ] **Step 5: Verify idempotence**

Run the scratch play again.
Expected: `changed=0` for all `common` tasks.

- [ ] **Step 6: Commit**

```bash
git add roles/common/
git commit -m "feat(common): base packages, 2GB swap, unattended-upgrades"
```

---

## Task 3: `security` role part 1 — deploy user + sshd hardening

**Files:**
- Create: `roles/security/tasks/main.yml` (user + sshd section), `roles/security/handlers/main.yml`

**Interfaces:**
- Consumes: `deploy_ssh_public_key` (extra-var from `DEPLOY_SSH_PUBLIC_KEY` secret).
- Produces: sudo user `deploy` with the CI public key installed; `sshd` configured `PermitRootLogin no`, `PasswordAuthentication no`. **After this task the inventory switches from root to `deploy`.**

> ⚠️ **Ordering guard:** apply the user-creation tasks and confirm `deploy` login works BEFORE applying `PermitRootLogin no`, or you can lock yourself out. Steps below enforce this.

- [ ] **Step 1: Write the deploy-user + sshd tasks** in `roles/security/tasks/main.yml`

```yaml
---
- name: Create deploy group
  ansible.builtin.group:
    name: deploy
    state: present

- name: Create deploy user
  ansible.builtin.user:
    name: deploy
    group: deploy
    groups: sudo
    shell: /bin/bash
    create_home: true
    state: present

- name: Passwordless sudo for deploy
  ansible.builtin.copy:
    dest: /etc/sudoers.d/deploy
    content: "deploy ALL=(ALL) NOPASSWD:ALL\n"
    mode: "0440"
    validate: "visudo -cf %s"

- name: Install CI public key for deploy
  ansible.posix.authorized_key:
    user: deploy
    key: "{{ deploy_ssh_public_key }}"
    state: present

- name: Harden sshd
  ansible.builtin.copy:
    dest: /etc/ssh/sshd_config.d/10-hardening.conf
    content: |
      PermitRootLogin no
      PasswordAuthentication no
      ChallengeResponseAuthentication no
      KbdInteractiveAuthentication no
      LoginGraceTime 30
      MaxAuthTries 3
      X11Forwarding no
    mode: "0644"
  notify: restart sshd
```

- [ ] **Step 2: Write `roles/security/handlers/main.yml`**

```yaml
---
- name: restart sshd
  ansible.builtin.service:
    name: ssh
    state: restarted
```

- [ ] **Step 3: Apply user tasks only (still as root), then verify deploy login**

Run: `ansible-playbook playbooks/_scratch.yml -u root -e ansible_user=root --tags security` *(scratch play includes `security`; use `--start-at-task` or a tag to run only user tasks first if desired)*.
Verify BEFORE trusting the sshd lockout: `ssh -i ~/.ssh/<ci_key> deploy@167.172.157.50 'sudo whoami'`
Expected: `root` (deploy can sudo).

- [ ] **Step 4: Confirm root login is now refused**

Run: `ssh root@167.172.157.50 'echo hi'`
Expected: `Permission denied (publickey)` — root SSH disabled.

- [ ] **Step 5: Switch inventory default to deploy**

Confirm `inventory/production.yml` has `ansible_user: deploy` (from Task 1). Re-run: `ansible web -m ping`
Expected: `SUCCESS ... pong` (now as deploy, no `-e ansible_user=root`).

- [ ] **Step 6: Idempotence + commit**

Re-run scratch play: expected `changed=0`.
```bash
git add roles/security/
git commit -m "feat(security): deploy user + sshd hardening (root login disabled)"
```

---

## Task 4: `security` role part 2 — ufw, fail2ban, sysctl

**Files:**
- Modify: `roles/security/tasks/main.yml` (append firewall/fail2ban/sysctl)
- Create: `roles/security/templates/jail.local.j2`

**Interfaces:**
- Consumes: nothing new.
- Produces: ufw default-deny with 22/80/443 open; fail2ban with `sshd` + `wordpress` jails; kernel network hardening via sysctl.

- [ ] **Step 1: Append firewall + fail2ban + sysctl tasks** to `roles/security/tasks/main.yml`

```yaml
- name: Install ufw and fail2ban
  ansible.builtin.apt:
    name: [ufw, fail2ban]
    state: present

- name: ufw default deny incoming / allow outgoing
  community.general.ufw:
    direction: "{{ item.dir }}"
    policy: "{{ item.pol }}"
  loop:
    - { dir: incoming, pol: deny }
    - { dir: outgoing, pol: allow }

- name: ufw allow required ports
  community.general.ufw:
    rule: allow
    port: "{{ item }}"
    proto: tcp
  loop: ["22", "80", "443"]

- name: Enable ufw
  community.general.ufw:
    state: enabled

- name: Deploy fail2ban jail.local
  ansible.builtin.template:
    src: jail.local.j2
    dest: /etc/fail2ban/jail.local
    mode: "0644"
  notify: restart fail2ban

- name: sysctl network hardening
  ansible.posix.sysctl:
    name: "{{ item.k }}"
    value: "{{ item.v }}"
    state: present
    reload: true
  loop:
    - { k: net.ipv4.tcp_syncookies, v: "1" }
    - { k: net.ipv4.conf.all.accept_source_route, v: "0" }
    - { k: net.ipv4.conf.all.accept_redirects, v: "0" }
    - { k: net.ipv4.conf.all.send_redirects, v: "0" }
    - { k: net.ipv4.conf.all.rp_filter, v: "1" }
    - { k: net.ipv4.conf.all.log_martians, v: "1" }
    - { k: net.ipv4.icmp_echo_ignore_broadcasts, v: "1" }
    - { k: net.ipv4.ip_forward, v: "0" }
```

- [ ] **Step 2: Add `restart fail2ban` handler** to `roles/security/handlers/main.yml`

```yaml
- name: restart fail2ban
  ansible.builtin.service:
    name: fail2ban
    state: restarted
```

- [ ] **Step 3: Write `roles/security/templates/jail.local.j2`**

```jinja
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd

[sshd]
enabled = true

[wordpress]
enabled  = true
port     = http,https
filter   = wordpress-auth
logpath  = /var/log/apache2/*access.log
maxretry = 5
```

*(Note: the `wordpress-auth` filter file is created in Task 7 with the apache logs; fail2ban will warn until then — acceptable, jail activates after apache exists.)*

- [ ] **Step 4: Apply and verify**

Run: `ansible-playbook playbooks/_scratch.yml`
Then: `ansible web -m shell -a "ufw status verbose | head; sysctl net.ipv4.tcp_syncookies; systemctl is-active fail2ban"`
Expected: ufw `Status: active`, `22,80,443 ALLOW`; `net.ipv4.tcp_syncookies = 1`; fail2ban `active`.

- [ ] **Step 5: Idempotence + commit**

Re-run: expected `changed=0`.
```bash
git add roles/security/
git commit -m "feat(security): ufw, fail2ban, sysctl network hardening"
```

---

## Task 5: `mariadb` role — engine, tuning, database + user

**Files:**
- Create: `roles/mariadb/tasks/main.yml`, `roles/mariadb/templates/zz-tuning.cnf.j2`, `roles/mariadb/handlers/main.yml`

**Interfaces:**
- Consumes: `wp_db_name`, `wp_db_user`, `mariadb_innodb_buffer_pool_mb`; extra-vars `db_root_password`, `wp_db_password`.
- Produces: running MariaDB on `127.0.0.1:3306`; database `wordpress`; user `wp`@`localhost` with full privileges on it. Later consumed by `wordpress` role and `migrate` playbook.

- [ ] **Step 1: Write `roles/mariadb/templates/zz-tuning.cnf.j2`**

```jinja
[mysqld]
bind-address            = 127.0.0.1
innodb_buffer_pool_size = {{ mariadb_innodb_buffer_pool_mb }}M
innodb_log_file_size    = 64M
performance_schema      = OFF
max_connections         = 40
key_buffer_size         = 8M
tmp_table_size          = 16M
max_heap_table_size     = 16M
```

- [ ] **Step 2: Write `roles/mariadb/tasks/main.yml`**

```yaml
---
- name: Install MariaDB server
  ansible.builtin.apt:
    name: [mariadb-server, mariadb-client]
    state: present

- name: Deploy low-memory tuning
  ansible.builtin.template:
    src: zz-tuning.cnf.j2
    dest: /etc/mysql/mariadb.conf.d/99-tuning.cnf
    mode: "0644"
  notify: restart mariadb

- name: Ensure MariaDB running
  ansible.builtin.service:
    name: mariadb
    state: started
    enabled: true

- name: Set root password (socket auth first run)
  community.mysql.mysql_user:
    name: root
    password: "{{ db_root_password }}"
    login_unix_socket: /run/mysqld/mysqld.sock
    state: present
  no_log: true

- name: Write root client credentials for idempotent runs
  ansible.builtin.copy:
    dest: /root/.my.cnf
    content: "[client]\nuser=root\npassword={{ db_root_password }}\n"
    mode: "0600"
  no_log: true

- name: Create WordPress database
  community.mysql.mysql_db:
    name: "{{ wp_db_name }}"
    encoding: utf8mb4
    collation: utf8mb4_unicode_ci
    state: present

- name: Create WordPress DB user
  community.mysql.mysql_user:
    name: "{{ wp_db_user }}"
    host: localhost
    password: "{{ wp_db_password }}"
    priv: "{{ wp_db_name }}.*:ALL"
    state: present
  no_log: true

- name: Remove anonymous users and test db
  community.mysql.mysql_query:
    query:
      - "DELETE FROM mysql.user WHERE User=''"
      - "DROP DATABASE IF EXISTS test"
```

- [ ] **Step 3: Write handler `roles/mariadb/handlers/main.yml`**

```yaml
---
- name: restart mariadb
  ansible.builtin.service:
    name: mariadb
    state: restarted
```

- [ ] **Step 4: Apply and verify** (pass secrets as extra-vars)

Run: `ansible-playbook playbooks/_scratch.yml -e db_root_password=TESTpw -e wp_db_password=TESTwp`
Then: `ansible web -m shell -a "mysql -e 'SHOW DATABASES;' | grep wordpress; mysql -e \"SELECT @@innodb_buffer_pool_size/1024/1024;\""`
Expected: `wordpress` listed; buffer pool `128`.

- [ ] **Step 5: Idempotence + commit**

Re-run with same extra-vars: expected `changed=0`.
```bash
git add roles/mariadb/
git commit -m "feat(mariadb): engine, low-memory tuning, wordpress db + user"
```

---

## Task 6: `php` role — PHP-FPM 8.3, extensions, pool tuning, hardening

**Files:**
- Create: `roles/php/tasks/main.yml`, `roles/php/templates/www.conf.j2`, `roles/php/templates/zz-hardening.ini.j2`, `roles/php/handlers/main.yml`

**Interfaces:**
- Consumes: `php_version`, `fpm_pm`, `fpm_max_children`, `fpm_process_idle_timeout`, `php_memory_limit`, `wp_docroot`.
- Produces: `php8.3-fpm` running with a bounded pool listening on `/run/php/php8.3-fpm.sock`; WordPress-required extensions; FPM-only `disable_functions`. Consumed by `apache` role (proxy target) and `wordpress` role (wp-cli uses CLI SAPI).

- [ ] **Step 1: Write `roles/php/tasks/main.yml`**

```yaml
---
- name: Install PHP-FPM and WordPress extensions
  ansible.builtin.apt:
    name:
      - "php{{ php_version }}-fpm"
      - "php{{ php_version }}-mysql"
      - "php{{ php_version }}-curl"
      - "php{{ php_version }}-gd"
      - "php{{ php_version }}-mbstring"
      - "php{{ php_version }}-xml"
      - "php{{ php_version }}-zip"
      - "php{{ php_version }}-intl"
      - "php{{ php_version }}-imagick"
    state: present

- name: Configure FPM pool (bounded workers)
  ansible.builtin.template:
    src: www.conf.j2
    dest: "/etc/php/{{ php_version }}/fpm/pool.d/www.conf"
    mode: "0644"
  notify: restart php-fpm

- name: Deploy FPM-only hardening ini (NOT applied to CLI)
  ansible.builtin.template:
    src: zz-hardening.ini.j2
    dest: "/etc/php/{{ php_version }}/fpm/conf.d/99-hardening.ini"
    mode: "0644"
  notify: restart php-fpm

- name: Ensure php-fpm running
  ansible.builtin.service:
    name: "php{{ php_version }}-fpm"
    state: started
    enabled: true
```

- [ ] **Step 2: Write `roles/php/templates/www.conf.j2`**

```jinja
[www]
user = www-data
group = www-data
listen = /run/php/php{{ php_version }}-fpm.sock
listen.owner = www-data
listen.group = www-data
pm = {{ fpm_pm }}
pm.max_children = {{ fpm_max_children }}
pm.process_idle_timeout = {{ fpm_process_idle_timeout }}
pm.max_requests = 500
php_admin_value[memory_limit] = {{ php_memory_limit }}
php_admin_value[upload_max_filesize] = 64M
php_admin_value[post_max_size] = 64M
```

- [ ] **Step 3: Write `roles/php/templates/zz-hardening.ini.j2`**

```jinja
expose_php = Off
disable_functions = exec,system,passthru,shell_exec,proc_open,popen
open_basedir = {{ wp_docroot }}:/tmp:/var/lib/php
```

- [ ] **Step 4: Write handler `roles/php/handlers/main.yml`**

```yaml
---
- name: restart php-fpm
  ansible.builtin.service:
    name: "php{{ php_version }}-fpm"
    state: restarted
```

- [ ] **Step 5: Apply and verify pool + CLI-unaffected**

Run: `ansible-playbook playbooks/_scratch.yml`
Then: `ansible web -m shell -a "systemctl is-active php8.3-fpm; grep max_children /etc/php/8.3/fpm/pool.d/www.conf; php -r 'var_dump(function_exists(\"shell_exec\"));'"`
Expected: `active`; `pm.max_children = 6`; CLI prints `bool(true)` (proving disable_functions did NOT touch CLI — wp-cli safe).

- [ ] **Step 6: Idempotence + commit**

Re-run: expected `changed=0`.
```bash
git add roles/php/
git commit -m "feat(php): php-fpm 8.3, bounded pool, FPM-only hardening"
```

---

## Task 7: `apache` role — event MPM, FPM proxy, vhost, web hardening

**Files:**
- Create: `roles/apache/tasks/main.yml`, `roles/apache/templates/vhost.conf.j2`, `roles/apache/templates/hardening.conf.j2`, `roles/apache/files/wordpress-auth.conf` (fail2ban filter), `roles/apache/handlers/main.yml`

**Interfaces:**
- Consumes: `wp_domain`, `wp_aliases`, `wp_docroot`, `php_version`.
- Produces: Apache running event MPM proxying PHP to the FPM socket; HTTP vhost serving `wp_docroot`; web hardening (xmlrpc deny, uploads no-PHP, wp-config deny, no indexes); fail2ban `wordpress-auth` filter. TLS added in Task 12/cutover.

- [ ] **Step 1: Write `roles/apache/tasks/main.yml`**

```yaml
---
- name: Install Apache and certbot
  ansible.builtin.apt:
    name: [apache2, certbot, python3-certbot-apache]
    state: present

- name: Select event MPM (disable prefork), enable modules
  ansible.builtin.command: "a2{{ item.action }} {{ item.mod }}"
  args:
    creates: "/etc/apache2/mods-enabled/{{ item.check }}"
  loop:
    - { action: dismod, mod: "php{{ php_version }}", check: "__never__" }   # no-op if absent
    - { action: dismod, mod: "mpm_prefork", check: "__never__" }
    - { action: enmod, mod: "mpm_event", check: "mpm_event.load" }
    - { action: enmod, mod: "proxy_fcgi", check: "proxy_fcgi.load" }
    - { action: enmod, mod: "setenvif", check: "setenvif.load" }
    - { action: enmod, mod: "rewrite", check: "rewrite.load" }
    - { action: enmod, mod: "headers", check: "headers.load" }
    - { action: enmod, mod: "ssl", check: "ssl.load" }
  failed_when: false
  notify: restart apache

- name: Deploy site vhost
  ansible.builtin.template:
    src: vhost.conf.j2
    dest: /etc/apache2/sites-available/littlewolfdigital.conf
    mode: "0644"
  notify: restart apache

- name: Deploy global hardening snippet
  ansible.builtin.template:
    src: hardening.conf.j2
    dest: /etc/apache2/conf-available/hardening.conf
    mode: "0644"
  notify: restart apache

- name: Enable site + hardening, disable default
  ansible.builtin.command: "{{ item }}"
  loop:
    - a2ensite littlewolfdigital
    - a2enconf hardening
    - a2dissite 000-default
  register: a2en
  changed_when: "'already' not in a2en.stdout"
  notify: restart apache

- name: Install fail2ban wordpress-auth filter
  ansible.builtin.copy:
    src: wordpress-auth.conf
    dest: /etc/fail2ban/filter.d/wordpress-auth.conf
    mode: "0644"
  notify: restart fail2ban

- name: Ensure apache running
  ansible.builtin.service:
    name: apache2
    state: started
    enabled: true
```

- [ ] **Step 2: Write `roles/apache/templates/vhost.conf.j2`**

```jinja
<VirtualHost *:80>
    ServerName {{ wp_domain }}
    {% for a in wp_aliases %}ServerAlias {{ a }}
    {% endfor %}
    DocumentRoot {{ wp_docroot }}

    <Directory {{ wp_docroot }}>
        AllowOverride All
        Options -Indexes +FollowSymLinks
        Require all granted
    </Directory>

    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php/php{{ php_version }}-fpm.sock|fcgi://localhost"
    </FilesMatch>

    ErrorLog ${APACHE_LOG_DIR}/littlewolfdigital-error.log
    CustomLog ${APACHE_LOG_DIR}/littlewolfdigital-access.log combined
</VirtualHost>
```

- [ ] **Step 3: Write `roles/apache/templates/hardening.conf.j2`**

```jinja
# Block xmlrpc entirely (Jetpack inactive)
<Files "xmlrpc.php">
    Require all denied
</Files>

# Deny direct access to sensitive files
<FilesMatch "^(wp-config\.php|\.htaccess|\.user\.ini|readme\.html|license\.txt)$">
    Require all denied
</FilesMatch>

# No PHP execution anywhere under uploads (anti-webshell)
<Directory {{ wp_docroot }}/wp-content/uploads>
    <FilesMatch "\.php$">
        Require all denied
    </FilesMatch>
</Directory>

# Hide dotfiles
<DirectoryMatch "/\.(?!well-known)">
    Require all denied
</DirectoryMatch>

ServerTokens Prod
ServerSignature Off
```

- [ ] **Step 4: Write `roles/apache/files/wordpress-auth.conf`** (fail2ban filter)

```ini
[Definition]
failregex = ^<HOST> .* "POST .*/wp-login\.php.* 200
            ^<HOST> .* "POST .*/xmlrpc\.php.* (200|403)
ignoreregex =
```

- [ ] **Step 5: Write handler `roles/apache/handlers/main.yml`**

```yaml
---
- name: restart apache
  ansible.builtin.service:
    name: apache2
    state: restarted
```
*(Add `restart fail2ban` here too, or rely on the security role's handler if roles share a play — since handlers are play-scoped, duplicate it: include the same `restart fail2ban` handler block.)*

- [ ] **Step 6: Apply and verify MPM + proxy**

Run: `ansible-playbook playbooks/_scratch.yml`
Then: `ansible web -m shell -a "apache2ctl -M 2>/dev/null | grep -E 'mpm_event|proxy_fcgi'; apache2ctl -t"`
Expected: both `mpm_event_module` and `proxy_fcgi_module` present; `Syntax OK`.

- [ ] **Step 7: Verify xmlrpc denied** (place a temp index to get a running server; real WP comes in Task 8)

Run: `ansible web -m shell -a "curl -s -o /dev/null -w '%{http_code}' http://localhost/xmlrpc.php"`
Expected: `403`.

- [ ] **Step 8: Idempotence + commit**

Re-run: expected `changed=0`.
```bash
git add roles/apache/
git commit -m "feat(apache): event MPM, FPM proxy, vhost, web hardening"
```

---

## Task 8: `wordpress` role — wp-cli, core, plugins, theme, WP hardening

**Files:**
- Create: `roles/wordpress/tasks/main.yml`, `roles/wordpress/handlers/main.yml`

**Interfaces:**
- Consumes: `wp_docroot`, `wp_db_name`, `wp_db_user`, `wp_domain`, `wp_admin_email`, `wp_plugins`, `wp_theme`; extra-vars `wp_db_password`, `wp_admin_user`, `wp_admin_password`.
- Produces: a fully installed WordPress at `wp_docroot` with fresh `wp-config.php` (fresh salts), all pinned plugins installed at declared status, Ixion theme active, `DISALLOW_FILE_EDIT` set. This is the deploy target the `migrate` playbook later overwrites DB+uploads into.

- [ ] **Step 1: Write `roles/wordpress/tasks/main.yml`**

```yaml
---
- name: Install WP-CLI
  ansible.builtin.get_url:
    url: https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
    dest: /usr/local/bin/wp
    mode: "0755"

- name: Ensure docroot exists
  ansible.builtin.file:
    path: "{{ wp_docroot }}"
    state: directory
    owner: www-data
    group: www-data
    mode: "0755"

- name: Download WordPress core
  ansible.builtin.command:
    cmd: "wp core download --path={{ wp_docroot }}"
    creates: "{{ wp_docroot }}/wp-load.php"
  become_user: www-data

- name: Create wp-config (fresh salts, DB creds)
  ansible.builtin.command:
    cmd: >
      wp config create --path={{ wp_docroot }}
      --dbname={{ wp_db_name }} --dbuser={{ wp_db_user }}
      --dbpass='{{ wp_db_password }}' --dbhost=localhost --force
    creates: "{{ wp_docroot }}/wp-config.php"
  become_user: www-data
  no_log: true

- name: Install WordPress (fresh install; DB replaced later by migrate)
  ansible.builtin.command:
    cmd: >
      wp core install --path={{ wp_docroot }}
      --url=https://{{ wp_domain }} --title='Little Wolf Digital'
      --admin_user='{{ wp_admin_user }}' --admin_password='{{ wp_admin_password }}'
      --admin_email='{{ wp_admin_email }}' --skip-email
  become_user: www-data
  no_log: true
  register: wpinstall
  changed_when: "'already installed' not in wpinstall.stderr | default('')"
  failed_when: wpinstall.rc != 0 and 'already installed' not in wpinstall.stderr | default('')

- name: Install/pin plugins fresh from wordpress.org
  ansible.builtin.command:
    cmd: "wp plugin install {{ item.slug }} --version={{ item.version }} --path={{ wp_docroot }} --force"
  become_user: www-data
  loop: "{{ wp_plugins }}"
  register: plug
  changed_when: "'Downloading' in plug.stdout or 'Installing' in plug.stdout"

- name: Set plugin activation state
  ansible.builtin.command:
    cmd: "wp plugin {{ 'activate' if item.status == 'active' else 'deactivate' }} {{ item.slug }} --path={{ wp_docroot }}"
  become_user: www-data
  loop: "{{ wp_plugins }}"
  register: plugstate
  changed_when: "'Success' in plugstate.stdout"
  failed_when: false

- name: Install and activate theme (stock)
  ansible.builtin.command:
    cmd: "wp theme install {{ wp_theme }} --activate --path={{ wp_docroot }}"
    creates: "{{ wp_docroot }}/wp-content/themes/{{ wp_theme }}/style.css"
  become_user: www-data

- name: Harden — disable file editor
  ansible.builtin.command:
    cmd: "wp config set DISALLOW_FILE_EDIT true --raw --type=constant --path={{ wp_docroot }}"
  become_user: www-data
  register: hardcfg
  changed_when: "'Success' in hardcfg.stdout"

- name: Correct ownership
  ansible.builtin.file:
    path: "{{ wp_docroot }}"
    owner: www-data
    group: www-data
    recurse: true
```

- [ ] **Step 2: Write empty handler `roles/wordpress/handlers/main.yml`** (`---\n[]`).

- [ ] **Step 3: Apply and verify install**

Run: `ansible-playbook playbooks/_scratch.yml -e wp_db_password=TESTwp -e wp_admin_user=admin -e wp_admin_password=TESTadmin`
Then: `ansible web -m shell -a "cd {{ wp_docroot }} && sudo -u www-data wp core is-installed && echo INSTALLED; sudo -u www-data wp theme list --status=active --field=name"`
Expected: `INSTALLED`; active theme `ixion`.

- [ ] **Step 4: Verify plugins + hidden-malware absence + homepage**

Run: `ansible web -m shell -a "sudo -u www-data wp plugin list --path={{ wp_docroot }} --field=name | wc -l; curl -s -o /dev/null -w '%{http_code}' http://localhost/"`
Expected: 16 plugins; homepage `200`.

- [ ] **Step 5: Idempotence + commit**

Re-run: expected `changed=0` (or only benign). 
```bash
git add roles/wordpress/
git commit -m "feat(wordpress): core, pinned plugins, ixion theme, WP hardening"
```

---

## Task 9: `provision.yml` playbook — compose all roles in order

**Files:**
- Create: `playbooks/provision.yml`
- Delete: `playbooks/_scratch.yml`

**Interfaces:**
- Consumes: all role vars + secret extra-vars.
- Produces: single entrypoint that builds the entire box. Role order is load-bearing: `common` → `security` → `mariadb` → `php` → `apache` → `wordpress`.

- [ ] **Step 1: Write `playbooks/provision.yml`**

```yaml
---
- name: Provision littlewolfdigital.com WordPress platform
  hosts: web
  become: true
  roles:
    - common
    - security
    - mariadb
    - php
    - apache
    - wordpress
```

- [ ] **Step 2: Delete scratch play**

```bash
rm playbooks/_scratch.yml
```

- [ ] **Step 3: Syntax + lint**

Run: `ansible-playbook playbooks/provision.yml --syntax-check && ansible-lint playbooks/provision.yml`
Expected: no syntax errors; ansible-lint clean (or only acceptable warnings).

- [ ] **Step 4: Full end-to-end run on a fresh reprovision test**

Run: `ansible-playbook playbooks/provision.yml -e db_root_password=... -e wp_db_password=... -e wp_admin_user=... -e wp_admin_password=... -e deploy_ssh_public_key="..."`
Expected: PLAY RECAP `failed=0`; site reachable `curl -I http://167.172.157.50` → `200`.

- [ ] **Step 5: Whole-playbook idempotence (the real acceptance test)**

Re-run identical command.
Expected: PLAY RECAP `changed=0 failed=0`.

- [ ] **Step 6: Verify memory budget under the running stack**

Run: `ansible web -m shell -a "free -m | awk '/Mem:/{print \$2,\$3,\$7}'; systemctl is-active mariadb php8.3-fpm apache2"`
Expected: used well under total with swap free; all three services `active`.

- [ ] **Step 7: Commit**

```bash
git add playbooks/provision.yml
git rm playbooks/_scratch.yml
git commit -m "feat: provision playbook composing all roles"
```

---

## Task 10: `migrate.yml` playbook — data-only content migration

**Files:**
- Create: `playbooks/migrate.yml`

**Interfaces:**
- Consumes: `old_host`, `old_wp_path`, `wp_docroot`, `wp_db_name`, `wp_db_user`; extra-vars `wp_db_password`, and SSH access to `old_host` (via agent/`OLD_SERVER_SSH_KEY`).
- Produces: old site's posts/pages/settings + uploads live on the new box; **no plugin/theme code and no malware copied**. Runs once, manually.

> Migration strategy: dump the DB on the old box with wp-cli, fetch it, scan it, import it; rsync only `uploads/`, then assert no `.php` files slipped in. Plugins/theme already installed fresh in Task 8, so activation/state is preserved by the imported `wp_options`.

- [ ] **Step 1: Write `playbooks/migrate.yml`**

```yaml
---
- name: Export content from OLD (compromised) box
  hosts: oldbox            # added to inventory at run time (see Step 2)
  gather_facts: false
  tasks:
    - name: Dump database via wp-cli
      ansible.builtin.command:
        cmd: "sudo -u www-data wp db export /tmp/wp-migrate.sql --path={{ old_wp_path }}"
      changed_when: true

    - name: Fetch DB dump to controller
      ansible.builtin.fetch:
        src: /tmp/wp-migrate.sql
        dest: fetched/wp-migrate.sql
        flat: true

    - name: Archive uploads
      ansible.builtin.command:
        cmd: "tar czf /tmp/uploads.tgz -C {{ old_wp_path }}/wp-content uploads"
      changed_when: true

    - name: Fetch uploads archive
      ansible.builtin.fetch:
        src: /tmp/uploads.tgz
        dest: fetched/uploads.tgz
        flat: true

- name: Scan dump for injected payloads (controller-side)
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Fail if DB dump contains obvious injected script/base64 eval
      ansible.builtin.command:
        cmd: >
          grep -aiE "securitystats\.top|eval\(base64_decode|<script>[^<]*document\.write" fetched/wp-migrate.sql
      register: scan
      failed_when: scan.rc == 0        # rc==0 means a match was FOUND -> abort
      changed_when: false

- name: Import content into NEW box
  hosts: web
  become: true
  tasks:
    - name: Copy DB dump up
      ansible.builtin.copy:
        src: fetched/wp-migrate.sql
        dest: /tmp/wp-migrate.sql
        mode: "0600"

    - name: Import database
      ansible.builtin.shell:
        cmd: "sudo -u www-data wp db import /tmp/wp-migrate.sql --path={{ wp_docroot }}"
      changed_when: true

    - name: Unpack uploads
      ansible.builtin.unarchive:
        src: fetched/uploads.tgz
        dest: "{{ wp_docroot }}/wp-content/"
        owner: www-data
        group: www-data

    - name: Assert NO php files exist under uploads
      ansible.builtin.command:
        cmd: "find {{ wp_docroot }}/wp-content/uploads -name '*.php'"
      register: php_in_uploads
      failed_when: php_in_uploads.stdout | length > 0
      changed_when: false

    - name: Fix site URL + flush (in case of https/domain)
      ansible.builtin.command:
        cmd: "sudo -u www-data wp {{ item }} --path={{ wp_docroot }}"
      loop:
        - "option update home https://{{ wp_domain }}"
        - "option update siteurl https://{{ wp_domain }}"
        - "cache flush"
        - "rewrite flush"
      changed_when: true
```

- [ ] **Step 2: Add `oldbox` to inventory for the run** (do NOT commit old-box creds)

Add to `inventory/production.yml` a temporary `oldbox` host `137.184.31.220` with `ansible_user=trezy` and sudo, OR pass via `--inventory`. Document in README that migration needs old-box SSH.

- [ ] **Step 3: Run migration and verify content moved, malware did not**

Run: `ansible-playbook playbooks/migrate.yml -e wp_db_password=...`
Then: `ansible web -m shell -a "sudo -u www-data wp post list --post_type=page --path={{ wp_docroot }} --format=count; sudo -u www-data wp option get blogname --path={{ wp_docroot }}"`
Expected: page count matches the old site; blogname matches. The scan play passed (no abort) and the uploads `.php` assertion passed.

- [ ] **Step 4: Commit** (playbook only; never the `fetched/` data)

```bash
git add playbooks/migrate.yml
git commit -m "feat: data-only content migration with malware scan gates"
```

---

## Task 11: GitHub Actions workflows

**Files:**
- Create: `.github/workflows/provision.yml`, `.github/workflows/deploy.yml`

**Interfaces:**
- Consumes GitHub Secrets: `DEPLOY_SSH_KEY`, `DEPLOY_SSH_PUBLIC_KEY`, `DB_ROOT_PASSWORD`, `WP_DB_PASSWORD`, `WP_ADMIN_USER`, `WP_ADMIN_PASSWORD`.
- Produces: manual `provision` workflow and push-triggered `deploy` workflow that run the playbooks over SSH.

- [ ] **Step 1: Write `.github/workflows/provision.yml`**

```yaml
name: Provision
on:
  workflow_dispatch:
jobs:
  provision:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up SSH key
        run: |
          mkdir -p ~/.ssh && echo "${{ secrets.DEPLOY_SSH_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H 167.172.157.50 >> ~/.ssh/known_hosts
      - name: Install Ansible
        run: pipx install ansible-core && ansible-galaxy collection install -r requirements.yml
      - name: Run provision
        env:
          ANSIBLE_PRIVATE_KEY_FILE: ~/.ssh/id_ed25519
        run: |
          ansible-playbook playbooks/provision.yml \
            -e db_root_password='${{ secrets.DB_ROOT_PASSWORD }}' \
            -e wp_db_password='${{ secrets.WP_DB_PASSWORD }}' \
            -e wp_admin_user='${{ secrets.WP_ADMIN_USER }}' \
            -e wp_admin_password='${{ secrets.WP_ADMIN_PASSWORD }}' \
            -e deploy_ssh_public_key='${{ secrets.DEPLOY_SSH_PUBLIC_KEY }}'
```

- [ ] **Step 2: Write `.github/workflows/deploy.yml`**

```yaml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up SSH key
        run: |
          mkdir -p ~/.ssh && echo "${{ secrets.DEPLOY_SSH_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H 167.172.157.50 >> ~/.ssh/known_hosts
      - name: Install Ansible
        run: pipx install ansible-core && ansible-galaxy collection install -r requirements.yml
      - name: Run deploy
        env:
          ANSIBLE_PRIVATE_KEY_FILE: ~/.ssh/id_ed25519
        run: |
          ansible-playbook playbooks/deploy.yml \
            -e wp_db_password='${{ secrets.WP_DB_PASSWORD }}'
```

- [ ] **Step 3: Lint workflows**

Run: `actionlint .github/workflows/*.yml` (or rely on GitHub's checker after push).
Expected: no errors.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/
git commit -m "ci: provision (manual) and deploy (push) workflows"
```

---

## Task 12: `deploy.yml` playbook — ongoing updates + TLS

**Files:**
- Create: `playbooks/deploy.yml`

**Interfaces:**
- Consumes: `wp_plugins`, `wp_theme`, `wp_docroot`, `wp_domain`, `wp_admin_email`.
- Produces: re-applies config roles (idempotent) and reconciles WP core/plugins/themes to the pinned versions in `group_vars/all.yml`; issues/renews TLS once DNS points at the box.

- [ ] **Step 1: Write `playbooks/deploy.yml`**

```yaml
---
- name: Reconcile config + WordPress to declared state
  hosts: web
  become: true
  roles:
    - common
    - security
    - php
    - apache
    - wordpress          # re-runs plugin/theme install at pinned versions
  post_tasks:
    - name: Update WP core to latest minor (security)
      ansible.builtin.command:
        cmd: "sudo -u www-data wp core update --minor --path={{ wp_docroot }}"
      register: coreup
      changed_when: "'Success' in coreup.stdout"

    - name: Obtain/renew Let's Encrypt cert (idempotent; needs DNS on this box)
      ansible.builtin.command:
        cmd: >
          certbot --apache -n --agree-tos -m {{ wp_admin_email }}
          -d {{ wp_domain }} {% for a in wp_aliases %}-d {{ a }} {% endfor %}
          --keep-until-expiring
      register: certbot
      changed_when: "'Congratulations' in certbot.stdout or 'renewed' in certbot.stdout"
      failed_when: certbot.rc != 0 and 'DNS problem' not in certbot.stderr | default('')
```

- [ ] **Step 2: Syntax + lint**

Run: `ansible-playbook playbooks/deploy.yml --syntax-check && ansible-lint playbooks/deploy.yml`
Expected: clean.

- [ ] **Step 3: Dry run (check mode) — DNS not yet cut, certbot step tolerated**

Run: `ansible-playbook playbooks/deploy.yml -e wp_db_password=... --check --diff`
Expected: no unexpected changes on a converged box; certbot task reports DNS-not-ready without failing the play.

- [ ] **Step 4: Commit**

```bash
git add playbooks/deploy.yml
git commit -m "feat: deploy playbook — reconcile + core update + TLS"
```

---

## Task 13: GitHub repo, secrets, and cutover runbook

**Files:**
- Create: `docs/RUNBOOK.md`

**Interfaces:**
- Produces: a documented, repeatable cutover; the repo published to GitHub with secrets populated.

> ⚠️ **Outward-facing / requires user confirmation** (global rule: no git/gh push without explicit go-ahead). Confirm before running any `gh repo create` / `git push` / `gh secret set`.

- [ ] **Step 1: Write `docs/RUNBOOK.md`** documenting the exact cutover order:
  1. Populate GitHub Secrets (list each name + how the value is generated).
  2. Run **Provision** workflow → verify site over IP with a `hosts`-file override.
  3. Run **migrate** playbook (locally, with old-box SSH) → verify content + scans pass.
  4. Smoke test: homepage, a few pages, wp-admin login, plugin functionality, `free -m` under load.
  5. Flip DNS A/AAAA records to `167.172.157.50`.
  6. Run **Deploy** workflow → certbot issues TLS; verify `https://` + redirect.
  7. Soak 48h watching `free -m`, fail2ban, access logs; then decommission old box.

- [ ] **Step 2: (Confirm first) create GitHub repo and push**

```bash
gh repo create littlewolfdigital/lwd-infra --private --source=. --remote=origin
git push -u origin main
```

- [ ] **Step 3: (Confirm first) set GitHub Secrets**

```bash
gh secret set DEPLOY_SSH_KEY < ~/.ssh/lwd_deploy
gh secret set DEPLOY_SSH_PUBLIC_KEY < ~/.ssh/lwd_deploy.pub
gh secret set DB_ROOT_PASSWORD --body "$(openssl rand -base64 24)"
gh secret set WP_DB_PASSWORD --body "$(openssl rand -base64 24)"
gh secret set WP_ADMIN_USER --body "..."
gh secret set WP_ADMIN_PASSWORD --body "$(openssl rand -base64 24)"
```

- [ ] **Step 4: Commit runbook**

```bash
git add docs/RUNBOOK.md
git commit -m "docs: cutover runbook"
```

---

## Self-Review

**Spec coverage:** §4 stack → Tasks 6–8; §5 repo layout → Task 1 + roles; §6 secrets → Tasks 11/13; §7 memory caps → Tasks 5/6/2 + verified Task 9.6; §8 migration → Task 10; §9 hardening → Tasks 3/4/6/7 + WP hardening Task 8; §10 workflows → Task 11; §11 cutover → Task 13. All sections covered.

**Placeholder scan:** No TBD/TODO; every code step contains real content. The two `openssl rand`/`--body "..."` admin-user values in Task 13 are intentional operator inputs, not plan placeholders.

**Type/name consistency:** FPM socket path `/run/php/php{{ php_version }}-fpm.sock` matches between `php` (Task 6) and `apache` (Task 7); `wp_db_user`=`wp`, `wp_db_name`=`wordpress` consistent across `mariadb`, `wordpress`, `migrate`; secret names consistent between workflows (Task 11) and roles (`deploy_ssh_public_key`, `db_root_password`, `wp_db_password`).

**Known risk to watch during execution:** the `a2dismod php{{php_version}}`/`mpm_prefork` loop uses `failed_when: false` because those mods may be absent on a clean box — verify Task 7.6 actually shows `mpm_event` + `proxy_fcgi` loaded rather than trusting the command's success.

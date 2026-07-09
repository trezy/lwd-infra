# Design: littlewolfdigital.com WordPress Platform (Ansible + GitHub Actions)

**Date:** 2026-07-08
**Status:** Approved (design), pending implementation plan
**Repo:** `lwd-infra`

## 1. Background & Motivation

The existing littlewolfdigital.com WordPress server (`137.184.31.220`) suffered
intermittent outages with CPU/RAM pinned at 100%. Diagnosis found two overlapping
problems:

1. **Resource exhaustion → OOM.** A 1 vCPU / ~1GB RAM / **no-swap** box running
   Apache `mpm_prefork` + mod_php with the stock `MaxRequestWorkers=150`. Each WP
   worker is ~60–80MB. An `xmlrpc.php` flood (~1345/day) plus `wp-login.php` brute
   force spawned enough fat workers to exhaust RAM, so the kernel OOM-killed
   `mysqld` roughly hourly → site down + crash-recovery CPU spikes.
2. **Compromise.** Hidden malware installed as four fake plugin folders
   (`mp-one`, `amp-hover`, `performance-taxonomy-compliance-constant`,
   `advanced-linkflow-control`), all containing `advanced-linkflow-control.php`.
   It self-hides from the plugin list via the `all_plugins` filter and fetches
   injected content from a hex-encoded C2 (`https://securitystats.top/get.php`).

WordPress core (6.9.4) and all plugins were current; the real liabilities were the
compromise and the EOL platform (PHP 7.4.3, Ubuntu 20.04, 1065-day uptime).

**Decision:** rebuild clean on a new server via reproducible infrastructure-as-code,
rather than cleaning the compromised box in place.

## 2. Goals

- Reproducible, version-controlled provisioning of the entire stack via Ansible.
- CI/CD via GitHub Actions; all secrets in GitHub Secrets.
- A memory-frugal stack that fits comfortably in ~956MB and cannot repeat the OOM.
- Clean migration of content (DB + uploads) with **no malware carried over**.
- Hardening that closes the original attack vectors (xmlrpc flood, brute force,
  unpatched OS).
- Ongoing WordPress core/plugin/theme updates driven from the repo.

## 3. Non-Goals

- DNS management (owner flips DNS at cutover; out of Ansible scope).
- Migrating the old box in place / forensic recovery of the compromise.
- Full GitOps of `wp-content` (uploads + DB remain server-side with backups).

## 4. Target Environment

- **Server:** `167.172.157.50`, Ubuntu 26.04 LTS, 1 vCPU / ~956MB RAM, root SSH.
- **Stack:** Apache 2 (event MPM) + PHP-FPM 8.3 + MariaDB.
  - Rationale: Apache preserves full `.htaccess` / `AllowOverride` compatibility
    (WP core rewrite rules, NitroPack, security plugins) while PHP-FPM's bounded
    worker pool replaces unbounded mod_php — fixing the OOM root cause without a
    risky nginx rewrite translation.
- **TLS:** Let's Encrypt via certbot (issued post-cutover).

## 5. Repository Layout

```
lwd-infra/
├── ansible.cfg
├── requirements.yml                 # galaxy collections (community.mysql, etc.)
├── inventory/production.yml         # host: 167.172.157.50
├── group_vars/all.yml               # NON-secret vars: domain, php_version,
│                                    #   plugin slugs + pinned versions, theme slug
├── playbooks/
│   ├── provision.yml                # full stack build + hardening
│   ├── migrate.yml                  # one-time: pull DB + uploads from old box, restore
│   └── deploy.yml                   # ongoing: WP core/plugin/theme updates, config re-apply
├── roles/
│   ├── common/                      # base packages, 2GB swap, timezone, unattended-upgrades
│   ├── security/                    # ufw (22/80/443), fail2ban (ssh + wp-login), sshd hardening
│   ├── apache/                      # apache2 event MPM, vhost, certbot TLS, xmlrpc deny
│   ├── php/                         # php8.3-fpm, extensions, tuned pool
│   ├── mariadb/                     # mariadb, low-memory tuning, db + user creation
│   └── wordpress/                   # wp-cli, core install, plugins, theme, WP hardening
└── .github/workflows/
    ├── provision.yml                # manual (workflow_dispatch)
    └── deploy.yml                   # push to main + manual dispatch
```

## 6. Secrets Management

GitHub Secrets is the single source of truth (no Ansible Vault). A workflow loads
secrets as environment variables and passes them to `ansible-playbook` as
extra-vars (`-e`) or via `lookup('env', ...)`.

- `DEPLOY_SSH_KEY` — runner → new server auth (as the `deploy` user; sudo escalation).
- `OLD_SERVER_SSH_KEY` — one-time migrate pull from `137.184.31.220`.
- `DB_ROOT_PASSWORD`, `WP_DB_PASSWORD`.
- `WP_ADMIN_USER`, `WP_ADMIN_PASSWORD`, `WP_ADMIN_EMAIL`.
- WordPress salts are generated fresh on the server (not carried over).

## 7. Memory Budget (must fit ~956MB)

| Component   | Cap    | Key config                                        |
|-------------|--------|---------------------------------------------------|
| PHP-FPM     | ~300MB | `pm=ondemand`, `pm.max_children=6`, `memory_limit=256M` |
| MariaDB     | ~250MB | `innodb_buffer_pool_size=128M`, `performance_schema=off` |
| Apache event| ~80MB  | modest child/thread limits                        |
| OS + buffers| ~150MB | —                                                 |
| Swap        | 2GB    | swapfile, `vm.swappiness=20`                       |

Bounded FPM workers are the structural fix: PHP concurrency can no longer expand
until RAM is exhausted.

## 8. Content Migration (security-conscious)

The old box is compromised, so migration copies **data, not code**:

- **Database (~12MB):** `mysqldump` on the old box → import on the new box. Then
  scan `wp_posts` / `wp_options` for injected `<script>` / base64 payloads.
- **Uploads (~8.5MB):** rsync from old box; verify **no `.php` files** exist under
  `wp-content/uploads` before serving.
- **Plugins (14):** reinstall fresh from wordpress.org at pinned current versions
  via wp-cli. **Plugin files are never copied** from the compromised box.
- **Theme (Ixion 1.1.5):** treated as **stock** — reinstall clean. If the rendered
  site looks wrong, revisit by scanning/copying the old theme then.
- **Regenerated, not copied:** `wp-config.php` (fresh salts + creds),
  `mu-plugins/InitUmbrella.php` (auto-regenerates from the `wp-health` plugin).
- **Never transferred:** the 4 malware plugin folders.

## 9. Hardening

General server hardening plus WordPress-specific measures. Given this box replaces
a compromised one, hardening explicitly closes the vectors that were exploited
(brute force, xmlrpc flood, unpatched platform, file-based webshells).

**Network / firewall (`security` role)**
- ufw: default-deny incoming, allow only 22, 80, 443.
- fail2ban jails for SSH and `wp-login.php` (and `xmlrpc` as defense-in-depth).
- sysctl network hardening: SYN cookies, ignore ICMP broadcasts, disable source
  routing / IP forwarding / redirect acceptance, log martians, reverse-path filter.

**SSH (`security` / `common` roles)**
- A dedicated sudo `deploy` user is created; **`PermitRootLogin no`** (root SSH
  fully disabled). GitHub Actions authenticates as `deploy` and escalates via sudo.
- Key-only auth (`PasswordAuthentication no`); disable unused auth methods; short
  login grace time.
- Bootstrap note: initial provisioning connects as root (current access) to create
  `deploy`, then subsequent runs use `deploy`.

**OS (`common` / `security` roles)**
- `unattended-upgrades` for automatic security patches.
- Minimal package footprint; remove unused services.
- 2GB swap (also in the memory budget).

**PHP (`php` role)** — limits webshell blast radius:
- `disable_functions` for `exec, system, passthru, shell_exec, proc_open, popen`.
- `expose_php = Off`; conservative `open_basedir` scoped to the docroot + tmp.

**Apache / WordPress (`apache` / `wordpress` roles)**
- **Deny `xmlrpc.php`** at the vhost level (Jetpack is inactive, so safe).
- **Block PHP execution under `wp-content/uploads`** (stops uploaded webshells).
- Deny direct access to `wp-config.php`, `.htaccess`, dotfiles; disable directory
  listing (`Options -Indexes`).
- `DISALLOW_FILE_EDIT` in `wp-config.php` (no plugin/theme editor in admin).
- Restrict filesystem write perms (WordPress files owned non-www-data where possible).

## 10. GitHub Actions Workflows

- **`provision.yml`** — `workflow_dispatch`; runs `provision.yml` playbook against
  the production inventory. Full stack build + hardening.
- **`deploy.yml`** — on push to `main` (infra/config changes) and manual dispatch;
  re-applies config and runs WP core/plugin/theme updates to pinned versions.
- Runner: GitHub-hosted Ubuntu; installs Ansible, loads `DEPLOY_SSH_KEY`, executes
  playbooks. Migration (`migrate.yml`) is a one-time manual dispatch.

## 11. Cutover Sequence

1. Run `provision` → full stack on the new box.
2. Run `migrate` → restore DB + uploads (DNS still on old box; test via hosts file / IP).
3. Verify over IP: plugins load, theme renders, no malware, memory within budget.
4. Flip DNS → new box; run certbot for Let's Encrypt TLS.
5. Soak, then decommission the old box.

## 12. Assumptions & Open Items

- Ixion theme is stock (confirmed assumption; revisit only if rendering breaks).
- All 14 active/inactive plugins are available on wordpress.org at current versions.
- Owner performs the DNS cutover; TLS is issued after DNS points at the new box.
- New server remains 1 vCPU / ~1GB; memory budget assumes no co-tenant services.
- **SSH access model (decided):** dedicated sudo `deploy` user, `PermitRootLogin no`.
  Initial provisioning bootstraps as root to create `deploy`; all subsequent runs
  connect as `deploy`.
- PHP `disable_functions` is applied to the **FPM pool only**, not the CLI ini, so
  wp-cli / Ansible provisioning tasks are unaffected.
```

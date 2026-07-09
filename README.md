# lwd-infra

Ansible-based provisioning, migration, and deployment for the
`littlewolfdigital.com` WordPress platform.

## Purpose

Provisions, hardens, and populates a clean WordPress server
(`167.172.157.50`) entirely from Ansible: Apache 2 (event MPM) +
PHP-FPM 8.3 + MariaDB on Ubuntu 26.04, tuned to fit ~956MB RAM with
2GB swap. Content is migrated from the compromised old box without
carrying over any malware. Everything is driven from GitHub Actions
with secrets stored in GitHub Secrets (no Ansible Vault).

## Repo layout

```
lwd-infra/
├── ansible.cfg
├── requirements.yml
├── inventory/production.yml
├── group_vars/all.yml
├── playbooks/           # provision.yml, migrate.yml, deploy.yml
├── roles/                # common, security, mariadb, php, apache, wordpress
└── .github/workflows/    # provision.yml, deploy.yml
```

## How to run

1. Install collections:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. Provision. On a **brand-new box only `root` exists** — the `deploy`
   user doesn't exist yet, so the very first provision must be run
   **once, locally, as root**. This one-time bootstrap creates the
   `deploy` user and stands up the full stack:

   ```bash
   ansible-playbook playbooks/provision.yml -u root -e ansible_user=root \
     -e deploy_ssh_public_key="$(cat ~/.ssh/lwd_deploy.pub)" \
     -e db_root_password=... \
     -e wp_db_password=... \
     -e wp_admin_user=... \
     -e wp_admin_password=...
   ```

   After this one-time bootstrap, the `security` role has disabled
   root SSH login (`PermitRootLogin no`), so all later runs — including
   subsequent runs of the `Provision` GitHub Actions workflow — connect
   as `deploy` instead:

   ```bash
   ansible-playbook playbooks/provision.yml \
     -e db_root_password=... \
     -e wp_db_password=... \
     -e wp_admin_user=... \
     -e wp_admin_password=... \
     -e deploy_ssh_public_key="..."
   ```

3. Migrate content (data-only: DB + uploads, no plugin/theme code)
   from the old box — run manually, requires SSH access to the old
   host:

   ```bash
   ansible-playbook playbooks/migrate.yml -e wp_db_password=...
   ```

4. Deploy / reconcile ongoing changes and issue/renew TLS (after
   DNS points at the box):

   ```bash
   ansible-playbook playbooks/deploy.yml -e wp_db_password=...
   ```

In normal operation, provisioning and deploys run via the GitHub
Actions workflows in `.github/workflows/`, not by hand.

## Required GitHub Secrets

Secrets are injected as Ansible extra-vars at runtime and are never
committed to this repo (no Ansible Vault, no `wp-config.php` in git).

| Secret | Used for |
| --- | --- |
| `DEPLOY_SSH_KEY` | Private key CI uses to SSH into the target host as `deploy`. |
| `DEPLOY_SSH_PUBLIC_KEY` | Public key installed for the `deploy` user during provisioning. |
| `DB_ROOT_PASSWORD` | MariaDB root password. |
| `WP_DB_PASSWORD` | Password for the WordPress DB user (`wp`). |
| `WP_ADMIN_USER` | WordPress admin username created during install. |
| `WP_ADMIN_PASSWORD` | WordPress admin password created during install. |

## Notes

- SSH: dedicated sudo `deploy` user; `PermitRootLogin no` and
  `PasswordAuthentication no` once hardened. Bootstrap connects as
  root to create `deploy`.
- Idempotence: every role should report `changed=0` on a second
  consecutive run.
- `.gitignore` excludes `*.sql`, `*.sql.gz`, and `fetched/` — never
  commit migration data.

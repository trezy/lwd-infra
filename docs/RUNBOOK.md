# Cutover Runbook — littlewolfdigital.com

This runbook documents the exact, ordered steps for cutting over from the
compromised old box (`137.184.31.220`) to the new, hardened box
(`167.172.157.50`). It is written as instructions for a human operator to
run manually; nothing in this document should be executed automatically.

## 1. Populate GitHub Secrets

Set the following secrets on the `lwd-infra` GitHub repo (Settings → Secrets
and variables → Actions) before running any workflow:

| Secret name              | How the value is generated                                                                 |
|---------------------------|---------------------------------------------------------------------------------------------|
| `DEPLOY_SSH_KEY`          | Private half of a dedicated ed25519 keypair generated for CI (e.g. `ssh-keygen -t ed25519 -f ~/.ssh/lwd_deploy -C "ci-deploy"`, no passphrase). Contents of `~/.ssh/lwd_deploy`. |
| `DEPLOY_SSH_PUBLIC_KEY`   | Public half of the same keypair. Contents of `~/.ssh/lwd_deploy.pub`. Installed on the box for the `deploy` user by the `security` role. |
| `DB_ROOT_PASSWORD`        | Random secret, e.g. `openssl rand -base64 24`. Used to set the MariaDB root password on first provision. |
| `WP_DB_PASSWORD`          | Random secret, e.g. `openssl rand -base64 24`. Used for the `wp`@`localhost` MariaDB user and written into `wp-config.php`. |
| `WP_ADMIN_USER`           | Chosen WordPress admin username (operator-supplied, not randomly generated). |
| `WP_ADMIN_PASSWORD`       | Random secret, e.g. `openssl rand -base64 24`. WordPress admin account password. |

Secrets are injected as Ansible extra-vars at workflow runtime (see
`.github/workflows/provision.yml` and `.github/workflows/deploy.yml`) — they
are never committed to the repo and never stored in Ansible Vault.

## 2. Provision the box

On a brand-new box only `root` exists — the `deploy` user hasn't been
created yet, so the **very first provision must be a one-time, local
bootstrap run as root**, not the GitHub Actions workflow:

```
ansible-playbook playbooks/provision.yml -u root -e ansible_user=root \
  -e deploy_ssh_public_key="$(cat ~/.ssh/lwd_deploy.pub)" \
  -e db_root_password='...' \
  -e wp_db_password='...' \
  -e wp_admin_user='...' \
  -e wp_admin_password='...'
```

This composes all six roles (`common` → `security` → `mariadb` → `php` →
`apache` → `wordpress`) and stands up a fresh WordPress install. The
`security` role creates the `deploy` user and then disables root SSH
login, so root access is gone once this completes.

For any **subsequent** re-provision, trigger the `Provision` workflow
(`workflow_dispatch`) from GitHub Actions with `connect_user` left at its
default (`deploy`) — it now connects as the `deploy` user created above.

Verify the site is reachable over the bare IP before DNS is cut, using a
local `/etc/hosts` override (e.g. `167.172.157.50 littlewolfdigital.com`)
so the vhost's `ServerName` matches:

```
curl -I http://littlewolfdigital.com/   # via hosts-file override
```

Expected: `HTTP/1.1 200 OK`.

## 3. Run the migrate playbook

Run `playbooks/migrate.yml` **locally** (not from CI) with SSH access to
the old box (`137.184.31.220`), since it requires an old-box SSH key that
should not be stored as a repo secret:

```
ansible-playbook playbooks/migrate.yml -e wp_db_password='...'
```

This exports the DB and uploads from the old box, scans the DB dump for
known injected payloads (aborting the play if a match is found), imports
the DB and uploads into the new box, and asserts no `.php` files exist
under `wp-content/uploads`.

Verify:
- The malware scan play passed (no abort).
- The uploads `.php` assertion passed (no `.php` files found).
- Page/post counts on the new box match the old site.
- `blogname` and other site options match.

## 4. Smoke test

With the hosts-file override still in place, manually verify:
- Homepage loads correctly.
- A handful of interior pages load correctly.
- wp-admin login succeeds with `WP_ADMIN_USER` / `WP_ADMIN_PASSWORD`.
- Key plugin functionality works (contact form, forms, SEO meta, etc.).
- Memory headroom under load: `free -m` shows used well under total with
  swap available.

## 5. Flip DNS

Update the `A`/`AAAA` records for `littlewolfdigital.com` and
`www.littlewolfdigital.com` to point at `167.172.157.50`. This step is
manual and out-of-scope for Ansible. Allow for DNS propagation before
proceeding.

## 6. Run the Deploy workflow

Once DNS has propagated, trigger the `Deploy` workflow (push to `main`, or
`workflow_dispatch`). It runs `playbooks/deploy.yml`, which reconciles
config roles, updates WP core to the latest minor version, and runs
`certbot --apache` to obtain/renew the Let's Encrypt certificate for
`littlewolfdigital.com` and its alias.

Verify:
- `https://littlewolfdigital.com/` loads with a valid certificate.
- `http://` requests redirect to `https://`.

## 7. Soak and decommission

Monitor the new box for 48 hours:
- `free -m` for memory pressure/swap usage.
- `fail2ban-client status sshd` / `fail2ban-client status wordpress` for
  banned IPs and jail health.
- Apache access/error logs for anomalies.

After a clean 48-hour soak, decommission the old (compromised) box
(`137.184.31.220`).

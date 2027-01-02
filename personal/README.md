# Personal Stack

Self-hosted personal finance with [Securo](https://github.com/securo-finance/securo). Accounts, transactions, budgets, and bank sync stay on this host.

## Before first deploy

Create the data folders and give them to the TrueNAS `apps` user (UID/GID 568):

```bash
cd /mnt/Starlink/Stacks/homelab-stacks && sudo mkdir -p personal/configs/securo/{postgres,attachments,app-backups} && sudo chown -R 568:568 personal/configs/securo
```

`postgres` must be empty on the first start. The official Postgres image initializes only an empty data folder, and that folder must be owned by 568 because `db` runs as `568:568`.

`db-backup` runs as `568:568` and writes dumps to `/mnt/Starlink/Backups/securo`. That path is a separate key-encrypted ZFS dataset owned by `apps`. TrueNAS unlocks it at boot. Export its key and keep it safe.

If the dataset is locked, Docker would create an empty plain folder at `/mnt/Starlink/Backups/securo` and write unencrypted dumps there. Confirm the dataset is unlocked before starting the stack.

The Securo app containers (`backend`, `migrate`, `celery-worker`, `celery-beat`, and `frontend`) keep the image default user. They write `attachments` and `app-backups` as root inside the container.

## Services

### Securo
**Personal finance** — Open-source finance manager for accounts, transactions, budgets, and optional bank sync.

- **Images**: `ghcr.io/securo-finance/securo-backend:0.30.0`, `ghcr.io/securo-finance/securo-frontend:0.30.0`
- **Database**: `pgvector/pgvector:1.0.0-pg16` (PostgreSQL 16.16)
- **Cache**: `redis:8.12.2-alpine`
- **Backup sidecar**: `prodrigestivill/postgres-backup-local:16`
- **Restart Policy**: Unless stopped
- **Network**: Dedicated `personal` network. Postgres has no published port.

#### Ports
| Port | Service |
|------|---------|
| 127.0.0.1:3000 | Frontend (loopback only) |

The backend is reached through the frontend on the stack network. It has no published host port.

#### Access
Reach Securo only over Tailscale with `tailscale serve`. Do not add a router port-forward, an Nginx Proxy Manager proxy host, or a Cloudflare Tunnel hostname.

The Tailscale app on this host needs host networking, and HTTPS certificates must be enabled in the tailnet. In the Tailscale app shell:

```bash
tailscale serve --bg --https=443 http://127.0.0.1:3000
```

Then open `https://<machine>.<tailnet>.ts.net` and create the first account.

Set `SECURO_PUBLIC_URL` to that same HTTPS origin so login, CORS, and passkeys match the browser address.

#### Required Environment Variables
Create these in the Portainer stack environment. Do not commit them.

| Variable | Purpose |
|----------|---------|
| `SECURO_SECRET_KEY` | Application signing secret. Generate with `openssl rand -hex 32`. |
| `SECURO_DB_USER` | Postgres role created on first start. |
| `SECURO_DB_PASSWORD` | Postgres role secret. Use URL-safe characters, for example `openssl rand -hex 24`. |
| `SECURO_DB_NAME` | Postgres database name created on first start. |
| `SECURO_PUBLIC_URL` | Public origin of the UI, for example `https://<machine>.<tailnet>.ts.net`. |

`REQUIRE_SECRET_KEY` is set to `true` in Compose, so the stack refuses to start without `SECURO_SECRET_KEY`. `AGENTS_ENABLED` and `PLUGINS_ENABLED` are `false`. The agents and plugins Compose profiles are omitted.

SimpleFIN needs no Compose credentials. After the first login, enable SimpleFIN under Admin Settings → Bank connections if it is off, then paste the SimpleFIN setup value in the Securo UI.

#### Volumes
- `/mnt/Starlink/Stacks/homelab-stacks/personal/configs/securo/postgres` — Database files
- `/mnt/Starlink/Stacks/homelab-stacks/personal/configs/securo/attachments` — Uploaded files
- `/mnt/Starlink/Stacks/homelab-stacks/personal/configs/securo/app-backups` — In-app backup archives
- `/mnt/Starlink/Backups/securo` — Nightly logical database dumps on a key-encrypted ZFS dataset

The stack config paths are gitignored. Never commit database files, dumps, or app data.

---

## Backups

The `db-backup` sidecar writes a nightly `pg_dump` to `/mnt/Starlink/Backups/securo` and keeps 7 daily, 4 weekly, and 6 monthly dumps.

That path is a separate key-encrypted ZFS dataset owned by `apps`. TrueNAS unlocks it at boot. Export its key and keep it safe. The dumps hold financial data.

If the dataset is locked, Docker would create an empty plain folder at that path and write unencrypted dumps there. Confirm the dataset is unlocked before starting the stack.

Restore a dump with the stack stopped except Postgres:

```bash
gunzip -c /mnt/Starlink/Backups/securo/daily/<dump>.sql.gz \
  | docker exec -i securo-db psql -U "$SECURO_DB_USER" -d "$SECURO_DB_NAME"
```

Also restore `attachments` if uploaded files matter. Keep `SECURO_SECRET_KEY` with the backups so stored bank credentials still open.

---

## Updates

Images are pinned. Bump the tags in `personal/compose.yaml` in a reviewed pull request, then redeploy the stack in Portainer. Do not switch these services to `latest`.

Take a database dump before a version bump. Schema migrations run on startup.

---

## Quick Start

1. Run the folder prep in [Before first deploy](#before-first-deploy).
2. In Portainer, add a stack from this Git repository using `personal/compose.yaml`.
3. Add the environment variables listed above.
4. Deploy the stack.
5. Run the `tailscale serve` command above.
6. Open Securo, create the first account, and connect SimpleFIN in the UI.

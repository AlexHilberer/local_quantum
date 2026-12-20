# local_quantum

[FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser) as the web file server of the homelab (Raspberry Pi): one browser UI for the homelab files, reached at <https://quantum.hilberer.dev> and signed in with the homelab SSO (authentik, OIDC).

## Software

FileBrowser Quantum is an open-source (Apache-2.0) fork of FileBrowser with multiple sources, per-source permissions, OIDC login and indexed search. The image is pinned by version and digest in `docker-compose.yml`:

`ghcr.io/gtsteffaniak/filebrowser:2.1.0-stable@sha256:17de8d0ac6a6bcfd5ef9aca43d6c0aa2fd031a07d6ee9b8a3b7c6c646efe35bf`

## Filesystem layout

Each entry in the UI is a source with its own container path. The container paths mirror what the other services use.

| Source in the UI | Container path | Host path | Access |
|------------------|----------------|-----------|--------|
| `Files` | `/files` | `/mnt/bulk/files` | read-write: general file space for personal files, for later use |
| `Media` | `/media` | `/mnt/bulk/media` | read-write: `music`, `movies`, `tvshows`, the same folders Jellyfin serves as `/media/...` |
| `CertPrepper Inbox` | `/certprepper/inbox` | `/home/pi/CredPrepper/ingest/inbox` | read-write: drop zone for new CertPrepper question packages (ingested daily at 03:00 by `CredPrepper/ingest/run.sh`) |
| `CertPrepper PDFs` | `/certprepper/pdf` | volume `certprepper_blobs`, subpath `exports` | read-only: exam PDFs exported from CertPrepper; the `.meta` sidecars are hidden by a source rule |
| `Expense Receipts` | `/expenses/receipts` | volume `expense-tracker_receipts` | read-only: uploaded receipt images and PDFs; the derived `thumbs/` and `pages/` folders are hidden by source rules |
| `Postgres Backups` | `/backups/postgres` | `/mnt/bulk/backups/postgres` | read-only: nightly dumps of the central PostgreSQL |

Each source has `defaultEnabled: true`, so the allow-listed SSO users get all of them on first sign-in and on every restart. Writable sources grant view, download, modify, create and delete; the read-only sources are also `readOnly: true` in the source config and mounted read-only in the container.

`CertPrepper PDFs` and `Expense Receipts` mount the named Docker volumes of the other services instead of host paths, so the compose file does not depend on the Docker volume directory layout. Both are mounted read-only; Quantum never writes into them.

The CertPrepper question bank itself lives in PostgreSQL, not in files; `exam_questions/` is only the import drop folder and is not exposed here. Use the CertPrepper app to browse the bank. The `exports` folder fills from CertPrepper's PDF export (on request in the app, and every Sunday at 05:00 from `local-cronn` via `python -m app.weekly`).

Nothing else from the host is mounted. In particular `/home/pi` is not exposed (it holds `.env` files, `.ssh` and the homelab credentials), and neither is the Jellyfin config (it holds the SSO client secret). To add another path, add a volume in `docker-compose.yml`, a source in `config.yaml`, and document it here.

### Sidebar layout

The sources are grouped under headings in the sidebar (a `divider` link renders as a text label). Subfolders of a source are separate links to that source with a subpath:

```
Files
Media
  Movies
  TV Shows
  Music
CertPrepper
  Inbox
  PDFs
Archive
  Expense Receipts
  Postgres Backups
```

Sidebar links are per-user app state in `data/database.sqlite`, not part of `config.yaml`: each user can edit them under Settings → Profile, and an admin can define defaults under Settings → User management → sidebar link defaults.

### Storage

| What | Path | Disk |
|------|------|------|
| Config | `config.yaml` in this checkout | SD card |
| Database (users, access rules, activity) | `data/` in this checkout (git-ignored except `.gitkeep`) | SD card, fast |
| Preview cache | `/mnt/bulk/quantum/cache` | HDD |
| Files, media, backups | `/mnt/bulk/files`, `/mnt/bulk/media`, `/mnt/bulk/backups` | HDD |
| CertPrepper inbox and bank | `/home/pi/CredPrepper/ingest/inbox`, `/home/pi/CredPrepper/exam_questions` | SD card |
| CertPrepper PDFs, expense receipts | volumes `certprepper_blobs` (`exports/`), `expense-tracker_receipts` | HDD |

## Single sign-on (authentik)

The application is declared in `local-authentik/blueprints/quantum.yaml`. FileBrowser Quantum has no local password login here: `auth.methods.password.enabled` is `false` and OIDC is the only method, so visiting the site redirects to authentik.

| Setting | Value |
|---------|-------|
| Application / slug | `Quantum` / `quantum` |
| Provider / client ID | `quantum` |
| Issuer | `https://auth.hilberer.dev/application/o/quantum/` |
| Redirect URI | `https://quantum.hilberer.dev/api/auth/oidc/callback` |
| Scopes | `openid email profile groups` |
| Client secret | `QUANTUM_CLIENT_SECRET` in `local-authentik/.env` and in `local_quantum/.env` (passed to the container as `FILEBROWSER_OIDC_CLIENT_SECRET`) |
| Access | Policy binding to `homelab-admins`; `adminGroup` and `userGroups` both require `homelab-admins` |
| User name | `preferred_username` (so authentik `Alex` becomes the Quantum user `Alex`) |

The blueprint reuses the `homelab groups` scope mapping defined with `blueprints/jellyfin.yaml`, which returns the authentik group names in the `groups` claim. On the first OIDC login the user is created and, because `Alex` is in `homelab-admins`, receives admin rights.

Behind Caddy, FileBrowser must trust the proxy headers to build the HTTPS callback URL: `http.trustProxyHeaders: true` and `http.trustedProxies: [172.16.0.0/12]` cover the Caddy container's Docker network. The host port is bound to `172.17.0.1:8100`, so only Caddy and the host can reach it, not the LAN. `extra_hosts` maps `auth.hilberer.dev` to the host gateway so the container can fetch the discovery document and exchange the code.

## Run

The repo is deployed by the self-hosted GitHub Actions runner in `local_github_actions_container` (push to `main`, see `.github/workflows/deploy.yml`).

First setup on a fresh machine:

1. Create the host folders and give them to uid 1000:

   ```bash
   sudo mkdir -p /mnt/bulk/files /mnt/bulk/quantum/cache
   sudo chown 1000:1000 /mnt/bulk/files /mnt/bulk/quantum /mnt/bulk/quantum/cache
   ```

2. Copy `.env.example` to `.env` (mode 600) and set `QUANTUM_CLIENT_SECRET` to the same value as in `local-authentik/.env`.
3. Apply the authentik blueprint by deploying `local-authentik`.
4. `docker compose up -d`, then open <https://quantum.hilberer.dev>.

Local checks:

```bash
curl -fsS http://172.17.0.1:8100/health
docker logs quantum --tail 100
curl -s https://auth.hilberer.dev/application/o/quantum/.well-known/openid-configuration | jq .issuer
```

## Operations

- **Updates:** change the image tag and digest in `docker-compose.yml` to the new release (<https://github.com/gtsteffaniak/filebrowser/releases>) and push. The pin prevents surprise updates. Check the release notes for config changes before moving to a new major version.
- **Logs:** `docker logs -f quantum`. The `TIMESTAMP` and level are in each line (`INF`, `WRN`, `ERR`).
- **Backup:** `config.yaml` is in git; `data/` holds the SQLite database with users, access rules and activity, and should be included in a backup. The indexed sources live on the HDD and are only referenced, not copied into the container.
- **Users and permissions** can be managed in the UI (Settings → User management) and are stored in `data/database.sqlite`. Sources stay in `config.yaml`; changes there need a container restart (`docker compose restart quantum`).
- **Uploads and large files** pass through Caddy; `client_max_body_size` does not apply because Caddy has no such limit by default.
- **Logout** ends the Quantum session; the authentik session stays until it is ended in authentik.

## Notes

- Media changes made in the UI are immediately visible to Jellyfin; the media folders are shared read-write on purpose. Jellyfin scans them on its own schedule.
- The CertPrepper inbox is shared read-write; `CredPrepper/ingest/run.sh` ignores entries whose name starts with a dot, so upload a package under a hidden name and rename it when complete.
- Postgres backups are read-only in both the app config and the mount.
- `CertPrepper PDFs` and `Expense Receipts` are mounted read-only from the other services' named volumes; deleting or renaming files there is not possible from Quantum.
- The preview cache can be cleared safely while the container is stopped; it rebuilds on demand.

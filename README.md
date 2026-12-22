# kavita

[Kavita](https://www.kavita-read.com/) — self-hosted comics/manga/ebook server for the homelab.
It scans a library directory, pulls metadata, and serves a read-from-anywhere web UI with
multi-user support, progress sync, and OPDS. This repo is the deployment stack, served at
**books.miikonet.net** (Caddy → `192.168.1.50:5000`), deployed as a Dockhand git stack on the
Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `app` | `lscr.io/linuxserver/kavita:latest` | LinuxServer.io image, runs as uid/gid 1000 |

## Architecture

Single container. Kavita listens on **5000** inside the container; the published host port comes
from the stack `.env`. Config, database, and caches live in the named volume `kavita_config`;
the library itself is an **external** named volume `kavita_books` mounted at `/data` — Kavita only
reads it, so you organize files there (or sync them from the NAS) independently of the container
lifecycle.

```
Caddy (books.miikonet.net) ──> 192.168.1.50:$host_port ──> kavita app:5000
                                                        ├── /config  (named volume kavita_config)
                                                        └── /data    (external volume kavita_books)
```

### Ports

- `$host_port:$container_port` — both come from the stack `.env` (Kavita listens on **5000**
  inside the container; the public site is `books.miikonet.net`).

### Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `kavita_config` | `/config` | named volume — Kavita database, metadata, caches |
| `kavita_books` | `/data` | **external** named volume — library root, pre-created on the host |

### Environment

Set in the stack `.env` on the host (Dockhand env store):

- `host_port`, `container_port` — port mapping (Kavita container port is 5000)

Fixed in `compose.yaml`:

- `PGUID=1000`, `PGID=1000` — file ownership for the bind-mounted library
- `TZ=Australia/Perth`
- `ASPNETCORE_FORWARDEDHEADERS_ENABLED=1` — required behind the Caddy proxy for correct
  scheme/host forwarding

## Prerequisites

- Linux host with Docker Engine and the Compose v2 plugin (`docker compose version`).
- ~1 GB RAM for the app itself; disk for your library (external volume).
- The external library volume must exist before first start (compose declares it `external: true`).
- Optional: a reverse proxy (Caddy here) and DNS record if you want `books.<your-domain>`.

## Setup from scratch

### 1. Directory layout

```
kavita/
├── compose.yaml      # the stack (committed)
├── .env              # host_port / container_port (not committed)
└── .env.example
```

### 2. Create the external library volume

```bash
docker volume create kavita_books
# populate it with your library, e.g.:
docker run --rm -v kavita_books:/data -v /path/to/your/comics:/src alpine \
  sh -c 'cp -a /src/. /data/'
```

Library layout Kavita understands: one subdirectory per series, e.g.
`/data/<Series Name>/<issue files>`. Kavita does not modify anything under `/data`.

### 3. Configure `.env`

```bash
cp .env.example .env
```

`.env.example` contents (every variable):

| Variable | Purpose | Example | Notes |
| --- | --- | --- | --- |
| `host_port` | port published on the host | `5000` | pick a free port; must match what your proxy points at |
| `container_port` | port Kavita listens on | `5000` | keep at 5000 unless you change the image defaults |

### 4. compose.yaml

```yaml
name: kavita

x-default-logging: &default-logging
  driver: local
  options:
    max-size: "10m"
    max-file: "3"

services:
  app:
    image: lscr.io/linuxserver/kavita:latest
    restart: unless-stopped

    ports:
      - $host_port:$container_port

    environment:
      - PGUID=1000
      - PGID=1000
      - TZ=Australia/Perth
      - ASPNETCORE_FORWARDEDHEADERS_ENABLED=1

    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:5000/healthcheck || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

    volumes:
      - kavita_config:/config
      - kavita_books:/data #optional

volumes:
  kavita_config:
  kavita_books:
      external: true
```

### 5. Validate and start

```bash
docker compose config          # validate the merged result
docker compose up -d
docker compose ps              # wait for health: starting -> healthy
```

## Usage

- **Web UI**: `http://<host>:5000` (here: `https://books.miikonet.net`). First run asks you to
  create the admin account, then add libraries pointing at subdirectories of `/data`; Kavita
  scans on add.
- **API**: Kavita exposes a REST API under `/api`.
  Auth header: `Authorization: ApiToken <token>` — create a token under
  User Settings → Personal → API Keys (admin). Verified endpoints (401 without a token):

```bash
TOKEN=<your-api-token>
BASE=http://localhost:5000
# list libraries
curl -s -H "Authorization: ApiToken $TOKEN" "$BASE/api/Library"
# list users
curl -s -H "Authorization: ApiToken $TOKEN" "$BASE/api/Users"
```

- **Day-2 ops**:

```bash
docker compose stop            # stop, keep containers
docker compose start           # start again
docker compose pull && docker compose up -d   # upgrade (DB migrations run on start)
docker compose logs -f app     # follow logs
```

## Healthchecks & troubleshooting

- **Probe**: the committed compose healthcheck is `curl -fsS http://localhost:5000/healthcheck`
  (CMD-SHELL, 30s interval, 20s start period). History: the image used to ship an
  `/app/healthcheck` script; it was dropped from the image, which broke the original probe —
  fixed live on 2026-12-20, committed as `ff15080` on 2026-12-21. The regression re-appeared once
  on 2026-12-21 because
  the live stack dir on the Docker host **is not a git checkout** — hotfixes applied there never
  reached the repo. Rule: any live-stack fix must be made in **both** places (the host stack dir
  and this repo), or the next Dockhand deploy silently reverts it.
- **Container unhealthy / flapping**: check `docker compose logs app`; a slow first start can
  exceed `start_period` — raise it rather than retrying blindly. The library volume is read-only
  for Kavita, so an unhealthy state is about `/config`, not the books.
- **Permission denied under `/config` or `/data`**: the image runs as uid/gid 1000
  (`PGUID`/`PGID`); chown host-side library files accordingly.
- **Wrong scheme/redirects behind the proxy**: keep
  `ASPNETCORE_FORWARDEDHEADERS_ENABLED=1` and make sure the proxy forwards `X-Forwarded-Proto`/
  `X-Forwarded-Host`.
- **Library empty after adding files**: Kavita does not auto-rescan on external file changes —
  trigger a rescan from the UI (Manage → Rescan) or via the API.

## Operations

- **Backup**: `kavita_config` holds the database and reading state — snapshot the named volume
  before upgrades (`docker run --rm -v kavita_kavita_config:/data -v $PWD:/backup alpine tar czf
  /backup/kavita-config.tgz -C /data .`).
- **Restore**: stop the stack, clear the volume (`docker volume rm kavita_kavita_config`),
  recreate, untar the backup back in, start.
- **Upgrade**: bump the image tag, `docker compose pull && docker compose up -d`. Kavita migrations
  run on start; keep the config backup above.
- Library files live in the external `kavita_books` volume — Kavita only reads them; organize
  libraries there, then rescan from the UI.
- **Deploy here**: this repo is registered as a Dockhand git stack, but the live stack dir on the
  Docker host is **not a git checkout** — it drifted from the repo once (the healthcheck fix,
  2026-12-21). Edit both places and let Dockhand deploys stay in sync. The healthcheck-fix backup
  (pre-fix compose) lives at `/home/<user>/backups/kavita-healthcheck-20261220` on the host.
  Env vars live in Dockhand's encrypted stack env store (`.env.dockhand` in the stack dir), not in
  a committed `.env`.
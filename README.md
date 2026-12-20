# kavita

[Kavita](https://www.kavita-read.com/) — comics/manga/ebook server for the homelab, served at
**books.miikonet.net** (Caddy → `192.168.1.50:5000`). Deployed as a Dockhand git stack on the
Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `app` | `lscr.io/linuxserver/kavita:latest` | LinuxServer.io image, runs as uid/gid 1000 |

## Ports

- `$host_port:$container_port` — both come from the stack `.env` (Kavita listens on **5000**
  inside the container; the public site is `books.miikonet.net`).

## Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `kavita_config` | `/config` | named volume — Kavita database, metadata, caches |
| `kavita_books` | `/data` | **external** named volume — library root, pre-created on the host |

## Environment

Set in the stack `.env` on the host (Dockhand env store):

- `host_port`, `container_port` — port mapping (Kavita container port is 5000)

Fixed in `compose.yaml`:

- `PGUID=1000`, `PGID=1000` — file ownership for the bind-mounted library
- `TZ=Australia/Perth`
- `ASPNETCORE_FORWARDEDHEADERS_ENABLED=1` — required behind the Caddy proxy for correct
  scheme/host forwarding

## Healthcheck

The compose healthcheck runs the image's `/app/healthcheck` script. Gotcha (fixed 2026-12-20 on the
live stack): that script is unreliable — the working probe is
`curl -fsS http://127.0.0.1:5000/healthcheck`. If you replicate this stack, prefer the curl probe.

## Deploy

```bash
docker compose up -d
```

Or via Dockhand: this repo is registered as a git stack; env vars live in Dockhand's encrypted
stack env store, not in a committed `.env`.

## Operations

- **Backup**: `kavita_config` holds the database and reading state — snapshot the named volume
  before upgrades (`docker run --rm -v kavita_kavita_config:/data -v $PWD:/backup alpine tar czf
  /backup/kavita-config.tgz -C /data .`).
- **Upgrade**: bump the image tag, `docker compose pull && docker compose up -d`. Kavita migrations
  run on start; keep the config backup above.
- Library files live in the external `kavita_books` volume — Kavita only reads them; organize
  libraries there, then rescan from the UI.
# Answer Key — Assignment 06: Dev and Prod Compose for the Seller Portal

> 🔒 Trainer and grader use only. Automatic part: 60 points (30 Part A + 30 Part B). This key covers the
> **40 manual points** (`README-compose.md`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model solution (validated with `docker compose config`)

**`compose.yaml`** — base

```yaml
name: seller-portal

services:
  payouts:
    image: ${REGISTRY:?set REGISTRY}/seller-payouts:${TAG:?set TAG}
    networks: [front]
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8090/health', timeout=2)"]
      interval: 10s
      timeout: 3s
      retries: 5

  dashboard:
    image: ${REGISTRY:?set REGISTRY}/seller-dashboard:${TAG:?set TAG}
    networks: [front]
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 10s
      timeout: 3s
      retries: 5

  config-check:
    image: nginx:1.28-alpine
    network_mode: none
    volumes: ["./config/portal.json:/config/portal.json:ro"]
    command: ["sh", "-c", "test -s /config/portal.json && grep -q payouts /config/portal.json && echo 'portal config OK'"]
    restart: "no"

  gateway:
    image: nginx:1.28-alpine
    networks: [front]
    volumes: ["./gateway/nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on:
      config-check: { condition: service_completed_successfully }
      payouts: { condition: service_healthy }
      dashboard: { condition: service_healthy }

networks:
  front: {}
```

**`compose.override.yaml`** — development (loaded automatically)

```yaml
services:
  payouts:
    build:
      context: ../seller-payouts
      args: { APP_VERSION: "${TAG}" }
  dashboard:
    build:
      context: ../seller-dashboard
      args: { VERSION: "${TAG}" }
  gateway:
    ports: ["127.0.0.1:8097:80"]
```

**`compose.prod.yaml`** — production (named explicitly)

```yaml
x-logging: &logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }

services:
  payouts:
    read_only: true
    tmpfs: ["/tmp"]
    restart: unless-stopped
    logging: *logging
    deploy: { resources: { limits: { cpus: "0.50", memory: 192M } } }
  dashboard:
    read_only: true
    tmpfs: ["/tmp"]
    restart: unless-stopped
    logging: *logging
    deploy: { resources: { limits: { cpus: "0.50", memory: 128M } } }
  config-check:
    logging: *logging
    deploy: { resources: { limits: { cpus: "0.10", memory: 32M } } }
  gateway:
    ports: !override ["127.0.0.1:9097:80"]
    restart: unless-stopped
    logging: *logging
    deploy: { resources: { limits: { cpus: "0.25", memory: 64M } } }
```

**`gateway/nginx.conf`**

```nginx
server {
    listen 80;
    resolver 127.0.0.11 valid=10s;
    location = /healthz { return 200 "ok\n"; }
    location /payouts/ {
        set $payouts http://payouts:8090;
        rewrite ^/payouts/(.*)$ /$1 break;
        proxy_pass $payouts;
    }
    location /dashboard/ {
        set $dashboard http://dashboard:3000;
        rewrite ^/dashboard/(.*)$ /$1 break;
        proxy_pass $dashboard;
    }
}
```

**Commands**

```bash
cd ~/labs/assignment-06/seller-portal
printf 'TAG=dev\nREGISTRY=localhost:5000/ob\n' > .env
printf 'TAG=1.0.0\nREGISTRY=localhost:5000/ob\n' > prod.env
docker compose up -d --build                     # dev on 127.0.0.1:8097
curl -s localhost:8097/healthz; curl -s localhost:8097/payouts/payouts | head -c 120
TAG=1.0.0 docker compose build && TAG=1.0.0 docker compose push payouts dashboard
docker compose -p seller-portal-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d
curl -s localhost:9097/dashboard/sellers/kaveri-roasters/stats
```

Note the build arguments differ per service: `seller-payouts` expects `APP_VERSION`, `seller-dashboard`
expects `VERSION`. A learner who passes the same name to both gets `version: dev` in one service — the
automatic checks may still pass, so look for it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model `README-compose.md` (the parts that earn the marks)

**What differs between dev and prod**

| Setting | Dev | Prod | Why |
|---|---|---|---|
| Image source | `build:` from `../seller-*` | pulled `localhost:5000/ob/*:1.0.0` | Prod runs the exact tested artifact, never a local build |
| Published port | `127.0.0.1:8097` | `127.0.0.1:9097` | Both can run side by side; loopback only |
| Limits | none | cpus + memory on all four | A runaway service cannot starve the others |
| Filesystem | writable | `read_only` + `/tmp` tmpfs (APIs) | Nothing to modify or plant at runtime |
| Restart | default (`no`) | `unless-stopped` | Survive crashes and reboots |
| Logging | Docker default | json-file 10m × 3 via anchor | Logs can never fill the disk |
| Project name | `seller-portal` | `seller-portal-prod` | Separate containers, networks and volumes |
| Version | `TAG=dev` (`.env`) | `TAG=1.0.0` (`prod.env`) | `prod.env` is the record of what is deployed |

**Release:** `TAG=1.0.1 docker compose build && TAG=1.0.1 docker compose push payouts dashboard`, change
`TAG=1.0.1` in `prod.env`, run the prod `up -d`, check `/healthz` and `/version`.
**Roll back:** set `TAG=1.0.0` in `prod.env` and run the same prod `up -d` — images are still in the
registry, so it takes seconds.

**Design decisions (examples of real ones):**

1. `config-check` as a one-off job with `service_completed_successfully` — rejected: an entrypoint script
   in the gateway (mixes concerns, harder to see why it failed).
2. Gateway with Docker's DNS resolver and variables in `proxy_pass` — rejected: static upstreams (nginx
   would fail at start if a service is not yet resolvable, and cache old IPs after a recreate).
3. Separate override and prod files instead of profiles or one file with variables — rejected: profiles
   cannot remove `build:`/ports; one big file with conditionals is error-prone.
4. `ports: !override` in the prod file — rejected: listing ports in both files (Compose **merges** lists,
   so the dev port would leak into prod if the override file were ever loaded).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| Newcomer can run, release, roll back | 15 | Exact commands for all three, URLs, how to see logs; a classmate follows it without help | One flow missing or commands that do not work as written (7–10) | Missing (0–3) |
| Dev/prod table | 15 | Every difference present in the files is listed **with a reason** | Differences listed without reasons, or 2+ missing (6–10) | Missing (0–3) |
| Design decisions | 10 | Three real decisions, each with the rejected alternative and why | Decisions without alternatives (4–6) | Missing (0) |

**Common mistakes:** gateway port added in both files (two published ports in prod); `depends_on` without
conditions; secrets/passwords in `.env`; README describes intentions instead of commands.

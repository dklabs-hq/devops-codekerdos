# 0029 — Observability & Troubleshooting: Game Day on the Production Host

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 16 · Observability & Game Day | 120 min (10 demo · 60 lab · 40 game day · 10 recap) | 🟡 Low-cost · about US$0.10–0.20 (the Lab 0028 instance) — **full teardown at the end** | Docker CLI, Compose, cAdvisor, node-exporter, Prometheus, Grafana, Session Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "The site is slow" — at 9 p.m. on the first day of the sale

The server from Lab 0028 is running. Sooner or later something will go wrong on it: a process eats CPU,
a worker leaks memory, a dependency stops, a chatty container fills the disk. The on-call engineer needs
to **see** what is happening, be **told** before customers notice, and know **where to look** first.

| Hospital | Production host | What it means |
|---|---|---|
| Taking the pulse at the bedside | **`docker ps`, `stats`, `logs`, `events`, `inspect`** | Built-in tools — instant answers for one host, no setup |
| The ward's monitors with history | **cAdvisor + node-exporter → Prometheus** | Metrics every 15 seconds for every container and the host, kept for 7 days |
| The monitor's alarm | **Prometheus alert rules** | A rule turns "memory at 95% for a minute" into a named alert |
| The nurses' station screen | **Grafana** | One dashboard for the whole host |
| A fire drill | **Game day** | Faults injected on purpose, so the team practises before it is real |

![Observability on the production host: the Orbit Bazaar containers and the host are measured by cAdvisor and node-exporter; Prometheus scrapes both every 15 seconds and evaluates alert rules; Grafana shows the dashboard; the engineer reaches Grafana and Prometheus through Session Manager port forwarding; the built-in Docker tools give the first answers; a game-day script injects CPU, memory, dependency and log-flood faults](images/lab-08-02-observability.svg)

> **🤔 Quick check — the container is "Up". Is it fine?**
>
> Not necessarily. "Up" means the main process is running. It can be **unhealthy**, **throttled** to a
> crawl by its CPU limit, **losing processes to the OOM killer** without restarting, or writing gigabytes
> of logs. Each of these needs a different signal — that is what this lab is about.

### Naming

| Resource | Name |
|---|---|
| Lab folder (laptop) | `~/codekerdos/labs/0029` — the **ops kit**: `monitoring/`, `bin/ob-status.sh`, `bin/gameday.sh` |
| Ops kit in S3 | `s3://ob-releases-<account>-ap-south-1/bootstrap/ops-kit.tar.gz` |
| On the server | `/opt/orbit-bazaar/monitoring` (Compose project `ob-monitoring`), `/opt/orbit-bazaar/bin/*` |
| Ports (server, loopback only) | Grafana `127.0.0.1:3000`, Prometheus `127.0.0.1:9090` → laptop `13000`, `19090` |
| Game day state | `/var/lib/ob-gameday/` (root only) |

### Your Scenario

The Diwali sale at ***Orbit Bazaar*** (a fictional company) starts next week. The on-call rota is
ready, but nobody has practised. Today you build the monitoring, then run the company's first game day.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Diagnose a container problem with the built-in tools in the right order
- Read Docker events, health check history, restart and OOM information
- Run cAdvisor, node-exporter, Prometheus and Grafana as a Compose add-on, and justify the privileged exception
- Write alert rules for memory, CPU throttling, OOM, missing containers and disk filling up
- Find and fix CPU, memory, dependency and log-flood faults under time pressure
- Keep a production host clean: logs, images, releases

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- AWS CLI v2 with permissions for EC2, IAM, S3, SSM and ECR, and the Session Manager plugin (Lab 0028 Prerequisites)
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the running Lab 0028 host `ob-docker-host` with a healthy `orbit-bazaar-prod` stack. If it is not running (stopped, terminated, or you missed Lab 0028), the block builds it for you: about 15 minutes, so start it before class or at the very beginning. Run it even if you did the previous lab — it only writes inside `~/codekerdos/labs/0029`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/codekerdos/labs/0029
cat > ~/codekerdos/labs/0029/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# 0029 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/0029}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
mkdir -p "$APP/catalog-api" "$APP/catalog-api/app" "$APP/notifier-worker" "$APP/orders-api" "$APP/orders-api/src/main/java/com/orbitbazaar/orders" "$APP/orders-api/src/main/resources" "$APP/storefront" "$APP/storefront/html"
cat > "$APP/.env" <<'OB_EOF'
TAG=dev
REGISTRY=localhost:5000/ob
OB_EOF
cat > "$APP/.gitignore" <<'OB_EOF'
secrets/
.env
OB_EOF
cat > "$APP/catalog-api/.dockerignore" <<'OB_EOF'
# Never send these to the builder
data/
tests/
**/__pycache__/
**/*.pyc
.venv/
.git/
*.log
Dockerfile*
.dockerignore
OB_EOF
cat > "$APP/catalog-api/Dockerfile" <<'OB_EOF'
FROM python:3.13-slim

ARG APP_VERSION=dev

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    APP_VERSION=${APP_VERSION}

LABEL org.opencontainers.image.title="orbit-bazaar catalog-api" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${APP_VERSION}"

WORKDIR /app

# 1. Dependencies first: this layer is rebuilt only when requirements.txt changes
COPY requirements.txt .
RUN pip install -r requirements.txt

# 2. Application code last: changes often, rebuilds in seconds
COPY app/ ./app/

EXPOSE 8000

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
OB_EOF
cat > "$APP/catalog-api/app/main.py" <<'OB_EOF'
"""Orbit Bazaar catalog-api — products and prices.

Without DATABASE_URL it serves a built-in product list ("memory").
With DATABASE_URL (or DATABASE_URL_FILE) it reads products from PostgreSQL ("postgres").
"""
import os
import socket

from contextlib import asynccontextmanager

import psycopg
from fastapi import FastAPI, HTTPException, Response

APP_VERSION = os.getenv("APP_VERSION", "dev")

SEED = [
    ("OB-FILTER-COFFEE", "Filter Coffee Kit", 449, "Kaveri Roasters"),
    ("OB-ILKAL-SAREE", "Handloom Cotton Saree", 1299, "Ilkal Weavers Co-op"),
    ("OB-MILLET-BOX", "Millet Snack Box", 299, "Namma Millets"),
    ("OB-CHANNAPATNA", "Channapatna Wooden Toy Set", 649, "Channapatna Crafts"),
    ("OB-COORG-HONEY", "Coorg Wild Honey 500 g", 399, "Coorg Bee Farmers"),
]


def database_url():
    url = os.getenv("DATABASE_URL")
    path = os.getenv("DATABASE_URL_FILE")
    if not url and path:
        with open(path, encoding="utf-8") as f:
            url = f.read().strip()
    return url


def rows_to_products(rows):
    return [{"id": r[0], "sku": r[1], "name": r[2], "price": r[3], "seller": r[4]} for r in rows]


def init_db(url):
    with psycopg.connect(url, connect_timeout=5) as conn:
        conn.execute(
            "CREATE TABLE IF NOT EXISTS products ("
            " id SERIAL PRIMARY KEY, sku TEXT UNIQUE NOT NULL, name TEXT NOT NULL,"
            " price INTEGER NOT NULL, seller TEXT NOT NULL)"
        )
        if conn.execute("SELECT count(*) FROM products").fetchone()[0] == 0:
            conn.cursor().executemany(
                "INSERT INTO products (sku, name, price, seller) VALUES (%s, %s, %s, %s)", SEED
            )


@asynccontextmanager
async def lifespan(_app):
    url = database_url()
    if url:
        init_db(url)
        print("catalog-api: using PostgreSQL", flush=True)
    else:
        print("catalog-api: no DATABASE_URL, serving the built-in product list", flush=True)
    yield


app = FastAPI(title="Orbit Bazaar catalog-api", version=APP_VERSION, lifespan=lifespan)


def load_products():
    url = database_url()
    if not url:
        return "memory", rows_to_products([(i + 1, *p) for i, p in enumerate(SEED)])
    with psycopg.connect(url, connect_timeout=3) as conn:
        rows = conn.execute("SELECT id, sku, name, price, seller FROM products ORDER BY id").fetchall()
    return "postgres", rows_to_products(rows)


@app.get("/health")
def health(response: Response):
    url = database_url()
    if not url:
        return {"status": "ok", "database": "not configured"}
    try:
        with psycopg.connect(url, connect_timeout=2) as conn:
            conn.execute("SELECT 1")
        return {"status": "ok", "database": "connected"}
    except Exception as exc:  # noqa: BLE001 — report any database error as unhealthy
        response.status_code = 503
        return {"status": "error", "database": str(exc).splitlines()[0]}


@app.get("/products")
def products():
    source, items = load_products()
    return {"source": source, "count": len(items), "products": items}


@app.get("/products/{product_id}")
def product(product_id: int):
    _, items = load_products()
    for item in items:
        if item["id"] == product_id:
            return item
    raise HTTPException(status_code=404, detail="product not found")


@app.get("/version")
def version():
    return {"service": "catalog-api", "version": APP_VERSION, "host": socket.gethostname()}
OB_EOF
cat > "$APP/catalog-api/requirements.txt" <<'OB_EOF'
fastapi==0.115.6
uvicorn==0.34.0
psycopg[binary]==3.2.3
OB_EOF
cat > "$APP/compose.override.yaml" <<'OB_EOF'
# Development additions — loaded automatically by `docker compose` (never in production).
services:
  catalog-api:
    build:
      context: ./catalog-api
      args:
        APP_VERSION: ${TAG}
    read_only: false                     # compose watch writes synced files into the container
    ports:
      - "127.0.0.1:8000:8000"            # call the API directly while developing
    develop:
      watch:
        - action: sync+restart
          path: ./catalog-api/app
          target: /app/app
        - action: rebuild
          path: ./catalog-api/requirements.txt

  orders-api:
    build:
      context: ./orders-api
      args:
        APP_VERSION: ${TAG}

  notifier-worker:
    build:
      context: ./notifier-worker
      args:
        VERSION: ${TAG}

  storefront:
    build:
      context: ./storefront
      args:
        VERSION: ${TAG}

  adminer:
    image: adminer:4.8.1
    profiles: [tools]
    ports:
      - "127.0.0.1:8081:8080"
    networks: [data, tools]

networks:
  tools: {}
OB_EOF
cat > "$APP/compose.prod.yaml" <<'OB_EOF'
# Production overrides — use with: -f compose.yaml -f compose.prod.yaml  (no compose.override.yaml!)
x-logging: &logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"

services:
  postgres:
    logging: *logging
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 512m }

  redis:
    logging: *logging
    deploy:
      resources:
        limits: { cpus: "0.5", memory: 128m }

  catalog-api:
    pull_policy: missing
    logging: *logging
    deploy:
      resources:
        limits: { cpus: "0.5", memory: 256m }

  orders-api:
    pull_policy: missing
    logging: *logging
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 384m }

  notifier-worker:
    pull_policy: missing
    logging: *logging
    deploy:
      resources:
        limits: { cpus: "0.25", memory: 128m }

  storefront:
    pull_policy: missing
    logging: *logging
    ports: !override
      - "127.0.0.1:9080:80"
    deploy:
      resources:
        limits: { cpus: "0.25", memory: 64m }
OB_EOF
cat > "$APP/compose.secure.yaml" <<'OB_EOF'
# Least-privilege runtime — use with: -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml
x-hardened: &hardened
  cap_drop: [ALL]
  security_opt: ["no-new-privileges:true"]
  read_only: true

services:
  catalog-api:
    <<: *hardened
    user: "${HOST_UID:?set HOST_UID}:${HOST_GID:?set HOST_GID}"   # must be able to read the secret file
  orders-api:
    <<: *hardened
    user: "10001:10001"
  notifier-worker:
    <<: *hardened
  storefront:
    <<: *hardened
    ports: !override
      - "127.0.0.1:9080:8080"
  postgres:
    security_opt: ["no-new-privileges:true"]
  redis:
    security_opt: ["no-new-privileges:true"]
OB_EOF
cat > "$APP/compose.yaml" <<'OB_EOF'
# Orbit Bazaar — base: what every environment shares.
# Dev:  docker compose up -d --build            (also loads compose.override.yaml)
# Prod: docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d
name: orbit-bazaar

x-app-defaults: &app-defaults
  restart: unless-stopped
  read_only: true
  tmpfs: [/tmp]

services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: catalog
      POSTGRES_DB: catalog
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks: [data]
    shm_size: 128mb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U catalog -d catalog"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped

  redis:
    image: redis:8.2-alpine
    command: ["redis-server", "--save", "", "--appendonly", "no"]
    networks: [data]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped

  catalog-api:
    <<: *app-defaults
    image: ${REGISTRY:?set REGISTRY}/catalog-api:${TAG:?set TAG}
    environment:
      DATABASE_URL_FILE: /run/secrets/db_url
    secrets: [db_url]
    networks: [app, data]
    depends_on:
      postgres:
        condition: service_healthy

  orders-api:
    <<: *app-defaults
    image: ${REGISTRY:?set REGISTRY}/orders-api:${TAG:?set TAG}
    environment:
      REDIS_HOST: redis
    networks: [app, data]
    depends_on:
      redis:
        condition: service_healthy

  notifier-worker:
    <<: *app-defaults
    image: ${REGISTRY:?set REGISTRY}/notifier-worker:${TAG:?set TAG}
    environment:
      REDIS_URL: redis://redis:6379
    networks: [data]
    depends_on:
      redis:
        condition: service_healthy

  storefront:
    image: ${REGISTRY:?set REGISTRY}/storefront:${TAG:?set TAG}
    ports:
      - "127.0.0.1:8080:80"
    networks: [app]
    depends_on:
      catalog-api:
        condition: service_healthy
      orders-api:
        condition: service_healthy
    restart: unless-stopped

networks:
  app: {}
  data:
    internal: true

volumes:
  postgres-data: {}

secrets:
  db_password:
    file: ./secrets/db_password
  db_url:
    file: ./secrets/db_url
OB_EOF
cat > "$APP/notifier-worker/.dockerignore" <<'OB_EOF'
node_modules/
npm-debug.log
.git/
Dockerfile*
OB_EOF
cat > "$APP/notifier-worker/Dockerfile" <<'OB_EOF'
FROM node:26-alpine

ARG VERSION=dev
ARG GIT_SHA=unknown
ARG BUILD_DATE=unknown

ENV NODE_ENV=production \
    APP_VERSION=${VERSION}

LABEL org.opencontainers.image.title="orbit-bazaar notifier-worker" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.source="https://git.orbitbazaar.example/platform/notifier-worker"

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY worker.js healthcheck.js ./

USER node

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["node", "healthcheck.js"]

CMD ["node", "worker.js"]
OB_EOF
cat > "$APP/notifier-worker/healthcheck.js" <<'OB_EOF'
// Exit 0 if the worker wrote its heartbeat in the last 15 seconds, else 1.
const fs = require('fs');
const file = process.env.HEARTBEAT_FILE || '/tmp/heartbeat';
try {
  const age = Date.now() - Number(fs.readFileSync(file, 'utf8'));
  process.exit(age < 15000 ? 0 : 1);
} catch {
  process.exit(1);
}
OB_EOF
cat > "$APP/notifier-worker/package-lock.json" <<'OB_EOF'
{
  "name": "notifier-worker",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "notifier-worker",
      "version": "1.0.0",
      "license": "UNLICENSED",
      "dependencies": {
        "redis": "4.7.0"
      }
    },
    "node_modules/@redis/bloom": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@redis/bloom/-/bloom-1.2.0.tgz",
      "integrity": "sha512-HG2DFjYKbpNmVXsa0keLHp/3leGJz1mjh09f2RLGGLQZzSHpkmZWuwJbAvo3QcRY8p80m5+ZdXZdYOSBLlp7Cg==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/client": {
      "version": "1.6.0",
      "resolved": "https://registry.npmjs.org/@redis/client/-/client-1.6.0.tgz",
      "integrity": "sha512-aR0uffYI700OEEH4gYnitAnv3vzVGXCFvYfdpu/CJKvk4pHfLPEy/JSZyrpQ+15WhXe1yJRXLtfQ84s4mEXnPg==",
      "license": "MIT",
      "dependencies": {
        "cluster-key-slot": "1.1.2",
        "generic-pool": "3.9.0",
        "yallist": "4.0.0"
      },
      "engines": {
        "node": ">=14"
      }
    },
    "node_modules/@redis/graph": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/@redis/graph/-/graph-1.1.1.tgz",
      "integrity": "sha512-FEMTcTHZozZciLRl6GiiIB4zGm5z5F3F6a6FZCyrfxdKOhFlGkiAqlexWMBzCi4DcRoyiOsuLfW+cjlGWyExOw==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/json": {
      "version": "1.0.7",
      "resolved": "https://registry.npmjs.org/@redis/json/-/json-1.0.7.tgz",
      "integrity": "sha512-6UyXfjVaTBTJtKNG4/9Z8PSpKE6XgSyEb8iwaqDcy+uKrd/DGYHTWkUdnQDyzm727V7p21WUMhsqz5oy65kPcQ==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/search": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@redis/search/-/search-1.2.0.tgz",
      "integrity": "sha512-tYoDBbtqOVigEDMAcTGsRlMycIIjwMCgD8eR2t0NANeQmgK/lvxNAvYyb6bZDD4frHRhIHkJu2TBRvB0ERkOmw==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/time-series": {
      "version": "1.1.0",
      "resolved": "https://registry.npmjs.org/@redis/time-series/-/time-series-1.1.0.tgz",
      "integrity": "sha512-c1Q99M5ljsIuc4YdaCwfUEXsofakb9c8+Zse2qxTadu8TalLXuAESzLvFAvNVbkmSlvlzIQOLpBCmWI9wTOt+g==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/cluster-key-slot": {
      "version": "1.1.2",
      "resolved": "https://registry.npmjs.org/cluster-key-slot/-/cluster-key-slot-1.1.2.tgz",
      "integrity": "sha512-RMr0FhtfXemyinomL4hrWcYJxmX6deFdCxpJzhDttxgO1+bcCnkk+9drydLVDmAMG7NE6aN/fl4F7ucU/90gAA==",
      "license": "Apache-2.0",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/generic-pool": {
      "version": "3.9.0",
      "resolved": "https://registry.npmjs.org/generic-pool/-/generic-pool-3.9.0.tgz",
      "integrity": "sha512-hymDOu5B53XvN4QT9dBmZxPX4CWhBPPLguTZ9MMFeFa/Kg0xWVfylOVNlJji/E7yTZWFd/q9GO5TxDLq156D7g==",
      "license": "MIT",
      "engines": {
        "node": ">= 4"
      }
    },
    "node_modules/redis": {
      "version": "4.7.0",
      "resolved": "https://registry.npmjs.org/redis/-/redis-4.7.0.tgz",
      "integrity": "sha512-zvmkHEAdGMn+hMRXuMBtu4Vo5P6rHQjLoHftu+lBqq8ZTA3RCVC/WzD790bkKKiNFp7d5/9PcSD19fJyyRvOdQ==",
      "license": "MIT",
      "workspaces": [
        "./packages/*"
      ],
      "dependencies": {
        "@redis/bloom": "1.2.0",
        "@redis/client": "1.6.0",
        "@redis/graph": "1.1.1",
        "@redis/json": "1.0.7",
        "@redis/search": "1.2.0",
        "@redis/time-series": "1.1.0"
      }
    },
    "node_modules/yallist": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/yallist/-/yallist-4.0.0.tgz",
      "integrity": "sha512-3wdGidZyq5PB084XLES5TpOSRA3wjXAlIWMhum2kRcv/41Sn2emQ0dycQW4uZXLejwKvg6EsvbdlVL+FYEct7A==",
      "license": "ISC"
    }
  }
}
OB_EOF
cat > "$APP/notifier-worker/package.json" <<'OB_EOF'
{
  "name": "notifier-worker",
  "version": "1.0.0",
  "description": "Orbit Bazaar notifier-worker: reads order events from Redis and sends SMS confirmations",
  "main": "worker.js",
  "license": "UNLICENSED",
  "private": true,
  "scripts": {
    "start": "node worker.js"
  },
  "dependencies": {
    "redis": "4.7.0"
  }
}
OB_EOF
cat > "$APP/notifier-worker/worker.js" <<'OB_EOF'
// Orbit Bazaar notifier-worker — reads order events from Redis and "sends" SMS confirmations.
const fs = require('fs');
const { createClient } = require('redis');

const REDIS_URL = process.env.REDIS_URL || 'redis://localhost:6379';
const QUEUE = process.env.QUEUE || 'orders:events';
const HEARTBEAT_FILE = process.env.HEARTBEAT_FILE || '/tmp/heartbeat';

let running = true;
const client = createClient({ url: REDIS_URL });
client.on('error', (err) => console.error(`notifier-worker: redis error: ${err.message}`));

function shutdown(signal) {
  console.log(`notifier-worker: ${signal} received, finishing the current job`);
  running = false;
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));

async function main() {
  await client.connect();
  console.log(`notifier-worker: connected to ${REDIS_URL}, waiting for ${QUEUE}`);
  while (running) {
    fs.writeFileSync(HEARTBEAT_FILE, String(Date.now()));
    const item = await client.brPop(QUEUE, 2); // wait up to 2 s, then loop to check `running`
    if (!item) continue;
    const order = JSON.parse(item.element);
    console.log(`notifier-worker: SMS to ${order.phone}: order #${order.id} for ${order.qty} x ${order.sku} confirmed`);
  }
  await client.quit();
  console.log('notifier-worker: stopped cleanly');
  process.exit(0);
}

main().catch((err) => {
  console.error(`notifier-worker: fatal: ${err.message}`);
  process.exit(1);
});
OB_EOF
cat > "$APP/orders-api/.dockerignore" <<'OB_EOF'
target/
.idea/
*.iml
.git/
Dockerfile*
OB_EOF
cat > "$APP/orders-api/Dockerfile" <<'OB_EOF'
# ---------- stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src

# 1. Dependencies: rebuilt only when pom.xml changes. Downloads live in a cache mount, not in a layer.
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -q dependency:go-offline

# 2. Code: compile and package, re-using the same download cache
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -q package -DskipTests \
 && cp target/orders-api.jar application.jar \
 && java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# ---------- stage 2: runtime ----------
FROM eclipse-temurin:21-jre-alpine

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION} \
    JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
LABEL org.opencontainers.image.title="orbit-bazaar orders-api" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${APP_VERSION}"

WORKDIR /app
# 3. Layers from least to most often changing
COPY --from=build /src/extracted/dependencies/ ./
COPY --from=build /src/extracted/spring-boot-loader/ ./
COPY --from=build /src/extracted/snapshot-dependencies/ ./
COPY --from=build /src/extracted/application/ ./

EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "application.jar"]
OB_EOF
cat > "$APP/orders-api/pom.xml" <<'OB_EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.4.1</version>
    <relativePath/>
  </parent>
  <groupId>com.orbitbazaar</groupId>
  <artifactId>orders-api</artifactId>
  <version>1.0.0</version>
  <name>orders-api</name>
  <properties>
    <java.version>21</java.version>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
  </dependencies>
  <build>
    <finalName>orders-api</finalName>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
OB_EOF
cat > "$APP/orders-api/src/main/java/com/orbitbazaar/orders/OrderController.java" <<'OB_EOF'
package com.orbitbazaar.orders;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.net.InetAddress;
import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicLong;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
public class OrderController {

    record OrderRequest(String sku, int qty, String phone) {}
    record Order(long id, String sku, int qty, String phone, String createdAt, boolean eventPublished) {}

    private static final String QUEUE = "orders:events";
    private final List<Order> orders = new CopyOnWriteArrayList<>();
    private final AtomicLong ids = new AtomicLong(1000);
    private final StringRedisTemplate redis;
    private final ObjectMapper json;
    private final boolean eventsEnabled = System.getenv("REDIS_HOST") != null;

    public OrderController(StringRedisTemplate redis, ObjectMapper json) {
        this.redis = redis;
        this.json = json;
    }

    @PostMapping("/orders")
    @ResponseStatus(HttpStatus.CREATED)
    public Order create(@RequestBody OrderRequest req) {
        long id = ids.incrementAndGet();
        boolean published = false;
        if (eventsEnabled) {
            try {
                Map<String, Object> event = Map.of("id", id, "sku", req.sku(), "qty", req.qty(), "phone", req.phone());
                redis.opsForList().leftPush(QUEUE, json.writeValueAsString(event));
                published = true;
            } catch (Exception e) {
                System.err.println("orders-api: could not publish order event: " + e.getMessage());
            }
        }
        Order order = new Order(id, req.sku(), req.qty(), req.phone(), Instant.now().toString(), published);
        orders.add(order);
        System.out.println("orders-api: order #" + id + " " + req.qty() + " x " + req.sku() + " (event published: " + published + ")");
        return order;
    }

    @GetMapping("/orders")
    public List<Order> list() {
        return orders;
    }

    @GetMapping("/version")
    public Map<String, String> version() throws Exception {
        return Map.of("service", "orders-api",
                "version", System.getenv().getOrDefault("APP_VERSION", "unknown"),
                "host", InetAddress.getLocalHost().getHostName());
    }
}
OB_EOF
cat > "$APP/orders-api/src/main/java/com/orbitbazaar/orders/OrdersApplication.java" <<'OB_EOF'
package com.orbitbazaar.orders;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrdersApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrdersApplication.class, args);
    }
}
OB_EOF
cat > "$APP/orders-api/src/main/resources/application.properties" <<'OB_EOF'
spring.application.name=orders-api
server.port=8080
server.shutdown=graceful
spring.data.redis.host=${REDIS_HOST:localhost}
spring.data.redis.port=${REDIS_PORT:6379}
management.endpoints.web.exposure.include=health,info
management.endpoint.health.probes.enabled=true
management.health.redis.enabled=false
OB_EOF
cat > "$APP/prod.env" <<'OB_EOF'
TAG=1.3.0
REGISTRY=localhost:5000/ob
OB_EOF
cat > "$APP/storefront/Dockerfile" <<'OB_EOF'
FROM nginx:1.30-alpine
ARG VERSION=dev
LABEL org.opencontainers.image.title="orbit-bazaar storefront" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${VERSION}"
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY html/ /usr/share/nginx/html/
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1/healthz || exit 1
OB_EOF
cat > "$APP/storefront/html/index.html" <<'OB_EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Orbit Bazaar — Local sellers, delivered</title>
  <style>
    body { margin: 0; font-family: "Segoe UI", Arial, sans-serif; background: #fff7ed; color: #1c1917; }
    header { background: #7c2d12; color: #fff; padding: 20px 32px; }
    header h1 { margin: 0; font-size: 26px; }
    main { max-width: 960px; margin: 24px auto; padding: 0 16px; }
    #products { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 16px; }
    .card { background: #fff; border-radius: 12px; padding: 16px; box-shadow: 0 1px 4px rgba(0,0,0,.08); }
    .price { font-size: 21px; font-weight: 700; color: #15803d; }
    button { margin-top: 10px; background: #ea580c; color: #fff; border: 0; border-radius: 8px; padding: 8px 14px; cursor: pointer; }
    #status { margin: 16px 0; padding: 12px; border-radius: 8px; background: #e2e8f0; font-family: monospace; }
    footer { text-align: center; color: #78716c; padding: 24px; font-size: 13px; }
  </style>
</head>
<body>
  <header><h1>Orbit Bazaar</h1><div>Local sellers, delivered across Bengaluru · Diwali Sale is live!</div></header>
  <main>
    <div id="status">Loading products from catalog-api…</div>
    <div id="products"></div>
  </main>
  <footer>storefront → /api/catalog → catalog-api · /api/orders → orders-api → Redis → notifier-worker · a fictional company</footer>
  <script>
    const status = document.getElementById('status');
    async function load() {
      try {
        const res = await fetch('/api/catalog/products');
        const data = await res.json();
        status.textContent = `catalog-api: ${data.count} products from ${data.source}`;
        document.getElementById('products').innerHTML = data.products.map(p => `
          <div class="card"><h3>${p.name}</h3><div>${p.seller}</div>
          <div class="price">₹${p.price}</div>
          <button onclick="order('${p.sku}')">Order 1</button></div>`).join('');
      } catch (e) { status.textContent = 'catalog-api is not reachable: ' + e; }
    }
    async function order(sku) {
      try {
        const res = await fetch('/api/orders/orders', { method: 'POST', headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ sku, qty: 1, phone: '+91-98450-00001' }) });
        const o = await res.json();
        status.textContent = `orders-api: order #${o.id} placed for ${o.sku} (event published: ${o.eventPublished})`;
      } catch (e) { status.textContent = 'orders-api is not reachable: ' + e; }
    }
    load();
  </script>
</body>
</html>
OB_EOF
cat > "$APP/storefront/nginx.conf" <<'OB_EOF'
# Orbit Bazaar storefront: serves the website and routes /api/* to the backend services.
server {
    listen 80;
    server_name _;

    # Docker's embedded DNS server. Resolving at request time (through variables)
    # means nginx starts even if an API container is not up yet.
    resolver 127.0.0.11 valid=10s ipv6=off;

    root /usr/share/nginx/html;
    index index.html;

    location = /healthz {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }

    location /api/catalog/ {
        set $catalog_upstream http://catalog-api:8000;
        rewrite ^/api/catalog/(.*)$ /$1 break;
        proxy_pass $catalog_upstream;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /api/orders/ {
        set $orders_upstream http://orders-api:8080;
        rewrite ^/api/orders/(.*)$ /$1 break;
        proxy_pass $orders_upstream;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
OB_EOF
ok "source files in orbit-bazaar"
mkdir -p "$APP/secrets" && chmod 700 "$APP/secrets"
[ -s "$APP/secrets/db_password" ] || openssl rand -hex 16 > "$APP/secrets/db_password"
printf 'postgresql://catalog:%s@postgres:5432/catalog\n' "$(cat "$APP/secrets/db_password")" > "$APP/secrets/db_url"
chmod 600 "$APP/secrets/"*
ok "secrets in orbit-bazaar/secrets (mode 600)"
if ! command -v cosign >/dev/null; then
  V=$(curl -s https://api.github.com/repos/sigstore/cosign/releases/latest | python3 -c 'import sys, json; print(json.load(sys.stdin)["tag_name"].lstrip("v"))' 2>/dev/null) || {
    echo "  ! could not look up the Cosign version (GitHub API limit?). Install Cosign as in Lab 0027 Step 7, then run this block again"; exit 1; }
  curl -sSfL -o /tmp/cosign "https://github.com/sigstore/cosign/releases/download/v${V}/cosign-linux-amd64"
  sudo install -m 0755 /tmp/cosign /usr/local/bin/cosign
fi
ok "$(cosign version 2>&1 | grep -i gitversion | tr -s ' ')"
if [ ! -s "$WORK/cosign.key" ]; then
  [ -s "$WORK/cosign.password" ] || { openssl rand -hex 16 > "$WORK/cosign.password"; chmod 600 "$WORK/cosign.password"; }
  ( cd "$WORK" && COSIGN_PASSWORD=$(cat cosign.password) cosign generate-key-pair >/dev/null 2>&1 && chmod 600 cosign.key )
fi
ok "signing keys: cosign.key, cosign.pub, cosign.password (in $WORK)"
AWS_REGION="${AWS_REGION:-ap-south-1}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr describe-repositories --region "$AWS_REGION" --repository-names "ob/$s" >/dev/null 2>&1 || \
    aws ecr create-repository --region "$AWS_REGION" --repository-name "ob/$s" --image-scanning-configuration scanOnPush=true \
      --image-tag-mutability IMMUTABLE --encryption-configuration encryptionType=AES256 \
      --tags Key=Application,Value=orbit-bazaar Key=Owner,Value=platform >/dev/null
done
ok "ECR repositories ob/* (scan on push, immutable tags)"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR" >/dev/null && ok "logged in to $ECR"
MISSING=""
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.3.0 >/dev/null 2>&1 || MISSING="$MISSING $s"
done
if [ -n "$MISSING" ]; then
  echo "  … building and pushing 1.3.0 for:$MISSING (a few minutes)"
  ( cd "$APP" && REGISTRY="$ECR/ob" TAG=1.3.0 docker compose build -q $MISSING && REGISTRY="$ECR/ob" TAG=1.3.0 docker compose push -q $MISSING )
fi
ok "ECR images ob/*:1.3.0"
BUCKET="ob-releases-$ACCOUNT-$AWS_REGION"
remote() {  # remote "<shell>" — run as root on the host, wait (up to 15 min), print stdout
  local id st
  id=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text)
  for _ in $(seq 90); do
    st=$(aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query Status --output text 2>/dev/null || echo Pending)
    case "$st" in Success) break ;; Failed|Cancelled|TimedOut) aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardErrorContent --output text; return 1 ;; esac
    sleep 10
  done
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text
}
IID=$(aws ec2 describe-instances --region "$AWS_REGION" --filters Name=tag:Name,Values=ob-docker-host Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
if [ "$IID" != None ]; then
  aws ec2 start-instances --region "$AWS_REGION" --instance-ids "$IID" >/dev/null 2>&1 || true
  aws ec2 wait instance-running --region "$AWS_REGION" --instance-ids "$IID"
  for _ in $(seq 30); do [ "$(aws ssm describe-instance-information --region "$AWS_REGION" --filters Key=InstanceIds,Values="$IID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ] && break; sleep 10; done
  H=$(remote "docker ps --filter label=com.docker.compose.project=orbit-bazaar-prod --format '{{.Status}}' | grep -c '(healthy)' || true" | tr -dc 0-9)
  if [ "${H:-0}" -ge 6 ]; then echo "$IID" > "$WORK/instance-id.txt"; ok "ob-docker-host $IID is running with a healthy stack"; echo "READY — the starting point for Lab 0029 is in $WORK"; exit 0; fi
fi
echo "  … preparing the Lab 0028 host for you (about 15 minutes; safe to re-run if interrupted)"
# 1 Release bucket and the production secret
aws s3api head-bucket --bucket "$BUCKET" 2>/dev/null || { aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION" --create-bucket-configuration LocationConstraint="$AWS_REGION" >/dev/null
  aws s3api put-public-access-block --bucket "$BUCKET" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true; }
aws ssm get-parameter --region "$AWS_REGION" --name /orbit-bazaar/prod/db_password >/dev/null 2>&1 || \
  aws ssm put-parameter --region "$AWS_REGION" --name /orbit-bazaar/prod/db_password --type SecureString --value "$(openssl rand -hex 16)" >/dev/null
ok "bucket $BUCKET and parameter /orbit-bazaar/prod/db_password"
# 2 Role, instance profile, security group
if ! aws iam get-role --role-name ob-docker-host-role >/dev/null 2>&1; then
  aws iam create-role --role-name ob-docker-host-role --tags Key=Application,Value=orbit-bazaar --assume-role-policy-document \
    '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' >/dev/null
fi
aws iam attach-role-policy --role-name ob-docker-host-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam attach-role-policy --role-name ob-docker-host-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
aws iam put-role-policy --role-name ob-docker-host-role --policy-name ob-release-read --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[
 {\"Effect\":\"Allow\",\"Action\":\"s3:GetObject\",\"Resource\":[\"arn:aws:s3:::$BUCKET/releases/*\",\"arn:aws:s3:::$BUCKET/bootstrap/*\"]},
 {\"Effect\":\"Allow\",\"Action\":[\"ssm:GetParameter\",\"ssm:GetParameters\"],\"Resource\":\"arn:aws:ssm:$AWS_REGION:$ACCOUNT:parameter/orbit-bazaar/prod/*\"}]}"
aws iam get-instance-profile --instance-profile-name ob-docker-host-profile >/dev/null 2>&1 || { aws iam create-instance-profile --instance-profile-name ob-docker-host-profile >/dev/null; sleep 5; }
aws iam add-role-to-instance-profile --instance-profile-name ob-docker-host-profile --role-name ob-docker-host-role 2>/dev/null || true
VPC=$(aws ec2 describe-vpcs --region "$AWS_REGION" --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNET=$(aws ec2 describe-subnets --region "$AWS_REGION" --filters Name=vpc-id,Values="$VPC" Name=default-for-az,Values=true --query 'Subnets[0].SubnetId' --output text)
SG=$(aws ec2 describe-security-groups --region "$AWS_REGION" --filters Name=group-name,Values=ob-docker-host-sg Name=vpc-id,Values="$VPC" --query 'SecurityGroups[0].GroupId' --output text)
[ "$SG" != None ] || SG=$(aws ec2 create-security-group --region "$AWS_REGION" --group-name ob-docker-host-sg --vpc-id "$VPC" \
  --description "Orbit Bazaar Docker host - no inbound, admin via SSM" --query GroupId --output text)
ok "role, instance profile and security group $SG (no inbound rules)"
# 3 Images in ECR, all four 1.3.0 digests signed
export COSIGN_PASSWORD=$(cat "$WORK/cosign.password")
for s in catalog-api orders-api notifier-worker storefront; do
  D=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text)
  cosign verify --key "$WORK/cosign.pub" "$ECR/ob/$s@$D" >/dev/null 2>&1 || cosign sign --yes --key "$WORK/cosign.key" "$ECR/ob/$s@$D" >/dev/null 2>&1
done
ok "all four 1.3.0 digests signed with this lab's key"
# 4 Bootstrap kit and release 1.3.0 in S3
mkdir -p "$WORK/catchup"
cat > "$WORK/catchup/deploy.sh" <<'DEPLOY_EOF'
#!/usr/bin/env bash
# Orbit Bazaar — deploy a release on this host:   deploy.sh <version>
#   1 fetch the bundle from S3 (once)   2 every image pinned by digest AND signed   3 pull   4 up --wait   5 current → release
set -euo pipefail
V="${1:?usage: deploy.sh <version>}"
BASE=/opt/orbit-bazaar; REL="$BASE/releases/$V"; REGION="${AWS_REGION:-ap-south-1}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text); BUCKET="ob-releases-$ACCOUNT-$REGION"

if [ ! -f "$REL/compose.digests.yaml" ]; then
  mkdir -p "$REL"
  aws s3 cp --region "$REGION" --only-show-errors "s3://$BUCKET/releases/$V.tar.gz" - | tar -xz -C "$REL"
fi
cd "$REL"

FAIL=0
N_IMG=$(grep -cE '^[[:space:]]+image:' compose.digests.yaml || true)
N_PIN=$(grep -cE '^[[:space:]]+image: [^ ]+@sha256:[0-9a-f]{64}$' compose.digests.yaml || true)
if [ "$N_IMG" -eq 0 ] || [ "$N_IMG" -ne "$N_PIN" ]; then echo "REJECTED  $((N_IMG - N_PIN)) image(s) not pinned by digest"; FAIL=1; fi
for REF in $(grep -oE '[^ ]+@sha256:[0-9a-f]{64}' compose.digests.yaml); do
  if cosign verify --key "$BASE/cosign.pub" "$REF" >/dev/null 2>&1; then echo "VERIFIED  $REF"
  else echo "REJECTED  $REF"; FAIL=1; fi
done
if [ "$FAIL" -ne 0 ]; then echo "DEPLOY ABORTED — release $V was not started"; exit 1; fi

ln -sfn "$BASE/secrets" "$REL/secrets"
C="docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml -f compose.digests.yaml"
$C pull --quiet
$C up -d --remove-orphans --wait --wait-timeout 240
ln -sfn "$REL" "$BASE/current"
echo "$(date -Is) deployed $V by ${SUDO_USER:-$(id -un)}" >> "$BASE/deploy.log"
$C ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}'
DEPLOY_EOF
cat > "$WORK/catchup/make-release.sh" <<'RELEASE_EOF'
#!/usr/bin/env bash
# Build a release bundle and upload it:   make-release.sh <release> [service=tag ...]
#   default: every service uses tag <release>;   e.g. make-release.sh 1.3.1 catalog-api=1.3.1 orders-api=1.3.0 …
set -euo pipefail
: "${WORK:?}" "${APP:?}" "${ECR:?}" "${BUCKET:?}" "${AWS_REGION:?}"
REL="${1:?usage: make-release.sh <release> [service=tag ...]}"; shift
SERVICES="catalog-api orders-api notifier-worker storefront"
declare -A TAGS; for s in $SERVICES; do TAGS[$s]="$REL"; done
for kv in "$@"; do TAGS[${kv%%=*}]="${kv#*=}"; done

D="$WORK/release-$REL"; rm -rf "$D"; mkdir -p "$D"
cp "$APP/compose.yaml" "$APP/compose.prod.yaml" "$APP/compose.secure.yaml" "$D/"
printf 'TAG=%s\nREGISTRY=%s/ob\nHOST_UID=1000\nHOST_GID=1000\n' "$REL" "$ECR" > "$D/prod.env"
echo "# Release $REL — generated $(date -Is). Every image pinned by digest." > "$D/compose.digests.yaml"
echo "services:" >> "$D/compose.digests.yaml"
for s in $SERVICES; do
  t="${TAGS[$s]}"
  d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag="$t" \
        --query 'imageDetails[0].imageDigest' --output text)
  printf '  %s:\n    image: %s/ob/%s:%s@%s\n' "$s" "$ECR" "$s" "$t" "$d" >> "$D/compose.digests.yaml"
done
tar -czf "$WORK/$REL.tar.gz" -C "$D" .
aws s3 cp --only-show-errors "$WORK/$REL.tar.gz" "s3://$BUCKET/releases/$REL.tar.gz"
echo "Release $REL uploaded to s3://$BUCKET/releases/$REL.tar.gz"; grep 'image:' "$D/compose.digests.yaml"
RELEASE_EOF
chmod +x "$WORK/catchup/"*.sh
cp "$WORK/cosign.pub" "$WORK/catchup/cosign.pub"
tar -czf "$WORK/catchup/bootstrap.tar.gz" -C "$WORK/catchup" deploy.sh cosign.pub
aws s3 cp --only-show-errors "$WORK/catchup/bootstrap.tar.gz" "s3://$BUCKET/bootstrap/bootstrap.tar.gz"
( export WORK="$WORK/catchup" APP ECR BUCKET AWS_REGION; "$WORK/make-release.sh" 1.3.0 >/dev/null )
ok "bootstrap kit and release 1.3.0 uploaded"
# 5 The instance (user data installs Docker Engine, ECR helper, Cosign, AWS CLI)
cat > "$WORK/catchup/user-data.sh" <<'USERDATA_EOF'
#!/bin/bash
# Orbit Bazaar Docker host — first-boot setup (runs once, as root). Log: /var/log/cloud-init-output.log
set -euxo pipefail
export DEBIAN_FRONTEND=noninteractive

# 1. Docker's daemon configuration — written BEFORE Docker is installed so the first start uses it
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'JSON'
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true,
  "no-new-privileges": true
}
JSON

# 2. Docker Engine from Docker's own repository
apt-get update
apt-get install -y ca-certificates curl amazon-ecr-credential-helper
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
usermod -aG docker ubuntu

# 3. Tools: AWS CLI, Cosign (same version as the laptop that signs)
snap install aws-cli --classic
curl -fsSL -o /usr/local/bin/cosign "https://github.com/sigstore/cosign/releases/download/__COSIGN_VERSION__/cosign-linux-amd64"
chmod 755 /usr/local/bin/cosign

# 4. ECR without passwords: Docker asks the credential helper, which uses the instance role
install -d -o ubuntu -g ubuntu -m 700 /home/ubuntu/.docker
echo '{ "credHelpers": { "__ECR__": "ecr-login" } }' > /home/ubuntu/.docker/config.json
chown ubuntu:ubuntu /home/ubuntu/.docker/config.json

# 5. Application layout
install -d -o ubuntu -g ubuntu -m 750 /opt/orbit-bazaar /opt/orbit-bazaar/bin /opt/orbit-bazaar/releases
install -d -o ubuntu -g ubuntu -m 700 /opt/orbit-bazaar/secrets
echo "bootstrap complete $(date -Is)" > /var/log/ob-bootstrap.done
USERDATA_EOF
sed -i "s|__COSIGN_VERSION__|$(cosign version 2>/dev/null | awk '/GitVersion/{print $2}')|; s|__ECR__|$ECR|" "$WORK/catchup/user-data.sh"
if [ "$IID" = None ]; then
  AMI=$(aws ssm get-parameter --region "$AWS_REGION" --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query Parameter.Value --output text)
  for _ in 1 2 3 4 5 6; do
    IID=$(aws ec2 run-instances --region "$AWS_REGION" --image-id "$AMI" --instance-type t3.medium --subnet-id "$SUBNET" --security-group-ids "$SG" \
      --iam-instance-profile Name=ob-docker-host-profile --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1,HttpEndpoint=enabled \
      --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
      --user-data "file://$WORK/catchup/user-data.sh" \
      --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-docker-host},{Key=Application,Value=orbit-bazaar},{Key=Environment,Value=prod-training}]' \
      --query 'Instances[0].InstanceId' --output text 2>/dev/null) && break
    sleep 10   # a new instance profile needs a few seconds
  done
  aws ec2 wait instance-status-ok --region "$AWS_REGION" --instance-ids "$IID"
  ok "instance $IID launched"
fi
for _ in $(seq 40); do [ "$(aws ssm describe-instance-information --region "$AWS_REGION" --filters Key=InstanceIds,Values="$IID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ] && break; sleep 10; done
# 6 Install the kit and deploy 1.3.0 on the host (Run Command, as ubuntu)
remote "cloud-init status --wait >/dev/null
cat > /tmp/ob-catchup.sh <<'X'
set -e
export AWS_REGION=$AWS_REGION
B=ob-releases-\$(aws sts get-caller-identity --query Account --output text)-\$AWS_REGION
rm -f /opt/orbit-bazaar/cosign.pub
aws s3 cp --only-show-errors s3://\$B/bootstrap/bootstrap.tar.gz - | tar -xz -C /opt/orbit-bazaar
mv -f /opt/orbit-bazaar/deploy.sh /opt/orbit-bazaar/bin/deploy.sh && chmod 755 /opt/orbit-bazaar/bin/deploy.sh && chmod 444 /opt/orbit-bazaar/cosign.pub
P=\$(aws ssm get-parameter --name /orbit-bazaar/prod/db_password --with-decryption --query Parameter.Value --output text)
( umask 077; printf '%s\n' \"\$P\" > /opt/orbit-bazaar/secrets/db_password; printf 'postgresql://catalog:%s@postgres:5432/catalog\n' \"\$P\" > /opt/orbit-bazaar/secrets/db_url )
/opt/orbit-bazaar/bin/deploy.sh 1.3.0
X
sudo -iu ubuntu bash /tmp/ob-catchup.sh" | tail -8
echo "$IID" > "$WORK/instance-id.txt"
ok "ob-docker-host $IID is running Orbit Bazaar 1.3.0"
echo "READY — the starting point for Lab 0029 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/0029/start-lab.sh && ~/codekerdos/labs/0029/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 0029 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
ob-docker-host
├── orbit-bazaar-prod   postgres · redis · catalog-api · orders-api · notifier-worker · storefront
└── ob-monitoring       (network ob-monitoring_default, nothing published except loopback)
      cadvisor        ── reads cgroups + Docker API (privileged: documented exception) ──┐
      node-exporter   ── reads host /proc, /sys, filesystems (read-only)                 ├─► prometheus :9090 ─► grafana :3000
                                                                    alerts.yml (6 rules) ┘      127.0.0.1         127.0.0.1
/opt/orbit-bazaar/bin   ob-status.sh (first look) · gameday.sh (fault injection) · deploy.sh
Laptop  ── aws ssm start-session (shell) · port forwarding 13000→3000, 19090→9090
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables (laptop)

```bash
export WORK=~/codekerdos/labs/0029
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export BUCKET="ob-releases-$ACCOUNT-$AWS_REGION"
export IID=$(cat "$WORK/instance-id.txt")
mkdir -p "$WORK"/{bin,monitoring/grafana/provisioning/datasources,monitoring/grafana/provisioning/dashboards,monitoring/grafana/dashboards} && cd "$WORK"
echo "$IID $BUCKET"
```

---

## Part A — The First Five Minutes  ·  ~20 min

> 🎫 **Ticket DKR-805 · from the on-call lead:** "When the pager goes off, I want one command that shows
> the state of the host on one screen. Then I want everyone to know the next five commands by heart."

### ⭐ Step 1 — The Built-in Toolbox

Open a session (`aws ssm start-session --region "$AWS_REGION" --target "$IID"`), then on the **server**:

```bash
sudo -iu ubuntu
P="docker compose -p orbit-bazaar-prod"
# 1 What is running, and is it healthy?
$P ps --format 'table {{.Service}}\t{{.Status}}'
# 2 Who is using what — right now?
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.PIDs}}'
# 3 What happened recently? (lifecycle events: start, die, oom, health)
docker events --since 30m --until "$(date +%s)" --filter type=container --filter event=die --filter event=start --filter event=oom | tail -10
# 4 What did it say?
$P logs --since 10m --timestamps catalog-api | tail -5
# 5 Why is it (un)healthy? — the last health check results
C=$($P ps -q catalog-api)
docker inspect --format '{{.State.Health.Status}} · restarts={{.RestartCount}} · oomkilled={{.State.OOMKilled}}' "$C"
docker inspect --format '{{range .State.Health.Log}}{{.ExitCode}} {{.Output}}{{end}}' "$C" | tail -3
# 6 Where are the logs, and are they rotated?
docker inspect --format '{{.LogPath}} {{json .HostConfig.LogConfig}}' "$C"
docker system df
```

**🔍 What the commands do — the order matters**

| # | Command | Answers |
|---|---|---|
| 1 | `compose ps` | Which service is down, restarting or unhealthy |
| 2 | `docker stats` | CPU % (100% = one core), memory **against the limit**, number of processes |
| 3 | `docker events` | The **history**: a container that died and restarted looks "Up" now; events show the `die` with its exit code, and `oom` |
| 4 | `logs --since --timestamps` | The application's own explanation, around the time of the event |
| 5 | `inspect … Health` | The last five health check results with their output; `RestartCount`, `OOMKilled` |
| 6 | `LogPath`, `LogConfig`, `system df` | Log files are under `/var/lib/docker/containers/`; `max-size` came from `daemon.json` |

✅ **Checkpoint:** six services healthy; `LogConfig` shows `"max-size":"10m"` and `"max-file":"3"`. Type `exit` twice.

### ⭐ Step 2 — `ob-status.sh`: One Screen, One Command

On the **laptop**:

<details>
<summary>👉 <b>Click to view</b> — create <code>bin/ob-status.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/bin/ob-status.sh" <<'STATUS_SH'
#!/usr/bin/env bash
# Orbit Bazaar host — first look for on-call.   sudo ob-status.sh
set -u
P=orbit-bazaar-prod
REL=$(basename "$(readlink /opt/orbit-bazaar/current 2>/dev/null)" 2>/dev/null)
echo "══ $(hostname) · $(date '+%Y-%m-%d %H:%M:%S') · release ${REL:-none} · up $(uptime -p | cut -c4-)"
echo "── Services"
docker ps -a --filter label=com.docker.compose.project=$P --format '{{.Label "com.docker.compose.service"}}\t{{.Status}}' | sort | column -t -s $'\t'
echo "── Resources (limit = what the container may use)"
IDS=$(docker ps -q --filter label=com.docker.compose.project=$P)
[ -n "$IDS" ] && docker stats --no-stream --format '{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}' $IDS | sed "s/$P-//" | column -t -s $'\t'
echo "── Restarts / OOM kills"
for id in $(docker ps -aq --filter label=com.docker.compose.project=$P); do
  docker inspect --format '{{.Name}} restarts={{.RestartCount}} oomkilled={{.State.OOMKilled}} exit={{.State.ExitCode}}' "$id"
done | grep -v 'restarts=0 oomkilled=false exit=0' || echo "none"
echo "── Containers that are not part of a known project"
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}' | grep -vE "^($P|ob-monitoring)-" || echo "none"
echo "── Disk"
df -h / | awk 'NR==2 {print "root fs: " $3 " used of " $2 " (" $5 "), " $4 " free"}'
du -b /var/lib/docker/containers/*/*-json.log* 2>/dev/null | sort -rn | head -3 | while read -r b f; do
  printf '  log %6s MB  %s\n' "$((b / 1048576))" "$(docker inspect --format '{{.Name}}' "$(basename "$(dirname "$f")")" 2>/dev/null)"; done
echo "── Events, last 15 minutes (die, oom, unhealthy)"
docker events --since 15m --until "$(date +%s)" --filter type=container --filter event=die --filter event=oom --filter event=health_status \
  --format '{{.Action}}  {{.Actor.Attributes.name}}  {{.Actor.Attributes.exitCode}}' 2>/dev/null | grep -v 'health_status: healthy' | sort | uniq -c | sort -rn | head -8
echo "══ end"
STATUS_SH
chmod +x "$WORK/bin/ob-status.sh"
```

</details>

**🔍 What the script does:** the same questions as Step 1, condensed — services, resources against limits,
anything that restarted or was OOM-killed, **unknown containers** (something nobody deployed), disk and
the three largest log files, and a count of recent `die`/`oom`/`unhealthy` events. It reads
`/var/lib/docker`, so it runs with `sudo`. It is shipped to the server with the rest of the ops kit in Step 6.

---

## Part B — Metrics, Dashboards and Alerts  ·  ~30 min

> 🎫 **Ticket DKR-806 · from the on-call lead:** "Built-in tools show *now*. I need *history* and I need
> to be *told*. Keep it on the host, reachable only through Session Manager."

### ⭐ Step 3 — The Monitoring Stack

<details>
<summary>👉 <b>Click to view</b> — create <code>monitoring/compose.monitoring.yaml</code> and <code>.env</code></summary>

```bash
CADVISOR_VERSION=$(curl -s https://api.github.com/repos/google/cadvisor/releases/latest | grep -oP '"tag_name":\s*"v\K[^"]+')
printf 'CADVISOR_VERSION=%s\n' "$CADVISOR_VERSION" | tee "$WORK/monitoring/.env"

cat > "$WORK/monitoring/compose.monitoring.yaml" <<'EOF'
# Orbit Bazaar — monitoring add-on.   cd /opt/orbit-bazaar/monitoring && docker compose up -d
name: ob-monitoring

x-defaults: &defaults
  restart: unless-stopped
  logging: { driver: json-file, options: { max-size: "10m", max-file: "3" } }

services:
  prometheus:
    <<: *defaults
    image: prom/prometheus:v3.5.0
    command: ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus",
              "--storage.tsdb.retention.time=7d", "--web.enable-lifecycle"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus-data:/prometheus
    ports: ["127.0.0.1:9090:9090"]
    cap_drop: [ALL]
    read_only: true
    deploy: { resources: { limits: { cpus: "0.5", memory: 512m } } }

  node-exporter:
    <<: *defaults
    image: prom/node-exporter:v1.9.1
    command: ["--path.rootfs=/host"]
    volumes: ["/:/host:ro,rslave"]
    cap_drop: [ALL]
    read_only: true
    deploy: { resources: { limits: { cpus: "0.2", memory: 64m } } }

  cadvisor:
    <<: *defaults
    image: ghcr.io/google/cadvisor:${CADVISOR_VERSION:?set CADVISOR_VERSION in .env}
    # EXCEPTION (documented): cAdvisor reads every container's cgroups, the Docker API and kernel OOM
    # messages. It runs privileged, publishes no port, and only Prometheus on this network can reach it.
    privileged: true
    devices: ["/dev/kmsg"]
    command: ["--docker_only=true", "--housekeeping_interval=15s", "--store_container_labels=false",
              "--disable_metrics=percpu,sched,tcp,udp,referenced_memory,cpu_topology,resctrl"]
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /var/lib/containerd/:/var/lib/containerd:ro
      - /dev/disk/:/dev/disk:ro
    deploy: { resources: { limits: { cpus: "0.5", memory: 256m } } }

  grafana:
    <<: *defaults
    image: grafana/grafana:12.0.2
    user: "472:1000"            # grafana's uid; group 1000 (ubuntu) so it can read the 640 password file
    environment:
      GF_SECURITY_ADMIN_PASSWORD__FILE: /run/secrets/grafana_admin
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_ANALYTICS_REPORTING_ENABLED: "false"
      GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
    secrets: [grafana_admin]
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/etc/grafana/dashboards:ro
    ports: ["127.0.0.1:3000:3000"]
    cap_drop: [ALL]
    depends_on: [prometheus]
    deploy: { resources: { limits: { cpus: "0.5", memory: 256m } } }

volumes:
  prometheus-data: {}
  grafana-data: {}

secrets:
  grafana_admin:
    file: ./grafana-admin.password
EOF
```

</details>

**🔍 What the file does**

| Service | Measures | Note |
|---|---|---|
| **cAdvisor** | Per container: CPU, throttling, memory, OOM events, network | Needs host access → `privileged` — the **one** documented exception; no published port |
| **node-exporter** | The host: CPU, memory, **filesystem free space** | Reads the host root **read-only** under `/host` |
| **Prometheus** | Scrapes both every 15 s, stores 7 days, evaluates alerts | Loopback port only |
| **Grafana** | Dashboards | Admin password from a file (not an environment variable), sign-up off |

> 🏢 **Production note:** a privileged monitoring agent is normal — and it is exactly what an attacker
> would want. Keep the list of such exceptions short and written down, pin them by version (or digest),
> and give them no network exposure. The Lab 0026 audit will flag cAdvisor as `HIGH` — correctly.

### ⭐ Step 4 — Prometheus Scrapes and Alert Rules

<details>
<summary>👉 <b>Click to view</b> — create <code>monitoring/prometheus.yml</code> and <code>monitoring/alerts.yml</code></summary>

```bash
cat > "$WORK/monitoring/prometheus.yml" <<'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s
rule_files: ["/etc/prometheus/alerts.yml"]
scrape_configs:
  - job_name: prometheus
    static_configs: [{ targets: ["localhost:9090"] }]
  - job_name: node
    static_configs: [{ targets: ["node-exporter:9100"] }]
  - job_name: cadvisor
    static_configs: [{ targets: ["cadvisor:8080"] }]
EOF

cat > "$WORK/monitoring/alerts.yml" <<'EOF'
groups:
  - name: orbit-bazaar-host
    rules:
      - alert: ScrapeTargetDown
        expr: up == 0
        for: 1m
        labels: { severity: critical }
        annotations: { summary: "Prometheus cannot scrape {{ $labels.job }}" }

      - alert: AppContainerMissing
        expr: count(container_last_seen{name=~"orbit-bazaar-prod-.+"}) < 6 or absent(container_last_seen{name=~"orbit-bazaar-prod-.+"})
        for: 1m
        labels: { severity: critical }
        annotations: { summary: "Fewer than 6 orbit-bazaar-prod containers are running" }

      - alert: ContainerMemoryNearLimit
        expr: container_memory_working_set_bytes{name=~"orbit-bazaar-prod-.+"} / (container_spec_memory_limit_bytes{name=~"orbit-bazaar-prod-.+"} > 0) > 0.85
        for: 30s
        labels: { severity: warning }
        annotations: { summary: "{{ $labels.name }} uses {{ $value | humanizePercentage }} of its memory limit" }

      - alert: ContainerOOMKill
        expr: increase(container_oom_events_total{name=~"orbit-bazaar-prod-.+"}[5m]) > 0
        labels: { severity: critical }
        annotations: { summary: "The kernel OOM-killed a process in {{ $labels.name }}" }

      - alert: ContainerCPUThrottled
        expr: rate(container_cpu_cfs_throttled_periods_total{name=~"orbit-bazaar-prod-.+"}[2m]) / rate(container_cpu_cfs_periods_total{name=~"orbit-bazaar-prod-.+"}[2m]) > 0.5
        for: 1m
        labels: { severity: warning }
        annotations: { summary: "{{ $labels.name }} is CPU-throttled in {{ $value | humanizePercentage }} of periods" }

      - alert: DiskWillFillWithin1h
        expr: predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[10m], 3600) < 0
        for: 2m
        labels: { severity: critical }
        annotations: { summary: "Root filesystem will be full within an hour at the current rate" }
EOF
```

</details>

**🔍 What the rules mean**

| Alert | Catches | Why this expression |
|---|---|---|
| `ScrapeTargetDown` | The monitoring itself is broken | `up` is 0 when a scrape fails — watch the watchers |
| `AppContainerMissing` | A service stopped and did not come back | Counts containers cAdvisor sees; a stopped container disappears |
| `ContainerMemoryNearLimit` | Heading for the OOM killer | Working set ÷ limit; `> 0` skips containers without a limit |
| `ContainerOOMKill` | A process was killed for memory — even if the container stays "Up" | The kernel's OOM event counter |
| `ContainerCPUThrottled` | Slow, not broken: the CPU limit is the bottleneck | Share of scheduling periods in which the container was throttled |
| `DiskWillFillWithin1h` | Logs or data growing fast | `predict_linear` extrapolates the last 10 minutes |

### ⭐ Step 5 — Grafana: Data Source and Dashboard

<details>
<summary>👉 <b>Click to view</b> — create the Grafana provisioning files and the dashboard</summary>

```bash
cat > "$WORK/monitoring/grafana/provisioning/datasources/prometheus.yaml" <<'EOF'
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prom
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
EOF
cat > "$WORK/monitoring/grafana/provisioning/dashboards/orbit-bazaar.yaml" <<'EOF'
apiVersion: 1
providers:
  - name: orbit-bazaar
    folder: Orbit Bazaar
    type: file
    options: { path: /etc/grafana/dashboards }
EOF
python3 - "$WORK/monitoring/grafana/dashboards/orbit-bazaar-host.json" <<'EOF'
import json, sys
SEL = 'name=~"orbit-bazaar-prod-.+"'
ds = {"type": "prometheus", "uid": "prom"}
def panel(i, title, expr, unit, x, y, kind="timeseries", legend="{{name}}"):
    return {"id": i, "type": kind, "title": title, "datasource": ds, "gridPos": {"x": x, "y": y, "w": 12, "h": 8},
            "targets": [{"refId": "A", "datasource": ds, "expr": expr, "legendFormat": legend}],
            "fieldConfig": {"defaults": {"unit": unit}, "overrides": []}}
panels = [
  panel(1, "CPU (cores) per container", f'sum by (name) (rate(container_cpu_usage_seconds_total{{{SEL}}}[1m]))', "none", 0, 0),
  panel(2, "Memory — share of limit", f'container_memory_working_set_bytes{{{SEL}}} / (container_spec_memory_limit_bytes{{{SEL}}} > 0)', "percentunit", 12, 0),
  panel(3, "CPU throttling — share of periods", f'rate(container_cpu_cfs_throttled_periods_total{{{SEL}}}[1m]) / rate(container_cpu_cfs_periods_total{{{SEL}}}[1m])', "percentunit", 0, 8),
  panel(4, "OOM kills (last 5 min)", f'increase(container_oom_events_total{{{SEL}}}[5m])', "none", 12, 8),
  panel(5, "Root filesystem — free", 'node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}', "percentunit", 0, 16, legend="free"),
  panel(6, "orbit-bazaar-prod containers running", f'count(container_last_seen{{{SEL}}})', "none", 12, 16, kind="stat", legend="containers"),
]
json.dump({"uid": "ob-host", "title": "Orbit Bazaar — production host", "tags": ["orbit-bazaar"], "schemaVersion": 39,
           "time": {"from": "now-30m", "to": "now"}, "refresh": "10s", "panels": panels}, open(sys.argv[1], "w"), indent=1)
print("dashboard written:", len(panels), "panels")
EOF
find "$WORK/monitoring" -type f | sort
```

</details>

**🔍 What the files do:** Grafana **provisioning** creates the data source and loads the dashboard from
files at start-up — nothing is clicked together by hand, so a rebuilt host gets the same dashboard. The
Python snippet writes the dashboard JSON with six panels that match the six alerts.

### ⭐ Step 6 — Ship the Ops Kit and Start Monitoring

<details>
<summary>👉 <b>Click to view</b> — create <code>bin/gameday.sh</code> (used in Part C — shipped now)</summary>

```bash
cat > "$WORK/bin/gameday.sh" <<'GAMEDAY_SH'
#!/usr/bin/env bash
# Orbit Bazaar game day — inject production faults on purpose.   Run with sudo on the host.
#   gameday.sh list | cpu | leak | redis | logs | mystery [n] | stop
set -u
P=orbit-bazaar-prod; D=/var/lib/ob-gameday; LOG=$D/gameday.log
[ "$(id -u)" = 0 ] || { echo "run with sudo"; exit 1; }
mkdir -p "$D" && chmod 700 "$D"
cid() { docker ps -q --filter label=com.docker.compose.project=$P --filter label=com.docker.compose.service="$1"; }
log() { echo "$(date -Is) $*" >> "$LOG"; }
inject() {
  case "$1" in
    cpu)   for _ in 1 2; do docker exec -d "$(cid catalog-api)" python -c "while True: pass"; done ;;
    leak)  nohup bash -c "for i in \$(seq 20); do docker exec \$(docker ps -q --filter label=com.docker.compose.service=notifier-worker) \
             node -e 'const a=[]; setInterval(() => a.push(Buffer.alloc(2e6, 1)), 500)'; sleep 10; done # ob-gameday-loop" >/dev/null 2>&1 & ;;
    redis) docker stop "$(cid redis)" >/dev/null ;;
    logs)  docker run -d --name ob-chatty --label app=orbit-bazaar --log-opt max-size=4g --log-opt max-file=1 \
             redis:8.2-alpine sh -c 'while :; do yes "WARN order-sync: seller feed timeout, retrying immediately" | head -n 200000; done' >/dev/null ;;
    *)     echo "unknown fault: $1"; return 1 ;;
  esac
}
case "${1:-list}" in
  list)  echo "faults: cpu (catalog-api burns CPU) · leak (notifier-worker leaks memory) · redis (redis stops) · logs (a chatty container)"
         echo "usage:  sudo gameday.sh <fault> | mystery [n] | stop" ;;
  cpu|leak|redis|logs) inject "$1" && log "start $1" && echo "fault '$1' injected — go and find it" ;;
  mystery)
         n="${2:-2}"; picks=$(printf '%s\n' cpu leak redis logs | shuf -n "$n")
         for f in $picks; do inject "$f"; echo "$(date -Is) $f" >> "$D/answers"; log "start mystery"; sleep 20; done
         echo "$n mystery fault(s) injected. Do not read $D — that is the answer key." ;;
  stop)  pkill -f ob-gameday-loop 2>/dev/null; docker rm -f ob-chatty >/dev/null 2>&1
         docker restart "$(cid catalog-api)" "$(cid notifier-worker)" >/dev/null 2>&1
         cd /opt/orbit-bazaar/current && docker compose -p $P --env-file prod.env -f compose.yaml -f compose.prod.yaml \
           -f compose.secure.yaml -f compose.digests.yaml up -d --wait --wait-timeout 180 >/dev/null 2>&1
         log "stop all"; echo "all faults removed"; docker compose -p $P ps --format 'table {{.Service}}\t{{.Status}}' ;;
  *)     echo "unknown command: $1"; exit 1 ;;
esac
GAMEDAY_SH
chmod +x "$WORK/bin/gameday.sh"
```

</details>

```bash
cd "$WORK" && tar -czf ops-kit.tar.gz bin monitoring && tar -tzf ops-kit.tar.gz | head -20
aws s3 cp --only-show-errors ops-kit.tar.gz "s3://$BUCKET/bootstrap/ops-kit.tar.gz" && echo uploaded
aws ssm start-session --region "$AWS_REGION" --target "$IID"
```

On the **server**:

```bash
sudo -iu ubuntu
export AWS_REGION=ap-south-1; B="ob-releases-$(aws sts get-caller-identity --query Account --output text)-$AWS_REGION"
aws s3 cp --region "$AWS_REGION" --only-show-errors "s3://$B/bootstrap/ops-kit.tar.gz" - | tar -xz -C /opt/orbit-bazaar
chmod 755 /opt/orbit-bazaar/bin/*.sh
cd /opt/orbit-bazaar/monitoring
( umask 027; openssl rand -hex 12 > grafana-admin.password )
docker compose up -d && sleep 20 && docker compose ps --format 'table {{.Service}}\t{{.Status}}'
curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c 'import sys,json; [print(t["labels"]["job"], t["health"]) for t in json.load(sys.stdin)["data"]["activeTargets"]]'
curl -s http://127.0.0.1:9090/api/v1/rules | python3 -c 'import sys,json; print(sum(len(g["rules"]) for g in json.load(sys.stdin)["data"]["groups"]), "alert rules loaded")'
sudo /opt/orbit-bazaar/bin/ob-status.sh
cat grafana-admin.password
```

**🔍 What the commands do:** the ops kit lands in `/opt/orbit-bazaar/{bin,monitoring}`. The Grafana
password is generated **on the server** with mode 640 (readable by group `ubuntu` — the `user: "472:1000"`
line). The two `curl` lines ask Prometheus whether all three targets are `up` and how many rules it loaded.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Monitoring | `cadvisor`, `grafana`, `node-exporter`, `prometheus` all `Up` |
| Targets | `prometheus up`, `node up`, `cadvisor up` |
| Rules | `6 alert rules loaded` |
| Status | `ob-status.sh` prints every section and ends with `══ end`; *unknown containers*: `none` (`ob-monitoring-*` is a known project) |

Keep this session open — note the Grafana password.

### ⭐ Step 7 — Open the Dashboard

Two new **laptop** terminals (`export IID=$(cat "$WORK/instance-id.txt")` in each):

```bash
aws ssm start-session --region ap-south-1 --target "$IID" --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["3000"],"localPortNumber":["13000"]}'
```

```bash
aws ssm start-session --region ap-south-1 --target "$IID" --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["9090"],"localPortNumber":["19090"]}'
```

Open **http://localhost:13000** (user `admin`, the password from Step 6) → Dashboards → Orbit Bazaar →
**Orbit Bazaar — production host**. Open **http://localhost:19090/alerts** for Prometheus' alert list.

✅ **Checkpoint:** six panels with data; the stat panel shows **6**; all six alerts are *Inactive* (green).
Tickets DKR-805 and DKR-806 are done.

---

## Part C — Game Day  ·  ~40 min

> 🎫 **Ticket DKR-807 · from the engineering manager:** "Before the sale, every engineer handles each of
> the four classic failures once — with the dashboard, the alerts and the toolbox. Write down how you
> found each one: that becomes our runbook."

### How to play

For each fault: **inject** it on the server, then **detect** it (which alert, which panel, which command
showed it first?), **diagnose** the cause, **fix** it, and note the time from injection to fix. Use
`ob-status.sh` first every time. Record each in `gameday-notes.md` on the laptop:

```text
## FAULT: <cpu | leak | redis | logs>
- Injected at / fixed at:
- First signal (alert / panel / command):
- Evidence (commands and the line that proved it):
- Cause:
- Fix:
- What would prevent it in production:
```

Inject one at a time — wait until it is fixed before the next:

```bash
sudo /opt/orbit-bazaar/bin/gameday.sh list
sudo /opt/orbit-bazaar/bin/gameday.sh cpu      # then: leak, redis, logs
```

<details>
<summary>✅ <b>Click to view</b> — answers for each fault, with the exact commands</summary>

Run each fix on the **server** (`sudo -iu ubuntu`, with `P="docker compose -p orbit-bazaar-prod"` from Step 1).

**cpu — catalog-api burns its CPU limit**

`docker stats` shows catalog-api at about 50% (its limit is 0.5 CPU), the throttling panel near 100% and
`ContainerCPUThrottled` firing. `docker top` shows two extra `python -c while True: pass` processes. Restart the
container (in real life: roll back the release that added the busy loop):

```bash
C=$($P ps -q catalog-api); docker top "$C" -o pid,args | grep -c 'while True'
docker restart "$C"; sleep 10
docker stats --no-stream --format '{{.Name}} {{.CPUPerc}}' "$C"
```

**leak — notifier-worker runs out of memory again and again**

The memory panel climbs to 100% and drops, `ContainerOOMKill` fires, `docker events --filter event=oom` and
`sudo dmesg | grep -i oom` name a killed `node` process. The container stays `Up` (`OOMKilled=false`): only an
extra `docker exec` process dies. Stop what keeps starting it, then restart the worker:

```bash
ps -ef | grep '[o]b-gameday-loop'
sudo pkill -f ob-gameday-loop
docker restart $($P ps -q notifier-worker); sleep 10
docker stats --no-stream --format '{{.Name}} {{.MemUsage}} {{.MemPerc}}' $($P ps -q notifier-worker)
```

**redis — Redis stopped**

`AppContainerMissing` fires, the stat panel shows **5**, notifier-worker turns unhealthy, orders return
`"eventPublished":false`, and `docker ps -a` shows redis `Exited (0)`. `restart: unless-stopped` did **not**
bring it back because it was stopped **on purpose** (`docker stop`): that policy respects a manual stop.
Start it the same way the deploy does:

```bash
cd /opt/orbit-bazaar/current && docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml \
  -f compose.secure.yaml -f compose.digests.yaml up -d --wait --wait-timeout 180
$P ps --format 'table {{.Service}}\t{{.Status}}'
```

**logs — a chatty container fills the disk**

`DiskWillFillWithin1h` fires, the disk panel falls, `ob-status.sh` shows the unknown container `ob-chatty`
with a log of hundreds of MB, and `docker inspect ob-chatty --format '{{json .HostConfig.LogConfig}}'` shows
`max-size=4g`: its own `--log-opt` **overrides** the safe defaults in `daemon.json`. Remove it (the log goes
with it):

```bash
docker inspect ob-chatty --format '{{json .HostConfig.LogConfig}} {{.LogPath}}'
docker rm -f ob-chatty
df -h / | tail -1
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>gameday-notes.md</code> (laptop) (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0029/gameday-notes.md <<'EOF'
# Game day notes — Orbit Bazaar production host

Start times of each fault are in /var/lib/ob-gameday/gameday.log on the server (start cpu, start leak, …).

## FAULT: cpu
- Injected at / fixed at: start cpu in gameday.log / when docker restart of catalog-api finished
- First signal (alert / panel / command): the CPU throttling panel near 100%, then the ContainerCPUThrottled alert after a minute
- Evidence (commands and the line that proved it): docker stats showed catalog-api at about 50% (its limit is 0.5 CPU); docker top showed two extra python -c "while True: pass" processes
- Cause: busy-loop processes inside catalog-api used its whole CPU quota, so requests were throttled
- Fix: docker restart of the catalog-api container; CPU back to normal, alert green
- What would prevent it in production: CPU limits (already set) plus a throttling alert, and rolling back a release that adds a busy loop

## FAULT: leak
- Injected at / fixed at: start leak in gameday.log / when pkill -f ob-gameday-loop and the restart finished
- First signal (alert / panel / command): the notifier-worker memory panel climbing to 100% and dropping, again and again; ContainerOOMKill
- Evidence (commands and the line that proved it): docker events --filter event=oom showed oom events; sudo dmesg | grep -i oom named a killed node process; the container stayed Up with OOMKilled=false
- Cause: a looping docker exec started node processes that allocated memory until the kernel OOM-killed them inside its memory limit
- Fix: found the loop with ps -ef, stopped it with pkill -f ob-gameday-loop, restarted notifier-worker
- What would prevent it in production: memory limits plus OOM alerts from events or metrics; OOM kills of extra processes are invisible in docker ps

## FAULT: redis
- Injected at / fixed at: start redis in gameday.log / when compose up -d --wait reported all healthy
- First signal (alert / panel / command): AppContainerMissing and the running-containers stat panel showing 5
- Evidence (commands and the line that proved it): docker ps -a showed redis Exited (0); notifier-worker turned unhealthy; orders returned "eventPublished":false
- Cause: redis was stopped with docker stop; restart: unless-stopped respects a manual stop, so it stayed down
- Fix: docker compose ... up -d --wait from /opt/orbit-bazaar/current with the same files as deploy.sh
- What would prevent it in production: an alert on missing containers (done), and only stopping services through the deploy tooling

## FAULT: logs
- Injected at / fixed at: start logs in gameday.log / when docker rm -f ob-chatty finished
- First signal (alert / panel / command): DiskWillFillWithin1h and the falling disk panel
- Evidence (commands and the line that proved it): ob-status.sh listed an unknown container ob-chatty with a log of hundreds of MB; docker inspect showed LogConfig max-size=4g
- Cause: a container started by hand with --log-opt max-size=4g, which overrides the 10m default in daemon.json, wrote warnings in a tight loop
- Fix: docker rm -f ob-chatty (its log file is deleted with it); disk usage dropped
- What would prevent it in production: start containers only through Compose files under review, alert on unknown containers, and keep the daemon.json log limits
EOF
grep -ciE '^## FAULT: *(cpu|leak|redis|logs)' ~/codekerdos/labs/0029/gameday-notes.md
```

The last command must print `4`.

</details>

When all four are done:

```bash
sudo /opt/orbit-bazaar/bin/gameday.sh stop
sudo /opt/orbit-bazaar/bin/ob-status.sh
```

✅ **Checkpoint:** `gameday-notes.md` has four `## FAULT:` sections; after `stop` all six services are healthy,
no unknown containers, and the alerts are green again within about five minutes. Ticket DKR-807 is done.

---

## 🚀 Part D — Keeping the Host Clean  ·  ~10 min  ·  *stretch*

> 🎫 **Ticket DKR-808 · from the platform lead:** "Disks fill up slowly too — with old images and
> releases. Agree a clean-up rule that never deletes what a rollback needs."

On the **server**:

```bash
docker system df
docker image ls --format 'table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedSince}}' | head -15
ls -1t /opt/orbit-bazaar/releases
# Keep the 3 newest releases on disk (current is always among them after a deploy):
ls -1t /opt/orbit-bazaar/releases | tail -n +4 | sed 's|^|/opt/orbit-bazaar/releases/|' | xargs -r rm -rf
# Remove images no container uses that are older than 3 days:
docker image prune -a -f --filter "until=72h" | tail -1
docker builder prune -f --filter "until=72h" | tail -1
docker system df
```

**🔍 What the commands do:** `system df` shows images, containers, volumes and build cache, and how much
is **reclaimable**. `image prune -a` removes every image **not used by a container** — including the
images of the previous release. That is acceptable **only because** ECR keeps them (lifecycle rule: newest
10) and `deploy.sh` pulls what is missing — a rollback then takes a little longer, but still works. Never
run `docker volume prune` on a production host: an unattached volume may be the only copy of data.

✅ **Checkpoint:** at most three release folders; reclaimable space reduced. Ticket DKR-808 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it

Part C **is** this lab's break-it — four real faults with their write-up. Nothing more to break here.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run on the **laptop**.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# 0029 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0029}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
IID=$(cat "$WORK/instance-id.txt" 2>/dev/null)
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
remote() {
  local id; id=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text) || return 1
  aws ssm wait command-executed --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" 2>/dev/null
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text
}
c_mon()    { [ "$(remote "docker ps --filter label=com.docker.compose.project=ob-monitoring --format '{{.Names}}' | wc -l")" -ge 4 ]; }
c_targets(){ [ "$(remote "curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c 'import sys,json; print(sum(t[\"health\"]==\"up\" for t in json.load(sys.stdin)[\"data\"][\"activeTargets\"]))'")" -ge 3 ]; }
c_rules()  { [ "$(remote "curl -s http://127.0.0.1:9090/api/v1/rules | python3 -c 'import sys,json; print(sum(len(g[\"rules\"]) for g in json.load(sys.stdin)[\"data\"][\"groups\"]))'")" -ge 6 ]; }
c_grafana(){ remote "curl -s -u admin:\$(cat /opt/orbit-bazaar/monitoring/grafana-admin.password) 'http://127.0.0.1:3000/api/search?query=Orbit'" | grep -q '"uid":"ob-host"'; }
c_status() { remote "/opt/orbit-bazaar/bin/ob-status.sh" | grep -q '══ end'; }
c_game()   { r=$(remote "cat /var/lib/ob-gameday/gameday.log"); for f in cpu leak redis logs; do echo "$r" | grep -q "start $f" || return 1; done; echo "$r" | grep -q 'stop all'; }
c_clean()  { r=$(remote "docker ps -a --format '{{.Names}}' | grep -c '^ob-chatty\$'; pgrep -fc ob-gameday-loop; docker ps --filter label=com.docker.compose.project=orbit-bazaar-prod --format '{{.Status}}' | grep -c '(healthy)'")
             [ "$(echo "$r" | sed -n 1p)" = 0 ] && [ "$(echo "$r" | sed -n 2p)" = 0 ] && [ "$(echo "$r" | sed -n 3p)" -ge 6 ]; }
c_logcfg() { [ "$(remote "for c in \$(docker ps -q); do docker inspect --format '{{index .HostConfig.LogConfig.Config \"max-size\"}}' \$c; done | grep -vc '^10m\$'")" = 0 ]; }
c_notes()  { f="$WORK/gameday-notes.md"; [ -s "$f" ] && for x in cpu leak redis logs; do grep -qiE "^## FAULT: *$x" "$f" || return 1; done; }

line "Lab 0029 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · instance: ${IID:-none}"
line "──────────────────────────────────────────────────────────────────────"
check 15 "ob-monitoring: four containers running"               "Step 6" c_mon
check 15 "Prometheus: all three targets up"                     "Steps 4, 6" c_targets
check 10 "Six alert rules loaded"                               "Step 4" c_rules
check 10 "Grafana dashboard provisioned (uid ob-host)"          "Step 5" c_grafana
check 10 "ob-status.sh installed and runs"                      "Steps 2, 6" c_status
check 10 "Game day: all four faults injected, then stopped"     "Part C" c_game
check 15 "Host clean: no ob-chatty, no loops, six healthy"      "gameday.sh stop" c_clean
check 5  "Every running container has 10m log rotation"         "ob-chatty must be gone" c_logcfg
check 10 "gameday-notes.md has the four FAULT sections"         "Part C template" c_notes
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
mv "$WORK/verify.sh.tmp" "$WORK/verify.sh" && chmod +x "$WORK/verify.sh"
echo "✔ verify.sh created. Run it with: $WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Monitoring stack, targets, rules, dashboard | 50 |
| Status script | 10 |
| Game day done and cleaned up | 30 |
| Notes | 10 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `gameday-notes.md`, the ops kit (`bin/`, `monitoring/` without the password), and
screenshots: the Grafana dashboard during the `leak` fault, and Prometheus `/alerts` with at least one alert
**Firing**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — Logs Off the Host: CloudWatch with the `awslogs` Driver

If the server dies, its logs die with it. Send them to CloudWatch Logs instead:

1. Add to the instance role: `logs:CreateLogStream`, `logs:PutLogEvents` on `arn:aws:logs:<region>:<account>:log-group:/orbit-bazaar/prod:*`; create the log group with a retention of 14 days.
2. In `compose.prod.yaml`, change the `x-logging` anchor to:

```yaml
x-logging: &logging
  driver: awslogs
  options:
    awslogs-region: ap-south-1
    awslogs-group: /orbit-bazaar/prod
    tag: "{{.Name}}"
    mode: non-blocking
    max-buffer-size: 4m
```

Discuss: `mode: non-blocking` vs the default blocking mode — what happens to the app when CloudWatch is
slow? Can `docker logs` still read these logs (dual logging)? What does this cost per GB?

### E2 — Who Gets Woken Up?

Prometheus *evaluates* alerts; **Alertmanager** routes them (Slack, email, PagerDuty), groups, silences
and de-duplicates them. Sketch the routing: which of the six alerts page someone at night, which wait for
office hours, and which should never exist without a runbook link?

### E3 — Health Is Not Readiness

`AppContainerMissing` counts containers. Design a **black-box** check instead: an external probe
(CloudWatch Synthetics, or a `blackbox_exporter`) that places a test order through the storefront every
minute. What does it catch that container metrics never will?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `CADVISOR_VERSION` is empty | GitHub API rate limit (60 requests/hour per IP) | Set it by hand from the cAdvisor releases page, without the leading `v` |
| `ghcr.io/google/cadvisor:…: not found` | Tag format differs for that release | Try the tag with a leading `v`; check the release notes |
| cAdvisor running, but no `name=` labels / target down | Old cAdvisor without containerd image-store support, or a missing mount | Use a recent release; keep the `/var/lib/containerd` and `/var/run` mounts |
| Grafana restarts: `permission denied … grafana_admin` | Password file not group-readable, or not owned by group 1000 | `chmod 640 grafana-admin.password`; created as `ubuntu` |
| Prometheus: `opening storage failed: permission denied` | Volume created by an earlier run with another user | `docker compose down -v` in `monitoring/` (only the metrics history is lost) |
| Dashboard empty | Data source UID mismatch or Prometheus not ready | Datasource UID must be `prom`; wait 30 s and refresh |
| `gameday.sh: run with sudo` | Needs root for `/var/lib/ob-gameday` | `sudo /opt/orbit-bazaar/bin/gameday.sh …` |
| `leak` produces no OOM | notifier-worker already restarted, or limit changed | Check `docker stats` limit is `128MiB`; run `leak` again |
| Alerts stay *Pending* | `for:` duration not reached yet | Wait — a pending alert has met the condition but not for long enough |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup — Full Teardown of Sessions 15–16

Do this **after Assignment Level 3D is marked** (it uses the same account and scripts). Run on the **laptop**:

<details>
<summary>👉 <b>Click to view</b> — create <code>teardown.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/teardown.sh.tmp" <<'TEARDOWN_SH'
#!/usr/bin/env bash
# Deletes every AWS resource of Sessions 13–16 for Orbit Bazaar. Asks once before starting.
set -u
R="${AWS_REGION:-ap-south-1}"; A=$(aws sts get-caller-identity --query Account --output text); B="ob-releases-$A-$R"
read -r -p "Delete the Orbit Bazaar host, role, bucket, parameter and ECR repositories in $A/$R? Type yes: " ok; [ "$ok" = yes ] || exit 1
for i in $(aws ec2 describe-instances --region "$R" --filters Name=tag:Name,Values=ob-docker-host Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text); do
  aws ec2 terminate-instances --region "$R" --instance-ids "$i" >/dev/null && echo "terminating $i" && aws ec2 wait instance-terminated --region "$R" --instance-ids "$i"
done
SG=$(aws ec2 describe-security-groups --region "$R" --filters Name=group-name,Values=ob-docker-host-sg --query 'SecurityGroups[0].GroupId' --output text)
[ "$SG" != None ] && aws ec2 delete-security-group --region "$R" --group-id "$SG" && echo "deleted $SG"
aws iam remove-role-from-instance-profile --instance-profile-name ob-docker-host-profile --role-name ob-docker-host-role 2>/dev/null
aws iam delete-instance-profile --instance-profile-name ob-docker-host-profile 2>/dev/null && echo "deleted instance profile"
aws iam delete-role-policy --role-name ob-docker-host-role --policy-name ob-release-read 2>/dev/null
for p in AmazonSSMManagedInstanceCore AmazonEC2ContainerRegistryReadOnly; do aws iam detach-role-policy --role-name ob-docker-host-role --policy-arn "arn:aws:iam::aws:policy/$p" 2>/dev/null; done
aws iam delete-role --role-name ob-docker-host-role 2>/dev/null && echo "deleted role"
aws s3 rm "s3://$B" --recursive --only-show-errors 2>/dev/null; aws s3api delete-bucket --bucket "$B" --region "$R" 2>/dev/null && echo "deleted bucket $B"
aws ssm delete-parameter --region "$R" --name /orbit-bazaar/prod/db_password 2>/dev/null && echo "deleted parameter"
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr delete-repository --region "$R" --repository-name "ob/$s" --force >/dev/null 2>&1 && echo "deleted ECR ob/$s"
done
echo "Teardown finished. Check the EC2 console's Volumes and the Billing page tomorrow."
TEARDOWN_SH
mv "$WORK/teardown.sh.tmp" "$WORK/teardown.sh" && chmod +x "$WORK/teardown.sh"
echo "✔ teardown.sh created. Run it with: $WORK/teardown.sh"
```

</details>

```bash
cd "$WORK" && ./teardown.sh
```

✅ **Checkpoint:** every line says `terminating`/`deleted`; `aws ec2 describe-instances --filters Name=tag:Name,Values=ob-docker-host --query 'Reservations[].Instances[].State.Name' --output text` shows `terminated`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- First look in a fixed order: `ps` → `stats` → `events` → `logs` → `inspect` (health, restarts, OOM).
- "Up" is not "fine": unhealthy, throttled, OOM-killed processes and log floods all hide behind "Up".
- cAdvisor + node-exporter + Prometheus + Grafana give per-container history and alerts on one host.
- Alert on symptoms you can act on: missing containers, memory near limit, OOM kills, throttling, disk trend.
- Privileged monitoring agents are a documented exception — not a habit.
- Per-container `--log-opt` overrides `daemon.json`; find unknown containers fast.
- Clean up images and releases by rule, and only because the registry keeps what a rollback needs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Ship logs and metrics **off** the host; a dead host must not take its evidence with it.
- Every alert has an owner, a severity and a runbook link; delete alerts nobody acts on.
- Run game days regularly — especially after big changes and before peak events.
- Keep monitoring itself monitored (`ScrapeTargetDown`, and an external "dead man's switch").
- Schedule clean-up (a systemd timer) with conservative filters; never prune volumes automatically.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Alertmanager | Routes, groups and silences alerts | Needs Slack/email integration | Architect Extension E2 |
| Central logging (CloudWatch, Loki, ELK) | Searchable logs across hosts | Extra services and cost | Architect Extension E1 |
| Tracing (OpenTelemetry) | Follows one request across services | Needs application changes | — |
| Managed monitoring (CloudWatch Container Insights, Amazon Managed Prometheus/Grafana) | Same ideas, operated by AWS | AWS-specific, cost | — |
| Fleet monitoring | Many hosts, service discovery | One host in this course | Kubernetes program |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [docker container stats](https://docs.docker.com/reference/cli/docker/container/stats/) · [docker system events](https://docs.docker.com/reference/cli/docker/system/events/) · [docker system df](https://docs.docker.com/reference/cli/docker/system/df/) · [Prune unused objects](https://docs.docker.com/engine/manage-resources/pruning/)
- [Configure logging drivers](https://docs.docker.com/engine/logging/configure/) · [awslogs driver](https://docs.docker.com/engine/logging/drivers/awslogs/)
- [cAdvisor — running and Prometheus metrics](https://github.com/google/cadvisor/blob/master/docs/storage/prometheus.md)
- [Prometheus — alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · [node_exporter](https://github.com/prometheus/node_exporter)
- [Grafana — provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/) · [Configure a Grafana Docker image](https://grafana.com/docs/grafana/latest/setup-grafana/configure-docker/)

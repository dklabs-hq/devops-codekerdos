# 0026 — Runtime Security: Least-Privilege Containers

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 13 · Runtime Security | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, Compose, `python:3.13-slim`, `docker:cli`, `nginxinc/nginx-unprivileged`, docker-bench-security |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: the pen-test report

An external penetration test of Orbit Bazaar's staging host found that an attacker who breaks into one
container could take over the whole server: one container ran with `--privileged`, a monitoring agent
had the Docker socket mounted, and every app container ran as root with Docker's default privileges.
Images were hardened in Sessions 9–10 — now the **runtime** must be too.

| Building security | Container runtime | What it means |
|---|---|---|
| A staff badge that opens only the rooms your job needs | **Capabilities** (`--cap-drop ALL`, `--cap-add …`) | Root's powers split into ~40 pieces; give only the ones needed |
| A guard who refuses to let a visitor borrow a manager's badge | **`no-new-privileges`** | Programs cannot gain privileges through setuid binaries |
| A list of things nobody may do in this building, whatever their badge | **seccomp profile** | Dangerous kernel calls blocked for everyone in the container |
| A master key to every door, including the server room | **`--privileged`** | All capabilities, all host devices, no seccomp — no isolation left |
| Leaving the building's control-room key in a visitor's pocket | **Mounting `/var/run/docker.sock`** | Whoever holds it controls Docker — and therefore the host |
| A visitor badge that only *looks* like a staff badge | **User namespaces / rootless** | "root" inside maps to an unprivileged user outside |

![Layers of runtime protection: a container process running as a non-root user, with capabilities dropped, no-new-privileges, the default seccomp profile, a read-only root filesystem and resource limits; and the two doors that bypass everything — --privileged and the Docker socket](images/lab-07-01-runtime-layers.svg)

> **🤔 Quick check — the image already runs as a non-root user. Why drop capabilities too?**
>
> Defence in depth. A bug can let an attacker run code as root inside (a setuid binary, a misconfigured
> image, a compose `user: root`). With no capabilities and `no-new-privileges`, "root" inside the
> container still cannot change file ownership, reconfigure networking or load anything into the kernel.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/codekerdos/labs/0026` |
| Demo images | `ob/suid-demo:1` (Part C) |
| Stack | project `orbit-bazaar-prod` with `compose.secure.yaml`, storefront `1.3.0` on port **9080** |
| Reports | `capabilities.md`, `audit-before.txt`, `audit-after.txt`, `bench.txt` |

### Your Scenario

You own the response to the pen-test at ***Orbit Bazaar*** (a fictional company). You will reproduce each
finding, understand exactly what root in a container can and cannot do, and ship a hardened runtime for
the whole stack — checked by an audit script and the CIS Docker Benchmark.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read a container's capabilities and remove the ones it does not need
- Explain the default seccomp profile and show a system call it blocks
- Demonstrate why `--privileged` and the Docker socket break isolation, and audit a host for them
- Block setuid privilege escalation with `no-new-privileges`
- Run the Orbit Bazaar stack least-privilege with a Compose security overlay
- Run the CIS Docker Benchmark (docker-bench-security) and read its findings

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- Git installed (`git --version`)
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the finished app from Sessions 7–8 (`compose.yaml`, `compose.override.yaml`, `compose.prod.yaml`, `.env`, `prod.env`, secrets) and the local registry; old projects are removed so the databases start fresh. Run it even if you did the previous lab — it only writes inside `~/codekerdos/labs/0026`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/codekerdos/labs/0026
cat > ~/codekerdos/labs/0026/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# 0026 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/0026}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
reset_project() {  # remove a Compose project's containers, networks and volumes (fresh database)
  local p=$1 ids
  ids=$(docker ps -aq --filter "label=com.docker.compose.project=$p"); if [ -n "$ids" ]; then docker rm -f $ids >/dev/null; fi
  ids=$(docker volume ls -q --filter "label=com.docker.compose.project=$p"); if [ -n "$ids" ]; then docker volume rm $ids >/dev/null; fi
  ids=$(docker network ls -q --filter "label=com.docker.compose.project=$p"); if [ -n "$ids" ]; then docker network rm $ids >/dev/null; fi
  ok "project $p reset"
}
reset_project orbit-bazaar
reset_project orbit-bazaar-prod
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
TAG=1.2.0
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
# Local registry from Lab 0009 (started here if it is not running)
if ! curl -s http://localhost:5000/v2/ >/dev/null 2>&1; then
  docker start ob-registry >/dev/null 2>&1 || docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
    -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar registry:3 >/dev/null
  sleep 2
fi
curl -s http://localhost:5000/v2/ >/dev/null && ok "registry on localhost:5000"
echo "READY — the starting point for Lab 0026 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/0026/start-lab.sh && ~/codekerdos/labs/0026/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 0026 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Part A/B  throwaway containers: default · --cap-drop ALL · --cap-add NET_ADMIN · --privileged · docker.sock
Part C    ob/suid-demo:1  (python with a setuid copy) — with and without no-new-privileges
Part D    orbit-bazaar-prod = compose.yaml + compose.prod.yaml + compose.secure.yaml
            catalog-api      user ${HOST_UID} · cap_drop ALL · no-new-privileges · read-only
            orders-api       user 10001       · cap_drop ALL · no-new-privileges · read-only
            notifier-worker  user node        · cap_drop ALL · no-new-privileges · read-only
            storefront 1.3.0 nginx-unprivileged on 8080 · cap_drop ALL · no-new-privileges · read-only   → 127.0.0.1:9080
            postgres, redis  no-new-privileges
          audit-containers.sh (before/after)   ·   docker-bench-security (CIS)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables and a Capability Decoder

```bash
export WORK=~/codekerdos/labs/0026
export APP=~/codekerdos/labs/0026/orbit-bazaar
export IMG=nginx:1.30-alpine
mkdir -p "$WORK" && cd "$WORK"
cat > "$WORK/capdecode.py" <<'EOF'
import sys
NAMES = ["CHOWN","DAC_OVERRIDE","DAC_READ_SEARCH","FOWNER","FSETID","KILL","SETGID","SETUID","SETPCAP",
 "LINUX_IMMUTABLE","NET_BIND_SERVICE","NET_BROADCAST","NET_ADMIN","NET_RAW","IPC_LOCK","IPC_OWNER","SYS_MODULE",
 "SYS_RAWIO","SYS_CHROOT","SYS_PTRACE","SYS_PACCT","SYS_ADMIN","SYS_BOOT","SYS_NICE","SYS_RESOURCE","SYS_TIME",
 "SYS_TTY_CONFIG","MKNOD","LEASE","AUDIT_WRITE","AUDIT_CONTROL","SETFCAP","MAC_OVERRIDE","MAC_ADMIN","SYSLOG",
 "WAKE_ALARM","BLOCK_SUSPEND","AUDIT_READ","PERFMON","BPF","CHECKPOINT_RESTORE"]
v = int(sys.argv[1], 16)
caps = [n for i, n in enumerate(NAMES) if v >> i & 1]
print(f"{len(caps)} capabilities: {', '.join(caps) if caps else '(none)'}")
EOF
echo "ok"
```

**🔍 What the script does:** the kernel shows a process's effective capabilities as a hex bitmask
(`CapEff` in `/proc/<pid>/status`); each bit is one capability. `capdecode.py` turns the mask into names.

---

## Part A — What "root in a container" Really Means  ·  ~20 min

> 🎫 **Ticket DKR-701 · from the security team:** "The pen-testers say 'the app runs as root, so it can
> do anything'. Is that true inside a container? Show us exactly what it can and cannot do."

### ⭐ Step 1 — Default Capabilities vs None

```bash
D=$(docker run --rm "$IMG" sh -c "grep CapEff /proc/self/status | cut -f2")
N=$(docker run --rm --cap-drop ALL "$IMG" sh -c "grep CapEff /proc/self/status | cut -f2")
echo "default: $D → $(python3 capdecode.py "$D")"
echo "drop ALL: $N → $(python3 capdecode.py "$N")"

docker run --rm "$IMG" sh -c 'touch /tmp/f && chown 65534 /tmp/f && echo "default: chown allowed"'
docker run --rm --cap-drop ALL "$IMG" sh -c 'touch /tmp/f && chown 65534 /tmp/f || echo "drop ALL: chown denied"'
docker run --rm "$IMG" sh -c 'ip link set lo mtu 1400 2>/dev/null && echo "changed MTU" || echo "default: network config denied (no NET_ADMIN)"'
docker run --rm --cap-add NET_ADMIN "$IMG" sh -c 'ip link set lo mtu 1400 && echo "with NET_ADMIN: network config allowed"'
```

### 🚀 Step 2 — The Default seccomp Profile  ·  *stretch*

```bash
docker info --format '{{.SecurityOptions}}'
docker run --rm "$IMG" unshare -r id 2>&1 | head -1
docker run --rm --security-opt seccomp=unconfined "$IMG" unshare -r id 2>&1 | head -1
```

**🔍 What the commands do**

- Docker gives containers a **reduced** set of 14 capabilities by default — enough for typical
  start-up scripts (`CHOWN`, `SETUID`, `NET_BIND_SERVICE`…), and **without** the dangerous ones
  (`SYS_ADMIN`, `NET_ADMIN`, `SYS_MODULE`, `SYS_PTRACE`…). "Root" in a container is already less than
  root on the host — and `--cap-drop ALL` makes it far less.
- `--cap-add` grants one specific power: `NET_ADMIN` lets a process reconfigure networking.
- **seccomp** filters system calls. The built-in profile blocks about 40+ risky ones; `unshare`
  (creating new namespaces — a common container-escape step) is refused. `seccomp=unconfined` turns the
  filter off: never do that in production.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Default set | Step 1 | `00000000a80425fb → 14 capabilities: CHOWN, DAC_OVERRIDE, FOWNER, FSETID, KILL, SETGID, SETUID, SETPCAP, NET_BIND_SERVICE, NET_RAW, SYS_CHROOT, MKNOD, AUDIT_WRITE, SETFCAP` |
| None | Step 1 | `0000000000000000 → 0 capabilities` |
| Behaviour | Step 1 | `default: chown allowed`, `drop ALL: chown denied`, `network config denied`, then `allowed` with `NET_ADMIN` |
| seccomp | Step 2 | `name=seccomp,profile=builtin`; `unshare … Operation not permitted`; unconfined prints `uid=0(root)` |

Record what each capability you saw is for in `capabilities.md`. Ticket DKR-701 is done.

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>capabilities.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0026/capabilities.md <<'EOF'
# Linux capabilities seen in lab 0026

`CapEff` is a bitmask; each bit is one power that root normally has. Docker's default set has 14 of them.

| Capability | What it allows | In the default set? |
|---|---|---|
| CHOWN | Change the owner of any file (`chown`) | yes |
| DAC_OVERRIDE | Ignore read/write/execute permission checks on files | yes |
| FOWNER | Act as the owner of any file (chmod, utime) without being it | yes |
| FSETID | Keep set-user-ID/set-group-ID bits when a file is changed | yes |
| KILL | Send signals to processes of other users | yes |
| SETGID | Change the process's group ID (start workers as another group) | yes |
| SETUID | Change the process's user ID (nginx master starting workers as `nginx`) | yes |
| SETPCAP | Pass on or drop capabilities of other processes | yes |
| NET_BIND_SERVICE | Listen on ports below 1024 (port 80) | yes |
| NET_RAW | Raw and packet sockets (`ping`, also packet spoofing) | yes |
| SYS_CHROOT | Use `chroot` | yes |
| MKNOD | Create device files | yes |
| AUDIT_WRITE | Write to the kernel audit log | yes |
| SETFCAP | Set file capabilities on executables | yes |
| NET_ADMIN | Configure networking: interfaces, MTU, routes, firewall (`ip link set lo mtu 1400`) | no: `--cap-add NET_ADMIN` only |
| SYS_ADMIN | Mount, namespaces and much more: close to full root; `--privileged` includes it | no: never add it |

Results from Step 1:

- Default: `00000000a80425fb` = 14 capabilities; `chown` allowed; network config denied.
- `--cap-drop ALL`: `0000000000000000` = 0 capabilities; `chown` denied even for root.
- `--cap-add NET_ADMIN`: network config allowed, and nothing else was added.

Rule: start from `--cap-drop ALL` and add back single capabilities only when a log names the missing one.
EOF
grep -c '^| [A-Z_]* |' ~/codekerdos/labs/0026/capabilities.md
```

</details>

---

## Part B — The Two Doors to the Host  ·  ~20 min

> 🎫 **Ticket DKR-702 · from the security team:** "Finding 1: a `--privileged` container. Finding 2: a
> monitoring agent with `/var/run/docker.sock`. Show us why each is a full host compromise, then give us
> a script that finds them."

### ⭐ Step 3 — `--privileged`

```bash
docker run --rm --privileged "$IMG" sh -c 'echo "CapEff: $(grep CapEff /proc/self/status | cut -f2)"; echo "devices: $(ls /dev | wc -l)"; ls /dev | grep -E "^(sd|vd|nvme)" | head -3'
docker run --rm "$IMG" sh -c 'echo "normal devices: $(ls /dev | wc -l)"'
```

### ⭐ Step 4 — The Docker Socket

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock docker:cli \
  docker run --rm -v /etc:/host-etc:ro "$IMG" head -2 /host-etc/os-release
```

### ⭐ Step 5 — Audit a Host for Both

<details>
<summary>👉 <b>Click to view</b> — create <code>audit-containers.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/audit-containers.sh.tmp" <<'AUDIT_SH'
#!/usr/bin/env bash
# Lists runtime risks of every running container. Exit 1 if any HIGH finding.
set -u
HIGH=0
printf '%-34s %-6s %s\n' CONTAINER LEVEL FINDING
for id in $(docker ps -q); do
  n=$(docker inspect --format '{{.Name}}' "$id" | cut -c2-)
  r() { printf '%-34s %-6s %s\n' "$n" "$1" "$2"; [ "$1" = HIGH ] && HIGH=1; }
  [ "$(docker inspect --format '{{.HostConfig.Privileged}}' "$id")" = "true" ] && r HIGH "runs --privileged"
  docker inspect --format '{{range .Mounts}}{{.Source}} {{end}}' "$id" | grep -q 'docker.sock' && r HIGH "mounts the Docker socket"
  [ "$(docker inspect --format '{{.HostConfig.NetworkMode}}' "$id")" = "host" ] && r HIGH "uses the host network"
  [ "$(docker inspect --format '{{.HostConfig.PidMode}}' "$id")" = "host" ] && r HIGH "shares the host PID namespace"
  docker inspect --format '{{json .HostConfig.SecurityOpt}}' "$id" | grep -q 'unconfined' && r HIGH "seccomp/apparmor unconfined"
  u=$(docker inspect --format '{{.Config.User}}' "$id"); { [ -z "$u" ] || [ "$u" = root ] || [ "${u%%:*}" = 0 ]; } && r MED "runs as root"
  [ -z "$(docker inspect --format '{{range .HostConfig.CapDrop}}{{.}}{{end}}' "$id")" ] && r MED "keeps Docker's default capabilities"
  [ -n "$(docker inspect --format '{{range .HostConfig.CapAdd}}{{.}} {{end}}' "$id")" ] && r MED "adds capabilities: $(docker inspect --format '{{range .HostConfig.CapAdd}}{{.}} {{end}}' "$id")"
  docker inspect --format '{{json .HostConfig.SecurityOpt}}' "$id" | grep -q 'no-new-privileges' || r LOW "no-new-privileges not set"
  [ "$(docker inspect --format '{{.HostConfig.ReadonlyRootfs}}' "$id")" = "true" ] || r LOW "writable root filesystem"
  [ "$(docker inspect --format '{{.HostConfig.Memory}}' "$id")" = "0" ] && r LOW "no memory limit"
done
exit "$HIGH"
AUDIT_SH
mv "$WORK/audit-containers.sh.tmp" "$WORK/audit-containers.sh" && chmod +x "$WORK/audit-containers.sh"
echo "✔ audit-containers.sh created. Run it with: $WORK/audit-containers.sh"
```

</details>

```bash
docker run -d --name ob-pentest-agent -v /var/run/docker.sock:/var/run/docker.sock docker:cli sleep 3600
docker run -d --name ob-pentest-debug --privileged "$IMG"
./audit-containers.sh | tee audit-findings.txt; echo "exit code: ${PIPESTATUS[0]}"
docker rm -f ob-pentest-agent ob-pentest-debug
```

**🔍 What the commands do**

- `--privileged` gives **every** capability, every host **device** (the host's disks appear as
  `/dev/vda`, `/dev/sda`…) and turns off seccomp and AppArmor. Mounting a host disk from there is one
  command. It is not "a bit more power" — it is no container at all.
- The Docker socket is the API that **creates containers**. From inside, the `docker` CLI starts a new
  container that mounts the host's `/etc` — the same as the "docker group = root" demo in Lab 0006.
  A monitoring or CI agent with the socket is root on the host.
- The audit script reads `docker inspect` for each running container and grades the risks; exit code 1
  on any HIGH finding lets you run it in a scheduled job or pipeline.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Privileged | Step 3 | `CapEff: 000001ff…`, about 100+ devices including host disks, vs about 15 normal |
| Socket | Step 4 | The **host's** `PRETTY_NAME="Ubuntu 24.04…"` read via a container started from a container |
| Audit | Step 5 | `HIGH runs --privileged` and `HIGH mounts the Docker socket`, exit code `1` |

Ticket DKR-702 is done.

---

## Part C — No New Privileges  ·  ~10 min

> 🎫 **Ticket DKR-703 · from the security team:** "Even as a normal user, can a process inside become
> root again through a setuid program? Prove the fix."

### ⭐ Step 6 — A setuid Escalation, Blocked

```bash
mkdir -p "$WORK/suid" && cat > "$WORK/suid/Dockerfile" <<'EOF'
FROM python:3.13-slim
# Simulates a vulnerable setuid helper left in an image
RUN cp "$(readlink -f /usr/local/bin/python3)" /usr/local/bin/helper && chmod 4755 /usr/local/bin/helper
USER nobody
EOF
docker build -q -t ob/suid-demo:1 "$WORK/suid"
docker run --rm ob/suid-demo:1 helper -c "import os; print('without no-new-privileges: uid', os.getuid(), 'euid', os.geteuid())"
docker run --rm --security-opt no-new-privileges:true ob/suid-demo:1 helper -c "import os; print('with no-new-privileges:    uid', os.getuid(), 'euid', os.geteuid())"
```

**🔍 What the commands do:** a setuid program runs with its **owner's** user ID — here root. The
container user `nobody` runs the helper and gets **effective uid 0**. With `no-new-privileges`, the
kernel ignores the setuid bit: the helper stays `nobody`. There is almost never a reason for a service
container to allow privilege gain, so set it everywhere.

✅ **Checkpoint:** first line `uid 65534 euid 0`; second line `uid 65534 euid 65534`. Ticket DKR-703 is done.

---

## Part D — A Least-Privilege Orbit Bazaar  ·  ~25 min

> 🎫 **Ticket DKR-704 · from the platform lead:** "Apply all of this to production: every app container
> non-root, no capabilities, no privilege gain, read-only. Prove it with the audit and the CIS benchmark."

### ⭐ Step 7 — Storefront Without Root

The official Nginx image starts as root to bind port 80. The **unprivileged** variant runs as uid 101 and
listens on 8080:

```bash
cd "$APP"
sed -i 's|^FROM nginx:1.30-alpine|FROM nginxinc/nginx-unprivileged:1.28-alpine|' storefront/Dockerfile
sed -i 's|listen 80;|listen 8080;|' storefront/nginx.conf
sed -i 's|http://127.0.0.1/healthz|http://127.0.0.1:8080/healthz|' storefront/Dockerfile
sed -i 's|"127.0.0.1:8080:80"|"127.0.0.1:8080:8080"|' compose.yaml
sed -i 's|"127.0.0.1:9080:80"|"127.0.0.1:9080:8080"|' compose.prod.yaml
grep -nE '^FROM|HEALTHCHECK' storefront/Dockerfile; grep -n 'listen' storefront/nginx.conf; grep -n '8080' compose.yaml compose.prod.yaml
```

### ⭐ Step 8 — The Security Overlay

```bash
cat > "$APP/compose.secure.yaml" <<'EOF'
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
EOF
sed -i '/^HOST_UID=/d; /^HOST_GID=/d' prod.env
printf 'HOST_UID=%s\nHOST_GID=%s\n' "$(id -u)" "$(id -g)" >> prod.env
sed -i 's/^TAG=.*/TAG=1.3.0/' prod.env && cat prod.env

TAG=1.3.0 docker compose build && TAG=1.3.0 docker compose push catalog-api orders-api notifier-worker storefront
S="docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml"
$S config --quiet && $S up -d
sleep 75
$S ps --format 'table {{.Service}}\t{{.Status}}'
```

### ⭐ Step 9 — Prove It

```bash
for c in catalog-api orders-api notifier-worker storefront; do
  id=$($S ps -q "$c")
  printf '%-16s user=%-12s capeff=%s nnp=%s ro=%s\n' "$c" \
    "$(docker exec "$id" id -u)" "$(docker exec "$id" sh -c 'grep CapEff /proc/1/status | cut -f2')" \
    "$(docker inspect "$id" --format '{{json .HostConfig.SecurityOpt}}' | grep -c no-new-privileges)" \
    "$(docker inspect "$id" --format '{{.HostConfig.ReadonlyRootfs}}')"
done
curl -s -X POST http://localhost:9080/api/orders/orders -H 'Content-Type: application/json' \
  -d '{"sku":"OB-ILKAL-SAREE","qty":1,"phone":"+91-98450-07011"}'; echo
sleep 3; $S logs notifier-worker | grep 'SMS to +91-98450-07011'
"$WORK/audit-containers.sh" | grep -E 'CONTAINER|orbit-bazaar-prod' | tee "$WORK/audit-after.txt"
```

**🔍 What the commands do**

- Step 7 also moves the storefront's published ports in `compose.yaml` and `compose.prod.yaml` to
  container port **8080**, so dev and prod keep working with the unprivileged image.
- The anchor `x-hardened` applies the same three settings to each app service; `user:` sets the uid.
  catalog-api runs with **your** uid because the secret file it reads is yours (mode 600) — with
  `cap_drop: ALL`, even root could not read another user's 600 file (no `DAC_OVERRIDE`).
- Postgres and Redis start as root and switch to their own users, which needs a few capabilities; they
  get `no-new-privileges` now — tightening them further is the Assignment.
- `CapEff 0000000000000000` for every app container, a working order, and an audit with no HIGH or
  MED lines for the four app services are the proof.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Running | `ps` | All six services `Up … (healthy)` |
| Least privilege | Step 9 loop | Non-zero `user` for all four, `capeff=0000000000000000`, `nnp=1`, `ro=true` |
| Works | Order + SMS | `"eventPublished":true` and the SMS line |
| Audit | `audit-after.txt` | No `HIGH` or `MED` lines for catalog-api, orders-api, notifier-worker, storefront |

### 🚀 Step 10 — The CIS Docker Benchmark  ·  *stretch*

```bash
cd "$WORK" && git clone --depth 1 https://github.com/docker/docker-bench-security.git
cd docker-bench-security && sudo sh docker-bench-security.sh -c container_runtime 2>/dev/null | sed 's/\x1b\[[0-9;]*m//g' | tee "$WORK/bench.txt" | grep -E '\[(WARN|PASS)\]' | head -25
grep -cE '\[WARN\]' "$WORK/bench.txt"; grep -E 'Score' "$WORK/bench.txt"
```

**🔍 What it does:** docker-bench-security is a script from Docker that checks a host and its containers
against the **CIS Docker Benchmark** — an industry checklist. `-c container_runtime` runs only the
section about running containers (section 5). Each `[WARN]` names a check and the container that fails
it. Read the warnings for `orbit-bazaar-prod-*`: which remain, and are they acceptable?

✅ **Checkpoint:** `bench.txt` exists, with `[PASS]` and `[WARN]` lines and a score. Ticket DKR-704 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/break.sh.tmp" <<'BREAK_SH'
#!/usr/bin/env bash
# 0026 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
IMG="${IMG:-nginx:1.30-alpine}"
NAMES="ob-break-web ob-break-vpn ob-break-cache ob-break-report"
docker rm -f $NAMES >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then echo "Reset done."; exit 0; fi
docker run -d --name ob-break-web --label lab=0026-break --cap-drop ALL -p 127.0.0.1:8099:80 "$IMG" >/dev/null 2>&1
docker run -d --name ob-break-vpn --label lab=0026-break --cap-drop ALL "$IMG" sh -c 'ip link set lo mtu 1400 || { echo "vpn-agent: cannot configure network: permission denied" >&2; exit 1; }; sleep 3600' >/dev/null
docker run -d --name ob-break-cache --label lab=0026-break --privileged --security-opt seccomp=unconfined "$IMG" sh -c 'echo "cache warmer: started"; sleep 3600' >/dev/null
docker run -d --name ob-break-report --label lab=0026-break --read-only --cap-drop ALL --security-opt no-new-privileges:true "$IMG" sh -c 'echo report > /data/report.txt || { echo "reporter: cannot write /data/report.txt" >&2; exit 1; }; sleep 3600' >/dev/null
sleep 5
cat <<'EOF'
Four tickets after "hardening day":
  INC-1 "ob-break-web (nginx, port 8099) dies at start since we added --cap-drop ALL."
  INC-2 "ob-break-vpn really needs to configure networking. It exits immediately now."
  INC-3 "ob-break-cache: a developer says --privileged 'fixed it'. Security says no. Find the least privilege it needs (it needs none)."
  INC-4 "ob-break-report must write its report to /data. It exits."
For each: the smallest change that works, and why. Write incidents.md, then ./break.sh reset
EOF
BREAK_SH
mv "$WORK/break.sh.tmp" "$WORK/break.sh" && chmod +x "$WORK/break.sh"
echo "✔ break.sh created. Run it with: $WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>✅ <b>Click to view</b> — answers for INC-1 to INC-4, with the exact commands</summary>

Expected: INC-1 `HTTP/1.1 200 OK` and `CapEff: 0000000000000000`; INC-2 `Up`; INC-3 `cache warmer: started` and `privileged=false`; INC-4 prints `report`. After `./break.sh reset`, also `docker volume rm ob-break-reports`.

**INC-1 — nginx with no capabilities**

`docker logs ob-break-web` shows `nginx: [emerg] chown("/var/cache/nginx/client_temp", 101) failed (1: Operation not permitted)`: the official image starts as root and needs `CHOWN`, `SETUID`, `SETGID` and `NET_BIND_SERVICE` (port 80). The smallest **safe** change is the image that needs none of them, as the lab's storefront does: unprivileged Nginx on 8080:

```bash
docker rm -f ob-break-web
docker run -d --name ob-break-web --label lab=0026-break --cap-drop ALL --security-opt no-new-privileges:true \
  -p 127.0.0.1:8099:8080 nginxinc/nginx-unprivileged:1.28-alpine
sleep 2; curl -sI http://127.0.0.1:8099 | head -1
docker exec ob-break-web sh -c 'grep CapEff /proc/1/status'
```

**INC-2 — the VPN agent really needs network admin**

The log says `vpn-agent: cannot configure network: permission denied`: changing an interface needs `NET_ADMIN`. Add exactly that one:

```bash
docker rm -f ob-break-vpn
docker run -d --name ob-break-vpn --label lab=0026-break --cap-drop ALL --cap-add NET_ADMIN --security-opt no-new-privileges:true \
  nginx:1.30-alpine sh -c 'ip link set lo mtu 1400 || { echo "vpn-agent: cannot configure network: permission denied" >&2; exit 1; }; sleep 3600'
sleep 2; docker ps --filter name=ob-break-vpn --format '{{.Names}}: {{.Status}}'
```

**INC-3 — --privileged for a job that needs nothing**

The cache warmer only prints and sleeps: it needs **no** capability. `--privileged` gives every capability, all devices and turns off seccomp and AppArmor — a container escape away from the host. Remove it all:

```bash
docker rm -f ob-break-cache
docker run -d --name ob-break-cache --label lab=0026-break --cap-drop ALL --security-opt no-new-privileges:true \
  nginx:1.30-alpine sh -c 'echo "cache warmer: started"; sleep 3600'
sleep 2; docker logs ob-break-cache
docker inspect ob-break-cache --format 'privileged={{.HostConfig.Privileged}}'
```

**INC-4 — a read-only root filesystem still needs one writable path**

The log says `reporter: cannot write /data/report.txt`: `--read-only` makes the whole root filesystem read-only. Keep it, and give only `/data` a writable **volume** (reports should outlive the container):

```bash
docker rm -f ob-break-report
docker run -d --name ob-break-report --label lab=0026-break --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  -v ob-break-reports:/data nginx:1.30-alpine sh -c 'echo report > /data/report.txt || { echo "reporter: cannot write /data/report.txt" >&2; exit 1; }; sleep 3600'
sleep 2; docker exec ob-break-report cat /data/report.txt
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>incidents.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0026/incidents.md <<'EOF'
# Incidents — lab 0026

## INC-1 — ob-break-web dies with --cap-drop ALL
Symptom: docker logs: nginx [emerg] chown("/var/cache/nginx/client_temp", 101) failed (1: Operation not permitted)
Cause: the official nginx image starts as root and needs CHOWN, SETUID, SETGID and NET_BIND_SERVICE to prepare its cache folders, switch workers to the nginx user and bind port 80
Fix: switched to nginxinc/nginx-unprivileged:1.28-alpine on port 8080 with --cap-drop ALL (127.0.0.1:8099 -> 8080), CapEff 0; the cap-add of those four would also work but grants more
Prevent: prefer images that run as non-root on high ports, so cap-drop ALL just works

## INC-2 — ob-break-vpn exits
Symptom: docker logs: vpn-agent: cannot configure network: permission denied
Cause: changing an interface (ip link set lo mtu) needs CAP_NET_ADMIN, which --cap-drop ALL removed (it is not even in Docker's default set)
Fix: --cap-drop ALL --cap-add NET_ADMIN and no-new-privileges; the container stays Up
Prevent: add back exactly one named capability, never --privileged

## INC-3 — --privileged for the cache warmer
Symptom: ob-break-cache ran with --privileged and seccomp=unconfined; a developer said it fixed it
Cause: the job only prints and sleeps and needs no capability; --privileged grants all capabilities and devices and disables seccomp, an easy path to the host
Fix: recreated with --cap-drop ALL and no-new-privileges; it logs cache warmer: started and Privileged=false
Prevent: the audit script and docker-bench flag privileged containers; block them in review

## INC-4 — ob-break-report cannot write /data
Symptom: docker logs: reporter: cannot write /data/report.txt
Cause: --read-only makes the whole root filesystem read-only, including /data
Fix: kept --read-only and mounted a named volume ob-break-reports at /data; cat /data/report.txt prints report
Prevent: with a read-only root, list each writable path explicitly: a volume for data, a tmpfs for scratch
EOF
grep -c '^## INC-' ~/codekerdos/labs/0026/incidents.md
```

The last command must print `4`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# 0026 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0026}"; APP="${APP:-$WORK/orbit-bazaar}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
cd "$APP" || exit 1
S() { docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml "$@"; }
cid() { S ps -q "$1" | head -1; }
ins() { docker inspect --format "$2" "$(cid "$1")" 2>/dev/null; }
c_running(){ [ "$(S ps --format '{{.Service}} {{.Status}}' | grep -c 'healthy')" -ge 6 ]; }
c_caps()   { for s in catalog-api orders-api notifier-worker storefront; do [ "$(docker exec "$(cid $s)" sh -c 'grep CapEff /proc/1/status | cut -f2')" = "0000000000000000" ] || return 1; done; }
c_users()  { for s in catalog-api orders-api notifier-worker storefront; do [ "$(docker exec "$(cid $s)" id -u)" != "0" ] || return 1; done; }
c_nnp()    { for s in catalog-api orders-api notifier-worker storefront postgres redis; do ins $s '{{json .HostConfig.SecurityOpt}}' | grep -q no-new-privileges || return 1; done; }
c_ro()     { for s in catalog-api orders-api notifier-worker storefront; do [ "$(ins $s '{{.HostConfig.ReadonlyRootfs}}')" = "true" ] || return 1; done; }
c_front()  { ins storefront '{{.Config.Image}}' | grep -q 'storefront:1.3.0' && curl -fs http://localhost:9080/healthz | grep -q ok; }
c_flow()   { ph="+91-98450-$(date +%M%S)7"; curl -fs -X POST http://localhost:9080/api/orders/orders -H 'Content-Type: application/json' -d "{\"sku\":\"OB-MILLET-BOX\",\"qty\":1,\"phone\":\"$ph\"}" | grep -q '"eventPublished":true' && sleep 4 && S logs notifier-worker | grep -q "SMS to $ph"; }
c_audit()  { [ -x "$WORK/audit-containers.sh" ] && ! "$WORK/audit-containers.sh" | grep -E 'orbit-bazaar-prod-(catalog-api|orders-api|notifier-worker|storefront)' | grep -qE ' (HIGH|MED) '; }
c_bench()  { [ -s "$WORK/bench.txt" ] && grep -qE '\[(WARN|PASS)\]' "$WORK/bench.txt"; }
c_noprv()  { ! docker ps -q | xargs -r docker inspect --format '{{.HostConfig.Privileged}}' | grep -q true; }
c_docs()   { [ -s "$WORK/capabilities.md" ] && f="$WORK/incidents.md" && [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 0026 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 10 "Hardened prod stack running and healthy"            "Step 8" c_running
check 15 "No capabilities in the four app containers"          "cap_drop: [ALL]" c_caps
check 10 "App containers run as non-root users"                "user: … / USER in the image" c_users
check 10 "no-new-privileges on all six services"               "security_opt" c_nnp
check 5  "App root filesystems read-only"                      "read_only: true" c_ro
check 10 "Storefront 1.3.0 (unprivileged) on 9080"             "Steps 7–8" c_front
check 15 "Order flow still works"                              "Step 9" c_flow
check 10 "Audit: no HIGH/MED for the app services"             "Step 9" c_audit
check 5  "🚀 docker-bench-security report saved"                  "Step 10" c_bench
check 5  "No privileged containers running anywhere"           "./break.sh reset" c_noprv
check 5  "capabilities.md and incidents.md written"            "Parts A and Break it & Fix it" c_docs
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
| Hardened stack: running, no caps, non-root, no-new-privileges, read-only | 50 |
| Unprivileged storefront and a working order flow | 25 |
| Audit, benchmark, no privileged containers, write-ups | 25 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `capabilities.md`, `audit-findings.txt`, `audit-after.txt`, `bench.txt`,
`incidents.md`, and the Step 9 loop output in `evidence.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>evidence.md</code> with the Step 9 loop output (paste the whole block into your terminal)</summary>

```bash
export WORK=~/codekerdos/labs/0026
{
echo "# Lab 0026 — evidence"; echo; echo "## Step 9 loop"; echo '```text'
for c in catalog-api orders-api notifier-worker storefront; do
  id=$($S ps -q "$c")
  printf '%-16s user=%-12s capeff=%s nnp=%s ro=%s\n' "$c" \
    "$(docker exec "$id" id -u)" "$(docker exec "$id" sh -c 'grep CapEff /proc/1/status | cut -f2')" \
    "$(docker inspect "$id" --format '{{json .HostConfig.SecurityOpt}}' | grep -c no-new-privileges)" \
    "$(docker inspect "$id" --format '{{.HostConfig.ReadonlyRootfs}}')"
done
echo '```'
} > "$WORK/evidence.md"
cat "$WORK/evidence.md"
```

`$S` is the Compose command you set earlier in the lab; run the block in the same terminal.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~25 min)

### E1 — User Namespace Remapping

```bash
echo '{ "userns-remap": "default" }' | sudo tee /etc/docker/daemon.userns.json
sudo dockerd --validate --config-file /etc/docker/daemon.userns.json
```

With `"userns-remap": "default"` in `/etc/docker/daemon.json`, root (uid 0) **inside** every container is
mapped to an unprivileged range on the host (e.g. 100000+). A container escape lands as a nobody.
Trade-offs: images and volumes are stored separately per mapping, bind-mount permissions change, and some
features (host network, privileged) are disabled. Merge the key into your real `daemon.json` only on a
test machine, restart Docker, and compare `ps -o user` on the host for a container process.

### E2 — Rootless Docker

```bash
sudo apt install -y uidmap docker-ce-rootless-extras
dockerd-rootless-setuptool.sh install
```

Rootless mode runs the **whole daemon** as your user, so even the Docker socket is not root-equivalent.
Limits: no privileged ports below 1024 without extra setup, some network and storage drivers missing,
cgroup limits need systemd delegation. Discuss: which Orbit Bazaar hosts would you run rootless (CI
runners? developer laptops? production?) and why.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| catalog-api restarts; logs: `Permission denied: '/run/secrets/db_url'` | The container user cannot read the secret file | `HOST_UID`/`HOST_GID` in `prod.env` must be **your** `id -u` / `id -g`, and the file mode `600` owned by you |
| storefront exits: `bind() to 0.0.0.0:80 failed (13: Permission denied)` | `listen 80` with an unprivileged image | Step 7: `listen 8080`, and publish `…:9080:8080` |
| storefront `unhealthy` | The health check still calls port 80 | Step 7 third `sed` |
| `required variable HOST_UID is missing a value` | `prod.env` lacks the two lines | Re-run the `printf … >> prod.env` line |
| `docker:cli` exits with `permission denied … docker.sock` | Expected on hosts with rootless Docker | Use the default (rootful) engine for this demo |
| docker-bench-security: `sh: …: not found` or very slow | Missing tools, or many containers | Run with `-c container_runtime` as shown; install `auditd` is **not** needed for section 5 |
| Part C prints `euid 65534` both times | The base image changed and `python3` is no longer a regular file | `readlink -f` is already used; check `ls -l /usr/local/bin/helper` shows `-rwsr-xr-x` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the hardened files (`compose.secure.yaml`, `prod.env`) — Sessions 15–16 deploys them.

```bash
./break.sh reset
docker image rm ob/suid-demo:1 2>/dev/null
cd ~/codekerdos/labs/0026/orbit-bazaar && docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml down
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Root in a container has 14 capabilities by default — less than host root, but more than apps need.
- Drop all capabilities and add back only what a process provably needs; prefer images that need none.
- `no-new-privileges` stops setuid escalation; keep the default seccomp profile on.
- `--privileged` and the Docker socket are not "more permissions" — they are the host. Audit for them.
- Non-root users, read-only filesystems and limits complete the picture; check it with scripts and the
  CIS benchmark, not by eye.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Default for every service: non-root, `cap_drop: [ALL]`, `no-new-privileges`, read-only, limits.
- Ban `privileged`, host namespaces and the Docker socket in application stacks; grant exceptions
  explicitly, with an owner and a review date.
- Run an audit like `audit-containers.sh` on a schedule and the CIS benchmark after every host change.
- Consider user-namespace remapping or rootless Docker where workloads allow it.
- Monitor runtime behaviour (unexpected processes, outbound connections) — scanners see only images.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Custom seccomp and AppArmor profiles | Allow only the system calls an app uses | Advanced, app-specific | — |
| Runtime threat detection (Falco) | Alert on suspicious behaviour | Separate tooling | — |
| gVisor / Kata Containers | Stronger isolation with a user-space or VM kernel | Different runtimes | — |
| Pod security standards | The same ideas in Kubernetes | Kubernetes program | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Runtime privilege and Linux capabilities](https://docs.docker.com/engine/containers/run/#runtime-privilege-and-linux-capabilities)
- [Seccomp security profiles](https://docs.docker.com/engine/security/seccomp/)
- [Isolate containers with a user namespace](https://docs.docker.com/engine/security/userns-remap/)
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [docker-bench-security](https://github.com/docker/docker-bench-security) · [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [nginx-unprivileged image](https://hub.docker.com/r/nginxinc/nginx-unprivileged)

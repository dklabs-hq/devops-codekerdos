# 0027 — Registries: a Private Registry, AWS ECR and Signed Images

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 14 · Registries, ECR & Signing | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟡 Low-cost · a few cents (ECR storage for ~1 GB of images; basic scanning is free) | WSL2, Docker, `registry:3`, openssl, AWS CLI v2, Amazon ECR, Cosign |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "Which image is actually running in production — and who built it?"

Until now Orbit Bazaar pushed images to an open registry on `localhost`. Anyone could push, anyone could
pull, a tag could be overwritten, old images piled up forever, and nothing proved an image came from
the company's build. Production needs a registry that **authenticates**, **encrypts**, **scans**,
**refuses to overwrite releases**, **cleans up after itself** — and images that carry a **signature**.

| Bank | Registry | What it means |
|---|---|---|
| A vault with an armoured door and a guard who checks ID | **TLS + authentication** | Encrypted connections; only known users and machines can push or pull |
| Deposit boxes are numbered and can never be relabelled | **Immutable tags** | Once `1.3.0` is pushed it can never point to different content |
| Every deposit is X-rayed on arrival | **Scan on push** | The registry scans each new image automatically |
| Boxes unclaimed for years are cleared out by policy | **Lifecycle policy** | Old and untagged images are deleted by rules, not by hand |
| A wax seal from the sender | **Signature** (Cosign) | Cryptographic proof of who built **this exact digest** |
| Moving a certified box to the "approved" shelf without opening it | **Promotion by digest** | Production gets the exact bytes that were tested |

![Registry flow: images are built and pushed to a private TLS registry with authentication and to Amazon ECR with scan on push, immutable tags and a lifecycle policy; Cosign signs the image digest with a private key; the digest is promoted to a release tag; deployment verifies the signature with the public key before running](images/lab-07-02-registry-flow.svg)

> **🤔 Quick check — the image is signed. Does that mean it is safe?**
>
> No — it means it is **authentic**: it was signed by whoever holds the private key, and not changed
> since. Safety still comes from scanning (Sessions 11–12) and hardening (Sessions 9–10). Signing stops a
> different, unapproved or tampered image from being deployed.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/codekerdos/labs/0027` (certs, auth, keys) |
| Private registry | container `ob-registry-secure`, `registry.orbitbazaar.local:5443`, user `ci-bot` |
| AWS region | `ap-south-1` (Mumbai) — use your trainer's region if different |
| ECR repositories | `ob/catalog-api`, `ob/orders-api`, `ob/notifier-worker`, `ob/storefront` — tag `Application=orbit-bazaar` |
| Keys | `cosign.key` (private, password-protected), `cosign.pub` (public) |

### Your Scenario

The platform team at ***Orbit Bazaar*** (a fictional company) is moving images to AWS before the first
production server (Sessions 15–16). Security has one condition: production may only run **signed** images
from the company's registry.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run a registry with TLS and basic authentication, and make Docker trust a private CA
- Create ECR repositories with scan on push, immutable tags, encryption and tags, and push to them
- Read ECR scan findings, and see immutability refuse an overwrite
- Write and preview an ECR lifecycle policy
- Sign an image digest with Cosign, verify it, and detect an unsigned or tampered image
- Promote a tested digest to a release tag without rebuilding

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- Setup 00 Part F: AWS CLI v2 signed in, with permissions for ECR
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the hardened app from Lab 0026 and the images `localhost:5000/ob/*:1.3.0` (built if missing — a few minutes the first time). Run it even if you did the previous lab — it only writes inside `~/codekerdos/labs/0027`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/codekerdos/labs/0027
cat > ~/codekerdos/labs/0027/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# 0027 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/0027}"; APP="$WORK/orbit-bazaar"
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
      - "127.0.0.1:9080:8080"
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
      - "127.0.0.1:8080:8080"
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
FROM nginxinc/nginx-unprivileged:1.28-alpine
ARG VERSION=dev
LABEL org.opencontainers.image.title="orbit-bazaar storefront" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${VERSION}"
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY html/ /usr/share/nginx/html/
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:8080/healthz || exit 1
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
    listen 8080;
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
sed -i '/^HOST_UID=/d; /^HOST_GID=/d' "$APP/prod.env"
printf 'HOST_UID=%s\nHOST_GID=%s\n' "$(id -u)" "$(id -g)" >> "$APP/prod.env"
ok "prod.env with your user ID $(id -u)"
# Local registry from Lab 0009 (started here if it is not running)
if ! curl -s http://localhost:5000/v2/ >/dev/null 2>&1; then
  docker start ob-registry >/dev/null 2>&1 || docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
    -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar registry:3 >/dev/null
  sleep 2
fi
curl -s http://localhost:5000/v2/ >/dev/null && ok "registry on localhost:5000"
MISSING=""
for s in catalog-api orders-api notifier-worker storefront; do docker image inspect "localhost:5000/ob/$s:1.3.0" >/dev/null 2>&1 || MISSING="$MISSING $s"; done
if [ -n "$MISSING" ]; then
  echo "  … building 1.3.0 for:$MISSING (a few minutes)"
  ( cd "$APP" && TAG=1.3.0 docker compose build -q $MISSING )
fi
( cd "$APP" && TAG=1.3.0 docker compose push -q catalog-api orders-api notifier-worker storefront )
ok "images localhost:5000/ob/*:1.3.0"
echo "READY — the starting point for Lab 0027 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/0027/start-lab.sh && ~/codekerdos/labs/0027/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 0027 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Part A  ob-registry-secure (registry:3)  https://registry.orbitbazaar.local:5443
          TLS: certs/domain.crt (own CA) → trusted via /etc/docker/certs.d/registry.orbitbazaar.local:5443/ca.crt
          auth: htpasswd (bcrypt) user ci-bot
Part B  Amazon ECR  <account>.dkr.ecr.ap-south-1.amazonaws.com/ob/<service>
          scanOnPush=true · IMMUTABLE tags · AES256 encryption · tags Application/Owner
Part C  lifecycle policy: untagged > 7 days → expire · keep newest 10 images
Part D  cosign sign --key cosign.key  <repo>@sha256:…   →   cosign verify --key cosign.pub
        docker buildx imagetools create -t <repo>:release-<date>  <repo>@sha256:…   (promotion, same digest)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables

```bash
export WORK=~/codekerdos/labs/0027
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
export REG2="registry.orbitbazaar.local:5443"
mkdir -p "$WORK"/{certs,auth} && chmod 700 "$WORK" && cd "$WORK"
echo "ECR: $ECR"
```

✅ **Checkpoint:** `ECR: <12 digits>.dkr.ecr.ap-south-1.amazonaws.com`.

---

## Part A — A Private Registry With TLS and Authentication  ·  ~20 min

> 🎫 **Ticket DKR-705 · from the platform team:** "Our on-premises customers need a registry inside
> their network. It must encrypt traffic and require a login — no more anonymous `localhost:5000`."

### ⭐ Step 1 — Certificate and Password File

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout certs/domain.key -out certs/domain.crt \
  -subj "/CN=registry.orbitbazaar.local/O=Orbit Bazaar" \
  -addext "subjectAltName=DNS:registry.orbitbazaar.local"
openssl x509 -in certs/domain.crt -noout -subject -ext subjectAltName

export CI_PASS=$(openssl rand -hex 12)
docker run --rm --entrypoint htpasswd httpd:2.4-alpine -Bbn ci-bot "$CI_PASS" > auth/htpasswd
echo "$CI_PASS" > auth/ci-bot.password && chmod 600 auth/ci-bot.password certs/domain.key
cut -c1-20 auth/htpasswd
```

### ⭐ Step 2 — Start It, Trust It, Log In

```bash
docker run -d --name ob-registry-secure --restart unless-stopped -p 127.0.0.1:5443:5000 \
  -v "$WORK/certs:/certs:ro" -v "$WORK/auth:/auth:ro" -v ob-registry-secure-data:/var/lib/registry \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  -e REGISTRY_AUTH=htpasswd -e REGISTRY_AUTH_HTPASSWD_REALM="Orbit Bazaar Registry" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  --label app=orbit-bazaar registry:3

grep -q 'registry.orbitbazaar.local' /etc/hosts || echo '127.0.0.1 registry.orbitbazaar.local' | sudo tee -a /etc/hosts
sudo mkdir -p "/etc/docker/certs.d/$REG2" && sudo cp certs/domain.crt "/etc/docker/certs.d/$REG2/ca.crt"

curl -s -o /dev/null -w 'anonymous: HTTP %{http_code}\n' --cacert certs/domain.crt "https://$REG2/v2/"
curl -s -o /dev/null -w 'ci-bot:    HTTP %{http_code}\n' --cacert certs/domain.crt -u "ci-bot:$CI_PASS" "https://$REG2/v2/"
docker login "$REG2" -u ci-bot --password-stdin < auth/ci-bot.password
docker tag localhost:5000/ob/catalog-api:1.3.0 "$REG2/ob/catalog-api:1.3.0"
docker push "$REG2/ob/catalog-api:1.3.0" | tail -1
```

**🔍 What the commands do**

- `openssl req -x509` creates a self-signed certificate; Docker requires the host name in the
  **subjectAltName** (SAN), not only in the CN.
- `htpasswd -B` stores the password as a **bcrypt** hash — the only format the registry accepts.
- The registry reads its TLS and auth settings from `REGISTRY_*` environment variables (they map to its
  config file).
- Docker trusts a private CA per registry through `/etc/docker/certs.d/<host:port>/ca.crt` — no daemon
  restart needed. `/etc/hosts` makes the name resolve to your laptop.
- `docker login … --password-stdin` keeps the password out of your shell history and process list.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Certificate | Step 1 | `subject=CN=registry.orbitbazaar.local…` and `DNS:registry.orbitbazaar.local` |
| Auth | Step 2 | `anonymous: HTTP 401`, `ci-bot: HTTP 200` |
| Login + push | Step 2 | `Login Succeeded`; `1.3.0: digest: sha256:…` |

Ticket DKR-705 is done.

---

## Part B — Amazon ECR  ·  ~25 min

> 🎫 **Ticket DKR-706 · from the cloud team:** "Create ECR repositories for the four services: scan on
> push, immutable tags, encrypted, tagged for cost reports. Push release 1.3.0."

### ⭐ Step 3 — Create the Repositories

```bash
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr create-repository --region "$AWS_REGION" --repository-name "ob/$s" \
    --image-scanning-configuration scanOnPush=true \
    --image-tag-mutability IMMUTABLE \
    --encryption-configuration encryptionType=AES256 \
    --tags Key=Application,Value=orbit-bazaar Key=Owner,Value=platform \
    --query 'repository.repositoryUri' --output text
done
aws ecr describe-repositories --region "$AWS_REGION" \
  --query "repositories[?starts_with(repositoryName, 'ob/')].{Repo:repositoryName, Scan:imageScanningConfiguration.scanOnPush, Tags:imageTagMutability}" --output table
```

### ⭐ Step 4 — Log In and Push 1.3.0

```bash
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR"
for s in catalog-api orders-api notifier-worker storefront; do
  docker tag "localhost:5000/ob/$s:1.3.0" "$ECR/ob/$s:1.3.0"
  docker push "$ECR/ob/$s:1.3.0" | tail -1
done
aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api \
  --query 'imageDetails[].{Tags:join(`,`, imageTags || `[]`), Digest:imageDigest, MB:imageSizeInBytes}' --output table
```

### ⭐ Step 5 — Immutability and Scan Results

```bash
docker tag localhost:5000/ob/storefront:1.3.0 "$ECR/ob/catalog-api:1.3.0"
docker push "$ECR/ob/catalog-api:1.3.0" 2>&1 | tail -1
docker tag localhost:5000/ob/catalog-api:1.3.0 "$ECR/ob/catalog-api:1.3.0"

aws ecr wait image-scan-complete --region "$AWS_REGION" --repository-name ob/catalog-api --image-id imageTag=1.3.0
aws ecr describe-image-scan-findings --region "$AWS_REGION" --repository-name ob/catalog-api --image-id imageTag=1.3.0 \
  --query '{Status:imageScanStatus.status, Counts:imageScanFindings.findingSeverityCounts}' --output json
```

**🔍 What the commands do**

- `create-repository` sets everything at creation time: `scanOnPush`, `IMMUTABLE` tags, encryption at
  rest, and **tags** that cost reports group by.
- `get-login-password` returns a token valid for **12 hours**; `docker login` stores it. Servers use an
  IAM role and a credential helper instead (Lab 0028).
- Pushing **different** content (here the storefront image) under `catalog-api:1.3.0` is refused: the
  tag is immutable. Re-tagging back afterwards keeps your local copy correct.
- ECR's basic scanning runs automatically after each push; `wait image-scan-complete` blocks until it
  finishes, and the findings summarise by severity.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Repositories | Step 3 table | Four `ob/…` repos, `Scan True`, `IMMUTABLE` |
| Pushed | Step 4 | `1.3.0: digest: sha256:…` four times; `describe-images` shows the tag and digest |
| Different image | Step 5 push | `tag invalid: The image tag '1.3.0' already exists … cannot be overwritten because the repository is immutable` |
| Scan | Step 5 | `"Status": "COMPLETE"` and severity counts (possibly empty) |

Ticket DKR-706 is done.

---

## Part C — Lifecycle Rules  ·  ~10 min

> 🎫 **Ticket DKR-707 · from the finance team:** "Registry storage grows every month. Keep what we need
> for rollbacks, delete the rest automatically."

### ⭐ Step 6 — Write, Preview and Apply a Policy

```bash
cat > "$WORK/lifecycle.json" <<'EOF'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Remove untagged images (layers of overwritten builds) after 7 days",
      "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7 },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Keep the newest 10 images - enough to roll back several releases",
      "selection": { "tagStatus": "any", "countType": "imageCountMoreThan", "countNumber": 10 },
      "action": { "type": "expire" }
    }
  ]
}
EOF
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr put-lifecycle-policy --region "$AWS_REGION" --repository-name "ob/$s" \
    --lifecycle-policy-text "file://$WORK/lifecycle.json" --query repositoryName --output text
done
aws ecr start-lifecycle-policy-preview --region "$AWS_REGION" --repository-name ob/catalog-api --query status --output text
sleep 10
aws ecr get-lifecycle-policy-preview --region "$AWS_REGION" --repository-name ob/catalog-api \
  --query '{Status:status, WouldExpire:length(previewResults)}' --output table
```

**🔍 What the commands do:** rules are evaluated by priority. Rule 1 cleans up untagged images after a
week; rule 2 (`tagStatus: any` must be the lowest priority) keeps only the newest ten. A **preview**
shows what *would* be deleted — always preview before applying a new rule to a busy repository.

✅ **Checkpoint:** four repository names printed; the preview finishes `COMPLETE` with `WouldExpire 0`
(you have only one image). Ticket DKR-707 is done.

---

## Part D — Sign, Verify, Promote  ·  ~25 min

> 🎫 **Ticket DKR-708 · from the security team:** "Production will only run images signed by the
> platform team. Sign release 1.3.0, show that verification passes for it and fails for anything else,
> and promote it to a release tag without rebuilding."

### ⭐ Step 7 — Install Cosign and Create the Keys

```bash
COSIGN_VERSION=$(curl -s https://api.github.com/repos/sigstore/cosign/releases/latest | python3 -c 'import sys, json; print(json.load(sys.stdin)["tag_name"].lstrip("v"))')
curl -sSfL -o /tmp/cosign "https://github.com/sigstore/cosign/releases/download/v${COSIGN_VERSION}/cosign-linux-amd64"
sudo install -m 0755 /tmp/cosign /usr/local/bin/cosign && cosign version 2>&1 | grep -i gitversion

export COSIGN_PASSWORD=$(openssl rand -hex 16)
echo "$COSIGN_PASSWORD" > "$WORK/cosign.password" && chmod 600 "$WORK/cosign.password"
cd "$WORK" && cosign generate-key-pair && ls -l cosign.key cosign.pub && chmod 600 cosign.key
```

### ⭐ Step 8 — Sign the Digest and Verify

```bash
DIGEST=$(aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text)
IMAGE="$ECR/ob/catalog-api@$DIGEST"; echo "$IMAGE" | tee "$WORK/signed-image.txt"

cosign sign --yes --key cosign.key "$IMAGE"
cosign verify --key cosign.pub "$IMAGE" | python3 -m json.tool | head -12

OTHER=$(aws ecr describe-images --region "$AWS_REGION" --repository-name ob/storefront --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text)
cosign verify --key cosign.pub "$ECR/ob/storefront@$OTHER" 2>&1 | tail -1
```

### 🚀 Step 9 — Promote the Tested Digest  ·  *stretch*

```bash
REL="release-$(date +%Y%m%d)"
docker buildx imagetools create -t "$ECR/ob/catalog-api:$REL" "$IMAGE"
aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api --image-ids imageTag="$REL" --query 'imageDetails[0].imageDigest' --output text
cosign verify --key cosign.pub "$ECR/ob/catalog-api:$REL" >/dev/null && echo "release tag $REL: signature verified"
```

**🔍 What the commands do**

- Cosign signs the **digest**, never a tag: the signature says "these exact bytes were approved by the
  holder of `cosign.key`". The private key is encrypted with `COSIGN_PASSWORD`; `cosign.pub` can be
  shared with every server.
- `--yes` accepts the prompt about recording the signature in **Rekor**, Sigstore's public transparency
  log — an append-only record that a signature existed. (For images that must stay entirely private,
  companies run their own log or keep signatures registry-only; see the Architect Extension.)
- The signature is stored **in the registry**, next to the image, as an extra artifact.
- `verify` checks the signature with the public key. The storefront image was never signed: verification
  **fails** — exactly what a deploy step needs.
- `imagetools create` adds a new tag to the **same** digest without pulling or rebuilding. Because the
  signature belongs to the digest, the promoted tag verifies too.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Cosign | Step 7 | `GitVersion: v2.x` or newer; `cosign.key` (mode 600) and `cosign.pub` |
| Signed | Step 8 | `Pushing signature to: …/ob/catalog-api` |
| Verified | Step 8 | JSON with `"docker-manifest-digest": "sha256:…"` matching `$DIGEST` |
| Unsigned rejected | Step 8 last line | `Error: no signatures found` (or `no matching signatures`) |
| Promoted | Step 9 | The release tag has the **same** digest, and `signature verified` |

Ticket DKR-708 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/break.sh.tmp" <<'BREAK_SH'
#!/usr/bin/env bash
# 0027 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0027}"; REG2="${REG2:-registry.orbitbazaar.local:5443}"; B="$WORK/broken"
if [ "${1:-}" = "reset" ]; then
  [ -f "$B/ca.crt.bak" ] && sudo cp "$B/ca.crt.bak" "/etc/docker/certs.d/$REG2/ca.crt"
  rm -rf "$B"; echo "Reset done (log in to ECR again if you logged out)."; exit 0
fi
mkdir -p "$B"
sudo cp "/etc/docker/certs.d/$REG2/ca.crt" "$B/ca.crt.bak" && sudo rm "/etc/docker/certs.d/$REG2/ca.crt"
docker logout "$REG2" >/dev/null 2>&1
( cd "$B" && COSIGN_PASSWORD=other cosign generate-key-pair >/dev/null 2>&1 )
cat <<'EOF'
Four incidents:
  INC-1 "CI can't pull from our private registry any more:  docker pull registry.orbitbazaar.local:5443/ob/catalog-api:1.3.0"
  INC-2 "After fixing INC-1, the pull says something about authentication."
  INC-3 "The new deploy server verifies with broken/cosign.pub and rejects our signed image. Is the image bad?"
  INC-4 "A developer wants to 'quickly fix' catalog-api 1.3.0 in ECR by pushing a new build with the same tag. What happens, and what should they do instead?"
Write incidents.md (evidence, cause, fix). When done: ./break.sh reset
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

Run each block in your terminal (`COSIGN_PASSWORD` from Part D must still be set for INC-4). INC-1 then INC-2 end with a successful pull.

**INC-1 — x509: certificate signed by unknown authority**

`docker pull` fails with `x509: certificate signed by unknown authority`. The registry uses our own CA, and Docker trusts it only through `/etc/docker/certs.d/<registry:port>/ca.crt` — which is gone. Put it back:

```bash
export WORK=~/codekerdos/labs/0027 REG2="registry.orbitbazaar.local:5443"; cd "$WORK"
ls -l "/etc/docker/certs.d/$REG2/" 2>&1
sudo mkdir -p "/etc/docker/certs.d/$REG2" && sudo cp "$WORK/certs/domain.crt" "/etc/docker/certs.d/$REG2/ca.crt"
docker pull "$REG2/ob/catalog-api:1.3.0" 2>&1 | tail -1
```

**INC-2 — no basic auth credentials**

With TLS fixed, the pull says `no basic auth credentials` (or `unauthorized: authentication required`): Docker has no login stored for this registry any more. Log in as `ci-bot` with the password file from Step 1 (never on the command line):

```bash
export WORK=~/codekerdos/labs/0027 REG2="registry.orbitbazaar.local:5443"; cd "$WORK"
docker login "$REG2" -u ci-bot --password-stdin < "$WORK/auth/ci-bot.password"
docker pull "$REG2/ob/catalog-api:1.3.0" 2>&1 | tail -1
```

**INC-3 — the image is fine; the key is wrong**

`cosign verify --key broken/cosign.pub …` fails with `no matching signatures` / `invalid signature`. That key pair was generated by `break.sh`; our image was signed with **our** `cosign.key`. A signature only verifies with the matching public key. Verify with the team's key, and give the deploy server that key:

```bash
export WORK=~/codekerdos/labs/0027; cd "$WORK"
cosign verify --key broken/cosign.pub "$(cat signed-image.txt)" >/dev/null 2>&1 || echo "broken/cosign.pub: no matching signatures"
cosign verify --key cosign.pub "$(cat signed-image.txt)" | head -c 300; echo
sha256sum cosign.pub broken/cosign.pub
```

**INC-4 — same tag, immutable repository**

The push is refused: `tag invalid: The image tag '1.3.0' already exists in the 'ob/catalog-api' repository and cannot be overwritten because the repository is immutable.` That is the protection working: `1.3.0` must always mean the same digest (signed, scanned, possibly already running). Ship the fix as a **new version**, then scan, sign and promote it:

```bash
export WORK=~/codekerdos/labs/0027 AWS_REGION=ap-south-1; cd "$WORK"
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text); export ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
docker tag localhost:5000/ob/catalog-api:1.3.0 "$ECR/ob/catalog-api:1.3.1"      # in real life: the rebuilt image
docker push "$ECR/ob/catalog-api:1.3.1" | tail -1
D=$(aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api --image-ids imageTag=1.3.1 --query 'imageDetails[0].imageDigest' --output text)
cosign sign --yes --key cosign.key "$ECR/ob/catalog-api@$D"
cosign verify --key cosign.pub "$ECR/ob/catalog-api@$D" >/dev/null && echo "1.3.1 signed and verified"
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>incidents.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0027/incidents.md <<'EOF'
# Incidents — lab 0027

## INC-1 — CI cannot pull from the private registry
Symptom: docker pull registry.orbitbazaar.local:5443/ob/catalog-api:1.3.0 failed with x509: certificate signed by unknown authority
Cause: the registry's certificate comes from our own CA, and /etc/docker/certs.d/registry.orbitbazaar.local:5443/ca.crt had been removed, so Docker no longer trusted it
Fix: copied certs/domain.crt back to /etc/docker/certs.d/registry.orbitbazaar.local:5443/ca.crt; the TLS error is gone
Prevent: install the CA with configuration management on every host; never use insecure-registries as a fix

## INC-2 — authentication error after the TLS fix
Symptom: the pull then said no basic auth credentials
Cause: the stored login for the registry had been removed (docker logout), and the registry requires htpasswd authentication
Fix: docker login registry.orbitbazaar.local:5443 -u ci-bot --password-stdin < auth/ci-bot.password; the pull works
Prevent: CI logs in from a secret store at the start of each job; passwords never on the command line

## INC-3 — deploy server rejects the signed image
Symptom: cosign verify --key broken/cosign.pub failed with no matching signatures
Cause: broken/cosign.pub belongs to a different key pair; our image was signed with our cosign.key, so only our cosign.pub verifies it — the image is fine
Fix: cosign verify --key cosign.pub succeeds; distributed the correct public key (sha256sum differs from the wrong one) to the deploy server
Prevent: publish the trusted public key from one controlled place and pin its checksum

## INC-4 — overwrite 1.3.0 in ECR
Symptom: pushing a new build as 1.3.0 failed: the tag already exists and cannot be overwritten because the repository is immutable
Cause: the ECR repositories use IMMUTABLE tags, so a tag always points to the same digest that was scanned, signed and maybe deployed
Fix: released the fix as 1.3.1: pushed, scanned on push, signed its digest with cosign.key and verified it; deploy 1.3.1
Prevent: version numbers are cheap; keep tags immutable and deploy by digest
EOF
grep -c '^## INC-' ~/codekerdos/labs/0027/incidents.md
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
# 0027 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0027}"; AWS_REGION="${AWS_REGION:-ap-south-1}"; REG2="${REG2:-registry.orbitbazaar.local:5443}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null); ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
E() { aws ecr --region "$AWS_REGION" "$@"; }
c_tls()   { [ "$(curl -s -o /dev/null -w '%{http_code}' --cacert "$WORK/certs/domain.crt" "https://$REG2/v2/")" = "401" ] && \
            [ "$(curl -s -o /dev/null -w '%{http_code}' --cacert "$WORK/certs/domain.crt" -u "ci-bot:$(cat "$WORK/auth/ci-bot.password")" "https://$REG2/v2/ob/catalog-api/tags/list")" = "200" ]; }
c_trust() { [ -f "/etc/docker/certs.d/$REG2/ca.crt" ]; }
c_repos() { for s in catalog-api orders-api notifier-worker storefront; do
              [ "$(E describe-repositories --repository-names "ob/$s" --query 'repositories[0].[imageScanningConfiguration.scanOnPush, imageTagMutability]' --output text | tr -s "[:space:]" " " | sed "s/ $//")" = "True IMMUTABLE" ] || return 1; done; }
c_pushed(){ for s in catalog-api orders-api notifier-worker storefront; do E describe-images --repository-name "ob/$s" --image-ids imageTag=1.3.0 >/dev/null || return 1; done; }
c_scan()  { [ "$(E describe-image-scan-findings --repository-name ob/catalog-api --image-id imageTag=1.3.0 --query imageScanStatus.status --output text)" = "COMPLETE" ]; }
c_life()  { [ "$(E get-lifecycle-policy --repository-name ob/catalog-api --query lifecyclePolicyText --output text | python3 -c 'import sys,json; print(len(json.load(sys.stdin)["rules"]))')" = "2" ]; }
c_signed(){ cosign verify --key "$WORK/cosign.pub" "$(cat "$WORK/signed-image.txt")" >/dev/null 2>&1; }
c_promo() { d=$(E describe-images --repository-name ob/catalog-api --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text); \
            E describe-images --repository-name ob/catalog-api --query 'imageDetails[].[imageDigest, join(`,`, imageTags || `[]`)]' --output text | grep "$d" | grep -q 'release-'; }
c_keys()  { [ "$(stat -c %a "$WORK/cosign.key")" = "600" ] && [ -s "$WORK/cosign.pub" ]; }
c_inc()   { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 0027 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 15 "Private registry: TLS, 401 anonymous, 200 for ci-bot" "Part A" c_tls
check 5  "Docker trusts the registry CA"                       "/etc/docker/certs.d/…/ca.crt" c_trust
check 15 "Four ECR repos: scan on push + IMMUTABLE"             "Step 3" c_repos
check 10 "1.3.0 pushed to all four repos"                       "Step 4" c_pushed
check 5  "Scan of catalog-api 1.3.0 complete"                   "Step 5" c_scan
check 10 "Lifecycle policy with two rules"                      "Step 6" c_life
check 20 "catalog-api digest signed and verifiable"             "Steps 7–8" c_signed
check 10 "🚀 Digest promoted to a release-… tag"                   "Step 9" c_promo
check 5  "Private key protected (600), public key present"      "Step 7" c_keys
check 5  "incidents.md covers INC-1 to INC-4"                   "Break it & Fix it" c_inc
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
| Private registry with TLS, auth and trust | 20 |
| ECR: repositories, pushes, scan, lifecycle | 40 |
| Signing, promotion, key handling | 35 |
| Break-it write-up | 5 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, `lifecycle.json`, `cosign.pub`, `signed-image.txt`, and
`evidence.md` with the immutability error, the scan counts and the verify outputs. **Never** submit
`cosign.key`, `cosign.password`, `auth/` or `certs/domain.key`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — A Pull-Through Cache for Docker Hub

Every server pulling `postgres` and `redis` from Docker Hub hits rate limits and depends on Docker
Hub being up. ECR can cache public images on first pull:

```bash
# Docker Hub needs credentials stored in Secrets Manager with the prefix ecr-pullthroughcache/
aws secretsmanager create-secret --region "$AWS_REGION" --name ecr-pullthroughcache/docker-hub \
  --secret-string '{"username":"<your Docker Hub user>","accessToken":"<a read-only Docker Hub token>"}'
aws ecr create-pull-through-cache-rule --region "$AWS_REGION" --ecr-repository-prefix docker-hub \
  --upstream-registry-url registry-1.docker.io \
  --credential-arn "$(aws secretsmanager describe-secret --region "$AWS_REGION" --secret-id ecr-pullthroughcache/docker-hub --query ARN --output text)"
docker pull "$ECR/docker-hub/library/redis:8.2-alpine"
```

### E2 — Discuss: Key Management and Policy

Who holds `cosign.key` — a person, a CI system, a cloud KMS key (`cosign sign --key awskms://…`)? What
happens when it leaks? Compare with **keyless** signing (Sigstore with your CI's OIDC identity). Where
would the "verify before run" check live: a deploy script (Lab 0028), a host policy, or an admission
controller in Kubernetes?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `x509: certificate is not valid for any names` | The certificate has no SAN | Re-create it with `-addext "subjectAltName=DNS:…"` |
| `x509: certificate signed by unknown authority` | The CA is not in `/etc/docker/certs.d/<host:port>/ca.crt` | Copy `domain.crt` there (exact folder name with the port) |
| `no basic auth credentials` | Not logged in to that registry | `docker login` with the right host |
| `AccessDeniedException` from `aws ecr …` | Your IAM user/role lacks ECR permissions | Ask the trainer for the training policy (ECR full access in the lab account) |
| `denied: Your authorization token has expired` | The ECR token lasts 12 hours | Run the `get-login-password` line again |
| `cosign: … UNAUTHORIZED` | Cosign uses Docker's saved credentials, which expired | Log in to ECR again, then retry |
| `no matching signatures` for the signed image | Wrong public key, or a different digest | Compare the digest in `signed-image.txt`; use the matching `cosign.pub` |
| Cosign asks for a password | `COSIGN_PASSWORD` is not set in this terminal | `export COSIGN_PASSWORD=$(cat ~/codekerdos/labs/0027/cosign.password)` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep the ECR repositories, images, signatures and keys** — Sessions 15–16 deploys from them. Remove only
the private registry:

```bash
./break.sh reset
docker rm -f ob-registry-secure && docker volume rm ob-registry-secure-data
docker logout "$REG2" 2>/dev/null
```

After Lab 0029 (or if you stop the course here), delete the ECR repositories:

```bash
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr delete-repository --region "$AWS_REGION" --repository-name "ob/$s" --force --query repository.repositoryName --output text
done
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A company registry needs TLS, authentication, scanning, immutable release tags and lifecycle rules.
- Docker trusts private CAs per registry via `/etc/docker/certs.d/<host:port>/ca.crt`.
- ECR sets scan-on-push, immutability and encryption per repository; tokens last 12 hours.
- Lifecycle policies keep enough for rollbacks and delete the rest — preview first.
- Sign **digests**; verify with the public key before deploying; signatures follow the digest to any tag.
- Promote by digest instead of rebuilding: production runs exactly what was tested.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- One registry of record per environment; mirror or cache everything external.
- Release tags immutable; deploy by digest; keep N releases for rollback.
- Sign in CI with a key held in KMS (or keyless with OIDC); never on laptops.
- Verify signatures in the deploy path — Lab 0028 refuses to start unsigned images.
- Tag repositories for cost and ownership; alert on scan findings above your threshold.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| ECR enhanced scanning (Amazon Inspector) | Continuous scanning with OS + language findings | Extra cost | — |
| Cross-region / cross-account replication | Copies images automatically | Multi-account setup | Architect discussion |
| Keyless signing and attestations in CI | Sign with the pipeline's identity | CI/CD is a separate program | — |
| Harbor and other self-hosted registries | Full-featured on-prem registries | Product choice | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Deploy a registry server (TLS, auth)](https://distribution.github.io/distribution/about/deploying/)
- [Docker: verify repository client with certificates](https://docs.docker.com/engine/security/certificates/)
- [Amazon ECR user guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR image tag mutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html) · [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html) · [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [Sigstore Cosign — signing containers](https://docs.sigstore.dev/cosign/signing/signing_with_containers/)
- [`docker buildx imagetools create`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/create/)

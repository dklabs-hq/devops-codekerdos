# Assignment Level 3C — A Secure Supply Chain for Orbit Bazaar

| Level | Session | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Advanced | 14 · Registries, ECR & Signing | Lab 0026 (Session 13) · Lab 0027 (Session 14) | 3–4 hours, take-home | 🟡 Low-cost · a few cents of ECR storage | Docker, Compose, Trivy, `image-policy-check.sh`, AWS ECR, Cosign |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A **supply chain** is everything between a developer's commit and a running container: base images,
builds, scans, the registry, signatures, the deploy file and the runtime. An attacker only needs one
weak link. In this assignment you connect the controls from Sessions 9–14 into one release flow
— and close the last runtime gap.

| Part | What you prove | Points |
|---|---|---|
| **A** — Harden the data tier | You can find the *minimum* capabilities Postgres and Redis need | 20 auto |
| **B** — Release pipeline | You can script build → policy → scan → push → sign → digest-pinned deploy file, and a deploy check that refuses unsigned images | 40 auto |
| **C** — Supply-chain design | You can explain the controls, the keys and the exceptions to a security review | 40 manual |

### Your Scenario

The first production server for ***Orbit Bazaar*** (a fictional company) arrives next week (Sessions 15–16).
Security's sign-off depends on two things: the data tier must be as locked down as the apps, and no
image may reach production unless it passed the gates **and** carries the platform team's signature.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**No earlier lab or assignment is needed.** The **Start here** block creates what this assignment starts from: the hardened Orbit Bazaar app (Lab 0026) with images `localhost:5000/ob/*:1.3.0`, the policy, scan-gate and audit scripts, pinned tool versions, and Cosign with a key pair in this folder. It only writes inside `~/codekerdos/labs/assignment-3c` and is safe to run again.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it first)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-3c
cat > ~/codekerdos/labs/assignment-3c/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Assignment Level 3C — Start here. Creates everything this assignment starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3c}"; APP="$WORK/orbit-bazaar"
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
if [ -n "$MISSING" ]; then echo "  … building 1.3.0 for:$MISSING (a few minutes)"; ( cd "$APP" && TAG=1.3.0 docker compose build -q $MISSING ); fi
ok "images localhost:5000/ob/*:1.3.0"
if [ ! -s "$WORK/tool-versions.txt" ]; then
  latest() { curl -s "https://api.github.com/repos/$1/releases/latest" | python3 -c 'import sys, json; print(json.load(sys.stdin)["tag_name"].lstrip("v"))'; }
  echo "Trivy $(latest aquasecurity/trivy) · Syft $(latest anchore/syft)" > "$WORK/tool-versions.txt"
fi
ok "tool versions: $(cat "$WORK/tool-versions.txt")"
cat > "$WORK/image-policy-check.sh" <<'POLICY_EOF'
#!/usr/bin/env bash
# Orbit Bazaar image policy — run in CI before an image may be pushed.
#   ./image-policy-check.sh <image> [max size in MB, default 300]
# Exit code 0 = all rules pass, 1 = at least one rule failed, 2 = image not found.
set -u
IMG="${1:?usage: image-policy-check.sh <image> [max-size-MB]}"
MAX_MB="${2:-300}"
FAILED=0
ii() { docker image inspect --format "$1" "$IMG" 2>/dev/null; }
docker image inspect "$IMG" >/dev/null 2>&1 || { echo "image $IMG not found"; exit 2; }

USER_NAME=$(ii '{{.Config.User}}')
CMD_JSON=$(ii '{{json .Config.Cmd}}')
EP_JSON=$(ii '{{json .Config.Entrypoint}}')
SIZE_MB=$(( $(ii '{{.Size}}') / 1024 / 1024 ))
ENV_NAMES=$(ii '{{range .Config.Env}}{{println .}}{{end}}' | cut -d= -f1)

r_nonroot()  { [ -n "$USER_NAME" ] && ! echo "$USER_NAME" | grep -Eq '^(root|0)(:|$)'; }
r_health()   { [ -n "$(ii '{{if .Config.Healthcheck}}{{.Config.Healthcheck.Test}}{{end}}')" ]; }
r_execform() { ! echo "$CMD_JSON $EP_JSON" | grep -q '"/bin/sh","-c"'; }
r_labels()   { for l in title version revision; do [ -n "$(ii "{{index .Config.Labels \"org.opencontainers.image.$l\"}}" | grep -v '<no value>')" ] || return 1; done; }
r_tag()      { ! echo "$IMG" | grep -Eq '(:latest$|^[^:]+$)'; }
r_size()     { [ "$SIZE_MB" -le "$MAX_MB" ]; }
r_secrets()  { ! echo "$ENV_NAMES" | grep -Eiq '(PASSWORD|SECRET|TOKEN|API_?KEY|PRIVATE_KEY)'; }

rule() {
  if "$2" >/dev/null 2>&1; then printf '  PASS  %s\n' "$1"; else printf '  FAIL  %s\n' "$1"; FAILED=1; fi
}
echo "Image policy check: $IMG"
rule "P1 runs as a non-root user (USER=${USER_NAME:-<empty = root>})" r_nonroot
rule "P2 has a HEALTHCHECK"                                            r_health
rule "P3 CMD/ENTRYPOINT use exec form (no /bin/sh -c wrapper)"         r_execform
rule "P4 has OCI labels title, version and revision"                   r_labels
rule "P5 is tagged with a version, not latest"                         r_tag
rule "P6 is at most ${MAX_MB} MB (is ${SIZE_MB} MB)"                   r_size
rule "P7 has no secret-looking environment variables"                  r_secrets
if [ "$FAILED" -eq 0 ]; then echo "RESULT: PASS"; else echo "RESULT: FAIL"; fi
exit "$FAILED"
POLICY_EOF
chmod +x "$WORK/image-policy-check.sh" 2>/dev/null || true
ok "image-policy-check.sh"
cat > "$WORK/scan-gate.sh" <<'GATE_EOF'
#!/usr/bin/env bash
# Orbit Bazaar release gate: fail if the image has any CRITICAL vulnerability that has a fix.
#   ./scan-gate.sh <image>      (needs TRIVY_VERSION; writes <image tag>.tar next to the script)
set -u
IMG="${1:?usage: scan-gate.sh <image>}"; DIR="$(cd "$(dirname "$0")" && pwd)"
TAR="$DIR/gate-$(echo "$IMG" | tr '/:' '__').tar"
docker save "$IMG" -o "$TAR" || exit 2
docker run --rm -v trivy-cache:/root/.cache/ -v "$DIR":/work "aquasec/trivy:${TRIVY_VERSION:?set TRIVY_VERSION}" \
  image --input "/work/$(basename "$TAR")" --scanners vuln --severity CRITICAL --ignore-unfixed \
  --ignorefile /work/.trivyignore --exit-code 1 --quiet --format table
RC=$?; rm -f "$TAR"
if [ "$RC" -eq 0 ]; then echo "GATE: PASS — $IMG has no fixable CRITICAL vulnerabilities"; else echo "GATE: FAIL — $IMG (trivy exit $RC)"; fi
exit "$RC"
GATE_EOF
chmod +x "$WORK/scan-gate.sh" 2>/dev/null || true
ok "scan-gate.sh"
touch "$WORK/.trivyignore"
cat > "$WORK/audit-containers.sh" <<'AUDIT_EOF'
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
AUDIT_EOF
chmod +x "$WORK/audit-containers.sh" 2>/dev/null || true
ok "audit-containers.sh"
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
echo "READY — the starting point for Assignment Level 3C is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/assignment-3c/start-lab.sh && ~/codekerdos/labs/assignment-3c/start-lab.sh
```

</details>


```bash
export WORK=~/codekerdos/labs/assignment-3c
export APP="$WORK/orbit-bazaar"
export AWS_REGION=ap-south-1
export ECR="$(aws sts get-caller-identity --query Account --output text).dkr.ecr.$AWS_REGION.amazonaws.com"
mkdir -p "$WORK" && cd "$WORK"
touch "$WORK/.trivyignore"   # scan-gate.sh reads an ignore file next to itself
export TRIVY_VERSION=$(grep -oE 'Trivy [0-9.]+' $WORK/tool-versions.txt | cut -d' ' -f2)
export COSIGN_PASSWORD=$(cat "$WORK/cosign.password")
ls "$WORK"; aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR"
```

✅ **Checkpoint:** `cosign.pub`, the three scripts, and `Login Succeeded`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — Harden the Data Tier

> 🎫 **Ticket DKR-710 · from the security team:** "Postgres and Redis still keep Docker's 14 default
> capabilities. Drop them all and add back only what each one proves it needs."

| # | Requirement |
|---|---|
| A1 | In `~/codekerdos/labs/assignment-3c/orbit-bazaar/compose.secure.yaml`, `postgres` and `redis` get `cap_drop: [ALL]`, `no-new-privileges`, and the **smallest** `cap_add` list that lets each start and stay healthy |
| A2 | Find the list by experiment: start with none, read `docker compose logs`, add one capability at a time. Record each attempt in `data-tier-caps.md` (capability added → error that remained) |
| A3 | The hardened prod stack (`-f compose.yaml -f compose.prod.yaml -f compose.secure.yaml`) runs with all six services healthy and orders flowing |
| A4 | `audit-containers.sh` shows no `HIGH` finding for any `orbit-bazaar-prod` container; save it as `audit.txt` |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- The official images start as root, fix ownership of their data folder, then switch to their own
  user. Think about which capabilities "change file owner", "set user ID" and "set group ID" are.
- Test on a **fresh** volume too (`down -v` on a throw-away project name): first-time initialization
  needs more than a restart of an existing database.
- `docker compose … logs postgres` after each try; `Operation not permitted` names the failing step.
- Postgres reads `POSTGRES_PASSWORD_FILE` **as root, before** it switches user — and that file is yours
  with mode 600. Which capability lets root read a file it does not own?

</details>

---

## Part B — The Release Pipeline

> 🎫 **Ticket DKR-711 · from the platform lead:** "Write `release.sh <version>` so that a release is one
> command — and `deploy-check.sh` so that the server refuses anything unsigned."

### `release.sh <version>` must, in this order, stop at the first failure

| # | Step | Tool |
|---|---|---|
| B1 | Build the four app images with `TAG=<version>` | `docker compose build` |
| B2 | Run the image policy on each (`image-policy-check.sh`, 300 MB limit). If an image fails a rule, **fix the Dockerfile** (for example add the missing `org.opencontainers.image.revision` label from a build argument) — never weaken the policy | Lab 0023 |
| B3 | Run the scan gate on each (`scan-gate.sh`) | Lab 0024 |
| B4 | Tag and push each to `$ECR/ob/<service>:<version>` | Lab 0027 |
| B5 | Sign each pushed **digest** with `cosign sign --key "$WORK/cosign.key"` | Lab 0027 |
| B6 | Write `compose.digests.yaml`: for each service `image: $ECR/ob/<service>:<version>@sha256:…` | Session 7 |

### `deploy-check.sh <compose.digests.yaml>` must

| # | Behaviour |
|---|---|
| B7 | For every `image:` line, run `cosign verify --key cosign.pub` on the image reference |
| B8 | Print one line per image (`VERIFIED` / `REJECTED`) and exit **non-zero** if any image is rejected or not pinned by digest |

Run it for real: `./release.sh 1.4.0`, then `./deploy-check.sh compose.digests.yaml`.

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Start the script with `set -euo pipefail` — every failing command then stops the release.
- Build straight to the ECR names: `REGISTRY=$ECR/ob TAG=$1 docker compose build` (the dev override has
  the `build:` sections). Pass a revision with a build argument, e.g. `git rev-parse --short HEAD` or
  `date +%Y%m%d%H%M` if the folder is not a Git repository.
- The digest after a push: `aws ecr describe-images --repository-name ob/<s> --image-ids imageTag=<v> --query 'imageDetails[0].imageDigest' --output text`
- `grep -oE '[^ ]+@sha256:[0-9a-f]{64}' compose.digests.yaml` extracts the references.
- Test the failure paths: copy `compose.digests.yaml`, (1) change one digest to a digest that was never
  signed, (2) delete `@sha256:…` from one line — `deploy-check.sh` must refuse both.

</details>

---

## Part C — `supply-chain.md`

For a security review board, in at most two pages:

1. **The flow** — a diagram from commit to running container, naming every control
2. **What each control stops** — a table: control · attack or mistake it prevents · what it does *not* prevent
3. **Keys** — where `cosign.key` should live in production, who can use it, rotation, what to do if it leaks
4. **Exceptions** — how a team gets an exception (e.g. an image that must keep a capability), who approves, when it expires
5. **Gaps** — two weaknesses that remain in this design and how you would close them

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment Level 3C — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3c}"; APP="${APP:-$WORK/orbit-bazaar}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
ECR="$(aws sts get-caller-identity --query Account --output text 2>/dev/null).dkr.ecr.$AWS_REGION.amazonaws.com"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
cd "$APP" || exit 1
S() { docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml "$@"; }
ALLOWED="CHOWN DAC_OVERRIDE FOWNER SETGID SETUID"
a_caps() { S config --format json | python3 -c 'import sys,json
s=json.load(sys.stdin)["services"]; allowed=set(sys.argv[1].split())
ok=True
for n in ("postgres","redis"):
    d=s[n]; ok &= "ALL" in d.get("cap_drop",[]) and set(d.get("cap_add",[])) <= allowed and any("no-new-privileges" in o for o in d.get("security_opt",[]))
sys.exit(0 if ok else 1)' "$ALLOWED"; }
a_small(){ S config --format json | python3 -c 'import sys,json; s=json.load(sys.stdin)["services"]; sys.exit(0 if len(s["postgres"].get("cap_add",[]))<=5 and len(s["redis"].get("cap_add",[]))<=3 else 1)'; }
a_health(){ [ "$(S ps --format '{{.Status}}' | grep -c healthy)" -ge 6 ] && curl -fs http://localhost:9080/api/catalog/products | grep -q postgres; }
a_audit(){ ! "$WORK/audit-containers.sh" | grep 'orbit-bazaar-prod' | grep -q ' HIGH '; }
b_script(){ [ -x "$WORK/release.sh" ] && [ -x "$WORK/deploy-check.sh" ] && grep -q 'pipefail' "$WORK/release.sh"; }
b_ecr()  { for s in catalog-api orders-api notifier-worker storefront; do aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.4.0 >/dev/null 2>&1 || return 1; done; }
b_signed(){ for s in catalog-api orders-api notifier-worker storefront; do
    d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.4.0 --query 'imageDetails[0].imageDigest' --output text)
    cosign verify --key "$WORK/cosign.pub" "$ECR/ob/$s@$d" >/dev/null 2>&1 || return 1; done; }
b_digests(){ f="$WORK/compose.digests.yaml"; [ -s "$f" ] && for s in catalog-api orders-api notifier-worker storefront; do
    d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.4.0 --query 'imageDetails[0].imageDigest' --output text)
    grep -q "$ECR/ob/$s:1.4.0@$d" "$f" || return 1; done; }
b_check(){ f="$WORK/compose.digests.yaml"; "$WORK/deploy-check.sh" "$f" >/dev/null 2>&1 || return 1
    t1=$(mktemp); t2=$(mktemp)
    sed -E "s#(ob/storefront:1\.4\.0@sha256:)[0-9a-f]{64}#\1$(printf 'a%.0s' $(seq 64))#" "$f" > "$t1"   # unknown digest
    sed -E "s#(ob/storefront:1\.4\.0)@sha256:[0-9a-f]{64}#\1#" "$f" > "$t2"                          # tag only, no digest
    r=0; "$WORK/deploy-check.sh" "$t1" >/dev/null 2>&1 && r=1; "$WORK/deploy-check.sh" "$t2" >/dev/null 2>&1 && r=1
    rm -f "$t1" "$t2"; return $r; }

line "Assignment Level 3C · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — data tier"
check 8  "postgres/redis: cap_drop ALL, small allowed cap_add, nnp" "A1" a_caps
check 4  "cap_add lists are minimal (≤5 / ≤3)"                     "A2" a_small
check 4  "Hardened prod stack healthy and serving"                  "A3" a_health
check 4  "No HIGH audit findings in orbit-bazaar-prod"              "A4" a_audit
line "Part B — release pipeline"
check 5  "release.sh (with pipefail) and deploy-check.sh exist"     "B1–B8" b_script
check 10 "1.4.0 of all four images in ECR"                          "./release.sh 1.4.0" b_ecr
check 10 "All four 1.4.0 digests carry a valid signature"           "B5" b_signed
check 8  "compose.digests.yaml pins the 1.4.0 digests"              "B6" b_digests
check 7  "deploy-check passes the real file, rejects a tampered one" "B7, B8" b_check
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40)"
for f in data-tier-caps.md supply-chain.md audit.txt; do [ -s "$WORK/$f" ] && line "📄 $f found" || line "📄 $f MISSING"; done
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$WORK/assignment-result.txt"; echo "Saved to $WORK/assignment-result.txt"
VERIFY_SH
mv "$WORK/verify.sh.tmp" "$WORK/verify.sh" && chmod +x "$WORK/verify.sh"
echo "✔ verify.sh created. Run it with: $WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks when |
|---|---|---|
| **Part A — automatic checks** | 20 | All Part A lines ✅ |
| **Part B — automatic checks** | 40 | All Part B lines ✅ |
| **data-tier-caps.md** | 10 | The experiment is recorded step by step, with the error that justified each capability |
| **supply-chain.md** | 30 | A clear flow diagram (6); an honest control table including what each does *not* stop (10); a realistic key-management answer (6); an exceptions process (4); two real gaps with fixes (4) |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt`, `release.sh`, `deploy-check.sh`, `compose.digests.yaml`, `compose.secure.yaml`,
`data-tier-caps.md`, `audit.txt`, `supply-chain.md`. **Never** submit `cosign.key` or passwords.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Postgres: `chown: … Operation not permitted` on start | `CHOWN` missing for first-time setup | Add it and test again on a fresh volume |
| Postgres: `su-exec: setgroups: Operation not permitted` | `SETGID`/`SETUID` missing | The entrypoint switches users — it needs both |
| `release.sh` stops at the policy step for postgres/redis | The policy is for **your** images only | Run B2/B3 for the four app services, not public images |
| ECR push: `tag invalid … immutable` | `1.4.0` already pushed with different content | A release number is used once: fix, then release `1.4.1` |
| `cosign sign` asks for a password | `COSIGN_PASSWORD` not exported | Before You Start sets it |
| `deploy-check.sh` passes the tampered file | It checks the tag, not the digest, or ignores errors | Verify the full `name:tag@sha256:…` reference and track a failure flag |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

Keep the ECR images and `compose.digests.yaml` — Lab 0028 deploys them.

```bash
cd ~/codekerdos/labs/assignment-3c/orbit-bazaar && docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml down
```

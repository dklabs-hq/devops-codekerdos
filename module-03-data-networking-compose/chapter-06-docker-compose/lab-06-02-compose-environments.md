# Lab 06-02 — Compose for Real Environments: Dev, Prod, Profiles and Releases

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | 6 · Docker Compose | L12 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Compose v2+, `ob-registry` (Lab 02-01), `adminer` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: one file, two very different needs

Developers want to change code and see it running in seconds, call APIs directly, and open a database
UI. Production wants the opposite: no source code mounted, no debug ports, images pulled from the
registry by exact version, resource limits, rotated logs — and a one-command rollback. Copying
`compose.yaml` into two diverging files ends with "works in dev, breaks in prod". The answer is **one
base file plus small, explicit differences**.

| Restaurant | Compose | What it means |
|---|---|---|
| The standard recipe, the same in every branch | `compose.yaml` (**base**) | Services, networks, volumes, secrets, health checks, start order |
| The test kitchen's notes: taste as you go, extra burners | `compose.override.yaml` (**dev**) | Build from source, live sync, debug ports, admin tools — loaded **automatically** |
| The branch manual: portion sizes, hygiene rules | `compose.prod.yaml` (**prod**) | Limits, log rotation, pinned images, production port — loaded **only when named** |
| Today's menu card with prices | `.env` / `prod.env` | Variables: which version (`TAG`), from which registry |
| Equipment you take out only when needed | **Profiles** | Services such as `adminer` that start only with `--profile tools` |
| Opening a second counter at lunchtime | **Scaling** (`--scale notifier-worker=3`) | Several replicas of a stateless worker |

![How the files combine: compose.yaml is the base; in development docker compose automatically adds compose.override.yaml (build, watch, debug port, tools profile); in production you name compose.prod.yaml explicitly (limits, logging, port 9080 with !override, pull by tag) with prod.env; both run side by side as separate projects](images/lab-06-02-environments.svg)

> **🤔 Quick check — production runs `docker compose up -d` in a folder that contains
> `compose.override.yaml`. What happens?**
>
> Compose loads the override **automatically**: production gets source builds, debug ports and dev
> settings. That is why production commands always name their files with `-f`, and why it is safer
> if the deployed folder contains no override file at all (Chapter 8 ships only what production needs).

### Naming

| Resource | Name |
|---|---|
| Project root | `~/labs/lab-06-02/orbit-bazaar` — `compose.yaml`, `compose.override.yaml`, `compose.prod.yaml`, `.env`, `prod.env` |
| Lab folder | `~/labs/lab-06-02` |
| Projects | `orbit-bazaar` (dev, port 8080, plus 8000 and 8081 for tools) · `orbit-bazaar-prod` (port 9080) |
| Images | `localhost:5000/ob/<service>:<TAG>` — `dev` locally, `1.2.0` / `1.2.1` as releases |

### Your Scenario

At ***Orbit Bazaar*** (a fictional company) the stack now runs from one file. This week you make it
serve developers **and** a production-like environment, release version 1.2.0, ship 1.2.1, and roll
back — all from the same repository.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Split a stack into a base file, an automatic dev override, and an explicit production file
- Use variables with `.env` / `--env-file`, including **required** variables (`${TAG:?…}`)
- Reuse settings with extension fields (`x-…`) and YAML anchors, and replace lists with `!override`
- Develop with `docker compose watch` (live sync + restart)
- Use profiles for optional tools, and scale a stateless worker
- Build, push, deploy, upgrade and roll back a release by changing one variable

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the finished app from Lab 06-01 (`compose.yaml`, the four services, secrets) and the local registry; old `orbit-bazaar` / `orbit-bazaar-prod` projects are removed so the databases start fresh. Run it even if you did the previous lab — it only writes inside `~/labs/lab-06-02`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/labs/lab-06-02
cat > ~/labs/lab-06-02/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Lab 06-02 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/labs/lab-06-02}"; APP="$WORK/orbit-bazaar"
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
cat > "$APP/compose.yaml" <<'OB_EOF'
# Orbit Bazaar — the whole stack in one file.   docker compose up -d
name: orbit-bazaar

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
    image: redis:7.4-alpine
    command: ["redis-server", "--save", "", "--appendonly", "no"]
    networks: [data]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped

  catalog-api:
    build:
      context: ./catalog-api
      args:
        APP_VERSION: "1.1.1"
    image: orbitbazaar/catalog-api:1.1.1
    environment:
      DATABASE_URL_FILE: /run/secrets/db_url
    secrets: [db_url]
    networks: [app, data]
    depends_on:
      postgres:
        condition: service_healthy
    read_only: true
    tmpfs: [/tmp]
    restart: unless-stopped

  orders-api:
    build:
      context: ./orders-api
      args:
        APP_VERSION: "1.1.0"
    image: orbitbazaar/orders-api:1.1.0
    environment:
      REDIS_HOST: redis
    networks: [app, data]
    depends_on:
      redis:
        condition: service_healthy
    read_only: true
    tmpfs: [/tmp]
    restart: unless-stopped

  notifier-worker:
    build:
      context: ./notifier-worker
      args:
        VERSION: "1.1.0"
    image: orbitbazaar/notifier-worker:1.1.0
    environment:
      REDIS_URL: redis://redis:6379
    networks: [data]
    depends_on:
      redis:
        condition: service_healthy
    read_only: true
    tmpfs: [/tmp]
    restart: unless-stopped

  storefront:
    build:
      context: ./storefront
      args:
        VERSION: "1.1.0"
    image: orbitbazaar/storefront:1.1.0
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
FROM node:22-alpine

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
cat > "$APP/storefront/Dockerfile" <<'OB_EOF'
FROM nginx:1.28-alpine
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
  <header><h1>Orbit Bazaar</h1><div>Local sellers, delivered across Bengaluru</div></header>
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
# Local registry from Lab 02-01 (started here if it is not running)
if ! curl -s http://localhost:5000/v2/ >/dev/null 2>&1; then
  docker start ob-registry >/dev/null 2>&1 || docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
    -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar registry:3 >/dev/null
  sleep 2
fi
curl -s http://localhost:5000/v2/ >/dev/null && ok "registry on localhost:5000"
echo "READY — the starting point for Lab 06-02 is in $WORK"
START_SH
chmod +x ~/labs/lab-06-02/start-lab.sh && ~/labs/lab-06-02/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 06-02 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
~/labs/lab-06-02/orbit-bazaar/
├── compose.yaml            base: images ${REGISTRY}/<svc>:${TAG}, networks, volume, secrets, health, order
├── compose.override.yaml   dev only (automatic): build:, watch, catalog :8000, adminer (profile tools)
├── compose.prod.yaml       prod only (explicit): limits, log rotation, storefront !override → :9080
├── .env                    TAG=dev        REGISTRY=localhost:5000/ob
└── prod.env                TAG=1.2.0      REGISTRY=localhost:5000/ob

Dev:   docker compose up -d --build                                  → project orbit-bazaar      :8080
Build: TAG=1.2.0 docker compose build && TAG=1.2.0 docker compose push → localhost:5000/ob/*:1.2.0
Prod:  docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d   :9080
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables

```bash
export WORK=~/labs/lab-06-02
export APP=~/labs/lab-06-02/orbit-bazaar
mkdir -p "$WORK" && cd "$APP"
docker compose down            # stop the Lab 06-01 stack; the volume and its data stay
cp compose.yaml "$WORK/compose.lab-06-01.yaml"
```

✅ **Checkpoint:** the 06-01 stack is removed (`docker compose ls` no longer shows it as running);
a copy of its file is saved.

---

## Part A — Base + Development Override  ·  ~25 min

> 🎫 **Ticket DKR-605 · from the developers:** "We want to change catalog code and see it in seconds,
> call the API directly, and have a database UI — without any of that ever reaching production."

### ⭐ Step 1 — Write the Three Files and the Variables

<details>
<summary>👉 <b>Click to view</b> — create <code>compose.yaml</code> (the base — replaces the Lab 06-01 file)</summary>

```bash
cat > "$APP/compose.yaml" <<'EOF'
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
    image: redis:7.4-alpine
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
EOF
```

</details>

<details>
<summary>👉 <b>Click to view</b> — create <code>compose.override.yaml</code> (development)</summary>

```bash
cat > "$APP/compose.override.yaml" <<'EOF'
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
EOF
```

</details>

<details>
<summary>👉 <b>Click to view</b> — create <code>compose.prod.yaml</code> (production)</summary>

```bash
cat > "$APP/compose.prod.yaml" <<'EOF'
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
EOF
```

</details>

```bash
printf 'TAG=dev\nREGISTRY=localhost:5000/ob\n' > "$APP/.env"
printf 'TAG=1.2.0\nREGISTRY=localhost:5000/ob\n' > "$APP/prod.env"
cd "$APP" && docker compose config --quiet && echo "dev config valid"
```

**🔍 What is new in these files**

| Feature | Where | What it does |
|---|---|---|
| `${TAG:?set TAG}` | base `image:` | Required variable: Compose **refuses** to run if `TAG` is missing, instead of silently using an empty tag |
| `.env` | project folder | Read automatically for variable substitution; `--env-file` picks another file |
| `x-app-defaults: &app-defaults` + `<<: *app-defaults` | base | An **extension field** (ignored by Compose) holding shared settings, merged into each app service with a YAML **anchor** |
| `build:` only in the override | dev | Developers build; production only pulls images |
| `develop.watch` | dev | `sync+restart`: copy changed files into the container and restart it; `rebuild` when dependencies change |
| `profiles: [tools]` | dev | `adminer` starts only when the profile is enabled |
| `ports: !override` | prod | **Replaces** the base list instead of adding to it — without it, prod would publish 8080 **and** 9080 |

### ⭐ Step 2 — Start Development and Work With `watch`

```bash
docker compose up -d --build
sleep 60; docker compose ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
curl -s http://localhost:8000/version; echo
```

In a **second terminal**, start the watcher and leave it running:

```bash
cd ~/labs/lab-06-02/orbit-bazaar && docker compose watch
```

Back in the first terminal, change the code and call the API:

```bash
sed -i 's/"service": "catalog-api"/"service": "catalog-api (dev build)"/' "$APP/catalog-api/app/main.py"
sleep 8; curl -s http://localhost:8000/version; echo
```

Watch the second terminal: it prints a `Syncing` line for `main.py` and restarts catalog-api. Then undo
the change and stop the watcher with `Ctrl+C`:

```bash
sed -i 's/"service": "catalog-api (dev build)"/"service": "catalog-api"/' "$APP/catalog-api/app/main.py"
```

### 🚀 Step 3 — Tools Only When You Ask  ·  *stretch*

```bash
docker compose --profile tools up -d adminer
docker compose --profile tools ps --format '{{.Service}} {{.Ports}}' | grep adminer
docker compose --profile tools down adminer 2>/dev/null || docker compose --profile tools rm -sf adminer
```

Before removing it, open **http://localhost:8081** and log in: system **PostgreSQL**, server
**postgres**, user **catalog**, password from `secrets/db_password`, database **catalog**.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Dev images | Step 2 table | `localhost:5000/ob/<service>:dev` for the four app services |
| Debug port | Step 2 | `{"service":"catalog-api","version":"dev",…}` on port 8000 |
| Live sync | After `sed` | `"service":"catalog-api (dev build)"` within seconds, no rebuild |
| Profile | Step 3 | `adminer 127.0.0.1:8081->8080/tcp`; adminer does **not** start with a plain `up` |

Ticket DKR-605 is done.

---

## Part B — A Production Configuration and a First Release  ·  ~25 min

> 🎫 **Ticket DKR-606 · from the SRE lead:** "Production runs the same services from pinned registry
> images, with limits and rotated logs, no source code, no debug ports. Release 1.2.0 and run it next
> to dev so we can compare."

### ⭐ Step 4 — See Exactly What Production Will Run

```bash
cd "$APP"
docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml config > "$WORK/prod-rendered.yaml"
grep -nE 'image:|published:|build:|memory:|max-size|read_only' "$WORK/prod-rendered.yaml" | head -30
env -u TAG docker compose --env-file /dev/null -f compose.yaml -f compose.prod.yaml config --quiet
```

### ⭐ Step 5 — Build, Push and Deploy 1.2.0

```bash
TAG=1.2.0 docker compose build
TAG=1.2.0 docker compose push catalog-api orders-api notifier-worker storefront
curl -s http://localhost:5000/v2/ob/catalog-api/tags/list; echo

docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d
sleep 75
docker compose ls
docker compose -p orbit-bazaar-prod ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
docker stats --no-stream --format 'table {{.Name}}\t{{.MemUsage}}' | grep orbit-bazaar-prod
docker inspect orbit-bazaar-prod-catalog-api-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} Log={{.HostConfig.LogConfig.Type}} {{json .HostConfig.LogConfig.Config}}'
curl -s http://localhost:9080/api/catalog/products | python3 -c 'import sys, json; d=json.load(sys.stdin); print("prod catalog:", d["source"], d["count"])'
```

**🔍 What the commands do**

- `config` with the prod files and `prod.env` prints the **final** production configuration — review
  it like code before every release. The second line proves a missing `TAG` stops everything.
- `TAG=1.2.0 docker compose build` builds with the dev files (they hold `build:`), tagging images
  `localhost:5000/ob/<service>:1.2.0`; `push` sends them to the registry. In a real team, CI does this.
- `-p orbit-bazaar-prod` makes a **separate project**: its own containers, networks and **volume**
  (`orbit-bazaar-prod_postgres-data`) — dev and prod data never mix.
- `docker stats` shows memory **limits** in the `LIMIT` part of `MemUsage` — set by `deploy.resources`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Rendered prod | Step 4 | Images `localhost:5000/ob/…:1.2.0`, only `published: "9080"`, no `build:`, memory limits, `max-size: 10m`, `read_only: true` for app services |
| Required var | Step 4 last line | `required variable REGISTRY is missing a value` (or `TAG`) |
| Registry | Step 5 | `{"name":"ob/catalog-api","tags":["1.2.0"]}` |
| Two projects | `compose ls` | `orbit-bazaar` and `orbit-bazaar-prod`, both running |
| Prod limits | `docker stats` | e.g. `… / 256MiB` for catalog-api |
| Prod works | Last line | `prod catalog: postgres 4` on port 9080 |

Ticket DKR-606 is done.

---

## Part C — Scale the Worker  ·  ~10 min

> 🎫 **Ticket DKR-607 · from the notifications team:** "During the Diwali sale, SMS confirmations lag.
> Can we run more workers without changing code?"

### 🚀 Step 6 — Three Workers  ·  *stretch*

```bash
P="docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml"
$P up -d --scale notifier-worker=3
$P ps notifier-worker --format '{{.Name}}: {{.Status}}'
for i in 1 2 3 4 5 6 7 8 9; do
  curl -s -o /dev/null -X POST http://localhost:9080/api/orders/orders -H 'Content-Type: application/json' \
    -d "{\"sku\":\"OB-MILLET-BOX\",\"qty\":$i,\"phone\":\"+91-98450-0700$i\"}"
done
sleep 5
$P logs notifier-worker | grep 'SMS to +91-98450-0700' | cut -d'|' -f1 | sort | uniq -c
```

**🔍 What the commands do:** the worker is **stateless** (all state is in Redis) and has no
`container_name` or fixed host port, so Compose can run several replicas: `…-notifier-worker-1`, `-2`,
`-3`. Redis's `BRPOP` hands each order to exactly one waiting worker. Scaling an **API** behind a fixed
published port would not work this way — that needs a load balancer.

✅ **Checkpoint:** three worker containers; the nine SMS lines are spread across them (not necessarily
evenly). Ticket DKR-607 is done.

---

## Part D — Ship 1.2.1, Then Roll Back  ·  ~15 min

> 🎫 **Ticket DKR-608 · from the release manager:** "Marketing wants a new banner in 1.2.1. Release it
> to prod — and show me that going back to 1.2.0 is one change and one command."

### ⭐ Step 7 — Release 1.2.1

```bash
sed -i 's|Local sellers, delivered across Bengaluru|Local sellers, delivered across Bengaluru · Diwali Sale is live!|' storefront/html/index.html
TAG=1.2.1 docker compose build storefront catalog-api orders-api notifier-worker
TAG=1.2.1 docker compose push catalog-api orders-api notifier-worker storefront
sed -i 's/^TAG=.*/TAG=1.2.1/' prod.env
$P up -d
sleep 75
$P images --format 'table {{.Service}}\t{{.Repository}}\t{{.Tag}}'
curl -s http://localhost:9080/ | grep -o 'Diwali Sale is live!'
```

### ⭐ Step 8 — Roll Back

```bash
sed -i 's/^TAG=.*/TAG=1.2.0/' prod.env
$P up -d
sleep 75
$P images --format '{{.Service}} {{.Tag}}' | sort
curl -s http://localhost:9080/ | grep -c 'Diwali Sale is live!'
$P exec postgres psql -U catalog -d catalog -tAc "SELECT count(*) FROM products;"
cat prod.env
```

**🔍 What the commands do**

- A release is: build and push new tags, change **one line** (`TAG`) in `prod.env`, `up -d`. Compose
  recreates the containers whose image changed and keeps the database and its volume.
- A rollback is the same move with the old tag — fast, because the 1.2.0 images are still in the
  registry (and usually on the host). Keep old releases in the registry; Lab 07-02's lifecycle rules
  decide how many.
- `prod.env` is the record of what is deployed. In real teams it lives in Git, and every change is a
  reviewed commit.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Released | Step 7 | All app images at tag `1.2.1`; `Diwali Sale is live!` |
| Rolled back | Step 8 | All app images at `1.2.0`; the banner count is `0` |
| Data kept | Step 8 | The product count is unchanged |

Ticket DKR-608 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 06-02 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-06-02}"; APP="${APP:-$WORK/orbit-bazaar}"; B="$WORK/broken"
if [ "${1:-}" = "reset" ]; then rm -rf "$B"; echo "Reset done."; exit 0; fi
rm -rf "$B"; mkdir -p "$B"/{1,2,3,4}
# 1: a "production server" folder that still contains the dev override
cp "$APP"/compose.yaml "$APP"/compose.override.yaml "$APP"/prod.env "$B/1/"; cp -r "$APP/secrets" "$B/1/"
printf 'cd %s && docker compose -p ob-brk1 --env-file prod.env config\n' "$B/1" > "$B/1/deploy.sh"
# 2: an env file missing a variable
cp "$APP"/compose.yaml "$APP"/compose.prod.yaml "$B/2/"; cp -r "$APP/secrets" "$B/2/"; printf 'REGISTRY=localhost:5000/ob\n' > "$B/2/prod.env"
# 3: production port added without !override
cp "$APP"/compose.yaml "$B/3/"; cp -r "$APP/secrets" "$B/3/"; cp "$APP/prod.env" "$B/3/"
sed 's/ports: !override/ports:/' "$APP/compose.prod.yaml" > "$B/3/compose.prod.yaml"
# 4: scaling a service with a fixed container name
cat > "$B/4/compose.yaml" <<'EOF'
name: ob-brk4
services:
  worker:
    image: nginx:1.28-alpine
    container_name: ob-sms-worker
EOF
cat <<'EOF'
Four release reviews (~/labs/lab-06-02/broken/1 … 4):
  INC-1 "Run broken/1/deploy.sh. Is this safe to run on the production server? What would production get?"
  INC-2 "docker compose --env-file prod.env -f compose.yaml -f compose.prod.yaml config fails in broken/2."
  INC-3 "In broken/3, render the prod config. Which host ports would production publish, and why is that a problem here?"
  INC-4 "docker compose -f broken/4/compose.yaml up -d --scale worker=3 fails."
Explain and fix each in incidents.md. When done: ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Without `-f`, Compose reads `compose.yaml` **and** `compose.override.yaml` if it exists.
- `${VAR:?message}` stops with the message when the variable is missing.
- Lists such as `ports` are **merged** across files unless you use `!override` (or `!reset`).
- A fixed `container_name` can exist only once.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 06-02 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-06-02}"; APP="${APP:-$WORK/orbit-bazaar}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
cd "$APP" || exit 1
P() { docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml "$@"; }
pj() { P config --format json 2>/dev/null; }
c_files()  { [ -f compose.yaml ] && [ -f compose.override.yaml ] && [ -f compose.prod.yaml ] && [ -f .env ] && [ -f prod.env ]; }
c_dev()    { docker compose config --quiet && docker compose config --format json | python3 -c 'import sys,json; s=json.load(sys.stdin)["services"]; sys.exit(0 if "build" in s["catalog-api"] and "develop" in s["catalog-api"] else 1)'; }
c_prodcfg(){ pj | python3 -c 'import sys,json; s=json.load(sys.stdin)["services"]
ok = all("build" not in s[x] and s[x]["deploy"]["resources"]["limits"].get("memory") and s[x]["logging"]["options"]["max-size"]=="10m" for x in ["catalog-api","orders-api","notifier-worker","storefront"])
sys.exit(0 if ok and [p["published"] for p in s["storefront"]["ports"]]==["9080"] and "adminer" not in s else 1)'; }
c_required(){ ! env -u TAG -u REGISTRY docker compose --env-file /dev/null -f compose.yaml config --quiet 2>/dev/null; }
c_registry(){ for s in catalog-api orders-api notifier-worker storefront; do curl -s "http://localhost:5000/v2/ob/$s/tags/list" | grep -q '"1.2.0"' && curl -s "http://localhost:5000/v2/ob/$s/tags/list" | grep -q '"1.2.1"' || return 1; done; }
c_prodrun(){ [ "$(P ps --format '{{.Service}}' | sort -u | wc -l)" -ge 6 ] && curl -fs http://localhost:9080/api/catalog/products | grep -q '"source":"postgres"'; }
c_rolled() { grep -q '^TAG=1.2.0$' prod.env && [ "$(P images --format '{{.Service}} {{.Tag}}' | grep -E '^(catalog-api|storefront) ' | grep -vc ' 1.2.0$')" = "0" ]; }
c_scaled() { [ "$(P ps notifier-worker --format '{{.Name}}' | wc -l)" -ge 3 ]; }
c_volumes(){ docker volume inspect orbit-bazaar_postgres-data orbit-bazaar-prod_postgres-data >/dev/null; }
c_noadmin(){ ! P ps --format '{{.Service}}' | grep -q adminer && ! docker compose ps --format '{{.Service}}' | grep -q adminer; }
c_inc()    { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 06-02 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  "Base, override, prod files and both env files exist" "Step 1" c_files
check 10 "Dev config builds and watches catalog-api"           "compose.override.yaml" c_dev
check 20 "Prod config: no build, limits, log rotation, only 9080, no tools" "compose.prod.yaml" c_prodcfg
check 5  "Missing TAG/REGISTRY stops Compose"                  "\${TAG:?…} in compose.yaml" c_required
check 10 "1.2.0 and 1.2.1 of all four images in the registry"  "Steps 5 and 7" c_registry
check 15 "Prod project running and serving on 9080"            "Step 5" c_prodrun
check 10 "Prod rolled back to 1.2.0"                           "Step 8" c_rolled
check 5  "🚀 Three notifier-worker replicas in prod"              "Step 6 (re-run it after the rollback)" c_scaled
check 5  "Separate dev and prod database volumes"              "-p orbit-bazaar-prod" c_volumes
check 5  "adminer not left running"                            "Step 3" c_noadmin
check 10 "incidents.md covers INC-1 to INC-4"                  "Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
$P up -d --scale notifier-worker=3 && sleep 20
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Files and dev configuration | 15 |
| Production configuration and required variables | 25 |
| Release flow: registry, prod running, rollback | 35 |
| Scaling, separate data, tools off · break-it | 25 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, `prod-rendered.yaml`, and `evidence.md` with the Step 6 worker
distribution and the Step 7/8 image tables.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — Pin Production by Digest

Tags can move (Lab 02-01). Generate a production file that pins each image by digest:

```bash
for s in catalog-api orders-api notifier-worker storefront; do
  d=$(docker buildx imagetools inspect "localhost:5000/ob/$s:1.2.0" | awk '/^Digest:/ {print $2; exit}')
  printf '  %s:\n    image: localhost:5000/ob/%s:1.2.0@%s\n' "$s" "$s" "$d"
done | sed '1i services:' > compose.digests.yaml
cat compose.digests.yaml
docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.digests.yaml config | grep 'image: localhost'
```

A deploy file with digests is a precise, reviewable record of what runs — Chapter 8 deploys exactly this.

### E2 — Discuss: a File Layout for a Team of 20

Five services, three environments (dev, staging, prod), two teams. Would you use one override per
environment, `include:` of shared fragments, or generate files in CI? Where do environment-specific
values live, who can change `prod.env`, and how do you stop the dev override reaching servers?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `required variable TAG is missing a value` | No `.env` (dev) or wrong `--env-file` (prod) | Create `.env`; pass `--env-file prod.env` |
| `docker compose watch`: `service … has no build context` | Watch needs a service built from source | Run it in the dev setup (with `compose.override.yaml`) |
| Watch syncs, but nothing changes | `read_only: true` still applies, or the path is wrong | The override sets `read_only: false`; `path: ./catalog-api/app` → `target: /app/app` |
| `push` fails: `connection refused` | `ob-registry` is not running | `docker start ob-registry` |
| Prod `up` builds images instead of using the registry | The override was loaded | Always pass both `-f` files for prod |
| Prod and dev fight over a port | Prod without `!override` also publishes 8080 | Keep `ports: !override` in `compose.prod.yaml` |
| `--scale` warns about ports | A scaled service publishes a fixed host port | Scale only services without published ports |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the files and the registry images — Assignment 06 and Chapter 8 use them. Stop the stacks:

```bash
./break.sh reset 2>/dev/null; cd ~/labs/lab-06-02/orbit-bazaar
docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml down
docker compose down
docker compose ls
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- One base file plus small explicit differences beats two diverging copies.
- `compose.override.yaml` is loaded automatically — for development only; production names its files.
- Required variables (`${TAG:?…}`) turn silent mistakes into loud errors.
- Extension fields and anchors remove repetition; `!override` / `!reset` control list merging.
- `watch`, profiles and debug ports make development fast without touching production.
- Release = push new tags + change `TAG` + `up -d`; rollback = the same with the old tag.
- Scale stateless workers with `--scale`; services with fixed ports or names cannot scale that way.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Deploy from a folder that contains only the files production needs (no override).
- Keep `prod.env` (or a digest-pinned deploy file) in Git; every change is a reviewed commit.
- Review `docker compose … config` output in every release.
- Set limits and log rotation for every service; keep data in named volumes per project.
- Keep enough old releases in the registry to roll back; practise the rollback.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| `include:` of other Compose files | Compose a stack from fragments | One app does not need it yet | Architect discussion |
| Zero-downtime deploys | Replace containers without a gap | Needs a load balancer or orchestrator | Lab 08-01 discussion |
| Running prod on a server | Real host, real registry | Needs AWS | Lab 08-01 |
| Compose and Kubernetes | Moving beyond one host | Separate program | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Merge Compose files (overrides)](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
- [Set environment variables / interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)
- [Compose in production](https://docs.docker.com/compose/how-tos/production/)
- [Profiles](https://docs.docker.com/compose/how-tos/profiles/)
- [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/)
- [Extensions and fragments](https://docs.docker.com/reference/compose-file/extension/) · [Merge rules, `!override` and `!reset`](https://docs.docker.com/reference/compose-file/merge/)

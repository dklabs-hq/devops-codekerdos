# Lab 06-01 — Docker Compose: the Whole Orbit Bazaar Stack

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | 6 · Docker Compose | L11 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, Docker Compose v2+ (`docker compose`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: fifteen commands and a lot of memory

In Lab 05-02 you started six containers, two networks and their connections with about fifteen
commands, each with many flags, in the right order. A new joiner would need half a day — and one typo
puts the database on the wrong network. The real design lived only in your terminal history.

**Docker Compose** describes the whole application — services, networks, volumes, secrets, start order
— in one YAML file that lives with the code, and runs it with one command.

| Orchestra | Docker Compose | What it means |
|---|---|---|
| The written score every musician reads from | `compose.yaml` | One file describing every service and how they connect |
| Each instrument's part | **Service** (`catalog-api:`) | Image or build, environment, networks, volumes, health check |
| "Strings wait until the conductor nods" | `depends_on: condition: service_healthy` | Start a service only when what it needs is **ready**, not just started |
| The orchestra's name on the poster | **Project** (`name: orbit-bazaar`) | Prefix for every container, network and volume Compose creates |
| "Tutti" — everyone starts together | `docker compose up -d` | Build (if needed), create networks/volumes, start in dependency order |
| The stage manager who knows who is where | `docker compose ps / logs / exec` | Operate the stack by **service name** |

![The Compose model: one compose.yaml declares six services, two networks (app and an internal data network), one named volume and two secrets; Compose creates them with the project prefix orbit-bazaar, starts them in health-checked order, and lets you operate them by service name](images/lab-06-01-compose-model.svg)

> **🤔 Quick check — is Compose a production orchestrator like Kubernetes?**
>
> No. Compose runs containers on **one** Docker host. It does not move containers to another machine when
> a host dies or spread load across servers. For many small and medium systems, one well-run host with
> Compose is plenty — Chapter 8 runs Orbit Bazaar exactly like that on EC2.

### Naming

| Resource | Name |
|---|---|
| Project root (where `compose.yaml` lives) | `~/labs/lab-06-01/orbit-bazaar` |
| Lab folder (scripts, evidence) | `~/labs/lab-06-01` |
| Project | `orbit-bazaar` → containers `orbit-bazaar-<service>-1`, networks `orbit-bazaar_app` / `orbit-bazaar_data`, volume `orbit-bazaar_postgres-data` |
| Images | `orbitbazaar/<service>:1.1.0` |

### Your Scenario

Orbit Bazaar (a fictional company) hires three developers next week. Their first-day task must be
"clone, run one command, open the browser" — not a 15-step wiki page.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a `compose.yaml` with services, builds, networks (including an internal one), volumes and secrets
- Validate and render it with `docker compose config`
- Start, inspect, log, exec into, restart and stop a stack by service name
- Control start order with `depends_on` conditions — and see what happens without them
- Rebuild and redeploy one service without touching the others
- Explain projects, the naming of resources, and what `down` vs `down -v` deletes

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- Nothing else listening on `127.0.0.1:8080`
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the four service folders with their Dockerfiles (catalog-api, orders-api, notifier-worker, storefront); an old `orbit-bazaar` Compose project is removed so the database starts fresh. Run it even if you did the previous lab — it only writes inside `~/labs/lab-06-01`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/labs/lab-06-01
cat > ~/labs/lab-06-01/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Lab 06-01 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/labs/lab-06-01}"; APP="$WORK/orbit-bazaar"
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
mkdir -p "$APP/catalog-api" "$APP/catalog-api/app" "$APP/notifier-worker" "$APP/orders-api" "$APP/orders-api/src/main/java/com/orbitbazaar/orders" "$APP/orders-api/src/main/resources" "$APP/storefront" "$APP/storefront/html"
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
echo "READY — the starting point for Lab 06-01 is in $WORK"
START_SH
chmod +x ~/labs/lab-06-01/start-lab.sh && ~/labs/lab-06-01/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 06-01 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
~/labs/lab-06-01/orbit-bazaar/
├── compose.yaml            ← the whole stack (this lab)
├── secrets/db_password, secrets/db_url        (mode 600, never in Git)
├── catalog-api/  orders-api/  notifier-worker/  storefront/      (build contexts)

docker compose up -d   →   project "orbit-bazaar"
  networks:  orbit-bazaar_app          storefront · catalog-api · orders-api
             orbit-bazaar_data (internal) catalog-api · orders-api · notifier-worker · postgres · redis
  volume:    orbit-bazaar_postgres-data → postgres
  start order: postgres, redis (healthy) → catalog-api, orders-api, notifier-worker (healthy) → storefront
  published: storefront 127.0.0.1:8080 only
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables and Secrets

```bash
export WORK=~/labs/lab-06-01
export APP=~/labs/lab-06-01/orbit-bazaar
mkdir -p "$WORK" "$APP/secrets" && chmod 700 "$APP/secrets" && cd "$APP"
openssl rand -hex 16 > secrets/db_password
printf 'postgresql://catalog:%s@postgres:5432/catalog\n' "$(cat secrets/db_password)" > secrets/db_url
chmod 600 secrets/*
printf '%s\n' 'secrets/' '.env' > .gitignore
ls -l secrets/
```

**🔍 What the commands do:** the connection string now uses the host name **`postgres`** — in Compose,
every **service name** is a DNS name on the service's networks.

✅ **Checkpoint:** two files with `-rw-------`.

---

## Part A — One File, One Command  ·  ~25 min

> 🎫 **Ticket DKR-601 · from the engineering manager:** "New joiners must get the full stack running
> with one command on day one. Replace the wiki page with a file in the repository."

### ⭐ Step 1 — Write `compose.yaml`

<details>
<summary>👉 <b>Click to view</b> — create <code>compose.yaml</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$APP/compose.yaml" <<'EOF'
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
        APP_VERSION: "1.1.0"
    image: orbitbazaar/catalog-api:1.1.0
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
EOF
```

</details>

**🔍 How to read the file**

| Section | What it says |
|---|---|
| `name: orbit-bazaar` | The project name — the prefix for everything Compose creates |
| `services.<name>.image` | Use (or tag the build as) this image |
| `services.<name>.build` | Build the image from this folder, with these build args |
| `environment` | Environment variables (no secrets here — only `*_FILE` paths) |
| `secrets: [db_url]` + top-level `secrets:` | Mount `./secrets/db_url` read-only at `/run/secrets/db_url` |
| `networks: [app, data]` | Which networks the service joins; its **service name** resolves on each |
| `depends_on … condition: service_healthy` | Wait until that service's health check passes before starting this one |
| `read_only`, `tmpfs`, `restart`, `shm_size` | The same production flags you used with `docker run` |
| `ports: ["127.0.0.1:8080:80"]` | Only the storefront is published |
| `networks.data.internal: true` | The data network has no route to the internet |
| `volumes.postgres-data` | A named volume, created by Compose as `orbit-bazaar_postgres-data` |

### ⭐ Step 2 — Validate, Build, Start

```bash
docker compose config --quiet && echo "compose.yaml is valid"
docker compose config --services
docker compose build 2>&1 | tail -6
docker compose up -d
docker compose ps
```

Wait about a minute for the Java service, then:

```bash
docker compose ps --format 'table {{.Service}}\t{{.Status}}\t{{.Ports}}'
curl -s http://localhost:8080/api/catalog/products | python3 -c 'import sys, json; d=json.load(sys.stdin); print("catalog:", d["source"], d["count"])'
curl -s -X POST http://localhost:8080/api/orders/orders -H 'Content-Type: application/json' \
  -d '{"sku":"OB-FILTER-COFFEE","qty":2,"phone":"+91-98450-06011"}'; echo
sleep 3; docker compose logs notifier-worker | grep 'SMS to +91-98450-06011'
```

Open **http://localhost:8080** and place an order from the browser too.

**🔍 What the commands do**

- `config --quiet` parses the file, fills in variables and checks the structure without starting
  anything; `config` without `--quiet` prints the fully resolved file — the first thing to run when
  something looks wrong.
- `build` builds every service that has a `build:` section (cached layers make repeat builds fast).
- `up -d` creates the networks, the volume and the containers, starting them in dependency order, in
  the background.
- `logs <service>` shows one service's logs — whatever its container is called.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Valid | Step 2 | `compose.yaml is valid` and six service names |
| All up | `compose ps` | Six services; postgres, redis, catalog-api, orders-api, notifier-worker, storefront `Up … (healthy)` |
| One published port | `PORTS` column | Only storefront: `127.0.0.1:8080->80/tcp` |
| Works | `curl` | `catalog: postgres 4`; an order with `"eventPublished":true`; the SMS line |

Ticket DKR-601 is done.

---

## Part B — Operating the Stack by Service Name  ·  ~20 min

> 🎫 **Ticket DKR-602 · from the SRE lead:** "The on-call runbook needs Compose commands: logs,
> shell, database access, restart one service, and what is safe to delete."

### ⭐ Step 3 — Look Around

```bash
docker compose ls
docker compose ps --all --format '{{.Name}} → service {{.Service}}'
docker network ls --filter label=com.docker.compose.project=orbit-bazaar --format '{{.Name}} internal={{.Internal}}'
docker volume ls --filter label=com.docker.compose.project=orbit-bazaar
docker compose images
docker compose top catalog-api
```

### ⭐ Step 4 — Logs, Shells, the Database, One-Off Commands

```bash
docker compose logs --tail 3 catalog-api orders-api
docker compose exec catalog-api python -c "import os; print('reads', os.environ['DATABASE_URL_FILE'])"
docker compose exec postgres psql -U catalog -d catalog -c "SELECT count(*) AS products FROM products;"
docker compose exec redis redis-cli LLEN orders:events
docker compose run --rm --no-deps catalog-api python -c "print('one-off container, removed afterwards')"
```

### ⭐ Step 5 — Restart, Stop, Down

```bash
docker compose restart notifier-worker
docker compose stop storefront && docker compose ps storefront --all --format '{{.Service}}: {{.State}}'
docker compose start storefront
docker compose down
docker volume ls --filter name=orbit-bazaar_postgres-data --format 'volume kept: {{.Name}}'
docker compose up -d && sleep 60
docker compose exec postgres psql -U catalog -d catalog -tAc "SELECT count(*) FROM products;"
```

**🔍 What the commands do**

- Compose labels everything it creates (`com.docker.compose.project`, `…service`); `compose ls` lists
  running projects. Commands take **service** names; Compose finds the containers.
- `exec` runs a command in the running service container; `run --rm` starts a **new**, temporary
  container for a one-off task (migrations, scripts); `--no-deps` skips starting dependencies.
- `down` removes containers and networks but **keeps volumes** — the database survives.
  `down -v` would delete `orbit-bazaar_postgres-data` too. Never type `-v` on a server out of habit.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Names | Step 3 | Containers `orbit-bazaar-<service>-1`; networks `orbit-bazaar_app internal=false`, `orbit-bazaar_data internal=true` |
| Database | Step 4 | `products` = 4; Redis list length `0` (the worker consumed every event) |
| One-off | Step 4 | `one-off container, removed afterwards` |
| Down keeps data | Step 5 | `volume kept: orbit-bazaar_postgres-data`, and after `up` the count is still `4` |

Write the commands you would put in the on-call runbook into `~/labs/lab-06-01/runbook.md`. Ticket
DKR-602 is done.

---

## Part C — Start Order: "Started" Is Not "Ready"  ·  ~15 min

> 🎫 **Ticket DKR-603 · from the catalog team:** "Someone simplified our `depends_on` to a plain list.
> Since then, after every fresh start, catalog-api restarts a few times. Why?"

### ⭐ Step 6 — Break the Start Order on Purpose

```bash
docker compose down -v
cp compose.yaml "$WORK/compose.healthy.yaml"
python3 - <<'EOF'
import re
p = "compose.yaml"; s = open(p).read()
s = s.replace("    depends_on:\n      postgres:\n        condition: service_healthy\n", "    depends_on: [postgres]\n", 1)
open(p, "w").write(s)
EOF
grep -n -A1 'depends_on' compose.yaml | head -4
docker compose up -d
sleep 45
docker compose logs catalog-api | grep -E 'Error|error|startup failed|connection' | head -4
docker inspect orbit-bazaar-catalog-api-1 --format 'catalog-api restarts: {{.RestartCount}}'
```

### ⭐ Step 7 — Put It Back

```bash
cp "$WORK/compose.healthy.yaml" compose.yaml
docker compose down -v && docker compose up -d && sleep 60
docker inspect orbit-bazaar-catalog-api-1 --format 'catalog-api restarts: {{.RestartCount}}'
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

**🔍 What the commands do**

- `down -v` gives a **fresh** database, which takes several seconds to initialize the first time.
- With a plain list, `depends_on` waits only until the Postgres **container has started** — not until
  the database **accepts connections**. catalog-api tries to create its table, fails, exits (code 3)
  and is restarted by its policy until Postgres is ready.
- `condition: service_healthy` waits for Postgres's `pg_isready` health check, so catalog-api starts
  once, cleanly. The third condition, `service_completed_successfully`, waits for a one-off job (a
  migration) to finish with exit code 0 — see the Architect Extension.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Broken order | Step 6 | Connection errors in catalog-api's logs; `restarts: 1` or more |
| Fixed | Step 7 | `restarts: 0`; all services healthy |

Ticket DKR-603 is done.

---

## Part D — Change One Service, Leave the Rest Alone  ·  ~15 min

> 🎫 **Ticket DKR-604 · from the catalog team:** "We added a product. Ship catalog-api 1.1.1 without
> restarting the database or interrupting orders."

### 🚀 Step 8 — Rebuild and Redeploy One Service  ·  *stretch*

```bash
docker compose ps --format '{{.Service}} {{.CreatedAt}}' > "$WORK/before.txt"
sed -i 's/("OB-CHANNAPATNA", "Channapatna Wooden Toy Set", 649, "Channapatna Crafts"),/&\n    ("OB-COORG-HONEY", "Coorg Wild Honey 500 g", 399, "Coorg Bee Farmers"),/' catalog-api/app/main.py
sed -i 's|orbitbazaar/catalog-api:1.1.0|orbitbazaar/catalog-api:1.1.1|' compose.yaml
sed -i '/^  catalog-api:/,/^  orders-api:/ s|APP_VERSION: "1.1.0"|APP_VERSION: "1.1.1"|' compose.yaml
grep -n 'catalog-api:1.1\|APP_VERSION' compose.yaml | head -3

docker compose up -d --build catalog-api
sleep 15
docker compose ps --format '{{.Service}} {{.CreatedAt}}' > "$WORK/after.txt"
diff "$WORK/before.txt" "$WORK/after.txt"
docker compose exec postgres psql -U catalog -d catalog -c \
  "INSERT INTO products (sku, name, price, seller) VALUES ('OB-COORG-HONEY', 'Coorg Wild Honey 500 g', 399, 'Coorg Bee Farmers') ON CONFLICT (sku) DO NOTHING;"
curl -s http://localhost:8080/api/catalog/version; echo
curl -s http://localhost:8080/api/catalog/products | python3 -c 'import sys, json; print([p["sku"] for p in json.load(sys.stdin)["products"]])'
```

**🔍 What the commands do**

- The second `sed` changes the build argument only between the `catalog-api:` and `orders-api:` lines,
  so orders-api keeps version 1.1.0.
- `up -d --build catalog-api` rebuilds that one image and recreates only containers whose
  configuration or image changed. The `diff` shows that only `catalog-api` was recreated.
- The seed list in `main.py` is used only for an **empty** table; existing databases need a data
  change too — in real life a migration, here one `INSERT`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Only one recreated | `diff` | Only the `catalog-api` line differs |
| New version | `/version` via storefront | `"version":"1.1.1"` |
| New product | Last line | The list includes `OB-COORG-HONEY` |

Ticket DKR-604 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 06-01 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-06-01}"; B="$WORK/broken"
if [ "${1:-}" = "reset" ]; then
  for n in 1 2 3 4; do [ -f "$B/$n/compose.yaml" ] && docker compose -f "$B/$n/compose.yaml" down -v >/dev/null 2>&1; done
  rm -rf "$B"; echo "Reset done."; exit 0
fi
rm -rf "$B"; mkdir -p "$B"/{1,2,3,4}
printf 'name: brk1\nservices:\n  web:\n\timage: nginx:1.28-alpine\n' > "$B/1/compose.yaml"
cat > "$B/2/compose.yaml" <<'EOF'
name: brk2
services:
  api:
    image: nginx:1.28-alpine
    networks: [backend]
networks:
  frontend: {}
EOF
cat > "$B/3/compose.yaml" <<'EOF'
name: brk3
services:
  preview:
    image: nginx:1.28-alpine
    ports: ["127.0.0.1:8080:80"]
EOF
cat > "$B/4/compose.yaml" <<'EOF'
name: brk4
services:
  cache:
    image: redis:7.4-alpine
  api:
    image: nginx:1.28-alpine
    depends_on:
      cache:
        condition: service_healthy
EOF
cat <<'EOF'
Four teams sent compose files that "don't work" (~/labs/lab-06-01/broken/1 … 4).
For each: docker compose -f broken/<n>/compose.yaml config   and then   … up -d
  INC-1  "It won't even parse."
  INC-2  "Compose complains about a network."
  INC-3  "The preview environment fails to start while the main stack is running."
  INC-4  "api never starts."
Fix each file so `up -d` works (without stopping the main stack), write incidents.md, then ./break.sh reset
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

- YAML does not allow tab characters for indentation: `cat -A broken/1/compose.yaml` shows them as `^I`.
- A service can only join networks declared in the top-level `networks:` section.
- Two projects cannot publish the same host port — change the **host** side only.
- `service_healthy` needs a `healthcheck:` on the service it waits for (`redis-cli ping` works for Redis).

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 06-01 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-06-01}"; APP="${APP:-$WORK/orbit-bazaar}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
dc() { docker compose --project-directory "$APP" -f "$APP/compose.yaml" "$@"; }
cfg() { dc config --format json 2>/dev/null; }
c_valid()  { dc config --quiet; }
c_up()     { [ "$(dc ps --format '{{.Service}} {{.State}}' | grep -c ' running$')" -eq 6 ]; }
c_health() { ! dc ps --format '{{.Status}}' | grep -qE 'unhealthy|starting'; }
c_internal(){ [ "$(docker network inspect orbit-bazaar_data --format '{{.Internal}}')" = "true" ]; }
c_ports()  { [ "$(dc ps --format '{{.Service}} {{.Ports}}' | grep -c -- '->')" = "1" ] && dc ps --format '{{.Service}} {{.Ports}}' | grep -q '^storefront 127.0.0.1:8080->80'; }
c_secrets(){ cfg | python3 -c 'import sys,json; d=json.load(sys.stdin)["services"]; e=d["postgres"].get("environment",{}); sys.exit(0 if "POSTGRES_PASSWORD_FILE" in e and "POSTGRES_PASSWORD" not in e and "db_url" in [s["source"] for s in d["catalog-api"]["secrets"]] else 1)'; }
c_depends(){ cfg | python3 -c 'import sys,json; d=json.load(sys.stdin)["services"]; sys.exit(0 if d["catalog-api"]["depends_on"]["postgres"]["condition"]=="service_healthy" and d["storefront"]["depends_on"]["orders-api"]["condition"]=="service_healthy" else 1)'; }
c_flow()   { ph="+91-98450-$(date +%M%S)6"; curl -fs -X POST http://localhost:8080/api/orders/orders -H 'Content-Type: application/json' -d "{\"sku\":\"OB-MILLET-BOX\",\"qty\":1,\"phone\":\"$ph\"}" | grep -q '"eventPublished":true' && sleep 4 && dc logs notifier-worker | grep -q "SMS to $ph"; }
c_version(){ curl -fs http://localhost:8080/api/catalog/version | grep -q '"1.1.1"' && curl -fs http://localhost:8080/api/catalog/products | grep -q OB-COORG-HONEY; }
c_volume() { docker volume inspect orbit-bazaar_postgres-data >/dev/null; }
c_restarts(){ [ "$(docker inspect orbit-bazaar-catalog-api-1 --format '{{.RestartCount}}')" = "0" ]; }
c_inc()    { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ] && [ -s "$WORK/runbook.md" ]; }

line "Lab 06-01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 10 "compose.yaml is valid"                            "docker compose config" c_valid
check 15 "Six services running"                             "docker compose up -d" c_up
check 5  "No service unhealthy or still starting"           "Wait a minute; docker compose ps" c_health
check 10 "orbit-bazaar_data is internal"                    "networks.data.internal: true" c_internal
check 10 "Only storefront published, on 127.0.0.1:8080"     "ports only on storefront" c_ports
check 5  "Secrets via files only"                           "secrets: + *_FILE" c_secrets
check 10 "depends_on uses service_healthy"                  "Step 7" c_depends
check 15 "Order flows to an SMS"                            "Part A" c_flow
check 5  "🚀 catalog-api 1.1.1 with OB-COORG-HONEY"            "Part D" c_version
check 5  "Named volume orbit-bazaar_postgres-data exists"   "volumes: postgres-data" c_volume
check 5  "catalog-api started without restarts"             "Step 7: service_healthy" c_restarts
check 5  "runbook.md and incidents.md written"              "Part B and Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| File valid; stack up and healthy | 30 |
| Design in the file: internal network, one port, secrets, health-based order, volume | 40 |
| Working: order flow, 1.1.1 deployed, clean start | 25 |
| Runbook and break-it | 5 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `runbook.md`, `incidents.md`, a browser screenshot after an order, and the output
of `docker compose ps` in `evidence.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — A Migration Job With `service_completed_successfully`

Add a one-off service that prepares the database before catalog-api starts:

```yaml
  db-migrate:
    image: postgres:17-alpine
    command: ["sh", "-c", "psql \"$$(cat /run/secrets/db_url)\" -c 'CREATE TABLE IF NOT EXISTS price_history (sku text, price int, changed_at timestamptz DEFAULT now());'"]
    secrets: [db_url]
    networks: [data]
    depends_on:
      postgres:
        condition: service_healthy
```

and in `catalog-api.depends_on` add `db-migrate: {condition: service_completed_successfully}`.
`$$` escapes `$` so Compose does not try to substitute it. Run `docker compose up -d`, then
`docker compose ps --all` — `db-migrate` shows `Exited (0)` and catalog-api started after it.

### E2 — Discuss

The same Compose file now describes development **and** what you would run on a server. Which parts
should differ between the two (build vs pull, published ports, limits, logging, debug tools)? Lab 06-02
answers this with override files and profiles.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `docker: 'compose' is not a docker command` | The Compose plugin is missing | `sudo apt install -y docker-compose-plugin` (Lab 01-01 Step 3) |
| `secret "db_url" … no such file` | Secrets were not created, or you are in the wrong folder | Run Step 0; run Compose from `~/labs/lab-06-01/orbit-bazaar` |
| catalog-api `unhealthy`; logs say `password authentication failed` | The volume was initialized with an older password | `docker compose down -v`, then `up -d` (dev only — this deletes the data) |
| orders-api stays `starting` for over a minute | The JVM starts slowly on a busy laptop | Wait; `docker compose logs -f orders-api` |
| `Bind for 127.0.0.1:8080 failed: port is already allocated` | Another stack or container uses 8080 | `docker ps --filter publish=8080`; stop it |
| Build of orders-api downloads everything again | The BuildKit cache was pruned | Expected once; later builds use the cache mount |
| `up` says `dependency failed to start: container … is unhealthy` | A dependency's health check fails | `docker compose logs <that service>` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Lab 06-02 continues with this project. Leave it running, or stop it without deleting data:

```bash
cd "$WORK" && ./break.sh reset
cd ~/labs/lab-06-01/orbit-bazaar && docker compose stop
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `compose.yaml` is the single, version-controlled description of a multi-container application.
- Service names are DNS names; Compose prefixes every resource with the project name.
- `docker compose config` first, always — it shows exactly what Compose will run.
- `depends_on` without a condition means "started", not "ready"; use `service_healthy` (and
  `service_completed_successfully` for one-off jobs).
- `up -d` changes only what changed; `--build <service>` ships one service.
- `down` keeps volumes; `down -v` deletes data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Keep `compose.yaml` in the same repository as the code; review changes to it like code.
- Give every service a health check, and every dependency a condition.
- Never put secret values in `compose.yaml` or `.env` committed to Git; use `secrets:` files.
- Pin image tags (and digests for production — Lab 06-02 and Chapter 8).
- Use one project per environment on a host, with distinct names and ports.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Override files and profiles | Dev vs prod from one base | Next lab | Lab 06-02 |
| Scaling a service | Several replicas of a worker | Next lab | Lab 06-02 |
| `compose watch` | Live-sync code in development | Next lab | Lab 06-02 |
| Compose on a server | The production host | Needs AWS | Lab 08-01 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Docker Compose overview](https://docs.docker.com/compose/)
- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Control startup order (`depends_on` conditions)](https://docs.docker.com/compose/how-tos/startup-order/)
- [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/)
- [`docker compose` CLI reference](https://docs.docker.com/reference/cli/docker/compose/)

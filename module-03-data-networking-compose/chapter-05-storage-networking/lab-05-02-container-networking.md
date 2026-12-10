# Lab 05-02 — Container Networking: Wire Up the Stack

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | 5 · Storage & Networking | L10 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `nicolaka/netshoot`, `redis:7.4-alpine`, all Orbit Bazaar images |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "It can't find the database" — and "why can the internet reach our database?"

Two complaints arrive on the same morning. Developers say the storefront cannot reach the APIs and the
APIs cannot find PostgreSQL by name. The security team says a scan found Redis **open to the internet**
on a test server. Both are networking problems — one is "too closed", the other "too open". Docker
networks let you decide exactly who can talk to whom.

| Office building | Docker networking | What it means |
|---|---|---|
| The lobby — anyone can walk in, but nobody has a name badge | **Default bridge** | Containers get IPs, but cannot find each other by name |
| A floor with its own reception that knows everyone's name | **User-defined bridge** | Built-in DNS: containers reach each other by name (or alias) |
| A floor whose key card works only for that floor | **Separate networks** | Containers on different networks cannot talk at all |
| The vault floor with no windows and no outside phone line | **`--internal` network** | No route to the internet — and none from it |
| The front door, with a guard who forwards visitors upstairs | **Published port + reverse proxy** | Only the storefront is reachable; it forwards `/api/*` inside |
| The building's switchboard that answers "who is extension 'catalog-api'?" | **Embedded DNS at 127.0.0.11** | Resolves container names and aliases on user-defined networks |

![The Orbit Bazaar network design: only ob-storefront publishes a port, on 127.0.0.1:8080; ob-app-net connects the storefront to catalog-api and orders-api; the internal ob-data-net connects the APIs and the notifier-worker to PostgreSQL and Redis, with no internet access; the storefront cannot see the data tier](images/lab-05-02-networks.svg)

> **🤔 Quick check — `EXPOSE 8000` is in the catalog-api image. Is port 8000 open on your laptop?**
>
> No. `EXPOSE` is documentation. A port is reachable from outside **only** when it is published with
> `-p`. Containers on the same user-defined network can reach each other's ports without publishing
> anything.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-05-02`; storefront source in `~/labs/lab-05-02/orbit-bazaar/storefront` |
| Networks | `ob-app-net` (storefront ↔ APIs), `ob-data-net` (internal: APIs/worker ↔ Postgres/Redis) |
| Containers (+ DNS alias) | `ob-storefront`, `ob-catalog-api` (`catalog-api`), `ob-orders-api` (`orders-api`), `ob-notifier-worker`, `ob-postgres`, `ob-redis` |
| Published | only `ob-storefront`: `127.0.0.1:8080 → 80` |

### Your Scenario

Today the whole of ***Orbit Bazaar*** (a fictional company) runs together for the first time: storefront,
catalog, orders, notifications, database and queue. You design the networks so every service reaches
exactly what it needs — and nothing else.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain the default bridge vs user-defined bridges, and Docker's embedded DNS
- Use network aliases so services are found by role (`catalog-api`), not container name
- Split a stack into tiers with separate networks and an `--internal` data network, and prove isolation
- Publish only what must be public, bound to the right address
- Put an Nginx reverse proxy in front of APIs, and debug with a toolbox container (`dig`, `nc`, `curl`, `ss`)
- Trace one order through storefront → orders-api → Redis → notifier-worker

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the catalog, orders and notifier sources and images (`catalog-api:1.0.0`, `orders-api:1.0.1`, `notifier-worker:1.0.0`), database secrets in `secrets/`, the network `ob-data-net` and a fresh, healthy `ob-postgres`. Run it even if you did the previous lab — it only writes inside `~/labs/lab-05-02`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/labs/lab-05-02
cat > ~/labs/lab-05-02/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Lab 05-02 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/labs/lab-05-02}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
mkdir -p "$APP/catalog-api" "$APP/catalog-api/app" "$APP/notifier-worker" "$APP/orders-api" "$APP/orders-api/src/main/java/com/orbitbazaar/orders" "$APP/orders-api/src/main/resources"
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
ok "source files in orbit-bazaar"
image() {  # image <name:tag> <context> [build args…] — build only if it is missing
  local name=$1 ctx=$2; shift 2
  if ! docker image inspect "$name" >/dev/null 2>&1; then
    echo "  … building $name (the first build can take a few minutes)"
    docker build -q "$@" -t "$name" "$ctx" >/dev/null
  fi
  ok "image $name"
}
image orbitbazaar/catalog-api:1.0.0 "$APP/catalog-api" --build-arg APP_VERSION=1.0.0
image orbitbazaar/orders-api:1.0.1 "$APP/orders-api" --build-arg APP_VERSION=1.0.1
image orbitbazaar/notifier-worker:1.0.0 "$APP/notifier-worker" --build-arg VERSION=1.0.0 --build-arg GIT_SHA=3f9c2a1
mkdir -p "$WORK/secrets" "$WORK/initdb" && chmod 700 "$WORK/secrets"
[ -s "$WORK/secrets/db_password" ] || openssl rand -hex 16 > "$WORK/secrets/db_password"
printf 'postgresql://catalog:%s@ob-postgres:5432/catalog\n' "$(cat "$WORK/secrets/db_password")" > "$WORK/secrets/db_url"
chmod 600 "$WORK/secrets/"*
ok "secrets in $WORK/secrets"
docker network inspect ob-data-net >/dev/null 2>&1 || docker network create ob-data-net >/dev/null
# A fresh ob-postgres that matches this lab's password (an older one from Lab 05-01 is replaced)
docker rm -f ob-postgres ob-catalog-api ob-orders-api ob-notifier-worker ob-redis ob-storefront >/dev/null 2>&1 || true
docker volume rm ob-postgres-data >/dev/null 2>&1 || true
docker run -d --name ob-postgres --network ob-data-net \
  -e POSTGRES_USER=catalog -e POSTGRES_DB=catalog -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  -v "$WORK/secrets/db_password:/run/secrets/db_password:ro" -v ob-postgres-data:/var/lib/postgresql/data \
  --restart unless-stopped --memory 512m --memory-swap 512m --shm-size 128m \
  --health-cmd 'pg_isready -U catalog -d catalog' --health-interval 5s --health-retries 10 \
  --label app=orbit-bazaar --label owner=data postgres:17-alpine >/dev/null
for i in $(seq 30); do [ "$(docker inspect --format '{{.State.Health.Status}}' ob-postgres)" = healthy ] && break; sleep 2; done
if [ "$(docker inspect --format '{{.State.Health.Status}}' ob-postgres)" = healthy ]; then ok "ob-postgres healthy on ob-data-net"
else echo "  ! ob-postgres is not healthy yet — check: docker logs ob-postgres"; exit 1; fi
echo "READY — the starting point for Lab 05-02 is in $WORK"
START_SH
chmod +x ~/labs/lab-05-02/start-lab.sh && ~/labs/lab-05-02/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 05-02 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Browser / curl ──► 127.0.0.1:8080 ──► ob-storefront (nginx: site + /api/* reverse proxy)
                                          │  ob-app-net  (user-defined bridge, DNS)
                        ┌─────────────────┴────────────────┐
                 catalog-api:8000                    orders-api:8080
               (ob-catalog-api)                     (ob-orders-api) ── LPUSH orders:events ──┐
                        │  ob-data-net  (--internal: no internet in or out)                   │
                 ob-postgres:5432                   ob-redis:6379  ◄── BRPOP ── ob-notifier-worker
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables and Tools

```bash
export WORK=~/labs/lab-05-02
export APP=~/labs/lab-05-02/orbit-bazaar
export SECRETS="$WORK/secrets"
export NETSHOOT="nicolaka/netshoot:v0.13"
mkdir -p "$WORK" && cd "$WORK"
docker pull -q "$NETSHOOT" && docker pull -q redis:7.4-alpine
```

✅ **Checkpoint:** both images pulled.

---

## Part A — Default Bridge vs User-Defined Networks  ·  ~15 min

> 🎫 **Ticket DKR-505 · from the developers:** "Our containers can't find each other by name.
> We've been copying IP addresses into config files and they keep changing."

### ⭐ Step 1 — The Default Bridge Has No Names

```bash
docker run -d --name ob-net-a nginx:1.28-alpine
docker run --rm "$NETSHOOT" sh -c 'nslookup ob-net-a 2>&1 | tail -2'
IP=$(docker inspect ob-net-a --format '{{.NetworkSettings.Networks.bridge.IPAddress}}'); echo "ob-net-a IP: $IP"
docker run --rm "$NETSHOOT" curl -s -o /dev/null -w 'by IP: HTTP %{http_code}\n' "http://$IP"
```

### ⭐ Step 2 — A User-Defined Network Has DNS

```bash
docker network create ob-demo-net
docker network connect ob-demo-net ob-net-a
docker run --rm --network ob-demo-net "$NETSHOOT" sh -c 'cat /etc/resolv.conf | grep nameserver; dig +short ob-net-a; curl -s -o /dev/null -w "by name: HTTP %{http_code}\n" http://ob-net-a'
docker network inspect ob-demo-net --format '{{.Driver}} {{range .IPAM.Config}}{{.Subnet}}{{end}} containers={{len .Containers}}'
docker rm -f ob-net-a && docker network rm ob-demo-net
```

**🔍 What the commands do**

- Containers without `--network` join the **default bridge** (`bridge`). They get an IP, but there is
  no name service between them — `nslookup` fails.
- On a **user-defined** bridge, Docker runs an embedded DNS server at `127.0.0.11` inside every
  container. Container names (and aliases) resolve to their current IPs, so restarts and new IPs do
  not break anything.
- A container can be on several networks at once (`docker network connect`).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| No DNS on default bridge | Step 1 | `NXDOMAIN` / `can't find ob-net-a` |
| By IP works | Step 1 | `by IP: HTTP 200` |
| DNS on user network | Step 2 | `nameserver 127.0.0.11`, an IP from `dig`, `by name: HTTP 200` |

Ticket DKR-505 is done.

---

## Part B — Tiers: Who May Talk to Whom  ·  ~25 min

> 🎫 **Ticket DKR-506 · from the security team:** "The database and the queue must not be reachable from
> the storefront, and must have no internet access at all. Prove it."

### ⭐ Step 3 — Create the Networks (and Make the Data Tier Internal)

`ob-data-net` (created by Step 0, as in Lab 05-01) is a normal network. A network's `--internal` setting cannot be changed,
so you move Postgres to a new, internal one:

```bash
docker network disconnect ob-data-net ob-postgres
docker network rm ob-data-net
docker network create --internal --label app=orbit-bazaar --label tier=data ob-data-net
docker network create --label app=orbit-bazaar --label tier=app ob-app-net
docker network connect ob-data-net ob-postgres
docker network ls --filter label=app=orbit-bazaar --format 'table {{.Name}}\t{{.Driver}}\t{{.Internal}}'
```

### ⭐ Step 4 — Start the Data and API Tiers

```bash
docker run -d --name ob-redis --network ob-data-net --restart unless-stopped \
  --memory 128m --memory-swap 128m --label app=orbit-bazaar --label owner=platform \
  redis:7.4-alpine redis-server --save "" --appendonly no

docker run -d --name ob-catalog-api --network ob-app-net --network-alias catalog-api \
  -e DATABASE_URL_FILE=/run/secrets/db_url -v "$SECRETS/db_url:/run/secrets/db_url:ro" \
  --read-only --tmpfs /tmp --restart unless-stopped --memory 256m --memory-swap 256m \
  --label app=orbit-bazaar --label owner=catalog orbitbazaar/catalog-api:1.0.0
docker network connect --alias catalog-api ob-data-net ob-catalog-api

docker run -d --name ob-orders-api --network ob-app-net --network-alias orders-api \
  -e REDIS_HOST=ob-redis -e APP_VERSION=1.0.1 \
  --read-only --tmpfs /tmp --restart unless-stopped --memory 384m --memory-swap 384m \
  --label app=orbit-bazaar --label owner=orders orbitbazaar/orders-api:1.0.1
docker network connect ob-data-net ob-orders-api

docker run -d --name ob-notifier-worker --network ob-data-net \
  -e REDIS_URL=redis://ob-redis:6379 \
  --read-only --tmpfs /tmp --restart unless-stopped --memory 128m --memory-swap 128m \
  --label app=orbit-bazaar --label owner=notifications orbitbazaar/notifier-worker:1.0.0

sleep 40
docker ps --filter label=app=orbit-bazaar --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}\t{{.Networks}}'
```

**🔍 What the commands do**

- `--internal` gives the network no gateway to the outside: containers on it talk only to each other.
- `--network-alias catalog-api` adds a DNS name for the **role**. The storefront's Nginx config asks for
  `catalog-api`, not for whichever container happens to provide it. `docker network connect --alias`
  does the same on a second network.
- The APIs sit on **both** networks: the app tier to be reached, the data tier to reach the database
  and queue. The worker needs only Redis, so it is only on the data tier.
- No container so far has `-p`: nothing is reachable from your laptop yet.
- `redis-server --save "" --appendonly no` runs Redis as a pure in-memory queue for this lab.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Networks | Step 3 table | `ob-app-net bridge false`, `ob-data-net bridge true` |
| Running | Step 4 table | Five containers `Up`; catalog-api, orders-api, notifier-worker show `(healthy)`; **no** published ports |
| Networks per container | `NETWORKS` column | APIs: both; worker, Redis, Postgres: `ob-data-net` only |

---

## Part C — The Front Door: a Reverse Proxy on One Published Port  ·  ~20 min

> 🎫 **Ticket DKR-507 · from the SRE lead:** "Customers get exactly one entry point: the storefront,
> on port 8080 of this machine only. Everything else stays inside."

### ⭐ Step 5 — Build the Storefront Image

<details>
<summary>👉 <b>Click to view</b> — create the <code>storefront</code> source (copy the whole block into your terminal)</summary>

```bash
mkdir -p "$APP/storefront/html"
cat > "$APP/storefront/nginx.conf" <<'EOF'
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
EOF

cat > "$APP/storefront/html/index.html" <<'EOF'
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
EOF

cat > "$APP/storefront/Dockerfile" <<'EOF'
FROM nginx:1.28-alpine
ARG VERSION=dev
LABEL org.opencontainers.image.title="orbit-bazaar storefront" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${VERSION}"
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY html/ /usr/share/nginx/html/
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1/healthz || exit 1
EOF
find "$APP/storefront" -type f
```

</details>

```bash
docker build --build-arg VERSION=1.0.0 -t orbitbazaar/storefront:1.0.0 "$APP/storefront" 2>&1 | tail -1
```

**🔍 What the config does**

- `location /api/catalog/` and `/api/orders/` forward requests to `catalog-api:8000` and
  `orders-api:8080`, removing the prefix (`/api/catalog/products` → `/products`).
- `resolver 127.0.0.11` + variables make Nginx look names up **per request** via Docker's DNS: Nginx
  starts even if an API is still down, and follows the API when its IP changes.

### ⭐ Step 6 — Publish Only the Storefront, Only on Localhost

```bash
docker run -d --name ob-storefront --network ob-app-net -p 127.0.0.1:8080:80 \
  --restart unless-stopped --memory 64m --memory-swap 64m \
  --label app=orbit-bazaar --label owner=web orbitbazaar/storefront:1.0.0
sleep 5
ss -ltn | grep -E ':8080|:8000|:5432|:6379'
curl -s http://localhost:8080/healthz
curl -s http://localhost:8080/api/catalog/products | python3 -c 'import sys, json; d=json.load(sys.stdin); print("catalog via storefront:", d["source"], d["count"])'
curl -s -m 3 http://localhost:8000/products || echo "catalog-api directly: not reachable (good)"
```

Open **http://localhost:8080** in your browser and click **Order 1** on a product.

**🔍 What the commands do**

- `-p 127.0.0.1:8080:80` publishes on the loopback address only. Without the IP, Docker listens on
  **every** interface (`0.0.0.0`) — on a server, that is the public internet.
- `ss -ltn` lists listening ports on the host: only `127.0.0.1:8080`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| One listener | `ss` | Only `127.0.0.1:8080` |
| Proxy | `curl` | `ok`, then `catalog via storefront: postgres 5` |
| Direct access | Last line | `catalog-api directly: not reachable (good)` |
| Browser | `http://localhost:8080` | Product cards; clicking **Order 1** shows `order #… placed … (event published: true)` |

Ticket DKR-507 is done.

---

## Part D — Prove Isolation and Trace an Order  ·  ~15 min

> 🎫 **Ticket DKR-508 · from the security team:** "Show us, from inside the storefront, that the
> database does not exist for it. And show one order travelling the whole way."

### ⭐ Step 7 — Look From Inside the Storefront's Network

```bash
docker run --rm --network container:ob-storefront "$NETSHOOT" sh -c '
  echo "--- DNS";  for h in catalog-api orders-api ob-postgres ob-redis; do printf "%-12s %s\n" "$h" "$(dig +short $h | head -1)"; done
  echo "--- TCP";  for t in catalog-api:8000 orders-api:8080 ob-postgres:5432 ob-redis:6379; do nc -z -w2 ${t%:*} ${t#*:} 2>/dev/null && echo "$t open" || echo "$t unreachable"; done'

docker run --rm --network ob-data-net "$NETSHOOT" sh -c 'curl -s -m 5 -o /dev/null https://example.com && echo "internet: reachable" || echo "internet: NOT reachable from ob-data-net"'
docker run --rm --network ob-data-net "$NETSHOOT" sh -c 'nc -z -w2 ob-postgres 5432 && echo "postgres open on the data tier"'
```

**🔍 What the commands do**

- `--network container:ob-storefront` puts the toolbox in the storefront's **own** network namespace —
  it sees exactly what the storefront sees, with tools the storefront image does not have.
- From the storefront, the data tier does not even **resolve**: the name is unknown, not just blocked.
- From the internal data network, the internet is unreachable — an attacker who gets into Redis cannot
  download tools or send data out through it.

### 🚀 Step 8 — One Order, End to End  ·  *stretch*

```bash
curl -s -X POST http://localhost:8080/api/orders/orders -H 'Content-Type: application/json' \
  -d '{"sku":"OB-MYSORE-SILK","qty":1,"phone":"+91-98450-05022"}'; echo
sleep 3
docker logs --tail 3 ob-orders-api 2>&1 | grep 'orders-api: order'
docker logs --tail 3 ob-notifier-worker | grep 'SMS to +91-98450-05022'
docker logs --tail 2 ob-storefront
```

**🔍 What happens:** the browser's request enters through the only published port; Nginx forwards
`/api/orders/orders` to `orders-api:8080/orders` on `ob-app-net`; orders-api pushes an event to
`ob-redis` on `ob-data-net`; the worker, which nobody outside can reach, pops it and "sends" the SMS.

> **🤔 Quick check — count the `docker run` and `docker network` commands you typed today.**
>
> Around fifteen, each with many flags, in the right order. One typo and a service is on the wrong
> network. Chapter 6 describes the same stack in one file and starts it with one command.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Storefront sees APIs | Step 7 DNS/TCP | `catalog-api`, `orders-api` resolve and are `open` |
| Storefront blind to data | Step 7 | `ob-postgres`, `ob-redis` have **no IP** and are `unreachable` |
| No internet | Step 7 | `internet: NOT reachable from ob-data-net` |
| Data tier works | Step 7 | `postgres open on the data tier` |
| Order flow | Step 8 | `"eventPublished":true`; the orders-api log line; `SMS to +91-98450-05022` |

Ticket DKR-508 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 05-02 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
NETSHOOT="${NETSHOOT:-nicolaka/netshoot:v0.13}"
docker rm -f ob-break-db ob-break-app ob-break-redis >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then
  docker network connect --alias orders-api ob-app-net ob-orders-api 2>/dev/null
  docker network connect ob-data-net ob-notifier-worker 2>/dev/null
  echo "Reset done: break-it containers removed, orders-api and notifier-worker reconnected."; exit 0
fi
docker run -d --name ob-break-db --label lab=05-02-break redis:7.4-alpine >/dev/null
docker run -d --name ob-break-app --label lab=05-02-break "$NETSHOOT" sh -c 'until nc -z -w1 ob-break-db 6379; do echo "pricing-cache: waiting for ob-break-db:6379"; sleep 3; done; echo connected' >/dev/null
docker run -d --name ob-break-redis --label lab=05-02-break -p 6379:6379 redis:7.4-alpine >/dev/null
docker network disconnect ob-app-net ob-orders-api
docker network disconnect ob-data-net ob-notifier-worker
sleep 5
cat <<'EOF'
Four incidents:
  INC-1 "ob-break-app has been 'waiting for ob-break-db' for ages. Both containers are Up."
  INC-2 "The weekly port scan of this machine reports Redis open on 0.0.0.0:6379. Which container, and fix it."
  INC-3 "Customers can browse but can't order: the storefront says 502 on /api/orders/."
  INC-4 "Orders are accepted but no SMS has gone out since this morning."
Diagnose with docker ps, docker inspect, docker logs, netshoot. Write incidents.md. Then: ./break.sh reset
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

- `docker inspect <name> --format '{{json .NetworkSettings.Networks}}' | python3 -m json.tool`
- `docker ps --format '{{.Names}} {{.Ports}}'` and `ss -ltnp`
- `docker logs ob-storefront` shows Nginx's error for the 502 — what could it not resolve?
- `docker logs ob-notifier-worker` — and which networks is it on now?

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 05-02 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-05-02}"; NETSHOOT="${NETSHOOT:-nicolaka/netshoot:v0.13}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
nets() { docker inspect "$1" --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}' 2>/dev/null | xargs -n1 | sort | xargs; }
c_internal(){ [ "$(docker network inspect ob-data-net --format '{{.Internal}}')" = "true" ] && [ "$(docker network inspect ob-app-net --format '{{.Internal}}')" = "false" ]; }
c_data()    { [ "$(nets ob-postgres)" = "ob-data-net" ] && [ "$(nets ob-redis)" = "ob-data-net" ] && [ "$(nets ob-notifier-worker)" = "ob-data-net" ]; }
c_apis()    { [ "$(nets ob-catalog-api)" = "ob-app-net ob-data-net" ] && [ "$(nets ob-orders-api)" = "ob-app-net ob-data-net" ]; }
c_front()   { [ "$(nets ob-storefront)" = "ob-app-net" ]; }
c_ports()   { p=$(docker ps --filter label=app=orbit-bazaar --format '{{.Names}}|{{.Ports}}' | grep -- '->' ); [ "$(echo "$p" | wc -l)" = "1" ] && echo "$p" | grep -q '^ob-storefront|127.0.0.1:8080->80/tcp'; }
c_proxy()   { curl -fs --max-time 5 http://localhost:8080/api/catalog/products | grep -q '"source":"postgres"'; }
c_order()   {
  ph="+91-98450-$(date +%M%S)0"
  curl -fs -X POST http://localhost:8080/api/orders/orders -H 'Content-Type: application/json' -d "{\"sku\":\"OB-MILLET-BOX\",\"qty\":1,\"phone\":\"$ph\"}" | grep -q '"eventPublished":true' || return 1
  sleep 4; docker logs --tail 20 ob-notifier-worker | grep -q "SMS to $ph"; }
c_isolated(){ docker run --rm --network container:ob-storefront "$NETSHOOT" sh -c '[ -z "$(dig +short ob-postgres)" ] && [ -n "$(dig +short catalog-api)" ]'; }
c_image()   { [ "$(docker image inspect orbitbazaar/storefront:1.0.0 --format '{{index .Config.Labels "org.opencontainers.image.version"}}')" = "1.0.0" ]; }
c_inc()     { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ] && [ -z "$(docker ps -aq --filter label=lab=05-02-break)" ]; }

line "Lab 05-02 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 10 "ob-data-net internal, ob-app-net not"              "Step 3" c_internal
check 10 "Postgres, Redis, worker only on ob-data-net"       "Steps 3–4" c_data
check 10 "catalog-api and orders-api on both networks"       "Step 4: docker network connect" c_apis
check 5  "Storefront only on ob-app-net"                     "Step 6" c_front
check 15 "Only the storefront is published, on 127.0.0.1"    "Step 6: -p 127.0.0.1:8080:80" c_ports
check 10 "Catalog reachable through the storefront"          "Step 5–6" c_proxy
check 15 "🚀 An order flows storefront → orders → Redis → SMS"  "Step 8" c_order
check 10 "Storefront cannot resolve ob-postgres"             "Step 7" c_isolated
check 5  "Storefront image 1.0.0 with version label"         "Step 5" c_image
check 10 "incidents.md done and break-it reset"              "Break it & Fix it; ./break.sh reset" c_inc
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
| Network design: internal data tier, correct memberships | 35 |
| Exposure: one published port on loopback | 15 |
| Working stack: proxy and order flow · isolation proven | 35 |
| Storefront image · break-it | 15 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, a browser screenshot of the storefront after placing an order, and
`evidence.md` with the Step 7 isolation output and a list of every command you used to start the stack.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — How Docker Programs the Firewall

```bash
sudo iptables -t nat -S DOCKER | grep 8080
sudo iptables -S DOCKER-USER
sudo iptables -S FORWARD | head -8
```

**🔍 What it does:** publishing a port adds a **DNAT** rule in the `nat` table that sends host traffic
on 8080 to the container's IP. Because this happens **before** the host's normal `INPUT` rules,
firewalls like `ufw` do not see it — a port you "blocked" with ufw can still be open if Docker publishes
it. The `DOCKER-USER` chain is where your own rules for container traffic belong; Docker never
overwrites it.

### E2 — Design Question

On a production host, would you still bind the storefront to `127.0.0.1` and put a host-level proxy
(or an AWS load balancer) in front, or publish on `0.0.0.0` and rely on a Security Group? List what
each protects against. (Lab 08-01 makes this decision for real.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `network ob-data-net … has active endpoints` | Something besides Postgres is still attached | `docker network inspect ob-data-net` → disconnect or remove those containers |
| catalog-api `(unhealthy)`; logs: `could not translate host name "ob-postgres"` | catalog-api is not on `ob-data-net` | `docker network connect --alias catalog-api ob-data-net ob-catalog-api` |
| `/api/catalog/` returns **502** | Nginx cannot resolve `catalog-api` | Check the alias on `ob-app-net`: `docker inspect ob-catalog-api --format '{{json .NetworkSettings.Networks}}'` |
| Order works but `eventPublished: false` | orders-api has no `REDIS_HOST`, or is not on `ob-data-net` | Recreate with `-e REDIS_HOST=ob-redis` and connect it to `ob-data-net` |
| Browser cannot open `localhost:8080`, `curl` works | WSL forwarding for loopback-only binds | Try `http://127.0.0.1:8080`; as a last resort publish `-p 8080:80` on your laptop only |
| netshoot: `dig: command not found` | A different image than `nicolaka/netshoot` | Use the pinned `$NETSHOOT` image |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Chapter 6 rebuilds this whole stack with Compose. Remove the hand-made version but **keep the
images, the `ob-postgres-data` volume and the secrets**:

```bash
./break.sh reset
docker rm -f ob-storefront ob-catalog-api ob-orders-api ob-notifier-worker ob-redis ob-postgres
docker network rm ob-app-net ob-data-net
docker volume ls --filter name=ob-postgres-data
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Always use user-defined networks: they give containers DNS names; the default bridge does not.
- Aliases name **roles** (`catalog-api`) so configs survive container renames and replacements.
- Separate networks are hard walls; `--internal` removes internet access in both directions.
- Publish only the entry point, and bind it to a specific address; `EXPOSE` publishes nothing.
- A reverse proxy is the single front door; Docker's DNS (`127.0.0.11`) lets it find services.
- A toolbox container sharing a network namespace is the fastest way to debug networking.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- One network per tier; connect a service only to the tiers it must reach.
- Make data networks internal; give databases and queues no published ports.
- Publish on explicit addresses; put a load balancer or firewall (Security Group) in front.
- Add your own rules to `DOCKER-USER` if the host also needs packet filtering.
- Document the network design next to the code — Chapter 6 puts it **in** the code.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Networks in Compose | Declare networks with the stack | Next chapter | Lab 06-01 |
| TLS on the storefront | HTTPS for customers | Usually terminated at a load balancer | Lab 08-01 discussion |
| `host`, `macvlan`, `ipvlan` drivers | Special networking needs | Rare in application stacks | — |
| Overlay networks across hosts | Multi-host container networking | Orchestrator territory | Kubernetes program |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Networking overview](https://docs.docker.com/engine/network/)
- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [`docker network create` (`--internal`)](https://docs.docker.com/reference/cli/docker/network/create/)
- [Port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Packet filtering and firewalls (`DOCKER-USER`)](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [nicolaka/netshoot](https://github.com/nicolaka/netshoot)

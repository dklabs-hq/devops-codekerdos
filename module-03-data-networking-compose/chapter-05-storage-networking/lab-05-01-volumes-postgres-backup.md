# Lab 05-01 — Volumes: PostgreSQL That Survives

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | 5 · Storage & Networking | L09 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `postgres:17-alpine`, `alpine:3.21`, `orbitbazaar/catalog-api:1.0.0` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "I ran `docker rm` and every order is gone"

A developer ran PostgreSQL in a container for a demo, removed the container to "restart it cleanly",
and started a new one. Every table was empty. Containers are designed to be thrown away — but the data
inside them is not. Where the data lives must be a **decision**, not an accident.

| Hotel | Docker storage | Survives `docker rm`? | Use it for |
|---|---|---|---|
| Writing on the room's whiteboard | **Writable layer** | ❌ | Nothing important |
| A locker in the hotel basement, rented under your name | **Named volume** (`-v ob-postgres-data:/var/lib/…`) | ✅ | Databases and any data Docker should manage |
| A locker with a random number nobody wrote down | **Anonymous volume** (from an image's `VOLUME`) | ⚠️ Kept, but easily lost or pruned | Nothing on purpose |
| Bringing your own suitcase into the room | **Bind mount** (`-v /host/path:/container/path`) | ✅ (it is the host's folder) | Config files, source code in dev, host logs |
| A notepad that is shredded when you leave | **tmpfs** (`--tmpfs /tmp`) | ❌ (memory only) | Scratch files, caches, secrets in memory |

![Storage options: the writable layer is deleted with the container; named volumes live in /var/lib/docker/volumes and survive; anonymous volumes survive but are orphaned; bind mounts map a host folder and expose host user IDs; tmpfs lives in memory; and the backup flows — pg_dump for logical backups and a tar of the volume for physical backups](images/lab-05-01-storage.svg)

> **🤔 Quick check — the developer's data: is it really gone?**
>
> Usually not! The official Postgres image declares `VOLUME /var/lib/postgresql/data`, so Docker
> quietly created an **anonymous volume**. `docker rm` (without `-v`) leaves it behind — unattached,
> with a random name. Part A shows how to find and recover it, and why you should never depend on that.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-05-01` (secrets in `secrets/`, backups in `backups/`) |
| Network | `ob-data-net` |
| Volumes | `ob-postgres-data` (live), `ob-postgres-restored` (restore test) |
| Containers | `ob-postgres`, `ob-catalog-api` on port **8000**, `ob-postgres-restored` |

### Your Scenario

The data team at ***Orbit Bazaar*** (a fictional company) is moving the catalog database into a container.
Before anyone trusts it, you must show that data survives container replacement, that you understand
every storage type, and that a backup can actually be **restored** — the only backup that counts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain the writable layer, named volumes, anonymous volumes, bind mounts and tmpfs, and choose between them
- Find and recover an orphaned anonymous volume — and avoid creating them
- Run PostgreSQL on a named volume with a file-based password, and prove data survives `docker rm`
- Recognize UID/permission problems with bind mounts
- Take logical (`pg_dump`) and physical (volume tar) backups, and restore both into a new database

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the catalog API source and the image `orbitbazaar/catalog-api:1.0.0`. Run it even if you did the previous lab — it only writes inside `~/labs/lab-05-01`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/labs/lab-05-01
cat > ~/labs/lab-05-01/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Lab 05-01 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/labs/lab-05-01}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
mkdir -p "$APP/catalog-api" "$APP/catalog-api/app"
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
# Leftovers from an earlier attempt would block the names this lab uses
docker rm -f ob-postgres ob-catalog-api ob-pg-demo ob-pg-bind ob-postgres-restored >/dev/null 2>&1 || true
docker volume rm ob-postgres-data >/dev/null 2>&1 || true
ok "no old ob-postgres / ob-catalog-api containers"
echo "READY — the starting point for Lab 05-01 is in $WORK"
START_SH
chmod +x ~/labs/lab-05-01/start-lab.sh && ~/labs/lab-05-01/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 05-01 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
network ob-data-net
├── ob-postgres     postgres:17-alpine
│     /var/lib/postgresql/data  ◄── named volume  ob-postgres-data   (/var/lib/docker/volumes/ob-postgres-data/_data)
│     /run/secrets/db_password  ◄── bind mount    secrets/db_password (read-only)
│     /docker-entrypoint-initdb.d ◄── bind mount  initdb/  (seed script, first start only)
└── ob-catalog-api  orbitbazaar/catalog-api:1.0.0  :8000  DATABASE_URL_FILE=/run/secrets/db_url

Backups (Part D)
  pg_dump  ──►  backups/catalog-<date>.dump           (logical: SQL objects, portable)
  tar      ──►  backups/ob-postgres-data-<date>.tgz   (physical: the data files, same major version)
  restore  ──►  volume ob-postgres-restored ──► ob-postgres-restored
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables, Secrets and the Network

```bash
export WORK=~/labs/lab-05-01
mkdir -p "$WORK"/{secrets,backups,initdb} && chmod 700 "$WORK/secrets" && cd "$WORK"
openssl rand -hex 16 > secrets/db_password
printf 'postgresql://catalog:%s@ob-postgres:5432/catalog\n' "$(cat secrets/db_password)" > secrets/db_url
chmod 600 secrets/*
docker network create ob-data-net
export PG="postgres:17-alpine"
docker pull -q "$PG" && docker pull -q alpine:3.21
```

✅ **Checkpoint:** two secret files with mode `-rw-------`, the network created, both images pulled.

---

## Part A — How Data Gets Lost (and Found)  ·  ~15 min

> 🎫 **Ticket DKR-501 · from the catalog team:** "We ran Postgres in a container, did `docker rm`, and
> started it again. The database is empty. What happened, and can we get the data back?"

### ⭐ Step 1 — Reproduce the Accident

```bash
docker run -d --name ob-pg-demo -e POSTGRES_PASSWORD=demo "$PG"
sleep 6
docker exec ob-pg-demo psql -U postgres -c "CREATE TABLE orders (id int, sku text); INSERT INTO orders VALUES (1001, 'OB-MILLET-BOX');"
docker inspect ob-pg-demo --format '{{range .Mounts}}{{.Type}} {{.Name}} → {{.Destination}}{{println}}{{end}}'
docker image inspect "$PG" --format 'Image declares VOLUME: {{json .Config.Volumes}}'

docker rm -f ob-pg-demo
docker run -d --name ob-pg-demo -e POSTGRES_PASSWORD=demo "$PG"
sleep 6
docker exec ob-pg-demo psql -U postgres -c "SELECT * FROM orders;"
```

### ⭐ Step 2 — Find the Orphan and Recover the Data

```bash
docker volume ls --filter dangling=true
ORPHAN=$(docker volume ls --filter dangling=true --format '{{.Name}}' | head -1)
docker volume inspect "$ORPHAN" --format 'Created {{.CreatedAt}} at {{.Mountpoint}}'

docker rm -f ob-pg-demo
docker run -d --name ob-pg-demo -e POSTGRES_PASSWORD=demo -v "$ORPHAN":/var/lib/postgresql/data "$PG"
sleep 6
docker exec ob-pg-demo psql -U postgres -c "SELECT * FROM orders;"
docker rm -f -v ob-pg-demo
docker volume ls --filter dangling=true --format '{{.Name}}' | grep -c "$ORPHAN" || true
```

**🔍 What the commands do**

- `.Config.Volumes` shows the image declares `/var/lib/postgresql/data` as a volume. Docker therefore
  creates an **anonymous volume** (a 64-character random name) for every container that does not mount
  something there.
- `docker rm -f` removes the container but **not** its anonymous volume; the new container got a
  **new** empty one. `dangling=true` lists volumes no container uses.
- Mounting the orphan by name into a fresh container brings the data back. `docker rm -v` removes the
  container **and** its anonymous volumes — the data is now really gone.

> ⚠️ `docker volume prune` deletes **every** dangling volume — including "lost" databases like this one.
> On a server, check `docker volume ls --filter dangling=true` before pruning, every time.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Anonymous volume | Step 1 `Mounts` | `volume <64 hex chars> → /var/lib/postgresql/data` |
| "Lost" | Step 1 last command | `ERROR: relation "orders" does not exist` |
| Orphan found | Step 2 | One (or more) dangling volume; created a few minutes ago |
| Recovered | Step 2 `SELECT` | `1001 \| OB-MILLET-BOX` |
| Gone for good | Last line | `0` |

Ticket DKR-501 is done: the data was recoverable by luck. The rest of the lab removes luck from the plan.

---

## Part B — A Named Volume and a Real Database  ·  ~20 min

> 🎫 **Ticket DKR-502 · from the data team:** "Run the catalog database properly: a volume with a name,
> a password from a file, a seed on first start — and prove the data survives replacing the container."

### ⭐ Step 3 — Seed Script and Named Volume

```bash
cat > "$WORK/initdb/10-seller-notes.sql" <<'EOF'
-- Runs once, the first time the database is created
CREATE TABLE IF NOT EXISTS seller_notes (seller text PRIMARY KEY, note text NOT NULL);
INSERT INTO seller_notes VALUES ('ilkal-weavers', 'Ships only on weekdays'), ('namma-millets', 'Fragile packaging');
EOF
chmod 644 "$WORK/initdb/10-seller-notes.sql"

docker volume create --label app=orbit-bazaar --label owner=data --label backup=daily ob-postgres-data

docker run -d --name ob-postgres --network ob-data-net \
  -e POSTGRES_USER=catalog -e POSTGRES_DB=catalog \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  -v "$WORK/secrets/db_password:/run/secrets/db_password:ro" \
  -v "$WORK/initdb:/docker-entrypoint-initdb.d:ro" \
  -v ob-postgres-data:/var/lib/postgresql/data \
  --restart unless-stopped --memory 512m --memory-swap 512m --shm-size 128m \
  --health-cmd 'pg_isready -U catalog -d catalog' --health-interval 5s --health-retries 10 \
  --label app=orbit-bazaar --label owner=data \
  "$PG"
sleep 10; docker ps --filter name=ob-postgres --format '{{.Names}}: {{.Status}}'
docker logs ob-postgres 2>&1 | grep -E 'initdb.d/10|ready to accept' | tail -3
```

### ⭐ Step 4 — Connect the Catalog API and Add Data

```bash
docker run -d --name ob-catalog-api --network ob-data-net -p 8000:8000 \
  -e DATABASE_URL_FILE=/run/secrets/db_url -v "$WORK/secrets/db_url:/run/secrets/db_url:ro" \
  --read-only --tmpfs /tmp --restart unless-stopped \
  --label app=orbit-bazaar --label owner=catalog \
  orbitbazaar/catalog-api:1.0.0
sleep 8
curl -s http://localhost:8000/products | python3 -c 'import sys, json; d=json.load(sys.stdin); print(d["source"], d["count"])'

docker exec ob-postgres psql -U catalog -d catalog -c \
  "INSERT INTO products (sku, name, price, seller) VALUES ('OB-MYSORE-SILK', 'Mysore Silk Stole', 1899, 'Mysore Silk House');"
curl -s http://localhost:8000/products/5; echo
```

### ⭐ Step 5 — Replace the Database Container

```bash
docker rm -f ob-postgres
docker run -d --name ob-postgres --network ob-data-net \
  -e POSTGRES_USER=catalog -e POSTGRES_DB=catalog \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  -v "$WORK/secrets/db_password:/run/secrets/db_password:ro" \
  -v "$WORK/initdb:/docker-entrypoint-initdb.d:ro" \
  -v ob-postgres-data:/var/lib/postgresql/data \
  --restart unless-stopped --memory 512m --memory-swap 512m --shm-size 128m \
  --health-cmd 'pg_isready -U catalog -d catalog' --health-interval 5s --health-retries 10 \
  --label app=orbit-bazaar --label owner=data \
  "$PG"
sleep 8
docker logs ob-postgres 2>&1 | grep -iE 'Skipping initialization|ready to accept' | head -2
curl -s http://localhost:8000/products | python3 -c 'import sys, json; d=json.load(sys.stdin); print(d["source"], d["count"])'
docker volume inspect ob-postgres-data --format '{{.Name}} → {{.Mountpoint}} labels={{json .Labels}}'
sudo ls "$(docker volume inspect ob-postgres-data --format '{{.Mountpoint}}')" | head -5
```

**🔍 What the commands do**

- `docker volume create` makes a **named** volume with labels — owners and a backup policy you can
  query later (`docker volume ls --filter label=backup=daily`).
- The Postgres image runs every `*.sql` / `*.sh` file in `/docker-entrypoint-initdb.d` **only when the
  data directory is empty** — the first start. The second container logs `Skipping initialization`.
- `--shm-size 128m` gives Postgres enough shared memory; the default 64 MB is small for real workloads.
- `pg_isready` is Postgres's own readiness check — a better health check than "the process is running".
- The volume's files live on the host under `/var/lib/docker/volumes/ob-postgres-data/_data`, owned by
  Docker — you need `sudo` to look.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Seeded | Step 3 logs | `running /docker-entrypoint-initdb.d/10-seller-notes.sql` |
| API on Postgres | Step 4 | `postgres 4`, then product 5 = `Mysore Silk Stole` |
| Survived | Step 5 | `Skipping initialization` (or no initdb lines), and `postgres 5` |
| Volume | Step 5 | Labels `app`, `owner`, `backup`; `PG_VERSION`, `base`, `global` … in the listing |

Ticket DKR-502 is done.

---

## Part C — Bind Mounts, Permissions and tmpfs  ·  ~15 min

> 🎫 **Ticket DKR-503 · from the platform team:** "Developers keep asking: why not just mount a folder
> from the host for the database? Show them what happens."

### 🚀 Step 6 — A Database in a Bind Mount  ·  *stretch*

```bash
mkdir -p "$WORK/pgdata-bind" && ls -ldn "$WORK/pgdata-bind"
docker run -d --name ob-pg-bind -e POSTGRES_PASSWORD=demo -v "$WORK/pgdata-bind:/var/lib/postgresql/data" "$PG"
sleep 8
ls -ldn "$WORK/pgdata-bind"; ls "$WORK/pgdata-bind" 2>&1 | head -2
docker exec ob-pg-bind id postgres
docker rm -f ob-pg-bind
rm -rf "$WORK/pgdata-bind" 2>&1 | head -2
sudo rm -rf "$WORK/pgdata-bind"
```

**🔍 What the commands do**

- The folder starts owned by **your** user ID (usually 1000). The Postgres entrypoint runs as root,
  `chown`s the data directory to the `postgres` user — uid **70** in the Alpine image — and then runs as
  that user.
- On the host, your own folder now belongs to uid 70: you cannot read it, and you cannot delete it
  without `sudo`. On another host (or with the Debian-based image, uid 999) the numbers differ — bind
  mounts tie data to **host** user IDs.

| Choose | When |
|---|---|
| **Named volume** | Database files and other data the container owns — Docker manages location and permissions |
| **Bind mount (read-only)** | Config files, init scripts, TLS certificates, secrets from the host |
| **Bind mount (read-write)** | Source code in development, files the host must read (exports, host logs) |
| **tmpfs** | Scratch space, caches and anything that must never touch disk |

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Before | First `ls -ldn` | Owner `1000` (your uid) |
| After | Second `ls -ldn` | Owner `70`; `ls` inside says `Permission denied` |
| Container user | `id postgres` | `uid=70(postgres)` |
| Clean-up | `rm -rf` without sudo | `Permission denied`; with `sudo` it works |

Ticket DKR-503 is done.

---

## Part D — Backup and Restore Drill  ·  ~25 min

> 🎫 **Ticket DKR-504 · from the SRE lead:** "A backup nobody has restored is a hope, not a backup.
> Take a logical and a physical backup, then restore both into fresh databases and prove the data is there."

### ⭐ Step 7 — Logical Backup With `pg_dump`

```bash
STAMP=$(date +%Y%m%d-%H%M)
docker exec ob-postgres pg_dump -U catalog -d catalog -Fc > "$WORK/backups/catalog-$STAMP.dump"
ls -lh "$WORK/backups/"
docker run --rm -v "$WORK/backups:/b:ro" "$PG" pg_restore --list "/b/catalog-$STAMP.dump" | grep -E 'TABLE DATA'
```

### ⭐ Step 8 — Physical Backup of the Volume

```bash
docker stop ob-catalog-api ob-postgres
docker run --rm -v ob-postgres-data:/data:ro -v "$WORK/backups:/backup" alpine:3.21 \
  tar czf "/backup/ob-postgres-data-$STAMP.tgz" -C /data .
docker start ob-postgres && sleep 5 && docker start ob-catalog-api
ls -lh "$WORK/backups/"
tar tzf "$WORK/backups/ob-postgres-data-$STAMP.tgz" | grep -E '^\./PG_VERSION$'
```

**🔍 What the commands do**

- `pg_dump -Fc` writes a **logical** backup in Postgres's custom format: table definitions and rows.
  It runs while the database is online and gives a consistent snapshot. `pg_restore --list` reads its
  table of contents — a cheap check that the file is valid.
- The **physical** backup copies the raw data files. A throwaway `alpine` container mounts the volume
  **read-only** and your `backups` folder, and writes a tar archive. Postgres is **stopped** first —
  copying data files of a running database can produce a backup that will not start.

### ⭐ Step 9 — Disaster, Then Two Restores

```bash
docker exec ob-postgres psql -U catalog -d catalog -c "DROP TABLE products;"
curl -s -o /dev/null -w 'catalog after the disaster: HTTP %{http_code}\n' http://localhost:8000/products

# Restore 1 — logical, into the live database
docker exec -i ob-postgres pg_restore -U catalog -d catalog --clean --if-exists < "$WORK/backups/catalog-$STAMP.dump"
curl -s http://localhost:8000/products | python3 -c 'import sys, json; d=json.load(sys.stdin); print("after pg_restore:", d["source"], d["count"])'

# Restore 2 — physical, into a brand-new volume and container
docker volume create --label app=orbit-bazaar --label purpose=restore-test ob-postgres-restored
docker run --rm -v ob-postgres-restored:/data -v "$WORK/backups:/backup:ro" alpine:3.21 \
  tar xzf "/backup/ob-postgres-data-$STAMP.tgz" -C /data
docker run -d --name ob-postgres-restored --network ob-data-net \
  -v ob-postgres-restored:/var/lib/postgresql/data --label app=orbit-bazaar "$PG"
sleep 8
docker exec ob-postgres-restored psql -U catalog -d catalog -c "SELECT sku, name FROM products ORDER BY id;"
docker exec ob-postgres-restored psql -U catalog -d catalog -c "SELECT * FROM seller_notes;"
```

**🔍 What the commands do**

- The "disaster" drops the table; the API answers with an error (500).
- `pg_restore --clean --if-exists` drops and recreates the objects from the dump, inside the running
  database — **minutes** of work, and the API recovers without a restart.
- The physical restore unpacks the archive into a **new** volume and starts a second Postgres on it.
  No password is needed: the users and passwords are inside the restored files — that is why physical
  backups must be protected like the database itself.

> **🤔 Quick check — logical or physical?**
>
> **Logical** (`pg_dump`): portable across Postgres versions and machines, can restore a single table,
> slower for big databases. **Physical** (files): fast for big databases, but only for the **same major
> version**, and only consistent if taken while stopped (or with tools such as `pg_basebackup`). Real
> setups use both, plus managed snapshots on the cloud (EBS snapshots, RDS).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Dump valid | Step 7 | `TABLE DATA public products …` and `TABLE DATA public seller_notes …` |
| Archive valid | Step 8 | `./PG_VERSION` |
| Disaster | Step 9 first line | `HTTP 500` |
| Logical restore | Step 9 | `after pg_restore: postgres 5` |
| Physical restore | Step 9 | Five products including `OB-MYSORE-SILK`, and two seller notes |

Record how long each restore took in `evidence.md`. Ticket DKR-504 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 05-01 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-05-01}"; PG="${PG:-postgres:17-alpine}"; B="$WORK/broken"
NAMES="ob-break-anon ob-break-init ob-break-tmpfs ob-break-ro"
docker rm -f $NAMES >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then
  docker volume rm ob-break-ro-data >/dev/null 2>&1; sudo rm -rf "$B"; echo "Reset done (orphaned volumes from INC-1 are yours to clean)."; exit 0
fi
sudo rm -rf "$B"; mkdir -p "$B/init"
docker run -d --name ob-break-anon --label lab=05-01-break -e POSTGRES_PASSWORD=x "$PG" >/dev/null; sleep 7
docker exec ob-break-anon psql -U postgres -qc "CREATE TABLE refunds (id int, amount int); INSERT INTO refunds VALUES (77, 1299);"
docker rm -f ob-break-anon >/dev/null
docker run -d --name ob-break-anon --label lab=05-01-break -e POSTGRES_PASSWORD=x "$PG" >/dev/null
echo "CREATE TABLE coupons (code text); INSERT INTO coupons VALUES ('DIWALI26');" > "$B/init/01-coupons.sql"; chmod 600 "$B/init/01-coupons.sql"
docker run -d --name ob-break-init --label lab=05-01-break -e POSTGRES_PASSWORD=x -v "$B/init:/docker-entrypoint-initdb.d:ro" "$PG" >/dev/null
docker run -d --name ob-break-tmpfs --label lab=05-01-break -e POSTGRES_PASSWORD=x --tmpfs /var/lib/postgresql/data:size=8m "$PG" >/dev/null
docker volume create ob-break-ro-data >/dev/null
docker run -d --name ob-break-ro --label lab=05-01-break -e POSTGRES_PASSWORD=x -v ob-break-ro-data:/var/lib/postgresql/data:ro "$PG" >/dev/null
sleep 10
cat <<'EOF'
Four incidents:
  INC-1 "Finance restarted ob-break-anon last night. Refund #77 (₹1299) has vanished. Get it back."
  INC-2 "ob-break-init should create the coupons table on first start. It doesn't start at all."
  INC-3 "Someone put the test database 'in memory for speed' (ob-break-tmpfs). It won't start."
  INC-4 "ob-break-ro was set up 'safely, read-only'. It won't start either."
Write incidents.md. When done: ./break.sh reset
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

- `docker logs <name>` first, every time.
- INC-1: Part A, Step 2 — but now there may be several dangling volumes. Which one was created at the
  right time? Which one has a `refunds` table?
- INC-2: who reads the init files, and as which user? Check `ls -l broken/init`.
- INC-3: how big is an empty Postgres data directory?
- INC-4: Postgres must write to its data directory.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 05-01 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-05-01}"; PG="${PG:-postgres:17-alpine}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
q() { docker exec "$1" psql -U catalog -d catalog -tAc "$2" 2>/dev/null; }
c_volume()  { docker inspect ob-postgres --format '{{range .Mounts}}{{.Name}}={{.Destination}} {{end}}' | grep -q 'ob-postgres-data=/var/lib/postgresql/data'; }
c_labels()  { [ "$(docker volume inspect ob-postgres-data --format '{{index .Labels "backup"}}')" = "daily" ]; }
c_secret()  { docker inspect ob-postgres --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^POSTGRES_PASSWORD_FILE=' && ! docker inspect ob-postgres --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^POSTGRES_PASSWORD='; }
c_silk()    { [ "$(q ob-postgres "select count(*) from products where sku='OB-MYSORE-SILK'")" = "1" ]; }
c_api()     { curl -fs --max-time 5 http://localhost:8000/products | grep -q '"source":"postgres","count":5'; }
c_dump()    { f=$(ls -t "$WORK"/backups/catalog-*.dump 2>/dev/null | head -1); [ -n "$f" ] && docker run --rm -v "$WORK/backups:/b:ro" "$PG" pg_restore --list "/b/$(basename "$f")" | grep -q 'TABLE DATA public products'; }
c_tgz()     { f=$(ls -t "$WORK"/backups/ob-postgres-data-*.tgz 2>/dev/null | head -1); [ -n "$f" ] && tar tzf "$f" | grep -q '^./PG_VERSION$'; }
c_restored(){ [ "$(q ob-postgres-restored "select count(*) from products")" = "5" ] && [ "$(q ob-postgres-restored "select count(*) from seller_notes")" = "2" ]; }
c_inc()     { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 05-01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 15 "ob-postgres uses the named volume ob-postgres-data" "Step 3" c_volume
check 5  "Volume carries the backup=daily label"             "docker volume create --label backup=daily" c_labels
check 5  "Password from a file, not an env var"              "POSTGRES_PASSWORD_FILE" c_secret
check 15 "OB-MYSORE-SILK survived (or was restored)"        "Steps 4, 5 and 9" c_silk
check 10 "catalog-api serves 5 products from Postgres"      "Step 4; is ob-catalog-api running?" c_api
check 15 "A valid pg_dump file exists"                      "Step 7" c_dump
check 10 "A valid volume archive exists"                    "Step 8" c_tgz
check 15 "ob-postgres-restored has 5 products + 2 notes"    "Step 9" c_restored
check 10 "incidents.md covers INC-1 to INC-4"               "Break it & Fix it" c_inc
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
| Named volume, labels, password file | 25 |
| Data survived; API on Postgres | 25 |
| Backups valid and restored | 40 |
| Break-it write-up | 10 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, and `evidence.md` with the Part A recovery output, the Part C
ownership before/after, and the time each restore took. Keep `backups/` out of Git — it holds data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — Point-in-Time Thinking

`pg_dump` at 02:00 means a failure at 17:00 loses 15 hours of orders. Write a half-page design for
Orbit Bazaar's catalog database with these numbers: **RPO** (maximum data loss) 15 minutes, **RTO**
(maximum downtime) 30 minutes. Consider WAL archiving with `pg_basebackup`, EBS snapshots of the volume
(Lab 08-01 runs on EC2), and when a managed database (Amazon RDS) is simply the better answer.

### E2 — Where Volumes Really Live on a Server

```bash
docker info --format 'Docker root: {{.DockerRootDir}}'
sudo du -sh /var/lib/docker/volumes/ob-postgres-data
docker system df -v | sed -n '/Local Volumes space usage/,/Build cache/p' | head -8
```

On a production host, put the Docker root (`"data-root"` in `daemon.json`) or at least the volume
directory on its own disk, so a growing database cannot fill the operating system's disk.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ob-postgres` exits: `superuser password is not specified` | The secret file path is wrong, or the file is empty | `cat secrets/db_password`; check the `-v` and `POSTGRES_PASSWORD_FILE` paths match |
| API: `password authentication failed` | `ob-postgres-data` was created earlier with another password | Init runs only on an empty volume. For the lab: `docker rm -f ob-postgres; docker volume rm ob-postgres-data`, then Step 3 |
| Step 2 shows several dangling volumes | Old labs left anonymous volumes | Use the creation time; or mount each into a throwaway container and look for the table |
| `initdb.d` script did not run | The volume was not empty | Init scripts run only on first start — expected after Step 5 |
| Step 8: archive is tiny or Postgres will not start after restore | Copied while running, or the wrong path | Stop Postgres first; archive with `-C /data .` and extract with `-C /data` |
| `pg_restore: error: could not execute query` warnings on `--clean` | Objects did not exist yet | Harmless with `--if-exists`; check the product count afterwards |
| `curl` after the disaster shows 200 | The API cached nothing — check you dropped the table in `catalog`, not `postgres` | `-d catalog` in the `psql` command |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep **`ob-postgres`**, **`ob-postgres-data`**, **`ob-data-net`** and the secrets — Lab 05-02 builds the
rest of the stack on them.

```bash
./break.sh reset
docker rm -f ob-postgres-restored ob-catalog-api 2>/dev/null
docker volume rm ob-postgres-restored
docker volume ls --filter dangling=true
```

Remove dangling volumes from this lab by name only after checking them (`docker volume rm <name>`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- The writable layer dies with the container; volumes and bind mounts do not.
- Use **named** volumes for databases; anonymous volumes get orphaned and pruned.
- Bind mounts expose host paths and host user IDs — great for config, poor for database files.
- Init scripts run only on an empty data directory.
- Back up logically (`pg_dump`) and physically (stopped copy or `pg_basebackup`) — and **restore**
  regularly, timed, into a fresh container.
- `docker volume prune` and `docker rm -v` delete data; check before you run them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Label volumes with owner and backup policy; back up by label.
- Keep backups off the host (S3 with versioning and encryption) and test restores on a schedule.
- Put Docker data on a dedicated disk; monitor its free space.
- For critical databases, compare running Postgres yourself with a managed service — the backup,
  failover and patching work is real.
- Never share one data volume between two running database containers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Volume drivers (NFS, cloud block storage) | Volumes on remote storage | Needs shared infrastructure | — |
| Replication and failover | Keep a standby database | A database-operations topic | — |
| Volumes in Compose | Declare volumes with the stack | Compose comes next chapter | Lab 06-01 |
| EBS volumes and snapshots | Durable disks on EC2 | Needs AWS | Lab 08-01 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Storage overview](https://docs.docker.com/engine/storage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/) · [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) · [tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
- [Back up, restore, or migrate data volumes](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)
- [PostgreSQL image (init scripts, `*_FILE`, `PGDATA`)](https://hub.docker.com/_/postgres)
- [`pg_dump`](https://www.postgresql.org/docs/17/app-pgdump.html) · [`pg_restore`](https://www.postgresql.org/docs/17/app-pgrestore.html)

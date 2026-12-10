# Lab 02-02 — Dockerfile Fundamentals: Containerize the Catalog API

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 1 · Docker Foundations | 2 · Images & Dockerfiles | L04 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine (BuildKit), `python:3.13-slim`, curl |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "Here's the code — it works on my laptop"

The catalog team hands you a Python FastAPI service and a one-line instruction: *"run
`uvicorn app.main:app`"*. On their laptop it works because they installed Python 3.13, the right
libraries and a few things they forgot about. Your job is to turn it into an **image** that runs the
same everywhere — and to do it in a way that builds fast, stays small and is easy to operate.

A **Dockerfile** is the recipe for that image:

| Kitchen | Dockerfile | What it means |
|---|---|---|
| "Start with a ready-made pizza base" | `FROM python:3.13-slim` | The base image you build on |
| "Work at the counter by the window" | `WORKDIR /app` | The folder later instructions run in |
| "Put the ingredients on the counter" | `COPY` | Copy files from the **build context** into the image |
| "Knead the dough" | `RUN pip install …` | Run a command at **build** time; its result becomes a layer |
| "Oven at 220 °C" written on the box | `ENV` | Settings baked in for every container |
| "Serve with the window open" | `EXPOSE 8000` | Documentation: the port the app listens on (it does **not** publish it) |
| "Serving suggestion" | `CMD` | What runs when a container starts |
| Steps already done yesterday are reused | **Build cache** | An unchanged step and everything before it is not redone |

![How a build works: the build context goes to BuildKit, each Dockerfile instruction becomes a layer or metadata, a change invalidates its layer and every layer after it, and the right order puts slow, rarely-changing steps first](images/lab-02-02-dockerfile-build.svg)

> **🤔 Quick check — you change one line of `main.py`. Which steps does Docker redo?**
>
> The `COPY` that brings in `main.py`, and **every step after it**. If `pip install` comes after
> `COPY . .`, every code change reinstalls every library. Put the slow step that changes rarely
> (dependencies) **before** the fast step that changes often (your code).

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-02-02` |
| Source code (shared by later labs) | `~/labs/lab-02-02/orbit-bazaar/catalog-api` |
| Images | `orbitbazaar/catalog-api:naive`, `orbitbazaar/catalog-api:1.0.0`, pushed as `localhost:5000/ob/catalog-api:1.0.0` |
| Container | `ob-catalog-api` on port **8000** |

### Your Scenario

You are the platform engineer at ***Orbit Bazaar*** (a fictional company). The catalog team's API is
the first real service to move into containers. Today it gets its first Dockerfile, a better one,
proper versioning, and a production-style run.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a Dockerfile with `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `ARG`, `LABEL`, `EXPOSE`, `HEALTHCHECK` and `CMD`
- Explain the **build context** and keep it small with `.dockerignore`
- Order instructions so the build cache makes code-only changes fast
- Explain exec form vs shell form, and `CMD` vs `ENTRYPOINT`
- Pass a version at build time with `--build-arg`, tag images with semantic versions, and lint with `docker build --check`
- Run your own image production-style and prove it works

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the local registry `ob-registry` on `localhost:5000` (from Lab 02-01). Run it even if you did the previous lab — it only writes inside `~/labs/lab-02-02`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/labs/lab-02-02
cat > ~/labs/lab-02-02/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Lab 02-02 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/labs/lab-02-02}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
# Local registry from Lab 02-01 (started here if it is not running)
if ! curl -s http://localhost:5000/v2/ >/dev/null 2>&1; then
  docker start ob-registry >/dev/null 2>&1 || docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
    -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar registry:3 >/dev/null
  sleep 2
fi
curl -s http://localhost:5000/v2/ >/dev/null && ok "registry on localhost:5000"
echo "READY — the starting point for Lab 02-02 is in $WORK"
START_SH
chmod +x ~/labs/lab-02-02/start-lab.sh && ~/labs/lab-02-02/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 02-02 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
~/labs/lab-02-02/orbit-bazaar/catalog-api/          ← build context (what docker build can see)
├── app/main.py                           FastAPI app: /health /products /products/{id} /version
├── requirements.txt                      fastapi, uvicorn, psycopg — pinned versions
├── data/catalog-export.sql               150 MB developer data dump  (must NOT reach the image)
├── Dockerfile.naive                      Part A: works, but big and slow
├── Dockerfile                            Part B/C: slim, cache-friendly, versioned, health-checked
└── .dockerignore                         Part B: keeps the dump, tests and caches out

docker build ─► orbitbazaar/catalog-api:naive     (~1.1 GB)
            └─► orbitbazaar/catalog-api:1.0.0     (~170 MB) ─► localhost:5000/ob/catalog-api:1.0.0
docker run  ─► ob-catalog-api  :8000  read-only · limits · health check from the image · labels
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Set Lab Variables and Create the Source Code

```bash
export WORK=~/labs/lab-02-02
export APP=~/labs/lab-02-02/orbit-bazaar
export SRC="$APP/catalog-api"
export REG="localhost:5000"
mkdir -p "$WORK" "$SRC/app" && cd "$SRC"
```

Create the catalog team's code (two files):

<details>
<summary>👉 <b>Click to view</b> — create <code>catalog-api</code> source code (copy the whole block into your terminal)</summary>

```bash
cat > "$SRC/requirements.txt" <<'EOF'
fastapi==0.115.6
uvicorn==0.34.0
psycopg[binary]==3.2.3
EOF

cat > "$SRC/app/main.py" <<'EOF'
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
EOF
ls -R "$SRC"
```

</details>

Now add what a real developer folder also contains — a large data export and some tests:

```bash
mkdir -p "$SRC/data" "$SRC/tests"
dd if=/dev/urandom of="$SRC/data/catalog-export.sql" bs=1M count=150 status=none
echo "def test_placeholder(): assert True" > "$SRC/tests/test_products.py"
du -sh "$SRC" "$SRC/data"
```

**🔍 What the commands do**

- `APP` is the shared Orbit Bazaar source folder; later labs add `orders-api`, `notifier-worker` and
  `storefront` next to `catalog-api`.
- `main.py` serves a built-in product list, or reads products from PostgreSQL when `DATABASE_URL` is
  set (Lab 05-01). `requirements.txt` pins exact library versions — the first step to reproducible
  builds.
- The 150 MB `catalog-export.sql` stands in for the data dumps, virtual environments and logs that
  live in real project folders.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Source | `ls -R` | `requirements.txt` and `app/main.py` |
| Folder size | `du` | About **150M** for both lines |

---

## Part A — The First Dockerfile (Works, but…)  ·  ~15 min

> 🎫 **Ticket DKR-205 · from the catalog team:** "Please containerize catalog-api so we stop hearing
> 'works on my machine'. We just need it to run."

### ⭐ Step 1 — Write and Build the Naive Dockerfile

```bash
cat > "$SRC/Dockerfile.naive" <<'EOF'
FROM python:3.13
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
CMD uvicorn app.main:app --host 0.0.0.0 --port 8000
EOF

time docker build -f Dockerfile.naive -t orbitbazaar/catalog-api:naive "$SRC" 2>&1 | grep -E 'transferring context|DONE|naming'
docker image ls orbitbazaar/catalog-api --format 'table {{.Tag}}\t{{.Size}}'
docker run -d --name ob-catalog-naive -p 8001:8000 orbitbazaar/catalog-api:naive
sleep 3; curl -s http://localhost:8001/products | head -c 150; echo
```

**🔍 What the commands do**

- `docker build -f <file> -t <name:tag> <context>` sends the **context** folder to BuildKit, runs the
  Dockerfile and tags the result.
- `COPY . /app` copies **everything** in the context — including the 150 MB dump.
- `transferring context` shows how much was sent; `time` shows how long it all took.

### ⭐ Step 2 — Change One Line of Code and Rebuild

```bash
sed -i 's/Filter Coffee Kit/Filter Coffee Kit (new!)/' "$SRC/app/main.py"
time docker build -f Dockerfile.naive -t orbitbazaar/catalog-api:naive "$SRC" 2>&1 | grep -E 'CACHED|pip install|DONE' | head -8
docker image inspect orbitbazaar/catalog-api:naive --format 'Cmd: {{json .Config.Cmd}}'
docker build --check -f Dockerfile.naive "$SRC"
```

**🔍 What the commands do**

- After a one-line code change, `COPY . /app` is a new layer — so `pip install`, which comes after it,
  runs **again**.
- `Config.Cmd` shows the **shell form**: Docker wrapped your command in `/bin/sh -c "…"`. A shell sits
  between Docker and your app, and may swallow signals (Lab 01-02).
- `docker build --check` runs BuildKit's built-in lint rules without building.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Context | Step 1 build | `transferring context: 15x.xxMB` |
| Size | `image ls` | About **1.1 GB** for `naive` |
| Works | `curl` | `{"source":"memory","count":4,…` |
| Slow rebuild | Step 2 | `pip install` runs again (not `CACHED`); the build takes about as long as the first |
| Shell form | `Cmd:` | `["/bin/sh","-c","uvicorn app.main:app …"]` |
| Lint | `--check` | A warning `JSONArgsRecommended` for the `CMD` line |

It runs — but it is 1.1 GB, ships a data dump to every server, and rebuilds everything on every change.

---

## Part B — A Better Dockerfile  ·  ~25 min

> 🎫 **Ticket DKR-206 · from the platform team:** "Builds take over a minute for a one-line change and
> the image is over a gigabyte — with a customer data export inside! Fix the build: small, fast,
> clean."

### ⭐ Step 3 — Keep Junk Out of the Context

```bash
cat > "$SRC/.dockerignore" <<'EOF'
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
EOF
```

### ⭐ Step 4 — Write the Production Dockerfile

```bash
cat > "$SRC/Dockerfile" <<'EOF'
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
EOF

time docker build --build-arg APP_VERSION=1.0.0 -t orbitbazaar/catalog-api:1.0.0 "$SRC" 2>&1 | grep -E 'transferring context|DONE|naming'
docker image ls orbitbazaar/catalog-api --format 'table {{.Tag}}\t{{.Size}}'
```

**🔍 What each instruction does**

| Instruction | Why it is there |
|---|---|
| `FROM python:3.13-slim` | The same Python on a minimal Debian — no compilers, docs or tools you do not need (~120 MB instead of ~1 GB) |
| `ARG APP_VERSION=dev` | A **build-time** variable, set with `--build-arg`; gone after the build unless copied into `ENV` |
| `ENV …` | **Runtime** settings: no `.pyc` files (good for read-only filesystems), unbuffered logs (so `docker logs` is instant), no pip cache in the image, and the version for `/version` |
| `LABEL org.opencontainers.image.*` | Standard metadata — scanners, registries and people can see what and which version this is |
| `WORKDIR /app` | Creates `/app` and makes it the current folder for the following steps and the container |
| `COPY requirements.txt .` → `RUN pip install` | The **slow, rarely-changing** step, early — cached until the requirements change |
| `COPY app/ ./app/` | The **fast, often-changing** step, last |
| `EXPOSE 8000` | Documents the port; you still need `-p` to publish it |
| `HEALTHCHECK` | Every container from this image checks `/health` itself — no `--health-cmd` needed. Slim images have no `curl`/`wget`, so Python does the request |
| `CMD [ … ]` | **Exec form**: uvicorn runs as PID 1 directly and receives `SIGTERM` itself |

### ⭐ Step 5 — Prove the Cache Works

```bash
sed -i 's/Filter Coffee Kit (new!)/Filter Coffee Kit/' "$SRC/app/main.py"
time docker build --build-arg APP_VERSION=1.0.0 -t orbitbazaar/catalog-api:1.0.0 "$SRC" 2>&1 | grep -E 'CACHED|COPY app|DONE' | head -8
docker build --check "$SRC" && echo "no lint warnings"
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Small context | Step 4 build | `transferring context` of a few **kB** |
| Smaller image | `image ls` | `1.0.0` about **170–200 MB** vs about **1.1 GB** for `naive` |
| Fast rebuild | Step 5 | `RUN pip install` is `CACHED`; only `COPY app/` runs; a few seconds in total |
| Lint | Step 5 | `no lint warnings` |

Record both sizes and both rebuild times in `~/labs/lab-02-02/evidence.md`. Ticket DKR-206 is done.

---

## Part C — Versions, Metadata, CMD and ENTRYPOINT  ·  ~15 min

> 🎫 **Ticket DKR-207 · from the release manager:** "Every image must say which version it is — in
> its tag, its labels and its API — and be in our registry."

### ⭐ Step 6 — Read the Version Everywhere and Push

```bash
docker image inspect orbitbazaar/catalog-api:1.0.0 \
  --format 'Version label: {{index .Config.Labels "org.opencontainers.image.version"}} | Env: {{json .Config.Env}}'
docker image history orbitbazaar/catalog-api:1.0.0 --format 'table {{.CreatedBy}}\t{{.Size}}' | head -8

docker tag orbitbazaar/catalog-api:1.0.0 "$REG/ob/catalog-api:1.0.0"
docker push "$REG/ob/catalog-api:1.0.0"
```

### 🚀 Step 7 — Override the Command, and Meet ENTRYPOINT  ·  *stretch*

```bash
docker run --rm orbitbazaar/catalog-api:1.0.0 python -c "import app.main as m; print('import OK, version', m.APP_VERSION)"
docker run --rm --entrypoint python orbitbazaar/catalog-api:1.0.0 --version
docker run --rm orbitbazaar/catalog-api:1.0.0 pip list 2>/dev/null | grep -iE 'fastapi|uvicorn|psycopg'
```

**🔍 What the commands do**

- Anything after the image name **replaces `CMD`**. Here a one-off Python command proves the code
  imports — a cheap smoke test.
- `ENTRYPOINT` is the fixed program; `CMD` becomes its default **arguments**. This image sets no
  entrypoint, so `--entrypoint python` makes `python` the program and `--version` its argument.
- Use `ENTRYPOINT` when the image *is* one tool (e.g. `trivy`, `aws`) and `CMD` for "the default thing
  to run" that people may replace.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Label and env | Step 6 | `Version label: 1.0.0` and `APP_VERSION=1.0.0` in the env list |
| History | Step 6 | `RUN pip install …` is the big layer; `COPY app/` is a few kB |
| Pushed | `docker push` | `1.0.0: digest: sha256:…` |
| Overrides | Step 7 | `import OK, version 1.0.0`, then `Python 3.13.x`, then the three pinned libraries |

Ticket DKR-207 is done.

---

## Part D — Run Your Image Like Production  ·  ~15 min

> 🎫 **Ticket DKR-208 · from the SRE lead:** "Run catalog-api with the Lab 01-01 production standard.
> The health check must come from the image itself."

### ⭐ Step 8 — The Production Run

```bash
docker rm -f ob-catalog-naive
docker run -d --name ob-catalog-api \
  --restart unless-stopped \
  --memory 256m --memory-swap 256m --cpus 0.5 --pids-limit 100 \
  --read-only --tmpfs /tmp:rw,size=16m \
  -p 8000:8000 \
  --log-opt max-size=10m --log-opt max-file=3 \
  --label app=orbit-bazaar --label env=dev --label owner=catalog \
  orbitbazaar/catalog-api:1.0.0

sleep 15
docker ps --filter name=ob-catalog-api --format '{{.Names}}: {{.Status}}'
curl -s http://localhost:8000/version; echo
curl -s http://localhost:8000/products/3; echo
curl -s -o /dev/null -w 'missing product → HTTP %{http_code}\n' http://localhost:8000/products/99
docker logs --tail 5 ob-catalog-api
```

**🔍 What the commands do**

- The same production flags as Lab 01-01. No `--health-cmd`: the image's `HEALTHCHECK` applies to every
  container automatically.
- Python writes nothing to disk here (`PYTHONDONTWRITEBYTECODE=1`), so `--read-only` with a small
  `/tmp` tmpfs is enough.
- `/version` reads `APP_VERSION`, which came from `--build-arg` → `ARG` → `ENV`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Healthy | `docker ps` | `ob-catalog-api: Up … (healthy)` |
| Version | `/version` | `{"service":"catalog-api","version":"1.0.0","host":"<container id>"}` |
| Product | `/products/3` | `Millet Snack Box` |
| Not found | Last `curl` | `HTTP 404` |
| Logs | `docker logs` | `serving the built-in product list`, and `GET /health … 200` lines |

Ticket DKR-208 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

Four teams sent you Dockerfiles that "don't work". Create the script and run it — **don't read it
first**:

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 02-02 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-02-02}"; SRC="${SRC:-$WORK/orbit-bazaar/catalog-api}"
B="$WORK/broken"
docker rm -f ob-break-3 >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then rm -rf "$B"; docker image rm -f $(docker image ls 'ob-break-*' -q) >/dev/null 2>&1; echo "Reset done."; exit 0; fi
rm -rf "$B"
for n in 1 2 3 4; do mkdir -p "$B/$n"; cp -r "$SRC/app" "$SRC/requirements.txt" "$B/$n/"; done

cat > "$B/1/Dockerfile" <<'EOF'
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py ./app/
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
EOF

cp "$SRC/Dockerfile" "$B/2/Dockerfile"
printf '*.txt\n**/__pycache__/\n' > "$B/2/.dockerignore"

sed 's/"0.0.0.0"/"127.0.0.1"/' "$SRC/Dockerfile" | grep -v HEALTHCHECK | grep -v "urllib.request" > "$B/3/Dockerfile"
docker build -q -t ob-break-3 "$B/3" >/dev/null 2>&1 && docker run -d --name ob-break-3 -p 8003:8000 ob-break-3 >/dev/null 2>&1

mkdir -p "$B/4/data"; dd if=/dev/urandom of="$B/4/data/export.sql" bs=1M count=80 status=none
cat > "$B/4/Dockerfile" <<'EOF'
FROM python:3.13-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
EOF
cat <<'EOF'
Four tickets, folders in ~/labs/lab-02-02/broken/1 … 4:
  INC-1 (search team)   "docker build fails in folder 1."
  INC-2 (payments team) "docker build fails in folder 2, but the Dockerfile is the same as yours!"
  INC-3 (offers team)   "ob-break-3 is Up, port 8003 is published, but curl http://localhost:8003/health fails."
  INC-4 (reviews team)  "Folder 4 builds, but every one-line change takes ages and the image is huge."
Fix each one, build it as ob-break-<n>:fixed, and write incidents.md. When done: ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

For each folder: find the cause, fix it, build it as `ob-break-<n>:fixed`, and record symptom → evidence
→ root cause → fix in `~/labs/lab-02-02/incidents.md`.

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Read the **first** error line of a failed build; it names the instruction and the missing path.
- `.dockerignore` filters the context **before** any `COPY` sees it.
- Inside a container, `127.0.0.1` means *the container itself* — the published port arrives on the
  container's network interface, not its loopback.
- Look at `transferring context` and at the order of `COPY` and `RUN`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 02-02 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-02-02}"; SRC="${SRC:-$WORK/orbit-bazaar/catalog-api}"; REG="${REG:-localhost:5000}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
I=orbitbazaar/catalog-api:1.0.0
ii() { docker image inspect --format "$1" "$I" 2>/dev/null; }

c_image()    { docker image inspect "$I" >/dev/null; }
c_size()     { [ "$(ii '{{.Size}}')" -lt 314572800 ]; }
c_exec()     { ii '{{json .Config.Cmd}}' | grep -q '^\["uvicorn"'; }
c_label()    { [ "$(ii '{{index .Config.Labels "org.opencontainers.image.version"}}')" = "1.0.0" ]; }
c_health()   { [ -n "$(ii '{{if .Config.Healthcheck}}{{.Config.Healthcheck.Test}}{{end}}')" ]; }
c_ignore()   { grep -q '^data/' "$SRC/.dockerignore"; }
c_order()    { awk '/^COPY requirements.txt/{r=NR} /^RUN pip install/{p=NR} /^COPY app/{a=NR} END{exit !(r && p && a && r<p && p<a)}' "$SRC/Dockerfile"; }
c_running()  { [ "$(docker inspect ob-catalog-api --format '{{.State.Health.Status}}')" = "healthy" ]; }
c_version()  { curl -fs --max-time 5 http://localhost:8000/version | grep -q '"version":"1.0.0"'; }
c_readonly() { [ "$(docker inspect ob-catalog-api --format '{{.HostConfig.ReadonlyRootfs}}')" = "true" ]; }
c_pushed()   { curl -s "http://$REG/v2/ob/catalog-api/tags/list" | grep -q '"1.0.0"'; }
c_fixed()    { for n in 1 2 3 4; do docker image inspect "ob-break-$n:fixed" >/dev/null 2>&1 || return 1; done; }

line "Lab 02-02 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  "Image orbitbazaar/catalog-api:1.0.0 exists"      "Step 4" c_image
check 10 "Image is under 300 MB"                           "python:3.13-slim + .dockerignore" c_size
check 10 "CMD uses exec form"                              "CMD [\"uvicorn\", …]" c_exec
check 5  "OCI version label is 1.0.0"                      "--build-arg APP_VERSION=1.0.0 and the LABEL line" c_label
check 10 "Image defines a HEALTHCHECK"                     "Step 4 HEALTHCHECK" c_health
check 5  ".dockerignore excludes data/"                    "Step 3" c_ignore
check 10 "requirements → pip install → app code order"     "Dependencies before code" c_order
check 15 "ob-catalog-api is running and healthy"           "Step 8" c_running
check 10 "/version reports 1.0.0"                          "Step 8" c_version
check 5  "ob-catalog-api runs read-only"                   "--read-only --tmpfs /tmp" c_readonly
check 5  "Pushed to localhost:5000/ob/catalog-api:1.0.0"   "Step 6" c_pushed
check 10 "All four break-it images rebuilt as :fixed"      "Break it & Fix it" c_fixed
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
| Image: exists, size, exec form, label, health check, `.dockerignore`, layer order | 55 |
| Running container: healthy, version, read-only | 30 |
| Pushed to the registry · break-it images fixed | 15 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, and `evidence.md` with: naive vs production image size, first-build
and code-change rebuild times for both, and the Step 6 history output.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — See the Build Graph and the Cache

```bash
docker build --progress=plain --no-cache --build-arg APP_VERSION=1.0.1 -t orbitbazaar/catalog-api:1.0.1 "$SRC" 2>&1 | grep -E '^#[0-9]+ \[' | head -12
docker buildx history ls 2>/dev/null | head -5 || true
docker buildx du | tail -3
```

**🔍 What it does:** `--progress=plain` prints every BuildKit step with its number and timing;
`--no-cache` forces a full rebuild so you can compare. `docker buildx du` shows the build cache on disk
(it is separate from images, and `docker builder prune` clears it).

### E2 — A Dependency Cache That Survives Requirement Changes

Change the `RUN pip install` line to:

```dockerfile
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```

and remove `PIP_NO_CACHE_DIR=1`. When `requirements.txt` changes, pip re-uses packages it downloaded
before — they live in a BuildKit **cache mount**, not in the image.

**Discuss:** when does a cache mount help (CI runners that keep their cache) and when not (fresh
runners every time)? Lab 03-01 uses the same idea for Maven.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `failed to compute cache key: … not found` | A `COPY` source is missing from the context, or excluded by `.dockerignore` | Check the path relative to the context folder; check `.dockerignore` |
| Build is slow at `transferring context` | A big folder is in the context | Add it to `.dockerignore` |
| `pip install` fails: `No matching distribution found` | No internet in the build, or a corporate proxy | Check `curl -I https://pypi.org`; configure the proxy for Docker builds (`--build-arg HTTPS_PROXY=…`) |
| `ob-catalog-api` stays `(health: starting)` then `(unhealthy)` | The app did not start; or `--read-only` without `/tmp` | `docker logs ob-catalog-api`; compare flags with Step 8 |
| `port is already allocated` for 8000 or 8001 | Old container | `docker ps --filter publish=8000`; remove it |
| `curl: (52) Empty reply from server` | The app listens on `127.0.0.1` inside the container | Use `--host 0.0.0.0` in `CMD` |
| `docker build --check` is an unknown flag | An old Docker or buildx | Upgrade Docker Engine (Lab 01-01 Part A) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep `orbitbazaar/catalog-api:1.0.0`, the source folder, and `ob-registry` — later labs use them.

```bash
./break.sh reset
docker rm -f ob-catalog-api ob-catalog-naive 2>/dev/null
docker image rm orbitbazaar/catalog-api:naive orbitbazaar/catalog-api:1.0.1 2>/dev/null
rm -f "$SRC/data/catalog-export.sql"
docker image ls orbitbazaar/catalog-api
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Every `RUN`, `COPY` and `ADD` makes a layer; `ENV`, `LABEL`, `CMD`, `EXPOSE` change only metadata.
- The **build context** is everything `docker build` can see — keep it small with `.dockerignore`.
- Order for the cache: base → system packages → dependencies → code. A change rebuilds its layer and
  everything after.
- Use exec form (`CMD ["prog", "arg"]`) so your process is PID 1 and receives signals.
- `ARG` is build-time only; `ENV` is baked into the image; `LABEL` carries metadata like the version.
- `EXPOSE` documents; `-p` publishes.
- Put the health check in the image so every container gets it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Start from small, maintained base images (`-slim`, Alpine, distroless) and pin their versions.
- Pin dependency versions (`requirements.txt`, lock files) so the same commit builds the same image.
- Add OCI labels for title, version, source repository and commit.
- Run `docker build --check` (and hadolint, Lab 03-02) in CI.
- Never copy secrets, data dumps or `.git` into images — `.dockerignore` is mandatory, not optional.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Multi-stage builds | Build with tools, ship without them | Python needs no compile step here | Lab 03-01 |
| Running as a non-root user | Least privilege inside the image | Its own lesson | Lab 03-02 |
| Secrets during builds | Private package tokens without leaks | Its own lesson | Lab 04-02 |
| Connecting to PostgreSQL | `DATABASE_URL` | Needs volumes and networks | Lab 05-01 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Build context and `.dockerignore`](https://docs.docker.com/build/concepts/context/)
- [Optimize builds with the cache](https://docs.docker.com/build/cache/)
- [Build checks (`docker build --check`)](https://docs.docker.com/build/checks/)
- [OCI image annotations (labels)](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
- [Official Python image](https://hub.docker.com/_/python)

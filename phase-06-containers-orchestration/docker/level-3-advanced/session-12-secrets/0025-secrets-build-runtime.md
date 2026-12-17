# 0025 — Secrets in Builds and at Runtime

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 12 · Secrets | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine (BuildKit), `postgres:17-alpine`, Trivy (from Lab 0024), openssl |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: a password in a public image

A security researcher emails Orbit Bazaar: "Your public image `orbitbazaar/catalog-api` contains a
database password." The team is confused — the Dockerfile deletes the `.env` file after using it, and
nobody remembers putting a password anywhere. But images keep **everything**: every layer, every build
argument, every environment variable. Anyone who can pull the image can read them.

| Keeping a house key | Containers | Safe or not? |
|---|---|---|
| Engraving the key code on the front door | `ENV DB_PASSWORD=…` in a Dockerfile | ❌ Stored in the image config — `docker image inspect` shows it |
| Writing it in the guest book, then tearing out the page (the page below still has the imprint) | `COPY .env` then `RUN rm .env` | ❌ The file is still in the earlier layer |
| Telling the locksmith, who writes it on his work order | `ARG TOKEN` used in `RUN` | ❌ Recorded in the image history |
| Handing the key to the guest when they arrive | `-e PASSWORD=…` at `docker run` | ⚠️ Not in the image — but anyone with Docker access sees it in `docker inspect` |
| A key in a locked box only that guest can open | **Secret file** mounted read-only at `/run/secrets/…` | ✅ Not in the image, not in `inspect`, readable only inside the container |
| The locksmith borrows the key for one job and returns it | **BuildKit secret mount** (`RUN --mount=type=secret`) | ✅ Available during one `RUN` step, never written to a layer |

![Where secrets leak: Dockerfile ENV and ARG end up in the image config and history, COPY-then-delete leaves the file in a lower layer, docker run -e values appear in docker inspect; the safe paths are BuildKit secret mounts at build time and read-only secret files at runtime](images/lab-04-02-secret-paths.svg)

> **🤔 Quick check — the image is private. Does a password inside it still matter?**
>
> Yes. Private registries are shared with CI systems, contractors, other teams and backups; images
> get copied, cached and pushed to the wrong place. And a password inside an image cannot be **rotated**
> without rebuilding and redeploying every copy. Treat any secret that reached an image as leaked.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/codekerdos/labs/0025` — secrets in `~/codekerdos/labs/0025/secrets` (mode 700) |
| Images | `ob/leaky:1` (Part A), `orbitbazaar/catalog-api:1.0.3-private` (Part D) |
| Network | `ob-secrets-net` |
| Containers | `ob-catalog-env` (Part B), `ob-postgres` and `ob-catalog-db` on port **8010** (Part C) |

### Your Scenario

You lead the incident response for the leaked password at ***Orbit Bazaar*** (a fictional company).
First you find every place a secret can hide, then you set up the catalog database and API so no
password ever appears in an image, an environment variable or `docker inspect`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Find secrets in images through build checks, `docker image history`, `docker image inspect`, layer
  extraction and Trivy's secret scanner
- Explain why `-e` and `--env-file` are visible to anyone with Docker access
- Pass runtime secrets as read-only files using the `*_FILE` convention
- Rotate a database password without rebuilding any image
- Use BuildKit secret mounts so build-time tokens never reach a layer

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the catalog API source, the image `orbitbazaar/catalog-api:1.0.0`, and `tool-versions.txt` with the pinned Trivy and Syft versions. Run it even if you did the previous lab — it only writes inside `~/codekerdos/labs/0025`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/codekerdos/labs/0025
cat > ~/codekerdos/labs/0025/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# 0025 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/0025}"; APP="$WORK/orbit-bazaar"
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
if [ ! -s "$WORK/tool-versions.txt" ]; then
  latest() { curl -s "https://api.github.com/repos/$1/releases/latest" | python3 -c 'import sys, json; print(json.load(sys.stdin)["tag_name"].lstrip("v"))'; }
  echo "Trivy $(latest aquasecurity/trivy) · Syft $(latest anchore/syft)" > "$WORK/tool-versions.txt"
fi
ok "tool versions: $(cat "$WORK/tool-versions.txt")"
echo "READY — the starting point for Lab 0025 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/0025/start-lab.sh && ~/codekerdos/labs/0025/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 0025 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Part A  ob/leaky:1 ── ENV · ARG · COPY .env + rm ──► 4 ways to read the password (leak-report.md)
Part B  ob-catalog-env  -e DATABASE_URL=…            ──► visible in docker inspect, /proc/1/environ
Part C  network ob-secrets-net
        ├── ob-postgres     postgres:17-alpine   POSTGRES_PASSWORD_FILE=/run/secrets/db_password
        │                                         ▲ -v secrets/db_password:/run/secrets/db_password:ro
        └── ob-catalog-db   catalog-api:1.0.0    DATABASE_URL_FILE=/run/secrets/db_url   :8010
                                                  ▲ -v secrets/db_url:/run/secrets/db_url:ro
Part D  docker build --secret id=pip_index_token,src=secrets/pip_index_token
        RUN --mount=type=secret,id=pip_index_token …  ──► catalog-api:1.0.3-private (no trace of the token)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables and a Safe Place for Secrets

```bash
export WORK=~/codekerdos/labs/0025
export CAT=~/codekerdos/labs/0025/orbit-bazaar/catalog-api
export TRIVY_VERSION=$(grep -oE 'Trivy [0-9.]+' $WORK/tool-versions.txt | cut -d' ' -f2)
export TRIVY="docker run --rm -v trivy-cache:/root/.cache/ -v $WORK:/work -w /work aquasec/trivy:$TRIVY_VERSION"
mkdir -p "$WORK/secrets" && chmod 700 "$WORK/secrets" && cd "$WORK"
printf '%s\n' 'secrets/' '*.tar' > "$WORK/.gitignore"
ls -ld "$WORK/secrets"; echo "Trivy $TRIVY_VERSION"
```

**🔍 What the commands do:** the `secrets` folder is readable only by you (`700`), and `.gitignore`
keeps it out of Git — the first rule of secrets is that they never enter version control.

✅ **Checkpoint:** `drwx------ … secrets` and a Trivy version.

---

## Part A — How Secrets Leak From Images  ·  ~20 min

> 🎫 **Ticket DKR-405 · from the security team:** "A researcher found a database password in one of
> our images. Show us every way a secret can end up in an image, so we can check all of them."

### ⭐ Step 1 — Build the Leaky Image

```bash
mkdir -p "$WORK/leaky" && cd "$WORK/leaky"
echo 'DB_PASSWORD=Sup3rS3cret-from-dotenv' > .env
cat > Dockerfile <<'EOF'
FROM python:3.13-slim
ARG PIP_TOKEN
ENV DB_PASSWORD=Sup3rS3cret-in-env
WORKDIR /app
COPY .env /app/.env
RUN echo "installing private packages with ${PIP_TOKEN}" > /dev/null && rm /app/.env
CMD ["python", "-c", "print('catalog ready')"]
EOF
docker build --check .
docker build --build-arg PIP_TOKEN=ghp_FAKE1234567890abcdef -t ob/leaky:1 . 2>&1 | tail -1
docker run --rm ob/leaky:1 ls -la /app
```

### ⭐ Step 2 — Find the Secrets Four Ways

```bash
echo "--- 1. image history";  docker image history ob/leaky:1 --no-trunc --format '{{.CreatedBy}}' | grep -E 'PIP_TOKEN|DB_PASSWORD' | cut -c1-110
echo "--- 2. image config";   docker image inspect ob/leaky:1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -i pass
echo "--- 3. layers"
docker save ob/leaky:1 -o "$WORK/leaky.tar" && rm -rf "$WORK/leaky-x" && mkdir -p "$WORK/leaky-x" && tar -xf "$WORK/leaky.tar" -C "$WORK/leaky-x"
for blob in "$WORK"/leaky-x/blobs/sha256/*; do
  if tar -tf "$blob" 2>/dev/null | grep -qx 'app/.env'; then
    echo "found app/.env in layer blob $(basename "$blob" | cut -c1-12):"; tar -xOf "$blob" app/.env
  fi
done
echo "--- 4. Trivy secret scan"; $TRIVY image --input /work/leaky.tar --scanners secret 2>/dev/null | grep -iE 'secret|password|github|Total' | head -8
```

**🔍 What the commands do**

- **Build check** (`docker build --check`) already warned: `SecretsUsedInArgOrEnv`.
- **History** records every `RUN` with the build arguments it used — the token is there in plain text.
- **Config** keeps `ENV` values forever — `docker image inspect` prints them.
- **Layers:** `docker save` exports the image; every layer is a tar file. The layer created by
  `COPY .env` still contains the file; `rm` only adds a *later* layer that hides it.
- **Trivy** finds secrets by pattern (a GitHub token looks like `ghp_…`) in files and in the image config.

✅ **Checkpoint:**

| Leak | Where | Expected |
|---|---|---|
| Build check | Step 1 | `SecretsUsedInArgOrEnv` warnings |
| Deleted file "gone" | `ls /app` | No `.env` in the running container |
| History | 1 | `RUN \|1 PIP_TOKEN=ghp_FAKE… /bin/sh -c …` |
| Config | 2 | `DB_PASSWORD=Sup3rS3cret-in-env` |
| Layer | 3 | `found app/.env in layer blob …` and `DB_PASSWORD=Sup3rS3cret-from-dotenv` |
| Scanner | 4 | At least one secret finding |

Write `~/codekerdos/labs/0025/leak-report.md` with one section per leak path: **history**, **config/inspect**,
**layer**, **scanner** — what you ran, what you found, and how to prevent it. Ticket DKR-405 is done.

---

## Part B — Runtime Environment Variables Are Not Secret Either  ·  ~10 min

> 🎫 **Ticket DKR-406 · from the platform team:** "Fine — no secrets in images. We'll pass the
> database URL with `-e` instead. That's safe, right?"

### ⭐ Step 3 — Pass a Password With `-e` and See Who Can Read It

```bash
docker run -d --name ob-catalog-env -e DATABASE_URL='postgresql://catalog:Pl41nT3xt@db:5432/catalog' \
  --label lab=0025 orbitbazaar/catalog-api:1.0.0 sleep 3600
docker inspect ob-catalog-env --format '{{range .Config.Env}}{{println .}}{{end}}' | grep DATABASE_URL
docker exec ob-catalog-env sh -c 'tr "\0" "\n" < /proc/1/environ | grep DATABASE_URL'
docker rm -f ob-catalog-env
```

**🔍 What the commands do:** environment variables are part of the **container's configuration**:
anyone who can run `docker inspect` — every member of the `docker` group, every monitoring agent with
the Docker socket — reads them. Inside the container every process can read them too, and crash
reports, debug pages and `env` dumps in logs often print them. `--env-file` only changes where the
value comes from; `inspect` still shows it.

✅ **Checkpoint:** both commands print the password `Pl41nT3xt`. Ticket DKR-406 is done — the answer is
"not really".

---

## Part C — Secrets as Files  ·  ~25 min

> 🎫 **Ticket DKR-407 · from the platform lead:** "Run the catalog database and API so that no password
> appears in any image, environment variable or `docker inspect` output — and show me we can rotate the
> password without rebuilding anything."

### ⭐ Step 4 — Create the Secret Files

```bash
cd "$WORK"
openssl rand -hex 16 > secrets/db_password
printf 'postgresql://catalog:%s@ob-postgres:5432/catalog\n' "$(cat secrets/db_password)" > secrets/db_url
chmod 600 secrets/*
ls -l secrets/
```

**🔍 What the commands do:** `openssl rand -hex 16` makes a random 32-character password (hex is safe
inside URLs). `db_url` holds the full connection string the app needs. `600` = only you can read them.

### ⭐ Step 5 — PostgreSQL Reads Its Password From a File

```bash
docker network create ob-secrets-net
docker run -d --name ob-postgres --network ob-secrets-net \
  -e POSTGRES_USER=catalog -e POSTGRES_DB=catalog \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  -v "$WORK/secrets/db_password:/run/secrets/db_password:ro" \
  -v ob-secrets-pgdata:/var/lib/postgresql/data \
  --label app=orbit-bazaar --label lab=0025 \
  postgres:17-alpine
sleep 8; docker logs ob-postgres 2>&1 | tail -3
```

### ⭐ Step 6 — The API Reads Its Connection String From a File

```bash
docker run -d --name ob-catalog-db --network ob-secrets-net -p 8010:8000 \
  -e DATABASE_URL_FILE=/run/secrets/db_url \
  -v "$WORK/secrets/db_url:/run/secrets/db_url:ro" \
  --read-only --tmpfs /tmp \
  --label app=orbit-bazaar --label lab=0025 \
  orbitbazaar/catalog-api:1.0.0
sleep 12
curl -s http://localhost:8010/health; echo
curl -s http://localhost:8010/products | head -c 120; echo

PW=$(cat "$WORK/secrets/db_password")
for c in ob-postgres ob-catalog-db; do
  if docker inspect "$c" | grep -q "$PW"; then echo "$c: PASSWORD VISIBLE in docker inspect"; else echo "$c: password not in docker inspect"; fi
done
docker exec ob-catalog-db sh -c 'ls -l /run/secrets/; tr "\0" "\n" < /proc/1/environ | grep -c postgresql:// || true'
```

**🔍 What the commands do**

- Many official images follow the **`*_FILE` convention**: `POSTGRES_PASSWORD_FILE` tells the image's
  start-up script to read the password from that file. `catalog-api` supports `DATABASE_URL_FILE` the
  same way (look at `database_url()` in `main.py`).
- The secret files are **bind-mounted read-only**. `docker inspect` shows only the **path**, never the
  content, and the process environment contains no connection string.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Postgres ready | Step 5 logs | `database system is ready to accept connections` |
| API on Postgres | Step 6 `curl` | `{"status":"ok","database":"connected"}` and `"source":"postgres"` |
| Not in inspect | Loop | `password not in docker inspect` for both containers |
| Not in env | Last line | `/run/secrets/db_url` listed; `0` connection strings in the environment |

### 🚀 Step 7 — Rotate the Password Without Rebuilding Anything  ·  *stretch*

```bash
NEWPW=$(openssl rand -hex 16)
docker exec ob-postgres psql -U catalog -d catalog -c "ALTER USER catalog PASSWORD '$NEWPW';"
printf '%s\n' "$NEWPW" > secrets/db_password
printf 'postgresql://catalog:%s@ob-postgres:5432/catalog\n' "$NEWPW" > secrets/db_url
curl -s http://localhost:8010/health; echo
curl -s http://localhost:8010/products | head -c 60; echo
```

**🔍 What the commands do**

- `POSTGRES_PASSWORD_FILE` is used **only** when the database is first created; after that the
  password lives in the database, so rotation is an `ALTER USER`.
- The API reads `DATABASE_URL_FILE` on every new connection, so the new password works at once — no
  rebuild, no redeploy. Apps that read secrets only at start-up need a restart (`docker restart`).

> 💡 A single-file bind mount follows the file's **inode**. Writing with `>` keeps the inode, so the
> container sees the new content. Editors that save by replacing the file (`sed -i`, many IDEs) break
> the link until the container restarts.

✅ **Checkpoint:** health is still `connected` and products still come from `postgres` after the rotation.

Ticket DKR-407 is done.

---

## Part D — Secrets at Build Time  ·  ~15 min

> 🎫 **Ticket DKR-408 · from the catalog team:** "Our next release installs a package from our private
> package index, which needs a token during `pip install`. How do we use it without it ending up in the
> image like last time?"

### ⭐ Step 8 — BuildKit Secret Mounts

```bash
printf 'ob_pypi_FAKE_token_7c1e94d2a3' > "$WORK/secrets/pip_index_token" && chmod 600 "$WORK/secrets/pip_index_token"
mkdir -p "$WORK/private" && cp -r "$CAT/app" "$CAT/requirements.txt" "$WORK/private/"
cat > "$WORK/private/Dockerfile" <<'EOF'
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY requirements.txt .
# The token exists only while this one RUN step executes, at /run/secrets/pip_index_token
RUN --mount=type=secret,id=pip_index_token,required=true \
    echo "authenticating to the private index with a $(wc -c < /run/secrets/pip_index_token)-byte token" \
 && pip install -r requirements.txt
COPY app/ ./app/
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
EOF

docker build --check "$WORK/private" && echo "no build-check warnings"
docker build --progress=plain --secret id=pip_index_token,src="$WORK/secrets/pip_index_token" \
  -t orbitbazaar/catalog-api:1.0.3-private "$WORK/private" 2>&1 | grep -E 'authenticating|naming'
```

### ⭐ Step 9 — Prove There Is No Trace

```bash
TOKEN=$(cat "$WORK/secrets/pip_index_token")
docker image history orbitbazaar/catalog-api:1.0.3-private --no-trunc | grep -c "$TOKEN"
docker image inspect orbitbazaar/catalog-api:1.0.3-private | grep -c "$TOKEN"
docker save orbitbazaar/catalog-api:1.0.3-private -o "$WORK/private.tar"
rm -rf "$WORK/private-x" && mkdir "$WORK/private-x" && tar -xf "$WORK/private.tar" -C "$WORK/private-x"
grep -rl "$TOKEN" "$WORK/private-x" | wc -l
for b in "$WORK"/private-x/blobs/sha256/*; do tar -xOf "$b" 2>/dev/null | grep -c "$TOKEN"; done | awk '{s+=$1} END {print s+0}'
docker build --secret id=pip_index_token,src=/does/not/exist "$WORK/private" 2>&1 | tail -2
```

**🔍 What the commands do**

- The history shows the `RUN --mount=type=secret…` line — but **not** the token, because the token was
  never an argument; it was a temporary file.
- The search covers history, config, every file in the exported archive and the **content** of every
  layer: zero matches each time.
- `required=true` makes the build fail clearly when the secret is missing, instead of quietly building
  without it.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Build check | Step 8 | `no build-check warnings` |
| Token used | Build output | `authenticating to the private index with a 28-byte token` |
| No trace | Step 9, four counts | `0`, `0`, `0`, `0` |
| Missing secret | Last command | The build fails, naming the missing secret |

Ticket DKR-408 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/break.sh.tmp" <<'BREAK_SH'
#!/usr/bin/env bash
# 0025 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0025}"; B="$WORK/broken"
NAMES="ob-break-stripe ob-break-pg ob-break-rotate"
docker rm -f $NAMES >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then rm -rf "$B"; docker volume rm ob-break-pgdata >/dev/null 2>&1; docker image rm -f ob-break-buildarg:1 >/dev/null 2>&1; echo "Reset done."; exit 0; fi
rm -rf "$B"; mkdir -p "$B/secrets" "$B/buildarg"
docker run -d --name ob-break-stripe --label lab=0025-break -e STRIPE_SECRET_KEY=sk_live_FAKE51HxQ2eZvKYlo2C8 nginx:1.30-alpine >/dev/null
openssl rand -hex 16 > "$B/secrets/db_password"
docker run -d --name ob-break-pg --label lab=0025-break --network ob-secrets-net -e POSTGRES_USER=catalog \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db-password -v "$B/secrets/db_password:/run/secrets/db_password:ro" \
  -v ob-break-pgdata:/var/lib/postgresql/data postgres:17-alpine >/dev/null
printf 'postgresql://catalog:%s@ob-postgres:5432/catalog\n' "$(openssl rand -hex 16)" > "$B/secrets/db_url_rotated"
docker run -d --name ob-break-rotate --label lab=0025-break --network ob-secrets-net -p 8011:8000 \
  -e DATABASE_URL_FILE=/run/secrets/db_url -v "$B/secrets/db_url_rotated:/run/secrets/db_url:ro" \
  --restart on-failure:2 orbitbazaar/catalog-api:1.0.0 >/dev/null
printf 'FROM nginx:1.30-alpine\nARG REPORTS_API_TOKEN\nRUN echo "fetching report templates with $REPORTS_API_TOKEN" > /dev/null\n' > "$B/buildarg/Dockerfile"
docker build -q --build-arg REPORTS_API_TOKEN=rpt_FAKE_93hd72kk1 -t ob-break-buildarg:1 "$B/buildarg" >/dev/null
sleep 10
cat <<'EOF'
Four incidents:
  INC-1 "ob-break-stripe got the payment key with -e. The auditor says it is exposed. Where, and how do we fix it?"
  INC-2 "ob-break-pg exits straight away. We DID give it a password file."
  INC-3 "Someone 'rotated' the catalog password in the file. ob-break-rotate (port 8011) now keeps failing."
  INC-4 "ob-break-buildarg:1 is about to be published. Security wants a yes/no and a fixed Dockerfile."
Write incidents.md (evidence, root cause, fix). When done: ./break.sh reset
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
<summary>💡 <b>Click to view</b> — hints</summary>

- `docker inspect` and `docker logs` answer most questions here.
- Compare the `_FILE` path with the mount target, character by character.
- Rotation has **two** sides: the file the app reads, and the password the database expects.
- For INC-4: `docker image history --no-trunc`, then rebuild using `--secret` and `RUN --mount=type=secret`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# 0025 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0025}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
PW=$(cat "$WORK/secrets/db_password" 2>/dev/null)
envs() { docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' "$1" 2>/dev/null; }
c_report()  { f="$WORK/leak-report.md"; [ -s "$f" ] && for w in history inspect layer scan; do grep -qi "$w" "$f" || return 1; done; }
c_perms()   { [ "$(stat -c %a "$WORK/secrets")" = "700" ] && ! find "$WORK/secrets" -type f ! -perm 600 | grep -q .; }
c_pgfile()  { envs ob-postgres | grep -q '^POSTGRES_PASSWORD_FILE=/run/secrets/db_password$' && ! envs ob-postgres | grep -q '^POSTGRES_PASSWORD='; }
c_catfile() { envs ob-catalog-db | grep -q '^DATABASE_URL_FILE=' && ! envs ob-catalog-db | grep -q '^DATABASE_URL='; }
c_api()     { curl -fs --max-time 5 http://localhost:8010/products | grep -q '"source":"postgres"'; }
c_noleak()  { [ -n "$PW" ] && ! docker inspect ob-postgres ob-catalog-db | grep -q "$PW"; }
c_rotated() { docker exec ob-postgres sh -c "PGPASSWORD=$PW psql -h 127.0.0.1 -U catalog -d catalog -tAc 'select 1'" | grep -q 1; }
c_mount()   { grep -q -- '--mount=type=secret,id=pip_index_token' "$WORK/private/Dockerfile"; }
c_notoken() { T=$(cat "$WORK/secrets/pip_index_token"); docker image inspect orbitbazaar/catalog-api:1.0.3-private >/dev/null && \
              ! docker image history orbitbazaar/catalog-api:1.0.3-private --no-trunc | grep -q "$T" && \
              ! docker image inspect orbitbazaar/catalog-api:1.0.3-private | grep -q "$T"; }
c_inc()     { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 0025 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 15 "leak-report.md covers history, inspect, layer, scan" "Part A" c_report
check 5  "secrets/ is 700 and every secret file is 600"       "chmod 700 secrets; chmod 600 secrets/*" c_perms
check 10 "Postgres uses POSTGRES_PASSWORD_FILE only"          "Step 5" c_pgfile
check 10 "catalog-api uses DATABASE_URL_FILE only"            "Step 6" c_catfile
check 15 "API on :8010 serves products from Postgres"         "Step 6" c_api
check 10 "No password in docker inspect of either container"  "No -e with secrets" c_noleak
check 10 "Database accepts the password in the secret file"   "Step 7: ALTER USER and the file must match" c_rotated
check 5  "Dockerfile uses a BuildKit secret mount"            "Step 8" c_mount
check 10 "No token in 1.0.3-private history or config"        "Steps 8–9" c_notoken
check 10 "incidents.md covers INC-1 to INC-4"                 "Break it & Fix it" c_inc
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
| Leak report · secret file permissions | 20 |
| Runtime: file-based secrets, API on Postgres, nothing in inspect, rotation done | 55 |
| Build-time secret mount, no token in the image · break-it write-up | 25 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `leak-report.md`, `incidents.md`, and `evidence.md` with the Step 6 inspect loop
output, the Step 7 rotation output and the Step 9 zero counts. **Never** submit the `secrets/` folder.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — Fetch Secrets From a Vault at Start-Up

In production the secret file is not typed by a human. Two common patterns on AWS:

| Pattern | How | Trade-off |
|---|---|---|
| **Host fetches, container reads a file** | A start-up script on the EC2 host runs `aws secretsmanager get-secret-value …` and writes `/run/ob-secrets/db_url` (tmpfs, mode 600) before `docker run` / `docker compose up` | Containers need no AWS access; the host's instance role is the only credential |
| **Container fetches at start** | An entrypoint script calls AWS (or uses the AWS SDK) with the instance role, writes to `/tmp`, then `exec`s the app | No files on the host; every image needs the AWS CLI/SDK and network access to AWS |

Sketch the first pattern for `ob-catalog-db` (Lab 0028 builds it for real): which IAM permission does
the host need, where does the file live, and what happens on rotation?

### E2 — Compose Secrets (Preview of Sessions 7–8)

```yaml
services:
  catalog-api:
    image: orbitbazaar/catalog-api:1.0.0
    environment:
      DATABASE_URL_FILE: /run/secrets/db_url
    secrets: [db_url]
secrets:
  db_url:
    file: ./secrets/db_url
```

Compose mounts each secret read-only at `/run/secrets/<name>` — exactly the convention you used today.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Postgres log: `Database is uninitialized and superuser password is not specified` | The `_FILE` path does not match the mount target | Make both exactly `/run/secrets/db_password` |
| Postgres starts but the API says `password authentication failed` | The volume `ob-secrets-pgdata` was created earlier with another password | `docker rm -f ob-postgres && docker volume rm ob-secrets-pgdata`, then Step 5 again |
| API: `could not translate host name "ob-postgres"` | The API container is not on `ob-secrets-net` | Add `--network ob-secrets-net` |
| `/products` still works after rotation but `verify.sh` fails the rotation check | The file and the database password differ | Run Step 7 as one block, so both get the same `NEWPW` |
| Build fails: `secret pip_index_token: not found` | The `--secret` flag is missing or the path is wrong | `--secret id=pip_index_token,src="$WORK/secrets/pip_index_token"` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

```bash
./break.sh reset
docker rm -f ob-postgres ob-catalog-db ob-catalog-env 2>/dev/null
docker network rm ob-secrets-net
docker volume rm ob-secrets-pgdata
docker image rm ob/leaky:1 2>/dev/null
rm -rf "$WORK"/*.tar "$WORK"/leaky-x "$WORK"/private-x
shred -u "$WORK"/secrets/* 2>/dev/null || rm -f "$WORK"/secrets/*
```

`shred -u` overwrites the secret files before deleting them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Anything in an image — `ENV`, `ARG` used by `RUN`, any file in any layer — is readable by anyone who
  can pull it. Deleting a file in a later layer does not remove it.
- Environment variables are visible through `docker inspect` and `/proc`; fine for configuration, weak
  for secrets.
- Runtime secrets belong in read-only files (`/run/secrets/…`, the `*_FILE` convention).
- Build-time secrets belong in BuildKit secret mounts (`RUN --mount=type=secret`), never in `ARG`.
- Design for rotation: apps that re-read the secret file pick up a new value without a rebuild.
- Check with tools, not hope: `docker build --check`, history, inspect, layer search, Trivy.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Store secrets in a manager (AWS Secrets Manager, SSM Parameter Store, HashiCorp Vault), never in Git
  or images.
- Deliver them to containers as files on tmpfs, with the narrowest permissions possible.
- Rotate regularly and on every suspected leak; automate the rotation.
- Fail the build on `SecretsUsedInArgOrEnv` and on Trivy secret findings.
- If a secret ever reached an image or a log: rotate first, investigate second.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Compose secrets in depth | Declare secrets per service | Compose comes next | Lab 0020 |
| AWS Secrets Manager / SSM in practice | Central secret storage with IAM | Needs AWS | Lab 0028 |
| SSH mounts (`--mount=type=ssh`) | Clone private Git repos during builds | Same idea as secret mounts | — |
| Encrypted files in Git (sops) | Keep encrypted secrets next to code | Team tooling choice | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Build secrets](https://docs.docker.com/build/building/secrets/)
- [Build check: `SecretsUsedInArgOrEnv`](https://docs.docker.com/reference/build-checks/secrets-used-in-arg-or-env/)
- [PostgreSQL image — Docker secrets (`*_FILE`)](https://hub.docker.com/_/postgres)
- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Trivy secret scanning](https://trivy.dev/latest/docs/scanner/secret/)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)

# Assignment 05 — Three-Tier Network with a Timed Restore

| Module | Chapter | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | 5 · Storage & Networking | Lab 05-01 (L09) · Lab 05-02 (L10) | 3 hours, take-home | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `postgres:17-alpine`, `adminer`, `nicolaka/netshoot`, your Orbit Bazaar images |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

| Part | What you prove | Points |
|---|---|---|
| **A** — The payouts platform | You can design and build a network layout from a written brief — including an admin tool that needs database access but must not widen exposure | 42 auto + 25 design |
| **B** — Restore drill | You can recover from data corruption within 15 minutes using your own backups — and notice what a restore does *not* undo | 18 auto + 15 log |

> **🤔 Why an admin tool?** Every real database gets a GUI sooner or later — and it is often the weakest
> door in. Giving it its own network and a loopback-only port is the difference between "convenient"
> and "breach".

### Your Scenario

The finance team at ***Orbit Bazaar*** (a fictional company) wants the seller-payouts service from
Assignment 02 next to a catalog on its own database, behind one web entry point, with a database admin
tool for the data analyst. Then the SRE lead runs a surprise corruption drill.

### The Brief

| Container (alias) | Image | Must reach | Must NOT reach | Published |
|---|---|---|---|---|
| `ob-pay-web` | `nginx:1.28-alpine` + your `nginx.conf` | `payouts-api`, `catalog-api` | the database | `127.0.0.1:8095 → 80` |
| `ob-pay-api` (`payouts-api`) | `orbitbazaar/seller-payouts:1.0.0` (Assignment 02) | — | the database | — |
| `ob-pay-catalog` (`catalog-api`) | `orbitbazaar/catalog-api:1.0.0` | `ob-pay-db` | — | — |
| `ob-pay-db` | `postgres:17-alpine`, volume `pay-db-data`, password from a file | — | the internet | — |
| `ob-pay-adminer` | `adminer:4.8.1` | `ob-pay-db` | `payouts-api`, `catalog-api` | `127.0.0.1:8096 → 8080` |

**Networks** (you name nothing else): `pay-app-net` (web ↔ APIs), `pay-data-net` (**internal**: catalog ↔
database), `pay-admin-net` (adminer ↔ database). Nginx routes `/api/payouts/` → `payouts-api:8090` and
`/api/catalog/` → `catalog-api:8000`, and serves a one-line `index.html` at `/`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**No earlier lab or assignment is needed.** The **Start here** block creates what this assignment starts from: the catalog API source and image `orbitbazaar/catalog-api:1.0.0`, and the `seller-payouts` source and image `orbitbazaar/seller-payouts:1.0.0` (built from **your own** Assignment 02 Dockerfile if it exists, otherwise from a working baseline). It only writes inside `~/labs/assignment-05` and is safe to run again.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it first)</summary>

```bash
mkdir -p ~/labs/assignment-05
cat > ~/labs/assignment-05/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Assignment 05 — Start here. Creates everything this assignment starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/labs/assignment-05}"; APP="$WORK/orbit-bazaar"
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
mkdir -p "$WORK/seller-payouts"
cat > "$WORK/seller-payouts/app.py" <<'OB_EOF'
"""Orbit Bazaar seller-payouts — how much each seller is paid this week."""
import os
import socket

from flask import Flask, jsonify, request

app = Flask(__name__)
APP_VERSION = os.getenv("APP_VERSION", "dev")
COMMISSION = float(os.getenv("COMMISSION_RATE", "0.08"))

SALES = {
    "kaveri-roasters": [449, 449, 898, 449],
    "ilkal-weavers": [1299, 2598],
    "namma-millets": [299, 598, 299, 299, 897],
}


@app.get("/health")
def health():
    return {"status": "ok"}


@app.get("/payouts")
def payouts():
    seller = request.args.get("seller")
    sellers = [seller] if seller else sorted(SALES)
    result = []
    for s in sellers:
        if s not in SALES:
            return jsonify(error=f"unknown seller {s}"), 404
        gross = sum(SALES[s])
        fee = round(gross * COMMISSION, 2)
        result.append({"seller": s, "orders": len(SALES[s]), "gross": gross, "commission": fee, "payout": round(gross - fee, 2)})
    return {"commission_rate": COMMISSION, "payouts": result}


@app.get("/version")
def version():
    return {"service": "seller-payouts", "version": APP_VERSION, "host": socket.gethostname()}
OB_EOF
cat > "$WORK/seller-payouts/requirements.txt" <<'OB_EOF'
flask==3.1.0
gunicorn==23.0.0
OB_EOF
ok "source files in seller-payouts"
mkdir -p "$WORK/seller-payouts"
cat > "$WORK/seller-payouts/.dockerignore" <<'OB_EOF'
local.env
tests/
docs/
data/
__pycache__/
*.pyc
.git
Dockerfile*
.dockerignore
OB_EOF
cat > "$WORK/seller-payouts/Dockerfile" <<'OB_EOF'
# Baseline Dockerfile (Assignment 02 reference) — your own one is used instead if it exists
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
LABEL org.opencontainers.image.title="seller-payouts" \
      org.opencontainers.image.version="$APP_VERSION" \
      org.opencontainers.image.source="https://git.orbitbazaar.example/finance/seller-payouts"
COPY app.py .
USER 10001
EXPOSE 8090
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD ["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8090/health', timeout=2).status == 200 else 1)"]
CMD ["gunicorn", "--bind", "0.0.0.0:8090", "--workers", "2", "--worker-tmp-dir", "/tmp", "app:app"]
OB_EOF
ok "source files in seller-payouts"
prev=$HOME/labs/assignment-02/seller-payouts
if [ -s "$prev/Dockerfile" ]; then cp "$prev/Dockerfile" "$WORK/seller-payouts/Dockerfile"; [ -f "$prev/.dockerignore" ] && cp "$prev/.dockerignore" "$WORK/seller-payouts/"; ok "seller-payouts: your own Dockerfile"; else ok "seller-payouts: baseline Dockerfile"; fi
image() {  # image <name:tag> <context> [build args…] — build only if it is missing
  local name=$1 ctx=$2; shift 2
  if ! docker image inspect "$name" >/dev/null 2>&1; then
    echo "  … building $name (the first build can take a few minutes)"
    docker build -q "$@" -t "$name" "$ctx" >/dev/null
  fi
  ok "image $name"
}
image orbitbazaar/catalog-api:1.0.0 "$APP/catalog-api" --build-arg APP_VERSION=1.0.0
image orbitbazaar/seller-payouts:1.0.0 "$WORK/seller-payouts" --build-arg APP_VERSION=1.0.0
echo "READY — the starting point for Assignment 05 is in $WORK"
START_SH
chmod +x ~/labs/assignment-05/start-lab.sh && ~/labs/assignment-05/start-lab.sh
```

</details>


```bash
export WORK=~/labs/assignment-05
mkdir -p "$WORK"/{secrets,backups,web/html} && chmod 700 "$WORK/secrets" && cd "$WORK"
docker image ls --format '{{.Repository}}:{{.Tag}}' | grep -E 'seller-payouts:1.0.0|catalog-api:1.0.0'
docker pull -q adminer:4.8.1 && docker pull -q nicolaka/netshoot:v0.13
```

✅ **Checkpoint:** both Orbit Bazaar images are listed; `adminer` and `netshoot` pulled.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — Build the Payouts Platform

> 🎫 **Ticket DKR-510 · from the finance platform team:** "Build it exactly to the brief. Then prove,
> with a who-can-reach-whom matrix, that the brief is really enforced."

### Requirements

| # | Requirement |
|---|---|
| A1 | The three networks, `pay-data-net` created with `--internal`, all labelled `app=orbit-bazaar` |
| A2 | The five containers exactly as in the brief: networks, aliases, published ports, labels `app=orbit-bazaar` and an `owner` |
| A3 | `ob-pay-db`: database `payouts`, user `payouts`, password from `secrets/db_password` via `POSTGRES_PASSWORD_FILE`; `ob-pay-catalog` connects with `DATABASE_URL_FILE` |
| A4 | `web/nginx.conf` (mounted read-only) that proxies both APIs using Docker's DNS resolver |
| A5 | `network-design.md`: a diagram (ASCII or Mermaid) of networks and containers, and a 5 × 5 **reachability matrix** produced with netshoot (`nc -z`) from inside each container's network namespace |
| A6 | Every published port bound to `127.0.0.1` |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Start from the storefront `nginx.conf` in Lab 05-02 — change the upstream names, ports and paths.
- A container joins its first network with `--network` at `docker run` and others with
  `docker network connect` (add `--alias` where needed).
- Matrix rows: run `docker run --rm --network container:<name> nicolaka/netshoot:v0.13 nc -z -w2 <target> <port>`
  for each target. Postgres listens on 5432, adminer on 8080, the APIs on 8090 and 8000, Nginx on 80.
- Adminer's login form: system **PostgreSQL**, server **ob-pay-db**, user **payouts**, database **payouts**.

</details>

---

## Part B — The Restore Drill

> 🎫 **Ticket DKR-511 · from the SRE lead:** "Take backups. At some point I will corrupt the database
> without warning. You have 15 minutes to restore it — and I will check for anything I left behind."

### Step B1 — Add the Payout History and Back Up

```bash
docker exec ob-pay-db psql -U payouts -d payouts -c "
  CREATE TABLE payout_runs (id serial PRIMARY KEY, week text NOT NULL, sellers int NOT NULL, total_rupees int NOT NULL);
  INSERT INTO payout_runs (week, sellers, total_rupees) VALUES ('2026-W48', 3, 812450), ('2026-W49', 3, 799120), ('2026-W50', 3, 845900);"
```

Now take **both** kinds of backup from Lab 05-01 into `~/labs/assignment-05/backups/`: a `pg_dump -Fc` file
and a volume archive of `pay-db-data` taken while the database is stopped.

### Step B2 — The Corruption (run it, or let a classmate run it for you)

<details>
<summary>👉 <b>Click to view</b> — create <code>corrupt.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/corrupt.sh" <<'CORRUPT_SH'
#!/usr/bin/env bash
# Assignment 05 — simulated corruption. Start your stopwatch when this finishes.
set -u
docker exec ob-pay-db psql -U payouts -d payouts -q -c "
  DROP TABLE IF EXISTS payout_runs;
  DELETE FROM products;
  CREATE TABLE IF NOT EXISTS ransom_note (msg text);
  INSERT INTO ransom_note VALUES ('your payouts are gone - send 5 BTC');" && \
echo "$(date '+%H:%M:%S') — database corrupted. Start the clock."
CORRUPT_SH
chmod +x "$WORK/corrupt.sh"
```

</details>

```bash
cd "$WORK" && ./corrupt.sh
```

Restore within 15 minutes. Write `restore-log.md` as you go: times, commands, what worked, what didn't.

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- `pg_restore --clean` recreates what is **in** the dump — and leaves alone what is not.
- A fully clean result may be easier with a fresh database (or a fresh volume from the archive) than
  with an in-place restore.
- Check the API, not just the table: `curl http://localhost:8095/api/catalog/products`.

</details>

<details>
<summary>👉 <b>Click to view</b> — <code>restore-log.md</code> template</summary>

```markdown
# Restore drill — ob-pay-db

| Time | What I did / saw |
|---|---|
| hh:mm:ss | Corruption finished |
| | |
| hh:mm:ss | Service verified working |

**Total time to restore:** mm:ss
**Backup used:** logical / physical — and why
**What the restore did NOT fix on its own, and how I found it:**
**What I would change in our backup setup:**
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment 05 — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/labs/assignment-05}"; NS=nicolaka/netshoot:v0.13
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
nets() { docker inspect "$1" --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}' 2>/dev/null | xargs -n1 | sort | xargs; }
reach() { docker run --rm --network "container:$1" "$NS" nc -z -w2 "$2" "$3" >/dev/null 2>&1; }
q() { docker exec ob-pay-db psql -U payouts -d payouts -tAc "$1" 2>/dev/null; }
c_nets()   { [ "$(docker network inspect pay-data-net --format '{{.Internal}}')" = "true" ] && docker network inspect pay-app-net pay-admin-net >/dev/null; }
c_member() { [ "$(nets ob-pay-web)" = "pay-app-net" ] && [ "$(nets ob-pay-api)" = "pay-app-net" ] && \
             [ "$(nets ob-pay-catalog)" = "pay-app-net pay-data-net" ] && [ "$(nets ob-pay-db)" = "pay-admin-net pay-data-net" ] && \
             [ "$(nets ob-pay-adminer)" = "pay-admin-net" ]; }
c_ports()  { p=$(docker ps --filter label=app=orbit-bazaar --format '{{.Names}} {{.Ports}}' | grep '^ob-pay-' | grep -- '->'); \
             [ "$(echo "$p" | wc -l)" = "2" ] && echo "$p" | grep -q 'ob-pay-web 127.0.0.1:8095->80' && echo "$p" | grep -q 'ob-pay-adminer 127.0.0.1:8096->8080'; }
c_proxy()  { curl -fs http://localhost:8095/api/payouts/payouts | grep -q payouts && curl -fs http://localhost:8095/api/catalog/health | grep -q connected; }
c_iso1()   { ! reach ob-pay-web ob-pay-db 5432 && ! reach ob-pay-api ob-pay-db 5432; }
c_iso2()   { reach ob-pay-adminer ob-pay-db 5432 && ! reach ob-pay-adminer catalog-api 8000; }
c_secret() { docker inspect ob-pay-db --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^POSTGRES_PASSWORD_FILE=' && \
             docker inspect ob-pay-catalog --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^DATABASE_URL_FILE='; }
c_backup() { ls "$WORK"/backups/*.dump >/dev/null 2>&1 && ls "$WORK"/backups/*.tgz >/dev/null 2>&1; }
c_restore(){ [ "$(q 'select count(*) from payout_runs')" = "3" ] && [ "$(q 'select count(*) from products')" -ge 4 ]; }
c_clean()  { [ "$(q "select count(*) from information_schema.tables where table_name='ransom_note'")" = "0" ]; }

line "Assignment 05 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — payouts platform"
check 6  "Networks exist; pay-data-net is internal"            "A1" c_nets
check 12 "Every container on exactly the right networks"       "A2 brief table" c_member
check 6  "Only web and adminer published, both on 127.0.0.1"    "A2, A6" c_ports
check 8  "Web proxies /api/payouts/ and /api/catalog/"          "A4" c_proxy
check 4  "Web and payouts-api cannot reach the database"       "A2" c_iso1
check 3  "Adminer reaches the database but not the APIs"       "A2" c_iso2
check 3  "Passwords via *_FILE only"                           "A3" c_secret
line "Part B — restore drill"
check 4  "A .dump and a .tgz backup exist"                     "Step B1" c_backup
check 8  "payout_runs (3 rows) and products restored"          "Step B2" c_restore
check 6  "Nothing left behind by the attacker"                 "What does --clean not remove?" c_clean
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40)"
for f in network-design.md restore-log.md; do [ -s "$WORK/$f" ] && line "📄 $f found" || line "📄 $f MISSING"; done
printf '%s' "$OUT" > "$WORK/assignment-result.txt"; echo "Saved to $WORK/assignment-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks when |
|---|---|---|
| **Part A — automatic checks** | 42 | All Part A lines ✅ |
| **Network design** | 25 | Clear diagram; a complete 5 × 5 matrix from real `nc` output; the matrix matches the brief, with any surprise explained |
| **Part B — automatic checks** | 18 | Data back, nothing left behind |
| **Restore log** | 15 | Honest timestamps; the choice of backup justified; the "left behind" problem found and explained; concrete improvements |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt`, `network-design.md`, `restore-log.md`, `web/nginx.conf`, and a text file with
every `docker network` and `docker run` command you used.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Nginx exits: `host not found in upstream` | `proxy_pass` uses a literal host name without a resolver/variable | Copy the `resolver` + `set $upstream` pattern from Lab 05-02 |
| `/api/payouts/payouts` returns 404 | The prefix is not stripped, or the upstream port is wrong | `rewrite ^/api/payouts/(.*)$ /$1 break;` and port **8090** |
| Adminer cannot log in: `could not translate host name` | Adminer is not on `pay-admin-net`, or the DB is not | Check both with `docker inspect … Networks` |
| `ob-pay-catalog` unhealthy after the restore | It cached nothing, but the `products` table was recreated with a different owner | Restore as user `payouts`; check `docker logs ob-pay-catalog` |
| Volume archive restore: Postgres starts with old data | Extracted into the existing volume without emptying it | Extract into a **new** volume, then start the database on it |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

```bash
docker rm -f ob-pay-web ob-pay-api ob-pay-catalog ob-pay-db ob-pay-adminer
docker network rm pay-app-net pay-data-net pay-admin-net
docker volume ls --filter name=pay-db   # remove the volumes you created when you no longer need them
```

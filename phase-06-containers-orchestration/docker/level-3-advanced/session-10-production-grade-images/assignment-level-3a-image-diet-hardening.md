# Assignment Level 3A — Image Diet & Hardening

| Level | Session | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Advanced | 10 · Production-Grade Images | Lab 0022 (Session 9) · Lab 0023 (Session 10) | 3 hours, take-home | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `node:26-alpine`, `hadolint`, `image-policy-check.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

| Part | What you prove | Points |
|---|---|---|
| **A** — Put `seller-dashboard` on a diet | You can take a fat, root, single-stage Node.js image to a small, hardened, multi-stage one — and measure every step | 40 auto + 20 report |
| **B** — Harden three Dockerfiles | You can apply the Orbit Bazaar standard to images in other languages and pass the gates | 20 auto + 20 notes |

> **🤔 Why measure every step?** A diet that says "lost 80%" convinces nobody. A table that shows
> *which change* saved *how much* teaches the next team what matters most — and it usually is not what
> they guess.

### Your Scenario

The seller success team at ***Orbit Bazaar*** (a fictional company) built a TypeScript dashboard API.
Their image is over a gigabyte, runs as root and fails every gate from Lab 0023. The platform team
also has three older Dockerfiles that must pass the gates before next month's audit.

### Naming

| Resource | Name |
|---|---|
| Working folder | `~/codekerdos/labs/assignment-3a` |
| Part A source and images | `seller-dashboard/`, `orbitbazaar/seller-dashboard:fat`, `orbitbazaar/seller-dashboard:1.0.0` |
| Part A container | `ob-seller-dashboard` on host port **3000** |
| Part B images | `ob-hard-1:1.0.0` (storefront), `ob-hard-2:1.0.0` (catalog-api), `ob-hard-3:1.0.0` (seller-payouts) |
| Documents | `diet-report.md`, `hardening-notes.md`, `hadolint-b1.txt` … `hadolint-b3.txt` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**No earlier lab or assignment is needed.** The **Start here** block creates what this assignment starts from: the image policy script (Lab 0023), the catalog API source (Lab 0010) and the `seller-payouts` source (Assignment Level 1). It only writes inside `~/codekerdos/labs/assignment-3a` and is safe to run again.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it first)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-3a
cat > ~/codekerdos/labs/assignment-3a/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Assignment Level 3A — Start here. Creates everything this assignment starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3a}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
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
echo "READY — the starting point for Assignment Level 3A is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/assignment-3a/start-lab.sh && ~/codekerdos/labs/assignment-3a/start-lab.sh
```

</details>


```bash
export WORK=~/codekerdos/labs/assignment-3a
export SRC="$WORK/seller-dashboard"
mkdir -p "$SRC/src" && cd "$WORK"
./image-policy-check.sh 2>&1 | head -1
ls "$WORK/orbit-bazaar/catalog-api/app/main.py" "$WORK/seller-payouts/app.py"
```

✅ **Checkpoint:** the policy script prints its usage line, and both source files exist (created by the
Start here block).

<details>
<summary>👉 <b>Click to view</b> — create the <code>seller-dashboard</code> project and its fat Dockerfile (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$SRC/package.json" <<'EOF'
{
  "name": "seller-dashboard",
  "version": "1.0.0",
  "description": "Orbit Bazaar seller dashboard API (TypeScript + Express)",
  "private": true,
  "license": "UNLICENSED",
  "main": "dist/server.js",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start": "node dist/server.js"
  },
  "dependencies": {
    "express": "4.21.2"
  },
  "devDependencies": {
    "@types/express": "4.17.21",
    "@types/node": "22.10.2",
    "typescript": "5.7.2"
  }
}
EOF

cat > "$SRC/tsconfig.json" <<'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true
  },
  "include": ["src"]
}
EOF

cat > "$SRC/src/server.ts" <<'EOF'
import express, { Request, Response } from "express";
import os from "os";

const app = express();
const port = Number(process.env.PORT ?? 3000);
const version = process.env.APP_VERSION ?? "dev";

const stats: Record<string, { orders: number; revenue: number; rating: number }> = {
  "kaveri-roasters": { orders: 412, revenue: 184988, rating: 4.7 },
  "ilkal-weavers": { orders: 96, revenue: 124704, rating: 4.9 },
  "namma-millets": { orders: 1310, revenue: 391690, rating: 4.5 },
};

app.get("/health", (_req: Request, res: Response) => {
  res.json({ status: "ok" });
});

app.get("/sellers/:id/stats", (req: Request, res: Response) => {
  const s = stats[req.params.id];
  if (!s) {
    res.status(404).json({ error: "unknown seller" });
    return;
  }
  res.json({ seller: req.params.id, ...s });
});

app.get("/version", (_req: Request, res: Response) => {
  res.json({ service: "seller-dashboard", version, host: os.hostname() });
});

const server = app.listen(port, () => console.log(`seller-dashboard ${version} listening on ${port}`));

process.on("SIGTERM", () => {
  console.log("seller-dashboard: SIGTERM received, closing server");
  server.close(() => process.exit(0));
});
EOF

cat > "$SRC/Dockerfile.fat" <<'EOF'
FROM node:22
COPY . /app
WORKDIR /app
RUN npm install
RUN npm run build
EXPOSE 3000
CMD npm start
EOF

# The team never committed a lock file. Generate one inside a Node container (no Node needed on your laptop):
docker run --rm -v "$SRC":/app -w /app node:26-alpine npm install --package-lock-only --no-audit --no-fund
ls -la "$SRC"
```

</details>

```bash
docker build -f "$SRC/Dockerfile.fat" -t orbitbazaar/seller-dashboard:fat "$SRC"
docker image ls orbitbazaar/seller-dashboard --format 'table {{.Tag}}\t{{.Size}}'
./image-policy-check.sh orbitbazaar/seller-dashboard:fat
```

✅ **Checkpoint:** `package-lock.json` now exists; the fat image is about **1.1–1.2 GB** and fails the
policy on several rules.

The service: `GET /health`, `GET /sellers/<id>/stats` (try `namma-millets`), `GET /version`. It reads
`PORT` (default 3000) and `APP_VERSION`, and closes cleanly on `SIGTERM`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — Put `seller-dashboard` on a Diet

> 🎫 **Ticket DKR-310 · from the seller success team:** "Our image is huge and the security gate
> blocks it. Make it pass — and tell us which change mattered most, so we do it right next time."

### Requirements

| # | Requirement |
|---|---|
| A1 | `seller-dashboard/Dockerfile` with **at least two stages**: one that installs all dependencies and compiles TypeScript, one runtime stage |
| A2 | Runtime stage based on `node:26-alpine` **pinned by digest**, with only **production** dependencies (`npm ci --omit=dev`) and the compiled `dist/` — no `typescript`, no `src/*.ts` |
| A3 | Runs as user `node`; code owned by root; exec-form `CMD ["node", "dist/server.js"]` |
| A4 | `HEALTHCHECK` calling `/health` (Node 26 has a built-in `fetch`) |
| A5 | OCI labels `title`, `version`, `revision` from build args; `APP_VERSION` set from the version |
| A6 | `orbitbazaar/seller-dashboard:1.0.0` is **≤ 200 MB** and **at least 75% smaller** than `:fat`, and passes `image-policy-check.sh` and hadolint |
| A7 | Container `ob-seller-dashboard` on port **3000**: healthy, `--read-only`, 128 MiB, 0.5 CPU, restart `unless-stopped`, labels `app=orbit-bazaar`, `owner=seller-success`; `docker stop` exits **0** |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- In the build stage: `npm ci` (all deps) → `COPY tsconfig.json src` → `npm run build`. In the runtime
  stage: `npm ci --omit=dev` again, then `COPY --from=build /app/dist ./dist`.
- Health check without curl:
  `CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]`
- `CMD npm start` is shell form **and** puts `npm` between Docker and your app.
- Build one change at a time and record the size after each in `diet-report.md`.

</details>

### `diet-report.md`

<details>
<summary>👉 <b>Click to view</b> — <code>diet-report.md</code> template</summary>

```markdown
# seller-dashboard — image diet

| Step | Change | Image size | Saved vs previous | Policy rules passing |
|---|---|---|---|---|
| 0 | Dockerfile.fat (node:22, npm install, root, shell CMD) | | — | /7 |
| 1 | node:22 → node:26-alpine | | | |
| 2 | Multi-stage: build stage + runtime stage | | | |
| 3 | npm ci --omit=dev in the runtime stage | | | |
| 4 | USER node, exec form, HEALTHCHECK, labels, pinned digest | | | |

## Which change saved the most, and why?
## What would you try next (and what would it cost)?
```

</details>

---

## Part B — Harden Three Dockerfiles

> 🎫 **Ticket DKR-311 · from the platform lead:** "These three Dockerfiles are from before the
> standard. Each must pass hadolint with no errors and the image policy — before the audit."

Create the three folders with their current (bad) Dockerfiles:

<details>
<summary>👉 <b>Click to view</b> — create the Part B folders (paste the whole block into your terminal, not into an editor)</summary>

```bash
B="$WORK/part-b"; mkdir -p "$B/1-storefront/html" "$B/2-catalog-api" "$B/3-seller-payouts"

# B1 — storefront: static marketing page on Nginx
echo '<!DOCTYPE html><title>Orbit Bazaar</title><h1>Orbit Bazaar — local sellers, delivered</h1>' > "$B/1-storefront/html/index.html"
cat > "$B/1-storefront/Dockerfile" <<'EOF'
FROM nginx:latest
COPY html/ /usr/share/nginx/html/
EXPOSE 80
EOF

# B2 — catalog-api: the catalog-api Dockerfile from the Start-here block, which never got a non-root user
cp -r "$WORK/orbit-bazaar/catalog-api/app" "$WORK/orbit-bazaar/catalog-api/requirements.txt" "$B/2-catalog-api/"
cat > "$B/2-catalog-api/Dockerfile" <<'EOF'
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app/ ./app/
EXPOSE 8000
CMD uvicorn app.main:app --host 0.0.0.0 --port 8000
EOF

# B3 — seller-payouts: someone "fixed" config by baking it in
cp "$WORK/seller-payouts/app.py" "$WORK/seller-payouts/requirements.txt" "$B/3-seller-payouts/"
cat > "$B/3-seller-payouts/Dockerfile" <<'EOF'
FROM python:3.13-slim
ENV PAYOUT_BANK_API_KEY=ob_live_FAKE_9f3c2a71d04e4b8c
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD gunicorn --bind 0.0.0.0:8090 app:app
EOF
find "$B" -name Dockerfile
```

</details>

### Requirements

| # | Requirement |
|---|---|
| B1 | Each Dockerfile fixed, built as `ob-hard-<n>:1.0.0`, passes `image-policy-check.sh` (default 300 MB limit) |
| B2 | hadolint output saved as `hadolint-b1.txt`, `hadolint-b2.txt`, `hadolint-b3.txt` — with **no `error` findings** (warnings you keep must be justified in the notes) |
| B3 | Each image actually works: B1 serves the page, B2 answers `/products`, B3 answers `/payouts` — show the `docker run` and `curl` you used |
| B4 | `hardening-notes.md`: for each Dockerfile, every change you made and the rule or risk it fixes |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- B1: Nginx's master process needs root for port 80. The `nginxinc/nginx-unprivileged:1.28-alpine` image
  runs as a non-root user and listens on **8080**.
- B2: slim Debian images have `useradd`: `RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app`.
- B3: a secret in `ENV` is visible to anyone who can pull the image (`docker image inspect`). Remove it —
  Lab 0025 shows how to pass secrets properly.
- `docker run --rm -i hadolint/hadolint:v2.12.0 < Dockerfile > hadolint-b1.txt`

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment Level 3A — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3a}"; SRC="$WORK/seller-dashboard"; POL="$WORK/image-policy-check.sh"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
I=orbitbazaar/seller-dashboard:1.0.0; F=orbitbazaar/seller-dashboard:fat
sz() { docker image inspect --format '{{.Size}}' "$1" 2>/dev/null || echo 0; }
c_image()   { docker image inspect "$I" >/dev/null; }
c_size()    { [ "$(sz "$I")" -le 209715200 ]; }
c_smaller() { f=$(sz "$F"); [ "$f" -gt 0 ] && [ $(( $(sz "$I") * 4 )) -le "$f" ]; }
c_nodev()   { ! docker run --rm --entrypoint sh "$I" -c 'ls /app/node_modules/typescript /app/src/server.ts' 2>/dev/null | grep -q .; }
c_stages()  { [ "$(grep -c '^FROM ' "$SRC/Dockerfile")" -ge 2 ] && grep -Eq '^FROM node:26-alpine@sha256:[0-9a-f]{64}' "$SRC/Dockerfile"; }
c_policyA() { "$POL" "$I"; }
c_running() { [ "$(docker inspect ob-seller-dashboard --format '{{.State.Health.Status}}')" = "healthy" ] && curl -fs http://localhost:3000/sellers/namma-millets/stats | grep -q orders; }
c_flags()   { [ "$(docker inspect ob-seller-dashboard --format '{{.HostConfig.ReadonlyRootfs}} {{.HostConfig.Memory}} {{index .Config.Labels "owner"}}')" = "true 134217728 seller-success" ]; }
c_stop()    {
  docker rm -f ob-verify-sd >/dev/null 2>&1; docker run -d --name ob-verify-sd "$I" >/dev/null || return 1; sleep 3
  docker stop ob-verify-sd >/dev/null; c=$(docker inspect ob-verify-sd --format '{{.State.ExitCode}}'); docker rm ob-verify-sd >/dev/null; [ "$c" = "0" ]; }
b_pol()     { "$POL" "ob-hard-$1:1.0.0"; }
b1() { b_pol 1; }; b2() { b_pol 2; }; b3() { b_pol 3; }
c_lint()    { for n in 1 2 3; do f="$WORK/hadolint-b$n.txt"; [ -f "$f" ] && ! grep -q ' error:' "$f" || return 1; done; }

line "Assignment Level 3A · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — seller-dashboard"
check 3 "Image orbitbazaar/seller-dashboard:1.0.0 exists"       "A6" c_image
check 6 "Image ≤ 200 MB"                                         "A2" c_size
check 5 "At least 75% smaller than :fat"                         "Keep :fat to compare against" c_smaller
check 6 "No typescript or .ts sources in the image"              "A2: npm ci --omit=dev; copy only dist/" c_nodev
check 4 "Multi-stage, runtime pinned to node:26-alpine@sha256"   "A1, A2" c_stages
check 7 "Passes image-policy-check.sh"                           "A3–A5" c_policyA
check 5 "ob-seller-dashboard healthy and serving stats"          "A7" c_running
check 2 "Read-only, 128 MiB, owner=seller-success"               "A7" c_flags
check 2 "A fresh container stops with exit code 0"               "A3: exec form" c_stop
line "Part B — three hardened Dockerfiles"
check 5 "ob-hard-1:1.0.0 (storefront) passes the policy"         "B1" b1
check 5 "ob-hard-2:1.0.0 (catalog-api) passes the policy"        "B1" b2
check 5 "ob-hard-3:1.0.0 (seller-payouts) passes the policy"     "B1" b3
check 5 "hadolint-b1..b3.txt saved with no error findings"       "B2" c_lint
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40)"
for f in diet-report.md hardening-notes.md; do [ -s "$WORK/$f" ] && line "📄 $f found" || line "📄 $f MISSING"; done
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
| **Part A — automatic checks** | 40 | All Part A lines ✅ |
| **Diet report** | 20 | Real sizes for every step; the biggest saving identified and explained; a sensible next step with its cost |
| **Part B — automatic checks** | 20 | All three images pass the policy; hadolint files saved, no errors |
| **Hardening notes** | 20 | Every change listed with the rule/risk it fixes; working `docker run` + `curl` proof for each image; justified kept warnings |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt`, `seller-dashboard/Dockerfile`, `diet-report.md`, the three fixed Dockerfiles
in `part-b/`, `hadolint-b1.txt` … `hadolint-b3.txt`, `hardening-notes.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `npm ci` fails: missing `package-lock.json` | The lock-file step in Before You Start was skipped | Run the `docker run … npm install --package-lock-only` line |
| `tsc: not found` in the build stage | `npm ci --omit=dev` used in the build stage | The build stage needs dev dependencies: plain `npm ci` |
| Runtime: `Cannot find module 'express'` | `node_modules` not installed in the runtime stage | `npm ci --omit=dev` in the runtime stage (or copy it from a deps stage) |
| B1 container exits: `bind() to 0.0.0.0:80 failed (13: Permission denied)` | Non-root Nginx on a port below 1024 | Use `nginx-unprivileged` (port 8080) and publish `-p 8082:8080` |
| B2: `PermissionError` at start-up | The app user cannot read files copied as root with restrictive modes | Default `COPY` modes are readable; check you did not `chmod 600` |
| Policy P6 fails for B1 | `nginx:latest` (Debian) is larger | The Alpine-based unprivileged image is well under 300 MB |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

```bash
docker rm -f ob-seller-dashboard 2>/dev/null
docker image rm orbitbazaar/seller-dashboard:fat ob-hard-1:1.0.0 ob-hard-2:1.0.0 ob-hard-3:1.0.0 2>/dev/null
```

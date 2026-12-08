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
| Project root | `~/labs/orbit-bazaar` — `compose.yaml`, `compose.override.yaml`, `compose.prod.yaml`, `.env`, `prod.env` |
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

- Lab 06-01 completed (`~/labs/orbit-bazaar/compose.yaml`, secrets, the four source folders)
- `ob-registry` from Lab 02-01 (start it again if needed)

```bash
cd ~/labs/orbit-bazaar && docker compose ls
docker start ob-registry 2>/dev/null; curl -s http://localhost:5000/v2/ && echo "registry OK"
ls secrets/
```

✅ **Checkpoint:** the `orbit-bazaar` project is listed (running or exited), `registry OK`, and both secret files exist.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
~/labs/orbit-bazaar/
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

### Step 0 — Variables

```bash
export WORK=~/labs/lab-06-02
export APP=~/labs/orbit-bazaar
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

### Step 1 — Write the Three Files and the Variables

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

### Step 2 — Start Development and Work With `watch`

```bash
docker compose up -d --build
sleep 60; docker compose ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
curl -s http://localhost:8000/version; echo
```

In a **second terminal**, start the watcher and leave it running:

```bash
cd ~/labs/orbit-bazaar && docker compose watch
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

### Step 3 — Tools Only When You Ask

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

### Step 4 — See Exactly What Production Will Run

```bash
cd "$APP"
docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml config > "$WORK/prod-rendered.yaml"
grep -nE 'image:|published:|build:|memory:|max-size|read_only' "$WORK/prod-rendered.yaml" | head -30
env -u TAG docker compose --env-file /dev/null -f compose.yaml -f compose.prod.yaml config --quiet
```

### Step 5 — Build, Push and Deploy 1.2.0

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

### Step 6 — Three Workers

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

### Step 7 — Release 1.2.1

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

### Step 8 — Roll Back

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
WORK="${WORK:-$HOME/labs/lab-06-02}"; APP="${APP:-$HOME/labs/orbit-bazaar}"; B="$WORK/broken"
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
WORK="${WORK:-$HOME/labs/lab-06-02}"; APP="${APP:-$HOME/labs/orbit-bazaar}"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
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
check 5  "Three notifier-worker replicas in prod"              "Step 6 (re-run it after the rollback)" c_scaled
check 5  "Separate dev and prod database volumes"              "-p orbit-bazaar-prod" c_volumes
check 5  "adminer not left running"                            "Step 3" c_noadmin
check 10 "incidents.md covers INC-1 to INC-4"                  "Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 70 ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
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
| **Pass mark** | **70 / 100** |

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
./break.sh reset 2>/dev/null; cd ~/labs/orbit-bazaar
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

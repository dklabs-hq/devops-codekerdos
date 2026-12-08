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
| Project root (where `compose.yaml` lives) | `~/labs/orbit-bazaar` |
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

- Chapter 5 completed and cleaned up (no `ob-*` containers left running)
- The four source folders in `~/labs/orbit-bazaar` with their Dockerfiles (Labs 02-02, 03-01, 03-02, 05-02)

```bash
docker compose version
ls ~/labs/orbit-bazaar/*/Dockerfile
docker ps --format '{{.Names}}' | grep -E '^ob-' || echo "no ob-* containers running (good)"
ss -ltn | grep -q '127.0.0.1:8080 ' && echo "port 8080 BUSY" || echo "port 8080 free"
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Compose | First line | `Docker Compose version v2.x` or newer |
| Sources | `ls` | Four `Dockerfile`s: catalog-api, notifier-worker, orders-api, storefront |
| Clean | Last two lines | `no ob-* containers running (good)` and `port 8080 free` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
~/labs/orbit-bazaar/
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

### Step 0 — Variables and Secrets

```bash
export WORK=~/labs/lab-06-01
export APP=~/labs/orbit-bazaar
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

### Step 1 — Write `compose.yaml`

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

### Step 2 — Validate, Build, Start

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

### Step 3 — Look Around

```bash
docker compose ls
docker compose ps --all --format '{{.Name}} → service {{.Service}}'
docker network ls --filter label=com.docker.compose.project=orbit-bazaar --format '{{.Name}} internal={{.Internal}}'
docker volume ls --filter label=com.docker.compose.project=orbit-bazaar
docker compose images
docker compose top catalog-api
```

### Step 4 — Logs, Shells, the Database, One-Off Commands

```bash
docker compose logs --tail 3 catalog-api orders-api
docker compose exec catalog-api python -c "import os; print('reads', os.environ['DATABASE_URL_FILE'])"
docker compose exec postgres psql -U catalog -d catalog -c "SELECT count(*) AS products FROM products;"
docker compose exec redis redis-cli LLEN orders:events
docker compose run --rm --no-deps catalog-api python -c "print('one-off container, removed afterwards')"
```

### Step 5 — Restart, Stop, Down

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

### Step 6 — Break the Start Order on Purpose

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

### Step 7 — Put It Back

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

### Step 8 — Rebuild and Redeploy One Service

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
WORK="${WORK:-$HOME/labs/lab-06-01}"; APP="${APP:-$HOME/labs/orbit-bazaar}"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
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
check 5  "catalog-api 1.1.1 with OB-COORG-HONEY"            "Part D" c_version
check 5  "Named volume orbit-bazaar_postgres-data exists"   "volumes: postgres-data" c_volume
check 5  "catalog-api started without restarts"             "Step 7: service_healthy" c_restarts
check 5  "runbook.md and incidents.md written"              "Part B and Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 70 ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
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
| **Pass mark** | **70 / 100** |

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
| `secret "db_url" … no such file` | Secrets were not created, or you are in the wrong folder | Run Step 0; run Compose from `~/labs/orbit-bazaar` |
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
cd ~/labs/orbit-bazaar && docker compose stop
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

# 0019 — Docker Compose: the Whole Stack in One File

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 7 · Docker Compose | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Free | Docker Compose v2+ (`docker compose`), `nginx:1.30-alpine`, `node:26-alpine`, `redis:8.2-alpine` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: 40 flags in someone's shell history

In lab 0018 you built a three-tier shop with about a dozen long `docker run` and `docker network`
commands. One forgotten `--network` took the whole site down. **Docker Compose** describes the entire
stack (services, networks, volumes, health checks, limits) in **one YAML file** that lives in git.
`docker compose up` makes reality match the file; `docker compose down` removes it.

| `docker run` world | Compose world |
|---|---|
| A script or a wiki page of commands | `compose.yaml`, reviewed like code |
| You create networks and volumes first | Declared once; created automatically |
| Start order is up to you | `depends_on` with `condition: service_healthy` |
| Container names you typed | Service names (`web`, `api`, `cache`) are DNS names |
| Redeploy = remember every flag | `docker compose up -d` recreates only what changed |

![compose.yaml describes three services: web on front and back networks publishing 127.0.0.1:8080, api on back built from ./api, cache on back with the cache-data volume; back is internal; arrows show depends_on with service_healthy from web to api to cache](images/0019-compose-stack.svg)

### Your scenario

> 🎫 **Ticket OB-701 · from the platform lead:** "No more shell-history deployments. Turn the three-tier
> shop from lab 0018 into one `compose.yaml` with the same security rules: internal back network,
> localhost-only entry point, health-checked start order, limits, log rotation and labels."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a `compose.yaml` with services, networks, volumes, health checks and `depends_on`
- Build an image from Compose and pin its tag with a required variable
- Operate a stack: `up`, `ps`, `logs`, `exec`, `config`, redeploy one service, `down`
- Explain the difference between `down` and `down -v`
- Diagnose a missing required variable

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Session 6 done | You know the three-tier layout from [0018](../session-06-networking/0018-multi-tier-network.md) |
| Compose plugin | `docker compose version` prints a version |
| Port 8080 free | Remove lab 0018's containers if they still run |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here: the Project Folder

```bash
mkdir -p ~/codekerdos/labs/0019/orbit-bazaar/{api,web} && cd ~/codekerdos/labs/0019/orbit-bazaar
docker rm -f ob-web ob-api ob-cache ob-outsider 2>/dev/null
docker compose -p orbit-bazaar down -v 2>/dev/null; true

cat > api/api.js <<'EOF'
const http = require("http"), net = require("net");
const VERSION = process.env.APP_VERSION || "dev";
function pingCache(cb) {
  const s = net.connect({ host: process.env.CACHE_HOST || "cache", port: 6379, timeout: 1500 });
  s.on("connect", () => s.write("PING\r\n"));
  s.on("data", d => { cb(d.toString().trim()); s.end(); });
  s.on("error", e => cb("ERROR " + e.code));
  s.on("timeout", () => { cb("ERROR timeout"); s.destroy(); });
}
http.createServer((req, res) => pingCache(r => {
  res.setHeader("Content-Type", "application/json");
  res.end(JSON.stringify({ service: "catalog-api", version: VERSION, cache: r }) + "\n");
})).listen(3000, "0.0.0.0", () => console.log(`catalog-api ${VERSION} listening on 0.0.0.0:3000`));
process.on("SIGTERM", () => process.exit(0));
EOF

cat > api/Dockerfile <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY api.js .
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:3000/ || exit 1
CMD ["node", "api.js"]
EOF

cat > web/default.conf <<'EOF'
server {
    listen 80;
    location = /health { return 200 "ok\n"; }
    location /api/ { proxy_pass http://api:3000/; }
    location / { return 200 "Orbit Bazaar web tier (compose)\n"; }
}
EOF

echo "APP_VERSION=1.0" > .env
tree -a ~/codekerdos/labs/0019/orbit-bazaar
```

**🔍 What it is:** the same app as lab 0018, now as a **project folder**: the API's code and Dockerfile, the
web config, and a `.env` file. Compose reads `.env` from the project folder automatically. Notice that the
API now finds the cache at `cache` and Nginx finds the API at `api`: in Compose, **service names are DNS
names**.

---

### ⭐ Step 1 — Write `compose.yaml`

```bash
cat > ~/codekerdos/labs/0019/orbit-bazaar/compose.yaml <<'EOF'
name: orbit-bazaar

# Shared settings, reused with YAML anchors (&name … *name)
x-logging: &default-logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }

services:
  web:
    image: nginx:1.30-alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - type: bind
        source: ./web/default.conf
        target: /etc/nginx/conf.d/default.conf
        read_only: true
    networks: [front, back]
    depends_on:
      api:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/health"]
      interval: 10s
      timeout: 3s
      retries: 3
    restart: unless-stopped
    deploy:
      resources:
        limits: { cpus: "0.50", memory: 128M }
    logging: *default-logging
    labels: { app: orbit-bazaar, tier: web, owner: platform }

  api:
    build: ./api
    image: ob/catalog-api:${APP_VERSION:?set APP_VERSION in .env}
    environment:
      APP_VERSION: ${APP_VERSION}
      CACHE_HOST: cache
    networks: [back]
    depends_on:
      cache:
        condition: service_healthy
    read_only: true
    restart: unless-stopped
    deploy:
      resources:
        limits: { cpus: "0.50", memory: 128M }
    logging: *default-logging
    labels: { app: orbit-bazaar, tier: api, owner: catalog }

  cache:
    image: redis:8.2-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - cache-data:/data
    networks: [back]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped
    deploy:
      resources:
        limits: { cpus: "0.50", memory: 128M }
    logging: *default-logging
    labels: { app: orbit-bazaar, tier: cache, owner: platform }

networks:
  front: {}
  back:
    internal: true

volumes:
  cache-data:
    labels: { app: orbit-bazaar, backup: daily }
EOF
cd ~/codekerdos/labs/0019/orbit-bazaar
docker compose config --quiet && echo "compose.yaml is valid"
docker compose config --services
```

**🔍 The parts that matter**

| Part | What it does |
|---|---|
| `name: orbit-bazaar` | The **project** name: prefix for containers, networks and volumes |
| `build: ./api` + `image: ob/catalog-api:${APP_VERSION:?…}` | Build from `./api` and tag it with the version from `.env`. `:?` makes the variable **required** |
| `networks: [front, back]` · `back: internal: true` | The same tiers as lab 0018, declared instead of typed |
| `depends_on: … condition: service_healthy` | Start `api` only after `cache` is **healthy**, and `web` only after `api` is |
| `deploy.resources.limits` | CPU and memory limits (Compose applies them on a single host too) |
| `x-logging` + `*default-logging` | One logging block, reused three times |
| `volumes: cache-data` | A named volume, created on first `up`, kept on `down` |

✅ **Checkpoint:** `compose.yaml is valid`, then `cache`, `api`, `web`.

---

### ⭐ Step 2 — Bring It Up

```bash
docker compose up -d --build
docker compose ps
curl -s http://localhost:8080/
curl -s http://localhost:8080/api/
```

**🔍 What happened:** Compose built the API image, created two networks and a volume (all prefixed
`orbit-bazaar_`), then started `cache`, waited until it was **healthy**, started `api`, waited again, then
started `web`. Read the `up` output: you can see the order.

✅ **Checkpoint:** three services `Up … (healthy)`; `Orbit Bazaar web tier (compose)`; and
`{"service":"catalog-api","version":"1.0","cache":"+PONG"}`.

---

### ⭐ Step 3 — Day-Two Operations

```bash
docker compose logs --tail 5 api
docker compose exec cache redis-cli INFO server | head -5
docker compose top api
docker network ls --filter label=com.docker.compose.project=orbit-bazaar
docker compose port web 80
docker inspect orbit-bazaar-api-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} Memory={{.HostConfig.Memory}} Log={{index .HostConfig.LogConfig.Config "max-size"}}'
```

**🔍 What you see:** every command takes the **service** name, not the container name. Containers are named
`<project>-<service>-<number>` (e.g. `orbit-bazaar-api-1`). `docker compose port` confirms the only published
port is `127.0.0.1:8080`.

✅ **Checkpoint:** API logs show `listening`, Redis info prints, `127.0.0.1:8080`, and
`ReadOnly=true Memory=134217728 Log=10m`.

---

### ⭐ Step 4 — Change One Service, Redeploy Only That One

```bash
sed -i 's/APP_VERSION=1.0/APP_VERSION=1.1/' .env
docker compose up -d --build
docker compose ps --format 'table {{.Service}}\t{{.Status}}\t{{.CreatedAt}}'
curl -s http://localhost:8080/api/
```

**🔍 What happened:** Compose compared the file (and `.env`) with what's running. Only `api` changed, so only
`api` was rebuilt and recreated; `cache` and `web` kept running. This is how teams deploy a new version.

✅ **Checkpoint:** `"version":"1.1"`, and `cache` still shows its original creation time.

---

### ⭐ Step 5 — `down` vs `down -v`

```bash
docker compose exec cache redis-cli SET flash-sale "40%"
docker compose down
docker volume ls --filter name=orbit-bazaar_cache-data
docker compose up -d
docker compose exec cache redis-cli GET flash-sale
```

**🔍 What happened:** `down` removed containers and networks but **kept** the named volume, so the data came
back with the next `up`. `docker compose down -v` would also delete the volume, and the data with it.

> ⚠️ `docker compose down -v` on a server deletes the database. Treat `-v` like `rm -rf`.

✅ **Checkpoint:** the volume is still listed after `down`, and `GET flash-sale` returns `"40%"`.

Ticket OB-701 is done. Leave the stack running for `verify.sh`.

---

### 🚀 Step 6 — Two API Containers Behind the Proxy  ·  *stretch*

```bash
docker compose up -d --scale api=2
docker compose ps api
docker compose exec web nslookup api
docker compose restart web
for i in 1 2 3 4; do curl -s http://localhost:8080/api/ ; done
docker compose up -d --scale api=1
```

**🔍 What it means:** two `api` containers share the DNS name `api`. After a restart, Nginx resolves both
and spreads requests across them. (This is also why services that need scaling must **not** set a fixed
`container_name`.)

---

## 🧪 Fix-it: "Compose Refuses to Start"  ·  ~5 min

> 🎫 **Incident OB-702:** "A teammate cleaned up 'useless dotfiles' in the project folder. Now every
> Compose command fails before doing anything."

```bash
cd ~/codekerdos/labs/0019/orbit-bazaar
mv .env /tmp/ob-dotenv-backup
docker compose up -d
docker compose ps
```

1. Read the error. Which variable, and which line of `compose.yaml`, causes it?
2. Why is it good that Compose refuses instead of starting with an empty value?
3. Fix it (recreate `.env` with version `1.1`, don't just move the backup), prove the stack is healthy, and
   remove `/tmp/ob-dotenv-backup`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `required variable APP_VERSION is missing a value: set APP_VERSION in .env`. It comes from the `api`
   service's line `image: ob/catalog-api:${APP_VERSION:?set APP_VERSION in .env}`.
2. With `:?` Compose stops at once with a clear message, instead of building and running an image tagged
   `ob/catalog-api:` (empty), which would fail later and more confusingly.
3. ```bash
   cd ~/codekerdos/labs/0019/orbit-bazaar
   echo "APP_VERSION=1.1" > .env
   docker compose up -d
   sleep 15; docker compose ps
   rm /tmp/ob-dotenv-backup
   ```
   Every service is `Up`, with `(healthy)` where it has a health check.

</details>

```bash
cat > ~/codekerdos/labs/0019/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0019/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0019/incident.md <<'EOF'
Symptom: every docker compose command failed with "required variable APP_VERSION is missing a value: set APP_VERSION in .env"
Cause:   a teammate moved .env away as a useless dotfile; compose.yaml uses image: ob/catalog-api:${APP_VERSION:?...}, so Compose refuses to run without the variable instead of using an empty tag
Fix:     recreated .env with echo "APP_VERSION=1.1" > .env, ran docker compose up -d, docker compose ps shows every service Up (healthy), and removed /tmp/ob-dotenv-backup
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0019/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- `compose.yaml` lives in git next to the code; changes are reviewed; servers deploy with
  `docker compose pull && docker compose up -d`.
- Images in production are **pulled by version** (or digest), not built on the server (Session 14).
- Every service has a health check, `restart`, limits, log rotation and labels; start order uses
  `condition: service_healthy`.
- Only the entry point has `ports:`, bound to `127.0.0.1` or a private IP.
- `down -v` is never part of a deploy script.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0019
cat > ~/codekerdos/labs/0019/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0019 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0019/verify-result.txt for submission.
set -u
LAB=0019; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-52s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-52s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -ge 3 ]; }
P="$DIR/orbit-bazaar"
dc() { docker compose --project-directory "$P" -p orbit-bazaar "$@"; }
health() { ci "orbit-bazaar-$1-1" '{{if .State.Health}}{{.State.Health.Status}}{{end}}'; }
c_valid()    { dc config --quiet; }
c_healthy()  { [ "$(health cache)" = healthy ] && [ "$(health api)" = healthy ] && [ "$(health web)" = healthy ]; }
c_chain()    { curl -fsS --max-time 5 http://localhost:8080/api/ | grep -q '"version":"1.1".*+PONG'; }
c_ports()    { [ "$(dc port web 80)" = "127.0.0.1:8080" ] && [ -z "$(docker port orbit-bazaar-api-1)" ] && [ -z "$(docker port orbit-bazaar-cache-1)" ]; }
c_internal() { [ "$(docker network inspect orbit-bazaar_back --format '{{.Internal}}')" = true ]; }
c_depends()  { dc config | grep -q 'condition: service_healthy'; }
c_limits()   { for s in web api cache; do [ "$(ci orbit-bazaar-$s-1 '{{.HostConfig.Memory}}')" = 134217728 ] || return 1; done; }
c_logs()     { for s in web api cache; do ci orbit-bazaar-$s-1 '{{index .HostConfig.LogConfig.Config "max-size"}}' | grep -q 10m || return 1; done; }
c_apiro()    { [ "$(ci orbit-bazaar-api-1 '{{.HostConfig.ReadonlyRootfs}}')" = true ] && [ "$(ci orbit-bazaar-api-1 '{{.Config.User}}')" = node ]; }
c_volume()   { docker volume inspect orbit-bazaar_cache-data && [ "$(docker exec orbit-bazaar-cache-1 redis-cli GET flash-sale)" = "40%" ]; }
c_env()      { grep -qx 'APP_VERSION=1.1' "$P/.env" && [ ! -e /tmp/ob-dotenv-backup ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 5  core    "compose.yaml is valid"                          "docker compose config" c_valid
check 15 core    "web, api and cache are all healthy"             "Step 2; docker compose ps" c_healthy
check 15 core    "Chain works with version 1.1"                   "Step 4: APP_VERSION=1.1, up -d --build" c_chain
check 10 core    "Only web publishes, on 127.0.0.1:8080"          "ports: [\"127.0.0.1:8080:80\"] on web only" c_ports
check 5  core    "back network is internal"                       "networks: back: internal: true" c_internal
check 5  core    "depends_on uses service_healthy"                "Step 1" c_depends
check 10 core    "128 MiB limit on every service"                 "deploy.resources.limits.memory: 128M" c_limits
check 5  core    "Log rotation on every service"                  "logging: *default-logging" c_logs
check 5  core    "API read-only, non-root"                        "read_only: true; USER node in the Dockerfile" c_apiro
check 10 core    "Volume kept data across down/up"                "Step 5" c_volume
check 5  core    "Fix-it: .env recreated, backup removed"         "Fix-it" c_env
check 10 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0019/verify.sh.tmp ~/codekerdos/labs/0019/verify.sh && chmod +x ~/codekerdos/labs/0019/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0019/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0019/verify.sh
```

| Check | Points |
|---|---|
| Valid file, healthy services, working chain | 35 |
| Security layout: ports, internal network, start order | 20 |
| Limits, log rotation, hardened API | 20 |
| Volume, Fix-it, `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `yaml: line N: mapping values are not allowed here` / `did not find expected key` | Indentation (tabs, or wrong number of spaces) | YAML needs **spaces**; compare with the block; `docker compose config` shows the line |
| `dependency failed to start: container … is unhealthy` | A dependency's health check fails | `docker compose logs <service>`; `docker inspect … .State.Health` |
| `Bind for 127.0.0.1:8080 failed: port is already allocated` | Lab 0018 or another lab still runs | `docker ps --filter publish=8080`; remove it |
| `/api/` returns `502` | `api` not healthy yet, or not on `back` | `docker compose ps`; check `networks:` |
| `required variable APP_VERSION is missing a value` | `.env` missing or variable not set | The Fix-it |
| Changes to `api.js` don't appear | Image not rebuilt | `docker compose up -d --build` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
cd ~/codekerdos/labs/0019/orbit-bazaar && docker compose down
```

Add `-v` only if you also want to delete the cache volume.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `compose.yaml` = the whole stack as reviewed code: services, networks, volumes, health, limits, logs, labels.
- Service names are DNS names; the project name prefixes everything.
- `depends_on` + `condition: service_healthy` gives a real start order.
- `${VAR:?message}` makes required settings fail early and clearly.
- `up -d` recreates only what changed; `down` keeps volumes; `down -v` deletes data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Compose overview](https://docs.docker.com/compose/) · [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Control startup order](https://docs.docker.com/compose/how-tos/startup-order/) · [Interpolation](https://docs.docker.com/reference/compose-file/interpolation/)
- [`docker compose` CLI](https://docs.docker.com/reference/cli/docker/compose/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0020 — Compose for Dev and Prod: Overrides, Profiles and Secrets](0020-compose-environments.md)

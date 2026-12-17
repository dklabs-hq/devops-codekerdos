# 0020 — Compose for Dev and Prod: Overrides, Profiles and Secrets

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 7 · Docker Compose | ⭐ Core 40 min · 🚀 Stretch 10 min | 🟢 Free | Docker Compose v2+, `nginx:1.30-alpine`, `node:26-alpine`, `redis:8.2-alpine` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

The **same** app runs differently on a laptop and on a server:

| | Developer laptop | Production server |
|---|---|---|
| Code | Mounted from the folder: edit, restart, see it | Baked into a versioned image |
| Debug ports | API and cache reachable from the laptop | Only the entry point |
| Logging | Verbose | Normal, rotated |
| Hardening | Relaxed | Read-only, limits, restart policy |

Copying `compose.yaml` into two diverging files leads to drift. Compose's answer is **layers of files**:

```text
compose.yaml           ← the app itself: services, networks, secrets (shared by everyone)
compose.override.yaml  ← dev extras: loaded AUTOMATICALLY by "docker compose up"
compose.prod.yaml      ← prod extras: loaded only when you ask: -f compose.yaml -f compose.prod.yaml
```

Plus three more tools:

| Tool | What it's for |
|---|---|
| **`.env`** | Variables for the Compose file itself (`${APP_VERSION}`) |
| **`env_file:`** | Settings passed **into** a container (log level, feature flags) |
| **`secrets:`** | Sensitive values mounted as **files** at `/run/secrets/<name>`, never as environment variables |
| **`profiles:`** | Optional services (debug tools) that start only when asked |

![compose.yaml is merged with compose.override.yaml for development and with compose.prod.yaml for production; secrets are mounted as files under /run/secrets; the tools profile adds a debug container only when requested](images/0020-compose-layers.svg)

### Your scenario

> 🎫 **Ticket OB-703 · from the platform lead:** "Developers want live code reload and debug ports; ops
> wants a locked-down production stack. One codebase, no copy-paste Compose files. And the API's
> partner token must never appear in `docker inspect`."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Split a stack into a base file, an automatic dev override and a production file
- See the merged result with `docker compose config`
- Pass container settings with `env_file`, and secrets as files with `secrets:`
- Start optional tools with `profiles:`
- Diagnose a production deploy that accidentally loaded the dev override

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0019](0019-compose-full-stack.md) done | You can read and run a `compose.yaml` |
| Ports 8082, 3000, 6379 free on `127.0.0.1` | Stop lab 0019's stack: `cd ~/codekerdos/labs/0019/orbit-bazaar && docker compose down` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here: the Project

<details>
<summary>🏁 <b>Click to view</b> — create the project files (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0020/ob-env/{api,web,config,secrets} && cd ~/codekerdos/labs/0020/ob-env
docker compose -p ob-env down 2>/dev/null; true

cat > api/api.js <<'EOF'
const http = require("http"), net = require("net"), fs = require("fs");
const VERSION = process.env.APP_VERSION || "dev";
let token = "missing";
try { if (fs.readFileSync(process.env.PARTNER_TOKEN_FILE, "utf8").trim().length > 10) token = "loaded"; } catch (e) {}
function pingCache(cb) {
  const s = net.connect({ host: "cache", port: 6379, timeout: 1500 });
  s.on("connect", () => s.write("PING\r\n"));
  s.on("data", d => { cb(d.toString().trim()); s.end(); });
  s.on("error", e => cb("ERROR " + e.code));
  s.on("timeout", () => { cb("ERROR timeout"); s.destroy(); });
}
http.createServer((req, res) => pingCache(r => {
  res.setHeader("Content-Type", "application/json");
  res.end(JSON.stringify({ service: "catalog-api", version: VERSION, mode: process.env.NODE_ENV,
    log_level: process.env.LOG_LEVEL, partner_token: token, cache: r }) + "\n");
})).listen(3000, "0.0.0.0", () => console.log(`catalog-api ${VERSION} (${process.env.NODE_ENV}) listening`));
process.on("SIGTERM", () => process.exit(0));
EOF

cat > api/Dockerfile <<'EOF'
FROM node:26-alpine
ENV NODE_ENV=production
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
    location / { return 200 "Orbit Bazaar (ob-env)\n"; }
}
EOF

cat > config/api.env <<'EOF'
LOG_LEVEL=info
FEATURE_FLASH_SALE=true
EOF

tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32 > secrets/partner_token.txt
chmod 700 secrets && chmod 644 secrets/partner_token.txt
echo "APP_VERSION=2.0" > .env
```

</details>

---

### ⭐ Step 1 — Three Compose Files

```bash
cd ~/codekerdos/labs/0020/ob-env

cat > compose.yaml <<'EOF'
# The app itself, shared by every environment
name: ob-env

services:
  web:
    image: nginx:1.30-alpine
    ports: ["127.0.0.1:8082:80"]
    volumes:
      - { type: bind, source: ./web/default.conf, target: /etc/nginx/conf.d/default.conf, read_only: true }
    networks: [front, back]
    depends_on: { api: { condition: service_healthy } }
    healthcheck: { test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/health"], interval: 10s }

  api:
    image: ob/catalog-api:${APP_VERSION:?set APP_VERSION in .env}
    env_file: [./config/api.env]
    environment:
      APP_VERSION: ${APP_VERSION}
      PARTNER_TOKEN_FILE: /run/secrets/partner_token
    secrets: [partner_token]
    networks: [back]
    depends_on: { cache: { condition: service_healthy } }

  cache:
    image: redis:8.2-alpine
    volumes: [cache-data:/data]
    networks: [back]
    healthcheck: { test: ["CMD", "redis-cli", "ping"], interval: 5s, retries: 5 }

  redis-tools:
    image: redis:8.2-alpine
    profiles: [tools]
    command: ["sleep", "infinity"]
    networks: [back]

networks:
  front: {}
  back: { internal: true }

volumes:
  cache-data: {}

secrets:
  partner_token:
    file: ./secrets/partner_token.txt
EOF

cat > compose.override.yaml <<'EOF'
# Developer laptop extras: loaded automatically by "docker compose up"
services:
  api:
    build: ./api
    environment:
      NODE_ENV: development
      LOG_LEVEL: debug
    volumes:
      - { type: bind, source: ./api/api.js, target: /app/api.js, read_only: true }
    ports: ["127.0.0.1:3000:3000"]
    networks: [back, front]
  cache:
    ports: ["127.0.0.1:6379:6379"]
    networks: [back, front]
EOF

cat > compose.prod.yaml <<'EOF'
# Production extras: docker compose -f compose.yaml -f compose.prod.yaml …
x-logging: &logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }

services:
  web:
    restart: unless-stopped
    deploy: { resources: { limits: { cpus: "0.50", memory: 128M } } }
    logging: *logging
  api:
    environment:
      NODE_ENV: production
    read_only: true
    restart: unless-stopped
    deploy: { resources: { limits: { cpus: "0.50", memory: 128M } } }
    logging: *logging
  cache:
    command: ["redis-server", "--appendonly", "yes"]
    restart: unless-stopped
    deploy: { resources: { limits: { cpus: "0.50", memory: 256M } } }
    logging: *logging
EOF
ls
```

**🔍 Read the three files side by side:** the base file has no build, no debug ports and no hardening. The
override adds a **build**, the **live code mount**, **debug ports** and verbose logging. The prod file adds
**restart policies, limits, log rotation and read-only** and nothing else.

> 💡 Why do the dev API and cache also join `front`? `back` is internal, and Docker can't publish ports from
> a container that's only on an internal network. The debug ports need a second, normal network.

---

### ⭐ Step 2 — See What Each Environment Really Gets

```bash
docker compose config > merged-dev.yaml
docker compose -f compose.yaml -f compose.prod.yaml config > merged-prod.yaml
diff <(grep -E 'NODE_ENV|published|read_only|restart|target: /app' merged-dev.yaml) \
     <(grep -E 'NODE_ENV|published|read_only|restart|target: /app' merged-prod.yaml)
```

**🔍 What it shows:** `docker compose config` prints the **merged** result, exactly what Compose will run.
Dev has debug ports (`3000`, `6379`), the `/app/api.js` mount and `development`; prod has `restart`,
`read_only` and `production`. Always check `config` before a production deploy.

✅ **Checkpoint:** `merged-dev.yaml` and `merged-prod.yaml` exist, and the diff shows those differences.

---

### ⭐ Step 3 — Develop With Live Code

```bash
docker compose up -d --build
docker compose ps
curl -s http://localhost:8082/api/
curl -s http://localhost:3000/          # debug port, dev only

sed -i 's/service: "catalog-api"/service: "catalog-api (edited live)"/' api/api.js
docker compose restart api
sleep 4; curl -s http://localhost:3000/
```

**🔍 What happened:** the API runs your folder's `api.js` through the bind mount, so a code change needs only
a **restart**, not a rebuild. The debug port lets you call the API directly.

✅ **Checkpoint:** `"mode":"development","log_level":"debug","partner_token":"loaded"`, then
`"catalog-api (edited live)"` after the restart.

---

### ⭐ Step 4 — Secrets Are Files, Not Variables

```bash
docker compose exec api ls -l /run/secrets/
docker compose exec api sh -c 'wc -c < /run/secrets/partner_token'
docker inspect ob-env-api-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'token|flash|log'
```

**🔍 What it shows:** the token appears as a **file** inside the container. Outside Docker Swarm, Compose
mounts the file with its host permissions, so the file is readable (`644`) for the app's user, and the
**folder** is private (`700`), so other users on the host can't reach it. `docker inspect` lists only
`PARTNER_TOKEN_FILE=/run/secrets/partner_token`: the path, never the value. The `env_file` settings
(`LOG_LEVEL`, `FEATURE_FLASH_SALE`) are ordinary environment variables: fine for settings, never for secrets.

✅ **Checkpoint:** `partner_token` in `/run/secrets`, 32 bytes, and no token value in the `inspect` output.

---

### ⭐ Step 5 — Optional Tools With Profiles

```bash
docker compose ps --services
docker compose --profile tools up -d
docker compose exec redis-tools redis-cli -h cache ping
docker compose --profile tools ps --services
docker compose --profile tools stop redis-tools && docker compose --profile tools rm -f redis-tools
```

**🔍 What it means:** `redis-tools` belongs to the `tools` profile, so a normal `up` ignores it.
`--profile tools` adds it when someone needs to debug. Debug tooling never runs in production by accident.

✅ **Checkpoint:** `redis-tools` isn't in the first list, `PONG` from the cache, then it's removed again.

---

### ⭐ Step 6 — Deploy "Production"

```bash
docker compose down
docker compose -f compose.yaml -f compose.prod.yaml up -d
docker compose -f compose.yaml -f compose.prod.yaml ps
curl -s http://localhost:8082/api/
curl -s --max-time 3 http://localhost:3000/ || echo "debug port closed (good)"
docker inspect ob-env-api-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} Mounts={{range .Mounts}}{{.Destination}} {{end}}'
```

**🔍 What happened:** without the override, there's no build, no code mount and no debug ports. The API runs
the **image** you built (`ob/catalog-api:2.0`), read-only, in production mode. On a real server you'd also
set `COMPOSE_FILE=compose.yaml:compose.prod.yaml` in that server's `.env`, so nobody has to remember the
`-f` flags.

✅ **Checkpoint:** `"mode":"production","log_level":"info","partner_token":"loaded"`, `debug port closed (good)`,
`ReadOnly=true` and only `/run/secrets/partner_token` mounted (no `/app/api.js`).

Ticket OB-703 is done. Leave the production stack running for `verify.sh`.

---

### 🚀 Step 7 — Make the Server Remember Its Files  ·  *stretch*

```bash
printf 'APP_VERSION=2.0\nCOMPOSE_FILE=compose.yaml:compose.prod.yaml\n' > .env.server-example
cat .env.server-example
```

**🔍 What it means:** on a server, the project's `.env` would contain these two lines. Then a plain
`docker compose up -d` uses the production files, and the dev override can't sneak in. (Don't use this file on
your laptop; it's an example.)

---

## 🧪 Fix-it: Debug Ports in "Production"  ·  ~7 min

> 🎫 **Incident OB-704 (security):** "A scanner found ports **3000** and **6379** open on the production host,
> and the API reports `mode: development`. The on-call engineer 'just ran docker compose up -d' to restart it."

Reproduce the mistake:

```bash
cd ~/codekerdos/labs/0020/ob-env
docker compose up -d
docker compose ps --format 'table {{.Service}}\t{{.Ports}}'
curl -s http://localhost:8082/api/
```

1. Which file did Compose load that it shouldn't have, and why did that happen automatically?
2. List everything that changed (ports, code source, mode, hardening). Use `docker compose config` and
   `docker inspect` as evidence.
3. Put production back the right way, and prove ports 3000 and 6379 are closed again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `compose.override.yaml`. `docker compose up` **without** `-f` always loads `compose.yaml` **and**
   `compose.override.yaml` if it exists.
2. Evidence:
   ```bash
   docker compose config | grep -E 'published|read_only|NODE_ENV|LOG_LEVEL|source:'
   docker inspect ob-env-api-1 --format 'ro={{.HostConfig.ReadonlyRootfs}} restart={{.HostConfig.RestartPolicy.Name}} mounts={{range .Mounts}}{{.Destination}} {{end}}'
   ```
   Ports `127.0.0.1:3000` (API) and `127.0.0.1:6379` (Redis) are published; `api.js` is bind-mounted from
   the laptop; `NODE_ENV: development` and `LOG_LEVEL: debug`; both services joined the `front` network; and the
   prod hardening from `compose.prod.yaml` (read-only root filesystem, restart policy) isn't applied.
3. Start it with the production files, and prove the ports are closed:
   ```bash
   docker compose -f compose.yaml -f compose.prod.yaml up -d --remove-orphans
   docker compose -f compose.yaml -f compose.prod.yaml ps --format 'table {{.Service}}\t{{.Ports}}'
   curl -s --max-time 2 http://localhost:3000/ || echo "3000 closed"
   docker port ob-env-cache-1 || true
   curl -s http://localhost:8082/api/; echo
   ```
   No `3000` or `6379` ports, `3000 closed`, and the API reports `"mode":"production"`. Prevention:
   `COMPOSE_FILE=compose.yaml:compose.prod.yaml` in the server's `.env`, and never keep a dev override on a
   server.

</details>

```bash
cat > ~/codekerdos/labs/0020/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0020/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0020/incident.md <<'EOF'
Symptom: a scanner found ports 3000 and 6379 open on the production host and the API reported mode: development after the on-call engineer ran docker compose up -d
Cause:   docker compose up without -f loads compose.yaml plus compose.override.yaml; the dev override published the debug ports, bind-mounted the code, set development mode and dropped the prod hardening (docker compose config showed published 3000 and 6379)
Fix:     ran docker compose -f compose.yaml -f compose.prod.yaml up -d --remove-orphans; docker compose ps shows no 3000 or 6379, curl localhost:3000 fails, the API says mode production; COMPOSE_FILE=compose.yaml:compose.prod.yaml in the server .env prevents it
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0020/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- One base Compose file + environment overlays; `docker compose config` is reviewed before deploys.
- Servers pin their file set with `COMPOSE_FILE`; dev overrides never exist on servers.
- Secrets come from files (or a secrets manager) and appear in containers as files under `/run/secrets`.
- Debug tools live behind `profiles:`.
- Production never builds: it pulls versioned images (Session 14 adds digests and signatures).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0020
cat > ~/codekerdos/labs/0020/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0020 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0020/verify-result.txt for submission.
set -u
LAB=0020; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
P="$DIR/ob-env"
api() { curl -fsS --max-time 5 http://localhost:8082/api/; }
c_files()    { [ -f "$P/compose.yaml" ] && [ -f "$P/compose.override.yaml" ] && [ -f "$P/compose.prod.yaml" ]; }
c_merged()   { grep -q 'published: "3000"' "$P/merged-dev.yaml" && ! grep -q 'published: "3000"' "$P/merged-prod.yaml" && grep -q 'read_only: true' "$P/merged-prod.yaml"; }
c_prodmode() { api | grep -q '"mode":"production"'; }
c_token()    { api | grep -q '"partner_token":"loaded"'; }
c_noenvsec() { ! docker inspect ob-env-api-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -q "$(cat "$P/secrets/partner_token.txt")"; }
c_noports()  { [ -z "$(docker port ob-env-api-1)" ] && [ -z "$(docker port ob-env-cache-1)" ] && ! curl -fsS --max-time 2 http://localhost:3000/ >/dev/null; }
c_nomount()  { ! ci ob-env-api-1 '{{range .Mounts}}{{.Destination}} {{end}}' | grep -q '/app/api.js'; }
c_hardened() { [ "$(ci ob-env-api-1 '{{.HostConfig.ReadonlyRootfs}}')" = true ] && [ "$(ci ob-env-api-1 '{{.HostConfig.RestartPolicy.Name}}')" = unless-stopped ]; }
c_notools()  { ! docker inspect ob-env-redis-tools-1; }
c_secperm()  { [ "$(stat -c %a "$P/secrets")" = 700 ]; }
c_serverenv(){ grep -q '^COMPOSE_FILE=compose.yaml:compose.prod.yaml' "$P/.env.server-example"; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 5  core    "Base, override and prod files exist"            "Step 1" c_files
check 10 core    "Merged configs saved and differ correctly"      "Step 2: docker compose … config > merged-*.yaml" c_merged
check 15 core    "API runs in production mode"                    "Step 6 / Fix-it: -f compose.yaml -f compose.prod.yaml" c_prodmode
check 10 core    "Partner token loaded from a secret file"        "secrets: partner_token" c_token
check 10 core    "Token value not visible in docker inspect"      "Use secrets:, never environment:" c_noenvsec
check 15 core    "Debug ports 3000/6379 closed"                   "Fix-it: redeploy with the prod files" c_noports
check 5  core    "No live-code mount in production"               "Fix-it" c_nomount
check 10 core    "API read-only with a restart policy"            "compose.prod.yaml" c_hardened
check 5  core    "Debug tools not running"                        "Step 5: stop and rm redis-tools" c_notools
check 5  core    "secrets/ folder is private (700)"               "Step 0: chmod 700 secrets" c_secperm
check 10 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "Server .env example pins COMPOSE_FILE"          "Step 7" c_serverenv
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0020/verify.sh.tmp ~/codekerdos/labs/0020/verify.sh && chmod +x ~/codekerdos/labs/0020/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0020/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0020/verify.sh
```

| Check | Points |
|---|---|
| Files and merged configs | 15 |
| Production state: mode, secret, no debug ports, no code mount, hardened | 55 |
| No tools running · secret file private | 10 |
| `incident.md` | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `pull access denied for ob/catalog-api` in Step 6 | The image was never built (you skipped Step 3) | `docker compose build api` (with the dev files), then Step 6 again |
| `"partner_token":"missing"` | Secret file empty or not mounted | `wc -c secrets/partner_token.txt`; check `secrets:` under `api` |
| `service "redis-tools" is not running` | Started without the profile | Add `--profile tools` |
| Debug port still open after the fix | Old containers kept | `docker compose -f compose.yaml -f compose.prod.yaml up -d --remove-orphans` |
| Edited `api.js` doesn't change prod | Correct: prod runs the image | Rebuild and bump `APP_VERSION` for a release |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
cd ~/codekerdos/labs/0020/ob-env && docker compose -f compose.yaml -f compose.prod.yaml down
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Base `compose.yaml` + automatic `compose.override.yaml` (dev) + explicit `compose.prod.yaml` (prod).
- `docker compose config` shows the merged truth: check it before deploying.
- `.env` feeds the Compose file; `env_file` feeds containers; **`secrets:`** feeds sensitive values as files.
- `profiles:` keep debug tools out of normal runs.
- On servers, pin the file set with `COMPOSE_FILE` so a plain `up` can't load dev settings.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Merge Compose files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/) · [Use Compose in production](https://docs.docker.com/compose/how-tos/production/)
- [Profiles](https://docs.docker.com/compose/how-tos/profiles/) · [Secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Environment variables in Compose](https://docs.docker.com/compose/how-tos/environment-variables/) · [`COMPOSE_FILE`](https://docs.docker.com/compose/how-tos/environment-variables/envvars/#compose_file)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 7 notes](notes-session-07.md) · [Session 7 quiz](quiz-session-07.md)

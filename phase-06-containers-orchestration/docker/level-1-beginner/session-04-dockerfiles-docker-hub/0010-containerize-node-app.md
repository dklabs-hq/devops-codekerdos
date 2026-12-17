# 0010 — Containerize a Node.js App the Production Way

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 4 · Dockerfiles & Docker Hub | ⭐ Core 40 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29 (BuildKit), `node:26-alpine` (Node.js 26 LTS), Express 5, curl |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "Here's the code, it works on my laptop"

The catalog team hands you a small Node.js API. On their laptops it needs Node 26, the right
`node_modules`, and a few environment variables. Your job is to put all of that into one image that runs
the same everywhere, starts in a second, and is safe to run on a server.

A production Dockerfile for an app answers six questions:

| Question | Answer in the Dockerfile |
|---|---|
| Which runtime, exactly? | `FROM node:26-alpine`: a pinned, small, current LTS base |
| Which dependencies, exactly? | `package-lock.json` + `npm ci`: the exact versions, every time |
| Fast rebuilds? | Copy `package*.json` and install **before** copying the source code |
| Nothing extra inside? | `.dockerignore` (no `node_modules`, `.env`, `.git`) and `--omit=dev` |
| Who runs it? | `USER node`: **not root** |
| How do we know it works? | `HEALTHCHECK` against a `/health` endpoint |

![Production Dockerfile for the catalog API: base image, workdir, package files copied first, npm ci cached layer, source copied last, non-root user, exposed port, health check and exec-form CMD](images/0010-node-dockerfile.svg)

### Your scenario

> 🎫 **Ticket OB-401 · from the catalog team:** "Please containerize `catalog-api` (Node.js 26, Express 5).
> It must start with one `docker run`, not run as root, report its health, and rebuild in seconds when
> we change only our code."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a production Dockerfile for a Node.js app
- Use a lock file and `npm ci` for repeatable installs, without Node on your laptop
- Order the Dockerfile so dependency installs stay cached
- Run the app as a non-root user and add a `HEALTHCHECK`
- Configure the app with environment variables, and diagnose a "listening on 127.0.0.1" bug

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Session 3 done | You know `FROM`, `RUN`, `COPY`, `CMD`, the cache and `.dockerignore` |
| Port 3000 free | `docker ps --filter publish=3000` lists nothing |
| Node.js on your laptop | **Not needed.** Even `npm` runs in a container |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here: the App's Source Code

```bash
mkdir -p ~/codekerdos/labs/0010/catalog-api/src && cd ~/codekerdos/labs/0010/catalog-api
docker rm -f ob-catalog ob-catalog-local 2>/dev/null; true

cat > package.json <<'EOF'
{
  "name": "catalog-api",
  "version": "1.0.0",
  "private": true,
  "description": "Orbit Bazaar product catalog API",
  "main": "src/server.js",
  "scripts": { "start": "node src/server.js" },
  "dependencies": { "express": "^5.1.0" }
}
EOF

cat > src/server.js <<'EOF'
const express = require("express");

const app = express();
const PORT = Number(process.env.PORT || 3000);
const HOST = process.env.HOST || "0.0.0.0";
const VERSION = process.env.APP_VERSION || "dev";

const products = [
  { id: 1, name: "Moon Lamp",       price: 1499 },
  { id: 2, name: "Rocket Mug",      price: 399  },
  { id: 3, name: "Astronaut Socks", price: 249  },
];

app.get("/health", (req, res) => res.json({ status: "ok", version: VERSION }));
app.get("/products", (req, res) => res.json(products));

const server = app.listen(PORT, HOST, () =>
  console.log(`catalog-api ${VERSION} listening on ${HOST}:${PORT}`));

// Graceful shutdown: finish open requests, then exit when Docker says "stop"
process.on("SIGTERM", () => {
  console.log("SIGTERM received: closing the server");
  server.close(() => process.exit(0));
});
EOF

docker run --rm -v "$PWD":/app -w /app node:26-alpine \
  npm install --package-lock-only --no-audit --no-fund
ls -l
```

**🔍 What it does:** a small Express API with `/health` and `/products`. The `docker run` line uses a
throwaway Node container to create **`package-lock.json`**, the file that records the **exact** version
of every dependency. You never installed Node on your laptop.

✅ **Checkpoint:** `package.json`, `package-lock.json` and `src/` in the folder.

---

### ⭐ Step 1 — `.dockerignore` First

```bash
cat > .dockerignore <<'EOF'
node_modules
npm-debug.log*
.env
.env.*
.git
Dockerfile*
*.md
EOF
```

**🔍 Why:** a laptop's `node_modules` may contain programs built for another OS or CPU, and `.env` holds
local secrets. Neither must reach the image; the image installs its own dependencies.

---

### ⭐ Step 2 — The Production Dockerfile

```bash
cat > Dockerfile <<'EOF'
# 1. Pinned, small, current LTS runtime
FROM node:26-alpine

# 2. Production mode for Node and npm
ENV NODE_ENV=production

WORKDIR /app

# 3. Dependencies first: this layer stays cached until package*.json changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund && npm cache clean --force

# 4. Source code last: it changes most often
COPY --chown=node:node src ./src

# 5. Never run as root
USER node

EXPOSE 3000

# 6. Docker checks /health every 15 s
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:3000/health || exit 1

# 7. Exec form: node is process 1 and receives SIGTERM directly
CMD ["node", "src/server.js"]
EOF
code Dockerfile
```

**🔍 Line by line**

| Line | Why |
|---|---|
| `FROM node:26-alpine` | Node.js **26** is the current Active LTS line; Alpine keeps the image small |
| `ENV NODE_ENV=production` | Express and many libraries run faster and log less in production mode |
| `COPY package*.json` then `RUN npm ci` | `npm ci` installs **exactly** what the lock file says, or fails. `--omit=dev` skips test tools |
| `COPY --chown=node:node src` | Copies the code, owned by the `node` user that the official image already includes |
| `USER node` | The app runs as an ordinary user. A bug in it can't modify the system as root |
| `HEALTHCHECK` | Built into the image, so **every** `docker run` gets a health check, no flags needed |
| `CMD ["node", …]` | Exec form: no shell in between, so `docker stop` reaches the app (lab 0011 shows the opposite) |

---

### ⭐ Step 3 — Build, Run, Test

```bash
docker build -t ob/catalog-api:1.0.0 .
docker run -d --name ob-catalog -p 3000:3000 -e APP_VERSION=1.0.0 ob/catalog-api:1.0.0
sleep 12
docker ps --filter name=ob-catalog --format '{{.Names}}: {{.Status}}'
curl -s http://localhost:3000/health; echo
curl -s http://localhost:3000/products; echo
docker logs ob-catalog
```

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Status | `Up … (healthy)` |
| `/health` | `{"status":"ok","version":"1.0.0"}` |
| `/products` | Three products |
| Logs | `catalog-api 1.0.0 listening on 0.0.0.0:3000` |

---

### ⭐ Step 4 — Check the Production Properties

```bash
docker exec ob-catalog whoami
docker exec ob-catalog id
docker exec ob-catalog ls /app
docker exec ob-catalog sh -c 'ls node_modules | wc -l'
docker image ls ob/catalog-api
docker image inspect ob/catalog-api:1.0.0 --format 'User={{.Config.User}} Cmd={{json .Config.Cmd}} Healthcheck={{json .Config.Healthcheck.Test}}'
```

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `whoami` | `node`, **not** `root` |
| `/app` | `node_modules  package-lock.json  package.json  src`, **no** `Dockerfile`, `.env` or `.git` |
| Image | About 60–70 MB of content |
| `inspect` | `User=node`, `Cmd=["node","src/server.js"]`, a health check test |

---

### ⭐ Step 5 — Change the Code, Rebuild in Seconds

```bash
sed -i 's/Astronaut Socks", price: 249/Astronaut Socks", price: 199/' src/server.js
time docker build -t ob/catalog-api:1.0.1 . 2>&1 | grep -E 'CACHED|npm ci|COPY' | head -6
docker rm -f ob-catalog
docker run -d --name ob-catalog -p 3000:3000 -e APP_VERSION=1.0.1 ob/catalog-api:1.0.1
sleep 3; curl -s http://localhost:3000/products; echo
```

**🔍 What happened:** only the `COPY src` layer changed. The `npm ci` layer, the slow part, came from the
cache (`CACHED`), so the rebuild took about a second. If you had copied **all** files before `npm ci`,
every code change would reinstall every dependency.

✅ **Checkpoint:** `CACHED` next to `RUN npm ci …`, a fast build, and socks at `199`.

Ticket OB-401 is done. Keep `ob-catalog` running for `verify.sh`.

---

### 🚀 Step 6 — See Graceful Shutdown Work  ·  *stretch*

```bash
time docker stop ob-catalog
docker logs --tail 2 ob-catalog
docker inspect ob-catalog --format 'ExitCode={{.State.ExitCode}}'
docker start ob-catalog
```

✅ **Checkpoint:** the stop takes **under a second**, the logs say `SIGTERM received: closing the server`,
and `ExitCode=0`. Compare with lab 0004: this app is written to stop cleanly.

---

## 🧪 Fix-it: "The Container Is Up but Nothing Answers"  ·  ~7 min

> 🎫 **Incident OB-402:** "A developer copied our production settings to run a local test on port 3001.
> The container is `Up`, but every request fails. It worked yesterday on their laptop without Docker."

Create the problem:

```bash
docker run -d --name ob-catalog-local -p 3001:3000 -e HOST=127.0.0.1 -e APP_VERSION=local ob/catalog-api:1.0.1
sleep 15
docker ps --filter name=ob-catalog-local --format '{{.Names}}: {{.Status}}'
curl -sS http://localhost:3001/health; echo
```

1. What does `curl` say? What does `docker ps` say about health? (Surprised?)
2. Read `docker logs ob-catalog-local`. Which **address** is the app listening on?
3. Why does that work **inside** the container (the health check passes) but not through `-p`?
4. Fix it so `http://localhost:3001/health` answers.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. `curl` fails (for example `curl: (56) Recv failure: Connection reset by peer`), yet `docker ps` says
   `Up … (healthy)`.
2. ```bash
   docker logs ob-catalog-local
   ```
   It prints `catalog-api local listening on 127.0.0.1:3000`.
3. Inside a container `127.0.0.1` means "this container only". `-p` forwards traffic to the container's
   **network interface**, not to its private loopback. The health check runs **inside** the container, so it
   still reaches `127.0.0.1:3000` and passes.
4. Recreate it without `HOST=127.0.0.1` (the app's default is `0.0.0.0`):
   ```bash
   docker rm -f ob-catalog-local
   docker run -d --name ob-catalog-local -p 3001:3000 -e APP_VERSION=local ob/catalog-api:1.0.1
   sleep 5
   docker logs ob-catalog-local
   curl -sS http://localhost:3001/health; echo
   ```
   The log says `listening on 0.0.0.0:3000` and `curl` returns `{"status":"ok",…}`.

</details>

```bash
cat > ~/codekerdos/labs/0010/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0010/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0010/incident.md <<'EOF'
Symptom: ob-catalog-local was Up (healthy) but curl http://localhost:3001/health failed (connection reset); docker logs said "listening on 127.0.0.1:3000"
Cause:   -e HOST=127.0.0.1 made the app listen only on the container's own loopback; -p forwards to the container's network interface, so nothing answered, while the health check inside the container still passed
Fix:     recreated ob-catalog-local without -e HOST=127.0.0.1 (default 0.0.0.0); docker logs shows listening on 0.0.0.0:3000 and curl http://localhost:3001/health returns "status":"ok"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0010/incident.md
```

The last command must print `3`.

</details>

Leave the fixed `ob-catalog-local` running for `verify.sh`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Base images are a **current LTS** runtime, pinned (Session 3 showed pinning by digest).
- Dependencies come from a **lock file** with `npm ci` (or `pip install -r` with pinned versions, `go mod`,
  …), never "whatever is newest today".
- Apps run as **non-root**, listen on **`0.0.0.0`** inside the container, read settings from environment
  variables, log to the screen and handle **SIGTERM**.
- The `HEALTHCHECK` lives in the image; the endpoint checks what the app needs to serve users.
- Session 9 makes this image even smaller with a multi-stage build.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0010
cat > ~/codekerdos/labs/0010/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0010 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0010/verify-result.txt for submission.
set -u
LAB=0010; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
IMG=ob/catalog-api
c_lock()     { [ -f "$DIR/catalog-api/package-lock.json" ] && grep -q '"express"' "$DIR/catalog-api/package-lock.json"; }
c_ignore()   { grep -qx 'node_modules' "$DIR/catalog-api/.dockerignore" && grep -qx '.env' "$DIR/catalog-api/.dockerignore"; }
c_base()     { grep -Eq '^FROM node:26-alpine' "$DIR/catalog-api/Dockerfile"; }
c_order()    { awk '/^COPY package/{p=NR} /^RUN npm ci/{n=NR} /^COPY .*src/{s=NR} END{exit !(p && n && s && p<n && n<s)}' "$DIR/catalog-api/Dockerfile"; }
c_user()     { [ "$(docker image inspect $IMG:1.0.1 --format '{{.Config.User}}')" = node ]; }
c_health()   { docker image inspect $IMG:1.0.1 --format '{{json .Config.Healthcheck.Test}}' | grep -q '/health'; }
c_exec()     { docker image inspect $IMG:1.0.1 --format '{{json .Config.Cmd}}' | grep -q '^\["node"'; }
c_running()  { [ "$(ci ob-catalog '{{.Config.Image}}')" = "$IMG:1.0.1" ] && [ "$(ci ob-catalog '{{if .State.Health}}{{.State.Health.Status}}{{end}}')" = healthy ]; }
c_api()      { curl -fsS --max-time 5 http://localhost:3000/products | grep -q '"price":199'; }
c_nodev()    { ! docker run --rm --entrypoint sh $IMG:1.0.1 -c 'test -e /app/.env || test -e /app/Dockerfile'; }
c_local()    { curl -fsS --max-time 5 http://localhost:3001/health | grep -q '"status":"ok"'; }
c_graceful() { [ "$(docker logs ob-catalog 2>&1 | grep -c 'SIGTERM received')" -ge 1 ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 5  core    "package-lock.json created"                      "Step 0: npm install --package-lock-only in a container" c_lock
check 5  core    ".dockerignore excludes node_modules and .env"   "Step 1" c_ignore
check 5  core    "Base image node:26-alpine"                      "Step 2: FROM node:26-alpine" c_base
check 10 core    "Order: package files → npm ci → source"         "Step 2: copy package*.json and npm ci BEFORE src" c_order
check 10 core    "Image runs as user node"                        "Step 2: USER node" c_user
check 10 core    "HEALTHCHECK on /health in the image"            "Step 2: HEALTHCHECK … /health" c_health
check 5  core    "CMD in exec form"                               "Step 2: CMD [\"node\", \"src/server.js\"]" c_exec
check 15 core    "ob-catalog runs 1.0.1 and is healthy"           "Step 5: run ob/catalog-api:1.0.1" c_running
check 10 core    "API serves the updated price"                   "Step 5: sed the price, rebuild 1.0.1" c_api
check 5  core    "No .env or Dockerfile inside the image"         "Step 1: .dockerignore" c_nodev
check 10 core    "Fix-it: localhost:3001/health answers"          "Fix-it: run without HOST=127.0.0.1" c_local
check 10 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "Graceful shutdown seen in the logs"             "Step 6: docker stop ob-catalog, then start it" c_graceful
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0010/verify.sh.tmp ~/codekerdos/labs/0010/verify.sh && chmod +x ~/codekerdos/labs/0010/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0010/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0010/verify.sh
```

| Check | Points |
|---|---|
| Lock file · `.dockerignore` · base · layer order | 25 |
| Non-root · health check · exec form · nothing extra inside | 30 |
| Running, healthy, serving 1.0.1 | 25 |
| Fix-it fixed · `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0010/verify-result.txt`
2. `~/codekerdos/labs/0010/catalog-api/Dockerfile` and `.dockerignore`
3. `~/codekerdos/labs/0010/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `npm ci` fails: `package.json and package-lock.json … are not in sync` | `package.json` changed after the lock file was made | Re-run the `npm install --package-lock-only` line from Step 0 |
| `npm ci` fails: `The npm ci command can only install with an existing package-lock.json` | Lock file missing or excluded | Check `ls`; `.dockerignore` must not list `package-lock.json` |
| `Error: Cannot find module 'express'` | `npm ci` ran in another folder, or `node_modules` got overwritten | `WORKDIR /app` before both `COPY` and `RUN`; never copy a local `node_modules` |
| `EACCES: permission denied` when the app writes a file | Code copied as root, app runs as `node` | `COPY --chown=node:node`, or write to `/tmp` |
| `(unhealthy)` but `curl` works from the host | Health check uses `localhost` (→ IPv6) or the host port | `http://127.0.0.1:3000/health` (container port) |
| `curl: (56) Recv failure: Connection reset by peer` | App listens on `127.0.0.1` inside the container | Listen on `0.0.0.0` (Fix-it) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-catalog ob-catalog-local 2>/dev/null; true
```

Keep the `ob/catalog-api` images and the folder: labs 0011 and 0012 use them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Production Dockerfile: pinned LTS base → lock file + `npm ci` → source last → `USER` non-root →
  `HEALTHCHECK` → exec-form `CMD`.
- Copy dependency files and install **before** copying code; code changes then rebuild in seconds.
- `.dockerignore` keeps local `node_modules`, `.env` and `.git` out.
- Inside a container, apps must listen on **`0.0.0.0`**; `127.0.0.1` can't be reached through `-p`.
- An app that handles SIGTERM stops in milliseconds with exit 0.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Containerize a Node.js application](https://docs.docker.com/guides/nodejs/containerize/)
- [Node.js official image](https://hub.docker.com/_/node) · [Node.js Docker best practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)
- [`npm ci`](https://docs.npmjs.com/cli/commands/npm-ci) · [Node.js releases](https://nodejs.org/en/about/previous-releases)
- [Dockerfile `USER`](https://docs.docker.com/reference/dockerfile/#user) · [`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0011 — CMD, ENTRYPOINT, ARG and Graceful Stops](0011-cmd-entrypoint-signals.md)

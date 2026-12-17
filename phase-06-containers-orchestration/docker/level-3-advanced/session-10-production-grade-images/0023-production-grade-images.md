# 0023 — Production-Grade Images: Hardening the Notifier Worker

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 10 · Production-Grade Images | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `node:26-alpine`, `redis:8.2-alpine`, `hadolint/hadolint` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: the audit report

The security team's audit of Orbit Bazaar's first containers came back with three findings for the
order-notification worker:

1. **It runs as root.** If an attacker gets in through a library bug, they are root inside the container
   — one kernel bug away from root on the host.
2. **It does not stop cleanly.** Every deploy waits 10 seconds and then kills it, and an SMS
   confirmation sometimes gets lost mid-send.
3. **Nobody can tell if it is working.** It can be "Up" for days while doing nothing.

This lab fixes all three — and then makes sure the fixes **stay** fixed with automatic checks.

| Hotel | Production image | What it means |
|---|---|---|
| Staff use a key card that opens only the rooms they clean | **Non-root `USER`** | The app can do its job and nothing more |
| A receptionist finishes checking in the guest before going home | **Graceful shutdown** (`SIGTERM` handled, exec form) | In-flight work completes before the process exits |
| A night porter who walks the corridors every hour | **`HEALTHCHECK`** | A regular signal that the app is really working, not just "running" |
| The name badge with name, role and start date | **OCI labels** | Which service, which version, which commit |
| The hotel inspector's checklist | **hadolint + a policy check** | Rules checked automatically on every build |

![Before and after hardening: the audited image (node:22, root, shell script as PID 1 so SIGTERM is lost, no health check, 1.1 GB) and the hardened image (node:26-alpine, user node, node as PID 1 handling SIGTERM, heartbeat health check, labels, ~160 MB), with hadolint and the policy check as gates](images/lab-03-02-hardening.svg)

> **🤔 Quick check — if the container runs as a non-root user, can it still listen on port 80?**
>
> Not by default: ports below 1024 need a privilege (`CAP_NET_BIND_SERVICE`). The usual answer is to
> listen on a high port (8080) inside the container and publish it as 80 if needed: `-p 80:8080`.
> This worker listens on no port at all.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/codekerdos/labs/0023` |
| Source | `~/codekerdos/labs/orbit-bazaar/notifier-worker` |
| Network and Redis | `ob-lab-net`, container `ob-redis` (`redis:8.2-alpine`) |
| Images | `orbitbazaar/notifier-worker:bad`, `orbitbazaar/notifier-worker:1.0.0` |
| Container | `ob-notifier-worker` |

### Your Scenario

You own the hardening standard at ***Orbit Bazaar*** (a fictional company). The notifier worker reads
order events from Redis and sends SMS confirmations. You will reproduce each audit finding, fix it,
and turn the fixes into automatic gates.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run an image as a non-root user and control file ownership with `COPY --chown`
- Make the app PID 1 with exec form, handle `SIGTERM`, and prove a graceful stop
- Write a `HEALTHCHECK` that tests real work (a heartbeat), not just "the process exists"
- Add OCI labels for version, revision and creation time from build arguments
- Install exactly the locked production dependencies with `npm ci --omit=dev`
- Lint Dockerfiles with hadolint and enforce a company image policy with a script

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- **No earlier lab is needed:** Step 0 creates the notifier source code itself, in `~/codekerdos/labs/0023/orbit-bazaar/notifier-worker`

```bash
docker version --format 'Server {{.Server.Version}}'
docker network ls --format '{{.Name}}' | grep -x ob-lab-net || echo "ob-lab-net not created yet (good)"
```

✅ **Checkpoint:** the engine answers, and `ob-lab-net not created yet (good)`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
network ob-lab-net  (a user-defined bridge: containers find each other by name — Session 6 explains)
├── ob-redis            redis:8.2-alpine   list "orders:events"  ◄── you push test orders with redis-cli
└── ob-notifier-worker  orbitbazaar/notifier-worker:1.0.0
        node worker.js (PID 1, user node) ── BRPOP orders:events ──► "SMS to +91-…: order #… confirmed"
        writes /tmp/heartbeat every ≤ 2 s ── HEALTHCHECK: node healthcheck.js (heartbeat < 15 s old)

Gates on every build:  hadolint Dockerfile   →   image-policy-check.sh orbitbazaar/notifier-worker:1.0.0
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables, Source Code and Redis

```bash
export WORK=~/codekerdos/labs/0023
export APP=~/codekerdos/labs/orbit-bazaar
export SRC="$APP/notifier-worker"
mkdir -p "$WORK" "$SRC" && cd "$SRC"
```

<details>
<summary>👉 <b>Click to view</b> — create <code>notifier-worker</code> source code (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$SRC/package.json" <<'EOF'
{
  "name": "notifier-worker",
  "version": "1.0.0",
  "description": "Orbit Bazaar notifier-worker: reads order events from Redis and sends SMS confirmations",
  "main": "worker.js",
  "license": "UNLICENSED",
  "private": true,
  "scripts": {
    "start": "node worker.js"
  },
  "dependencies": {
    "redis": "4.7.0"
  }
}
EOF

cat > "$SRC/package-lock.json" <<'EOF'
{
  "name": "notifier-worker",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "notifier-worker",
      "version": "1.0.0",
      "license": "UNLICENSED",
      "dependencies": {
        "redis": "4.7.0"
      }
    },
    "node_modules/@redis/bloom": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@redis/bloom/-/bloom-1.2.0.tgz",
      "integrity": "sha512-HG2DFjYKbpNmVXsa0keLHp/3leGJz1mjh09f2RLGGLQZzSHpkmZWuwJbAvo3QcRY8p80m5+ZdXZdYOSBLlp7Cg==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/client": {
      "version": "1.6.0",
      "resolved": "https://registry.npmjs.org/@redis/client/-/client-1.6.0.tgz",
      "integrity": "sha512-aR0uffYI700OEEH4gYnitAnv3vzVGXCFvYfdpu/CJKvk4pHfLPEy/JSZyrpQ+15WhXe1yJRXLtfQ84s4mEXnPg==",
      "license": "MIT",
      "dependencies": {
        "cluster-key-slot": "1.1.2",
        "generic-pool": "3.9.0",
        "yallist": "4.0.0"
      },
      "engines": {
        "node": ">=14"
      }
    },
    "node_modules/@redis/graph": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/@redis/graph/-/graph-1.1.1.tgz",
      "integrity": "sha512-FEMTcTHZozZciLRl6GiiIB4zGm5z5F3F6a6FZCyrfxdKOhFlGkiAqlexWMBzCi4DcRoyiOsuLfW+cjlGWyExOw==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/json": {
      "version": "1.0.7",
      "resolved": "https://registry.npmjs.org/@redis/json/-/json-1.0.7.tgz",
      "integrity": "sha512-6UyXfjVaTBTJtKNG4/9Z8PSpKE6XgSyEb8iwaqDcy+uKrd/DGYHTWkUdnQDyzm727V7p21WUMhsqz5oy65kPcQ==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/search": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/@redis/search/-/search-1.2.0.tgz",
      "integrity": "sha512-tYoDBbtqOVigEDMAcTGsRlMycIIjwMCgD8eR2t0NANeQmgK/lvxNAvYyb6bZDD4frHRhIHkJu2TBRvB0ERkOmw==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/@redis/time-series": {
      "version": "1.1.0",
      "resolved": "https://registry.npmjs.org/@redis/time-series/-/time-series-1.1.0.tgz",
      "integrity": "sha512-c1Q99M5ljsIuc4YdaCwfUEXsofakb9c8+Zse2qxTadu8TalLXuAESzLvFAvNVbkmSlvlzIQOLpBCmWI9wTOt+g==",
      "license": "MIT",
      "peerDependencies": {
        "@redis/client": "^1.0.0"
      }
    },
    "node_modules/cluster-key-slot": {
      "version": "1.1.2",
      "resolved": "https://registry.npmjs.org/cluster-key-slot/-/cluster-key-slot-1.1.2.tgz",
      "integrity": "sha512-RMr0FhtfXemyinomL4hrWcYJxmX6deFdCxpJzhDttxgO1+bcCnkk+9drydLVDmAMG7NE6aN/fl4F7ucU/90gAA==",
      "license": "Apache-2.0",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/generic-pool": {
      "version": "3.9.0",
      "resolved": "https://registry.npmjs.org/generic-pool/-/generic-pool-3.9.0.tgz",
      "integrity": "sha512-hymDOu5B53XvN4QT9dBmZxPX4CWhBPPLguTZ9MMFeFa/Kg0xWVfylOVNlJji/E7yTZWFd/q9GO5TxDLq156D7g==",
      "license": "MIT",
      "engines": {
        "node": ">= 4"
      }
    },
    "node_modules/redis": {
      "version": "4.7.0",
      "resolved": "https://registry.npmjs.org/redis/-/redis-4.7.0.tgz",
      "integrity": "sha512-zvmkHEAdGMn+hMRXuMBtu4Vo5P6rHQjLoHftu+lBqq8ZTA3RCVC/WzD790bkKKiNFp7d5/9PcSD19fJyyRvOdQ==",
      "license": "MIT",
      "workspaces": [
        "./packages/*"
      ],
      "dependencies": {
        "@redis/bloom": "1.2.0",
        "@redis/client": "1.6.0",
        "@redis/graph": "1.1.1",
        "@redis/json": "1.0.7",
        "@redis/search": "1.2.0",
        "@redis/time-series": "1.1.0"
      }
    },
    "node_modules/yallist": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/yallist/-/yallist-4.0.0.tgz",
      "integrity": "sha512-3wdGidZyq5PB084XLES5TpOSRA3wjXAlIWMhum2kRcv/41Sn2emQ0dycQW4uZXLejwKvg6EsvbdlVL+FYEct7A==",
      "license": "ISC"
    }
  }
}
EOF

cat > "$SRC/worker.js" <<'EOF'
// Orbit Bazaar notifier-worker — reads order events from Redis and "sends" SMS confirmations.
const fs = require('fs');
const { createClient } = require('redis');

const REDIS_URL = process.env.REDIS_URL || 'redis://localhost:6379';
const QUEUE = process.env.QUEUE || 'orders:events';
const HEARTBEAT_FILE = process.env.HEARTBEAT_FILE || '/tmp/heartbeat';

let running = true;
const client = createClient({ url: REDIS_URL });
client.on('error', (err) => console.error(`notifier-worker: redis error: ${err.message}`));

function shutdown(signal) {
  console.log(`notifier-worker: ${signal} received, finishing the current job`);
  running = false;
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));

async function main() {
  await client.connect();
  console.log(`notifier-worker: connected to ${REDIS_URL}, waiting for ${QUEUE}`);
  while (running) {
    fs.writeFileSync(HEARTBEAT_FILE, String(Date.now()));
    const item = await client.brPop(QUEUE, 2); // wait up to 2 s, then loop to check `running`
    if (!item) continue;
    const order = JSON.parse(item.element);
    console.log(`notifier-worker: SMS to ${order.phone}: order #${order.id} for ${order.qty} x ${order.sku} confirmed`);
  }
  await client.quit();
  console.log('notifier-worker: stopped cleanly');
  process.exit(0);
}

main().catch((err) => {
  console.error(`notifier-worker: fatal: ${err.message}`);
  process.exit(1);
});
EOF

cat > "$SRC/healthcheck.js" <<'EOF'
// Exit 0 if the worker wrote its heartbeat in the last 15 seconds, else 1.
const fs = require('fs');
const file = process.env.HEARTBEAT_FILE || '/tmp/heartbeat';
try {
  const age = Date.now() - Number(fs.readFileSync(file, 'utf8'));
  process.exit(age < 15000 ? 0 : 1);
} catch {
  process.exit(1);
}
EOF

cat > "$SRC/.dockerignore" <<'EOF'
node_modules/
npm-debug.log
.git/
Dockerfile*
EOF
ls -la "$SRC"
```

</details>

```bash
docker network create ob-lab-net
docker run -d --name ob-redis --network ob-lab-net --label app=orbit-bazaar --label lab=0023 redis:8.2-alpine
docker exec ob-redis redis-cli ping
```

**🔍 What the code does**

- `worker.js` waits for order events on the Redis list `orders:events` (`BRPOP` with a 2-second
  timeout), logs an "SMS", and writes a **heartbeat** timestamp to `/tmp/heartbeat` on every loop.
  On `SIGTERM` it finishes the current job, closes Redis and exits with code 0.
- `healthcheck.js` exits 0 only if the heartbeat is less than 15 seconds old.
- `package-lock.json` pins the exact version of every library — `npm ci` installs exactly that.

✅ **Checkpoint:** `ls` shows the four files and `.dockerignore`; `redis-cli ping` prints `PONG`.

---

## Part A — Reproduce the Audit Findings  ·  ~15 min

> 🎫 **Ticket DKR-305 · from the security team:** "Before you fix anything, reproduce our three findings
> so we agree on the problem: runs as root, slow and lossy stop, no health signal."

### ⭐ Step 1 — Build the Image the Way It Was Built

```bash
cat > "$SRC/start.sh" <<'EOF'
#!/bin/sh
echo "notifier-worker: starting (NODE_ENV=${NODE_ENV:-unset})"
node worker.js
echo "notifier-worker: process ended"
EOF
chmod +x "$SRC/start.sh"

cat > "$SRC/Dockerfile.bad" <<'EOF'
FROM node:22
COPY . /app
WORKDIR /app
RUN npm install
CMD ["/app/start.sh"]
EOF

docker build -f Dockerfile.bad -t orbitbazaar/notifier-worker:bad "$SRC" 2>&1 | tail -1
docker run -d --name ob-worker-bad --network ob-lab-net -e REDIS_URL=redis://ob-redis:6379 orbitbazaar/notifier-worker:bad
sleep 3
docker exec ob-redis redis-cli LPUSH orders:events '{"id":1001,"sku":"OB-MILLET-BOX","qty":2,"phone":"+91-98450-00001"}'
sleep 2; docker logs ob-worker-bad
```

### ⭐ Step 2 — Collect the Evidence

```bash
docker exec ob-worker-bad id
docker exec ob-worker-bad ps -o pid,user,args
docker image ls orbitbazaar/notifier-worker --format 'table {{.Tag}}\t{{.Size}}'
docker inspect ob-worker-bad --format 'Health: {{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}'
time docker stop ob-worker-bad
docker inspect ob-worker-bad --format 'Exit code: {{.State.ExitCode}}'; docker logs --tail 2 ob-worker-bad
```

**🔍 What the commands do**

- `id` shows the user the app runs as; `ps` shows that **PID 1 is `/bin/sh /app/start.sh`** and `node`
  is its child.
- `docker stop` sends `SIGTERM` to PID 1 — the shell. A shell as PID 1 ignores it and does not pass it
  on, so `node` never hears it; after 10 seconds Docker sends `SIGKILL` to everything.
- The worker's own clean-shutdown code never runs: the last log line is **not** `stopped cleanly`.

✅ **Checkpoint:**

| Finding | Where | Evidence |
|---|---|---|
| Works | `docker logs` | `SMS to +91-98450-00001: order #1001 for 2 x OB-MILLET-BOX confirmed` |
| Root | `id` | `uid=0(root) gid=0(root)` |
| Shell is PID 1 | `ps` | PID `1` is `/bin/sh /app/start.sh` |
| Huge | `image ls` | `bad` about **1.1 GB** |
| No health | `inspect` | `Health: none` |
| Slow, lossy stop | `time` + exit code | About **10 s**, exit code **137**, no `stopped cleanly` line |

Write the three findings with their evidence in `~/codekerdos/labs/0023/evidence.md`. Ticket DKR-305 is done.

---

## Part B — Non-Root, Exec Form, Locked Dependencies  ·  ~20 min

> 🎫 **Ticket DKR-306 · from the security team:** "Fix findings 1 and 2: the worker must run as an
> unprivileged user, must not be able to change its own code, and must shut down gracefully."

### ⭐ Step 3 — The Hardened Dockerfile (First Version)

```bash
rm -f "$SRC/start.sh"
cat > "$SRC/Dockerfile" <<'EOF'
FROM node:26-alpine

ENV NODE_ENV=production
WORKDIR /app

# Exactly the locked production dependencies — no dev tools, no npm cache in the image
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Code is owned by root and only readable by the app user: the app cannot modify itself
COPY worker.js healthcheck.js ./

# The official Node images ship an unprivileged user called "node" (uid 1000)
USER node

CMD ["node", "worker.js"]
EOF

docker build -t orbitbazaar/notifier-worker:1.0.0-rc1 "$SRC" 2>&1 | tail -1
docker run -d --name ob-worker-rc1 --network ob-lab-net -e REDIS_URL=redis://ob-redis:6379 orbitbazaar/notifier-worker:1.0.0-rc1
sleep 3
docker exec ob-worker-rc1 id
docker exec ob-worker-rc1 ps -o pid,user,args
docker exec ob-worker-rc1 sh -c 'echo "// hacked" >> /app/worker.js' ; echo "write attempt exit code: $?"
docker exec ob-redis redis-cli LPUSH orders:events '{"id":1002,"sku":"OB-ILKAL-SAREE","qty":1,"phone":"+91-98450-00002"}'
sleep 1
time docker stop ob-worker-rc1
docker inspect ob-worker-rc1 --format 'Exit code: {{.State.ExitCode}}'; docker logs --tail 3 ob-worker-rc1
docker image ls orbitbazaar/notifier-worker --format 'table {{.Tag}}\t{{.Size}}'
```

**🔍 What the instructions do**

| Instruction | Fixes |
|---|---|
| `FROM node:26-alpine` | Same Node 26, a fraction of the size, far fewer OS packages to patch |
| `npm ci --omit=dev` | Installs **exactly** what `package-lock.json` says, production dependencies only, and fails if the lock file and `package.json` disagree |
| `COPY` without `--chown` before `USER node` | Files belong to root; user `node` can read and run them but not change them |
| `USER node` | Every later instruction and the container itself run as uid 1000 |
| `CMD ["node", "worker.js"]` | Exec form: `node` **is** PID 1 and receives `SIGTERM` directly |

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Non-root | `id` | `uid=1000(node) gid=1000(node)` |
| Node is PID 1 | `ps` | PID `1` is `node worker.js` |
| Code protected | Write attempt | `Permission denied`, exit code `1` (or `2`) |
| Graceful | `time` + logs | Under **2 s**, exit code **0**, logs end `SIGTERM received…` then `stopped cleanly` |
| Smaller | `image ls` | `1.0.0-rc1` about **160–170 MB** vs about 1.1 GB |

Ticket DKR-306 is done.

---

## Part C — Health and Identity  ·  ~20 min

> 🎫 **Ticket DKR-307 · from the SRE lead:** "Fix finding 3: I want to *see* when the worker is not
> working. And I want every image to tell me its version and the exact commit it was built from."

### ⭐ Step 4 — Add the Health Check and Labels

```bash
cat > "$SRC/Dockerfile" <<'EOF'
FROM node:26-alpine

ARG VERSION=dev
ARG GIT_SHA=unknown
ARG BUILD_DATE=unknown

ENV NODE_ENV=production \
    APP_VERSION=${VERSION}

LABEL org.opencontainers.image.title="orbit-bazaar notifier-worker" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.source="https://git.orbitbazaar.example/platform/notifier-worker"

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY worker.js healthcheck.js ./

USER node

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["node", "healthcheck.js"]

CMD ["node", "worker.js"]
EOF

docker build \
  --build-arg VERSION=1.0.0 \
  --build-arg GIT_SHA=3f9c2a1 \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -t orbitbazaar/notifier-worker:1.0.0 "$SRC" 2>&1 | tail -1

docker image inspect orbitbazaar/notifier-worker:1.0.0 --format '{{json .Config.Labels}}' | python3 -m json.tool
```

### ⭐ Step 5 — Run It Production-Style and Test the Health Signal

```bash
docker rm -f ob-worker-bad ob-worker-rc1 2>/dev/null
docker run -d --name ob-notifier-worker --network ob-lab-net \
  -e REDIS_URL=redis://ob-redis:6379 \
  --restart unless-stopped \
  --memory 128m --memory-swap 128m --cpus 0.25 --pids-limit 50 \
  --read-only --tmpfs /tmp:rw,size=4m \
  --log-opt max-size=10m --log-opt max-file=3 \
  --label app=orbit-bazaar --label env=dev --label owner=notifications \
  orbitbazaar/notifier-worker:1.0.0
sleep 15; docker ps --filter name=ob-notifier-worker --format '{{.Names}}: {{.Status}}'

docker stop ob-redis
sleep 40
docker ps --filter name=ob-notifier-worker --format '{{.Names}}: {{.Status}}'
docker inspect ob-notifier-worker --format 'Health={{.State.Health.Status}} Restarts={{.RestartCount}}'

docker start ob-redis
sleep 20
docker ps --filter name=ob-notifier-worker --format '{{.Names}}: {{.Status}}'
docker exec ob-redis redis-cli LPUSH orders:events '{"id":1003,"sku":"OB-CHANNAPATNA","qty":1,"phone":"+91-98450-00003"}'
sleep 2; docker logs --tail 3 ob-notifier-worker
```

**🔍 What the commands do**

- `ARG` values passed with `--build-arg` feed the `LABEL`s; in a real pipeline `GIT_SHA` comes from
  `git rev-parse --short HEAD`.
- `HEALTHCHECK CMD ["node","healthcheck.js"]` checks the **heartbeat**: the container is healthy only
  while the loop is really running.
- Stopping Redis makes the worker exit with code 1 (lost connection); the restart policy starts it
  again, but it now waits for Redis without writing heartbeats — so it shows **unhealthy** and its
  `RestartCount` goes up. When Redis returns, the worker reconnects and turns healthy by itself.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Labels | Step 4 JSON | `version: 1.0.0`, `revision: 3f9c2a1`, a `created` timestamp, `source` |
| Healthy | First `docker ps` | `ob-notifier-worker: Up … (healthy)` |
| Redis down | Second check | `(unhealthy)` and `Restarts=1` (or more) |
| Self-healing | After `docker start ob-redis` | `(healthy)` again, and the order `#1003` SMS in the logs |

Ticket DKR-307 is done.

---

## Part D — Make the Standard Automatic  ·  ~20 min

> 🎫 **Ticket DKR-308 · from the platform lead:** "Good fixes get undone by the next person who edits a
> Dockerfile. Add two gates every build must pass: a Dockerfile linter and our image policy."

### ⭐ Step 6 — Lint With hadolint

```bash
docker run --rm -i hadolint/hadolint:v2.12.0 < "$SRC/Dockerfile.bad" | tee "$WORK/hadolint-bad.txt"
docker run --rm -i hadolint/hadolint:v2.12.0 < "$SRC/Dockerfile"     | tee "$WORK/hadolint-good.txt"
echo "bad: $(wc -l < "$WORK/hadolint-bad.txt") findings · good: $(wc -l < "$WORK/hadolint-good.txt") findings"
```

**🔍 What the commands do:** hadolint reads a Dockerfile on standard input and reports rule codes
(`DL3xxx` for Dockerfile practices, `SCxxxx` for shell problems inside `RUN`). Each code has a page
explaining the risk; a team can ignore a specific rule with a comment in the Dockerfile and a reason.

### ⭐ Step 7 — The Orbit Bazaar Image Policy

<details>
<summary>👉 <b>Click to view</b> — create <code>image-policy-check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/image-policy-check.sh.tmp" <<'POLICY_SH'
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
POLICY_SH
mv "$WORK/image-policy-check.sh.tmp" "$WORK/image-policy-check.sh" && chmod +x "$WORK/image-policy-check.sh"
echo "✔ image-policy-check.sh created. Run it with: $WORK/image-policy-check.sh"
```

</details>

```bash
cd "$WORK"
./image-policy-check.sh orbitbazaar/notifier-worker:bad   | tee policy-bad.txt;  echo "exit code: ${PIPESTATUS[0]}"
./image-policy-check.sh orbitbazaar/notifier-worker:1.0.0 | tee policy-good.txt; echo "exit code: ${PIPESTATUS[0]}"
```

**🔍 What the script does:** it reads the image's metadata with `docker image inspect` and checks seven
rules — non-root user, health check, exec form, OCI labels, a version tag, a size limit and no
secret-looking environment variables. A non-zero exit code makes a CI pipeline stop before the push.

### 🚀 Step 8 — Pin the Base Image by Digest  ·  *stretch*

```bash
DIGEST=$(docker buildx imagetools inspect node:26-alpine | awk '/^Digest:/ {print $2; exit}')
echo "node:26-alpine = $DIGEST"
sed -i "s|^FROM node:26-alpine.*|FROM node:26-alpine@${DIGEST}|" "$SRC/Dockerfile"
head -1 "$SRC/Dockerfile"
docker build -q --build-arg VERSION=1.0.0 --build-arg GIT_SHA=3f9c2a1 -t orbitbazaar/notifier-worker:1.0.0 "$SRC"
```

**🔍 What the commands do:** a pinned base makes today's build reproducible next month. The tag stays
in the line for humans; Docker uses the digest. Updating the base becomes a deliberate change that
shows up in code review (tools like Renovate or Dependabot open those changes automatically).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Lint | Step 6 | Several findings for the bad Dockerfile; none (or far fewer) for the hardened one |
| Policy, bad image | Step 7 | `FAIL` on P1 (root), P2 (no health check), P4 (no labels) and P6 (size), `RESULT: FAIL`, exit code `1` |
| Policy, good image | Step 7 | All `PASS`, `RESULT: PASS`, exit code `0` |
| Pinned | Step 8 | `FROM node:26-alpine@sha256:…` |

Ticket DKR-308 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/break.sh.tmp" <<'BREAK_SH'
#!/usr/bin/env bash
# 0023 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0023}"; SRC="${SRC:-$HOME/codekerdos/labs/orbit-bazaar/notifier-worker}"; B="$WORK/broken"
docker rm -f ob-break-3 >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then rm -rf "$B"; docker image rm -f $(docker image ls 'ob-break-*' -q) >/dev/null 2>&1; echo "Reset done."; exit 0; fi
rm -rf "$B"
for n in 1 2 3 4; do mkdir -p "$B/$n"; cp "$SRC"/package.json "$SRC"/package-lock.json "$SRC"/worker.js "$SRC"/healthcheck.js "$B/$n/"; done
cat > "$B/1/Dockerfile" <<'EOF'
FROM node:26-alpine
WORKDIR /app
USER node
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY worker.js healthcheck.js ./
CMD ["node", "worker.js"]
EOF
cat > "$B/2/start.sh" <<'EOF'
#!/bin/sh
echo "notifier-worker: starting"
node worker.js
echo "notifier-worker: exited"
EOF
chmod +x "$B/2/start.sh"
cat > "$B/2/Dockerfile" <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY worker.js healthcheck.js start.sh ./
USER node
CMD ["/app/start.sh"]
EOF
cat > "$B/3/Dockerfile" <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY worker.js healthcheck.js ./
USER node
HEALTHCHECK --interval=5s --retries=2 CMD curl -fs http://localhost:3000/health || exit 1
CMD ["node", "worker.js"]
EOF
docker build -q -t ob-break-3 "$B/3" >/dev/null 2>&1 && docker run -d --name ob-break-3 --network ob-lab-net -e REDIS_URL=redis://ob-redis:6379 ob-break-3 >/dev/null 2>&1
rm "$B/4/package-lock.json"
cat > "$B/4/Dockerfile" <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY worker.js healthcheck.js ./
USER node
CMD ["node", "worker.js"]
EOF
cat <<'EOF'
Folders ~/codekerdos/labs/0023/broken/1 … 4:
  INC-1 "We moved USER up to be extra safe. Now the build fails."
  INC-2 "We kept a start script 'for logging'. Deploys are slow again."   (measure a stop)
  INC-3 "ob-break-3 processes orders fine but has been unhealthy since it started."
  INC-4 "npm ci fails in folder 4. It worked yesterday."
Fix each, build it as ob-break-<n>:fixed, and write incidents.md. When done: ./break.sh reset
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
<summary>✅ <b>Click to view</b> — answers for INC-1 to INC-4, with the exact fixes</summary>

Run each block in your terminal. Expected results: INC-2's `time docker stop` drops to well under a second with `Exit code: 0`; INC-3 prints `healthy`.

**INC-1 — USER before npm ci: permission denied**

`npm ci` fails with `EACCES: permission denied, mkdir '/app/node_modules'`. `WORKDIR /app` created `/app` as **root**, then `USER node` made `npm ci` run as `node`, who can't write there. Install as root, switch user at the end:

```bash
export WORK=~/codekerdos/labs/0023; cd "$WORK"
cat > broken/1/Dockerfile <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY worker.js healthcheck.js ./
USER node
CMD ["node", "worker.js"]
EOF
docker build -t ob-break-1:fixed broken/1
```

**INC-2 — start script: slow, lossy stops**

With `node worker.js` (no `exec`) the shell stays PID 1. `docker stop` sends SIGTERM to the shell, which doesn't pass it on; after 10 s Docker sends SIGKILL: exit `137`, about 10 s per stop. `exec` replaces the shell with node:

```bash
export WORK=~/codekerdos/labs/0023; cd "$WORK"
cat > broken/2/start.sh <<'EOF'
#!/bin/sh
echo "notifier-worker: starting"
exec node worker.js
EOF
chmod +x broken/2/start.sh
docker build -t ob-break-2:fixed broken/2
docker run -d --name ob-break-2 --network ob-lab-net -e REDIS_URL=redis://ob-redis:6379 ob-break-2:fixed
sleep 3; time docker stop ob-break-2
docker inspect ob-break-2 --format 'Exit code: {{.State.ExitCode}}'; docker rm ob-break-2
```

**INC-3 — health check that can never pass**

`docker inspect ob-break-3 --format '{{json .State.Health.Log}}'` shows `/bin/sh: curl: not found` on every run. The Alpine node image has no `curl`, and the worker listens on **no** port anyway. Check the heartbeat with `healthcheck.js`, as in the real Dockerfile:

```bash
export WORK=~/codekerdos/labs/0023; cd "$WORK"
cat > broken/3/Dockerfile <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY worker.js healthcheck.js ./
USER node
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["node", "healthcheck.js"]
CMD ["node", "worker.js"]
EOF
docker build -t ob-break-3:fixed broken/3
docker rm -f ob-break-3
docker run -d --name ob-break-3 --network ob-lab-net -e REDIS_URL=redis://ob-redis:6379 ob-break-3:fixed
sleep 25; docker inspect ob-break-3 --format '{{.State.Health.Status}}'
```

**INC-4 — npm ci without a lock file**

`npm ci` fails with `The npm ci command can only install with an existing package-lock.json`. The lock file was deleted from folder 4 (`package*.json` then matches only `package.json`). Restore it from the project (in real life: from Git):

```bash
export WORK=~/codekerdos/labs/0023; cd "$WORK"
cp "${SRC:-$HOME/codekerdos/labs/orbit-bazaar/notifier-worker}/package-lock.json" broken/4/
docker build -t ob-break-4:fixed broken/4
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>incidents.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0023/incidents.md <<'EOF'
# Incidents — lab 0023

## INC-1 — build fails after moving USER up
Symptom: npm ci failed with EACCES: permission denied, mkdir '/app/node_modules'
Cause: WORKDIR /app created /app as root, and USER node came before npm ci, so node could not write into /app
Fix: install dependencies as root and put USER node after the last COPY; built ob-break-1:fixed
Prevent: USER goes after installs; hadolint and the image policy check the final user

## INC-2 — deploys slow again
Symptom: docker stop took about 10 seconds and the container exited with 137, without the clean-shutdown log line
Cause: start.sh ran node as a child of /bin/sh; the shell is PID 1 and does not forward SIGTERM, so Docker had to SIGKILL after the 10 s timeout
Fix: used exec node worker.js in start.sh; docker stop now takes well under a second and exits 0
Prevent: exec-form CMD, or exec on the last line of any start script

## INC-3 — ob-break-3 always unhealthy
Symptom: orders were processed but the container stayed unhealthy; the health log said /bin/sh: curl: not found
Cause: the HEALTHCHECK used curl, which the node:26-alpine image does not have, against port 3000, where the worker does not listen
Fix: HEALTHCHECK CMD ["node", "healthcheck.js"] checks the heartbeat file; ob-break-3:fixed turns healthy
Prevent: health checks must use tools inside the image and test real work

## INC-4 — npm ci fails in folder 4
Symptom: npm ci failed: it can only install with an existing package-lock.json
Cause: package-lock.json had been deleted, so COPY package*.json copied only package.json
Fix: restored package-lock.json from the project (Git) and built ob-break-4:fixed
Prevent: commit the lock file and protect it in code review; CI builds with npm ci
EOF
grep -c '^## INC-' ~/codekerdos/labs/0023/incidents.md
```

The last command must print `4`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# 0023 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0023}"; SRC="${SRC:-$HOME/codekerdos/labs/orbit-bazaar/notifier-worker}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
I=orbitbazaar/notifier-worker:1.0.0
ii() { docker image inspect --format "$1" "$I" 2>/dev/null; }
c_user()    { u=$(ii '{{.Config.User}}'); [ -n "$u" ] && [ "$u" != "root" ] && [ "$u" != "0" ]; }
c_health()  { [ -n "$(ii '{{if .Config.Healthcheck}}{{.Config.Healthcheck.Test}}{{end}}')" ]; }
c_exec()    { ii '{{json .Config.Cmd}}' | grep -q '^\["node","worker.js"\]'; }
c_size()    { [ "$(ii '{{.Size}}')" -lt 262144000 ]; }
c_labels()  { [ "$(ii '{{index .Config.Labels "org.opencontainers.image.version"}}')" = "1.0.0" ] && [ "$(ii '{{index .Config.Labels "org.opencontainers.image.revision"}}')" != "unknown" ]; }
c_pinned()  { grep -Eq '^FROM node:26-alpine@sha256:[0-9a-f]{64}' "$SRC/Dockerfile"; }
c_running() { [ "$(docker inspect ob-notifier-worker --format '{{.State.Health.Status}}')" = "healthy" ]; }
c_stop()    {
  docker rm -f ob-verify-stop >/dev/null 2>&1
  docker run -d --name ob-verify-stop --network ob-lab-net -e REDIS_URL=redis://ob-redis:6379 "$I" >/dev/null || return 1
  sleep 3; s=$(date +%s); docker stop ob-verify-stop >/dev/null; t=$(( $(date +%s) - s ))
  code=$(docker inspect ob-verify-stop --format '{{.State.ExitCode}}'); docker rm ob-verify-stop >/dev/null
  [ "$t" -le 4 ] && [ "$code" = "0" ]
}
c_policy()  { [ -x "$WORK/image-policy-check.sh" ] && "$WORK/image-policy-check.sh" "$I"; }
c_lint()    { [ -f "$WORK/hadolint-good.txt" ] && [ -s "$WORK/hadolint-bad.txt" ] && [ "$(wc -l < "$WORK/hadolint-good.txt")" -lt "$(wc -l < "$WORK/hadolint-bad.txt")" ]; }
c_fixed()   { for n in 1 2 3 4; do docker image inspect "ob-break-$n:fixed" >/dev/null 2>&1 || return 1; done; }

line "Lab 0023 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 15 "Image runs as a non-root user"                 "USER node" c_user
check 10 "Image has a HEALTHCHECK"                       "Step 4" c_health
check 10 "CMD is [\"node\",\"worker.js\"] (exec form)"     "Step 3" c_exec
check 5  "Image under 250 MB"                            "node:26-alpine + npm ci --omit=dev" c_size
check 5  "Labels version=1.0.0 and a real revision"      "--build-arg VERSION / GIT_SHA" c_labels
check 5  "🚀 Base image pinned by digest"                   "Step 8" c_pinned
check 15 "ob-notifier-worker is healthy"                 "Step 5; is ob-redis running?" c_running
check 15 "A fresh container stops gracefully (exit 0, ≤4 s)" "SIGTERM handled, node is PID 1" c_stop
check 10 "Image passes image-policy-check.sh"            "Step 7" c_policy
check 5  "hadolint: fewer findings for good than bad"    "Step 6" c_lint
check 5  "All four break-it images rebuilt as :fixed"    "Break it & Fix it" c_fixed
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
| Image: non-root, health check, exec form, size, labels, pinned | 50 |
| Running worker healthy · graceful stop measured on a fresh container | 30 |
| Policy and lint gates · break-it fixed | 20 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `evidence.md` (the three findings before and after), `hadolint-bad.txt`,
`hadolint-good.txt`, `policy-bad.txt`, `policy-good.txt` and `incidents.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>evidence.md</code> with the three findings before and after (filled in from your images)</summary>

```bash
export WORK=~/codekerdos/labs/0023
sz() { docker image inspect "orbitbazaar/notifier-worker:$1" --format '{{.Size}}' 2>/dev/null | awk '{ printf "%.0f MB", $1 / 1000000 }'; }
usr() { u=$(docker image inspect "orbitbazaar/notifier-worker:$1" --format '{{.Config.User}}' 2>/dev/null); echo "${u:-root}"; }
hc() { docker image inspect "orbitbazaar/notifier-worker:$1" --format '{{if .Config.Healthcheck}}{{json .Config.Healthcheck.Test}}{{else}}none{{end}}' 2>/dev/null; }
cmd() { docker image inspect "orbitbazaar/notifier-worker:$1" --format '{{json .Config.Cmd}}' 2>/dev/null; }
cat > "$WORK/evidence.md" <<EOF
# Lab 0023 — the three findings, before and after

| Finding | Before (:bad) | After (:1.0.0) |
|---|---|---|
| 1. Runs as root | user: $(usr bad); docker exec id showed uid=0(root) | user: $(usr 1.0.0) |
| 2. Shell is PID 1, slow and lossy stop | CMD $(cmd bad): /bin/sh is PID 1, docker stop took about 10 s, exit code 137, no "stopped cleanly" | CMD $(cmd 1.0.0): node is PID 1, stop under 1 s, exit code 0, "stopped cleanly" logged |
| 3. Huge image, no health check | $(sz bad), health check: $(hc bad) | $(sz 1.0.0), health check: $(hc 1.0.0) |
EOF
cat "$WORK/evidence.md"
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — Distroless: No Shell at All

```bash
cat > "$WORK/Dockerfile.distroless" <<'EOF'
FROM node:22-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM gcr.io/distroless/nodejs22-debian12:nonroot
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY worker.js healthcheck.js package.json ./
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 CMD ["/nodejs/bin/node", "healthcheck.js"]
CMD ["worker.js"]
EOF
docker build -f "$WORK/Dockerfile.distroless" -t orbitbazaar/notifier-worker:1.0.0-distroless "$SRC"
docker image ls orbitbazaar/notifier-worker --format 'table {{.Tag}}\t{{.Size}}'
docker run --rm --entrypoint sh orbitbazaar/notifier-worker:1.0.0-distroless -c id 2>&1 | head -1
```

**🔍 What it does:** the distroless image contains Node and its libraries — no shell, no package
manager, no `wget`. Its entrypoint is already `node`, so `CMD` lists only the script. The `:nonroot`
variant runs as uid 65532. An attacker who gets code execution finds almost no tools; you debug it with
a sidecar (Session 2).

### E2 — Discuss

Should the policy check live in each team's pipeline, or be enforced centrally — for example by the
registry refusing images that fail it, or by an admission check before deploy? What exceptions process
would you allow (a vendor image that must run as root)?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `npm ci` fails: `EACCES: permission denied, mkdir '/app/node_modules'` | `USER node` set before `npm ci`, and `/app` is owned by root | Install as root, then switch user; or `chown` the folder first |
| `npm ci` fails: lock file and `package.json` are out of sync | Someone edited one without the other | Regenerate the lock with `npm install --package-lock-only` and commit it |
| Worker logs `ECONNREFUSED … 6379` forever | `ob-redis` is not running, or the worker is not on `ob-lab-net` | `docker start ob-redis`; check `--network ob-lab-net` |
| `getaddrinfo ENOTFOUND ob-redis` | The container is on the default bridge, where names don't resolve | Add `--network ob-lab-net` |
| Health stays `starting` then `unhealthy` with Redis up | `--read-only` without a `/tmp` tmpfs: the heartbeat cannot be written | Add `--tmpfs /tmp` |
| hadolint: `unable to find image` | No internet or a typo in the tag | Check the tag `hadolint/hadolint:v2.12.0` |
| `image-policy-check.sh: Permission denied` | Not executable | `chmod +x image-policy-check.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep `orbitbazaar/notifier-worker:1.0.0` and the source — the capstone can reuse them.

```bash
./break.sh reset
docker rm -f ob-notifier-worker ob-worker-bad ob-worker-rc1 ob-redis 2>/dev/null
docker network rm ob-lab-net
docker image rm orbitbazaar/notifier-worker:bad orbitbazaar/notifier-worker:1.0.0-rc1 2>/dev/null
docker image ls orbitbazaar/notifier-worker
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Run as a non-root user; keep code owned by root so the app cannot change itself.
- Make your app PID 1 with exec form (or `exec` in scripts) and handle `SIGTERM` to finish work.
- A health check should prove **work is happening** (a heartbeat, a real request), not just that a process exists.
- Install dependencies from a lock file (`npm ci`, `pip install -r` with pins) and only for production.
- Labels make an image answer "which version, which commit, built when, from where".
- Standards survive only as automatic gates: a linter and a policy check in every pipeline.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Every service image: non-root, exec form, `SIGTERM`-safe, health check, OCI labels, pinned base.
- Run hadolint and the policy check in CI and block the push on failure.
- Automate base-image digest updates with a bot, and review them like code.
- Keep a short, documented exception list for images that cannot follow a rule — with an owner and an
  expiry date.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Dropping Linux capabilities, `no-new-privileges` | Least privilege at runtime | Runtime security has its own lab | Lab 0026 |
| Vulnerability scanning | Find CVEs in the image | Next chapter | Lab 0024 |
| Reproducible builds with `SOURCE_DATE_EPOCH` | Identical bytes from the same commit | Advanced | — |
| Admission control | Refuse non-compliant images at deploy time | Needs an orchestrator | Kubernetes program |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Dockerfile `USER`](https://docs.docker.com/reference/dockerfile/#user) · [`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck) · [`LABEL`](https://docs.docker.com/reference/dockerfile/#label)
- [Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Node.js Docker best practices (official image docs)](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)
- [`npm ci`](https://docs.npmjs.com/cli/commands/npm-ci)
- [hadolint rules](https://github.com/hadolint/hadolint#rules)
- [OCI image annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
- [Distroless images](https://github.com/GoogleContainerTools/distroless)

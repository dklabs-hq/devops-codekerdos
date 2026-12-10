# Answer Key — Capstone: Pulse Clinics Goes to Production

> 🔒 Trainer and grader use only. The capstone is marked entirely by rubric (100 + 10 bonus). This key gives
> a **reference solution** (one good answer, not the only one), what to look for on demo day, and how to
> award each rubric band.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1 · The hidden problems in the source (teams should find all five)

| Problem | Symptom | Expected fix |
|---|---|---|
| No lockfiles | `npm ci` fails | Generate in a container: `docker run --rm -v "$PWD/web":/w -w /w node:22-alpine npm install --package-lock-only --no-audit --no-fund` (same for `reminder-worker`) and commit them |
| Worker ignores `SIGTERM` | `docker stop` takes the full grace period, exit 137 | Handle `SIGTERM` in code (below) and/or `init: true`; exec-form `CMD` |
| API exits if the DB is not ready | Crash loop at first start | `depends_on: db: condition: service_healthy` + DB health check |
| `init.sql` only on an empty volume | Schema missing after a "fix" | Named volume; understand `/docker-entrypoint-initdb.d` runs once |
| API path prefix | Web shows "Cannot reach the booking service" | Web server rewrites `/api/…` → `/…` and proxies to `booking-api:8000` |

**Worker fix — tested: finishes the current SMS, exits 0 in ≈ 0.2 s**

```javascript
// Pulse Clinics reminder-worker — fixed: handles SIGTERM, finishes the current SMS, stops in < 1 s.
const fs = require('fs');
const { createClient } = require('redis');

const REDIS_URL = process.env.REDIS_URL || 'redis://localhost:6379';
const HEARTBEAT_FILE = process.env.HEARTBEAT_FILE || '/tmp/heartbeat';
const client = createClient({ url: REDIS_URL });
client.on('error', (err) => { if (!stopping) console.error(`reminder-worker: redis error: ${err.message}`); });

const mask = (phone) => {
  const digits = phone.replace(/\D/g, '');
  return 'x'.repeat(Math.max(0, digits.length - 4)) + digits.slice(-4);
};
let busy = false;
let stopping = false;

async function stop(signal) {
  if (stopping) return;
  stopping = true;
  console.log(`reminder-worker: ${signal} received, finishing the current reminder`);
  while (busy) await new Promise((r) => setTimeout(r, 50));
  try { await client.disconnect(); } catch { /* already closed */ }
  console.log('reminder-worker: stopped cleanly');
  process.exit(0);
}
process.on('SIGTERM', () => stop('SIGTERM'));
process.on('SIGINT', () => stop('SIGINT'));

async function main() {
  await client.connect();
  console.log(`reminder-worker: connected to ${REDIS_URL.replace(/\/\/[^@]*@/, '//***@')}`);
  while (!stopping) {
    fs.writeFileSync(HEARTBEAT_FILE, String(Date.now()));
    const item = await client.brPop('reminders', 5);
    if (!item) continue;
    busy = true;
    const job = JSON.parse(item.element);
    await new Promise((resolve) => setTimeout(resolve, 300));
    console.log(`reminder-worker: SMS to ${mask(job.phone)} — appointment #${job.id} at ${job.clinic}, ${job.slot}`);
    busy = false;
  }
}

main().catch((err) => {
  if (stopping) return;
  console.error(`reminder-worker: fatal: ${err.message}`);
  process.exit(1);
});
```

## 2 · Reference Dockerfiles

**`web/Dockerfile`** + **`web/nginx.conf`**

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine@sha256:<digest> AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY index.html vite.config.js ./
COPY src ./src
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.28-alpine@sha256:<digest>
ARG VERSION=dev
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="pulse-web" org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$GIT_SHA"
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/dist /usr/share/nginx/html
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:8080/healthz || exit 1
```

```nginx
server {
    listen 8080;
    resolver 127.0.0.11 valid=10s;
    root /usr/share/nginx/html;
    location = /healthz { return 200 "ok\n"; }
    location /api/ {
        set $api http://booking-api:8000;
        rewrite ^/api/(.*)$ /$1 break;
        proxy_pass $api;
    }
    location / { try_files $uri /index.html; }
}
```

**`booking-api/Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim@sha256:<digest> AS build
RUN python -m venv /venv
COPY requirements.txt .
RUN /venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.13-slim@sha256:<digest>
ARG VERSION=dev
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="booking-api" org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$GIT_SHA"
ENV PATH=/venv/bin:$PATH PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 APP_VERSION=$VERSION
COPY --from=build /venv /venv
WORKDIR /app
COPY app ./app
USER 10001
EXPOSE 8000
HEALTHCHECK --interval=10s --timeout=3s --retries=5 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**`reminder-worker/Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine@sha256:<digest> AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund

FROM node:22-alpine@sha256:<digest>
ARG VERSION=dev
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="reminder-worker" org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$GIT_SHA"
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY package.json worker.js ./
USER node
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD ["node", "-e", "const f=require('fs');try{process.exit(Date.now()-Number(f.readFileSync(process.env.HEARTBEAT_FILE||'/tmp/heartbeat','utf8'))<15000?0:1)}catch(e){process.exit(1)}"]
CMD ["node", "worker.js"]
```

Typical sizes: web ≈ 50–60 MB, booking-api ≈ 160–190 MB, worker ≈ 150–170 MB — inside the rubric targets.

## 3 · Reference Compose (validated with `docker compose config`)

**`compose.yaml`**

```yaml
name: pulse-clinics

x-hardened: &hardened
  cap_drop: [ALL]
  security_opt: ["no-new-privileges:true"]
  read_only: true

services:
  web:
    <<: *hardened
    build: { context: ./web, args: { VERSION: "${TAG:-dev}" } }
    image: ${REGISTRY:-local}/pc/web:${TAG:-dev}
    ports: ["127.0.0.1:8088:8080"]
    tmpfs: ["/tmp"]
    networks: [front]
    depends_on:
      booking-api: { condition: service_healthy }

  booking-api:
    <<: *hardened
    build: { context: ./booking-api, args: { VERSION: "${TAG:-dev}" } }
    image: ${REGISTRY:-local}/pc/booking-api:${TAG:-dev}
    environment:
      DATABASE_URL_FILE: /run/secrets/database_url
      REDIS_URL: redis://cache:6379/0
    user: "${HOST_UID:-1000}:${HOST_GID:-1000}"   # can read the 600 secret file owned by you (Lab 07-01 pattern)
    secrets: [database_url]
    networks: [front, queue, data]
    depends_on:
      db: { condition: service_healthy }
      cache: { condition: service_healthy }

  reminder-worker:
    <<: *hardened
    build: { context: ./reminder-worker, args: { VERSION: "${TAG:-dev}" } }
    image: ${REGISTRY:-local}/pc/reminder-worker:${TAG:-dev}
    environment:
      REDIS_URL: redis://cache:6379/0
    tmpfs: ["/tmp"]
    stop_grace_period: 10s
    networks: [queue]
    depends_on:
      cache: { condition: service_healthy }

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: pulse
      POSTGRES_DB: pulse
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/10-init.sql:ro
    shm_size: 128m
    security_opt: ["no-new-privileges:true"]
    networks: [data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pulse -d pulse"]
      interval: 5s
      retries: 10

  cache:
    image: redis:7.4-alpine
    command: ["redis-server", "--save", "", "--appendonly", "no"]
    security_opt: ["no-new-privileges:true"]
    networks: [queue]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 10

networks:
  front: {}
  queue: { internal: true }
  data: { internal: true }

volumes:
  db-data: {}

secrets:
  db_password: { file: ./secrets/db_password }
  database_url: { file: ./secrets/database_url }
```

**`compose.prod.yaml`**

```yaml
x-logging: &logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }
x-prod: &prod
  restart: unless-stopped
  logging: *logging
  pull_policy: missing

services:
  web:
    <<: *prod
    build: !reset null
    image: ${REGISTRY:?set REGISTRY}/pc/web:${TAG:?set TAG}
    deploy: { resources: { limits: { cpus: "0.25", memory: 64M } } }
  booking-api:
    <<: *prod
    build: !reset null
    image: ${REGISTRY:?set REGISTRY}/pc/booking-api:${TAG:?set TAG}
    deploy: { resources: { limits: { cpus: "0.50", memory: 256M } } }
  reminder-worker:
    <<: *prod
    build: !reset null
    image: ${REGISTRY:?set REGISTRY}/pc/reminder-worker:${TAG:?set TAG}
    deploy: { resources: { limits: { cpus: "0.25", memory: 128M } } }
  db:
    <<: *prod
    deploy: { resources: { limits: { cpus: "1.0", memory: 512M } } }
  cache:
    <<: *prod
    deploy: { resources: { limits: { cpus: "0.25", memory: 128M } } }
```

Secrets: `secrets/db_password` (random) and `secrets/database_url` =
`postgresql://pulse:<password>@db:5432/pulse`, both mode 600 — never in Git. Three networks: `front`
(web ↔ API), `queue` (internal: API, worker, cache), `data` (internal: API ↔ DB) — the web container cannot
resolve `db` at all.

## 4 · Delivery and operations (what to see in the repo and on EC2)

- **ECR:** `pc/web`, `pc/booking-api`, `pc/reminder-worker` with `scanOnPush`, `IMMUTABLE`, lifecycle
  (Lab 07-02 commands with `pc/` names). Signed digests (Cosign).
- **Host:** Lab 08-01 pattern — scripts for role/SG/user data, no inbound rules, IMDSv2 hop 1, Parameter
  Store for the DB password, a deploy script that verifies signatures and deploys `compose.digests.yaml`.
- **Backup/restore (Lab 05-01):** `docker compose exec db pg_dump -U pulse -Fc pulse > backups/pulse-<ts>.dump`
  on a timer; restore live with `pg_restore --clean --if-exists` into the running DB **or** into a fresh
  volume, then check `/api/appointments`.
- **Monitoring (Lab 08-02):** the six alerts with `name=~"pulse-clinics-.+"`, plus booking-specific
  ideas (5xx rate from nginx logs, queue length `LLEN reminders`).
- **Runbook:** deploy, roll back (previous digests file), rotate the DB password (change Parameter Store →
  `ALTER USER pulse PASSWORD …` → rewrite both secret files → restart API — no rebuild), restore, logs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5 · Demo-day checklist (trainer runs these; note pass/fail and time)

| Chaos check | Good result | Points it informs |
|---|---|---|
| `kill -9` the API's main process on the host | Container restarts within seconds; health back to healthy; alert fires if configured | Compose & networking · Operations |
| `sudo reboot` the EC2 host | All five back, healthy, in order, within ~2 minutes; data still there | Production host |
| Push an unsigned image / one with a CRITICAL CVE | Gate or deploy script refuses it; the team explains where | Security · Delivery |
| "Database corrupted" (trainer drops a table) | Restore from backup in < 10 minutes; API serves data again | Data |
| Rollback by a teammate who did not write the script, using only `RUNBOOK.md` | Done in < 5 minutes without help | Runbook & demo |
| `./capstone-check.sh` on the team's laptop | 12/12 (or each ❌ explained) | Images · Compose · Security |

## 6 · Marking guide

| Area | Pts | Full | Partial | Low |
|---|---|---|---|---|
| Images | 20 | All three multi-stage, non-root, health-checked, pinned, labelled; hadolint clean; sizes in target (20) | One image misses 1–2 standards or is over size (12–16) | Single-stage or root images (0–8) |
| Compose & networking | 15 | One-command start; web cannot reach db (proved); healthy ordering; worker stops < 5 s (15) | One of these missing (8–12) | Several missing (0–6) |
| Security | 20 | No fixable CRITICAL (or justified with expiry); SBOMs; signatures verified before deploy; least privilege; no PII in logs (20) | Signing or SBOM missing, or PII in logs (10–15) | No scanning/signing (0–6) |
| Registry & delivery | 10 | ECR immutable + lifecycle; deploy and rollback by digest **live** (10) | Tag-based deploy or rollback not shown (5–7) | Manual `docker run` on the server (0–3) |
| Production host & ops | 15 | Rebuilt from scripts; survives reboot; log rotation; no AWS keys on disk; monitoring with alerts (15) | Manual steps on the host, or no alerts (8–11) | Hand-built server (0–5) |
| Data | 10 | Backup + live restore within 10 minutes (10) | Restore works but slow or needs help (5–7) | No working restore (0–3) |
| Runbook & demo | 10 | A teammate who did not build it completes the rollback from the runbook alone (10) | Needs hints (5–7) | Cannot (0–3) |
| Bonus | +10 | Multi-arch (+4), pull-through cache (+3), design note with real trade-offs (+3) | — | — |

**Common mistakes:** web and DB on the same network; `DATABASE_URL` as a plain environment variable
in `compose.yaml`; worker "fixed" only with a shorter `stop_grace_period`; restore never tested before
demo day; phone numbers logged by a debug line the team added.

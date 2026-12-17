# Capstone — Pulse Clinics Goes to Production

| Sessions | Team size | Environment | Cost | Builds on |
|---|---|---|---|---|
| S18 build day · S19 demo and review day (2 hrs each) + take-home between them | 2–3 | WSL2 + AWS ECR + AWS EC2 | 🟡 Low (around US$1 per team with strict cleanup) | All 17 sessions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 The Brief

***Pulse Clinics*** (a fictional company) runs appointment booking for 40 small clinics. Its system runs
on one hand-managed server that nobody dares to touch. Your team is hired to take it to production on
containers — and to leave it in a state the clinic's two-person IT team can operate.

You receive source code for five services and nothing else — no Dockerfiles, no Compose file, no
lockfiles, no documentation. It is a different application from Orbit Bazaar on purpose: you must apply
what you learned, not copy a lab.

| Service | Tech | Notes from the previous developer |
|---|---|---|
| `web` | React (Vite) build, served by Nginx | "Calls the API on `/api` — the API itself has no `/api` prefix" |
| `booking-api` | Python 3.13 · FastAPI | "Needs `DATABASE_URL` and `REDIS_URL` (or `_FILE` variants). Won't start without the DB." |
| `reminder-worker` | Node.js 26 | "Sends SMS reminders; sometimes takes ages to stop" |
| `db` | PostgreSQL 17 | "Lost data once when the server was rebuilt. Schema in `db/init.sql`." |
| `cache` | Redis 7.4 | "Used for slot caching and the `reminders` queue" |

> **🤔 Think first:** the appointments table holds patient names and phone numbers — personal health-related
> data. Which of your decisions (logs, backups, access to the database, where secrets live) change because
> of that?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Contract (so the self-check and the trainer can test every team the same way)

| Item | Must be |
|---|---|
| Project folder | `~/codekerdos/labs/capstone/pulse-clinics` with `compose.yaml`, `compose.prod.yaml` and one folder per service |
| Compose project / services | `pulse-clinics` · `web`, `booking-api`, `reminder-worker`, `db`, `cache` |
| Local URL | `http://localhost:8088` → the web app; `http://localhost:8088/api/health` → booking-api health |
| ECR repositories | `pc/web`, `pc/booking-api`, `pc/reminder-worker` in `ap-south-1` |
| Image tags | Semantic versions (`1.0.0`, …); production pulls **by digest** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📦 Get the Source Code

```bash
export PC=~/codekerdos/labs/capstone/pulse-clinics
mkdir -p "$PC"/{booking-api/app,reminder-worker,web/src,db} && cd "$PC"
```

<details>
<summary>👉 <b>Click to view</b> — <code>booking-api</code> (FastAPI) — copy the whole block into your terminal</summary>

```bash
cat > "$PC/booking-api/requirements.txt" <<'EOF'
fastapi==0.115.6
uvicorn==0.34.0
psycopg[binary]==3.2.3
redis==5.2.1
EOF
touch "$PC/booking-api/app/__init__.py"
cat > "$PC/booking-api/app/main.py" <<'EOF'
"""Pulse Clinics booking-api: clinics, free slots and appointments.
Config: DATABASE_URL and REDIS_URL (or DATABASE_URL_FILE / REDIS_URL_FILE pointing to a file)."""
import json
import os
import socket
from contextlib import asynccontextmanager
from datetime import date, datetime, time, timedelta

import psycopg
import redis
from fastapi import FastAPI, HTTPException, Response
from pydantic import BaseModel

APP_VERSION = os.getenv("APP_VERSION", "dev")
SLOT_MINUTES = 30
OPEN, CLOSE = time(9, 0), time(17, 0)


def setting(name):
    path = os.getenv(name + "_FILE")
    if path:
        with open(path, encoding="utf-8") as f:
            return f.read().strip()
    value = os.getenv(name)
    if not value:
        raise RuntimeError(f"{name} or {name}_FILE must be set")
    return value


@asynccontextmanager
async def lifespan(app):
    app.state.db_url = setting("DATABASE_URL")
    app.state.cache = redis.Redis.from_url(setting("REDIS_URL"), decode_responses=True, socket_timeout=3)
    # Fail fast: without its database the API is useless, so it refuses to start.
    with psycopg.connect(app.state.db_url, connect_timeout=5) as conn:
        conn.execute("SELECT 1 FROM clinics LIMIT 1")
    app.state.cache.ping()
    print(f"booking-api {APP_VERSION}: database and cache reachable", flush=True)
    yield


app = FastAPI(title="Pulse Clinics booking-api", version=APP_VERSION, lifespan=lifespan)


def db():
    return psycopg.connect(app.state.db_url, connect_timeout=5)


class AppointmentIn(BaseModel):
    clinic_id: int
    patient_name: str
    phone: str
    slot: datetime


@app.get("/health")
def health(response: Response):
    checks = {}
    try:
        with db() as conn:
            conn.execute("SELECT 1")
        checks["database"] = "ok"
    except Exception as e:  # noqa: BLE001
        checks["database"] = f"error: {e.__class__.__name__}"
    try:
        app.state.cache.ping()
        checks["cache"] = "ok"
    except Exception as e:  # noqa: BLE001
        checks["cache"] = f"error: {e.__class__.__name__}"
    healthy = all(v == "ok" for v in checks.values())
    response.status_code = 200 if healthy else 503
    return {"status": "ok" if healthy else "degraded", **checks}


@app.get("/clinics")
def clinics():
    with db() as conn:
        rows = conn.execute("SELECT id, name, city FROM clinics ORDER BY id").fetchall()
    return [{"id": r[0], "name": r[1], "city": r[2]} for r in rows]


@app.get("/slots")
def slots(clinic_id: int, day: date):
    key = f"slots:{clinic_id}:{day.isoformat()}"
    cached = app.state.cache.get(key)
    if cached:
        return {"clinic_id": clinic_id, "day": day.isoformat(), "cached": True, "free": json.loads(cached)}
    with db() as conn:
        taken = {r[0].strftime("%H:%M") for r in conn.execute(
            "SELECT slot FROM appointments WHERE clinic_id = %s AND slot::date = %s", (clinic_id, day)).fetchall()}
    free, t = [], datetime.combine(day, OPEN)
    while t.time() < CLOSE:
        if t.strftime("%H:%M") not in taken:
            free.append(t.strftime("%H:%M"))
        t += timedelta(minutes=SLOT_MINUTES)
    app.state.cache.setex(key, 30, json.dumps(free))
    return {"clinic_id": clinic_id, "day": day.isoformat(), "cached": False, "free": free}


@app.post("/appointments", status_code=201)
def book(a: AppointmentIn):
    with db() as conn:
        clinic = conn.execute("SELECT name FROM clinics WHERE id = %s", (a.clinic_id,)).fetchone()
        if not clinic:
            raise HTTPException(404, "unknown clinic")
        try:
            row = conn.execute(
                "INSERT INTO appointments (clinic_id, patient_name, phone, slot) VALUES (%s, %s, %s, %s) RETURNING id",
                (a.clinic_id, a.patient_name, a.phone, a.slot)).fetchone()
        except psycopg.errors.UniqueViolation:
            raise HTTPException(409, "slot already booked") from None
    appointment = {"id": row[0], "clinic": clinic[0], "patient_name": a.patient_name, "phone": a.phone,
                   "slot": a.slot.strftime("%Y-%m-%d %H:%M")}
    app.state.cache.delete(f"slots:{a.clinic_id}:{a.slot.date().isoformat()}")
    app.state.cache.lpush("reminders", json.dumps(appointment))
    print(f"booking-api: appointment #{row[0]} at {clinic[0]} {appointment['slot']}", flush=True)
    return appointment


@app.get("/appointments")
def appointments(clinic_id: int | None = None):
    sql = "SELECT a.id, c.name, a.patient_name, a.slot FROM appointments a JOIN clinics c ON c.id = a.clinic_id"
    params = ()
    if clinic_id is not None:
        sql, params = sql + " WHERE a.clinic_id = %s", (clinic_id,)
    with db() as conn:
        rows = conn.execute(sql + " ORDER BY a.id DESC LIMIT 50", params).fetchall()
    return [{"id": r[0], "clinic": r[1], "patient_name": r[2], "slot": r[3].strftime("%Y-%m-%d %H:%M")} for r in rows]


@app.get("/version")
def version():
    return {"service": "booking-api", "version": APP_VERSION, "host": socket.gethostname()}
EOF
echo "booking-api: $(wc -l < "$PC/booking-api/app/main.py") lines"
```

</details>

<details>
<summary>👉 <b>Click to view</b> — <code>reminder-worker</code> (Node.js) — copy the whole block into your terminal</summary>

```bash
cat > "$PC/reminder-worker/package.json" <<'EOF'
{
  "name": "reminder-worker",
  "version": "1.0.0",
  "private": true,
  "description": "Pulse Clinics — sends appointment reminders from the Redis 'reminders' queue",
  "main": "worker.js",
  "scripts": {
    "start": "node worker.js"
  },
  "dependencies": {
    "redis": "4.7.0"
  }
}
EOF
cat > "$PC/reminder-worker/worker.js" <<'EOF'
// Pulse Clinics reminder-worker: takes appointments from the Redis list "reminders" and "sends" an SMS.
// Config: REDIS_URL (default redis://localhost:6379), HEARTBEAT_FILE (default /tmp/heartbeat).
const fs = require('fs');
const { createClient } = require('redis');

const REDIS_URL = process.env.REDIS_URL || 'redis://localhost:6379';
const HEARTBEAT_FILE = process.env.HEARTBEAT_FILE || '/tmp/heartbeat';
const client = createClient({ url: REDIS_URL });
client.on('error', (err) => console.error(`reminder-worker: redis error: ${err.message}`));

// Patient phone numbers are personal data: never log them in full.
const mask = (phone) => {
  const digits = phone.replace(/\D/g, '');
  return 'x'.repeat(Math.max(0, digits.length - 4)) + digits.slice(-4);
};

async function main() {
  await client.connect();
  console.log(`reminder-worker: connected to ${REDIS_URL.replace(/\/\/[^@]*@/, '//***@')}`);
  for (;;) {
    fs.writeFileSync(HEARTBEAT_FILE, String(Date.now()));
    const item = await client.brPop('reminders', 5);
    if (!item) continue;
    const job = JSON.parse(item.element);
    await new Promise((resolve) => setTimeout(resolve, 300)); // the SMS gateway is slow
    console.log(`reminder-worker: SMS to ${mask(job.phone)} — appointment #${job.id} at ${job.clinic}, ${job.slot}`);
  }
}

main().catch((err) => {
  console.error(`reminder-worker: fatal: ${err.message}`);
  process.exit(1);
});
EOF
echo "reminder-worker: $(wc -l < "$PC/reminder-worker/worker.js") lines"
```

</details>

<details>
<summary>👉 <b>Click to view</b> — <code>web</code> (React + Vite) — copy the whole block into your terminal</summary>

```bash
cat > "$PC/web/package.json" <<'EOF'
{
  "name": "pulse-web",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "react": "18.3.1",
    "react-dom": "18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "4.3.4",
    "vite": "5.4.11"
  }
}
EOF
cat > "$PC/web/vite.config.js" <<'EOF'
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

// In development, /api/* goes to a local booking-api with the /api prefix removed.
// In production, the web server must do the same.
export default defineConfig({
  plugins: [react()],
  server: { proxy: { '/api': { target: 'http://localhost:8000', rewrite: (p) => p.replace(/^\/api/, '') } } },
});
EOF
cat > "$PC/web/index.html" <<'EOF'
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Pulse Clinics — Book an appointment</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
EOF
cat > "$PC/web/src/main.jsx" <<'EOF'
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(<App />);
EOF
cat > "$PC/web/src/App.jsx" <<'EOF'
import { useEffect, useState } from 'react';

const today = () => new Date().toISOString().slice(0, 10);
const box = { fontFamily: 'system-ui, sans-serif', maxWidth: 640, margin: '2rem auto', padding: '0 1rem' };

export default function App() {
  const [clinics, setClinics] = useState([]);
  const [clinicId, setClinicId] = useState('');
  const [day, setDay] = useState(today());
  const [slots, setSlots] = useState([]);
  const [form, setForm] = useState({ patient_name: '', phone: '' });
  const [message, setMessage] = useState('');

  useEffect(() => {
    fetch('/api/clinics').then((r) => r.json()).then((list) => {
      setClinics(list);
      if (list.length) setClinicId(String(list[0].id));
    }).catch(() => setMessage('Cannot reach the booking service.'));
  }, []);

  useEffect(() => {
    if (!clinicId) return;
    fetch(`/api/slots?clinic_id=${clinicId}&day=${day}`).then((r) => r.json())
      .then((s) => setSlots(s.free || [])).catch(() => setSlots([]));
  }, [clinicId, day, message]);

  const book = async (slot) => {
    const res = await fetch('/api/appointments', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ clinic_id: Number(clinicId), ...form, slot: `${day}T${slot}:00` }),
    });
    const body = await res.json();
    setMessage(res.ok ? `Booked #${body.id} at ${body.clinic}, ${body.slot}. A reminder SMS is on its way.` : `Sorry: ${body.detail}`);
  };

  return (
    <main style={box}>
      <h1>Pulse Clinics</h1>
      <p>Book an appointment at one of our clinics.</p>
      <label>Clinic{' '}
        <select value={clinicId} onChange={(e) => setClinicId(e.target.value)}>
          {clinics.map((c) => <option key={c.id} value={c.id}>{c.name} — {c.city}</option>)}
        </select>
      </label>{' '}
      <label>Day <input type="date" value={day} onChange={(e) => setDay(e.target.value)} /></label>
      <p>
        <input placeholder="Patient name" value={form.patient_name} onChange={(e) => setForm({ ...form, patient_name: e.target.value })} />{' '}
        <input placeholder="Mobile number" value={form.phone} onChange={(e) => setForm({ ...form, phone: e.target.value })} />
      </p>
      <div>
        {slots.map((s) => (
          <button key={s} style={{ margin: 4 }} disabled={!form.patient_name || !form.phone} onClick={() => book(s)}>{s}</button>
        ))}
      </div>
      {message && <p role="status"><b>{message}</b></p>}
    </main>
  );
}
EOF
echo "web: $(find "$PC/web" -type f | wc -l) files"
```

</details>

<details>
<summary>👉 <b>Click to view</b> — <code>db/init.sql</code> — copy the whole block into your terminal</summary>

```bash
cat > "$PC/db/init.sql" <<'EOF'
-- Pulse Clinics schema and the 5 pilot clinics. Runs once, on an EMPTY database.
CREATE TABLE clinics (
  id    serial PRIMARY KEY,
  name  text NOT NULL,
  city  text NOT NULL
);
CREATE TABLE appointments (
  id            serial PRIMARY KEY,
  clinic_id     integer NOT NULL REFERENCES clinics(id),
  patient_name  text NOT NULL,
  phone         text NOT NULL,
  slot          timestamp NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  UNIQUE (clinic_id, slot)
);
INSERT INTO clinics (name, city) VALUES
  ('Pulse Clinic Jayanagar', 'Bengaluru'),
  ('Pulse Clinic Koramangala', 'Bengaluru'),
  ('Pulse Clinic Banjara Hills', 'Hyderabad'),
  ('Pulse Clinic Anna Nagar', 'Chennai'),
  ('Pulse Clinic Kothrud', 'Pune');
EOF
find "$PC" -type f | sort
```

</details>

✅ **Checkpoint:** 11 files. There are **no lockfiles**: generating `package-lock.json` for `web` and
`reminder-worker` (inside a `node:22` container, so nobody needs Node on their laptop) is your first task.

<details>
<summary>💡 <b>Click to view</b> — things the previous developer did not tell you (open only when stuck)</summary>

- `reminder-worker` has no `SIGTERM` handler. As PID 1 in a container, Node ignores `SIGTERM` unless
  the program handles it — so `docker stop` waits the full timeout and then kills it.
- `booking-api` exits at start-up when the database is not ready. Health-based start ordering matters.
- `db/init.sql` runs only on an **empty** data directory (`/docker-entrypoint-initdb.d/`).
- The web build is static files; the API path must be rewritten from `/api/…` to `/…` by the web server.
- `reminder-worker` writes a heartbeat file (`HEARTBEAT_FILE`, default `/tmp/heartbeat`) on every loop — useful for a health check.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📦 Deliverables

1. Production Dockerfiles: multi-stage, non-root, health checks, pinned bases, OCI labels
2. `compose.yaml` + `compose.prod.yaml`: networks that isolate tiers (web cannot reach `db`), a named volume
   for Postgres, secrets as files, limits, restart policies, log rotation and healthy-start ordering
3. Images in AWS ECR with scan on push, immutable tags and a lifecycle policy, signed with Cosign
4. Scan reports and SBOMs; zero fixable CRITICAL findings, or written exceptions with expiry dates
5. A hardened EC2 host built from scripts (reuse and adapt Lab 0028 and Assignment Level 3D), pulling images
   **by digest** with an instance role, verifying signatures before every deploy
6. A database backup and a demonstrated restore (Lab 0014)
7. Monitoring with at least the six alerts from Lab 0029, adapted to Pulse Clinics
8. `RUNBOOK.md`: deploy, roll back, rotate the database password, restore the database, where the logs are
   — plus an **AI usage note** if your team used AI tools ([AI guidelines](../../../../ai-guidelines.md))
9. **Architect track (optional bonus):** multi-arch images for Graviton (`linux/arm64`), an ECR
   pull-through cache for Docker Hub images, and a one-page design note: *when should Pulse Clinics move
   to Kubernetes or ECS — and why not yet?*

### Suggested plan

| When | Goal |
|---|---|
| S18 · first hour | Lockfiles, three Dockerfiles, `compose.yaml` running locally; booking works end-to-end |
| S18 · second hour | Hardening, scans, SBOMs, ECR repositories, first signed push |
| Take-home | Production overlay, EC2 host from scripts, deploy by digest, backup/restore, monitoring, runbook |
| S19 | Rehearse the demo; run the self-check; demo + chaos check |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Self-Check (local stack + ECR)

Run it on the laptop with the **local** stack up (`docker compose up -d`). It checks the contract and the
most common gaps. It is evidence for the review — the demo and the rubric decide the grade.

<details>
<summary>👉 <b>Click to view</b> — create <code>capstone-check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$PC/capstone-check.sh" <<'CHECK_SH'
#!/usr/bin/env bash
# Pulse Clinics capstone — self-check of the local stack and ECR. Saves capstone-check.txt
set -u
PC="${PC:-$HOME/codekerdos/labs/capstone/pulse-clinics}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
cd "$PC" || exit 1
PASS=0; TOTAL=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() { TOTAL=$((TOTAL + 1)); if "$2" >/dev/null 2>&1; then PASS=$((PASS + 1)); line "✅ $1"; else line "❌ $1"; line "      ↳ $3"; fi; }
DC="docker compose -p pulse-clinics"
cid() { $DC ps -q "$1"; }
c_config() { $DC -f compose.yaml config --quiet && $DC -f compose.yaml -f compose.prod.yaml config --quiet; }
c_multi()  { for s in web booking-api reminder-worker; do [ "$(grep -ciE '^FROM ' "$s/Dockerfile")" -ge 2 ] || return 1; done; }
c_locks()  { [ -s web/package-lock.json ] && [ -s reminder-worker/package-lock.json ]; }
c_nonroot(){ for s in web booking-api reminder-worker; do u=$(docker inspect --format '{{.Config.User}}' "$(cid "$s")"); [ -n "$u" ] && ! echo "$u" | grep -Eq '^(root|0)(:|$)' || return 1; done; }
c_healthy(){ for s in web booking-api reminder-worker db cache; do [ "$(docker inspect --format '{{if .State.Health}}{{.State.Health.Status}}{{end}}' "$(cid "$s")")" = healthy ] || return 1; done; }
c_flow()   { d=$(date -d '+2 days' +%F); t=$(printf '%02d:%02d' $((9 + RANDOM % 8)) $(( (RANDOM % 2) * 30 )))
             code=$(curl -s -o /dev/null -w '%{http_code}' -X POST http://localhost:8088/api/appointments -H 'Content-Type: application/json' \
               -d "{\"clinic_id\":$((1 + RANDOM % 5)),\"patient_name\":\"Self Check\",\"phone\":\"+91-90000-$((10000 + RANDOM % 89999))\",\"slot\":\"${d}T${t}:00\"}")
             { [ "$code" = 201 ] || [ "$code" = 409 ]; } && sleep 3 && $DC logs --since 30s reminder-worker | grep -q 'SMS to'; }
c_nopii()  { ! $DC logs reminder-worker booking-api 2>/dev/null | grep -Eq '\+91-[0-9]{5}-[0-9]{5}'; }
c_isolate(){ ! docker run --rm --network "container:$(cid web)" nicolaka/netshoot:v0.13 nc -z -w 2 db 5432; }
c_volume() { docker inspect --format '{{range .Mounts}}{{.Type}}:{{.Destination}} {{end}}' "$(cid db)" | grep -q 'volume:/var/lib/postgresql/data'; }
c_stop()   { s=$(date +%s); $DC stop reminder-worker >/dev/null 2>&1; e=$(( $(date +%s) - s )); $DC start reminder-worker >/dev/null 2>&1; [ "$e" -le 5 ]; }
c_logs()   { $DC -f compose.yaml -f compose.prod.yaml config --format json | python3 -c 'import sys,json
s=json.load(sys.stdin)["services"]; sys.exit(0 if all(v.get("logging",{}).get("options",{}).get("max-size") for v in s.values()) else 1)'; }
c_ecr()    { for r in web booking-api reminder-worker; do
               [ "$(aws ecr describe-repositories --region "$AWS_REGION" --repository-names "pc/$r" --query 'repositories[0].[imageScanningConfiguration.scanOnPush, imageTagMutability]' --output text | tr -s '[:space:]' ' ' | sed 's/ $//')" = "True IMMUTABLE" ] || return 1
               aws ecr get-lifecycle-policy --region "$AWS_REGION" --repository-name "pc/$r" >/dev/null || return 1; done; }

line "Pulse Clinics · capstone-check.sh · $(date '+%Y-%m-%d %H:%M') · team folder: $PC"
line "──────────────────────────────────────────────────────────────────────"
check "compose.yaml and compose.yaml + compose.prod.yaml are valid"    c_config  "docker compose config"
check "web, booking-api, reminder-worker: multi-stage Dockerfiles"      c_multi   "at least two FROM lines each"
check "Lockfiles committed for web and reminder-worker"                 c_locks   "generate in a node:22 container"
check "Your three images run as a non-root user"                        c_nonroot "USER in the Dockerfile"
check "All five services report healthy"                                c_healthy "HEALTHCHECK / healthcheck: for each"
check "Booking through http://localhost:8088/api reaches the worker"    c_flow    "web proxy /api → booking-api, queue → worker"
check "No full phone numbers in logs"                                   c_nopii   "personal data must be masked"
check "web cannot reach db:5432"                                        c_isolate "separate networks per tier"
check "Postgres data on a named volume"                                 c_volume  "volume at /var/lib/postgresql/data"
check "reminder-worker stops in 5 seconds or less"                      c_stop    "handle SIGTERM (or use an init)"
check "Production overlay: every service has log rotation"              c_logs    "logging.options.max-size"
check "ECR pc/*: scan on push, IMMUTABLE, lifecycle policy"             c_ecr     "Lab 0027"
line "──────────────────────────────────────────────────────────────────────"
line "Self-check: $PASS/$TOTAL passed"
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$PC/capstone-check.txt"; echo "Saved to $PC/capstone-check.txt"
CHECK_SH
chmod +x "$PC/capstone-check.sh"
```

</details>

```bash
cd "$PC" && ./capstone-check.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎬 Demo Day (Session 19)

Each team gets 10 minutes to demo live on EC2 (through Session Manager port forwarding), then the trainer
runs a **chaos check**:

1. Kill a container's main process — does it come back, and does the alert fire?
2. Reboot the EC2 host — does the whole stack come back, healthy, in the right order?
3. Push a deliberately vulnerable or unsigned image — does your process stop it reaching production?
4. "The database is corrupted" — restore it from backup, live.
5. A team member who did not build the deploy script performs a rollback using only `RUNBOOK.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points + 10 bonus)

| Area | Points | Full marks when |
|---|---|---|
| Images | 20 | All images multi-stage, non-root, health-checked, pass hadolint and the image policy (Lab 0023); sizes within target (web < 80 MB, booking-api < 200 MB, worker < 200 MB) |
| Compose & networking | 15 | One-command start; web cannot reach the DB; healthy-start ordering works; worker stops in seconds |
| Security | 20 | No fixable CRITICAL CVEs (or justified with expiry), SBOMs, signatures verified before deploy, least-privilege runtime, no PII in logs |
| Registry & delivery | 10 | ECR immutability + lifecycle; deploy and rollback by digest shown live |
| Production host & operations | 15 | Host rebuilt from scripts; survives reboot; logs rotated; no AWS keys on disk; monitoring with alerts |
| Data | 10 | Backup + restore demonstrated live |
| Runbook & demo | 10 | A teammate who did not build it can follow the runbook |
| Bonus (architect) | +10 | Multi-arch, pull-through cache, design note |

**Grade bands:** 85+ Distinction · 70–84 Merit · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after demo day)

Terminate the EC2 instance, delete the `pc/*` ECR repositories, the release bucket, the Parameter Store
entries, and the IAM role, instance profile and security group created for the capstone (adapt
`~/codekerdos/labs/0029/teardown.sh`). Show the trainer an empty resource list before leaving.

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Session 17 — AI Models with Docker](../session-17-ai-models-docker-model-runner/notes-session-17.md) · **Program:** Docker: Beginner to Expert

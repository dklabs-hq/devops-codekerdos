# Assignment Level 1 — Containerize a Python App & Build an Image Bill of Materials

| Level | Session | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 1 · Beginner | 4 · Dockerfiles & Docker Hub | Lab 0009 (Session 3) · Lab 0010 (Session 4) | 2–3 hours, take-home | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `python:3.13-slim`, `ob-registry` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

| Part | What you prove | Points |
|---|---|---|
| **A** — Containerize `seller-payouts` | You can write a production Dockerfile on your own: small, cache-friendly, pinned, labelled, health-checked, with nothing secret inside | 60 auto + 15 report |
| **B** — Image bill of materials | You can read what is inside any image — size, layers, base OS, digest, architectures — without trusting the tag | 25 |

> **🤔 Why a "bill of materials"?** A car maker can tell you which supplier made every part in a
> given car. When a part is recalled, they know which cars to call back. An image BOM does the same for
> base images: when a vulnerability hits Alpine or Debian, you know which services are affected.

### Your Scenario

The finance team at ***Orbit Bazaar*** (a fictional company) wrote a small Flask service that calculates
weekly seller payouts. It is going to production next month and must meet the standard you set in
Lab 0010. Security also wants a BOM of the five base images the company uses most.

### Naming

| Resource | Name |
|---|---|
| Working folder | `~/codekerdos/labs/assignment-l1` |
| Source | `~/codekerdos/labs/assignment-l1/seller-payouts` |
| Image | `orbitbazaar/seller-payouts:1.0.0`, pushed as `localhost:5000/ob/seller-payouts:1.0.0` |
| Container | `ob-seller-payouts` on host port **8090** |
| Documents | `build-report.md`, `image-bom.md` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**No earlier lab or assignment is needed.** The **Start here** block creates what this assignment starts from: the local registry `ob-registry` on `localhost:5000`. It only writes inside `~/codekerdos/labs/assignment-l1` and is safe to run again.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it first)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-l1
cat > ~/codekerdos/labs/assignment-l1/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# Assignment Level 1 — Start here. Creates everything this assignment starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/assignment-l1}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
# Local registry from Lab 0009 (started here if it is not running)
if ! curl -s http://localhost:5000/v2/ >/dev/null 2>&1; then
  docker start ob-registry >/dev/null 2>&1 || docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
    -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar registry:3 >/dev/null
  sleep 2
fi
curl -s http://localhost:5000/v2/ >/dev/null && ok "registry on localhost:5000"
echo "READY — the starting point for Assignment Level 1 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/assignment-l1/start-lab.sh && ~/codekerdos/labs/assignment-l1/start-lab.sh
```

</details>


```bash
export WORK=~/codekerdos/labs/assignment-l1
export SRC="$WORK/seller-payouts"
mkdir -p "$SRC/tests" "$SRC/docs" "$SRC/data" && cd "$SRC"
curl -s http://localhost:5000/v2/ && echo "registry OK"
```

Create the finance team's project folder exactly as they gave it to you:

<details>
<summary>👉 <b>Click to view</b> — create the <code>seller-payouts</code> project (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$SRC/requirements.txt" <<'EOF'
flask==3.1.0
gunicorn==23.0.0
EOF

cat > "$SRC/app.py" <<'EOF'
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
EOF

cat > "$SRC/local.env" <<'EOF'
# Developer's local settings — NEVER ship this
PAYOUT_BANK_API_KEY=ob_live_FAKE_9f3c2a71d04e4b8c
COMMISSION_RATE=0.08
EOF

cat > "$SRC/tests/test_payouts.py" <<'EOF'
from app import app

def test_health():
    assert app.test_client().get("/health").status_code == 200
EOF

echo "# seller-payouts — design notes" > "$SRC/docs/design.md"
dd if=/dev/urandom of="$SRC/data/payouts-2026.csv" bs=1M count=60 status=none
ls -la "$SRC"
```

</details>

✅ **Checkpoint:** `registry OK`, and the folder lists `app.py`, `requirements.txt`, `local.env`, `tests/`,
`docs/` and `data/`.

The app listens on whatever address gunicorn binds; it serves `GET /health`, `GET /payouts`,
`GET /payouts?seller=<name>` and `GET /version` (reads `APP_VERSION`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — Containerize `seller-payouts`

> 🎫 **Ticket DKR-210 · from the finance team:** "Please containerize seller-payouts for production.
> Run it with gunicorn on port 8090, two workers. Nothing from our laptops may end up in the image."

### Requirements

| # | Requirement |
|---|---|
| A1 | `Dockerfile` in `~/codekerdos/labs/assignment-l1/seller-payouts`, based on `python:3.13-slim` **pinned by digest** (`FROM python:3.13-slim@sha256:…`) |
| A2 | `.dockerignore` so that `local.env`, `tests/`, `docs/` and `data/` never reach the image (prove it) |
| A3 | Dependencies installed **before** the code is copied; a code-only change must rebuild in seconds |
| A4 | `ARG APP_VERSION` → `ENV APP_VERSION`; OCI labels `org.opencontainers.image.title`, `.version` and `.source` (`https://git.orbitbazaar.example/finance/seller-payouts`) |
| A5 | Exec-form `CMD` running gunicorn: `gunicorn --bind 0.0.0.0:8090 --workers 2 --worker-tmp-dir /tmp app:app` |
| A6 | A `HEALTHCHECK` in the image that calls `/health` (the slim image has no curl or wget) |
| A7 | Image `orbitbazaar/seller-payouts:1.0.0` under **250 MB**, pushed to `localhost:5000/ob/seller-payouts:1.0.0` |
| A8 | Container `ob-seller-payouts` on host port **8090**, healthy, `--read-only` with a tmpfs for `/tmp`, memory 192 MiB, 0.5 CPU, restart `unless-stopped`, log rotation, labels `app=orbit-bazaar`, `owner=finance` |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Find the digest without pulling anything:
  `docker buildx imagetools inspect python:3.13-slim | grep -m1 '^Digest:'`
- Prove nothing leaked: `docker run --rm orbitbazaar/seller-payouts:1.0.0 ls -la /app`
- gunicorn writes worker heartbeat files to a temporary folder — that is why `/tmp` must be writable.
- The `HEALTHCHECK` from Lab 0010 works with a different port.

</details>

### `build-report.md`

Write a short report with these four sections:

<details>
<summary>👉 <b>Click to view</b> — <code>build-report.md</code> template</summary>

```markdown
# seller-payouts — build report

## 1. Image size
| Image | Size |
|---|---|
| orbitbazaar/seller-payouts:1.0.0 | |

## 2. Build times
| Build | Time | Steps that ran (not CACHED) |
|---|---|---|
| First build | | |
| After changing one line in app.py | | |
| After adding a library to requirements.txt | | |

## 3. Proof that nothing leaked
<output of: docker run --rm orbitbazaar/seller-payouts:1.0.0 ls -la /app>

## 4. Why the base image is pinned by digest — and how we will update it
<3–5 sentences>
```

</details>

---

## Part B — Image Bill of Materials

> 🎫 **Ticket DKR-211 · from the security team:** "List what our five most-used base images really
> are — by digest, not by tag — so we can react fast when the next big vulnerability lands."

Fill in `~/codekerdos/labs/assignment-l1/image-bom.md` for these five images:

`nginx:1.30-alpine` · `python:3.13-slim` · `node:26-alpine` · `postgres:17-alpine` · `redis:8.2-alpine`

<details>
<summary>👉 <b>Click to view</b> — <code>image-bom.md</code> template</summary>

```markdown
# Orbit Bazaar — base image bill of materials (date: YYYY-MM-DD)

| Image (tag) | Index digest | Platforms | Base OS (name + version) | Layers (amd64) | Size on disk | Default user | Default command |
|---|---|---|---|---|---|---|---|
| nginx:1.30-alpine | sha256:… | | | | | | |
| python:3.13-slim | sha256:… | | | | | | |
| node:26-alpine | sha256:… | | | | | | |
| postgres:17-alpine | sha256:… | | | | | | |
| redis:8.2-alpine | sha256:… | | | | | | |

## Observations
- Which images share a base OS?
- Which images run as root by default?
- Which one would you update first if a critical OpenSSL bug were announced in Alpine, and how would you find every service using it?
```

</details>

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- `docker buildx imagetools inspect <image>` gives the index digest and platforms without pulling.
- After `docker pull`: `docker run --rm <image> cat /etc/os-release`, `docker image inspect` for
  `.Config.User`, `.Config.Cmd` and `.RootFS.Layers`, and `docker image ls` for size.
- An empty `.Config.User` means the container runs as **root**.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment Level 1 — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/assignment-l1}"; SRC="$WORK/seller-payouts"; REG="${REG:-localhost:5000}"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
I=orbitbazaar/seller-payouts:1.0.0; C=ob-seller-payouts
ii() { docker image inspect --format "$1" "$I" 2>/dev/null; }
ci() { docker inspect --format "$1" "$C" 2>/dev/null; }

c_image()   { docker image inspect "$I" >/dev/null; }
c_pinned()  { grep -Eq '^FROM[[:space:]]+python:3\.13-slim@sha256:[0-9a-f]{64}' "$SRC/Dockerfile"; }
c_noenv()   { ! docker run --rm --entrypoint sh "$I" -c 'find / -name local.env -not -path "/proc/*" 2>/dev/null' | grep -q local.env; }
c_notests() { ! docker run --rm --entrypoint sh "$I" -c 'ls -R /app 2>/dev/null' | grep -Eq 'test_payouts|design.md|payouts-2026'; }
c_order()   { awk '/^COPY requirements.txt/{r=NR} /^RUN .*pip install/{p=NR} /^COPY (app\.py|\. )/{a=NR} END{exit !(r && p && a && r<p && p<a)}' "$SRC/Dockerfile"; }
c_cmd()     { ii '{{json .Config.Cmd}}' | grep -q '^\["gunicorn"' && ii '{{json .Config.Cmd}}' | grep -q '0.0.0.0:8090'; }
c_labels()  { [ "$(ii '{{index .Config.Labels "org.opencontainers.image.version"}}')" = "1.0.0" ] && ii '{{index .Config.Labels "org.opencontainers.image.source"}}' | grep -q 'seller-payouts'; }
c_health()  { [ -n "$(ii '{{if .Config.Healthcheck}}{{.Config.Healthcheck.Test}}{{end}}')" ]; }
c_size()    { [ "$(ii '{{.Size}}')" -lt 262144000 ]; }
c_running() { [ "$(ci '{{.State.Health.Status}}')" = "healthy" ]; }
c_api()     { curl -fs --max-time 5 'http://localhost:8090/payouts?seller=namma-millets' | grep -q '"payout"' && curl -fs http://localhost:8090/version | grep -q '"1.0.0"'; }
c_runflags(){ [ "$(ci '{{.HostConfig.ReadonlyRootfs}}')" = "true" ] && [ "$(ci '{{.HostConfig.Memory}}')" = "201326592" ] && [ "$(ci '{{index .Config.Labels "owner"}}')" = "finance" ]; }
c_pushed()  { curl -s "http://$REG/v2/ob/seller-payouts/tags/list" | grep -q '"1.0.0"'; }

line "Assignment Level 1 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
check 2 "Image orbitbazaar/seller-payouts:1.0.0 exists"       "A7" c_image
check 8 "Base image pinned by digest"                          "A1: FROM python:3.13-slim@sha256:…" c_pinned
check 8 "local.env is NOT in the image"                        "A2: .dockerignore" c_noenv
check 2 "tests/, docs/ and data/ are NOT in the image"         "A2: .dockerignore" c_notests
check 6 "Dependencies before code"                             "A3" c_order
check 6 "Exec-form gunicorn CMD on 0.0.0.0:8090"               "A5" c_cmd
check 6 "OCI labels version=1.0.0 and source"                  "A4" c_labels
check 4 "HEALTHCHECK in the image"                             "A6" c_health
check 4 "Image under 250 MB"                                   "A7" c_size
check 6 "ob-seller-payouts is healthy"                         "A8" c_running
check 4 "/payouts and /version answer on :8090"               "A8; --build-arg APP_VERSION=1.0.0" c_api
check 2 "Read-only, 192 MiB, owner=finance"                    "A8" c_runflags
check 2 "Pushed to localhost:5000/ob/seller-payouts:1.0.0"     "A7" c_pushed
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40)"
for f in build-report.md image-bom.md; do [ -s "$WORK/$f" ] && line "📄 $f found" || line "📄 $f MISSING"; done
[ -s "$WORK/image-bom.md" ] && line "📄 image-bom.md digests found: $(grep -Eo 'sha256:[0-9a-f]{64}' "$WORK/image-bom.md" | sort -u | wc -l) of 5"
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
| **Part A — automatic checks** | 60 | Every line of `verify.sh` is ✅ |
| **Build report** | 15 | Real timings; correct explanation of which steps re-ran and why; a sensible digest-update process |
| **Image BOM** | 25 | Five rows with real index digests (check with `imagetools inspect`), correct OS, layers, size, user and command; observations that show understanding |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt`, `seller-payouts/Dockerfile`, `seller-payouts/.dockerignore`, `build-report.md`, `image-bom.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Container exits: `Read-only file system` from gunicorn | No writable temp folder | `--tmpfs /tmp` and `--worker-tmp-dir /tmp` |
| `(unhealthy)` but `curl localhost:8090/health` works | The health check calls the wrong port | The health check runs **inside** the container — use `127.0.0.1:8090` |
| `failed to resolve source metadata for python:3.13-slim@sha256:…` | Digest mistyped or copied from a different image | Copy it again from `imagetools inspect` |
| `verify.sh` says `local.env` is in the image | `.dockerignore` is in the wrong folder or has a typo | `.dockerignore` must be in the **context root** (`seller-payouts/`) |
| Size over 250 MB | `data/` reached the image, or a non-slim base | Check `.dockerignore`; check `FROM` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

```bash
docker rm -f ob-seller-payouts
rm -f ~/codekerdos/labs/assignment-l1/seller-payouts/data/payouts-2026.csv
```

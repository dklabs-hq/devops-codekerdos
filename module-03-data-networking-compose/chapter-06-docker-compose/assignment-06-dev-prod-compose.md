# Assignment 06 — Dev and Prod Compose for the Seller Portal

| Module | Chapter | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | 6 · Docker Compose | Lab 06-01 (L11) · Lab 06-02 (L12) | 3 hours, take-home | 🟢 Free · runs on your laptop | WSL2, Docker Compose, `ob-registry`, your Assignment 02 and 03 apps |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In the labs you were given the Compose files. Here you write them from a written brief: a new
four-service application, with a development setup, a production setup, and a README a new team member
can follow.

| Part | What you prove | Points |
|---|---|---|
| **A** — Development stack | You can turn a brief into `compose.yaml` + `compose.override.yaml`: builds, health-based start order, a one-off job, networks | 30 auto |
| **B** — Production stack | You can write `compose.prod.yaml` + `prod.env` that run the same app from the registry with limits, logging and no dev features | 30 auto |
| **C** — README | You can explain your design so someone else can run, release and roll back without you | 40 manual |

### Your Scenario

***Orbit Bazaar*** (a fictional company) is launching a **Seller Portal**: sellers see their payouts and
their dashboard behind one address. You own its Compose setup.

### The Brief

| Service | Built from / image | Port inside | Notes |
|---|---|---|---|
| `gateway` | `nginx:1.28-alpine` + your `gateway/nginx.conf` (read-only mount) | 80 | `/payouts/…` → `payouts:8090/…`, `/dashboard/…` → `dashboard:3000/…`, `/healthz` → `ok`. The **only** published service: dev `127.0.0.1:8097`, prod `127.0.0.1:9097` |
| `payouts` | `~/labs/assignment-02/seller-payouts` (your Dockerfile) | 8090 | Image `${REGISTRY}/seller-payouts:${TAG}` |
| `dashboard` | `~/labs/assignment-03/seller-dashboard` (your Dockerfile) | 3000 | Image `${REGISTRY}/seller-dashboard:${TAG}` |
| `config-check` | `nginx:1.28-alpine` running `sh -c 'test -s /config/portal.json && grep -q payouts /config/portal.json && echo "portal config OK"'` | — | One-off job, `./config/portal.json` mounted read-only; `gateway` must wait for it to **complete successfully** |

Networks: `front` (gateway ↔ payouts and dashboard). `config-check` needs no network access
(`network_mode: none`). `gateway` must also wait for `payouts` and `dashboard` to be **healthy**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

```bash
export WORK=~/labs/assignment-06
export P="$WORK/seller-portal"
mkdir -p "$P"/{gateway,config} && cd "$P"
ls ~/labs/assignment-02/seller-payouts/Dockerfile ~/labs/assignment-03/seller-dashboard/Dockerfile
curl -s http://localhost:5000/v2/ && echo "registry OK"
printf '{"portal": "seller", "routes": ["payouts", "dashboard"]}\n' > "$P/config/portal.json"
```

✅ **Checkpoint:** both Dockerfiles exist (from Assignments 02 and 03), `registry OK`, and
`config/portal.json` is created.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — The Development Stack

> 🎫 **Ticket DKR-612 · from the seller success team:** "Developers should run the whole portal with
> `docker compose up -d --build` and open one URL."

| # | Requirement |
|---|---|
| A1 | `compose.yaml` (base) with `name: seller-portal`, the four services, the `front` network, images using `${REGISTRY:?…}` and `${TAG:?…}` |
| A2 | `compose.override.yaml` (dev): `build:` for `payouts` and `dashboard` (relative paths to the Assignment 02/03 folders, passing the version build arg each Dockerfile expects), and the gateway port `127.0.0.1:8097:80` |
| A3 | `gateway/nginx.conf` with the three routes, using Docker's DNS resolver (Lab 05-02 pattern) |
| A4 | Start order: `gateway` waits for `config-check` (`service_completed_successfully`) and for `payouts` and `dashboard` (`service_healthy`) |
| A5 | `.env` with `TAG=dev` and `REGISTRY=localhost:5000/ob` |

---

## Part B — The Production Stack

> 🎫 **Ticket DKR-613 · from the SRE lead:** "Release 1.0.0 to the registry and run it as a separate
> production project. No builds, no dev ports, limits and log rotation on everything."

| # | Requirement |
|---|---|
| B1 | `compose.prod.yaml`: gateway port replaced (not added) with `127.0.0.1:9097:80`; `deploy.resources.limits` (cpus and memory) on all four services; json-file logging `10m × 3` via one extension field and anchor; `read_only: true` with a `/tmp` tmpfs for `payouts` and `dashboard`; `restart: unless-stopped` |
| B2 | `prod.env` with `TAG=1.0.0` |
| B3 | Images `localhost:5000/ob/seller-payouts:1.0.0` and `localhost:5000/ob/seller-dashboard:1.0.0` built and pushed with Compose |
| B4 | Project `seller-portal-prod` running from the base + prod files and `prod.env`, serving on port 9097 |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Copy the structure of Lab 06-02's three files; you need far fewer services.
- `docker compose config` and `docker compose -p seller-portal-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml config`
  are your best friends — read the output before every `up`.
- The images' own `HEALTHCHECK`s (Assignments 02 and 03) make `service_healthy` work without a
  `healthcheck:` in Compose.

</details>

---

## Part C — `README-compose.md`

Write it for a developer joining next month. Required sections:

1. **Run it locally** (commands, URLs, how to see logs)
2. **What differs between dev and prod** — a table: setting · dev · prod · why
3. **Release a new version** (build, push, deploy)
4. **Roll back** (exact commands)
5. **Design decisions** — at least three, each with the alternative you rejected and why

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

Start both stacks first:

```bash
cd "$P"
docker compose up -d --build && sleep 30
TAG=1.0.0 docker compose build && TAG=1.0.0 docker compose push payouts dashboard
docker compose -p seller-portal-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d && sleep 30
```

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment 06 — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/labs/assignment-06}"; P="$WORK/seller-portal"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
cd "$P" || exit 1
PR() { docker compose -p seller-portal-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml "$@"; }
c_dev()    { docker compose config --format json | python3 -c 'import sys,json; d=json.load(sys.stdin); s=d["services"]
g=s["gateway"]["depends_on"]
ok = d["name"]=="seller-portal" and "build" in s["payouts"] and "build" in s["dashboard"] and g["config-check"]["condition"]=="service_completed_successfully" and g["payouts"]["condition"]=="service_healthy" and g["dashboard"]["condition"]=="service_healthy"
sys.exit(0 if ok else 1)'; }
c_prodcfg(){ PR config --format json | python3 -c 'import sys,json; s=json.load(sys.stdin)["services"]
ok = all(s[x].get("deploy",{}).get("resources",{}).get("limits",{}).get("memory") and s[x].get("logging",{}).get("options",{}).get("max-size")=="10m" for x in s)
ok = ok and not any("build" in s[x] for x in s) and [p["published"] for p in s["gateway"]["ports"]]==["9097"]
ok = ok and s["payouts"].get("read_only") and s["dashboard"].get("read_only")
ok = ok and s["payouts"]["image"]=="localhost:5000/ob/seller-payouts:1.0.0"
sys.exit(0 if ok else 1)'; }
c_req()    { ! env -u TAG -u REGISTRY docker compose --env-file /dev/null -f compose.yaml config --quiet 2>/dev/null; }
c_routes() { curl -fs http://localhost:8097/healthz | grep -q ok && curl -fs http://localhost:8097/payouts/payouts | grep -q payout && curl -fs http://localhost:8097/dashboard/sellers/namma-millets/stats | grep -q orders; }
c_job()    { docker compose ps --all --format '{{.Service}} {{.State}} {{.ExitCode}}' | grep -q '^config-check exited 0$'; }
c_healthy(){ docker compose ps --format '{{.Service}} {{.Status}}' | grep -E '^(payouts|dashboard) ' | grep -c healthy | grep -q 2; }
c_ports()  { [ "$(docker compose ps --format '{{.Ports}}' | grep -c -- '->')" = "1" ]; }
c_prodrun(){ curl -fs http://localhost:9097/payouts/payouts | grep -q payout && curl -fs http://localhost:9097/dashboard/version | grep -q '"1.0.0"'; }
c_prodlive(){ c=$(PR ps -q payouts | head -1); [ "$(docker inspect "$c" --format '{{.HostConfig.ReadonlyRootfs}}')" = "true" ] && [ "$(docker inspect "$c" --format '{{.HostConfig.Memory}}')" != "0" ]; }

line "Assignment 06 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — development"
check 8 "Dev config: builds + health/completion-based start order" "A1, A2, A4" c_dev
check 10 "Gateway routes /healthz, /payouts/, /dashboard/ on :8097" "A3" c_routes
check 5 "config-check finished with exit code 0"                 "A4" c_job
check 4 "payouts and dashboard are healthy"                      "Image HEALTHCHECKs" c_healthy
check 3 "Only the gateway publishes a port"                      "Brief" c_ports
line "Part B — production"
check 12 "Prod config: no build, limits + logging everywhere, 9097 only, read-only, 1.0.0 images" "B1–B3" c_prodcfg
check 5 "Missing TAG/REGISTRY stops Compose"                     "A1" c_req
check 8 "Prod serves version 1.0.0 on :9097"                     "B4" c_prodrun
check 5 "Prod containers really read-only and limited"           "B1" c_prodlive
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40 from README-compose.md)"
[ -s "$P/README-compose.md" ] && line "📄 README-compose.md found" || line "📄 README-compose.md MISSING"
printf '%s' "$OUT" > "$WORK/assignment-result.txt"; echo "Saved to $WORK/assignment-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks when |
|---|---|---|
| **Part A — automatic checks** | 30 | All Part A lines ✅ |
| **Part B — automatic checks** | 30 | All Part B lines ✅ |
| **README-compose.md** | 40 | A newcomer can run, release and roll back from it alone (15); the dev/prod table is complete and every difference has a reason (15); three real design decisions with rejected alternatives (10) |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt` and the whole `seller-portal/` folder **except** anything secret (there should
be none in this app).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `dependency failed to start: container … has no healthcheck configured` | An image without `HEALTHCHECK` | Use your Assignment 02/03 Dockerfiles (they have one), or add `healthcheck:` in Compose |
| `config-check` exits 1 | Wrong mount path, or `portal.json` missing | `volumes: ["./config:/config:ro"]` and the file from Before You Start |
| `/dashboard/…` returns 404 | The prefix is not stripped | `rewrite ^/dashboard/(.*)$ /$1 break;` |
| `dashboard` fails read-only in prod | Something writes outside `/tmp` | Check `docker compose logs dashboard`; the app itself writes nothing |
| `/dashboard/version` shows `dev` in prod | `APP_VERSION` not set from the build arg | Your Assignment 03 Dockerfile must turn the version `ARG` into `ENV APP_VERSION` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

```bash
cd ~/labs/assignment-06/seller-portal
docker compose -p seller-portal-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml down
docker compose down
```

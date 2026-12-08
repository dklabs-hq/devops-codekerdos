# Assignment 01 — Production Container Runbook & On-Call Drill

| Module | Chapter | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 1 · Docker Foundations | 1 · Docker Engine & Containers | Lab 01-01 (L01) · Lab 01-02 (L02) | 2–3 hours, take-home | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `httpd:2.4-alpine`, `nginx:1.28-alpine` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In the labs you followed steps. In this assignment nobody tells you the commands: you get tickets, like
a real platform engineer, and you deliver **working containers** and **documents another engineer can
use at 2 AM**.

| Part | What you prove | Do it after |
|---|---|---|
| **A** — Seller onboarding page | You can run **any** official image to Orbit Bazaar's production standard, not just the one from the lab | Lab 01-01 |
| **B** — On-call drill | You can diagnose broken containers from evidence (state, exit code, logs, inspect), fix them, and stop them happening again | Lab 01-02 |
| **C** — Short answers | You understand *why*, not only *how* | Both labs |

> **🤔 Why a runbook?** A runbook is the recipe card taped inside the kitchen cupboard: the person on
> night shift was not there when the dish was invented, but can still cook it. If only you can operate
> your container, it is not production-ready.

### Your Scenario

You have been at ***Orbit Bazaar*** (a fictional company) for one week. The seller success team needs a
new page, and on Friday you join the on-call rotation — the SRE lead runs a drill first, breaking five
containers on purpose to see how you work.

### Naming

| Resource | Name |
|---|---|
| Working folder | `~/labs/assignment-01` |
| Part A container and page | `ob-seller-web`, `~/labs/assignment-01/site/index.html` |
| Part B containers | `ob-orders-sync`, `ob-invoice-web`, `ob-report-worker`, `ob-catalog-api`, `ob-audit-logger` |
| Documents | `RUNBOOK.md`, `incident-report.md`, `answers.md` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

```bash
export WORK=~/labs/assignment-01
mkdir -p "$WORK/site" && cd "$WORK"
docker version --format 'Server {{.Server.Version}}' && docker ps --format '{{.Names}}: {{.Ports}}'
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Docker works | First line | `Server 29.x` (or newer), no permission error |
| Ports free | `docker ps` list | Nothing is using host ports **8081** or **8082** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — The Seller Onboarding Page

> 🎫 **Ticket DKR-110 · from the seller success team:** "We need a 'Become an Orbit Bazaar seller'
> page for a campaign next week. The web team insists on **Apache**, not Nginx. Run it to the same
> production standard as the Flash Sale page, and leave a runbook so the on-call engineer can manage
> it without calling you."

### Requirements

| # | Requirement |
|---|---|
| A1 | Container `ob-seller-web` from the official **`httpd:2.4-alpine`** image, published on host port **8081** |
| A2 | Your own `index.html` that mentions **Seller** (for example "Become an Orbit Bazaar seller"), in `~/labs/assignment-01/site/`, **bind-mounted read-only** |
| A3 | Restart policy `unless-stopped`; memory **96 MiB** with no swap; **0.25** CPU; **100** PIDs |
| A4 | **Read-only** root filesystem — find out which folder Apache must write to, and give it a tmpfs |
| A5 | A health check that really tests the page; log rotation **10 MB × 3**; labels `app=orbit-bazaar`, `env=dev`, `owner=seller-success` |
| A6 | `RUNBOOK.md` — see the template below |

<details>
<summary>💡 <b>Click to view</b> — hints for Part A (try without them first)</summary>

- Apache's document root in this image is `/usr/local/apache2/htdocs/`.
- Start with `--read-only` and **no** tmpfs. When the container fails, `docker logs ob-seller-web`
  names the path Apache could not write to. That is your tmpfs.
- Alpine images have `wget`, not `curl`. Use `127.0.0.1`, not `localhost`, in the health check.
- 96 MiB in bytes is `100663296`; 0.25 CPU is `250000000` nano-CPUs — use these to check your work with
  `docker inspect`.

</details>

### `RUNBOOK.md` template

Copy this structure; every command in it must work **exactly as written**.

<details>
<summary>👉 <b>Click to view</b> — <code>RUNBOOK.md</code> template</summary>

```markdown
# Runbook — ob-seller-web (Orbit Bazaar seller onboarding page)

| Owner | Image | Port | Page files |
|---|---|---|---|
| seller-success | httpd:2.4-alpine | 8081 | ~/labs/assignment-01/site |

## Deploy (first time, or recreate)
<the full docker run command>

## Is it healthy?
<commands + what "good" looks like>

## Read the logs
<commands; where the log file is on the host>

## Update the page
<steps — no container rebuild or restart should be needed; explain why>

## Restart / stop / start
<commands; what unless-stopped does after a reboot>

## It is unhealthy — what now?
<a short decision list: what to check first, second, third>

## Remove it
<commands>
```

</details>

---

## Part B — The On-Call Drill

> 🎫 **Ticket DKR-111 · from the SRE lead:** "Before you join the on-call rotation, here is a drill.
> I have broken five of our containers on your machine. For each one: find out what is wrong **from
> evidence**, fix it, and write it up so the team learns from it. Three of them must be running again
> when you are done; the other two need a decision from you."

### Step B1 — Start the drill

Create the drill script and run it — **don't read it first**, it contains the answers:

<details>
<summary>👉 <b>Click to view</b> — create <code>incidents.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/incidents.sh" <<'INCIDENTS_SH'
#!/usr/bin/env bash
# Assignment 01 — on-call drill.   ./incidents.sh        → break five containers
#                                  ./incidents.sh reset  → remove them
set -u
IMG="${NGINX_IMAGE:-nginx:1.28-alpine}"
NAMES="ob-orders-sync ob-invoice-web ob-report-worker ob-catalog-api ob-audit-logger"
L="--label app=orbit-bazaar --label env=dev"

if [ "${1:-}" = "reset" ]; then
  docker rm -f $NAMES >/dev/null 2>&1
  echo "Drill containers removed."
  exit 0
fi
docker rm -f $NAMES >/dev/null 2>&1
echo "Preparing the drill (about 30 seconds)..."

docker run -d --name ob-orders-sync $L --label owner=orders \
  --memory 32m --memory-swap 32m --restart on-failure:2 "$IMG" \
  sh -c 'echo "orders-sync: loading all open orders into memory"; sleep 3; exec dd if=/dev/zero of=/dev/null bs=100M count=1' >/dev/null 2>&1

docker run -d --name ob-invoice-web $L --label owner=finance -p 8082:80 "$IMG" ngnix -g 'daemon off;' >/dev/null 2>&1

docker run -d --name ob-report-worker $L --label owner=analytics "$IMG" \
  sh -c 'echo "report-worker: waiting for report jobs"; while :; do sleep 1; done' >/dev/null 2>&1
sleep 2
docker stop ob-report-worker >/dev/null 2>&1   # "last night's deploy"

docker run -d --name ob-catalog-api $L --label owner=catalog --restart on-failure:3 "$IMG" \
  sh -c '[ -n "${DATABASE_URL:-}" ] || { echo "FATAL: DATABASE_URL is not set" >&2; exit 1; }; echo "catalog-api: connected to $DATABASE_URL"; while :; do sleep 3600; done' >/dev/null 2>&1

docker run -d --name ob-audit-logger $L --label owner=security --log-driver json-file "$IMG" \
  sh -c 'yes "audit DEBUG cart=4711 sku=OB-FILTER-COFFEE qty=1 price=449 status=retrying upstream=payments" | head -n 400000; while :; do sleep 3600; done' >/dev/null 2>&1

sleep 15
cat <<'EOF'

ON-CALL DRILL — five incidents
─────────────────────────────────────────────────────────────────────────────
INC-1  ob-orders-sync    owner: orders     "The nightly sync job keeps dying."
INC-2  ob-invoice-web    owner: finance    "Invoices page on :8082 never came up."
INC-3  ob-report-worker  owner: analytics  "Every deploy waits 10 s on this worker,
                                            and it shows exit code 137. Out of memory?"
INC-4  ob-catalog-api    owner: catalog    "It restarted three times and gave up.
                                            The database is
                                            postgres://catalog@ob-postgres:5432/catalog"
INC-5  ob-audit-logger   owner: security   "Disk alert: /var/lib/docker grew by more
                                            than 60 MB in a minute. Which container?"
─────────────────────────────────────────────────────────────────────────────
Write up each one in incident-report.md. Reset the drill any time: ./incidents.sh reset
EOF
INCIDENTS_SH
chmod +x "$WORK/incidents.sh"
```

</details>

```bash
cd "$WORK" && ./incidents.sh
```

### Step B2 — Investigate, fix, write up

| Incident | What "done" means |
|---|---|
| INC-1 `ob-orders-sync` | Root cause proven with evidence. **Decide** the fix and justify it in the report (you do not have to leave it running) |
| INC-2 `ob-invoice-web` | **Running**, serving the default Nginx page on `http://localhost:8082` |
| INC-3 `ob-report-worker` | **Running** again, and `docker stop` on it now takes **under 2 seconds** — with the same command it runs today |
| INC-4 `ob-catalog-api` | **Running**, connected to the database URL from the ticket |
| INC-5 `ob-audit-logger` | Culprit found and its log file size shown; **running** again in a way that can never fill the disk |

When you recreate a container, keep its **name**, **image**, **command** and **labels** — the owning
team expects the same service back, only fixed.

<details>
<summary>💡 <b>Click to view</b> — hints for Part B (each costs you nothing, but try first)</summary>

- Start every incident with `docker ps -a --filter name=<container>` — the **state** and **exit code**
  narrow it down before you read a single log line.
- `docker inspect <name> --format '{{.State.OOMKilled}} {{.State.ExitCode}} {{.State.Error}}'`
- `docker inspect <name> --format '{{json .Config.Cmd}}'` shows exactly what command a container runs.
- Exit code **137** means the process got `SIGKILL`. The OOM killer is one sender. `docker stop`,
  after its 10-second wait, is another.
- A shell running as **PID 1** ignores `SIGTERM` unless it sets a handler. Lab 01-02 shows one flag
  that fixes this without changing the command.
- `docker inspect <name> --format '{{.LogPath}}'` and `sudo du -h <path>` find a big log file.

</details>

### `incident-report.md` template

<details>
<summary>👉 <b>Click to view</b> — <code>incident-report.md</code> template (one section per incident)</summary>

```markdown
# On-call drill — incident report

## INC-1 ob-orders-sync

| | |
|---|---|
| **Symptom** | what the owning team saw |
| **Evidence** | the commands you ran and the key lines of output (paste them) |
| **Root cause** | one or two sentences |
| **Fix** | the exact command(s) you ran, or the decision you made and why |
| **Prevention** | what stops this happening again (a flag, a default, a check, a runbook line) |

## INC-2 ob-invoice-web
...
```

</details>

---

## Part C — Short Answers

Write `answers.md` with 3–5 sentences per question, each using something you **observed** in the labs or
this assignment:

1. Why did the promo page disappear in Lab 01-01 Step 7? Name two better places for website files, and
   when you would use each.
2. `docker ps` shows `(unhealthy)`, but the container keeps running. Why, and what would you set up in
   production so that somebody — or something — acts on it?
3. A colleague says: "We don't need `--memory`, the server has 16 GB." Reply to them.
4. INC-1 and INC-3 both ended with exit code **137**. How do you tell the two causes apart in under a
   minute?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

Create the checker and run it as often as you like. It scores the **automatic** 60 points; the trainer
marks the other 40 from your documents.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment 01 — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/labs/assignment-01}"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4
  MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then
    SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
running() { [ "$(ci "$1" '{{.State.Status}}')" = "running" ]; }
rotated() { [ "$(ci "$1" '{{.HostConfig.LogConfig.Type}}')" = "local" ] || ci "$1" '{{index .HostConfig.LogConfig.Config "max-size"}}' | grep -q '[0-9]'; }
A=ob-seller-web

a_healthy()  { running $A && [ "$(ci $A '{{if .State.Health}}{{.State.Health.Status}}{{end}}')" = "healthy" ]; }
a_image()    { ci $A '{{.Config.Image}}' | grep -q '^httpd:2\.4-alpine'; }
a_page()     { curl -fsS --max-time 5 http://localhost:8081 | grep -qi 'seller'; }
a_mount()    { ci $A '{{range .Mounts}}{{.Destination}} {{.RW}};{{end}}' | grep -q '/usr/local/apache2/htdocs false'; }
a_restart()  { [ "$(ci $A '{{.HostConfig.RestartPolicy.Name}}')" = "unless-stopped" ]; }
a_limits()   { [ "$(ci $A '{{.HostConfig.Memory}}')" = "100663296" ] && [ "$(ci $A '{{.HostConfig.MemorySwap}}')" = "100663296" ] \
               && [ "$(ci $A '{{.HostConfig.NanoCpus}}')" = "250000000" ] && [ "$(ci $A '{{.HostConfig.PidsLimit}}')" = "100" ]; }
a_readonly() { [ "$(ci $A '{{.HostConfig.ReadonlyRootfs}}')" = "true" ]; }
a_logs()     { rotated $A; }
a_labels()   { [ "$(ci $A '{{index .Config.Labels "app"}}')" = "orbit-bazaar" ] && [ "$(ci $A '{{index .Config.Labels "owner"}}')" = "seller-success" ]; }

b_invoice()  { running ob-invoice-web && curl -fsS --max-time 5 http://localhost:8082 >/dev/null; }
b_worker()   { running ob-report-worker && [ "$(ci ob-report-worker '{{.HostConfig.Init}}')" = "true" ] \
               && ci ob-report-worker '{{json .Config.Cmd}}' | grep -q 'report-worker'; }
b_catalog()  { running ob-catalog-api && ci ob-catalog-api '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^DATABASE_URL=postgres://'; }
b_logger()   { running ob-audit-logger && rotated ob-audit-logger; }

line "Assignment 01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — ob-seller-web"
check 8 "Running and healthy"                              "docker ps; docker inspect $A --format '{{json .State.Health}}'" a_healthy
check 4 "Official httpd:2.4-alpine image"                  "A1" a_image
check 6 "Seller page served on http://localhost:8081"      "A1, A2: -p 8081:80, page mentions Seller" a_page
check 4 "Page folder bind-mounted read-only on htdocs"     "A2: -v <site folder>:/usr/local/apache2/htdocs:ro" a_mount
check 4 "Restart policy unless-stopped"                    "A3" a_restart
check 6 "96 MiB (no swap), 0.25 CPU, 100 PIDs"             "A3: --memory 96m --memory-swap 96m --cpus 0.25 --pids-limit 100" a_limits
check 4 "Read-only root filesystem"                        "A4: --read-only plus a tmpfs where Apache writes" a_readonly
check 2 "Log rotation configured"                          "A5: --log-opt max-size=10m --log-opt max-file=3" a_logs
check 2 "Labels app=orbit-bazaar, owner=seller-success"    "A5" a_labels
line "Part B — on-call drill"
check 5 "INC-2 ob-invoice-web serving on :8082"            "Compare its command with the image's normal one" b_invoice
check 5 "INC-3 ob-report-worker running, stops fast"       "Same command, plus the flag from Lab 01-02" b_worker
check 5 "INC-4 ob-catalog-api running with DATABASE_URL"   "The URL is in the incident card" b_catalog
check 5 "INC-5 ob-audit-logger running with log rotation"  "It must never be able to fill the disk again" b_logger
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40 from your documents)"
for f in RUNBOOK.md incident-report.md answers.md; do
  if [ -s "$WORK/$f" ]; then line "📄 $f found"; else line "📄 $f MISSING — needed for the manual 40 points"; fi
done
printf '%s' "$OUT" > "$WORK/assignment-result.txt"
echo "Saved to $WORK/assignment-result.txt"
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
| **Part A — automatic checks** | 40 | All Part A lines in `verify.sh` are ✅ |
| **Part B — automatic checks** | 20 | INC-2, INC-3, INC-4 and INC-5 are fixed and running as required |
| **Incident report** | 20 | 4 per incident: real evidence (pasted output), correct root cause, exact fix, a prevention that would actually work |
| **Runbook** | 10 | Another learner can operate `ob-seller-web` from it alone; every command works as written |
| **Short answers** | 10 | Correct, in your own words, each tied to something you observed |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

Submit these files from `~/labs/assignment-01/`:

1. `assignment-result.txt` — from the last run of `verify.sh`, with all containers still running
2. `RUNBOOK.md`
3. `incident-report.md`
4. `answers.md`
5. `site/index.html`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ob-seller-web` exits straight away | Read-only filesystem and no tmpfs where Apache writes | `docker logs ob-seller-web` names the path; add a `--tmpfs` for its folder |
| Health check never becomes `healthy` | `curl` is not in the image, or `localhost` resolves to IPv6 | Use `wget -q --spider http://127.0.0.1/` |
| `verify.sh` says the page is not served, but the browser shows it | The page does not contain the word **Seller** | Add it to your `index.html` — no restart needed with a bind mount |
| `port is already allocated` on 8081 or 8082 | An old container still uses it | `docker ps -a --filter publish=8081` and remove it |
| You fixed a drill container but `verify.sh` still fails | It was recreated with a different command or without the required flag | `docker inspect <name> --format '{{json .Config.Cmd}}'`; compare with the drill card |
| You want to start the drill again | — | `./incidents.sh reset && ./incidents.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after the trainer has marked your work)

```bash
cd ~/labs/assignment-01 && ./incidents.sh reset
docker rm -f ob-seller-web
docker ps -a --filter label=app=orbit-bazaar --format '{{.Names}}'
```

✅ **Expected:** the last command prints nothing.

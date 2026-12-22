# 0006 — The Production `docker run`

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 2 · Lifecycle & Production Run | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, `ubuntu:24.04`, curl |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In Session 1 you ran Nginx with one short command. That's fine on a laptop. On a server, the same
container must also survive crashes and reboots, stay inside its limits, resist tampering, report its
health and never fill the disk with logs. This lab puts **everything from today** into one command:
the **production `docker run`** you'll reuse (in Compose form) for the rest of the course.

![Anatomy of the production container ob-promo-web: restart policy, resource limits, read-only root filesystem with small tmpfs folders, the page mounted read-only from the host, a health check, log rotation, a published port and labels](images/0006-production-container.svg)

### Configuration from outside: environment variables

Images are built **once** and run in many places (laptop, test, production). What changes between
places (a database address, a feature switch, the environment name) is passed in at run time as
**environment variables**:

| Flag | Example | Use |
|---|---|---|
| `-e NAME=value` | `-e APP_ENV=production` | One variable |
| `--env-file file` | `--env-file prod.env` | Many variables from a file (one `NAME=value` per line) |

> ⚠️ Environment variables are **visible** to anyone who can run `docker inspect`. They're fine for
> settings, **not for passwords**. Session 7 and Session 12 show safer ways for secrets.

### Your scenario

> 🎫 **Ticket OB-206 · from the SRE lead:** "Marketing approved the Flash Sale page. Run it the way we
> run **every** container from now on: it restarts itself after a crash and after a reboot, it can't
> eat the server, nobody can change its files, it tells us when it's unhealthy, its logs can't fill
> the disk, and we can see who owns it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Pass settings into a container with `-e` and `--env-file`
- Write a production `docker run` with restart policy, limits, read-only root, tmpfs, health check,
  log rotation and labels
- Read back every setting with `docker inspect`
- Prove the container heals itself after a crash and an engine restart
- Explain why "unhealthy" doesn't mean "restarted"

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0005](0005-restart-policies-limits.md) done | You know restart policies and limits |
| Port 8080 free | `docker ps --filter publish=8080` lists nothing (remove `ob-shop` from 0005 if it's still there) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0006/promo && cd ~/codekerdos/labs/0006
export IMG=nginx:1.30-alpine
docker rm -f ob-promo-web ob-promo-canary ob-shop 2>/dev/null; true
docker pull -q "$IMG"; docker pull -q ubuntu:24.04

cat > ~/codekerdos/labs/0006/promo/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Orbit Bazaar — Flash Sale</title></head>
<body style="font-family: sans-serif; text-align: center; margin-top: 15%;">
  <h1>⚡ Flash Sale — 40% off everything</h1>
  <p>Today only, while stocks last.</p>
</body>
</html>
EOF
ls -l ~/codekerdos/labs/0006/promo
```

**🔍 What it does:** the page now lives in a folder on **your** machine. In Step 2 you'll **mount**
that folder into the container (`-v`), so the page survives any container being replaced. You'll study
mounts properly in Session 5; today you only need to know that `-v host-folder:container-folder:ro`
shows a host folder inside the container, read-only.

---

### ⭐ Step 1 — Settings From Outside: Environment Variables

```bash
docker run --rm -e APP_ENV=production -e SALE_PERCENT=40 ubuntu:24.04 \
  sh -c 'echo "env=$APP_ENV, sale=$SALE_PERCENT%"'

cat > ~/codekerdos/labs/0006/promo.env <<'EOF'
APP_ENV=staging
SALE_PERCENT=25
OWNER=marketing
EOF
docker run --rm --env-file ~/codekerdos/labs/0006/promo.env ubuntu:24.04 env | grep -E 'APP_ENV|SALE|OWNER'
```

**🔍 What happened:** the **same** image printed different values, because the values came from
outside. This is how one image runs on a laptop, in testing and in production.

✅ **Checkpoint:** `env=production, sale=40%`, then the three lines from `promo.env`.

---

### ⭐ Step 2 — The Production `docker run`

Copy the **whole** command (the `\` at the end of each line continues it):

```bash
docker run -d --name ob-promo-web \
  --restart unless-stopped \
  --memory 128m --memory-swap 128m --cpus 0.5 --pids-limit 100 \
  --read-only \
  --tmpfs /var/cache/nginx:rw,size=16m \
  --tmpfs /run:rw,size=1m \
  --tmpfs /tmp:rw,size=8m \
  -v ~/codekerdos/labs/0006/promo:/usr/share/nginx/html:ro \
  -p 8080:80 \
  -e APP_ENV=production \
  --health-cmd "wget -q --spider http://127.0.0.1/ || exit 1" \
  --health-interval 10s --health-timeout 3s --health-retries 3 --health-start-period 5s \
  --log-opt max-size=10m --log-opt max-file=3 \
  --label app=orbit-bazaar --label env=production --label owner=marketing \
  "$IMG"
```

**🔍 Each flag, and the ticket line it satisfies**

| Flag | What it does | Ticket line |
|---|---|---|
| `--restart unless-stopped` | Restarts after a crash and when the engine starts, unless **you** stopped it | Restarts after a crash and a reboot |
| `--memory 128m --memory-swap 128m --cpus 0.5` | 128 MiB, no extra swap, half a CPU | Can't eat the server |
| `--pids-limit 100` | At most 100 processes | Can't eat the server |
| `--read-only` | The container's own files can't be changed | Nobody can change its files |
| `--tmpfs <path>` | Small writable folders **in memory** where Nginx must write (cache, PID file, temp) | Lets a read-only container still work |
| `-v …/promo:/usr/share/nginx/html:ro` | The page folder from your machine, **read-only** inside | The content lives outside the container |
| `-p 8080:80` | Host port 8080 → container port 80 | People can reach it |
| `-e APP_ENV=production` | A setting from outside | Same image everywhere |
| `--health-cmd …` | Every 10 s Docker runs `wget` **inside** the container; 3 failures in a row = **unhealthy** | Tells us when it's unhealthy |
| `--log-opt max-size=10m --log-opt max-file=3` | At most 3 log files of 10 MB each; the oldest is deleted | Logs can't fill the disk |
| `--label …` | `key=value` tags for search, cost reports and ownership | We can see who owns it |

> 💡 **Why `127.0.0.1` and not `localhost` in the health check?** Inside the container, `localhost`
> can resolve to the IPv6 address `::1` first. Nginx's start-up script normally adds an IPv6 listener,
> but it **can't edit its config on a read-only filesystem**, so only IPv4 works. Using `127.0.0.1`
> avoids a container that is healthy on one laptop and unhealthy on another.
>
> The same reason explains a line in `docker logs ob-promo-web`: `10-listen-on-ipv6-by-default.sh: info: can not modify
> /etc/nginx/conf.d/default.conf (read-only file system?)`. It's **expected**, not an error: Nginx starts normally on IPv4.

---

### ⭐ Step 3 — Check Every Setting

Wait about 15 seconds for the first health checks, then:

```bash
docker ps --filter name=ob-promo-web --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker inspect ob-promo-web --format 'Restart={{.HostConfig.RestartPolicy.Name}} Memory={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}} Pids={{.HostConfig.PidsLimit}} ReadOnly={{.HostConfig.ReadonlyRootfs}}'
docker inspect ob-promo-web --format 'Log={{.HostConfig.LogConfig.Type}} max-size={{index .HostConfig.LogConfig.Config "max-size"}} max-file={{index .HostConfig.LogConfig.Config "max-file"}}'
docker inspect ob-promo-web --format 'Labels={{json .Config.Labels}}'
curl -s http://localhost:8080 | grep -o '<title>.*</title>'
```

Now play an attacker who got a shell inside the container and tries to deface the page:

```bash
docker exec ob-promo-web sh -c 'echo HACKED > /usr/share/nginx/html/index.html'
docker exec ob-promo-web touch /etc/nginx/conf.d/evil.conf
```

**🔍 What you see:** memory is shown in **bytes** (134217728 = 128 MiB) and CPUs in **nano-CPUs**
(500000000 = 0.5). Labels may include extra ones that the Nginx image sets itself. Both attack commands
fail: the page is mounted read-only, and the rest of the container is read-only too.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `docker ps` | `Up … (healthy)` and `0.0.0.0:8080->80/tcp` |
| First `inspect` | `Restart=unless-stopped Memory=134217728 NanoCpus=500000000 Pids=100 ReadOnly=true` |
| Second `inspect` | `Log=local max-size=10m max-file=3` if you did 0001's stretch step, otherwise `Log=json-file …` |
| Labels | `app`, `env` and `owner` |
| `curl` | `<title>Orbit Bazaar — Flash Sale</title>` |
| Attack | `Read-only file system` for **both** commands |

---

### ⭐ Step 4 — Prove It Heals Itself

**4a — A crash.** Kill the main process from the host, the way a real crash would end it:

```bash
docker inspect ob-promo-web --format 'Before: restarts={{.RestartCount}}'
sudo kill -9 "$(docker inspect --format '{{.State.Pid}}' ob-promo-web)"
sleep 3
docker inspect ob-promo-web --format 'After:  restarts={{.RestartCount}} status={{.State.Status}}'
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080
```

**4b — A reboot.** Restart Docker Engine, as a server reboot would:

```bash
sudo systemctl restart docker
sleep 5
docker ps --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080
```

**🔍 What happened:** `.State.Pid` is the container's main process as your Ubuntu sees it (a container
is a process, remember?). `kill -9` ends it with no chance to clean up. The restart policy brought it
back within seconds, and `RestartCount` went up. After the engine restart, `unless-stopped` started it
again.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| After the crash | `restarts=1 status=running` and `HTTP 200` |
| After the engine restart | `ob-promo-web: Up … seconds (health: starting)` or `(healthy)`, and `HTTP 200` |

Ticket OB-206 is done. Keep `ob-promo-web` running for `verify.sh`.

---

### 🚀 Step 5 — Unhealthy Is Not the Same as Restarted  ·  *stretch*

Break the page from the **host** side, then watch the health status:

```bash
mv ~/codekerdos/labs/0006/promo/index.html ~/codekerdos/labs/0006/promo/index.html.bak
sleep 40
docker ps --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
docker inspect ob-promo-web --format 'Health={{.State.Health.Status}} FailingStreak={{.State.Health.FailingStreak}} Status={{.State.Status}}'

mv ~/codekerdos/labs/0006/promo/index.html.bak ~/codekerdos/labs/0006/promo/index.html
sleep 15
docker ps --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
```

**🔍 What it means:** without `index.html` Nginx answers `403 Forbidden`, so `wget` fails, and after 3
failures the container is **unhealthy**. But `Status` stays `running`: **plain Docker doesn't restart
unhealthy containers.** The health status is a **signal** for something else to act on: Docker
Compose (Session 7), your monitoring (Session 16), a load balancer, or Kubernetes.

✅ **Checkpoint:** `(unhealthy)` with `Status=running`, then `(healthy)` again after the page is back.

---

## 🧪 Fix-it: The Canary Is Always Unhealthy  ·  ~7 min

> 🎫 **Incident OB-207:** "A colleague started a canary copy of the promo page on port 8081. The page
> loads fine in the browser, but Docker says it's **unhealthy**. Fix the canary."

Create the problem:

```bash
docker run -d --name ob-promo-canary \
  --restart unless-stopped --memory 128m --memory-swap 128m --cpus 0.5 \
  -v ~/codekerdos/labs/0006/promo:/usr/share/nginx/html:ro -p 8081:80 \
  --health-cmd "wget -q --spider http://127.0.0.1:8081/ || exit 1" \
  --health-interval 5s --health-retries 2 \
  --label app=orbit-bazaar --label env=canary --label owner=marketing \
  nginx:1.30-alpine
sleep 20
docker ps --filter name=ob-promo-canary
curl -s http://localhost:8081 | grep -o '<title>.*</title>'
```

1. Find the health check's own error message. Hint:
   `docker inspect ob-promo-canary --format '{{range .State.Health.Log}}{{.Output}}{{end}}'`
2. Why does the page work from your machine, but not from the health check?
3. A health check can't be changed with `docker update`. Recreate the canary with a working health
   check and prove it's `(healthy)`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. ```bash
   docker inspect ob-promo-canary --format '{{range .State.Health.Log}}{{.Output}}{{end}}'
   ```
   Every check prints `wget: can't connect to remote host (127.0.0.1): Connection refused`, and `docker ps`
   shows `(unhealthy)`.
2. The health check runs **inside** the container, where Nginx listens on port **80**. Port **8081** exists
   only on the **host** side of `-p 8081:80`, so inside the container nothing listens on 8081.
3. Recreate it with the check on port 80:
   ```bash
   docker rm -f ob-promo-canary
   docker run -d --name ob-promo-canary \
     --restart unless-stopped --memory 128m --memory-swap 128m --cpus 0.5 \
     -v ~/codekerdos/labs/0006/promo:/usr/share/nginx/html:ro -p 8081:80 \
     --health-cmd "wget -q --spider http://127.0.0.1/ || exit 1" \
     --health-interval 5s --health-retries 2 \
     --label app=orbit-bazaar --label env=canary --label owner=marketing \
     nginx:1.30-alpine
   sleep 15
   docker ps --filter name=ob-promo-canary
   ```
   `docker ps` shows `Up … (healthy)`.

</details>

```bash
cat > ~/codekerdos/labs/0006/incident.md <<'EOF'
Symptom: <the status and the health check's error message>
Cause:   <why the check fails although the page works>
Fix:     <what you changed, and how you proved it>
EOF
code ~/codekerdos/labs/0006/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0006/incident.md <<'EOF'
Symptom: ob-promo-canary was Up (unhealthy); the health log said "wget: can't connect to remote host (127.0.0.1): Connection refused", although the page loaded on localhost:8081
Cause:   the health check runs inside the container and asked for 127.0.0.1:8081, but inside the container Nginx listens on port 80; 8081 exists only on the host side of -p 8081:80
Fix:     removed the canary and ran the same command with --health-cmd "wget -q --spider http://127.0.0.1/ || exit 1" (port 80); docker ps shows ob-promo-canary Up (healthy)
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0006/incident.md
```

The last command must print `3`.

</details>

Leave the fixed `ob-promo-canary` running for `verify.sh`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The production `docker run` becomes a **Compose file** (Session 7) or a Kubernetes manifest, so the
  settings live in version control, not in someone's shell history.
- Engine-wide defaults (log rotation, `live-restore`) go into `/etc/docker/daemon.json` once (lab
  0001 stretch, Session 15), so no one has to remember `--log-opt`.
- Health checks test what **users** need (the page loads) and run **inside** the container, against the
  **container** port.
- Every container carries `app`, `env` and `owner` labels, which is how cost reports, alerts and
  clean-up scripts find it.
- Settings come from environment variables; **secrets don't** (Sessions 7 and 12).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Make sure `ob-promo-web` and `ob-promo-canary` are running and healthy, then create and run `verify.sh`:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0006
cat > ~/codekerdos/labs/0006/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0006 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0006/verify-result.txt for submission.
set -u
LAB=0006; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
W=ob-promo-web; C=ob-promo-canary
c_healthy()  { [ "$(ci $W '{{.State.Status}}')" = running ] && [ "$(ci $W '{{if .State.Health}}{{.State.Health.Status}}{{end}}')" = healthy ]; }
c_restart()  { [ "$(ci $W '{{.HostConfig.RestartPolicy.Name}}')" = unless-stopped ]; }
c_limits()   { [ "$(ci $W '{{.HostConfig.Memory}}')" = 134217728 ] && [ "$(ci $W '{{.HostConfig.MemorySwap}}')" = 134217728 ] \
               && [ "$(ci $W '{{.HostConfig.NanoCpus}}')" = 500000000 ] && [ "$(ci $W '{{.HostConfig.PidsLimit}}')" = 100 ]; }
c_readonly() { [ "$(ci $W '{{.HostConfig.ReadonlyRootfs}}')" = true ] && ci $W '{{range $k, $v := .HostConfig.Tmpfs}}{{$k}} {{end}}' | grep -q '/var/cache/nginx'; }
c_mount()    { ci $W '{{range .Mounts}}{{.Destination}}:{{.RW}} {{end}}' | grep -q '/usr/share/nginx/html:false'; }
c_logs()     { ci $W '{{index .HostConfig.LogConfig.Config "max-size"}}' | grep -q '10m' && ci $W '{{index .HostConfig.LogConfig.Config "max-file"}}' | grep -q '^3$'; }
c_labels()   { [ "$(ci $W '{{index .Config.Labels "app"}}')" = orbit-bazaar ] && [ "$(ci $W '{{index .Config.Labels "env"}}')" = production ] \
               && [ -n "$(ci $W '{{index .Config.Labels "owner"}}' | grep -v '^<no value>$')" ]; }
c_page()     { curl -fsS --max-time 5 http://localhost:8080 | grep -q '<title>Orbit Bazaar — Flash Sale'; }
c_healed()   { [ "$(ci $W '{{.RestartCount}}')" -ge 1 ] || { s=$(date -d "$(ci $W '{{.State.StartedAt}}')" +%s); c=$(date -d "$(ci $W '{{.Created}}')" +%s); [ $((s - c)) -gt 5 ]; }; }
c_canary()   { [ "$(ci $C '{{if .State.Health}}{{.State.Health.Status}}{{end}}')" = healthy ] && ! ci $C '{{json .Config.Healthcheck.Test}}' | grep -q ':8081'; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -eq 3 ]; }
c_envfile()  { grep -q '^APP_ENV=' "$DIR/promo.env"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "ob-promo-web running and healthy"                "Step 2; wait 15 s; docker logs ob-promo-web" c_healthy
check 10 core    "Restart policy unless-stopped"                   "--restart unless-stopped" c_restart
check 10 core    "Limits: 128 MiB (no swap), 0.5 CPU, 100 PIDs"    "--memory 128m --memory-swap 128m --cpus 0.5 --pids-limit 100" c_limits
check 10 core    "Read-only root with tmpfs folders"               "--read-only and the three --tmpfs flags" c_readonly
check 5  core    "Page folder mounted read-only"                   "-v ~/codekerdos/labs/0006/promo:/usr/share/nginx/html:ro" c_mount
check 10 core    "Log rotation: max-size 10m, max-file 3"          "--log-opt max-size=10m --log-opt max-file=3" c_logs
check 5  core    "Labels app, env=production, owner"               "--label app=orbit-bazaar --label env=production --label owner=…" c_labels
check 10 core    "Flash Sale page on http://localhost:8080"        "Step 0 page; -p 8080:80" c_page
check 10 core    "Healed: restarted after a crash or engine restart" "Step 4: kill -9 the PID, then systemctl restart docker" c_healed
check 10 core    "ob-promo-canary healthy (check uses port 80)"    "Fix-it: recreate with http://127.0.0.1/ in --health-cmd" c_canary
check 10 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 5  stretch "promo.env created (env-file practice)"           "Step 1" c_envfile
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0006/verify.sh.tmp ~/codekerdos/labs/0006/verify.sh && chmod +x ~/codekerdos/labs/0006/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0006/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0006/verify.sh
```

| Check | Points |
|---|---|
| Running and healthy · restart policy · limits · read-only · mount · log rotation · labels | 60 |
| Page served · healed after a crash or restart | 20 |
| Canary fixed · `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0006/verify-result.txt`
2. `~/codekerdos/labs/0006/incident.md`
3. A browser screenshot of the Flash Sale page at `localhost:8080`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Container exits at once; logs say `Read-only file system` for `/var/cache/nginx/…` or `/run/nginx.pid` | A `--tmpfs` line is missing | Recreate with all three `--tmpfs` flags |
| `docker: invalid reference format` | A line of the long command was missed, or a space after a `\` | Copy the whole block again; a `\` must be the **last** character on its line |
| `(health: starting)` for a long time | Normal for the first `start-period` + interval | Wait 15–20 seconds |
| `(unhealthy)` and the health log says `Connection refused` | Health check uses the wrong **port** or `localhost` | Use `http://127.0.0.1/` (container port 80) |
| `403 Forbidden` from curl | `index.html` missing from `~/codekerdos/labs/0006/promo` | Re-run the `cat >` block in Step 0 |
| `Bind for 0.0.0.0:8080 failed` | `ob-shop` (0005) or `ob-welcome` (0003) still runs | `docker rm -f ob-shop ob-welcome` |
| `kill: (…) - No such process` | The container restarted between commands | Run the `inspect` and `kill` lines again |
| After `sudo systemctl restart docker`, `ob-promo-web` still shows `Up … minutes` (not restarted) | `live-restore` is on in `/etc/docker/daemon.json`: containers keep running through an engine restart | `docker info --format '{{.LiveRestoreEnabled}}'` prints `true`: remove the `live-restore` line, `sudo systemctl restart docker`, then repeat Step 4b |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-promo-web ob-promo-canary 2>/dev/null; true
```

Keep `~/codekerdos/labs/0006/promo`: Session 5 uses the same idea with volumes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- One image, many environments: settings come in with `-e` / `--env-file`, but never secrets.
- The production `docker run` = restart policy + limits + read-only root (with tmpfs) + content outside
  the container + health check + log rotation + labels.
- Read back every setting with `docker inspect`; prove healing by crashing and restarting.
- Health checks run **inside** the container: use the **container** port and `127.0.0.1`.
- Docker **reports** unhealthy; it doesn't restart. Something else must act on it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`docker run` reference](https://docs.docker.com/reference/cli/docker/container/run/) · [Set environment variables](https://docs.docker.com/reference/cli/docker/container/run/#env)
- [Health checks (`HEALTHCHECK`)](https://docs.docker.com/reference/dockerfile/#healthcheck) · [Restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Configure logging drivers](https://docs.docker.com/engine/logging/configure/) · [tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
- [Object labels](https://docs.docker.com/engine/manage-resources/labels/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 2 notes](notes-session-02.md) · [Session 2 quiz](quiz-session-02.md)
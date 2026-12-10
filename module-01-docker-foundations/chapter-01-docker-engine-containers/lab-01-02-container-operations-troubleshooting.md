# Lab 01-02 — Container Operations & Troubleshooting

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 1 · Docker Foundations | 1 · Docker Engine & Containers | L02 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, two terminal windows |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: 2 AM, the order page is down

The phone rings. "Orders are failing." You open a terminal and see forty containers. Which one is
broken? Did it crash, get killed, run out of memory, or never start? Engineers who guess restart
things at random and make it worse. Engineers who read the **evidence** fix it in minutes.

Docker records that evidence for every container. This lab teaches you to read it — like a doctor
in an emergency ward:

| Emergency ward | Docker | What it tells you |
|---|---|---|
| The triage nurse checks pulse and breathing first | `docker ps -a` — **state** and **exit code** | Running, restarting, exited — and how it ended |
| The patient describes what happened | `docker logs` | What the process printed before it died |
| The medical file | `docker inspect` | Everything Docker knows: command, limits, mounts, health, restart count |
| The ward's logbook of who came and went | `docker events` | What happened, in order, with times |
| The heart monitor | `docker stats`, `docker top` | Live CPU, memory, processes |
| Cause-of-death codes | **Exit codes** | 137 = killed, 139 = crashed, 143 = asked to stop… |

![Container lifecycle states and the commands that move between them, the docker stop timeline (SIGTERM, 10-second grace period, SIGKILL), and the exit codes you will meet with their meanings](images/lab-01-02-lifecycle-exit-codes.svg)

### Exit codes you will meet

| Code | Meaning | Typical cause |
|---|---|---|
| **0** | The process finished successfully | A job that completed — or a server that went into the background by mistake |
| **1** | The application reported an error | Missing config, failed connection, uncaught exception |
| **125** | The `docker` command itself failed | A wrong flag or value — the container never started |
| **126** | The command could not be executed | Not executable, wrong permissions |
| **127** | The command was not found | Typo, wrong `PATH`, binary not in the image |
| **137** | Killed with `SIGKILL` (128 + 9) | Out of memory, `docker kill`, or `docker stop` after the grace period |
| **139** | Crashed with `SIGSEGV` (128 + 11) | A segmentation fault in native code |
| **143** | Stopped by `SIGTERM` (128 + 15) | A normal `docker stop` that the process handled by exiting |

> **🤔 Quick check — exit code 137: was it out of memory?**
>
> Not necessarily. 137 only says "SIGKILL". The kernel's OOM killer sends it, but so does `docker kill`,
> and so does `docker stop` when a process ignores the polite `SIGTERM` for 10 seconds.
> `docker inspect --format '{{.State.OOMKilled}}'` tells them apart. Part C shows the slow-stop case.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-01-02` |
| Every container | label `lab=01-02`, names starting `ob-` |
| Image | `nginx:1.28-alpine` (it contains a small shell, which the lab uses to simulate failures) |
| Deliverables | `exit-codes.md`, `incidents.md`, and a running `ob-orders-worker` |

### Your Scenario

Next week you join Orbit Bazaar's **on-call rotation** (Orbit Bazaar is a fictional company). The SRE
lead wants every new on-call engineer to read container evidence fluently: states, events, exit codes,
signals, and the disk problems that wake people up at night.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Move a container through every lifecycle state and watch it with `docker events`
- Produce and explain exit codes 0, 1, 125, 126, 127, 137, 139 and 143 from real containers
- Read `docker inspect` with Go templates to find the command, state, error, restart count and limits
- Explain `docker stop` (SIGTERM → grace period → SIGKILL), the PID 1 problem, `--init` and `--stop-timeout`
- Find what uses disk with `docker system df` and `docker ps --size`, and clean up safely with filters

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](lab-01-01-docker-engine-first-containers.md), working without `sudo` — nothing else from Lab 01-01 is needed (`nginx:1.28-alpine` is pulled automatically)
- Two Ubuntu terminal windows side by side (Part A uses the second one for live events)

```bash
docker version --format 'Server {{.Server.Version}}'
docker image ls nginx:1.28-alpine --format '{{.Repository}}:{{.Tag}} {{.Size}}'
docker ps -a --filter label=lab=01-02 --format '{{.Names}}'
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Engine | First line | `Server 29.x` (or newer) |
| Image present | Second line | `nginx:1.28-alpine` and its size |
| Clean start | Third line | No output |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

Everything runs on your laptop inside WSL2. There is no app to deploy today — the "patients" are small
containers that fail on purpose, each in a different way.

```text
WSL2 · Docker Engine
├── Terminal 2: docker events --filter label=lab=01-02     (live logbook for the whole lab)
├── Part A  ob-life-demo          walked through created → running → paused → exited → removed
├── Part B  ob-exit-0 … ob-exit-143   one container per exit code → exit-codes.md
├── Part C  ob-sig-shell          shell as PID 1: docker stop takes 10 s, exit 137
│           ob-sig-init           same command with --init: stops in < 1 s, exit 143
│           ob-sig-trap           handles SIGTERM itself: exit 0
│           ob-orders-worker      the fixed worker you leave running (--init, --stop-timeout 20)
└── Part D  ob-disk-hog, ob-chatty   a container filling its writable layer, a container flooding its log
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Set Lab Variables

```bash
export WORK=~/labs/lab-01-02
export IMG="nginx:1.28-alpine"
export L="--label lab=01-02 --label app=orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
echo "$WORK | $IMG | $L"
```

**🔍 What the commands do**

- `L` holds the labels every container in this lab gets, so one filter finds — and cleans — them all.
  Type `$L` unquoted so the shell splits it into separate flags.

✅ **Checkpoint:** the `echo` prints the folder, the image and the two `--label` flags.

---

## Part A — The Lifecycle, Live  ·  ~15 min

> 🎫 **Ticket DKR-105 · from the SRE lead:** "On-call engineers must know exactly what each container
> state means and which command causes it. Walk a container through all of them and keep the event log
> as proof."

### ⭐ Step 1 — Open the Logbook (Terminal 2)

In a **second** terminal:

```bash
docker events --filter label=lab=01-02 \
  --format '{{.Time}}  {{.Action | printf "%-10s"}}  {{.Actor.Attributes.name}}  {{index .Actor.Attributes "exitCode"}}'
```

Leave it running for the whole lab.

**🔍 What the commands do**

- `docker events` streams everything the engine does — create, start, die, kill, oom, destroy — as it
  happens. `--filter label=...` keeps only this lab's containers.
- `{{.Action}}` is the event; `exitCode` appears on `die` events.

---

### ⭐ Step 2 — Walk Through Every State (Terminal 1)

Run the commands **one at a time** and watch Terminal 2 after each one:

```bash
docker create --name ob-life-demo $L "$IMG"
docker ps -a --filter name=ob-life-demo --format '{{.Names}}: {{.State}} | {{.Status}}'

docker start ob-life-demo
docker pause ob-life-demo
docker ps -a --filter name=ob-life-demo --format '{{.Names}}: {{.State}} | {{.Status}}'

docker unpause ob-life-demo
docker stop ob-life-demo
docker ps -a --filter name=ob-life-demo --format '{{.Names}}: {{.State}} | {{.Status}}'

docker start ob-life-demo
docker kill ob-life-demo
docker ps -a --filter name=ob-life-demo --format '{{.Names}}: {{.State}} | {{.Status}}'

docker rm ob-life-demo
```

**🔍 What the commands do**

| Command | State after | What happens |
|---|---|---|
| `docker create` | `created` | The container's filesystem and settings exist; no process yet |
| `docker start` | `running` | `runc` starts the main process |
| `docker pause` | `paused` | The cgroup **freezer** stops the process in place — it keeps its memory but gets no CPU |
| `docker unpause` | `running` | The process continues exactly where it was |
| `docker stop` | `exited` | `SIGTERM`, a grace period, then `SIGKILL` if needed |
| `docker kill` | `exited` | `SIGKILL` straight away — no chance to clean up |
| `docker rm` | (gone) | The container and its writable layer are deleted |

> **🤔 Quick check — what is the difference between `docker run` and `docker create` + `docker start`?**
>
> None, except timing: `docker run` = pull (if needed) + create + start. Creating first is useful when
> you want to copy a config file into a container (`docker cp`) **before** its process starts.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| States | Terminal 1 | `created`, `paused`, `exited` (stop) and `exited` (kill) in turn |
| Events | Terminal 2 | `create`, `start`, `pause`, `unpause`, `kill`, `die … 0`, `stop`, `start`, `kill`, `die … 137`, `destroy` |
| Two kinds of exit | `die` events | After `docker stop`: exit **0** (Nginx handles the stop signal). After `docker kill`: exit **137** |

Ticket DKR-105 is done.

---

## Part B — An Exit-Code Cheat Sheet From Real Evidence  ·  ~20 min

> 🎫 **Ticket DKR-106 · from the on-call lead:** "Our runbooks say 'check the exit code' but nobody
> knows what the numbers mean. Produce each one on purpose, and build a cheat sheet from what you saw —
> not from the internet."

### ⭐ Step 3 — Make Containers Exit Every Way

```bash
docker run --name ob-exit-0   $L "$IMG" sh -c 'echo "nightly report finished"; exit 0'
docker run --name ob-exit-1   $L "$IMG" sh -c 'echo "ERROR: /config/app.yaml not found" >&2; exit 1'
docker run --name ob-exit-125 $L --memory banana "$IMG" true;      echo "docker returned: $?"
docker run --name ob-exit-126 $L "$IMG" /etc/passwd;               echo "docker returned: $?"
docker run --name ob-exit-127 $L "$IMG" ngnix -g 'daemon off;';    echo "docker returned: $?"
docker run --name ob-exit-137 $L --memory 32m --memory-swap 32m "$IMG" \
  sh -c 'dd if=/dev/zero of=/dev/null bs=100M count=1'
docker run --name ob-exit-139 $L "$IMG" sh -c 'sh -c "kill -SEGV \$\$"; exit $?'
docker run -d --name ob-exit-143 $L --init "$IMG" sh -c 'while :; do sleep 1; done'
sleep 2; docker stop ob-exit-143
```

**🔍 What the commands do**

- Each container fails in one specific way: `exit 1` imitates an app error; `--memory banana` is an
  invalid flag value; `/etc/passwd` is a file, not a program; `ngnix` is a typo; `dd` with a 100 MiB
  buffer breaks a 32 MiB limit; the inner `sh` kills itself with a segmentation-fault signal; and
  `--init` puts a tiny init process (`tini`) in front of the shell so `SIGTERM` reaches it.
- `echo "docker returned: $?"` prints the exit code of the `docker run` **command** — for a container
  that ran, it is the container's own exit code.

### ⭐ Step 4 — Read the Evidence with `inspect`

```bash
docker ps -a --filter label=lab=01-02 --format 'table {{.Names}}\t{{.State}}\t{{.Status}}'

for c in $(docker ps -aq --filter label=lab=01-02); do
  docker inspect "$c" --format '{{.Name}}  exit={{.State.ExitCode}}  oom={{.State.OOMKilled}}  error={{.State.Error}}'
done

docker inspect ob-exit-127 --format 'Command: {{json .Config.Cmd}}  Entrypoint: {{json .Config.Entrypoint}}'
docker inspect ob-exit-137 --format '{{json .State}}' | python3 -m json.tool
docker logs ob-exit-1
```

**🔍 What the commands do**

- `docker ps -a` includes **stopped** containers — the evidence stays until someone removes it.
- The loop prints the exit code, the OOM flag and any start-up error for every lab container.
- `{{json .State}}` prints the whole `State` object; `python3 -m json.tool` makes it readable. It holds
  `StartedAt`, `FinishedAt`, `ExitCode`, `OOMKilled`, `Error`, `Restarting` and, for health-checked
  containers, `Health`.

Now write `~/labs/lab-01-02/exit-codes.md` — **one row per code, from what you saw**:

<details>
<summary>👉 <b>Click to view</b> — <code>exit-codes.md</code> template</summary>

```markdown
# Exit-code cheat sheet — from real evidence

| Code | Container | State you saw | Key evidence (inspect / logs) | What it means | First thing to check on call |
|---|---|---|---|---|---|
| 0   | ob-exit-0   | | | | |
| 1   | ob-exit-1   | | | | |
| 125 | ob-exit-125 | | | | |
| 126 | ob-exit-126 | | | | |
| 127 | ob-exit-127 | | | | |
| 137 | ob-exit-137 | | | | |
| 139 | ob-exit-139 | | | | |
| 143 | ob-exit-143 | | | | |
```

</details>

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| 0 and 1 | Loop output | `exit=0` and `exit=1`; `docker logs ob-exit-1` shows the `ERROR` line |
| 125 | Step 3 output | `invalid argument "banana"`, `docker returned: 125` — and **no** `ob-exit-125` container exists |
| 126 and 127 | Loop output | State `created` (never ran); `error=` says `permission denied` / `executable file not found` |
| 137 | Loop output | `exit=137 oom=true` |
| 139 | Step 3 output | `Segmentation fault`, exit `139` |
| 143 | Loop output | `exit=143 oom=false` |
| Cheat sheet | `exit-codes.md` | Eight filled rows |

Ticket DKR-106 is done.

---

## Part C — Signals, PID 1 and Graceful Stops  ·  ~20 min

> 🎫 **Ticket DKR-107 · from the orders team:** "Every deploy waits 10 seconds on our worker, and
> sometimes an order confirmation is lost during the restart. Find out why and fix it."

### ⭐ Step 5 — Time Three Ways of Stopping

```bash
docker run -d --name ob-sig-shell $L "$IMG" sh -c 'while :; do sleep 1; done'
docker run -d --name ob-sig-init  $L --init "$IMG" sh -c 'while :; do sleep 1; done'
docker run -d --name ob-sig-trap  $L "$IMG" sh -c 'trap "echo finishing current order, then exiting; exit 0" TERM; while :; do sleep 1; done'
sleep 2
for c in ob-sig-shell ob-sig-init ob-sig-trap; do
  s=$(date +%s%N); docker stop "$c" >/dev/null; ms=$(( ($(date +%s%N) - s) / 1000000 ))
  echo "$c: stopped in ${ms} ms, exit code $(docker inspect "$c" --format '{{.State.ExitCode}}')"
done
docker logs ob-sig-trap
docker run --rm --init "$IMG" ps
```

**🔍 What the commands do**

- `docker stop` sends `SIGTERM` to the container's **PID 1**, waits **10 seconds**, then sends `SIGKILL`.
- **ob-sig-shell:** the Linux kernel protects PID 1 — it ignores signals it has no handler for. The shell
  has none, so `SIGTERM` does nothing, Docker waits 10 s and kills it: **exit 137**, and any work in
  progress is lost.
- **ob-sig-init:** `--init` makes `tini` PID 1. `tini` forwards `SIGTERM` to the shell, which is no
  longer PID 1 and therefore dies normally: **exit 143**, in milliseconds.
- **ob-sig-trap:** the process installs its own handler (`trap ... TERM`), finishes its work, and exits
  with **0** — the best outcome: a **graceful** shutdown.
- The last line starts a throwaway container with `--init` and lists its processes: PID 1 is
  `/sbin/docker-init` (tini) and your command is its child.

> **🤔 Quick check — why do so many real apps have this problem?**
>
> A start-up script (`start.sh`) that runs `node app.js` **without** `exec` leaves the shell as PID 1;
> the app never sees `SIGTERM`. Fixes, best first: the app handles `SIGTERM` *and* runs as PID 1 via
> `exec` or the exec-form `CMD ["node","app.js"]` (Lab 03-02); or `--init`; or both.

✅ **Checkpoint:**

| Container | Expected |
|---|---|
| `ob-sig-shell` | About **10 000 ms**, exit code **137** |
| `ob-sig-init` | Under 1 000 ms, exit code **143** |
| `ob-sig-trap` | Under 1 500 ms, exit code **0**; logs show `finishing current order, then exiting` |

---

### ⭐ Step 6 — Tune the Stop: `--stop-timeout` and `--stop-signal`

```bash
docker image inspect "$IMG" --format 'Nginx image stop signal: {{.Config.StopSignal}}'

docker run -d --name ob-orders-worker $L --label owner=orders \
  --init --stop-timeout 20 --restart unless-stopped \
  "$IMG" sh -c 'echo "orders-worker: waiting for orders"; while :; do sleep 1; done'

docker inspect ob-orders-worker --format 'Init={{.HostConfig.Init}} StopTimeout={{.Config.StopTimeout}} StopSignal={{.Config.StopSignal}}'
```

**🔍 What the commands do**

- An image can choose which signal means "stop gracefully". The official Nginx image uses `SIGQUIT`,
  which tells Nginx to finish open requests first.
- `--stop-timeout 20` gives a slow-but-graceful worker 20 seconds instead of 10 before `SIGKILL`. Set it
  just above your longest normal job — not to hide a process that ignores signals.
- `ob-orders-worker` is the fixed worker for ticket DKR-107; **leave it running** — `verify.sh` checks it.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Image stop signal | First line | `SIGQUIT` |
| Worker settings | Last line | `Init=true StopTimeout=20` (StopSignal empty = default `SIGTERM`) |

Ticket DKR-107 is done.

---

## Part D — Disk: What Is Using It, and How to Clean Safely  ·  ~20 min

> 🎫 **Ticket DKR-108 · from the infrastructure team:** "A server alerted at 92% disk. Docker is the
> suspect. Show us how to find exactly what uses the space, and how to clean up without deleting
> something a team still needs."

### ⭐ Step 7 — Find the Space

```bash
docker run -d --name ob-disk-hog $L "$IMG" \
  sh -c 'dd if=/dev/zero of=/tmp/cache.bin bs=1M count=200 2>/dev/null; while :; do sleep 60; done'
docker run -d --name ob-chatty $L --log-driver json-file "$IMG" \
  sh -c 'yes "orders DEBUG polling payment gateway status=pending retry=1" | head -n 300000; while :; do sleep 60; done'
sleep 15

docker system df
docker ps --size --filter label=lab=01-02 --format 'table {{.Names}}\t{{.Size}}'
sudo du -h "$(docker inspect ob-chatty --format '{{.LogPath}}')"
```

**🔍 What the commands do**

- `docker system df` sums space used by images, containers, local volumes and build cache, and how much
  is **reclaimable** (not used by any container).
- `docker ps --size` shows each container's **writable layer** — files written inside it. 200 MB in
  `ob-disk-hog` means an app is writing data where it should not (it belongs in a volume or tmpfs).
- Container **logs** are not counted in the writable layer; they live in the log file on the host —
  `ob-chatty` explicitly chose `json-file` with no rotation, so it can grow without limit.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Writable layer | `docker ps --size` | `ob-disk-hog` about **210MB**; other containers a few kB |
| Log file | `du` | About **25M** (or more) for `ob-chatty` |

---

### ⭐ Step 8 — Clean Up Without Hurting Anyone

```bash
docker container prune --force --filter label=lab=01-02 --filter until=1m
docker ps -a --filter label=lab=01-02 --format '{{.Names}}: {{.Status}}'

docker rm -f ob-disk-hog ob-chatty
docker image prune --force
docker builder prune --force --filter until=24h
docker system df
```

**🔍 What the commands do**

- `docker container prune` deletes **stopped** containers only. Two filters narrow it: this lab's
  label, and created more than one minute ago (`until=1m`). The running `ob-orders-worker` is untouched.
- `docker image prune` (without `-a`) deletes only **dangling** images — layers with no tag that no
  container uses. It is safe; with containerd's image store there may be nothing to delete.
- `docker builder prune --filter until=24h` removes build cache older than a day.

> ⚠️ **Never run `docker system prune -a --volumes` on a server without thinking.** `-a` deletes every
> image no running container uses — including the one you need for tonight's rollback — and
> `--volumes` deletes **data**. On shared hosts, prune by **label** and **age**.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Stopped lab containers gone | `docker ps -a ...` | Only `ob-orders-worker: Up ...` |
| Space back | Last `docker system df` | Containers line much smaller than in Step 7 |

Ticket DKR-108 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

Four Orbit Bazaar containers misbehave in ways you can now diagnose. Create and run the script —
**don't read it first**:

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 01-02 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
IMG="${IMG:-nginx:1.28-alpine}"
NAMES="ob-mystery-loop ob-mystery-fan ob-mystery-stop ob-mystery-disk"
L="--label lab=01-02-break --label app=orbit-bazaar"
docker rm -f $NAMES >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then echo "Break-it containers removed."; exit 0; fi

docker run -d --name ob-mystery-loop $L --restart always "$IMG" \
  sh -c 'echo "pricing-sync: starting"; echo "FATAL: cannot open /config/pricing.yaml: No such file or directory" >&2; exit 1' >/dev/null
docker run -d --name ob-mystery-fan $L "$IMG" \
  sh -c 'echo "image-resizer: idle"; while :; do :; done' >/dev/null
docker run -d --name ob-mystery-stop $L "$IMG" \
  sh -c 'echo "invoice-mailer: ready"; while :; do sleep 1; done' >/dev/null
docker run -d --name ob-mystery-disk $L "$IMG" \
  sh -c 'echo "thumbnail-cache: warming"; dd if=/dev/zero of=/tmp/thumbs.cache bs=1M count=150 2>/dev/null; while :; do sleep 60; done' >/dev/null
sleep 10
cat <<'EOF'
Four incidents for you:
  INC-1 "pricing-sync shows Up for a second, then not. Is it running or not?"
  INC-2 "My laptop fan is screaming since the image-resizer was started."
  INC-3 "Deploying invoice-mailer always takes 10 seconds longer than everything else."
  INC-4 "Docker's disk use grew by 150 MB, but no image or volume changed."
Fill in incidents.md. When done: ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

Fill in `~/labs/lab-01-02/incidents.md`:

| Incident | Container | Evidence (commands + key output) | Root cause | Fix |
|---|---|---|---|---|
| INC-1 | `ob-mystery-loop` | | | |
| INC-2 | `ob-mystery-fan` | | | |
| INC-3 | `ob-mystery-stop` | | | |
| INC-4 | `ob-mystery-disk` | | | |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- A container that is `Restarting (1)` has a restart policy and keeps failing — watch `RestartCount`.
- `docker stats --no-stream` and `docker top <name>` show who uses the CPU.
- Time a stop with `time docker stop <name>`; check the exit code and `OOMKilled` afterwards.
- `docker ps --size` shows the writable layer of each container.

</details>

When you are done: `./break.sh reset`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 01-02 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-01-02}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
W=ob-orders-worker

c_codes()    { f="$WORK/exit-codes.md"; [ -s "$f" ] && for c in 0 1 125 126 127 137 139 143; do grep -Eq "^\|[[:space:]]*$c[[:space:]]*\|" "$f" || return 1; done; }
c_filled()   { [ "$(grep -Ec '^\|[[:space:]]*(0|1|125|126|127|137|139|143)[[:space:]]*\|.*[a-zA-Z].*\|.*[a-zA-Z]' "$WORK/exit-codes.md")" -ge 8 ]; }
c_running()  { [ "$(ci $W '{{.State.Status}}')" = "running" ]; }
c_init()     { [ "$(ci $W '{{.HostConfig.Init}}')" = "true" ]; }
c_timeout()  { [ "$(ci $W '{{.Config.StopTimeout}}')" = "20" ]; }
c_restart()  { [ "$(ci $W '{{.HostConfig.RestartPolicy.Name}}')" = "unless-stopped" ]; }
c_incidents(){ f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }
c_clean()    { [ -z "$(docker ps -aq --filter label=lab=01-02 | grep -v "$(ci $W '{{.Id}}' | cut -c1-12)")" ]; }
c_break()    { [ -z "$(docker ps -aq --filter label=lab=01-02-break)" ]; }

line "Lab 01-02 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 15 "exit-codes.md has a row for all 8 codes"       "Step 4 template" c_codes
check 15 "Every row is filled in"                       "Add state, evidence and meaning to each row" c_filled
check 10 "ob-orders-worker is running"                  "Step 6" c_running
check 15 "ob-orders-worker uses --init"                 "Step 6: --init" c_init
check 10 "ob-orders-worker has --stop-timeout 20"       "Step 6: --stop-timeout 20" c_timeout
check 5  "ob-orders-worker restarts unless stopped"     "Step 6: --restart unless-stopped" c_restart
check 15 "incidents.md covers INC-1 to INC-4"           "Break it & Fix it table" c_incidents
check 10 "No other lab-01-02 containers left"           "Step 8: docker container prune --filter label=lab=01-02" c_clean
check 5  "Break-it containers removed"                  "./break.sh reset" c_break
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| `exit-codes.md` complete and filled | 30 |
| `ob-orders-worker` running with `--init`, `--stop-timeout 20`, restart policy | 40 |
| `incidents.md` · clean-up done · break-it reset | 30 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

Save in `~/labs/lab-01-02/`: `verify-result.txt`, `exit-codes.md`, `incidents.md`, and a copy of the
Terminal 2 event log from Part A (`events.txt` — select and paste it).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — Enter a Container's Namespaces Without `docker exec`

Minimal images (distroless, scratch) have no shell, so `docker exec ... sh` fails. You can still look
inside from the host, because a container is just a process:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' ob-orders-worker)
sudo nsenter --target "$PID" --uts hostname
sudo nsenter --target "$PID" --pid --mount ps
sudo nsenter --target "$PID" --net ip addr
```

**🔍 What it does:** `nsenter` runs a **host** program inside some of the container's namespaces —
`--net` uses the host's `ip` tool in the container's network namespace. Nothing needs to exist in the
image.

### E2 — Attach a Toolbox Container That Shares the Patient's Namespaces

```bash
docker run --rm --pid container:ob-orders-worker --network container:ob-orders-worker \
  nicolaka/netshoot sh -c 'ps aux; echo; ss -tunap; echo; ip route'
```

**🔍 What it does:** `--pid container:` and `--network container:` put a debugging image full of tools
(`ss`, `tcpdump`, `dig`, `curl`, `strace`) into the target's process and network namespaces. The target
image stays small; the tools come only when you need them.

**Discuss:** Which would you allow on a production host — `nsenter` (needs root on the host) or a
debugging container (needs access to `docker`)? Who should be able to do either, and how would you audit it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Terminal 2 shows nothing | The `events` command was typed with a different label, or in a terminal without the `docker` group | Check the filter is exactly `label=lab=01-02`; run `id -nG` |
| `docker run ... ob-exit-0` says the name is in use | The step was run twice | `docker rm -f ob-exit-0` (or the name shown) and run it again |
| `ob-exit-137` exits with 0 | The `dd` line was changed, or swap is allowed | Copy the line again exactly, including `--memory-swap 32m` |
| `ob-sig-init` also takes 10 s | `--init` is missing, or was placed **after** the image name | Options go **before** the image: `docker run -d --init ... "$IMG" ...` |
| `du` asks for a password | The log file is owned by root | Expected — `sudo` is needed to read inside `/var/lib/docker` |
| `ob-chatty` log is small | E1 of Lab 01-01 set log rotation **and** the command was changed | Keep `--log-driver json-file` in the command exactly as shown |
| `verify.sh` says rows are not filled | A row has only the code and container name | Add text in the state, evidence and meaning columns |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run **after** saving `verify-result.txt`. Stop the events stream in Terminal 2 with `Ctrl+C`.

```bash
./break.sh reset 2>/dev/null
docker rm -f $(docker ps -aq --filter label=lab=01-02) 2>/dev/null
docker ps -a --filter label=lab=01-02 --format '{{.Names}}'
```

✅ **Expected:** the last command prints nothing.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Start every investigation with `docker ps -a`: the **state** and **exit code** narrow it down before
  you read a single log line.
- 125/126/127 mean the container never really ran; 1 is the app's own error; 137 is a `SIGKILL` (check
  `OOMKilled`); 139 is a crash; 143 is a normal stop.
- `docker stop` = `SIGTERM`, wait (10 s by default), `SIGKILL`. A shell as PID 1 ignores `SIGTERM` —
  fix it with `exec`, exec-form commands, signal handling in the app, and `--init`.
- Containers use disk in three places: image layers, writable layers (`docker ps --size`) and logs
  (`LogPath`). Volumes are a fourth (Lab 05-01).
- Prune by **label** and **age**; never `system prune -a --volumes` on a server by habit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Alert on containers that are **restarting** or exited non-zero, and on `OOMKilled=true` — not only on
  "is the host up".
- Every long-running service handles `SIGTERM` and finishes in-flight work; set `--stop-timeout` to just
  above its longest normal task.
- Use `--init` (or an init in the image) for anything that may spawn child processes.
- Never write application data to the writable layer; use volumes or tmpfs.
- Keep log rotation as a daemon default, and use labels so clean-up can be targeted.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Exec-form vs shell-form `CMD` in Dockerfiles | Decides who is PID 1 in an image | Needs Dockerfiles | Labs 02-02 and 03-02 |
| Health-check-driven start order | Start a service only when its dependency is healthy | Needs Compose | Lab 06-01 |
| Central logging and metrics | Keep evidence after containers are removed | Needs a monitoring stack | Lab 08-02 |
| Core dumps and `strace` | Deep crash analysis | Specialist debugging | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`docker container ls` (ps) reference](https://docs.docker.com/reference/cli/docker/container/ls/)
- [`docker system events` reference](https://docs.docker.com/reference/cli/docker/system/events/)
- [`docker container inspect` and format templates](https://docs.docker.com/engine/cli/formatting/)
- [`docker container stop` reference](https://docs.docker.com/reference/cli/docker/container/stop/)
- [Specify an init process (`--init`)](https://docs.docker.com/reference/cli/docker/container/run/#init)
- [Prune unused Docker objects](https://docs.docker.com/engine/manage-resources/pruning/)

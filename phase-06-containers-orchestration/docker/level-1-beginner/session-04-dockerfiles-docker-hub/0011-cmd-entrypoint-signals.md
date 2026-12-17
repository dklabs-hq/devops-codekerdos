# 0011 — CMD, ENTRYPOINT, ARG and Graceful Stops

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 4 · Dockerfiles & Docker Hub | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `ubuntu:24.04`, `node:26-alpine` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Three Dockerfile details cause more confusion (and more slow, lossy deploys) than anything else:

| Topic | The question it answers |
|---|---|
| **`CMD` vs `ENTRYPOINT`** | What runs when the container starts, and what happens to the arguments I add after the image name? |
| **`ARG` vs `ENV`** | Which values exist only while **building**, and which exist while **running**? |
| **Shell vs exec, and PID 1** | Does my app actually receive the stop signal, or does Docker kill it after 10 seconds? |

### `CMD` and `ENTRYPOINT` together

```text
ENTRYPOINT ["node", "worker.js"]     ← the program: stays unless you use --entrypoint
CMD        ["--day", "today"]        ← default arguments: replaced by anything after the image name

docker run ob/worker                 →  node worker.js --day today
docker run ob/worker --once          →  node worker.js --once
docker run --entrypoint sh ob/worker →  sh   (debugging)
```

| Dockerfile has… | `docker run image` runs | `docker run image X Y` runs |
|---|---|---|
| only `CMD ["a","b"]` | `a b` | `X Y` (CMD **replaced**) |
| only `ENTRYPOINT ["a"]` | `a` | `a X Y` (arguments **appended**) |
| `ENTRYPOINT ["a"]` + `CMD ["b"]` | `a b` | `a X Y` |

### `ARG` and `ENV`

| | `ARG NAME=default` | `ENV NAME=value` |
|---|---|---|
| Exists during | `docker build` only | build **and** every running container |
| Set with | `docker build --build-arg NAME=…` | `ENV` in the Dockerfile, or `docker run -e` |
| Safe for secrets? | ❌ No: values used in `RUN` show up in `docker history` | ❌ No: visible in `docker inspect` |

### Your scenario

> 🎫 **Ticket OB-403 · from the orders team:** "Our `orders-worker` takes 10 seconds to stop on every
> deploy and loses the order it was processing. Also, the nightly-report image ignores the arguments we
> pass. Find out why, and fix both."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Predict what runs for any combination of `ENTRYPOINT`, `CMD` and `docker run` arguments
- Override the entrypoint for debugging
- Pass build-time values with `ARG` and turn them into runtime `ENV` and labels
- Explain why a start script without `exec` breaks graceful shutdown, and fix it
- Never pass secrets through `ARG` or `ENV`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0010](0010-containerize-node-app.md) done (recommended) | You've written a production Dockerfile |
| Session 2's exit codes | 0, 137 and 143 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0011/{demo,report,worker} && cd ~/codekerdos/labs/0011
docker rm -f ob-worker-shell ob-worker-exec ob-report-bad ob-report-good 2>/dev/null; true
docker pull -q ubuntu:24.04; docker pull -q node:26-alpine
```

---

### ⭐ Step 1 — `CMD` Alone: Arguments Replace It

```bash
cd ~/codekerdos/labs/0011/demo
printf 'FROM ubuntu:24.04\nCMD ["echo", "Hello from CMD"]\n' > Dockerfile.cmd
docker build -q -f Dockerfile.cmd -t ob/demo:cmd .

docker run --rm ob/demo:cmd
docker run --rm ob/demo:cmd date
docker run --rm ob/demo:cmd echo "I replaced the CMD"
```

✅ **Checkpoint:** `Hello from CMD`, then today's date, then `I replaced the CMD`. Anything after the
image name **replaces** `CMD` completely.

---

### ⭐ Step 2 — `ENTRYPOINT` + `CMD`: a Tool With Default Arguments

```bash
cat > Dockerfile.entry <<'EOF'
FROM ubuntu:24.04
ENTRYPOINT ["echo", "Orbit Bazaar says:"]
CMD ["hello"]
EOF
docker build -q -f Dockerfile.entry -t ob/demo:entry .

docker run --rm ob/demo:entry
docker run --rm ob/demo:entry "flash sale at noon"
docker run --rm --entrypoint date ob/demo:entry
docker image inspect ob/demo:entry --format 'Entrypoint={{json .Config.Entrypoint}} Cmd={{json .Config.Cmd}}'
```

**🔍 What happened:** `ENTRYPOINT` is the fixed program; `CMD` only supplies **default arguments**, which
your own arguments replace. `--entrypoint` swaps the program itself, which is handy for debugging
(`--entrypoint sh`).

✅ **Checkpoint:** `Orbit Bazaar says: hello`, then `Orbit Bazaar says: flash sale at noon`, then a date.

---

### ⭐ Step 3 — `ARG` → `ENV` and Labels: Versions Built In

```bash
cd ~/codekerdos/labs/0011/report
cat > report.js <<'EOF'
const args = process.argv.slice(2);
if (args.length && !args[0].startsWith("--")) {
  console.error(`ERROR: unexpected argument "${args[0]}". Usage: report [--day YYYY-MM-DD]`);
  process.exit(2);
}
const i = args.indexOf("--day");
const day = i >= 0 ? args[i + 1] : "today";
console.log(`nightly-report ${process.env.APP_VERSION}: sales report for ${day}`);
EOF
cat > Dockerfile <<'EOF'
FROM node:26-alpine
ARG APP_VERSION=dev
LABEL org.opencontainers.image.version=$APP_VERSION
ENV APP_VERSION=$APP_VERSION
WORKDIR /app
COPY report.js .
RUN echo "built version $APP_VERSION" > /app/BUILD_INFO
USER node
ENTRYPOINT ["node", "report.js"]
CMD ["--day", "today"]
EOF
docker build -q --build-arg APP_VERSION=1.1.0 -t ob/report:1.1.0 .

docker run --rm ob/report:1.1.0
docker run --rm ob/report:1.1.0 --day 2026-12-24
docker image inspect ob/report:1.1.0 --format 'Label={{index .Config.Labels "org.opencontainers.image.version"}}  Env={{json .Config.Env}}'
docker image history ob/report:1.1.0 --format '{{.CreatedBy}}' | grep -m1 BUILD_INFO
```

**🔍 What happened**

- `--build-arg APP_VERSION=1.1.0` set the `ARG` for this build only.
- `ENV APP_VERSION=$APP_VERSION` copied it into the image, so the running app can read it.
- The label puts the version where registries and scanners look for it.
- `docker image history` shows the `RUN` step **with the argument's value** (`|1 APP_VERSION=1.1.0`).
  That's why **secrets must never be build arguments**: anyone with the image can read them. Session 12
  shows BuildKit secrets, which leave no trace.

✅ **Checkpoint:** `nightly-report 1.1.0: sales report for today`, then `… for 2026-12-24`, the label and
`APP_VERSION=1.1.0` in `Env`, and a history line containing `APP_VERSION=1.1.0`.

---

### ⭐ Step 4 — The Worker That Takes 10 Seconds to Stop

The orders worker processes orders until it's told to stop, then finishes the current order:

```bash
cd ~/codekerdos/labs/0011/worker
cat > worker.js <<'EOF'
let running = true;
console.log("orders-worker: started, processing orders");
const timer = setInterval(() => { if (running) console.log("orders-worker: order processed"); }, 1000);
process.on("SIGTERM", () => {
  console.log("orders-worker: SIGTERM received, finishing current order, then exiting");
  running = false; clearInterval(timer); process.exit(0);
});
EOF

cat > start.sh <<'EOF'
#!/bin/sh
echo "start.sh: preparing environment"
node /app/worker.js
echo "start.sh: worker ended"
EOF
chmod +x start.sh

cat > Dockerfile.shell <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY worker.js start.sh ./
USER node
CMD ["/app/start.sh"]
EOF
docker build -q -f Dockerfile.shell -t ob/orders-worker:shell .
docker run -d --name ob-worker-shell ob/orders-worker:shell
sleep 3
docker top ob-worker-shell -o pid,comm,args
time docker stop ob-worker-shell
docker logs --tail 2 ob-worker-shell
docker inspect ob-worker-shell --format 'ExitCode={{.State.ExitCode}}'
```

**🔍 What went wrong**

- `docker top` shows **two** processes: `start.sh` (the shell) and `node`. The **shell** is process 1.
- `docker stop` sends SIGTERM to **process 1 only**. The shell doesn't pass it on to `node`, and process 1
  ignores signals it has no handler for. So nothing happens for 10 seconds, then Docker sends SIGKILL.
- The worker never printed `SIGTERM received`: the order it was processing was **lost**.

✅ **Checkpoint:** two processes in `docker top`, a stop of about **10 seconds**, `ExitCode=137`, and **no**
`SIGTERM received` line.

---

### ⭐ Step 5 — Fix It With `exec`

```bash
cat > start.sh <<'EOF'
#!/bin/sh
echo "start.sh: preparing environment"
exec node /app/worker.js
EOF
cp Dockerfile.shell Dockerfile
docker build -q -t ob/orders-worker:exec .
docker run -d --name ob-worker-exec ob/orders-worker:exec
sleep 3
docker top ob-worker-exec -o pid,comm,args
time docker stop ob-worker-exec
docker logs --tail 2 ob-worker-exec
docker inspect ob-worker-exec --format 'ExitCode={{.State.ExitCode}}'
```

**🔍 What changed:** `exec` **replaces** the shell with `node` instead of starting it as a child. Now
`node` is process 1, receives SIGTERM, finishes its order and exits with 0.

| Fix | When to use it |
|---|---|
| Exec-form `CMD ["node", "app.js"]` | No start script needed: simplest and best |
| `exec` on the last line of a start script | You need a script to prepare things first |
| `docker run --init` / `init: true` | You can't change the image; a tiny init passes signals on |

✅ **Checkpoint:** **one** process (`node`), a stop under a second, `ExitCode=0`, and the
`SIGTERM received, finishing current order` line.

Ticket OB-403 part 1 is done. Keep both worker containers (stopped) for `verify.sh`.

---

### 🚀 Step 6 — Shell Form Hides Your Variables, Too  ·  *stretch*

```bash
cd ~/codekerdos/labs/0011/demo
printf 'FROM ubuntu:24.04\nENV SHOP=OrbitBazaar\nCMD ["echo", "$SHOP"]\n' > Dockerfile.exec-var
printf 'FROM ubuntu:24.04\nENV SHOP=OrbitBazaar\nCMD echo "$SHOP"\n'     > Dockerfile.shell-var
docker build -q -f Dockerfile.exec-var  -t ob/demo:exec-var .
docker build -q -f Dockerfile.shell-var -t ob/demo:shell-var .
docker run --rm ob/demo:exec-var
docker run --rm ob/demo:shell-var
```

✅ **Checkpoint:** exec form prints `$SHOP` literally (no shell to expand it); shell form prints
`OrbitBazaar`. If you need variables **and** signals, use `CMD ["sh", "-c", "exec node app.js --shop $SHOP"]`.

---

## 🧪 Fix-it: The Report Ignores Our Arguments  ·  ~7 min

> 🎫 **Incident OB-404 (part 2 of the ticket):** "The scheduler runs the nightly report for Christmas Eve
> like this, and it fails every night with exit code 2."

```bash
docker run --name ob-report-bad ob/report:1.1.0 node report.js --day 2026-12-24
docker logs ob-report-bad
docker inspect ob-report-bad --format 'ExitCode={{.State.ExitCode}} Cmd={{json .Config.Cmd}} Entrypoint={{json .Config.Entrypoint}}'
```

1. What's the exit code, and what does the error say? Look at `Entrypoint` and `Cmd`: what **full
   command** did the container really run?
2. Why did the scheduler's command break it?
3. Run it correctly as a container named **`ob-report-good`** that reports on `2026-12-24`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `ExitCode=2`, and the log says `ERROR: unexpected argument "node". Usage: report [--day YYYY-MM-DD]`.
   `Entrypoint=["node","report.js"]` and `Cmd=["node","report.js","--day","2026-12-24"]`, so the container
   ran `node report.js node report.js --day 2026-12-24`.
2. The image's `ENTRYPOINT` is already `node report.js`. Everything after the image name **replaces CMD and
   is appended to the entrypoint**, so the scheduler's `node report.js` became extra arguments.
3. Pass only the arguments:
   ```bash
   docker run --name ob-report-good ob/report:1.1.0 --day 2026-12-24
   docker logs ob-report-good
   docker inspect ob-report-good --format 'ExitCode={{.State.ExitCode}}'
   ```
   The report runs `for 2026-12-24` and `ExitCode=0`.

</details>

```bash
cat > ~/codekerdos/labs/0011/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0011/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0011/incident.md <<'EOF'
Symptom: ob-report-bad exited with code 2 and logged: ERROR: unexpected argument "node". Usage: report [--day YYYY-MM-DD]
Cause:   the image has ENTRYPOINT ["node","report.js"]; the scheduler passed "node report.js --day 2026-12-24", which replaced CMD and was appended to the entrypoint, so the container ran node report.js node report.js --day 2026-12-24
Fix:     ran docker run --name ob-report-good ob/report:1.1.0 --day 2026-12-24 (arguments only); docker logs shows the report for 2026-12-24 and ExitCode=0
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0011/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Services use **exec-form** `CMD` (or `ENTRYPOINT`) so the app is process 1 and receives SIGTERM.
- Start scripts end with **`exec`**. Apps handle SIGTERM: stop taking work, finish what's running, exit 0.
- Tools and jobs use `ENTRYPOINT` for the program and `CMD` for default arguments; schedulers pass
  **only arguments**.
- Versions come in as `ARG`, become `ENV` and `org.opencontainers.image.version` labels.
- **No secrets** in `ARG` or `ENV`: use BuildKit secrets at build time (Session 12) and files at runtime.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0011
cat > ~/codekerdos/labs/0011/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0011 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0011/verify-result.txt for submission.
set -u
LAB=0011; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_cmd()      { [ "$(docker run --rm ob/demo:cmd)" = "Hello from CMD" ]; }
c_entry()    { [ "$(docker run --rm ob/demo:entry x)" = "Orbit Bazaar says: x" ]; }
c_argenv()   { docker image inspect ob/report:1.1.0 --format '{{json .Config.Env}}' | grep -q 'APP_VERSION=1.1.0' \
               && [ "$(docker image inspect ob/report:1.1.0 --format '{{index .Config.Labels "org.opencontainers.image.version"}}')" = 1.1.0 ]; }
c_shell137() { [ "$(ci ob-worker-shell '{{.State.ExitCode}}')" = 137 ] && ! docker logs ob-worker-shell 2>&1 | grep -q 'SIGTERM received'; }
c_exec0()    { [ "$(ci ob-worker-exec '{{.State.ExitCode}}')" = 0 ] && docker logs ob-worker-exec 2>&1 | grep -q 'SIGTERM received'; }
c_script()   { grep -Eq '^exec node' "$DIR/worker/start.sh"; }
c_bad2()     { [ "$(ci ob-report-bad '{{.State.ExitCode}}')" = 2 ]; }
c_report()   { [ "$(ci ob-report-good '{{.State.ExitCode}}')" = 0 ] && docker logs ob-report-good 2>&1 | grep -q 'for 2026-12-24' \
               && [ "$(ci ob-report-good '{{json .Config.Cmd}}')" = '["--day","2026-12-24"]' ]; }
c_shellvar() { [ "$(docker run --rm ob/demo:shell-var)" = OrbitBazaar ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "CMD demo image prints its default"              "Step 1" c_cmd
check 10 core    "ENTRYPOINT demo appends your arguments"         "Step 2" c_entry
check 15 core    "ob/report:1.1.0 has version in ENV and label"   "Step 3: --build-arg APP_VERSION=1.1.0" c_argenv
check 15 core    "Shell start script: killed (137), no SIGTERM"   "Step 4: run, then docker stop ob-worker-shell" c_shell137
check 15 core    "exec start script: clean exit 0 with SIGTERM"   "Step 5: exec node …, then docker stop ob-worker-exec" c_exec0
check 5  core    "start.sh ends with exec node"                   "Step 5" c_script
check 5  core    "ob-report-bad reproduced (exit 2)"              "Fix-it: run the scheduler's command as ob-report-bad" c_bad2
check 10 core    "ob-report-good ran with only --day arguments"   "Fix-it: docker run --name ob-report-good ob/report:1.1.0 --day 2026-12-24" c_report
check 15 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "Shell-form CMD expands variables"               "Step 6" c_shellvar
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0011/verify.sh.tmp ~/codekerdos/labs/0011/verify.sh && chmod +x ~/codekerdos/labs/0011/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0011/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0011/verify.sh
```

| Check | Points |
|---|---|
| `CMD` and `ENTRYPOINT` behaviour | 20 |
| `ARG` → `ENV` and label | 15 |
| Shell (137) vs `exec` (0) proven, script fixed | 35 |
| Fix-it run correctly · `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0011/verify-result.txt`
2. `~/codekerdos/labs/0011/worker/start.sh` and `~/codekerdos/labs/0011/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `exec /app/start.sh: permission denied` | `start.sh` isn't executable | `chmod +x start.sh`, then rebuild |
| `exec /app/start.sh: no such file or directory` though the file exists | Windows line endings (`\r\n`) from editing in a Windows editor | In VS Code set **LF** (bottom-right), save, rebuild |
| `ob-worker-shell` stops quickly | You built from the fixed `start.sh` | Rebuild `ob/orders-worker:shell` from the script **without** `exec` |
| `docker: Error response … container name already in use` | Repeating a step | `docker rm -f <name>` first |
| `ARG` value empty inside the running app | `ARG` exists only during the build | Copy it into `ENV` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-worker-shell ob-worker-exec ob-report-bad ob-report-good 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `CMD` = default command (replaced by arguments). `ENTRYPOINT` = fixed program (arguments are
  appended). Together: tool + default arguments.
- `ARG` exists at build time only; `ENV` also at runtime. Neither is for secrets.
- `docker stop` signals **process 1** only. A shell as process 1 swallows SIGTERM → 10 s wait → 137.
- Fix with exec-form `CMD`, `exec` in start scripts, or `--init`; and handle SIGTERM in the app.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Dockerfile `CMD`](https://docs.docker.com/reference/dockerfile/#cmd) · [`ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint) · [How CMD and ENTRYPOINT interact](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact)
- [`ARG`](https://docs.docker.com/reference/dockerfile/#arg) · [`ENV`](https://docs.docker.com/reference/dockerfile/#env) · [Shell and exec form](https://docs.docker.com/reference/dockerfile/#shell-and-exec-form)
- [`docker stop`](https://docs.docker.com/reference/cli/docker/container/stop/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0012 — Ship It: Push to Docker Hub](0012-push-docker-hub.md)

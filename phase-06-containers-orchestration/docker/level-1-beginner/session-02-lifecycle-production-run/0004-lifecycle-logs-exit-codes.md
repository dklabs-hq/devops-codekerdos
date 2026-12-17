# 0004 — Container Lifecycle, Events and Exit Codes

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 2 · Lifecycle & Production Run | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, two terminals |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: 2 AM, the order page is down

The on-call phone rings. A container is "not working". Is it running? Did it crash? Was it killed?
Did it ever start at all? An engineer who can answer those four questions **from evidence** fixes the
problem in minutes. One who guesses restarts things and hopes.

Docker keeps that evidence for you: every container has a **state**, every stopped container keeps
its **exit code**, and the engine writes an **event** for everything it does.

![Container states: created, running, paused and exited, with the commands that move a container between them; exit codes 0, 1, 125, 127, 137 and 143 and what each means](images/0004-lifecycle.svg)

### Exit codes you'll meet

| Code | Meaning | Typical cause |
|---|---|---|
| **0** | Finished normally | A job completed, or the app stopped cleanly |
| **1** | The app reported an error | Missing config, bad input, an exception |
| **125** | Docker itself refused | Wrong `docker run` option; the container was never created |
| **127** | Command not found | Typo in the command; the program isn't in the image |
| **137** | Killed with SIGKILL (128 + 9) | Out of memory (`OOMKilled=true`), `docker kill`, or a stop that timed out |
| **143** | Ended by SIGTERM (128 + 15) | `docker stop`, and the app didn't handle the signal itself |

> 💡 **128 + n** means "killed by signal number *n*". SIGKILL is 9, SIGTERM is 15.
>
> ⚠️ `docker stop` sends the image's **stop signal**: SIGTERM unless the image sets another. The Nginx
> image uses **SIGQUIT** (3) for a graceful shutdown, so a non-Nginx program stopped in it would end with
> **131** (128 + 3). That's why the signal demos below add `--stop-signal SIGTERM`.

### Your scenario

> 🎫 **Ticket OB-201 · from the SRE lead at Orbit Bazaar:** "Our runbook says *check the exit code*,
> but nobody on the team knows what the numbers mean. Produce each one **on purpose**, and write a
> cheat sheet from what you saw, not from the internet."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Move a container through every state: created, running, paused, exited, removed
- Watch the engine's live log with `docker events`
- Produce and recognise exit codes 0, 1, 125, 127, 137 and 143
- Read a container's evidence with `docker ps -a`, `docker logs` and `docker inspect`
- Diagnose a container stuck in a restart loop

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Session 1 done | You can run, stop, inspect and remove containers by name |
| Two terminals | Windows Terminal: **Ctrl+Shift+T** opens a second Ubuntu tab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0004 && cd ~/codekerdos/labs/0004
export IMG=nginx:1.30-alpine
export L="--label lab=0004"
docker rm -f $(docker ps -aq --filter label=lab=0004) 2>/dev/null; true
docker pull -q "$IMG"
```

**🔍 What the commands do:** `IMG` and `L` are shortcuts so commands stay short. Every container in
this lab gets the label `lab=0004`, so you can find (and clean up) exactly these containers. The
`docker rm` line clears a previous attempt.

> 💡 Opened a new terminal? Run Step 0 again: variables live only in the terminal that set them.

---

### ⭐ Step 1 — Open the Logbook (Terminal 2)

Open a **second** Ubuntu tab and run:

```bash
docker events --filter label=lab=0004 \
  --format '{{.Time}}  {{printf "%-9s" .Action}} {{.Actor.Attributes.name}}  {{index .Actor.Attributes "exitCode"}}'
```

Leave it running for the whole lab and glance at it after each command.

**🔍 What it does:** `docker events` streams everything the engine does (create, start, die, kill,
oom, destroy) the moment it happens. The filter keeps only this lab's containers. The number after a
`die` event is the exit code. (`.Time` prints seconds since 1970, which is fine for ordering.)

---

### ⭐ Step 2 — Walk Through Every State (Terminal 1)

Back in **Terminal 1**, run these **one line at a time** and watch Terminal 2:

```bash
docker create --name ob-life $L "$IMG"
docker ps -a --filter name=ob-life --format '{{.Names}}: {{.State}} | {{.Status}}'

docker start ob-life
docker pause ob-life
docker ps -a --filter name=ob-life --format '{{.Names}}: {{.State}} | {{.Status}}'

docker unpause ob-life
docker stop ob-life
docker ps -a --filter name=ob-life --format '{{.Names}}: {{.State}} | {{.Status}}'

docker start ob-life
docker kill ob-life
docker ps -a --filter name=ob-life --format '{{.Names}}: {{.State}} | {{.Status}}'

docker rm ob-life
```

**🔍 What each command does**

| Command | State after | What happens |
|---|---|---|
| `docker create` | `created` | Files and settings exist; **no process** yet |
| `docker start` | `running` | The main program starts |
| `docker pause` | `paused` | The program is frozen in place: it keeps its memory but gets no CPU |
| `docker unpause` | `running` | It continues exactly where it was |
| `docker stop` | `exited` | A polite stop signal, then a forced kill after 10 seconds if needed |
| `docker kill` | `exited` | Forced kill (SIGKILL) straight away: no chance to clean up |
| `docker rm` | (gone) | The container and its writable layer are deleted |

> 💡 `docker run` = `docker create` + `docker start` (plus a pull if the image is missing).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| States | Terminal 1 | `created`, then `paused`, then `exited` twice |
| Events | Terminal 2 | `create`, `start`, `pause`, `unpause`, `kill`, `die 0`, `stop`, `start`, `kill`, `die 137`, `destroy` |
| Two kinds of exit | `die` lines | After `stop`: **0** (Nginx handles the stop signal and exits cleanly). After `kill`: **137** |

---

### ⭐ Step 3 — Make Containers Exit Every Way

Each line fails (or succeeds) in one specific way. Run them in Terminal 1 and watch the `die` events
(the first line clears a previous attempt, so you can repeat this step safely):

```bash
docker rm -f ob-exit-0 ob-exit-1 ob-exit-127 ob-exit-137 ob-exit-143 2>/dev/null; true
docker run --name ob-exit-0   $L "$IMG" sh -c 'echo "nightly report finished"; exit 0'
docker run --name ob-exit-1   $L "$IMG" sh -c 'echo "ERROR: /config/app.yaml not found" >&2; exit 1'
docker run --name ob-exit-125 $L --memory banana "$IMG" true;       echo "docker returned: $?"
docker run --name ob-exit-127 $L "$IMG" ngnix -g 'daemon off;';     echo "docker returned: $?"
docker run --name ob-exit-137 $L --memory 64m --memory-swap 64m "$IMG" \
  sh -c 'dd if=/dev/zero of=/dev/null bs=200M count=1'
docker run -d --name ob-exit-143 $L --init --stop-signal SIGTERM "$IMG" sleep 3600
sleep 2; docker stop ob-exit-143
```

**🔍 What each line does**

| Container | What it imitates |
|---|---|
| `ob-exit-0` | A job that finishes its work |
| `ob-exit-1` | An app that can't find its config file and gives up |
| `ob-exit-125` | A typo in a `docker run` option (`banana` isn't a memory size) |
| `ob-exit-127` | A typo in the command (`ngnix` instead of `nginx`) |
| `ob-exit-137` | An app that needs 200 MB but may use only 64 MB, so the kernel kills it |
| `ob-exit-143` | A service stopped with `docker stop`. `--stop-signal SIGTERM` makes Docker send SIGTERM instead of this image's SIGQUIT; `--init` adds a tiny helper as process 1 that passes it on to `sleep` (more in Step 5) |

`echo "docker returned: $?"` prints the exit code of the `docker run` command itself.

---

### ⭐ Step 4 — Read the Evidence

```bash
docker ps -a --filter label=lab=0004 --format 'table {{.Names}}\t{{.State}}\t{{.Status}}'

for c in ob-exit-0 ob-exit-1 ob-exit-127 ob-exit-137 ob-exit-143; do
  docker inspect "$c" --format '{{.Name}}  exit={{.State.ExitCode}}  oom={{.State.OOMKilled}}  error={{.State.Error}}'
done

docker logs ob-exit-1
docker inspect ob-exit-137 --format '{{json .State}}' | python3 -m json.tool
```

**🔍 What you see**

- Stopped containers stay in `docker ps -a` **with their evidence** until someone removes them. Don't
  delete a crashed container before you've read it.
- `ob-exit-125` isn't listed at all: Docker rejected the command before creating anything.
- `ob-exit-127` is `created` but never ran; its `error=` field explains why.
- `{{json .State}}` prints the whole state: start and finish times, exit code, the OOM flag and any
  error. `python3 -m json.tool` makes it readable.

Now write your cheat sheet **from what you saw**. Keep every `|`: each row needs **three** cells filled in.

```bash
cat > ~/codekerdos/labs/0004/exit-codes.md <<'EOF'
| Code | Container | What you saw (state, logs, inspect) | What it means | First thing to check on call |
|---|---|---|---|---|
| 0   | ob-exit-0   | | | |
| 1   | ob-exit-1   | | | |
| 125 | ob-exit-125 | | | |
| 127 | ob-exit-127 | | | |
| 137 | ob-exit-137 | | | |
| 143 | ob-exit-143 | | | |
EOF
code ~/codekerdos/labs/0004/exit-codes.md
```

> No VS Code? Use `nano ~/codekerdos/labs/0004/exit-codes.md` (**Ctrl+O**, **Enter** to save, **Ctrl+X** to exit).

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>exit-codes.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0004/exit-codes.md <<'EOF'
| Code | Container | What you saw (state, logs, inspect) | What it means | First thing to check on call |
|---|---|---|---|---|
| 0   | ob-exit-0   | exited (0); logs: "nightly report finished" | The program finished its work normally | Nothing is wrong; confirm the job's output |
| 1   | ob-exit-1   | exited (1); logs: "ERROR: /config/app.yaml not found" | The app itself reported an error and gave up | docker logs: the app says what went wrong |
| 125 | ob-exit-125 | no container; docker run said invalid argument "banana"; docker returned 125 | Docker refused the run command, so no container was created | The docker run options (here --memory banana) |
| 127 | ob-exit-127 | created, never ran; error: executable file not found; docker returned 127 | The command doesn't exist in the image (typo ngnix) | The command and its spelling in docker inspect |
| 137 | ob-exit-137 | exited (137); OOMKilled=true | The kernel killed it (SIGKILL) for using more memory than its 64 MB limit | OOMKilled and the memory limit, then the app's memory use |
| 143 | ob-exit-143 | exited (143) less than a second after docker stop; OOMKilled=false | It was stopped by SIGTERM (128 + 15) and didn't handle the signal | Who or what ran docker stop (a deploy, a person) in the events |
EOF
awk -F'|' 'NR > 2 { print NF - 1 " separators: " $2 }' ~/codekerdos/labs/0004/exit-codes.md
```

Every row must show `6 separators`.

</details>

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| 0 and 1 | `exit=0` and `exit=1`; `docker logs ob-exit-1` shows the `ERROR` line |
| 125 | `invalid argument "banana"`, `docker returned: 125`, and **no** `ob-exit-125` container |
| 127 | `docker returned: 127`; state `created`; `error=` contains `executable file not found` |
| 137 | `exit=137 oom=true` |
| 143 | `exit=143 oom=false` |
| Cheat sheet | Every row of `exit-codes.md` filled in your own words |

Ticket OB-201 is done.

---

### 🚀 Step 5 — Graceful Stops: Why Some Containers Take 10 Seconds  ·  *stretch*

> 🎫 **Ticket OB-202 · from the orders team:** "Every deploy waits 10 seconds on our worker, and an
> order confirmation sometimes gets lost during the restart."

```bash
docker rm -f ob-sig-shell ob-sig-init ob-sig-trap 2>/dev/null; true
S="--stop-signal SIGTERM"
docker run -d --name ob-sig-shell $L $S "$IMG" sh -c 'while :; do sleep 1; done'
docker run -d --name ob-sig-init  $L $S --init "$IMG" sleep 3600
docker run -d --name ob-sig-trap  $L $S "$IMG" sh -c 'trap "echo finishing current order, then exiting; exit 0" TERM; while :; do sleep 1; done'
sleep 2
for c in ob-sig-shell ob-sig-init ob-sig-trap; do
  s=$(date +%s%N); docker stop "$c" >/dev/null; ms=$(( ($(date +%s%N) - s) / 1000000 ))
  echo "$c: stopped in ${ms} ms, exit code $(docker inspect "$c" --format '{{.State.ExitCode}}')"
done
docker logs ob-sig-trap
```

**🔍 What happened**

| Container | Result | Why |
|---|---|---|
| `ob-sig-shell` | ~10 000 ms, exit **137** | The shell is process 1, and Linux protects process 1 from signals it doesn't handle. `SIGTERM` is ignored, Docker waits 10 s, then kills it. Work in progress is lost |
| `ob-sig-init` | < 1 000 ms, exit **143** | `--init` puts a tiny helper (`tini`) in as process 1, which passes `SIGTERM` on to `sleep`, and `sleep` stops |
| `ob-sig-trap` | < 1 000 ms, exit **0** | The program **handles** `SIGTERM`: it finishes its work and exits cleanly. The best outcome |

Session 4 shows how to build images that stop cleanly by design.

✅ **Checkpoint:** three lines with roughly 10 000 / < 1 000 / < 1 000 ms, and exit codes 137 / 143 / 0.

---

## 🧪 Fix-it: "Is pricing-sync running or not?"  ·  ~5 min

> 🎫 **Incident OB-203:** "pricing-sync shows `Up` for a second, then not, then `Up` again. Is it
> running? Why does it keep doing that?"

```bash
docker run -d --name ob-pricing-sync $L --restart always "$IMG" \
  sh -c 'echo "pricing-sync: starting"; echo "FATAL: cannot open /config/pricing.yaml: No such file or directory" >&2; exit 1'
sleep 15
docker ps -a --filter name=ob-pricing-sync
```

Investigate with what you learned today (`docker ps -a`, `docker logs`, `docker inspect`, the events
terminal). Answer:

1. What state is it in, and how many times has it restarted?
2. Why does it fail? Quote the evidence.
3. Why does it keep coming back?
4. What should happen now, and what would the real fix be?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4</summary>

```bash
docker ps -a --filter name=ob-pricing-sync
docker inspect ob-pricing-sync --format 'restarts={{.RestartCount}} policy={{.HostConfig.RestartPolicy.Name}} exit={{.State.ExitCode}}'
docker logs ob-pricing-sync
```

1. **State:** `Restarting (1) … seconds ago`: it is **not** running. It starts, exits with code **1**, and
   is started again. The restart count (`restarts=`) keeps rising, for example 4–6 after 15 seconds.
2. **Why it fails:** the logs repeat, once per attempt:
   `FATAL: cannot open /config/pricing.yaml: No such file or directory`. The config file is missing, so
   the app exits with code 1.
3. **Why it keeps coming back:** `policy=always`: the restart policy starts it again after **every** exit.
   Docker waits a little longer after each failure, so it doesn't use 100% CPU, but it loops for ever.
4. **Now:** stop the loop with `docker rm -f ob-pricing-sync`: restarting can't create a missing file.
   **Real fix:** give the app its config file (mount `pricing.yaml` into `/config`, Session 5), then start
   it again.

</details>

```bash
cat > ~/codekerdos/labs/0004/incident.md <<'EOF'
Symptom: <what docker ps -a showed, with the restart count>
Cause:   <the evidence from the logs, and why it keeps restarting>
Fix:     <what you did now, and what the real fix is>
EOF
code ~/codekerdos/labs/0004/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0004/incident.md <<'EOF'
Symptom: docker ps -a shows ob-pricing-sync as "Restarting (1)", never Up for long; RestartCount kept rising (about 5 after 15 seconds); exit code 1
Cause:   docker logs repeats "FATAL: cannot open /config/pricing.yaml: No such file or directory": the config file is missing, so the app exits with code 1, and --restart always starts it again after every exit, which makes a crash loop
Fix:     stopped the loop with docker rm -f ob-pricing-sync (docker ps -a no longer lists it); the real fix is to provide /config/pricing.yaml (mount the config file, Session 5) and then start the container again
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0004/incident.md
```

The last command must print `3`. If your restart count was different, change the number in the
`Symptom` line to yours.

</details>

When you're done: `docker rm -f ob-pricing-sync`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- On-call engineers read **state, exit code, `OOMKilled`, restart count and logs** before touching
  anything. Restarting first destroys evidence.
- `docker events` (or its equivalent in a monitoring system) is how teams see crash loops and OOM
  kills **as they happen**, instead of hearing from customers.
- Exit **137 with `OOMKilled=true`** means "raise the memory limit or fix the leak", never "just
  restart it". Exit **1** means "read the app's logs".
- Apps must handle `SIGTERM`, or every deploy loses in-flight work and waits 10 seconds.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Leave the `ob-exit-*` containers in place (they're your evidence), then create and run `verify.sh`:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0004
cat > ~/codekerdos/labs/0004/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0004 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0004/verify-result.txt for submission.
set -u
LAB=0004; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_exit0()    { [ "$(ci ob-exit-0 '{{.State.ExitCode}}')" = 0 ] && [ "$(ci ob-exit-0 '{{.State.Status}}')" = exited ]; }
c_exit1()    { [ "$(ci ob-exit-1 '{{.State.ExitCode}}')" = 1 ] && docker logs ob-exit-1 2>&1 | grep -q 'ERROR'; }
c_exit125()  { ! docker inspect ob-exit-125; }
c_exit127()  { [ "$(ci ob-exit-127 '{{.State.ExitCode}}')" = 127 ] || ci ob-exit-127 '{{.State.Error}}' | grep -q 'executable file not found'; }
c_exit137()  { [ "$(ci ob-exit-137 '{{.State.ExitCode}}')" = 137 ] && [ "$(ci ob-exit-137 '{{.State.OOMKilled}}')" = true ]; }
c_exit143()  { [ "$(ci ob-exit-143 '{{.State.ExitCode}}')" = 143 ] && [ "$(ci ob-exit-143 '{{.HostConfig.Init}}')" = true ]; }
c_sheet()    { [ "$(grep -cE '^\| *(0|1|125|127|137|143) *\| *ob-exit-[0-9]+ *\|[^|]*[[:alnum:]][^|]*\|[^|]*[[:alnum:]][^|]*\|[^|]*[[:alnum:]]' "$DIR/exit-codes.md")" -eq 6 ]; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -eq 3 ]; }
c_loopgone() { ! docker inspect ob-pricing-sync; }
c_graceful() { [ "$(ci ob-sig-shell '{{.State.ExitCode}}')" = 137 ] && [ "$(ci ob-sig-init '{{.State.ExitCode}}')" = 143 ] && [ "$(ci ob-sig-trap '{{.State.ExitCode}}')" = 0 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "Exit 0: ob-exit-0 finished normally"             "Step 3, first line" c_exit0
check 10 core    "Exit 1: ob-exit-1 failed with an ERROR log"      "Step 3, second line" c_exit1
check 5  core    "Exit 125: no ob-exit-125 container exists"       "Step 3: Docker refuses before creating it" c_exit125
check 10 core    "Exit 127: ob-exit-127 command not found"         "Step 3: the ngnix typo is on purpose" c_exit127
check 15 core    "Exit 137: ob-exit-137 OOM-killed"                "Step 3: --memory 64m --memory-swap 64m and dd bs=200M" c_exit137
check 10 core    "Exit 143: ob-exit-143 stopped, with --init"      "Step 3: docker rm -f ob-exit-143, then the Step 3 line with --init --stop-signal SIGTERM, then docker stop" c_exit143
check 20 core    "exit-codes.md: six rows filled in"               "Step 4: keep every |; each row needs 3 filled cells: | 0 | ob-exit-0 | saw | means | check |" c_sheet
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 5  core    "Crash loop removed (ob-pricing-sync gone)"       "Fix-it: docker rm -f ob-pricing-sync" c_loopgone
check 10 stretch "Graceful stop: 137 / 143 / 0 measured"           "Step 5" c_graceful
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0004/verify.sh.tmp ~/codekerdos/labs/0004/verify.sh && chmod +x ~/codekerdos/labs/0004/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0004/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0004/verify.sh
```

| Check | Points |
|---|---|
| Six exit codes produced on purpose | 60 |
| `exit-codes.md` in your own words | 20 |
| Crash-loop incident written up and removed | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0004/verify-result.txt`
2. `~/codekerdos/labs/0004/exit-codes.md`
3. `~/codekerdos/labs/0004/incident.md`

<details>
<summary>💡 <b>Click to view</b> — hint: check before you submit</summary>

```bash
cd ~/codekerdos/labs/0004
cat exit-codes.md incident.md
tail -3 verify-result.txt
```

| Check | Why |
|---|---|
| Every cell of `exit-codes.md` holds **your** observation, not text copied from the Overview table | The trainer reads it; copied text is returned |
| `incident.md` quotes real evidence (the `FATAL` line, the restart count) | A cause without evidence is a guess |
| `verify-result.txt` says `Result: PASS` and was made **after** your last change | Run `verify.sh` again after editing any file |
| You haven't edited `verify-result.txt` | The proof code no longer matches if you do |

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Terminal 2 shows nothing | Events started after the containers, or the label is missing | Keep Terminal 2 running *before* each command; use `$L` in every `docker run` |
| `$L` or `$IMG` is empty: `invalid reference format` | New terminal; Step 0 not run | Run Step 0 again |
| `ob-exit-137` exits 0, `oom=false` | Very old kernel or WSL without memory cgroup support | `wsl --update` in PowerShell, then `wsl --shutdown` |
| `Conflict. The container name … is already in use` | You're repeating a step | `docker rm -f <name>`, then repeat |
| `docker pause` fails with `cgroup` errors | WSL using cgroup v1 without the freezer | `wsl --update`; check `docker info --format '{{.CgroupVersion}}'` shows `2` |
| `ob-sig-*` all stop quickly | You added `--init` to all three | Only `ob-sig-init` uses `--init` |
| Step 5 shows ~30 ms and exit `137` for all three, plus `Conflict` errors | Containers from an earlier attempt were still there, already stopped | Run the whole Step 5 block again: its first line removes them |
| `ob-exit-143` shows `Exited (137)` after a 10-second wait | It was started without `--init` | `docker rm -f ob-exit-143`, then run the Step 3 line exactly as written |
| `ob-exit-143` or `ob-sig-init` shows `Exited (131)` | `--stop-signal SIGTERM` is missing, so Docker sent Nginx's SIGQUIT (128 + 3) | `docker rm -f <name>`, then run the line again with `--stop-signal SIGTERM` |
| `exit-codes.md: six rows filled in` fails, but you wrote all six | A row lost one of its `|` separators, or a cell is empty | `cat ~/codekerdos/labs/0004/exit-codes.md`: every row must look like the example in Step 4, with 6 `|` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`, stop the events stream in Terminal 2 (**Ctrl+C**) and remove this lab's containers:

```bash
docker rm -f $(docker ps -aq --filter label=lab=0004) 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- States: `created → running ⇄ paused → exited → (removed)`. `run` = `create` + `start`.
- `docker ps -a`, `docker logs` and `docker inspect` keep the evidence. **Read before you restart.**
- **0** = OK · **1** = app error · **125** = Docker refused · **127** = command not found ·
  **137** = killed (check `OOMKilled`) · **143** = stopped by SIGTERM.
- `docker stop` sends the image's stop signal: SIGTERM by default, SIGQUIT for Nginx (exit 131 if unhandled).
- A restart policy can't fix a broken config. It only hides the error in a loop.
- Process 1 ignores signals it doesn't handle: use exec-form commands, `--init`, or handle `SIGTERM`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`docker events`](https://docs.docker.com/reference/cli/docker/system/events/) · [`docker inspect`](https://docs.docker.com/reference/cli/docker/inspect/) · [`docker logs`](https://docs.docker.com/reference/cli/docker/container/logs/)
- [`docker stop`](https://docs.docker.com/reference/cli/docker/container/stop/) · [`docker kill`](https://docs.docker.com/reference/cli/docker/container/kill/) · [`docker pause`](https://docs.docker.com/reference/cli/docker/container/pause/)
- [`docker run` exit status](https://docs.docker.com/reference/cli/docker/container/run/#exit-status) · [Specify an init process](https://docs.docker.com/reference/cli/docker/container/run/#init)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0005 — Restart Policies and Resource Limits](0005-restart-policies-limits.md)
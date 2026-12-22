# 0005 — Restart Policies and Resource Limits

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 2 · Lifecycle & Production Run | ⭐ Core 30 min · 🚀 Stretch 5 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, `docker stats`, `docker update` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Two things decide whether one bad container ruins a whole server:

| Question | Docker feature | Without it |
|---|---|---|
| Does the app come back after a crash or a server reboot? | **Restart policy** (`--restart`) | Someone must notice and start it by hand, often at night |
| Can one container use up all the memory or CPU? | **Resource limits** (`--memory`, `--cpus`, `--pids-limit`) | One leaking app can slow down or crash **every** app on the server |

### The four restart policies

| Policy | Restarts after a crash? | Starts again when Docker starts (e.g. reboot)? | After you `docker stop` it… |
|---|---|---|---|
| `no` (default) | ❌ | ❌ | stays stopped |
| `on-failure[:N]` | ✅ only if exit code ≠ 0, at most N times | ✅ if it was running | stays stopped |
| `always` | ✅ | ✅ | **comes back** at the next engine start |
| `unless-stopped` | ✅ | ✅ | stays stopped: **your decision is remembered** |

### How limits work

Limits are enforced by the Linux kernel's **cgroups**. A container that goes over its **memory** limit
is killed (exit **137**, `OOMKilled=true`). A container that wants more **CPU** than allowed is simply
slowed down. Nothing is killed.

### Your scenario

> 🎫 **Ticket OB-204 · from the platform lead:** "Last week a server rebooted for updates and the shop
> page stayed down for 40 minutes, because nobody had set a restart policy. The week before, a
> memory leak in one container froze the whole server. Learn how both protections behave, then fix
> the shop container."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Compare `no`, `on-failure`, `always` and `unless-stopped` with real crashes
- Prove what happens after a manual stop and an engine restart
- Set memory and CPU limits and watch them work with `docker stats`
- Change the limits and restart policy of a running container with `docker update`
- Explain why every production container needs both

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0004](0004-lifecycle-logs-exit-codes.md) done | You know exit codes 1 and 137 |
| `sudo` | Step 2 and the Fix-it restart Docker Engine |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0005 && cd ~/codekerdos/labs/0005
export IMG=nginx:1.30-alpine
export L="--label lab=0005"
docker rm -f $(docker ps -aq --filter label=lab=0005) 2>/dev/null; true
docker pull -q "$IMG"
```

---

### ⭐ Step 1 — Four Policies, Four Crashing Containers

Each container waits one second, then crashes with exit code 1, forever. The four commands are the same
except for the **name** and the **`--restart` policy**:

```bash
docker rm -f ob-crash-no ob-crash-on-failure ob-crash-always ob-crash-unless-stopped 2>/dev/null; true

docker run -d --name ob-crash-no             $L --restart no             "$IMG" sh -c 'sleep 1; exit 1'
docker run -d --name ob-crash-on-failure     $L --restart on-failure:3   "$IMG" sh -c 'sleep 1; exit 1'
docker run -d --name ob-crash-always         $L --restart always         "$IMG" sh -c 'sleep 1; exit 1'
docker run -d --name ob-crash-unless-stopped $L --restart unless-stopped "$IMG" sh -c 'sleep 1; exit 1'
```

Wait 25 seconds while they crash, then look at each one:

```bash
sleep 25
docker inspect ob-crash-no             --format 'policy={{.HostConfig.RestartPolicy.Name}}  restarts={{.RestartCount}}  status={{.State.Status}}'
docker inspect ob-crash-on-failure     --format 'policy={{.HostConfig.RestartPolicy.Name}}  restarts={{.RestartCount}}  status={{.State.Status}}'
docker inspect ob-crash-always         --format 'policy={{.HostConfig.RestartPolicy.Name}}  restarts={{.RestartCount}}  status={{.State.Status}}'
docker inspect ob-crash-unless-stopped --format 'policy={{.HostConfig.RestartPolicy.Name}}  restarts={{.RestartCount}}  status={{.State.Status}}'
```

| Part | Meaning |
|---|---|
| `docker rm -f … 2>/dev/null; true` | Removes old copies, so the step can be run again without `Conflict` errors |
| `--restart <policy>` | What Docker does when the container's main process ends |
| `sh -c 'sleep 1; exit 1'` | The "app": runs one second, then fails with exit code 1 |
| `{{.HostConfig.RestartPolicy.Name}}` | The policy the container was created with |
| `{{.RestartCount}}` | How many times Docker has restarted it so far |
| `{{.State.Status}}` | `running`, `restarting` or `exited` right now |

**🔍 What you see**

- `no`: crashed once and stayed down.
- `on-failure:3`: restarted exactly **3** times, then gave up. Good for jobs that might fail for a
  moment (a network blip) but shouldn't loop forever.
- `always` and `unless-stopped`: keep restarting. Docker waits a little longer after each failed
  attempt (100 ms, 200 ms, 400 ms, …) so a crash loop doesn't eat the CPU.

✅ **Checkpoint:**

| Container | Expected |
|---|---|
| `ob-crash-no` | `restarts=0 status=exited` |
| `ob-crash-on-failure` | `restarts=3 status=exited` |
| `ob-crash-always` / `ob-crash-unless-stopped` | `restarts=` several (about 5–9), `status=restarting` or `running` |

Remove the crash loops now (they've made their point):

```bash
docker rm -f ob-crash-no ob-crash-on-failure ob-crash-always ob-crash-unless-stopped
```

---

### ⭐ Step 2 — Manual Stop and Engine Restart: `always` vs `unless-stopped`

```bash
docker run -d --name ob-always $L --restart always         "$IMG"
docker run -d --name ob-unless $L --restart unless-stopped "$IMG"
docker stop ob-always ob-unless
docker ps -a --filter label=lab=0005 --format 'table {{.Names}}\t{{.Status}}'
```

Both are stopped, because you stopped them. Now simulate a server reboot by restarting Docker Engine:

```bash
sudo systemctl restart docker
sleep 3
docker ps -a --filter label=lab=0005 --format 'table {{.Names}}\t{{.Status}}'
```

**🔍 What happened:** when the engine starts, it starts every container whose policy says so.
`always` ignores the fact that **you** stopped it; `unless-stopped` remembers your decision.
Imagine stopping a container for maintenance and having it come back on its own after a reboot in
the middle of your work. That's why `unless-stopped` is the usual choice for services.

✅ **Checkpoint:**

| Container | Expected after the engine restart |
|---|---|
| `ob-always` | `Up … seconds` (it came back) |
| `ob-unless` | `Exited (0) …` (it stayed stopped) |

```bash
docker rm -f ob-always ob-unless
```

---

### ⭐ Step 3 — Memory Limit: The Kernel Says No

```bash
docker run --name ob-oom $L --memory 64m --memory-swap 64m "$IMG" \
  sh -c 'dd if=/dev/zero of=/dev/null bs=200M count=1'
echo "Exit code: $?"
docker inspect ob-oom --format 'OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}'
```

**🔍 What the flags do**

- `--memory 64m` is a hard limit of 64 MiB.
- `--memory-swap 64m` (the **same** value) means "no extra swap", so the limit is real. With a
  bigger value the container could push the extra out to slow disk swap instead.
- `dd … bs=200M` tries to hold 200 MiB in memory at once. The kernel's **OOM killer** (out of
  memory) ends it.

> 🤔 **What if there's no limit?** The leaking container grows until the **whole server** runs out of
> memory. Then the kernel kills processes to survive: maybe your database, maybe Docker itself.
> With a limit, only the greedy container dies, and its restart policy brings it back.

✅ **Checkpoint:** `Exit code: 137` and `OOMKilled=true ExitCode=137`

---

### ⭐ Step 4 — CPU Limit: Slowed Down, Not Killed

```bash
docker run -d --name ob-busy $L --cpus 0.5 "$IMG" sh -c 'while :; do :; done'
sleep 5
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}' ob-busy
```

**🔍 What it does:** `while :; do :; done` is an endless loop that would use a full CPU core.
`--cpus 0.5` caps it at **half** a core however hard it tries. `docker stats` shows live CPU, memory and
process counts; `--no-stream` prints once instead of refreshing.

✅ **Checkpoint:** `ob-busy` at about **50%** (anything from 40 to 55%).

---

### ⭐ Step 5 — Change Limits on a Running Container

You don't always have to recreate a container to change its limits:

```bash
docker update --cpus 0.25 ob-busy
sleep 5
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}' ob-busy
docker inspect ob-busy --format 'NanoCpus={{.HostConfig.NanoCpus}}'
docker rm -f ob-busy
```

**🔍 What it does:** `docker update` changes limits and the restart policy **while the container
runs**. `NanoCpus` is the CPU limit in billionths of a CPU: `250000000` = 0.25.

> 💡 `docker update` is great for an emergency. For the long term, put the setting into whatever
> creates the container (a script, a Compose file in Session 7), or the next deploy loses it.

✅ **Checkpoint:** about **25%**, and `NanoCpus=250000000`

---

### 🚀 Step 6 — Process Limit: Stop a Fork Bomb  ·  *stretch*

A bug (or an attacker) that starts processes in a loop can exhaust the whole server. `--pids-limit`
caps the number of processes in a container:

```bash
docker run --rm --name ob-forks $L --pids-limit 20 "$IMG" \
  sh -c 'for i in $(seq 40); do sleep 30 & done; wait' 2>&1 | tail -2
docker run -d --name ob-pids $L --pids-limit 50 "$IMG"
docker inspect ob-pids --format 'PidsLimit={{.HostConfig.PidsLimit}}'
```

✅ **Checkpoint:** `can't fork: Resource temporarily unavailable`, then `PidsLimit=50`. Leave `ob-pids`
for `verify.sh` (running or stopped: the Fix-it's engine restart stops it, and that's fine).

---

## 🧪 Fix-it: The Shop Didn't Come Back After the Reboot  ·  ~7 min

> 🎫 **Incident OB-205:** "After last night's maintenance reboot, `ob-shop` was down until a customer
> complained. Also, it has no limits at all. Fix it **without recreating it**, and prove it survives
> a reboot."

Create the problem:

```bash
docker run -d --name ob-shop $L -p 8080:80 "$IMG"
```

1. Prove the problem: what restart policy and limits does `ob-shop` have now?
2. Fix it **in place**: restart policy `unless-stopped`, memory **128 MiB with no extra swap**, CPU
   **0.5**.
3. Prove the fix: restart Docker Engine and show `ob-shop` comes back by itself and still answers
   on port 8080.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. Policy and limits before the fix:
   ```bash
   docker inspect ob-shop --format 'Restart={{.HostConfig.RestartPolicy.Name}} Memory={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}}'
   ```
   It prints `Restart=no Memory=0 NanoCpus=0`: no restart policy, and `0` means **no limit**.
2. Fix it in place (no recreate):
   ```bash
   docker update --restart unless-stopped --memory 128m --memory-swap 128m --cpus 0.5 ob-shop
   docker inspect ob-shop --format 'Restart={{.HostConfig.RestartPolicy.Name}} Memory={{.HostConfig.Memory}} Swap={{.HostConfig.MemorySwap}} NanoCpus={{.HostConfig.NanoCpus}}'
   ```
   It prints `Restart=unless-stopped Memory=134217728 Swap=134217728 NanoCpus=500000000`.
3. Prove it survives an Engine restart:
   ```bash
   sudo systemctl restart docker
   sleep 3; docker ps --filter name=ob-shop; curl -sI http://localhost:8080 | head -1
   ```
   `ob-shop` is `Up` again on its own, and `curl` prints `HTTP/1.1 200 OK`.

</details>

```bash
cat > ~/codekerdos/labs/0005/incident.md <<'EOF'
Symptom: <what you found: policy and limits before the fix>
Cause:   <why it stayed down after the reboot, and why no limits is dangerous>
Fix:     <the command you ran, and how you proved it survives a restart>
EOF
code ~/codekerdos/labs/0005/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0005/incident.md <<'EOF'
Symptom: ob-shop had Restart=no, Memory=0 and NanoCpus=0: it stayed down after the reboot and had no memory or CPU limit
Cause:   with restart policy "no" Docker never starts a container again after the Engine restarts; with no limits one leaking or busy container can eat all the host's memory and CPU
Fix:     docker update --restart unless-stopped --memory 128m --memory-swap 128m --cpus 0.5 ob-shop; after sudo systemctl restart docker, ob-shop came back Up by itself and curl -sI http://localhost:8080 returned HTTP/1.1 200 OK
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0005/incident.md
```

The last command must print `3`.

</details>

Leave `ob-shop` running for `verify.sh`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Every** long-running service gets `--restart unless-stopped` (or the orchestrator's equivalent).
  One-off jobs get `on-failure:N` or no policy.
- **Every** container gets a memory limit with no extra swap, a CPU limit and a process limit. Teams
  measure normal use with `docker stats` and set the limit with headroom (often 1.5–2×).
- An OOM kill (137, `OOMKilled=true`) is an **alert**, not something to hide by raising limits
  blindly: either the limit is too low or the app leaks.
- Changes made with `docker update` are written back into the deploy scripts or Compose files the
  same day.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep `ob-oom`, `ob-shop` (and `ob-pids` if you did Step 6), then create and run `verify.sh`:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0005
cat > ~/codekerdos/labs/0005/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0005 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0005/verify-result.txt for submission.
set -u
LAB=0005; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_oom()      { [ "$(ci ob-oom '{{.State.OOMKilled}}')" = true ] && [ "$(ci ob-oom '{{.State.ExitCode}}')" = 137 ]; }
c_running()  { [ "$(ci ob-shop '{{.State.Status}}')" = running ]; }
c_policy()   { [ "$(ci ob-shop '{{.HostConfig.RestartPolicy.Name}}')" = unless-stopped ]; }
c_memory()   { [ "$(ci ob-shop '{{.HostConfig.Memory}}')" = 134217728 ] && [ "$(ci ob-shop '{{.HostConfig.MemorySwap}}')" = 134217728 ]; }
c_cpu()      { [ "$(ci ob-shop '{{.HostConfig.NanoCpus}}')" = 500000000 ]; }
c_http()     { curl -fsS --max-time 5 -o /dev/null http://localhost:8080; }
c_survived() { local c s; c=$(date -d "$(ci ob-shop '{{.Created}}')" +%s) && s=$(date -d "$(ci ob-shop '{{.State.StartedAt}}')" +%s) && [ $((s - c)) -gt 5 ]; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -eq 3 ]; }
c_noloops()  { [ -z "$(docker ps -aq --filter name='^ob-crash-')" ] && [ -z "$(docker ps -aq --filter name='^ob-busy$')" ]; }
c_pids()     { [ "$(ci ob-pids '{{.HostConfig.PidsLimit}}')" = 50 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "ob-oom was OOM-killed (137)"                     "Step 3" c_oom
check 15 core    "ob-shop is running"                              "Fix-it: docker start ob-shop" c_running
check 15 core    "ob-shop restart policy is unless-stopped"        "Fix-it: docker update --restart unless-stopped ob-shop" c_policy
check 15 core    "ob-shop memory 128 MiB, no extra swap"           "Fix-it: --memory 128m --memory-swap 128m" c_memory
check 10 core    "ob-shop CPU limit 0.5"                           "Fix-it: --cpus 0.5" c_cpu
check 5  core    "ob-shop answers on http://localhost:8080"        "It was created with -p 8080:80" c_http
check 10 core    "ob-shop was restarted by the engine (proof)"     "Fix-it step 3: sudo systemctl restart docker" c_survived
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 5  core    "Crash loops and ob-busy removed"                 "Steps 1 and 5: docker rm -f …" c_noloops
check 10 stretch "ob-pids has a process limit of 50"               "Step 6" c_pids
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0005/verify.sh.tmp ~/codekerdos/labs/0005/verify.sh && chmod +x ~/codekerdos/labs/0005/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0005/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0005/verify.sh
```

| Check | Points |
|---|---|
| OOM kill produced | 10 |
| `ob-shop` running, `unless-stopped`, 128 MiB, 0.5 CPU, answering | 60 |
| Restarted by the engine · `incident.md` · no leftovers | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

> The "restarted by the engine" check compares when `ob-shop` was **created** with when it last
> **started**. It passes only if you really restarted Docker after creating it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0005/verify-result.txt`
2. `~/codekerdos/labs/0005/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ob-crash-on-failure` shows `restarts=2` | You checked too early | Wait 10 more seconds and inspect again |
| After `systemctl restart docker`, `docker ps` errors for a moment | The engine is still starting | Wait 3–5 seconds and retry |
| `ob-oom` exits 0 | Memory cgroup not available (very old WSL) | `wsl --update`, then `wsl --shutdown` |
| `docker stats` shows 100% for `ob-busy` | `--cpus` missing or misspelled | `docker inspect ob-busy --format '{{.HostConfig.NanoCpus}}'` must not be `0` |
| `Memory limit should be smaller than already set memoryswap limit` | `docker update --memory` alone, smaller than the old swap value | Always set `--memory` and `--memory-swap` together |
| `Bind for 0.0.0.0:8080 failed` | A container from lab 0003 still uses 8080 | `docker ps --filter publish=8080`, then `docker rm -f` it |
| After `sudo systemctl restart docker`, `ob-always` / `ob-shop` still shows `Up … minutes` (not restarted) | `live-restore` is on in `/etc/docker/daemon.json`: containers keep running through an engine restart | `docker info --format '{{.LiveRestoreEnabled}}'` prints `true`: remove the `live-restore` line, `sudo systemctl restart docker`, then repeat the step |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f $(docker ps -aq --filter label=lab=0005) 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Restart policies: `no`, `on-failure[:N]`, `always`, `unless-stopped`. Services use
  **`unless-stopped`**: it survives crashes and reboots but respects a manual stop.
- Memory over the limit = **killed** (137, `OOMKilled=true`). CPU over the limit = **slowed down**.
- Set `--memory` and `--memory-swap` to the same value for a real limit.
- `--pids-limit` stops runaway process creation.
- `docker update` changes limits and policy live, but write the change back into your deploy files.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Start containers automatically (restart policies)](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [`docker update`](https://docs.docker.com/reference/cli/docker/container/update/) · [`docker stats`](https://docs.docker.com/reference/cli/docker/container/stats/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0006 — The Production `docker run`](0006-production-docker-run.md)
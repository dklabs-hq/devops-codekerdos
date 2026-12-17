# 0017 — Host and None Networks

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 6 · Networking | ⭐ Core 20 min · 🚀 Stretch 5 min | 🟢 Free | Docker Engine 29, `alpine:3.24` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Bridge networks are the right default. Two special network modes exist for special cases:

| Mode | What the container gets | Good for | The price |
|---|---|---|---|
| **`host`** | The host's own network: same IPs, same ports, no separation | Very high network throughput, or tools that must see the host's network (monitoring agents) | **No isolation**; port clashes with the host and other containers; `-p` is ignored |
| **`none`** | Only a loopback interface (`lo`): no network at all | Jobs that must **not** talk to anything: processing secrets, converting files, untrusted code | Can't download, can't call APIs |

![Host mode shares the host's network stack so a server on port 8090 is reachable directly with no -p; none mode leaves the container with only the loopback interface; bridge mode gives each container its own IP behind the host](images/0017-host-none.svg)

### Your scenario

> 🎫 **Ticket OB-603 · from the security team:** "Two requests. The monitoring agent needs to see the
> server's real network interfaces. And the job that checksums our nightly payment files must have **no
> network access at all**, so even a compromised job can't send the files anywhere. Show us both, and
> when **not** to use host mode."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run a container on the `host` network and reach it without `-p`
- Explain why `-p` is ignored and ports can clash in host mode
- Run a job with `--network none` and prove it can't reach anything
- Choose between bridge, host and none for a given workload

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0016](0016-bridge-networks-dns.md) done | You know user-defined bridges |
| Port 8090 free on Ubuntu | `ss -ltn 'sport = :8090'` shows only the header |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0017/payments && cd ~/codekerdos/labs/0017
docker rm -f ob-hostweb ob-hostweb-2 ob-hostweb-bridge ob-agent 2>/dev/null; true
docker pull -q alpine:3.24
for i in 1 2 3; do head -c 2000 /dev/urandom > ~/codekerdos/labs/0017/payments/batch-$i.dat; done
ls -l ~/codekerdos/labs/0017/payments
```

---

### ⭐ Step 1 — Host Mode: No Separation, No `-p`

```bash
docker run -d --name ob-hostweb --network host alpine:3.24 \
  sh -c 'mkdir -p /www && echo "Orbit Bazaar status: OK (host network)" > /www/index.html && httpd -f -p 8090 -h /www'
sleep 1
curl -s http://localhost:8090
ss -ltn 'sport = :8090'
docker exec ob-hostweb hostname
hostname
docker exec ob-hostweb ip -4 addr show eth0 2>/dev/null | grep inet
ip -4 addr show eth0 | grep inet
```

**🔍 What you see:** the server answers on port 8090 **without any `-p`**: it's listening directly on the
host. The container has the **same hostname** and the **same IP addresses** as your Ubuntu. There's no
virtual network in between, which is fast, and also means no isolation at all.

✅ **Checkpoint:** the status line from `curl`, a `LISTEN … :8090` line from `ss`, identical hostnames and
identical `eth0` addresses.

---

### ⭐ Step 2 — `-p` Is Ignored in Host Mode

```bash
docker run --rm --network host -p 9999:80 alpine:3.24 true
```

✅ **Checkpoint:** `WARNING: Published ports are discarded when using host network mode`. In host mode the
app's own port **is** the host port; you can't remap it.

---

### ⭐ Step 3 — None Mode: a Job With No Network

```bash
docker run --rm --network none alpine:3.24 ip addr
docker run --rm --network none alpine:3.24 wget -T 3 -qO- http://example.com; echo "exit: $?"

docker run --rm --name ob-checksum --network none --read-only \
  -v ~/codekerdos/labs/0017/payments:/data:ro alpine:3.24 \
  sh -c 'cd /data && sha256sum *.dat' | tee ~/codekerdos/labs/0017/payments.sha256
```

**🔍 What it shows:** only `lo` (127.0.0.1) exists, so the container can't resolve or reach anything. The
checksum job still works, because it needs only its input files. Even if the job's code were malicious,
it has **no way out**: no network, read-only input, read-only root.

✅ **Checkpoint:** only an `lo` interface; `wget: bad address 'example.com'` with a non-zero exit; three
checksum lines in `payments.sha256`.

---

### ⭐ Step 4 — Which Mode When?

| Workload | Mode | Why |
|---|---|---|
| Web app, API, database | **user-defined bridge** | Isolation, DNS by name, publish only what's needed |
| Monitoring agent that reads host network stats (node-exporter, Session 16) | **host** | Must see the host's real interfaces |
| Extremely high-throughput network appliance | host (after measuring!) | Skips the bridge's NAT |
| File conversion, checksums, report rendering, untrusted code | **none** | Nothing to leak through |

Ticket OB-603 is done. Keep `ob-hostweb` running for `verify.sh`.

---

### 🚀 Step 5 — A Host-Mode Agent Sees Everything  ·  *stretch*

```bash
docker run -d --name ob-agent --network host alpine:3.24 sleep infinity
docker exec ob-agent sh -c 'ss -ltn 2>/dev/null || netstat -ltn' | head -10
docker exec ob-agent cat /proc/net/dev | head -6
```

**🔍 What it means:** the agent sees **every** listening port and every interface on the host, including
other teams' services. That's exactly what a monitoring agent needs, and exactly why an ordinary app
should never get host networking.

---

## 🧪 Fix-it: Two Host-Mode Copies Collide  ·  ~5 min

> 🎫 **Incident OB-604:** "We started a second status page for the canary with the same command, and it
> keeps dying. `docker ps -a` says Exited."

```bash
docker run -d --name ob-hostweb-2 --network host alpine:3.24 \
  sh -c 'mkdir -p /www && echo "canary" > /www/index.html && httpd -f -p 8090 -h /www'
sleep 2
docker ps -a --filter name=ob-hostweb-2 --format '{{.Names}}: {{.Status}}'
docker logs ob-hostweb-2
```

1. What does the log say, and why does it happen in host mode?
2. Run the canary instead as **`ob-hostweb-bridge`** on a **bridge** network, reachable from the host on
   **port 8091**, and prove both pages answer.
3. Remove the failed `ob-hostweb-2`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `docker ps -a` shows `Exited (1)`, and the log says `httpd: bind: Address in use`. In host mode a
   container uses the **host's** network directly, so both copies try to listen on the host's port 8090, and
   only one can.
2. and 3. Remove the failed copy and run the canary on a bridge with its own published port:
   ```bash
   docker rm ob-hostweb-2
   docker run -d --name ob-hostweb-bridge -p 8091:8090 alpine:3.24 \
     sh -c 'mkdir -p /www && echo "canary" > /www/index.html && httpd -f -p 8090 -h /www'
   sleep 2
   curl -s http://localhost:8090; curl -s http://localhost:8091
   ```
   The first `curl` prints the host-network page, the second prints `canary`.

</details>

```bash
cat > ~/codekerdos/labs/0017/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0017/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0017/incident.md <<'EOF'
Symptom: ob-hostweb-2 kept dying: docker ps -a showed Exited and its log said "httpd: bind: Address in use"
Cause:   with --network host both containers share the host's network, so the second httpd tried to listen on the host's port 8090, which ob-hostweb already used
Fix:     removed ob-hostweb-2 and ran the canary as ob-hostweb-bridge on a bridge network with -p 8091:8090; curl localhost:8090 and localhost:8091 both answer (8091 prints canary)
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0017/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- `host` networking is an **exception** that needs a reason (usually monitoring agents), written down and
  reviewed. It's also unavailable or behaves differently on Docker Desktop for Mac/Windows.
- Jobs that handle sensitive files without needing the network run with `--network none`, read-only.
- Everything else uses user-defined bridges, publishing only the entry point.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0017
cat > ~/codekerdos/labs/0017/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0017 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0017/verify-result.txt for submission.
set -u
LAB=0017; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_hostmode() { [ "$(ci ob-hostweb '{{.HostConfig.NetworkMode}}')" = host ] && [ "$(ci ob-hostweb '{{.State.Status}}')" = running ]; }
c_hosthttp() { curl -fsS --max-time 3 http://localhost:8090 | grep -q 'host network'; }
c_noports()  { [ "$(ci ob-hostweb '{{len .HostConfig.PortBindings}}')" = 0 ]; }
c_sums()     { [ "$(grep -c 'batch-[123].dat' "$DIR/payments.sha256")" -eq 3 ] && ( cd "$DIR/payments" && sha256sum -c --quiet ../payments.sha256 ); }
c_none()     { ! docker run --rm --network none alpine:3.24 wget -T 2 -qO- http://example.com; }
c_bridge()   { [ "$(ci ob-hostweb-bridge '{{.HostConfig.NetworkMode}}')" != host ] && curl -fsS --max-time 3 http://localhost:8091 | grep -q canary; }
c_failgone() { ! docker inspect ob-hostweb-2; }
c_agent()    { [ "$(ci ob-agent '{{.HostConfig.NetworkMode}}')" = host ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 15 core    "ob-hostweb runs in host network mode"           "Step 1: --network host" c_hostmode
check 15 core    "Reachable on :8090 without -p"                  "Step 1" c_hosthttp
check 5  core    "No published ports on the host-mode container" "Host mode ignores -p" c_noports
check 15 core    "Checksums made by a network-less job"           "Step 3: --network none … sha256sum" c_sums
check 10 core    "--network none really has no network"           "Step 3" c_none
check 15 core    "Fix-it: canary on a bridge, port 8091"          "Fix-it: -p 8091:8090 without --network host" c_bridge
check 5  core    "Failed ob-hostweb-2 removed"                    "Fix-it: docker rm ob-hostweb-2" c_failgone
check 20 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 5  stretch "Host-mode monitoring agent explored"            "Step 5" c_agent
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0017/verify.sh.tmp ~/codekerdos/labs/0017/verify.sh && chmod +x ~/codekerdos/labs/0017/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0017/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0017/verify.sh
```

| Check | Points |
|---|---|
| Host mode: running, reachable, no `-p` | 35 |
| None mode: checksums, really offline | 25 |
| Fix-it · `incident.md` | 40 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect to localhost port 8090` | `ob-hostweb` exited (port already used by something else) | `docker logs ob-hostweb`; `ss -ltnp 'sport = :8090'` |
| Host-mode page works in Ubuntu but not in the Windows browser | WSL forwards only some listeners automatically | Use `curl` inside Ubuntu for this lab, or restart WSL |
| `ip: command not found` inside the container | Very minimal image | `alpine:3.24` has `ip`; use it |
| `sha256sum: can't open` | Wrong mount path | `-v ~/codekerdos/labs/0017/payments:/data:ro` and `cd /data` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-hostweb ob-hostweb-2 ob-hostweb-bridge ob-agent 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `host`: the container uses the host's network directly. Fast, but **no isolation**, `-p` is ignored and
  ports can clash.
- `none`: only loopback. Perfect for jobs that must not talk to anything.
- User-defined bridges stay the default for apps; host and none are deliberate exceptions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Host network driver](https://docs.docker.com/engine/network/drivers/host/) · [None network driver](https://docs.docker.com/engine/network/drivers/none/)
- [Networking overview](https://docs.docker.com/engine/network/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0018 — A Multi-Tier Network the Database Can't Leave](0018-multi-tier-network.md)

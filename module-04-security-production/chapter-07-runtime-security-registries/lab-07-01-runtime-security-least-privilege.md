# Lab 07-01 — Runtime Security: Least-Privilege Containers

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 4 · Security & Production | 7 · Runtime Security & Registries | L13 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, Compose, `python:3.13-slim`, `docker:cli`, `nginxinc/nginx-unprivileged`, docker-bench-security |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: the pen-test report

An external penetration test of Orbit Bazaar's staging host found that an attacker who breaks into one
container could take over the whole server: one container ran with `--privileged`, a monitoring agent
had the Docker socket mounted, and every app container ran as root with Docker's default privileges.
Images were hardened in Chapter 3 — now the **runtime** must be too.

| Building security | Container runtime | What it means |
|---|---|---|
| A staff badge that opens only the rooms your job needs | **Capabilities** (`--cap-drop ALL`, `--cap-add …`) | Root's powers split into ~40 pieces; give only the ones needed |
| A guard who refuses to let a visitor borrow a manager's badge | **`no-new-privileges`** | Programs cannot gain privileges through setuid binaries |
| A list of things nobody may do in this building, whatever their badge | **seccomp profile** | Dangerous kernel calls blocked for everyone in the container |
| A master key to every door, including the server room | **`--privileged`** | All capabilities, all host devices, no seccomp — no isolation left |
| Leaving the building's control-room key in a visitor's pocket | **Mounting `/var/run/docker.sock`** | Whoever holds it controls Docker — and therefore the host |
| A visitor badge that only *looks* like a staff badge | **User namespaces / rootless** | "root" inside maps to an unprivileged user outside |

![Layers of runtime protection: a container process running as a non-root user, with capabilities dropped, no-new-privileges, the default seccomp profile, a read-only root filesystem and resource limits; and the two doors that bypass everything — --privileged and the Docker socket](images/lab-07-01-runtime-layers.svg)

> **🤔 Quick check — the image already runs as a non-root user. Why drop capabilities too?**
>
> Defence in depth. A bug can let an attacker run code as root inside (a setuid binary, a misconfigured
> image, a compose `user: root`). With no capabilities and `no-new-privileges`, "root" inside the
> container still cannot change file ownership, reconfigure networking or load anything into the kernel.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-07-01` |
| Demo images | `ob/suid-demo:1` (Part C) |
| Stack | project `orbit-bazaar-prod` with `compose.secure.yaml`, storefront `1.3.0` on port **9080** |
| Reports | `capabilities.md`, `audit-before.txt`, `audit-after.txt`, `bench.txt` |

### Your Scenario

You own the response to the pen-test at ***Orbit Bazaar*** (a fictional company). You will reproduce each
finding, understand exactly what root in a container can and cannot do, and ship a hardened runtime for
the whole stack — checked by an audit script and the CIS Docker Benchmark.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read a container's capabilities and remove the ones it does not need
- Explain the default seccomp profile and show a system call it blocks
- Demonstrate why `--privileged` and the Docker socket break isolation, and audit a host for them
- Block setuid privilege escalation with `no-new-privileges`
- Run the Orbit Bazaar stack least-privilege with a Compose security overlay
- Run the CIS Docker Benchmark (docker-bench-security) and read its findings

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Chapter 6 completed: `~/labs/orbit-bazaar` with `compose.yaml`, `compose.prod.yaml`, `prod.env`, secrets
- `ob-registry` running; Git installed (`git --version`)

```bash
cd ~/labs/orbit-bazaar && ls compose.yaml compose.prod.yaml prod.env secrets/
docker start ob-registry >/dev/null 2>&1; curl -s http://localhost:5000/v2/ && echo "registry OK"
id -u; git --version
```

✅ **Checkpoint:** the files exist, `registry OK`, your user ID (usually `1000`) and a Git version.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Part A/B  throwaway containers: default · --cap-drop ALL · --cap-add NET_ADMIN · --privileged · docker.sock
Part C    ob/suid-demo:1  (python with a setuid copy) — with and without no-new-privileges
Part D    orbit-bazaar-prod = compose.yaml + compose.prod.yaml + compose.secure.yaml
            catalog-api      user ${HOST_UID} · cap_drop ALL · no-new-privileges · read-only
            orders-api       user 10001       · cap_drop ALL · no-new-privileges · read-only
            notifier-worker  user node        · cap_drop ALL · no-new-privileges · read-only
            storefront 1.3.0 nginx-unprivileged on 8080 · cap_drop ALL · no-new-privileges · read-only   → 127.0.0.1:9080
            postgres, redis  no-new-privileges
          audit-containers.sh (before/after)   ·   docker-bench-security (CIS)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

### Step 0 — Variables and a Capability Decoder

```bash
export WORK=~/labs/lab-07-01
export APP=~/labs/orbit-bazaar
export IMG=nginx:1.28-alpine
mkdir -p "$WORK" && cd "$WORK"
cat > "$WORK/capdecode.py" <<'EOF'
import sys
NAMES = ["CHOWN","DAC_OVERRIDE","DAC_READ_SEARCH","FOWNER","FSETID","KILL","SETGID","SETUID","SETPCAP",
 "LINUX_IMMUTABLE","NET_BIND_SERVICE","NET_BROADCAST","NET_ADMIN","NET_RAW","IPC_LOCK","IPC_OWNER","SYS_MODULE",
 "SYS_RAWIO","SYS_CHROOT","SYS_PTRACE","SYS_PACCT","SYS_ADMIN","SYS_BOOT","SYS_NICE","SYS_RESOURCE","SYS_TIME",
 "SYS_TTY_CONFIG","MKNOD","LEASE","AUDIT_WRITE","AUDIT_CONTROL","SETFCAP","MAC_OVERRIDE","MAC_ADMIN","SYSLOG",
 "WAKE_ALARM","BLOCK_SUSPEND","AUDIT_READ","PERFMON","BPF","CHECKPOINT_RESTORE"]
v = int(sys.argv[1], 16)
caps = [n for i, n in enumerate(NAMES) if v >> i & 1]
print(f"{len(caps)} capabilities: {', '.join(caps) if caps else '(none)'}")
EOF
echo "ok"
```

**🔍 What the script does:** the kernel shows a process's effective capabilities as a hex bitmask
(`CapEff` in `/proc/<pid>/status`); each bit is one capability. `capdecode.py` turns the mask into names.

---

## Part A — What "root in a container" Really Means  ·  ~20 min

> 🎫 **Ticket DKR-701 · from the security team:** "The pen-testers say 'the app runs as root, so it can
> do anything'. Is that true inside a container? Show us exactly what it can and cannot do."

### Step 1 — Default Capabilities vs None

```bash
D=$(docker run --rm "$IMG" sh -c "grep CapEff /proc/self/status | cut -f2")
N=$(docker run --rm --cap-drop ALL "$IMG" sh -c "grep CapEff /proc/self/status | cut -f2")
echo "default: $D → $(python3 capdecode.py "$D")"
echo "drop ALL: $N → $(python3 capdecode.py "$N")"

docker run --rm "$IMG" sh -c 'touch /tmp/f && chown 65534 /tmp/f && echo "default: chown allowed"'
docker run --rm --cap-drop ALL "$IMG" sh -c 'touch /tmp/f && chown 65534 /tmp/f || echo "drop ALL: chown denied"'
docker run --rm "$IMG" sh -c 'ip link set lo mtu 1400 2>/dev/null && echo "changed MTU" || echo "default: network config denied (no NET_ADMIN)"'
docker run --rm --cap-add NET_ADMIN "$IMG" sh -c 'ip link set lo mtu 1400 && echo "with NET_ADMIN: network config allowed"'
```

### Step 2 — The Default seccomp Profile

```bash
docker info --format '{{.SecurityOptions}}'
docker run --rm "$IMG" unshare -r id 2>&1 | head -1
docker run --rm --security-opt seccomp=unconfined "$IMG" unshare -r id 2>&1 | head -1
```

**🔍 What the commands do**

- Docker gives containers a **reduced** set of 14 capabilities by default — enough for typical
  start-up scripts (`CHOWN`, `SETUID`, `NET_BIND_SERVICE`…), and **without** the dangerous ones
  (`SYS_ADMIN`, `NET_ADMIN`, `SYS_MODULE`, `SYS_PTRACE`…). "Root" in a container is already less than
  root on the host — and `--cap-drop ALL` makes it far less.
- `--cap-add` grants one specific power: `NET_ADMIN` lets a process reconfigure networking.
- **seccomp** filters system calls. The built-in profile blocks about 40+ risky ones; `unshare`
  (creating new namespaces — a common container-escape step) is refused. `seccomp=unconfined` turns the
  filter off: never do that in production.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Default set | Step 1 | `00000000a80425fb → 14 capabilities: CHOWN, DAC_OVERRIDE, FOWNER, FSETID, KILL, SETGID, SETUID, SETPCAP, NET_BIND_SERVICE, NET_RAW, SYS_CHROOT, MKNOD, AUDIT_WRITE, SETFCAP` |
| None | Step 1 | `0000000000000000 → 0 capabilities` |
| Behaviour | Step 1 | `default: chown allowed`, `drop ALL: chown denied`, `network config denied`, then `allowed` with `NET_ADMIN` |
| seccomp | Step 2 | `name=seccomp,profile=builtin`; `unshare … Operation not permitted`; unconfined prints `uid=0(root)` |

Record what each capability you saw is for in `capabilities.md`. Ticket DKR-701 is done.

---

## Part B — The Two Doors to the Host  ·  ~20 min

> 🎫 **Ticket DKR-702 · from the security team:** "Finding 1: a `--privileged` container. Finding 2: a
> monitoring agent with `/var/run/docker.sock`. Show us why each is a full host compromise, then give us
> a script that finds them."

### Step 3 — `--privileged`

```bash
docker run --rm --privileged "$IMG" sh -c 'echo "CapEff: $(grep CapEff /proc/self/status | cut -f2)"; echo "devices: $(ls /dev | wc -l)"; ls /dev | grep -E "^(sd|vd|nvme)" | head -3'
docker run --rm "$IMG" sh -c 'echo "normal devices: $(ls /dev | wc -l)"'
```

### Step 4 — The Docker Socket

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock docker:cli \
  docker run --rm -v /etc:/host-etc:ro "$IMG" head -2 /host-etc/os-release
```

### Step 5 — Audit a Host for Both

<details>
<summary>👉 <b>Click to view</b> — create <code>audit-containers.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/audit-containers.sh" <<'AUDIT_SH'
#!/usr/bin/env bash
# Lists runtime risks of every running container. Exit 1 if any HIGH finding.
set -u
HIGH=0
printf '%-34s %-6s %s\n' CONTAINER LEVEL FINDING
for id in $(docker ps -q); do
  n=$(docker inspect --format '{{.Name}}' "$id" | cut -c2-)
  r() { printf '%-34s %-6s %s\n' "$n" "$1" "$2"; [ "$1" = HIGH ] && HIGH=1; }
  [ "$(docker inspect --format '{{.HostConfig.Privileged}}' "$id")" = "true" ] && r HIGH "runs --privileged"
  docker inspect --format '{{range .Mounts}}{{.Source}} {{end}}' "$id" | grep -q 'docker.sock' && r HIGH "mounts the Docker socket"
  [ "$(docker inspect --format '{{.HostConfig.NetworkMode}}' "$id")" = "host" ] && r HIGH "uses the host network"
  [ "$(docker inspect --format '{{.HostConfig.PidMode}}' "$id")" = "host" ] && r HIGH "shares the host PID namespace"
  docker inspect --format '{{json .HostConfig.SecurityOpt}}' "$id" | grep -q 'unconfined' && r HIGH "seccomp/apparmor unconfined"
  u=$(docker inspect --format '{{.Config.User}}' "$id"); { [ -z "$u" ] || [ "$u" = root ] || [ "${u%%:*}" = 0 ]; } && r MED "runs as root"
  [ -z "$(docker inspect --format '{{range .HostConfig.CapDrop}}{{.}}{{end}}' "$id")" ] && r MED "keeps Docker's default capabilities"
  [ -n "$(docker inspect --format '{{range .HostConfig.CapAdd}}{{.}} {{end}}' "$id")" ] && r MED "adds capabilities: $(docker inspect --format '{{range .HostConfig.CapAdd}}{{.}} {{end}}' "$id")"
  docker inspect --format '{{json .HostConfig.SecurityOpt}}' "$id" | grep -q 'no-new-privileges' || r LOW "no-new-privileges not set"
  [ "$(docker inspect --format '{{.HostConfig.ReadonlyRootfs}}' "$id")" = "true" ] || r LOW "writable root filesystem"
  [ "$(docker inspect --format '{{.HostConfig.Memory}}' "$id")" = "0" ] && r LOW "no memory limit"
done
exit "$HIGH"
AUDIT_SH
chmod +x "$WORK/audit-containers.sh"
```

</details>

```bash
docker run -d --name ob-pentest-agent -v /var/run/docker.sock:/var/run/docker.sock docker:cli sleep 3600
docker run -d --name ob-pentest-debug --privileged "$IMG"
./audit-containers.sh | tee audit-findings.txt; echo "exit code: ${PIPESTATUS[0]}"
docker rm -f ob-pentest-agent ob-pentest-debug
```

**🔍 What the commands do**

- `--privileged` gives **every** capability, every host **device** (the host's disks appear as
  `/dev/vda`, `/dev/sda`…) and turns off seccomp and AppArmor. Mounting a host disk from there is one
  command. It is not "a bit more power" — it is no container at all.
- The Docker socket is the API that **creates containers**. From inside, the `docker` CLI starts a new
  container that mounts the host's `/etc` — the same as the "docker group = root" demo in Lab 01-01.
  A monitoring or CI agent with the socket is root on the host.
- The audit script reads `docker inspect` for each running container and grades the risks; exit code 1
  on any HIGH finding lets you run it in a scheduled job or pipeline.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Privileged | Step 3 | `CapEff: 000001ff…`, about 100+ devices including host disks, vs about 15 normal |
| Socket | Step 4 | The **host's** `PRETTY_NAME="Ubuntu 24.04…"` read via a container started from a container |
| Audit | Step 5 | `HIGH runs --privileged` and `HIGH mounts the Docker socket`, exit code `1` |

Ticket DKR-702 is done.

---

## Part C — No New Privileges  ·  ~10 min

> 🎫 **Ticket DKR-703 · from the security team:** "Even as a normal user, can a process inside become
> root again through a setuid program? Prove the fix."

### Step 6 — A setuid Escalation, Blocked

```bash
mkdir -p "$WORK/suid" && cat > "$WORK/suid/Dockerfile" <<'EOF'
FROM python:3.13-slim
# Simulates a vulnerable setuid helper left in an image
RUN cp "$(readlink -f /usr/local/bin/python3)" /usr/local/bin/helper && chmod 4755 /usr/local/bin/helper
USER nobody
EOF
docker build -q -t ob/suid-demo:1 "$WORK/suid"
docker run --rm ob/suid-demo:1 helper -c "import os; print('without no-new-privileges: uid', os.getuid(), 'euid', os.geteuid())"
docker run --rm --security-opt no-new-privileges:true ob/suid-demo:1 helper -c "import os; print('with no-new-privileges:    uid', os.getuid(), 'euid', os.geteuid())"
```

**🔍 What the commands do:** a setuid program runs with its **owner's** user ID — here root. The
container user `nobody` runs the helper and gets **effective uid 0**. With `no-new-privileges`, the
kernel ignores the setuid bit: the helper stays `nobody`. There is almost never a reason for a service
container to allow privilege gain, so set it everywhere.

✅ **Checkpoint:** first line `uid 65534 euid 0`; second line `uid 65534 euid 65534`. Ticket DKR-703 is done.

---

## Part D — A Least-Privilege Orbit Bazaar  ·  ~25 min

> 🎫 **Ticket DKR-704 · from the platform lead:** "Apply all of this to production: every app container
> non-root, no capabilities, no privilege gain, read-only. Prove it with the audit and the CIS benchmark."

### Step 7 — Storefront Without Root

The official Nginx image starts as root to bind port 80. The **unprivileged** variant runs as uid 101 and
listens on 8080:

```bash
cd "$APP"
sed -i 's|^FROM nginx:1.28-alpine|FROM nginxinc/nginx-unprivileged:1.28-alpine|' storefront/Dockerfile
sed -i 's|listen 80;|listen 8080;|' storefront/nginx.conf
sed -i 's|http://127.0.0.1/healthz|http://127.0.0.1:8080/healthz|' storefront/Dockerfile
sed -i 's|"127.0.0.1:8080:80"|"127.0.0.1:8080:8080"|' compose.yaml
sed -i 's|"127.0.0.1:9080:80"|"127.0.0.1:9080:8080"|' compose.prod.yaml
grep -nE '^FROM|HEALTHCHECK' storefront/Dockerfile; grep -n 'listen' storefront/nginx.conf; grep -n '8080' compose.yaml compose.prod.yaml
```

### Step 8 — The Security Overlay

```bash
cat > "$APP/compose.secure.yaml" <<'EOF'
# Least-privilege runtime — use with: -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml
x-hardened: &hardened
  cap_drop: [ALL]
  security_opt: ["no-new-privileges:true"]
  read_only: true

services:
  catalog-api:
    <<: *hardened
    user: "${HOST_UID:?set HOST_UID}:${HOST_GID:?set HOST_GID}"   # must be able to read the secret file
  orders-api:
    <<: *hardened
    user: "10001:10001"
  notifier-worker:
    <<: *hardened
  storefront:
    <<: *hardened
    ports: !override
      - "127.0.0.1:9080:8080"
  postgres:
    security_opt: ["no-new-privileges:true"]
  redis:
    security_opt: ["no-new-privileges:true"]
EOF
sed -i '/^HOST_UID=/d; /^HOST_GID=/d' prod.env
printf 'HOST_UID=%s\nHOST_GID=%s\n' "$(id -u)" "$(id -g)" >> prod.env
sed -i 's/^TAG=.*/TAG=1.3.0/' prod.env && cat prod.env

TAG=1.3.0 docker compose build && TAG=1.3.0 docker compose push catalog-api orders-api notifier-worker storefront
S="docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml"
$S config --quiet && $S up -d
sleep 75
$S ps --format 'table {{.Service}}\t{{.Status}}'
```

### Step 9 — Prove It

```bash
for c in catalog-api orders-api notifier-worker storefront; do
  id=$($S ps -q "$c")
  printf '%-16s user=%-12s capeff=%s nnp=%s ro=%s\n' "$c" \
    "$(docker exec "$id" id -u)" "$(docker exec "$id" sh -c 'grep CapEff /proc/1/status | cut -f2')" \
    "$(docker inspect "$id" --format '{{json .HostConfig.SecurityOpt}}' | grep -c no-new-privileges)" \
    "$(docker inspect "$id" --format '{{.HostConfig.ReadonlyRootfs}}')"
done
curl -s -X POST http://localhost:9080/api/orders/orders -H 'Content-Type: application/json' \
  -d '{"sku":"OB-ILKAL-SAREE","qty":1,"phone":"+91-98450-07011"}'; echo
sleep 3; $S logs notifier-worker | grep 'SMS to +91-98450-07011'
"$WORK/audit-containers.sh" | grep -E 'CONTAINER|orbit-bazaar-prod' | tee "$WORK/audit-after.txt"
```

**🔍 What the commands do**

- Step 7 also moves the storefront's published ports in `compose.yaml` and `compose.prod.yaml` to
  container port **8080**, so dev and prod keep working with the unprivileged image.
- The anchor `x-hardened` applies the same three settings to each app service; `user:` sets the uid.
  catalog-api runs with **your** uid because the secret file it reads is yours (mode 600) — with
  `cap_drop: ALL`, even root could not read another user's 600 file (no `DAC_OVERRIDE`).
- Postgres and Redis start as root and switch to their own users, which needs a few capabilities; they
  get `no-new-privileges` now — tightening them further is the Assignment.
- `CapEff 0000000000000000` for every app container, a working order, and an audit with no HIGH or
  MED lines for the four app services are the proof.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Running | `ps` | All six services `Up … (healthy)` |
| Least privilege | Step 9 loop | Non-zero `user` for all four, `capeff=0000000000000000`, `nnp=1`, `ro=true` |
| Works | Order + SMS | `"eventPublished":true` and the SMS line |
| Audit | `audit-after.txt` | No `HIGH` or `MED` lines for catalog-api, orders-api, notifier-worker, storefront |

### Step 10 — The CIS Docker Benchmark

```bash
cd "$WORK" && git clone --depth 1 https://github.com/docker/docker-bench-security.git
cd docker-bench-security && sudo sh docker-bench-security.sh -c container_runtime 2>/dev/null | sed 's/\x1b\[[0-9;]*m//g' | tee "$WORK/bench.txt" | grep -E '\[(WARN|PASS)\]' | head -25
grep -cE '\[WARN\]' "$WORK/bench.txt"; grep -E 'Score' "$WORK/bench.txt"
```

**🔍 What it does:** docker-bench-security is a script from Docker that checks a host and its containers
against the **CIS Docker Benchmark** — an industry checklist. `-c container_runtime` runs only the
section about running containers (section 5). Each `[WARN]` names a check and the container that fails
it. Read the warnings for `orbit-bazaar-prod-*`: which remain, and are they acceptable?

✅ **Checkpoint:** `bench.txt` exists, with `[PASS]` and `[WARN]` lines and a score. Ticket DKR-704 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 07-01 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
IMG="${IMG:-nginx:1.28-alpine}"
NAMES="ob-break-web ob-break-vpn ob-break-cache ob-break-report"
docker rm -f $NAMES >/dev/null 2>&1
if [ "${1:-}" = "reset" ]; then echo "Reset done."; exit 0; fi
docker run -d --name ob-break-web --label lab=07-01-break --cap-drop ALL -p 127.0.0.1:8099:80 "$IMG" >/dev/null 2>&1
docker run -d --name ob-break-vpn --label lab=07-01-break --cap-drop ALL "$IMG" sh -c 'ip link set lo mtu 1400 || { echo "vpn-agent: cannot configure network: permission denied" >&2; exit 1; }; sleep 3600' >/dev/null
docker run -d --name ob-break-cache --label lab=07-01-break --privileged --security-opt seccomp=unconfined "$IMG" sh -c 'echo "cache warmer: started"; sleep 3600' >/dev/null
docker run -d --name ob-break-report --label lab=07-01-break --read-only --cap-drop ALL --security-opt no-new-privileges:true "$IMG" sh -c 'echo report > /data/report.txt || { echo "reporter: cannot write /data/report.txt" >&2; exit 1; }; sleep 3600' >/dev/null
sleep 5
cat <<'EOF'
Four tickets after "hardening day":
  INC-1 "ob-break-web (nginx, port 8099) dies at start since we added --cap-drop ALL."
  INC-2 "ob-break-vpn really needs to configure networking. It exits immediately now."
  INC-3 "ob-break-cache: a developer says --privileged 'fixed it'. Security says no. Find the least privilege it needs (it needs none)."
  INC-4 "ob-break-report must write its report to /data. It exits."
For each: the smallest change that works, and why. Write incidents.md, then ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- `docker logs` names the failing operation; match it to a capability (`setgid`, `chown`, `bind to port 80`…).
  Then choose: add back the few capabilities, **or** switch to an image that does not need them.
- `--cap-add` exactly one capability is better than `--privileged`.
- A read-only root filesystem still allows a **volume** or a **tmpfs** at a specific path.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 07-01 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-07-01}"; APP="${APP:-$HOME/labs/orbit-bazaar}"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
cd "$APP" || exit 1
S() { docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml "$@"; }
cid() { S ps -q "$1" | head -1; }
ins() { docker inspect --format "$2" "$(cid "$1")" 2>/dev/null; }
c_running(){ [ "$(S ps --format '{{.Service}} {{.Status}}' | grep -c 'healthy')" -ge 6 ]; }
c_caps()   { for s in catalog-api orders-api notifier-worker storefront; do [ "$(docker exec "$(cid $s)" sh -c 'grep CapEff /proc/1/status | cut -f2')" = "0000000000000000" ] || return 1; done; }
c_users()  { for s in catalog-api orders-api notifier-worker storefront; do [ "$(docker exec "$(cid $s)" id -u)" != "0" ] || return 1; done; }
c_nnp()    { for s in catalog-api orders-api notifier-worker storefront postgres redis; do ins $s '{{json .HostConfig.SecurityOpt}}' | grep -q no-new-privileges || return 1; done; }
c_ro()     { for s in catalog-api orders-api notifier-worker storefront; do [ "$(ins $s '{{.HostConfig.ReadonlyRootfs}}')" = "true" ] || return 1; done; }
c_front()  { ins storefront '{{.Config.Image}}' | grep -q 'storefront:1.3.0' && curl -fs http://localhost:9080/healthz | grep -q ok; }
c_flow()   { ph="+91-98450-$(date +%M%S)7"; curl -fs -X POST http://localhost:9080/api/orders/orders -H 'Content-Type: application/json' -d "{\"sku\":\"OB-MILLET-BOX\",\"qty\":1,\"phone\":\"$ph\"}" | grep -q '"eventPublished":true' && sleep 4 && S logs notifier-worker | grep -q "SMS to $ph"; }
c_audit()  { [ -x "$WORK/audit-containers.sh" ] && ! "$WORK/audit-containers.sh" | grep -E 'orbit-bazaar-prod-(catalog-api|orders-api|notifier-worker|storefront)' | grep -qE ' (HIGH|MED) '; }
c_bench()  { [ -s "$WORK/bench.txt" ] && grep -qE '\[(WARN|PASS)\]' "$WORK/bench.txt"; }
c_noprv()  { ! docker ps -q | xargs -r docker inspect --format '{{.HostConfig.Privileged}}' | grep -q true; }
c_docs()   { [ -s "$WORK/capabilities.md" ] && f="$WORK/incidents.md" && [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 07-01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 10 "Hardened prod stack running and healthy"            "Step 8" c_running
check 15 "No capabilities in the four app containers"          "cap_drop: [ALL]" c_caps
check 10 "App containers run as non-root users"                "user: … / USER in the image" c_users
check 10 "no-new-privileges on all six services"               "security_opt" c_nnp
check 5  "App root filesystems read-only"                      "read_only: true" c_ro
check 10 "Storefront 1.3.0 (unprivileged) on 9080"             "Steps 7–8" c_front
check 15 "Order flow still works"                              "Step 9" c_flow
check 10 "Audit: no HIGH/MED for the app services"             "Step 9" c_audit
check 5  "docker-bench-security report saved"                  "Step 10" c_bench
check 5  "No privileged containers running anywhere"           "./break.sh reset" c_noprv
check 5  "capabilities.md and incidents.md written"            "Parts A and Break it & Fix it" c_docs
line "──────────────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 70 ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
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
| Hardened stack: running, no caps, non-root, no-new-privileges, read-only | 50 |
| Unprivileged storefront and a working order flow | 25 |
| Audit, benchmark, no privileged containers, write-ups | 25 |
| **Pass mark** | **70 / 100** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `capabilities.md`, `audit-findings.txt`, `audit-after.txt`, `bench.txt`,
`incidents.md`, and the Step 9 loop output in `evidence.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~25 min)

### E1 — User Namespace Remapping

```bash
echo '{ "userns-remap": "default" }' | sudo tee /etc/docker/daemon.userns.json
sudo dockerd --validate --config-file /etc/docker/daemon.userns.json
```

With `"userns-remap": "default"` in `/etc/docker/daemon.json`, root (uid 0) **inside** every container is
mapped to an unprivileged range on the host (e.g. 100000+). A container escape lands as a nobody.
Trade-offs: images and volumes are stored separately per mapping, bind-mount permissions change, and some
features (host network, privileged) are disabled. Merge the key into your real `daemon.json` only on a
test machine, restart Docker, and compare `ps -o user` on the host for a container process.

### E2 — Rootless Docker

```bash
sudo apt install -y uidmap docker-ce-rootless-extras
dockerd-rootless-setuptool.sh install
```

Rootless mode runs the **whole daemon** as your user, so even the Docker socket is not root-equivalent.
Limits: no privileged ports below 1024 without extra setup, some network and storage drivers missing,
cgroup limits need systemd delegation. Discuss: which Orbit Bazaar hosts would you run rootless (CI
runners? developer laptops? production?) and why.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| catalog-api restarts; logs: `Permission denied: '/run/secrets/db_url'` | The container user cannot read the secret file | `HOST_UID`/`HOST_GID` in `prod.env` must be **your** `id -u` / `id -g`, and the file mode `600` owned by you |
| storefront exits: `bind() to 0.0.0.0:80 failed (13: Permission denied)` | `listen 80` with an unprivileged image | Step 7: `listen 8080`, and publish `…:9080:8080` |
| storefront `unhealthy` | The health check still calls port 80 | Step 7 third `sed` |
| `required variable HOST_UID is missing a value` | `prod.env` lacks the two lines | Re-run the `printf … >> prod.env` line |
| `docker:cli` exits with `permission denied … docker.sock` | Expected on hosts with rootless Docker | Use the default (rootful) engine for this demo |
| docker-bench-security: `sh: …: not found` or very slow | Missing tools, or many containers | Run with `-c container_runtime` as shown; install `auditd` is **not** needed for section 5 |
| Part C prints `euid 65534` both times | The base image changed and `python3` is no longer a regular file | `readlink -f` is already used; check `ls -l /usr/local/bin/helper` shows `-rwsr-xr-x` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the hardened files (`compose.secure.yaml`, `prod.env`) — Chapter 8 deploys them.

```bash
./break.sh reset
docker image rm ob/suid-demo:1 2>/dev/null
cd ~/labs/orbit-bazaar && docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml down
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Root in a container has 14 capabilities by default — less than host root, but more than apps need.
- Drop all capabilities and add back only what a process provably needs; prefer images that need none.
- `no-new-privileges` stops setuid escalation; keep the default seccomp profile on.
- `--privileged` and the Docker socket are not "more permissions" — they are the host. Audit for them.
- Non-root users, read-only filesystems and limits complete the picture; check it with scripts and the
  CIS benchmark, not by eye.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Default for every service: non-root, `cap_drop: [ALL]`, `no-new-privileges`, read-only, limits.
- Ban `privileged`, host namespaces and the Docker socket in application stacks; grant exceptions
  explicitly, with an owner and a review date.
- Run an audit like `audit-containers.sh` on a schedule and the CIS benchmark after every host change.
- Consider user-namespace remapping or rootless Docker where workloads allow it.
- Monitor runtime behaviour (unexpected processes, outbound connections) — scanners see only images.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Custom seccomp and AppArmor profiles | Allow only the system calls an app uses | Advanced, app-specific | — |
| Runtime threat detection (Falco) | Alert on suspicious behaviour | Separate tooling | — |
| gVisor / Kata Containers | Stronger isolation with a user-space or VM kernel | Different runtimes | — |
| Pod security standards | The same ideas in Kubernetes | Kubernetes program | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Runtime privilege and Linux capabilities](https://docs.docker.com/engine/containers/run/#runtime-privilege-and-linux-capabilities)
- [Seccomp security profiles](https://docs.docker.com/engine/security/seccomp/)
- [Isolate containers with a user namespace](https://docs.docker.com/engine/security/userns-remap/)
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [docker-bench-security](https://github.com/docker/docker-bench-security) · [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [nginx-unprivileged image](https://hub.docker.com/r/nginxinc/nginx-unprivileged)

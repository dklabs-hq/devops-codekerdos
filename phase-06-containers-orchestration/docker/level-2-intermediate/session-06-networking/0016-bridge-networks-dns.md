# 0016 — Bridge Networks and Container DNS

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 6 · Networking | ⭐ Core 30 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `alpine:3.24`, `nginx:1.30-alpine` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Real apps are several containers that talk to each other: a web server calls an API, the API calls a
database. They need to **find** each other (by name, not by an IP that changes on every restart) and be
**separated** from containers that have no business talking to them.

Docker's networks are like office floors:

| Office | Docker | Behaviour |
|---|---|---|
| The building lobby everyone walks through | The **default `bridge`** network | Everyone can reach everyone by **IP only**, no names |
| A team's own floor with a staff directory | A **user-defined bridge** network | Containers reach each other **by name** (built-in DNS); other floors can't get in |
| Working at the reception desk | **`host`** network | No separation at all (lab 0017) |
| A locked room with no phone | **`none`** network | No network at all (lab 0017) |

![The default bridge network has no name resolution; a user-defined bridge ob-shop-net gives containers DNS by name through Docker's embedded DNS at 127.0.0.11; containers on a different network can't reach it; docker network connect attaches a container to more than one network](images/0016-bridge-dns.svg)

### Your scenario

> 🎫 **Ticket OB-601 · from the platform lead:** "Our services talk to each other using IP addresses
> someone copied from `docker inspect`. Every restart breaks something. Move them to a proper network
> where they find each other **by name**, and make sure unrelated containers can't reach them."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- List and inspect Docker networks
- Show why the default bridge has no DNS by name
- Create a user-defined bridge and reach containers by name and by alias
- Connect and disconnect running containers to and from networks
- Prove that separate networks are isolated

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Level 1 done | You can run containers in the background and use `docker exec` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0016 && cd ~/codekerdos/labs/0016
docker rm -f ob-a ob-b ob-web ob-client ob-catalog-1 ob-catalog-2 ob-stranger ob-api ob-db 2>/dev/null
docker network rm ob-shop-net ob-other-net 2>/dev/null; true
docker pull -q alpine:3.24; docker pull -q nginx:1.30-alpine
docker network ls
```

✅ **Checkpoint:** three built-in networks: `bridge`, `host` and `none`.

---

### ⭐ Step 1 — The Default Bridge: IPs Yes, Names No

```bash
docker run -d --name ob-a alpine:3.24 sleep infinity
docker run -d --name ob-b alpine:3.24 sleep infinity
B_IP=$(docker inspect ob-b --format '{{.NetworkSettings.Networks.bridge.IPAddress}}'); echo "ob-b is at $B_IP"
docker exec ob-a ping -c 2 "$B_IP"
docker exec ob-a ping -c 2 ob-b
```

**🔍 What you see:** containers on the default `bridge` can reach each other's **IP**, but `ping ob-b`
fails with `bad address`: the default bridge has **no name resolution**. And the IP changes whenever
`ob-b` is recreated. That's why copied IPs keep breaking.

✅ **Checkpoint:** the IP ping works (`0% packet loss`); the name ping fails with `bad address 'ob-b'`.

---

### ⭐ Step 2 — A User-Defined Bridge: Find Each Other by Name

```bash
docker network create --label app=orbit-bazaar ob-shop-net
docker run -d --name ob-web    --network ob-shop-net nginx:1.30-alpine
docker run -d --name ob-client --network ob-shop-net alpine:3.24 sleep infinity

docker exec ob-client wget -qO- http://ob-web | grep -o '<title>.*</title>'
docker exec ob-client nslookup ob-web
docker exec ob-client cat /etc/resolv.conf
docker network inspect ob-shop-net --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{println}}{{end}}'
```

**🔍 What happened:** on a user-defined network, Docker runs a small **DNS server** at `127.0.0.11`
inside each container. It answers with the **current** IP of any container on the same network, by
name. No port publishing was needed: containers on the same network can use each other's ports directly.

✅ **Checkpoint:** `<title>Welcome to nginx!</title>`, `nslookup` answers from `127.0.0.11`, and
`nameserver 127.0.0.11` in `resolv.conf`.

---

### ⭐ Step 3 — Aliases: One Name, Several Containers

```bash
docker run -d --name ob-catalog-1 --network ob-shop-net --network-alias catalog nginx:1.30-alpine
docker run -d --name ob-catalog-2 --network ob-shop-net --network-alias catalog nginx:1.30-alpine
docker exec ob-client nslookup catalog
```

**🔍 What it means:** both containers answer to the alias `catalog`; DNS returns **both** IPs. Clients
connecting to `catalog` get spread across them: simple load sharing (no health checks, though: that's
what load balancers and orchestrators add).

✅ **Checkpoint:** `nslookup catalog` returns **two** addresses.

---

### ⭐ Step 4 — Isolation Between Networks, and Connecting Across

```bash
docker network create ob-other-net
docker run -d --name ob-stranger --network ob-other-net alpine:3.24 sleep infinity
docker exec ob-stranger wget -T 3 -qO- http://ob-web; echo "exit: $?"

docker network connect ob-shop-net ob-stranger
docker exec ob-stranger wget -T 3 -qO- http://ob-web | grep -o '<title>.*</title>'
docker inspect ob-stranger --format '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}'

docker network disconnect ob-shop-net ob-stranger
docker exec ob-stranger wget -T 3 -qO- http://ob-web; echo "exit: $?"
```

**🔍 What happened:** a container on another network can't even resolve `ob-web`. `docker network
connect` gives a **running** container a second network card on `ob-shop-net`; `disconnect` removes it.
A container can sit on several networks: that's how a web tier talks to both the internet side and the
private side (lab 0018).

✅ **Checkpoint:** `bad address 'ob-web'` and a non-zero exit, then the Nginx title while connected
(networks `ob-other-net ob-shop-net`), then `bad address` again.

Ticket OB-601 is done. Keep `ob-shop-net`, `ob-web` and `ob-client` for `verify.sh`.

---

### 🚀 Step 5 — Under the Hood: veth Pairs and the Bridge  ·  *stretch*

```bash
docker exec ob-client ip addr show eth0
NET_ID=$(docker network inspect ob-shop-net --format '{{.Id}}' | cut -c1-12)
ip link show "br-$NET_ID"
ip link | grep -c veth
docker network inspect ob-shop-net --format 'Subnet={{(index .IPAM.Config 0).Subnet}} Gateway={{(index .IPAM.Config 0).Gateway}}'
```

**🔍 What it means:** each user-defined network is a Linux **bridge** (`br-<id>`) on the host, like a
virtual switch. Each container gets a **veth pair**: one end is `eth0` inside the container, the other is
plugged into the bridge. The gateway address is the host side, which forwards traffic out to the internet.

---

## 🧪 Fix-it: "The API Can't Find the Database"  ·  ~7 min

> 🎫 **Incident OB-602:** "The orders API keeps logging `could not resolve ob-db`. Both containers are
> Up. We even checked that `ob-db` is spelled right."

```bash
docker run -d --name ob-db  alpine:3.24 sh -c 'while true; do echo "db: ready" | nc -l -p 5432; done'
docker run -d --name ob-api --network ob-shop-net alpine:3.24 \
  sh -c 'while true; do nc -w 2 ob-db 5432 && echo "api: connected" || echo "api: could not resolve ob-db"; sleep 3; done'
sleep 8; docker logs --tail 3 ob-api
```

1. Which network is each container on? (`docker inspect <c> --format '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}'`)
2. Why can't `ob-api` resolve `ob-db`?
3. Fix it **without** restarting `ob-api`, and prove the logs say `api: connected`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. ```bash
   for c in ob-db ob-api; do echo "$c: $(docker inspect $c --format '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}')"; done
   ```
   `ob-db: bridge` and `ob-api: ob-shop-net`.
2. `ob-db` was started without `--network`, so it's on the default `bridge`: a different network, and the
   default bridge has no DNS for container names. Containers find each other by name only on the same
   **user-defined** network.
3. Attach the database to the API's network (no restart):
   ```bash
   docker network connect ob-shop-net ob-db
   sleep 6; docker logs --tail 3 ob-api
   ```
   The newest lines say `api: connected`.

</details>

```bash
cat > ~/codekerdos/labs/0016/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0016/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0016/incident.md <<'EOF'
Symptom: ob-api logged "api: could not resolve ob-db" every 3 seconds although both containers were Up
Cause:   ob-db was started without --network, so it was on the default bridge while ob-api was on ob-shop-net; name resolution only works between containers on the same user-defined network
Fix:     docker network connect ob-shop-net ob-db (no restart); docker logs --tail 3 ob-api now shows "api: connected"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0016/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Nothing runs on the default `bridge`. Every app gets its **own user-defined network** (Compose
  creates one per project automatically, Session 7).
- Services address each other **by name**, never by IP.
- Only the entry point (a web server or reverse proxy) publishes ports; internal services don't.
- Networks are split by trust: the database lives on a network that the internet-facing tier can't
  reach directly (lab 0018).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0016
cat > ~/codekerdos/labs/0016/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0016 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0016/verify-result.txt for submission.
set -u
LAB=0016; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
nets() { ci "$1" '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}'; }
c_net()      { docker network inspect ob-shop-net --format '{{.Driver}}' | grep -qx bridge; }
c_web()      { nets ob-web | grep -qw ob-shop-net; }
c_byname()   { docker exec ob-client wget -T 3 -qO- http://ob-web | grep -q 'Welcome to nginx'; }
c_alias()    { [ "$(docker exec ob-client nslookup catalog 2>/dev/null | grep -c '^Address.*[0-9]\+\.[0-9]\+\.[0-9]\+\.[0-9]\+$' )" -ge 2 ] || \
               [ "$(docker exec ob-client getent hosts catalog | wc -l)" -ge 2 ]; }
c_isolated() { nets ob-stranger | grep -qw ob-other-net && ! nets ob-stranger | grep -qw ob-shop-net \
               && ! docker exec ob-stranger wget -T 3 -qO- http://ob-web; }
c_dbfixed()  { nets ob-db | grep -qw ob-shop-net && docker logs --tail 2 ob-api 2>&1 | grep -q 'api: connected'; }
c_apisame()  { [ "$(ci ob-api '{{.RestartCount}}')" = 0 ] && [ "$(ci ob-api '{{.State.Status}}')" = running ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "ob-shop-net is a user-defined bridge"           "Step 2: docker network create ob-shop-net" c_net
check 10 core    "ob-web is on ob-shop-net"                       "Step 2: --network ob-shop-net" c_web
check 15 core    "ob-client reaches ob-web by name"               "Step 2" c_byname
check 10 core    "Alias 'catalog' resolves to two containers"     "Step 3: --network-alias catalog (twice)" c_alias
check 15 core    "ob-stranger is isolated again"                  "Step 4: connect, then disconnect" c_isolated
check 20 core    "Fix-it: ob-api connects to ob-db by name"       "Fix-it: docker network connect ob-shop-net ob-db" c_dbfixed
check 5  core    "ob-api was not restarted or recreated"          "Fix-it: fix the network, not the API" c_apisame
check 15 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0016/verify.sh.tmp ~/codekerdos/labs/0016/verify.sh && chmod +x ~/codekerdos/labs/0016/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0016/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0016/verify.sh
```

| Check | Points |
|---|---|
| Network, membership, DNS by name, alias | 45 |
| Isolation proven | 15 |
| Fix-it fixed live · `incident.md` | 40 |
| **Pass mark** | **70 of the 100 core points** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bad address '<name>'` | The two containers aren't on the same **user-defined** network | `docker network connect <net> <container>` |
| `network with name ob-shop-net already exists` | Created in an earlier attempt | Fine, or `docker network rm` it first (after removing its containers) |
| `error while removing network: … has active endpoints` | Containers still attached | Remove or disconnect them first |
| `nslookup` prints a `server can't find … NXDOMAIN` line for IPv6 | Normal: there's no IPv6 address | Look at the IPv4 `Address:` lines |
| `wget` hangs | No `-T` timeout and nothing answering | Add `-T 3` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-a ob-b ob-web ob-client ob-catalog-1 ob-catalog-2 ob-stranger ob-api ob-db 2>/dev/null
docker network rm ob-shop-net ob-other-net 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- The default `bridge` gives IP connectivity but **no DNS by name**. Don't use it for apps.
- User-defined bridges give built-in DNS (`127.0.0.11`), names that survive restarts, and isolation.
- `--network-alias` gives several containers one service name.
- `docker network connect/disconnect` changes a running container's networks.
- Containers on the same network don't need `-p` to talk; publish only the entry point.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Networking overview](https://docs.docker.com/engine/network/) · [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [`docker network create`](https://docs.docker.com/reference/cli/docker/network/create/) · [`docker network connect`](https://docs.docker.com/reference/cli/docker/network/connect/)
- [Container DNS](https://docs.docker.com/engine/network/#dns-services)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0017 — Host and None Networks](0017-host-none-networks.md)

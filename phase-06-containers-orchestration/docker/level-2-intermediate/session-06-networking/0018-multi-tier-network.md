# 0018 — A Multi-Tier Network the Database Can't Leave

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 6 · Networking | ⭐ Core 40 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, `node:26-alpine`, `redis:8.2-alpine`, `alpine:3.24` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Production apps are built in **tiers**, and each tier can reach only what it needs:

```text
   browser ──► 127.0.0.1:8080
                    │
   ┌─ ob-front (bridge) ───────────────┐
   │   ob-web (Nginx reverse proxy) ◄──┼── also on ob-back
   │   ob-outsider (some other app)    │
   └───────────────────────────────────┘
   ┌─ ob-back (bridge, --internal: no internet) ┐
   │   ob-web ──► ob-api :3000 ──► ob-cache :6379 │
   └─────────────────────────────────────────────┘
```

| Rule | How |
|---|---|
| Only the entry point is reachable from outside | Only `ob-web` publishes a port, and only on `127.0.0.1` |
| The API and the cache are invisible to the front network | They're attached to `ob-back` only |
| The back tier can't reach the internet | `ob-back` is created with `--internal` |
| The web tier bridges the two | `ob-web` is attached to **both** networks |

If an attacker breaks into the front tier (or any other app on that network), they still can't see the
cache. If they break into the API, they can't send the data out to the internet.

![Three tiers: ob-web publishes 127.0.0.1:8080 and sits on both ob-front and ob-back; ob-api and ob-cache sit only on the internal ob-back network with no internet access; ob-outsider on ob-front can't resolve ob-api or ob-cache](images/0018-multi-tier.svg)

### Your scenario

> 🎫 **Ticket OB-605 · from the security architect:** "Before launch, the shop must follow our network
> standard: one public entry point, bound to localhost behind our load balancer; the API and cache on a
> private network with no internet access; and proof that a compromised front-end container can't reach
> the cache."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Build front and back networks, with the back network `--internal`
- Attach one container (the reverse proxy) to two networks
- Publish only the entry point, and only on `127.0.0.1`
- Prove isolation from the front tier and no internet from the back tier
- Diagnose an Nginx proxy that can't start because its upstream isn't reachable

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0016](0016-bridge-networks-dns.md) done | You know user-defined networks and DNS by name |
| Port 8080 free | `docker ps --filter publish=8080` lists nothing |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here: the App's Files

```bash
mkdir -p ~/codekerdos/labs/0018/{api,web} && cd ~/codekerdos/labs/0018
docker rm -f ob-web ob-api ob-cache ob-outsider 2>/dev/null
docker network rm ob-front ob-back 2>/dev/null; true
for i in nginx:1.30-alpine node:26-alpine redis:8.2-alpine alpine:3.24; do docker pull -q "$i"; done

cat > ~/codekerdos/labs/0018/api/api.js <<'EOF'
// catalog-api: answers on :3000 and checks the cache with a Redis PING
const http = require("http");
const net = require("net");
function pingCache(cb) {
  const s = net.connect({ host: process.env.CACHE_HOST || "ob-cache", port: 6379, timeout: 1500 });
  s.on("connect", () => s.write("PING\r\n"));
  s.on("data", d => { cb(d.toString().trim()); s.end(); });
  s.on("error", e => cb("ERROR " + e.code));
  s.on("timeout", () => { cb("ERROR timeout"); s.destroy(); });
}
http.createServer((req, res) => pingCache(r => {
  res.setHeader("Content-Type", "application/json");
  res.end(JSON.stringify({ service: "catalog-api", cache: r }) + "\n");
})).listen(3000, "0.0.0.0", () => console.log("catalog-api listening on 0.0.0.0:3000"));
process.on("SIGTERM", () => process.exit(0));
EOF

cat > ~/codekerdos/labs/0018/web/default.conf <<'EOF'
server {
    listen 80;
    location = /health { return 200 "ok\n"; }
    location /api/ {
        proxy_pass http://ob-api:3000/;
        proxy_set_header Host $host;
    }
    location / { return 200 "Orbit Bazaar web tier\n"; }
}
EOF
```

**🔍 What it is:** a tiny API (plain Node.js, no packages) that asks the cache for `PONG`, and an Nginx
**reverse proxy** config: requests to `/api/…` are forwarded to `ob-api:3000`, by name.

---

### ⭐ Step 1 — Two Networks, One of Them Internal

```bash
docker network create --label app=orbit-bazaar ob-front
docker network create --label app=orbit-bazaar --internal ob-back
docker network ls --filter label=app=orbit-bazaar
docker network inspect ob-back --format 'ob-back internal={{.Internal}}'
```

✅ **Checkpoint:** both networks listed, and `ob-back internal=true`.

---

### ⭐ Step 2 — The Back Tier: Cache and API

```bash
docker run -d --name ob-cache --network ob-back --restart unless-stopped \
  --memory 128m --memory-swap 128m redis:8.2-alpine

docker run -d --name ob-api --network ob-back --restart unless-stopped \
  --memory 128m --memory-swap 128m --read-only --user node \
  --mount type=bind,src="$HOME/codekerdos/labs/0018/api/api.js",dst=/app/api.js,readonly \
  node:26-alpine node /app/api.js

sleep 3
docker logs ob-api
docker exec ob-api wget -qO- http://127.0.0.1:3000
```

**🔍 What it does:** both containers are on `ob-back` only. Neither publishes a port. The API runs as a
non-root user with a read-only root filesystem, settings you know from Level 1.

✅ **Checkpoint:** `catalog-api listening on 0.0.0.0:3000` and `{"service":"catalog-api","cache":"+PONG"}`.

---

### ⭐ Step 3 — The Front Tier: the Reverse Proxy on Both Networks

```bash
docker run -d --name ob-web --network ob-front --restart unless-stopped \
  -p 127.0.0.1:8080:80 \
  --mount type=bind,src="$HOME/codekerdos/labs/0018/web/default.conf",dst=/etc/nginx/conf.d/default.conf,readonly \
  nginx:1.30-alpine
docker network connect ob-back ob-web

sleep 2
curl -s http://localhost:8080/
curl -s http://localhost:8080/api/
docker port ob-web
```

**🔍 What happened:** `ob-web` started on `ob-front`, then got a second network card on `ob-back`, so it
can reach `ob-api` by name. `-p 127.0.0.1:8080:80` publishes the port **only on the loopback address**: the
laptop (or a load balancer on the same host) can reach it, other machines on the network can't.

> ⚠️ `-p 8080:80` means `0.0.0.0:8080`, i.e. **every** network interface. On a server with a public IP,
> that's the internet. Docker's published ports also bypass simple host firewalls like `ufw`. Bind to
> `127.0.0.1` unless something outside the host must connect directly.

✅ **Checkpoint:** `Orbit Bazaar web tier`, then `{"service":"catalog-api","cache":"+PONG"}` through the
proxy, and `80/tcp -> 127.0.0.1:8080`.

---

### ⭐ Step 4 — Prove the Isolation

An outsider on the front network (imagine a compromised marketing widget):

```bash
docker run -d --name ob-outsider --network ob-front alpine:3.24 sleep infinity
docker exec ob-outsider wget -T 3 -qO- http://ob-web/            # allowed: the public entry point
docker exec ob-outsider wget -T 3 -qO- http://ob-api:3000; echo "exit: $?"
docker exec ob-outsider nc -w 2 ob-cache 6379 </dev/null; echo "exit: $?"
```

The back tier trying to reach the internet (imagine a compromised API sending data out):

```bash
docker exec ob-api wget -T 3 -qO- http://example.com; echo "exit: $?"
docker exec ob-web wget -T 3 -qO- http://example.com >/dev/null && echo "ob-web: internet OK"
```

**🔍 What it shows:** the outsider reaches the web tier but can't even **resolve** `ob-api` or
`ob-cache`. The API can't reach the internet because `ob-back` is internal. `ob-web` still can (via
`ob-front`); in production you'd restrict that too.

✅ **Checkpoint:** the web tier answers the outsider; `bad address 'ob-api'` / `bad address 'ob-cache'`
with non-zero exits; the API's `wget` fails (`bad address` or a timeout); `ob-web: internet OK`.

Ticket OB-605 is done. Keep everything running for `verify.sh`.

---

### 🚀 Step 5 — Write the Network Map  ·  *stretch*

```bash
for n in ob-front ob-back; do
  echo "== $n (internal=$(docker network inspect $n --format '{{.Internal}}'))"
  docker network inspect $n --format '{{range .Containers}}  {{.Name}}  {{.IPv4Address}}{{println}}{{end}}'
done | tee ~/codekerdos/labs/0018/network-map.txt
```

✅ **Checkpoint:** `ob-web` appears under **both** networks; `ob-api` and `ob-cache` only under `ob-back`;
`ob-outsider` only under `ob-front`.

---

## 🧪 Fix-it: The Proxy Won't Start After a Redeploy  ·  ~7 min

> 🎫 **Incident OB-606:** "We redeployed the API and restarted the proxy. Now `ob-web` keeps
> restarting and the whole shop is down."

Reproduce the redeploy (the API is recreated **without** its network, by mistake):

```bash
docker rm -f ob-api
docker run -d --name ob-api --restart unless-stopped --read-only --user node \
  --mount type=bind,src="$HOME/codekerdos/labs/0018/api/api.js",dst=/app/api.js,readonly \
  node:26-alpine node /app/api.js
docker restart ob-web
sleep 5
docker ps -a --filter name=ob-web --format '{{.Names}}: {{.Status}}'
docker logs --tail 3 ob-web
```

1. What does Nginx say in its logs? Why does Nginx refuse to **start**, rather than just failing one request?
2. Which network is the new `ob-api` on, and why does that matter?
3. Fix it so the whole chain works again: `curl -s http://localhost:8080/api/` returns `+PONG`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `ob-web` is `Restarting`, and its log says `[emerg] … host not found in upstream "ob-api" in
   /etc/nginx/conf.d/default.conf`. Nginx resolves `proxy_pass` host names **when it starts**; if one can't be
   resolved, it refuses to start, and the restart policy keeps retrying.
2. ```bash
   docker inspect ob-api --format '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}'
   ```
   It prints `bridge`. `ob-web` resolves `ob-api` on `ob-back`, so the name doesn't exist for it.
3. Move the API to `ob-back`, and prove the chain:
   ```bash
   docker network disconnect bridge ob-api
   docker network connect ob-back ob-api
   sleep 10
   docker ps --filter name=ob-web --format '{{.Names}}: {{.Status}}'
   curl -s http://localhost:8080/api/; echo
   ```
   `ob-web` is `Up`, and `curl` returns `+PONG`.

</details>

```bash
cat > ~/codekerdos/labs/0018/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0018/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0018/incident.md <<'EOF'
Symptom: after the redeploy ob-web kept restarting and logged [emerg] host not found in upstream "ob-api"; the whole shop was down
Cause:   ob-api was recreated without --network ob-back, so it was on the default bridge; Nginx resolves proxy_pass names when it starts and refuses to start if a name is unknown
Fix:     docker network disconnect bridge ob-api and docker network connect ob-back ob-api; the restart policy started ob-web and curl http://localhost:8080/api/ returns +PONG
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0018/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Tiers on separate networks; data stores on **internal** networks; only a reverse proxy or load balancer
  is reachable from outside.
- Published ports are bound to `127.0.0.1` (or a private interface) behind a cloud load balancer. Remember
  that Docker's port rules bypass `ufw`.
- Outbound internet for back-end services goes through an egress proxy or a NAT with an allow-list, if at all.
- The network layout lives in a Compose file (Session 7) or Kubernetes NetworkPolicies, not in people's
  memory, so a redeploy can't "forget" a network.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0018
cat > ~/codekerdos/labs/0018/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0018 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0018/verify-result.txt for submission.
set -u
LAB=0018; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_internal() { [ "$(docker network inspect ob-back --format '{{.Internal}}')" = true ]; }
c_webboth()  { nets ob-web | grep -qw ob-front && nets ob-web | grep -qw ob-back; }
c_backonly() { [ "$(nets ob-api | xargs)" = ob-back ] && [ "$(nets ob-cache | xargs)" = ob-back ]; }
c_localhost(){ docker port ob-web 80/tcp | grep -q '^127.0.0.1:8080$' && [ "$(docker port ob-web | wc -l)" -eq 1 ]; }
c_chain()    { curl -fsS --max-time 5 http://localhost:8080/api/ | grep -q '+PONG'; }
c_noexpose() { [ -z "$(docker port ob-api)" ] && [ -z "$(docker port ob-cache)" ]; }
c_outsider() { nets ob-outsider | grep -qw ob-front && ! docker exec ob-outsider wget -T 3 -qO- http://ob-api:3000; }
c_noinet()   { ! docker exec ob-api wget -T 3 -qO- http://example.com; }
c_apisafe()  { [ "$(ci ob-api '{{.HostConfig.ReadonlyRootfs}}')" = true ] && [ "$(ci ob-api '{{.Config.User}}')" = node ]; }
c_map()      { grep -q 'ob-web' "$DIR/network-map.txt" && [ "$(grep -c 'ob-web' "$DIR/network-map.txt")" -ge 2 ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "ob-back is an internal network"                 "Step 1: docker network create --internal ob-back" c_internal
check 10 core    "ob-web is on ob-front and ob-back"              "Step 3: docker network connect ob-back ob-web" c_webboth
check 10 core    "ob-api and ob-cache are on ob-back only"        "Step 2 / Fix-it" c_backonly
check 10 core    "Only 127.0.0.1:8080 is published by ob-web"     "Step 3: -p 127.0.0.1:8080:80" c_localhost
check 15 core    "Full chain works: /api/ returns +PONG"          "Steps 2–3; Fix-it" c_chain
check 5  core    "API and cache publish no ports"                 "No -p on the back tier" c_noexpose
check 10 core    "Outsider can't reach the API"                   "Step 4" c_outsider
check 10 core    "API has no internet access"                     "Step 1: --internal" c_noinet
check 5  core    "API runs read-only as user node"                "Step 2: --read-only --user node" c_apisafe
check 15 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "Network map written"                            "Step 5" c_map
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0018/verify.sh.tmp ~/codekerdos/labs/0018/verify.sh && chmod +x ~/codekerdos/labs/0018/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0018/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0018/verify.sh
```

| Check | Points |
|---|---|
| Network layout: internal back, web on both, back tier isolated, localhost-only | 40 |
| Chain works, nothing extra published | 20 |
| Isolation and no internet proven · API hardened | 25 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `/api/` returns `502 Bad Gateway` | `ob-api` is down or on another network | `docker logs ob-api`; `docker network connect ob-back ob-api` |
| `{"cache":"ERROR ENOTFOUND"}` | `ob-cache` isn't on `ob-back` | Recreate it with `--network ob-back` |
| `ob-web` restarting: `host not found in upstream "ob-api"` | Nginx can't resolve the API at start-up | Put `ob-api` on `ob-back` (Fix-it) |
| `ob-api` exits: `EACCES` or `Cannot find module` | Wrong mount path | `src=$HOME/codekerdos/labs/0018/api/api.js`, `dst=/app/api.js` |
| `curl localhost:8080` works in Ubuntu, but not in the Windows browser | WSL localhost forwarding | Usually works; otherwise test with `curl` for this lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-web ob-api ob-cache ob-outsider 2>/dev/null
docker network rm ob-front ob-back 2>/dev/null; true
```

Keep `~/codekerdos/labs/0018`: Session 7 turns this exact setup into a Compose file.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Separate tiers onto separate networks; put data stores on an **`--internal`** network.
- Attach the reverse proxy to both networks; it's the only door.
- Publish only the entry point, and only on `127.0.0.1` unless outsiders must connect directly.
- Prove isolation with tests from the "attacker's" side, not with diagrams alone.
- Nginx resolves upstream names at start-up: a missing network can take the whole site down.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Bridge networks: `--internal`](https://docs.docker.com/reference/cli/docker/network/create/#internal) · [Port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Docker and ufw / packet filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Nginx `proxy_pass`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 6 notes](notes-session-06.md) · [Session 6 quiz](quiz-session-06.md)

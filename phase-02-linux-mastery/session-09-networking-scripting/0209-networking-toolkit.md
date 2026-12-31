# 0209 — The Networking Toolkit: Follow a Request From Name to Program

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 9 · Networking & First Scripts | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Free | `ip`, `dig`, `nslookup`, `ss`, `netstat`, `curl`, `ping`, `nc` on Ubuntu or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

When a customer opens `orbit-bazaar.example`, four things must work, in order: the **name** turns into
an **IP address** (DNS), the packets **reach** that machine, something **listens** on the right
**port**, and the **program** answers over HTTP. Every "the site is down" problem is a break in one of
these four links. Today you learn a tool for each.

| Link | Question | Tool |
|---|---|---|
| **Name → IP** | What address does this name point to? | `dig`, `nslookup`, `getent hosts`, `/etc/hosts` |
| **Reach** | Can my packets get there? | `ping`, IP addresses, `ip addr` |
| **Port** | Is anything listening on that port, on which address? | `ss` / `netstat`, `nc -z` |
| **Program** | Does it answer correctly? | `curl -v`, `curl -I`, HTTP status codes |

> 💡 **Analogy:** DNS is the phone book (name → number), the IP address is the building, the **port**
> is the flat number inside the building, and the program is the person who opens the door.

![A request from a browser: DNS turns orbit-bazaar.example into an IP; the packet reaches the server; port 8205 leads to the shop program; listening on 0.0.0.0 accepts connections from everywhere, 127.0.0.1 only from the same machine](images/0209-request-path.svg)

### Your scenario

> 🎫 **Ticket OB-2501 · from the platform lead:** "Before we move to AWS, everyone must be able to
> follow a request from a name to the program that answers it. Document the network facts of your
> machine, and check the two sites a teammate started on it: the shop (8205) and the admin page
> (8206)."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Find your private and public IP addresses, and explain loopback and private ranges
- Resolve names with `dig`, `nslookup` and `getent`; explain A, CNAME and MX records and `/etc/hosts`
- List listening ports with `ss` or `netstat`, and explain `0.0.0.0` vs `127.0.0.1`
- Use `curl` to see HTTP status codes, headers, redirects and timings
- Test reachability with `ping` and a port with `nc -z`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Sessions 6–8 done | You can find a process, read `ps` output and use `ssh` |
| Internet access | `curl -sI https://github.com` prints headers |
| Network tools | Step 0 checks them; on Ubuntu, install missing ones with `sudo apt update && sudo apt install -y dnsutils net-tools netcat-openbsd` |

> 🍎 **Mac:** `dig`, `nslookup`, `nc`, `curl`, `ping` and `netstat` are built in. `ip` and `ss` are
> Linux-only; the 🍎 notes give the Mac commands.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0209
cat > ~/codekerdos/labs/0209/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0209 — Start here. Starts the shop (port 8205) and the admin page (port 8206), exactly as a
# teammate left them, and checks your network tools. Safe to run again: it restarts both.
set -euo pipefail
W="$HOME/codekerdos/labs/0209"; mkdir -p "$W/shop" "$W/admin" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar shop</h1></body></html>\n' > shop/index.html
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Admin</title></head><body><h1>🔒 Orbit Bazaar ADMIN — staff only</h1></body></html>\n' > admin/index.html

cat > serve.sh <<'EOF_SH'
#!/usr/bin/env bash
# serve.sh <shop|admin> <bind-address>  — (re)start one site, listening on the given address.
#   ./serve.sh shop 0.0.0.0      listen on every network interface (reachable from other machines)
#   ./serve.sh admin 127.0.0.1   listen on loopback only (reachable from this machine only)
cd "$(dirname "$0")"
case "${1:-}" in shop) PORT=8205 ;; admin) PORT=8206 ;; *) echo "Usage: $0 shop|admin <bind-address>"; exit 2 ;; esac
BIND="${2:?Usage: $0 shop|admin <bind-address>}"
[ -f "$1.pid" ] && kill "$(cat "$1.pid")" 2>/dev/null && sleep 1
nohup python3 -m http.server "$PORT" --bind "$BIND" --directory "$1" > "$1.log" 2>&1 &
echo $! > "$1.pid"; sleep 1
echo "▶ $1 listening on $BIND:$PORT (process $(cat "$1.pid"))"
EOF_SH
cat > stop.sh <<'EOF_SH'
#!/usr/bin/env bash
cd "$(dirname "$0")"
for s in shop admin; do [ -f "$s.pid" ] && kill "$(cat "$s.pid")" 2>/dev/null; rm -f "$s.pid"; done
echo "🛑 shop and admin stopped"
EOF_SH
chmod +x serve.sh stop.sh
./serve.sh shop 127.0.0.1
./serve.sh admin 0.0.0.0
for t in curl dig nslookup nc; do
  command -v "$t" >/dev/null && ok "$t found" || echo "  ✖ $t missing → sudo apt update && sudo apt install -y curl dnsutils netcat-openbsd"
done
if [ "$(uname -s)" = Linux ]; then
  command -v ss >/dev/null && ok "ss found" || echo "  ✖ ss missing → sudo apt install -y iproute2"
  command -v netstat >/dev/null && ok "netstat found" || echo "  ✖ netstat missing → sudo apt install -y net-tools"
fi
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0209/start-lab.sh.tmp ~/codekerdos/labs/0209/start-lab.sh && chmod +x ~/codekerdos/labs/0209/start-lab.sh && ~/codekerdos/labs/0209/start-lab.sh
```

</details>

✅ **Checkpoint:** `▶ shop listening on 127.0.0.1:8205`, `▶ admin listening on 0.0.0.0:8206`, every tool
`found`, and `READY`. (Did you notice something odd about those two addresses? Keep it in mind.)

Create the facts sheet you'll fill in as you go:

```bash
cat > ~/codekerdos/labs/0209/network-facts.md <<'EOF'
# Network facts — my machine

My private IP:          <…>
My public IP:           <…>
DNS server I use:       <…>
github.com resolves to: <…>
Port 8205 listens on:   <address, and which program>
Port 8206 listens on:   <address, and which program>
Shop HTTP status:       <code>
EOF
```

<details>
<summary>✅ <b>Click to view</b> — answer: <code>network-facts.md</code> filled in from your own machine (paste the whole block into your terminal, after Step 4)</summary>

```bash
cd ~/codekerdos/labs/0209
PRIV=$(hostname -I 2>/dev/null | awk '{print $1}'); [ -n "$PRIV" ] || PRIV=$(ipconfig getifaddr en0)
PUB=$(curl -s --max-time 5 https://checkip.amazonaws.com); [ -n "$PUB" ] || PUB="unknown: checkip.amazonaws.com did not answer (open it in a browser)"
DNS=$(awk '/^nameserver/ { print $2; exit }' /etc/resolv.conf)
GH=$( { dig +short github.com 2>/dev/null; getent hosts github.com 2>/dev/null | awk '{print $1}'; } | grep -E '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$' | head -1)
listen_on() { { ss -tln 2>/dev/null | awk -v p=":$1" '$4 ~ p"$" { print $4 }'; lsof -nP -iTCP:"$1" -sTCP:LISTEN 2>/dev/null | awk 'NR > 1 { print $9 }'; } | head -1; }
CODE=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 http://localhost:8205)
cat > network-facts.md <<EOF
# Network facts — my machine

My private IP:          $PRIV
My public IP:           $PUB
DNS server I use:       $DNS
github.com resolves to: $GH
Port 8205 listens on:   $(listen_on 8205), python3 (serve.sh shop)
Port 8206 listens on:   $(listen_on 8206), python3 (serve.sh admin)
Shop HTTP status:       $CODE
EOF
cat network-facts.md
```

Before the Fix-it, the ports show `127.0.0.1:8205` (shop: only this machine) and `0.0.0.0:8206` (admin:
every interface). Ubuntu's DNS line is often `127.0.0.53`: the local `systemd-resolved` helper, which
forwards to the real DNS server.

</details>

---

### ⭐ Step 1 — Your Addresses

```bash
ip -br addr
hostname -I
curl -s https://checkip.amazonaws.com
```

> 🍎 **Mac:** `ifconfig | grep 'inet '` and `ipconfig getifaddr en0` (Wi-Fi; `en1` on some Macs) instead
> of the first two.

**🔍 What you see**

| Address | Meaning |
|---|---|
| `127.0.0.1` on `lo` | **Loopback**: "this machine". Never leaves it. `localhost` is its name |
| `10.x`, `172.16–31.x`, `192.168.x` | **Private** addresses: only valid inside your network (home Wi-Fi, WSL's virtual network, an AWS VPC) |
| The `checkip` answer | Your **public** IP: the address the internet sees, shared by everything behind your router |

> 💡 `checkip.amazonaws.com` is an AWS service that simply returns the IP your request came from.

✅ **Checkpoint:** you have a private IP (WSL: usually `172.x`; Wi-Fi: usually `192.168.x`; EC2: `172.31.x`)
and a public IP. Write both into `network-facts.md` with `vim`.

---

### ⭐ Step 2 — Names to Addresses: DNS

```bash
dig +short github.com
dig github.com | grep -A2 'ANSWER SECTION'
nslookup example.com
dig +short www.github.com
dig +short MX gmail.com | head -3
getent hosts localhost
grep nameserver /etc/resolv.conf
```

> 🍎 **Mac:** `getent` doesn't exist (use `dscacheutil -q host -a name localhost`); for the DNS server
> use `scutil --dns | grep nameserver | head -2`.

**🔍 Records and files**

| Record / file | Meaning |
|---|---|
| **A** | Name → IPv4 address (`github.com → 140.82.x.x`) |
| **AAAA** | Name → IPv6 address |
| **CNAME** | Name → **another name** (an alias): `www.github.com → github.com` |
| **MX** | Which servers receive **mail** for a domain |
| `/etc/hosts` | Local, hand-written name → IP list, checked **before** DNS |
| `/etc/resolv.conf` | Which DNS server this machine asks |
| **TTL** (the number in `dig`'s answer) | How many seconds the answer may be cached |

✅ **Checkpoint:** `dig +short github.com` prints an IP; `www.github.com` shows `github.com.` first (a
CNAME); MX shows `gmail-smtp-in.l.google.com.` lines. Fill in the DNS server and github.com's IP.

---

### ⭐ Step 3 — Who Listens on Which Port?

```bash
ss -tlnp
sudo ss -tlnp | grep -E ':8205|:8206'
netstat -tln | grep -E ':8205|:8206'
```

> 🍎 **Mac:** `lsof -nP -iTCP -sTCP:LISTEN | grep -E '8205|8206'` and `netstat -an -p tcp | grep LISTEN`.
> On a Mac, `*.8206` means `0.0.0.0:8206`.

**🔍 Reading the output**

| Column / value | Meaning |
|---|---|
| `-t -l -n -p` | **T**CP, **l**istening, **n**umbers not names, **p**rocess (needs `sudo` for other users' processes) |
| `127.0.0.1:8205` | Listening on **loopback only**: reachable from **this** machine, nowhere else |
| `0.0.0.0:8206` (or `*:8206`) | Listening on **every** interface: reachable from any machine that can reach this one |
| `127.0.0.53:53` | Ubuntu's local DNS helper (systemd-resolved) |
| `:22` | SSH (on EC2: how you log in) |

Fill in the two port lines of `network-facts.md`.

✅ **Checkpoint:** the shop listens on `127.0.0.1:8205`, the admin page on `0.0.0.0:8206`, both
`python3`. That's back to front: the **public** shop is private, and the **staff-only** admin page is open
to everyone. You'll fix it in the Fix-it.

---

### ⭐ Step 4 — Talk HTTP With `curl`

```bash
curl -s http://localhost:8205 | grep '<h1>'
curl -I http://localhost:8205
curl -v http://localhost:8205 2>&1 | grep -E '^[<>*]' | head -12
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8205/no-such-page
curl -sI http://github.com | head -3
curl -sIL http://github.com | grep -iE '^HTTP|^location'
```

**🔍 `curl` options**

| Option | Meaning |
|---|---|
| `-s` | Silent: no progress bar |
| `-I` | Only the response **headers** (a `HEAD` request) |
| `-v` | Verbose: `*` connection info, `>` what you sent, `<` what came back |
| `-o /dev/null -w '%{http_code}'` | Throw the body away, print only the status code |
| `-L` | Follow **redirects** |

| Status | Meaning |
|---|---|
| `200` | OK |
| `301` / `302` | Moved: go to the `Location:` header (here `http://` → `https://`) |
| `404` | Not found |
| `500` / `502` / `503` | Server error / bad gateway / unavailable |

✅ **Checkpoint:** `HTTP/1.0 200 OK` from the shop; `404` for the missing page; `github.com` answers
`301` with `location: https://github.com/`, and `-L` follows it to `200`. Fill in the shop's status.

---

### ⭐ Step 5 — Reach and Ports: `ping` and `nc`

```bash
ping -c 3 8.8.8.8
ping -c 2 localhost
nc -zv localhost 8205
nc -zv localhost 8299
```

**🔍 What they test**

| Command | Tests | Note |
|---|---|---|
| `ping -c 3 <ip>` | Can packets reach the machine and come back? Shows the round-trip time | Some networks and cloud servers block ping: no answer isn't always "down" |
| `nc -zv <host> <port>` | Is anything listening on that port? (**z**ero data, **v**erbose) | `succeeded` / `Connection refused` |

✅ **Checkpoint:** `3 packets transmitted, 3 received` (or a timeout on networks that block ping);
`nc` says `succeeded` for 8205 and `Connection refused` for 8299. `network-facts.md` has every line
filled in.

---

### 🚀 Step 6 — Where Does the Time Go?  ·  *stretch*

> 🎫 **Ticket OB-2502 · from the performance team:** "Break down how long a request to GitHub takes, step by step."

```bash
curl -s -o /dev/null -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' https://github.com | tee ~/codekerdos/labs/0209/timing.txt
```

**🔍 Each number is a link in the chain**, measured from the start: DNS lookup, TCP connection, TLS
(the `https` handshake), the server's first byte, and the total. Run it twice: the second DNS time is
usually smaller, because the answer is **cached**.

✅ **Checkpoint:** five growing numbers in `timing.txt`, `dns` < `connect` < `tls` < `first_byte` ≤ `total`.

---

## 🧪 Fix-it: "Customers Can't Reach the Shop, but Anyone Can Open Admin"  ·  ~10 min

> 🎫 **Incident OB-2503:** "The shop works when we test it on the server itself, but nobody else can
> open it. Meanwhile security found the staff-only admin page wide open."

Test from **another address** of the same machine, the way another machine would see it:

```bash
cd ~/codekerdos/labs/0209
MYIP=$(hostname -I | awk '{print $1}'); echo "$MYIP"
curl -s --max-time 3 "http://$MYIP:8205" | grep '<h1>' || echo "❌ shop unreachable from outside"
curl -s --max-time 3 "http://$MYIP:8206" | grep '<h1>' && echo "⚠️ admin reachable from outside"
```

> 🍎 **Mac:** `MYIP=$(ipconfig getifaddr en0)`.

1. Why does `localhost:8205` work but `$MYIP:8205` doesn't?
2. Which address should each site listen on?
3. Restart both correctly with `./serve.sh` (read its first lines: `head -5 serve.sh`), and prove it with
   `ss` (🍎 `netstat`) and the two `curl` lines.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. The shop listens on `127.0.0.1`: only connections to the **loopback** address reach it, so requests to
   the machine's real address (`$MYIP`) are refused.
2. Shop: `0.0.0.0` (every interface, so customers can reach it). Admin: `127.0.0.1` (this machine only).
3. ```bash
   cd ~/codekerdos/labs/0209
   ./serve.sh shop 0.0.0.0
   ./serve.sh admin 127.0.0.1
   ss -tln | grep -E ':8205|:8206'
   curl -s --max-time 3 "http://$MYIP:8205" | grep '<h1>' || echo "❌ shop unreachable from outside"
   curl -s --max-time 3 "http://$MYIP:8206" | grep '<h1>' && echo "⚠️ admin reachable from outside"
   ```
   🍎 Mac: `netstat -an | grep -E '\.8205|\.8206' | grep LISTEN` instead of `ss`.
   `ss` shows `0.0.0.0:8205` and `127.0.0.1:8206`; the shop's `<h1>` prints, the admin line prints
   nothing. (On EC2, reaching it from your laptop also needs the **security group** to allow the port:
   Phase 3.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0209/incident.md <<'EOF'
Symptom: <what worked, what didn't, and what was exposed>
Cause:   <which address each site listened on, and what that means>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0209/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0209/incident.md <<'EOF'
Symptom: the shop worked on localhost:8205 but not on the machine's own IP ($MYIP:8205), while the staff-only admin page on port 8206 answered from outside
Cause:   the shop listened on 127.0.0.1 (loopback: only this machine can reach it) and the admin page listened on 0.0.0.0 (every interface: anyone who can reach the machine)
Fix:     ./serve.sh shop 0.0.0.0 and ./serve.sh admin 127.0.0.1; ss -tln shows 0.0.0.0:8205 and 127.0.0.1:8206, the shop answers on $MYIP and the admin page doesn't
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0209/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Apps usually listen on `127.0.0.1` behind a **reverse proxy** or **load balancer** that is the only thing
  exposed to the internet; admin tools are reached through a VPN or an SSH tunnel, never opened to the
  world.
- On AWS, **security groups** act as a firewall in front of every server: even a program on `0.0.0.0` is
  only reachable on the ports you allow (Phase 3).
- DNS for real domains is managed in a DNS service (AWS **Route 53**); low TTLs before a migration make
  changes spread quickly.
- `dig`, `curl -v` and `ss -tlnp` are the first three networking commands in most incidents.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0209
cat > ~/codekerdos/labs/0209/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0209 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0209/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0209; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
if [ "$(uname -s)" = Darwin ]; then
  MYIP=$(ipconfig getifaddr en0 2>/dev/null || ipconfig getifaddr en1 2>/dev/null)
  listens() { netstat -an -p tcp 2>/dev/null | awk '/LISTEN/ {print $4}' | grep -qx "$1"; }
  SHOP_ANY='*.8205'; ADMIN_LO='127.0.0.1.8206'
else
  MYIP=$(hostname -I 2>/dev/null | awk '{print $1}')
  listens() { ss -tln 2>/dev/null | awk '{print $4}' | grep -qx "$1"; }
  SHOP_ANY='0.0.0.0:8205'; ADMIN_LO='127.0.0.1:8206'
fi
F="$DIR/network-facts.md"
c_facts()    { filled "$F" && [ "$(grep -cE '^[A-Za-z0-9. ]+:[[:space:]]+[^[:space:]].*' "$F")" -ge 7 ]; }
c_dns()      { grep -E '^github.com resolves to:' "$F" | grep -qE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+'; }
c_bind()     { listens "$SHOP_ANY" && listens "$ADMIN_LO"; }
c_shopout()  { [ -n "$MYIP" ] && curl -fsS --max-time 3 "http://$MYIP:8205" | grep -q 'Orbit Bazaar shop'; }
c_adminin()  { [ -n "$MYIP" ] && ! curl -fsS --max-time 3 "http://$MYIP:8206" >/dev/null 2>&1 && curl -fsS --max-time 3 http://127.0.0.1:8206 | grep -q ADMIN; }
c_incident() { incident "$DIR/incident.md"; }
c_timing()   { grep -qE 'dns=[0-9.]+ connect=[0-9.]+ tls=[0-9.]+ first_byte=[0-9.]+ total=[0-9.]+' "$DIR/timing.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 20 core    "network-facts.md: seven lines, no <blanks>"        "Steps 1–5: fill in every line with vim" c_facts
check 10 core    "network-facts.md: github.com resolves to an IP"    "Step 2: dig +short github.com" c_dns
check 25 core    "Shop on all interfaces; admin on loopback only"    "Fix-it: ./serve.sh shop 0.0.0.0 and ./serve.sh admin 127.0.0.1" c_bind
check 15 core    "Shop answers on your machine's address ($MYIP)"     "Fix-it: the shop must listen on 0.0.0.0" c_shopout
check 10 core    "Admin answers on localhost only"                   "Fix-it: the admin page must listen on 127.0.0.1" c_adminin
check 20 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 10 stretch "timing.txt has the five timings"                   "Step 6" c_timing
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0209/verify.sh.tmp ~/codekerdos/labs/0209/verify.sh && chmod +x ~/codekerdos/labs/0209/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0209/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0209/verify.sh
```

| Check | Points |
|---|---|
| `network-facts.md` complete | 30 |
| Shop on `0.0.0.0:8205`, admin on `127.0.0.1:8206` | 25 |
| Shop reachable on your machine's address; admin not | 25 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0209/verify-result.txt`
2. `network-facts.md` and `incident.md` from `~/codekerdos/labs/0209`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0209/verify.sh` |
| `dig: command not found` / `netstat: command not found` | Tools not installed (minimal Ubuntu) | `sudo apt update && sudo apt install -y dnsutils net-tools netcat-openbsd` |
| `ss -tlnp` shows no process names | Other users' processes need root | `sudo ss -tlnp` |
| `ping` shows no replies | ICMP blocked by the network or firewall (common in offices and on cloud servers) | Try `ping -c 3 localhost`; use `curl` or `nc` to test instead |
| `curl: (6) Could not resolve host` | DNS can't resolve the name: no internet, or a typo | `dig +short <name>`; check `/etc/resolv.conf` |
| `curl: (7) Failed to connect … Connection refused` | Nothing listens on that address and port | `ss -tln` (🍎 `netstat -an`); start the program or fix the address |
| WSL: `$MYIP` is empty | `hostname -I` printed nothing | `ip -br addr` and use the `eth0` address |
| 🍎 `ipconfig getifaddr en0` prints nothing | You're on Ethernet or another adapter | Try `en1`, or `ifconfig \| grep 'inet '` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`:

```bash
~/codekerdos/labs/0209/stop.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A request needs four links: **name → IP** (DNS), **reach**, **port**, **program**. Test them in that
  order.
- `127.0.0.1` is this machine only; private ranges (10, 172.16–31, 192.168) stay inside a network; the
  public IP is what the internet sees.
- `dig +short`, `nslookup`, `/etc/hosts` (checked first), `/etc/resolv.conf`. Records: **A**, **CNAME**,
  **MX**; **TTL** = cache time.
- `ss -tlnp` / `netstat -tln` show what listens where. **`0.0.0.0` = everyone, `127.0.0.1` = this
  machine only.**
- `curl -I`, `-v`, `-L`, `-w '%{http_code}'`; know 200, 301, 404, 500, 502, 503.
- `ping` tests reach (may be blocked); `nc -zv host port` tests a port.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Subnets and CIDR (`/24`, `/16`) and routing tables: Phase 3 with the AWS VPC
- Firewalls (`ufw`, `iptables`) and AWS security groups: Phase 3
- `traceroute` / `mtr` (install with `apt` if you want to try them)
- TLS certificates in detail

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ubuntu Server: networking](https://documentation.ubuntu.com/server/explanation/networking/)
- [`curl` manual](https://curl.se/docs/manpage.html) · [Everything curl](https://everything.curl.dev/)
- `man dig` · `man ss` · `man nc`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0210 — "The Site Is Down": A Troubleshooting Ladder](0210-site-down-troubleshooting.md)

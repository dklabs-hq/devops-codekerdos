# 0003 — Your First Web Container

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 1 · Install & First Commands | ⭐ Core 25 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, curl, your Windows browser |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In [0002](0002-docker-command-basics.md) your containers ran `sleep` and `bash`. Now you run something
real: **Nginx**, a web server that serves about a third of all websites. You'll reach it from your
Windows browser, read its logs, look inside, change its page, and see why a container's changes are
**temporary**.

### Publishing a port

A container has its own small network, so by default nothing outside can reach it. **Publishing**
a port opens a door: `-p 8080:80` means *"traffic that arrives at port **8080** on my machine goes to
port **80** in the container"*. Always read it as **HOST:CONTAINER**.

![The browser on Windows opens localhost:8080; WSL forwards it to Ubuntu; Docker forwards host port 8080 to port 80 of the nginx container ob-welcome; the page lives in /usr/share/nginx/html inside the container's writable layer and is deleted with docker rm](images/0003-port-publishing.svg)

### Your scenario

> 🎫 **Ticket OB-106 · from the marketing team:** "We need a quick preview of the new **Orbit Bazaar
> welcome page** on your laptop at `http://localhost:8080`, so we can check it in a browser before
> launch. Use the official Nginx image, version **1.30**."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run a web server in the background and publish a port with `-p HOST:CONTAINER`
- Reach a container from the terminal (`curl`) and from the Windows browser
- Read and follow a container's logs
- Look inside a running container with `docker exec`, and copy a file in with `docker cp`
- Explain what survives `docker stop` and what is lost with `docker rm`
- See that a container is an ordinary process on the host

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0002](0002-docker-command-basics.md) done | You can run, list, stop and remove containers by name |
| Port 8080 free | Nothing else (another web app, an old container) uses it; Step 0 checks |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0003 && cd ~/codekerdos/labs/0003
docker rm -f ob-welcome ob-welcome-2 2>/dev/null; true
docker ps --filter publish=8080
```

✅ **Checkpoint:** the last command shows only the header line, so no container uses port 8080.

> If a container is listed, it's left over from something else: `docker rm -f <its name>`.

---

### ⭐ Step 1 — Run Nginx in the Background and Publish a Port

```bash
docker run -d --name ob-welcome -p 8080:80 nginx:1.30-alpine
docker ps
curl -s http://localhost:8080 | head -5
```

Now open **`http://localhost:8080`** in your **Windows** browser.

**🔍 What the command does**

| Part | Meaning |
|---|---|
| `-d` | Run in the background (a web server runs until you stop it) |
| `--name ob-welcome` | A name you'll use in every following command |
| `-p 8080:80` | Host port **8080** → container port **80**, where Nginx listens |
| `nginx:1.30-alpine` | Nginx **1.30** (the current stable line) built on **Alpine Linux**, a very small base |

WSL forwards `localhost` from Windows into Ubuntu, so your browser reaches the container too.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `docker ps`, PORTS column | `0.0.0.0:8080->80/tcp` (you may also see `[::]:8080->80/tcp`) |
| `curl` | HTML starting with `<!DOCTYPE html>` and a `<title>Welcome to nginx!</title>` line |
| Browser | The page **Welcome to nginx!** |

---

### ⭐ Step 2 — Read the Logs

```bash
docker logs ob-welcome
```

Refresh the browser page **two or three times**, then:

```bash
docker logs --tail 3 ob-welcome
docker logs -f ob-welcome
```

Refresh the browser again while `-f` is running and watch new lines appear. Press **Ctrl+C** to stop
following (the container keeps running).

**🔍 What you see:** the first lines are Nginx starting up (`Configuration complete; ready for start
up`). After that, **one line per request**: the visitor's address, the time, the request (`GET /`),
the status (`200` = OK) and the browser. `--tail 3` shows the last 3 lines; `-f` **f**ollows the log
live, like watching a shop's door counter.

> 💡 Docker's logs are whatever the main program prints to the screen (standard output and standard
> error). Well-built images send their logs there, never to files inside the container.

✅ **Checkpoint:** you see `"GET / HTTP/1.1" 200` lines, and new ones appear while following.

---

### ⭐ Step 3 — Look Inside the Running Container

```bash
docker exec -it ob-welcome sh
```

Inside the container (the prompt changes to `/ #`):

```bash
cat /etc/os-release | head -2
ls /usr/share/nginx/html
cat /usr/share/nginx/html/index.html | head -5
ps
exit
```

**🔍 What you see**

- This container runs **Alpine Linux**, not Ubuntu, even though your machine is Ubuntu. Each image
  brings its own files; only the kernel is shared.
- Alpine has `sh` but no `bash`. That's why you used `sh` here.
- `/usr/share/nginx/html/index.html` is the page you saw in the browser.
- `ps` shows `nginx: master process` and `nginx: worker process` lines: the main program and its
  helpers.

✅ **Checkpoint:** `NAME="Alpine Linux"` and the file `index.html` (plus `50x.html`).

---

### ⭐ Step 4 — Put the Orbit Bazaar Page In

Create the page on **your** machine:

```bash
cat > ~/codekerdos/labs/0003/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Orbit Bazaar — Welcome</title>
</head>
<body style="font-family: sans-serif; text-align: center; margin-top: 15%;">
  <h1>🛒 Welcome to Orbit Bazaar</h1>
  <p>Everything you need, delivered from orbit.</p>
  <p><small>Preview served by a Docker container</small></p>
</body>
</html>
EOF
```

> 💡 `<meta charset="utf-8">` tells the browser how the text is encoded. Without it, Nginx doesn't say,
> the browser guesses wrong, and the 🛒 icon and the `—` dash show up as strange characters.

Copy it **into** the container, then check it:

```bash
docker cp ~/codekerdos/labs/0003/index.html ob-welcome:/usr/share/nginx/html/index.html
curl -s http://localhost:8080 | grep '<title>'
```

Refresh the browser.

**🔍 What happened:** `docker cp <file> <container>:<path>` copies a file between your machine and a
container (it works the other way round too). The change is written to the container's own thin
**writable layer**; the image underneath is untouched.

✅ **Checkpoint:** `<title>Orbit Bazaar — Welcome</title>`, and the browser shows **Welcome to Orbit
Bazaar**.

---

### ⭐ Step 5 — Stop, Start, and Check the Page

```bash
docker stop ob-welcome
curl -s --max-time 3 http://localhost:8080 || echo "No answer: the container is stopped"
docker start ob-welcome
curl -s http://localhost:8080 | grep '<title>'
```

**🔍 What happened:** while the container was stopped, nothing answered on port 8080. After `docker
start`, your Orbit Bazaar page is **still there**, because stopping a container keeps its writable
layer.

✅ **Checkpoint:** `No answer: …`, then `<title>Orbit Bazaar — Welcome</title>` again.

---

### ⭐ Step 6 — Remove and Recreate: Where Did the Page Go?

```bash
docker rm -f ob-welcome
docker run -d --name ob-welcome -p 8080:80 nginx:1.30-alpine
curl -s http://localhost:8080 | grep '<title>'
```

**🔍 What happened:** the page is back to **Welcome to nginx!** `docker rm` deleted the container
**and its writable layer**, including your copied file. The new container starts fresh from the
unchanged image.

> 🧠 **This is the most important idea of the day:** containers are **disposable**. Anything you
> change inside one is gone when it's replaced, and in real life containers are replaced all the
> time (updates, crashes, scaling). Data you need goes **outside** the container (**volumes**,
> Session 5), and the app's files go **into the image** (**Dockerfiles**, Session 3).

Put the page back for now, so the ticket is done:

```bash
docker cp ~/codekerdos/labs/0003/index.html ob-welcome:/usr/share/nginx/html/index.html
curl -s http://localhost:8080 | grep '<title>'
```

✅ **Checkpoint:** first `Welcome to nginx!`, then, after copying again, `Orbit Bazaar — Welcome`.

Ticket OB-106 is done. Keep `ob-welcome` running for `verify.sh`.

---

### ⭐ Step 7 — A Container Is Just a Process

Look at Nginx from **outside** the container, on your Ubuntu:

```bash
docker top ob-welcome
ps -ef | grep '[n]ginx'
```

**🔍 What you see:** the same `nginx: master process` and `worker process` lines appear in your
**normal** Ubuntu process list. A container isn't a small virtual machine. It's an **ordinary Linux
process** with walls around it:

| Wall | Linux feature | Effect |
|---|---|---|
| What it can **see** | **namespaces** | Its own process list, network, hostname and files. Inside, `ps` showed only Nginx |
| What it can **use** | **cgroups** | Limits for memory and CPU (Session 2 sets them) |

> 💡 The user column on the host may show a number such as `101` or an unrelated name. Inside the
> container that number is the `nginx` user; your Ubuntu has no such user.

✅ **Checkpoint:** `nginx: master process nginx -g daemon off;` appears in **both** outputs.

---

### 🚀 Step 8 — Two Containers from One Image  ·  *stretch*

> 🎫 **Ticket OB-107 · from marketing:** "Can we see the old page and the new page side by side?"

```bash
docker run -d --name ob-welcome-2 -p 8081:80 nginx:1.30-alpine
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
curl -s http://localhost:8080 | grep '<title>'
curl -s http://localhost:8081 | grep '<title>'
```

Open `http://localhost:8081` in the browser too.

**🔍 What it means:** **one image, many containers**. Each container has its own writable layer, so
changing one doesn't touch the other. They can't share a **host** port, but both listen on port 80
**inside** their own network, which is why `8080:80` and `8081:80` work side by side.

✅ **Checkpoint:** port 8080 shows the Orbit Bazaar title and port 8081 shows `Welcome to nginx!`

---

## 🧪 Fix-it: "Port Is Already Allocated"  ·  ~5 min

> 🎫 **Incident OB-108:** "A teammate tries to start a second preview and gets an error. They say
> Docker is broken."

Create the problem (it doesn't matter whether you did Step 8):

```bash
docker rm -f ob-welcome-2 2>/dev/null
docker run -d --name ob-welcome-2 -p 8080:80 nginx:1.30-alpine
docker ps -a --filter name=ob-welcome-2
```

1. Read the error to the end. Which **port** and which **side** (host or container) is the problem?
2. Look at the status of `ob-welcome-2` in `docker ps -a`. Did Docker leave anything behind?
3. Fix it so **both** previews run, without stopping `ob-welcome`.

<details>
<summary>💡 <b>Click to view</b> — hint</summary>

The error ends with `Bind for 0.0.0.0:8080 failed: port is already allocated`. **Host** port 8080 is
taken by `ob-welcome`; only one program can listen on a host port. The failed container was still
**created** (status `Created`), so its name is taken too. Remove it with `docker rm ob-welcome-2`,
then run it again with another **host** port: `-p 8081:80`. The container side stays 80.

</details>

Record it in `~/codekerdos/labs/0003/incident.md`:

```bash
cat > ~/codekerdos/labs/0003/incident.md <<'EOF'
Symptom: <the last part of the error message>
Cause:   <why>
Fix:     <the commands you ran, and how you proved both previews work>
EOF
code ~/codekerdos/labs/0003/incident.md
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Nobody copies files into a running production container: the change disappears on the next
  deploy. The page goes **into the image** (Session 3) or comes from a **volume** (Session 5).
- Web containers usually publish only to `127.0.0.1` (`-p 127.0.0.1:8080:80`) behind a load balancer
  or reverse proxy, not to every network card (Session 6).
- A production container also gets a **restart policy**, **memory and CPU limits**, **log rotation**
  and a **health check**. That's Session 2's "production `docker run`".
- Images are pinned (`nginx:1.30-alpine`) and updated on purpose when security fixes come out.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0003
cat > ~/codekerdos/labs/0003/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0003 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0003/verify-result.txt for submission.
set -u
LAB=0003; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
W=ob-welcome
c_running()  { [ "$(ci $W '{{.State.Status}}')" = running ]; }
c_image()    { [ "$(ci $W '{{.Config.Image}}')" = "nginx:1.30-alpine" ]; }
c_port()     { [ "$(ci $W '{{(index (index .HostConfig.PortBindings "80/tcp") 0).HostPort}}')" = 8080 ]; }
c_page()     { curl -fsS --max-time 5 http://localhost:8080 | grep -q '<title>Orbit Bazaar'; }
c_file()     { grep -q 'Orbit Bazaar' "$DIR/index.html"; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -eq 3 ]; }
c_second()   { [ "$(ci ob-welcome-2 '{{.State.Status}}')" = running ] && [ "$(ci ob-welcome-2 '{{(index (index .HostConfig.PortBindings "80/tcp") 0).HostPort}}')" != 8080 ] \
               && curl -fsS --max-time 5 "http://localhost:$(ci ob-welcome-2 '{{(index (index .HostConfig.PortBindings "80/tcp") 0).HostPort}}')" | grep -q 'Welcome to nginx'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — finish lab 0001 first."; exit 1; }
check 20 core    "ob-welcome is running"                           "Step 6: docker run -d --name ob-welcome -p 8080:80 nginx:1.30-alpine" c_running
check 10 core    "ob-welcome uses nginx:1.30-alpine"               "Pin the version: nginx:1.30-alpine" c_image
check 15 core    "Host port 8080 is published to container port 80" "-p 8080:80 (HOST:CONTAINER)" c_port
check 25 core    "http://localhost:8080 serves the Orbit Bazaar page" "Steps 4 and 6: docker cp index.html ob-welcome:/usr/share/nginx/html/index.html" c_page
check 10 core    "~/codekerdos/labs/0003/index.html exists"                   "Step 4: create the page with the cat > … block" c_file
check 20 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "ob-welcome-2 runs on another port with the default page" "Step 8 / Fix-it: -p 8081:80" c_second
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0003/verify.sh.tmp ~/codekerdos/labs/0003/verify.sh && chmod +x ~/codekerdos/labs/0003/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0003/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0003/verify.sh
```

| Check | Points |
|---|---|
| `ob-welcome` running, pinned image, port 8080 → 80 | 45 |
| Orbit Bazaar page served · page file on your machine | 35 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0003/verify-result.txt`
2. `~/codekerdos/labs/0003/incident.md`
3. A browser screenshot of **Welcome to Orbit Bazaar** at `localhost:8080`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| 🛒 or `—` show as strange characters (`ðŸ›’`, `â€”`) | The page has no `<meta charset="utf-8">` line | Recreate `index.html` with the Step 4 block, copy it in again, then **Ctrl+F5** |
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor (vim, nano) instead of pasted into the terminal | Paste the whole block into the terminal. Already saved it? Run it once (it prints `✔ verify.sh created`), then run `~/codekerdos/labs/0003/verify.sh`. No `sudo` needed |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | Another container already uses host port 8080 | `docker ps --filter publish=8080`; remove it, or use another host port |
| `address already in use` (not "allocated") | A **non-Docker** program on Ubuntu uses 8080 | `sudo ss -ltnp 'sport = :8080'` shows it; stop it, or use another port |
| `curl: (7) Failed to connect to localhost port 8080` | Container not running, or wrong port | `docker ps`; check the PORTS column reads `8080->80` |
| Works with `curl` in Ubuntu but not in the Windows browser | WSL `localhost` forwarding is off, or a VPN interferes | In PowerShell: `wsl --shutdown`, reopen Ubuntu, start the container (`docker start ob-welcome`); try `http://127.0.0.1:8080` |
| Browser still shows the old page | Browser cache | Hard refresh: **Ctrl+F5** |
| `OCI runtime exec failed: exec: "bash": executable file not found` | Alpine images have `sh`, not `bash` | `docker exec -it ob-welcome sh` |
| `docker cp` says `no such directory` | Typo in the path inside the container | The path is `/usr/share/nginx/html/index.html` |
| Container exits right after you start it with `-p 80:8080` | The numbers are swapped: Nginx listens on **80** inside | `-p 8080:80` (HOST first, CONTAINER second) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`:

```bash
docker rm -f ob-welcome ob-welcome-2 2>/dev/null; true
```

Keep the `nginx:1.30-alpine` image; Session 2 uses it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `-p HOST:CONTAINER` publishes a port. One host port can serve only one container.
- `docker logs` (`-f`, `--tail`) shows what the main program prints; good images log to the screen,
  not to files.
- `docker exec` looks inside a running container; `docker cp` copies files in or out.
- **Stop keeps changes; remove deletes them.** Containers are disposable, so data goes into
  **volumes** and app files go into **images**.
- A container is an ordinary Linux process: **namespaces** limit what it sees, **cgroups** limit what
  it uses.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Nginx official image](https://hub.docker.com/_/nginx)
- [Publishing and exposing ports](https://docs.docker.com/engine/network/port-publishing/)
- [`docker logs`](https://docs.docker.com/reference/cli/docker/container/logs/) · [`docker cp`](https://docs.docker.com/reference/cli/docker/container/cp/) · [`docker top`](https://docs.docker.com/reference/cli/docker/container/top/)
- [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 1 notes](notes-session-01.md) · [Session 1 quiz](quiz-session-01.md)

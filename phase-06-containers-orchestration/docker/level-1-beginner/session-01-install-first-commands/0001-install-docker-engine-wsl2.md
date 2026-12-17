# 0001 — Install Docker Engine on WSL2

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 1 · Install & First Commands | ⭐ Core 30 min · 🚀 Stretch 10 min | 🟢 Free | Ubuntu 24.04 on WSL2, apt, systemd, Docker Engine 29 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem Docker solves

A developer finishes a feature, it works on their laptop, and it breaks on the server. The server had
another version of Node, a missing library, or a different setting. **"It works on my machine"** is
one of the oldest problems in software.

Docker fixes it by packing the application **and everything it needs** into one box, called an
**image**. Any machine with Docker runs that image the same way. A running copy of an image is a
**container**.

| Think of it as… | Docker word | What it really is |
|---|---|---|
| A recipe card | **Image** | A read-only package: the app, its libraries and settings |
| A dish cooked from the recipe | **Container** | A running copy of an image; you can cook many from one recipe |
| A cookbook shop | **Registry** | A place images are stored and downloaded from, like Docker Hub |
| The kitchen | **Docker Engine** | The service that downloads images and runs containers |

### Container or virtual machine?

| | Virtual machine (VM) | Container |
|---|---|---|
| What it contains | A whole operating system, kernel included | Only the app and its files |
| Starts in | about a minute | about a second |
| Size | gigabytes | often a few megabytes |
| Shares the host's kernel | No | **Yes**: a container is a normal Linux process with walls around it |

### How Docker is put together

![The docker CLI talks to dockerd through /var/run/docker.sock; dockerd uses containerd and runc to start containers; images are pulled from a registry such as Docker Hub; systemd keeps the services running; the docker group equals root](images/0001-docker-architecture.svg)

When you type `docker run …`, the **`docker` client** sends the request to **`dockerd`** (Docker
Engine). `dockerd` downloads the image if it doesn't have it, and asks **containerd** and **runc** to
start the container. `docker` is just a remote control; `dockerd` does the work.

### Your scenario

> 🎫 **Ticket OB-101 · from the platform lead at Orbit Bazaar:** "Welcome to the team! Before you
> touch any of our services, set up Docker on your laptop exactly as we set it up on our servers:
> **Docker Engine from Docker's official repository** (not Docker Desktop, not Ubuntu's old
> `docker.io` package), started automatically, and usable without typing `sudo` every time."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain image, container, registry and Docker Engine in your own words
- Install Docker Engine from Docker's official apt repository
- Start Docker as a service that comes back after every restart
- Run your first container and explain what happened
- Use Docker without `sudo`, and explain why the `docker` group is risky
- Diagnose "Cannot connect to the Docker daemon"

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0000 Pre-class setup](../../../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md) done | `~/codekerdos/labs/0000/setup-check.sh` says `Session 1: READY` |
| Your Ubuntu password | `sudo` asks for it |
| Internet | Docker's repository and Docker Hub must be reachable |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> `verify.sh` passes on the core steps alone.

### ⭐ Step 0 — Start Here

Open **Ubuntu** (Windows Terminal → Ubuntu tab) and run:

```bash
mkdir -p ~/codekerdos/labs/0001 && cd ~/codekerdos/labs/0001
ps -p 1 -o comm=
. /etc/os-release && echo "$PRETTY_NAME"
```

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Folder | You are in `/home/<you>/codekerdos/labs/0001` |
| systemd | `systemd` (if you see `init`, go back to [0000 Step 3](../../../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md#step-3--turn-on-systemd)) |
| Ubuntu | `Ubuntu 24.04.x LTS` |

---

### ⭐ Step 1 — Remove Old or Conflicting Packages

Ubuntu has its own, older Docker packages (`docker.io` and friends). They clash with Docker's official
ones, so remove them first:

```bash
sudo apt remove -y $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc 2>/dev/null | cut -f1)
```

**🔍 What the command does**

- `dpkg --get-selections …` lists which of these packages are installed; `cut -f1` keeps only the names.
- `apt remove` uninstalls them. On a fresh Ubuntu nothing is installed, and `apt` may print its help
  text or "0 to remove". **Both are fine.**

---

### ⭐ Step 2 — Add Docker's Official Repository

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
apt-cache policy docker-ce | head -3
```

**🔍 What the commands do**

| Line | Meaning |
|---|---|
| `install -m 0755 -d /etc/apt/keyrings` | Creates the folder where apt keeps trusted signing keys |
| `curl … -o docker.asc` | Downloads Docker's **signing key**. apt uses it to check that every package really comes from Docker, like checking the seal on a parcel |
| `tee …/docker.sources` | Tells apt **where** Docker's packages are, for **which Ubuntu** (`noble` = 24.04) and **which CPU** (`amd64` or `arm64`), and which key to trust |
| `apt-cache policy docker-ce` | Shows which version **would** be installed, and from where |

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `apt update` output | A line containing `https://download.docker.com/linux/ubuntu noble` |
| `apt-cache policy` | `Candidate: 5:29.x.x-1~ubuntu.24.04~noble` (any 29.x or newer) |

> ❌ `Candidate: (none)`: the `docker.sources` file has a typo. Run `cat /etc/apt/sources.list.d/docker.sources`
> and compare it with the block above.

---

### ⭐ Step 3 — Install Docker Engine and Start It

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker containerd
systemctl is-enabled docker
systemctl is-active docker
```

**🔍 What gets installed**

| Package | What it is |
|---|---|
| `docker-ce` | **Docker Engine**, the `dockerd` service (CE = Community Edition, free and open source) |
| `docker-ce-cli` | The `docker` command you type |
| `containerd.io` | containerd and runc, which actually start containers |
| `docker-buildx-plugin` | `docker buildx`, the image builder (Session 3) |
| `docker-compose-plugin` | `docker compose`, for apps with several containers (Session 7) |

`systemctl enable --now` starts the services **now**, and also at **every start** of Ubuntu.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `systemctl is-enabled docker` | `enabled` |
| `systemctl is-active docker` | `active` |

---

### ⭐ Step 4 — Your First Container

```bash
sudo docker run hello-world
```

Read the output. Docker prints `Hello from Docker!` and then lists, in four numbered steps, what
just happened:

| # | What happened | Who did it |
|---|---|---|
| 1 | The client contacted the engine | `docker` → `dockerd` |
| 2 | The engine didn't have the `hello-world` image, so it **pulled** (downloaded) it from Docker Hub | `dockerd` → registry |
| 3 | The engine **created a container** from the image and ran its program | `dockerd` → containerd → runc |
| 4 | The program's output was sent back to your terminal, and the container **exited** | `dockerd` → `docker` |

Run it a second time:

```bash
sudo docker run hello-world
```

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| First run | `Unable to find image 'hello-world:latest' locally`, then `Pull complete`, then `Hello from Docker!` |
| Second run | `Hello from Docker!` straight away, with **no download**: the image is now stored locally |

---

### ⭐ Step 5 — Use Docker Without `sudo` (and Understand the Risk)

```bash
sudo usermod -aG docker "$USER"
```

Now **close the Ubuntu tab and open a new one** (group membership is read when you log in). Then:

```bash
cd ~/codekerdos/labs/0001
id -nG
docker version --format 'Client: {{.Client.Version}}   Server: {{.Server.Version}}'
docker info --format 'OS: {{.OperatingSystem}} | Storage: {{.Driver}} | cgroup v{{.CgroupVersion}}'
docker compose version
docker buildx version
```

**🔍 What the commands do**

- `usermod -aG docker` **a**dds you to the `docker` **G**roup. Members may use
  `/var/run/docker.sock`, the door to the engine.
- `docker version` shows **two** parts: the **Client** (the `docker` command) and the **Server**
  (Docker Engine). If the Server part is missing, the client can't reach the engine.
- `--format` picks single values out of a long output. You'll use it all the time.

> ⚠️ **The `docker` group is the same as root.** Anyone who can run `docker` can start a container that
> mounts the whole disk of the machine and changes anything on it. On your own laptop that's fine.
> On a **server**, only administrators belong in this group. Session 11 shows safer options
> (rootless Docker).

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `id -nG` | the list contains `docker` |
| `docker version` | `Client: 29.x.x   Server: 29.x.x` with **no** `permission denied` |
| `docker info` | `OS: Ubuntu 24.04.x LTS`, **not** `Docker Desktop` |
| Plugins | `Docker Compose version v5.x` (or newer) and a `github.com/docker/buildx v0.x` line |

> ❌ `permission denied while trying to connect to the Docker daemon socket`: you didn't open a new
> tab after `usermod`. Close **all** Ubuntu tabs, open a new one, and try again.

---

### ⭐ Step 6 — Prove Docker Starts by Itself

A server restarts for updates. Docker must come back **without anyone typing a command**. Restart the
whole WSL machine to test it. In **PowerShell**:

```powershell
wsl --shutdown
```

Open a new Ubuntu tab and run:

```bash
systemctl is-active docker
docker run --rm hello-world | grep 'Hello from Docker'
```

**🔍 What happened:** `wsl --shutdown` switched the Linux machine off. When you opened Ubuntu again,
systemd started `docker.service` because you **enabled** it in Step 3. `--rm` deletes the container
as soon as it exits, so test runs don't pile up.

✅ **Checkpoint:** `active`, then `Hello from Docker!`

Ticket OB-101 is done.

---

### 🚀 Step 7 — Set Log Rotation for the Whole Engine  ·  *stretch*

> 🎫 **Ticket OB-102 · from the on-call engineer:** "Last month a chatty container filled a server's
> disk with logs and took everything down. Every engine we run must **rotate container logs**."

By default Docker keeps container logs forever. Production servers set a limit **once**, for the whole
engine, in `/etc/docker/daemon.json`:

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
EOF
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

Restart the engine **only if** the last command printed `configuration OK`:

```bash
sudo systemctl restart docker
docker info --format 'Logging driver: {{.LoggingDriver}}'
```

**🔍 What it means**

- `local` is a compact log format that rotates by itself: at most **3 files of 10 MB** per container.
- `dockerd --validate` checks the file **before** a restart. A typo in `daemon.json` would stop the
  engine from starting, and on a server that means every container is down. **Always validate
  first.**
- The setting applies to containers created **from now on**.

✅ **Checkpoint:** `configuration OK`, then `Logging driver: local`

---

## 🧪 Fix-it: "Cannot connect to the Docker daemon"  ·  ~5 min

> 🎫 **Incident OB-103:** "A teammate says `docker` is broken on their machine. Every command prints
> an error. Find out why and fix it."

Create the problem on your machine:

```bash
sudo systemctl stop docker.socket docker
docker ps
```

1. Read the error carefully. Which part is broken: the **client** or the **engine**?
2. Check the engine's state: `systemctl status docker --no-pager | head -5`
3. Fix it, then prove the fix with `docker ps` (no error, even if the list is empty).

<details>
<summary>💡 <b>Click to view</b> — hint</summary>

The error says the client can't reach `unix:///var/run/docker.sock`. Nobody is listening there
because `docker.service` is `inactive (dead)`. The client is fine; the engine is stopped.
`sudo systemctl start docker` brings it back.

</details>

Write what you found in `~/codekerdos/labs/0001/incident.md`, with three lines:

```bash
cat > ~/codekerdos/labs/0001/incident.md <<'EOF'
Symptom: <the exact error message>
Cause:   <what was wrong>
Fix:     <the command you ran, and how you proved it worked>
EOF
code ~/codekerdos/labs/0001/incident.md
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Servers install Docker Engine from **Docker's repository**, often **pinned to an exact version**
  (`apt install docker-ce=<version>`), so every server is identical. Upgrades are planned, not
  accidental.
- **No one but admins** is in the `docker` group on a server. Engineers deploy through a pipeline,
  not by logging in and typing `docker run`.
- `daemon.json` sets engine-wide defaults (log rotation, `live-restore`, registry mirrors), and it
  is **validated** before every restart.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0001
cat > ~/codekerdos/labs/0001/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0001 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0001/verify-result.txt for submission.
set -u
LAB=0001; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_repo()     { dpkg -s docker-ce | grep -q '^Status: install ok installed' && apt-cache policy docker-ce | grep -q 'download.docker.com'; }
c_service()  { [ "$(systemctl is-enabled docker)" = enabled ] && [ "$(systemctl is-active docker)" = active ]; }
c_nosudo()   { docker info; }
c_group()    { id -nG | grep -qw docker; }
c_engine()   { ! docker info --format '{{.OperatingSystem}}' | grep -qi 'docker desktop' && [ "$(docker context show)" = default ]; }
c_versions() { [ -n "$(docker version --format '{{.Client.Version}}')" ] && [ -n "$(docker version --format '{{.Server.Version}}')" ]; }
c_plugins()  { docker compose version && docker buildx version; }
c_hello()    { docker image inspect hello-world; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -eq 3 ]; }
c_logrot()   { [ "$(docker info --format '{{.LoggingDriver}}')" = local ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
command -v docker >/dev/null 2>&1 || { line "❌ docker command not found — do Steps 1–3 first."; exit 1; }
check 15 core    "Docker Engine installed from Docker's repository" "Steps 2–3: docker.sources, then apt install docker-ce …" c_repo
check 15 core    "docker.service enabled and running"              "Step 3: sudo systemctl enable --now docker" c_service
check 15 core    "Docker works without sudo"                       "Step 5: usermod -aG docker, then open a NEW tab" c_nosudo
check 5  core    "You are in the docker group"                     "Step 5: sudo usermod -aG docker \$USER" c_group
check 10 core    "Docker Engine in use (not Docker Desktop)"       "0000 Step 5: turn off Docker Desktop's WSL integration" c_engine
check 10 core    "Client and Server versions both reported"        "systemctl status docker; Step 5" c_versions
check 10 core    "Compose and Buildx plugins installed"            "Step 3 package list" c_plugins
check 10 core    "hello-world image pulled"                        "Step 4: docker run hello-world" c_hello
check 10 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Engine logging driver is local (log rotation)"   "Step 7: daemon.json, validate, restart" c_logrot
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0001/verify.sh.tmp ~/codekerdos/labs/0001/verify.sh && chmod +x ~/codekerdos/labs/0001/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0001/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0001/verify.sh
```

| Check | Points |
|---|---|
| Installed from Docker's repository · service enabled and running | 30 |
| No sudo needed · docker group · Engine not Desktop · versions · plugins | 50 |
| `hello-world` pulled · `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

> The **proof code** is a fingerprint of everything above it. If anyone edits `verify-result.txt`,
> the code no longer matches.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0001/verify-result.txt`
2. `~/codekerdos/labs/0001/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor (vim, nano) instead of pasted into the terminal | Paste the whole block into the terminal. Already saved it? Run it once (it prints `✔ verify.sh created`), then run `~/codekerdos/labs/0001/verify.sh`. No `sudo` needed |
| `Candidate: (none)` or `Unable to locate package docker-ce` | Typo in `docker.sources`, or the second `apt update` was skipped | Compare the file with Step 2; run `sudo apt update` again |
| `NO_PUBKEY` / `The following signatures couldn't be verified` | The key file is missing or empty | Repeat the `curl … docker.asc` and `chmod a+r` lines |
| `System has not been booted with systemd` | systemd isn't process 1 | [0000 Step 3](../../../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md#step-3--turn-on-systemd), then `wsl --shutdown` |
| `permission denied … /var/run/docker.sock` | New group not active yet | Close **all** Ubuntu tabs and open a new one; check `id -nG` |
| `Cannot connect to the Docker daemon at unix:///var/run/docker.sock` | Engine not running | `sudo systemctl start docker`; then `systemctl status docker --no-pager` |
| `toomanyrequests: You have reached your pull rate limit` | Many learners pulling anonymously from one office IP | `docker login` with your Docker Hub account (an access token, Session 4) |
| `docker info` shows `Docker Desktop` | Docker Desktop's WSL integration is on | [0000 Step 5](../../../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md#step-5--make-sure-docker-desktop-wont-get-in-the-way) |
| Engine won't start after Step 7 | Typo in `daemon.json` | `sudo dockerd --validate --config-file=/etc/docker/daemon.json` shows the line; fix it, or `sudo rm /etc/docker/daemon.json`, then `sudo systemctl restart docker` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep Docker installed; every lab needs it. Remove only the finished test containers:

```bash
docker ps -a --filter ancestor=hello-world -q | xargs -r docker rm
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An **image** is a package; a **container** is a running copy of it; a **registry** stores images.
- The `docker` command is only a client. **Docker Engine** (`dockerd`) does the work.
- Install Docker Engine from **Docker's repository**, and enable it so it starts by itself.
- The `docker` group is **root-equivalent**: fine on your laptop, admins only on servers.
- "Cannot connect to the Docker daemon" means the **engine** isn't reachable, not that the client is broken.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker overview](https://docs.docker.com/get-started/docker-overview/)
- [Configure the daemon](https://docs.docker.com/engine/daemon/) · [Logging drivers](https://docs.docker.com/engine/logging/configure/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0002 — Docker Command Basics](0002-docker-command-basics.md)

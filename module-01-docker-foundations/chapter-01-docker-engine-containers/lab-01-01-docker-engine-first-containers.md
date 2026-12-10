# Lab 01-01 — Docker Engine on WSL2 & Your First Production Containers

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 1 · Docker Foundations | 1 · Docker Engine & Containers | L01 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2 (Ubuntu 24.04), Docker Engine, curl, a browser |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "But it works on my machine"

Friday, 9 PM. A developer at a marketplace company releases a new feature. It worked perfectly on
their laptop. On the server it crashes: the laptop has Python 3.12, the server has Python 3.8, a
library is missing, and a config file sits in a different folder. Three engineers spend the night
fixing a server instead of sleeping.

**Docker** fixes this by shipping the application **together with everything it needs** — runtime,
libraries, config defaults — in one standard package that runs the same on a laptop, a test server
and production.

Think of the shipping industry before and after the steel container:

| Shipping world | Docker | What it means |
|---|---|---|
| Sacks, barrels and boxes loaded by hand, differently on every ship | Copying files to servers by hand | Every server ends up slightly different |
| A standard steel container that fits every ship, train and truck | **Container** | The app and everything it needs, running the same everywhere |
| A sealed, labelled container waiting at the port | **Image** | A read-only template; you start containers from it |
| The port warehouse where containers are stored and collected | **Registry** (Docker Hub, AWS ECR) | Where images are stored and shared |
| The crane operator who loads, starts and watches containers | **Docker Engine** (`dockerd`) | The service that runs containers on a machine |
| Many containers on one ship, sharing its engine | Containers sharing the **host's Linux kernel** | Much lighter than one virtual machine per app |

![Containers in one picture: virtual machines vs containers, what happens on docker run from the CLI through dockerd, containerd, the shim and runc to the nginx process, and a container as a Linux process with namespaces (what it can see) and cgroups (what it can use) on top of read-only image layers and a thin writable layer](images/lab-01-01-concepts.svg)

### Containers vs virtual machines

| | Virtual machine | Container |
|---|---|---|
| What it contains | A full guest operating system + the app | Only the app and its libraries |
| Shares the host kernel? | No — each VM boots its own kernel | Yes — it is a Linux process with walls around it |
| Start time | Minutes | Usually under a second |
| Typical size | GBs | MBs |
| Isolation | Strong (hardware virtualization) | Good, but weaker — a kernel bug affects all containers |
| Runs per server | Tens | Hundreds |

> **🤔 Quick check — if containers share the host's Linux kernel, how do they run on Windows?**
>
> They don't run *on Windows* directly. WSL2 runs a real Linux kernel in a small, managed virtual
> machine, and Docker Engine runs inside that Linux. That is exactly the setup you build in Part A —
> and it is why production Docker hosts are almost always Linux servers.

### How Docker is built

When you type `docker run`, several programs work together (picture ②):

| Component | Job | Analogy |
|---|---|---|
| `docker` CLI | Sends your commands to the engine over `/var/run/docker.sock` | The radio the port manager talks into |
| `dockerd` | Manages images, networks, volumes, containers; pulls images from registries | The port manager |
| `containerd` | Runs and supervises containers | The crane |
| `runc` | Creates the container's walls (namespaces, cgroups) and starts the process, then exits | The worker who locks the container doors |
| `containerd-shim-runc-v2` | Stays with each running container so `dockerd` can restart without killing it | A guard posted next to each container |

> **🤔 Quick check — is a container a small virtual machine?**
>
> No. A container is an ordinary Linux **process** with two kinds of walls (picture ③): **namespaces**
> decide what it can **see** (its own process list, network, hostname, files) and **cgroups** decide
> how much it can **use** (memory, CPU, number of processes). In Part C you find the process on the
> host and prove both.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-01-01` |
| Promo page | `~/labs/lab-01-01/promo/index.html` |
| Containers | `ob-promo-trial`, `ob-inspect-demo`, `ob-oom-test`, `ob-cpu-test`, `ob-promo-web` |
| Image | `nginx:1.28-alpine` (official Nginx image, Alpine Linux base) |
| Labels on production containers | `app=orbit-bazaar`, `env=dev`, `owner=platform` |

### Your Scenario

You are the new **platform engineer** at ***Orbit Bazaar*** (a fictional company), an online marketplace
for local sellers in Bengaluru. Orbit Bazaar is moving from "copy files to the server" deployments to
containers, and you are setting the standard. Today you build the team's Docker workstation, ship an
urgent promo page, prove to the security team what a container really is, and run the page the way
every production container at Orbit Bazaar will run from now on. Every part starts with a 🎫 ticket.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Docker Engine (not Docker Desktop) inside WSL2 from Docker's official apt repository, with systemd
- Explain the roles of the Docker CLI, `dockerd`, `containerd` and `runc`
- Run, list, inspect, log, exec into, copy into and remove containers
- Explain why changes inside a container disappear when it is removed
- Prove that a container is a Linux process isolated by namespaces and limited by cgroups
- Read an out-of-memory kill (exit code **137**, `OOMKilled=true`) and a CPU limit in action
- Run a container **production-style**: restart policy, memory/CPU/PID limits, read-only root
  filesystem, health check, log rotation and labels
- Explain why Docker marks a container **unhealthy** but does **not** restart it on its own

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- **[Setup 00](../../module-00-prework/chapter-00-setup/setup-00-workstation-wsl2-aws.md)** completed: Windows 11 (or Windows 10 22H2), WSL2 with **Ubuntu 24.04**
- At least 8 GB RAM and 20 GB free disk space
- **Docker Desktop not installed** — or quit and its *WSL integration* turned off for Ubuntu. Two
  Docker engines on one machine is the most common source of confusion in this lab.

In **PowerShell** on Windows:

```powershell
wsl --version
wsl -l -v
```

In the **Ubuntu** terminal:

```bash
lsb_release -ds
command -v docker || echo "docker: not installed yet (good)"
nproc; free -h | awk '/Mem:/ {print "RAM:", $2}'; df -h ~ | awk 'NR==2 {print "Free disk:", $4}'
```

**🔍 What the commands do**

- `wsl --version` shows the WSL and Linux kernel versions; `wsl -l -v` lists your distributions and
  whether each runs on WSL **1** or **2**.
- `command -v docker` prints the path of a `docker` command if one exists. Before Part A there should
  be none; if one exists, Docker Desktop's WSL integration is probably still on.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| WSL version | `wsl -l -v` | `Ubuntu-24.04` (or `Ubuntu`) with **VERSION 2** |
| Ubuntu release | `lsb_release -ds` | `Ubuntu 24.04.x LTS` |
| No Docker yet | `command -v docker` | `docker: not installed yet (good)` |
| Resources | Last line | 2 or more CPUs, 7 GB+ RAM visible, 20 GB+ free |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

![Lab 01-01 architecture: a Windows laptop running WSL2 with Ubuntu 24.04; systemd starts Docker Engine; Part B's trial container, Part C's three test containers, and Part D's production container ob-promo-web with its bind-mounted promo folder and rotated log file; the browser reaches the container on port 8080](images/lab-01-01-architecture.svg)

How to read the picture:

1. The coloured pills at the top are the lab's four parts, in order (A to D).
2. Part A installs the engine chain shown in the blue bar: systemd → `docker.service` → `dockerd` →
   `containerd` → `runc`.
3. The containers of Parts B, C and D run **one after another**, not at the same time: each part
   removes its containers before the next one starts, so port 8080 is free for Part D.
4. In Part D the page lives **outside** the container (the folder on the right) and is mounted
   read-only; the browser on Windows reaches the container through port 8080.

The same structure as a tree:

```text
Your laptop (Windows)
│   Browser → http://localhost:8080   (WSL2 forwards localhost to Linux)
│
└── WSL2 · Ubuntu 24.04 · systemd = PID 1
     └── Docker Engine  (docker.service → dockerd → containerd → runc)
          ├── Part B  ob-promo-trial      nginx · port 8080 · page copied in by hand · deleted in Step 7
          ├── Part C  ob-inspect-demo     nginx · no port · used to find the process on the host
          │           ob-oom-test         memory limit 64 MiB · killed by the kernel (exit 137)
          │           ob-cpu-test         CPU limit 0.5 · busy loop held at ~50%
          └── Part D  ob-promo-web        nginx · port 8080 · restart unless-stopped · 128 MiB · 0.5 CPU
                                          · 100 PIDs · read-only root + tmpfs · page bind-mounted read-only
                                          · health check every 10 s · logs rotated 3 × 10 MB · labels
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Set Lab Variables

```bash
export WORK=~/labs/lab-01-01
export NGINX_IMAGE="nginx:1.28-alpine"
mkdir -p "$WORK/promo" && cd "$WORK"
printf '%-14s %s\n' "Lab folder:" "$WORK" "Image:" "$NGINX_IMAGE"
```

**🔍 What the commands do**

- `WORK` is the lab folder; every file you create goes there.
- `NGINX_IMAGE` pins the image to a specific **version** (`1.28`) and **base** (`alpine`). Production
  never uses an unpinned image such as `nginx` or `nginx:latest` — Lab 02-01 shows why.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Variables | `printf` output | `/home/<you>/labs/lab-01-01` and `nginx:1.28-alpine` |

> 💡 Opened a new terminal? Run Step 0 again — variables live only in the terminal that set them.

---

## Part A — Install Docker Engine in WSL2  ·  ~20 min

> 🎫 **Ticket DKR-101 · from IT procurement and the security team:** "Docker Desktop needs a paid
> subscription at a company of our size, and that is not approved. Install the open-source **Docker
> Engine** inside WSL2, from Docker's official repository, make it start automatically, and let
> engineers run `docker` without typing `sudo` every time."

### ⭐ Step 1 — Make Sure systemd Runs in WSL2

Docker Engine is a **service**. On Ubuntu, services are started and kept running by **systemd**.

```bash
ps -p 1 -o comm=
```

If the output is `systemd`, go to Step 2. If it is `init` (older WSL setups), turn systemd on:

```bash
printf '[boot]\nsystemd=true\n' | sudo tee -a /etc/wsl.conf
cat /etc/wsl.conf
```

Then in **PowerShell**: `wsl --shutdown`, open Ubuntu again, and re-run `ps -p 1 -o comm=`.

**🔍 What the commands do**

- `ps -p 1 -o comm=` prints the name of process **1**, the first process Linux starts. On a normal
  Ubuntu server it is `systemd`.
- `/etc/wsl.conf` holds WSL settings for this distribution; `[boot] systemd=true` makes WSL start
  systemd as process 1. `wsl --shutdown` stops the WSL virtual machine so the change applies.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| systemd running | `ps -p 1 -o comm=` | `systemd` |

---

### ⭐ Step 2 — Remove Conflicting Packages and Add Docker's Repository

```bash
sudo apt remove -y $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc 2>/dev/null | cut -f1)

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

- The first line removes **unofficial** Docker packages from Ubuntu's own repository (`docker.io`
  and friends). They are older and conflict with Docker's packages. If none are installed, `apt`
  simply reports nothing to remove.
- `docker.asc` is Docker's **signing key**. `apt` uses it to check that every package really comes
  from Docker — the same idea as checking the seal on a parcel.
- `docker.sources` tells `apt` where Docker's repository is, which Ubuntu release (`noble` for 24.04)
  and CPU architecture (`amd64` or `arm64`) to download for, and which key to trust.
- `apt-cache policy docker-ce` shows which version **would** be installed and from where.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Repository added | `sudo apt update` output | A line with `https://download.docker.com/linux/ubuntu noble` |
| Candidate version | `apt-cache policy` | `Candidate: 5:<version>-1~ubuntu.24.04~noble` |

---

### ⭐ Step 3 — Install Docker Engine and Start It

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker containerd
systemctl is-enabled docker; systemctl is-active docker
sudo docker run --rm hello-world
```

**🔍 What the commands do**

| Package | What it is |
|---|---|
| `docker-ce` | Docker Engine — the `dockerd` service (CE = Community Edition, open source) |
| `docker-ce-cli` | The `docker` command |
| `containerd.io` | containerd and runc, which actually run containers |
| `docker-buildx-plugin` | `docker buildx` — the modern image builder (Chapters 2–3) |
| `docker-compose-plugin` | `docker compose` — multi-container apps (Chapter 6) |

- `systemctl enable --now` starts the services **now** and at **every boot**.
- `docker run --rm hello-world` downloads a tiny test image, runs it, prints a message and removes
  the container (`--rm`).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Service | `systemctl` lines | `enabled` and `active` |
| First container | `hello-world` output | `Hello from Docker!` |

---

### ⭐ Step 4 — Run Docker Without sudo (and Understand the Risk)

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

`newgrp` starts a new shell with the group applied. Run **Step 0 again** in it (or close and reopen the
terminal, then run Step 0), and check:

```bash
docker version --format 'Client {{.Client.Version}} · Server {{.Server.Version}}'
docker info --format 'OS: {{.OperatingSystem}} | cgroup v{{.CgroupVersion}} | storage: {{.Driver}} | logging: {{.LoggingDriver}}'
docker context show
docker compose version; docker buildx version
```

**🔍 What the commands do**

- `usermod -aG docker` adds you to the `docker` group, which may use `/var/run/docker.sock` — the
  door to the engine.
- `docker version` shows that the **client** (CLI) and **server** (engine) are both working.
- `docker info --format` prints selected facts about the engine using a **Go template**; you will use
  `--format` constantly in this course to pull one value out of large outputs.
- `docker context show` names the engine the CLI talks to; `default` means the local Docker Engine.

> ⚠️ **The docker group is equal to root.** Anyone who can run `docker` can start a container that
> mounts the host's whole disk and changes anything on it (the Architect Extension shows this). On a
> laptop that is acceptable. On a **production server**, only administrators belong in this group;
> Lab 07-01 covers **rootless Docker**.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| No sudo needed | `docker version` | `Client 29.x · Server 29.x` (or newer), with no permission error |
| Engine, not Desktop | `docker info` | `OS: Ubuntu 24.04.x LTS` — **not** `Docker Desktop` |
| cgroup version | Same line | `cgroup v2` (an older WSL may show `v1`: run `wsl --update` in PowerShell) |
| Context | `docker context show` | `default` |
| Plugins | Last two lines | A Compose version and a Buildx version |

Ticket DKR-101 is done.

---

## Part B — Your First Containers  ·  ~15 min

> 🎫 **Ticket DKR-102 · from the marketing team:** "Our Flash Sale starts in 30 minutes and the
> design review needs a promo page we can open in a browser. No server request, no waiting."

### ⭐ Step 5 — Run a Web Server in One Command

```bash
docker run -d --name ob-promo-trial -p 8080:80 "$NGINX_IMAGE"
docker ps --filter name=ob-promo-trial --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
curl -sI http://localhost:8080 | head -1
```

Open **http://localhost:8080** in your Windows browser.

**🔍 What the commands do**

| Part of `docker run` | Meaning |
|---|---|
| `-d` | **Detached**: run in the background and print the container ID |
| `--name ob-promo-trial` | A name you choose; without it Docker invents one like `quirky_turing` |
| `-p 8080:80` | **Publish** a port: traffic to port **8080** on the host goes to port **80** inside the container |
| `"$NGINX_IMAGE"` | The image to start from; Docker **pulls** it from Docker Hub first if it is not on your machine |

- `docker ps` lists **running** containers; `--filter` and `--format` show just the columns you need.
- `curl -sI` asks only for the HTTP headers; the first line is the status.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Image pulled | `docker run` output | `Unable to find image ... locally`, then `Pull complete` lines, then a long ID |
| Running | `docker ps` table | `Up ... seconds`, `0.0.0.0:8080->80/tcp` |
| HTTP | `curl` line | `HTTP/1.1 200 OK` |
| Browser | `http://localhost:8080` | **Welcome to nginx!** |

---

### ⭐ Step 6 — Put the Promo Page In and Look Inside

Create the page. The file is long, so it is folded — open it, copy the whole block, and paste it into
your terminal:

<details>
<summary>👉 <b>Click to view</b> — create <code>promo/index.html</code> (the Flash Sale page)</summary>

```bash
cat > "$WORK/promo/index.html" <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Orbit Bazaar — Flash Sale</title>
  <style>
    body { margin: 0; font-family: "Segoe UI", Arial, sans-serif; background: #fff7ed; color: #1c1917; }
    header { background: #7c2d12; color: #fff; padding: 22px 32px; }
    header h1 { margin: 0; font-size: 28px; }
    .banner { background: #ea580c; color: #fff; text-align: center; padding: 14px; font-size: 20px; font-weight: 700; }
    main { max-width: 900px; margin: 24px auto; padding: 0 16px; display: grid;
           grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; }
    .card { background: #fff; border-radius: 12px; padding: 18px; box-shadow: 0 1px 4px rgba(0,0,0,.08); }
    .price { font-size: 22px; font-weight: 700; color: #15803d; }
    footer { text-align: center; color: #78716c; padding: 24px; font-size: 13px; }
  </style>
</head>
<body>
  <header><h1>Orbit Bazaar</h1><p>Local sellers, delivered across Bengaluru</p></header>
  <div class="banner">⚡ Flash Sale — tonight only, up to 60% off</div>
  <main>
    <div class="card"><h3>Filter Coffee Kit</h3><p>Steel filter + 500 g Chikmagalur blend.</p><span class="price">₹449</span></div>
    <div class="card"><h3>Handloom Cotton Saree</h3><p>Woven by Ilkal artisans.</p><span class="price">₹1,299</span></div>
    <div class="card"><h3>Millet Snack Box</h3><p>12 healthy snacks from local kitchens.</p><span class="price">₹299</span></div>
  </main>
  <footer>Lab 01-01 demo page · Orbit Bazaar is a fictional company</footer>
</body>
</html>
EOF
ls -l "$WORK/promo"
```

</details>

Copy it into the running container and look around:

```bash
docker cp "$WORK/promo/index.html" ob-promo-trial:/usr/share/nginx/html/index.html
curl -s http://localhost:8080 | grep -o '<title>.*</title>'
docker exec ob-promo-trial ls -l /usr/share/nginx/html
docker exec ob-promo-trial cat /etc/os-release | head -2
docker logs --tail 3 ob-promo-trial
```

Refresh the browser. Then open a shell **inside** the container, look around, and leave:

```bash
docker exec -it ob-promo-trial sh
```

```sh
hostname
ps
exit
```

**🔍 What the commands do**

- `cat > file <<'EOF' ... EOF` writes everything between the two `EOF` lines into the file.
- `docker cp` copies a file from your machine **into** the container's filesystem.
- `docker exec <container> <command>` runs an extra command inside a running container; `-it` makes it
  **i**nteractive with a **t**erminal, so you get a shell.
- `/etc/os-release` shows the container's userland is **Alpine Linux**, even though your WSL is Ubuntu —
  the image brings its own files; only the kernel is shared.
- `docker logs` shows what the container's main process printed. The official Nginx image sends its
  access log to the container's output, so every browser request appears here.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Page copied | `curl` line | `<title>Orbit Bazaar — Flash Sale</title>` |
| Browser | Refresh `http://localhost:8080` | The orange Flash Sale page |
| Container OS | `os-release` | `NAME="Alpine Linux"` |
| Access log | `docker logs` | `GET / HTTP/1.1" 200` lines from your requests |
| Inside the container | `ps` in the shell | Only a handful of processes, with `nginx: master process` as **PID 1** |

---

### ⭐ Step 7 — Remove the Container and Watch the Page Disappear

The design review is over; the container is removed and started again from the same image:

```bash
docker rm -f ob-promo-trial
docker run -d --name ob-promo-trial -p 8080:80 "$NGINX_IMAGE"
curl -s http://localhost:8080 | grep -o '<title>.*</title>'
docker rm -f ob-promo-trial
```

**🔍 What the commands do**

- `docker rm -f` stops (**f**orce) and deletes the container, including everything written inside it.
- The new container starts from the **unchanged image**, so the page you copied in is gone.

> **🤔 Quick check — where did the promo page go?**
>
> It lived in the container's **writable layer** — like writing on the whiteboard in a hotel room.
> When you check out (remove the container), housekeeping wipes it. The image (the hotel room's
> furniture) never changed. Data that must survive belongs **outside** the container: a **bind mount**
> (Part D), a **volume** (Lab 05-01), or **inside the image** at build time (Lab 02-02).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Page lost | `curl` line | `<title>Welcome to nginx!</title>` again |
| Cleaned up | `docker ps -a --filter name=ob-promo-trial` | No rows |

Ticket DKR-102 is done — and it taught you why nobody edits files inside production containers.

---

## Part C — What a Container Really Is  ·  ~20 min

> 🎫 **Ticket DKR-103 · from the security team:** "Before containers go anywhere near production,
> prove what a container actually is. Is it a VM? Can one container see the others? Can one
> container eat all the server's memory and take everything else down?"

### ⭐ Step 8 — Find the Container's Process on the Host

```bash
docker run -d --name ob-inspect-demo "$NGINX_IMAGE"
PID=$(docker inspect --format '{{.State.Pid}}' ob-inspect-demo)
echo "Container's main process on the host: PID $PID"
ps -o pid,ppid,user,cmd -p "$PID"
ps -o pid,cmd -p "$(ps -o ppid= -p "$PID" | tr -d ' ')"
docker exec ob-inspect-demo ps
echo "Host hostname: $(hostname) | Container hostname: $(docker exec ob-inspect-demo hostname)"
sudo readlink /proc/$PID/ns/pid /proc/$PID/ns/net /proc/$PID/ns/uts
sudo readlink /proc/$$/ns/pid  /proc/$$/ns/net  /proc/$$/ns/uts
```

**🔍 What the commands do**

- `docker inspect` returns everything Docker knows about a container as JSON; `{{.State.Pid}}` picks
  the **host** process ID of the container's main process.
- The two `ps` lines show that process on the host, and its **parent**: `containerd-shim-runc-v2`, the
  "guard" from the Overview.
- Inside the container, the same nginx is **PID 1** — it lives in its own **PID namespace**.
- `/proc/<pid>/ns/` lists a process's namespaces. Comparing the container's `pid`, `net` and `uts`
  (hostname) namespace numbers with your own shell's (`$$`) shows they are **different worlds**.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| A host process | First `ps` | `nginx: master process nginx -g daemon off;` with a normal host PID (for example `4821`) |
| Its parent | Second `ps` | `/usr/bin/containerd-shim-runc-v2 -namespace moby -id <container id> ...` |
| PID 1 inside | `docker exec ... ps` | `1 root ... nginx: master process` |
| Own hostname | `echo` line | The container's hostname is its short container ID |
| Own namespaces | `readlink` lines | `pid:[...]`, `net:[...]`, `uts:[...]` numbers **differ** between the container and your shell |

In your evidence file, answer security in one sentence: *what is a container?*

---

### ⭐ Step 9 — Limits: What Happens When a Container Is Greedy

**9a — Memory.** Start a container allowed **64 MiB**, and make it try to grab **200 MiB**:

```bash
docker run --name ob-oom-test --memory 64m --memory-swap 64m "$NGINX_IMAGE" \
  sh -c 'dd if=/dev/zero of=/dev/null bs=200M count=1'
echo "Exit code: $?"
docker inspect ob-oom-test --format 'OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}'
```

**9b — CPU.** Start a busy loop allowed **half a CPU**, and watch it:

```bash
docker run -d --name ob-cpu-test --cpus 0.5 "$NGINX_IMAGE" sh -c 'while :; do :; done'
sleep 5
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}' ob-cpu-test ob-inspect-demo
```

**9c — Clean up Part C:**

```bash
docker rm -f ob-oom-test ob-cpu-test ob-inspect-demo
```

**🔍 What the commands do**

- `--memory 64m` sets a **cgroup** memory limit; `--memory-swap 64m` (the same value) means "no extra
  swap", so the limit is real.
- `dd ... bs=200M` reads one 200 MiB block into memory. At 64 MiB the **Linux kernel's OOM killer**
  ends the process with `SIGKILL` — exit code **137** (128 + signal 9).
- `--cpus 0.5` lets the container use at most half of one CPU, however hard it tries. `while :; do :;
  done` is an endless loop that would use a full CPU without the limit.
- `docker stats` shows live CPU, memory and process counts per container; `--no-stream` prints once.

> **🤔 Quick check — what happens on a server where containers have no memory limit?**
>
> One leaking container grows until the **whole host** runs out of memory. The kernel then kills
> processes to survive — possibly your database, possibly `dockerd`. With a limit, only the greedy
> container dies, and its restart policy brings it back. **Every production container gets limits.**

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Killed for memory | `Exit code` line | `Exit code: 137` |
| Docker knows why | `inspect` line | `OOMKilled=true ExitCode=137` |
| CPU held at the limit | `stats` table | `ob-cpu-test` at about **50%** (40–55%); `ob-inspect-demo` near `0%` |
| Cleaned up | `docker ps -a` | None of the three containers |

In your evidence file, answer the last question in the ticket in one sentence. Ticket DKR-103 is done.

---

## Part D — Run It Like Production  ·  ~20 min

> 🎫 **Ticket DKR-104 · from the SRE lead:** "Marketing approved the page. Run it the way we will
> run **every** container from now on: it restarts itself after a crash and after a reboot, it cannot
> eat the server, nobody can change its files, it tells us when it is unhealthy, and its logs never
> fill the disk."

![Anatomy of the production container ob-promo-web: eight cards around the container — restart policy, resource limits, read-only root with three tmpfs folders, content bind-mounted read-only, health check, log rotation, published port and labels — each mapped to a line of ticket DKR-104](images/lab-01-01-production-container.svg)

### ⭐ Step 10 — The Production `docker run`

```bash
docker run -d --name ob-promo-web \
  --restart unless-stopped \
  --memory 128m --memory-swap 128m --cpus 0.5 --pids-limit 100 \
  --read-only \
  --tmpfs /var/cache/nginx:rw,size=16m \
  --tmpfs /run:rw,size=1m \
  --tmpfs /tmp:rw,size=8m \
  -v "$WORK/promo:/usr/share/nginx/html:ro" \
  -p 8080:80 \
  --health-cmd "wget -q --spider http://127.0.0.1/ || exit 1" \
  --health-interval 10s --health-timeout 3s --health-retries 3 --health-start-period 5s \
  --log-opt max-size=10m --log-opt max-file=3 \
  --label app=orbit-bazaar --label env=dev --label owner=platform \
  "$NGINX_IMAGE"
```

**🔍 What each flag does — and the ticket line it satisfies**

| Flag | What it does | Ticket requirement |
|---|---|---|
| `--restart unless-stopped` | Docker restarts the container if it exits, and starts it again when the engine starts (after a reboot) — unless **you** stopped it | Restarts after a crash and a reboot |
| `--memory 128m --memory-swap 128m` | Hard memory limit, no swap | Cannot eat the server |
| `--cpus 0.5` | At most half a CPU | Cannot eat the server |
| `--pids-limit 100` | At most 100 processes — stops a "fork bomb" | Cannot eat the server |
| `--read-only` | The container's own filesystem is **read-only** | Nobody can change its files |
| `--tmpfs <path>` | A small in-**memory**, writable folder for paths Nginx must write to (cache, PID file, temp files) | Lets a read-only container still work |
| `-v $WORK/promo:/usr/share/nginx/html:ro` | **Bind mount**: the page folder on your machine appears inside the container, **read-only** | The page lives outside the container (Step 7 lesson) |
| `--health-cmd ...` | Every 10 s, Docker runs `wget` inside the container; 3 failures in a row = **unhealthy** | Tells us when it is unhealthy |
| `--log-opt max-size=10m --log-opt max-file=3` | Keep at most 3 log files of 10 MB each (30 MB total), deleting the oldest | Logs never fill the disk |
| `--label ...` | Key=value tags for searching, cost reports and ownership | Every resource has an owner |

> 💡 Why `127.0.0.1` and not `localhost` in the health check? In Alpine, `localhost` may resolve to the
> IPv6 address `::1` first. Nginx's start-up script normally adds an IPv6 listener, but it **cannot edit
> its config on a read-only filesystem**, so only IPv4 works — a real production gotcha.

---

### ⭐ Step 11 — Check Every Production Setting

Wait about 15 seconds for the first health checks, then:

```bash
docker ps --filter name=ob-promo-web --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker inspect ob-promo-web --format 'Restart={{.HostConfig.RestartPolicy.Name}} Memory={{.HostConfig.Memory}} NanoCPUs={{.HostConfig.NanoCpus}} PIDs={{.HostConfig.PidsLimit}} ReadOnly={{.HostConfig.ReadonlyRootfs}}'
docker inspect ob-promo-web --format 'Log={{.HostConfig.LogConfig.Type}} max-size={{index .HostConfig.LogConfig.Config "max-size"}} max-file={{index .HostConfig.LogConfig.Config "max-file"}}'
docker inspect ob-promo-web --format 'Labels={{json .Config.Labels}}'
curl -s http://localhost:8080 | grep -o '<title>.*</title>'

docker exec ob-promo-web sh -c 'echo HACKED > /usr/share/nginx/html/index.html'
docker exec ob-promo-web touch /etc/nginx/conf.d/evil.conf
```

**🔍 What the commands do**

- The `inspect` lines read back each setting from Step 10. Memory is shown in **bytes** and CPUs in
  **nano-CPUs** (billionths of a CPU).
- The last two commands play an attacker who got a shell in the container and tries to deface the
  page and drop in a malicious config. Both must fail.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Healthy | `docker ps` | `Up ... (healthy)`, `0.0.0.0:8080->80/tcp` |
| Limits and policy | First `inspect` | `Restart=unless-stopped Memory=134217728 NanoCPUs=500000000 PIDs=100 ReadOnly=true` |
| Log rotation | Second `inspect` | `Log=json-file max-size=10m max-file=3` |
| Labels | Third `inspect` | `app`, `env` and `owner` |
| Page | `curl` | `<title>Orbit Bazaar — Flash Sale</title>` |
| Defacement blocked | Last two commands | `Read-only file system` errors for both |

---

### ⭐ Step 12 — Prove It Heals Itself: Crash, Manual Stop, Reboot

**12a — Crash.** Kill the container's main process from the host, as a crash would:

```bash
docker inspect ob-promo-web --format 'Before: Restarts={{.RestartCount}}'
sudo kill -9 "$(docker inspect --format '{{.State.Pid}}' ob-promo-web)"
sleep 3
docker inspect ob-promo-web --format 'After:  Restarts={{.RestartCount}} Status={{.State.Status}}'
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080
```

**12b — Manual stop.** An engineer stops it on purpose:

```bash
docker stop ob-promo-web
sleep 3; docker ps -a --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
docker start ob-promo-web
```

**12c — Reboot.** In **PowerShell**: `wsl --shutdown`. Open Ubuntu again, run Step 0, then:

```bash
sleep 10; docker ps --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
```

**🔍 What the commands do**

- `kill -9` sends `SIGKILL` to the process — no chance to clean up, like a crash. The restart policy
  brings the container back within seconds and `RestartCount` goes up.
- `docker stop` sends `SIGTERM` (a polite "please stop"), waits 10 seconds, then `SIGKILL`.
  `unless-stopped` **respects a manual stop**: the container stays down until someone starts it.
- `wsl --shutdown` is your laptop's version of a server reboot. systemd starts `docker.service` at
  boot, and the engine starts every container whose restart policy says so.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Crash recovery | `After:` line | `Restarts=1 Status=running` |
| Still serving | `curl` | `HTTP 200` |
| Manual stop respected | 12b `docker ps -a` | `ob-promo-web: Exited (0) ...` — not restarted |
| Survives reboot | 12c | `ob-promo-web: Up ... seconds` |

> **🤔 Quick check — `always` or `unless-stopped`?**
>
> With `always`, a container you stopped by hand comes back after the next engine restart — surprising
> during maintenance. `unless-stopped` remembers your decision. Use `on-failure:5` for one-off jobs
> that should retry only when they fail, and only a few times.

---

### 🚀 Step 13 — Unhealthy Is Not the Same as Restarted  ·  *stretch*

Break the page from the **host** side (the bind mount), then watch the health status:

```bash
mv "$WORK/promo/index.html" "$WORK/promo/index.html.bak"
sleep 40
docker ps --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
docker inspect ob-promo-web --format 'Health={{.State.Health.Status}} FailingStreak={{.State.Health.FailingStreak}} Status={{.State.Status}}'

mv "$WORK/promo/index.html.bak" "$WORK/promo/index.html"
sleep 15
docker ps --filter name=ob-promo-web --format '{{.Names}}: {{.Status}}'
docker logs --tail 3 ob-promo-web
docker inspect --format '{{.LogPath}}' ob-promo-web
```

**🔍 What the commands do**

- Without `index.html`, Nginx answers `403 Forbidden`, so the health check's `wget` fails. After 3
  failures the container is marked **unhealthy**.
- `.State.Status` stays `running`: **Docker on its own does not restart unhealthy containers.** The
  health status is a **signal** — for a load balancer, Docker Compose's `depends_on` (Lab 06-01), your
  monitoring (Lab 08-02), or an orchestrator such as Kubernetes, which does act on it.
- `.LogPath` is where the `json-file` driver stores this container's log on the host — the file that
  `max-size` keeps from growing forever.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Marked unhealthy | First `docker ps` | `Up ... (unhealthy)` |
| Not restarted | `inspect` | `Health=unhealthy FailingStreak=3` (or more) `Status=running` |
| Recovered | Second `docker ps` | `Up ... (healthy)` |
| Log file | `LogPath` | `/var/lib/docker/containers/<id>/<id>-json.log` |

Ticket DKR-104 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

`break.sh` creates four broken Orbit Bazaar containers, each with an incident report. Create the script
and run it — **don't read it first**, it contains the answers:

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 01-01 — Break it & Fix it.   ./break.sh  → create four broken containers
#                                  ./break.sh reset  → remove them and their files
set -u
WORK="${WORK:-$HOME/labs/lab-01-01}"
NGINX_IMAGE="${NGINX_IMAGE:-nginx:1.28-alpine}"
B="$WORK/break"
NAMES="ob-break-port ob-break-exit ob-break-crashloop ob-break-blank"

if [ "${1:-}" = "reset" ]; then
  docker rm -f $NAMES >/dev/null 2>&1
  sudo rm -rf "$B" "$WORK/promo-site"
  echo "Break-it containers and files removed."
  exit 0
fi

mkdir -p "$B"
docker rm -f $NAMES >/dev/null 2>&1

docker run -d --name ob-break-port -p 8080:80 "$NGINX_IMAGE" >/dev/null 2>&1

docker run -d --name ob-break-exit "$NGINX_IMAGE" nginx -g 'daemon on;' >/dev/null 2>&1

cat > "$B/default.conf" <<'EOF'
server {
    listen 80
    location / {
        root /usr/share/nginx/html;
    }
}
EOF
docker run -d --name ob-break-crashloop --restart on-failure:3 \
  -v "$B/default.conf:/etc/nginx/conf.d/default.conf:ro" "$NGINX_IMAGE" >/dev/null 2>&1

docker run -d --name ob-break-blank -p 8083:80 \
  -v "$WORK/promo-site:/usr/share/nginx/html:ro" "$NGINX_IMAGE" >/dev/null 2>&1

sleep 5
cat <<'EOF'
Four Orbit Bazaar containers are now broken. Incident reports:

  INC-1  ob-break-port       "The second promo container never started."
  INC-2  ob-break-exit       "It starts and immediately stops. No errors anywhere."
  INC-3  ob-break-crashloop  "It keeps restarting, then gave up."
  INC-4  ob-break-blank      "http://localhost:8083 shows an error page, but the container is Up."

For each one, fill in the table in the lab: symptom → commands you used → root cause → fix.
When done: ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

Make sure `ob-promo-web` from Part D is still running — INC-1 depends on it. Use only the commands
from today — `docker ps -a`, `docker logs`, `docker inspect`, `docker exec`, `curl`, `ls` — and fill in
this table in `~/labs/lab-01-01/incidents.md`:

| Incident | Symptom you saw | Commands you used | Root cause | Fix (the command you would run) |
|---|---|---|---|---|
| INC-1 `ob-break-port` | | | | |
| INC-2 `ob-break-exit` | | | | |
| INC-3 `ob-break-crashloop` | | | | |
| INC-4 `ob-break-blank` | | | | |

<details>
<summary>💡 <b>Click to view</b> — hints, if you are stuck for more than 3 minutes on one incident</summary>

- `docker ps -a` shows the **state** (Created, Exited, Restarting) and the **exit code**.
- `docker logs <name>` shows what the process said before it died.
- `docker inspect <name> --format '{{json .Mounts}}'` shows what is mounted where.
- `docker inspect <name> --format '{{.RestartCount}} {{.State.ExitCode}} {{.State.Error}}'`
- A container lives only as long as its **main process** runs in the foreground.

</details>

When you are done: `./break.sh reset`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Make sure `ob-promo-web` is running and healthy, create `verify.sh`, and run it:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 01-01 — auto-checks. Prints ✅/❌ per check, a score out of 100,
# and saves the result to $WORK/verify-result.txt.
set -u
WORK="${WORK:-$HOME/labs/lab-01-01}"
mkdir -p "$WORK"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""

line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <description> <hint> <function>
  local pts=$1 desc=$2 hint=$3 fn=$4
  case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then
    case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
W=ob-promo-web

c_no_sudo()     { docker info; }
c_engine()      { ! docker info --format '{{.OperatingSystem}}' | grep -qi 'docker desktop' && [ "$(docker context show)" = "default" ]; }
c_systemd()     { [ "$(ps -p 1 -o comm=)" = "systemd" ] && systemctl is-enabled docker; }
c_plugins()     { docker compose version && docker buildx version; }
c_healthy()     { [ "$(ci $W '{{.State.Status}}')" = "running" ] && [ "$(ci $W '{{if .State.Health}}{{.State.Health.Status}}{{end}}')" = "healthy" ]; }
c_restart()     { [ "$(ci $W '{{.HostConfig.RestartPolicy.Name}}')" = "unless-stopped" ]; }
c_limits()      { [ "$(ci $W '{{.HostConfig.Memory}}')" = "134217728" ] && [ "$(ci $W '{{.HostConfig.NanoCpus}}')" = "500000000" ]; }
c_readonly()    { [ "$(ci $W '{{.HostConfig.ReadonlyRootfs}}')" = "true" ] && [ -n "$(ci $W '{{range $k, $v := .HostConfig.Tmpfs}}{{$k}} {{end}}')" ]; }
c_logs()        { [ "$(ci $W '{{.HostConfig.LogConfig.Type}}')" = "local" ] || ci $W '{{index .HostConfig.LogConfig.Config "max-size"}}' | grep -q '[0-9]'; }
c_health_cfg()  { [ -n "$(ci $W '{{if .Config.Healthcheck}}{{.Config.Healthcheck.Test}}{{end}}')" ]; }
c_page()        { curl -fsS --max-time 5 http://localhost:8080 | grep -qi '<title>.*Orbit Bazaar'; }
c_labels()      { [ "$(ci $W '{{index .Config.Labels "app"}}')" = "orbit-bazaar" ] && ci $W '{{index .Config.Labels "owner"}}' | grep -qv '^<no value>$'; }
c_leftovers()   { [ -z "$(docker ps -aq --filter name='^ob-promo-trial$' --filter name='^ob-inspect-demo$' --filter name='^ob-oom-test$' --filter name='^ob-cpu-test$' --filter name='^ob-break-')" ]; }

line "Lab 01-01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
command -v docker >/dev/null 2>&1 || { line "❌ docker command not found — finish Part A first."; exit 1; }
check 10 "Docker works without sudo"                    "Step 4: usermod -aG docker, then open a new terminal" c_no_sudo
check 5  "Docker Engine (not Docker Desktop) is in use" "docker context use default; quit Docker Desktop" c_engine
check 5  "systemd is PID 1 and docker.service enabled"  "Steps 1 and 3" c_systemd
check 5  "Compose and Buildx plugins installed"         "Step 3 package list" c_plugins
check 10 "ob-promo-web is running and healthy"          "Step 10; docker logs ob-promo-web" c_healthy
check 10 "Restart policy is unless-stopped"             "--restart unless-stopped" c_restart
check 10 "Limits: 128 MiB memory and 0.5 CPU"           "--memory 128m --memory-swap 128m --cpus 0.5" c_limits
check 10 "Read-only root filesystem with tmpfs mounts"  "--read-only and the three --tmpfs flags" c_readonly
check 10 "Log rotation configured"                      "--log-opt max-size=10m --log-opt max-file=3" c_logs
check 5  "Health check configured"                      "--health-cmd ..." c_health_cfg
check 10 "Promo page served on http://localhost:8080"   "Bind mount of \$WORK/promo, port 8080" c_page
check 5  "Labels app, env and owner"                    "--label app=orbit-bazaar --label env=dev --label owner=platform" c_labels
check 5  "No leftover containers from Parts B, C, break" "docker rm -f the ob-promo-trial / ob-*-test / ob-inspect-demo / ob-break-* containers" c_leftovers
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"
echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

**🔍 What the script does**

- It inspects your real setup — Docker install, systemd, and every production setting of
  `ob-promo-web` — and prints ✅ or ❌ per check, with a hint for each ❌.
- It saves the result to `~/labs/lab-01-01/verify-result.txt`, which you submit. Run it as often as
  you like.

| Check | Points |
|---|---|
| Docker works without sudo · Engine (not Desktop) · systemd + service enabled · plugins | 25 |
| `ob-promo-web` running and healthy | 10 |
| Restart policy · limits · read-only + tmpfs · log rotation · health check | 45 |
| Page served on 8080 · labels · no leftover containers | 20 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

Save in `~/labs/lab-01-01/`:

1. `verify-result.txt` from Final Verification
2. `evidence.md` with your one-sentence answers for Step 8 (*what is a container?*) and Step 9 (*can
   one container take the server down?*)
3. `incidents.md` from Break it & Fix it
4. A browser screenshot of the Flash Sale page served by `ob-promo-web`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — Set Production Defaults for the Whole Engine, and Restart It Without Downtime

Every engineer remembering `--log-opt` on every `docker run` is not a strategy. Production hosts set
defaults once, in `/etc/docker/daemon.json`:

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true
}
EOF
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl restart docker
docker info --format 'LiveRestore={{.LiveRestoreEnabled}} DefaultLogDriver={{.LoggingDriver}}'
```

Now restart the engine again and watch `ob-promo-web`'s process:

```bash
docker inspect --format 'Before: PID {{.State.Pid}}' ob-promo-web
sudo systemctl restart docker
docker inspect --format 'After:  PID {{.State.Pid}}' ob-promo-web
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080
```

**🔍 What it does**

- `log-driver: local` is a compact, rotated log format; it becomes the default for **new** containers.
  Existing containers keep the settings they were created with.
- `live-restore: true` keeps containers running while `dockerd` restarts — this is what the
  `containerd-shim` "guard" makes possible. It allows engine upgrades and config changes without an
  outage.
- `dockerd --validate` checks the file **before** a restart; a typo in `daemon.json` stops the engine
  from starting at all.

✅ **Expected:** `configuration OK`, `LiveRestore=true DefaultLogDriver=local`, and the **same PID**
before and after the second restart, with `HTTP 200`.

### E2 — See Why the docker Group Equals Root

```bash
docker run --rm -v /etc:/host-etc:ro "$NGINX_IMAGE" head -3 /host-etc/shadow
```

Your normal user cannot read `/etc/shadow` (password hashes) — but through Docker, it just did.

**Discuss:** Who should be in the `docker` group on a production server? What would you use instead
for developers who only need to read logs? (Lab 07-01: rootless Docker; Lab 08-01: SSM Session Manager
and audit.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ps -p 1` prints `init` after editing `wsl.conf` | WSL was not restarted, or WSL is too old | PowerShell: `wsl --update`, then `wsl --shutdown`, reopen Ubuntu |
| `docker: command not found` after Step 3 | Install failed partway | Re-run Step 3 and read the first error `apt` prints |
| `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock` | The `docker` group is not active in this terminal yet | `newgrp docker`, or close all Ubuntu terminals and reopen; check with `id -nG` |
| `Cannot connect to the Docker daemon` / `failed to connect to the docker API` | `docker.service` is not running | `sudo systemctl start docker`; `sudo journalctl -u docker --no-pager -n 30` for the reason |
| `dockerd` fails with `iptables` errors in the journal | The WSL kernel and Ubuntu's iptables variant do not match | `sudo update-alternatives --set iptables /usr/sbin/iptables-legacy`, then `sudo systemctl restart docker` |
| `docker info` shows `Docker Desktop`, or `docker context show` is `desktop-linux` | Docker Desktop's WSL integration is still on | Quit Docker Desktop, turn off WSL integration for Ubuntu, `docker context use default` |
| `toomanyrequests: You have reached your pull rate limit` | Docker Hub limits anonymous pulls per IP — a whole classroom behind one IP hits it fast | `docker login` with a free Docker Hub account; the trainer can share a `docker save` file of the images |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | Another container (or program) uses port 8080 | `docker ps --filter publish=8080`; remove the old container or use another host port |
| Browser cannot open `http://localhost:8080`, but `curl` in Ubuntu works | WSL localhost forwarding is off or blocked (VPN, firewall, custom `.wslconfig`) | Try `http://<WSL IP>:8080` (`hostname -I` shows it); check `.wslconfig` networking settings; disconnect VPN |
| Pasting a **Click to view** block does nothing, or the terminal shows `>` and waits | The block was copied without its last line (`BREAK_SH`, `VERIFY_SH` or `EOF`) | Press `Ctrl+C`, copy the **whole** block again — from `cat >` to `chmod` |
| `ob-promo-web` exits at once with `Read-only file system` in `docker logs` | A `--tmpfs` flag is missing or mistyped | Compare the flags with Step 10; Nginx needs `/var/cache/nginx`, `/run` and `/tmp` writable |
| Health stays `(health: starting)` or goes `(unhealthy)` straight away | The page is missing, or the health check uses `localhost`/`curl` | Check `ls $WORK/promo`; use the exact `--health-cmd` from Step 10 |
| Page shows **403 Forbidden** in Part D | The bind-mount source folder is empty or mistyped — Docker creates a missing folder automatically | `docker inspect ob-promo-web --format '{{json .Mounts}}'`; fix the path and recreate the container |
| Step 9b CPU shows far below 50% | Laptop power-saving or other heavy apps | Plug in the charger; close other heavy apps; run `docker stats` again |
| Step 12c: container not back after `wsl --shutdown` | `docker.service` is not enabled, or the restart policy is wrong | `systemctl is-enabled docker`; `docker inspect ob-promo-web --format '{{.HostConfig.RestartPolicy.Name}}'` |
| Containers stop when you close all Ubuntu windows | WSL shuts its VM down when idle — your laptop is not a server | Expected. Production runs on a real Linux server (Lab 08-01) |
| E1: `docker.service` fails after editing `daemon.json` | Invalid JSON or an unknown option | `sudo dockerd --validate --config-file /etc/docker/daemon.json`, fix, restart |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

> Keep **Docker Engine** installed — every lab uses it. Keep the `nginx:1.28-alpine` image; the
> assignment and Lab 01-02 use it. Run cleanup **after** you have saved `verify-result.txt`.

```bash
docker rm -f ob-promo-web 2>/dev/null
docker ps -a --filter label=app=orbit-bazaar --format '{{.Names}}'
docker system df
```

**🔍 What the commands do**

- `docker rm -f` removes the production container; your page files stay in `~/labs/lab-01-01`.
- `--filter label=app=orbit-bazaar` finds anything still carrying the lab's label — this is why labels
  matter for cleanup on real servers.
- `docker system df` shows how much disk images, containers, volumes and build cache use.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| No lab containers | `docker ps -a --filter label=...` | No output |
| Image kept | `docker system df` | `Images` shows at least 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An **image** is a read-only template; a **container** is a running instance with a thin writable
  layer that disappears when the container is removed.
- A container is a **Linux process** — namespaces limit what it **sees**, cgroups limit what it
  **uses**. It is not a VM, and it shares the host's kernel.
- Docker = CLI → `dockerd` → `containerd` → `runc`; the shim keeps containers alive while the engine
  restarts.
- **Exit code 137 + `OOMKilled=true`** means the container hit its memory limit.
- A production container always has: a pinned image, restart policy, memory/CPU/PID limits, a
  read-only root filesystem (with tmpfs where needed), a health check, log rotation and labels.
- Docker **reports** unhealthy containers but does not restart them; something else must act on it.
- The `docker` group is root-equivalent — treat it like `sudo`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

### The Docker host

- Install Docker Engine from **Docker's apt repository**, never from distro packages, and pin the
  version (`apt-mark hold docker-ce docker-ce-cli containerd.io`) so upgrades are planned.
- Set host-wide defaults in `daemon.json`: log rotation, `live-restore`, and (later) default address
  pools. Validate before every restart.
- Keep the `docker` group for administrators only; consider rootless Docker where possible.
- Put `/var/lib/docker` on its own disk on servers, so a full container disk does not stop the OS.

### Every container

- Pin images to a version (and, from Lab 02-01, a **digest**). Never deploy `:latest`.
- Always set `--memory` (with `--memory-swap` equal to it), `--cpus` and `--pids-limit`.
- Run `--read-only` and add tmpfs only where the app must write; keep data in volumes.
- Add a health check that tests the real service, and make something act on it.
- Rotate logs, add ownership labels, and use `unless-stopped` for services, `on-failure:N` for jobs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Exit codes, signals and the PID 1 problem in depth | Why some containers ignore `docker stop` | Needs the basics first | Lab 01-02 (L02) |
| Tags, digests and image layers | Make deployments repeatable | Next step after running images | Lab 02-01 (L03) |
| Building your own images | Bake the page into an image instead of mounting it | Dockerfiles have their own chapter | Lab 02-02 to Lab 03-02 |
| Volumes | Durable storage managed by Docker | A bind mount was enough for a static page | Lab 05-01 |
| Networks and reverse proxies | Connect containers to each other | One container needs no network design | Lab 05-02 |
| Non-root users, capabilities, rootless Docker | Least privilege | Builds on image and runtime basics | Labs 03-02 and 07-01 |
| Docker Desktop | GUI + VM for Windows and macOS | Licence for larger companies; prod servers run Docker Engine | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Linux post-installation steps (docker group, start on boot)](https://docs.docker.com/engine/install/linux-postinstall/)
- [Use systemd in WSL](https://learn.microsoft.com/windows/wsl/systemd)
- [`docker container run` reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [Resource constraints (memory, CPU)](https://docs.docker.com/engine/containers/resource_constraints/)
- [Start containers automatically (restart policies)](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Configure logging drivers](https://docs.docker.com/engine/logging/configure/)
- [Live restore](https://docs.docker.com/engine/daemon/live-restore/)
- [Docker security — daemon attack surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface)
- [Official Nginx image](https://hub.docker.com/_/nginx)
- [Docker Desktop licence agreement](https://docs.docker.com/subscription/desktop-license/)

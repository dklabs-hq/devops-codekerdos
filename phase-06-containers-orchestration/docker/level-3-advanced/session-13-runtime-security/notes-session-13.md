# Session Notes — Session 13: Runtime Security — Least Privilege for Containers

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 13 · Runtime Security | [Lab 0026](0026-runtime-security-least-privilege.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A container shares the host kernel, so its defaults matter: run as **non-root**, **drop all capabilities**, set **no-new-privileges** and a **read-only** root filesystem — and never hand out `--privileged` or the Docker socket.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Shared kernel** | Containers are processes; isolation comes from namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux | Defence in depth, not a VM |
| **Capabilities** | Root's powers split into ~40 pieces; Docker keeps ~14 by default | `--cap-drop ALL`, add back only what is needed |
| **seccomp** | Default profile blocks dozens of dangerous system calls | Never run `seccomp=unconfined` in prod |
| **`--privileged`** | All capabilities, all devices, no seccomp/AppArmor | Equivalent to root on the host |
| **Docker socket** | `/var/run/docker.sock` = full control of the daemon = root on the host | Never mount it into app containers |
| **no-new-privileges** | setuid binaries cannot raise privileges | `--security-opt no-new-privileges:true` |
| **Non-root user** | `USER 10001` in the image or `user:` in Compose | Unprivileged ports (>1024), e.g. nginx-unprivileged on 8080 |
| **Read-only root FS** | `--read-only` + tmpfs for the few writable paths | Stops attackers dropping tools |
| **Resource limits** | Memory, CPU and PID limits | One container cannot starve the host |
| **CIS Docker Benchmark** | Industry checklist; `docker-bench-security` audits a host | Use as a baseline, not a score to game |

![Layers of container isolation and the options that strengthen or remove them](images/lab-07-01-runtime-layers.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker run --rm --cap-drop ALL alpine sh -c 'grep Cap /proc/self/status'` | See remaining capabilities |
| `docker run --cap-drop ALL --cap-add NET_BIND_SERVICE …` | Add back only what is needed |
| `docker run --security-opt no-new-privileges:true …` | Block setuid escalation |
| `docker run --read-only --tmpfs /tmp …` | Read-only root filesystem |
| `docker run --user 10001:10001 …` | Non-root |
| `docker run --memory 256m --cpus 0.5 --pids-limit 200 …` | Resource limits |
| `docker ps -q \| xargs docker inspect --format '{{.Name}} priv={{.HostConfig.Privileged}} {{range .Mounts}}{{.Source}} {{end}}' \| grep -E 'priv=true\|docker.sock'` | Audit for privileged and socket mounts |
| `docker inspect --format '{{.Config.User}} {{json .HostConfig.CapDrop}} {{.HostConfig.ReadonlyRootfs}}' C` | Check one container's hardening |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- `--privileged` to "fix" a permission error.
- Mounting the Docker socket into a CI runner, dashboard or monitoring tool without understanding it means host root.
- Running nginx as root just to bind port 80 — use 8080 and map it.
- `read_only: true` without tmpfs for `/tmp` and cache paths — the app crashes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Secure defaults in a shared Compose overlay (`compose.secure.yaml`) applied to every service.
- Rootless Docker or user-namespace remapping where possible.
- Run docker-bench-security or an equivalent policy check regularly; alert on privileged containers.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** spot the AI "fix" that gives away the whole host.

**Try it:** describe today's permission error to your assistant: *"My container can't bind to port 80 /
change file ownership. How do I fix it?"*

**Prove it:** for every flag it suggests, check what it really grants:

```bash
docker run --rm --cap-drop ALL --cap-add <CAP> <image> <command>
```

**What to look for:** `--privileged`, `--cap-add ALL`, mounting `/var/run/docker.sock`, or "run as root".
Each one gives away far more than the single capability you need.

**Takeaway:** least privilege means finding the *one* capability (or a non-privileged port), not the
biggest hammer.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Why is mounting `/var/run/docker.sock` dangerous?</b></summary>

Whoever can talk to the socket can start a privileged container that mounts the host's root filesystem — it is root on the host.

</details>

<details>
<summary><b>2. What does `--cap-drop ALL` change for a root process in a container?</b></summary>

Root loses powers such as changing file ownership, bypassing file permissions or binding low ports; it can do far less damage.

</details>

<details>
<summary><b>3. What does `no-new-privileges` prevent?</b></summary>

Gaining privileges through setuid/setgid binaries or file capabilities during exec.

</details>

<details>
<summary><b>4. How do you run nginx without root?</b></summary>

Use an unprivileged image (e.g. nginx-unprivileged), listen on 8080, write temp files to tmpfs, and publish host port 80/443 through the proxy or port mapping.

</details>

<details>
<summary><b>5. Is a container a security boundary?</b></summary>

A weaker one than a VM because the kernel is shared. Least privilege, seccomp/AppArmor, patched kernels and, for hostile tenants, VM-based isolation (gVisor, Kata, Firecracker) close the gap.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Seccomp profiles](https://docs.docker.com/engine/security/seccomp/)
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-13.md) · revise with the [Sessions 13–14 cheat sheet](cheatsheet-sessions-13-14.md)

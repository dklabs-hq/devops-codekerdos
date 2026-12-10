# Session Notes — Lab 01-01: Docker Engine on WSL2 & Your First Production Containers

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 1 · Docker Foundations | 1 · Docker Engine & Containers | L01 | [Lab 01-01](lab-01-01-docker-engine-first-containers.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A container is an ordinary Linux process with walls around it — namespaces limit what it can **see**, cgroups limit what it can **use** — and a production container always runs with a restart policy, limits, a read-only root filesystem, a health check, log rotation and labels.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Image** | Read-only template: the app plus everything it needs | Never changes; you start containers from it |
| **Container** | A running instance of an image with a thin writable layer on top | The writable layer is deleted with the container |
| **Docker Engine** | `docker` CLI → `dockerd` → `containerd` → `runc`; a shim stays with each container | Docker Desktop is not needed on Linux servers |
| **Namespaces** | Give a process its own view of PIDs, network, hostname, mounts | What a container can **see** |
| **cgroups** | Kernel limits for memory, CPU and number of processes | What a container can **use** |
| **Exit code 137** | The process received SIGKILL (128 + 9) | `OOMKilled=true` → it hit its memory limit |
| **Restart policy** | `no`, `on-failure[:N]`, `always`, `unless-stopped` | `unless-stopped` respects a manual stop |
| **Health check** | A command Docker runs inside the container on a schedule | Docker **reports** unhealthy; it does not restart it |
| **docker group** | Members can use the Docker socket | Equal to root on the host — admins only |

![VMs vs containers, the docker run chain, namespaces and cgroups](images/lab-01-01-concepts.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `sudo systemctl enable --now docker` | Start Docker Engine now and at every boot |
| `docker run -d --name web -p 8080:80 nginx:1.28-alpine` | Run a container in the background and publish a port |
| `docker ps -a --format 'table {{.Names}}\t{{.Status}}'` | List all containers with chosen columns |
| `docker logs --tail 20 web` | Show what the main process printed |
| `docker exec -it web sh` | Open a shell inside a running container |
| `docker cp file web:/path` | Copy a file into a container |
| `docker inspect --format '{{.State.Pid}}' web` | Read one value from the container's JSON |
| `docker stats --no-stream` | CPU, memory and PIDs per container, once |
| `--memory 128m --memory-swap 128m --cpus 0.5 --pids-limit 100` | Hard resource limits |
| `--read-only --tmpfs /run --tmpfs /tmp` | Read-only root filesystem with small writable memory folders |
| `--health-cmd ... --health-interval 10s` | Define a health check at run time |
| `--log-opt max-size=10m --log-opt max-file=3` | Rotate the container's log file |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Editing files inside a running container — they disappear when it is removed. Use a bind mount, a volume or bake them into the image.
- Running without `--memory`: one leaking container can take the whole host down.
- Using `localhost` in an Alpine health check — it may resolve to IPv6 `::1`; use `127.0.0.1`.
- Expecting Docker to restart an *unhealthy* container — plain Docker only marks it.
- Installing Docker Desktop **and** Docker Engine in WSL — two engines, confusing contexts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Install Docker Engine from Docker's apt repository and pin its version; never from distro packages.
- Every container: pinned image, `unless-stopped`, memory/CPU/PID limits, `--read-only`, health check, rotated logs, owner labels.
- Keep the `docker` group to administrators; set defaults such as log rotation in `/etc/docker/daemon.json`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. What is the difference between a container and a virtual machine?</b></summary>

A VM runs its own kernel on virtual hardware; a container is a process on the host kernel, isolated by namespaces and limited by cgroups. Containers start in under a second and are MBs, VMs take minutes and GBs, but VMs give stronger isolation.

</details>

<details>
<summary><b>2. A container exited with code 137. What happened, and how do you find out why?</b></summary>

It received SIGKILL. `docker inspect --format '{{.State.OOMKilled}}'` tells you whether the kernel killed it for memory (true) or something else did — for example `docker stop` after its grace period.

</details>

<details>
<summary><b>3. Why is membership of the docker group dangerous?</b></summary>

Anyone who can talk to the Docker socket can start a container that mounts the host's root filesystem or runs privileged — effectively root on the host.

</details>

<details>
<summary><b>4. What do `--read-only` and `--tmpfs` give you?</b></summary>

An attacker or bug cannot modify the container's files; only the small in-memory folders you explicitly allow are writable, and they vanish on restart.

</details>

<details>
<summary><b>5. Your container shows `(unhealthy)` but keeps running. Why, and what would you do in production?</b></summary>

Docker only reports health. Something must act on it: a load balancer health check, an orchestrator, Compose `depends_on: service_healthy`, or monitoring with an alert.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [docker container run reference](https://docs.docker.com/reference/cli/docker/container/run/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-01-01-docker-engine-first-containers.md) · revise with the [Chapter 01 cheat sheet](cheatsheet-01-docker-engine-containers.md)

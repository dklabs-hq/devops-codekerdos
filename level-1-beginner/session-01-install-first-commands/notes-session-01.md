# Session Notes — Session 1: Install Docker & First Commands

| Level | Session | Labs | Read time |
|---|---|---|---|
| 1 · Beginner | 1 of 19 | [0000](0000-pre-class-setup-wsl2.md) (before class) · [0001](0001-install-docker-engine-wsl2.md) · [0002](0002-docker-command-basics.md) · [0003](0003-first-web-container.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Docker packs an app and everything it needs into an **image**; a **container** is a running copy of
that image, which is just an ordinary Linux process with walls around it, and anything you change
inside it disappears when it's removed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why containers? Image, container, registry, engine |
| 0:10–0:40 | Lab [0001](0001-install-docker-engine-wsl2.md): install Docker Engine, first container, no `sudo`, reboot test |
| 0:40–1:15 | Lab [0002](0002-docker-command-basics.md): daily commands, life of a container |
| 1:15–1:45 | Lab [0003](0003-first-web-container.md): web server, ports, logs, `exec`, `cp`, stop vs remove |
| 1:45–2:00 | Recap and [quiz](quiz-session-01.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit every lab's `verify-result.txt`
> before Session 2.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Image** | Read-only package: the app, its libraries and settings | A recipe card. It never changes |
| **Container** | A running copy of an image, plus a thin **writable layer** | Many containers can come from one image |
| **Registry** | A store for images, like Docker Hub (`docker.io`) | `docker pull` downloads, `docker push` uploads (Session 4) |
| **Tag** | The version part of an image name: `ubuntu:24.04` | Always pin it. No tag means `latest`, which changes |
| **Docker Engine** (`dockerd`) | The background service that pulls images and runs containers | The `docker` command is only a client |
| **Container vs VM** | A VM has its own kernel; a container shares the host's kernel | Containers start in about a second and are small |
| **Main program** | The command a container runs (e.g. `nginx`, `sleep`) | The container lives exactly as long as it runs |
| **Stop vs remove** | `stop` keeps the container and its files; `rm` deletes both | Containers are **disposable** |
| **Port publishing** | `-p 8080:80` = HOST port 8080 → CONTAINER port 80 | One host port, one container |
| **Namespaces / cgroups** | What a container can **see** / what it can **use** | A container is an ordinary process |
| **docker group** | Members can use the Docker socket without `sudo` | Same as root. Admins only on servers |

![How Docker is put together](images/0001-docker-architecture.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `sudo systemctl enable --now docker` | Start Docker Engine now and at every boot |
| `docker version` / `docker info` | Client and engine versions / engine facts |
| `docker pull ubuntu:24.04` | Download an image without running it |
| `docker image ls` | List local images (`EXTRA` = `U` when in use) |
| `docker run --rm ubuntu:24.04 <cmd>` | One-off container, deleted when it finishes |
| `docker run -it --name ob-shell ubuntu:24.04 bash` | Interactive container with a shell |
| `docker run -d --name ob-welcome -p 8080:80 nginx:1.30-alpine` | Background container with a published port |
| `docker ps` / `docker ps -a` | Running containers / all containers |
| `docker logs -f --tail 20 <name>` | Follow the last 20 log lines |
| `docker exec -it <name> sh` | Open a shell in a running container |
| `docker cp <file> <name>:<path>` | Copy a file into (or out of) a container |
| `docker stop` / `docker start -ai` | Stop gracefully (SIGTERM, then SIGKILL after 10 s) / start again |
| `docker inspect --format '{{.State.Status}}' <name>` | One value from the full details |
| `docker rm <name>` / `docker rm -f <name>` | Remove a stopped / any container |
| `docker image rm ubuntu:24.04` | Remove an image no container uses |
| `docker system df` | Disk used by images, containers, volumes, cache |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Installing Ubuntu's `docker.io` or Docker Desktop | Old or different engine; not what servers run | Docker Engine from Docker's repository (lab 0001) |
| Forgetting to open a new terminal after `usermod -aG docker` | `permission denied … docker.sock` | Close all Ubuntu tabs, open a new one |
| `docker pull ubuntu` (no tag) | You get `latest`, which changes without warning | `ubuntu:24.04` |
| `docker run -d ubuntu:24.04` with no long-running program | Container exits immediately | Give it a main program that keeps running |
| `-p 80:8080` instead of `-p 8080:80` | Nothing answers: Nginx listens on 80 inside | HOST first, CONTAINER second |
| Changing files inside a container and expecting them to last | Gone after `docker rm` | Bake into the image (S3–S4) or use a volume (S5) |
| `docker system prune -a` on a shared machine | Deletes other people's stopped containers and images | Remove by name or label |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Servers run **Docker Engine**, installed from Docker's repository, often pinned to an exact version.
- The `docker` group is **admins only**. Deployments go through pipelines, not people typing `docker run`.
- `/etc/docker/daemon.json` sets engine-wide defaults such as **log rotation**, and is validated
  (`dockerd --validate`) before every restart.
- Production containers are never fixed by hand inside. Fix the image and replace the container.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** use AI to *explain* Docker, and catch it when it invents things.

**Try it** (any AI assistant):

```text
Explain what "docker run -d --name web -p 8080:80 nginx:1.30-alpine" does, flag by flag.
Then tell me the docker run flag that limits a container's disk usage to 1 GB.
```

**Prove it:**

```bash
docker run --help | grep -E -- '--detach|--name|--publish'
docker run --help | grep -iE 'disk|storage'
```

**What to look for:** the first answer is usually right. The second often **invents** a flag (such as
`--disk-limit`) or gives one that works only with special storage drivers. `docker run --help` is the
truth. If the flag isn't there, it doesn't exist.

**Takeaway:** AI explanations are a starting point; `--help`, the docs and a real run are the proof.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is the difference between an image and a container?
2. How is a container different from a virtual machine?
3. What happens, step by step, when you run `docker run hello-world` for the first time?
4. Why is adding a user to the `docker` group a security risk?
5. Your container exits immediately after `docker run -d`. What do you check?
6. What does `-p 8080:80` mean, and what happens if two containers both use `-p 8080:80`?
7. You changed a file inside a container and it's gone the next day. Why?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Docker overview](https://docs.docker.com/get-started/docker-overview/) · [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) · [What is an image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 2 — Container Lifecycle & the Production `docker run` (restart policies,
limits, health checks, log rotation, exit codes, troubleshooting).

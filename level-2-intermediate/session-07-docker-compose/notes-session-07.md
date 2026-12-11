# Session Notes — Session 7: Docker Compose

| Level | Session | Labs | Read time |
|---|---|---|---|
| 2 · Intermediate | 7 of 19 | [0019](0019-compose-full-stack.md) · [0020](0020-compose-environments.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Compose turns a stack of `docker run` commands into one reviewed file, with service-name DNS, health-checked
start order, limits, logs and labels, and layers that file for dev and prod with overrides, profiles and
file-based secrets.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 6 quiz; "40 flags in someone's shell history" |
| 0:10–1:00 | Lab [0019](0019-compose-full-stack.md): the three-tier shop as `compose.yaml`; day-two operations |
| 1:00–1:45 | Lab [0020](0020-compose-environments.md): dev/prod layers, `env_file`, secrets, profiles |
| 1:45–2:00 | Recap and [quiz](quiz-session-07.md); preview of the Mini Project |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Project** | `name:` (or the folder name) | Prefixes containers, networks, volumes |
| **Service** | One container definition | Its name is its DNS name |
| **`depends_on` + `service_healthy`** | Wait until a dependency is healthy | Needs a health check on the dependency |
| **`${VAR:?msg}`** | Required variable | Fails early with your message |
| **`up -d`** | Make reality match the file | Recreates only what changed |
| **`down` / `down -v`** | Remove containers and networks / **and volumes** | `-v` deletes data |
| **`compose.override.yaml`** | Loaded automatically | Dev extras only |
| **`-f a.yaml -f b.yaml`** | Merge files explicitly | Prod: base + prod file |
| **`docker compose config`** | Print the merged result | Review before deploying |
| **`env_file`** | Settings into the container | Not for secrets |
| **`secrets:`** | Files under `/run/secrets/` | The value never appears in `inspect` |
| **`profiles:`** | Optional services | Debug tools off by default |
| **`COMPOSE_FILE`** | Which files a plain `docker compose` uses | Pin it on servers |

![Compose file layers](images/0020-compose-layers.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker compose config [--quiet] [--services]` | Validate / show merged file / list services |
| `docker compose up -d [--build] [--scale api=2]` | Create or update the stack |
| `docker compose ps` · `logs -f <svc>` · `exec <svc> sh` · `top` · `port web 80` | Operate it |
| `docker compose restart <svc>` | Restart one service |
| `docker compose down [-v]` | Remove (and optionally delete volumes) |
| `docker compose -f compose.yaml -f compose.prod.yaml up -d` | Production deploy |
| `docker compose --profile tools up -d` | Include optional services |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Tabs or wrong indentation in YAML | Parse errors | Spaces only; `docker compose config` |
| `depends_on` without a health check | Starts too early; app fails on first connect | `condition: service_healthy` + `healthcheck:` |
| `container_name:` everywhere | Can't scale; name clashes between projects | Let Compose name containers |
| Secrets in `environment:` or `.env` committed to git | Leaked in `inspect` and in the repo | `secrets:` files, ignored by git |
| `docker compose up` on a server with a dev override | Debug ports and dev mode in production | Pin `COMPOSE_FILE`; no override on servers |
| `down -v` in a deploy script | Deletes the database | Never |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Compose files are code: reviewed, versioned, and checked with `config` before deploys.
- Servers pull versioned images; they don't build.
- Every service: health check, `restart`, limits, rotated logs, labels; only the entry point publishes.
- Secrets arrive as files; settings as environment variables; debug tools behind profiles.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** the syllabus's "AI-assisted YAML generation", done safely.

**Try it:** ask: *"Write a docker-compose.yml for an Nginx reverse proxy, a Node.js API and Redis."* If the
answer looks fine, audit this typical draft:

<details>
<summary>👉 <b>Click to view</b> — a typical AI draft</summary>

```yaml
version: "3.8"
services:
  web:
    image: nginx
    ports: ["80:80"]
    depends_on: [api]
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      - REDIS_PASSWORD=supersecret
    depends_on: [redis]
  redis:
    image: redis
    ports: ["6379:6379"]
```

</details>

**Prove it:** `docker compose config --quiet`, then score it against lab 0019's rules.

**What to look for:** obsolete `version:` key · no tags · every service published, on all interfaces · password in
`environment:` · `depends_on` without health checks · no networks, limits, log rotation or restart policy.

**Takeaway:** valid YAML ≠ a production stack. `docker compose config` checks syntax; you check security.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What does `docker compose up -d` do when only one service's image changed?
2. How do you make Compose start the API only after the database is ready?
3. What's the difference between `down` and `down -v`?
4. How do you keep dev and prod Compose settings apart without copying files?
5. Where do `.env`, `env_file` and `secrets:` values end up, and which is safe for passwords?
6. A scan finds debug ports open in production after "just `docker compose up`". What happened, and how do
   you prevent it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Compose file reference](https://docs.docker.com/reference/compose-file/) · [Startup order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Merge files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/) · [Profiles](https://docs.docker.com/compose/how-tos/profiles/) · [Secrets](https://docs.docker.com/compose/how-tos/use-secrets/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 8 — Mini Project 5A: WordPress and MySQL, built and run the production way.

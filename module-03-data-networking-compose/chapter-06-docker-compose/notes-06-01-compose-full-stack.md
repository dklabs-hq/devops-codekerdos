# Session Notes — Lab 06-01: Docker Compose — The Whole Stack in One File

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 3 · Data, Networking & Compose | 6 · Docker Compose | L11 | [Lab 06-01](lab-06-01-compose-full-stack.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

`compose.yaml` turns fifteen `docker run` commands into one reviewed file: services, networks, volumes and secrets — with **healthchecks + `depends_on: condition`** deciding the start order.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Project** | All resources Compose creates for one folder/name (`-p`, `name:`) | Prefix for containers, networks, volumes |
| **Service** | A container definition; Compose names containers `<project>-<service>-<n>` | Other services reach it by its service name |
| **Networks & volumes** | Declared at top level, created on `up` | `down` keeps volumes; `down -v` deletes them |
| **Secrets** | `secrets:` from files, mounted at `/run/secrets/<name>` | Pairs with `*_FILE` variables |
| **`depends_on` conditions** | `service_started`, `service_healthy`, `service_completed_successfully` | Order by health, not by start |
| **Healthcheck** | A command Docker runs to decide `healthy` | Required for `service_healthy` |
| **Declarative updates** | `up -d` recreates only services whose config/image changed | Edit the file, run up again |
| **One-off commands** | `compose run --rm` / `compose exec` | Migrations, shells, scripts |

![Project → services, networks, volumes, secrets and the dependency order](images/lab-06-01-compose-model.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker compose config --quiet` | Validate the file (and variables) |
| `docker compose up -d --build` | Build and start everything |
| `docker compose ps --format 'table {{.Service}}\t{{.Status}}\t{{.Ports}}'` | Status of services |
| `docker compose logs -f orders-api` | Follow one service's logs |
| `docker compose exec postgres psql -U catalog -d catalog` | Shell into a running service |
| `docker compose run --rm --no-deps catalog-api python -c '…'` | One-off command in a new container |
| `docker compose restart notifier-worker` | Restart one service |
| `docker compose up -d --build catalog-api` | Rebuild and redeploy one service |
| `docker compose down  /  down -v` | Remove stack (keep / delete volumes) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- `depends_on` without a condition — Compose waits for start, not readiness.
- Writing passwords in `environment:` instead of `secrets:`.
- `container_name:` everywhere — blocks scaling and running two projects side by side.
- `docker compose down -v` out of habit — deletes the database volume.
- Using the obsolete `version:` key and `docker-compose` (v1) commands.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Healthchecks on every long-running service; restart policies set.
- Images pinned by tag (and digest for prod), never `latest`.
- Compose is right for single-host deployments; across many hosts use an orchestrator (Kubernetes, ECS).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. What does `depends_on: condition: service_healthy` give you over plain `depends_on`?</b></summary>

The dependent service starts only after the dependency's healthcheck passes, not just after its process starts.

</details>

<details>
<summary><b>2. How do services find each other in Compose?</b></summary>

Compose puts them on a project network where the service name is a DNS name.

</details>

<details>
<summary><b>3. `docker compose down` vs `down -v`?</b></summary>

Both remove containers and networks; `-v` also removes named volumes declared in the file — i.e. the data.

</details>

<details>
<summary><b>4. You changed one service's environment. What happens on `docker compose up -d`?</b></summary>

Compose recreates only that service (and anything whose config depends on it); others keep running.

</details>

<details>
<summary><b>5. When is Compose the wrong tool?</b></summary>

When you need multi-host scheduling, self-healing across nodes, rolling updates at scale or autoscaling — that is an orchestrator's job.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Control startup order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-06-01-compose-full-stack.md) · revise with the [Chapter 06 cheat sheet](cheatsheet-06-docker-compose.md)

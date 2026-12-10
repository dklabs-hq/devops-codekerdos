# Cheat Sheet — Chapter 06: Docker Compose

> One page for revision and on-the-job reference. Covers Lab 06-01, Lab 06-02 and Assignment 06.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Everyday

| Command / setting | Use it to |
|---|---|
| `docker compose config --quiet` | validate |
| `docker compose up -d --build` | build + start |
| `docker compose ps  /  ps --all` | status |
| `docker compose logs -f SERVICE` | follow logs |
| `docker compose exec SERVICE sh` | shell |
| `docker compose run --rm --no-deps SERVICE CMD` | one-off command |
| `docker compose up -d --build SERVICE` | redeploy one service |
| `docker compose down  /  down -v` | remove (keep / delete volumes) |

## File patterns

| Command / setting | Use it to |
|---|---|
| `depends_on: { postgres: { condition: service_healthy } }` | start order by health |
| `secrets: [db_password] + X_FILE=/run/secrets/db_password` | secret as file |
| `image: ${REGISTRY:?}/catalog-api:${TAG:?set TAG}` | required variables |
| `profiles: [tools]` | optional service |
| `ports: !override ["9080:8080"]` | replace, not merge |
| `x-logging: &logging {driver: json-file, options: {max-size: 10m, max-file: "3"}}` | reusable block |
| `develop: { watch: [ {action: sync, path: ./src, target: /app} ] }` | live sync |

## Environments and releases

| Command / setting | Use it to |
|---|---|
| `docker compose up -d` | dev: base + override |
| `docker compose --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d` | prod |
| `docker compose --profile tools up -d` | with tools |
| `docker compose build && docker compose push` | release |
| `TAG=<previous> … up -d` | rollback |
| `… up -d --scale worker=3` | replicas |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- Healthchecks + `condition: service_healthy`, never `sleep`.
- Secrets in `secrets:`, config in variables, nothing secret in `.env` committed to Git.
- Prod pulls pinned images; no `build:`, no `latest`.
- Think before `down -v`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| Service starts before DB is ready | `depends_on` condition | No healthcheck/condition |
| `required variable TAG is missing` | `.env` / `--env-file` | Variable not set for this environment |
| Prod publishes extra ports | `config` output | List merged without `!override` |
| Dev tools running in prod | `config --services` | Override loaded because no `-f` given |
| Scale fails | `container_name`, fixed ports | Unique names/ports |

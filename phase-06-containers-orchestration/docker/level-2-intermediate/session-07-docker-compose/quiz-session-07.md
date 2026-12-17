# Quiz — Session 7: Docker Compose

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

In a Compose project, how does the `web` service reach the `api` service on port 3000?

- **A.** `http://localhost:3000`
- **B.** `http://api:3000`: service names are DNS names on the project's networks
- **C.** Only through a published port
- **D.** `http://orbit-bazaar:3000`

### Q2 · Apply

Which `depends_on` setting starts `api` only after `cache` passes its health check?

- **A.** `depends_on: [cache]`
- **B.** `links: [cache]`
- **C.** `depends_on: { cache: { condition: service_healthy } }`
- **D.** `restart: on-failure`

### Q3 · Analyse

You change only the API's code, bump `APP_VERSION` and run `docker compose up -d --build`. What happens to
`cache` and `web`?

- **A.** All three containers are recreated
- **B.** The whole stack goes down first
- **C.** Compose deletes the volume
- **D.** They keep running; only `api` is rebuilt and recreated

### Q4 · Recall

What does `docker compose down -v` do that `docker compose down` doesn't?

- **A.** Deletes the project's named volumes, and the data in them
- **B.** Shows verbose output
- **C.** Removes images
- **D.** Stops containers without removing them

### Q5 · Apply

`image: ob/catalog-api:${APP_VERSION:?set APP_VERSION in .env}`. What happens if `.env` is missing?

- **A.** Compose uses `latest`
- **B.** Compose stops with `required variable APP_VERSION is missing a value: set APP_VERSION in .env`
- **C.** The image tag becomes empty and the build continues
- **D.** Compose asks for the value interactively

### Q6 · Recall

Which file does `docker compose up` load **automatically** in addition to `compose.yaml`?

- **A.** `compose.prod.yaml`
- **B.** `docker-compose.dev.yml`
- **C.** `compose.override.yaml`
- **D.** None

### Q7 · Analyse

The API needs a partner token. Which is the right way in Compose?

- **A.** `environment: PARTNER_TOKEN=abc…`
- **B.** Put it in `config/api.env` and use `env_file`
- **C.** Hard-code it in the Dockerfile with `ENV`
- **D.** A `secrets:` entry from a file, mounted at `/run/secrets/…`, and the app reads the file

### Q8 · Apply

A `redis-tools` service has `profiles: [tools]`. When does it start?

- **A.** Only when you run Compose with `--profile tools`
- **B.** Always, with the other services
- **C.** Never; profiles are for Swarm only
- **D.** Only after the other services are healthy

### Q9 · Analyse

After "just running `docker compose up -d`" on a production server, ports 3000 and 6379 are open and the
API reports `development`. What happened?

- **A.** The prod file has a bug
- **B.** Compose loaded `compose.override.yaml` automatically, adding dev settings
- **C.** Docker Engine reset its settings
- **D.** The image was rebuilt from the wrong branch

### Q10 · Apply

What's the best way to make a server always use the production file set with a plain `docker compose` command?

- **A.** Delete `compose.yaml` on the server
- **B.** Rename `compose.prod.yaml` to `compose.override.yaml` on everyone's laptop
- **C.** Set `COMPOSE_FILE=compose.yaml:compose.prod.yaml` in the server's `.env`, and keep no dev override there
- **D.** Use `--profile prod`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

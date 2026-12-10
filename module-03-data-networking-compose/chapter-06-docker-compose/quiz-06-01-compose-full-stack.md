# Quiz — Lab 06-01: Docker Compose — The Whole Stack in One File

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which command validates `compose.yaml` and shows the fully resolved configuration?

- **A.** `docker compose ps`
- **B.** `docker compose config`
- **C.** `docker compose lint`
- **D.** `docker compose check`

### Q2 · Apply

orders-api crashes because Postgres is not ready yet. The fix in Compose:

- **A.** `sleep 30` in the entrypoint
- **B.** `restart: always` only
- **C.** Start services by hand
- **D.** A Postgres healthcheck and `depends_on: postgres: condition: service_healthy`

### Q3 · Recall

How does the storefront reach the catalog API inside a Compose project?

- **A.** By the service name, e.g. `http://catalog-api:8000`
- **B.** By container IP
- **C.** By `localhost:8000`
- **D.** Through the host's published port only

### Q4 · Analyse

`docker compose down -v` was run on a server. What was lost?

- **A.** Nothing
- **B.** Named volumes declared in the file — including the database data
- **C.** Only images
- **D.** Only logs

### Q5 · Apply

Run a one-off database check in a new container without starting dependencies:

- **A.** `docker compose up`
- **B.** `docker compose start`
- **C.** `docker compose attach`
- **D.** `docker compose run --rm --no-deps catalog-api …`

### Q6 · Recall

Where does a Compose secret appear inside the container?

- **A.** As a file at `/run/secrets/<name>`
- **B.** As an environment variable
- **C.** In the image
- **D.** In `/etc/secrets.env`

### Q7 · Analyse

Why should most services NOT set `container_name:`?

- **A.** It is deprecated
- **B.** It slows startup
- **C.** Fixed names stop scaling and running two copies of the project side by side
- **D.** Compose ignores it

### Q8 · Apply

You changed only the notifier-worker's code. Redeploy just it:

- **A.** `docker compose down && up`
- **B.** `docker restart` all
- **C.** `docker compose up -d --build notifier-worker`
- **D.** `docker compose pull`

### Q9 · Recall

Which `depends_on` condition waits for a job (e.g. a migration) to finish with exit code 0?

- **A.** `service_completed_successfully`
- **B.** `service_started`
- **C.** `service_healthy`
- **D.** `service_exited`

### Q10 · Analyse

A team needs to run the app across 30 servers with autoscaling. Is Compose the right tool?

- **A.** Yes, with more YAML
- **B.** Yes, with `--scale`
- **C.** Only with Swarm v1
- **D.** No — that needs an orchestrator such as Kubernetes or ECS

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-06-01-compose-full-stack.md) first if you are unsure.

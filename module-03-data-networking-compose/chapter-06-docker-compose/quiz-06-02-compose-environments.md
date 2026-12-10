# Quiz — Lab 06-02: Compose for Dev and Prod — Overrides, Profiles, Releases

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

When is `compose.override.yaml` loaded?

- **A.** Always
- **B.** Only with `--profile override`
- **C.** Only in production
- **D.** Automatically, only when you do not pass any `-f` files

### Q2 · Analyse

Prod adds `ports: ["9080:8080"]` and now the storefront publishes both 8080 and 9080. Why?

- **A.** Port lists are merged; use `ports: !override`
- **B.** Compose bug
- **C.** The env file is wrong
- **D.** Docker caches ports

### Q3 · Recall

What does `${TAG:?set TAG}` do when TAG is missing?

- **A.** Uses `latest`
- **B.** Fails with the message "set TAG"
- **C.** Uses an empty string
- **D.** Prompts the user

### Q4 · Apply

Start Adminer, defined with `profiles: [tools]`:

- **A.** `docker compose up -d adminer --tools`
- **B.** `docker compose start tools`
- **C.** It always starts
- **D.** `docker compose --profile tools up -d adminer`

### Q5 · Apply

See the exact configuration production will run, before deploying:

- **A.** `docker compose --env-file prod.env -f compose.yaml -f compose.prod.yaml config`
- **B.** `docker compose ps`
- **C.** `cat compose.prod.yaml`
- **D.** `docker inspect`

### Q6 · Analyse

Why does the prod file not contain `build:`?

- **A.** Prod cannot build
- **B.** Builds are slower
- **C.** Prod must run the exact tested image pulled by tag/digest
- **D.** Compose forbids it

### Q7 · Recall

What does `docker compose watch` do?

- **A.** Monitors CPU
- **B.** Tails logs
- **C.** Syncs files or rebuilds services when source files change
- **D.** Restarts on crash

### Q8 · Apply

Release 1.2.1 just failed. Fastest rollback:

- **A.** Run `up -d` with `TAG=1.2.0` and the same prod files
- **B.** Rebuild 1.2.0 from Git
- **C.** Delete the volume
- **D.** Restart Docker

### Q9 · Analyse

`--scale notifier-worker=3` fails. Most likely cause:

- **A.** Workers cannot scale
- **B.** Redis is down
- **C.** Too little RAM
- **D.** The service sets `container_name` or a fixed host port

### Q10 · Recall

How do you reuse a logging block across services in one Compose file?

- **A.** Copy it
- **B.** An extension field with a YAML anchor (`x-logging: &logging`) and `logging: *logging`
- **C.** An `include:` per service
- **D.** Environment variables

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-06-02-compose-environments.md) first if you are unsure.

# Quiz — Lab 05-01: Volumes, Postgres and Backups That Restore

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which storage is deleted together with `docker rm`?

- **A.** A named volume
- **B.** A bind-mounted host folder
- **C.** An image layer
- **D.** The container's writable layer

### Q2 · Apply

After removing a Postgres container started without `-v`, where could its data still be?

- **A.** Nowhere
- **B.** In an anonymous volume created by the image's `VOLUME` instruction
- **C.** In the image
- **D.** In `/tmp`

### Q3 · Recall

Which command lists volumes that no container uses?

- **A.** `docker ps -a`
- **B.** `docker volume prune --dry-run`
- **C.** `docker system df -v --unused`
- **D.** `docker volume ls --filter dangling=true`

### Q4 · Analyse

You replaced the Postgres container but kept the volume. The seed SQL in `/docker-entrypoint-initdb.d` did not run. Why?

- **A.** Init scripts run only when the data directory is empty
- **B.** The file is broken
- **C.** Volumes disable scripts
- **D.** You need `--init`

### Q5 · Recall

Which backup is portable across machines and can restore a single table?

- **A.** A tar of the volume
- **B.** `pg_dump -Fc`
- **C.** `docker commit`
- **D.** A VM snapshot

### Q6 · Apply

Safest way to take a physical (file) backup of a Postgres volume:

- **A.** Tar it while the DB is writing
- **B.** `docker cp` the running container
- **C.** `docker export`
- **D.** Stop the database container, tar the volume with a helper container, start it again

### Q7 · Analyse

A team has nightly backups but has never restored one. The main risk:

- **A.** Nobody knows if the backups are usable or how long a restore takes
- **B.** Disk costs
- **C.** Backups are too slow
- **D.** None

### Q8 · Apply

You need fast scratch space for temporary files that must never touch disk:

- **A.** A named volume
- **B.** A bind mount to `/tmp`
- **C.** `--tmpfs /tmp:size=64m`
- **D.** The writable layer

### Q9 · Recall

Why does the lab label volumes (e.g. `backup=daily`)?

- **A.** Docker requires labels
- **B.** Labels encrypt volumes
- **C.** So scripts can find what to back up and what must never be pruned
- **D.** For faster I/O

### Q10 · Analyse

A bind mount of `./data` into Postgres fails with permission errors on the host. Most likely cause:

- **A.** The container's postgres UID does not own the host folder
- **B.** Docker bug
- **C.** Bind mounts are read-only
- **D.** The port is busy

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-05-01-volumes-postgres-backup.md) first if you are unsure.

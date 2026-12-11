# Quiz — Session 5: Storage — Bind Mounts, Volumes and tmpfs

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which mount type is the best choice for a production database's data?

- **A.** A bind mount to `/mnt/c/data`
- **B.** A named volume
- **C.** A tmpfs mount
- **D.** The container's writable layer

### Q2 · Apply

`docker run -v ~/codekerdos/labs/stie:/usr/share/nginx/html:ro nginx:1.30-alpine` (note the typo) starts fine, but
Nginx returns 403. Why?

- **A.** `-v` created an empty folder for the missing path and mounted it
- **B.** Nginx can't read read-only mounts
- **C.** Bind mounts only work with `--mount`
- **D.** The image is broken

### Q3 · Analyse

A container running as root writes `report.txt` into a bind-mounted host folder. On the host, you can't
edit it without `sudo`. What's the best fix for next time?

- **A.** `chmod 777` the whole folder
- **B.** Use a tmpfs instead
- **C.** Run the container with `--user "$(id -u):$(id -g)"`
- **D.** Copy the file with `docker cp`

### Q4 · Analyse

A Postgres container was removed with `docker rm -f` and recreated with the same command. The data is
gone. The image declares `VOLUME /var/lib/postgresql/data`. Where is the old data most likely to be?

- **A.** Deleted forever
- **B.** In a dangling anonymous volume: `docker volume ls --filter dangling=true`
- **C.** Inside the image
- **D.** In `/tmp` on the host

### Q5 · Recall

Why is a named volume **not** a backup?

- **A.** Volumes are deleted on every restart
- **B.** Volumes can't be copied
- **C.** Volumes are always stored in memory
- **D.** A bad `DELETE`, a bug or a dead disk damages the volume itself; a backup must be a separate, restorable copy

### Q6 · Apply

You added a new script to `/docker-entrypoint-initdb.d` and recreated the Postgres container with the
existing volume. The script didn't run. What's the right fix in production?

- **A.** Run the script against the running database (or use a migration tool)
- **B.** Delete the volume so the init scripts run again
- **C.** Restart Docker Engine
- **D.** Rebuild the Postgres image

### Q7 · Recall

What does `POSTGRES_PASSWORD_FILE=/run/secrets/pg_password` improve over `-e POSTGRES_PASSWORD=…`?

- **A.** The password becomes longer
- **B.** The database starts faster
- **C.** `docker inspect` shows only the file path, not the password
- **D.** Nothing; they're identical

### Q8 · Apply

What happens to files in a tmpfs mount when the container is **restarted**?

- **A.** They're kept until `docker rm`
- **B.** They're lost: tmpfs lives in memory
- **C.** They're copied to a volume
- **D.** They're written to the image

### Q9 · Analyse

Inside a container, writes fail with "No space left on device", but the host disk has 40 GB free. The
container runs `--read-only --tmpfs /cache:size=16m`. What's the most likely cause?

- **A.** Docker's disk quota
- **B.** The image is too big
- **C.** The 16 MB tmpfs at `/cache` is full
- **D.** The container needs `--privileged`

### Q10 · Recall

Why pair `--read-only` with small tmpfs mounts?

- **A.** So the container's files can't be changed, while the app can still write to the few paths it needs
- **B.** To make the image smaller
- **C.** To allow writing to `/etc`
- **D.** To share files with the host

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

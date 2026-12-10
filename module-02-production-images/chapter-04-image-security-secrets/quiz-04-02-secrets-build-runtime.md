# Quiz — Lab 04-02: Secrets in Builds and at Runtime

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Analyse

A Dockerfile does `COPY id_rsa /root/.ssh/` and later `RUN rm /root/.ssh/id_rsa`. Is the key in the image?

- **A.** No, it was deleted
- **B.** Only if the container runs
- **C.** Only on Windows
- **D.** Yes — it remains in the `COPY` layer

### Q2 · Recall

Where does a value passed with `--build-arg TOKEN=…` and used in a `RUN` show up?

- **A.** Nowhere
- **B.** In `docker history --no-trunc`
- **C.** Only in the build log on screen
- **D.** In the registry password store

### Q3 · Recall

Which command reveals a password stored with `ENV` in an image?

- **A.** `docker ps`
- **B.** `docker logs`
- **C.** `docker port`
- **D.** `docker image inspect --format '{{json .Config.Env}}' img`

### Q4 · Apply

How should Postgres receive its password in production?

- **A.** `POSTGRES_PASSWORD_FILE=/run/secrets/db_password` with the file mounted read-only
- **B.** `-e POSTGRES_PASSWORD=…`
- **C.** `ENV` in a custom image
- **D.** In `compose.yaml` as plain text

### Q5 · Analyse

Why are environment variables passed with `-e` not a safe place for secrets?

- **A.** They are encrypted badly
- **B.** Anyone with `docker inspect` or access to `/proc/<pid>/environ` can read them, and they leak into crash reports
- **C.** They expire
- **D.** They are limited to 64 characters

### Q6 · Apply

You must use a private Git token while building. The safe approach:

- **A.** `ARG GITHUB_TOKEN`
- **B.** `COPY token .` then delete it
- **C.** `ENV GITHUB_TOKEN=…`
- **D.** `RUN --mount=type=secret,id=github_token …` with `docker build --secret id=github_token,…`

### Q7 · Recall

Correct permissions for the host folder and files holding secrets:

- **A.** 700 for the folder, 600 for the files
- **B.** 777 / 666
- **C.** 755 / 644
- **D.** Any — containers ignore permissions

### Q8 · Apply

Steps to rotate the DB password with no image rebuild:

- **A.** Rebuild all images with the new password
- **B.** Delete the database volume
- **C.** `ALTER USER … PASSWORD`, update the secret file, restart the app containers
- **D.** Change it in the Dockerfile

### Q9 · Analyse

A token leaked in a public image. You rebuilt the image without it. Are you done?

- **A.** Yes
- **B.** Only if the image was popular
- **C.** No — rotate (revoke) the token; the old image may already have been pulled
- **D.** Yes, if you deleted the tag

### Q10 · Recall

Where does a BuildKit secret appear inside the `RUN` step by default?

- **A.** `/run/secrets/<id>`
- **B.** `/etc/secrets`
- **C.** As an ENV variable
- **D.** In the image config

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-04-02-secrets-build-runtime.md) first if you are unsure.

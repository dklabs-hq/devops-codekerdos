# Quiz — Lab 03-02: Production-Grade Images — the Notifier Worker

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

An image's `.Config.User` is empty. As which user does the container run?

- **A.** root
- **B.** nobody
- **C.** The user who built it
- **D.** A random UID

### Q2 · Apply

Which arrangement stops the app from modifying its own code?

- **A.** `COPY --chown=node . .` and `USER node`
- **B.** Run as root with `--read-only`
- **C.** `chmod 777 /app`
- **D.** Code copied as root (default) and `USER node`

### Q3 · Analyse

A worker's health check is `CMD pgrep node`. It reports healthy while no messages are processed. Better:

- **A.** Check the container is running
- **B.** A heartbeat check that fails when the worker loop has not updated a timestamp recently
- **C.** Remove the health check
- **D.** Increase the interval

### Q4 · Recall

`npm ci --omit=dev` differs from `npm install` because it:

- **A.** Is faster but less safe
- **B.** Updates all packages
- **C.** Ignores the lock file
- **D.** Installs exactly what the lock file says and skips dev dependencies

### Q5 · Recall

hadolint rule DL3007 warns about:

- **A.** Using the `latest` tag
- **B.** Missing health checks
- **C.** Running as root
- **D.** Large images

### Q6 · Apply

How do you put the git commit into the image metadata?

- **A.** Edit the Dockerfile before each build
- **B.** `ARG GIT_SHA` + `LABEL org.opencontainers.image.revision=$GIT_SHA`, then `--build-arg GIT_SHA=$(git rev-parse --short HEAD)`
- **C.** Set it in `docker run`
- **D.** Name the image after the commit

### Q7 · Analyse

`docker stop` on the worker takes 10 s and exits 137 even though the code handles SIGTERM. Most likely?

- **A.** The handler is too slow
- **B.** Memory limit too low
- **C.** The health check is failing
- **D.** `CMD` is in shell form or a script without `exec`, so node is not PID 1

### Q8 · Recall

Why does an image policy script exit non-zero on a violation?

- **A.** So a CI pipeline stops before the push
- **B.** To delete the image
- **C.** To restart Docker
- **D.** It is a bug

### Q9 · Apply

Which line pins the base image reproducibly?

- **A.** `FROM node:22-alpine`
- **B.** `FROM node:latest`
- **C.** `FROM node:22-alpine@sha256:<digest>`
- **D.** `FROM node`

### Q10 · Analyse

A team says: "We pinned the base digest, so we are secure forever." What is missing?

- **A.** Nothing
- **B.** A larger base
- **C.** A regular, automated update of the digest with rebuild, scan and tests
- **D.** Running as root

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-03-02-production-grade-images.md) first if you are unsure.

# Quiz — Session 4: Dockerfiles in Depth & Docker Hub

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Apply

Which Dockerfile order keeps `npm ci` cached when only the source code changes?

- **A.** `COPY . .` → `RUN npm ci`
- **B.** `COPY package.json package-lock.json ./` → `RUN npm ci` → `COPY src ./src`
- **C.** `RUN npm ci` → `COPY package.json ./` → `COPY src ./src`
- **D.** `COPY src ./src` → `COPY package*.json ./` → `RUN npm ci`

### Q2 · Recall

Why use `npm ci` with a lock file instead of `npm install`?

- **A.** It installs exactly the versions recorded in the lock file, or fails
- **B.** It's the only command that works in Alpine
- **C.** It installs the newest versions of every package
- **D.** It skips downloading packages

### Q3 · Analyse

A container is `Up (healthy)`, but `curl localhost:3001` through `-p 3001:3000` fails. The logs say
`listening on 127.0.0.1:3000`. What's wrong?

- **A.** The health check is broken
- **B.** Port 3001 is blocked by Windows
- **C.** The app listens only on the container's loopback, which `-p` can't reach; it must listen on `0.0.0.0`
- **D.** The image is missing `EXPOSE 3001`

### Q4 · Recall

An image has `ENTRYPOINT ["node", "report.js"]` and `CMD ["--day", "today"]`. What runs for
`docker run img --day 2026-12-24`?

- **A.** `--day 2026-12-24`
- **B.** `node report.js --day today --day 2026-12-24`
- **C.** `node report.js --day today`
- **D.** `node report.js --day 2026-12-24`

### Q5 · Apply

An image has only `CMD ["echo", "hello"]`. What does `docker run img date` run?

- **A.** `echo hello date`
- **B.** `date`
- **C.** `echo hello`
- **D.** It fails: `CMD` can't be overridden

### Q6 · Analyse

A start script runs `node worker.js` (without `exec`) as the image's `CMD`. Every `docker stop` takes
10 seconds and exits with 137. Why?

- **A.** The shell is process 1 and doesn't pass SIGTERM to `node`, so Docker kills it after the timeout
- **B.** Node.js always ignores SIGTERM
- **C.** The image is too large
- **D.** `USER node` prevents signals

### Q7 · Recall

Which statement about `ARG` is correct?

- **A.** `ARG` values are available in every running container
- **B.** `ARG` is the safe way to pass passwords into a build
- **C.** `ARG` exists only during the build; values used in `RUN` appear in `docker history`
- **D.** `ARG` replaces `ENV`

### Q8 · Apply

What's the safe way to sign in to Docker Hub from a script?

- **A.** `docker login -u me -p MyPassword123`
- **B.** Pipe a personal access token: `printf '%s' "$TOKEN" | docker login -u me --password-stdin`
- **C.** Put the password in the Dockerfile with `ENV`
- **D.** Copy someone else's `~/.docker/config.json`

### Q9 · Analyse

A CI machine signs in to Docker Hub successfully, but every push fails with an "insufficient scopes" or
"denied" error. Its token was created as **Read-only**. What's the fix?

- **A.** Use your account password instead
- **B.** Push with `--force`
- **C.** Make the repository public
- **D.** Use a token with **Read & Write** permission for the pushing pipeline

### Q10 · Recall

Why send QA `you/repo@sha256:…` rather than `you/repo:1.0`?

- **A.** The digest identifies exactly the bytes you tested; `1.0` may be moved to another image
- **B.** Digests download faster
- **C.** Tags only work on Docker Hub
- **D.** QA machines can't read tags

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

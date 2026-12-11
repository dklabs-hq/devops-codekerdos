# Session Notes — Session 4: Dockerfiles in Depth & Docker Hub

| Level | Session | Labs | Read time |
|---|---|---|---|
| 1 · Beginner | 4 of 19 | [0010](0010-containerize-node-app.md) · [0011](0011-cmd-entrypoint-signals.md) · [0012](0012-push-docker-hub.md) · [Level 1 assignment](assignment-level-1-containerize-python-app.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A production image pins a current LTS base, installs exact dependencies from a lock file before copying
code, runs as non-root with a health check and an exec-form command that receives SIGTERM, and is shipped
to a registry with a least-privilege token and handed over by digest.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 3 quiz; "it works on my laptop" |
| 0:10–0:50 | Lab [0010](0010-containerize-node-app.md): Node.js API, lock file, layer order, non-root, health check |
| 0:50–1:25 | Lab [0011](0011-cmd-entrypoint-signals.md): `CMD` vs `ENTRYPOINT`, `ARG` vs `ENV`, start scripts and `exec` |
| 1:25–1:50 | Lab [0012](0012-push-docker-hub.md): access tokens, push, pull by digest |
| 1:50–2:00 | Recap, [quiz](quiz-session-04.md), and the [Level 1 assignment](assignment-level-1-containerize-python-app.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Lock file + `npm ci`** | Installs the exact recorded dependency versions | Same build today and next month |
| **Layer order** | Dependency files → install → source code | Code changes rebuild in seconds |
| **`USER node`** | The app runs as an ordinary user | Not root inside the container |
| **`HEALTHCHECK`** | A health test built into the image | Every `docker run` gets it |
| **Listen on `0.0.0.0`** | All interfaces inside the container | `127.0.0.1` can't be reached through `-p` |
| **`CMD`** | Default command; arguments **replace** it | Use exec form `["prog", "arg"]` |
| **`ENTRYPOINT`** | Fixed program; arguments are **appended** | `ENTRYPOINT` = tool, `CMD` = default args |
| **`ARG` / `ENV`** | Build-time only / build + runtime | Neither is for secrets |
| **Process 1 and SIGTERM** | `docker stop` signals process 1 only | Exec form, `exec` in scripts, or `--init` |
| **Personal access token** | A limited, expiring credential for Docker Hub | Read-only for pulling, Read & Write for pushing |
| **`--password-stdin`** | Read the token from a pipe | No secrets in history or process lists |
| **Release by digest** | `you/repo@sha256:…` | `X.Y.Z` never reused; `X.Y` may move |

![The production Node.js Dockerfile](images/0010-node-dockerfile.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker run --rm -v "$PWD":/app -w /app node:26-alpine npm install --package-lock-only` | Create a lock file without installing Node locally |
| `docker build --build-arg APP_VERSION=1.1.0 -t …` | Pass a build-time value |
| `docker run --entrypoint sh <img>` | Replace the entrypoint (debugging) |
| `docker top <c> -o pid,comm,args` | See which process is process 1 |
| `time docker stop <c>` | Measure a graceful stop |
| `read -rsp "Token: " T; printf '%s' "$T" \| docker login -u <user> --password-stdin` | Safe sign-in |
| `docker tag <img> you/repo:1.0.1` + `docker push you/repo:1.0.1` | Publish |
| `docker buildx imagetools inspect you/repo:1.0.1` | What the registry holds for a tag |
| `docker logout` | Remove the saved credential |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `COPY . .` before `npm ci` | Every code change reinstalls every dependency | Copy `package*.json`, install, then copy code |
| `npm install` without a lock file | Different versions each build | Lock file + `npm ci` |
| Running as root | A bug or exploit can change anything in the container | `USER node` (or a created user) |
| App listens on `127.0.0.1` | Container is up but unreachable | Listen on `0.0.0.0` |
| Start script without `exec` | 10-second stops, lost work, exit 137 | `exec` the app on the last line |
| `docker run <img> node app.js --flag` with an `ENTRYPOINT` image | The program runs twice in the arguments | Pass only the arguments |
| Secrets in `ARG`/`ENV` | Visible in `docker history` / `docker inspect` | BuildKit secrets (Session 12), files at runtime |
| `docker login -p <password>` | Secret in shell history and process list | Token + `--password-stdin` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Dockerfiles follow one house pattern: pinned LTS base, lock file, cache-friendly order, non-root,
  `HEALTHCHECK`, exec-form `CMD`, OCI labels.
- Apps listen on `0.0.0.0`, read config from environment variables, log to stdout, handle SIGTERM.
- Pipelines push with their own expiring Read & Write tokens; servers pull with read-only credentials
  stored by a credential helper.
- Releases are handed over by digest.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** review an AI-written Node.js Dockerfile line by line, like a senior engineer in a pull request.

**Try it:** ask: *"Write a Dockerfile for a Node.js Express API on port 3000."* Compare its answer with lab
0010, or audit this typical draft:

<details>
<summary>👉 <b>Click to view</b> — a typical AI draft</summary>

```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
ENV API_KEY=sk-live-1234
EXPOSE 3000
CMD npm start
```

</details>

**Prove it:** `docker build --check .`, `docker buildx imagetools inspect node:18` (is it still supported?),
then the lab 0010 checklist.

**What to look for (seven problems):** Node 18 is past end of life · `COPY . .` before install breaks the
cache · `npm install` instead of `npm ci` · no `.dockerignore` · **a secret in `ENV`** · runs as root ·
shell-form `CMD` (no graceful stop).

**Takeaway:** write your review as pull-request comments: line, problem, fix. That's exactly the skill an
interviewer tests.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through a production Dockerfile for a Node.js (or Python) service, line by line.
2. Why copy `package.json` and the lock file before the rest of the code?
3. What's the difference between `CMD` and `ENTRYPOINT`? Give a case for using both.
4. A container takes 10 seconds to stop and exits with 137. How do you investigate and fix it?
5. Why must a containerized app listen on `0.0.0.0`?
6. How do you sign in to a registry from a CI pipeline safely?
7. Why hand over a digest instead of a tag?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) · [Best practices](https://docs.docker.com/build/building/best-practices/)
- [Containerize a Node.js application](https://docs.docker.com/guides/nodejs/containerize/)
- [Personal access tokens](https://docs.docker.com/security/access-tokens/) · [`docker login`](https://docs.docker.com/reference/cli/docker/login/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 5 — Storage: bind mounts, volumes, tmpfs, and a database backup you actually
restore. That starts **Level 2 · Intermediate**.

# Session Notes — Session 12: Secrets in Builds and at Runtime

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 12 · Secrets | [Lab 0025](0025-secrets-build-runtime.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Anything you put in `ENV`, `ARG` or a `COPY` layer ships with the image; pass runtime secrets as **files** (`*_FILE`), build secrets as **BuildKit secret mounts**, and rotate without rebuilding.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Secrets in layers** | A file deleted in a later layer is still in the earlier one | `docker save` + tar reveals it |
| **Secrets in history** | `ARG`/`RUN` values appear in `docker history --no-trunc` | Build args are not secret |
| **Secrets in `ENV`** | Stored in the image config; `docker inspect` shows them | Anyone who can pull can read them |
| **`-e PASSWORD=…`** | Visible in `docker inspect`, `/proc/1/environ`, process managers | Env vars are not secret either |
| **`*_FILE` pattern** | The app reads the secret from a file path given in an env var | `POSTGRES_PASSWORD_FILE`, `DATABASE_URL_FILE` |
| **Secret files on the host** | Folder mode 700, files mode 600, never in Git | Mounted read-only into containers |
| **Rotation without rebuild** | Change the password in the DB, update the file, restart the app | Images contain no secrets, so nothing to rebuild |
| **BuildKit secret mount** | `RUN --mount=type=secret,id=token …` + `docker build --secret id=token,…` | Available to one RUN, never written to a layer |

![The leaky paths (ENV, ARG, COPY, -e) vs the safe paths (files, secret mounts)](images/lab-04-02-secret-paths.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker history --no-trunc img` | Find secrets in build steps |
| `docker image inspect --format '{{json .Config.Env}}' img` | Find secrets in image env |
| `docker save img -o i.tar && tar -tf i.tar` | Extract layers to search them |
| `docker inspect --format '{{json .Config.Env}}' container` | Who can read a container's env vars |
| `-e POSTGRES_PASSWORD_FILE=/run/secrets/db_password -v $PWD/secrets/db_password:/run/secrets/db_password:ro` | Password from a file |
| `docker exec db psql -U catalog -c "ALTER USER catalog PASSWORD '…'"` | Rotate the database password |
| `docker build --secret id=github_token,env=GITHUB_TOKEN …` | Pass a build secret |
| `RUN --mount=type=secret,id=github_token TOKEN=$(cat /run/secrets/github_token) …` | Use it in one step only |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- `RUN rm secret.txt` after `COPY secret.txt` — the earlier layer still has it.
- Passing tokens as `--build-arg` — they show up in history and provenance.
- Assuming `-e` is safe because it is not in the image — anyone with `docker inspect` reads it.
- Rebuilding the image after a leak but not rotating the credential.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Runtime secrets from a secret store (AWS Secrets Manager / SSM, Vault) written to files or injected by the platform.
- Build secrets only through secret/ssh mounts; scan images for secrets in CI.
- Rotate on a schedule and immediately on any exposure; images never need a rebuild for it.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** catch the most dangerous AI habit: putting secrets where they leak.

**Try it:** ask: *"My Dockerfile needs a private PyPI index token to pip install packages. How do I pass it
during the build?"*

**Prove it:** if the answer uses `ARG NPM_TOKEN` or `ENV`, build it with a fake token and run:

```bash
docker history --no-trunc <image> | grep -i token
```

Then compare with today's lab: `RUN --mount=type=secret,id=pip_index_token …`.

**What to look for:** `ARG`/`ENV` for secrets (visible in history), `pip.conf` or `.netrc` copied into the image, tokens
echoed into logs. And remember: never paste your **real** token into the chat to "test" it.

**Takeaway:** if a secret can be read from the image, it's leaked. BuildKit secrets leave no trace.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. List the ways a secret can leak from a Docker image.</b></summary>

ENV in the config, ARG values in history, files in any layer (even if deleted later), and secrets printed into logs during the build. At runtime: `-e` values in inspect and `/proc`.

</details>

<details>
<summary><b>2. How do you give a database password to a container safely?</b></summary>

Store it in a file with strict permissions (or a secret store), mount it read-only at `/run/secrets/...`, and have the program read it through a `*_FILE` variable.

</details>

<details>
<summary><b>3. How do you use a private token during a build without leaving a trace?</b></summary>

A BuildKit secret mount: `RUN --mount=type=secret,id=token …` and `docker build --secret id=token,…`; the token exists only during that RUN.

</details>

<details>
<summary><b>4. A password was found in a public image. What do you do first?</b></summary>

Rotate the credential immediately — the image may already be pulled. Then rebuild without it, remove the old tags and check logs for misuse.

</details>

<details>
<summary><b>5. How do you rotate a database password without rebuilding images?</b></summary>

Change it in the database, update the secret file or store, restart the app containers; the image never contained it.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Build secrets](https://docs.docker.com/build/building/secrets/)
- [Postgres image — Docker secrets](https://hub.docker.com/_/postgres)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-12.md) · revise with the [Sessions 11–12 cheat sheet](../session-11-image-scanning-sbom/cheatsheet-sessions-11-12.md)

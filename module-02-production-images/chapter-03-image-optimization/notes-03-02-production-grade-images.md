# Session Notes — Lab 03-02: Production-Grade Images — the Notifier Worker

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 2 · Production Images | 3 · Image Optimization | L06 | [Lab 03-02](lab-03-02-production-grade-images.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A production image runs as a non-root user that cannot change its own code, stops gracefully on SIGTERM, reports its health, carries its version and commit — and a policy script checks all of that automatically.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **`USER`** | Which user the process runs as | Never root; `node`, or a numeric UID like `10001` |
| **Code owned by root** | Files copied as root, process runs as another user | The app cannot modify itself |
| **Graceful shutdown** | Handle SIGTERM: stop taking work, finish, exit 0 | Exec-form `CMD` so the app is PID 1 |
| **Heartbeat health check** | Worker writes a timestamp; the check fails if it is old | Workers have no HTTP port to probe |
| **`npm ci --omit=dev`** | Install exactly the lock file, without dev dependencies | Reproducible and smaller |
| **OCI labels from build args** | `VERSION`, `GIT_SHA`, `BUILD_DATE` → labels | Trace a running image to a commit |
| **hadolint** | Dockerfile linter (rules like DL3007 `latest`, DL3025 shell-form CMD) | Fix errors, justify kept warnings |
| **Image policy** | Script checking non-root, health check, exec form, labels, tag, size, secret-like env | Exit code ≠ 0 stops a pipeline |
| **Digest pinning of the base** | `FROM node:22-alpine@sha256:…` | Reproducible builds; updates become deliberate |

![From the audited image to the hardened, policy-checked notifier image](images/lab-03-02-hardening.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker build --build-arg VERSION=1.0.0 --build-arg GIT_SHA=$(git rev-parse --short HEAD) …` | Version and commit into labels |
| `docker inspect --format '{{.Config.User}}' img` | Which user the image runs as (empty = root) |
| `docker run --rm img id` | Prove the runtime user |
| `time docker stop ob-notifier-worker` | Measure graceful shutdown |
| `docker inspect --format '{{json .State.Health}}' c` | Health status and last results |
| `docker run --rm -i hadolint/hadolint:v2.12.0 < Dockerfile` | Lint a Dockerfile |
| `./image-policy-check.sh orbitbazaar/notifier-worker:1.0.0` | Run the organization's image policy |
| `docker buildx imagetools inspect node:22-alpine` | Find the base digest to pin |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- `USER node` but files copied with `--chown=node` everywhere — the app can rewrite its own code.
- A health check that only tests that the process exists — test real work (heartbeat, endpoint).
- `npm install` in the image — non-reproducible and includes dev dependencies.
- Treating hadolint warnings as noise — fix or justify each one.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Non-root, exec form, `HEALTHCHECK`, labels with version + commit, pinned base — every image.
- Policy check and hadolint as CI gates before the push.
- Workers: handle SIGTERM, finish the current job, exit within the grace period.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Why should containers not run as root?</b></summary>

If the app is compromised, root inside the container has more ways to escape or damage the host (capabilities, writable system paths, mounted files). A non-root user limits the blast radius.

</details>

<details>
<summary><b>2. How do you health-check a background worker with no HTTP port?</b></summary>

Have the worker update a heartbeat (file or metric) on every loop and make the health check fail if it is older than a threshold.

</details>

<details>
<summary><b>3. What makes a Node.js image reproducible?</b></summary>

A pinned base digest, a committed lock file and `npm ci` (exact versions), plus `--omit=dev` for production.

</details>

<details>
<summary><b>4. What would you put in an organization's image policy?</b></summary>

Non-root user, health check, exec-form command, required OCI labels (title, version, revision), no `latest`, a size budget, no secret-looking environment variables — enforced in CI.

</details>

<details>
<summary><b>5. Why pin the base image by digest if security updates then stop arriving?</b></summary>

So builds are reproducible and you know exactly what you ship; updates come deliberately through an automated PR, a rebuild, a scan and tests.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
- [hadolint](https://github.com/hadolint/hadolint)
- [OCI image annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-03-02-production-grade-images.md) · revise with the [Chapter 03 cheat sheet](cheatsheet-03-image-optimization.md)

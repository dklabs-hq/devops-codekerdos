# Answer Key — Assignment Level 1: Containerize a Python App & Build an Image Bill of Materials

> 🔒 Trainer and grader use only. Automatic part: 60 points. This key covers the **40 manual points**
> (build report 15 · image BOM 25).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model solution — `seller-payouts`

**`.dockerignore`**

```text
local.env
tests/
docs/
data/
__pycache__/
*.pyc
.git
Dockerfile*
.dockerignore
```

**`Dockerfile`** (digest shown as a placeholder — the learner's must be a real 64-hex digest)

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim@sha256:<64-hex digest from `docker buildx imagetools inspect python:3.13-slim`>
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
LABEL org.opencontainers.image.title="seller-payouts" \
      org.opencontainers.image.version="$APP_VERSION" \
      org.opencontainers.image.source="https://git.orbitbazaar.example/finance/seller-payouts"
COPY app.py .
USER 10001
EXPOSE 8090
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD ["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8090/health', timeout=2).status == 200 else 1)"]
CMD ["gunicorn", "--bind", "0.0.0.0:8090", "--workers", "2", "--worker-tmp-dir", "/tmp", "app:app"]
```

**Build, push, run**

```bash
cd ~/codekerdos/labs/assignment-l1/seller-payouts
docker build --build-arg APP_VERSION=1.0.0 -t orbitbazaar/seller-payouts:1.0.0 .
docker tag orbitbazaar/seller-payouts:1.0.0 localhost:5000/ob/seller-payouts:1.0.0 && docker push localhost:5000/ob/seller-payouts:1.0.0
docker run -d --name ob-seller-payouts -p 8090:8090 --read-only --tmpfs /tmp \
  --memory 192m --memory-swap 192m --cpus 0.5 --restart unless-stopped \
  --log-opt max-size=10m --log-opt max-file=3 --label app=orbit-bazaar --label owner=finance \
  orbitbazaar/seller-payouts:1.0.0
```

`USER 10001` is not required by A1–A8, but it is good practice — do not deduct either way.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model build report

| Build | Typical time (laptop, warm network) | Steps that ran |
|---|---|---|
| First build | 20–60 s | All: base pull, `pip install`, `COPY app.py`, labels |
| One line changed in `app.py` | 1–3 s | Only `COPY app.py` (and later metadata steps) — `pip install` is **CACHED** because `requirements.txt` did not change |
| Library added to `requirements.txt` | 10–40 s | `COPY requirements.txt`, `pip install` and everything after — the dependency layer changed, so every later layer is rebuilt |

**Proof that nothing leaked:** `ls -la /app` shows only `app.py` and `requirements.txt` (plus
`__pycache__` is **not** expected because of `PYTHONDONTWRITEBYTECODE`). No `local.env`, `tests`, `docs`, `data`.

**Digest pinning — model paragraph:** "A tag like `python:3.13-slim` is moved every time the image is
rebuilt, so two builds a week apart can use different bases. Pinning the digest makes every build
reproducible and lets us know exactly which base we ship. The cost is that security fixes do not arrive
automatically, so we update on purpose: a weekly job (or Dependabot/Renovate) proposes the new digest,
we rebuild, scan with Trivy and run the tests, and merge only if all pass."

## Model image BOM

Digests and sizes change with every upstream rebuild — **check the learner's digests with
`docker buildx imagetools inspect <image>` on the marking day, or accept any real digest that existed on
their submission date**. The stable facts are:

| Image | Platforms (typical) | Base OS | Default user (`.Config.User`) | Default command |
|---|---|---|---|---|
| `nginx:1.30-alpine` | amd64, arm64, arm/v6, arm/v7, 386, ppc64le, s390x | Alpine Linux 3.2x | *(empty)* → **root** (master process; workers drop to `nginx`) | `["nginx", "-g", "daemon off;"]` |
| `python:3.13-slim` | amd64, arm64, arm/v7, 386, ppc64le, s390x | Debian (12 "bookworm" or 13 "trixie", depending on build date) | *(empty)* → **root** | `["python3"]` |
| `node:26-alpine` | amd64, arm64, arm/v6, arm/v7, ppc64le, s390x | Alpine Linux 3.2x | *(empty)* → **root** (a `node` user exists but is not the default) | `["node"]` |
| `postgres:17-alpine` | amd64, arm64, arm/v6, arm/v7, 386, ppc64le, s390x | Alpine Linux 3.2x | *(empty)* → **root**; the entrypoint switches to `postgres` | `["postgres"]` |
| `redis:8.2-alpine` | amd64, arm64, arm/v6, arm/v7, 386, ppc64le, s390x | Alpine Linux 3.2x | *(empty)* → **root**; the entrypoint switches to `redis` | `["redis-server"]` |

**Model observations**

- **Shared base OS:** nginx, node, postgres and redis share Alpine — one Alpine CVE affects four of five.
- **Root by default:** all five start as root; only postgres and redis drop privileges in their entrypoint.
  Our own images must set `USER` (Sessions 9–10).
- **Critical Alpine OpenSSL bug:** update the images that expose network services first (nginx — it
  terminates the most traffic), then node/postgres/redis. Find every user with an inventory: search
  Dockerfiles for `FROM .*alpine`, list running images with
  `docker ps --format '{{.Image}}'` on each host, and scan the registry (Trivy/ECR scan) for the vulnerable
  package — that is why the BOM records **digests**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| Build report: timings & cache explanation | 9 | Three real timings; correctly names which steps re-ran and **why** (layer cache invalidation order) | Timings present, explanation shallow or partly wrong (4–6) | Missing or invented (0–2) |
| Build report: leak proof + digest process | 6 | Real `ls -la` output; a digest paragraph that includes *how* updates happen (owner/automation + scan + test) | Only "because tags change" without an update process (3) | Missing (0) |
| BOM: data | 15 | 5 rows, real index digests, correct OS/user/command, plausible layers and sizes (3 per row) | Row with 1–2 wrong cells (1–2 per row) | Row missing or invented (0) |
| BOM: observations | 10 | All three questions answered with reasoning tied to the table (shared Alpine, root defaults, inventory by digest) | Answers without reasoning (4–6) | Missing (0) |

**Common mistakes:** digest of a single-platform manifest instead of the **index** digest (accept, but
comment); "default user: node" for `node:26-alpine` (wrong — it is root); size column from `docker
image ls` on a different platform (accept with a note).

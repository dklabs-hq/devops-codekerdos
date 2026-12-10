# Answer Key — Assignment Level 3A: Image Diet & Hardening

> 🔒 Trainer and grader use only. Automatic part: 60 points. This key covers the **40 manual points**
> (diet report 20 · hardening notes 20).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model solution — Part A (`seller-dashboard`)

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE=node:26-alpine@sha256:<64-hex digest>

FROM ${NODE} AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM ${NODE}
ARG VERSION=dev
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="seller-dashboard" \
      org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$GIT_SHA"
ENV NODE_ENV=production APP_VERSION=$VERSION PORT=3000
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund && npm cache clean --force
COPY --from=build /src/dist ./dist
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
CMD ["node", "dist/server.js"]
```

`package-lock.json` comes from the fat build (the assignment's Step "lock file now exists"). Code is
copied as root and the process runs as `node` → the app cannot modify its own code (A3). The server
handles `SIGTERM`, so with exec-form `CMD` `docker stop` exits 0 (A7).

```bash
docker build --build-arg VERSION=1.0.0 --build-arg GIT_SHA=$(git rev-parse --short HEAD 2>/dev/null || echo a1b2c3d) \
  -t orbitbazaar/seller-dashboard:1.0.0 seller-dashboard
docker run -d --name ob-seller-dashboard -p 3000:3000 --read-only --memory 128m --memory-swap 128m --cpus 0.5 \
  --restart unless-stopped --label app=orbit-bazaar --label owner=seller-success orbitbazaar/seller-dashboard:1.0.0
```

### Model diet report (sizes are typical; accept real measurements within ±20%)

| Step | Change | Image size | Saved vs previous | Policy rules passing |
|---|---|---|---|---|
| 0 | `Dockerfile.fat` | ≈ 1.1–1.2 GB | — | 3/7 (exec form ✗, user ✗, health ✗, labels ✗, size ✗) |
| 1 | `node:22` → `node:26-alpine` | ≈ 230–260 MB | ≈ 900 MB | 4/7 |
| 2 | Multi-stage (only `dist` + all `node_modules`) | ≈ 220–250 MB | small | 4/7 |
| 3 | `npm ci --omit=dev` in runtime | ≈ 150–170 MB | ≈ 60–80 MB (TypeScript and `@types` gone) | 4/7 |
| 4 | `USER`, exec form, `HEALTHCHECK`, labels, digest | ≈ same | 0 (security, not size) | 7/7 |

**Which change saved the most:** the base image. `node:22` is Debian with compilers, Python and headers
(≈ 1 GB); Alpine ships musl and BusyBox only. **What next:** a distroless Node runtime or a single bundled
file (esbuild) could reach ≈ 120 MB, at the cost of no shell for debugging and a slightly different libc —
test before adopting.

## Model solution — Part B

**B1 — storefront**

```dockerfile
FROM nginxinc/nginx-unprivileged:1.28-alpine
ARG VERSION=1.0.0
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="storefront" org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$GIT_SHA"
COPY html/ /usr/share/nginx/html/
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
```

Run: `docker run -d -p 8091:8080 ob-hard-1:1.0.0 && curl -s localhost:8091 | grep "Orbit Bazaar"`.
Base already sets a non-root `USER 101` and an exec-form `CMD`.

**B2 — catalog-api**

```dockerfile
FROM python:3.13-slim
ARG VERSION=1.0.0
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.title="catalog-api" org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$GIT_SHA"
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
 && useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
COPY app/ ./app/
USER 10001
EXPOSE 8000
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Run: `docker run -d -p 8092:8000 ob-hard-2:1.0.0 && curl -s localhost:8092/products`.

**B3 — seller-payouts:** remove the `ENV PAYOUT_BANK_API_KEY=…` line entirely; copy only `app.py` and
`requirements.txt` (no `COPY . .`), add `.dockerignore`, `pip --no-cache-dir`, non-root `USER`,
`HEALTHCHECK`, labels, exec-form `CMD ["gunicorn", "--bind", "0.0.0.0:8090", "app:app"]`. If the key is
needed at runtime it is mounted as a file (`/run/secrets/bank_api_key`, Lab 0025). The notes **must**
say the key is already exposed in the old image's config/history and must be **rotated** by its owner.

**hadolint:** `DL3007` (`latest`), `DL3025` (shell-form `CMD`), `DL3042` (pip cache), `DL3045`
(`COPY` before `WORKDIR`) should all be gone. A kept `DL3018`/`DL3008` (unpinned apk/apt) is acceptable
**only** with a justification.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| Diet: real sizes for every step | 8 | All five rows measured (`docker image ls`) and the saved column is arithmetic-correct | 3–4 rows, or numbers clearly copied (3–5) | Missing (0) |
| Diet: biggest saving explained | 6 | Names the base image change and explains *why* (Debian toolchain vs Alpine/musl) | Names it without explanation (3) | Wrong (0) |
| Diet: next step with cost | 6 | A concrete next step (distroless, bundling, `--omit=optional`…) **and** its cost/risk | Next step without cost (3) | Missing (0) |
| Hardening notes: changes ↔ rule/risk | 10 | Every change for B1–B3 mapped to a policy rule (P1–P7) or hadolint ID or risk; mentions **rotation** for the B3 key | Most changes listed, some without a reason; no rotation (5–7) | List of Dockerfiles only (0–3) |
| Hardening notes: proof + kept warnings | 10 | `docker run` + `curl` output for each image; every kept warning justified | Proof for 1–2 images or unjustified warnings (4–6) | No proof (0) |

**Common mistakes:** B1 still on `nginx:latest` with `USER nginx` (fails — cannot bind port 80 as
non-root); B3 replacing the ENV with an `ARG` (still visible in history); "secret removed" without
rotation.

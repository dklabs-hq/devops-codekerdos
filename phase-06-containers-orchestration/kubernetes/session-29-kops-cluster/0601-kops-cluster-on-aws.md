# 0601 — Your Kubernetes Cluster on AWS with kops

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 29 · Cluster setup with kops | ⭐ Core 90 min (15 of them waiting for AWS) · 🚀 Stretch 15 min | 🟡 Credits: about **US$0.19 per hour, ~US$4.50 per day** while the cluster exists (one `c7i-flex.large`, two `t3.small`, a Network Load Balancer, disks, public IPs). It stays up for the whole Kubernetes track (S29–S40) | kops 1.37, kubectl 1.36, AWS CLI, S3, EC2, GitHub Actions, GHCR |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In the Docker track you ran containers on **one** machine. **Kubernetes** runs them on a **cluster** of machines and keeps them
running: you describe what you want ("three copies of the shop API, reachable as `api`"), and Kubernetes makes it so, and keeps
making it so when a container crashes or a server dies.

Today you build the cluster you'll use for the next twelve sessions, on **your own AWS account**, with **kops** (Kubernetes
Operations): the open-source tool that creates production-style clusters on AWS from one command and keeps their whole definition
in an S3 bucket.

| Piece | What it is | In your cluster |
|---|---|---|
| **Control plane** | The cluster's brain: the **API server** (everything talks to it), **etcd** (the database of the cluster's state), the **scheduler** (picks a node for each pod), the **controller manager** (keeps reality equal to what you asked for) | 1 × `c7i-flex.large` |
| **Worker nodes** | Machines that run your containers. Each runs the **kubelet** (starts the containers) and a **container runtime** (containerd) | 2 × `t3.small` |
| **CNI** | The pod network: every pod gets its own IP and can reach every other pod | Cilium |
| **API load balancer** | A Network Load Balancer in front of the API server, open **only to your IP** | 1 × NLB |
| **State store** | An S3 bucket holding the cluster's definition: kops reads it to build, change and upgrade the cluster | `ob-kops-<account>-ap-south-1` |
| **kubectl** | The command-line client. It talks to the API server with a short-lived admin certificate | your laptop |

```text
 your laptop (WSL)                       AWS ap-south-1 (your account)
 ┌──────────────────┐   HTTPS 443      ┌────────────────────────────────────────────────────┐
 │ kubectl ─────────┼─────────────────►│ NLB (only your IP) ──► control plane c7i-flex.large │
 │ kops ────┐       │                  │                         API · etcd · scheduler      │
 └──────────┼───────┘                  │                         controllers                 │
            │ reads/writes the spec    │   node 1 t3.small   node 2 t3.small   (kubelet,      │
            ▼                          │   containerd, Cilium: your pods run here)           │
   S3: ob-kops-<account>-ap-south-1    └────────────────────────────────────────────────────┘
```

> 💡 **Analogy:** kops is the **architect and builder**: the blueprint lives in S3, and kops builds or changes the house to match
> it. Kubernetes is the **building manager** who lives in the house: you tell the manager what you want, and the manager keeps it
> that way.

> 💸 **About the cost, honestly.** The cluster runs the whole track (about three weeks), which uses **roughly US$90 of your AWS
> credits** if it runs day and night. Check **Billing → Credits** now. If your credits are low, use the 🚀 pause/resume scripts in
> Step 8 between sessions (about a third of the cost), and tell the trainer. Your Phase 3 **budget alert** must still be on.

![Your kops cluster: kops on your laptop writes the cluster definition to the S3 state store and creates a VPC with one public subnet in ap-south-1a; a Network Load Balancer open only to your IP fronts the control plane (c7i-flex.large: API server, etcd with disks backed up to S3, scheduler, controller manager); two t3.small worker nodes run the kubelet, containerd and Cilium; kubectl on your laptop talks to the API through the load balancer with a 24-hour admin certificate](images/0601-kops-cluster.svg)

### Your scenario

> 🎫 **Ticket OB-6011 · from Meera:** "The shop is outgrowing single servers. We're moving to Kubernetes, on our own AWS account,
> built so we can rebuild it from scratch from one file. Nothing about it may be open to the internet except what we choose."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain the parts of a Kubernetes cluster: control plane (API server, etcd, scheduler, controllers), nodes (kubelet, runtime), CNI
- Install `kubectl` and `kops` from official releases, checking their checksums
- Create a secure kops **state store** (versioned, encrypted, private S3 bucket)
- Define, build and validate a cluster with kops, restricting the API to your IP, with short-lived credentials only
- Explore a cluster with `kubectl get / describe / top` and find what kops built in AWS
- Release container images with GitHub Actions to GHCR for the labs that follow

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Phase 3 | Your AWS account (Free plan, ap-south-1), **budget alert on**, AWS CLI v2 signed in: `aws login --remote` |
| Phase 4–5 | `gh` signed in (`gh auth status`); GHCR and image workflows ([0508](../../../phase-05-cicd/session-26-actions-devsecops/0508-actions-devsecops-pipeline.md)) |
| Docker track | Images, tags, containers, ports ([Docker track](../../docker/README.md)) |
| Tools | `curl`, `python3`, `ssh-keygen` (all in Ubuntu) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The start script checks your sign-ins, writes the cluster settings, creates an SSH key for the nodes, and publishes the shop's
code as your new repository `ob-shop-k8s`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0601
cat > ~/codekerdos/labs/0601/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0601 — Start here. Checks AWS and GitHub, writes ~/codekerdos/labs/k8s.env and the helper scripts, creates the nodes'
# SSH key, and publishes ob-shop-k8s (cloned in ~/codekerdos/labs/ob-shop-k8s) to your GitHub account. Safe to run again (it never replaces the key or the repository).
set -euo pipefail
L="$HOME/codekerdos/labs"; W="$L/0601"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v curl >/dev/null 2>&1 && command -v python3 >/dev/null 2>&1 && command -v git >/dev/null 2>&1 && command -v ssh-keygen >/dev/null 2>&1 \
  || { echo "  ✖ a tool is missing → sudo apt install -y curl python3 git openssh-client"; exit 1; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
[ "$AWS_REGION" = ap-south-1 ] || echo "  ⚠ Your default region is $AWS_REGION; this track uses ap-south-1 (Mumbai) and sets it in k8s.env"
cat > "$L/k8s.env" <<EOF
# Kubernetes track settings (lab 0601). Loaded by k8s-env.sh, k8s-login.sh and every verify.sh.
export AWS_REGION=ap-south-1
export KOPS_CLUSTER_NAME=ob-k8s.k8s.local
export KOPS_STATE_STORE=s3://ob-kops-$ACCOUNT-ap-south-1
export GHUSER=$GHUSER
EOF
ok "k8s.env (cluster ob-k8s.k8s.local, state store s3://ob-kops-$ACCOUNT-ap-south-1)"
cat > "$L/k8s-env.sh" <<'EOF'
# source ~/codekerdos/labs/k8s-env.sh — loads k8s.env and SHORT-LIVED AWS credentials for kops into THIS shell only.
. "$HOME/codekerdos/labs/k8s.env"
if CREDS=$(aws configure export-credentials --format env 2>/dev/null); then eval "$CREDS"; unset CREDS
  echo "✔ kops can use your AWS session ($(aws sts get-caller-identity --query Arn --output text | sed 's#.*/##')) until it expires"
else echo "✖ The AWS CLI isn't signed in: run  aws login --remote  then source this file again"; fi
EOF
cat > "$L/k8s-login.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-login.sh — start of every session: fresh AWS credentials for kops, a fresh 24-hour admin certificate for kubectl.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
kops export kubeconfig --admin=24h
kubectl get nodes
EOF
cat > "$L/k8s-myip.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-myip.sh — your public IP changed (home, class, phone hotspot)? Allow ONLY the new one to reach the API and SSH.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
IP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]')
kops edit cluster --unset spec.kubernetesApiAccess --unset spec.sshAccess \
  --set spec.kubernetesApiAccess="$IP/32" --set spec.sshAccess="$IP/32"
kops update cluster --yes --admin=24h
echo "✔ The API and SSH now accept only $IP/32 (give the load balancer a few seconds)"
EOF
chmod +x "$L/k8s-login.sh" "$L/k8s-myip.sh"
ok "k8s-env.sh, k8s-login.sh, k8s-myip.sh"
if [ -f "$HOME/.ssh/ob-k8s" ]; then ok "SSH key ~/.ssh/ob-k8s already exists (kept)"
else mkdir -p "$HOME/.ssh" && chmod 700 "$HOME/.ssh" && ssh-keygen -q -t ed25519 -N '' -C "ob-k8s nodes" -f "$HOME/.ssh/ob-k8s" && ok "SSH key ~/.ssh/ob-k8s created"; fi
REPO="$GHUSER/ob-shop-k8s"
if gh repo view "$REPO" --json name >/dev/null 2>&1; then
  [ -d "$L/ob-shop-k8s/.git" ] || gh repo clone "$REPO" "$L/ob-shop-k8s" -- -q
  ok "$REPO already exists (kept)"
else
  cd "$L" && rm -rf ob-shop-k8s && mkdir -p ob-shop-k8s/api ob-shop-k8s/tests ob-shop-k8s/web ob-shop-k8s/k8s ob-shop-k8s/.github/workflows && cd ob-shop-k8s
cat > api/app.py <<'APP_PY'
"""ob-shop-api: the Orbit Bazaar shop API (Phase 6, Kubernetes labs).

Configuration comes from the environment (ConfigMaps, Secrets, the downward API):
  SHOP_NAME, DISCOUNT_PERCENT      shop settings (ConfigMap)
  DB_HOST, DB_PORT, DB_NAME,       PostgreSQL; with no DB_HOST the API runs in memory mode
  DB_USER, DB_PASSWORD             (DB_PASSWORD comes from a Secret)
  POD_NAME                         set by the downward API, shown in /api/info and the logs
  FAULT_PERCENT                    fail that share of /api/products requests with HTTP 500 (for the AIOps lab);
                                   a file /etc/shop-chaos/FAULT_PERCENT (a mounted ConfigMap) overrides it, live
  PAYMENT_URL                      required from version 3.0.0 on
APP_VERSION is baked into the image at build time.
"""
import json, os, random, signal, sys, threading, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("APP_VERSION", "0.0.0-dev")
POD = os.environ.get("POD_NAME", os.uname().nodename)
PORT = int(os.environ.get("PORT", "8080"))
PRODUCTS = [("Moon-dust coffee", 349), ("Comet tea", 249), ("Nebula notebook", 199), ("Rocket socks", 299)]
STATE = {"ready": False, "stopping": False}


def log(level, msg, **kv):
    print(json.dumps({"ts": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()), "level": level, "pod": POD,
                      "version": VERSION, "msg": msg, **kv}), flush=True)


def settings():
    try:
        discount = int(os.environ.get("DISCOUNT_PERCENT", "0"))
    except ValueError:
        discount = 0
    return os.environ.get("SHOP_NAME", "Orbit Bazaar"), max(0, min(discount, 90))


def fault_percent():
    try:
        with open("/etc/shop-chaos/FAULT_PERCENT") as f:
            return float(f.read().strip() or 0)
    except (OSError, ValueError):
        return float(os.environ.get("FAULT_PERCENT", "0") or 0)


def db_mode():
    return bool(os.environ.get("DB_HOST"))


def connect():
    import psycopg
    return psycopg.connect(host=os.environ["DB_HOST"], port=int(os.environ.get("DB_PORT", "5432")),
                           dbname=os.environ.get("DB_NAME", "shop"), user=os.environ.get("DB_USER", "shop"),
                           password=os.environ.get("DB_PASSWORD", ""), connect_timeout=3)


def init_db():
    with connect() as conn:
        conn.execute("CREATE TABLE IF NOT EXISTS products (id serial PRIMARY KEY, name text UNIQUE NOT NULL, price int NOT NULL)")
        if conn.execute("SELECT count(*) FROM products").fetchone()[0] == 0:
            for name, price in PRODUCTS:
                conn.execute("INSERT INTO products (name, price) VALUES (%s, %s)", (name, price))


def products():
    _, discount = settings()
    if db_mode():
        with connect() as conn:
            rows = conn.execute("SELECT name, price FROM products ORDER BY id").fetchall()
    else:
        rows = PRODUCTS
    return [{"name": n, "price": p, "final": round(p * (100 - discount) / 100)} for n, p in rows]


def ready():
    if STATE["stopping"] or not STATE["ready"]:
        return False
    if db_mode():
        try:
            with connect() as conn:
                conn.execute("SELECT 1")
        except Exception:
            return False
    return True


class Handler(BaseHTTPRequestHandler):
    def send(self, code, body):
        data = json.dumps(body).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.send_header("X-App-Version", VERSION)
        self.end_headers()
        self.wfile.write(data)
        return code

    def route(self):
        path, _, query = self.path.partition("?")
        if path == "/healthz":
            return self.send(200, {"status": "alive"})
        if path == "/readyz":
            return self.send(200, {"status": "ready"}) if ready() else self.send(503, {"status": "not ready"})
        if path == "/api/info":
            shop, discount = settings()
            return self.send(200, {"shop": shop, "version": VERSION, "pod": POD, "discount": discount,
                                   "mode": "postgres" if db_mode() else "memory"})
        if path == "/api/products":
            if random.random() * 100 < fault_percent():
                return self.send(500, {"error": "inventory service timeout"})
            try:
                return self.send(200, {"products": products()})
            except Exception as e:
                log("error", "database error", error=type(e).__name__)
                return self.send(503, {"error": "database unavailable"})
        if path == "/api/burn":
            ms = min(int(dict(p.split("=", 1) for p in query.split("&") if "=" in p).get("ms", "100")), 2000)
            end = time.perf_counter() + ms / 1000
            n = 0
            while time.perf_counter() < end:
                n += 1
            return self.send(200, {"burned_ms": ms, "loops": n})
        return self.send(404, {"error": "not found"})

    def do_GET(self):
        start = time.perf_counter()
        code = self.route()
        if not self.path.startswith(("/healthz", "/readyz")):
            log("error" if code >= 500 else "info", "request", method="GET", path=self.path.split("?")[0], status=code,
                ms=round((time.perf_counter() - start) * 1000, 1))

    def log_message(self, *args):
        pass


def main():
    major = int(VERSION.split(".")[0]) if VERSION.split(".")[0].isdigit() else 0
    if major >= 3 and not os.environ.get("PAYMENT_URL"):
        log("error", "PAYMENT_URL is required since version 3.0.0; refusing to start")
        sys.exit(1)
    server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)

    def stop(signum, frame):
        log("info", "SIGTERM received: finishing requests, then exiting")
        STATE["stopping"] = True
        threading.Thread(target=lambda: (time.sleep(2), server.shutdown()), daemon=True).start()

    signal.signal(signal.SIGTERM, stop)
    if db_mode():
        for attempt in range(1, 31):
            try:
                init_db()
                break
            except Exception as e:
                log("warning", "database not reachable yet", attempt=attempt, error=type(e).__name__)
                time.sleep(2)
    STATE["ready"] = True
    shop, discount = settings()
    log("info", "started", port=PORT, shop=shop, discount=discount, mode="postgres" if db_mode() else "memory")
    server.serve_forever()
    log("info", "stopped")


if __name__ == "__main__":
    main()
APP_PY
cat > api/requirements.txt <<'REQ_TXT'
psycopg[binary]==3.3.11
REQ_TXT
cat > tests/test_app.py <<'TEST_PY'
import json, os, sys, threading, unittest, urllib.error, urllib.request
from http.server import ThreadingHTTPServer

sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "api"))
import app  # noqa: E402


class ApiTest(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        os.environ.pop("DB_HOST", None)
        os.environ.update(SHOP_NAME="Test Shop", DISCOUNT_PERCENT="10", FAULT_PERCENT="0")
        app.STATE["ready"] = True
        cls.server = ThreadingHTTPServer(("127.0.0.1", 0), app.Handler)
        cls.url = f"http://127.0.0.1:{cls.server.server_address[1]}"
        threading.Thread(target=cls.server.serve_forever, daemon=True).start()

    @classmethod
    def tearDownClass(cls):
        cls.server.shutdown()

    def get(self, path):
        try:
            with urllib.request.urlopen(self.url + path) as r:
                return r.status, json.load(r)
        except urllib.error.HTTPError as e:
            return e.code, json.load(e)

    def test_health_and_ready(self):
        self.assertEqual(self.get("/healthz")[0], 200)
        self.assertEqual(self.get("/readyz")[0], 200)

    def test_info(self):
        code, body = self.get("/api/info")
        self.assertEqual((code, body["shop"], body["discount"], body["mode"]), (200, "Test Shop", 10, "memory"))

    def test_products_discount(self):
        code, body = self.get("/api/products")
        self.assertEqual(code, 200)
        self.assertEqual(body["products"][0], {"name": "Moon-dust coffee", "price": 349, "final": 314})

    def test_bad_discount_is_ignored(self):
        os.environ["DISCOUNT_PERCENT"] = "ten"
        try:
            self.assertEqual(self.get("/api/info")[1]["discount"], 0)
        finally:
            os.environ["DISCOUNT_PERCENT"] = "10"

    def test_faults(self):
        os.environ["FAULT_PERCENT"] = "100"
        try:
            self.assertEqual(self.get("/api/products")[0], 500)
        finally:
            os.environ["FAULT_PERCENT"] = "0"

    def test_burn_and_404(self):
        self.assertEqual(self.get("/api/burn?ms=5")[1]["burned_ms"], 5)
        self.assertEqual(self.get("/nope")[0], 404)

    def test_not_ready_while_stopping(self):
        app.STATE["stopping"] = True
        try:
            self.assertEqual(self.get("/readyz")[0], 503)
        finally:
            app.STATE["stopping"] = False


if __name__ == "__main__":
    unittest.main()
TEST_PY
cat > web/index.html <<'INDEX_HTML'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Orbit Bazaar</title>
<style>body{font-family:sans-serif;max-width:640px;margin:2em auto}td,th{padding:4px 12px;text-align:left}small{color:#666}</style></head>
<body>
<h1 id="shop">Orbit Bazaar</h1>
<p><small id="meta">loading…</small></p>
<table><thead><tr><th>Product</th><th>Price</th><th>Today</th></tr></thead><tbody id="rows"></tbody></table>
<script>
fetch('/api/info').then(r => r.json()).then(i => {
  document.getElementById('shop').textContent = i.shop;
  document.getElementById('meta').textContent = 'version ' + i.version + ' · served by ' + i.pod + ' · ' + i.discount + '% off';
});
fetch('/api/products').then(r => r.json()).then(d => {
  document.getElementById('rows').innerHTML = d.products.map(p =>
    '<tr><td>' + p.name + '</td><td>₹' + p.price + '</td><td>₹' + p.final + '</td></tr>').join('');
});
</script>
</body>
</html>
INDEX_HTML
cat > web/default.conf <<'NGINX_CONF'
# nginx (unprivileged image): serve the page, pass /api/ to the api Service in the same namespace
server {
    listen 8080;
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
    location /api/ {
        proxy_pass http://api:8080;
        proxy_set_header Host $host;
    }
    location = /nginx-health {
        access_log off;
        return 200 "ok\n";
    }
}
NGINX_CONF
cat > Dockerfile <<'DOCKERFILE'
# ob-shop-api: small, non-root, read-only friendly
FROM python:3.14-slim
ARG APP_VERSION=0.0.0-dev
ENV APP_VERSION=${APP_VERSION} PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
LABEL org.opencontainers.image.title="ob-shop-api" org.opencontainers.image.version="${APP_VERSION}"
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
WORKDIR /app
COPY api/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY api/app.py .
USER 10001:10001
EXPOSE 8080
CMD ["python", "app.py"]
DOCKERFILE
cat > .dockerignore <<'DOCKERIGNORE'
.git
.github
tests
k8s
**/__pycache__
DOCKERIGNORE
cat > .gitignore <<'GITIGNORE'
__pycache__/
*.pyc
.venv/
GITIGNORE
cat > .github/workflows/image.yml <<'IMAGE_YML'
name: image
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      - name: Run the tests
        run: python3 -m unittest discover -s tests -v
      - name: Work out the image name and version
        id: meta
        run: |
          OWNER="${GITHUB_REPOSITORY_OWNER,,}"
          VERSION="${GITHUB_REF_NAME#v}"
          [ "$GITHUB_REF_TYPE" = tag ] || VERSION="0.0.0-${GITHUB_SHA::7}"
          echo "image=ghcr.io/$OWNER/ob-shop-api" >> "$GITHUB_OUTPUT"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
      - uses: docker/setup-buildx-action@v4
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          build-args: APP_VERSION=${{ steps.meta.outputs.version }}
          tags: ${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}
IMAGE_YML
cat > README.md <<'README_MD'
# ob-shop-k8s

The Orbit Bazaar shop for the Phase 6 Kubernetes labs.

| Part | What |
|---|---|
| `api/` | `ob-shop-api` (Python): `/healthz`, `/readyz`, `/api/info`, `/api/products`, `/api/burn?ms=` |
| `web/` | The page and the nginx config for the `web` tier (mounted from a ConfigMap) |
| `.github/workflows/image.yml` | On every tag `v*`: run the tests, build and push `ghcr.io/<owner>/ob-shop-api:<version>` |
| `k8s/` | Your manifests, lab by lab |

Run the tests: `python3 -m unittest discover -s tests -v`
README_MD
  touch k8s/.gitkeep
  python3 -m unittest discover -s tests >/dev/null 2>&1 && ok "the shop's 7 tests pass"
  git init -q -b main && git add -A
  GIT_AUTHOR_NAME="Meera Iyer" GIT_AUTHOR_EMAIL="meera@orbitbazaar.example" GIT_COMMITTER_NAME="Meera Iyer" \
    GIT_COMMITTER_EMAIL="meera@orbitbazaar.example" git -c commit.gpgsign=false commit -qm "OB-6011: ob-shop for Kubernetes: api, web, image workflow"
  gh repo create "$REPO" --public --source . --push --description "Orbit Bazaar shop — Phase 6 Kubernetes labs" >/dev/null
  cd "$W"; ok "published https://github.com/$REPO"
fi
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0601/start-lab.sh.tmp ~/codekerdos/labs/0601/start-lab.sh && chmod +x ~/codekerdos/labs/0601/start-lab.sh && ~/codekerdos/labs/0601/start-lab.sh
```

</details>

✅ **Checkpoint:** `✔` lines for AWS, GitHub, `k8s.env`, the helper scripts, the SSH key and `published https://github.com/<you>/ob-shop-k8s`, then `READY`.

| File in `~/codekerdos/labs` | What it's for |
|---|---|
| `k8s.env` | The cluster's name, state store and region. Every lab and `verify.sh` reads it |
| `k8s-env.sh` | `source` it before `kops` commands: it loads `k8s.env` and turns your `aws login` session into **temporary** environment variables for kops, in that terminal only. No access keys are ever stored |
| `k8s-login.sh` | Run at the start of **every** session: fresh credentials, a fresh **24-hour** admin certificate for `kubectl` |
| `k8s-myip.sh` | Your public IP changed? Lets only the new one reach the cluster |

---

### ⭐ Step 1 — Install kubectl and kops

Both come as single binaries. Download the exact versions, check them against the published checksums, then install.

```bash
cd /tmp
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); ARCH=$(uname -m); [ "$ARCH" = x86_64 ] && ARCH=amd64; [ "$ARCH" = aarch64 ] && ARCH=arm64
curl -fsSLO "https://dl.k8s.io/release/v1.36.8/bin/$OS/$ARCH/kubectl"
curl -fsSLO "https://dl.k8s.io/release/v1.36.8/bin/$OS/$ARCH/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
curl -fsSLo kops "https://github.com/kubernetes/kops/releases/download/v1.37.0/kops-$OS-$ARCH"
curl -fsSLo kops.sha256 "https://github.com/kubernetes/kops/releases/download/v1.37.0/kops-$OS-$ARCH.sha256"
echo "$(cat kops.sha256)  kops" | sha256sum --check
sudo install -m 0755 kubectl kops /usr/local/bin/
rm kubectl kubectl.sha256 kops kops.sha256
kubectl version --client
kops version
```

🍎 **Mac:** replace `sha256sum --check` with `shasum -a 256 --check`.

| Command | What it does |
|---|---|
| `dl.k8s.io/release/v1.36.8/…` | The official Kubernetes release server. **1.36** matches the cluster you'll build (kubectl may be one minor version ahead or behind the cluster) |
| `echo "<hash>  kubectl" \| sha256sum --check` | Recomputes the file's SHA-256 and compares it with the published one: `kubectl: OK`, or it stops you |
| `github.com/kubernetes/kops/releases/download/v1.37.0/…` | kops's official release, with a `.sha256` file next to every binary |
| `sudo install -m 0755 … /usr/local/bin/` | Copies both binaries onto your `PATH`, executable |

✅ **Checkpoint:** `kubectl: OK` and `kops: OK`, then `Client Version: v1.36.8` and `Client version: 1.37.0`.

---

### ⭐ Step 2 — The State Store

> 🎫 **Ticket OB-6012:** "The cluster's blueprint is the most important file we own: private, encrypted, and every old version kept."

kops keeps everything about the cluster in S3: the spec, the instance groups, the cluster's certificates and keys. Anyone who can
read this bucket can become cluster admin, so it's private, encrypted and versioned.

```bash
source ~/codekerdos/labs/k8s-env.sh
B=${KOPS_STATE_STORE#s3://}
aws s3api create-bucket --bucket "$B" --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-public-access-block --bucket "$B" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket "$B" --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket "$B" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-tagging --bucket "$B" --tagging 'TagSet=[{Key=project,Value=ob-k8s},{Key=lab,Value=0601}]'
aws s3api get-bucket-versioning --bucket "$B"
aws s3api get-public-access-block --bucket "$B" --query PublicAccessBlockConfiguration
```

| Setting | Why |
|---|---|
| `source k8s-env.sh` | Loads the settings and short-lived credentials into **this** terminal (open a new one → source it again) |
| Public access block (all four `true`) | Nothing in the bucket can ever be made public, by mistake or by policy |
| Versioning | Every change kops makes keeps the previous version: you can recover a broken spec |
| Default encryption (`AES256`) | Everything at rest is encrypted with S3-managed keys |

✅ **Checkpoint:** `"Status": "Enabled"` and four `true` values.

---

### ⭐ Step 3 — Define the Cluster

`kops create cluster` **only writes the definition** to S3. Nothing is built, nothing costs money yet.

```bash
source ~/codekerdos/labs/k8s-env.sh
MYIP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]'); echo "Your public IP: $MYIP"
kops create cluster \
  --cloud aws --zones ap-south-1a \
  --kubernetes-version 1.36.8 \
  --networking cilium \
  --control-plane-size c7i-flex.large --control-plane-volume-size 20 \
  --node-size t3.small --node-count 2 --node-volume-size 20 \
  --dns none \
  --admin-access "$MYIP/32" \
  --ssh-public-key ~/.ssh/ob-k8s.pub \
  --cloud-labels "project=ob-k8s" \
  --set spec.metricsServer.enabled=true
kops edit instancegroup nodes-ap-south-1a --set spec.cpuCredits=standard
kops get cluster
kops get instancegroups
kops get cluster -o yaml | grep -E -A1 'kubernetesApiAccess|sshAccess|kubernetesVersion|metricsServer|cilium'
```

| Flag | What it decides |
|---|---|
| `--zones ap-south-1a` | One Availability Zone: cheapest. (Production uses three, with three control-plane nodes: see In Production) |
| `--kubernetes-version 1.36.8` | One minor version **behind** the newest kops supports, on purpose: you'll upgrade it to 1.37 in lab 0611 |
| `--networking cilium` | The CNI. Cilium also enforces **NetworkPolicies** (lab 0610) |
| `--control-plane-size c7i-flex.large` | 2 vCPU, 4 GiB: etcd and the API server need memory. Free-plan eligible |
| `--node-size t3.small --node-count 2` | Two small workers (2 vCPU, 2 GiB each): enough for the shop. Free-plan eligible |
| `--dns none` | No domain needed: nodes find the control plane through the API load balancer |
| `--admin-access "$MYIP/32"` | Only **your IP** can reach the API (and SSH). Everyone else on the internet gets nothing |
| `--ssh-public-key` | The public half of Step 0's key, for emergency SSH to the nodes. The private half never leaves your laptop |
| `--cloud-labels` | AWS tags on everything kops creates: easy to find, and to check the bill |
| `--set spec.metricsServer.enabled=true` | Installs **metrics-server**, so `kubectl top` and autoscaling (lab 0609) work |
| `kops edit instancegroup … cpuCredits=standard` | `t3` instances can "borrow" CPU and bill you for it (`unlimited` mode). `standard` never charges extra: the CPU slows down instead |

✅ **Checkpoint:** `kops get cluster` shows `ob-k8s.k8s.local  aws  ap-south-1a`; `kops get instancegroups` shows
`control-plane-ap-south-1a  ControlPlane  c7i-flex.large  1  1` and `nodes-ap-south-1a  Node  t3.small  2  2`; the YAML shows your
`<ip>/32` under both `kubernetesApiAccess` and `sshAccess`, `kubernetesVersion: 1.36.8`, `cilium` and `metricsServer` /
`enabled: true`.

---

### ⭐ Step 4 — Build It

```bash
source ~/codekerdos/labs/k8s-env.sh
kops update cluster --yes --admin=24h
kops validate cluster --wait 20m
```

`kops update cluster --yes` creates the VPC, subnet, security groups, IAM roles, the load balancer, the etcd disks and the
Auto Scaling groups, then writes your kubeconfig (`--admin=24h`: an admin certificate that expires in 24 hours). The servers boot,
install Kubernetes and join. `kops validate` checks every 10 seconds until all nodes are `Ready` and every system pod runs:
**10–15 minutes.** Do Step 5 in a **second terminal** while you wait.

✅ **Checkpoint:** `kops validate` ends with `Your cluster ob-k8s.k8s.local is ready`.

> ⏳ Lines like `machine "i-0…" has not yet joined cluster` or `system-node-critical pod "cilium-…" is pending` are normal for the
> first 10 minutes.

---

### ⭐ Step 5 — Release the Shop's Images (while the cluster builds)

> 🎫 **Ticket OB-6013 · from Asha:** "The labs need three releases of the API: 1.0.0, 2.0.0, and 3.0.0 (which needs the new payment
> service). Build them in CI, never on a laptop."

Your repository's `image.yml` workflow runs on every tag `v*`: it runs the tests, then builds and pushes
`ghcr.io/<you>/ob-shop-api:<version>`. GitHub starts **at most three** workflow runs for tags pushed at once, so push them one by one:

```bash
cd ~/codekerdos/labs/ob-shop-k8s
git tag v1.0.0 && git push -q origin v1.0.0
sleep 3
git tag v2.0.0 && git push -q origin v2.0.0
sleep 3
git tag v3.0.0 && git push -q origin v3.0.0
sleep 10
gh run list --workflow image.yml --limit 3
gh run watch "$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
gh run list --workflow image.yml --limit 3
```

All three tags point to the **same commit**: the version number is baked into each image at build time (`APP_VERSION`), and the
code behaves differently from 3.0.0 on (it then needs a `PAYMENT_URL`: you'll meet that in lab 0605).

Your nodes pull these images **without credentials**, so the package must be public. It contains no secrets (only the code that's
already public in your repository): GitHub → your profile → **Packages** → `ob-shop-api` → **Package settings** → **Danger Zone** →
**Change visibility** → **Public**. Then check an anonymous pull works:

```bash
source ~/codekerdos/labs/k8s.env
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]')
T=$(curl -fsS "https://ghcr.io/token?scope=repository:$OWNER/ob-shop-api:pull" | python3 -c 'import json,sys; print(json.load(sys.stdin)["token"])')
pullable() {
  printf '%s  ' "$1"; curl -s -o /dev/null -w 'HTTP %{http_code}\n' -H "Authorization: Bearer $T" \
    -H 'Accept: application/vnd.oci.image.index.v1+json, application/vnd.docker.distribution.manifest.v2+json, application/vnd.oci.image.manifest.v1+json' \
    "https://ghcr.io/v2/$OWNER/ob-shop-api/manifests/$1"
}
pullable 1.0.0
pullable 2.0.0
pullable 3.0.0
```

✅ **Checkpoint:** three runs `completed success`, then `1.0.0  HTTP 200`, `2.0.0  HTTP 200`, `3.0.0  HTTP 200`.
(`HTTP 401` = the package is still private.)

---

### ⭐ Step 6 — Meet Your Cluster

Back in the first terminal, once `kops validate` said **ready**:

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods --all-namespaces
kubectl describe node "$(kubectl get nodes -l node-role.kubernetes.io/node -o jsonpath='{.items[0].metadata.name}')" | sed -n '/Capacity:/,/System Info:/p'
kubectl top nodes
kubectl api-resources | head -20
kubectl explain pod.spec.containers.image
```

| Command | What you see |
|---|---|
| `kubectl cluster-info` | The API server's address: your NLB's DNS name, port 443 |
| `kubectl get nodes -o wide` | 3 nodes: 1 `control-plane`, 2 `node`, all `Ready`, `v1.36.8`, their private and public IPs, Ubuntu, containerd |
| `kubectl get pods -A` | The system pods in `kube-system`: Cilium (one per node), CoreDNS, the EBS CSI driver, metrics-server, kops-controller, and on the control plane the API server, etcd-manager, scheduler, controller manager |
| `describe node … Capacity / Allocatable` | What a node has, and what's left for your pods after the system reserves its share (memory is the tight one on a `t3.small`) |
| `kubectl top nodes` | Live CPU and memory use, from metrics-server |
| `kubectl api-resources` | Every kind of object the API knows: pods, services, deployments… |
| `kubectl explain` | Built-in documentation for any field: your offline reference |

Now look at what kops built **in AWS**:

```bash
aws ec2 describe-instances --filters "Name=tag:KubernetesCluster,Values=ob-k8s.k8s.local" "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,InstanceType,PublicIpAddress]' --output table
aws autoscaling describe-auto-scaling-groups --query 'AutoScalingGroups[?contains(AutoScalingGroupName,`ob-k8s`)].[AutoScalingGroupName,MinSize,MaxSize,DesiredCapacity]' --output table
aws elbv2 describe-load-balancers --query 'LoadBalancers[?contains(LoadBalancerName,`api-ob-k8s`)].[LoadBalancerName,Type,Scheme]' --output table
aws ec2 describe-volumes --filters "Name=tag:KubernetesCluster,Values=ob-k8s.k8s.local" --query 'Volumes[].[Size,VolumeType,Encrypted,Tags[?Key==`Name`]|[0].Value]' --output table
aws s3 ls "$KOPS_STATE_STORE/ob-k8s.k8s.local/"
```

**🔍 What to notice**

- Each instance group is an **Auto Scaling group**: terminate a node in the console and AWS starts a replacement, which joins the
  cluster by itself.
- Two extra disks (`a.etcd-main…`, `a.etcd-events…`) hold **etcd**; kops backs them up to the state store every hour
  (`backups/` in the bucket, lab 0611).
- The NLB is `internet-facing`, but its security group only accepts **your IP**.

✅ **Checkpoint:** 3 nodes `Ready` on `v1.36.8`; `kubectl top nodes` shows numbers; the AWS tables show 3 instances, 2 Auto Scaling
groups, 1 `network` load balancer and encrypted volumes.

---

### ⭐ Step 7 — The Daily Routine and Short-Lived Access

Your kubeconfig holds an **admin certificate valid for 24 hours**. Look at it:

```bash
kubectl config current-context
kubectl config view --minify --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -enddate
```

The subject is `O=system:masters`: the group that can do **anything**. That's why it must expire: if your laptop is lost or the file
leaks, it's useless tomorrow. At the start of every session, run:

```bash
~/codekerdos/labs/k8s-login.sh
```

✅ **Checkpoint:** `notAfter=` is about 24 hours from now, and `k8s-login.sh` ends with your 3 nodes.

> 🔐 **Never** copy your kubeconfig (`~/.kube/config`) into a chat, an AI tool, a screenshot or a repository: it is a password to the
> whole cluster.

---

### 🚀 Step 8 — Pause and Resume (save credits)  ·  *stretch*

Scaling both instance groups to **0** stops the servers (the big part of the bill) but keeps the disks, the load balancer and the
state store: when you resume, etcd is still on its disk and **every workload comes back**.

```bash
cat > ~/codekerdos/labs/k8s-pause.sh <<'EOF'
#!/usr/bin/env bash
# k8s-pause.sh — stop all cluster servers (keeps etcd disks, load balancer, state store: everything comes back on resume).
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
kops edit instancegroup nodes-ap-south-1a --set spec.minSize=0 --set spec.maxSize=0
kops edit instancegroup control-plane-ap-south-1a --set spec.minSize=0 --set spec.maxSize=0
kops update cluster --yes --create-kube-config=false
echo "✔ Paused. Servers stop within a minute or two. Resume with ~/codekerdos/labs/k8s-resume.sh"
EOF
cat > ~/codekerdos/labs/k8s-resume.sh <<'EOF'
#!/usr/bin/env bash
# k8s-resume.sh — start the cluster again and wait until it's healthy.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
kops edit instancegroup control-plane-ap-south-1a --set spec.minSize=1 --set spec.maxSize=1
kops edit instancegroup nodes-ap-south-1a --set spec.minSize=2 --set spec.maxSize=2
kops update cluster --yes --admin=24h
kops validate cluster --wait 20m
EOF
chmod +x ~/codekerdos/labs/k8s-pause.sh ~/codekerdos/labs/k8s-resume.sh
```

Try it once at the end of the session (`k8s-pause.sh`) and again at the start of the next (`k8s-resume.sh`), and see your
workloads come back. Paused, the cluster costs about US$1.50 a day instead of US$4.50.

✅ **Checkpoint:** after `k8s-pause.sh`, `kops get instancegroups` shows `0 0` for both groups; after `k8s-resume.sh`, `kops validate`
says ready again.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "kubectl Can't Reach the Cluster"  ·  ~15 min

> 🎫 **Incident OB-6014 · from Ravi:** "I'm working from a café today and every `kubectl` command just hangs, then says
> `Unable to connect to the server: dial tcp …:443: i/o timeout`. The cluster is fine for everyone else."

Create the problem (this makes the cluster accept a different IP, like Ravi's office IP while he sits in a café):

```bash
source ~/codekerdos/labs/k8s-env.sh
kops edit cluster --unset spec.kubernetesApiAccess --set spec.kubernetesApiAccess=198.51.100.7/32
kops update cluster --yes --admin=24h
sleep 20
kubectl get nodes --request-timeout=10s
```

Investigate:

```bash
source ~/codekerdos/labs/k8s-env.sh
curl -fsS https://checkip.amazonaws.com
kops get cluster -o yaml | grep -A2 kubernetesApiAccess
aws ec2 describe-security-groups --filters "Name=tag:KubernetesCluster,Values=ob-k8s.k8s.local" \
  --query 'SecurityGroups[].IpPermissions[?ToPort==`443`][].IpRanges[].CidrIp' --output text
```

1. What does `kubectl` say, and why does it **time out** instead of being refused?
2. Which IP may reach the API now, and which IP do you have?
3. Fix it the right way (not by opening the API to `0.0.0.0/0`) and prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Unable to connect to the server: … i/o timeout` (or `context deadline exceeded`). A security group **silently drops** packets it
   doesn't allow; nothing answers, so the client waits until it gives up. (A "connection refused" would mean something *answered*.)
2. `kubernetesApiAccess` holds `198.51.100.7/32`, and the security group rules on port 443 say the same. `checkip` shows your real
   IP, which isn't in the list.
3. Allow your current IP only, with the helper from Step 0:

```bash
~/codekerdos/labs/k8s-myip.sh
sleep 20
kubectl get nodes
source ~/codekerdos/labs/k8s-env.sh && kops get cluster -o yaml | grep -A2 kubernetesApiAccess
```

   `kubectl get nodes` lists the 3 nodes again, and `kubernetesApiAccess` shows your `<ip>/32`. Opening the API to the whole internet
   would "work" too, but then anyone could attack your API server: every leaked or brute-forced credential would be usable from
   anywhere.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0601/incident.md <<'EOF'
Symptom: <what kubectl printed>
Cause:   <why the API didn't answer>
Fix:     <the command, and the proof>
EOF
vim ~/codekerdos/labs/0601/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0601/incident.md <<'EOF'
Symptom: every kubectl command hung and failed with "Unable to connect to the server: dial tcp ...:443: i/o timeout"
Cause:   kubernetesApiAccess (and so the API load balancer's security group) allowed only 198.51.100.7/32, not my current public IP; the security group silently dropped my packets
Fix:     ran k8s-myip.sh (kops edit cluster with my IP/32 + kops update cluster --yes); kubectl get nodes lists 3 Ready nodes and kubernetesApiAccess shows only my IP
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0601/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Three control-plane nodes in three Availability Zones** (`--control-plane-zones a,b,c`) so losing a zone, or a server, doesn't
  stop the API; workers spread over the same zones.
- **Private topology** (`--topology private`): nodes have no public IPs, a NAT gateway handles outbound traffic, and admins reach the
  API through a VPN or a bastion.
- Many teams use a **managed** control plane instead (Amazon **EKS**: AWS runs the API server and etcd for you, for a fee per
  hour); kops gives you full control and a portable, open-source workflow.
- The cluster spec lives **in Git** (`kops get cluster -o yaml`, `kops toolbox template`) and changes go through pull requests, like
  any other infrastructure (Phase 7).
- People sign in through **SSO/OIDC** with their own identity and least-privilege roles (lab 0610), not with a shared admin
  certificate.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0601
cat > ~/codekerdos/labs/0601/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0601 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0601/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0601; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
command -v gh >/dev/null 2>&1 || { echo "❌ GitHub CLI (gh) not found: lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null) || GHUSER=""
[ -n "$GHUSER" ] || { echo "❌ gh isn't signed in: run  gh auth login --hostname github.com --git-protocol https --web  and then run verify.sh again"; exit 1; }
g()   { gh api "$@" 2>/dev/null; }                                          # g <endpoint> [--jq …]   (GET only)
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$1/contents/$2${3:+?ref=$3}" 2>/dev/null; }   # raw <owner/repo> <path> [ref]
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
export AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || echo ap-south-1)}" AWS_PAGER=""
aws sts get-caller-identity >/dev/null 2>&1 || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()   { aws "$@" 2>/dev/null; }                                             # a <aws args…>   (read-only calls)
pj()  { python3 -c 'import json,sys; d=json.load(sys.stdin); print(eval(sys.argv[1]))' "$1" 2>/dev/null; }   # pj '<python expr on d>' < json
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
OWNER=$(echo "${GHUSER:-}" | tr '[:upper:]' '[:lower:]')
B=${KOPS_STATE_STORE#s3://}
SPEC() { aws s3 cp "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/config" - 2>/dev/null; }
IG()   { aws s3 cp "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/instancegroup/$1" - 2>/dev/null; }
MYIP=$(curl -fsS --max-time 8 https://checkip.amazonaws.com | tr -d '[:space:]')
c_tools()   { kubectl version --client 2>/dev/null | grep -q 'v1\.3[67]\.' && kops version 2>/dev/null | grep -q '1\.37\.'; }
c_bucket()  { [ "$(a s3api get-bucket-versioning --bucket "$B" --query Status --output text)" = Enabled ] \
              && [ "$(a s3api get-public-access-block --bucket "$B" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls,BlockPublicPolicy,RestrictPublicBuckets]' --output text | tr -s '\t ' ' ')" = "True True True True" ]; }
c_spec()    { S=$(SPEC); printf '%s' "$S" | grep -q 'cilium' && printf '%s' "$S" | grep -qE 'kubernetesVersion: 1\.3[67]\.' \
              && printf '%s' "$S" | grep -A2 '^  metricsServer:' | grep -q 'enabled: true' \
              && ! printf '%s' "$S" | grep -A3 'kubernetesApiAccess:' | grep -q '0\.0\.0\.0/0'; }
c_ig()      { IG nodes-ap-south-1a | grep -q 'cpuCredits: standard' && IG control-plane-ap-south-1a | grep -q 'c7i-flex.large'; }
c_nodes()   { [ "$(k get nodes --no-headers | grep -c ' Ready ')" -ge 3 ] && [ "$(k get nodes -l node-role.kubernetes.io/control-plane --no-headers | wc -l)" -eq 1 ]; }
c_system()  { [ -n "$(k get pods -n kube-system --no-headers)" ] && [ -z "$(k get pods -n kube-system --no-headers | grep -vE ' Running | Completed ')" ]; }
c_top()     { k top nodes --no-headers | grep -q '%'; }
c_myip()    { [ -n "$MYIP" ] && SPEC | grep -A2 'kubernetesApiAccess:' | grep -qF -- "- $MYIP/32"; }
c_cert()    { E=$(kubectl config view --minify --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -enddate | cut -d= -f2); \
              [ -n "$E" ] && python3 -c 'import sys,time,datetime as d; t=d.datetime.strptime(sys.argv[1],"%b %d %H:%M:%S %Y %Z").replace(tzinfo=d.timezone.utc).timestamp(); sys.exit(0 if 0 < t-time.time() <= 25*3600 else 1)' "$E"; }
c_runs()    { [ "$(g "repos/$GHUSER/ob-shop-k8s/actions/workflows/image.yml/runs?status=success&per_page=10" --jq '[.workflow_runs[].head_branch] | map(select(test("^v[123]\\.0\\.0$"))) | unique | length')" -eq 3 ]; }
c_images()  { T=$(curl -fsS "https://ghcr.io/token?scope=repository:$OWNER/ob-shop-api:pull" | pj 'd["token"]'); [ -n "$T" ] || return 1
              for v in 1.0.0 2.0.0 3.0.0; do [ "$(curl -s -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $T" -H 'Accept: application/vnd.oci.image.index.v1+json, application/vnd.docker.distribution.manifest.v2+json, application/vnd.oci.image.manifest.v1+json' "https://ghcr.io/v2/$OWNER/ob-shop-api/manifests/$v")" = 200 ] || return 1; done; }
c_incident(){ incident "$DIR/incident.md"; }
c_pause()   { [ -x "$LABS/k8s-pause.sh" ] && [ -x "$LABS/k8s-resume.sh" ] && grep -q 'minSize=0' "$LABS/k8s-pause.sh"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "kubectl 1.36/1.37 and kops 1.37 installed"       "Step 1" c_tools
check 10 core    "State store: versioned, public access blocked"   "Step 2" c_bucket
check 10 core    "Spec: cilium, 1.36, metrics-server, API locked"  "Step 3" c_spec
check 5  core    "Nodes: cpuCredits standard; CP c7i-flex.large"   "Step 3: kops edit instancegroup" c_ig
check 15 core    "3 nodes Ready (1 control plane)"                 "Step 4: kops validate cluster --wait 20m" c_nodes
check 10 core    "Every kube-system pod Running"                   "Step 6: kubectl get pods -n kube-system" c_system
check 5  core    "kubectl top nodes works (metrics-server)"        "Step 3: --set spec.metricsServer.enabled=true" c_top
check 10 core    "Images 1.0.0, 2.0.0, 3.0.0 built by CI"          "Step 5: push the three tags" c_runs
check 10 core    "The three images pull anonymously from GHCR"     "Step 5: package visibility Public" c_images
check 5  core    "Admin certificate expires within 25 hours"       "Step 7: ~/codekerdos/labs/k8s-login.sh" c_cert
check 5  core    "API open to your current IP only"                "Fix-it: k8s-myip.sh" c_myip
check 10 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Pause and resume scripts created"                "Step 8" c_pause
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0601/verify.sh.tmp ~/codekerdos/labs/0601/verify.sh && chmod +x ~/codekerdos/labs/0601/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0601/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0601/verify.sh
```

| Check | Points |
|---|---|
| Tools, state store, cluster spec | 30 |
| A healthy cluster: nodes, system pods, metrics | 30 |
| Images released by CI and pullable | 20 |
| Access: short-lived certificate, API locked to your IP | 10 |
| `incident.md` | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0601/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0601`
3. A screenshot of `kubectl get nodes -o wide` (no kubeconfig, no keys in the picture)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `kubectl: FAILED` / `kops: FAILED` in Step 1 | Download cut short, or a wrong `OS`/`ARCH` | Run the block again; `echo $OS $ARCH` should print `linux amd64` in WSL |
| `BucketAlreadyOwnedByYou` | Step 2 already ran | Fine: carry on |
| `cluster "ob-k8s.k8s.local" already exists` | Step 3 already ran | Fine: `kops get cluster`; to start the definition over: `kops delete cluster --yes` (nothing built yet costs nothing) |
| `ExpiredToken` / `InvalidClientTokenId` from kops | The temporary credentials in that terminal expired | `aws login --remote`, then `source ~/codekerdos/labs/k8s-env.sh` again |
| `UnauthorizedOperation` / `VcpuLimitExceeded` / `not eligible for Free Tier` | A new account's limits, or a non-free instance type | Keep exactly `c7i-flex.large` and `t3.small`; ask the trainer if your account limits vCPUs |
| `kops validate` still not ready after 20 minutes | A node failed to join | `kops validate cluster -o yaml`, `kubectl get pods -A`; in the EC2 console check the instances run; ask the trainer before deleting anything |
| `Unable to connect to the server … i/o timeout` | Your public IP changed (another Wi-Fi) | `~/codekerdos/labs/k8s-myip.sh` |
| `error: You must be logged in to the server (Unauthorized)` | The 24-hour admin certificate expired | `~/codekerdos/labs/k8s-login.sh` |
| `HTTP 401` for the images | The GHCR package is private | Step 5: package settings → visibility **Public** |
| `kubectl top nodes`: `Metrics API not available` | metrics-server still starting, or the `--set` was missed | Wait a minute; `kops get cluster -o yaml \| grep -A1 metricsServer`; if missing: `kops edit cluster --set spec.metricsServer.enabled=true && kops update cluster --yes --admin=24h` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep the cluster**: every lab until Mini Project 5B (lab 0613) uses it, and lab 0613 ends by deleting it. Today, only:

```bash
rm -f ~/codekerdos/labs/0601/start-lab.sh
```

> 💸 Not coming back for a few days? `~/codekerdos/labs/k8s-pause.sh` (Step 8) cuts the cost to about a third.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A cluster = a **control plane** (API server, etcd, scheduler, controllers) + **nodes** (kubelet, runtime) + a **CNI**.
- kops keeps the whole cluster definition in a **private, versioned, encrypted S3 state store**: `create` writes the spec,
  `update --yes` builds or changes AWS to match, `validate` checks health.
- Everything you build is restricted: the API and SSH accept **only your IP**, kops uses **temporary** credentials, kubectl uses a
  **24-hour** admin certificate.
- Instance groups are Auto Scaling groups: AWS replaces a failed node and it rejoins by itself.
- `kubectl get / describe / top / explain / api-resources` are your eyes on any cluster.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- High-availability control planes across three zones, private topology and bastions
- Managed Kubernetes (EKS) and how it compares
- kops cluster templates and GitOps for the cluster spec
- Karpenter and the cluster autoscaler for node scaling

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) · [Install kubectl on Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [kOps: Getting started on AWS](https://kops.sigs.k8s.io/getting_started/aws/) · [kops create cluster](https://kops.sigs.k8s.io/cli/kops_create_cluster/) · [Cluster spec](https://kops.sigs.k8s.io/cluster_spec/)
- [kOps state store](https://kops.sigs.k8s.io/state/) · [kOps addons (metrics-server)](https://kops.sigs.k8s.io/addons/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0602 — Pods, ReplicaSets and Deployments](../session-30-workloads/0602-pods-replicasets-deployments.md)

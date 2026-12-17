# 0024 — Image Scanning & SBOM: Scan, Triage, Fix

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 11 · Image Scanning & SBOM | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, Trivy (`aquasec/trivy`), Syft (`anchore/syft`), python3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "140 vulnerabilities — release blocked"

The night before a release, the security team's scanner reports 140 vulnerabilities in the catalog
image and blocks the deploy. The developers say "those are in the operating system, not our code".
Security says "a vulnerability is a vulnerability". Both are partly right. What is missing is a
**process**: scan, sort by what really matters, fix what can be fixed, write down why the rest is
acceptable — and know exactly what is inside every image.

| Food safety | Image security | What it means |
|---|---|---|
| The ingredient list on the packet | **SBOM** (Software Bill of Materials) | Every package and version inside the image |
| The national recall list | **CVE databases** | Known vulnerabilities, each with an ID like `CVE-2024-12345` |
| The inspector who compares your ingredients with the recall list | **Scanner** (Trivy) | Matches the SBOM against CVE databases |
| "Peanuts: dangerous only if you are allergic" | **Severity vs exploitability** | A CRITICAL CVE in code your app never runs may matter less than a MEDIUM one on your login page |
| "Replacement batch available" | **Fixed version** | A newer package exists without the bug — usually the cheapest fix |
| A signed note: "accepted until 31 March, reviewed by…" | **Ignore file with an expiry** | A documented, time-limited exception — not a silent one |

![The scanning pipeline: build an image, export it, Trivy matches OS and library packages against vulnerability data, findings are triaged into fix-now, update-base, and accept-with-expiry, an SBOM is produced, and a gate script decides whether the image may be pushed](images/lab-04-01-scan-pipeline.svg)

> **🤔 Quick check — the scanner says "0 vulnerabilities". Is the image safe?**
>
> Not necessarily. Scanners find only what they can **identify**: packages installed by a package
> manager or listed in a lock file. A binary copied in by hand, or an image the scanner cannot read,
> can show zero findings and still be full of holes. Break it & Fix it shows one.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/codekerdos/labs/0024` (scans, SBOMs, reports) |
| Images | `orbitbazaar/catalog-api:legacy` (old base, old libraries) → `orbitbazaar/catalog-api:1.0.2` (fixed) |
| Tool images | `aquasec/trivy:<version>`, `anchore/syft:v<version>` — versions looked up and pinned in Step 0 |
| Volume | `trivy-cache` (vulnerability database, downloaded once) |
| Deliverables | `scan-legacy.json`, `scan-fixed.json`, `triage.md`, `.trivyignore`, `sbom.spdx.json`, `sbom.cdx.json`, `gate-legacy.txt`, `gate-fixed.txt` |

### Your Scenario

You are on call for the security gate at ***Orbit Bazaar*** (a fictional company). An older catalog
image, built from a two-year-old base with a few extra libraries for a new feature, was blocked. You
turn the panic into a repeatable process.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Scan images with Trivy **without** giving it the Docker socket, and read the results
- Separate OS packages from language libraries, and filter by severity and fix availability
- Triage findings: fix now, update the base, or accept with a written, expiring exception
- Scan Dockerfiles for misconfigurations and images for leaked secrets
- Generate SBOMs in SPDX and CycloneDX formats and scan an SBOM instead of an image
- Write a CI gate that fails on fixable CRITICAL vulnerabilities

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- Internet access: Trivy downloads its vulnerability database (about 70–100 MB) on the first scan; at least 3 GB free disk
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the catalog API source (`orbit-bazaar/catalog-api`, similar to Lab 0010) and the image `orbitbazaar/catalog-api:1.0.0`. Run it even if you did the previous lab — it only writes inside `~/codekerdos/labs/0024`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/codekerdos/labs/0024
cat > ~/codekerdos/labs/0024/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# 0024 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/0024}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
mkdir -p "$APP/catalog-api" "$APP/catalog-api/app"
cat > "$APP/catalog-api/.dockerignore" <<'OB_EOF'
# Never send these to the builder
data/
tests/
**/__pycache__/
**/*.pyc
.venv/
.git/
*.log
Dockerfile*
.dockerignore
OB_EOF
cat > "$APP/catalog-api/Dockerfile" <<'OB_EOF'
FROM python:3.13-slim

ARG APP_VERSION=dev

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    APP_VERSION=${APP_VERSION}

LABEL org.opencontainers.image.title="orbit-bazaar catalog-api" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${APP_VERSION}"

WORKDIR /app

# 1. Dependencies first: this layer is rebuilt only when requirements.txt changes
COPY requirements.txt .
RUN pip install -r requirements.txt

# 2. Application code last: changes often, rebuilds in seconds
COPY app/ ./app/

EXPOSE 8000

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
OB_EOF
cat > "$APP/catalog-api/app/main.py" <<'OB_EOF'
"""Orbit Bazaar catalog-api — products and prices.

Without DATABASE_URL it serves a built-in product list ("memory").
With DATABASE_URL (or DATABASE_URL_FILE) it reads products from PostgreSQL ("postgres").
"""
import os
import socket

from contextlib import asynccontextmanager

import psycopg
from fastapi import FastAPI, HTTPException, Response

APP_VERSION = os.getenv("APP_VERSION", "dev")

SEED = [
    ("OB-FILTER-COFFEE", "Filter Coffee Kit", 449, "Kaveri Roasters"),
    ("OB-ILKAL-SAREE", "Handloom Cotton Saree", 1299, "Ilkal Weavers Co-op"),
    ("OB-MILLET-BOX", "Millet Snack Box", 299, "Namma Millets"),
    ("OB-CHANNAPATNA", "Channapatna Wooden Toy Set", 649, "Channapatna Crafts"),
]


def database_url():
    url = os.getenv("DATABASE_URL")
    path = os.getenv("DATABASE_URL_FILE")
    if not url and path:
        with open(path, encoding="utf-8") as f:
            url = f.read().strip()
    return url


def rows_to_products(rows):
    return [{"id": r[0], "sku": r[1], "name": r[2], "price": r[3], "seller": r[4]} for r in rows]


def init_db(url):
    with psycopg.connect(url, connect_timeout=5) as conn:
        conn.execute(
            "CREATE TABLE IF NOT EXISTS products ("
            " id SERIAL PRIMARY KEY, sku TEXT UNIQUE NOT NULL, name TEXT NOT NULL,"
            " price INTEGER NOT NULL, seller TEXT NOT NULL)"
        )
        if conn.execute("SELECT count(*) FROM products").fetchone()[0] == 0:
            conn.cursor().executemany(
                "INSERT INTO products (sku, name, price, seller) VALUES (%s, %s, %s, %s)", SEED
            )


@asynccontextmanager
async def lifespan(_app):
    url = database_url()
    if url:
        init_db(url)
        print("catalog-api: using PostgreSQL", flush=True)
    else:
        print("catalog-api: no DATABASE_URL, serving the built-in product list", flush=True)
    yield


app = FastAPI(title="Orbit Bazaar catalog-api", version=APP_VERSION, lifespan=lifespan)


def load_products():
    url = database_url()
    if not url:
        return "memory", rows_to_products([(i + 1, *p) for i, p in enumerate(SEED)])
    with psycopg.connect(url, connect_timeout=3) as conn:
        rows = conn.execute("SELECT id, sku, name, price, seller FROM products ORDER BY id").fetchall()
    return "postgres", rows_to_products(rows)


@app.get("/health")
def health(response: Response):
    url = database_url()
    if not url:
        return {"status": "ok", "database": "not configured"}
    try:
        with psycopg.connect(url, connect_timeout=2) as conn:
            conn.execute("SELECT 1")
        return {"status": "ok", "database": "connected"}
    except Exception as exc:  # noqa: BLE001 — report any database error as unhealthy
        response.status_code = 503
        return {"status": "error", "database": str(exc).splitlines()[0]}


@app.get("/products")
def products():
    source, items = load_products()
    return {"source": source, "count": len(items), "products": items}


@app.get("/products/{product_id}")
def product(product_id: int):
    _, items = load_products()
    for item in items:
        if item["id"] == product_id:
            return item
    raise HTTPException(status_code=404, detail="product not found")


@app.get("/version")
def version():
    return {"service": "catalog-api", "version": APP_VERSION, "host": socket.gethostname()}
OB_EOF
cat > "$APP/catalog-api/requirements.txt" <<'OB_EOF'
fastapi==0.115.6
uvicorn==0.34.0
psycopg[binary]==3.2.3
OB_EOF
ok "source files in orbit-bazaar"
image() {  # image <name:tag> <context> [build args…] — build only if it is missing
  local name=$1 ctx=$2; shift 2
  if ! docker image inspect "$name" >/dev/null 2>&1; then
    echo "  … building $name (the first build can take a few minutes)"
    docker build -q "$@" -t "$name" "$ctx" >/dev/null
  fi
  ok "image $name"
}
image orbitbazaar/catalog-api:1.0.0 "$APP/catalog-api" --build-arg APP_VERSION=1.0.0
echo "READY — the starting point for Lab 0024 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/0024/start-lab.sh && ~/codekerdos/labs/0024/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 0024 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
docker build ─► orbitbazaar/catalog-api:legacy  (python:3.9-slim-bullseye + old requests/urllib3)
docker save  ─► ~/codekerdos/labs/0024/legacy.tar
                       │
                       ▼   (no Docker socket: Trivy only reads the tar)
          aquasec/trivy  ──── vulnerability DB in volume "trivy-cache"
             ├── image --input legacy.tar           → scan-legacy.json (OS + Python packages)
             ├── config Dockerfile                  → misconfigurations (root user, no health check…)
             └── image --scanners secret            → leaked keys and passwords
          anchore/syft   ──► sbom.spdx.json         trivy ──► sbom.cdx.json ──► trivy sbom (re-scan later)
                       │
triage.md + .trivyignore (with expiry) ─► fix ─► orbitbazaar/catalog-api:1.0.2 ─► scan-gate.sh ─► PASS / FAIL
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Variables and Pinned Tool Versions

```bash
export WORK=~/codekerdos/labs/0024
export CAT=~/codekerdos/labs/0024/orbit-bazaar/catalog-api
mkdir -p "$WORK" && cd "$WORK"

latest() { curl -s "https://api.github.com/repos/$1/releases/latest" | python3 -c 'import sys, json; print(json.load(sys.stdin)["tag_name"].lstrip("v"))'; }
export TRIVY_VERSION=$(latest aquasecurity/trivy)
export SYFT_VERSION=$(latest anchore/syft)
echo "Trivy $TRIVY_VERSION · Syft $SYFT_VERSION" | tee tool-versions.txt

export TRIVY="docker run --rm -v trivy-cache:/root/.cache/ -v $WORK:/work -w /work aquasec/trivy:$TRIVY_VERSION"
export SYFT="docker run --rm -v $WORK:/work -w /work anchore/syft:v$SYFT_VERSION"
$TRIVY --version | head -1
```

**🔍 What the commands do**

- `latest` asks GitHub's API for each tool's newest release, so you pin **today's** version and record it
  in `tool-versions.txt` — tools are dependencies too, and "latest" changes under you.
- `TRIVY` and `SYFT` are shortcuts for running the tools as containers. They see only your lab folder
  (`/work`) — **not** `/var/run/docker.sock`. You will give them images as tar files instead.
- `trivy-cache` keeps Trivy's vulnerability database between runs.

✅ **Checkpoint:** two version numbers (for example `Trivy 0.6x.x · Syft 1.x.x`), and `Version: 0.6x.x`.

---

## Part A — Scan the Blocked Image  ·  ~20 min

> 🎫 **Ticket DKR-401 · from the security team:** "The catalog image built from the old pipeline has
> ~140 findings. Reproduce the scan and tell us how many are CRITICAL and HIGH, and where they come from."

### ⭐ Step 1 — Build the Legacy Image the Old Pipeline Produced

```bash
mkdir -p "$WORK/legacy" && cp -r "$CAT/app" "$WORK/legacy/"
cat > "$WORK/legacy/requirements.txt" <<'EOF'
fastapi==0.115.6
uvicorn==0.34.0
psycopg[binary]==3.2.3
requests==2.25.1
urllib3==1.26.4
EOF
cat > "$WORK/legacy/Dockerfile" <<'EOF'
FROM python:3.9-slim-bullseye
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
EOF
docker build -t orbitbazaar/catalog-api:legacy "$WORK/legacy" 2>&1 | tail -1
docker save orbitbazaar/catalog-api:legacy -o "$WORK/legacy.tar" && ls -lh "$WORK/legacy.tar"
```

### ⭐ Step 2 — Scan It

```bash
$TRIVY image --input /work/legacy.tar --scanners vuln --format table 2>/dev/null | head -40
$TRIVY image --input /work/legacy.tar --scanners vuln --format json --output /work/scan-legacy.json 2>/dev/null

cat > "$WORK/summary.py" <<'EOF'
import json, sys, collections
data = json.load(open(sys.argv[1]))
print(f"{'Target':58} {'Type':10} CRIT HIGH  MED  LOW  fixable")
for r in data.get("Results", []):
    vulns = r.get("Vulnerabilities") or []
    c = collections.Counter(v["Severity"] for v in vulns)
    fixable = sum(1 for v in vulns if v.get("FixedVersion"))
    print(f"{r['Target'][:58]:58} {r.get('Type',''):10} {c['CRITICAL']:4} {c['HIGH']:4} {c['MEDIUM']:4} {c['LOW']:4} {fixable:8}")
EOF
python3 "$WORK/summary.py" "$WORK/scan-legacy.json"
```

**🔍 What the commands do**

- `trivy image --input <tar>` scans an image **archive**. Trivy identifies the OS (Debian 11) and reads
  the package database (`dpkg`), then finds Python packages from their metadata in `site-packages`.
- The table shows each finding: library, CVE ID, severity, installed version, **fixed version** and a
  title. The JSON has the same data, plus the **layer** each package came from.
- `summary.py` counts findings per target (the OS, then Python packages) by severity, and how many
  have a fixed version available.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| OS detected | Table header | `orbitbazaar/catalog-api:legacy (debian 11.x)` |
| Two kinds of target | `summary.py` | A `debian` row and a `python-pkg` row |
| Many findings | `summary.py` | Dozens or more in total, including HIGH (and usually CRITICAL); exact numbers change daily |
| Libraries | `python-pkg` row | Findings for `requests` and `urllib3` |

Write the totals into `~/codekerdos/labs/0024/triage.md` under a heading `## Before`. Ticket DKR-401 is done.

---

## Part B — Triage: What Actually Matters  ·  ~20 min

> 🎫 **Ticket DKR-402 · from the release manager:** "We can't fix 140 things tonight. Which ones
> block the release, which ones can wait, and who signs off?"

### ⭐ Step 3 — Filter to What Is Serious *and* Fixable

```bash
$TRIVY image --input /work/legacy.tar --scanners vuln --severity CRITICAL,HIGH --ignore-unfixed 2>/dev/null \
  | grep -E '│|Total' | head -30

python3 - "$WORK/scan-legacy.json" <<'EOF'
import json, sys
data = json.load(open(sys.argv[1]))
for r in data["Results"]:
    for v in (r.get("Vulnerabilities") or [])[:200]:
        if v["Severity"] == "CRITICAL" or (r.get("Type") == "python-pkg" and v["Severity"] == "HIGH"):
            print(f'{v["VulnerabilityID"]:18} {v["Severity"]:8} {v["PkgName"]:14} {v["InstalledVersion"]:>12} -> {v.get("FixedVersion") or "no fix":14} layer {v.get("Layer", {}).get("DiffID", "?")[7:19]}')
EOF
docker image history orbitbazaar/catalog-api:legacy --format '{{.CreatedBy}}' --no-trunc | cut -c1-80 | head -5
```

**🔍 What the commands do**

- `--severity CRITICAL,HIGH --ignore-unfixed` hides LOW/MEDIUM and anything without a fix. That is a
  **first** filter for "what can we do tonight", not a reason to forget the rest.
- The Python snippet lists CRITICAL findings and HIGH library findings with their **layer**. Comparing
  with `docker image history` tells you whether the fix is "change `FROM`" (base layers) or "change
  `requirements.txt`" (the pip layer).

### ⭐ Step 4 — Write the Triage Decisions

For **at least five** findings, decide and record one of three outcomes in `triage.md`:

<details>
<summary>👉 <b>Click to view</b> — <code>triage.md</code> template</summary>

```markdown
# catalog-api — vulnerability triage   (scanner: Trivy <version>, date: YYYY-MM-DD)

## Before
| Target | CRITICAL | HIGH | MEDIUM | LOW | Fixable |
|---|---|---|---|---|---|

## Decisions
| CVE | Package | Severity | Where (base / app library) | Reachable in our app? | Decision | Owner | Review by |
|---|---|---|---|---|---|---|---|
| CVE-… | urllib3 | HIGH | app library | yes — used for outbound HTTP | FIX: upgrade to … | catalog team | — |
| CVE-… | libxyz | CRITICAL | base image | no — we never call it | FIX: newer base | platform | — |
| CVE-… | … | HIGH | base image | no fix exists yet | ACCEPT until YYYY-MM-DD, re-scan weekly | security | YYYY-MM-DD |

## After
| Target | CRITICAL | HIGH | MEDIUM | LOW | Fixable |
|---|---|---|---|---|---|
```

</details>

Turn any **ACCEPT** decision into an ignore entry with an expiry date:

```bash
cat > "$WORK/.trivyignore" <<'EOF'
# Each entry: CVE ID, expiry date, and the triage.md row that justifies it.
# Example (replace with a real accepted CVE from your scan):
# CVE-2024-00000 exp:2027-03-31
EOF
```

**🔍 What it does:** Trivy skips IDs listed in `.trivyignore`; with `exp:YYYY-MM-DD` the exception stops
working on that date and the finding comes back — so "temporary" really is temporary.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>triage.md</code> and <code>.trivyignore</code> written from your real scan (paste the whole block into your terminal)</summary>

```bash
cat > "$WORK/triage.py" <<'EOF'
import json, sys, collections, datetime
# triage.py scan-legacy.json [scan-fixed-raw.json [scan-fixed.json]] — writes triage.md and .trivyignore from real scans
work = sys.argv[1].rsplit("/", 1)[0]
legacy = json.load(open(sys.argv[1]))
fixed = json.load(open(sys.argv[2])) if len(sys.argv) > 2 else None        # new image, scanned WITHOUT the ignore file
final = json.load(open(sys.argv[3])) if len(sys.argv) > 3 else None        # new image, scanned WITH the ignore file
try: ver = open(work + "/tool-versions.txt").read().split()[1]
except Exception: ver = "?"
today = datetime.date.today(); review = today + datetime.timedelta(days=90)
def totals(d):
    out = ["| Target | CRITICAL | HIGH | MEDIUM | LOW | Fixable |", "|---|---|---|---|---|---|"]
    for r in d.get("Results", []):
        v = r.get("Vulnerabilities") or []
        c = collections.Counter(x["Severity"] for x in v)
        out.append(f"| {r['Target'][:60]} | {c['CRITICAL']} | {c['HIGH']} | {c['MEDIUM']} | {c['LOW']} | {sum(1 for x in v if x.get('FixedVersion'))} |")
    return out
lib, osfix, osnofix, seen = [], [], [], set()
rank = {"CRITICAL": 0, "HIGH": 1, "MEDIUM": 2}
for r in legacy.get("Results", []):
    for v in sorted(r.get("Vulnerabilities") or [], key=lambda x: rank.get(x["Severity"], 9)):
        vid = v["VulnerabilityID"]
        if not vid.startswith("CVE-") or vid in seen or v["Severity"] not in rank: continue
        seen.add(vid)
        if r.get("Type") == "python-pkg": lib.append(v)
        elif v.get("FixedVersion"): osfix.append(v)
        else: osnofix.append(v)
import re
vkey = lambda x: [int(n) for n in re.findall(r"\d+", x)][:4]
best = {}   # one version per library that fixes all of its findings (the same rule as fixed-pins.txt)
for v in lib:
    for c in [x.strip() for x in (v.get("FixedVersion") or "").split(",") if x.strip()]:
        if v["PkgName"] not in best or vkey(c) > vkey(best[v["PkgName"]]): best[v["PkgName"]] = c
rows, ignore = [], []
def row(v, where, reach, decision, owner, rev):
    rows.append(f"| {v['VulnerabilityID']} | {v['PkgName']} | {v['Severity']} | {where} | {reach} | {decision} | {owner} | {rev} |")
for v in lib[:3]:
    row(v, "app library", "yes — used for outbound HTTP", f"FIX: upgrade to {best.get(v['PkgName'], v['FixedVersion'])}", "catalog team", "—")
for v in osfix[:2]:
    row(v, "base image", "no — the app never calls it directly", "FIX: newer base (python:3.13-slim)", "platform", "—")
for v in osnofix[:max(1, 5 - len(rows))]:
    row(v, "base image", "no fix exists yet", f"ACCEPT until {review}, re-scan weekly", "security", str(review))
    ignore.append(v["VulnerabilityID"])
for v in (lib[3:] + osfix[2:]):
    if len(rows) >= 5: break
    row(v, "base image" if v not in lib else "app library", "covered by the same upgrade", "FIX: same upgrade as above", "platform", "—")
if fixed:   # anything CRITICAL still left after the fix: accept it with an expiry, so it comes back
    for r in fixed.get("Results", []):
        for v in r.get("Vulnerabilities") or []:
            if v["Severity"] == "CRITICAL" and v["VulnerabilityID"] not in ignore:
                row(v, "base image (python:3.13-slim)", "no — not used by the app", f"ACCEPT until {review}: no fixed package yet, re-scan weekly", "security", str(review))
                ignore.append(v["VulnerabilityID"])
md = [f"# catalog-api — vulnerability triage   (scanner: Trivy {ver}, date: {today})", "", "## Before", *totals(legacy), "",
      "## Decisions", "| CVE | Package | Severity | Where (base / app library) | Reachable in our app? | Decision | Owner | Review by |",
      "|---|---|---|---|---|---|---|---|", *rows, ""]
if final: md += ["## After", *totals(final), ""]
open(work + "/triage.md", "w").write("\n".join(md))
open(work + "/.trivyignore", "w").write("# Each entry: CVE ID, expiry date, and the triage.md row that justifies it.\n" +
    "".join(f"{i} exp:{review}\n" for i in ignore))
print(f"triage.md: {len(rows)} decisions; .trivyignore: {len(ignore)} accepted until {review}")
EOF
python3 "$WORK/triage.py" "$WORK/scan-legacy.json"
cat "$WORK/triage.md"; cat "$WORK/.trivyignore"
```

It takes the `Before` totals and at least five decisions from `scan-legacy.json`: library findings → **FIX** (upgrade
to the scan's fixed version), base-image findings with a fix → **FIX: newer base**, base-image findings with no
fix → **ACCEPT** for 90 days, also written to `.trivyignore` with `exp:`. Step 5 adds the `After` table.

</details>

✅ **Checkpoint:** `triage.md` has the `Before` table and at least five decisions; `.trivyignore` has an
entry with `exp:` for every ACCEPT (or only comments if you accepted nothing).

Ticket DKR-402 is done.

---

## Part C — Fix, Re-scan, and Scan More Than CVEs  ·  ~20 min

> 🎫 **Ticket DKR-403 · from the catalog team:** "Apply the fixes from triage, prove the numbers went
> down, and check we didn't miss anything that isn't a CVE."

### ⭐ Step 5 — Fix and Re-scan

Use the **fixed versions** from your scan. Update the libraries and move to the current base:

```bash
mkdir -p "$WORK/fixed" && cp -r "$WORK/legacy/app" "$WORK/fixed/"
cp "$CAT/requirements.txt" "$WORK/fixed/requirements.txt"
echo "requests==<fixed version from your scan>" >> "$WORK/fixed/requirements.txt"
echo "urllib3==<fixed version from your scan>"  >> "$WORK/fixed/requirements.txt"
nano "$WORK/fixed/requirements.txt"     # replace both <…> placeholders with real versions, save
sed 's/python:3.9-slim-bullseye/python:3.13-slim/' "$WORK/legacy/Dockerfile" > "$WORK/fixed/Dockerfile"

docker build -t orbitbazaar/catalog-api:1.0.2 "$WORK/fixed" 2>&1 | tail -1
docker save orbitbazaar/catalog-api:1.0.2 -o "$WORK/fixed.tar"
$TRIVY image --input /work/fixed.tar --scanners vuln --ignorefile /work/.trivyignore \
  --format json --output /work/scan-fixed.json 2>/dev/null
python3 "$WORK/summary.py" "$WORK/scan-legacy.json"; echo; python3 "$WORK/summary.py" "$WORK/scan-fixed.json"
```

**🔍 What the commands do:** the new base (`python:3.13-slim`, a newer Debian) replaces hundreds of old
OS packages at once; the library pins fix the Python findings. The `--ignorefile` applies your accepted
exceptions.

<details>
<summary>✅ <b>Click to view</b> — answer: the whole Step 5 with the fixed versions taken from your scan (paste instead of the block above)</summary>

```bash
mkdir -p "$WORK/fixed" && cp -r "$WORK/legacy/app" "$WORK/fixed/"
# The highest "fixed version" Trivy reported for each library = a version that fixes all its findings
python3 - "$WORK/scan-legacy.json" > "$WORK/fixed-pins.txt" <<'EOF'
import json, re, sys
key = lambda v: [int(x) for x in re.findall(r"\d+", v)][:4]
best = {}
for r in json.load(open(sys.argv[1]))["Results"]:
    if r.get("Type") != "python-pkg": continue
    for v in r.get("Vulnerabilities") or []:
        for c in [x.strip() for x in (v.get("FixedVersion") or "").split(",") if x.strip()]:
            if v["PkgName"] not in best or key(c) > key(best[v["PkgName"]]): best[v["PkgName"]] = c
for p, default in (("requests", "2.32.5"), ("urllib3", "2.6.3")):
    print(f"{p}=={best.get(p, default)}")
EOF
grep -vE '^(requests|urllib3)==' "$CAT/requirements.txt" > "$WORK/fixed/requirements.txt"
cat "$WORK/fixed-pins.txt" >> "$WORK/fixed/requirements.txt"
cat "$WORK/fixed/requirements.txt"
sed 's/python:3.9-slim-bullseye/python:3.13-slim/' "$WORK/legacy/Dockerfile" > "$WORK/fixed/Dockerfile"

docker build -t orbitbazaar/catalog-api:1.0.2 "$WORK/fixed" 2>&1 | tail -1
docker save orbitbazaar/catalog-api:1.0.2 -o "$WORK/fixed.tar"
$TRIVY image --input /work/fixed.tar --scanners vuln --format json --output /work/scan-fixed-raw.json 2>/dev/null
python3 "$WORK/triage.py" "$WORK/scan-legacy.json" "$WORK/scan-fixed-raw.json"     # accepts any CRITICAL still left, with expiry
$TRIVY image --input /work/fixed.tar --scanners vuln --ignorefile /work/.trivyignore \
  --format json --output /work/scan-fixed.json 2>/dev/null
python3 "$WORK/triage.py" "$WORK/scan-legacy.json" "$WORK/scan-fixed-raw.json" "$WORK/scan-fixed.json"   # adds the After table
python3 "$WORK/summary.py" "$WORK/scan-legacy.json"; echo; python3 "$WORK/summary.py" "$WORK/scan-fixed.json"
sed -n '/## After/,$p' "$WORK/triage.md"
```

The `After` table shows `0` CRITICAL; the `Python` row has no HIGH or CRITICAL for `requests` or `urllib3`.
If a CRITICAL in the new base has **no fix yet**, it appears in `triage.md` as **ACCEPT** with a review date and in
`.trivyignore` with the same `exp:` date — the governed way to ship while waiting for the patch.

</details>

### 🚀 Step 6 — Scan the Dockerfile and Look for Secrets  ·  *stretch*

```bash
$TRIVY config /work/fixed/Dockerfile 2>/dev/null | grep -E 'AVD-|Failures|Tests' | head -12
$TRIVY image --input /work/fixed.tar --scanners secret 2>/dev/null | tail -5
```

**🔍 What the commands do**

- `trivy config` checks a Dockerfile against best-practice rules (`AVD-DS-…`): running as root, no
  health check, `ADD` from URLs, unpinned versions, and more — the same ideas as Lab 0023, from a
  security tool.
- `--scanners secret` looks through every file in every layer for things that look like keys, tokens
  and passwords.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Fewer findings | Step 5 summaries | `debian` totals far lower; `python-pkg` HIGH/CRITICAL for requests/urllib3 gone |
| Misconfigurations | Step 6 | Findings such as `AVD-DS-0002` (runs as root) and `AVD-DS-0026` (no HEALTHCHECK) — this Dockerfile skipped Lab 0023's hardening |
| Secrets | Step 6 | No secrets found |

Fill in the `## After` table in `triage.md`. Ticket DKR-403 is done.

---

## Part D — SBOMs and the Release Gate  ·  ~15 min

> 🎫 **Ticket DKR-404 · from the compliance team:** "Customers now ask for a software bill of materials
> with every release. And the gate must be automatic: no human should decide at midnight."

### ⭐ Step 7 — Generate and Use SBOMs

```bash
$SYFT docker-archive:/work/fixed.tar -o spdx-json=/work/sbom.spdx.json
$TRIVY image --input /work/fixed.tar --format cyclonedx --output /work/sbom.cdx.json 2>/dev/null
python3 -c "import json; d=json.load(open('$WORK/sbom.spdx.json')); print('SPDX packages:', len(d['packages']))"
python3 -c "import json; d=json.load(open('$WORK/sbom.cdx.json')); print('CycloneDX components:', len(d['components']))"
grep -o '"name": *"urllib3"[^}]*"versionInfo": *"[^"]*"' "$WORK/sbom.spdx.json" | head -1
$TRIVY sbom /work/sbom.cdx.json --severity CRITICAL,HIGH 2>/dev/null | grep -E 'Total|│ (requests|urllib3)' | head -5
```

**🔍 What the commands do**

- **SPDX** (from the Linux Foundation) and **CycloneDX** (from OWASP) are the two standard SBOM formats;
  customers and regulators ask for one or the other.
- `trivy sbom` scans the **SBOM file** — no image needed. Keep the SBOM of every release and you can
  answer "are we affected?" for a new CVE in seconds, even for images you no longer have locally.

### ⭐ Step 8 — The Gate

<details>
<summary>👉 <b>Click to view</b> — create <code>scan-gate.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/scan-gate.sh.tmp" <<'GATE_SH'
#!/usr/bin/env bash
# Orbit Bazaar release gate: fail if the image has any CRITICAL vulnerability that has a fix.
#   ./scan-gate.sh <image>      (needs TRIVY_VERSION; writes <image tag>.tar next to the script)
set -u
IMG="${1:?usage: scan-gate.sh <image>}"; DIR="$(cd "$(dirname "$0")" && pwd)"
TAR="$DIR/gate-$(echo "$IMG" | tr '/:' '__').tar"
docker save "$IMG" -o "$TAR" || exit 2
docker run --rm -v trivy-cache:/root/.cache/ -v "$DIR":/work "aquasec/trivy:${TRIVY_VERSION:?set TRIVY_VERSION}" \
  image --input "/work/$(basename "$TAR")" --scanners vuln --severity CRITICAL --ignore-unfixed \
  --ignorefile /work/.trivyignore --exit-code 1 --quiet --format table
RC=$?; rm -f "$TAR"
if [ "$RC" -eq 0 ]; then echo "GATE: PASS — $IMG has no fixable CRITICAL vulnerabilities"; else echo "GATE: FAIL — $IMG (trivy exit $RC)"; fi
exit "$RC"
GATE_SH
mv "$WORK/scan-gate.sh.tmp" "$WORK/scan-gate.sh" && chmod +x "$WORK/scan-gate.sh"
echo "✔ scan-gate.sh created. Run it with: $WORK/scan-gate.sh"
```

</details>

```bash
cd "$WORK"
./scan-gate.sh orbitbazaar/catalog-api:legacy | tee gate-legacy.txt; echo "exit: ${PIPESTATUS[0]}"
./scan-gate.sh orbitbazaar/catalog-api:1.0.2  | tee gate-fixed.txt;  echo "exit: ${PIPESTATUS[0]}"
```

**🔍 What the script does:** `--exit-code 1` makes Trivy exit with 1 when it reports anything — and the
filters decide what counts: CRITICAL, with a fix available, not in the expiring ignore list. A CI
pipeline runs this before `docker push` and stops on a non-zero exit.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| SBOMs | Step 7 | Hundreds of packages/components; a `urllib3` entry with your fixed version |
| SBOM scan | Step 7 | No HIGH/CRITICAL rows for `requests` or `urllib3` |
| Legacy gate | `gate-legacy.txt` | `GATE: FAIL` (exit 1) — if the legacy base happens to have no fixable CRITICAL today, it may pass: note that in `triage.md` |
| Fixed gate | `gate-fixed.txt` | `GATE: PASS`, exit 0 |

Ticket DKR-404 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/break.sh.tmp" <<'BREAK_SH'
#!/usr/bin/env bash
# 0024 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0024}"; B="$WORK/broken"
if [ "${1:-}" = "reset" ]; then rm -rf "$B"; docker image rm -f ob-break-secret:1 ob-break-scratch:1 >/dev/null 2>&1; echo "Reset done."; exit 0; fi
rm -rf "$B"; mkdir -p "$B/secret/app" "$B/scratch" "$B/dockerfile"
cat > "$B/secret/app/settings.py" <<'EOF'
# Payment provider settings (temporary, will move to vault later)
AWS_ACCESS_KEY_ID = "AKIA2E0A8F3B244C9986"
AWS_SECRET_ACCESS_KEY = "6tQx8Lm2vN0pR7sZ4cB9kH1yW5eJ3aD6fG8uT2iO"
EOF
printf 'FROM nginx:1.30-alpine\nCOPY app/ /app/\n' > "$B/secret/Dockerfile"
docker build -q -t ob-break-secret:1 "$B/secret" >/dev/null
printf 'FROM nginx:1.30-alpine AS src\nFROM scratch\nCOPY --from=src /bin/busybox /busybox\nENTRYPOINT ["/busybox"]\n' > "$B/scratch/Dockerfile"
docker build -q -t ob-break-scratch:1 "$B/scratch" >/dev/null
cat > "$B/dockerfile/Dockerfile" <<'EOF'
FROM ubuntu:latest
ADD https://example.com/tools/installer.sh /tmp/installer.sh
RUN apt-get update && apt-get install -y curl
USER root
CMD ["/bin/bash"]
EOF
cat > "$B/gate-from-another-team.sh" <<'EOF'
#!/usr/bin/env bash
docker save "$1" -o /tmp/img.tar
docker run --rm -v trivy-cache:/root/.cache/ -v /tmp:/work "aquasec/trivy:$TRIVY_VERSION" \
  image --input /work/img.tar --scanners vuln --severity CRITICAL --ignore-unfixed --quiet
echo "GATE: PASS"
EOF
chmod +x "$B/gate-from-another-team.sh"
cat <<'EOF'
Four cases in ~/codekerdos/labs/0024/broken:
  INC-1 "ob-break-secret:1 has 0 CVEs, so it is safe to publish to our public registry. Right?"
  INC-2 "ob-break-scratch:1 shows 0 vulnerabilities and no OS. Best image we have!"
  INC-3 "The tools team asks you to review broken/dockerfile/Dockerfile before it goes to CI."
  INC-4 "Another team's gate (broken/gate-from-another-team.sh) passes every image, even :legacy."
Investigate each with Trivy, write incidents.md. When done: ./break.sh reset
EOF
BREAK_SH
mv "$WORK/break.sh.tmp" "$WORK/break.sh" && chmod +x "$WORK/break.sh"
echo "✔ break.sh created. Run it with: $WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>✅ <b>Click to view</b> — answers for INC-1 to INC-4, with the exact commands</summary>

Run each block from `$WORK` with `$TRIVY` set (Step 0 variables). INC-4's last line must print `GATE: FAIL` and `exit code: 1` for `:legacy`.

**INC-1 — 0 CVEs is not "safe": the image contains AWS keys**

A vulnerability scan only looks for known-vulnerable **packages**. The secret scanner finds `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `/app/settings.py` (and every layer keeps them). Answer: **no, never publish it.** Rebuild without the file, and rotate the keys:

```bash
export WORK=~/codekerdos/labs/0024; cd "$WORK"
docker save ob-break-secret:1 -o "$WORK/secret.tar"
$TRIVY image --input /work/secret.tar --scanners vuln,secret 2>/dev/null | grep -iE 'aws|secret|Total' | head -8
rm broken/secret/app/settings.py
printf 'FROM nginx:1.30-alpine\nCOPY app/ /app/\n' > broken/secret/Dockerfile
docker build -q -t ob-break-secret:2 broken/secret
docker save ob-break-secret:2 -o "$WORK/secret.tar"
$TRIVY image --input /work/secret.tar --scanners secret 2>/dev/null | grep -ciE 'aws_(access|secret)' || true
rm -f "$WORK/secret.tar"
```

**INC-2 — 0 findings because the scanner can't see anything**

Trivy reports that it **can't detect the OS** (no `/etc/os-release`, no package database), so it has nothing to match: 0 means "unknown", not "clean". BusyBox was copied in as a loose binary, so its version and its CVEs are invisible:

```bash
export WORK=~/codekerdos/labs/0024; cd "$WORK"
docker run --rm ob-break-scratch:1 --help 2>&1 | head -1
docker save ob-break-scratch:1 -o "$WORK/scratch.tar"
$TRIVY image --input /work/scratch.tar --scanners vuln 2>&1 | grep -iE 'os is not detected|unknown os|Total|detected' | head -5
rm -f "$WORK/scratch.tar"
```

**INC-3 — Dockerfile review: five problems**

`$TRIVY config /work/broken/dockerfile/Dockerfile` flags: `:latest` tag (not reproducible), `ADD` from a URL (unverified download), `apt-get install` without `--no-install-recommends` and without cleaning the lists, **root** user, and no `HEALTHCHECK`. A reviewed version:

```bash
export WORK=~/codekerdos/labs/0024; cd "$WORK"
cat > broken/dockerfile/Dockerfile <<'EOF'
FROM ubuntu:24.04
# Download and verify the installer in a build step instead of ADD <url> (checksum from the vendor)
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
RUN useradd --create-home --uid 10001 tools
USER tools
# A one-shot tools image has no service to probe: say so explicitly
HEALTHCHECK NONE
CMD ["/bin/bash"]
EOF
$TRIVY config /work/broken/dockerfile/Dockerfile 2>/dev/null | grep -E 'Failures|Tests' | head -3
```

**INC-4 — a gate that always passes**

Trivy exits `0` even when it finds vulnerabilities unless you pass `--exit-code 1`, and the script then runs `echo "GATE: PASS"` unconditionally. A script's **exit code** decides pass or fail in a pipeline. Fixed gate:

```bash
export WORK=~/codekerdos/labs/0024; cd "$WORK"
cat > broken/gate-from-another-team.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
docker save "$1" -o /tmp/img.tar
if docker run --rm -v trivy-cache:/root/.cache/ -v /tmp:/work "aquasec/trivy:$TRIVY_VERSION" \
     image --input /work/img.tar --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 --quiet; then
  echo "GATE: PASS"
else
  echo "GATE: FAIL"; exit 1
fi
EOF
broken/gate-from-another-team.sh orbitbazaar/catalog-api:legacy; echo "exit code: $?"
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>incidents.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0024/incidents.md <<'EOF'
# Incidents — lab 0024

## INC-1 — 0 CVEs, so safe to publish?
Symptom: the vulnerability scan of ob-break-secret:1 showed 0 CVEs, but trivy --scanners secret found AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY in /app/settings.py
Cause: a CVE scan only matches packages; the developer committed real-looking AWS keys in settings.py and COPY put them in a layer
Fix: not published; rebuilt without settings.py (the secret scan is now clean) and rotated the keys, because anyone who pulled the image has them
Prevent: run --scanners vuln,secret in the gate; keep keys out of the build context (.dockerignore, secret managers)

## INC-2 — 0 vulnerabilities, no OS
Symptom: Trivy said the OS could not be detected and reported 0 findings for ob-break-scratch:1, which contains BusyBox
Cause: the scratch image has no os-release and no package database; BusyBox was copied as a loose binary, so the scanner could not identify it or its version
Fix: treat 0 as unknown, not clean: build from a base with package metadata, or only copy binaries you built and scanned in the build stage, and keep an SBOM
Prevent: the gate fails images whose OS or packages cannot be identified

## INC-3 — Dockerfile review
Symptom: trivy config flagged :latest, ADD from a URL, apt-get without --no-install-recommends, the root user and no HEALTHCHECK
Cause: the Dockerfile skipped the best practices from labs 0022–0023
Fix: pinned ubuntu:24.04, replaced ADD <url> with a verified download, apt-get --no-install-recommends plus list cleanup, a non-root user and a HEALTHCHECK
Prevent: run trivy config (or hadolint) on every Dockerfile in CI

## INC-4 — gate passes every image
Symptom: gate-from-another-team.sh printed GATE: PASS even for orbitbazaar/catalog-api:legacy with CRITICAL findings
Cause: trivy returns 0 unless --exit-code 1 is set, and the script ended with an unconditional echo "GATE: PASS"
Fix: added --exit-code 1, set -euo pipefail and a PASS/FAIL branch; :legacy now prints GATE: FAIL with exit code 1
Prevent: test a gate with a known-bad image before trusting it
EOF
grep -c '^## INC-' ~/codekerdos/labs/0024/incidents.md
```

The last command must print `4`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# 0024 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0024}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
count() { python3 - "$1" "$2" <<'EOF'
import json, sys
d = json.load(open(sys.argv[1])); sev = sys.argv[2]
print(sum(1 for r in d.get("Results", []) for v in (r.get("Vulnerabilities") or []) if v["Severity"] == sev and v.get("FixedVersion")))
EOF
}
pycrit() { python3 - "$1" <<'EOF'
import json, sys
d = json.load(open(sys.argv[1]))
print(sum(1 for r in d.get("Results", []) if r.get("Type") == "python-pkg" for v in (r.get("Vulnerabilities") or []) if v["Severity"] in ("CRITICAL", "HIGH") and v["PkgName"] in ("requests", "urllib3")))
EOF
}
c_versions() { grep -Eq 'Trivy [0-9]+\.[0-9]+' "$WORK/tool-versions.txt"; }
c_legacy()   { [ -s "$WORK/scan-legacy.json" ] && python3 -c "import json;json.load(open('$WORK/scan-legacy.json'))"; }
c_fixed()    { [ "$(count "$WORK/scan-fixed.json" CRITICAL)" = "0" ]; }
c_libs()     { [ "$(pycrit "$WORK/scan-fixed.json")" = "0" ]; }
c_base()     { docker image inspect orbitbazaar/catalog-api:1.0.2 >/dev/null && grep -q '^FROM python:3.13-slim' "$WORK/fixed/Dockerfile"; }
c_triage()   { f="$WORK/triage.md"; [ -s "$f" ] && grep -q '## Before' "$f" && grep -q '## After' "$f" && [ "$(grep -cE '^\| *CVE-[0-9]{4}-[0-9]+' "$f")" -ge 5 ]; }
c_ignore()   { [ -f "$WORK/.trivyignore" ] && ! grep -E '^CVE-' "$WORK/.trivyignore" | grep -vq 'exp:20[0-9][0-9]-[0-9][0-9]-[0-9][0-9]'; }
c_spdx()     { python3 -c "import json,sys; d=json.load(open('$WORK/sbom.spdx.json')); sys.exit(0 if d.get('spdxVersion') and len(d['packages'])>50 else 1)"; }
c_cdx()      { python3 -c "import json,sys; d=json.load(open('$WORK/sbom.cdx.json')); sys.exit(0 if d.get('bomFormat')=='CycloneDX' and len(d['components'])>50 else 1)"; }
c_gate()     { [ -x "$WORK/scan-gate.sh" ] && grep -q 'GATE: PASS' "$WORK/gate-fixed.txt" && grep -q 'GATE:' "$WORK/gate-legacy.txt"; }
c_inc()      { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 0024 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  "Tool versions pinned and recorded"              "Step 0" c_versions
check 5  "scan-legacy.json saved"                         "Step 2" c_legacy
check 15 "Fixed image: no fixable CRITICAL findings"      "Step 5: newer base + .trivyignore only for accepted" c_fixed
check 10 "requests/urllib3 HIGH+CRITICAL fixed"           "Step 5: use the fixed versions" c_libs
check 5  "1.0.2 built on python:3.13-slim"                "Step 5" c_base
check 20 "triage.md: Before, After, ≥5 CVE decisions"     "Step 4 template" c_triage
check 5  "Every .trivyignore entry has an exp: date"      "CVE-… exp:YYYY-MM-DD" c_ignore
check 10 "SPDX SBOM valid"                                "Step 7 syft" c_spdx
check 5  "CycloneDX SBOM valid"                           "Step 7 trivy" c_cdx
check 10 "Gate run on both images, fixed one PASSES"      "Step 8" c_gate
check 10 "incidents.md covers INC-1 to INC-4"             "Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
mv "$WORK/verify.sh.tmp" "$WORK/verify.sh" && chmod +x "$WORK/verify.sh"
echo "✔ verify.sh created. Run it with: $WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Scans saved, fixed image clean of fixable CRITICAL and library HIGH/CRITICAL | 40 |
| Triage record and expiring exceptions | 25 |
| SBOMs and the gate | 25 |
| Break-it write-up | 10 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `tool-versions.txt`, `triage.md`, `.trivyignore`, both scan JSON files, both SBOMs,
`gate-legacy.txt`, `gate-fixed.txt`, `incidents.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — SBOM and Provenance Attached to the Image by BuildKit

```bash
docker buildx create --name ob-attest --driver docker-container --driver-opt network=host --use
docker buildx build --sbom=true --provenance=mode=max -t localhost:5000/ob/catalog-api:1.0.2 --push "$WORK/fixed"
docker buildx imagetools inspect localhost:5000/ob/catalog-api:1.0.2
docker buildx imagetools inspect localhost:5000/ob/catalog-api:1.0.2 --format '{{ json .SBOM }}' | head -c 400; echo
docker buildx use default
```

**🔍 What it does:** BuildKit generates an SBOM and a **provenance** record (what was built, from which
inputs, by which builder) and pushes them **with** the image as attestation manifests. Anyone who can
pull the image can read them — no separate file to lose. (Needs `ob-registry` from Sessions 3–4.)

### E2 — VEX: Saying "Not Affected" in a Machine-Readable Way

Instead of hiding a CVE in `.trivyignore`, a **VEX** (Vulnerability Exploitability eXchange) document
states *why* a product is not affected (e.g. "vulnerable code not present"). Trivy can read OpenVEX
documents with `--vex <file>`. Discuss: who in your company would be allowed to publish such
statements, and how would customers trust them?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `TRIVY_VERSION` is empty | GitHub API rate limit or no internet | Wait a few minutes, or set it by hand from the Trivy releases page (`export TRIVY_VERSION=0.6x.x`) |
| First scan stuck at `Downloading DB` | The database is ~70–100 MB | Wait; it is cached in `trivy-cache` afterwards |
| `TOOMANYREQUESTS` downloading the DB | The default DB registry is rate-limited | Retry later, or add `--db-repository public.ecr.aws/aquasecurity/trivy-db` |
| `unable to open /work/…tar` | The tar is not in `$WORK` | `docker save … -o "$WORK/…"`; the container sees `$WORK` as `/work` |
| Syft: `unable to determine image source` | Wrong scheme | Use `docker-archive:/work/<file>.tar` |
| Gate passes the legacy image | No CRITICAL with a fix exists in today's data | Fine — note it in `triage.md`; your gate is still correct |
| Numbers differ from a classmate's | Different DB update time | Expected — record the scan date and Trivy version in `triage.md` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

```bash
./break.sh reset
rm -f "$WORK"/*.tar
docker image rm orbitbazaar/catalog-api:legacy 2>/dev/null
docker buildx rm ob-attest 2>/dev/null
```

Keep `orbitbazaar/catalog-api:1.0.2`, the `trivy-cache` volume and `scan-gate.sh` — Lab 0025 and
Assignment Level 3B use them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Scanners match an inventory (SBOM) against vulnerability data; they only see what they can identify.
- Most findings come from the base image; updating `FROM` fixes many at once.
- Triage by severity **and** exploitability **and** fix availability; record decisions with owners and
  expiry dates.
- Scan Dockerfiles for misconfigurations and layers for secrets, not only for CVEs.
- Keep an SBOM for every release; scanning SBOMs answers "are we affected?" fast.
- A gate is only a gate if it **fails the pipeline** (non-zero exit code).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Scan in CI before push, on push in the registry (Lab 0027), and on a schedule for running images.
- Gate on fixable CRITICAL (and HIGH, as maturity grows); everything else goes through triage.
- Pin scanner versions and record them; results are only comparable with the same tool and DB date.
- Rebuild images when the base image is patched — even with no code change.
- Store SBOMs (or attestations) with each release for customers and incident response.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Docker Scout | Docker's own scanner and base-image recommendations | Needs a Docker account; Trivy covers the concepts | — |
| Registry scan-on-push | The registry scans every pushed image | Needs a real registry | Lab 0027 (ECR) |
| Image signing | Prove who built an image | Needs keys and a registry | Lab 0027 |
| Runtime detection (Falco) | Spot attacks in running containers | Runtime security tooling | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Trivy documentation](https://trivy.dev/latest/docs/)
- [Trivy — filtering and `.trivyignore`](https://trivy.dev/latest/docs/configuration/filtering/)
- [Syft](https://github.com/anchore/syft)
- [SPDX specification](https://spdx.dev/) · [CycloneDX specification](https://cyclonedx.org/)
- [BuildKit SBOM attestations](https://docs.docker.com/build/metadata/attestations/sbom/)
- [OpenVEX](https://github.com/openvex/spec)

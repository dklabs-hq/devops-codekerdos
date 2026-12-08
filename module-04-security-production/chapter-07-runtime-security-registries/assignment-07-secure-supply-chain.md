# Assignment 07 — A Secure Supply Chain for Orbit Bazaar

| Module | Chapter | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 4 · Security & Production | 7 · Runtime Security & Registries | Lab 07-01 (L13) · Lab 07-02 (L14) | 3–4 hours, take-home | 🟡 Low-cost · a few cents of ECR storage | Docker, Compose, Trivy, `image-policy-check.sh`, AWS ECR, Cosign |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A **supply chain** is everything between a developer's commit and a running container: base images,
builds, scans, the registry, signatures, the deploy file and the runtime. An attacker only needs one
weak link. In this assignment you connect the controls from Chapters 3, 4 and 7 into one release flow
— and close the last runtime gap.

| Part | What you prove | Points |
|---|---|---|
| **A** — Harden the data tier | You can find the *minimum* capabilities Postgres and Redis need | 20 auto |
| **B** — Release pipeline | You can script build → policy → scan → push → sign → digest-pinned deploy file, and a deploy check that refuses unsigned images | 40 auto |
| **C** — Supply-chain design | You can explain the controls, the keys and the exceptions to a security review | 40 manual |

### Your Scenario

The first production server for ***Orbit Bazaar*** (a fictional company) arrives next week (Chapter 8).
Security's sign-off depends on two things: the data tier must be as locked down as the apps, and no
image may reach production unless it passed the gates **and** carries the platform team's signature.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

```bash
export WORK=~/labs/assignment-07
export APP=~/labs/orbit-bazaar
export AWS_REGION=ap-south-1
export ECR="$(aws sts get-caller-identity --query Account --output text).dkr.ecr.$AWS_REGION.amazonaws.com"
mkdir -p "$WORK" && cd "$WORK"
cp ~/labs/lab-07-02/cosign.pub "$WORK/"
touch "$WORK/.trivyignore"   # scan-gate.sh reads an ignore file next to itself
cp ~/labs/lab-03-02/image-policy-check.sh ~/labs/lab-04-01/scan-gate.sh ~/labs/lab-07-01/audit-containers.sh "$WORK/"
export TRIVY_VERSION=$(grep -oE 'Trivy [0-9.]+' ~/labs/lab-04-01/tool-versions.txt | cut -d' ' -f2)
export COSIGN_PASSWORD=$(cat ~/labs/lab-07-02/cosign.password)
ls "$WORK"; aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR"
```

✅ **Checkpoint:** `cosign.pub`, the three scripts, and `Login Succeeded`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — Harden the Data Tier

> 🎫 **Ticket DKR-710 · from the security team:** "Postgres and Redis still keep Docker's 14 default
> capabilities. Drop them all and add back only what each one proves it needs."

| # | Requirement |
|---|---|
| A1 | In `~/labs/orbit-bazaar/compose.secure.yaml`, `postgres` and `redis` get `cap_drop: [ALL]`, `no-new-privileges`, and the **smallest** `cap_add` list that lets each start and stay healthy |
| A2 | Find the list by experiment: start with none, read `docker compose logs`, add one capability at a time. Record each attempt in `data-tier-caps.md` (capability added → error that remained) |
| A3 | The hardened prod stack (`-f compose.yaml -f compose.prod.yaml -f compose.secure.yaml`) runs with all six services healthy and orders flowing |
| A4 | `audit-containers.sh` shows no `HIGH` finding for any `orbit-bazaar-prod` container; save it as `audit.txt` |

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- The official images start as root, fix ownership of their data folder, then switch to their own
  user. Think about which capabilities "change file owner", "set user ID" and "set group ID" are.
- Test on a **fresh** volume too (`down -v` on a throw-away project name): first-time initialization
  needs more than a restart of an existing database.
- `docker compose … logs postgres` after each try; `Operation not permitted` names the failing step.
- Postgres reads `POSTGRES_PASSWORD_FILE` **as root, before** it switches user — and that file is yours
  with mode 600. Which capability lets root read a file it does not own?

</details>

---

## Part B — The Release Pipeline

> 🎫 **Ticket DKR-711 · from the platform lead:** "Write `release.sh <version>` so that a release is one
> command — and `deploy-check.sh` so that the server refuses anything unsigned."

### `release.sh <version>` must, in this order, stop at the first failure

| # | Step | Tool |
|---|---|---|
| B1 | Build the four app images with `TAG=<version>` | `docker compose build` |
| B2 | Run the image policy on each (`image-policy-check.sh`, 300 MB limit). If an image fails a rule, **fix the Dockerfile** (for example add the missing `org.opencontainers.image.revision` label from a build argument) — never weaken the policy | Lab 03-02 |
| B3 | Run the scan gate on each (`scan-gate.sh`) | Lab 04-01 |
| B4 | Tag and push each to `$ECR/ob/<service>:<version>` | Lab 07-02 |
| B5 | Sign each pushed **digest** with `cosign sign --key ~/labs/lab-07-02/cosign.key` | Lab 07-02 |
| B6 | Write `compose.digests.yaml`: for each service `image: $ECR/ob/<service>:<version>@sha256:…` | Lab 06-02 E1 |

### `deploy-check.sh <compose.digests.yaml>` must

| # | Behaviour |
|---|---|
| B7 | For every `image:` line, run `cosign verify --key cosign.pub` on the image reference |
| B8 | Print one line per image (`VERIFIED` / `REJECTED`) and exit **non-zero** if any image is rejected or not pinned by digest |

Run it for real: `./release.sh 1.4.0`, then `./deploy-check.sh compose.digests.yaml`.

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- Start the script with `set -euo pipefail` — every failing command then stops the release.
- Build straight to the ECR names: `REGISTRY=$ECR/ob TAG=$1 docker compose build` (the dev override has
  the `build:` sections). Pass a revision with a build argument, e.g. `git rev-parse --short HEAD` or
  `date +%Y%m%d%H%M` if the folder is not a Git repository.
- The digest after a push: `aws ecr describe-images --repository-name ob/<s> --image-ids imageTag=<v> --query 'imageDetails[0].imageDigest' --output text`
- `grep -oE '[^ ]+@sha256:[0-9a-f]{64}' compose.digests.yaml` extracts the references.
- Test the failure paths: copy `compose.digests.yaml`, (1) change one digest to a digest that was never
  signed, (2) delete `@sha256:…` from one line — `deploy-check.sh` must refuse both.

</details>

---

## Part C — `supply-chain.md`

For a security review board, in at most two pages:

1. **The flow** — a diagram from commit to running container, naming every control
2. **What each control stops** — a table: control · attack or mistake it prevents · what it does *not* prevent
3. **Keys** — where `cosign.key` should live in production, who can use it, rotation, what to do if it leaks
4. **Exceptions** — how a team gets an exception (e.g. an image that must keep a capability), who approves, when it expires
5. **Gaps** — two weaknesses that remain in this design and how you would close them

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment 07 — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/labs/assignment-07}"; APP="${APP:-$HOME/labs/orbit-bazaar}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
ECR="$(aws sts get-caller-identity --query Account --output text 2>/dev/null).dkr.ecr.$AWS_REGION.amazonaws.com"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
cd "$APP" || exit 1
S() { docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml "$@"; }
ALLOWED="CHOWN DAC_OVERRIDE FOWNER SETGID SETUID"
a_caps() { S config --format json | python3 -c 'import sys,json
s=json.load(sys.stdin)["services"]; allowed=set(sys.argv[1].split())
ok=True
for n in ("postgres","redis"):
    d=s[n]; ok &= "ALL" in d.get("cap_drop",[]) and set(d.get("cap_add",[])) <= allowed and any("no-new-privileges" in o for o in d.get("security_opt",[]))
sys.exit(0 if ok else 1)' "$ALLOWED"; }
a_small(){ S config --format json | python3 -c 'import sys,json; s=json.load(sys.stdin)["services"]; sys.exit(0 if len(s["postgres"].get("cap_add",[]))<=5 and len(s["redis"].get("cap_add",[]))<=3 else 1)'; }
a_health(){ [ "$(S ps --format '{{.Status}}' | grep -c healthy)" -ge 6 ] && curl -fs http://localhost:9080/api/catalog/products | grep -q postgres; }
a_audit(){ ! "$WORK/audit-containers.sh" | grep 'orbit-bazaar-prod' | grep -q ' HIGH '; }
b_script(){ [ -x "$WORK/release.sh" ] && [ -x "$WORK/deploy-check.sh" ] && grep -q 'pipefail' "$WORK/release.sh"; }
b_ecr()  { for s in catalog-api orders-api notifier-worker storefront; do aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.4.0 >/dev/null 2>&1 || return 1; done; }
b_signed(){ for s in catalog-api orders-api notifier-worker storefront; do
    d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.4.0 --query 'imageDetails[0].imageDigest' --output text)
    cosign verify --key "$WORK/cosign.pub" "$ECR/ob/$s@$d" >/dev/null 2>&1 || return 1; done; }
b_digests(){ f="$WORK/compose.digests.yaml"; [ -s "$f" ] && for s in catalog-api orders-api notifier-worker storefront; do
    d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.4.0 --query 'imageDetails[0].imageDigest' --output text)
    grep -q "$ECR/ob/$s:1.4.0@$d" "$f" || return 1; done; }
b_check(){ f="$WORK/compose.digests.yaml"; "$WORK/deploy-check.sh" "$f" >/dev/null 2>&1 || return 1
    t1=$(mktemp); t2=$(mktemp)
    sed -E "s#(ob/storefront:1\.4\.0@sha256:)[0-9a-f]{64}#\1$(printf 'a%.0s' $(seq 64))#" "$f" > "$t1"   # unknown digest
    sed -E "s#(ob/storefront:1\.4\.0)@sha256:[0-9a-f]{64}#\1#" "$f" > "$t2"                          # tag only, no digest
    r=0; "$WORK/deploy-check.sh" "$t1" >/dev/null 2>&1 && r=1; "$WORK/deploy-check.sh" "$t2" >/dev/null 2>&1 && r=1
    rm -f "$t1" "$t2"; return $r; }

line "Assignment 07 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — data tier"
check 8  "postgres/redis: cap_drop ALL, small allowed cap_add, nnp" "A1" a_caps
check 4  "cap_add lists are minimal (≤5 / ≤3)"                     "A2" a_small
check 4  "Hardened prod stack healthy and serving"                  "A3" a_health
check 4  "No HIGH audit findings in orbit-bazaar-prod"              "A4" a_audit
line "Part B — release pipeline"
check 5  "release.sh (with pipefail) and deploy-check.sh exist"     "B1–B8" b_script
check 10 "1.4.0 of all four images in ECR"                          "./release.sh 1.4.0" b_ecr
check 10 "All four 1.4.0 digests carry a valid signature"           "B5" b_signed
check 8  "compose.digests.yaml pins the 1.4.0 digests"              "B6" b_digests
check 7  "deploy-check passes the real file, rejects a tampered one" "B7, B8" b_check
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40)"
for f in data-tier-caps.md supply-chain.md audit.txt; do [ -s "$WORK/$f" ] && line "📄 $f found" || line "📄 $f MISSING"; done
printf '%s' "$OUT" > "$WORK/assignment-result.txt"; echo "Saved to $WORK/assignment-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks when |
|---|---|---|
| **Part A — automatic checks** | 20 | All Part A lines ✅ |
| **Part B — automatic checks** | 40 | All Part B lines ✅ |
| **data-tier-caps.md** | 10 | The experiment is recorded step by step, with the error that justified each capability |
| **supply-chain.md** | 30 | A clear flow diagram (6); an honest control table including what each does *not* stop (10); a realistic key-management answer (6); an exceptions process (4); two real gaps with fixes (4) |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt`, `release.sh`, `deploy-check.sh`, `compose.digests.yaml`, `compose.secure.yaml`,
`data-tier-caps.md`, `audit.txt`, `supply-chain.md`. **Never** submit `cosign.key` or passwords.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Postgres: `chown: … Operation not permitted` on start | `CHOWN` missing for first-time setup | Add it and test again on a fresh volume |
| Postgres: `su-exec: setgroups: Operation not permitted` | `SETGID`/`SETUID` missing | The entrypoint switches users — it needs both |
| `release.sh` stops at the policy step for postgres/redis | The policy is for **your** images only | Run B2/B3 for the four app services, not public images |
| ECR push: `tag invalid … immutable` | `1.4.0` already pushed with different content | A release number is used once: fix, then release `1.4.1` |
| `cosign sign` asks for a password | `COSIGN_PASSWORD` not exported | Before You Start sets it |
| `deploy-check.sh` passes the tampered file | It checks the tag, not the digest, or ignores errors | Verify the full `name:tag@sha256:…` reference and track a failure flag |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

Keep the ECR images and `compose.digests.yaml` — Lab 08-01 deploys them.

```bash
cd ~/labs/orbit-bazaar && docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml down
```

# Answer Key — Assignment Level 3C: A Secure Supply Chain for Orbit Bazaar

> 🔒 Trainer and grader use only. Automatic part: 60 points (20 Part A + 40 Part B). This key covers the
> **40 manual points** (`data-tier-caps.md` 10 · `supply-chain.md` 30).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model solution — Part A (data tier)

```yaml
# additions to compose.secure.yaml
  postgres:
    cap_drop: [ALL]
    cap_add: [CHOWN, DAC_OVERRIDE, FOWNER, SETGID, SETUID]
    security_opt: ["no-new-privileges:true"]
  redis:
    cap_drop: [ALL]
    cap_add: [SETGID, SETUID]
    security_opt: ["no-new-privileges:true"]
```

**Expected experiment log** (fresh volume, i.e. a throw-away project with `down -v`):

| Added so far | Error that remained (postgres) | Why the next capability is needed |
|---|---|---|
| (none) | `cat: /run/secrets/db_password: Permission denied` / `could not read` | The entrypoint reads the password file **as root before switching user**; the file is owned by your UID with mode 600 → `DAC_OVERRIDE` |
| `DAC_OVERRIDE` | `chown: /var/lib/postgresql/data: Operation not permitted` | First-time setup hands the data folder to `postgres` → `CHOWN` |
| `+CHOWN` | `chmod: … Operation not permitted` | Root changes modes of a folder it does not own → `FOWNER` |
| `+FOWNER` | `su-exec: setgroups: Operation not permitted` | Switching to the `postgres` user/group → `SETGID`, `SETUID` |
| all five | starts, healthy | — |

Redis: `su-exec` (or `setpriv`) switches to the `redis` user → `SETGID` + `SETUID`; `/data` already belongs
to `redis` in the image, so no `CHOWN` is needed. Accept a learner who proves a smaller set **on a fresh
volume** with evidence; the automatic check allows up to 5 for postgres and 3 for redis.

## Model solution — Part B

Each Dockerfile needs a revision label to pass policy rule P4 — add `ARG GIT_SHA=unknown` and
`LABEL org.opencontainers.image.revision="$GIT_SHA"`, and pass it from the dev override:
`args: { GIT_SHA: "${GIT_SHA:-unknown}" }`.

**`release.sh`**

```bash
#!/usr/bin/env bash
# release.sh <version> — build → policy → scan → push → sign → compose.digests.yaml. Stops at the first failure.
set -euo pipefail
V="${1:?usage: release.sh <version>}"
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3c}"; APP="${APP:-$WORK/orbit-bazaar}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
SERVICES="catalog-api orders-api notifier-worker storefront"
export GIT_SHA="$(git -C "$APP" rev-parse --short HEAD 2>/dev/null || date +%Y%m%d%H%M)"
export COSIGN_PASSWORD="${COSIGN_PASSWORD:-$(cat "$WORK/cosign.password")}"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR" >/dev/null

echo "== 1/6 build $V (revision $GIT_SHA)"
( cd "$APP" && REGISTRY="$ECR/ob" TAG="$V" docker compose build $SERVICES )
echo "== 2/6 image policy"
for s in $SERVICES; do "$WORK/image-policy-check.sh" "$ECR/ob/$s:$V"; done
echo "== 3/6 scan gate"
for s in $SERVICES; do "$WORK/scan-gate.sh" "$ECR/ob/$s:$V"; done
echo "== 4/6 push"
( cd "$APP" && REGISTRY="$ECR/ob" TAG="$V" docker compose push $SERVICES )
echo "== 5/6 sign digests"
OUT="$WORK/compose.digests.yaml"
printf '# Release %s — %s — every image pinned by digest\nservices:\n' "$V" "$(date -Is)" > "$OUT.tmp"
for s in $SERVICES; do
  D=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag="$V" \
        --query 'imageDetails[0].imageDigest' --output text)
  cosign sign --yes --key "$WORK/cosign.key" "$ECR/ob/$s@$D"
  printf '  %s:\n    image: %s/ob/%s:%s@%s\n' "$s" "$ECR" "$s" "$V" "$D" >> "$OUT.tmp"
done
echo "== 6/6 write $OUT"
mv "$OUT.tmp" "$OUT" && cat "$OUT"
```

**`deploy-check.sh`** (keep `cosign.pub` next to it)

```bash
#!/usr/bin/env bash
# deploy-check.sh <compose.digests.yaml> — every image must be pinned by digest AND carry our signature.
set -uo pipefail
F="${1:?usage: deploy-check.sh <compose.digests.yaml>}"
KEY="${KEY:-$(dirname "$0")/cosign.pub}"
FAIL=0
while read -r ref; do
  [ -z "$ref" ] && continue
  if ! printf '%s' "$ref" | grep -qE '@sha256:[0-9a-f]{64}$'; then echo "REJECTED  $ref  (not pinned by digest)"; FAIL=1; continue; fi
  if cosign verify --key "$KEY" "$ref" >/dev/null 2>&1; then echo "VERIFIED  $ref"; else echo "REJECTED  $ref"; FAIL=1; fi
done < <(sed -nE 's/^[[:space:]]+image:[[:space:]]*([^[:space:]]+).*/\1/p' "$F")
[ "$FAIL" -eq 0 ] && echo "ALL IMAGES VERIFIED" || echo "DEPLOY BLOCKED"
exit "$FAIL"
```

Tested behaviour: the real file → exit 0; a digest that was never signed → `REJECTED`, exit 1; a line
with a tag only → `REJECTED (not pinned by digest)`, exit 1.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model `supply-chain.md` — what full marks look like

**1 · Flow:** commit → CI build (pinned base digests) → hadolint + image policy → Trivy scan gate → push
to ECR (immutable tags, scan on push, lifecycle) → Cosign signs the **digest** → `compose.digests.yaml`
(release record) → server runs `deploy-check`/`cosign verify` with a trusted public key → least-privilege
runtime (`compose.secure.yaml`) → runtime audit + monitoring.

**2 · Control table (honest version):**

| Control | Stops | Does **not** stop |
|---|---|---|
| Pinned base digests | Silent base changes between builds | A vulnerable base you pinned on purpose |
| Image policy + hadolint | Root user, no health check, `latest`, secret-looking ENV | Vulnerable code, logic bugs |
| Trivy gate | Known, fixable CVEs in OS packages and libraries | Zero-days, secrets in unusual formats, malicious-but-clean code |
| Immutable tags | Overwriting a released tag | Pushing a *new* bad tag |
| Signing + verify | Unsigned/tampered images reaching prod; registry compromise | A malicious change that was **signed** by the pipeline; a stolen key |
| Digest pinning in deploy | Tag swaps between test and prod | A bad digest that was approved |
| Runtime least privilege | Escalation after a compromise (caps, setuid, writes) | Data theft through the app's own legitimate access |

**3 · Keys:** private key in a KMS/HSM (`cosign sign --key awskms://…`), used only by the CI role — no
human copy; public key distributed with the server configuration (change-controlled); rotation yearly or
on staff change; if leaked: revoke trust in the old public key on every server, re-sign current releases
with a new key, investigate what was signed during the exposure window. Keyless (Sigstore OIDC + Rekor) is
the modern alternative.

**4 · Exceptions:** a written request (image, rule, reason, compensating control), approved by security +
service owner, recorded in the repo, with an **expiry date** reviewed by the scan job (like `.trivyignore`
`exp:`).

**5 · Gaps (examples):** third-party images (postgres/redis) are pinned but not verified → mirror through
an ECR pull-through cache and sign after scanning; the signing key is a file on a laptop → move to KMS;
no provenance/SBOM attestation → `cosign attest` an SBOM and verify it; no admission at runtime beyond the
deploy script → enforce verification in the deploy tool or orchestrator.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| `data-tier-caps.md` | 10 | Step-by-step experiment with the error that justified each capability, on a fresh volume | Final list without the experiment, or tested only on an existing volume (4–6) | Missing (0) |
| Flow diagram | 6 | Every control from commit to runtime in order | Missing 2+ controls (3) | Missing (0) |
| Control table | 10 | Each control with what it stops **and** what it does not stop — honest limits | Only what it stops (4–6) | Missing (0) |
| Keys | 6 | Storage, access, rotation and a leak response | Two of the four (3) | Missing (0) |
| Exceptions | 4 | Request → approver → record → expiry | Partial process (2) | Missing (0) |
| Gaps | 4 | Two real weaknesses with concrete fixes | One, or fixes vague (2) | Missing (0) |

**Common mistakes:** "signing proves the image is safe" (it proves *who approved* it); `cosign.key`
committed or submitted; postgres caps found only on an already-initialised volume (misses `CHOWN`).

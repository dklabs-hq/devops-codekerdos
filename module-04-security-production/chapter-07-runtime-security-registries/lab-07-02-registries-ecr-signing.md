# Lab 07-02 — Registries: a Private Registry, AWS ECR and Signed Images

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 4 · Security & Production | 7 · Runtime Security & Registries | L14 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟡 Low-cost · a few cents (ECR storage for ~1 GB of images; basic scanning is free) | WSL2, Docker, `registry:3`, openssl, AWS CLI v2, Amazon ECR, Cosign |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "Which image is actually running in production — and who built it?"

Until now Orbit Bazaar pushed images to an open registry on `localhost`. Anyone could push, anyone could
pull, a tag could be overwritten, old images piled up forever, and nothing proved an image came from
the company's build. Production needs a registry that **authenticates**, **encrypts**, **scans**,
**refuses to overwrite releases**, **cleans up after itself** — and images that carry a **signature**.

| Bank | Registry | What it means |
|---|---|---|
| A vault with an armoured door and a guard who checks ID | **TLS + authentication** | Encrypted connections; only known users and machines can push or pull |
| Deposit boxes are numbered and can never be relabelled | **Immutable tags** | Once `1.3.0` is pushed it can never point to different content |
| Every deposit is X-rayed on arrival | **Scan on push** | The registry scans each new image automatically |
| Boxes unclaimed for years are cleared out by policy | **Lifecycle policy** | Old and untagged images are deleted by rules, not by hand |
| A wax seal from the sender | **Signature** (Cosign) | Cryptographic proof of who built **this exact digest** |
| Moving a certified box to the "approved" shelf without opening it | **Promotion by digest** | Production gets the exact bytes that were tested |

![Registry flow: images are built and pushed to a private TLS registry with authentication and to Amazon ECR with scan on push, immutable tags and a lifecycle policy; Cosign signs the image digest with a private key; the digest is promoted to a release tag; deployment verifies the signature with the public key before running](images/lab-07-02-registry-flow.svg)

> **🤔 Quick check — the image is signed. Does that mean it is safe?**
>
> No — it means it is **authentic**: it was signed by whoever holds the private key, and not changed
> since. Safety still comes from scanning (Chapter 4) and hardening (Chapter 3). Signing stops a
> different, unapproved or tampered image from being deployed.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-07-02` (certs, auth, keys) |
| Private registry | container `ob-registry-secure`, `registry.orbitbazaar.local:5443`, user `ci-bot` |
| AWS region | `ap-south-1` (Mumbai) — use your trainer's region if different |
| ECR repositories | `ob/catalog-api`, `ob/orders-api`, `ob/notifier-worker`, `ob/storefront` — tag `Application=orbit-bazaar` |
| Keys | `cosign.key` (private, password-protected), `cosign.pub` (public) |

### Your Scenario

The platform team at ***Orbit Bazaar*** (a fictional company) is moving images to AWS before the first
production server (Chapter 8). Security has one condition: production may only run **signed** images
from the company's registry.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run a registry with TLS and basic authentication, and make Docker trust a private CA
- Create ECR repositories with scan on push, immutable tags, encryption and tags, and push to them
- Read ECR scan findings, and see immutability refuse an overwrite
- Write and preview an ECR lifecycle policy
- Sign an image digest with Cosign, verify it, and detect an unsigned or tampered image
- Promote a tested digest to a release tag without rebuilding

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Lab 07-01: images `localhost:5000/ob/*:1.3.0` built
- **[Setup 00](../../module-00-prework/chapter-00-setup/setup-00-workstation-wsl2-aws.md) Part F:** AWS CLI v2 configured with permissions for ECR in your training account

```bash
docker image ls --format '{{.Repository}}:{{.Tag}}' | grep ':1.3.0'
aws --version
aws sts get-caller-identity --query '{Account:Account, Arn:Arn}' --output table
```

✅ **Checkpoint:** four `localhost:5000/ob/…:1.3.0` images, `aws-cli/2.x`, and your account ID and ARN.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Part A  ob-registry-secure (registry:3)  https://registry.orbitbazaar.local:5443
          TLS: certs/domain.crt (own CA) → trusted via /etc/docker/certs.d/registry.orbitbazaar.local:5443/ca.crt
          auth: htpasswd (bcrypt) user ci-bot
Part B  Amazon ECR  <account>.dkr.ecr.ap-south-1.amazonaws.com/ob/<service>
          scanOnPush=true · IMMUTABLE tags · AES256 encryption · tags Application/Owner
Part C  lifecycle policy: untagged > 7 days → expire · keep newest 10 images
Part D  cosign sign --key cosign.key  <repo>@sha256:…   →   cosign verify --key cosign.pub
        docker buildx imagetools create -t <repo>:release-<date>  <repo>@sha256:…   (promotion, same digest)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

### Step 0 — Variables

```bash
export WORK=~/labs/lab-07-02
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
export REG2="registry.orbitbazaar.local:5443"
mkdir -p "$WORK"/{certs,auth} && chmod 700 "$WORK" && cd "$WORK"
echo "ECR: $ECR"
```

✅ **Checkpoint:** `ECR: <12 digits>.dkr.ecr.ap-south-1.amazonaws.com`.

---

## Part A — A Private Registry With TLS and Authentication  ·  ~20 min

> 🎫 **Ticket DKR-705 · from the platform team:** "Our on-premises customers need a registry inside
> their network. It must encrypt traffic and require a login — no more anonymous `localhost:5000`."

### Step 1 — Certificate and Password File

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout certs/domain.key -out certs/domain.crt \
  -subj "/CN=registry.orbitbazaar.local/O=Orbit Bazaar" \
  -addext "subjectAltName=DNS:registry.orbitbazaar.local"
openssl x509 -in certs/domain.crt -noout -subject -ext subjectAltName

export CI_PASS=$(openssl rand -hex 12)
docker run --rm --entrypoint htpasswd httpd:2.4-alpine -Bbn ci-bot "$CI_PASS" > auth/htpasswd
echo "$CI_PASS" > auth/ci-bot.password && chmod 600 auth/ci-bot.password certs/domain.key
cut -c1-20 auth/htpasswd
```

### Step 2 — Start It, Trust It, Log In

```bash
docker run -d --name ob-registry-secure --restart unless-stopped -p 127.0.0.1:5443:5000 \
  -v "$WORK/certs:/certs:ro" -v "$WORK/auth:/auth:ro" -v ob-registry-secure-data:/var/lib/registry \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  -e REGISTRY_AUTH=htpasswd -e REGISTRY_AUTH_HTPASSWD_REALM="Orbit Bazaar Registry" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  --label app=orbit-bazaar registry:3

grep -q 'registry.orbitbazaar.local' /etc/hosts || echo '127.0.0.1 registry.orbitbazaar.local' | sudo tee -a /etc/hosts
sudo mkdir -p "/etc/docker/certs.d/$REG2" && sudo cp certs/domain.crt "/etc/docker/certs.d/$REG2/ca.crt"

curl -s -o /dev/null -w 'anonymous: HTTP %{http_code}\n' --cacert certs/domain.crt "https://$REG2/v2/"
curl -s -o /dev/null -w 'ci-bot:    HTTP %{http_code}\n' --cacert certs/domain.crt -u "ci-bot:$CI_PASS" "https://$REG2/v2/"
docker login "$REG2" -u ci-bot --password-stdin < auth/ci-bot.password
docker tag localhost:5000/ob/catalog-api:1.3.0 "$REG2/ob/catalog-api:1.3.0"
docker push "$REG2/ob/catalog-api:1.3.0" | tail -1
```

**🔍 What the commands do**

- `openssl req -x509` creates a self-signed certificate; Docker requires the host name in the
  **subjectAltName** (SAN), not only in the CN.
- `htpasswd -B` stores the password as a **bcrypt** hash — the only format the registry accepts.
- The registry reads its TLS and auth settings from `REGISTRY_*` environment variables (they map to its
  config file).
- Docker trusts a private CA per registry through `/etc/docker/certs.d/<host:port>/ca.crt` — no daemon
  restart needed. `/etc/hosts` makes the name resolve to your laptop.
- `docker login … --password-stdin` keeps the password out of your shell history and process list.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Certificate | Step 1 | `subject=CN=registry.orbitbazaar.local…` and `DNS:registry.orbitbazaar.local` |
| Auth | Step 2 | `anonymous: HTTP 401`, `ci-bot: HTTP 200` |
| Login + push | Step 2 | `Login Succeeded`; `1.3.0: digest: sha256:…` |

Ticket DKR-705 is done.

---

## Part B — Amazon ECR  ·  ~25 min

> 🎫 **Ticket DKR-706 · from the cloud team:** "Create ECR repositories for the four services: scan on
> push, immutable tags, encrypted, tagged for cost reports. Push release 1.3.0."

### Step 3 — Create the Repositories

```bash
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr create-repository --region "$AWS_REGION" --repository-name "ob/$s" \
    --image-scanning-configuration scanOnPush=true \
    --image-tag-mutability IMMUTABLE \
    --encryption-configuration encryptionType=AES256 \
    --tags Key=Application,Value=orbit-bazaar Key=Owner,Value=platform \
    --query 'repository.repositoryUri' --output text
done
aws ecr describe-repositories --region "$AWS_REGION" \
  --query "repositories[?starts_with(repositoryName, 'ob/')].{Repo:repositoryName, Scan:imageScanningConfiguration.scanOnPush, Tags:imageTagMutability}" --output table
```

### Step 4 — Log In and Push 1.3.0

```bash
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR"
for s in catalog-api orders-api notifier-worker storefront; do
  docker tag "localhost:5000/ob/$s:1.3.0" "$ECR/ob/$s:1.3.0"
  docker push "$ECR/ob/$s:1.3.0" | tail -1
done
aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api \
  --query 'imageDetails[].{Tags:join(`,`, imageTags || `[]`), Digest:imageDigest, MB:imageSizeInBytes}' --output table
```

### Step 5 — Immutability and Scan Results

```bash
docker tag localhost:5000/ob/storefront:1.3.0 "$ECR/ob/catalog-api:1.3.0"
docker push "$ECR/ob/catalog-api:1.3.0" 2>&1 | tail -1
docker tag localhost:5000/ob/catalog-api:1.3.0 "$ECR/ob/catalog-api:1.3.0"

aws ecr wait image-scan-complete --region "$AWS_REGION" --repository-name ob/catalog-api --image-id imageTag=1.3.0
aws ecr describe-image-scan-findings --region "$AWS_REGION" --repository-name ob/catalog-api --image-id imageTag=1.3.0 \
  --query '{Status:imageScanStatus.status, Counts:imageScanFindings.findingSeverityCounts}' --output json
```

**🔍 What the commands do**

- `create-repository` sets everything at creation time: `scanOnPush`, `IMMUTABLE` tags, encryption at
  rest, and **tags** that cost reports group by.
- `get-login-password` returns a token valid for **12 hours**; `docker login` stores it. Servers use an
  IAM role and a credential helper instead (Lab 08-01).
- Pushing **different** content (here the storefront image) under `catalog-api:1.3.0` is refused: the
  tag is immutable. Re-tagging back afterwards keeps your local copy correct.
- ECR's basic scanning runs automatically after each push; `wait image-scan-complete` blocks until it
  finishes, and the findings summarise by severity.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Repositories | Step 3 table | Four `ob/…` repos, `Scan True`, `IMMUTABLE` |
| Pushed | Step 4 | `1.3.0: digest: sha256:…` four times; `describe-images` shows the tag and digest |
| Different image | Step 5 push | `tag invalid: The image tag '1.3.0' already exists … cannot be overwritten because the repository is immutable` |
| Scan | Step 5 | `"Status": "COMPLETE"` and severity counts (possibly empty) |

Ticket DKR-706 is done.

---

## Part C — Lifecycle Rules  ·  ~10 min

> 🎫 **Ticket DKR-707 · from the finance team:** "Registry storage grows every month. Keep what we need
> for rollbacks, delete the rest automatically."

### Step 6 — Write, Preview and Apply a Policy

```bash
cat > "$WORK/lifecycle.json" <<'EOF'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Remove untagged images (layers of overwritten builds) after 7 days",
      "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7 },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Keep the newest 10 images - enough to roll back several releases",
      "selection": { "tagStatus": "any", "countType": "imageCountMoreThan", "countNumber": 10 },
      "action": { "type": "expire" }
    }
  ]
}
EOF
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr put-lifecycle-policy --region "$AWS_REGION" --repository-name "ob/$s" \
    --lifecycle-policy-text "file://$WORK/lifecycle.json" --query repositoryName --output text
done
aws ecr start-lifecycle-policy-preview --region "$AWS_REGION" --repository-name ob/catalog-api --query status --output text
sleep 10
aws ecr get-lifecycle-policy-preview --region "$AWS_REGION" --repository-name ob/catalog-api \
  --query '{Status:status, WouldExpire:length(previewResults)}' --output table
```

**🔍 What the commands do:** rules are evaluated by priority. Rule 1 cleans up untagged images after a
week; rule 2 (`tagStatus: any` must be the lowest priority) keeps only the newest ten. A **preview**
shows what *would* be deleted — always preview before applying a new rule to a busy repository.

✅ **Checkpoint:** four repository names printed; the preview finishes `COMPLETE` with `WouldExpire 0`
(you have only one image). Ticket DKR-707 is done.

---

## Part D — Sign, Verify, Promote  ·  ~25 min

> 🎫 **Ticket DKR-708 · from the security team:** "Production will only run images signed by the
> platform team. Sign release 1.3.0, show that verification passes for it and fails for anything else,
> and promote it to a release tag without rebuilding."

### Step 7 — Install Cosign and Create the Keys

```bash
COSIGN_VERSION=$(curl -s https://api.github.com/repos/sigstore/cosign/releases/latest | python3 -c 'import sys, json; print(json.load(sys.stdin)["tag_name"].lstrip("v"))')
curl -sSfL -o /tmp/cosign "https://github.com/sigstore/cosign/releases/download/v${COSIGN_VERSION}/cosign-linux-amd64"
sudo install -m 0755 /tmp/cosign /usr/local/bin/cosign && cosign version 2>&1 | grep -i gitversion

export COSIGN_PASSWORD=$(openssl rand -hex 16)
echo "$COSIGN_PASSWORD" > "$WORK/cosign.password" && chmod 600 "$WORK/cosign.password"
cd "$WORK" && cosign generate-key-pair && ls -l cosign.key cosign.pub && chmod 600 cosign.key
```

### Step 8 — Sign the Digest and Verify

```bash
DIGEST=$(aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text)
IMAGE="$ECR/ob/catalog-api@$DIGEST"; echo "$IMAGE" | tee "$WORK/signed-image.txt"

cosign sign --yes --key cosign.key "$IMAGE"
cosign verify --key cosign.pub "$IMAGE" | python3 -m json.tool | head -12

OTHER=$(aws ecr describe-images --region "$AWS_REGION" --repository-name ob/storefront --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text)
cosign verify --key cosign.pub "$ECR/ob/storefront@$OTHER" 2>&1 | tail -1
```

### Step 9 — Promote the Tested Digest

```bash
REL="release-$(date +%Y%m%d)"
docker buildx imagetools create -t "$ECR/ob/catalog-api:$REL" "$IMAGE"
aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api --image-ids imageTag="$REL" --query 'imageDetails[0].imageDigest' --output text
cosign verify --key cosign.pub "$ECR/ob/catalog-api:$REL" >/dev/null && echo "release tag $REL: signature verified"
```

**🔍 What the commands do**

- Cosign signs the **digest**, never a tag: the signature says "these exact bytes were approved by the
  holder of `cosign.key`". The private key is encrypted with `COSIGN_PASSWORD`; `cosign.pub` can be
  shared with every server.
- `--yes` accepts the prompt about recording the signature in **Rekor**, Sigstore's public transparency
  log — an append-only record that a signature existed. (For images that must stay entirely private,
  companies run their own log or keep signatures registry-only; see the Architect Extension.)
- The signature is stored **in the registry**, next to the image, as an extra artifact.
- `verify` checks the signature with the public key. The storefront image was never signed: verification
  **fails** — exactly what a deploy step needs.
- `imagetools create` adds a new tag to the **same** digest without pulling or rebuilding. Because the
  signature belongs to the digest, the promoted tag verifies too.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Cosign | Step 7 | `GitVersion: v2.x` or newer; `cosign.key` (mode 600) and `cosign.pub` |
| Signed | Step 8 | `Pushing signature to: …/ob/catalog-api` |
| Verified | Step 8 | JSON with `"docker-manifest-digest": "sha256:…"` matching `$DIGEST` |
| Unsigned rejected | Step 8 last line | `Error: no signatures found` (or `no matching signatures`) |
| Promoted | Step 9 | The release tag has the **same** digest, and `signature verified` |

Ticket DKR-708 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 07-02 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-07-02}"; REG2="${REG2:-registry.orbitbazaar.local:5443}"; B="$WORK/broken"
if [ "${1:-}" = "reset" ]; then
  [ -f "$B/ca.crt.bak" ] && sudo cp "$B/ca.crt.bak" "/etc/docker/certs.d/$REG2/ca.crt"
  rm -rf "$B"; echo "Reset done (log in to ECR again if you logged out)."; exit 0
fi
mkdir -p "$B"
sudo cp "/etc/docker/certs.d/$REG2/ca.crt" "$B/ca.crt.bak" && sudo rm "/etc/docker/certs.d/$REG2/ca.crt"
docker logout "$REG2" >/dev/null 2>&1
( cd "$B" && COSIGN_PASSWORD=other cosign generate-key-pair >/dev/null 2>&1 )
cat <<'EOF'
Four incidents:
  INC-1 "CI can't pull from our private registry any more:  docker pull registry.orbitbazaar.local:5443/ob/catalog-api:1.3.0"
  INC-2 "After fixing INC-1, the pull says something about authentication."
  INC-3 "The new deploy server verifies with broken/cosign.pub and rejects our signed image. Is the image bad?"
  INC-4 "A developer wants to 'quickly fix' catalog-api 1.3.0 in ECR by pushing a new build with the same tag. What happens, and what should they do instead?"
Write incidents.md (evidence, cause, fix). When done: ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- `x509: certificate signed by unknown authority` → where does Docker look for a registry's CA?
- `no basic auth credentials` / `unauthorized` → `docker login` and the password file from Step 1.
- A signature is valid only with the **public key that matches the private key** that signed it.
- Immutable tags: what would a new version number cost? What does it protect?

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 07-02 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-07-02}"; AWS_REGION="${AWS_REGION:-ap-south-1}"; REG2="${REG2:-registry.orbitbazaar.local:5443}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null); ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
E() { aws ecr --region "$AWS_REGION" "$@"; }
c_tls()   { [ "$(curl -s -o /dev/null -w '%{http_code}' --cacert "$WORK/certs/domain.crt" "https://$REG2/v2/")" = "401" ] && \
            [ "$(curl -s -o /dev/null -w '%{http_code}' --cacert "$WORK/certs/domain.crt" -u "ci-bot:$(cat "$WORK/auth/ci-bot.password")" "https://$REG2/v2/ob/catalog-api/tags/list")" = "200" ]; }
c_trust() { [ -f "/etc/docker/certs.d/$REG2/ca.crt" ]; }
c_repos() { for s in catalog-api orders-api notifier-worker storefront; do
              [ "$(E describe-repositories --repository-names "ob/$s" --query 'repositories[0].[imageScanningConfiguration.scanOnPush, imageTagMutability]' --output text | tr -s "[:space:]" " " | sed "s/ $//")" = "True IMMUTABLE" ] || return 1; done; }
c_pushed(){ for s in catalog-api orders-api notifier-worker storefront; do E describe-images --repository-name "ob/$s" --image-ids imageTag=1.3.0 >/dev/null || return 1; done; }
c_scan()  { [ "$(E describe-image-scan-findings --repository-name ob/catalog-api --image-id imageTag=1.3.0 --query imageScanStatus.status --output text)" = "COMPLETE" ]; }
c_life()  { [ "$(E get-lifecycle-policy --repository-name ob/catalog-api --query lifecyclePolicyText --output text | python3 -c 'import sys,json; print(len(json.load(sys.stdin)["rules"]))')" = "2" ]; }
c_signed(){ cosign verify --key "$WORK/cosign.pub" "$(cat "$WORK/signed-image.txt")" >/dev/null 2>&1; }
c_promo() { d=$(E describe-images --repository-name ob/catalog-api --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text); \
            E describe-images --repository-name ob/catalog-api --query 'imageDetails[].[imageDigest, join(`,`, imageTags || `[]`)]' --output text | grep "$d" | grep -q 'release-'; }
c_keys()  { [ "$(stat -c %a "$WORK/cosign.key")" = "600" ] && [ -s "$WORK/cosign.pub" ]; }
c_inc()   { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 07-02 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 15 "Private registry: TLS, 401 anonymous, 200 for ci-bot" "Part A" c_tls
check 5  "Docker trusts the registry CA"                       "/etc/docker/certs.d/…/ca.crt" c_trust
check 15 "Four ECR repos: scan on push + IMMUTABLE"             "Step 3" c_repos
check 10 "1.3.0 pushed to all four repos"                       "Step 4" c_pushed
check 5  "Scan of catalog-api 1.3.0 complete"                   "Step 5" c_scan
check 10 "Lifecycle policy with two rules"                      "Step 6" c_life
check 20 "catalog-api digest signed and verifiable"             "Steps 7–8" c_signed
check 10 "Digest promoted to a release-… tag"                   "Step 9" c_promo
check 5  "Private key protected (600), public key present"      "Step 7" c_keys
check 5  "incidents.md covers INC-1 to INC-4"                   "Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 70 ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Private registry with TLS, auth and trust | 20 |
| ECR: repositories, pushes, scan, lifecycle | 40 |
| Signing, promotion, key handling | 35 |
| Break-it write-up | 5 |
| **Pass mark** | **70 / 100** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, `lifecycle.json`, `cosign.pub`, `signed-image.txt`, and
`evidence.md` with the immutability error, the scan counts and the verify outputs. **Never** submit
`cosign.key`, `cosign.password`, `auth/` or `certs/domain.key`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — A Pull-Through Cache for Docker Hub

Every server pulling `postgres` and `redis` from Docker Hub hits rate limits and depends on Docker
Hub being up. ECR can cache public images on first pull:

```bash
# Docker Hub needs credentials stored in Secrets Manager with the prefix ecr-pullthroughcache/
aws secretsmanager create-secret --region "$AWS_REGION" --name ecr-pullthroughcache/docker-hub \
  --secret-string '{"username":"<your Docker Hub user>","accessToken":"<a read-only Docker Hub token>"}'
aws ecr create-pull-through-cache-rule --region "$AWS_REGION" --ecr-repository-prefix docker-hub \
  --upstream-registry-url registry-1.docker.io \
  --credential-arn "$(aws secretsmanager describe-secret --region "$AWS_REGION" --secret-id ecr-pullthroughcache/docker-hub --query ARN --output text)"
docker pull "$ECR/docker-hub/library/redis:7.4-alpine"
```

### E2 — Discuss: Key Management and Policy

Who holds `cosign.key` — a person, a CI system, a cloud KMS key (`cosign sign --key awskms://…`)? What
happens when it leaks? Compare with **keyless** signing (Sigstore with your CI's OIDC identity). Where
would the "verify before run" check live: a deploy script (Lab 08-01), a host policy, or an admission
controller in Kubernetes?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `x509: certificate is not valid for any names` | The certificate has no SAN | Re-create it with `-addext "subjectAltName=DNS:…"` |
| `x509: certificate signed by unknown authority` | The CA is not in `/etc/docker/certs.d/<host:port>/ca.crt` | Copy `domain.crt` there (exact folder name with the port) |
| `no basic auth credentials` | Not logged in to that registry | `docker login` with the right host |
| `AccessDeniedException` from `aws ecr …` | Your IAM user/role lacks ECR permissions | Ask the trainer for the training policy (ECR full access in the lab account) |
| `denied: Your authorization token has expired` | The ECR token lasts 12 hours | Run the `get-login-password` line again |
| `cosign: … UNAUTHORIZED` | Cosign uses Docker's saved credentials, which expired | Log in to ECR again, then retry |
| `no matching signatures` for the signed image | Wrong public key, or a different digest | Compare the digest in `signed-image.txt`; use the matching `cosign.pub` |
| Cosign asks for a password | `COSIGN_PASSWORD` is not set in this terminal | `export COSIGN_PASSWORD=$(cat ~/labs/lab-07-02/cosign.password)` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep the ECR repositories, images, signatures and keys** — Chapter 8 deploys from them. Remove only
the private registry:

```bash
./break.sh reset
docker rm -f ob-registry-secure && docker volume rm ob-registry-secure-data
docker logout "$REG2" 2>/dev/null
```

After Lab 08-02 (or if you stop the course here), delete the ECR repositories:

```bash
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr delete-repository --region "$AWS_REGION" --repository-name "ob/$s" --force --query repository.repositoryName --output text
done
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A company registry needs TLS, authentication, scanning, immutable release tags and lifecycle rules.
- Docker trusts private CAs per registry via `/etc/docker/certs.d/<host:port>/ca.crt`.
- ECR sets scan-on-push, immutability and encryption per repository; tokens last 12 hours.
- Lifecycle policies keep enough for rollbacks and delete the rest — preview first.
- Sign **digests**; verify with the public key before deploying; signatures follow the digest to any tag.
- Promote by digest instead of rebuilding: production runs exactly what was tested.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- One registry of record per environment; mirror or cache everything external.
- Release tags immutable; deploy by digest; keep N releases for rollback.
- Sign in CI with a key held in KMS (or keyless with OIDC); never on laptops.
- Verify signatures in the deploy path — Lab 08-01 refuses to start unsigned images.
- Tag repositories for cost and ownership; alert on scan findings above your threshold.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| ECR enhanced scanning (Amazon Inspector) | Continuous scanning with OS + language findings | Extra cost | — |
| Cross-region / cross-account replication | Copies images automatically | Multi-account setup | Architect discussion |
| Keyless signing and attestations in CI | Sign with the pipeline's identity | CI/CD is a separate program | — |
| Harbor and other self-hosted registries | Full-featured on-prem registries | Product choice | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Deploy a registry server (TLS, auth)](https://distribution.github.io/distribution/about/deploying/)
- [Docker: verify repository client with certificates](https://docs.docker.com/engine/security/certificates/)
- [Amazon ECR user guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR image tag mutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html) · [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html) · [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [Sigstore Cosign — signing containers](https://docs.sigstore.dev/cosign/signing/signing_with_containers/)
- [`docker buildx imagetools create`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/create/)
# 0813 — Signed Images Only: cosign Keyless Signing and Kyverno Admission

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 52 · Supply chain and secrets | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Nothing extra (two small Kyverno pods) | Sigstore cosign 3.1.7, `sigstore/cosign-installer` v4.1.4, Kyverno 1.20 (chart 3.10.0), `ImageValidatingPolicy`, GitHub Actions OIDC |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Lab 0811 made sure no image with a known critical CVE is **published**. Nothing yet stops the cluster from **running** an image
that never went through that pipeline: pushed from a laptop, built from a fork, or swapped in the registry under the same tag.
The fix is a chain of evidence: **sign** what CI built, and **verify** the signature before a pod may start.

| Piece | What it does | Here |
|---|---|---|
| **cosign** (Sigstore) | Signs an image **digest** and stores the signature next to it in the registry | In `image.yml`, after the push |
| **Keyless signing** | No private key to store or leak: the CI job's **OIDC identity** gets a 10-minute certificate from **Fulcio** | Identity = `https://github.com/<you>/ob-shop-k8s/.github/workflows/image.yml@refs/tags/v4.1.2` |
| **Rekor** | A public, append-only transparency log: every signature is recorded and can't be silently removed or backdated | The signature's proof of time |
| **Attestation** | A signed statement **about** the image, here its SBOM (CycloneDX) | `cosign attest --type cyclonedx` |
| **Kyverno** | A policy engine running as an admission webhook | An `ImageValidatingPolicy` for the `shop` namespace |

```text
 git tag v4.1.2 ─► image.yml (GitHub Actions, permissions: id-token: write)
                   build ─► Trivy gate ─► push ─► digest sha256:…
                                                   │ OIDC token ─► Fulcio: certificate for ".../image.yml@refs/tags/v4.1.2"
                                                   ├─ cosign sign    ─► signature  ─┐ stored in GHCR next to the image
                                                   └─ cosign attest  ─► SBOM statement┘ and logged in Rekor
 helm upgrade / kubectl ─► API server ─► Kyverno admission webhook (ImageValidatingPolicy, namespace shop)
                                          is ghcr.io/<you>/ob-shop-api signed by THAT workflow for a v*.*.* tag?
                                          yes ─► pod created           no ─► request denied, with the reason
```

![Signed images only: pushing the tag v4.1.2 runs image.yml in GitHub Actions with permission to request an OIDC token; after the Trivy gate and the push, cosign gets a short-lived certificate from Fulcio for the workflow's identity, signs the image digest and attests the SBOM, storing both next to the image in GHCR and recording them in the Rekor transparency log; when Helm or kubectl creates a pod in the shop namespace, the API server asks Kyverno's admission webhook, whose ImageValidatingPolicy checks that the ob-shop-api image was signed by exactly that workflow for a version tag; signed images are admitted, anything else is denied with the policy's message](images/0813-cosign-kyverno.svg)

> 🧠 **Why the digest, not the tag?** `4.1.2` is a label anyone with push rights can move to another image. `sha256:…` is the
> content itself. cosign signs the digest; Kyverno resolves the tag to its digest at admission and checks **that**.

### Your scenario

> 🎫 **Ticket OB-8131 · from Kirana Express's security review:** "How do you know that what runs in production is what your CI
> built and scanned? A tag isn't proof. We need cryptographic evidence per release and enforcement in the cluster, without
> long-lived signing keys."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain keyless signing: OIDC identity, Fulcio certificates, the Rekor transparency log, and why it removes key management
- Sign an image by digest and attest its SBOM in GitHub Actions with least-privilege permissions
- Verify signatures and attestations with cosign, pinning the exact signer identity and issuer
- Install Kyverno and roll out an `ImageValidatingPolicy` safely: audit first, then deny
- Diagnose an admission denial and explain why the policy must not be loosened to make it pass

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0811 | `image.yml` has the Trivy gate and SBOM release; `gh release view v4.1.1 --repo "$GHUSER/ob-shop-k8s"` lists `sbom.cdx.json`; the shop runs 4.1.1 |
| Package public | `ghcr.io/<you>/ob-shop-api` is **Public** (lab 0601): Kyverno pulls signatures anonymously |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0813
cat > ~/codekerdos/labs/0813/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0813 — Start here. cosign 3.1.7 (checksum-verified) into ~/.local/bin; the Kyverno Helm repository; the Kyverno values and
# the image policy (with your GitHub user and image name filled in) into ob-shop-k8s/security/kyverno (kept if present).
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0813"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
CV=3.1.7; mkdir -p "$HOME/.local/bin"
if "$HOME/.local/bin/cosign" version 2>/dev/null | grep -q "v$CV"; then ok "cosign $CV already installed"
else
  T=$(mktemp -d); B="https://github.com/sigstore/cosign/releases/download/v$CV"
  curl -fsSLo "$T/cosign-linux-amd64" "$B/cosign-linux-amd64" && curl -fsSLo "$T/cosign_checksums.txt" "$B/cosign_checksums.txt"
  EXP=$(grep ' cosign-linux-amd64$' "$T/cosign_checksums.txt" | cut -d' ' -f1); GOT=$(sha256sum "$T/cosign-linux-amd64" | cut -d' ' -f1)
  [ -n "$EXP" ] && [ "$EXP" = "$GOT" ] || { echo "  ✖ checksum mismatch for cosign: stop and tell the trainer"; exit 1; }
  install -m 0755 "$T/cosign-linux-amd64" "$HOME/.local/bin/cosign" && rm -rf "$T"
  ok "installed cosign $CV (checksum matches)"
fi
command -v cosign | grep -q "$HOME/.local/bin" || echo "  ⚠ another cosign comes first in PATH: $(command -v cosign)"
grep -q 'Release with the SBOM attached' "$R/.github/workflows/image.yml" || { echo "  ✖ image.yml has no SBOM release step → lab 0811"; exit 1; }
ok "image.yml from lab 0811 found"
helm repo add kyverno https://kyverno.github.io/kyverno/ >/dev/null 2>&1 || true
helm repo update kyverno >/dev/null && ok "Helm repository kyverno"
mkdir -p "$R/security/kyverno"
[ -f "$R/security/kyverno/kyverno-values.yaml" ] || cat > "$R/security/kyverno/kyverno-values.yaml" <<'EOF'
# Kyverno 1.20 (lab 0813): chart kyverno/kyverno, version pinned in the install command. Lean for a small cluster:
# the admission controller (checks requests) and the reports controller (policy reports); no background or cleanup controller.
# Kyverno never applies policies to its own namespace or to kube-system (chart defaults): a broken policy can't lock the cluster.
admissionController:
  replicas: 1                      # production: 3, spread across nodes; with failurePolicy Fail it is in every pod's path
  container:
    resources:
      requests:
        cpu: 50m
        memory: 128Mi
      limits:
        memory: 384Mi
reportsController:
  enabled: true
  resources:
    requests:
      cpu: 20m
      memory: 64Mi
    limits:
      memory: 256Mi
backgroundController:
  enabled: false                   # only needed for generate/mutate-existing policies
cleanupController:
  enabled: false                   # only needed for cleanup policies
EOF
if [ ! -f "$R/security/kyverno/require-signed-shop-api.yaml" ]; then
cat > "$R/security/kyverno/require-signed-shop-api.yaml" <<'EOF'
# Only images built AND signed by our release workflow, for a version tag, may run as the shop api (lab 0813).
# Keyless signing: no key to steal or rotate. The identity is the workflow file + the tag, vouched for by GitHub's OIDC
# provider, written into a short-lived Fulcio certificate and logged in Rekor, Sigstore's public transparency log.
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: require-signed-shop-api
  annotations:
    policies.kyverno.io/title: Signed shop api images only
    policies.kyverno.io/description: >-
      Pods in the shop namespace may run ghcr.io/OWNER/ob-shop-api only if it was signed keylessly by the image.yml
      workflow of GHUSER/ob-shop-k8s for a tag vMAJOR.MINOR.PATCH.
spec:
  validationActions: [Audit]        # first report only; switched to Deny once everything running passes
  failurePolicy: Fail               # if Kyverno can't decide (down, timeout), the pod is refused, never let through
  webhookConfiguration:
    timeoutSeconds: 15
  matchConstraints:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: shop
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]         # Kyverno also generates the same rule for Deployments, ReplicaSets, StatefulSets…
  matchImageReferences:
    - glob: "ghcr.io/OWNER/ob-shop-api*"
  validationConfigurations:
    required: true
    mutateDigest: false             # true pins pods to the verified digest (stricter), but the live spec then differs from Git
    verifyDigest: false
  attestors:
    - name: release
      cosign:
        keyless:
          identities:
            - issuer: https://token.actions.githubusercontent.com
              subjectRegExp: '^https://github\.com/GHUSER/ob-shop-k8s/\.github/workflows/image\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$'
        ctlog:
          url: https://rekor.sigstore.dev
  validations:
    - expression: >-
        images.containers.filter(i, i.startsWith("ghcr.io/OWNER/ob-shop-api")).all(i,
        verifyImageSignatures(i, [attestors.release]) > 0)
      message: >-
        ob-shop-api images must be signed (cosign keyless) by GHUSER/ob-shop-k8s .github/workflows/image.yml for a release tag
EOF
  sed -i "s#OWNER#$OWNER#g; s#GHUSER#$GHUSER#g" "$R/security/kyverno/require-signed-shop-api.yaml"
fi
grep -q "ghcr.io/$OWNER/ob-shop-api" "$R/security/kyverno/require-signed-shop-api.yaml" && ok "security/kyverno/{kyverno-values,require-signed-shop-api}.yaml (for ghcr.io/$OWNER)"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0813/start-lab.sh.tmp ~/codekerdos/labs/0813/start-lab.sh && chmod +x ~/codekerdos/labs/0813/start-lab.sh && ~/codekerdos/labs/0813/start-lab.sh
```

</details>

✅ **Checkpoint:** `cosign 3.1.7` (checksum matches), `image.yml from lab 0811 found`, the Helm repository, the two files for
`ghcr.io/<you>`, `READY`.

---

### ⭐ Step 1 — Sign in CI (version 4.1.2)

<details>
<summary>👉 <b>Click to view</b> — the new <code>.github/workflows/image.yml</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
source ~/codekerdos/labs/p8-env.sh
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
      contents: write              # create the GitHub release that carries the SBOM
      packages: write
      id-token: write              # lab 0813: an OIDC token for keyless signing (cosign → Fulcio); nothing else gets it
    env:
      TRIVY_VERSION: "0.76.2"
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.14"     # the same Python as the image
      - name: Run the tests (with the app's requirements, so the tracing tests run too)
        run: |
          python -m pip install --quiet -r api/requirements.txt
          python -m unittest discover -s tests -v
      - name: Work out the image name and version
        id: meta
        run: |
          OWNER="${GITHUB_REPOSITORY_OWNER,,}"
          VERSION="${GITHUB_REF_NAME#v}"
          [ "$GITHUB_REF_TYPE" = tag ] || VERSION="0.0.0-${GITHUB_SHA::7}"
          echo "image=ghcr.io/$OWNER/ob-shop-api" >> "$GITHUB_OUTPUT"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
      - uses: docker/setup-buildx-action@v4
      - name: Build (not pushed yet)
        uses: docker/build-push-action@v7
        with:
          context: .
          load: true
          build-args: APP_VERSION=${{ steps.meta.outputs.version }}
          tags: ${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}
      - name: Install Trivy (pinned, checksum-verified)
        run: |
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy
          sudo install -m 0755 trivy /usr/local/bin/trivy
      - name: Gate - no fixable CRITICAL vulnerability may be published
        run: trivy image --severity CRITICAL --ignore-unfixed --exit-code 1 --ignorefile .trivyignore.yaml "${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}"
      - name: SBOM (CycloneDX)
        run: trivy image --format cyclonedx --output sbom.cdx.json "${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}"
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Push (only after the gate passed)
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          build-args: APP_VERSION=${{ steps.meta.outputs.version }}
          tags: ${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}
      - name: Install cosign (pinned)
        uses: sigstore/cosign-installer@v4.1.4    # production: pin actions by full commit SHA
        with:
          cosign-release: v3.1.7
      - name: Sign the pushed image by digest (keyless)
        env:
          IMAGE: ${{ steps.meta.outputs.image }}@${{ steps.push.outputs.digest }}
        run: cosign sign --yes "$IMAGE"
      - name: Attest the SBOM to the same digest
        env:
          IMAGE: ${{ steps.meta.outputs.image }}@${{ steps.push.outputs.digest }}
        run: cosign attest --yes --type cyclonedx --predicate sbom.cdx.json "$IMAGE"
      - name: Release with the SBOM attached
        if: github.ref_type == 'tag'
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "$GITHUB_REF_NAME" sbom.cdx.json --title "$GITHUB_REF_NAME" --notes "ob-shop-api ${{ steps.meta.outputs.version }} · SBOM (CycloneDX) attached"
IMAGE_YML
git diff --stat
```

</details>

| New in `image.yml` | Why |
|---|---|
| `id-token: write` on the build job only | Lets **this** job ask GitHub for an OIDC token; without it keyless signing is impossible |
| `id: push` on the push step → `steps.push.outputs.digest` | Sign `image@sha256:…`, never `image:tag` |
| `sigstore/cosign-installer@v4.1.4` with `cosign-release: v3.1.7` | A pinned cosign; in production pin the action by commit SHA too (lab 0508) |
| `cosign sign --yes "$IMAGE"` | Keyless: token → Fulcio certificate for the workflow's identity → signature in GHCR (as an OCI referrer), entry in Rekor |
| `cosign attest --type cyclonedx --predicate sbom.cdx.json` | The SBOM becomes a **signed** statement bound to the same digest |
| After the gate and the push | Only images that passed Trivy ever get a signature |

Release it:

```bash
source ~/codekerdos/labs/p8-env.sh
git add .github/workflows/image.yml
git commit -qm "OB-8131: sign images keylessly and attest the SBOM"
git push -q && git tag v4.1.2 && git push -q origin v4.1.2
sleep 10; gh run watch "$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
gh run view "$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --log | grep -iE 'tlog entry|Pushing signature|rekor' | head -4
```

✅ **Checkpoint:** the run ends `✓` with the steps **Sign the pushed image by digest** and **Attest the SBOM** green; the log
mentions a transparency-log (Rekor) entry for both.

---

### ⭐ Step 2 — Verify Like a Customer Would

```bash
source ~/codekerdos/labs/p8-env.sh
ID="^https://github.com/$GHUSER/ob-shop-k8s/.github/workflows/image.yml@refs/tags/v"
ISS=https://token.actions.githubusercontent.com
cosign verify "$IMG:4.1.2" --certificate-identity-regexp "$ID" --certificate-oidc-issuer "$ISS" -o json > ~/codekerdos/labs/0813/verify-4.1.2.json \
  && echo "✔ 4.1.2: signed by our release workflow"
python3 -m json.tool ~/codekerdos/labs/0813/verify-4.1.2.json | grep -E '"(Subject|Issuer|githubWorkflowRef|githubWorkflowTrigger|docker-manifest-digest)"' | head -6
cosign verify "$IMG:4.1.2" --certificate-identity-regexp "@refs/heads/main$" --certificate-oidc-issuer "$ISS" >/dev/null 2>&1 \
  || echo "✖ as expected: not signed by a main-branch build"
cosign verify "$IMG:4.1.1" --certificate-identity-regexp "$ID" --certificate-oidc-issuer "$ISS" >/dev/null 2>&1 \
  || echo "✖ as expected: 4.1.1 has no signature (built before this lab)"
cosign verify-attestation "$IMG:4.1.2" --type cyclonedx --certificate-identity-regexp "$ID" --certificate-oidc-issuer "$ISS" 2>/dev/null \
  | head -1 | python3 -c 'import base64, json, sys; s=json.loads(base64.b64decode(json.load(sys.stdin)["payload"])); print(s["predicateType"], len(s["predicate"]["components"]), "components")'
```

| `cosign verify` option | Why it is required |
|---|---|
| `--certificate-identity-regexp` | **Who** must have signed: our repository, our workflow file, a tag. Without it, anyone's valid signature would pass |
| `--certificate-oidc-issuer` | **Who vouched** for that identity: GitHub Actions. A Google or GitLab identity with the same name wouldn't count |
| The digest in the output | What exactly was signed; compare it with what runs |

✅ **Checkpoint:** `✔ 4.1.2: signed by our release workflow`; `Subject`/`githubWorkflowRef` show `refs/tags/v4.1.2`, `Issuer` is
GitHub's; the two `✖ as expected` lines; `https://cyclonedx.org/bom` and a few hundred components.

---

### ⭐ Step 3 — Kyverno

```bash
source ~/codekerdos/labs/p8-env.sh
helm upgrade --install kyverno kyverno/kyverno --version 3.10.0 -n kyverno --create-namespace \
  -f security/kyverno/kyverno-values.yaml --wait --timeout 6m
kubectl get deploy,pod -n kyverno
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations | grep -i kyverno
kubectl api-resources --api-group=policies.kyverno.io | grep -i image
```

| In `kyverno-values.yaml` | Why |
|---|---|
| Admission controller, 1 replica | It sits in the path of every create/update it matches. Production: 3 replicas spread across nodes |
| Reports controller on | Writes **PolicyReports**: what passed and failed, per namespace |
| Background and cleanup controllers off | Only needed for policies that generate or delete resources |
| Chart defaults kept: `kube-system` and `kyverno` excluded | A broken policy must never stop the cluster from healing itself |

✅ **Checkpoint:** `kyverno-admission-controller` and `kyverno-reports-controller` `1/1`; webhook configurations named
`kyverno-…`; `imagevalidatingpolicies` (`ivpol`) in the API resources.

---

### ⭐ Step 4 — The Policy, in Audit Mode First

```bash
source ~/codekerdos/labs/p8-env.sh
grep -nE 'validationActions|glob|subjectRegExp|issuer|expression' -A1 security/kyverno/require-signed-shop-api.yaml | head -20
kubectl apply -f security/kyverno/require-signed-shop-api.yaml
kubectl get imagevalidatingpolicy require-signed-shop-api
kubectl rollout restart deployment/shop-api -n shop && kubectl rollout status deployment/shop-api -n shop --timeout=180s
sleep 20
kubectl get policyreports -n shop -o wide
kubectl get policyreports -n shop -o json | python3 -c 'import json, sys; d=json.load(sys.stdin); [print(x["result"], r.get("scope", {}).get("name", "?"), "-", x.get("message", "")[:110]) for r in d["items"] for x in r.get("results", []) if x.get("policy") == "require-signed-shop-api"]' | sort | uniq | head -6
```

| In the policy | Why |
|---|---|
| `matchConstraints`: pods in namespace `shop`, `CREATE`/`UPDATE` | Only our application; Kyverno also generates the same check for Deployments, ReplicaSets and StatefulSets |
| `matchImageReferences: ghcr.io/<you>/ob-shop-api*` | The images this policy is about. nginx and PostgreSQL come from elsewhere (In Production covers them) |
| `attestors[].cosign.keyless.identities`: issuer + `subjectRegExp` | Exactly what you checked with cosign in Step 2: our workflow, a `vX.Y.Z` tag, GitHub's issuer |
| `validations`: `verifyImageSignatures(i, [attestors.release]) > 0` | A CEL expression: at least one valid signature from that attestor, for every matching container image |
| `validationActions: [Audit]` | Record failures in PolicyReports, block nothing: see what **would** break before enforcing |
| `failurePolicy: Fail` | Once enforcing, if Kyverno can't answer (down, timeout), the request is refused: fail closed |

✅ **Checkpoint:** the policy shows `READY` `true`; the restarted api pods run (Audit never blocks); the report lists
`fail` for the new api pods (4.1.1 isn't signed) with the policy's message.

---

### ⭐ Step 5 — Run Signed, Then Enforce

```bash
source ~/codekerdos/labs/p8-env.sh
sed -i 's/tag: "4.1.1"/tag: "4.1.2"/' charts/values-shop.yaml && grep -n 'tag:' charts/values-shop.yaml
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 5m
sleep 20
kubectl get policyreports -n shop -o json | python3 -c 'import json, sys; d=json.load(sys.stdin); [print(x["result"], r.get("scope", {}).get("name", "?")) for r in d["items"] for x in r.get("results", []) if x.get("policy") == "require-signed-shop-api"]' | sort | uniq -c
sed -i 's/validationActions: \[Audit\]   /validationActions: [Deny]    /' security/kyverno/require-signed-shop-api.yaml
grep -n 'validationActions' security/kyverno/require-signed-shop-api.yaml
kubectl apply -f security/kyverno/require-signed-shop-api.yaml
git add charts/values-shop.yaml security/kyverno && git commit -qm "OB-8131: Kyverno enforces signed shop images; shop on 4.1.2" && git push -q
```

Now prove it, with a server-side dry run (the API server runs every admission check, then stores nothing):

```bash
source ~/codekerdos/labs/p8-env.sh
cat > ~/codekerdos/labs/0813/test-pod.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: signature-test
  namespace: shop
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: api
      image: IMAGE_UNDER_TEST
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
EOF
sed "s#IMAGE_UNDER_TEST#$IMG:4.1.2#" ~/codekerdos/labs/0813/test-pod.yaml | kubectl apply --dry-run=server -f -
sed "s#IMAGE_UNDER_TEST#$IMG:4.1.1#" ~/codekerdos/labs/0813/test-pod.yaml | kubectl apply --dry-run=server -f - 2>&1 | tail -2
sed "s#IMAGE_UNDER_TEST#nginxinc/nginx-unprivileged:1.30-alpine#" ~/codekerdos/labs/0813/test-pod.yaml | kubectl apply --dry-run=server -f -
```

✅ **Checkpoint:** after the upgrade both api pods run 4.1.2 and the report shows `pass` for them; `validationActions: [Deny]`
applied and pushed; dry runs: `pod/signature-test created (server dry run)` for **4.1.2**, `admission webhook … denied the
request: … ob-shop-api images must be signed …` for **4.1.1**, and `created (server dry run)` for nginx (not covered by this
policy).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Require the SBOM Attestation Too  ·  *stretch*

A signature says "our CI built this". An attestation can say more: "and here is its SBOM". Make the policy demand both:

```bash
source ~/codekerdos/labs/p8-env.sh
python3 - security/kyverno/require-signed-shop-api.yaml <<'EOF'
import sys
p = sys.argv[1]; t = open(p).read()
if "attestations:" not in t:
    t = t.replace("  validations:\n", """  attestations:
    - name: sbom
      intoto:
        type: https://cyclonedx.org/bom
  validations:
""")
    t = t.rstrip("\n") + """
    - expression: >-
        images.containers.filter(i, i.startsWith("ghcr.io/OWNER/ob-shop-api")).all(i,
        verifyAttestationSignatures(i, attestations.sbom, [attestors.release]) > 0)
      message: ob-shop-api images must carry a CycloneDX SBOM attestation signed by the release workflow
"""
open(p, "w").write(t)
EOF
sed -i "s#ghcr.io/OWNER/#ghcr.io/$OWNER/#" security/kyverno/require-signed-shop-api.yaml
kubectl apply -f security/kyverno/require-signed-shop-api.yaml
sed "s#IMAGE_UNDER_TEST#$IMG:4.1.2#" ~/codekerdos/labs/0813/test-pod.yaml | kubectl apply --dry-run=server -f -
git commit -qam "OB-8132: also require the SBOM attestation" && git push -q
```

✅ **Checkpoint:** the policy has two validations and an `attestations` entry; 4.1.2 is still admitted (it carries both).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Signed, Yet Blocked"  ·  ~15 min

> 🎫 **Incident OB-8133 · from Ravi:** "Urgent fix for Kirana. I didn't want to wait for a release, so I ran the image workflow by
> hand on `main`; it built, scanned **and signed** the image. Kyverno blocks it anyway! I'll widen the policy to `.*`, OK?"

Create the problem (Ravi's build and deploy):

```bash
source ~/codekerdos/labs/p8-env.sh
gh workflow run image.yml --ref main
sleep 10; RUN=$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status >/dev/null && echo "✔ build finished"
HOTFIX="0.0.0-$(git rev-parse --short=7 origin/main)"; echo "$HOTFIX" > ~/codekerdos/labs/0813/hotfix-tag.txt
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --set api.image.tag="$HOTFIX" --rollback-on-failure --timeout 3m 2>&1 | tail -3
```

Investigate:

```bash
source ~/codekerdos/labs/p8-env.sh
HOTFIX=$(cat ~/codekerdos/labs/0813/hotfix-tag.txt)
helm history shop -n shop --max 3
kubectl get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}'
cosign verify "$IMG:$HOTFIX" --certificate-identity-regexp '.*' --certificate-oidc-issuer https://token.actions.githubusercontent.com -o json 2>/dev/null \
  | python3 -m json.tool | grep -E '"(Subject|githubWorkflowTrigger|githubWorkflowRef)"' | head -3
grep -n 'subjectRegExp' security/kyverno/require-signed-shop-api.yaml
```

1. The image **is** signed by your own workflow. Why does Kyverno refuse it?
2. What did `--rollback-on-failure` do, and what is running now?
3. Should the policy be widened to `.*` (or to allow `refs/heads/main`)? What is the right way to ship Ravi's fix?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The certificate's identity is `…/.github/workflows/image.yml@refs/heads/main` (trigger `workflow_dispatch`). The policy accepts
   only `…@refs/tags/vX.Y.Z`. A valid signature from the wrong identity is not a valid signature for this policy: **who** signed
   matters as much as **whether** it was signed. The denial message names the policy.
2. Kyverno checks Deployments as well as pods, so the Deployment update itself was refused (had only the new pods been refused,
   the ReplicaSet would have shown `FailedCreate` and Helm would have timed out); either way the upgrade failed and Helm rolled
   back to the previous revision. `helm history` shows the failed revision and the rollback; the pods still run **4.1.2**. Customers saw nothing.
3. No. `.*` would accept a signature from **any** workflow in **any** repository on GitHub (the issuer is the same for everyone);
   even `refs/heads/main` would admit builds that skipped the release process (review, ruleset, tag, release notes, SBOM release).
   Ship the fix the normal way: merge to `main`, tag a patch version (`v4.1.3`), let `image.yml` sign it, deploy that. A real
   emergency path is a **separate**, audited policy exception (Kyverno `PolicyException` with an owner and an expiry), never a
   wider regular expression.

Confirm the state:

```bash
source ~/codekerdos/labs/p8-env.sh
helm status shop -n shop | grep -E 'STATUS|REVISION'
kubectl get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}'
git diff --exit-code security/kyverno/require-signed-shop-api.yaml && echo "✔ policy unchanged"
```

   `STATUS: deployed`; both api pods on `…:4.1.2`; `✔ policy unchanged`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0813/incident.md <<'EOF'
Symptom: <what Ravi saw, and what Helm did>
Cause:   <what the certificate said, and what the policy requires>
Fix:     <what you changed or didn't change, and how the fix ships instead>
EOF
vim ~/codekerdos/labs/0813/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0813/incident.md <<'EOF'
Symptom: helm upgrade to the hand-built 0.0.0-<sha> image failed: Kyverno's admission webhook denied the Deployment update with the require-signed-shop-api message; Helm rolled back and the api kept running 4.1.2
Cause:   the image was signed by image.yml@refs/heads/main (workflow_dispatch); the policy only accepts image.yml@refs/tags/vX.Y.Z, so the signature came from an identity the policy does not trust
Fix:     no policy change (.* would trust any workflow on GitHub); the fix ships as a tagged release v4.1.3 through the normal pipeline; emergencies would use a time-limited PolicyException with an owner
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0813/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Every** image is verified, not just your own: third-party images are mirrored into your registry, scanned and signed there
  (or verified against their publishers' identities), and the policy covers all namespaces except an explicit, short list.
- `mutateDigest: true`: pods are pinned to the verified digest, so a moved tag can't change what runs; deployments reference
  digests from the start (Renovate, Flux/Argo CD image automation).
- **SLSA provenance** (`actions/attest-build-provenance`, GitHub artifact attestations) proves *how* the image was built: which
  commit, which runner, which workflow; policies check it next to the signature and the SBOM.
- Kyverno runs 3 admission replicas with a PodDisruptionBudget; its own health is monitored, because `failurePolicy: Fail` makes
  it critical.
- Private Sigstore (GitHub's for private repositories, or a self-hosted Fulcio/Rekor) where signatures must not be public.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0813
cat > ~/codekerdos/labs/0813/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0813 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0813/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0813; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
pq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=$(enc "$1")" 2>/dev/null; }   # pq '<PromQL>' → JSON
pv()  { pq "$1" | pj 'd["data"]["result"][0]["value"][1] if d["data"]["result"] else ""'; }   # pv '<PromQL>' → the first value
REPO="$LABS/ob-shop-k8s"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
ID="^https://github.com/$GHUSER/ob-shop-k8s/.github/workflows/image.yml@refs/tags/v"; ISS=https://token.actions.githubusercontent.com
COSIGN="$HOME/.local/bin/cosign"
dry() { sed "s#IMAGE_UNDER_TEST#$1#" "$DIR/test-pod.yaml" | kubectl apply --dry-run=server -f - 2>&1; }
c_cosign()  { "$COSIGN" version 2>/dev/null | grep -q 'v3\.1\.7'; }
c_wf()      { W=$(raw "$GHUSER/ob-shop-k8s" .github/workflows/image.yml); printf '%s' "$W" | grep -q 'id-token: write' \
              && printf '%s' "$W" | grep -q 'cosign sign --yes' && printf '%s' "$W" | grep -q 'steps.push.outputs.digest'; }
c_signed()  { "$COSIGN" verify "$IMG:4.1.2" --certificate-identity-regexp "$ID" --certificate-oidc-issuer "$ISS" >/dev/null 2>&1; }
c_attest()  { "$COSIGN" verify-attestation "$IMG:4.1.2" --type cyclonedx --certificate-identity-regexp "$ID" --certificate-oidc-issuer "$ISS" >/dev/null 2>&1; }
c_kyverno() { [ "$(helm list -n kyverno -o json 2>/dev/null | pj '[r["chart"] + " " + r["status"] for r in d if r["name"] == "kyverno"][0]')" = "kyverno-3.10.0 deployed" ] \
              && [ "$(k get deploy kyverno-admission-controller -n kyverno -o jsonpath='{.status.readyReplicas}')" -ge 1 ]; }
c_policy()  { k get imagevalidatingpolicy require-signed-shop-api -o json | pj 'd["spec"]["validationActions"]' | grep -q "'Deny'" \
              && raw "$GHUSER/ob-shop-k8s" security/kyverno/require-signed-shop-api.yaml | grep -q 'validationActions: \[Deny\]' \
              && raw "$GHUSER/ob-shop-k8s" security/kyverno/require-signed-shop-api.yaml | grep -q 'refs/tags/v'; }
c_running() { [ "$(k get pods -n shop -l app.kubernetes.io/component=api --field-selector=status.phase=Running -o jsonpath='{.items[*].spec.containers[0].image}' | tr ' ' '\n' | grep -c ':4\.1\.[2-9]$')" -ge 2 ]; }
c_allow()   { dry "$IMG:4.1.2" | grep -q 'created (server dry run)'; }
c_deny()    { dry "$IMG:4.1.1" | grep -qi 'denied'; }
c_report()  { k get policyreports -n shop -o json | grep -q '"policy": *"require-signed-shop-api"'; }
c_nowide()  { ! k get imagevalidatingpolicy require-signed-shop-api -o json | grep -qE '"subjectRegExp": *"(\.\*|[^"]*heads)'; }
c_incident(){ incident "$DIR/incident.md" && grep -qiE 'refs/(heads|tags)' "$DIR/incident.md"; }
c_sbompol() { [ "$(k get imagevalidatingpolicy require-signed-shop-api -o json | pj 'len(d["spec"].get("attestations", []))')" -ge 1 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "cosign 3.1.7 in ~/.local/bin"                        "Step 0" c_cosign
check 10 core    "image.yml signs by digest with id-token: write"      "Step 1" c_wf
check 15 core    "4.1.2 is signed by your release workflow"            "Steps 1–2" c_signed
check 5  core    "4.1.2 carries a signed SBOM attestation"             "Step 1" c_attest
check 10 core    "Kyverno 3.10.0 running"                              "Step 3" c_kyverno
check 10 core    "Policy enforcing (Deny), in Git, tag identity only"  "Steps 4–5" c_policy
check 10 core    "Shop api runs a signed 4.1.x"                        "Step 5" c_running
check 5  core    "A signed image is admitted (dry run)"                "Step 5" c_allow
check 10 core    "An unsigned image is denied (dry run)"               "Step 5" c_deny
check 5  core    "Policy reports exist for the shop"                   "Step 4" c_report
check 5  core    "The identity wasn't widened"                         "Fix-it, question 3" c_nowide
check 10 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "Policy also requires the SBOM attestation"           "Step 6" c_sbompol
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0813/verify.sh.tmp ~/codekerdos/labs/0813/verify.sh && chmod +x ~/codekerdos/labs/0813/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0813/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0813/verify.sh
```

| Check | Points |
|---|---|
| Signing in CI and verification with cosign | 35 |
| Kyverno and the enforcing policy | 20 |
| Admission proven (running, allowed, denied, reports) | 30 |
| Fix-it and `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0813/verify-result.txt`
2. `incident.md` and `verify-4.1.2.json` from `~/codekerdos/labs/0813`
3. A screenshot of the `image` run for `v4.1.2` with the signing and attestation steps green

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| CI: `getting OIDC token: … ACTIONS_ID_TOKEN_REQUEST_URL` missing | `id-token: write` not on the job | Check the job's `permissions:` block (Step 1) |
| CI: `cosign sign`: `UNAUTHORIZED` | Signing before the registry login | The sign steps come after `docker/login-action` and the push |
| `cosign verify`: `none of the expected identities matched` | Wrong identity regexp (user name case, repository name) | `--certificate-identity-regexp '.*'` once to **read** the identity, then pin it exactly |
| `cosign verify`: `no signatures found` | The tag points at an image built before signing, or the package is private | Use the tag built after Step 1; make the package public |
| Dry run of 4.1.2 denied: `failed to verify` / timeout | Kyverno can't reach GHCR or Sigstore's public services | `kubectl logs -n kyverno deploy/kyverno-admission-controller --tail=30`; nodes need outbound HTTPS |
| Everything in `shop` is denied, even nginx | A policy without `matchImageReferences`, or an expression that checks every image | Compare with Git; the `filter(...)` must keep only `ghcr.io/<you>/ob-shop-api` |
| After a resume, new shop pods `FailedCreate` for a minute | Kyverno's pod started after the shop's (`failurePolicy: Fail`) | Wait for `kyverno-admission-controller` to be ready; the ReplicaSet retries by itself |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep Kyverno and the policy: the shop stays protected for the rest of the phase.

```bash
rm -f ~/codekerdos/labs/0813/start-lab.sh
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Sign digests, not tags; sign only what passed the gates, in CI, with `id-token: write` on that one job.
- Keyless signing replaces a long-lived key with a short-lived certificate bound to the workflow identity, logged in Rekor.
- Verification always pins **identity and issuer**; "has a signature" proves nothing.
- Roll out admission policies in Audit, read the reports, then Deny, failing closed.
- A blocked deploy is the control working: ship through the release path or a scoped, expiring exception, never a wider rule.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- SLSA provenance and GitHub artifact attestations
- Notary Project (Notation) signatures, which Kyverno also verifies
- Policy exceptions, Kyverno's `ValidatingPolicy` for other rules (labels, resources, registries) and the Kyverno CLI in CI

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Sigstore: keyless signing](https://docs.sigstore.dev/cosign/signing/overview/) · [Verifying signatures](https://docs.sigstore.dev/cosign/verifying/verify/) · [cosign-installer](https://github.com/sigstore/cosign-installer)
- [GitHub Actions OIDC](https://docs.github.com/en/actions/concepts/security/openid-connect) · [Rekor transparency log](https://docs.sigstore.dev/logging/overview/)
- [Kyverno ImageValidatingPolicy](https://kyverno.io/docs/policy-types/image-validating-policy/) · [Kyverno installation](https://kyverno.io/docs/installation/methods/) · [Policy reports](https://kyverno.io/docs/policy-reports/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0814 — Secrets from Vault: HashiCorp Vault and the External Secrets Operator](0814-vault-external-secrets.md)

# 0814 — Secrets from Vault: HashiCorp Vault and the External Secrets Operator

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 52 · Supply chain and secrets | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 A 1 GiB disk for Vault; no new nodes | HashiCorp Vault 2.2.2 (chart `hashicorp/vault` 0.35.0), External Secrets Operator 3.0.0 (chart 3.0.0), Vault KV v2, Kubernetes auth |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Today the shop's database password lives in one place: a Kubernetes Secret created by hand in lab 0801. Nobody knows who read it,
it has never been rotated, and rebuilding the cluster means someone types it again. Teams move secrets into a **secrets
manager** and let the cluster **fetch** them.

| Piece | Role | Here |
|---|---|---|
| **Vault** | Stores secrets encrypted, controls who reads which path (policies), logs every access (audit), rotates and even generates credentials | One server in namespace `vault`, KV version 2 at `secret/` |
| **Kubernetes auth** (in Vault) | A pod proves who it is with its **service account token**; Vault asks the API server whether the token is real (TokenReview) | Role `shop`: service account `shop-secrets` in `shop` → policy `shop-db-read` |
| **External Secrets Operator (ESO)** | Watches `ExternalSecret` objects, reads from the secrets manager, writes ordinary Kubernetes Secrets, keeps them in sync | `SecretStore` `vault` + `ExternalSecret` `db-credentials` in `shop` |
| **Seal / unseal** | Vault starts **sealed**: its data key is encrypted until enough unseal keys are given (or a cloud KMS unseals it) | After every start: `vault-unseal.sh` |

```text
 you (kubectl exec / port-forward, root token from ~/codekerdos/labs/secrets/, never in Git)
   │ vault kv put secret/shop/db …   vault policy write shop-db-read …   vault write auth/kubernetes/role/shop …
   ▼
 Vault (namespace vault, sealed at start, 1 GiB disk) ◄── NetworkPolicy: only from namespace external-secrets
   ▲ 2. login with a token of SA shop-secrets (audience "vault") → TokenReview → policy shop-db-read
   │ 3. read secret/data/shop/db
 External Secrets Operator (namespace external-secrets)
   │ 1. sees ExternalSecret db-credentials (namespace shop, every 1 m)
   ▼ 4. writes / updates
 Secret db-credentials (owned by the ExternalSecret) ──► shop-api pods, shop-db (as before: the chart doesn't change)
```

![Secrets from Vault: you configure Vault through kubectl exec with the root token kept in a local secrets folder; Vault in its own namespace stores the shop's database credentials in KV version 2 and accepts connections only from the External Secrets Operator's namespace; the operator sees the ExternalSecret db-credentials in the shop namespace, logs in to Vault with a short-lived token of the shop-secrets service account, which Vault checks with the Kubernetes API through a TokenReview and maps to the read-only policy shop-db-read, reads secret/data/shop/db and writes the ordinary Kubernetes Secret db-credentials that the shop's pods already use, refreshing it every minute](images/0814-vault-eso.svg)

> 🧠 **ESO doesn't remove Kubernetes Secrets:** pods still read a Secret. What changes is where the truth lives (Vault), who can
> change it (Vault policies, audited), and that the Secret is **derived**: delete it and it comes back; change it in Vault and it
> follows. Pods that need a secret without a Kubernetes Secret at all use the Vault Agent injector or the CSI driver instead.

### Your scenario

> 🎫 **Ticket OB-8141 · from Kirana Express's security review, part 2:** "Your database password was created by hand, is stored only
> in the cluster, and has never been rotated. Show us a source of truth outside the application, least-privilege access, a
> rotation you can repeat, and an audit trail."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run Vault on Kubernetes; initialise, unseal and explain the seal; keep the root token and unseal key out of Git
- Store secrets in KV v2 and write least-privilege policies (and know KV v2's `data/` path)
- Configure Vault's Kubernetes auth so a specific service account in a specific namespace gets a specific policy
- Deliver a Vault secret as a Kubernetes Secret with the External Secrets Operator, and keep it in sync
- Rotate a database password end to end, and diagnose a sync failure caused by a policy mistake

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0813 | The shop runs signed 4.1.2: `kubectl get pods -n shop` all `Running` |
| The database Secret from lab 0801 | `kubectl get secret db-credentials -n shop -o jsonpath='{.data}' \| python3 -c 'import json,sys; print(sorted(json.load(sys.stdin)))'` → `['POSTGRES_DB', 'POSTGRES_PASSWORD', 'POSTGRES_USER']` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0814
cat > ~/codekerdos/labs/0814/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0814 — Start here. Namespaces vault and external-secrets; the hashicorp and external-secrets Helm repositories; the Vault,
# ESO and shop secret manifests into ob-shop-k8s/security (kept if present); ~/codekerdos/labs/secrets/ (mode 700, outside
# every repository); the helpers vault.sh and vault-unseal.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0814"; mkdir -p "$W" && cd "$W"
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
kubectl get secret db-credentials -n shop >/dev/null 2>&1 || { echo "  ✖ Secret shop/db-credentials not found → lab 0801, Step 4"; exit 1; }
ok "Secret shop/db-credentials found"
kubectl create namespace vault --dry-run=client -o yaml | kubectl apply -f - >/dev/null
# Vault's chart doesn't set every field "restricted" asks for (seccomp, dropped capabilities): baseline, with warnings at restricted.
kubectl label namespace vault pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=restricted --overwrite >/dev/null
kubectl create namespace external-secrets --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace external-secrets pod-security.kubernetes.io/enforce=restricted --overwrite >/dev/null
ok "namespaces vault (baseline) and external-secrets (restricted)"
helm repo add hashicorp https://helm.releases.hashicorp.com >/dev/null 2>&1 || true
helm repo add external-secrets https://charts.external-secrets.io >/dev/null 2>&1 || true
helm repo update hashicorp external-secrets >/dev/null && ok "Helm repositories hashicorp and external-secrets"
mkdir -p "$R/security/vault" "$R/security/external-secrets"
[ -f "$R/security/vault/vault-values.yaml" ] || cat > "$R/security/vault/vault-values.yaml" <<'EOF'
# HashiCorp Vault 2.2 (lab 0814): chart hashicorp/vault, version pinned in the install command.
# One server ("standalone") with its data on a 1 GiB encrypted disk. Sealed at every start: someone (or, in production, a
# cloud KMS) must unseal it. No UI, no ingress, no injector: only the External Secrets Operator talks to it, inside the cluster.
injector:
  enabled: false                   # we deliver secrets with the External Secrets Operator instead of sidecars
server:
  standalone:
    enabled: true
  dataStorage:
    enabled: true
    size: 1Gi
  auditStorage:
    enabled: false                 # the audit log goes to stdout in lab 0814's stretch step, where Alloy ships it to Loki
  resources:
    requests:
      cpu: 50m
      memory: 96Mi
    limits:
      memory: 256Mi
  authDelegator:
    enabled: true                  # lets Vault ask the API server "is this service-account token real?" (TokenReview)
ui:
  enabled: false
EOF
[ -f "$R/security/vault/netpol.yaml" ] || cat > "$R/security/vault/netpol.yaml" <<'EOF'
# Only the External Secrets Operator may open a connection to Vault (lab 0814). kubectl exec and port-forward (the admin
# path) don't go through the pod network, so they still work for you.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: vault-from-eso-only
  namespace: vault
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: vault
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: external-secrets
      ports:
        - port: 8200
          protocol: TCP
EOF
[ -f "$R/security/vault/shop-db-read.hcl" ] || cat > "$R/security/vault/shop-db-read.hcl" <<'EOF'
# Vault policy shop-db-read (lab 0814): read the shop's database credentials, nothing else.
# KV version 2 keeps data under <mount>/data/<path> and versions under <mount>/metadata/<path>.
path "secret/data/shop/db" {
  capabilities = ["read"]
}
EOF
[ -f "$R/security/external-secrets/eso-values.yaml" ] || cat > "$R/security/external-secrets/eso-values.yaml" <<'EOF'
# External Secrets Operator 3.0 (lab 0814): chart external-secrets/external-secrets, version pinned in the install command.
# Three small pods: the controller (syncs secrets), the webhook (validates our objects) and the cert controller (its TLS).
installCRDs: true
resources:
  requests:
    cpu: 20m
    memory: 64Mi
  limits:
    memory: 192Mi
webhook:
  resources:
    requests:
      cpu: 10m
      memory: 32Mi
    limits:
      memory: 128Mi
certController:
  resources:
    requests:
      cpu: 10m
      memory: 32Mi
    limits:
      memory: 128Mi
EOF
[ -f "$R/security/external-secrets/store.yaml" ] || cat > "$R/security/external-secrets/store.yaml" <<'EOF'
# How the shop namespace reaches Vault (lab 0814): the service account shop-secrets logs in to Vault with its own short-lived
# token and gets the policy shop-db-read. A namespaced SecretStore: only ExternalSecrets in shop can use it.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: shop-secrets
  namespace: shop
automountServiceAccountToken: false   # no pod uses it; ESO requests tokens for it through the TokenRequest API
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: vault
  namespace: shop
spec:
  provider:
    vault:
      server: http://vault.vault.svc:8200
      path: secret
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: shop
          serviceAccountRef:
            name: shop-secrets
            audiences: ["vault"]
EOF
[ -f "$R/security/external-secrets/shop-db.yaml" ] || cat > "$R/security/external-secrets/shop-db.yaml" <<'EOF'
# The shop's database Secret, delivered from Vault by the External Secrets Operator (lab 0814), through the SecretStore in
# store.yaml. ESO creates the Secret db-credentials (the chart's db.existingSecret), owns it and keeps it in sync.
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: shop
spec:
  refreshInterval: 1m               # how often ESO compares Vault with the Secret (production: 15m–1h)
  secretStoreRef:
    kind: SecretStore
    name: vault
  target:
    name: db-credentials            # the Secret the chart already uses (db.existingSecret)
    creationPolicy: Owner           # ESO creates it and owns it: delete the ExternalSecret and the Secret goes too
    deletionPolicy: Retain          # if the key disappears from Vault, keep the last good Secret rather than break the shop
  data:
    - secretKey: POSTGRES_USER
      remoteRef:
        key: shop/db
        property: username
    - secretKey: POSTGRES_PASSWORD
      remoteRef:
        key: shop/db
        property: password
    - secretKey: POSTGRES_DB
      remoteRef:
        key: shop/db
        property: database
EOF
ok "security/vault/{vault-values.yaml,netpol.yaml,shop-db-read.hcl}, security/external-secrets/{eso-values,store,shop-db}.yaml"
L="$HOME/codekerdos/labs"
mkdir -p "$L/secrets" && chmod 700 "$L/secrets" && ok "$L/secrets (mode 700: the Vault init file goes here, never into Git)"
cat > "$L/vault.sh" <<'EOF'
#!/usr/bin/env bash
# vault.sh <vault arguments> — the vault CLI inside vault-0, as root (lab 0814). The root token is read from
# ~/codekerdos/labs/secrets/vault-init.json and passed on standard input (first line): never as an argument, never in the pod's
# environment. Input you pipe or redirect in follows it, for arguments such as "-" or "password=-".
set -euo pipefail
INIT="$HOME/codekerdos/labs/secrets/vault-init.json"
[ -f "$INIT" ] || { echo "✖ $INIT not found: initialise Vault first (lab 0814, Step 1)" >&2; exit 1; }
TOKEN=$(python3 -c 'import json, sys; print(json.load(open(sys.argv[1]))["root_token"])' "$INIT")
{ printf '%s\n' "$TOKEN"; [ -t 0 ] || cat; } | kubectl exec -i -n vault vault-0 -- sh -c 'IFS= read -r VAULT_TOKEN; export VAULT_TOKEN; exec vault "$@"' vault "$@"
EOF
cat > "$L/vault-unseal.sh" <<'EOF'
#!/usr/bin/env bash
# vault-unseal.sh — unseal Vault after every start: after k8s-resume.sh, the nightly auto-pause or a pod restart (lab 0814).
# The unseal key goes to Vault's API through a short-lived port-forward, as JSON on standard input: never on a command line.
set -euo pipefail
INIT="$HOME/codekerdos/labs/secrets/vault-init.json"
[ -f "$INIT" ] || { echo "✖ $INIT not found" >&2; exit 1; }
kubectl wait --for=jsonpath='{.status.phase}'=Running pod/vault-0 -n vault --timeout=180s >/dev/null
S=$(kubectl exec -n vault vault-0 -- sh -c 'vault status -format=json || true' | python3 -c 'import json, sys; print(json.load(sys.stdin)["sealed"])')
[ "$S" = True ] || { echo "✔ Vault is already unsealed"; exit 0; }
kubectl port-forward -n vault pod/vault-0 18200:8200 >/dev/null 2>&1 & PF=$!
trap 'kill $PF 2>/dev/null' EXIT
timeout 30 sh -c 'until curl -s -o /dev/null http://127.0.0.1:18200/v1/sys/health; do sleep 1; done'
python3 -c 'import json, sys; print(json.dumps({"key": json.load(open(sys.argv[1]))["unseal_keys_b64"][0]}))' "$INIT" \
  | curl -s -X PUT --data @- http://127.0.0.1:18200/v1/sys/unseal \
  | python3 -c 'import json, sys; d=json.load(sys.stdin); print("✔ Vault unsealed" if not d["sealed"] else "✖ still sealed: %s" % d)'
EOF
chmod +x "$L/vault.sh" "$L/vault-unseal.sh"; ok "vault.sh, vault-unseal.sh"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0814/start-lab.sh.tmp ~/codekerdos/labs/0814/start-lab.sh && chmod +x ~/codekerdos/labs/0814/start-lab.sh && ~/codekerdos/labs/0814/start-lab.sh
```

</details>

✅ **Checkpoint:** the Secret found, both namespaces, both Helm repositories, the six files, `secrets (mode 700 …)`, the two
helpers, `READY`.

---

### ⭐ Step 1 — Vault: Install, Initialise, Unseal

```bash
source ~/codekerdos/labs/p8-env.sh
helm upgrade --install vault hashicorp/vault --version 0.35.0 -n vault -f security/vault/vault-values.yaml
kubectl apply -f security/vault/netpol.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Running pod/vault-0 -n vault --timeout=180s
kubectl exec -n vault vault-0 -- sh -c 'vault status || true'
```

The pod runs but isn't **Ready**: `Initialized false`, `Sealed true`. Initialise it once, straight into the private folder:

```bash
( umask 077 && kubectl exec -n vault vault-0 -- vault operator init -key-shares=1 -key-threshold=1 -format=json \
    > ~/codekerdos/labs/secrets/vault-init.json )
ls -l ~/codekerdos/labs/secrets/vault-init.json
python3 -c 'import json, sys; d=json.load(open(sys.argv[1])); print(sorted(d), len(d["unseal_keys_b64"]), "unseal key")' ~/codekerdos/labs/secrets/vault-init.json
~/codekerdos/labs/vault-unseal.sh
kubectl get pod vault-0 -n vault
~/codekerdos/labs/vault.sh status | grep -E 'Initialized|Sealed|Version|Storage'
```

| What you just did | In production |
|---|---|
| `-key-shares=1 -key-threshold=1`: one unseal key | 5 shares, threshold 3, held by different people (Shamir's secret sharing); or **auto-unseal** with AWS KMS, so nobody types keys after a restart |
| The root token in `vault-init.json` (mode 600, folder 700) | Used once for setup, then revoked; people log in with OIDC/SSO and get short-lived tokens |
| `disable_mlock = true` (added by the chart) | Fine on Kubernetes with encrypted, non-swapping nodes; on VMs Vault locks its memory |
| `tls_disable = 1` on the listener | Traffic stays inside the cluster and the NetworkPolicy allows only ESO; production terminates TLS at Vault itself |

✅ **Checkpoint:** `-rw-------` for `vault-init.json`; `['recovery_keys_b64', …, 'root_token', 'unseal_keys_b64', …] 1 unseal key`;
`✔ Vault unsealed`; `vault-0` `1/1 Running`; `Initialized true`, `Sealed false`, `Version 2.2.2`, `Storage Type file`.

> 🔐 `~/codekerdos/labs/secrets/` is outside every Git repository. Never copy `vault-init.json` anywhere else, never paste it into
> a chat or an AI tool, never submit it. If it leaks: rotate the root token and the unseal key (`vault operator rekey`), and tell
> the trainer.

---

### ⭐ Step 2 — The Secret, a Policy and Kubernetes Auth

Move today's database credentials into Vault **without** printing them: from the Kubernetes Secret, through a pipe, into
`vault kv put … -` (JSON on standard input):

```bash
source ~/codekerdos/labs/p8-env.sh
~/codekerdos/labs/vault.sh secrets enable -path=secret kv-v2
kubectl get secret db-credentials -n shop -o json | python3 -c '
import base64, json, sys
d = {k: base64.b64decode(v).decode() for k, v in json.load(sys.stdin)["data"].items()}
print(json.dumps({"username": d["POSTGRES_USER"], "password": d["POSTGRES_PASSWORD"], "database": d["POSTGRES_DB"]}))' \
  | ~/codekerdos/labs/vault.sh kv put secret/shop/db -
~/codekerdos/labs/vault.sh kv metadata get secret/shop/db | grep -E 'current_version|created_time' | head -2
~/codekerdos/labs/vault.sh kv get -format=json secret/shop/db | python3 -c 'import json, sys; print(sorted(json.load(sys.stdin)["data"]["data"]))'
kubectl get secret db-credentials -n shop -o jsonpath='{.data.POSTGRES_PASSWORD}' | sha256sum | cut -c1-12 > ~/codekerdos/labs/0814/before.sha
```

Now who may read it: a policy, Kubernetes auth, and a role that ties one service account to that policy:

```bash
source ~/codekerdos/labs/p8-env.sh
cat security/vault/shop-db-read.hcl
~/codekerdos/labs/vault.sh policy write shop-db-read - < security/vault/shop-db-read.hcl
~/codekerdos/labs/vault.sh auth enable kubernetes
~/codekerdos/labs/vault.sh write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc:443
~/codekerdos/labs/vault.sh write auth/kubernetes/role/shop bound_service_account_names=shop-secrets \
  bound_service_account_namespaces=shop audience=vault token_policies=shop-db-read token_ttl=15m token_max_ttl=1h
kubectl create serviceaccount shop-secrets -n shop --dry-run=client -o yaml | kubectl apply -f -
kubectl create token shop-secrets -n shop --audience vault --duration 10m | tr -d '\n' \
  | ~/codekerdos/labs/vault.sh write -field=token_policies auth/kubernetes/login role=shop jwt=-; echo
kubectl create token default -n shop --audience vault --duration 10m | tr -d '\n' \
  | ~/codekerdos/labs/vault.sh write auth/kubernetes/login role=shop jwt=- 2>&1 | grep -iE 'error|denied|not authorized' | head -2
```

| Piece | Why |
|---|---|
| `kv-v2` at `secret/` | Versioned key-value store: every write is a new version, old ones can be read or restored |
| Policy `path "secret/data/shop/db" { capabilities = ["read"] }` | KV v2 keeps the data under `secret/data/…` (and history under `secret/metadata/…`): the policy names **that** path, read only |
| `auth/kubernetes/config` with no reviewer token | Vault runs in the cluster and uses its own service account (bound to `system:auth-delegator` by the chart) for TokenReviews |
| Role `shop`: SA `shop-secrets` + namespace `shop` + `audience=vault` | Only that identity gets in, and only with tokens minted **for Vault** (a token stolen from another use won't work) |
| `token_ttl=15m` | ESO's Vault token expires quickly; it logs in again when needed |

✅ **Checkpoint:** `Success! Enabled the kv-v2 secrets engine at: secret/`; `current_version 1`; `['database', 'password',
'username']`; the policy and role written; the `shop-secrets` login prints `[default shop-db-read]`; the `default` service
account is refused (`service account name not authorized`).

---

### ⭐ Step 3 — The External Secrets Operator Delivers It

```bash
source ~/codekerdos/labs/p8-env.sh
helm upgrade --install external-secrets external-secrets/external-secrets --version 3.0.0 -n external-secrets \
  -f security/external-secrets/eso-values.yaml --wait --timeout 5m
kubectl get pods -n external-secrets
less security/external-secrets/store.yaml security/external-secrets/shop-db.yaml
```

Apply the store first and check it can log in; then hand the Secret over to ESO. The old, hand-made Secret is deleted and ESO
creates its replacement within seconds (running pods keep their environment; nothing restarts):

```bash
source ~/codekerdos/labs/p8-env.sh
kubectl apply -f security/external-secrets/store.yaml
sleep 10; kubectl get secretstore vault -n shop
kubectl delete secret db-credentials -n shop
kubectl apply -f security/external-secrets/shop-db.yaml
kubectl wait --for=condition=Ready externalsecret/db-credentials -n shop --timeout=120s
kubectl get externalsecret db-credentials -n shop
kubectl get secret db-credentials -n shop -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'
kubectl get secret db-credentials -n shop -o jsonpath='{.data.POSTGRES_PASSWORD}' | sha256sum | cut -c1-12 | diff - ~/codekerdos/labs/0814/before.sha && echo "✔ same password as before"
git add security && git commit -qm "OB-8141: Vault + External Secrets Operator deliver the database Secret" && git push -q
```

| In `store.yaml` and `shop-db.yaml` | Why |
|---|---|
| `SecretStore` (namespaced), not `ClusterSecretStore` | Only `ExternalSecret`s in `shop` can use it; another team's namespace can't borrow the shop's Vault access |
| `serviceAccountRef: shop-secrets`, `audiences: ["vault"]` | ESO requests a short-lived token **for that service account** (TokenRequest API) and logs in with it; nothing long-lived is stored |
| `refreshInterval: 1m` | ESO compares Vault with the Secret every minute and fixes drift |
| `creationPolicy: Owner` | The Secret belongs to the ExternalSecret: edit it by hand and ESO puts it back; delete the ExternalSecret and the Secret goes |
| `deletionPolicy: Retain` | If the key vanishes from Vault, keep the last good Secret rather than take the shop down |
| `remoteRef: key shop/db, property password` | The path **inside** the store's mount (`secret`); ESO adds `data/` for KV v2 itself |

✅ **Checkpoint:** three ESO pods `Running`; the store `Valid` / `READY True`; the ExternalSecret `SecretSynced` / `READY True`;
owner `ExternalSecret`; `✔ same password as before`; pushed. The shop keeps serving: `shop /api/info`.

---

### ⭐ Step 4 — Rotate the Password, End to End

A rotation has four moves, in this order: new value in Vault → Secret updated → database changed → pods restarted.

```bash
source ~/codekerdos/labs/p8-env.sh
NEWPW=$(openssl rand -hex 24)
printf '%s' "$NEWPW" | ~/codekerdos/labs/vault.sh kv patch secret/shop/db password=-
kubectl annotate externalsecret db-credentials -n shop force-sync="$(date +%s)" --overwrite
sleep 10
kubectl get secret db-credentials -n shop -o jsonpath='{.data.POSTGRES_PASSWORD}' | sha256sum | cut -c1-12 | diff -q - ~/codekerdos/labs/0814/before.sha >/dev/null || echo "✔ the Secret has the new password"
printf "ALTER USER CURRENT_USER PASSWORD '%s';\n" "$NEWPW" | kubectl exec -i -n shop shop-db-0 -c postgres -- sh -c 'psql -q -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
unset NEWPW
kubectl rollout restart statefulset/shop-db deployment/shop-api -n shop
kubectl rollout status statefulset/shop-db -n shop --timeout=180s && kubectl rollout status deployment/shop-api -n shop --timeout=180s
sleep 30
shop /api/products | head -c 100; echo
~/codekerdos/labs/vault.sh kv metadata get secret/shop/db | grep current_version
```

| Move | Why in this order |
|---|---|
| Vault first (`kv patch … password=-`) | The source of truth changes first; the value comes from standard input, never a command line |
| `force-sync` annotation | Don't wait for the next minute: ESO syncs now |
| `ALTER USER CURRENT_USER` from inside the database pod | The SQL arrives on standard input; no password in `kubectl`'s arguments or the shell history |
| Restart `shop-db` and `shop-api` | Environment variables are read at start: both pods must carry the new value (Mini Project 7's drill relies on the database pod's copy) |

✅ **Checkpoint:** `✔ the Secret has the new password`; `ALTER ROLE` (or nothing, with `-q`); both rollouts complete; products
return; `current_version 2`. Between `ALTER USER` and the api restart, requests may fail for a few seconds: In Production explains
how teams avoid even that.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 5 — Who Read the Secret? The Audit Log  ·  *stretch*

```bash
~/codekerdos/labs/vault.sh audit enable file file_path=stdout
kubectl annotate externalsecret db-credentials -n shop force-sync="$(date +%s)" --overwrite
sleep 60
~/codekerdos/labs/lokiq.sh '{namespace="vault"} |= "secret/data/shop/db"' 3
~/codekerdos/labs/lokiq.sh '{namespace="vault"} | json | request_path = "secret/data/shop/db"' 1 | head -2
```

Write `~/codekerdos/labs/0814/audit.md`: who read the secret (the `auth.metadata` of the entry: role, service account, namespace),
when, from where, and why the values in the log look like `hmac-sha256:…`.

✅ **Checkpoint:** JSON audit lines from `vault-0` in Loki, with `"path": "secret/data/shop/db"`, the role `shop`, service account
`shop-secrets`; values are HMACs, so the audit log itself never leaks the secret, yet two entries with the same value can be
compared.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "SecretSyncedError"  ·  ~12 min

> 🎫 **Incident OB-8142 · from Asha:** "Ravi tidied up the Vault policies last night. This morning `kubectl get externalsecret`
> says `SecretSyncedError`. The shop works fine, so is this even a problem?"

Create the problem (Ravi's "tidier" policy):

```bash
printf 'path "secret/shop/*" {\n  capabilities = ["read"]\n}\n' | ~/codekerdos/labs/vault.sh policy write shop-db-read -
kubectl annotate externalsecret db-credentials -n shop force-sync="$(date +%s)" --overwrite
sleep 20
```

Investigate:

```bash
kubectl get externalsecret db-credentials -n shop
kubectl describe externalsecret db-credentials -n shop | sed -n '/Events:/,$p' | tail -4
kubectl get secret db-credentials -n shop -o jsonpath='{.metadata.creationTimestamp}{"\n"}'
~/codekerdos/labs/vault.sh policy read shop-db-read
source ~/codekerdos/labs/p8-env.sh && diff <(~/codekerdos/labs/vault.sh policy read shop-db-read) security/vault/shop-db-read.hcl
```

1. Why does Vault deny the read, although the policy says `secret/shop/*`?
2. Why does the shop still work, and why is this still an incident?
3. Fix it, and prove ESO syncs again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. KV **version 2** stores the data at `secret/data/shop/db` (versions and metadata at `secret/metadata/shop/db`). The API path ESO
   reads is `secret/data/shop/db`, which `secret/shop/*` doesn't match: `permission denied` (HTTP 403). The CLI hides the
   `data/` segment (`vault kv get secret/shop/db`), which is why this mistake is so common.
2. `deletionPolicy: Retain` and Kubernetes' own storage: ESO keeps the last good Secret, and running pods already have their
   environment. But nothing can change it any more: the next rotation would update Vault and **not** the Secret (database and
   pods disagree → outage at the next restart), and a rebuilt cluster or a new namespace would get **no** Secret at all. A sync
   error is an alert, not a cosmetic warning (In Production).
3. Restore the policy from Git (the reviewed version) and force a sync:

```bash
source ~/codekerdos/labs/p8-env.sh
~/codekerdos/labs/vault.sh policy write shop-db-read - < security/vault/shop-db-read.hcl
kubectl annotate externalsecret db-credentials -n shop force-sync="$(date +%s)" --overwrite
kubectl wait --for=condition=Ready externalsecret/db-credentials -n shop --timeout=120s
kubectl get externalsecret db-credentials -n shop
kubectl describe externalsecret db-credentials -n shop | sed -n '/Events:/,$p' | tail -2
```

   `condition met`; `SecretSynced` / `True`; the newest event is `Updated` (or `Synced`).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0814/incident.md <<'EOF'
Symptom: <what kubectl and the ExternalSecret's events showed, and what still worked>
Cause:   <the policy change and the KV v2 path>
Fix:     <the change, the proof, and how to stop this from happening again>
EOF
vim ~/codekerdos/labs/0814/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0814/incident.md <<'EOF'
Symptom: ExternalSecret db-credentials showed SecretSyncedError with permission denied (403) from Vault; the Secret kept its last value and the shop kept working
Cause:   the policy was rewritten as secret/shop/*, but KV v2 serves the data at secret/data/shop/db, so the shop-secrets role could no longer read it; a rotation would not have reached the cluster
Fix:     wrote the reviewed policy (secret/data/shop/db, read) back from Git and forced a sync; the ExternalSecret is Ready again; prevent: Vault policies applied only from Git through CI, and an alert on ESO sync errors
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0814/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Vault in **HA** (3 or 5 nodes with integrated Raft storage), TLS everywhere, **auto-unseal** with AWS KMS, audit devices
  shipped to the log platform, the root token revoked after setup; or a managed service (HCP Vault, AWS Secrets Manager).
- The same ESO pattern with **AWS Secrets Manager** or SSM Parameter Store: the store authenticates with IRSA/EKS Pod Identity
  instead of Vault's Kubernetes auth (Phase 7 manages those secrets with Terraform).
- **Dynamic secrets**: Vault's database secrets engine creates a PostgreSQL user per lease and deletes it when the lease ends;
  nothing to rotate, every connection traceable. Static secrets rotate with **two** credentials (old and new valid together) and a
  rolling restart, or with a reloader that restarts pods when their Secret changes.
- Alerts on `externalsecret_status_condition{condition="Ready", status="False"}` (ESO's metrics), and Vault policies managed as
  code (Terraform's Vault provider) through review, never edited live.
- Secrets never in Git, even encrypted, unless the tool is built for it (Sealed Secrets, SOPS) and the decryption key lives
  elsewhere.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0814
cat > ~/codekerdos/labs/0814/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0814 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0814/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0814; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
V="$LABS/vault.sh"
vjson() { "$V" "$@" -format=json 2>/dev/null </dev/null; }
c_vault()   { [ "$(helm list -n vault -o json 2>/dev/null | pj '[r["chart"] + " " + r["status"] for r in d if r["name"] == "vault"][0]')" = "vault-0.35.0 deployed" ] \
              && [ "$(k exec -n vault vault-0 -- sh -c 'vault status -format=json || true' | pj '"%s %s" % (d["initialized"], d["sealed"])')" = "True False" ]; }
c_initfile(){ F="$LABS/secrets/vault-init.json"; [ -f "$F" ] && [ "$(stat -c %a "$F" 2>/dev/null || stat -f %Lp "$F")" = 600 ] \
              && ! git -C "$REPO" log -p --all 2>/dev/null | grep -q 'unseal_keys_b64' && ! git -C "$REPO" ls-files | grep -qE '(^|/)secrets/'; }
c_kv()      { [ "$(vjson kv get secret/shop/db | pj '",".join(sorted(d["data"]["data"]))')" = "database,password,username" ]; }
c_pol()     { P=$("$V" policy read shop-db-read 2>/dev/null </dev/null); printf '%s' "$P" | grep -q 'path "secret/data/shop/db"' \
              && [ "$(printf '%s' "$P" | grep -c '^path')" -eq 1 ] && ! printf '%s' "$P" | grep -qE 'update|create|delete|sudo'; }
c_role()    { vjson read auth/kubernetes/role/shop | pj '"%s|%s|%s|%s" % (d["data"]["bound_service_account_names"], d["data"]["bound_service_account_namespaces"], d["data"]["audience"], d["data"]["token_policies"])' \
              | grep -q "\['shop-secrets'\]|\['shop'\]|vault|\['shop-db-read'\]"; }
c_netpol()  { k get networkpolicy vault-from-eso-only -n vault -o json | grep -q '"kubernetes.io/metadata.name": "external-secrets"'; }
c_eso()     { [ "$(helm list -n external-secrets -o json 2>/dev/null | pj '[r["chart"] + " " + r["status"] for r in d if r["name"] == "external-secrets"][0]')" = "external-secrets-3.0.0 deployed" ]; }
c_store()   { [ "$(k get secretstore vault -n shop -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}')" = True ] \
              && [ "$(k get secretstore vault -n shop -o jsonpath='{.spec.provider.vault.auth.kubernetes.serviceAccountRef.name}')" = shop-secrets ]; }
c_es()      { [ "$(k get externalsecret db-credentials -n shop -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}')" = True ] \
              && [ "$(k get secret db-credentials -n shop -o jsonpath='{.metadata.ownerReferences[0].kind}')" = ExternalSecret ]; }
c_rotated() { [ "$(vjson kv metadata get secret/shop/db | pj 'd["data"]["current_version"]')" -ge 2 ] 2>/dev/null \
              && [ "$(pv 'sum(rate(http_requests_total{namespace="shop",route="/api/products",status="200"}[2m]))' | cut -d. -f1)" != "" ] \
              && [ "$(pv 'sum(rate(http_requests_total{namespace="shop",route="/api/products",status=~"5.."}[2m])) or vector(0)' | cut -c1-4)" = 0 ]; }
c_git()     { raw "$GHUSER/ob-shop-k8s" security/external-secrets/shop-db.yaml | grep -q 'kind: ExternalSecret' \
              && raw "$GHUSER/ob-shop-k8s" security/vault/shop-db-read.hcl | grep -q 'secret/data/shop/db' \
              && raw "$GHUSER/ob-shop-k8s" security/vault/vault-values.yaml | grep -q 'injector:'; }
c_incident(){ incident "$DIR/incident.md" && grep -q 'secret/data' "$DIR/incident.md"; }
c_audit()   { "$V" audit list 2>/dev/null </dev/null | grep -q '^file/' && filled "$DIR/audit.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Vault 0.35.0: initialised and unsealed"              "Step 1 (after a resume: vault-unseal.sh)" c_vault
check 10 core    "Init file private (600), never in Git"               "Step 1" c_initfile
check 5  core    "secret/shop/db holds username, password, database"   "Step 2" c_kv
check 10 core    "Policy shop-db-read: one path, read only"            "Step 2 / Fix-it" c_pol
check 10 core    "Role shop: SA, namespace, audience, policy"          "Step 2" c_role
check 5  core    "Vault reachable only from external-secrets"          "Step 1: netpol.yaml" c_netpol
check 5  core    "External Secrets Operator 3.0.0"                     "Step 3" c_eso
check 10 core    "SecretStore vault Ready with shop-secrets"           "Step 3" c_store
check 10 core    "ExternalSecret Ready and owns db-credentials"        "Step 3 / Fix-it, question 3" c_es
check 10 core    "Password rotated (version 2+), shop healthy"         "Step 4" c_rotated
check 5  core    "Manifests and policy in GitHub"                      "Step 3: git push" c_git
check 10 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "Audit device on, audit.md"                           "Step 5" c_audit
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0814/verify.sh.tmp ~/codekerdos/labs/0814/verify.sh && chmod +x ~/codekerdos/labs/0814/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0814/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0814/verify.sh
```

| Check | Points |
|---|---|
| Vault running, its keys handled safely | 20 |
| Secret, policy, role, network access | 30 |
| ESO, the store and the ExternalSecret | 25 |
| Rotation, Git, `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0814/verify-result.txt`
2. `incident.md` (and `audit.md` if you did the stretch) from `~/codekerdos/labs/0814`
3. A screenshot of `kubectl get externalsecret,secretstore -n shop` showing both `Ready`

**Never** submit anything from `~/codekerdos/labs/secrets/`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `vault-0` `0/1 Running` after a resume | Vault starts sealed | `~/codekerdos/labs/vault-unseal.sh` (every session after `k8s-resume.sh`) |
| `vault.sh`: `permission denied` | Wrong or revoked root token | Check `vault-init.json` is the file from **this** Vault's `operator init` |
| `vault operator init`: `Vault is already initialized` | Step 1 ran twice | Fine if `vault-init.json` exists; if you lost it, uninstall Vault, delete its PVC, start Step 1 again |
| Login test: `permission denied` for `shop-secrets` | Audience or namespace mismatch | The token needs `--audience vault`; the role `audience=vault`, `bound_service_account_namespaces=shop` |
| SecretStore `InvalidProviderConfig` / `403` | Role or ESO can't create tokens for `shop-secrets` | `kubectl describe secretstore vault -n shop`; the service account must exist in `shop` |
| ExternalSecret `SecretSyncedError` … `connection refused` / timeout | Vault sealed, or the NetworkPolicy namespace label is wrong | Unseal; `kubectl get ns external-secrets --show-labels` |
| After rotation: `password authentication failed` | `ALTER USER` didn't run, or pods weren't restarted | Run the `ALTER USER` line again with the value now in Vault (read it with `vault.sh kv get -field=password secret/shop/db` piped into the same `printf`), then restart both |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep Vault and ESO: the shop's Secret now comes from them. After every resume, unseal Vault.

```bash
rm -f ~/codekerdos/labs/0814/start-lab.sh ~/codekerdos/labs/0814/before.sha
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A secrets manager is the source of truth; Kubernetes Secrets become derived copies kept in sync by ESO.
- Vault starts sealed; unseal keys and the root token are the crown jewels: never in Git, chats or AI tools.
- Least privilege end to end: one path, read only; one service account in one namespace; tokens minted for Vault, 15 minutes long.
- KV v2 reads go to `secret/data/…`: policies must name that path.
- Rotation is a sequence (store → Secret → database → restart) you can repeat; sync errors are incidents waiting to happen.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Vault's database secrets engine (dynamic credentials) and leases
- The Vault Agent injector, the Secrets Store CSI driver and the Vault Secrets Operator
- `PushSecret` (ESO writing to the secrets manager), generators, and ESO with AWS Secrets Manager

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Vault on Kubernetes (Helm)](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/helm) · [Seal/unseal](https://developer.hashicorp.com/vault/docs/concepts/seal) · [KV version 2](https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2)
- [Kubernetes auth method](https://developer.hashicorp.com/vault/docs/auth/kubernetes) · [Policies](https://developer.hashicorp.com/vault/docs/concepts/policies) · [Audit devices](https://developer.hashicorp.com/vault/docs/audit)
- [External Secrets Operator](https://external-secrets.io/latest/) · [HashiCorp Vault provider](https://external-secrets.io/latest/provider/hashicorp-vault/) · [ExternalSecret API](https://external-secrets.io/latest/api/externalsecret/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0815 — AI for Observability and Security, Proved by Tools](../session-53-ai-mini-project-7/0815-ai-observability-security.md)

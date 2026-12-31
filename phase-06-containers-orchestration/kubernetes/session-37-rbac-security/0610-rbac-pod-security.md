# 0610 — Authorization and Security: RBAC, Pod Security, NetworkPolicies

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 37 · Authorization & security | ⭐ Core 85 min · 🚀 Stretch 10 min | 🟢 No extra cost: runs on your cluster | RBAC, CertificateSigningRequests, ServiceAccounts, `kubectl auth can-i`, Pod Security Admission, securityContext, NetworkPolicies (Cilium) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Until now you've done everything as `system:masters`: allowed **anything**, everywhere. A real cluster has many people and programs,
each allowed **only** what they need. Security in Kubernetes comes in layers:

| Layer | Question | Kubernetes feature | Today |
|---|---|---|---|
| **Authentication** | Who are you? | Client certificates, tokens (ServiceAccounts), OIDC | A certificate for Asha; a token for `deploy-bot` |
| **Authorization** | What may you do? | **RBAC**: Roles (what) + RoleBindings (who) | `developer` Role for the `ob-developers` group |
| **Admission** | Is this object acceptable? | **Pod Security Admission** (`restricted` profile) | The API must run locked down |
| **Runtime** | What can the container do? | `securityContext`: non-root, read-only filesystem, no capabilities, seccomp | The hardened API |
| **Network** | Who may talk to whom? | **NetworkPolicies**, enforced by the CNI (Cilium) | Only `web` may call `api` |

| RBAC object | Scope | Says |
|---|---|---|
| **Role** | One namespace | "These **verbs** on these **resources** in these **API groups**" (`get`, `list` `pods`; `patch` `deployments` in `apps`) |
| **ClusterRole** | Whole cluster (or reusable in namespaces) | The same, cluster-wide; built-ins: `view`, `edit`, `admin`, `cluster-admin` |
| **RoleBinding** | One namespace | Gives a Role (or ClusterRole) to **subjects**: users, groups, ServiceAccounts |
| **ClusterRoleBinding** | Whole cluster | Gives a ClusterRole everywhere: use rarely |

RBAC only **adds** permissions: there's no "deny". Anything not granted is forbidden.

> 💡 **Analogy:** authentication is the **ID badge**, RBAC is the **list of rooms** the badge opens, admission is the **dress code at
> the door**, the securityContext is **what you may carry inside**, and NetworkPolicies are **which doors connect which rooms**.

![Kubernetes security layers: a request from Asha (client certificate, CN asha, O ob-developers) or from the deploy-bot ServiceAccount (short-lived token) is authenticated, then authorised by RBAC (developer Role bound to the ob-developers group, deployer Role bound to deploy-bot), then checked by Pod Security Admission (restricted profile on the namespace) before it is stored; at runtime the api container runs as non-root with a read-only root filesystem, no capabilities and seccomp; Cilium enforces NetworkPolicies so only web pods reach api on port 8080](images/0610-security.svg)

### Your scenario

> 🎫 **Ticket OB-6101 · from Meera:** "Asha joins the checkout team: she deploys and debugs in our namespace, but never reads Secrets
> and never touches other teams. CI gets its own identity that can only update Deployments. And our namespace accepts only
> locked-down pods, reachable only from our own storefront."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Issue a user a short-lived client certificate through the CertificateSigningRequest API and build their kubeconfig
- Write a Role and a RoleBinding for a group; test permissions with `kubectl auth can-i` and impersonation
- Give a program a ServiceAccount with least privilege and a short-lived token; turn off token mounting for apps that don't need it
- Enforce the `restricted` Pod Security Standard on a namespace and harden a pod's `securityContext` to pass it
- Isolate pods with a default-deny NetworkPolicy and an allow rule
- Debug a `forbidden` error caused by a wrong API group

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0601](../session-29-kops-cluster/0601-kops-cluster-on-aws.md) | Your admin certificate (Step 7) and Cilium |
| [0604](../session-32-config-probes/0604-configmaps-secrets-probes.md) | Secrets |
| `openssl` | `openssl version` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0610
cat > ~/codekerdos/labs/0610/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0610 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0610 with a Secret to protect,
# writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0610"; mkdir -p "$W" && cd "$W"; chmod 700 "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
command -v openssl >/dev/null 2>&1 || { echo "  ✖ openssl not found → sudo apt install -y openssl"; exit 1; }
kubectl create namespace ob-0610 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0610 lab=0610 --overwrite >/dev/null
kubectl get secret payment-key -n ob-0610 >/dev/null 2>&1 || kubectl create secret generic payment-key -n ob-0610 --from-literal=KEY="$(openssl rand -hex 16)" >/dev/null
mkdir -p "$R/k8s/0610"
ok "namespace ob-0610 with Secret payment-key"
cat > env.sh <<EOF
export NS=ob-0610 IMG=$IMG GHUSER=$GHUSER
export ADMIN_KUBECONFIG=\${KUBECONFIG:-\$HOME/.kube/config}
cd $R
EOF
ok "env.sh (NS=ob-0610)"
echo "READY — run: source ~/codekerdos/labs/0610/env.sh"
START_SH
mv ~/codekerdos/labs/0610/start-lab.sh.tmp ~/codekerdos/labs/0610/start-lab.sh && chmod +x ~/codekerdos/labs/0610/start-lab.sh && ~/codekerdos/labs/0610/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0610 with Secret payment-key`, then `READY`.

---

### ⭐ Step 1 — Who Am I, and What May I Do?

```bash
source ~/codekerdos/labs/0610/env.sh
kubectl auth whoami
kubectl auth can-i '*' '*' --all-namespaces
kubectl get clusterroles | grep -E '^(view|edit|admin|cluster-admin) '
kubectl describe clusterrole view | head -20
kubectl get clusterrolebinding cluster-admin -o jsonpath='{.subjects}{"\n"}'
```

✅ **Checkpoint:** you are `kubecfg` (or similar) in group `system:masters` and `system:authenticated`; `can-i '*' '*'` says `yes`. The
`cluster-admin` ClusterRoleBinding gives everything to the group `system:masters`, which is why your 24-hour certificate must stay
private: it's the master key.

---

### ⭐ Step 2 — A Certificate for Asha

> 🎫 **Ticket OB-6102:** "Asha needs access. Her own identity, valid for one day at a time, in our `ob-developers` group."

Asha makes her **own** key (it never leaves her laptop) and a certificate request; the cluster signs it once an admin approves:

```bash
source ~/codekerdos/labs/0610/env.sh
cd ~/codekerdos/labs/0610
openssl ecparam -genkey -name prime256v1 -noout -out asha.key && chmod 600 asha.key
openssl req -new -key asha.key -subj "/CN=asha/O=ob-developers" -out asha.csr
cat > asha-csr.yaml <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: asha
spec:
  request: $(base64 -w0 < asha.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
    - client auth
EOF
kubectl apply -f asha-csr.yaml
kubectl get csr asha
kubectl certificate approve asha
kubectl get csr asha
kubectl get csr asha -o jsonpath='{.status.certificate}' | base64 -d > asha.crt
openssl x509 -in asha.crt -noout -subject -issuer -enddate
```

Build Asha's kubeconfig: the same cluster address and CA as yours, with **her** certificate:

```bash
source ~/codekerdos/labs/0610/env.sh
cd ~/codekerdos/labs/0610
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > cluster-ca.crt
export KUBECONFIG=$PWD/asha.kubeconfig
kubectl config set-cluster ob-k8s --server="$SERVER" --certificate-authority=cluster-ca.crt --embed-certs=true
kubectl config set-credentials asha --client-certificate=asha.crt --client-key=asha.key --embed-certs=true
kubectl config set-context asha@ob-k8s --cluster=ob-k8s --user=asha --namespace=ob-0610
kubectl config use-context asha@ob-k8s
chmod 600 asha.kubeconfig
kubectl auth whoami
kubectl get pods
unset KUBECONFIG
kubectl auth whoami | head -3
```

| Piece | Meaning |
|---|---|
| `CN=asha` / `O=ob-developers` | Kubernetes reads the certificate's Common Name as the **user** and each Organization as a **group** |
| `signerName: kubernetes.io/kube-apiserver-client` | "A client certificate the API server will accept", signed by the cluster's CA |
| `expirationSeconds: 86400` | Valid one day: Asha requests a new one tomorrow, and a leaked file soon becomes useless |
| `kubectl certificate approve` | The admin's decision. Nothing is signed until someone approves |
| `export KUBECONFIG=…` / `unset KUBECONFIG` | Use Asha's file in this terminal only, then go back to yours |

✅ **Checkpoint:** the CSR goes `Pending` → `Approved,Issued`; the certificate's subject is `CN=asha, O=ob-developers`, valid 24 hours;
as Asha, `whoami` shows user `asha`, groups `ob-developers` and `system:authenticated`, and `get pods` fails with
`Error from server (Forbidden): pods is forbidden: User "asha" cannot list resource "pods" … in the namespace "ob-0610"`. She's
authenticated, but not authorised to do anything yet. After `unset`, you're admin again.

> 🔐 `asha.key` and `asha.kubeconfig` are credentials: they stay in `~/codekerdos/labs/0610` (folder mode 700), never in Git, chats or
> AI tools. In real life only Asha would have the key.

---

### ⭐ Step 3 — A Role for Developers

```bash
source ~/codekerdos/labs/0610/env.sh
cat > k8s/0610/developer-rbac.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "configmaps", "events"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/portforward"]
    verbs: ["create"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: developer
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: Group
    name: ob-developers
EOF
kubectl apply -f k8s/0610/developer-rbac.yaml -n "$NS"
kubectl auth can-i list pods -n "$NS" --as asha --as-group ob-developers
kubectl auth can-i create deployments.apps -n "$NS" --as asha --as-group ob-developers
kubectl auth can-i get secrets -n "$NS" --as asha --as-group ob-developers
kubectl auth can-i list pods -n default --as asha --as-group ob-developers
kubectl auth can-i delete deployments.apps -n "$NS" --as asha --as-group ob-developers
kubectl auth can-i --list -n "$NS" --as asha --as-group ob-developers | head -12
```

Now as Asha herself:

```bash
source ~/codekerdos/labs/0610/env.sh
KUBECONFIG=~/codekerdos/labs/0610/asha.kubeconfig kubectl create deployment hello --image="$IMG:2.0.0"
KUBECONFIG=~/codekerdos/labs/0610/asha.kubeconfig kubectl get deployments,pods
KUBECONFIG=~/codekerdos/labs/0610/asha.kubeconfig kubectl get secret payment-key || echo "→ blocked, as intended"
KUBECONFIG=~/codekerdos/labs/0610/asha.kubeconfig kubectl get pods -n kube-system || echo "→ blocked, as intended"
```

| Rule | Why |
|---|---|
| `apiGroups: [""]` | The **core** group: pods, services, configmaps, secrets… (`apiVersion: v1`) |
| `apiGroups: ["apps"]` | Deployments and ReplicaSets live in `apps` (`apiVersion: apps/v1`) |
| `pods/log`, `pods/portforward` | **Subresources** need their own rules |
| No `secrets` at all, no `delete` | Least privilege: she can deploy and debug, not read credentials or remove things |
| Subject `kind: Group` `ob-developers` | Bind the **team**, not each person: new members just get a certificate with `O=ob-developers` |
| `--as asha --as-group ob-developers` | **Impersonation**: an admin checks someone's permissions without their credentials |

✅ **Checkpoint:** `yes`, `yes`, `no`, `no`, `no`; Asha creates `hello` and sees its pods; `payment-key` and `kube-system` are
`Forbidden`.

---

### ⭐ Step 4 — A ServiceAccount for CI, With a 10-Minute Token

Programs get a **ServiceAccount**, not a user certificate:

```bash
source ~/codekerdos/labs/0610/env.sh
cat > k8s/0610/deploy-bot-rbac.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deploy-bot
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deploy-bot
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: deployer
subjects:
  - kind: ServiceAccount
    name: deploy-bot
    namespace: ob-0610
EOF
kubectl apply -f k8s/0610/deploy-bot-rbac.yaml -n "$NS"
TOKEN=$(kubectl create token deploy-bot -n "$NS" --duration=10m)
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl --kubeconfig=/dev/null --server="$SERVER" --certificate-authority=$HOME/codekerdos/labs/0610/cluster-ca.crt --token="$TOKEN" -n "$NS" \
  set image deployment/hello ob-shop-api="$IMG:3.0.0"
kubectl --kubeconfig=/dev/null --server="$SERVER" --certificate-authority=$HOME/codekerdos/labs/0610/cluster-ca.crt --token="$TOKEN" -n "$NS" \
  get secrets || echo "→ blocked, as intended"
kubectl get deployment hello -n "$NS" -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
unset TOKEN
```

| Piece | Why |
|---|---|
| `--kubeconfig=/dev/null --server … --token …` | Ignore **your** admin kubeconfig completely, so the request really carries only the bot's token |
| `kubectl create token … --duration=10m` | A **short-lived** token (signed by the API server): enough for one pipeline run, then useless. No long-lived token Secret is created |
| `automountServiceAccountToken: false` | Pods using this ServiceAccount don't get its token mounted unless they ask: most apps never call the API |
| Role `deployer`: `get, list, patch` on `deployments` | Exactly what `kubectl set image` needs, nothing more |

✅ **Checkpoint:** `deployment.apps/hello image updated`; `secrets is forbidden: User "system:serviceaccount:ob-0610:deploy-bot"…`; the
image is now `…:3.0.0`. (The pod will crash without `PAYMENT_URL`: lab 0605. Not today's problem: delete it with
`kubectl delete deployment hello -n ob-0610`.)

---

### ⭐ Step 5 — Only Locked-Down Pods: Pod Security Admission

```bash
source ~/codekerdos/labs/0610/env.sh
kubectl delete deployment hello -n "$NS" --ignore-not-found
kubectl label namespace "$NS" pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest --overwrite
cat > k8s/0610/api.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: $IMG:2.0.0
          ports:
            - name: http
              containerPort: 8080
EOF
kubectl apply -f k8s/0610/api.yaml -n "$NS"
sleep 5
kubectl get deployment api -n "$NS"
kubectl get events -n "$NS" --field-selector reason=FailedCreate --sort-by=.lastTimestamp | tail -1
```

The warning lists everything `restricted` demands. The Deployment exists, but its ReplicaSet can't create pods: `0/2`. Harden it:

```bash
source ~/codekerdos/labs/0610/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0610/api.yaml"); t = p.read_text()
t = t.replace("""    spec:
      containers:""", """    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:""")
t = t.replace("""              containerPort: 8080
""", """              containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
          resources:
            requests:
              cpu: 25m
              memory: 48Mi
            limits:
              memory: 128Mi
""")
p.write_text(t)
PY
kubectl apply -f k8s/0610/api.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
kubectl exec -n "$NS" deployment/api -- id
kubectl exec -n "$NS" deployment/api -- sh -c 'touch /app/x 2>&1; ls /var/run/secrets/kubernetes.io 2>&1' || true
```

| Setting | What it prevents |
|---|---|
| `runAsNonRoot`, `runAsUser: 10001` | Running as root inside the container (the image already uses 10001: this makes it a rule) |
| `allowPrivilegeEscalation: false` | `setuid` binaries (like `sudo`) gaining more rights |
| `capabilities: drop: ["ALL"]` | Every special kernel power (raw sockets, changing file owners…) |
| `seccompProfile: RuntimeDefault` | Hundreds of rarely needed system calls |
| `readOnlyRootFilesystem: true` | Writing to the image's files (an attacker can't drop a tool or change the code) |
| `automountServiceAccountToken: false` | A stolen container can't call the Kubernetes API with its token |

✅ **Checkpoint:** before: `0/2` and `FailedCreate … violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false …,
unrestricted capabilities …, runAsNonRoot != true …, seccompProfile …`; after: `2/2`, `uid=10001 gid=10001`, `touch: … Read-only file
system` and no `kubernetes.io` folder (no token).

---

### ⭐ Step 6 — NetworkPolicies: Only the Storefront May Call the API

```bash
source ~/codekerdos/labs/0610/env.sh
cat >> k8s/0610/api.yaml <<'EOF'
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
kubectl apply -f k8s/0610/api.yaml -n "$NS"
cat > k8s/0610/netpol.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-web
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - protocol: TCP
          port: 8080
EOF
kubectl apply -f k8s/0610/netpol.yaml -n "$NS"
OVR='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":65534,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"c","image":"busybox:1.37","command":["sh","-c","wget -qO- -T 3 http://api:8080/api/info || echo BLOCKED"],"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'
kubectl run intruder -n "$NS" --rm -i --restart=Never --image=busybox:1.37 --overrides="$OVR"
kubectl run storefront -n "$NS" --rm -i --restart=Never --image=busybox:1.37 --labels=app=web --overrides="$OVR"
git add k8s/0610 && git commit -m "OB-6101: lab 0610: RBAC, deploy-bot, restricted api, network policies" && git push
```

| Policy | Effect |
|---|---|
| `default-deny-ingress` (`podSelector: {}`) | Selects **every** pod in the namespace and allows **no** incoming traffic: start from zero |
| `api-from-web` | Allows TCP 8080 into `app=api` pods only **from** pods labelled `app=web` (in this namespace) |
| Enforced by **Cilium** | NetworkPolicies are just objects: the CNI enforces them. (A CNI without policy support would silently ignore them) |

✅ **Checkpoint:** `intruder` prints `BLOCKED` (after a 3-second timeout); `storefront` (label `app=web`) gets the API's JSON. Both
pods passed `restricted` thanks to the security settings in `--overrides`.

---

### 🚀 Step 7 — A Read-Only Auditor with a Built-In ClusterRole  ·  *stretch*

```bash
source ~/codekerdos/labs/0610/env.sh
kubectl create rolebinding auditors -n "$NS" --clusterrole=view --group=ob-auditors --dry-run=client -o yaml > k8s/0610/auditors.yaml
kubectl apply -f k8s/0610/auditors.yaml -n "$NS"
kubectl auth can-i list deployments.apps -n "$NS" --as ravi --as-group ob-auditors
kubectl auth can-i get secrets -n "$NS" --as ravi --as-group ob-auditors
kubectl auth can-i patch deployments.apps -n "$NS" --as ravi --as-group ob-auditors
git add k8s/0610/auditors.yaml && git commit -m "OB-6103: read-only auditors (view)" && git push
```

✅ **Checkpoint:** `yes`, `no`, `no`. The built-in `view` ClusterRole reads almost everything **except Secrets**; a RoleBinding limits it
to one namespace.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Release Bot Is Forbidden"  ·  ~15 min

> 🎫 **Incident OB-6104 · from Ravi:** "I gave our release bot its own ServiceAccount and a Role that allows patching deployments,
> exactly like the docs. The pipeline still fails with `forbidden`."

Create the problem (Ravi's bot and Role):

```bash
source ~/codekerdos/labs/0610/env.sh
cat > k8s/0610/release-bot-rbac.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: release-bot
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: releaser
rules:
  - apiGroups: [""]
    resources: ["deployments"]
    verbs: ["get", "list", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: release-bot
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: releaser
subjects:
  - kind: ServiceAccount
    name: release-bot
    namespace: ob-0610
EOF
kubectl apply -f k8s/0610/release-bot-rbac.yaml -n "$NS"
kubectl patch deployment api -n "$NS" -p '{"spec":{"replicas":3}}' --as system:serviceaccount:ob-0610:release-bot
```

Investigate:

```bash
source ~/codekerdos/labs/0610/env.sh
kubectl auth can-i patch deployments -n "$NS" --as system:serviceaccount:ob-0610:release-bot
kubectl auth can-i patch deployments.apps -n "$NS" --as system:serviceaccount:ob-0610:release-bot
kubectl api-resources --api-group=apps | head -5
kubectl describe role releaser -n "$NS"
```

1. What exactly does the error say about the resource and the API group?
2. Why doesn't Ravi's rule match, although it says `deployments` and `patch`?
3. Fix the Role, prove the bot can patch, and prove it still can't read Secrets.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `deployments.apps "api" is forbidden: User "system:serviceaccount:ob-0610:release-bot" cannot patch resource "deployments" in API
   group "apps" in the namespace "ob-0610"`.
2. The rule says `apiGroups: [""]`: the **core** group, where no `deployments` exist. Deployments are in **`apps`**
   (`apiVersion: apps/v1`; `kubectl api-resources --api-group=apps` lists them). RBAC matches group + resource + verb exactly, and
   `kubectl auth can-i patch deployments` without the group checks the wrong thing; `deployments.apps` is precise.
3. Put the right group in the Role:

```bash
source ~/codekerdos/labs/0610/env.sh
sed -i 's/  - apiGroups: \[""\]$/  - apiGroups: ["apps"]/' k8s/0610/release-bot-rbac.yaml
kubectl apply -f k8s/0610/release-bot-rbac.yaml -n "$NS"
kubectl auth can-i patch deployments.apps -n "$NS" --as system:serviceaccount:ob-0610:release-bot
kubectl auth can-i get secrets -n "$NS" --as system:serviceaccount:ob-0610:release-bot
kubectl patch deployment api -n "$NS" -p '{"spec":{"replicas":3}}' --as system:serviceaccount:ob-0610:release-bot
git add k8s/0610/release-bot-rbac.yaml && git commit -m "OB-6104: releaser Role uses the apps API group" && git push
```

   `yes`, `no`, and `deployment.apps/api patched`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0610/incident.md <<'EOF'
Symptom: <the exact forbidden message>
Cause:   <why the Role's rule didn't match>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0610/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0610/incident.md <<'EOF'
Symptom: kubectl patch as release-bot failed: deployments.apps "api" is forbidden: User "system:serviceaccount:ob-0610:release-bot" cannot patch resource "deployments" in API group "apps"
Cause:   the releaser Role granted deployments in apiGroups [""] (the core group); Deployments live in the "apps" group, so the rule never matched
Fix:     changed the rule to apiGroups ["apps"] and applied; auth can-i patch deployments.apps says yes, get secrets says no, and the patch works; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0610/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- People sign in through **OIDC/SSO** (Okta, Google, AWS IAM Identity Center via EKS access entries), with groups from the identity
  provider: no hand-made certificates, and access ends when someone leaves.
- Nobody uses `system:masters` day to day; break-glass admin access is logged and alarmed. RBAC is reviewed (who can read Secrets,
  who can `exec`, who can create pods: creating pods is close to reading every Secret they could mount).
- CI deploys with short-lived identities (OIDC federation from GitHub Actions to the cluster) or a GitOps agent **inside** the cluster,
  so no cluster credentials live in CI at all.
- Every namespace is labelled `restricted` (or `baseline` with a reason); policy engines (Kyverno, OPA Gatekeeper) add company rules:
  allowed registries, required labels, no `latest`.
- Default-deny NetworkPolicies everywhere, plus egress rules; **audit logging** on the API server; Secrets encrypted at rest.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0610
cat > ~/codekerdos/labs/0610/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0610 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0610/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0610; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0610
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
can() { k auth can-i "$@" -n $NS; }
ASHA=(--as asha --as-group ob-developers); BOT=(--as system:serviceaccount:ob-0610:deploy-bot); REL=(--as system:serviceaccount:ob-0610:release-bot)
c_cert()    { S=$(openssl x509 -in "$LABS/0610/asha.crt" -noout -subject 2>/dev/null); printf '%s' "$S" | grep -q 'CN *= *asha' && printf '%s' "$S" | grep -q 'O *= *ob-developers' \
              && E=$(openssl x509 -in "$LABS/0610/asha.crt" -noout -enddate | cut -d= -f2) && python3 -c 'import sys,time,datetime as d; t=d.datetime.strptime(sys.argv[1],"%b %d %H:%M:%S %Y %Z").replace(tzinfo=d.timezone.utc).timestamp(); sys.exit(0 if t-time.time() <= 25*3600 else 1)' "$E" \
              && [ "$(stat -c %a "$LABS/0610/asha.key" 2>/dev/null || stat -f %Lp "$LABS/0610/asha.key")" = 600 ]; }
c_kubecfg() { KUBECONFIG="$LABS/0610/asha.kubeconfig" kubectl auth whoami -o jsonpath='{.status.userInfo.username}' 2>/dev/null | grep -qx asha; }
c_dev()     { [ "$(can list pods "${ASHA[@]}")" = yes ] && [ "$(can create deployments.apps "${ASHA[@]}")" = yes ] && [ "$(can get secrets "${ASHA[@]}")" = no ] \
              && [ "$(k auth can-i list pods -n default "${ASHA[@]}")" = no ] && [ "$(can delete deployments.apps "${ASHA[@]}")" = no ]; }
c_binding() { k get rolebinding developers -n $NS -o jsonpath='{.subjects[0].kind}/{.subjects[0].name}' | grep -qx 'Group/ob-developers'; }
c_bot()     { [ "$(can patch deployments.apps "${BOT[@]}")" = yes ] && [ "$(can get secrets "${BOT[@]}")" = no ] \
              && [ "$(k get sa deploy-bot -n $NS -o jsonpath='{.automountServiceAccountToken}')" = false ] && [ -z "$(k get secrets -n $NS --field-selector type=kubernetes.io/service-account-token -o name)" ]; }
c_psa()     { [ "$(k get ns $NS -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')" = restricted ] \
              && [ "$(k get deploy api -n $NS -o jsonpath='{.status.readyReplicas}')" -ge 2 ] \
              && [ "$(k get deploy api -n $NS -o jsonpath='{.spec.template.spec.containers[0].securityContext.readOnlyRootFilesystem} {.spec.template.spec.automountServiceAccountToken}')" = "true false" ]; }
c_netpol()  { [ "$(k get networkpolicy default-deny-ingress -n $NS -o jsonpath='{.spec.podSelector} {.spec.policyTypes[0]}')" = "{} Ingress" ] \
              && [ "$(k get networkpolicy api-from-web -n $NS -o jsonpath='{.spec.ingress[0].from[0].podSelector.matchLabels.app} {.spec.ingress[0].ports[0].port}')" = "web 8080" ]; }
c_git()     { raw k8s/0610/developer-rbac.yaml | grep -q 'ob-developers' && raw k8s/0610/netpol.yaml | grep -q 'default-deny-ingress' && ! git -C "$LABS/ob-shop-k8s" ls-files | grep -qE '\.key$|kubeconfig'; }
c_release() { [ "$(can patch deployments.apps "${REL[@]}")" = yes ] && [ "$(can get secrets "${REL[@]}")" = no ] && raw k8s/0610/release-bot-rbac.yaml | grep -q 'apiGroups: \["apps"\]'; }
c_incident(){ incident "$DIR/incident.md"; }
c_auditor() { [ "$(can list deployments.apps --as ravi --as-group ob-auditors)" = yes ] && [ "$(can get secrets --as ravi --as-group ob-auditors)" = no ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Asha's cert: CN asha, O ob-developers, ≤ 24 h"   "Step 2" c_cert
check 5  core    "Asha's kubeconfig authenticates as asha"          "Step 2" c_kubecfg
check 15 core    "developer Role: deploy and debug, no Secrets"     "Step 3" c_dev
check 5  core    "Bound to the group ob-developers"                 "Step 3" c_binding
check 10 core    "deploy-bot: patch deployments only, no token Secret" "Step 4" c_bot
check 15 core    "Namespace restricted; hardened api 2/2"           "Step 5" c_psa
check 10 core    "Default-deny + api-from-web NetworkPolicies"      "Step 6" c_netpol
check 5  core    "Manifests in Git, no keys or kubeconfigs"         "Step 6: git push" c_git
check 10 core    "release-bot fixed: apps group, no Secrets"        "Fix-it" c_release
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "Auditors: view, no Secrets"                       "Step 7" c_auditor
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0610/verify.sh.tmp ~/codekerdos/labs/0610/verify.sh && chmod +x ~/codekerdos/labs/0610/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0610/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0610/verify.sh
```

| Check | Points |
|---|---|
| Asha: certificate, kubeconfig, Role and binding | 35 |
| `deploy-bot` | 10 |
| Pod Security and NetworkPolicies | 25 |
| Manifests in Git, no credentials | 5 |
| Fix-it: `release-bot` | 10 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0610/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0610`
3. The output of `kubectl auth can-i --list -n ob-0610 --as asha --as-group ob-developers` (never `asha.key` or `asha.kubeconfig`)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The CSR stays `Approved` with no certificate | The signer name or usages are wrong | `kubectl get csr asha -o yaml`; delete it, check `signerName` and `client auth`, apply again |
| `error: You must be logged in to the server (Unauthorized)` as Asha | Her certificate expired (24 h), or the kubeconfig points at the wrong CA | Redo Step 2 (new CSR with a new name, or delete `asha` first) |
| Everything works as Asha, even Secrets | You're still using **your** kubeconfig | `kubectl auth whoami`; use `KUBECONFIG=…/asha.kubeconfig` |
| `unset KUBECONFIG` and your own commands fail | You had a custom `KUBECONFIG` before | `export KUBECONFIG=$ADMIN_KUBECONFIG` |
| `kubectl run intruder …`: `violates PodSecurity "restricted"` | The `--overrides` JSON was cut | Paste the `OVR=` line exactly; it must be one line |
| `intruder` also gets the JSON | NetworkPolicies not enforced | `kubectl get pods -n kube-system -l k8s-app=cilium`; check the policies' `podSelector` |
| The api pods can't start after Step 5 with `readOnlyRootFilesystem` | An app that writes files needs an `emptyDir` mounted where it writes (for example `/tmp`) | The shop API writes nothing; for nginx, mount `emptyDir` volumes at `/tmp` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**, then delete the namespace (Roles, bindings, ServiceAccounts and policies go with it) and Asha's files:

```bash
kubectl delete namespace ob-0610
kubectl delete csr asha --ignore-not-found
shred -u ~/codekerdos/labs/0610/asha.key ~/codekerdos/labs/0610/asha.kubeconfig 2>/dev/null || rm -f ~/codekerdos/labs/0610/asha.key ~/codekerdos/labs/0610/asha.kubeconfig
```

> ⚠️ Deleting the RoleBinding stops Asha at once, but a client certificate itself **can't be revoked** in Kubernetes: it stays valid
> until it expires. That's why it lasts only 24 hours.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Authentication (certificates, tokens, OIDC) says **who**; **RBAC** says **what**: Roles list verbs on resources in API groups,
  RoleBindings give them to users, **groups** or ServiceAccounts. Nothing is allowed unless granted.
- Test permissions with `kubectl auth can-i … --as … --as-group …`, and name resources with their group (`deployments.apps`).
- Programs use **ServiceAccounts** with short-lived tokens (`kubectl create token --duration`); apps that don't call the API don't
  mount a token.
- **Pod Security Admission** labels make a namespace accept only hardened pods; `securityContext` makes a pod hardened.
- **NetworkPolicies** (enforced by the CNI): start from default-deny, then allow exactly the flows you need.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- OIDC sign-in and EKS access entries
- Kyverno / OPA Gatekeeper policies
- Egress NetworkPolicies, Cilium's L7 policies
- Secrets encryption at rest and API audit logs (lab 0611 touches the API server's configuration)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Controlling access to the API](https://kubernetes.io/docs/concepts/security/controlling-access/) · [Using RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Certificate signing requests: normal user](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#normal-user) · [Service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) · [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/) · [Configure a security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) · [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0611 — Cluster Administration: Upgrades, Nodes, Backups, Quotas](../session-38-cluster-admin/0611-cluster-admin-upgrade.md)

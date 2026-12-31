# 0607 — Helm: Package and Deploy the Shop

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 35 · Helm basics | ⭐ Core 85 min · 🚀 Stretch 15 min | 🟢 No extra cost: runs on your cluster, behind Traefik from lab 0606 | Helm 4.3, charts, values, releases, Go templates, GHCR (OCI) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

By now the shop is seven YAML files that must be applied together, with the image name, replica counts and settings repeated in
several places and different for each environment. **Helm** turns them into **one package with knobs**.

| Idea | What it is | Today |
|---|---|---|
| **Chart** | A folder: `Chart.yaml` (name, version), `values.yaml` (the knobs and their defaults), `templates/` (manifests with placeholders) | `charts/ob-shop` |
| **Values** | Settings that fill the placeholders: defaults in `values.yaml`, overridden with `-f <file>` or `--set key=value` | `values-prod.yaml` |
| **Template** | YAML with Go template actions: `{{ .Values.api.replicas }}`, `{{ .Release.Name }}`, `{{ include … }}`, `{{- if … }}` | `api.yaml`, `web.yaml`, … |
| **Release** | One installation of a chart in a namespace, with a name. A chart can be installed many times | `shop`, `shop-ravi` |
| **Revision** | Every `install`, `upgrade` or `rollback` makes a new numbered revision of a release; Helm stores each one in the cluster | `helm history shop` |
| **Repository / OCI registry** | Where charts are published | Traefik's repository (lab 0606), GHCR (🚀) |

```text
 charts/ob-shop/                      helm upgrade --install shop charts/ob-shop -f values-prod.yaml
 ├── Chart.yaml   (version 0.1.0,         │
 │                 appVersion 2.0.0)      ▼   templates + values ─► plain YAML ─► kubectl-style apply
 ├── values.yaml  (defaults)          release "shop", revision 1, 2, 3 …  (stored as Secrets in the namespace)
 └── templates/   (configmap, api, web, httproute, NOTES.txt, _helpers.tpl)
```

> 💡 **Analogy:** a chart is a **recipe** with blanks ("___ g of sugar"); values are **this kitchen's** amounts; a release is **one
> cake** baked from it, with a numbered history of every time you changed it, so you can go back to yesterday's cake.

![Helm: the ob-shop chart (Chart.yaml, values.yaml and templates for the ConfigMap, the api and web Deployments and Services, an optional HTTPRoute and NOTES) plus values-prod.yaml are rendered by helm into Kubernetes objects for the release shop in namespace ob-0607; each install, upgrade and rollback becomes a revision stored in the cluster; a config change changes a checksum annotation and rolls the api pods; helm package makes ob-shop-0.2.0.tgz that can be pushed to an OCI registry like GHCR](images/0607-helm.svg)

### Your scenario

> 🎫 **Ticket OB-6071 · from Meera:** "We'll run the shop in several environments soon. I want **one** package for it, with the
> differences in small values files, and a one-command way back to the last good release."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Inspect a release: status, values, manifest, history
- Write a chart: `Chart.yaml`, `values.yaml`, templates with values, `include`, `if`, `toYaml`, `nindent` and a config checksum
- Render and check a chart before installing (`helm template`, `helm lint`), then install it
- Manage environments with values files; upgrade, roll back, and use `--rollback-on-failure`
- Version and package a chart (`helm package`), and (🚀) publish it to an OCI registry from CI
- Debug values that are silently ignored

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0606](../session-34-ingress-gateway/0606-ingress-gateway-api.md) | `helm version` → `v4.3.3`; `helm list -n traefik` shows `traefik`; the Gateway `traefik-gateway` |
| [0604](../session-32-config-probes/0604-configmaps-secrets-probes.md), [0605](../session-33-deployment-strategies/0605-deployment-strategies.md) | ConfigMaps, probes, rollouts |

> 🧭 **Killercoda warm-up (optional):** the **Helm** scenarios on Killercoda practise `helm install / upgrade / rollback` on a free
> cluster. You'll use Helm on Killercoda again in the Phase 6 assignment.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0607
cat > ~/codekerdos/labs/0607/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0607 — Start here. Checks the cluster, Helm and Traefik, updates ob-shop-k8s, creates namespace ob-0607, writes env.sh.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0607"; mkdir -p "$W" && cd "$W"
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
command -v helm >/dev/null 2>&1 && helm version --short | grep -q '^v4\.' || { echo "  ✖ Helm 4 not found → lab 0606, Step 1"; exit 1; }
helm status traefik -n traefik >/dev/null 2>&1 || { echo "  ✖ Traefik isn't installed → lab 0606, Step 2"; exit 1; }
ok "Helm $(helm version --short), Traefik installed"
kubectl create namespace ob-0607 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0607 lab=0607 --overwrite >/dev/null
ok "namespace ob-0607"
cat > env.sh <<EOF
export NS=ob-0607 IMG=$IMG GHUSER=$GHUSER OWNER=$OWNER
cd $R
EOF
cat >> env.sh <<'EOF'
LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true); export LB
web() { kubectl get --raw "/api/v1/namespaces/$NS/services/${2:-shop}-web:80/proxy$1"; echo; }
EOF
ok "env.sh (NS=ob-0607, LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'))"
echo "READY — run: source ~/codekerdos/labs/0607/env.sh"
START_SH
mv ~/codekerdos/labs/0607/start-lab.sh.tmp ~/codekerdos/labs/0607/start-lab.sh && chmod +x ~/codekerdos/labs/0607/start-lab.sh && ~/codekerdos/labs/0607/start-lab.sh
```

</details>

✅ **Checkpoint:** `Helm v4.3.3…, Traefik installed`, `namespace ob-0607`, then `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0607/env.sh`. `web /path [release]` sends a GET to a release's web Service through
> the API server (default release: `shop`).

---

### ⭐ Step 1 — Look Inside a Release You Already Run

Traefik is a Helm release since lab 0606. Everything Helm knows about it is one command away:

```bash
source ~/codekerdos/labs/0607/env.sh
helm list --all-namespaces
helm status traefik -n traefik | head -8
helm get values traefik -n traefik
helm get manifest traefik -n traefik | grep -E '^kind:' | sort | uniq -c
helm history traefik -n traefik
helm show chart traefik/traefik --version 43.4.0 | grep -E '^(name|version|appVersion):'
kubectl get secrets -n traefik -l owner=helm
```

| Command | What it shows |
|---|---|
| `helm list -A` | Every release: namespace, revision, status, chart and app version |
| `helm get values` | Only **your** values (from `traefik-values.yaml`); `--all` adds the chart's defaults |
| `helm get manifest` | The exact YAML Helm applied: here, a Deployment, Services, RBAC, the GatewayClass, the Gateway… |
| `helm history` | One line per revision |
| `kubectl get secrets -l owner=helm` | Where Helm keeps each revision: a Secret `sh.helm.release.v1.traefik.v1` in the release's namespace |

✅ **Checkpoint:** `traefik` in namespace `traefik`, revision `1`, `deployed`; your values (`kubernetesGateway`,
`loadBalancerSourceRanges`); a list of object kinds; one `sh.helm.release.v1.traefik.v1` Secret.

---

### ⭐ Step 2 — Write the Chart

Create the chart's folder and its two top-level files:

```bash
source ~/codekerdos/labs/0607/env.sh
mkdir -p charts/ob-shop/templates charts/ob-shop/files
cp web/index.html charts/ob-shop/files/index.html
cat > charts/ob-shop/Chart.yaml <<'EOF'
apiVersion: v2
name: ob-shop
description: The Orbit Bazaar shop (web + api) on Kubernetes
type: application
version: 0.1.0
appVersion: "2.0.0"
EOF
cat > charts/ob-shop/values.yaml <<'EOF'
# Default values for ob-shop. Override them per environment with -f <file> or --set key=value.
shop:
  name: Orbit Bazaar
  discountPercent: 10

api:
  replicas: 2
  image:
    repository: ghcr.io/OWNER/ob-shop-api   # set yours: --set api.image.repository=...
    tag: ""                                 # empty = the chart's appVersion
  paymentUrl: ""                            # required from 3.0.0 on
  resources:
    requests:
      cpu: 25m
      memory: 48Mi
    limits:
      memory: 128Mi

web:
  replicas: 2
  image: nginxinc/nginx-unprivileged:1.30-alpine

route:
  enabled: false
  hostname: shop.orbitbazaar.test
  gateway:
    name: traefik-gateway
    namespace: traefik
    sectionName: web
EOF
```

| File | Key | Meaning |
|---|---|---|
| `Chart.yaml` | `version: 0.1.0` | The **chart's** version: bump it whenever the chart changes |
| | `appVersion: "2.0.0"` | The **app's** version the chart deploys by default (the image tag, unless `api.image.tag` says otherwise) |
| `values.yaml` | everything | The knobs, with safe defaults and a comment each. Users only override what differs |

Now the helpers and the templates. `_helpers.tpl` defines reusable snippets (`define`); a leading `_` means "not a manifest":

```bash
source ~/codekerdos/labs/0607/env.sh
cat > charts/ob-shop/templates/_helpers.tpl <<'EOF'
{{/* Common labels for every object of this release */}}
{{- define "ob-shop.labels" -}}
app.kubernetes.io/name: ob-shop
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Values.api.image.tag | default .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
{{- end }}

{{/* Selector labels: never change these after the first install */}}
{{- define "ob-shop.selector" -}}
app.kubernetes.io/name: ob-shop
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
EOF
cat > charts/ob-shop/templates/configmap.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-config
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
data:
  SHOP_NAME: {{ .Values.shop.name | quote }}
  DISCOUNT_PERCENT: {{ .Values.shop.discountPercent | quote }}
  {{- if .Values.api.paymentUrl }}
  PAYMENT_URL: {{ .Values.api.paymentUrl | quote }}
  {{- end }}
EOF
cat > charts/ob-shop/templates/api.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    app.kubernetes.io/component: api
spec:
  replicas: {{ .Values.api.replicas }}
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: api
  template:
    metadata:
      labels:
        {{- include "ob-shop.selector" . | nindent 8 }}
        app.kubernetes.io/component: api
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      containers:
        - name: api
          image: "{{ .Values.api.image.repository }}:{{ .Values.api.image.tag | default .Chart.AppVersion }}"
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: {{ .Release.Name }}-config
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
          resources:
            {{- toYaml .Values.api.resources | nindent 12 }}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  selector:
    {{- include "ob-shop.selector" . | nindent 4 }}
    app.kubernetes.io/component: api
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
```

**🔍 Reading the templates**

| Template action | What it does |
|---|---|
| `{{ .Release.Name }}-api` | Prefixes every name with the release's name, so `shop` and `shop-ravi` can live in the same namespace |
| `{{- include "ob-shop.labels" . \| nindent 4 }}` | Pastes the `labels` snippet, each line indented by 4 spaces on a new line. `{{-` removes the whitespace before the action |
| `{{ .Values.shop.discountPercent \| quote }}` | ConfigMap values must be strings: `quote` turns `10` into `"10"` |
| `{{- if .Values.api.paymentUrl }} … {{- end }}` | Only adds `PAYMENT_URL` when a value is given |
| `{{ .Values.api.image.tag \| default .Chart.AppVersion }}` | The tag from the values, or the chart's `appVersion` |
| `{{- toYaml .Values.api.resources \| nindent 12 }}` | Copies a whole block of values (requests and limits) as YAML |
| `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . \| sha256sum }}` | A hash of the rendered ConfigMap in the pod template: change a setting → the hash changes → the pods roll **automatically** (the problem from lab 0604, solved) |
| `selector` uses only `name` + `instance` (+ component) | Selectors are immutable: never put the version in them |

The web tier, the optional route and the install notes:

```bash
source ~/codekerdos/labs/0607/env.sh
cat > charts/ob-shop/templates/web.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-web
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
data:
  index.html: |
    {{- .Files.Get "files/index.html" | nindent 4 }}
  default.conf: |
    server {
        listen 8080;
        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
        location /api/ {
            proxy_pass http://{{ .Release.Name }}-api:8080;
            proxy_set_header Host $host;
        }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    app.kubernetes.io/component: web
spec:
  replicas: {{ .Values.web.replicas }}
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: web
  template:
    metadata:
      labels:
        {{- include "ob-shop.selector" . | nindent 8 }}
        app.kubernetes.io/component: web
    spec:
      containers:
        - name: nginx
          image: {{ .Values.web.image }}
          ports:
            - name: http
              containerPort: 8080
          volumeMounts:
            - name: content
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
            - name: content
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
      volumes:
        - name: content
          configMap:
            name: {{ .Release.Name }}-web
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-web
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  selector:
    {{- include "ob-shop.selector" . | nindent 4 }}
    app.kubernetes.io/component: web
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
cat > charts/ob-shop/templates/httproute.yaml <<'EOF'
{{- if .Values.route.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  parentRefs:
    - name: {{ .Values.route.gateway.name }}
      namespace: {{ .Values.route.gateway.namespace }}
      sectionName: {{ .Values.route.gateway.sectionName }}
  hostnames:
    - {{ .Values.route.hostname | quote }}
  rules:
    - backendRefs:
        - name: {{ .Release.Name }}-web
          port: 80
{{- end }}
EOF
cat > charts/ob-shop/templates/NOTES.txt <<'EOF'
Orbit Bazaar {{ .Values.api.image.tag | default .Chart.AppVersion }} is installed as release "{{ .Release.Name }}" in namespace {{ .Release.Namespace }}.

Check it:
  kubectl get pods -n {{ .Release.Namespace }} -l app.kubernetes.io/instance={{ .Release.Name }}
  kubectl get --raw /api/v1/namespaces/{{ .Release.Namespace }}/services/{{ .Release.Name }}-web:80/proxy/api/info
EOF
find charts/ob-shop -type f | sort
```

| Template | Note |
|---|---|
| `web.yaml` | `{{ .Files.Get "files/index.html" }}` reads a file shipped **inside** the chart; nginx's `proxy_pass` points at `{{ .Release.Name }}-api` |
| `httproute.yaml` | The whole file is inside `{{- if .Values.route.enabled }}`: off by default, on in production |
| `NOTES.txt` | Printed after every install or upgrade: tell your users how to check the release |

✅ **Checkpoint:** `find` lists 9 files: `Chart.yaml`, `values.yaml`, `files/index.html` and 6 files in `templates/`.

---

### ⭐ Step 3 — Render, Lint, Install

Never install a chart you haven't looked at. `helm template` renders it locally, exactly as `install` would:

```bash
source ~/codekerdos/labs/0607/env.sh
helm lint charts/ob-shop --set api.image.repository="$IMG"
helm template shop charts/ob-shop -n "$NS" --set api.image.repository="$IMG" > /tmp/shop-rendered.yaml
grep -E '^kind:|^  name:|image:|checksum' /tmp/shop-rendered.yaml
kubectl apply --dry-run=server -n "$NS" -f /tmp/shop-rendered.yaml
helm install shop charts/ob-shop -n "$NS" --set api.image.repository="$IMG" --wait
helm list -n "$NS"
kubectl get deploy,svc,cm -n "$NS" -l app.kubernetes.io/instance=shop
web /api/info
```

| Command | What it does |
|---|---|
| `helm lint` | Checks the chart's structure and that it renders: `1 chart(s) linted, 0 chart(s) failed` |
| `helm template shop …` | Renders with release name `shop`; nothing is sent to the cluster |
| `kubectl apply --dry-run=server` | The API server validates every object (schemas, admission) without creating anything |
| `helm install … --wait` | Creates revision 1 and waits until every pod is ready. The NOTES are printed at the end |

✅ **Checkpoint:** lint passes; `kind:` lines for 2 ConfigMaps, 2 Deployments, 2 Services (no HTTPRoute: it's disabled);
`created (server dry run)` for each; `shop … 1 deployed ob-shop-0.1.0 2.0.0`; `/api/info` shows `"version": "2.0.0"` and
`"discount": 10`.

---

### ⭐ Step 4 — Environments as Values Files

> 🎫 **Ticket OB-6072:** "Production: 3 API replicas, 20 % off, the Mumbai shop name, and reachable on `shop-prod.orbitbazaar.test`
> through our gateway."

```bash
source ~/codekerdos/labs/0607/env.sh
cat > charts/values-prod.yaml <<EOF
# Production values for the ob-shop chart (only what differs from values.yaml)
shop:
  name: Orbit Bazaar Mumbai
  discountPercent: 20
api:
  replicas: 3
  image:
    repository: $IMG
route:
  enabled: true
  hostname: shop-prod.orbitbazaar.test
EOF
helm template shop charts/ob-shop -n "$NS" -f charts/values-prod.yaml | grep -E 'replicas:|DISCOUNT|SHOP_NAME|kind: HTTPRoute|hostnames' -A1 | head -20
helm upgrade shop charts/ob-shop -n "$NS" -f charts/values-prod.yaml --wait
helm history shop -n "$NS"
kubectl get pods -n "$NS" -l app.kubernetes.io/component=api
web /api/info
curl -s -H "Host: shop-prod.orbitbazaar.test" "http://$LB/api/info"; echo
```

Now change **only** a setting, and watch the checksum do its job:

```bash
source ~/codekerdos/labs/0607/env.sh
sed -i 's/discountPercent: 20/discountPercent: 25/' charts/values-prod.yaml
helm upgrade shop charts/ob-shop -n "$NS" -f charts/values-prod.yaml --wait
kubectl get pods -n "$NS" -l app.kubernetes.io/component=api
web /api/info
helm get values shop -n "$NS"
```

✅ **Checkpoint:** revision 2: 3 api pods, `"shop": "Orbit Bazaar Mumbai"`, `"discount": 20`, and the same answer through Traefik on
`shop-prod.orbitbazaar.test`; revision 3: **new** api pods (young `AGE`) and `"discount": 25` without any `rollout restart`;
`helm get values` shows exactly your production file.

---

### ⭐ Step 5 — A Bad Upgrade, a Rollback, and the Safety Net

```bash
source ~/codekerdos/labs/0607/env.sh
helm upgrade shop charts/ob-shop -n "$NS" -f charts/values-prod.yaml --set api.image.tag=3.0.0 --wait --timeout 90s \
  || echo "⚠ upgrade failed"
helm history shop -n "$NS"
kubectl get pods -n "$NS" -l app.kubernetes.io/component=api
helm rollback shop 3 -n "$NS" --wait
helm history shop -n "$NS"
web /api/info
```

3.0.0 without a `PAYMENT_URL` crashes (lab 0605), so `--wait` times out and the revision is marked **`failed`**. The rolling update
kept the old pods serving meanwhile. `helm rollback shop 3` re-applies revision 3 as a **new** revision.

Do it properly this time, with Helm's safety net: `--rollback-on-failure` (called `--atomic` before Helm 4) rolls back by itself if
the upgrade doesn't become healthy:

```bash
source ~/codekerdos/labs/0607/env.sh
helm upgrade shop charts/ob-shop -n "$NS" -f charts/values-prod.yaml --set api.image.tag=3.0.0 --rollback-on-failure --timeout 90s \
  || echo "⚠ upgrade failed and was rolled back"
helm history shop -n "$NS" | tail -3
python3 - <<'PY'
import pathlib
p = pathlib.Path("charts/values-prod.yaml"); t = p.read_text()
t = t.replace("    repository:", "    tag: \"3.0.0\"\n    repository:", 1)
t = t.replace("  replicas: 3\n", "  replicas: 3\n  paymentUrl: http://payments.orbitbazaar.internal:9000\n", 1)
p.write_text(t)
PY
grep -A6 '^api:' charts/values-prod.yaml
helm upgrade shop charts/ob-shop -n "$NS" -f charts/values-prod.yaml --rollback-on-failure --timeout 120s
helm history shop -n "$NS"
web /api/info
```

✅ **Checkpoint:** the first try shows a `failed` revision, then the rollback adds `deployed … Rollback to 3`; the second try prints
`⚠ upgrade failed and was rolled back` and the history shows `failed` followed by `Rollback to …`; the last upgrade, with
`paymentUrl` and tag `3.0.0` **in the file**, is `deployed` and `/api/info` says `"version": "3.0.0"`.

---

### ⭐ Step 6 — Version and Package the Chart

The chart changed its default app version: bump both versions, package, and deploy **from the package**:

```bash
source ~/codekerdos/labs/0607/env.sh
sed -i 's/^version: 0.1.0/version: 0.2.0/; s/^appVersion: "2.0.0"/appVersion: "3.0.0"/' charts/ob-shop/Chart.yaml
helm lint charts/ob-shop -f charts/values-prod.yaml
helm package charts/ob-shop --destination ~/codekerdos/labs/0607
tar -tzf ~/codekerdos/labs/0607/ob-shop-0.2.0.tgz
helm show chart ~/codekerdos/labs/0607/ob-shop-0.2.0.tgz
helm upgrade shop ~/codekerdos/labs/0607/ob-shop-0.2.0.tgz -n "$NS" -f charts/values-prod.yaml --rollback-on-failure --timeout 120s
helm list -n "$NS"
git add charts && git commit -m "OB-6071: ob-shop Helm chart 0.2.0 and production values" && git push
```

✅ **Checkpoint:** `ob-shop-0.2.0.tgz` lists `ob-shop/Chart.yaml`, `values.yaml`, `templates/…` and `files/index.html`; `helm list` shows
`ob-shop-0.2.0  3.0.0`; the chart is in your repository.

> 💡 Charts are shared through **repositories** (an `index.yaml` + `.tgz` files on any web server, like Traefik's) or, more and more,
> **OCI registries** (the same registries as images: GHCR, ECR, Docker Hub): `helm push` / `helm install oci://…`.

---

### 🚀 Step 7 — Publish the Chart to GHCR from CI  ·  *stretch*

```bash
source ~/codekerdos/labs/0607/env.sh
cat > .github/workflows/chart.yml <<'EOF'
name: chart
on:
  push:
    tags: ["chart-v*"]
permissions:
  contents: read
jobs:
  publish:
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      - name: Install Helm 4.3.3 (checksum verified)
        run: |
          curl -fsSLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz
          curl -fsSLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz.sha256sum
          sha256sum --check helm-v4.3.3-linux-amd64.tar.gz.sha256sum
          tar -xzf helm-v4.3.3-linux-amd64.tar.gz linux-amd64/helm && sudo install linux-amd64/helm /usr/local/bin/helm
      - name: Lint, package, push
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          OWNER="${GITHUB_REPOSITORY_OWNER,,}"
          helm lint charts/ob-shop --set "api.image.repository=ghcr.io/$OWNER/ob-shop-api"
          helm package charts/ob-shop
          echo "$GH_TOKEN" | helm registry login ghcr.io --username "$GITHUB_ACTOR" --password-stdin
          helm push ob-shop-*.tgz "oci://ghcr.io/$OWNER/charts"
EOF
git add .github/workflows/chart.yml && git commit -m "OB-6073: publish the chart to GHCR on chart-v* tags" && git push
git tag chart-v0.2.0 && git push origin chart-v0.2.0
sleep 10
gh run watch "$(gh run list --workflow chart.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

Then make the package `charts/ob-shop` public (Packages → `charts/ob-shop` → Package settings → Change visibility, as in lab 0601)
and install it straight from the registry:

```bash
source ~/codekerdos/labs/0607/env.sh
helm show chart "oci://ghcr.io/$OWNER/charts/ob-shop" --version 0.2.0
helm upgrade --install shop-oci "oci://ghcr.io/$OWNER/charts/ob-shop" --version 0.2.0 -n "$NS" \
  --set api.image.repository="$IMG" --set api.paymentUrl=http://payments.orbitbazaar.internal:9000 --set api.replicas=1 --set web.replicas=1 --wait
web /api/info shop-oci
```

✅ **Checkpoint:** the `chart` run is green; `helm show chart oci://…` prints `version: 0.2.0`; release `shop-oci` answers
`"version": "3.0.0"`. The token used for `helm push` was the workflow's short-lived `GITHUB_TOKEN`: no credentials on your laptop.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Helm Says Upgraded, But Nothing Changed"  ·  ~15 min

> 🎫 **Incident OB-6074 · from Ravi:** "My test copy of the shop needs 4 API replicas and its own shop name. I put them in my values
> file and ran `helm upgrade`. It said `has been upgraded. Happy Helming!`, but I still have 2 replicas and the default name."

Create the problem (Ravi's release and his values file):

```bash
source ~/codekerdos/labs/0607/env.sh
cat > charts/values-ravi.yaml <<EOF
# Ravi's test shop
replicaCount: 4
shopName: Ravi Test Shop
api:
  image:
    repository: $IMG
EOF
helm upgrade --install shop-ravi charts/ob-shop -n "$NS" -f charts/values-ravi.yaml \
  --set api.paymentUrl=http://payments.orbitbazaar.internal:9000 --wait
kubectl get deploy -n "$NS" -l app.kubernetes.io/instance=shop-ravi
web /api/info shop-ravi
```

Investigate:

```bash
source ~/codekerdos/labs/0607/env.sh
helm get values shop-ravi -n "$NS"
helm show values charts/ob-shop | grep -nE 'replicas|name:'
helm template shop-ravi charts/ob-shop -f charts/values-ravi.yaml | grep -E 'replicas:|SHOP_NAME'
grep -rn 'replicaCount\|shopName' charts/ob-shop/templates || echo "no template uses replicaCount or shopName"
```

1. Which values did Helm store for `shop-ravi`, and what did the templates actually render?
2. Why did Helm accept the file without any error?
3. Fix Ravi's values file, upgrade, and prove there are 4 replicas and his shop name.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `helm get values` shows `replicaCount: 4` and `shopName: Ravi Test Shop` were stored, but `helm template` renders `replicas: 2`
   (twice) and `SHOP_NAME: "Orbit Bazaar"`: no template reads those keys. This chart's keys are **`api.replicas`** and **`shop.name`**.
2. Values are free-form YAML: Helm doesn't know which keys a chart uses, so unknown keys are simply ignored (`replicaCount` is the
   name `helm create`'s boilerplate charts use, which is why people type it). A `values.schema.json` in the chart would make Helm reject
   them.
3. Use the chart's real keys (check `helm show values` first) and upgrade:

```bash
source ~/codekerdos/labs/0607/env.sh
cat > charts/values-ravi.yaml <<EOF
# Ravi's test shop
shop:
  name: Ravi Test Shop
api:
  replicas: 4
  image:
    repository: $IMG
EOF
helm upgrade shop-ravi charts/ob-shop -n "$NS" -f charts/values-ravi.yaml --set api.paymentUrl=http://payments.orbitbazaar.internal:9000 --wait
kubectl get deploy -n "$NS" -l app.kubernetes.io/instance=shop-ravi
web /api/info shop-ravi
git add charts/values-ravi.yaml && git commit -m "OB-6074: values-ravi uses the chart's keys (api.replicas, shop.name)" && git push
```

   `shop-ravi-api` shows `4/4`, and `/api/info` says `"shop": "Ravi Test Shop"`. (The checksum rolled the pods for the new name.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0607/incident.md <<'EOF'
Symptom: <what helm said, and what the release actually had>
Cause:   <why the values had no effect>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0607/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0607/incident.md <<'EOF'
Symptom: helm upgrade said "has been upgraded" but shop-ravi still had 2 api replicas and the default shop name
Cause:   values-ravi.yaml used replicaCount and shopName, keys no template in the ob-shop chart reads (it uses api.replicas and shop.name); Helm silently ignores unknown keys
Fix:     rewrote values-ravi.yaml with api.replicas: 4 and shop.name, helm upgrade; shop-ravi-api is 4/4 and /api/info shows "Ravi Test Shop"; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0607/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Charts carry a **`values.schema.json`** so wrong or missing values fail at `helm install`, not silently.
- Releases are applied by a pipeline or a GitOps tool (Argo CD and Flux both deploy Helm charts from Git), not from laptops.
- **helmfile** or Argo CD ApplicationSets manage many releases and environments declaratively.
- Charts are published to an **OCI registry**, signed (cosign), and pinned by version, like images.
- Teams lint and test charts in CI (`helm lint`, `helm template | kubeconform`, `ct` chart-testing) and review the rendered diff
  (the `helm diff` plugin) before upgrading production.
- Secrets aren't put in values files: they come from the cluster's secret manager (lab 0604).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0607
cat > ~/codekerdos/labs/0607/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0607 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0607/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0607; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0607
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
proxy() { k get --raw "/api/v1/namespaces/$NS/services/$1-web:80/proxy$2"; }
LB=$(k get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
HJ() { helm "$@" -o json 2>/dev/null; }
c_chart()   { for f in Chart.yaml values.yaml templates/_helpers.tpl templates/configmap.yaml templates/api.yaml templates/web.yaml templates/httproute.yaml templates/NOTES.txt files/index.html; do \
              raw "charts/ob-shop/$f" | grep -q . || return 1; done; raw charts/ob-shop/Chart.yaml | grep -q '^version: 0.2.0'; }
c_release() { HJ list -n $NS | pj '[r for r in d if r["name"]=="shop"][0]["status"]+" "+[r for r in d if r["name"]=="shop"][0]["chart"]' | grep -qx 'deployed ob-shop-0.2.0'; }
c_prod()    { proxy shop /api/info | grep -q '"discount": 25' && proxy shop /api/info | grep -q 'Orbit Bazaar Mumbai' && proxy shop /api/info | grep -q '"version": "3.0.0"' \
              && [ "$(k get deploy shop-api -n $NS -o jsonpath='{.status.readyReplicas}')" -ge 3 ]; }
c_route()   { curl -fsS --max-time 8 -H "Host: shop-prod.orbitbazaar.test" "http://$LB/api/info" | grep -q '"shop"'; }
c_history() { H=$(HJ history shop -n $NS); printf '%s' "$H" | grep -q '"status":"failed"' && printf '%s' "$H" | grep -q 'Rollback to' \
              && [ "$(printf '%s' "$H" | pj 'len(d)')" -ge 6 ]; }
c_checksum(){ k get deploy shop-api -n $NS -o jsonpath='{.spec.template.metadata.annotations.checksum/config}' | grep -qE '^[0-9a-f]{64}$'; }
c_package() { [ -s "$LABS/0607/ob-shop-0.2.0.tgz" ] && tar -tzf "$LABS/0607/ob-shop-0.2.0.tgz" | grep -q 'ob-shop/templates/api.yaml'; }
c_values()  { raw charts/values-prod.yaml | grep -q 'paymentUrl' && raw charts/values-prod.yaml | grep -q 'tag: "3.0.0"'; }
c_ravi()    { [ "$(k get deploy shop-ravi-api -n $NS -o jsonpath='{.status.readyReplicas}')" = 4 ] && proxy shop-ravi /api/info | grep -q 'Ravi Test Shop' \
              && raw charts/values-ravi.yaml | grep -q 'replicas: 4'; }
c_incident(){ incident "$DIR/incident.md"; }
c_oci()     { proxy shop-oci /api/info | grep -q '"version": "3.0.0"' && HJ list -n $NS | grep -q '"name":"shop-oci"'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "Chart in Git: 9 files, version 0.2.0"            "Steps 2 and 6: git push" c_chart
check 10 core    "Release shop deployed from ob-shop-0.2.0"        "Step 6" c_release
check 15 core    "Prod values live: 3 replicas, 25 %, 3.0.0"       "Steps 4–5" c_prod
check 5  core    "HTTPRoute from the chart answers via Traefik"    "Step 4: route.enabled" c_route
check 10 core    "History: a failed upgrade and a rollback"        "Step 5" c_history
check 5  core    "Config checksum on the api pods"                 "Step 2: api.yaml annotations" c_checksum
check 5  core    "ob-shop-0.2.0.tgz packaged"                      "Step 6: helm package" c_package
check 5  core    "values-prod.yaml: tag 3.0.0 + paymentUrl"        "Step 5" c_values
check 15 core    "shop-ravi: 4 replicas, Ravi Test Shop"           "Fix-it" c_ravi
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "shop-oci installed from GHCR"                    "Step 7" c_oci
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0607/verify.sh.tmp ~/codekerdos/labs/0607/verify.sh && chmod +x ~/codekerdos/labs/0607/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0607/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0607/verify.sh
```

| Check | Points |
|---|---|
| The chart, its package and its values | 30 |
| The release: production values, route, history, checksum | 40 |
| Fix-it: `shop-ravi` | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0607/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0607`
3. The output of `helm history shop -n ob-0607`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error: INSTALLATION FAILED: cannot re-use a name that is still in use` | The release exists | `helm upgrade` instead (or `helm upgrade --install`) |
| `parse error at (ob-shop/templates/api.yaml:12): …` | A template typo: unbalanced `{{ }}`, or a missing `end` | Compare with the block; `helm template` shows the line |
| `error converting YAML to JSON: yaml: line N: did not find expected key` | Wrong indentation after `nindent` | `helm template … --debug` shows the rendered YAML; count the spaces |
| Pods `ImagePullBackOff` with `ghcr.io/OWNER/ob-shop-api` | `api.image.repository` wasn't set | Pass `--set api.image.repository="$IMG"` or put it in your values file |
| `Error: UPGRADE FAILED: … context deadline exceeded` | `--wait` timed out: pods never became ready | Expected in Step 5; otherwise `kubectl get pods`, `kubectl describe pod` |
| `another operation (install/upgrade/rollback) is in progress` | An interrupted `helm` command left the release `pending-upgrade` | `helm history`; `helm rollback shop <last deployed revision> -n ob-0607` |
| `web …`: `no endpoints available` | The release's web pods aren't ready | `kubectl get pods -n ob-0607` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**, then uninstall the releases and delete the namespace (Traefik stays):

```bash
helm uninstall shop shop-ravi -n ob-0607
helm uninstall shop-oci -n ob-0607 2>/dev/null || true
kubectl delete namespace ob-0607
helm list -A
```

The chart stays in your repository: Mini Project 5B (lab 0613) grows it into the full shop.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **chart** = `Chart.yaml` + `values.yaml` + `templates/`; a **release** = one installation, with numbered **revisions** stored in the
  cluster.
- Templates fill placeholders from values: `.Values`, `.Release`, `.Chart`, `include`, `if`, `default`, `quote`, `toYaml`, `nindent`.
- Render before you install (`helm template`, `helm lint`, `--dry-run=server`); keep each environment's differences in a values file
  in Git.
- `helm rollback` and `--rollback-on-failure` take you back to the last good revision.
- A **config checksum** annotation makes config changes roll the pods automatically.
- Unknown values are **silently ignored**: check a chart's keys with `helm show values` (and give your charts a schema).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `values.schema.json`, chart dependencies (subcharts), library charts
- Hooks (pre-install, post-upgrade Jobs) and `helm test`
- helmfile, Argo CD and Flux for Helm releases
- The `helm diff` plugin and chart signing

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Helm: Using Helm](https://helm.sh/docs/intro/using_helm/) · [Charts](https://helm.sh/docs/topics/charts/) · [Chart template guide](https://helm.sh/docs/chart_template_guide/)
- [Values files](https://helm.sh/docs/chart_template_guide/values_files/) · [Template functions and pipelines](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/)
- [Chart best practices: labels](https://helm.sh/docs/chart_best_practices/labels/) · [Automatically roll deployments (checksums)](https://helm.sh/docs/howto/charts_tips_and_tricks/)
- [Use OCI-based registries](https://helm.sh/docs/topics/registries/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0608 — Storage: Volumes, PVCs and a StatefulSet](../session-36-storage-scheduling/0608-storage-statefulsets.md)

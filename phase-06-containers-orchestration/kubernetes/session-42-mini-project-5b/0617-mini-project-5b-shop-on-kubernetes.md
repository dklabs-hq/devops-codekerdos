# 0617 — Mini Project 5B: The Multi-Tier Shop on Kubernetes

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 42 · Mini Project 5B & Assignment | 🏗️ **Built live in class, solo** ~120 min · 🚀 Stretch 20 min | 🟡 Credits: the cluster (as all track) + a 2 GiB EBS volume. **This lab ends the track: Part H deletes the cluster** | kops cluster, Helm, Traefik + Gateway API, StatefulSet + EBS, HPA, PDBs, NetworkPolicies, Pod Security, everything from 0601–0616 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

This is Phase 6's Kubernetes mini project: **deploy a multi-tier application on Kubernetes**: create the Pods and Deployments,
scale them, expose them, manage their configuration and Secrets, and **package the whole app with Helm**. You've built every piece;
today it becomes one production-style release of the Orbit Bazaar shop.

```text
 browser ──► NLB (your IP) ──► Traefik (2 pods, PDB) ──HTTPRoute──► shop-web (nginx, 2) ──► shop-api (3.0.0, HPA 2–5, PDB)
                                                                                                   │
                                     NetworkPolicies: traefik → web → api → db, nothing else        ▼
 namespace "shop": Pod Security "restricted" · every pod non-root, read-only · Secret db-credentials ──► shop-db (PostgreSQL 18,
                                                                                         StatefulSet, encrypted EBS volume)
 one Helm release "shop" from your chart ob-shop 1.0.0, values in Git, Secret only in the cluster
```

> 🏗️ **How this project works:** everyone builds **their own** release on **their own** cluster, live in class, step by step with the
> trainer. Absent? Follow the same steps at home: it's graded the same way. The **assignment** (design manifests for an app and deploy
> it on Killercoda) is separate: see Session 42's assignment.

### What you deliver

| # | Requirement |
|---|---|
| R1 | Namespace `shop` enforcing the **restricted** Pod Security Standard |
| R2 | A Secret `db-credentials` created with `kubectl` (random password), **never** in values files or Git |
| R3 | Helm chart **`ob-shop` 1.0.0**: web, api, PostgreSQL StatefulSet, HPA, PodDisruptionBudgets, NetworkPolicies, HTTPRoute; `helm lint` clean; in Git |
| R4 | Release `shop` deployed with `values-shop.yaml`; every pod ready, non-root, read-only root filesystem |
| R5 | The storefront public through Traefik, listing products **from PostgreSQL** |
| R6 | Data that survives the database pod being replaced |
| R7 | Resilience proven: the HPA scales the API under load; a node drain keeps the shop up |
| R8 | The Fix-it: a NetworkPolicy outage diagnosed and fixed |
| R9 | `mp5b-report.md`: your architecture and decisions, in your own words |

### Your scenario

> 🎫 **Ticket OB-6171 · from Meera:** "Launch day. The shop goes live on Kubernetes: storefront, API and database, as **one** Helm
> release we can upgrade and roll back. Locked down, self-healing, scaling by itself. And I want the database's password to exist in
> exactly one place: the cluster."

![Mini Project 5B: in namespace shop (Pod Security restricted) the Helm release shop of chart ob-shop 1.0.0 runs shop-web (nginx, 2 pods, PDB), shop-api (3.0.0, HPA 2 to 5, PDB, spread over nodes) and shop-db (PostgreSQL 18 StatefulSet with an encrypted EBS volume, password from the db-credentials Secret); NetworkPolicies allow only traefik to web, web to api and api to db; Traefik in its own namespace serves the HTTPRoute behind an NLB open to your IP](images/0617-mini-project-5b.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Design and package a multi-tier application as one Helm chart with production defaults
- Combine configuration, Secrets, persistent storage, autoscaling, disruption budgets, network isolation and Pod Security in one release
- Operate it: deploy, verify, scale, drain, roll back
- Diagnose a production-only outage caused by network policy
- Explain your design in a short report, and clean up a whole cluster

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0607](../session-35-helm/0607-helm-package-deploy.md) | `charts/ob-shop` (0.2.0) in your `ob-shop-k8s` repository |
| [0606](../session-34-ingress-gateway/0606-ingress-gateway-api.md), [0611](../session-38-cluster-admin/0611-cluster-admin-upgrade.md) | Traefik with 2 replicas; the cluster on 1.37 |
| [0608](../session-36-storage-scheduling/0608-storage-statefulsets.md), [0609](../session-36-storage-scheduling/0609-scheduling-autoscaling.md), [0610](../session-37-rbac-security/0610-rbac-pod-security.md) | StatefulSets, HPAs, Pod Security, NetworkPolicies |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0617
cat > ~/codekerdos/labs/0617/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0617 — Start here. Checks the cluster, Helm, Traefik and GitHub, updates ob-shop-k8s and checks the chart from lab 0607.
# Writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0617"; mkdir -p "$W" && cd "$W"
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
command -v helm >/dev/null 2>&1 && helm version --short | grep -c '^v4\.' >/dev/null || { echo "  ✖ Helm 4 not found → lab 0606, Step 1"; exit 1; }
helm status traefik -n traefik >/dev/null 2>&1 || { echo "  ✖ Traefik isn't installed → lab 0606, Step 2"; exit 1; }
[ -f "$R/charts/ob-shop/Chart.yaml" ] || { echo "  ✖ charts/ob-shop not in ob-shop-k8s → lab 0607 (and git push)"; exit 1; }
ok "Helm, Traefik and charts/ob-shop ($(grep '^version:' "$R/charts/ob-shop/Chart.yaml"))"
cat > env.sh <<EOF
export NS=shop IMG=$IMG GHUSER=$GHUSER OWNER=$OWNER
cd $R
EOF
cat >> env.sh <<'EOF'
LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true); export LB
shop() { curl -s --max-time 5 "http://$LB$1"; echo; }
dbsql() { kubectl exec -n shop shop-db-0 -c postgres -- psql -U shop -d shop "$@"; }
EOF
ok "env.sh (NS=shop, shop and dbsql helpers)"
echo "READY — run: source ~/codekerdos/labs/0617/env.sh"
START_SH
mv ~/codekerdos/labs/0617/start-lab.sh.tmp ~/codekerdos/labs/0617/start-lab.sh && chmod +x ~/codekerdos/labs/0617/start-lab.sh && ~/codekerdos/labs/0617/start-lab.sh
```

</details>

✅ **Checkpoint:** `Helm, Traefik and charts/ob-shop (version: 0.2.0)`, then `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0617/env.sh`. `shop /path` calls the shop through Traefik; `dbsql` runs SQL in the
> database pod.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — A Locked-Down Namespace and the Secret  ·  ~10 min  (R1, R2)

```bash
source ~/codekerdos/labs/0617/env.sh
kubectl create namespace shop --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace shop pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted app.kubernetes.io/part-of=orbit-bazaar --overwrite
kubectl create secret generic db-credentials -n shop \
  --from-literal=POSTGRES_USER=shop --from-literal=POSTGRES_DB=shop --from-literal=POSTGRES_PASSWORD="$(openssl rand -base64 24)"
kubectl get namespace shop --show-labels
kubectl describe secret db-credentials -n shop
```

✅ **Checkpoint:** the namespace's labels include `pod-security.kubernetes.io/enforce=restricted`; the Secret has three keys, and you
never saw the password.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part B — Grow the Chart to 1.0.0  ·  ~35 min  (R3)

The 0.2.0 chart from lab 0607 runs web and api. Version 1.0.0 adds the database, autoscaling, disruption budgets, network policies,
and security settings that pass the `restricted` standard. `configmap.yaml` stays as it is.

**`Chart.yaml` and `values.yaml`.** New knobs: `api.autoscaling`, `db`, `networkPolicies`; the route matches every host name:

```bash
source ~/codekerdos/labs/0617/env.sh
cat > charts/ob-shop/Chart.yaml <<'EOF'
apiVersion: v2
name: ob-shop
description: The Orbit Bazaar shop (web + api + PostgreSQL) on Kubernetes
type: application
version: 1.0.0
appVersion: "3.0.0"
EOF
cat > charts/ob-shop/values.yaml <<'EOF'
# Default values for ob-shop 1.0.0. Override them per environment with -f <file> or --set key=value.
shop:
  name: Orbit Bazaar
  discountPercent: 10

api:
  replicas: 2
  image:
    repository: ghcr.io/OWNER/ob-shop-api   # set yours: --set api.image.repository=...
    tag: ""                                 # empty = the chart's appVersion
  paymentUrl: http://payments.orbitbazaar.internal:9000
  resources:
    requests:
      cpu: 50m
      memory: 48Mi
    limits:
      cpu: 300m
      memory: 128Mi
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 5
    cpuPercent: 60

web:
  replicas: 2
  image: nginxinc/nginx-unprivileged:1.30-alpine

db:
  enabled: true
  image: postgres:18.7-alpine
  storage: 2Gi
  existingSecret: db-credentials   # created with kubectl, never stored in values or Git
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      memory: 256Mi

networkPolicies:
  enabled: true
  ingressNamespace: traefik        # where the ingress controller runs

route:
  enabled: true
  hostname: ""                     # empty = every host name
  gateway:
    name: traefik-gateway
    namespace: traefik
    sectionName: web
EOF
```

**Helpers**, now with the two security snippets every pod and container uses:

```bash
source ~/codekerdos/labs/0617/env.sh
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

{{/* Pod-level security settings for the restricted Pod Security Standard */}}
{{- define "ob-shop.podSecurity" -}}
runAsNonRoot: true
seccompProfile:
  type: RuntimeDefault
{{- end }}

{{/* Container-level security settings */}}
{{- define "ob-shop.containerSecurity" -}}
allowPrivilegeEscalation: false
readOnlyRootFilesystem: true
capabilities:
  drop: ["ALL"]
{{- end }}
EOF
```

**The API**: database settings from the Secret, security contexts, spread over nodes, no `replicas` when the HPA is on:

```bash
source ~/codekerdos/labs/0617/env.sh
cat > charts/ob-shop/templates/api.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    app.kubernetes.io/component: api
spec:
  {{- if not .Values.api.autoscaling.enabled }}
  replicas: {{ .Values.api.replicas }}
  {{- end }}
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
      automountServiceAccountToken: false
      securityContext:
        {{- include "ob-shop.podSecurity" . | nindent 8 }}
        runAsUser: 10001
        runAsGroup: 10001
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              {{- include "ob-shop.selector" . | nindent 14 }}
              app.kubernetes.io/component: api
      containers:
        - name: api
          image: "{{ .Values.api.image.repository }}:{{ .Values.api.image.tag | default .Chart.AppVersion }}"
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: {{ .Release.Name }}-config
          {{- if .Values.db.enabled }}
          env:
            - name: DB_HOST
              value: {{ .Release.Name }}-db
            - name: DB_NAME
              value: shop
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_PASSWORD
          {{- end }}
          securityContext:
            {{- include "ob-shop.containerSecurity" . | nindent 12 }}
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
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

**The web tier**: nginx as user 101 with a read-only root filesystem needs a writable `/tmp` (an `emptyDir`):

```bash
source ~/codekerdos/labs/0617/env.sh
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
      automountServiceAccountToken: false
      securityContext:
        {{- include "ob-shop.podSecurity" . | nindent 8 }}
        runAsUser: 101
        runAsGroup: 101
      containers:
        - name: nginx
          image: {{ .Values.web.image }}
          ports:
            - name: http
              containerPort: 8080
          securityContext:
            {{- include "ob-shop.containerSecurity" . | nindent 12 }}
          readinessProbe:
            httpGet:
              path: /
              port: http
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 64Mi
          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: content
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
            - name: content
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
      volumes:
        - name: tmp
          emptyDir: {}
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
```

**The database**: PostgreSQL 18 as a StatefulSet, as user 70 (the image's `postgres` user) with `fsGroup: 70` so it owns its volume,
and `emptyDir`s for the socket and temporary files:

```bash
source ~/codekerdos/labs/0617/env.sh
cat > charts/ob-shop/templates/db.yaml <<'EOF'
{{- if .Values.db.enabled }}
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-db
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  clusterIP: None
  selector:
    {{- include "ob-shop.selector" . | nindent 4 }}
    app.kubernetes.io/component: db
  ports:
    - name: postgres
      port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ .Release.Name }}-db
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    app.kubernetes.io/component: db
spec:
  serviceName: {{ .Release.Name }}-db
  replicas: 1
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: db
  template:
    metadata:
      labels:
        {{- include "ob-shop.selector" . | nindent 8 }}
        app.kubernetes.io/component: db
    spec:
      automountServiceAccountToken: false
      securityContext:
        {{- include "ob-shop.podSecurity" . | nindent 8 }}
        runAsUser: 70
        runAsGroup: 70
        fsGroup: 70
      containers:
        - name: postgres
          image: {{ .Values.db.image }}
          ports:
            - name: postgres
              containerPort: 5432
          envFrom:
            - secretRef:
                name: {{ .Values.db.existingSecret }}
          securityContext:
            {{- include "ob-shop.containerSecurity" . | nindent 12 }}
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "shop", "-d", "shop"]
            periodSeconds: 5
          resources:
            {{- toYaml .Values.db.resources | nindent 12 }}
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
            - name: run
              mountPath: /var/run/postgresql
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: run
          emptyDir: {}
        - name: tmp
          emptyDir: {}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: {{ .Values.db.storage }}
{{- end }}
EOF
```

**Autoscaling and disruption budgets**, **network policies**, the **route** and the **notes**:

```bash
source ~/codekerdos/labs/0617/env.sh
cat > charts/ob-shop/templates/autoscaling.yaml <<'EOF'
{{- if .Values.api.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ .Release.Name }}-api
  minReplicas: {{ .Values.api.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.api.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.api.autoscaling.cpuPercent }}
{{- end }}
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: api
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Release.Name }}-web
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: web
EOF
cat > charts/ob-shop/templates/networkpolicies.yaml <<'EOF'
{{- if .Values.networkPolicies.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-default-deny
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-web-from-ingress
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: web
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Values.networkPolicies.ingressNamespace }}
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-api-from-web
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: api
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/component: web
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-db-from-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: db
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/component: api
      ports:
        - protocol: TCP
          port: 5432
{{- end }}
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
  {{- if .Values.route.hostname }}
  hostnames:
    - {{ .Values.route.hostname | quote }}
  {{- end }}
  rules:
    - backendRefs:
        - name: {{ .Release.Name }}-web
          port: 80
{{- end }}
EOF
cat > charts/ob-shop/templates/NOTES.txt <<'EOF'
Orbit Bazaar {{ .Values.api.image.tag | default .Chart.AppVersion }} is installed as release "{{ .Release.Name }}" in namespace {{ .Release.Namespace }}.

Check it:
  kubectl get pods,pvc,hpa,pdb,networkpolicy -n {{ .Release.Namespace }} -l app.kubernetes.io/instance={{ .Release.Name }}
  curl -s http://<traefik load balancer>/api/info
EOF
cat > charts/values-shop.yaml <<EOF
# Launch values for the ob-shop chart (release "shop", namespace "shop")
shop:
  name: Orbit Bazaar
  discountPercent: 15
api:
  image:
    repository: $IMG
EOF
helm lint charts/ob-shop -f charts/values-shop.yaml
helm template shop charts/ob-shop -n shop -f charts/values-shop.yaml | grep -E '^kind:' | sort | uniq -c
helm template shop charts/ob-shop -n shop -f charts/values-shop.yaml | kubectl apply --dry-run=server -n shop -f -
```

**🔍 Design decisions to know (you'll explain them in your report)**

| Decision | Why |
|---|---|
| Password in a Secret made with `kubectl`, chart only **references** it (`db.existingSecret`) | Values files live in Git; the password must not |
| No `replicas` in the api Deployment when the HPA is enabled | A Helm upgrade would otherwise reset the HPA's choice |
| PDBs with `maxUnavailable: 1` | Drains and upgrades proceed one pod at a time; never block them (lab 0611) |
| Default-deny, then three allow rules | Only the expected path exists: Traefik → web → api → db |
| Same security snippets everywhere | The `restricted` standard: non-root, no escalation, no capabilities, seccomp, read-only root |
| `emptyDir`s for `/tmp` and `/var/run/postgresql` | Read-only root filesystems still need somewhere to write scratch files |

✅ **Checkpoint:** `1 chart(s) linted, 0 chart(s) failed`; `kind:` counts: 2 ConfigMaps, 2 Deployments, 1 HorizontalPodAutoscaler,
1 HTTPRoute, 4 NetworkPolicies, 2 PodDisruptionBudgets, 3 Services, 1 StatefulSet; every object `created (server dry run)` (no
`violates PodSecurity` warning).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part C — Launch  ·  ~15 min  (R4, R5)

```bash
source ~/codekerdos/labs/0617/env.sh
helm upgrade --install shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 5m
helm list -n shop
kubectl get pods,pvc,hpa,pdb,networkpolicy,httproute -n shop
shop /api/info
shop /api/products
git add charts && git commit -m "OB-6171: ob-shop chart 1.0.0: db, HPA, PDBs, network policies, restricted security" && git push
```

Open `http://<LB>/` (`echo $LB`) in your browser: the storefront, with the version, the pod that served it and the products, **from
PostgreSQL**.

✅ **Checkpoint:** `shop … deployed ob-shop-1.0.0 3.0.0`; pods `shop-api-…` ×2, `shop-web-…` ×2, `shop-db-0`, all `1/1 Running`; PVC
`data-shop-db-0` `Bound`; HPA `2–5`; `/api/info` shows `"mode": "postgres"`, `"version": "3.0.0"`, `"discount": 15`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part D — Data That Stays  ·  ~10 min  (R6)

```bash
source ~/codekerdos/labs/0617/env.sh
dbsql -c "INSERT INTO products (name, price) VALUES ('Launch-day lantern', 599);"
shop /api/products
kubectl delete pod shop-db-0 -n shop
kubectl wait pod/shop-db-0 -n shop --for=condition=Ready --timeout=180s
shop /api/products
dbsql -c 'SELECT count(*) FROM products;'
```

✅ **Checkpoint:** the lantern appears in `/api/products`, is **still there** after `shop-db-0` was replaced, and the count is `5`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part E — Prove It Scales and Survives  ·  ~20 min  (R7)

**Scale.** A short rush of heavy requests through the front door:

```bash
source ~/codekerdos/labs/0617/env.sh
kubectl create deployment rush -n traefik --image=busybox:1.37 --replicas=3 -- \
  sh -c "seq 1500 | xargs -I{} wget -qO- -T 5 'http://traefik.traefik.svc.cluster.local/api/burn?ms=150'"
kubectl get hpa shop-api -n shop --watch
```

Watch until `REPLICAS` grows above `2` (2–3 minutes), Ctrl+C, then stop the rush:

```bash
source ~/codekerdos/labs/0617/env.sh
kubectl delete deployment rush -n traefik
kubectl describe hpa shop-api -n shop | sed -n '/^Events:/,$p'
```

> 💡 Why is the rush in the `traefik` namespace? Because of your NetworkPolicies, nothing inside `shop` may call web or api except along
> the allowed path. The rush comes in **through the front door**, like customers.

**Survive.** Drain a worker while measuring from your laptop:

```bash
source ~/codekerdos/labs/0617/env.sh
N=$(kubectl get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{.items[0].spec.nodeName}')
seq 90 | xargs -I{} sh -c 'curl -s -o /dev/null -w "%{http_code}\n" --max-time 2 "http://$LB/api/info"; sleep 1' > ~/codekerdos/labs/0617/drain-probe.log &
kubectl drain "$N" --ignore-daemonsets --delete-emptydir-data --timeout=300s
kubectl get pods -n shop -o wide
kubectl uncordon "$N"
wait
sort ~/codekerdos/labs/0617/drain-probe.log | uniq -c
```

✅ **Checkpoint:** the HPA events say `New size: 3` (or more) `… above target`; the drain finishes (`drained`) with the PDBs letting one
pod go at a time; `drain-probe.log` is (nearly) all `200`. If `shop-db-0` was on that node, the database moved with its volume, and
the API was briefly not ready while it did: that's the price of a single database pod (see In Production).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part F — Fix-it: "Launch Day, the Product List Is Empty"  ·  ~20 min  (R8)

> 🎫 **Incident OB-6172 · from Ravi:** "I tidied up the network policy names and labels before launch. Now the storefront loads, but
> the products don't, and `/api/products` gives 503. All pods are Running. Nothing else changed!"

Create the problem (Ravi's "tidy-up" in the chart, then an upgrade):

```bash
source ~/codekerdos/labs/0617/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("charts/ob-shop/templates/networkpolicies.yaml"); t = p.read_text()
head, tail = t.split("name: {{ .Release.Name }}-db-from-api", 1)
tail = tail.replace("app.kubernetes.io/component: api", "app.kubernetes.io/component: web", 1)
p.write_text(head + "name: {{ .Release.Name }}-db-from-api" + tail)
PY
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml
sleep 30
shop /api/products
kubectl get pods -n shop
```

Investigate:

```bash
source ~/codekerdos/labs/0617/env.sh
shop /api/info
kubectl get pods -n shop -l app.kubernetes.io/component=api
kubectl logs -n shop -l app.kubernetes.io/component=api --tail=3 --prefix
kubectl get networkpolicy shop-db-from-api -n shop -o jsonpath='{.spec.ingress[0].from[0].podSelector.matchLabels}{"\n"}'
kubectl get pods -n shop --show-labels | grep -E 'api|db'
helm history shop -n shop | tail -3
helm get manifest shop -n shop --revision "$(($(helm history shop -n shop -o json | python3 -c 'import json,sys; print(json.load(sys.stdin)[-1]["revision"])') - 1))" > /tmp/before.yaml
helm get manifest shop -n shop > /tmp/after.yaml
diff /tmp/before.yaml /tmp/after.yaml
```

1. What do `/api/info`, the api pods' readiness and their logs tell you?
2. What exactly changed between the last two revisions, and why does it break the shop?
3. Fix it the right way (in the chart, through Helm), prove the products are back, and keep the fix in Git.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `/api/info` still answers (it doesn't touch the database), but `/api/products` says `{"error": "database unavailable"}` (503);
   after a few seconds the api pods turn `0/1` (their `/readyz` checks the database) and the logs show `database error`
   (`OperationalError`). The database pod is fine: the API simply can't **reach** it.
2. The `diff` shows one line in `shop-db-from-api`: `app.kubernetes.io/component: api` became `…: web`. The database now accepts
   connections only from **web** pods (which never connect to it), and default-deny drops the API's packets. Kubernetes reports no
   error: a NetworkPolicy is just a valid rule that matches the wrong pods.
3. Put the right label back in the template and upgrade (a `helm rollback` would fix the cluster, but the chart in Git would still be
   wrong):

```bash
source ~/codekerdos/labs/0617/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("charts/ob-shop/templates/networkpolicies.yaml"); t = p.read_text()
head, tail = t.split("name: {{ .Release.Name }}-db-from-api", 1)
tail = tail.replace("app.kubernetes.io/component: web", "app.kubernetes.io/component: api", 1)
p.write_text(head + "name: {{ .Release.Name }}-db-from-api" + tail)
PY
git diff --stat
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 3m
sleep 15
shop /api/products
kubectl get pods -n shop -l app.kubernetes.io/component=api
git add charts && git commit -m "OB-6172: db accepts connections from the api again" && git push
```

   The products (with the lantern) are back, the api pods are `1/1`, and `git diff --stat` showed one changed line before the commit.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0617/incident.md <<'EOF'
Symptom: <what customers and the pods showed>
Cause:   <what changed, and why it broke the shop>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0617/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0617/incident.md <<'EOF'
Symptom: the storefront loaded but /api/products returned 503 "database unavailable"; the api pods went 0/1 (readiness checks the database) and logged "database error"; all pods Running
Cause:   Ravi's chart change made the shop-db-from-api NetworkPolicy allow port 5432 only from pods labelled component=web; with default-deny, the api pods could no longer reach the database (helm get manifest diff showed the one changed label)
Fix:     restored app.kubernetes.io/component: api in templates/networkpolicies.yaml and ran helm upgrade; /api/products lists the products again and the api pods are 1/1; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0617/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part G — The Report  ·  ~10 min  (R9)

```bash
cat > ~/codekerdos/labs/ob-shop-k8s/mp5b-report.md <<'EOF'
# Mini Project 5B — report

## Architecture
<the tiers, how a request flows from the browser to the database, which objects make each tier>

## Configuration and Secrets
<what is in values-shop.yaml, what is in the db-credentials Secret, why the password is not in Git>

## Reliability
<replicas, probes, the HPA, the PDBs, the StatefulSet and its volume: what each one protects against>

## Security
<Pod Security restricted, securityContext settings, the four NetworkPolicies, what an attacker in the web pod could and couldn't reach>

## What I'd change for real production
<at least three items: e.g. three zones, a managed or replicated database, TLS, GitOps, backups>
EOF
vim ~/codekerdos/labs/ob-shop-k8s/mp5b-report.md
```

Then commit it:

```bash
cd ~/codekerdos/labs/ob-shop-k8s && git add mp5b-report.md && git commit -m "OB-6171: Mini Project 5B report" && git push
```

✅ **Checkpoint:** every `<…>` replaced with your own words (the trainer reads it; `verify.sh` checks it has no placeholders left).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Stretch — The Same Chart on Killercoda

The syllabus's Killercoda Helm scenario, with **your** chart: no AWS, no cost. Killercoda has no cloud load balancer, no Traefik and
maybe no default storage, so turn those parts off with values:

```bash
source ~/codekerdos/labs/0617/env.sh
cat > charts/values-killercoda.yaml <<'EOF'
# ob-shop on a Killercoda playground: memory mode (no database), no route, no network policies
db:
  enabled: false
networkPolicies:
  enabled: false
route:
  enabled: false
api:
  autoscaling:
    enabled: false
  replicas: 2
EOF
git add charts/values-killercoda.yaml && git commit -m "OB-6173: values for Killercoda" && git push
echo "In Killercoda run:  git clone https://github.com/$GHUSER/ob-shop-k8s && cd ob-shop-k8s"
```

In a free Kubernetes playground on [Killercoda](https://killercoda.com/playgrounds/scenario/kubernetes) (terminal on the right), run the
two lines printed above, then:

```bash
command -v helm || { curl -fsSLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz && curl -fsSLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz.sha256sum \
  && sha256sum --check helm-v4.3.3-linux-amd64.tar.gz.sha256sum && tar -xzf helm-v4.3.3-linux-amd64.tar.gz linux-amd64/helm && install -m 0755 linux-amd64/helm /usr/local/bin/helm; }
OWNER=your-github-user-in-lowercase   # ← change it
helm install shop charts/ob-shop -f charts/values-killercoda.yaml --set api.image.repository="ghcr.io/$OWNER/ob-shop-api" --wait
kubectl get pods
kubectl port-forward svc/shop-web 8080:80 >/dev/null & sleep 3; curl -s localhost:8080/api/info; echo
helm list
```

✅ **Checkpoint:** `shop … deployed ob-shop-1.0.0`, and `/api/info` answers with `"mode": "memory"`. Take a screenshot of `helm list` and
`/api/info` in the Killercoda terminal: one chart, two very different clusters, only values changed.

> 💡 The first line installs Helm only if the playground doesn't have it, the same pinned, checksum-verified way as lab 0606 (you're
> `root` on a Killercoda playground, so no `sudo`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The database runs as a **managed service** (RDS) or through an **operator** (CloudNativePG) with replicas and automatic failover;
  today a single `shop-db-0` means a short outage whenever it moves.
- **Three zones**, three control-plane nodes, nodes in several zones, and topology spread by zone.
- **TLS** on the Gateway (cert-manager), a real DNS name, and a WAF in front.
- **GitOps** (Argo CD / Flux) deploys the chart from Git; secrets come from AWS Secrets Manager through the External Secrets Operator.
- Observability (Phase 8): metrics, logs and traces in one place, alerts on SLOs; the AIOps detector from lab 0616 feeds on that data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

> ⚠️ Run it **before** Part H (deleting the cluster).

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0617
cat > ~/codekerdos/labs/0617/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0617 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0617/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0617; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=shop
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
LB=$(k get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
web() { curl -fsS --max-time 8 "http://$LB$1"; }
c_ns()      { [ "$(k get ns shop -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')" = restricted ]; }
c_secret()  { [ "$(k get secret db-credentials -n shop -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d | wc -c)" -ge 24 ] \
              && ! gh api "repos/$GHUSER/ob-shop-k8s/git/trees/main?recursive=1" --jq '.tree[].path' | grep -E '^charts/' | while read -r f; do raw "$f"; done | grep -qE 'POSTGRES_PASSWORD:|kind: Secret'; }
c_chart()   { raw charts/ob-shop/Chart.yaml | grep -q '^version: 1.0.0' && for f in db.yaml autoscaling.yaml networkpolicies.yaml httproute.yaml api.yaml web.yaml; do raw "charts/ob-shop/templates/$f" | grep -q . || return 1; done; }
c_release() { helm list -n shop -o json 2>/dev/null | pj '[r["status"]+" "+r["chart"] for r in d if r["name"]=="shop"][0]' | grep -qx 'deployed ob-shop-1.0.0'; }
c_pods()    { [ "$(k get deploy shop-web -n shop -o jsonpath='{.status.readyReplicas}')" -ge 2 ] && [ "$(k get deploy shop-api -n shop -o jsonpath='{.status.readyReplicas}')" -ge 2 ] \
              && [ "$(k get sts shop-db -n shop -o jsonpath='{.status.readyReplicas}')" = 1 ] \
              && [ -z "$(k get pods -n shop -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.securityContext.readOnlyRootFilesystem}{"\n"}{end}{end}' | grep -v '^true$')" ]; }
c_extras()  { [ "$(k get hpa shop-api -n shop -o jsonpath='{.spec.minReplicas} {.spec.maxReplicas}')" = "2 5" ] && [ "$(k get pdb -n shop --no-headers | wc -l)" -ge 2 ] \
              && [ "$(k get networkpolicy -n shop --no-headers | wc -l)" -ge 4 ] && [ "$(k get pvc data-shop-db-0 -n shop -o jsonpath='{.status.phase}')" = Bound ]; }
c_public()  { web /api/info | grep -q '"mode": "postgres"' && web / | grep -q '<title>Orbit Bazaar</title>'; }
c_data()    { web /api/products | grep -q 'Launch-day lantern' \
              && k get events -n shop --field-selector involvedObject.name=shop-db-0,reason=Killing -o name | grep -q .; }
c_hpa()     { k get events -n shop --field-selector involvedObject.kind=HorizontalPodAutoscaler,reason=SuccessfulRescale -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | grep -q 'above target' \
              || [ -n "$(k get hpa shop-api -n shop -o jsonpath='{.status.lastScaleTime}')" ]; }
c_drain()   { F="$LABS/0617/drain-probe.log"; [ "$(grep -c '^200$' "$F" 2>/dev/null)" -ge 80 ] && [ -z "$(k get nodes -o jsonpath='{range .items[*]}{.spec.unschedulable}{"\n"}{end}' | grep true)" ] \
              && ! k get deployment rush -n traefik -o name 2>/dev/null | grep -q .; }
c_fix()     { [ "$(k get networkpolicy shop-db-from-api -n shop -o jsonpath='{.spec.ingress[0].from[0].podSelector.matchLabels.app\.kubernetes\.io/component}')" = api ] \
              && raw charts/ob-shop/templates/networkpolicies.yaml | python3 -c 'import sys; t=sys.stdin.read().split("-db-from-api",1)[1]; sys.exit(0 if "component: api" in t and "component: web" not in t else 1)' \
              && web /api/products | grep -q '"products"'; }
c_incident(){ incident "$DIR/incident.md"; }
c_report()  { R=$(raw mp5b-report.md); [ "$(printf '%s' "$R" | grep -c '^## ')" -ge 5 ] && ! printf '%s' "$R" | grep -q '<[a-z][^>]*>' && [ "$(printf '%s' "$R" | wc -w)" -ge 150 ]; }
c_kc()      { raw charts/values-killercoda.yaml | grep -q 'enabled: false'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "R1 namespace shop: Pod Security restricted"      "Part A" c_ns
check 5  core    "R2 db-credentials Secret; no password in Git"    "Part A" c_secret
check 10 core    "R3 chart ob-shop 1.0.0 with all templates, in Git" "Part B: git push" c_chart
check 10 core    "R4 release shop: deployed, ob-shop-1.0.0"        "Part C" c_release
check 10 core    "R4 web, api, db ready; every container read-only" "Parts B–C" c_pods
check 10 core    "R3 HPA 2–5, PDBs, 4 NetworkPolicies, PVC bound"  "Parts B–C" c_extras
check 10 core    "R5 storefront and postgres mode through Traefik" "Part C" c_public
check 5  core    "R6 lantern survived shop-db-0's replacement"     "Part D" c_data
check 5  core    "R7 the HPA scaled under the rush"                "Part E" c_hpa
check 5  core    "R7 drain probe ≥80 OK; nodes uncordoned; rush gone" "Part E" c_drain
check 10 core    "R8 db-from-api fixed in chart and cluster"       "Part F" c_fix
check 5  core    "R8 incident.md has Symptom, Cause and Fix"       "Part F" c_incident
check 10 core    "R9 mp5b-report.md: 5 sections, own words"        "Part G" c_report
check 10 stretch "values-killercoda.yaml in Git"                   "Stretch" c_kc
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0617/verify.sh.tmp ~/codekerdos/labs/0617/verify.sh && chmod +x ~/codekerdos/labs/0617/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0617/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0617/verify.sh
```

| Check | Points |
|---|---|
| Namespace, Secret, chart (R1–R3) | 30 |
| The running release, public and persistent (R4–R6) | 35 |
| Resilience (R7) | 10 |
| Fix-it and `incident.md` (R8) | 15 |
| Report (R9) | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0617/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0617`
3. The link to your `ob-shop-k8s` repository (chart 1.0.0, `values-shop.yaml`, `mp5b-report.md`)
4. A screenshot of the storefront in your browser (and, 🚀, of the Killercoda terminal)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `violates PodSecurity "restricted"` in Part B's dry run | A template lost its security snippet | Compare with the block: every pod needs `podSecurity`, every container `containerSecurity` |
| `shop-db-0` `CrashLoopBackOff`, log `initdb: could not change permissions of directory …` | The volume isn't writable for uid 70 | `fsGroup: 70` must be in the pod `securityContext`; delete the PVC and pod if it was created without it |
| `shop-web` `CrashLoopBackOff`, `mkdir() "/tmp/…" failed (30: Read-only file system)` | The `/tmp` `emptyDir` is missing | Part B's `web.yaml` |
| `helm upgrade … failed … context deadline exceeded` and a rollback | Pods didn't become ready in time | `kubectl get pods -n shop`, `kubectl describe pod …`; fix, upgrade again |
| `shop /api/info` prints nothing | `$LB` is empty or your IP changed | `source` env.sh again; `curl -s https://checkip.amazonaws.com` vs Traefik's `loadBalancerSourceRanges` |
| `/api/products` is `database unavailable` right after the launch | The API started before the database was ready | It retries: wait a minute (the API's readiness turns green by itself) |
| The rush doesn't scale the HPA | Rush pods not running, or `/api/burn` blocked | `kubectl logs deployment/rush -n traefik`; the route must reach `shop-web` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part H — Delete the Cluster (End of the Kubernetes Track)  ·  ~15 min

> ⚠️ Do this only when **all** of these are done: `verify.sh` for **every** lab 0601–0617 submitted, your Mini Project home rebuild
> finished, and the trainer has confirmed. The **assignment runs on Killercoda**: it doesn't need this cluster.

Remove the workloads first (so their load balancers and volumes are deleted cleanly), then the cluster:

```bash
source ~/codekerdos/labs/0617/env.sh
helm uninstall shop -n shop && kubectl delete namespace shop
helm uninstall traefik -n traefik && kubectl delete namespace traefik
sleep 60
source ~/codekerdos/labs/k8s-env.sh
kops delete cluster
kops delete cluster --yes
```

`kops delete cluster` (without `--yes`) lists everything it will delete: instances, Auto Scaling groups, the API load balancer,
volumes, security groups, subnets, the VPC, IAM roles. With `--yes` it deletes them (5–10 minutes) and removes the cluster from the state
store.

Prove nothing is left (each command should print nothing, or `[]`):

```bash
source ~/codekerdos/labs/k8s-env.sh
aws ec2 describe-instances --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" "Name=instance-state-name,Values=pending,running,stopping,stopped" --query 'Reservations[].Instances[].InstanceId' --output text
aws ec2 describe-volumes --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" --query 'Volumes[].VolumeId' --output text
aws ec2 describe-volumes --filters "Name=tag-key,Values=kubernetes.io/cluster/$KOPS_CLUSTER_NAME" --query 'Volumes[].VolumeId' --output text
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName' --output text
aws autoscaling describe-auto-scaling-groups --query "AutoScalingGroups[?contains(AutoScalingGroupName,'ob-k8s')].AutoScalingGroupName" --output text
aws ec2 describe-vpcs --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" --query 'Vpcs[].VpcId' --output text
```

Finally, empty and delete the state store (versioned buckets keep every old version, so delete those too):

```bash
source ~/codekerdos/labs/k8s-env.sh
B=${KOPS_STATE_STORE#s3://}
aws s3api list-object-versions --bucket "$B" --output json --query '{Objects: [Versions, DeleteMarkers][][].{Key: Key, VersionId: VersionId}}' > /tmp/versions.json
python3 -c 'import json; d=json.load(open("/tmp/versions.json")); print(len(d["Objects"] or []), "object versions to delete")'
python3 - "$B" <<'PY'
import json, subprocess, sys
objs = json.load(open("/tmp/versions.json"))["Objects"] or []
for i in range(0, len(objs), 1000):
    json.dump({"Objects": objs[i:i + 1000], "Quiet": True}, open("/tmp/batch.json", "w"))
    subprocess.run(["aws", "s3api", "delete-objects", "--bucket", sys.argv[1], "--delete", "file:///tmp/batch.json"], check=True)
PY
aws s3api delete-bucket --bucket "$B" && echo "✔ state store deleted"
```

✅ **Checkpoint:** the six checks print nothing; `✔ state store deleted`. Check **Billing → Bills** tomorrow: EC2 and ELB charges for
the cluster stop today. Keep your `ob-shop-k8s` repository: it holds every manifest and the chart, so the whole shop can be rebuilt
from it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A multi-tier app on Kubernetes is a set of cooperating objects: Deployments and a StatefulSet, Services, ConfigMaps and Secrets,
  an HPA, PDBs, NetworkPolicies, a route; Helm makes them **one** versioned release.
- Production defaults belong **in the chart** (security, probes, budgets, policies); environment differences in **values files**;
  secrets only in the cluster.
- Prove properties instead of assuming them: data after a pod replacement, scaling under load, availability during a drain.
- A NetworkPolicy mistake gives no error, only missing traffic: read the policies and diff the release's revisions.
- Delete what you built: workloads first, then the cluster, then check that nothing is left.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Helm: chart best practices](https://helm.sh/docs/chart_best_practices/) · [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) · [HorizontalPodAutoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [kOps: deleting a cluster](https://kops.sigs.k8s.io/cli/kops_delete_cluster/) · [Killercoda Kubernetes playground](https://killercoda.com/playgrounds/scenario/kubernetes)

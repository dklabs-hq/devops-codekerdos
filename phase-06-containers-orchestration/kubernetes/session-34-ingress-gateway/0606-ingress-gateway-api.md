# 0606 — Ingress with Traefik, and Gateway API

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 34 · Ingress & networking | ⭐ Core 80 min · 🚀 Stretch 10 min | 🟡 Credits: Traefik's Network Load Balancer ≈ US$0.03 per hour. It **stays** (Mini Project 5B uses it) | Helm 4, Traefik 3.8, Ingress, Gateway API v1.7 (`Gateway`, `HTTPRoute`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0603 every public Service got **its own** load balancer. A real shop has dozens of services: that's dozens of load balancers
and bills. An **Ingress controller** is one reverse proxy, behind **one** load balancer, that routes each request to the right Service
by **host name** and **path**.

| Piece | What it is | Today |
|---|---|---|
| **Ingress controller** | A proxy running in the cluster that reads routing rules from the API and applies them | **Traefik** 3.8 (installed with Helm) |
| **Ingress** (resource) | The classic routing rule: host + path → Service | `shop`: `/` → web, `api.orbitbazaar.test` → api |
| **IngressClass** | Which controller handles an Ingress | `traefik` |
| **Gateway API** | The newer, official successor of Ingress: role-oriented, with weights, header matching and more, standard across controllers | |
| ↳ **GatewayClass** | A kind of gateway, provided by the infrastructure (like an IngressClass) | `traefik` |
| ↳ **Gateway** | An actual entry point with listeners (ports, protocols), owned by the platform team | `traefik-gateway` |
| ↳ **HTTPRoute** | An app team's routing rules, attached to a Gateway | 90/10 canary → 100 % |

```text
 internet (your IP) ──► one NLB ──► Traefik pods ──┬─ Ingress  "/"                      ──► web  Service ──► nginx pods
                                                   ├─ Ingress  host api.orbitbazaar.test ──► api  Service ──► api 2.0.0
                                                   └─ HTTPRoute host shop.orbitbazaar.test /api
                                                          weight 90 ──► api     (2.0.0)
                                                          weight 10 ──► api-v3  (3.0.0)
```

> 📢 **Why Traefik and not "ingress-nginx"?** The community **ingress-nginx** controller, once the default choice, was **retired in
> March 2026**: no more releases or security fixes. Many tutorials still use it. Traefik is actively maintained, supports both Ingress
> and Gateway API, and installs with one Helm chart.

> 💡 **Analogy:** the load balancer is the shopping mall's **main entrance**; the ingress controller is the **reception desk** that
> sends each visitor to the right shop by the name on their ticket. Gateway API separates who owns the **building** (GatewayClass),
> the **entrance** (Gateway) and each **shop's directions** (HTTPRoute).

![Ingress and Gateway API: one AWS NLB open only to your IP forwards to the Traefik pods in the traefik namespace; Traefik reads an Ingress (path / to the web Service, host api.orbitbazaar.test to the api Service) and an HTTPRoute attached to the traefik-gateway Gateway (host shop.orbitbazaar.test, path /api split 90 percent to api 2.0.0 and 10 percent to api-v3 3.0.0, then moved to 100 percent)](images/0606-ingress-gateway.svg)

### Your scenario

> 🎫 **Ticket OB-6061 · from Meera:** "One public entrance for the whole shop. The storefront on the main address, the API on its own
> host name. And the payment release (3.0.0) for 10 % of API calls first: exactly 10 %, not 'about a quarter'."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Helm and a cluster add-on (Traefik) from a pinned chart version with your own values
- Route by path and host name with an Ingress, through one load balancer
- Install the Gateway API CRDs and explain GatewayClass, Gateway and HTTPRoute, and who owns each
- Run an exact-weight canary with an HTTPRoute, and promote it
- Read a route's status conditions to debug a route that never attaches

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0603](../session-31-services-networking/0603-services-networking.md), [0605](../session-33-deployment-strategies/0605-deployment-strategies.md) | Services, LoadBalancers, canaries by replica ratio |
| Cluster | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The start script runs the shop's three backends in `ob-0606`: `web` (nginx), `api` (2.0.0) and `api-v3` (3.0.0 with its payment
config), each with a Service.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0606
cat > ~/codekerdos/labs/0606/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0606 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0606 with web, api (2.0.0)
# and api-v3 (3.0.0) and their Services. Writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0606"; mkdir -p "$W" && cd "$W"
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
kubectl create namespace ob-0606 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0606 lab=0606 --overwrite >/dev/null
mkdir -p "$R/k8s/0606"
kubectl create configmap web-content -n ob-0606 --from-file="$R/web/index.html" --from-file="$R/web/default.conf" \
  --dry-run=client -o yaml > "$R/k8s/0606/web-configmap.yaml"
kubectl create configmap payment -n ob-0606 --from-literal=PAYMENT_URL=http://payments.orbitbazaar.internal:9000 \
  --dry-run=client -o yaml > "$R/k8s/0606/payment-config.yaml"
backend() {   # backend <name> <version> [extra env yaml]
cat <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: $1
  template:
    metadata:
      labels:
        app: $1
    spec:
      containers:
        - name: api
          image: $IMG:$2
$3
          ports:
            - name: http
              containerPort: 8080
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
---
apiVersion: v1
kind: Service
metadata:
  name: $1
spec:
  selector:
    app: $1
  ports:
    - name: http
      port: 8080
      targetPort: http
---
EOF
}
{ backend api 2.0.0 ""; backend api-v3 3.0.0 "          envFrom:
            - configMapRef:
                name: payment"
cat <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:1.30-alpine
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
            name: web-content
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
} > "$R/k8s/0606/backends.yaml"
kubectl apply -n ob-0606 -f "$R/k8s/0606/web-configmap.yaml" -f "$R/k8s/0606/payment-config.yaml" >/dev/null
kubectl apply -n ob-0606 -f "$R/k8s/0606/backends.yaml" >/dev/null
kubectl rollout status deployment/api deployment/api-v3 -n ob-0606 --timeout=180s >/dev/null
kubectl rollout status deployment/web -n ob-0606 --timeout=180s >/dev/null && ok "namespace ob-0606: web, api (2.0.0), api-v3 (3.0.0), their Services"
MYIP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]')
cat > env.sh <<EOF
export NS=ob-0606 IMG=$IMG GHUSER=$GHUSER MYIP=$MYIP
cd $R
EOF
cat >> env.sh <<'EOF'
LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true); export LB
# versions <host> [n]: n requests to http://$LB/api/info with that Host header; counts the answers by version
versions() { seq "${2:-40}" | xargs -I{} curl -s --max-time 3 -H "Host: $1" "http://$LB/api/info" | grep -o '"version": "[^"]*"' | sort | uniq -c; }
EOF
ok "env.sh (NS=ob-0606, your IP $MYIP, LB and versions helper)"
echo "READY — run: source ~/codekerdos/labs/0606/env.sh"
START_SH
mv ~/codekerdos/labs/0606/start-lab.sh.tmp ~/codekerdos/labs/0606/start-lab.sh && chmod +x ~/codekerdos/labs/0606/start-lab.sh && ~/codekerdos/labs/0606/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0606: web, api (2.0.0), api-v3 (3.0.0), their Services`, then `READY`.

---

### ⭐ Step 1 — Install Helm

**Helm** is Kubernetes' package manager: a **chart** is a packaged, configurable set of manifests; installing it with your
**values** creates a **release**. Lab 0607 is all about Helm; today you use it to install Traefik.

```bash
cd /tmp
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); ARCH=$(uname -m); [ "$ARCH" = x86_64 ] && ARCH=amd64; [ "$ARCH" = aarch64 ] && ARCH=arm64
curl -fsSLO "https://get.helm.sh/helm-v4.3.3-$OS-$ARCH.tar.gz"
curl -fsSLO "https://get.helm.sh/helm-v4.3.3-$OS-$ARCH.tar.gz.sha256sum"
sha256sum --check "helm-v4.3.3-$OS-$ARCH.tar.gz.sha256sum"
tar -xzf "helm-v4.3.3-$OS-$ARCH.tar.gz" "$OS-$ARCH/helm"
sudo install -m 0755 "$OS-$ARCH/helm" /usr/local/bin/helm
rm -rf "$OS-$ARCH" "helm-v4.3.3-$OS-$ARCH.tar.gz" "helm-v4.3.3-$OS-$ARCH.tar.gz.sha256sum"
helm version
```

🍎 **Mac:** `shasum -a 256 --check` instead of `sha256sum --check`.

✅ **Checkpoint:** `helm-v4.3.3-linux-amd64.tar.gz: OK`, then `version.BuildInfo{Version:"v4.3.3", …}`.

---

### ⭐ Step 2 — Install the Gateway API CRDs and Traefik

Gateway API objects aren't built into Kubernetes: they're **Custom Resource Definitions** (CRDs) you install, version by version.
Install them first, then Traefik, configured to read both Ingress and Gateway API.

```bash
source ~/codekerdos/labs/0606/env.sh
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.1/standard-install.yaml
kubectl get crd | grep gateway.networking.k8s.io
mkdir -p platform
cat > platform/traefik-values.yaml <<EOF
# Traefik for the ob-k8s cluster (lab 0606): Ingress + Gateway API, behind one NLB open to our IP only
providers:
  kubernetesIngress:
    enabled: true
  kubernetesGateway:
    enabled: true
gateway:
  listeners:
    web:
      namespacePolicy:
        from: All
service:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
  spec:
    loadBalancerSourceRanges:
      - $MYIP/32
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    memory: 256Mi
EOF
helm repo add traefik https://traefik.github.io/charts
helm repo update traefik
helm upgrade --install traefik traefik/traefik --version 43.4.0 --namespace traefik --create-namespace \
  --values platform/traefik-values.yaml --wait
helm list -n traefik
kubectl get pods,svc -n traefik
kubectl get ingressclass,gatewayclass
kubectl get gateway -n traefik
```

| Piece | What it does |
|---|---|
| `kubectl apply --server-side -f …standard-install.yaml` | Installs the **standard channel** CRDs (`GatewayClass`, `Gateway`, `HTTPRoute`, `GRPCRoute`, `ReferenceGrant`, …), v1.7.1, the version Traefik 3.8 implements. `--server-side` because CRDs are too big for the client-side annotation |
| `platform/traefik-values.yaml` | **Your** settings for the chart, kept in Git: everything else is the chart's defaults |
| `kubernetesGateway.enabled` + `gateway.listeners.web.namespacePolicy.from: All` | Traefik also reads Gateway API, creates the `traefik` GatewayClass and the `traefik-gateway` Gateway, and lets routes from **any** namespace attach to it |
| `service.annotations` / `loadBalancerSourceRanges` | One NLB, open to your IP only (as in lab 0603) |
| `helm upgrade --install … --version 43.4.0` | Install, or upgrade if already installed: safe to run again. **Pinned** chart version (Traefik v3.8.3) |
| `--wait` | Helm waits until the pods are ready |

Wait for the load balancer's address, then load it into your shell:

```bash
source ~/codekerdos/labs/0606/env.sh
until [ -n "$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')" ]; do sleep 10; done
source ~/codekerdos/labs/0606/env.sh && echo "$LB"
until curl -s --max-time 5 -o /dev/null "http://$LB/"; do echo "waiting for DNS…"; sleep 15; done
curl -s -o /dev/null -w 'HTTP %{http_code}\n' "http://$LB/"
```

✅ **Checkpoint:** 10 CRDs ending in `gateway.networking.k8s.io`; `traefik  traefik  1  deployed  traefik-43.4.0  v3.8.3`; IngressClass
`traefik`, GatewayClass `traefik` `ACCEPTED True`, Gateway `traefik-gateway` `PROGRAMMED True`; the last `curl` says `HTTP 404`:
Traefik answers, but no route exists yet.

---

### ⭐ Step 3 — An Ingress: Paths and Hosts

```bash
source ~/codekerdos/labs/0606/env.sh
cat > k8s/0606/ingress.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: traefik
  rules:
    - host: api.orbitbazaar.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  name: http
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  name: http
EOF
kubectl apply -f k8s/0606/ingress.yaml -n "$NS"
kubectl get ingress -n "$NS"
sleep 5
curl -s "http://$LB/" | head -4
curl -s "http://$LB/api/info"; echo
curl -s -H "Host: api.orbitbazaar.test" "http://$LB/api/info"; echo
curl -s -H "Host: api.orbitbazaar.test" "http://$LB/" ; echo
```

| Request | Matched rule | Answer |
|---|---|---|
| `http://$LB/` (any host) | the rule with **no host**, path `/` → `web` | the Orbit Bazaar page |
| `http://$LB/api/info` | same rule → `web`, whose nginx proxies `/api/` to `api` | the API's JSON (through nginx) |
| `Host: api.orbitbazaar.test`, `/api/info` | the **host** rule → `api` directly | the API's JSON (no nginx) |
| `Host: api.orbitbazaar.test`, `/` | host rule → `api`, which has no `/` | `{"error": "not found"}` from the API |

Open `http://<LB>/` in your browser: the storefront. (`.test` names don't exist in public DNS, so host rules are tested with
`curl -H Host:`; a real shop points its DNS names at the load balancer.)

✅ **Checkpoint:** the page, then the JSON twice, then `{"error": "not found"}`. One load balancer, two backends.

---

### ⭐ Step 4 — Gateway API: an Exact 10 % Canary

> 🎫 **Ticket OB-6062:** "API calls on `shop.orbitbazaar.test`: 10 % to 3.0.0, 90 % to 2.0.0. Then all of them, if it holds."

```bash
source ~/codekerdos/labs/0606/env.sh
cat > k8s/0606/httproute-shop.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-api
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: web
  hostnames:
    - shop.orbitbazaar.test
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api
          port: 8080
          weight: 90
        - name: api-v3
          port: 8080
          weight: 10
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web
          port: 80
EOF
kubectl apply -f k8s/0606/httproute-shop.yaml -n "$NS"
sleep 5
kubectl get httproute -n "$NS"
kubectl get httproute shop-api -n "$NS" -o jsonpath='{range .status.parents[0].conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
versions shop.orbitbazaar.test 100
```

| Field | Meaning |
|---|---|
| `parentRefs` | Which Gateway (and which of its listeners, `sectionName: web`) this route attaches to: across namespaces, if the Gateway allows it |
| `hostnames` | Requests for this host only |
| `rules[].matches` | Path, header, method or query matches. The most specific match wins (`/api` before `/`) |
| `backendRefs[].weight` | **Relative weights**: 90 + 10 → 90 % and 10 %, whatever the number of pods behind each Service |

✅ **Checkpoint:** `Accepted=True Accepted` and `ResolvedRefs=True ResolvedRefs`; out of 100 calls roughly **90 `"2.0.0"` and 10
`"3.0.0"`** (random per request, so 85/15 or 93/7 is normal).

The canary holds. Promote it in two steps:

```bash
source ~/codekerdos/labs/0606/env.sh
sed -i 's/weight: 90/weight: 50/; s/weight: 10/weight: 50/' k8s/0606/httproute-shop.yaml
kubectl apply -f k8s/0606/httproute-shop.yaml -n "$NS" && sleep 3 && versions shop.orbitbazaar.test 40
sed -i '0,/weight: 50/s//weight: 0/; s/weight: 50/weight: 100/' k8s/0606/httproute-shop.yaml
grep -B1 'weight:' k8s/0606/httproute-shop.yaml
kubectl apply -f k8s/0606/httproute-shop.yaml -n "$NS" && sleep 3 && versions shop.orbitbazaar.test 40
git add platform k8s/0606 && git commit -m "OB-6061: Traefik values, Ingress, HTTPRoute canary promoted to 3.0.0" && git push
```

✅ **Checkpoint:** about half and half, then only `"3.0.0"`; the file shows `api` with `weight: 0` and `api-v3` with `weight: 100`.
Compare with lab 0605: there, 10 % would have needed 10 pods.

---

### ⭐ Step 5 — Who Owns What

```bash
source ~/codekerdos/labs/0606/env.sh
kubectl get gatewayclass traefik -o jsonpath='{.spec.controllerName}{"\n"}'
kubectl get gateway traefik-gateway -n traefik -o jsonpath='{range .spec.listeners[*]}{.name}{"  port "}{.port}{"  "}{.protocol}{"  routes from: "}{.allowedRoutes.namespaces.from}{"\n"}{end}'
kubectl get gateway traefik-gateway -n traefik -o jsonpath='{range .status.listeners[*]}{.name}{"  attachedRoutes="}{.attachedRoutes}{"\n"}{end}'
kubectl explain httproute.spec.rules.filters --recursive | head -20
```

| Object | Owner | Can change |
|---|---|---|
| `GatewayClass traefik` (controller `traefik.io/gateway-controller`) | The infrastructure / cluster admins | Which implementation runs |
| `Gateway traefik-gateway` (listener `web`, port 8000 inside the pod, 80 on the NLB) | The platform team | Ports, TLS certificates, which namespaces may attach |
| `HTTPRoute shop-api` in `ob-0606` | The app team | Hosts, paths, weights, header matches, redirects, header changes (`filters`) |

With Ingress, all of this sits in one object and its controller-specific **annotations**. Gateway API makes it portable: the same
HTTPRoute works on Traefik, Cilium, Envoy Gateway, NGINX Gateway Fabric or a cloud's gateway.

✅ **Checkpoint:** `traefik.io/gateway-controller`; listener `web  port 8000  HTTP  routes from: All`; `attachedRoutes=1` (your route).

---

### 🚀 Step 6 — Route by Header  ·  *stretch*

> 🎫 **Ticket OB-6063:** "Two partners can't move to 3.0.0 yet. When a request carries `X-Api-Version: 2`, keep sending it to 2.0.0."

```bash
source ~/codekerdos/labs/0606/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0606/httproute-shop.yaml"); t = p.read_text()
t = t.replace("  rules:\n", """  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
          headers:
            - name: X-Api-Version
              value: "2"
      backendRefs:
        - name: api
          port: 8080
""", 1)
p.write_text(t)
PY
kubectl apply -f k8s/0606/httproute-shop.yaml -n "$NS" && sleep 3
versions shop.orbitbazaar.test 10
curl -s -H "Host: shop.orbitbazaar.test" -H "X-Api-Version: 2" "http://$LB/api/info"; echo
git add k8s/0606/httproute-shop.yaml && git commit -m "OB-6063: X-Api-Version 2 stays on 2.0.0" && git push
```

✅ **Checkpoint:** normal requests answer `"3.0.0"`; the request with `X-Api-Version: 2` answers `"2.0.0"`. A rule with **more** matches
(path **and** header) is more specific, so it wins over the plain `/api` rule.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Deals Page Is a 404"  ·  ~15 min

> 🎫 **Incident OB-6064 · from Asha:** "I added a route for `deals.orbitbazaar.test`. `kubectl apply` said `created`, no errors, but
> every request gets Traefik's `404 page not found`."

Create the problem (Asha's route):

```bash
source ~/codekerdos/labs/0606/env.sh
cat > k8s/0606/httproute-deals.yaml <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: deals
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: websecure
  hostnames:
    - deals.orbitbazaar.test
  rules:
    - backendRefs:
        - name: web
          port: 80
EOF
kubectl apply -f k8s/0606/httproute-deals.yaml -n "$NS"
sleep 5
curl -s -H "Host: deals.orbitbazaar.test" "http://$LB/"; echo
```

Investigate:

```bash
source ~/codekerdos/labs/0606/env.sh
kubectl get httproute -n "$NS"
kubectl get httproute deals -n "$NS" -o jsonpath='{range .status.parents[*].conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
kubectl get gateway traefik-gateway -n traefik -o jsonpath='{range .spec.listeners[*]}{.name}{"\n"}{end}'
```

1. What does Traefik answer, and what do the route's status conditions say?
2. Why did `kubectl apply` succeed if the route can't work?
3. Fix the route and prove `deals.orbitbazaar.test` serves the storefront.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `404 page not found` (Traefik's own answer: no route matches). The route's condition is `Accepted=False NoMatchingParent` (the
   message says the Gateway has no listener named `websecure`). The Gateway's only listener is `web`.
2. The API server only checks that the YAML is a **valid HTTPRoute**: it is. Whether it can **attach** is decided later by the
   controller, which reports it in `status`. Always read a route's status (like a Deployment's `rollout status`).
3. Attach it to the listener that exists:

```bash
source ~/codekerdos/labs/0606/env.sh
sed -i 's/sectionName: websecure/sectionName: web/' k8s/0606/httproute-deals.yaml
kubectl apply -f k8s/0606/httproute-deals.yaml -n "$NS"
sleep 5
kubectl get httproute deals -n "$NS" -o jsonpath='{range .status.parents[*].conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
curl -s -H "Host: deals.orbitbazaar.test" "http://$LB/" | head -4
git add k8s/0606/httproute-deals.yaml && git commit -m "OB-6064: deals route attaches to the web listener" && git push
```

   `Accepted=True Accepted`, `ResolvedRefs=True ResolvedRefs`, and the storefront's HTML. (An HTTPS listener `websecure` would need a
   TLS certificate on the Gateway first: the platform team's job.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0606/incident.md <<'EOF'
Symptom: <what deals.orbitbazaar.test returned, and the route's status>
Cause:   <why the route never attached>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0606/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0606/incident.md <<'EOF'
Symptom: every request to deals.orbitbazaar.test got Traefik's "404 page not found"; the HTTPRoute showed Accepted=False NoMatchingParent
Cause:   the route's parentRef used sectionName websecure, but traefik-gateway only has a listener named web, so the route never attached (kubectl apply only validates the YAML)
Fix:     changed sectionName to web and applied; the route shows Accepted=True and ResolvedRefs=True and deals.orbitbazaar.test serves the storefront; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0606/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **TLS everywhere:** an HTTPS listener on the Gateway with certificates from **cert-manager** (Let's Encrypt) or AWS ACM, and an
  HTTP → HTTPS redirect.
- **DNS** names point at the load balancer, often managed automatically by **external-dns** from the routes' hostnames.
- The ingress tier runs **at least two** replicas across zones with a PodDisruptionBudget, and its own resource limits and autoscaling.
- Rate limits, auth, headers and WAF rules are added at the edge (Traefik middlewares, Gateway API filters and policies).
- New platforms start with **Gateway API**; Ingress remains supported, and existing Ingresses are migrated (`ingress2gateway`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0606
cat > ~/codekerdos/labs/0606/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0606 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0606/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0606; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0606
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
MYIP=$(curl -fsS --max-time 8 https://checkip.amazonaws.com | tr -d '[:space:]')
LB=$(k get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
cond() { k get "$1" "$2" -n "$3" -o jsonpath="{.status.$4[0].conditions[?(@.type==\"$5\")].status}"; }
hget() { curl -fsS --max-time 8 -H "Host: $1" "http://$LB$2"; }
c_helm()    { command -v helm >/dev/null && helm version --short | grep -q '^v4\.' && helm list -n traefik -o json | grep -q '"chart":"traefik-43.4.0"'; }
c_crds()    { k get crd httproutes.gateway.networking.k8s.io -o jsonpath='{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}' | grep -q '^v1\.7\.'; }
c_traefik() { [ "$(k get deploy traefik -n traefik -o jsonpath='{.status.readyReplicas}')" -ge 1 ] && [ -n "$LB" ] \
              && [ "$(k get svc traefik -n traefik -o jsonpath='{.spec.loadBalancerSourceRanges[*]}')" = "$MYIP/32" ]; }
c_gateway() { [ "$(k get gatewayclass traefik -o jsonpath='{.status.conditions[?(@.type=="Accepted")].status}')" = True ] \
              && [ "$(k get gateway traefik-gateway -n traefik -o jsonpath='{.status.conditions[?(@.type=="Programmed")].status}')" = True ]; }
c_ingress() { curl -fsS --max-time 8 "http://$LB/" | grep -q '<title>Orbit Bazaar</title>' && hget api.orbitbazaar.test /api/info | grep -q '"version": "2.0.0"'; }
c_route()   { [ "$(cond httproute shop-api $NS parents Accepted)" = True ] \
              && [ "$(k get httproute shop-api -n $NS -o json | pj '",".join("%s=%s" % (b["name"], b.get("weight",1)) for r in d["spec"]["rules"] for b in r["backendRefs"] if not any(h for m in r.get("matches",[]) for h in m.get("headers",[])) and b["name"] in ("api","api-v3"))')" = "api=0,api-v3=100" ] \
              && hget shop.orbitbazaar.test /api/info | grep -q '"version": "3.0.0"'; }
c_git()     { raw platform/traefik-values.yaml | grep -q 'kubernetesGateway' && raw k8s/0606/ingress.yaml | grep -q 'ingressClassName: traefik' && raw k8s/0606/httproute-shop.yaml | grep -q 'weight:'; }
c_deals()   { [ "$(cond httproute deals $NS parents Accepted)" = True ] && hget deals.orbitbazaar.test / | grep -q '<title>Orbit Bazaar</title>'; }
c_incident(){ incident "$DIR/incident.md"; }
c_header()  { curl -fsS --max-time 8 -H "Host: shop.orbitbazaar.test" -H "X-Api-Version: 2" "http://$LB/api/info" | grep -q '"version": "2.0.0"' \
              && k get httproute shop-api -n $NS -o yaml | grep -q 'X-Api-Version'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Helm 4 installed; release traefik-43.4.0"        "Steps 1–2" c_helm
check 5  core    "Gateway API CRDs v1.7"                           "Step 2" c_crds
check 10 core    "Traefik ready; NLB open to your IP only"         "Step 2: traefik-values.yaml" c_traefik
check 10 core    "GatewayClass accepted, Gateway programmed"       "Step 2: kubernetesGateway.enabled" c_gateway
check 15 core    "Ingress: / → storefront, api host → API"         "Step 3" c_ingress
check 20 core    "HTTPRoute accepted, promoted to 100 % 3.0.0"     "Step 4" c_route
check 5  core    "Values, Ingress and HTTPRoute in Git"            "Step 4: git push" c_git
check 15 core    "deals route attached and serving"                "Fix-it" c_deals
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Header route X-Api-Version: 2 → 2.0.0"                   "Step 6" c_header
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0606/verify.sh.tmp ~/codekerdos/labs/0606/verify.sh && chmod +x ~/codekerdos/labs/0606/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0606/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0606/verify.sh
```

| Check | Points |
|---|---|
| Helm, CRDs, Traefik and the Gateway | 30 |
| Ingress routing | 15 |
| HTTPRoute canary and promotion | 20 |
| Files in Git | 5 |
| Fix-it: the `deals` route | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

> ℹ️ If you did the 🚀 stretch, `c_route` still passes: it only reads the weighted rule, not the header rule.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0606/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0606`
3. The output of `versions shop.orbitbazaar.test 100` at 90/10

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `helm …: OK` missing, `FAILED` | Download cut short | Run Step 1 again |
| `Error: INSTALLATION FAILED: … no matches for kind "Gateway"` | Traefik installed before the Gateway API CRDs | Install the CRDs (Step 2), then run the `helm upgrade --install` line again |
| `versions` prints nothing | `$LB` is empty (Traefik's load balancer wasn't ready when you sourced `env.sh`) | `source ~/codekerdos/labs/0606/env.sh` again; `echo $LB` |
| `curl` to the LB times out | Your public IP changed, or DNS isn't ready | Wait; if `checkip` differs from `$MYIP`, update `traefik-values.yaml` and run the `helm upgrade --install` line again |
| Route `ResolvedRefs=False BackendNotFound` | A `backendRefs` name or port doesn't match a Service | `kubectl get svc -n ob-0606` |
| `Accepted=False NotAllowedByListeners` | The Gateway doesn't allow routes from your namespace | The `namespacePolicy: from: All` value is missing: Step 2 |
| The 90/10 split looks like 70/30 | Small samples are noisy | `versions shop.orbitbazaar.test 200` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Delete the lab's namespace; **keep Traefik** and the Gateway API CRDs (the platform for labs 0607–0613):

```bash
kubectl delete namespace ob-0606
helm list -A
```

> 💸 Traefik's NLB costs about US$0.70 a day. Not using the cluster for a while? `helm uninstall traefik -n traefik` removes it (and the
> NLB); reinstall later with Step 2's `helm upgrade --install` line, since `platform/traefik-values.yaml` is in Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- One **ingress controller** behind one load balancer routes to many Services by host and path; ingress-nginx is retired, Traefik
  is a maintained choice.
- **Helm** installs add-ons from pinned chart versions plus **your values file** in Git.
- **Gateway API** is the successor to Ingress: GatewayClass (infra) → Gateway (platform) → HTTPRoute (app), portable across
  controllers.
- HTTPRoute **weights** give exact canaries; **header matches** route testers.
- `kubectl apply` only validates YAML: read a route's **status conditions** (`Accepted`, `ResolvedRefs`) to see if it works.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- TLS listeners and cert-manager
- Traefik middlewares (auth, rate limits) and Gateway API filters
- external-dns
- `ingress2gateway` migrations, GRPCRoute and TCPRoute

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Ingress controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) · [Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Gateway API](https://gateway-api.sigs.k8s.io/) · [HTTPRoute traffic splitting](https://gateway-api.sigs.k8s.io/guides/traffic-splitting/) · [Kubernetes docs: Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Traefik: Kubernetes Gateway provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway/) · [Traefik Helm chart](https://github.com/traefik/traefik-helm-chart)
- [Installing Helm](https://helm.sh/docs/intro/install/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0607 — Helm: Package and Deploy the Shop](../session-35-helm/0607-helm-package-deploy.md)

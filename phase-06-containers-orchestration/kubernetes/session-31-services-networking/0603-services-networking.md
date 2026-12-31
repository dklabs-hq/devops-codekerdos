# 0603 — Services and Cluster Networking

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 31 · Services & networking | ⭐ Core 80 min · 🚀 Stretch 10 min | 🟡 Credits: one extra Network Load Balancer ≈ US$0.03 per hour while the `web-lb` Service exists (deleted in the Cleanup) | kubectl, Services, EndpointSlices, CoreDNS, AWS NLB, busybox |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Pods come and go, and every new pod gets a **new IP**. So nothing should ever talk to a pod by its IP. A **Service** gives a set of
pods (found by a **selector**) one **stable name and virtual IP**, and spreads the traffic over whichever pods are ready right now.

| Service type | Reachable from | Typical use | Today |
|---|---|---|---|
| **ClusterIP** (default) | Inside the cluster only | Backend APIs, databases | `api`, `web` |
| **NodePort** | Every node's IP, on a port 30000–32767 | Debugging, or behind your own load balancer | `web-nodeport` :30080 |
| **LoadBalancer** | The internet, through a cloud load balancer the cluster creates for you | Public entry points | `web-lb` (an AWS NLB) |
| **Headless** (`clusterIP: None`) | DNS returns the pods' own IPs | StatefulSets (lab 0608) | 🚀 `api-headless` |

| Piece | What it does |
|---|---|
| **EndpointSlice** | The live list of ready pod IPs behind a Service, updated by a controller whenever pods change |
| **CoreDNS** | The cluster's DNS: `api` (same namespace), `api.ob-0603` or `api.ob-0603.svc.cluster.local` → the Service's IP |
| **Cilium** | The CNI: gives every pod an IP, routes pod-to-pod traffic across nodes, and turns a Service IP into a real pod IP |
| **Cloud controller manager** | Watches `LoadBalancer` Services and creates the AWS load balancer for them |

```text
 browser ──► NLB (your IP only) ──► any node :3xxxx ──► Service web ──► web pods (nginx) ──► Service api ──► api pods
                                                         (ClusterIP)                         (ClusterIP)     ×3
 inside the cluster:   http://web   ·   http://api:8080   (CoreDNS + Cilium do the rest)
```

> 💡 **Analogy:** pods are staff who change shifts; a Service is the **shop's phone number**. Customers always dial the same number,
> and the switchboard (EndpointSlice + Cilium) rings whichever staff member is on duty and free.

![Services: an api Deployment's three pods are selected by the api ClusterIP Service through the label app=api, and its EndpointSlice lists their IPs; the web Deployment (nginx) is behind the web ClusterIP Service and proxies /api/ to http://api:8080; CoreDNS resolves api and web; a NodePort Service opens port 30080 on every node; a LoadBalancer Service makes the cloud controller create an AWS NLB open only to your IP, forwarding to the nodes](images/0603-services.svg)

### Your scenario

> 🎫 **Ticket OB-6031 · from Meera:** "The API runs. Now the storefront: a web tier in front of the API, the API reachable only from
> inside the cluster, and the storefront open to the internet. For now, open to **our** IP only."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Expose pods with ClusterIP, NodePort and LoadBalancer Services, and explain `port`, `targetPort` and `nodePort`
- Find a Service by DNS name from another pod, and read its EndpointSlice
- Connect a web tier to an API tier by Service name
- Restrict a cloud load balancer to one source IP, and find what the cluster created in AWS
- Explain pod IPs, Service IPs and how traffic reaches a pod on another node
- Debug a Service with no endpoints

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0602](../session-30-workloads/0602-pods-replicasets-deployments.md) | Deployments, labels, selectors |
| Cluster | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes |

> 🧭 **Killercoda warm-up (optional):** the **Services** scenarios in the [Kubernetes playground](https://killercoda.com/playgrounds/scenario/kubernetes)
> (ClusterIP, NodePort). Killercoda has no cloud, so `LoadBalancer` Services stay `<pending>` there: you'll see the real thing today.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The start script creates the namespace and runs the API (3 × `2.0.0`, as you built it in lab 0602).

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0603
cat > ~/codekerdos/labs/0603/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0603 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0603 and runs the api
# Deployment (3 × 2.0.0). Writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0603"; mkdir -p "$W" && cd "$W"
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
kubectl create namespace ob-0603 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0603 lab=0603 --overwrite >/dev/null
mkdir -p "$R/k8s/0603"
cat > "$R/k8s/0603/api-deployment.yaml" <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels:
    app: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
        tier: backend
    spec:
      containers:
        - name: api
          image: $IMG:2.0.0
          ports:
            - name: http
              containerPort: 8080
EOF
kubectl apply -n ob-0603 -f "$R/k8s/0603/api-deployment.yaml" >/dev/null
kubectl rollout status deployment/api -n ob-0603 --timeout=180s >/dev/null && ok "namespace ob-0603: api Deployment, 3 pods ready"
MYIP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]')
cat > env.sh <<EOF
export NS=ob-0603 IMG=$IMG GHUSER=$GHUSER MYIP=$MYIP
cd $R
EOF
ok "env.sh (NS=ob-0603, your IP $MYIP)"
echo "READY — run: source ~/codekerdos/labs/0603/env.sh"
START_SH
mv ~/codekerdos/labs/0603/start-lab.sh.tmp ~/codekerdos/labs/0603/start-lab.sh && chmod +x ~/codekerdos/labs/0603/start-lab.sh && ~/codekerdos/labs/0603/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0603: api Deployment, 3 pods ready`, then `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0603/env.sh` (after `k8s-login.sh` once per session).

---

### ⭐ Step 1 — A ClusterIP Service for the API

```bash
source ~/codekerdos/labs/0603/env.sh
cat > k8s/0603/api-service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: api
  labels:
    app: api
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
kubectl apply -f k8s/0603/api-service.yaml -n "$NS"
kubectl get svc api -n "$NS"
kubectl get endpointslices -n "$NS" -l kubernetes.io/service-name=api -o wide
kubectl get pods -n "$NS" -l app=api -o wide
```

**🔍 Reading the Service**

| Field | Meaning |
|---|---|
| `selector: app: api` | Which pods are behind it: every **ready** pod with this label, now and in the future |
| `port: 8080` | The port **clients** use: `http://api:8080` |
| `targetPort: http` | The port on the **pods**. `http` is the *name* of the container port in the Deployment (8080), so the image can change port numbers without touching the Service |
| `type: ClusterIP` | A virtual IP reachable only inside the cluster (the default) |

The EndpointSlice lists exactly the three pod IPs you see in `get pods -o wide`. Now be a client: a throw-away `busybox` pod that
asks the Service six times:

```bash
kubectl run client -n "$NS" --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c 'cat /etc/resolv.conf; nslookup api; seq 6 | xargs -I{} wget -qO- http://api:8080/api/info; echo'
```

| Part | What it shows |
|---|---|
| `--rm -i --restart=Never` | Run one pod, show its output, delete it when it ends |
| `/etc/resolv.conf` | `search ob-0603.svc.cluster.local svc.cluster.local cluster.local`: why the short name `api` works inside the namespace |
| `nslookup api` | CoreDNS answers with the Service's **ClusterIP** (the same as `kubectl get svc`), not a pod IP |
| `seq 6 \| xargs … wget` | Six requests: look at `"pod":` in the answers, they come from different pods |

Scale down and watch the EndpointSlice follow:

```bash
kubectl scale deployment api -n "$NS" --replicas=1
sleep 5
kubectl get endpointslices -n "$NS" -l kubernetes.io/service-name=api
kubectl scale deployment api -n "$NS" --replicas=3
```

✅ **Checkpoint:** `api  ClusterIP  100.6x.x.x  <none>  8080/TCP`; the EndpointSlice has 3 addresses; the six answers show at
least two different `pod` names; with 1 replica the slice lists 1 address.

---

### ⭐ Step 2 — The Web Tier, Talking to the API by Name

The storefront is plain nginx (the official **unprivileged** image: it runs as a normal user and listens on 8080). Its page and its
config come from the repository's `web/` folder, stored in the cluster as a **ConfigMap** (lab 0604 covers ConfigMaps in depth).

```bash
source ~/codekerdos/labs/0603/env.sh
cat web/default.conf
kubectl create configmap web-content -n "$NS" --from-file=web/index.html --from-file=web/default.conf \
  --dry-run=client -o yaml > k8s/0603/web-configmap.yaml
cat > k8s/0603/web.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        tier: frontend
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
  labels:
    app: web
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
EOF
kubectl apply -n "$NS" -f k8s/0603/web-configmap.yaml -f k8s/0603/web.yaml
kubectl rollout status deployment/web -n "$NS"
kubectl run client -n "$NS" --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c 'wget -qO- http://web/ | head -5; wget -qO- http://web/api/info; echo'
```

**🔍 How a request flows**

`http://web/` → Service `web` (port **80**) → a web pod (port **8080**) → nginx serves `index.html`. `http://web/api/info` → nginx's
`location /api/` → `proxy_pass http://api:8080` → Service `api` → an api pod. Two tiers, joined only by a **name**.

✅ **Checkpoint:** the first lines of the Orbit Bazaar page (`<!doctype html>` … `<title>Orbit Bazaar</title>`), then the API's JSON
with `"version": "2.0.0"`, fetched *through* nginx.

---

### ⭐ Step 3 — NodePort: a Port on Every Node

```bash
source ~/codekerdos/labs/0603/env.sh
cat > k8s/0603/web-nodeport.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
      nodePort: 30080
EOF
kubectl apply -f k8s/0603/web-nodeport.yaml -n "$NS"
kubectl get svc web-nodeport -n "$NS"
NODE_PUBLIC=$(kubectl get nodes -l node-role.kubernetes.io/node -o jsonpath='{.items[0].status.addresses[?(@.type=="ExternalIP")].address}')
echo "A worker's public IP: $NODE_PUBLIC"
curl -s --max-time 5 "http://$NODE_PUBLIC:30080/" | head -3 || echo "no answer (timed out)"
```

No answer: the port is open on **every node**, but the nodes' **security group** only lets the internet reach SSH (from your IP).
That's a good default. Open 30080 to **your IP only**, try again, then close it:

```bash
source ~/codekerdos/labs/0603/env.sh
SG=$(aws ec2 describe-security-groups --filters "Name=group-name,Values=nodes.ob-k8s.k8s.local" --query 'SecurityGroups[0].GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 30080 --cidr "$MYIP/32"
sleep 5
curl -s --max-time 5 "http://$NODE_PUBLIC:30080/" | head -3
aws ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 30080 --cidr "$MYIP/32"
```

✅ **Checkpoint:** `web-nodeport  NodePort … 80:30080/TCP`; the first `curl` times out; after the rule is added it returns the page;
the rule is removed again.

> ⚠️ Rules you add by hand to security groups kops manages are invisible to kops: always remove them again, as you just did.

---

### ⭐ Step 4 — LoadBalancer: a Real AWS Load Balancer

> 🎫 **Ticket OB-6032:** "Give us a public address for the storefront. Until launch, only our office IP may use it."

```bash
source ~/codekerdos/labs/0603/env.sh
cat > k8s/0603/web-lb.yaml <<EOF
apiVersion: v1
kind: Service
metadata:
  name: web-lb
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
  loadBalancerSourceRanges:
    - $MYIP/32
EOF
kubectl apply -f k8s/0603/web-lb.yaml -n "$NS"
kubectl get svc web-lb -n "$NS" --watch
```

Ctrl+C once `EXTERNAL-IP` shows a name ending in `.elb.ap-south-1.amazonaws.com` (1–2 minutes). The name takes another 1–3 minutes to
work in DNS:

```bash
source ~/codekerdos/labs/0603/env.sh
LB=$(kubectl get svc web-lb -n "$NS" -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); echo "$LB"
until curl -s --max-time 5 -o /dev/null "http://$LB/"; do echo "waiting for the load balancer…"; sleep 15; done
curl -s "http://$LB/api/info"; echo
aws elbv2 describe-load-balancers --query "LoadBalancers[?DNSName=='$LB'].[LoadBalancerName,Type,Scheme,State.Code]" --output table
```

Open `http://<that name>/` in your browser: the Orbit Bazaar page, with the version and the pod that served it. Refresh a few times.

**🔍 What the cluster did for you**

| Piece | Who did it |
|---|---|
| A Network Load Balancer, internet-facing | The **AWS cloud controller manager**, because you asked for `type: LoadBalancer` (`aws-load-balancer-type: nlb` picks an NLB) |
| It forwards to a **NodePort** on every node | A LoadBalancer Service is a NodePort Service plus a cloud load balancer in front |
| A security-group rule for **your IP only** | From `loadBalancerSourceRanges` |
| Deleting the Service deletes the NLB | The controller cleans up after itself (Cleanup) |

✅ **Checkpoint:** the page loads in your browser; `/api/info` answers; the table shows `network  internet-facing  active`.

---

### ⭐ Step 5 — Under the Hood: Pod IPs, Service IPs, Nodes

```bash
source ~/codekerdos/labs/0603/env.sh
kubectl get pods -n "$NS" -o wide
kubectl get svc -n "$NS"
kubectl get svc kubernetes -n default
API_POD_IP=$(kubectl get pods -n "$NS" -l app=api -o jsonpath='{.items[0].status.podIP}')
API_POD_NODE=$(kubectl get pods -n "$NS" -l app=api -o jsonpath='{.items[0].spec.nodeName}')
echo "api pod $API_POD_IP on $API_POD_NODE"
kubectl run client -n "$NS" --rm -i --restart=Never --image=busybox:1.37 \
  --overrides='{"spec":{"affinity":{"nodeAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":{"nodeSelectorTerms":[{"matchExpressions":[{"key":"kubernetes.io/hostname","operator":"NotIn","values":["'"$API_POD_NODE"'"]}]}]}}}}}' \
  -- sh -c "hostname -i; wget -qO- http://$API_POD_IP:8080/api/info; echo"
kubectl -n kube-system get pods -l k8s-app=cilium -o wide
```

| What you see | Why |
|---|---|
| Pod IPs like `100.96.x.x` | Every pod gets its own IP from the pod range; Cilium hands them out per node |
| Service IPs like `100.64.x.x` | A separate, **virtual** range: no machine has these IPs; Cilium translates them to a ready pod's IP |
| The client (on the *other* node) reached the api pod's IP directly | Pod-to-pod across nodes works with no NAT: Kubernetes' basic networking rule |
| `kubernetes` Service in `default` | How pods find the API server itself |
| One `cilium` pod per node | A **DaemonSet**: the network agent every node needs |

✅ **Checkpoint:** the client's IP (`hostname -i`) and the api pod's IP are both pod-range addresses on different nodes, and the API
answered.

Commit the manifests:

```bash
source ~/codekerdos/labs/0603/env.sh
git add k8s/0603
git commit -m "OB-6031: lab 0603: api and web Services, NodePort, LoadBalancer"
git push
```

---

### 🚀 Step 6 — A Headless Service  ·  *stretch*

```bash
source ~/codekerdos/labs/0603/env.sh
cat > k8s/0603/api-headless.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: api-headless
spec:
  clusterIP: None
  selector:
    app: api
  ports:
    - port: 8080
      targetPort: http
EOF
kubectl apply -f k8s/0603/api-headless.yaml -n "$NS"
kubectl run client -n "$NS" --rm -i --restart=Never --image=busybox:1.37 -- sh -c 'nslookup api; nslookup api-headless'
git add k8s/0603/api-headless.yaml && git commit -m "OB-6031: headless api Service" && git push
```

✅ **Checkpoint:** `api` resolves to **one** address (the ClusterIP); `api-headless` resolves to **three** (the pods' own IPs). Clients
that must reach a *specific* pod, like database replicas in a StatefulSet, use headless Services.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "502 Bad Gateway on Every API Call"  ·  ~15 min

> 🎫 **Incident OB-6033 · from Asha:** "I tidied up the API Service's labels to match our new naming. Since then the storefront
> loads, but the product list is empty and `/api/…` returns `502 Bad Gateway`. The API pods are all running!"

Create the problem (Asha's "tidy-up"):

```bash
source ~/codekerdos/labs/0603/env.sh
sed -i 's/^    app: api$/    app: shop-api/' k8s/0603/api-service.yaml
kubectl apply -f k8s/0603/api-service.yaml -n "$NS"
sleep 5
LB=$(kubectl get svc web-lb -n "$NS" -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s -o /dev/null -w 'page: HTTP %{http_code}\n' "http://$LB/"
curl -s -o /dev/null -w 'api:  HTTP %{http_code}\n' "http://$LB/api/info"
```

Investigate:

```bash
source ~/codekerdos/labs/0603/env.sh
kubectl get pods -n "$NS" -l app=api
kubectl describe svc api -n "$NS" | grep -E 'Selector|Endpoints'
kubectl get endpointslices -n "$NS" -l kubernetes.io/service-name=api
kubectl get pods -n "$NS" --show-labels | grep api
kubectl logs -n "$NS" deployment/web --tail=3
```

1. What does the Service select now, and how many endpoints does it have?
2. Why does nginx answer `502` instead of the API's own error?
3. Fix it, prove the API answers through the load balancer, and keep the fix in Git.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Selector: app=shop-api`, but the pods are labelled `app=api`: the EndpointSlice has **no** endpoints (`<unset>`). A Service with
   a wrong selector isn't an error to Kubernetes: it's a valid query that matches nothing.
2. The request reaches nginx fine (the page loads), but nginx's `proxy_pass` to `api:8080` finds nobody listening behind the
   Service; nginx turns that into `502 Bad Gateway` (its log says `connect() failed … while connecting to upstream`).
3. Put the selector back to what the pods carry, apply, and check the endpoints and the load balancer:

```bash
source ~/codekerdos/labs/0603/env.sh
sed -i 's/^    app: shop-api$/    app: api/' k8s/0603/api-service.yaml
kubectl apply -f k8s/0603/api-service.yaml -n "$NS"
kubectl get endpointslices -n "$NS" -l kubernetes.io/service-name=api
LB=$(kubectl get svc web-lb -n "$NS" -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s "http://$LB/api/info"; echo
git diff --stat; git add k8s/0603/api-service.yaml && git commit -m "OB-6033: api Service selects app=api again" && git push
```

   The EndpointSlice lists 3 addresses and `/api/info` returns the JSON. (Renaming labels safely means changing the **pods' labels
   first**, through the Deployment's template, then the Service, and never a Deployment's `selector`, which is immutable.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0603/incident.md <<'EOF'
Symptom: <what the storefront and /api returned>
Cause:   <why the Service had no endpoints>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0603/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0603/incident.md <<'EOF'
Symptom: the storefront page loaded (HTTP 200) but every /api/ call returned 502 Bad Gateway; the api pods were Running
Cause:   the api Service's selector was changed to app=shop-api while the pods are labelled app=api, so its EndpointSlice had no endpoints and nginx could not reach any upstream
Fix:     set the selector back to app=api in api-service.yaml and applied it; the EndpointSlice lists 3 pods and /api/info answers through the load balancer; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0603/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Few Services are `LoadBalancer`: one load balancer per Service gets expensive. One **Ingress controller** or **Gateway**
  (lab 0606) sits behind a single load balancer and routes by host name and path to many ClusterIP Services.
- On AWS, the **AWS Load Balancer Controller** replaces the built-in one: ALBs for HTTP, NLBs that send traffic straight to pod IPs,
  TLS certificates from ACM, WAF.
- Internal Services stay ClusterIP, and **NetworkPolicies** (lab 0610) decide which pods may call them.
- Public endpoints get TLS, a WAF and rate limits; source-range restrictions like today's are for staging and admin tools.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

> ⚠️ Run it **before** the Cleanup: it checks the load balancer while it exists.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0603
cat > ~/codekerdos/labs/0603/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0603 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0603/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0603; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0603
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
proxy() { k get --raw "/api/v1/namespaces/$NS/services/$1/proxy$2"; }
EP() { k get endpointslices -n $NS -l kubernetes.io/service-name="$1" -o json | pj 'sum(1 for s in d["items"] for e in (s.get("endpoints") or []) if e.get("conditions",{}).get("ready"))'; }
MYIP=$(curl -fsS --max-time 8 https://checkip.amazonaws.com | tr -d '[:space:]')
c_api()     { [ "$(k get svc api -n $NS -o jsonpath='{.spec.type} {.spec.selector.app} {.spec.ports[0].port}')" = "ClusterIP api 8080" ] && [ "$(EP api)" -ge 3 ]; }
c_web()     { [ "$(k get deploy web -n $NS -o jsonpath='{.status.readyReplicas}')" -ge 2 ] && k get deploy web -n $NS -o jsonpath='{.spec.template.spec.containers[0].image}' | grep -q 'nginx-unprivileged:1.30' \
              && [ "$(k get svc web -n $NS -o jsonpath='{.spec.ports[0].port}')" = 80 ]; }
c_chain()   { proxy web:80 / | grep -q '<title>Orbit Bazaar</title>' && proxy web:80 /api/info | grep -q '"version": "2.0.0"'; }
c_np()      { [ "$(k get svc web-nodeport -n $NS -o jsonpath='{.spec.type} {.spec.ports[0].nodePort}')" = "NodePort 30080" ]; }
c_sgclosed(){ ! aws ec2 describe-security-groups --filters "Name=group-name,Values=nodes.ob-k8s.k8s.local" --query 'SecurityGroups[].IpPermissions[?FromPort==`30080`]' --output text 2>/dev/null | grep -q .; }
c_lb()      { H=$(k get svc web-lb -n $NS -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'); [ -n "$H" ] \
              && [ "$(k get svc web-lb -n $NS -o jsonpath='{.spec.loadBalancerSourceRanges[*]}')" = "$MYIP/32" ] && curl -fsS --max-time 10 "http://$H/api/info" | grep -q '"shop"'; }
c_git()     { for f in api-service.yaml web.yaml web-configmap.yaml web-nodeport.yaml web-lb.yaml; do raw "k8s/0603/$f" | grep -q 'kind:' || return 1; done; raw k8s/0603/api-service.yaml | grep -q '^    app: api$'; }
c_incident(){ incident "$DIR/incident.md"; }
c_headless(){ [ "$(k get svc api-headless -n $NS -o jsonpath='{.spec.clusterIP}')" = None ] && [ "$(EP api-headless)" -ge 3 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 20 core    "Service api: ClusterIP :8080, 3 ready endpoints" "Step 1 (and the Fix-it)" c_api
check 10 core    "web Deployment (2, nginx 1.30) and Service :80"  "Step 2" c_web
check 15 core    "web → api chain answers (page + /api/info)"      "Step 2: the ConfigMap and nginx's proxy_pass" c_chain
check 5  core    "NodePort Service on 30080"                       "Step 3" c_np
check 5  core    "Port 30080 closed again in the node SG"          "Step 3: aws ec2 revoke-security-group-ingress" c_sgclosed
check 15 core    "LoadBalancer: NLB, your IP only, answering"      "Step 4" c_lb
check 10 core    "Manifests in Git (selector app: api)"            "Step 5 and the Fix-it: git push" c_git
check 20 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Headless Service with 3 endpoints"               "Step 6" c_headless
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0603/verify.sh.tmp ~/codekerdos/labs/0603/verify.sh && chmod +x ~/codekerdos/labs/0603/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0603/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0603/verify.sh
```

| Check | Points |
|---|---|
| ClusterIP Services (including the Fix-it) and the web → api chain | 45 |
| NodePort and the security group | 10 |
| LoadBalancer | 15 |
| Manifests in Git | 10 |
| `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0603/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0603`
3. A screenshot of the storefront in your browser, served through the load balancer

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `EXTERNAL-IP` stays `<pending>` | The cloud controller is still creating the NLB, or it failed | `kubectl describe svc web-lb -n ob-0603`: the events say why |
| The load balancer name doesn't resolve / times out | DNS for a new NLB takes a few minutes; or your IP changed | Wait; `curl -s https://checkip.amazonaws.com` must equal `$MYIP`, otherwise update `loadBalancerSourceRanges` and apply |
| `wget: bad address 'api'` in the client pod | No Service `api` in this namespace (or a typo) | `kubectl get svc -n ob-0603` |
| web pods `CrashLoopBackOff`, log `host not found in upstream "api"` | nginx resolves `api` when it starts, and the Service didn't exist | Create the api Service (Step 1), then `kubectl rollout restart deployment/web -n ob-0603` |
| `pod "client" already exists` | A previous client pod didn't finish | `kubectl delete pod client -n ob-0603` |
| `InvalidPermission.Duplicate` | The 30080 rule already exists | Fine; remember to revoke it |
| NodePort `curl` still times out after adding the rule | Wrong IP, or the node has no public IP | `echo $MYIP $NODE_PUBLIC`; check the rule in the EC2 console |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Deleting the namespace deletes the `web-lb` Service, and the cloud controller then deletes the NLB:

```bash
kubectl delete namespace ob-0603
sleep 60
aws elbv2 describe-load-balancers --query 'LoadBalancers[].[LoadBalancerName,Type]' --output table
```

✅ Only the cluster's own API load balancer (`api-ob-k8s-…`) is left.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **Service** = a stable name + virtual IP in front of the ready pods its **selector** matches; **EndpointSlices** hold the live
  list.
- **ClusterIP** for inside, **NodePort** opens a port on every node, **LoadBalancer** adds a cloud load balancer; **headless**
  returns pod IPs.
- Inside the cluster, use names: `api`, `api.<namespace>`, `api.<namespace>.svc.cluster.local` (CoreDNS).
- `port` is what clients use, `targetPort` is the pod's port (name it), `nodePort` is the node's port.
- Restrict public entry points (`loadBalancerSourceRanges`, security groups); delete load balancers you don't need.
- "Service doesn't work" → check its **endpoints** first: an empty list means the selector matches no ready pod.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `ExternalName` Services and Services without selectors
- Session affinity and `externalTrafficPolicy: Local` (keeping the client's IP)
- The AWS Load Balancer Controller (ALB, IP targets)
- IPv6 and dual-stack clusters

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) · [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) · [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [The Kubernetes network model](https://kubernetes.io/docs/concepts/services-networking/) · [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Cloud provider AWS: Service annotations](https://cloud-provider-aws.sigs.k8s.io/service_controller/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0604 — ConfigMaps, Secrets, Probes and Resources](../session-32-config-probes/0604-configmaps-secrets-probes.md)

# 0604 — ConfigMaps, Secrets, Probes and Resources

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 32 · Configuration & health | ⭐ Core 80 min · 🚀 Stretch 10 min | 🟢 No extra cost: runs on your cluster | kubectl, ConfigMaps, Secrets, probes, requests & limits |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

The same image must run in every environment: only its **configuration** changes. And Kubernetes can only keep an app healthy if
the app tells it **how it's doing**, and how much CPU and memory it needs.

| Idea | What it is | Today |
|---|---|---|
| **ConfigMap** | Non-secret settings, as key/value pairs or whole files, given to pods as **environment variables** or **files** | `shop-config`: shop name, discount |
| **Secret** | The same, for sensitive values. Stored separately, access-controlled, mounted on a RAM disk. **Base64 is not encryption** | `db-credentials` |
| **Readiness probe** | "Can you take traffic right now?" Failing → the pod is taken **out of the Service**, not restarted | `GET /readyz` |
| **Liveness probe** | "Are you still alive?" Failing → the kubelet **restarts** the container | `GET /healthz` |
| **Startup probe** | "Have you finished starting?" Holds the other probes back for slow starters | `GET /healthz` |
| **Requests** | What the pod is **guaranteed**; the scheduler only places it on a node with that much free | `cpu: 50m`, `memory: 64Mi` |
| **Limits** | The ceiling. Over the CPU limit → slowed down (**throttled**); over the memory limit → **killed** (`OOMKilled`) | `cpu: 500m`, `memory: 128Mi` |

```text
 ConfigMap shop-config ─┐ envFrom                          kubelet ──► GET /healthz  (liveness: restart if dead)
 Secret db-credentials ─┼──────────► api container ◄──────         └─► GET /readyz   (readiness: out of the Service if not ready)
 downward API (pod name)┘            requests 50m/64Mi · limits 500m/128Mi
```

> 💡 **Analogy:** a ConfigMap is the **shift notice on the board** (anyone can read it); a Secret is the **safe's combination in a
> sealed envelope**. Readiness is a waiter saying "busy, don't seat anyone at my tables"; liveness is the manager checking the
> waiter hasn't fainted.

![Configuration and health: the shop-config ConfigMap and the db-credentials Secret feed the api container as environment variables and files; the kubelet calls /readyz (failing removes the pod from the Service's endpoints) and /healthz (failing restarts the container); requests reserve 50m CPU and 64Mi memory on a node, limits cap at 500m CPU (throttled above) and 128Mi memory (OOMKilled above)](images/0604-config-health.svg)

### Your scenario

> 🎫 **Ticket OB-6041 · from Meera:** "Marketing wants to change the shop's name and the discount without a new release. The
> database password must never be in Git. And no more 'pod is Running but the site is down': the cluster must know when the API is
> healthy."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create ConfigMaps from literals and files; use them as environment variables and as mounted files; roll out a change
- Create a Secret without writing it to Git, use it as an env var and a file, and explain why base64 isn't protection
- Add readiness, liveness and startup probes, and predict what each one does when it fails
- Set requests and limits, read QoS classes, and recognise CPU throttling and `OOMKilled`
- Debug a pod that keeps restarting because of a wrong probe

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0603](../session-31-services-networking/0603-services-networking.md) | Services and selectors |
| Cluster | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0604
cat > ~/codekerdos/labs/0604/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0604 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0604 and the api Service.
# Writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0604"; mkdir -p "$W" && cd "$W"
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
kubectl create namespace ob-0604 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0604 lab=0604 --overwrite >/dev/null
mkdir -p "$R/k8s/0604"
cat > "$R/k8s/0604/api-service.yaml" <<'EOF'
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
kubectl apply -n ob-0604 -f "$R/k8s/0604/api-service.yaml" >/dev/null
ok "namespace ob-0604 with the api Service"
cat > env.sh <<EOF
export NS=ob-0604 IMG=$IMG GHUSER=$GHUSER
api() { kubectl get --raw "/api/v1/namespaces/ob-0604/services/api:8080/proxy\$1"; echo; }
cd $R
EOF
ok "env.sh (NS=ob-0604, and the api function)"
echo "READY — run: source ~/codekerdos/labs/0604/env.sh"
START_SH
mv ~/codekerdos/labs/0604/start-lab.sh.tmp ~/codekerdos/labs/0604/start-lab.sh && chmod +x ~/codekerdos/labs/0604/start-lab.sh && ~/codekerdos/labs/0604/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0604 with the api Service`, then `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0604/env.sh`. It defines `api /path`: a GET to the api Service **through the API
> server's proxy** (`kubectl get --raw …/services/api:8080/proxy/…`), so you don't need a client pod or a port-forward.

---

### ⭐ Step 1 — A ConfigMap as Environment Variables

```bash
source ~/codekerdos/labs/0604/env.sh
kubectl create configmap shop-config -n "$NS" \
  --from-literal=SHOP_NAME="Orbit Bazaar Mumbai" --from-literal=DISCOUNT_PERCENT=10 \
  --dry-run=client -o yaml > k8s/0604/shop-config.yaml
cat k8s/0604/shop-config.yaml
kubectl apply -f k8s/0604/shop-config.yaml -n "$NS"
cat > k8s/0604/api.yaml <<EOF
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
          envFrom:
            - configMapRef:
                name: shop-config
EOF
kubectl apply -f k8s/0604/api.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
api /api/info
api /api/products
```

Marketing raises the discount. Change the ConfigMap, then look again:

```bash
source ~/codekerdos/labs/0604/env.sh
sed -i 's/DISCOUNT_PERCENT: "10"/DISCOUNT_PERCENT: "15"/' k8s/0604/shop-config.yaml
kubectl apply -f k8s/0604/shop-config.yaml -n "$NS"
api /api/info
kubectl rollout restart deployment/api -n "$NS"
kubectl rollout status deployment/api -n "$NS"
api /api/info
```

| What happened | Why |
|---|---|
| The first `/api/info` after the change still said `10` | Environment variables are copied **when the container starts**; a running process never sees changes |
| After `rollout restart` it says `15` | New pods start with the new values; the restart is a normal rolling update, no downtime |
| Values are strings: `"10"` | ConfigMap data is always text; the app converts it |

✅ **Checkpoint:** `"shop": "Orbit Bazaar Mumbai", … "discount": 10`, Moon-dust coffee `"final": 314`; after the restart
`"discount": 15`.

> 💡 Real teams make the restart automatic: put a hash of the ConfigMap in the pod template's annotations (Helm does this, lab 0607),
> so changing the config changes the template and triggers a rollout.

---

### ⭐ Step 2 — A ConfigMap as Files (They Update Live)

```bash
source ~/codekerdos/labs/0604/env.sh
kubectl create configmap shop-banner -n "$NS" --from-literal=banner.txt="Monsoon sale starts Friday" \
  --dry-run=client -o yaml > k8s/0604/shop-banner.yaml
kubectl apply -f k8s/0604/shop-banner.yaml -n "$NS"
kubectl patch deployment api -n "$NS" --type=strategic -p '{"spec":{"template":{"spec":{
  "containers":[{"name":"api","volumeMounts":[{"name":"banner","mountPath":"/etc/shop","readOnly":true}]}],
  "volumes":[{"name":"banner","configMap":{"name":"shop-banner"}}]}}}}'
kubectl rollout status deployment/api -n "$NS"
POD=$(kubectl get pods -n "$NS" -l app=api -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n "$NS" "$POD" -- cat /etc/shop/banner.txt; echo
kubectl create configmap shop-banner -n "$NS" --from-literal=banner.txt="Monsoon sale: NOW ON" --dry-run=client -o yaml > k8s/0604/shop-banner.yaml
kubectl apply -f k8s/0604/shop-banner.yaml -n "$NS"
echo "waiting up to 90 s for the kubelet to refresh the file…"
until kubectl exec -n "$NS" "$POD" -- cat /etc/shop/banner.txt | grep -q 'NOW ON'; do sleep 10; done
kubectl exec -n "$NS" "$POD" -- cat /etc/shop/banner.txt; echo
kubectl get deployment api -n "$NS" -o yaml > /tmp/api-live.yaml && grep -A3 'volumeMounts' /tmp/api-live.yaml
```

**🔍 Env vars vs files**

| | Env vars (`envFrom`, `valueFrom`) | Mounted files (`volumes: configMap`) |
|---|---|---|
| Updated in a running pod? | ❌ Only on restart | ✅ Within about a minute (not with `subPath` mounts, like nginx's in lab 0603) |
| Good for | Simple settings | Config files (nginx, app.yaml), certificates |

You patched the live Deployment, so `k8s/0604/api.yaml` is now **behind** the cluster. Bring the file up to date (the repository
must stay the truth):

```bash
source ~/codekerdos/labs/0604/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0604/api.yaml"); t = p.read_text()
t = t.replace("""          envFrom:
            - configMapRef:
                name: shop-config
""", """          envFrom:
            - configMapRef:
                name: shop-config
          volumeMounts:
            - name: banner
              mountPath: /etc/shop
              readOnly: true
      volumes:
        - name: banner
          configMap:
            name: shop-banner
""")
p.write_text(t)
PY
kubectl apply -f k8s/0604/api.yaml -n "$NS"
kubectl get pods -n "$NS" -l app=api
kubectl diff -f k8s/0604/api.yaml -n "$NS" && echo "✔ file and cluster match"
```

✅ **Checkpoint:** the file first shows `Monsoon sale starts Friday`, then (without any restart) `Monsoon sale: NOW ON`; `kubectl diff`
prints nothing and `✔ file and cluster match`. The `apply` said `configured` but started **no** new pods: the pod template it
sent was already what was running (it only recorded the file as the new "last applied" version).

---

### ⭐ Step 3 — A Secret, Kept Out of Git

> 🎫 **Ticket OB-6042:** "The API gets its database password from a Secret. Generate it, never print it, never commit it."

```bash
source ~/codekerdos/labs/0604/env.sh
kubectl create secret generic db-credentials -n "$NS" \
  --from-literal=DB_USER=shop --from-literal=DB_PASSWORD="$(openssl rand -base64 24)"
kubectl get secret db-credentials -n "$NS"
kubectl describe secret db-credentials -n "$NS"
kubectl get secret db-credentials -n "$NS" -o jsonpath='{.data.DB_USER}'; echo
kubectl get secret db-credentials -n "$NS" -o jsonpath='{.data.DB_USER}' | base64 -d; echo
```

`describe` shows only sizes. But `-o jsonpath` shows the **base64** text, and `base64 -d` turns it straight back into `shop`. Base64
is an *encoding* (so binary data fits in YAML), not encryption: anyone who can **read** a Secret has the password. That's why access
to Secrets is restricted (lab 0610), and why a Secret's YAML never goes into Git.

Give it to the API, as two env vars and as files on a RAM disk:

```bash
source ~/codekerdos/labs/0604/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0604/api.yaml"); t = p.read_text()
t = t.replace("""          volumeMounts:
            - name: banner""", """          env:
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: DB_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: DB_PASSWORD
          volumeMounts:
            - name: db-credentials
              mountPath: /etc/db
              readOnly: true
            - name: banner""")
t = t.replace("""      volumes:
        - name: banner""", """      volumes:
        - name: db-credentials
          secret:
            secretName: db-credentials
            defaultMode: 0400
        - name: banner""")
p.write_text(t)
PY
kubectl apply -f k8s/0604/api.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
POD=$(kubectl get pods -n "$NS" -l app=api -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n "$NS" "$POD" -- sh -c 'echo "DB_USER=$DB_USER, DB_PASSWORD has ${#DB_PASSWORD} characters"; ls -l /etc/db/; df -h /etc/db | tail -1'
echo "k8s/0604/db-credentials*.yaml" >> .gitignore
git add .gitignore k8s/0604
git status --short
git commit -m "OB-6041: lab 0604: shop-config, banner, api with Secret references"
git push
```

| What you see | Why it matters |
|---|---|
| `DB_PASSWORD has 32 characters` | The app got it; you never printed it |
| `/etc/db/DB_PASSWORD` is `-r--------` | `defaultMode: 0400`: only the file's owner may read it |
| `df` shows `tmpfs` | Secret volumes live in memory, never on the node's disk |
| Git has the **references** (`secretKeyRef`), not the value | The manifest is safe to share; the value lives only in the cluster |

✅ **Checkpoint:** the `exec` line shows `DB_USER=shop, DB_PASSWORD has 32 characters`, two files with `-r--------`, and a `tmpfs`
mount; `git status` listed no Secret file.

> 🔐 **Never paste a Secret's YAML (or `kubectl get secret -o yaml`) into a chat, an issue or an AI tool:** decoding it takes one
> command.

---

### ⭐ Step 4 — Probes: Tell Kubernetes How the API Is Doing

```bash
source ~/codekerdos/labs/0604/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0604/api.yaml"); t = p.read_text()
t = t.replace("""          envFrom:""", """          startupProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 2
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
            failureThreshold: 3
          envFrom:""", 1)
p.write_text(t)
PY
kubectl apply -f k8s/0604/api.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
kubectl describe pod -n "$NS" -l app=api | grep -E 'Liveness|Readiness|Startup' | sort -u
```

| Probe | Settings | Failing means |
|---|---|---|
| `startupProbe` `/healthz` | every 2 s, up to 30 tries (60 s) | Still starting: liveness and readiness wait. After 60 s of failures → restart |
| `readinessProbe` `/readyz` | every 5 s, 2 failures | Out of the Service's endpoints until it passes again. **Never restarts** |
| `livenessProbe` `/healthz` | every 10 s, 3 failures | The kubelet kills and restarts the container |

Now see readiness do its job. This single **pod** carries the **same label** `app: api`, so the Service picks it up, but it points
at a database that doesn't exist, so its `/readyz` answers 503:

```bash
source ~/codekerdos/labs/0604/env.sh
cat > k8s/0604/api-dbtest.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: api-dbtest
  labels:
    app: api
spec:
  containers:
    - name: api
      image: $IMG:2.0.0
      ports:
        - name: http
          containerPort: 8080
      env:
        - name: DB_HOST
          value: db.does-not-exist
      readinessProbe:
        httpGet:
          path: /readyz
          port: http
        periodSeconds: 5
        failureThreshold: 2
      livenessProbe:
        httpGet:
          path: /healthz
          port: http
        periodSeconds: 10
EOF
kubectl apply -f k8s/0604/api-dbtest.yaml -n "$NS"
sleep 40
kubectl get pods -n "$NS" -l app=api
kubectl get endpointslices -n "$NS" -l kubernetes.io/service-name=api -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{"  ready="}{.conditions.ready}{"\n"}{end}'
kubectl describe pod api-dbtest -n "$NS" | grep 'Readiness probe failed' | tail -1
kubectl logs api-dbtest -n "$NS" --tail=2
```

> 💡 Why a bare pod here? A second Deployment with the same `app: api` selector would overlap with the first one, and controllers with
> overlapping selectors fight. A pod with no owner is simply counted by the Service.

✅ **Checkpoint:** the `api-dbtest` pod is `0/1 Running` with **0 restarts**; the EndpointSlice lists it with `ready=false` (and the
two `api` pods `ready=true`); events say `Readiness probe failed: HTTP probe failed with statuscode: 503`; its logs say
`database not reachable yet`. Traffic never reaches the broken pod, and Kubernetes doesn't "fix" it by restarting: the problem
isn't in the container.

---

### ⭐ Step 5 — Requests, Limits and OOMKilled

```bash
source ~/codekerdos/labs/0604/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0604/api.yaml"); t = p.read_text()
t = t.replace("""          startupProbe:""", """          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
          startupProbe:""", 1)
p.write_text(t)
PY
kubectl apply -n "$NS" -f k8s/0604/api.yaml
kubectl rollout status deployment/api -n "$NS"
kubectl get pods -n "$NS" -l app=api -o custom-columns='POD:.metadata.name,QOS:.status.qosClass,CPU-REQ:.spec.containers[0].resources.requests.cpu,MEM-LIM:.spec.containers[0].resources.limits.memory'
kubectl top pods -n "$NS"
kubectl describe node "$(kubectl get pods -n "$NS" -l app=api -o jsonpath='{.items[0].spec.nodeName}')" | sed -n '/Allocated resources:/,/Events:/p'
```

| Unit | Meaning |
|---|---|
| `cpu: 50m` | 50 **milli**cores = 5 % of one vCPU. `500m` = half a vCPU |
| `memory: 64Mi` | 64 mebibytes (Mi = 1024², M = 1000²) |
| QoS `Burstable` | Requests lower than limits. `Guaranteed` = requests equal limits for every container; `BestEffort` = none set (first to be evicted when a node runs short) |

What happens over the memory limit? A pod that tries to use 200 MiB with a 64 MiB limit:

```bash
source ~/codekerdos/labs/0604/env.sh
cat > k8s/0604/memhog.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: memhog
spec:
  restartPolicy: Never
  containers:
    - name: hog
      image: python:3.14-slim
      command: ["python3", "-c", "x = bytearray(200 * 1024 * 1024); print('allocated')"]
      resources:
        requests:
          memory: 32Mi
        limits:
          memory: 64Mi
EOF
kubectl apply -f k8s/0604/memhog.yaml -n "$NS"
sleep 30
kubectl get pod memhog -n "$NS"
kubectl get pod memhog -n "$NS" -o jsonpath='{.status.containerStatuses[0].state.terminated.reason}{"  exit code "}{.status.containerStatuses[0].state.terminated.exitCode}{"\n"}'
git add k8s/0604 && git commit -m "OB-6041: probes and resources for the api" && git push
```

✅ **Checkpoint:** both `api-…` pods `Burstable`, `50m`, `128Mi` (`api-dbtest` has none: `BestEffort`); `Allocated resources` shows the node's requests as a percentage;
`memhog` ends `OOMKilled` with exit code `137` (128 + signal 9: the kernel killed it; it never printed `allocated`).

---

### 🚀 Step 6 — The Downward API  ·  *stretch*

The API logs `"pod": …` in every line. Hand it its pod name and node name from the cluster itself:

```bash
source ~/codekerdos/labs/0604/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0604/api.yaml"); t = p.read_text()
t = t.replace("""          env:
""", """          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
""", 1)
p.write_text(t)
PY
kubectl apply -f k8s/0604/api.yaml -n "$NS" && kubectl rollout status deployment/api -n "$NS"
kubectl exec -n "$NS" deployment/api -- printenv POD_NAME NODE_NAME
git add k8s/0604/api.yaml && git commit -m "OB-6041: downward API: pod and node name" && git push
```

✅ **Checkpoint:** a pod name `api-…` and a node name `i-0…`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The API Restarts Every Half Minute"  ·  ~15 min

> 🎫 **Incident OB-6043 · from Ravi:** "I added health checks to my copy of the API, like the docs said. Now its pods restart all
> the time, and the restart counter keeps going up. The app logs show nothing wrong."

Create the problem (Ravi's Deployment):

```bash
source ~/codekerdos/labs/0604/env.sh
cat > k8s/0604/api-ravi.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-ravi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-ravi
  template:
    metadata:
      labels:
        app: api-ravi
    spec:
      containers:
        - name: api
          image: $IMG:2.0.0
          ports:
            - name: http
              containerPort: 8080
          livenessProbe:
            httpGet:
              path: /health
              port: http
            periodSeconds: 5
            failureThreshold: 3
EOF
kubectl apply -f k8s/0604/api-ravi.yaml -n "$NS"
sleep 75
kubectl get pods -n "$NS" -l app=api-ravi
```

Investigate:

```bash
source ~/codekerdos/labs/0604/env.sh
kubectl describe pod -n "$NS" -l app=api-ravi | sed -n '/Last State:/,/Restart Count:/p;/Liveness:/p'
kubectl get events -n "$NS" --field-selector involvedObject.kind=Pod --sort-by=.lastTimestamp | grep -i -E 'unhealthy|killing' | tail -3
kubectl logs -n "$NS" deployment/api-ravi --previous | tail -3
```

1. What `RESTARTS` and `Last State` do you see, and what do the events say?
2. The app logged nothing wrong. Why is it being killed?
3. Fix it and prove the restarts stop.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `RESTARTS` climbs by one about every 15–20 s, with longer and longer pauses (`CrashLoopBackOff` between restarts); `Last State:
   Terminated, Reason: Completed, Exit Code: 0` (the kubelet sent SIGTERM and the API shut down cleanly, as it's written to); events: `Liveness probe failed: HTTP probe failed with statuscode: 404` and `Container api failed liveness
   probe, will be restarted`.
2. The probe calls `/health`, but the API's endpoint is **`/healthz`**: every check gets `404`, so after 3 failures (15 s) the kubelet
   kills a perfectly healthy container. The `--previous` logs show it was serving fine, then `SIGTERM received`.
3. Point the probe at the real endpoint, apply, and watch the counter stay still:

```bash
source ~/codekerdos/labs/0604/env.sh
sed -i 's|path: /health$|path: /healthz|' k8s/0604/api-ravi.yaml
kubectl apply -f k8s/0604/api-ravi.yaml -n "$NS"
kubectl rollout status deployment/api-ravi -n "$NS"
sleep 60
kubectl get pods -n "$NS" -l app=api-ravi
git add k8s/0604/api-ravi.yaml && git commit -m "OB-6043: api-ravi liveness probe on /healthz" && git push
```

   The new pod shows `1/1 Running` with `0` restarts after a minute. A wrong liveness probe is worse than none: it turns a healthy
   app into a crashing one. Always test probe paths (`api /healthz`) before you rely on them.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0604/incident.md <<'EOF'
Symptom: <what the pods and events showed>
Cause:   <why a healthy container was killed>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0604/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0604/incident.md <<'EOF'
Symptom: api-ravi restart count kept rising every ~15-20 s, then CrashLoopBackOff (Last State Terminated, Completed, exit code 0); events: "Liveness probe failed: HTTP probe failed with statuscode: 404"
Cause:   the livenessProbe called /health, but the API serves /healthz; every probe returned 404, so after 3 failures the kubelet killed a healthy container
Fix:     changed the probe path to /healthz in api-ravi.yaml and applied it; the new pod is 1/1 Running with 0 restarts after a minute; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0604/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Secrets come from a **secrets manager** (AWS Secrets Manager, Vault) through the **External Secrets Operator** or the Secrets Store
  CSI driver, or are committed only **encrypted** (Sealed Secrets, SOPS). Plain Secret YAML never touches Git.
- **Encryption at rest** for Secrets in etcd is switched on (kops: `spec.encryptionConfig: true` with a key), and RBAC lets almost
  nobody `get` Secrets.
- Config changes roll out automatically (a checksum annotation, or a tool like Reloader), and settings that must never change in
  place are `immutable: true`.
- Every container has **requests** (so the scheduler can plan) and a **memory limit**; many teams skip CPU limits to avoid
  throttling, and namespaces get default limits (`LimitRange`, lab 0611).
- Readiness checks real dependencies; liveness stays **cheap and local** (a broken database shouldn't make every API pod restart).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0604
cat > ~/codekerdos/labs/0604/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0604 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0604/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0604; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0604
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
proxy() { k get --raw "/api/v1/namespaces/$NS/services/api:8080/proxy$1"; }
C() { k get deployment "$1" -n $NS -o json | pj "$2"; }
c_config()  { [ "$(k get cm shop-config -n $NS -o jsonpath='{.data.DISCOUNT_PERCENT}')" = 15 ] && proxy /api/info | grep -q '"discount": 15' && proxy /api/info | grep -q 'Orbit Bazaar Mumbai'; }
c_banner()  { k get cm shop-banner -n $NS -o jsonpath='{.data.banner\.txt}' | grep -q 'NOW ON' && [ "$(C api 'd["spec"]["template"]["spec"]["volumes"][-1]["configMap"]["name"]')" = shop-banner ]; }
c_secret()  { [ "$(k get secret db-credentials -n $NS -o jsonpath='{.data.DB_PASSWORD}' | base64 -d | wc -c)" -ge 24 ] \
              && C api '[e["valueFrom"]["secretKeyRef"]["name"] for e in d["spec"]["template"]["spec"]["containers"][0].get("env",[]) if e["name"]=="DB_PASSWORD"][0]' | grep -qx db-credentials; }
c_nogit()   { ! gh api "repos/$GHUSER/ob-shop-k8s/git/trees/main?recursive=1" --jq '.tree[].path' 2>/dev/null | grep '^k8s/' | while read -r f; do raw "$f"; done | grep -q 'kind: Secret'; }
c_probes()  { [ "$(C api '"%s %s %s" % tuple(d["spec"]["template"]["spec"]["containers"][0][p]["httpGet"]["path"] for p in ("startupProbe","readinessProbe","livenessProbe"))')" = "/healthz /readyz /healthz" ] \
              && [ "$(C api 'd["status"].get("readyReplicas",0)')" -ge 2 ]; }
c_dbtest()  { [ "$(k get pod api-dbtest -n $NS -o jsonpath='{.status.containerStatuses[0].ready} {.status.containerStatuses[0].restartCount}')" = "false 0" ]; }
c_res()     { [ "$(C api 'd["spec"]["template"]["spec"]["containers"][0]["resources"]["limits"]["memory"]')" = 128Mi ] \
              && [ "$(k get pods -n $NS -l app=api -o jsonpath='{.items[0].status.qosClass}')" = Burstable ]; }
c_oom()     { [ "$(k get pod memhog -n $NS -o jsonpath='{.status.containerStatuses[0].state.terminated.reason}')" = OOMKilled ]; }
c_ravi()    { [ "$(C api-ravi 'd["spec"]["template"]["spec"]["containers"][0]["livenessProbe"]["httpGet"]["path"]')" = /healthz ] && [ "$(C api-ravi 'd["status"].get("readyReplicas",0)')" -ge 1 ] \
              && raw k8s/0604/api-ravi.yaml | grep -q 'path: /healthz'; }
c_incident(){ incident "$DIR/incident.md"; }
c_downward(){ C api '[e["valueFrom"]["fieldRef"]["fieldPath"] for e in d["spec"]["template"]["spec"]["containers"][0].get("env",[]) if e.get("valueFrom",{}).get("fieldRef")]' | grep -q 'spec.nodeName'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ConfigMap: discount 15 reaches the API"          "Step 1: apply, then rollout restart" c_config
check 5  core    "Banner ConfigMap mounted as a file"              "Step 2" c_banner
check 10 core    "Secret db-credentials used via secretKeyRef"     "Step 3" c_secret
check 10 core    "No Secret manifest in your repository"           "Step 3: Secrets never go into Git" c_nogit
check 15 core    "Startup, readiness, liveness probes; 2 ready"    "Step 4" c_probes
check 10 core    "api-dbtest: not ready, never restarted"          "Step 4: readiness removes, doesn't restart" c_dbtest
check 10 core    "Requests/limits set; QoS Burstable"              "Step 5" c_res
check 5  core    "memhog was OOMKilled"                            "Step 5" c_oom
check 10 core    "api-ravi probe fixed (/healthz), ready, in Git"  "Fix-it" c_ravi
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Downward API: POD_NAME and NODE_NAME"            "Step 6" c_downward
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0604/verify.sh.tmp ~/codekerdos/labs/0604/verify.sh && chmod +x ~/codekerdos/labs/0604/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0604/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0604/verify.sh
```

| Check | Points |
|---|---|
| ConfigMaps (env and file) | 15 |
| The Secret, and Git kept clean | 20 |
| Probes and the readiness demo | 25 |
| Resources and OOMKilled | 15 |
| Fix-it: `api-ravi` | 10 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0604/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0604`
3. The link to `k8s/0604/api.yaml` in your repository (it shows Secret **references**, no values)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `api /api/info`: `Error from server (ServiceUnavailable): no endpoints available for service "api"` | No ready api pod yet (or the Deployment isn't created) | `kubectl get pods -n ob-0604`; wait for `1/1` |
| `CreateContainerConfigError` | The pod refers to a ConfigMap, Secret or key that doesn't exist | `kubectl describe pod`: `secret "db-credentials" not found` → create it (Step 3) |
| The banner file never changes | Mounted with `subPath`, or the kubelet's sync hasn't run yet | Wait up to 90 s; `subPath` mounts never update |
| `secrets "db-credentials" already exists` | Step 3 ran before | Fine. To rotate: `kubectl delete secret db-credentials -n ob-0604` and create it again, then `rollout restart` |
| `memhog` shows `Completed` | The limit wasn't applied | `kubectl get pod memhog -n ob-0604 -o yaml \| grep -A3 limits` |
| `kubectl top pods`: `metrics not available yet` | Pods are new; metrics-server samples every 15 s or so | Wait a minute |
| `kubectl diff` prints a change after Step 2 | The Python edit didn't match (a spacing difference) | Compare the file with the live object; edit with `vim` to add the `volumeMounts` and `volumes` blocks |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**, then:

```bash
kubectl delete namespace ob-0604
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **ConfigMaps** hold settings and files; **Secrets** hold sensitive values. Both reach pods as env vars (read at start) or files
  (refreshed live).
- Base64 is **not** encryption: protect Secrets with access rules and encryption at rest, and keep them out of Git.
- **Readiness** failing → out of the Service, no restart. **Liveness** failing → restart. **Startup** protects slow starters.
- **Requests** decide where a pod fits; **limits** cap it: CPU is throttled, memory over the limit is `OOMKilled` (exit 137).
- A wrong probe can be worse than none: test the endpoints it calls.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- External Secrets Operator, Sealed Secrets, the Secrets Store CSI driver
- Encryption at rest configuration for etcd
- Immutable ConfigMaps and Secrets, projected volumes
- Exec and gRPC probes, and `terminationGracePeriodSeconds` / `preStop` hooks

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Configure liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Resource management for pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Pod QoS classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0605 — Deployment Strategies](../session-33-deployment-strategies/0605-deployment-strategies.md)

# Answer Key — Assignment Phase 6: Design Kubernetes Manifests and Deploy Them on Killercoda

> 🔒 Trainer and grader use only. `check.sh` gives the automatic 70 points; this key covers the expected design, the 30
> trainer-marked points, common mistakes, and a **reference solution** you can publish in a minute to demonstrate or compare.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## The expected design

| Requirement | What a strong answer does |
|---|---|
| K1 · namespace | `deals` with `pod-security.kubernetes.io/enforce: restricted` (plus `enforce-version: latest`) and the `part-of` label |
| K2 · settings | `deals-config` with the three keys as strings (`"30"`, not `30`), loaded with `envFrom` |
| K3 · token | `kubectl create secret generic deals-secret` on Killercoda; `secretKeyRef` in the API; no Secret YAML anywhere, explained in section 4 with a rotation procedure |
| K4 · API | 3 replicas, `maxSurge: 1` + `maxUnavailable: 0`, `/readyz` readiness and `/healthz` liveness, CPU+memory requests, a memory limit, restricted securityContext with `readOnlyRootFilesystem: true` |
| K5 · internal API | ClusterIP Service `deals-api`, port 8080, selector on name + component |
| K6 · storefront | 2 nginx-unprivileged replicas, ConfigMap generated with `--from-file` (not hand-written), `subPath` mounts, `emptyDir` at `/tmp`, uid 101 |
| K7 · NodePort | `nodePort: 30080` → `targetPort` 8080 |
| K8 · policies | `podSelector: {}` default-deny Ingress; web open on 8080; api only from `component: web` and `component: report` |
| K9 · availability | PDB `maxUnavailable: 1` on the API; HPA `autoscaling/v2`, 3–6, CPU 60 % |
| K10 · report | CronJob `*/5 * * * *`, busybox, restricted, `component: report` label (so the API policy admits it), `concurrencyPolicy: Forbid` |
| K11 · labels | name + part-of on every object; component on every pod template (including the CronJob's job template) |
| K12 · design | All 8 sections, a mermaid flowchart that matches the manifests, an object table mapping to K1–K12 |

A learner who adds a Gateway or Ingress **in addition** to the NodePort can get full marks if K7 still holds and section 8 explains
why. A learner who replaces the NodePort fails K7's check line and loses those points: the brief asks for the NodePort.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 trainer points

| Area | Full marks | Typical deductions |
|---|---|---|
| Design reasoning (15) | Every object and key setting tied to a K-number; honest trade-offs (NodePort on every node, no TLS, no database, the payment service is fake, one cluster) with next steps | −5 generic text ("Kubernetes is scalable"); −4 no trade-offs; −3 the object table misses objects or K-numbers |
| Security thinking (10) | Each securityContext setting with what it prevents; the Secret's lifecycle (who creates it, where it lives, rotation, why not Git); what each policy allows **and** blocks; the note that enforcement depends on the network plugin | −4 "restricted is secure" without the settings; −3 no rotation; −3 policies described without what they block |
| Clarity (5) | The flowchart matches the manifests; section 7 is an exact, ordered command list that works on a fresh playground | −2 diagram contradicts the YAML (e.g. a database that doesn't exist); −2 section 7 says "apply the files" without commands |

**Fast grading:** open `DESIGN.md` section 2 and `manifests/40-*.yaml` side by side; every arrow in the flowchart should be allowed
by a policy, and nothing else.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common mistakes (and the `check.sh` line that catches them)

| Mistake | Caught by |
|---|---|
| Namespace without the `enforce` label, or `enforce: baseline` | *K1 namespace deals: restricted, part-of label* |
| `DISCOUNT_PERCENT: 30` unquoted (`kubectl apply` refuses: ConfigMap data must be strings) | *K2* (nothing applies) |
| `deals-secret.yaml` committed, or the token in `deals-config` | *Repository: 5+ manifests, no Secret manifest*, *K3* |
| `env: PAYMENT_TOKEN: value: …` instead of `secretKeyRef` | *K3 deals-secret exists, used via secretKeyRef* |
| `maxUnavailable: 25%` (the default), or `replicas` missing | *K4 deals-api: 3 ready, 3.0.0, rollout, probes, limits, read-only* |
| Image `ghcr.io/MyName/…` (uppercase) or tag `latest` | *K4* (pods `InvalidImageName` / wrong tag) |
| Pods rejected by Pod Security (`FailedCreate` on the ReplicaSet) | *K4*, *K6* (0 ready) |
| nginx read-only without `/tmp` (`mkdir() "/tmp/client_temp" failed`) | *K6 deals-web: 2 ready, nginx 1.30, proxy to deals-api* |
| `default.conf` proxying to `api:8080` (copied from the labs) | *K6*, *Storefront and API answer through NodePort 30080* |
| Report pods without `component: report` (the API policy blocks them on enforcing playgrounds; K11 fails everywhere) | *K10*, *K11* |
| `DESIGN.md` with `<…>` lines left or headings renamed | *K12 DESIGN.md: 8 sections, 600+ words, flowchart* |
| `killercoda-result.txt` missing or edited | Compare its proof code with the screenshot; ask for a rerun if they differ |

> 💡 Killercoda's network plugin may not enforce NetworkPolicies. That's why the core *K8* line only checks the objects, and the
> enforcement test is stretch S1. Don't deduct for a ❌ on S1 if the learner's policies are correct.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference solution

Run on your laptop **after** the assignment's Start-here block (in your own trainer account). It writes the reference manifests and
`DESIGN.md` into `kirana-deals-k8s`, generates the web ConfigMap exactly as the brief says, puts your image name in, and pushes. Then
deploy it on Killercoda with Part 3's commands. Expected: **70/70** core, S1 ✅ where the playground enforces policies.

<details>
<summary>🔑 <b>Click to view</b> — <code>build-reference.sh</code> (trainer only)</summary>

````bash
cd ~/codekerdos/labs/assignment-p6 2>/dev/null || { echo "Run the assignment's Start-here block first"; exit 1; }
R="$HOME/codekerdos/labs/assignment-p6/kirana-deals-k8s"
[ -d "$R/.git" ] && [ -f "$R/web/index.html" ] || { echo "kirana-deals-k8s missing: run the Start-here block first"; exit 1; }
OWNER=$(gh api user --jq .login | tr '[:upper:]' '[:lower:]'); echo "Image owner: $OWNER"
mkdir -p "$R/manifests"
cat > "$R/manifests/00-namespace.yaml" <<'REF_00'
apiVersion: v1
kind: Namespace
metadata:
  name: deals
  labels:
    app.kubernetes.io/part-of: kirana-deals
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
REF_00
cat > "$R/manifests/10-config.yaml" <<'REF_10'
apiVersion: v1
kind: ConfigMap
metadata:
  name: deals-config
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
data:
  SHOP_NAME: "Kirana Deals"
  DISCOUNT_PERCENT: "30"
  PAYMENT_URL: "http://payments.kirana.internal:9000"
REF_10
cat > "$R/manifests/20-api.yaml" <<'REF_20'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deals-api
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
    app.kubernetes.io/component: api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: deals
      app.kubernetes.io/component: api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: deals
        app.kubernetes.io/part-of: kirana-deals
        app.kubernetes.io/component: api
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: ghcr.io/GHUSER/ob-shop-api:3.0.0
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: deals-config
          env:
            - name: PAYMENT_TOKEN
              valueFrom:
                secretKeyRef:
                  name: deals-secret
                  key: PAYMENT_TOKEN
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: deals-api
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: deals
    app.kubernetes.io/component: api
  ports:
    - name: http
      port: 8080
      targetPort: http
REF_20
cat > "$R/manifests/30-web.yaml" <<'REF_30'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deals-web
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
    app.kubernetes.io/component: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: deals
      app.kubernetes.io/component: web
  template:
    metadata:
      labels:
        app.kubernetes.io/name: deals
        app.kubernetes.io/part-of: kirana-deals
        app.kubernetes.io/component: web
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        runAsGroup: 101
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:1.30-alpine
          ports:
            - name: http
              containerPort: 8080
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
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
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
            name: deals-web
---
apiVersion: v1
kind: Service
metadata:
  name: deals-web
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: deals
    app.kubernetes.io/component: web
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080
REF_30
cat > "$R/manifests/40-policies.yaml" <<'REF_40'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-from-anywhere
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: web
  policyTypes: ["Ingress"]
  ingress:
    - ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-web-and-report
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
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
        - podSelector:
            matchLabels:
              app.kubernetes.io/component: report
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: deals-api
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: deals
      app.kubernetes.io/component: api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: deals-api
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: deals-api
  minReplicas: 3
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
REF_40
cat > "$R/manifests/50-report.yaml" <<'REF_50'
apiVersion: batch/v1
kind: CronJob
metadata:
  name: deals-report
  namespace: deals
  labels:
    app.kubernetes.io/name: deals
    app.kubernetes.io/part-of: kirana-deals
spec:
  schedule: "*/5 * * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 1
      template:
        metadata:
          labels:
            app.kubernetes.io/name: deals
            app.kubernetes.io/component: report
        spec:
          restartPolicy: Never
          automountServiceAccountToken: false
          securityContext:
            runAsNonRoot: true
            runAsUser: 65534
            seccompProfile:
              type: RuntimeDefault
          containers:
            - name: report
              image: busybox:1.37
              command: ["sh", "-c", "wget -qO- -T 5 http://deals-api:8080/api/products && echo && echo report-ok"]
              resources:
                requests:
                  cpu: 10m
                  memory: 16Mi
                limits:
                  memory: 32Mi
              securityContext:
                allowPrivilegeEscalation: false
                readOnlyRootFilesystem: true
                capabilities:
                  drop: ["ALL"]
REF_50
cat > "$R/DESIGN.md" <<'REF_DESIGN'
# Kirana Deals on Kubernetes — Design

> Assignment Phase 6. Reference answer (trainer copy).

## 1. Context and requirements
Kirana Express wants a "deals of the day" storefront that runs on any Kubernetes cluster, so their own platform team can deploy it
without us. The app has two tiers: an nginx storefront and the Orbit Bazaar API (version 3.0.0), which applies a discount and needs a
payment endpoint and token. The requirements are: a restricted, labelled namespace (K1); settings in a ConfigMap (K2); the payment
token in a Secret that never touches Git (K3); a three-replica API with zero-downtime rollouts, probes, resources and a read-only
container (K4); an internal-only API Service (K5); a two-replica read-only storefront serving our files (K6); a NodePort for the
storefront (K7); default-deny networking with two allow rules (K8); a PDB and an HPA (K9); a report every five minutes (K10);
consistent labels (K11); and this document (K12).

## 2. Architecture
```mermaid
flowchart LR
  user[Browser] -->|NodePort 30080| svcweb[Service deals-web]
  svcweb --> web[Deployment deals-web x2]
  web -->|/api/ proxy| svcapi[Service deals-api ClusterIP 8080]
  report[CronJob deals-report] --> svcapi
  svcapi --> api[Deployment deals-api x3, HPA 3-6, PDB]
  cfg[ConfigMap deals-config] -.env.-> api
  sec[Secret deals-secret] -.PAYMENT_TOKEN.-> api
  webcfg[ConfigMap deals-web] -.files.-> web
```
Traffic enters only through the storefront's NodePort. nginx serves the page and proxies `/api/` to the API's ClusterIP Service.
The report CronJob is the only other client of the API. NetworkPolicies enforce exactly these arrows: everything else is denied.

## 3. Objects
| Object | Kind | Why it exists | Requirement |
|---|---|---|---|
| deals | Namespace | Isolation; enforces the restricted Pod Security Standard | K1 |
| deals-config | ConfigMap | Shop name, discount, payment URL as environment variables | K2 |
| deals-secret | Secret (created with kubectl) | The payment token, never in Git | K3 |
| deals-web | ConfigMap | `index.html` and `default.conf` for nginx, generated from `web/` | K6 |
| deals-api | Deployment | Three API pods, rolling update with `maxUnavailable: 0` | K4 |
| deals-api | Service (ClusterIP) | Stable internal name for the API, port 8080 | K5 |
| deals-web | Deployment | Two nginx pods serving the storefront | K6 |
| deals-web | Service (NodePort 30080) | Reaches the storefront from outside the cluster | K7 |
| default-deny-ingress | NetworkPolicy | Nothing may connect to any pod unless allowed | K8 |
| web-from-anywhere | NetworkPolicy | Anyone may reach the storefront on 8080 | K8 |
| api-from-web-and-report | NetworkPolicy | Only web and report pods may reach the API on 8080 | K8 |
| deals-api | PodDisruptionBudget | At most one API pod down during drains | K9 |
| deals-api | HorizontalPodAutoscaler | 3–6 replicas at 60 % CPU | K9 |
| deals-report | CronJob | Fetches the product list every five minutes | K10 |

Every object carries `app.kubernetes.io/name: deals` and `app.kubernetes.io/part-of: kirana-deals`; every pod also carries
`app.kubernetes.io/component` (`api`, `web` or `report`), which the Services, policies, PDB and HPA select on (K11).

## 4. Configuration and Secrets
`deals-config` holds the three non-secret settings and is loaded with `envFrom`, so adding a setting needs no Deployment change. The
storefront's files live in `deals-web`, generated with `kubectl create configmap --from-file … --dry-run=client` so the HTML is never
hand-escaped into YAML; nginx mounts the two keys with `subPath`. The payment token is created on the cluster with
`kubectl create secret generic deals-secret --from-literal=PAYMENT_TOKEN=…` and reaches the API through `secretKeyRef`. It lives only
in the cluster (etcd), so it can't leak through the repository, forks or CI logs. To rotate it: create the new token at the payment
provider, `kubectl create secret … --dry-run=client -o yaml | kubectl apply -f -`, then `kubectl rollout restart deployment/deals-api`
(environment variables are read only at start), then revoke the old token. In production the Secret would come from a secrets
manager instead of a person's terminal.

## 5. Health, scaling and availability
The API's readiness probe calls `/readyz` every 5 seconds: a pod that isn't ready is removed from the Service's endpoints, so nobody
is sent to it while it starts or stops. The liveness probe calls `/healthz` every 10 seconds and restarts a hung container. nginx has
a readiness probe on `/`. Each container requests CPU and memory (so the scheduler can place it and the HPA can compute utilization)
and has a memory limit (so a leak kills one container, not the node). The API rolls out with `maxSurge: 1, maxUnavailable: 0`: a new
pod must be ready before an old one goes, so capacity never drops below three. The PDB allows one API pod to be evicted at a time
during node maintenance. The HPA keeps between three and six pods at 60 % of requested CPU; three is the floor because the client
asked for three.

## 6. Security
The namespace enforces the restricted standard, so a pod that isn't hardened is rejected at admission. Each pod sets
`runAsNonRoot: true` with a fixed user (10001 for the API, 101 for nginx, 65534 for the report), so a container escape doesn't start as
root. `allowPrivilegeEscalation: false` blocks setuid tricks, `capabilities: drop: ["ALL"]` removes kernel privileges, and the
`RuntimeDefault` seccomp profile blocks rare, dangerous system calls. `readOnlyRootFilesystem: true` stops an attacker from writing
tools into the container; nginx gets a writable `emptyDir` at `/tmp` only. `automountServiceAccountToken: false` keeps Kubernetes API
credentials out of pods that never call the API. The policies: default-deny blocks all incoming traffic in the namespace;
web-from-anywhere opens port 8080 on the storefront; api-from-web-and-report lets only web and report pods reach the API. A pod
without those labels, or any pod in another namespace, can't call the API. Policies only work where the network plugin enforces
them, which I test with an unlabelled pod (stretch S1).

## 7. Deploying it
On a fresh cluster (Killercoda), from a clone of this repository:

```bash
kubectl apply -f manifests/00-namespace.yaml
kubectl create secret generic deals-secret -n deals --from-literal=PAYMENT_TOKEN="$(openssl rand -hex 16)"
kubectl apply -f manifests/ --dry-run=server
kubectl apply -f manifests/
kubectl wait deployment --all -n deals --for=condition=Available --timeout=180s
curl -s localhost:30080/api/info
kubectl create job deals-report-now -n deals --from=cronjob/deals-report
kubectl logs -n deals job/deals-report-now
```

Success looks like: three `deals-api` and two `deals-web` pods ready, `/api/info` showing `Kirana Deals`, discount 30 and version
3.0.0, and the report job printing the products and `report-ok`.

## 8. Production gaps and next steps
- A Gateway (Traefik and an HTTPRoute) with TLS from cert-manager instead of a NodePort on every node.
- The token from AWS Secrets Manager through External Secrets, rotated automatically.
- A Helm chart (stretch S2) deployed by GitOps (Argo CD), with per-environment values.
- Monitoring and alerts on error rate and latency, and the report's result sent somewhere people see it.
- Nodes in several zones with topology spread, and a real payment service with its own NetworkPolicy egress rules.
- Image signing and an admission policy that only allows our registry.
REF_DESIGN
cd "$R"
sed -i "s#ghcr.io/GHUSER/#ghcr.io/$OWNER/#" manifests/20-api.yaml
kubectl create configmap deals-web -n deals --from-file=web/index.html --from-file=web/default.conf --dry-run=client -o yaml \
  | kubectl label --local -f - app.kubernetes.io/name=deals app.kubernetes.io/part-of=kirana-deals -o yaml > manifests/15-web-config.yaml
grep -q 'name: deals-web' manifests/15-web-config.yaml || { echo "✖ 15-web-config.yaml not generated (is kubectl installed?)"; exit 1; }
grep -n 'image:' manifests/*.yaml
git add manifests DESIGN.md && git commit -qm "Reference solution" && git push -q && echo "✔ pushed: https://github.com/$OWNER/kirana-deals-k8s"
````

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Stretch S2: what a good chart looks like

`charts/deals/` with `Chart.yaml` (`name: deals`), values for the image, replicas, discount and HPA bounds, templates that render the
same 13 objects (no Secret: the chart references `deals-secret` by name), and `helm lint` clean. Installed on Killercoda with:

```bash
helm upgrade --install deals charts/deals -n deals --wait
```

Award the 10 stretch points only when `check.sh` shows the release **and** the core lines are still green (the chart must produce the
same result as the manifests). Don't award points for a chart that embeds the token in `values.yaml`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the review

1. Which of your objects would change if Kirana moved from Killercoda to EKS tomorrow? (Expected: almost none; the NodePort becomes a
   Gateway route, the Secret comes from a secrets manager.)
2. Why does the report CronJob need a `component` label for the network to work?
3. What exactly happens to traffic during `kubectl rollout restart deployment/deals-api` with your strategy?
4. How would someone notice that the report has been failing for a day?

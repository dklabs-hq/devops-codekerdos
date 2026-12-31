# Session Notes — Session 34: Ingress with Traefik, and Gateway API

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 34 of 40 (6 of 12 in the Kubernetes track) | [0606](0606-ingress-gateway-api.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

One **ingress controller** (Traefik, installed with Helm) behind **one** load balancer routes requests to many Services by host and
path: classic **Ingress** objects, or **Gateway API**'s GatewayClass → Gateway → HTTPRoute, which adds exact traffic weights and header
matching, and reports whether each route really works in its **status**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 33 recap; one load balancer per Service doesn't scale; the ingress-nginx retirement |
| 0:10–0:20 | Step 1: Helm 4, checksum-verified |
| 0:20–0:45 | Step 2: Gateway API CRDs v1.7.1, Traefik 43.4.0 with your values (Ingress + Gateway, NLB for your IP) |
| 0:45–1:00 | Step 3: an Ingress by path and by host |
| 1:00–1:25 | Steps 4–5: an HTTPRoute canary at 90/10, promoted; who owns GatewayClass, Gateway, HTTPRoute |
| 1:25–1:45 | Fix-it: a route that never attaches (`NoMatchingParent`) |
| 1:45–2:00 | 🚀 header routing; `verify.sh`; delete the namespace, **keep Traefik** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Ingress controller** | A proxy in the cluster that applies routing rules | Traefik; ingress-nginx is retired (March 2026) |
| **Ingress** | host + path → Service | `ingressClassName: traefik` |
| **Gateway API** | Official successor to Ingress, installed as CRDs | Portable across controllers |
| **GatewayClass** | A kind of gateway (which controller) | Infrastructure owns it |
| **Gateway** | An entry point: listeners (port, protocol, TLS), who may attach | Platform team owns it |
| **HTTPRoute** | Matches (host, path, header) → backends with **weights** | App team owns it |
| **Route status** | `Accepted`, `ResolvedRefs` conditions | `kubectl apply` only validates YAML |
| **Helm release** | A chart installed with your values | `helm upgrade --install … --version X -f values.yaml` |

![Ingress and Gateway API](images/0606-ingress-gateway.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl apply --server-side -f …/v1.7.1/standard-install.yaml` | Install the Gateway API CRDs |
| `helm repo add traefik https://traefik.github.io/charts` · `helm repo update traefik` | Add and refresh the chart repository |
| `helm upgrade --install traefik traefik/traefik --version 43.4.0 -n traefik --create-namespace -f platform/traefik-values.yaml --wait` | Install or upgrade Traefik |
| `kubectl get ingressclass,gatewayclass` · `kubectl get gateway -n traefik` | The classes and the Gateway |
| `kubectl get httproute <r> -o jsonpath='{.status.parents[0].conditions}'` | Did the route attach? |
| `curl -H "Host: api.orbitbazaar.test" http://$LB/…` | Test a host rule without DNS |
| `versions <host> <n>` (lab helper) | Count answers by version through the gateway |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Installing Traefik before the Gateway API CRDs | `no matches for kind "Gateway"` | CRDs first |
| Gateway without `namespacePolicy: from: All` | Routes in other namespaces: `NotAllowedByListeners` | Decide which namespaces may attach |
| Wrong `sectionName` or Gateway name | `NoMatchingParent`, Traefik's 404 | Read the route's status |
| Trusting `created` from `kubectl apply` | A route that never works | Status conditions, then a real request |
| New installs of ingress-nginx | No more security fixes | Traefik or another maintained controller; Gateway API |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- HTTPS listeners with cert-manager certificates; DNS from external-dns; WAF and rate limits at the edge.
- The ingress tier runs ≥ 2 replicas with a PDB (lab 0611 does this for Traefik).
- New platforms start on Gateway API; `ingress2gateway` helps migrate Ingresses.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Ingress to HTTPRoute

```bash
kubectl get ingress shop -n ob-0606 -o yaml | grep -vE 'uid|resourceVersion|creationTimestamp|generation|managedFields' > /tmp/ingress.yaml
```

```text
Convert this Kubernetes Ingress into Gateway API v1 HTTPRoute objects attached to the Gateway "traefik-gateway" in namespace "traefik", listener "web". Keep the same hosts, paths and backends.
```

**Prove it:** apply the result with `--dry-run=server`, then for real in `ob-0606`, and read its status conditions; test each host and
path with `curl -H Host:`. Typical AI errors: `apiVersion: gateway.networking.k8s.io/v1beta1` for HTTPRoute (fine but old), a missing
`namespace` in `parentRefs` (the route then looks for the Gateway in its own namespace), or `pathType` copied from Ingress (HTTPRoute uses
`path.type: PathPrefix`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What's the difference between a LoadBalancer Service and an Ingress?
2. What is an ingress controller, and why did teams have to migrate away from ingress-nginx?
3. Explain GatewayClass, Gateway and HTTPRoute, and who owns each.
4. How would you send 10 % of traffic to a new version with Gateway API?
5. A route was applied but requests get 404. How do you troubleshoot?
6. How do you install and upgrade a cluster add-on reproducibly?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Gateway API](https://gateway-api.sigs.k8s.io/) · [Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Traefik Kubernetes Gateway provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 35 — **Helm**: package the shop as a chart, values per environment, upgrades and rollbacks.

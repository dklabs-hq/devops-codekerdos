# Session Notes — Session 42: Mini Project 5B and the Phase 6 Assignment

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 42 of 42 (14 of 14 in the Kubernetes track) | [0617 · Mini Project 5B](0617-mini-project-5b-shop-on-kubernetes.md) · [Assignment](assignment-phase-6-k8s-manifests.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Everything from the track becomes **one Helm release**: a multi-tier shop (web → api → PostgreSQL) in a **restricted** namespace,
configured by values in Git and a Secret that exists only in the cluster, isolated by NetworkPolicies, scaling with an HPA and
surviving drains with PDBs; then you **delete the cluster**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (3 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 39 recap; the launch ticket and requirements R1–R9 |
| 0:10–0:20 | Part A: namespace `shop` (restricted) and the `db-credentials` Secret |
| 0:20–0:55 | Part B: grow the chart to 1.0.0: db StatefulSet, HPA, PDBs, NetworkPolicies, security helpers; `lint`, `template` |
| 0:55–1:10 | Part C: launch, the storefront in the browser, commit |
| 1:10–1:20 | Part D: data survives the database pod |
| 1:20–1:40 | Part E: a rush through the front door scales the API; a drain keeps the shop up |
| 1:40–2:00 | Part F: Fix-it: NetworkPolicy outage, diagnosed with `helm get manifest` and fixed in the chart |
| 2:00–2:15 | Part G: `mp5b-report.md`; `verify.sh` |
| 2:15–2:35 | The assignment brief: Kirana Deals K1–K12, the Killercoda session, `check.sh` |
| 2:35–3:00 | Part H: delete the cluster and the state store; check nothing is left in AWS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | Where you used it | Remember |
|---|---|---|
| **Multi-tier on Kubernetes** | web Deployment → api Deployment → db StatefulSet, each with a Service | Each tier scales and fails separately |
| **Chart as the product** | `ob-shop` 1.0.0: one release, one history | Upgrades and rollbacks for the whole app |
| **Secrets outside the chart** | `db.existingSecret: db-credentials` | Values in Git, passwords in the cluster |
| **Defence in depth** | PSA restricted + securityContext + NetworkPolicies + RBAC | One mistake doesn't open everything |
| **HPA owns replicas** | No `replicas:` in the api Deployment when autoscaling is on | Otherwise every upgrade resets the count |
| **PDB + spread + 2 replicas** | Drain with (nearly) no failed requests | The single database is the weak spot |
| **Allow-list networking** | traefik → web → api → db | A wrong label = silent outage, no error anywhere |
| **Diff the revisions** | `helm get manifest --revision N` | "Nothing changed" is rarely true |
| **Clean up** | `kops delete cluster`, empty and delete the state store | Credits are money |

![Mini Project 5B](images/0617-mini-project-5b.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl create secret generic db-credentials --from-literal=…` | The password, only in the cluster |
| `helm lint charts/ob-shop -f charts/values-shop.yaml` · `helm template …` | Check before installing |
| `helm upgrade --install shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure` | Launch or upgrade |
| `helm history shop -n shop` · `helm get manifest shop -n shop --revision N` | What changed between revisions |
| `kubectl get pods,pvc,hpa,pdb,networkpolicy,httproute -n shop` | The whole release at a glance |
| `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` | Prove it survives |
| `kops delete cluster --yes` | The end of the track |
| `kubectl apply -f k8s/` · `bash check.sh` (Killercoda) | Deploy and check the assignment |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| The DB password in `values-shop.yaml` | It's in Git forever | `existingSecret`, created with `kubectl` |
| A NetworkPolicy selecting the wrong component | 503s, all pods Running, no errors | Diff revisions; test each allowed path |
| `helm rollback` as the fix | The cluster is fixed, the chart in Git is still broken | Fix the template, `helm upgrade`, commit |
| Load generator inside `shop` | Blocked by your own policies | Come in through Traefik |
| Assignment Secret in the repository | Fails K3, and leaks | `kubectl create secret` on Killercoda |
| Leaving the cluster running after the track | Credits gone | Part H, then check EC2, EBS, ELB, S3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- A managed database (RDS Multi-AZ) instead of one PostgreSQL pod; Secrets from AWS Secrets Manager via External Secrets.
- GitOps (Argo CD) deploying the chart from Git; signed charts and images; policy checks in CI.
- Three control-plane nodes, nodes in three zones, TLS on the Gateway with cert-manager, observability (Phase 8).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Review Your Chart Before Launch

```bash
helm template shop charts/ob-shop -f charts/values-shop.yaml > /tmp/shop-rendered.yaml
grep -c '^kind:' /tmp/shop-rendered.yaml
```

```text
Review these rendered Kubernetes manifests for a launch: security (restricted Pod Security), availability (replicas, PDBs, spread, probes), NetworkPolicies (is traffic limited to traefik → web → api → db?) and anything that would break an upgrade. List concrete problems with the object name.
```

(Paste `/tmp/shop-rendered.yaml`: it contains no Secret values because the chart only references `db-credentials`. Check with
`grep -n 'kind: Secret' /tmp/shop-rendered.yaml` before you paste.)

**Prove it:** for each problem, find the line, and test it (`kubectl auth can-i`, a `wget` from a pod that should be blocked, a
`helm upgrade --dry-run=server`). Typical AI errors: "add a Secret with the password to the chart", flagging the missing `replicas:` on
the HPA-managed Deployment, or suggesting `privileged` for PostgreSQL.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through deploying a three-tier application on Kubernetes. Which object for each tier, and why?
2. How do you keep database passwords out of Git when you deploy with Helm?
3. How would you restrict traffic so only the frontend can reach the API, and only the API the database?
4. Your storefront shows no products, all pods are Running, and "nothing changed". How do you investigate?
5. What makes this setup not yet production-ready?
6. How did you prove the app survives a node being drained?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Helm chart best practices](https://helm.sh/docs/chart_best_practices/) · [Kubernetes: configuration best practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) · [kOps: delete cluster](https://kops.sigs.k8s.io/cli/kops_delete_cluster/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**End of Phase 6.** Next: Phase 7.

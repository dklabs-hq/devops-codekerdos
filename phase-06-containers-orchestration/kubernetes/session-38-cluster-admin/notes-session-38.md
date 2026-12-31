# Session Notes — Session 38: Cluster Administration and Production

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 38 of 40 (10 of 12 in the Kubernetes track) | [0611](0611-cluster-admin-upgrade.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Running a cluster means **upgrading** it one minor version at a time (control plane first: `kops upgrade` + `kops reconcile`), taking
nodes out with **cordon → drain → uncordon** while **PodDisruptionBudgets** keep apps up, knowing where the **etcd backups** are,
and giving teams **quotas** and **default limits**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (3 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 37 recap; the Kubernetes release cycle and version skew |
| 0:10–0:30 | Step 1: a PDB for the API; Traefik made highly available (2 pods, spread, PDB) |
| 0:30–0:45 | Step 2: the etcd backups in the state store; how a restore works |
| 0:45–1:05 | Step 3: cordon, drain, uncordon by hand |
| 1:05–1:50 | Step 4: start the probe, `kops upgrade cluster`, `kops reconcile cluster --yes`; watch the roll; Steps 5–6 meanwhile |
| 1:50–2:10 | Validate the upgrade; read `probe.log` |
| 2:10–2:30 | Steps 5–6: quota, LimitRange, the production readiness check |
| 2:30–2:50 | Fix-it: a drain blocked by a PDB |
| 2:50–3:00 | `verify.sh`; delete the namespace, keep the cluster |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Version skew** | One minor at a time; control plane first; kubelets may lag up to 3 minors; kubectl ±1 | 1.36 → 1.37, never 1.36 → 1.38 |
| `kops upgrade cluster --kubernetes-version X --yes` | Writes the new version into the spec | Nothing changes in AWS yet |
| `kops reconcile cluster --yes` | Updates the cloud, rolls control plane then nodes | kops's way for minor upgrades since 1.31 |
| **cordon / drain / uncordon** | No new pods / evict pods / back in service | `drain --ignore-daemonsets --delete-emptydir-data` |
| **PodDisruptionBudget** | Max voluntary disruptions for matching pods | `minAvailable` = replicas blocks everything |
| **Voluntary vs involuntary** | Drains and upgrades vs crashes | PDBs only cover voluntary ones |
| **etcd backups** | etcd-manager, hourly, to `backups/etcd/` in the state store | Restore rewinds the whole cluster |
| **ResourceQuota** | A namespace's total (CPU, memory, pods, LoadBalancers) | Requires requests on every pod |
| **LimitRange** | Per-container defaults and maximums | Fills in forgotten requests and limits |

![Cluster administration](images/0611-cluster-admin.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kops upgrade cluster --kubernetes-version 1.37.4 [--yes]` | Preview / write the version |
| `kops reconcile cluster [--yes]` | Preview / apply and roll |
| `kops validate cluster --wait 15m` | Wait for health |
| `kubectl cordon / drain / uncordon <node>` | Node maintenance |
| `kubectl get pdb -A` | Budgets and `ALLOWED DISRUPTIONS` |
| `aws s3 ls $KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/etcd/main/` | etcd backups |
| `kubectl describe resourcequota` · `kubectl get limitrange -o yaml` | Usage vs limits · defaults |
| `kubectl get --raw='/readyz?verbose'` | API server health checks |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Skipping minor versions | Unsupported, can break the cluster | One minor at a time |
| Single-replica apps or ingress | Downtime when their node is drained | ≥ 2 replicas, spread, PDB |
| PDB with `minAvailable` = replicas | Drains and upgrades stall | `maxUnavailable: 1`, or more replicas |
| Forgetting `uncordon` | The node stays out of service | `kubectl get nodes` after maintenance |
| Never testing restores | Backups you can't use | Restore drills into a scratch cluster |
| Quota without a LimitRange | Pods without requests are rejected | Add default requests |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Three control-plane nodes in three zones (no API outage during upgrades); staging upgraded first; deprecated APIs found with
  `pluto`/`kubent` before upgrading.
- Nodes replaced regularly for OS patches (rolling updates, Karpenter expiry); never patched by hand.
- Namespace templates (quota, LimitRange, RBAC, default NetworkPolicies) applied by GitOps.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Upgrade Checklist

```text
I'm upgrading a kops-managed Kubernetes cluster on AWS from 1.36 to 1.37 (one control-plane node, two workers, Traefik, apps with PDBs). Write a pre-upgrade checklist, the upgrade commands in order, and a post-upgrade checklist.
```

**Prove it:** compare with Step 4 (`kops upgrade` + `kops reconcile`) and the version-skew policy; check every command exists with
`kops <command> --help`. Typical AI errors: `kops rolling-update` alone for a minor upgrade (kops now wants `reconcile`), upgrading nodes
before the control plane, or `kubeadm upgrade` commands that don't apply to kops.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you upgrade a Kubernetes cluster safely? What are the version-skew rules?
2. What does `kubectl drain` do, and what can make it hang?
3. What's a PodDisruptionBudget, and what doesn't it protect against?
4. How do you back up a cluster? What does an etcd restore give you, and what doesn't it?
5. ResourceQuota vs LimitRange?
6. Your cluster has one control-plane node. What happens to running apps while it's replaced?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Version skew policy](https://kubernetes.io/releases/version-skew-policy/) · [kOps updates and upgrades](https://kops.sigs.k8s.io/operations/updates_and_upgrades/)
- [Safely drain a node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) · [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 39 — **AI Insight: AIOps**, anomaly detection in Kubernetes logs.

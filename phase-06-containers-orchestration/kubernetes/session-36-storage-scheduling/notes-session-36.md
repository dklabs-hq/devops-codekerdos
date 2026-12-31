# Session Notes — Session 36: Storage and Scheduling

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 36 of 40 (8 of 12 in the Kubernetes track) | [0608](0608-storage-statefulsets.md) · [0609](0609-scheduling-autoscaling.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

**PersistentVolumeClaims** give pods storage that outlives them (encrypted EBS volumes through the CSI driver), **StatefulSets** give
databases stable names and their own volumes; the **scheduler** places pods by requests, labels, affinity, spread and **taints**, and
the **HPA** changes how many pods there are.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (3 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 35 recap; stateless vs stateful |
| 0:10–0:35 | 0608 Steps 1–2: files vanish with containers; a PVC, dynamic provisioning, the EBS volume in AWS |
| 0:35–1:05 | 0608 Steps 3–5: PostgreSQL 18 StatefulSet, the API in postgres mode, data survives replacement and scale-to-zero |
| 1:05–1:15 | 0608 Step 6: online volume expansion |
| 1:15–1:30 | 0608 Fix-it: PostgreSQL 18 refuses `/var/lib/postgresql/data` |
| 1:30–1:45 | 0609 Steps 1–2: what the scheduler sees; topology spread |
| 1:45–2:05 | 0609 Step 3: a batch node with a label, a taint and tolerations (then **remove the taint**) |
| 2:05–2:35 | 0609 Step 4: HPA under load, up to 6 and back to 2 |
| 2:35–2:50 | 0609 Fix-it: a required zone that doesn't exist |
| 2:50–3:00 | Both `verify.sh`; Cleanups (namespaces, the node label) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Storage

| Concept | What it means | Remember |
|---|---|---|
| **PVC** | A request: size, access mode | Bound to a **PV** (here: an EBS volume) |
| **StorageClass** | How volumes are made | `kops-csi-1-21`: gp3, encrypted, `WaitForFirstConsumer`, expandable, `Delete` |
| **CSI driver** | Creates, attaches, mounts, resizes | AWS EBS CSI driver |
| `ReadWriteOnce` | One node at a time | EBS attaches to one instance, in one zone |
| **StatefulSet** | Stable pod names (`db-0`), one PVC each, ordered | With a headless Service: `db-0.db` |
| `volumeClaimTemplates` | The PVC recipe per pod | Kept when pods are deleted or scaled to 0 |
| **PostgreSQL 18** | Data in `/var/lib/postgresql/18/docker` | Mount the volume at `/var/lib/postgresql` |

![Storage](images/0608-storage.svg)

### Scheduling and autoscaling

| Concept | What it means | Remember |
|---|---|---|
| **nodeSelector / node affinity** | Attract pods to labelled nodes | `required…` hard, `preferred…` soft |
| **Taint + toleration** | Repel pods unless they tolerate | Dedicated nodes need taint **and** affinity |
| **Topology spread** | Even out pods across nodes/zones | `maxSkew`, `topologyKey`, `whenUnsatisfiable` |
| **HPA** | Scale replicas to hold a metric near a target | CPU % **of requests**; metrics-server |
| **Stabilization window** | How long lower numbers must hold before scaling down | Default 300 s |

![Scheduling and autoscaling](images/0609-scheduling-hpa.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl get storageclass,pv,pvc` | Classes, volumes, claims |
| `kubectl get pv <pv> -o jsonpath='{.spec.csi.volumeHandle}'` | The EBS volume ID |
| `kubectl patch pvc <c> -p '{"spec":{"resources":{"requests":{"storage":"3Gi"}}}}'` | Grow a volume |
| `kubectl exec <pod> -- pg_dump …` / `pg_restore` | Logical backup and restore |
| `kubectl get nodes -L topology.kubernetes.io/zone` | Nodes with a label column |
| `kubectl label node <n> k=v` · `kubectl taint node <n> k=v:NoSchedule[-]` | Label · taint (and remove with `-`) |
| `kubectl get hpa --watch` · `kubectl describe hpa` | Live scaling · its events |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| A Deployment for a database | Random names, one shared PVC, two writers | StatefulSet |
| Old tutorials' PG mount path with PostgreSQL 18 | The container refuses to start | `/var/lib/postgresql` |
| Thinking a volume is a backup | A dropped table stays dropped | `pg_dump`, snapshots, copies elsewhere |
| A taint left on a shared node | Half the cluster unusable for other pods | Remove it, or use dedicated node groups |
| `required` affinity to something that doesn't exist | Pending forever | `preferred`, or add those nodes |
| HPA on pods without CPU requests | `<unknown>` targets | Requests on every container |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Databases: managed (RDS) or operators (CloudNativePG); `Retain` reclaim policy; VolumeSnapshots plus off-cluster backups.
- Dedicated node groups created with their labels and taints; the cluster autoscaler or Karpenter adds nodes for Pending pods.
- HPAs on custom metrics (requests per second, queue length) via KEDA or Prometheus adapters.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Why Is My Pod Pending?

```bash
kubectl describe pod -n ob-0609 -l app=reports-api | sed -n '/^Events:/,$p' > /tmp/pending.txt
kubectl get nodes -L topology.kubernetes.io/zone >> /tmp/pending.txt
```

```text
A Kubernetes pod is Pending. Using only the events and node list below, explain why in one sentence and suggest two fixes, with their trade-offs.
```

**Prove it:** the answer must connect `didn't match Pod's node affinity` with the zone list (all `ap-south-1a`). Apply the fix you
choose and confirm the pods run. Typical AI errors: suggesting more CPU or memory when the message says affinity, or removing the
control plane's taint.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Explain PV, PVC and StorageClass. What is dynamic provisioning?
2. Deployment vs StatefulSet: when do you need a StatefulSet?
3. What happens to a StatefulSet's data when its pod is deleted? When the StatefulSet is deleted?
4. Taints and tolerations vs node affinity: how do you dedicate nodes to a workload?
5. How do you make sure replicas don't all land on the same node?
6. How does the HPA decide how many replicas to run?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) · [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Assigning pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) · [HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 37 — **Authorization and security**: RBAC, ServiceAccounts, Pod Security, NetworkPolicies.

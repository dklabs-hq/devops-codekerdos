# Quiz — Session 36: Storage and Scheduling

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

You create a PVC with the `kops-csi-1-21` StorageClass. It stays `Pending`. No pod uses it yet. Why?

- **A.** EBS volumes take 10 minutes to create
- **B.** The cluster has no CSI driver
- **C.** PVCs need an administrator to approve them
- **D.** The class uses `WaitForFirstConsumer`: the volume is only created when a pod needs it, in that pod's zone

### Q2 · Apply

A pod writes order files that must survive the pod being replaced. What do you give it?

- **A.** An `emptyDir` volume
- **B.** A PersistentVolumeClaim, mounted where it writes
- **C.** A bigger memory limit
- **D.** A ConfigMap

### Q3 · Analyse

You delete pod `db-0` of the StatefulSet `db`. What comes back?

- **A.** A pod named `db-0` again, attached to the same PVC `data-db-0`, with the same data
- **B.** A pod with a random name and a new, empty volume
- **C.** Nothing, until you scale the StatefulSet
- **D.** `db-1`, because `db-0` is taken

### Q4 · Recall

Where must a PostgreSQL **18** container's volume be mounted with the official image?

- **A.** `/var/lib/postgresql/data`
- **B.** `/data`
- **C.** `/var/lib/postgresql`
- **D.** `/etc/postgresql`

### Q5 · Apply

Reports must run on one specific node, and nothing else may use that node. What do you combine?

- **A.** A nodeSelector only
- **B.** A taint on the node, plus a toleration **and** node affinity (or a nodeSelector) in the report pods
- **C.** A toleration only
- **D.** A PodDisruptionBudget

### Q6 · Recall

What does `topologySpreadConstraints` with `maxSkew: 1` and `topologyKey: kubernetes.io/hostname` guarantee?

- **A.** Exactly one pod per node
- **B.** All pods on the same node
- **C.** Pods only on the control plane
- **D.** The busiest and the emptiest node differ by at most one matching pod

### Q7 · Analyse

Pods require (`requiredDuringScheduling…`) `topology.kubernetes.io/zone In [ap-south-1b]`. All nodes are in `ap-south-1a`. What
happens?

- **A.** The scheduler ignores the rule after 5 minutes
- **B.** The pods run in `ap-south-1a` with a warning
- **C.** They stay `Pending` forever; make it `preferred…`, or add nodes in `ap-south-1b`
- **D.** kops creates nodes in `ap-south-1b` automatically

### Q8 · Recall

An HPA targets `averageUtilization: 50` for CPU. 50 % of what?

- **A.** Of the pods' CPU **requests**
- **B.** Of the node's CPU
- **C.** Of the pods' CPU limits
- **D.** Of the cluster's total CPU

### Q9 · Apply

The database's 2 GiB volume is filling up. How do you grow it to 3 GiB without stopping PostgreSQL?

- **A.** Delete the PVC and create a bigger one
- **B.** Patch the PVC's `spec.resources.requests.storage` to `3Gi` (the class allows expansion)
- **C.** Edit the StatefulSet's `volumeClaimTemplates`
- **D.** Resize the EBS volume in the console and restart the node

### Q10 · Recall

With `reclaimPolicy: Delete`, what happens when you delete a PVC?

- **A.** Nothing: the volume is kept for 30 days
- **B.** The volume is detached but kept
- **C.** The data is moved to S3
- **D.** The PV and its EBS volume are deleted too

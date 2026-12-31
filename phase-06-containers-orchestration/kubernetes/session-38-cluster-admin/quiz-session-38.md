# Quiz — Session 38: Cluster Administration and Production

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What's the right order and size of a Kubernetes upgrade?

- **A.** Nodes first, then the control plane; skip versions to save time
- **B.** Control plane first, then the nodes; one minor version at a time
- **C.** Everything at once, as long as you have backups
- **D.** Only the nodes; the control plane upgrades itself

### Q2 · Apply

Which commands upgraded your kops cluster from 1.36.8 to 1.37.4?

- **A.** `kubectl upgrade --version 1.37.4`
- **B.** `kops update cluster --yes` alone
- **C.** `kubeadm upgrade apply v1.37.4`
- **D.** `kops upgrade cluster --kubernetes-version 1.37.4 --yes`, then `kops reconcile cluster --yes`

### Q3 · Analyse

`kubectl drain` keeps printing `Cannot evict pod as it would violate the pod's disruption budget`. The Deployment has 2 replicas and
its PDB says `minAvailable: 2`. What's going on?

- **A.** The node is out of disk
- **B.** The PDB is in the wrong namespace
- **C.** No pod can ever be evicted (`ALLOWED DISRUPTIONS 0`); use 3 replicas and/or `maxUnavailable: 1`
- **D.** Drain doesn't support Deployments

### Q4 · Recall

What does `kubectl drain <node>` do?

- **A.** Cordons the node, then evicts its pods through the Eviction API, respecting PodDisruptionBudgets
- **B.** Deletes the node from the cluster
- **C.** Terminates the EC2 instance
- **D.** Restarts the kubelet

### Q5 · Apply

Why did the drain command need `--ignore-daemonsets`?

- **A.** DaemonSets block all evictions
- **B.** To evict DaemonSet pods faster
- **C.** DaemonSets can't run on workers
- **D.** DaemonSet pods (Cilium, the EBS CSI node plugin) belong on every node; drain leaves them rather than refusing to continue

### Q6 · Recall

Where are your cluster's etcd backups?

- **A.** On each worker's root disk
- **B.** In the kops state store, under `backups/etcd/main/` and `…/events/`, written hourly by etcd-manager
- **C.** Nowhere: kops doesn't back up etcd
- **D.** In your Git repository

### Q7 · Analyse

During the upgrade, `kubectl` failed with `Unable to connect to the server` for a few minutes, but `probe.log` shows almost no failures.
Why?

- **A.** With one control-plane node, the API is down while it's replaced; the apps on the workers keep serving
- **B.** The probe was cached
- **C.** Traefik answered from its cache
- **D.** kubectl was still on 1.36

### Q8 · Recall

What's the difference between a **ResourceQuota** and a **LimitRange**?

- **A.** They're the same; LimitRange is the old name
- **B.** Quota limits nodes; LimitRange limits namespaces
- **C.** A quota caps a namespace's **total**; a LimitRange sets **per-container** defaults and maximums
- **D.** Quotas only count pods

### Q9 · Apply

A team namespace must never create cloud load balancers (they cost money). How?

- **A.** Remove the cloud controller
- **B.** A NetworkPolicy blocking port 80
- **C.** A LimitRange with `type: Service`
- **D.** A ResourceQuota with `services.loadbalancers: "0"`

### Q10 · Recall

Which kubelet versions may run against a 1.37 API server?

- **A.** Only 1.37
- **B.** 1.37 or older, up to three minors older (1.34–1.37); never newer
- **C.** 1.38 and newer only
- **D.** Any version

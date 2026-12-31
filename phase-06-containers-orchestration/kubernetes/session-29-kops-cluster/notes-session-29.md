# Session Notes — Session 29: Cluster Setup with kops

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 29 of 40 (1 of 12 in the Kubernetes track) | [0601](0601-kops-cluster-on-aws.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Kubernetes runs containers on a **cluster** and keeps them in the state you declare; **kops** builds a production-style cluster on
your own AWS account from a definition kept in a private, versioned **S3 state store**, reachable only from **your IP** with
**short-lived** credentials.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (3 hours)

| Time | What |
|---|---|
| 0:00–0:20 | Why orchestration: from `docker run` on one host to "keep 3 copies running somewhere"; the parts of a cluster |
| 0:20–0:35 | The cost of the track and the pause option; Step 0: start script, `k8s.env`, the SSH key, `ob-shop-k8s` |
| 0:35–1:00 | Steps 1–3: kubectl and kops with checksums, the state store, `kops create cluster` (definition only) |
| 1:00–1:25 | Step 4 `kops update --yes` and `validate`; meanwhile Step 5: three images from CI to GHCR, public |
| 1:25–2:10 | Step 6: tour of the cluster (`get`, `describe`, `top`, `explain`) and of what kops built in AWS; Step 7: the 24-hour certificate |
| 2:10–2:45 | Fix-it: "kubectl can't reach the cluster" (API locked to the wrong IP) |
| 2:45–3:00 | `verify.sh`; the [quiz](quiz-session-29.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### The parts of a cluster

| Concept | What it means | Remember |
|---|---|---|
| **API server** | The front door: every client and component talks only to it | `kubectl` → HTTPS → API server |
| **etcd** | The key-value database holding the cluster's whole state | Lose etcd without a backup = lose the cluster |
| **Scheduler** | Picks a node for each new pod | Uses requests, labels, taints (lab 0609) |
| **Controller manager** | Loops that make reality match the desired state | "3 replicas" stays 3 |
| **kubelet** | The agent on every node: starts and watches containers | Talks to containerd |
| **CNI** | The pod network (Cilium here) | Every pod gets its own IP |
| **Control plane / workers** | Brain vs muscle | 1 × `c7i-flex.large` + 2 × `t3.small` |

![Your kops cluster](images/0601-kops-cluster.svg)

### kops

| Concept | What it means | Remember |
|---|---|---|
| **State store** | S3 bucket with the cluster spec, instance groups, certificates and keys | Private, versioned, encrypted |
| `kops create cluster` | Writes the definition. Builds **nothing** | Review with `kops get cluster -o yaml` |
| `kops edit … --set` | Changes the definition | `--unset` then `--set` to replace a list |
| `kops update cluster --yes` | Makes AWS match the definition | `--admin=24h` writes your kubeconfig |
| `kops validate cluster` | Are all nodes ready and system pods running? | `--wait 20m` |
| **Instance group** | A set of identical servers = an Auto Scaling group | Failed node → replaced automatically |
| **None-DNS** | No domain needed: nodes use the API load balancer | Gossip DNS was removed in kops 1.37 |

### Access, the safe way

| Concept | What it means | Remember |
|---|---|---|
| `--admin-access <ip>/32` | API and SSH open to one IP only | IP changed → `k8s-myip.sh` |
| Temporary AWS credentials | `aws configure export-credentials` from your `aws login` session | Expire with the session; no access keys |
| 24-hour admin certificate | `system:masters` = everything, so it must expire | `k8s-login.sh` every session |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `source ~/codekerdos/labs/k8s-env.sh` | Cluster settings + temporary AWS credentials for kops, in this terminal |
| `~/codekerdos/labs/k8s-login.sh` · `k8s-myip.sh` | Fresh 24-hour admin certificate · allow your new IP |
| `kops create cluster --zones … --networking cilium …` | Define a cluster |
| `kops get cluster -o yaml` · `kops get instancegroups` | Read the definition |
| `kops update cluster --yes --admin=24h` · `kops validate cluster --wait 20m` | Build it · wait until healthy |
| `kubectl get nodes -o wide` · `kubectl get pods -A` | Nodes · every pod in every namespace |
| `kubectl describe node <n>` · `kubectl top nodes` | Capacity, allocatable, events · live usage |
| `kubectl explain pod.spec.containers` · `kubectl api-resources` | Built-in reference |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `--admin-access 0.0.0.0/0` | Anyone on the internet can attack your API server | Your IP `/32`; update it when it changes |
| Public or unversioned state store | Anyone reading it can become cluster admin; a bad edit can't be undone | Block public access, versioning, encryption |
| Long-lived access keys for kops | Keys leak and work forever | `export-credentials` from `aws login` |
| Sharing `~/.kube/config` | It's the master key | Keep it private; it expires in 24 h |
| Leaving `t3` instances on `unlimited` credits | Surprise CPU charges | `cpuCredits: standard` |
| Forgetting the cluster runs | Credits drain | Know the cost; `k8s-pause.sh` when away |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Three control-plane nodes in three zones, private subnets, a bastion or VPN; or a managed control plane (EKS).
- The cluster spec lives in Git and changes through pull requests; people sign in with SSO/OIDC, not shared certificates.
- Nodes are replaced, not patched; the cluster autoscaler or Karpenter adds and removes nodes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Reading a Cluster Spec

Ask an AI assistant to explain a cluster definition: but give it the **spec**, not secrets.

```bash
source ~/codekerdos/labs/k8s-env.sh
kops get cluster -o yaml | grep -vE 'Access|-----BEGIN' > /tmp/spec.yaml
wc -l /tmp/spec.yaml
```

```text
This is a kops cluster spec. In a table, explain the 10 most important fields for security and cost, and say what you would change for production.
```

**Prove it:** check every field it mentions exists in `/tmp/spec.yaml` and matches what you set in Step 3 (`networking: cilium`,
`kubernetesVersion: 1.36.8`, `metricsServer`). Typical AI errors: inventing fields from other tools, or calling the single control
plane "highly available". The spec holds no keys, but keep your IP out of it (`grep -v Access`) as a habit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What are the components of the Kubernetes control plane, and what does each do?
2. What runs on a worker node?
3. How does kops store and apply a cluster's configuration?
4. How would you secure access to a cluster's API server on AWS?
5. kops, EKS or kubeadm: when would you choose each?
6. A worker node's EC2 instance is terminated. What happens next?
7. Why should cluster admin credentials be short-lived?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) · [kOps getting started on AWS](https://kops.sigs.k8s.io/getting_started/aws/)
- [kOps state store](https://kops.sigs.k8s.io/state/) · [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 30 — **Workloads**: Pods, ReplicaSets, Deployments, labels and namespaces.

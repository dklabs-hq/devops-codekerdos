# ☸️ Kubernetes with kops on AWS (Phase 6, Weeks 16–18)

> **Version 1.0-rc · December 2026.** Environment: **WSL2** on the learner's laptop with kubectl, kops and Helm; **one kops cluster on
> AWS** for the whole track; **Killercoda** for the assignment. Becomes **1.0** after the first batch has run every session.

The Kubernetes half of Phase 6 (the [Docker track](../docker/README.md) is the first half). Learners build their own cluster with kops
on day one, keep it for three weeks, and run every lab on it: workloads, Services, configuration, deployment strategies, Traefik with
the Gateway API, Helm, storage, scheduling, RBAC and security, cluster upgrades, and AIOps. Every lab is a ticket from **Orbit
Bazaar**; the track ends with **Mini Project 5B** (the multi-tier shop as one Helm release) and an assignment for the client **Kirana
Express**, deployed on Killercoda.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ The Sessions

| # | Session | Time | Labs and deliverables |
|---|---|---|---|
| 29 | [Your cluster on AWS with kops](session-29-kops-cluster/notes-session-29.md) | 3 h | [0601](session-29-kops-cluster/0601-kops-cluster-on-aws.md) |
| 30 | [Pods, ReplicaSets, Deployments](session-30-workloads/notes-session-30.md) | 2 h | [0602](session-30-workloads/0602-pods-replicasets-deployments.md) · [kubectl cheat sheet](session-30-workloads/cheatsheet-kubectl.md) |
| 31 | [Services and networking](session-31-services-networking/notes-session-31.md) | 2 h | [0603](session-31-services-networking/0603-services-networking.md) |
| 32 | [ConfigMaps, Secrets, probes, resources](session-32-config-probes/notes-session-32.md) | 2 h | [0604](session-32-config-probes/0604-configmaps-secrets-probes.md) |
| 33 | [Deployment strategies](session-33-deployment-strategies/notes-session-33.md) | 2 h | [0605](session-33-deployment-strategies/0605-deployment-strategies.md) |
| 34 | [Ingress with Traefik, and Gateway API](session-34-ingress-gateway/notes-session-34.md) | 2 h | [0606](session-34-ingress-gateway/0606-ingress-gateway-api.md) |
| 35 | [Helm basics](session-35-helm/notes-session-35.md) | 2 h | [0607](session-35-helm/0607-helm-package-deploy.md) · [Helm & kops cheat sheet](session-35-helm/cheatsheet-helm-kops.md) |
| 36 | [Storage and scheduling](session-36-storage-scheduling/notes-session-36.md) | 3 h | [0608](session-36-storage-scheduling/0608-storage-statefulsets.md) · [0609](session-36-storage-scheduling/0609-scheduling-autoscaling.md) |
| 37 | [Authorization and security](session-37-rbac-security/notes-session-37.md) | 2 h | [0610](session-37-rbac-security/0610-rbac-pod-security.md) |
| 38 | [Cluster administration and production](session-38-cluster-admin/notes-session-38.md) | 3 h | [0611](session-38-cluster-admin/0611-cluster-admin-upgrade.md) |
| 39 | [🤖 AI Insight: AIOps, anomalies in K8s logs](session-39-aiops/notes-session-39.md) | 2 h | [0612](session-39-aiops/0612-aiops-log-anomalies.md) |
| 40 | [Mini Project 5B + assignment](session-40-mini-project-5b/notes-session-40.md) | 3 h | 🏗️ [0613 — the shop on Kubernetes](session-40-mini-project-5b/0613-mini-project-5b-shop-on-kubernetes.md) · 📝 [Assignment Phase 6](session-40-mini-project-5b/assignment-phase-6-k8s-manifests.md) |

Every session folder also has `notes-session-NN.md` and `quiz-session-NN.md` (10 questions, 15 minutes).

> 🤖 **AI in every session.** Each session's notes end with an **AI Insight**: an AI draft (a manifest, a chart template, a Role, an
> upgrade checklist) that learners prove or break with real `kubectl`, `helm` and `kops` commands. Session 39 builds an anomaly detector
> for Kubernetes logs and checks an AI incident summary against the data. Rules: the program's
> [**AI guidelines**](../../ai-guidelines.md). Never paste kubeconfigs, Secrets or raw logs into an AI tool.

> **Syllabus fit:** core concepts (Pods, Deployments, ReplicaSets, Services) S30–S31 · ConfigMaps, Secrets, Namespaces, Labels,
> Probes S30, S32 · Ingress and basic networking S31, S34 · Helm S35 · AIOps S39 · Mini Project 5B S40 · deployment strategies S33 ·
> cluster setup with kops S29 · cluster administration (upgrade, security, RBAC, Helm, storage, network) S34–S38 · configuration S32 ·
> scheduling S36 · authorization and security S37 · production S38, S40 · Killercoda: the assignment (and 0613's stretch).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☁️ The Cluster and What It Costs

| Part | Choice |
|---|---|
| Cluster | `ob-k8s.k8s.local` (no DNS needed), Kubernetes 1.36.8, upgraded to 1.37.4 in lab 0611 |
| Machines | 1 control plane `c7i-flex.large` + 2 workers `t3.small`, 20 GiB encrypted gp3 each, zone `ap-south-1a` |
| Network | Cilium (enforces NetworkPolicies); the API behind an NLB and SSH, both open to **your IP only** |
| State store | Private, versioned, encrypted S3 bucket `ob-kops-<account>-ap-south-1` (also holds the hourly etcd backups) |
| Add-ons | metrics-server, EBS CSI driver (default StorageClass), Traefik (lab 0606, one more NLB) |

The instance types are in the AWS Free plan. Running 24/7 the cluster uses about **$0.19 an hour (≈ $4.50 a day, ≈ $90 for the three
weeks)** of the Free plan credits; Traefik's load balancer adds about $0.03 an hour. Learners who won't use the cluster for a few days
can pause it (`k8s-pause.sh`, stretch in lab 0601: workers and control plane scaled to zero, about $1.50 a day for the load balancer,
volumes and bucket) and resume it with `k8s-resume.sh`. **Every lab cleans up its own namespace; the cluster stays** until Part H of
Mini Project 5B deletes it.

> ⚠️ **AWS rules (unchanged from Phase 3):** card and phone verified, root MFA, a budget alert, no access keys anywhere (kops gets
> short-lived credentials from `aws configure export-credentials`), clean up after every lab. If a key or kubeconfig leaks: deactivate or
> rotate it and tell the trainer.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 How Every Lab Works

| Part | What it is |
|---|---|
| 🏁 **Start here** | One block that checks the cluster (`/readyz`), creates the lab namespace `ob-06xx` (label `lab=06xx`) and its starting state |
| 🎫 **Ticket** | A short request from an Orbit Bazaar team: why this lab matters |
| ⭐ **Core steps** | Finished in class, each with a ✅ *checkpoint* showing the **expected output** |
| 🚀 **Stretch steps** | For fast finishers, or homework |
| 🧪 **Fix-it** | A small, real incident; learners record **Symptom / Cause / Fix** in `incident.md` |
| 🏢 **In production** | How real teams do it |
| 🔎 **`verify.sh`** | Checks the learner's **real** cluster: ✅/❌, a score and a **proof code**, saved to `verify-result.txt` |
| 🧹 **Cleanup** | Deletes the lab's namespace (and anything outside it the lab created); never the cluster |

**Pass mark:** 70 % of the core points. **Lab folders:** `~/codekerdos/labs/<lab number>`. The app lives in one repository,
`ob-shop-k8s` (published by lab 0601 and cloned to `~/codekerdos/labs/ob-shop-k8s`); every lab commits its manifests to `k8s/<lab>/`,
and the Helm chart to `charts/ob-shop`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📁 Layout

```text
phase-06-containers-orchestration/kubernetes/
├── README.md
├── session-29-kops-cluster/ … session-40-mini-project-5b/   notes, quiz, labs, cheat sheets, images/
└── answer-keys/             TRAINERS ONLY: quiz keys, Mini Project 5B key, assignment key
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📮 Submissions and the Proof Code

Learners submit `verify-result.txt`, `incident.md` and any file the lab lists. The proof code on the last line is a fingerprint of the
result above it:

```bash
head -n -1 verify-result.txt | sha256sum | cut -c1-12   # must equal the proof code
```

Never accept `~/.kube/config`, kubeconfig files, private keys (`~/.ssh/ob-k8s`, Asha's key from lab 0610), Secret YAML, or `secrets/` or
`backups/` folders in submissions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Versions Used (December 2026)

| Tool | Version |
|---|---|
| kops | 1.37.0 (checksum-verified release binary) |
| Kubernetes · kubectl | 1.36.8 → 1.37.4 · 1.36.8 (from `dl.k8s.io`, checksum-verified) |
| Helm | 4.3.3 (`get.helm.sh` tarball, checksum-verified) |
| Traefik · Gateway API | Helm chart 43.4.0 (Traefik 3.8.3) · CRDs v1.7.1 (standard channel) |
| Images | `ghcr.io/<you>/ob-shop-api:1.0.0–3.0.0` (built by the repo's GitHub Actions), `nginxinc/nginx-unprivileged:1.30-alpine`, `postgres:18.7-alpine`, `busybox:1.37`, `python:3.14-slim` |
| Assignment | Killercoda Kubernetes playground (free, 1-hour sessions) |

Pin new versions deliberately: update them here and in the labs, run the affected labs end to end, then release.

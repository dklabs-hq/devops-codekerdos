# Session Notes — Session 30: Workloads — Pods, ReplicaSets, Deployments

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 30 of 40 (2 of 12 in the Kubernetes track) | [0602](0602-pods-replicasets-deployments.md) · [kubectl cheat sheet](cheatsheet-kubectl.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

You declare the desired state in YAML and `kubectl apply` it: a **Pod** runs containers, a **ReplicaSet** keeps N pods matching its
**selector** alive, and a **Deployment** manages ReplicaSets to roll out new versions with history; **labels** connect it all and
**namespaces** group it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 29 recap; `k8s-login.sh`; declarative vs imperative |
| 0:10–0:30 | Step 1–2: a pod imperatively and as YAML; `describe`, `logs`, `exec`, `port-forward`, `--dry-run=client -o yaml`, `explain` |
| 0:30–0:50 | Step 3: a ReplicaSet adopts a stray pod; self-healing; why Deployments |
| 0:50–1:20 | Step 4: the `api` Deployment: scale, upgrade with `sed` + `diff` + `apply`, change-cause, history |
| 1:20–1:35 | Step 5: namespaces, label selectors, commit the manifests |
| 1:35–1:55 | Fix-it: `ImagePullBackOff` on a tag that doesn't exist |
| 1:55–2:00 | `verify.sh`, delete the namespace; the [quiz](quiz-session-30.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Pod** | One or more containers sharing an IP and volumes | Disposable: nobody recreates a bare pod |
| **ReplicaSet** | Keeps N pods matching a selector | Adopts **any** matching pod |
| **Deployment** | Manages ReplicaSets: rolling updates, history, rollback | What you actually create |
| **Label** · **selector** | `key: value` tags · queries on them | A Deployment's `selector` is immutable |
| **Namespace** | A folder for objects; access and quotas per namespace | Deleting it deletes everything in it |
| **Declarative** | Desired state in a file, `kubectl apply` | The file in Git is the truth |
| **Events** | The cluster's diary: scheduled, pulled, started, failed | `kubectl describe` shows them at the bottom |
| **Owner references** | Pod → ReplicaSet → Deployment | Deleting the owner deletes the children |

![Workloads](images/0602-workloads.svg)

| Pod status | Meaning | Usually |
|---|---|---|
| `Pending` | Not scheduled yet, or pulling | No room on a node; check events |
| `ContainerCreating` | Pulling the image, mounting volumes | Wait |
| `Running` `1/1` | Started and (if probed) ready | — |
| `ErrImagePull` / `ImagePullBackOff` | Can't pull the image | Wrong name or tag, private registry |
| `CrashLoopBackOff` | Starts, exits, restarts with growing pauses | `kubectl logs --previous` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl run <p> --image=… -n <ns>` | One pod, imperatively (experiments only) |
| `kubectl … --dry-run=client -o yaml` | Draft YAML without creating anything |
| `kubectl apply -f <file>` · `kubectl diff -f <file>` | Create/update to match the file · preview the change |
| `kubectl get pods -o wide --show-labels -L <key>` | Pods with node, IP and labels |
| `kubectl describe pod <p>` · `kubectl logs <p>` · `kubectl exec <p> -- <cmd>` | Details and events · output · run inside |
| `kubectl port-forward pod/<p> 8080:8080` | Tunnel to a pod for debugging |
| `kubectl scale deployment <d> --replicas=N` | Change the desired count |
| `kubectl rollout status / history deployment/<d>` | Wait for a rollout · revisions |
| `kubectl annotate deployment <d> kubernetes.io/change-cause="…"` | Note for the history |
| `kubectl get events --sort-by=.lastTimestamp` | What happened, in order |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Running bare pods for real work | Gone for good when deleted or when their node dies | Deployments |
| A ReplicaSet whose selector matches other pods | It adopts or deletes them | Unique labels per app |
| `kubectl scale` / `edit` without changing the file | The next `apply` puts the old value back | Change the file, `diff`, `apply` |
| Image tag `2.0` when the registry has `2.0.0` | `ImagePullBackOff` | Tags are exact strings; check the registry |
| Forgetting `-n` | "No resources found" in `default` | `-n <ns>`, or set the context's namespace and set it back |
| Changing a Deployment's selector | `field is immutable` | Plan labels before the first apply |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Stateless apps: Deployments; databases: StatefulSets; node agents: DaemonSets; batch: Jobs and CronJobs.
- GitOps (Argo CD, Flux) applies the repository and reverts manual drift.
- Standard labels (`app.kubernetes.io/name`, `/version`, `/part-of`) on everything; images pinned by digest.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Drafting a Deployment

**Try it:**

```text
Write a Kubernetes Deployment for a container image ghcr.io/example/shop-api:2.0.0 listening on port 8080, with 3 replicas.
```

Save the answer as `/tmp/ai-deploy.yaml` and check it against what you learned:

```bash
kubectl apply --dry-run=server -n ob-0602 -f /tmp/ai-deploy.yaml
grep -nE 'image:|selector|matchLabels|labels:' /tmp/ai-deploy.yaml
```

**Prove it:** the server dry run must succeed; the `selector.matchLabels` must match the template's labels; the image must have an exact
tag. Typical AI errors: `apiVersion: extensions/v1beta1` (removed years ago), a selector that doesn't match the template, `latest` tags,
no resources or probes (labs 0604–0605 add those).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What's the difference between a Pod, a ReplicaSet and a Deployment?
2. How does a ReplicaSet know which pods are "its" pods?
3. What happens, step by step, when you change a Deployment's image?
4. A pod is in `ImagePullBackOff`. How do you find out why?
5. Imperative vs declarative management: which do you use in production, and why?
6. What are namespaces for, and what don't they isolate?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) · [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) · [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 31 — **Services and networking**: ClusterIP, NodePort, LoadBalancer, DNS and how a request reaches a pod.

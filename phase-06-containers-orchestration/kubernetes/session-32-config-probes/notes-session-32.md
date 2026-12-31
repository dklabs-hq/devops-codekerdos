# Session Notes — Session 32: ConfigMaps, Secrets, Probes and Resources

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 32 of 40 (4 of 12 in the Kubernetes track) | [0604](0604-configmaps-secrets-probes.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

One image, many environments: settings come from **ConfigMaps**, sensitive values from **Secrets** (kept out of Git), and the cluster
keeps the app healthy only if it says how it's doing (**readiness, liveness, startup probes**) and what it needs (**requests and
limits**).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 31 recap; the twelve-factor idea "config in the environment" |
| 0:10–0:35 | Steps 1–2: ConfigMap as env vars (restart needed) and as files (live update); keep the file in Git current |
| 0:35–0:55 | Step 3: a Secret made with `kubectl`, base64 isn't encryption, env + `tmpfs` file, references in Git |
| 0:55–1:20 | Step 4: startup, readiness and liveness probes; the not-ready pod that's never restarted |
| 1:20–1:35 | Step 5: requests, limits, QoS, `OOMKilled` |
| 1:35–1:55 | Fix-it: a liveness probe on the wrong path kills a healthy app |
| 1:55–2:00 | `verify.sh`, delete the namespace |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **ConfigMap** | Non-secret key/values or files | Env vars: read at start · files: refreshed live (not `subPath`) |
| **Secret** | Sensitive key/values, access-controlled, `tmpfs` when mounted | Base64 ≠ encryption; never in Git |
| `envFrom` / `valueFrom` | All keys / one key as env vars | `secretKeyRef`, `configMapKeyRef`, `fieldRef` |
| **Readiness probe** | Can it take traffic? | Fails → out of the Service, **no restart** |
| **Liveness probe** | Is it alive? | Fails → **restart**; keep it cheap and local |
| **Startup probe** | Has it finished starting? | Protects slow starters from liveness |
| **Requests** | Guaranteed share; the scheduler's view | `cpu: 50m` = 5 % of a vCPU |
| **Limits** | Ceiling | CPU throttled · memory `OOMKilled` (137) |
| **QoS class** | `Guaranteed` / `Burstable` / `BestEffort` | BestEffort is evicted first |
| **Downward API** | The pod's own name, node, labels as env or files | `fieldRef: metadata.name` |

![Configuration and health](images/0604-config-health.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl create configmap <c> --from-literal=K=V --dry-run=client -o yaml > f.yaml` | A ConfigMap as a file for Git |
| `kubectl create secret generic <s> --from-literal=K="$(openssl rand -base64 24)"` | A Secret, never written to a file |
| `kubectl rollout restart deployment/<d>` | Restart pods to pick up env changes |
| `kubectl get secret <s> -o jsonpath='{.data.K}' \| base64 -d` | Proof that base64 is readable by anyone allowed to `get` |
| `kubectl describe pod … \| grep -E 'Liveness\|Readiness'` | The probes as configured |
| `kubectl get pods -o custom-columns=…qosClass…` | QoS classes |
| `kubectl top pods` · `kubectl describe node … (Allocated resources)` | Usage · scheduled requests |
| `kubectl logs <p> --previous` | The log of the container before the last restart |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Expecting env vars to update | The app keeps old settings | `rollout restart` (or a checksum annotation, lab 0607) |
| Secret YAML in Git, or pasted into a chat | Anyone can decode it | Create it on the cluster; keep references in Git |
| Liveness on the wrong path, or checking the database | Healthy pods restarted, or every pod restarted when the DB blips | Cheap local liveness; dependencies in readiness |
| No requests | The scheduler packs pods blindly; BestEffort pods evicted first | Requests on every container |
| `Gi` instead of `Mi` | Unschedulable pods (lab 0605's Fix-it) | Read units twice |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Secrets from a secrets manager (External Secrets Operator, Secrets Store CSI) or encrypted in Git (Sealed Secrets, SOPS).
- Encryption at rest for Secrets in etcd; RBAC so almost nobody can `get` Secrets.
- `LimitRange` defaults per namespace (lab 0611); memory limits everywhere, CPU limits by choice.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Choosing Probe Settings

```text
My HTTP API starts in about 2 seconds, has /healthz (process alive) and /readyz (database reachable). Suggest startup, readiness and liveness probes for Kubernetes, with periods and thresholds, and explain the failure behaviour of each.
```

**Prove it:** compare with Step 4's table; then check the AI's claims in the cluster: make readiness fail (the `api-dbtest` pod) and
confirm "no restart". Typical AI errors: liveness on `/readyz` (a database outage would restart every pod), a huge
`initialDelaySeconds` instead of a startup probe, or claiming readiness failures restart the container.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. ConfigMap vs Secret: what's the real difference, and how do you protect Secrets?
2. Your config changed but the app didn't notice. Why, and what are your options?
3. Explain readiness, liveness and startup probes, with an example of each going wrong.
4. What are requests and limits, and what happens when a container exceeds each?
5. What are QoS classes and why do they matter?
6. A pod keeps restarting with exit code 137. What do you check?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [Secrets good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) · [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 33 — **Deployment strategies**: rolling, recreate, blue/green, canary, rollback.

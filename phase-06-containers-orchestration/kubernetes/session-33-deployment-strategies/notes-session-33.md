# Session Notes — Session 33: Deployment Strategies

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 33 of 40 (5 of 12 in the Kubernetes track) | [0605](0605-deployment-strategies.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

How a new version replaces the old one is a choice: **rolling** (pod by pod, no downtime, gets stuck safely when broken),
**recreate** (stop all, then start: a gap), **blue/green** (two full versions, switch the Service at once), or **canary** (a small
share first), and `kubectl rollout undo` is always one command away.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 32 recap; what can go wrong in a release |
| 0:10–0:25 | Step 1: a rolling update measured with `traffic`: zero `FAIL` |
| 0:25–0:50 | Steps 2–3: 3.0.0 crashes, the rollout gets stuck safely, `ProgressDeadlineExceeded`, undo, fix forward with config |
| 0:50–1:00 | Step 4: Recreate and its gap |
| 1:00–1:20 | Steps 5–6: blue/green by selector, canary by replica ratio, promotion |
| 1:20–1:40 | Fix-it: a rollout stuck on `Pending` pods (`Gi` vs `Mi`) |
| 1:40–2:00 | 🚀 pause/resume; `verify.sh`; delete the namespace |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Strategy | Downtime | Rollback | Cost | Use when |
|---|---|---|---|---|
| **Rolling update** | None | `rollout undo` | `maxSurge` extra pods | Default for stateless apps |
| **Recreate** | Yes | Redeploy | None | Two versions must never run together |
| **Blue/green** | None | Switch back (seconds) | Double | Big releases you want to test before switching |
| **Canary** | None | Remove the canary | A little | Risky changes: few users first |

| Setting | Meaning |
|---|---|
| `maxSurge: 1` / `maxUnavailable: 0` | One extra pod at a time; never fewer ready pods than `replicas` |
| `minReadySeconds: 5` | A new pod must stay ready 5 s before it counts |
| `progressDeadlineSeconds: 120` | No progress for 2 min → `Progressing=False, ProgressDeadlineExceeded` (no automatic undo) |
| Readiness probe | Without it, "ready" means "started", and rolling updates drop requests |

![Deployment strategies](images/0605-strategies.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl rollout status deployment/<d> --timeout=60s` | Wait; fail if it doesn't finish |
| `kubectl rollout history` · `undo [--to-revision=N]` | Revisions · go back |
| `kubectl rollout pause` · `resume` | Hold a rollout halfway · continue |
| `kubectl get deployment <d> -o jsonpath='{.status.conditions}'` | `Available`, `Progressing` and their reasons |
| `kubectl patch service shop -p '{"spec":{"selector":{…}}}'` | Blue/green switch |
| `kubectl set env deployment/<d> K=V` | Change an env var (cluster only: update the file too) |
| `traffic <svc> <s>` (lab helper) | Requests by version during a release |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| No readiness probe | Traffic hits pods that aren't ready: errors during every release | Readiness probes on everything |
| `rollout undo` and forgetting the file | The next `apply` re-deploys the bad version | Fix the file right after the undo |
| Waiting for Kubernetes to undo a failed rollout | It never does | Pipeline: `rollout status --timeout` → undo |
| Canary with 1 of 2 pods | 50 % of users on the risky version | More stable pods, or weights (lab 0606) |
| Blue/green without scaling the old side down later | Double cost forever | Scale blue to 0 after a quiet period |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Progressive delivery tools (**Argo Rollouts**, **Flagger**) automate canaries and blue/green with metric checks and auto-rollback.
- **Feature flags** decouple deploying from releasing.
- Database changes follow expand → migrate → contract, so two app versions can run side by side.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Choosing a Strategy

```text
We run a stateless HTTP API with 4 replicas on Kubernetes. The next release changes the payment flow and is risky. Compare rolling update, blue/green and canary for this release, and recommend one with the exact Kubernetes settings.
```

**Prove it:** whatever it recommends, check the settings exist and mean what it says (`kubectl explain deployment.spec.strategy`); if
it suggests a canary, note whether its traffic split is realistic with 4 pods (25 %, not 5 %). Typical AI errors: inventing a
`strategy: Canary` type (Deployments only have `RollingUpdate` and `Recreate`) or claiming Kubernetes rolls back by itself.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Explain rolling, recreate, blue/green and canary deployments, with pros and cons.
2. What do `maxSurge` and `maxUnavailable` control?
3. A rollout is stuck. How do you find out why, and how do you get back to a good state?
4. How would you do blue/green in plain Kubernetes?
5. Why is a canary with replica ratios imprecise, and what do teams use instead?
6. Does Kubernetes roll back a failed Deployment automatically?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Deployments: rolling update, rollback, pausing](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [kubectl rollout](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 34 — **Ingress with Traefik and Gateway API**: one entrance, routes by host and path, exact canary weights.

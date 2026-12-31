# Quiz — Session 33: Deployment Strategies

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

A Deployment with 4 replicas uses `maxSurge: 1` and `maxUnavailable: 0`. What happens during a rolling update?

- **A.** All 4 old pods stop, then 4 new ones start
- **B.** 2 old pods stop at once, then 2 new ones start
- **C.** One extra new pod starts; an old one is removed only once a new one is ready, so at least 4 are always ready
- **D.** New pods start, but old ones are never removed

### Q2 · Apply

The 3.0.0 rollout is stuck with one crashing pod while the 2.0.0 pods keep serving. Which command returns the Deployment to 2.0.0?

- **A.** `kubectl rollout undo deployment/api`
- **B.** `kubectl delete pods -l app=api`
- **C.** `kubectl rollout restart deployment/api`
- **D.** `kubectl rollout pause deployment/api`

### Q3 · Analyse

After `kubectl rollout undo`, `api.yaml` in Git still says `ob-shop-api:3.0.0`. A teammate later runs `kubectl apply -f api.yaml` for an
unrelated change. What happens?

- **A.** Nothing changes: undo is permanent
- **B.** The apply fails with a conflict
- **C.** Only the unrelated change is applied
- **D.** The Deployment rolls out 3.0.0 again

### Q4 · Recall

What is the main drawback of the **Recreate** strategy?

- **A.** It needs twice the pods
- **B.** There's a gap with no pods serving between the old and the new version
- **C.** It can't be rolled back
- **D.** It ignores readiness probes

### Q5 · Apply

Blue (2.0.0) and green (3.0.0) both run with 2 ready pods; the Service `shop` selects `color: blue`. How do you release green to
everyone at once?

- **A.** `kubectl patch service shop -p '{"spec":{"selector":{"app":"shop","color":"green"}}}'`
- **B.** `kubectl scale deployment shop-blue --replicas=0`
- **C.** `kubectl rollout restart deployment/shop-green`
- **D.** Delete the Service and create a new one

### Q6 · Recall

What happens when a Deployment exceeds its `progressDeadlineSeconds`?

- **A.** Kubernetes rolls back to the previous revision
- **B.** The Deployment is deleted
- **C.** Its `Progressing` condition becomes `False` with reason `ProgressDeadlineExceeded`; nothing is undone
- **D.** All new pods are force-restarted

### Q7 · Analyse

The Service `checkout` selects `app: checkout`. `checkout-stable` (2.0.0) has 3 ready pods with that label, `checkout-canary` (3.0.0)
has 1. Roughly what share of requests reaches 3.0.0?

- **A.** 50 %
- **B.** 25 %
- **C.** 10 %
- **D.** 0 %: the canary needs its own Service

### Q8 · Recall

Why are replica-based canaries called "coarse"?

- **A.** They only work with Recreate
- **B.** They ignore readiness
- **C.** They need a load balancer per version
- **D.** The share depends on pod counts: 1 % would need 100 pods

### Q9 · Apply

A rollout never finishes; the new pod is `Pending` with `FailedScheduling … 2 Insufficient memory`, and the manifest says
`requests: memory: 256Gi`. What's the fix?

- **A.** Add two more nodes
- **B.** Set `maxUnavailable: 2`
- **C.** Correct the unit: `256Mi` (or whatever the app really needs, in `Mi`)
- **D.** Delete the old ReplicaSet

### Q10 · Recall

Which command holds a rollout halfway so you can check the new pods first?

- **A.** `kubectl rollout status`
- **B.** `kubectl rollout pause`
- **C.** `kubectl scale --replicas=0`
- **D.** `kubectl cordon`

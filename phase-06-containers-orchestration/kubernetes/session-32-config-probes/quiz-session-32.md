# Quiz — Session 32: ConfigMaps, Secrets, Probes and Resources

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

You change a ConfigMap that a Deployment uses through `envFrom`. What do the **running** pods see?

- **A.** The new values within a minute
- **B.** The new values immediately
- **C.** An error until they restart
- **D.** The old values, until the pods are restarted

### Q2 · Apply

You've applied a new `DISCOUNT_PERCENT` in `shop-config`. Which command makes the API use it, without downtime?

- **A.** `kubectl rollout restart deployment/api`
- **B.** `kubectl delete deployment api`
- **C.** `kubectl edit configmap shop-config`
- **D.** `kubectl scale deployment api --replicas=0`

### Q3 · Analyse

A pod's **readiness** probe starts failing (its database is unreachable). What does Kubernetes do?

- **A.** Restarts the container after 3 failures
- **B.** Deletes the pod and creates a new one
- **C.** Removes the pod from the Service's endpoints until the probe passes again, without restarting it
- **D.** Nothing at all

### Q4 · Recall

`kubectl get secret db-credentials -o yaml` shows values like `c2hvcA==`. What does that mean for security?

- **A.** They're encrypted with the cluster's key
- **B.** They're only base64-encoded: anyone who can read the Secret can decode them
- **C.** They're hashed, so the original can't be recovered
- **D.** They're placeholders; the real values are on the nodes

### Q5 · Apply

A Deployment's pods restart every 20 seconds; events say `Liveness probe failed: HTTP probe failed with statuscode: 404`. The app
serves `/healthz`. What's the fix?

- **A.** Remove the readiness probe
- **B.** Increase the memory limit
- **C.** Add a startup probe of 10 minutes
- **D.** Change the liveness probe's path to `/healthz`

### Q6 · Recall

A container uses more memory than its **limit**. What happens?

- **A.** It's throttled
- **B.** The kernel kills it: `OOMKilled`, exit code 137
- **C.** It's moved to a bigger node
- **D.** Its requests are raised automatically

### Q7 · Analyse

A pod's only container has `requests: cpu 50m, memory 64Mi` and `limits: cpu 500m, memory 128Mi`. What is its QoS class?

- **A.** Burstable
- **B.** Guaranteed
- **C.** BestEffort
- **D.** Critical

### Q8 · Recall

A ConfigMap is mounted as a volume (without `subPath`). You change it. When does the file inside the running pod change?

- **A.** Never: files are copied at start
- **B.** Only after `kubectl rollout restart`
- **C.** Within about a minute, when the kubelet refreshes it
- **D.** Immediately, on every read

### Q9 · Apply

The app should log its own pod name. How do you give it the name?

- **A.** Hard-code it in the image
- **B.** Put it in a ConfigMap
- **C.** Read it from the node's hostname file
- **D.** An env var with `valueFrom.fieldRef.fieldPath: metadata.name` (the downward API)

### Q10 · Recall

What does `cpu: 50m` in a request mean?

- **A.** 50 millicores: 5 % of one vCPU
- **B.** 50 MB of CPU cache
- **C.** 50 % of the node's CPU
- **D.** 50 minutes of CPU time per hour

# Quiz — Session 40: Mini Project 5B and the Phase 6 Assignment

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

In the shop release, which object runs PostgreSQL, and why?

- **A.** A Deployment, because it's easier to scale
- **B.** A DaemonSet, so every node has a database
- **C.** A Job, because it runs once
- **D.** A StatefulSet: stable name `shop-db-0` and its own PersistentVolumeClaim that follows the pod

### Q2 · Apply

How does the chart get the database password without it ever being in Git?

- **A.** `values-shop.yaml` has `db.password`, encrypted with base64
- **B.** The chart generates a random password at every upgrade
- **C.** A Secret `db-credentials` is created with `kubectl`; the chart references it (`db.existingSecret`) through `secretKeyRef`
- **D.** The password is baked into the image

### Q3 · Analyse

With autoscaling on, the api Deployment template has **no** `replicas:` field. Why?

- **A.** The HPA owns the replica count; a fixed `replicas:` would reset it on every `helm upgrade`
- **B.** Helm doesn't support `replicas:`
- **C.** Restricted Pod Security forbids it
- **D.** It's a mistake in the chart

### Q4 · Recall

Which NetworkPolicies does `ob-shop` 1.0.0 create?

- **A.** One policy allowing everything
- **B.** Default-deny ingress, then web from the `traefik` namespace, api from web, db from api
- **C.** Only a policy for the database
- **D.** None: Traefik handles security

### Q5 · Apply

During Part E, why does the `rush` Deployment run in the `traefik` namespace rather than in `shop`?

- **A.** `shop` has no CPU left
- **B.** Busybox is blocked by restricted Pod Security everywhere
- **C.** Helm owns the `shop` namespace
- **D.** The NetworkPolicies only let traffic into web from the `traefik` namespace: the rush must come through the front door

### Q6 · Recall

After the Fix-it's upgrade, `/api/products` returns 503 and the api pods go `0/1`. Which command showed **exactly** what changed?

- **A.** `diff` of `helm get manifest shop --revision N-1` and the current manifest
- **B.** `kubectl get events`
- **C.** `kubectl top pods`
- **D.** `helm lint`

### Q7 · Analyse

You found the wrong label in `shop-db-from-api`. Why is the right fix "correct the template, `helm upgrade`, commit" rather than
`helm rollback`?

- **A.** `helm rollback` doesn't work for NetworkPolicies
- **B.** Rollback deletes the database
- **C.** A rollback fixes the cluster, but the chart in Git still has the bug, and the next upgrade brings the outage back
- **D.** Upgrades are faster than rollbacks

### Q8 · Recall

In the assignment, how must `deals-secret` reach the cluster?

- **A.** Committed as `k8s/secret.yaml`
- **B.** Created with `kubectl create secret generic` in the Killercoda terminal, never in the repository
- **C.** Put in `DESIGN.md`
- **D.** As a ConfigMap value

### Q9 · Apply

The assignment's `deals-web` must run read-only, but nginx needs to write temporary files. What do you add?

- **A.** `readOnlyRootFilesystem: false`
- **B.** `privileged: true`
- **C.** Run it as root
- **D.** An `emptyDir` volume mounted at `/tmp`

### Q10 · Recall

What must you do at the end of the Kubernetes track (Part H)?

- **A.** Nothing: the free plan covers it forever
- **B.** Stop the EC2 instances in the console
- **C.** `kops delete cluster --yes`, then empty and delete the state store bucket, and check that no EC2, EBS, load balancer or S3
  resources remain
- **D.** Delete the namespaces only

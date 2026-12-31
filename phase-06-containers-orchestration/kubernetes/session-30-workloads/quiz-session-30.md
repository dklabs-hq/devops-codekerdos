# Quiz — Session 30: Workloads — Pods, ReplicaSets, Deployments

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

You delete a pod that you created with `kubectl run hello --image=…`. What happens?

- **A.** Nothing recreates it: a bare pod has no controller
- **B.** The scheduler starts it again on another node
- **C.** The kubelet restarts it within 10 seconds
- **D.** The Deployment controller recreates it

### Q2 · Apply

A pod labelled `app: hello` is already running. You apply a ReplicaSet with `replicas: 3` and the selector `app: hello`. How many
**new** pods does the ReplicaSet create?

- **A.** 3
- **B.** 4
- **C.** 0
- **D.** 2

### Q3 · Recall

What does `kubectl rollout history deployment/api` list?

- **A.** Every `kubectl` command ever run against the Deployment
- **B.** One revision per change of the pod template, with its change-cause
- **C.** The pods' restart counts
- **D.** The events of the last hour

### Q4 · Analyse

New pods show `ImagePullBackOff`; the events say `Failed to pull image "ghcr.io/ravi/ob-shop-api:2.0": … not found`. The registry
lists `1.0.0`, `2.0.0` and `3.0.0`. What's wrong?

- **A.** The nodes have no internet access
- **B.** The registry needs a password
- **C.** The tag `2.0` doesn't exist: tags are exact strings, and the image is `2.0.0`
- **D.** The Deployment has too many replicas

### Q5 · Apply

You want a starting YAML for a pod without typing it from memory and without creating anything. Which command?

- **A.** `kubectl run hello --image=… --dry-run=client -o yaml`
- **B.** `kubectl get pod hello -o yaml`
- **C.** `kubectl explain pod`
- **D.** `kubectl apply --dry-run=server -f pod.yaml`

### Q6 · Recall

After upgrading the `api` Deployment from 1.0.0 to 2.0.0, there are two ReplicaSets: one with 4 pods, one with 0. Why is the empty one
kept?

- **A.** It's a bug in the controller
- **B.** It holds the old pods' logs
- **C.** It reserves capacity for a surge
- **D.** It's the 1.0.0 template, kept so `kubectl rollout undo` can scale it back up

### Q7 · Analyse

`deployment.yaml` says `replicas: 4`. A colleague runs `kubectl scale deployment api --replicas=6`. Later you run
`kubectl apply -f deployment.yaml` without changing the file. How many replicas are there?

- **A.** 6
- **B.** 10
- **C.** 4
- **D.** It depends on the HPA

### Q8 · Recall

What does `kubectl delete namespace ob-0602` delete?

- **A.** Only the namespace object; its pods move to `default`
- **B.** The namespace and every object in it
- **C.** Only the pods in it
- **D.** Nothing, as long as Deployments exist in it

### Q9 · Apply

Which command lists the pods in `ob-0602` whose `tier` label is `backend` **or** `frontend`?

- **A.** `kubectl get pods -n ob-0602 -l tier=backend,tier=frontend`
- **B.** `kubectl get pods -n ob-0602 --field-selector tier=backend`
- **C.** `kubectl get pods -n ob-0602 -L tier`
- **D.** `kubectl get pods -n ob-0602 -l 'tier in (backend,frontend)'`

### Q10 · Recall

Which field of an existing Deployment can't be changed?

- **A.** `spec.selector`
- **B.** `spec.replicas`
- **C.** `spec.template.spec.containers[].image`
- **D.** `metadata.annotations`

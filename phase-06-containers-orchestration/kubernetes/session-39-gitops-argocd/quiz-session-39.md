# Quiz — Session 39: GitOps with Argo CD

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which statement describes **pull-based** GitOps, as Argo CD does it?

- **A.** A CI pipeline runs `kubectl apply` against the cluster after every merge
- **B.** Developers run `helm upgrade` from their laptops, then commit the values file
- **C.** Git pushes manifests to the cluster through a webhook that runs `kubectl`
- **D.** A controller inside the cluster fetches the desired state from Git and keeps applying it, so nothing outside needs cluster credentials

### Q2 · Analyse

`argocd app get shop-0612` shows `Sync Status: Synced` and `Health Status: Degraded`. What does that mean?

- **A.** The cluster matches Git, but what Git describes isn't working (for example, pods crash)
- **B.** Argo CD can't reach Git
- **C.** Someone changed the cluster by hand
- **D.** The sync is still running

### Q3 · Apply

With `selfHeal: true`, you ran `kubectl scale deployment shop-api --replicas 4` in lab 0612. What happened, and what is the right way
to get 4 replicas?

- **A.** The scale stays until the next Git change; that's the right way
- **B.** Argo CD deleted the Deployment; recreate it with `kubectl`
- **C.** The Application was disabled; enable it in the UI
- **D.** It was reverted to the replica count in Git within seconds; change `api.replicas` in the values file and push

### Q4 · Recall

What does `prune: true` do?

- **A.** Deletes old ReplicaSets
- **B.** Deletes objects from the cluster when they are removed from Git
- **C.** Removes unused images from the nodes
- **D.** Shortens the Application history

### Q5 · Apply

You pushed a change one minute ago and `argocd app get` still shows the old commit. What do you do?

- **A.** `argocd app get <app> --refresh`: Argo CD polls Git only every few minutes (a webhook makes it instant)
- **B.** Restart the repo-server
- **C.** `kubectl apply` the change yourself
- **D.** Delete and recreate the Application

### Q6 · Analyse

In lab 0612's Fix-it, the sync stayed `Running` with `waiting for completion of hook batch/Job/db-migrate` and the Job's pod was stuck
in `ContainerCreating` (`configmap "migrations-0042" not found`). Why?

- **A.** The busybox image was missing
- **B.** The Job had `backoffLimit: 0`
- **C.** The ConfigMap was a normal resource (Sync phase), but the PreSync Job that mounts it runs **before** the Sync phase
- **D.** Argo CD can't create ConfigMaps

### Q7 · Recall

What does `argocd.argoproj.io/sync-wave: "-1"` on a resource mean?

- **A.** The resource is applied last
- **B.** The resource is applied before wave 0, and Argo CD waits for it to be healthy before the next wave
- **C.** The resource is never pruned
- **D.** The resource is a PreSync hook

### Q8 · Apply

Ravi tries to create an Application in project `shop` that deploys to `kube-system`. What stops him, and where is that set?

- **A.** Kubernetes RBAC on the `kube-system` namespace
- **B.** Nothing: Argo CD can deploy anywhere
- **C.** The ApplicationSet's template
- **D.** The AppProject's `destinations`: Argo CD refuses with `do not match any of the allowed destinations in project 'shop'`

### Q9 · Recall

In lab 0613, why does `shop-dev` sync by itself while `shop-prod` waits for a person, although both come from one ApplicationSet?

- **A.** The prod values file disables syncing
- **B.** A `templatePatch` adds `automated` sync only when the folder is `dev`
- **C.** Prod is in another project
- **D.** Argo CD never auto-syncs namespaces whose name contains `prod`

### Q10 · Analyse

Renaming `gitops/envs/prod` to `gitops/envs/production` deleted everything running in `shop-prod`. Which change prevents a disappearing
folder from deleting workloads?

- **A.** `syncPolicy.preserveResourcesOnDeletion: true` on the ApplicationSet
- **B.** `prune: false` on the root Application
- **C.** Removing the `env` label from the template
- **D.** `goTemplateOptions: ["missingkey=error"]`

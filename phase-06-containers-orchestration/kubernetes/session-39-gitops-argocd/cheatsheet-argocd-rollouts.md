# Cheat Sheet — Argo CD, Image Updater and Argo Rollouts

> Phase 6 · Kubernetes track. Argo CD 3.6, Image Updater 1.5 and Argo Rollouts 1.11 as used in labs 0612–0615. Every `argocd`
> command assumes `ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"` (each lab's `env.sh` sets it).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🐙 Argo CD: Log In and Look Around

| Command | What it does |
|---|---|
| `argocd login --username admin --password "$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)"` | Log in (session valid 24 hours) |
| `argocd account get-user-info` | Who am I, am I logged in |
| `kubectl port-forward svc/argocd-server -n argocd 8080:80` → http://localhost:8080 | The web UI |
| `argocd app list` | Every Application: sync status, health, sync policy |
| `argocd app get <app> [--refresh] [--show-operation]` | Details; look at Git now; the running or last operation |
| `argocd app diff <app>` | What a sync would change (exit code 1 when there is a difference) |
| `argocd app manifests <app>` · `argocd app resources <app>` · `argocd app history <app>` | Rendered YAML · objects · past syncs |
| `kubectl get events -n argocd --field-selector involvedObject.name=<app>` | What Argo CD did, including self-heal |

## 🐙 Argo CD: Change Things (Through Git)

| Command | What it does |
|---|---|
| `git commit … && git push` then `argocd app get <app> --refresh` | The normal way to change anything |
| `argocd app sync <app>` · `argocd app wait <app> --sync --health --operation --timeout 240` | Sync now · wait for the result |
| `argocd app terminate-op <app>` | Stop a stuck sync |
| `git revert --no-edit HEAD && git push` | Roll back (`argocd app rollback` is refused while auto-sync is on) |
| `argocd app delete <app> --yes --wait` | Delete the Application (with the finalizer: and what it deployed) |
| `argocd app actions list <app> --kind Rollout` · `argocd app actions run <app> resume --kind Rollout --resource-name <name>` | Resource actions |

## 🐙 Annotations and Fields You Used

| Where | What it does |
|---|---|
| `syncPolicy.automated: {prune: true, selfHeal: true}` | Sync by itself, delete what left Git, undo manual changes |
| `argocd.argoproj.io/sync-wave: "-1"` | Apply earlier; each wave must be healthy before the next |
| `argocd.argoproj.io/hook: PreSync` / `PostSync` + `hook-delete-policy: BeforeHookCreation` | Run at that moment of every sync; keep the last one for its logs |
| `finalizers: [resources-finalizer.argocd.argoproj.io]` | Deleting the Application deletes its resources |
| `helm.releaseName` · `helm.valueFiles` (relative to the chart folder) | Object names · per-environment values |

## 🐙 Projects, Root App, ApplicationSets

| Command / field | What it does |
|---|---|
| `argocd proj get <project>` | Repos, destinations, allowed and blocked kinds, roles |
| `kubectl apply -f gitops/root.yaml` | Bootstrap: the root Application deploys `gitops/apps/` (once, ever) |
| `argocd appset generate <file>` | Dry run: which Applications would this ApplicationSet create? |
| `kubectl annotate applicationset <name> -n argocd argocd.argoproj.io/application-set-refresh=true --overwrite` | Re-read Git now |
| `generators: - git: directories: - path: gitops/envs/*` · `{{.path.basename}}` · `{{.path.path}}` | One Application per folder |
| `templatePatch` | Vary generated Applications (auto-sync only for dev) |
| `syncPolicy.preserveResourcesOnDeletion: true` | Deleting a generated Application leaves its workloads running |

## 🔐 Access Control

| Command / field | What it does |
|---|---|
| `accounts.<name>: login` (argocd-cm) · `argocd account list` | A local user |
| `argocd account update-password --account <name> --current-password … --new-password …` | Set a user's password (as admin) |
| `p, role:<r>, applications, sync, <project>/<app>, allow` · `g, <user>, role:<r>` | A permission · a role for a user |
| `argocd admin settings rbac can <who> <action> <resource> <object> -n argocd` | Test a rule offline |
| `argocd --config <file> login --username <user> …` | A second identity, your own login untouched |
| `argocd proj role create-token <proj> <role> --expires-in 1h --token-only` | A short-lived token for a pipeline |
| `argocd app sync <app> --auth-token "$TOKEN"` · `argocd proj role delete-token <proj> <role> <iat>` | Use it · revoke it |

## 🖼️ Image Updater

| Command / field | What it does |
|---|---|
| `kubectl get imageupdater -n argocd` | Applications and images watched, last check, ready |
| `kubectl logs deployment/argocd-image-updater-controller -n argocd --since=5m` | `Found N tags`, `Setting new image`, `Committing …` |
| `imageName: <repo>:3.x` · `allowTags: regexp:^3[.][0-9]+[.][0-9]+$` | Semver constraint · exact image-tag pattern |
| `manifestTargets.helm.name` / `.tag` | Which Helm parameters to change |
| `writeBackConfig.method: git:secret:<secret>` · `gitConfig.writeBackTarget: helmvalues:/<file>` · `pullRequest: github: {}` | Write to Git, this file, as a pull request |

## 🚦 Argo Rollouts

| Command | What it does |
|---|---|
| `kubectl argo rollouts get rollout <name> -n <ns> [--watch]` | Steps, weights, images, ReplicaSets, analysis |
| `kubectl argo rollouts promote <name> -n <ns>` · `abort` · `retry rollout` | Continue past a pause · stop the canary · start again |
| `kubectl get analysisruns -n <ns>` | Every analysis: `Successful`, `Failed`, `Error`, `Inconclusive` |
| `kubectl get analysisruns -n <ns> --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].status.metricResults[0].measurements[*].value}'` | What the last analysis measured |
| `steps: setWeight · pause: {duration: 30s} · pause: {} · analysis` | Release plan (`pause: {}` waits for a person) |
| `interval` · `count` · `successCondition: result[0] >= 0.95` · `failureLimit` · `consecutiveErrorLimit` | Analysis settings |

## 🧹 Removing It All (Order Matters)

```text
argocd app delete root --yes --wait          (Applications first: finalizers need their controllers)
kubectl delete namespace <namespaces the ApplicationSet left running>
helm uninstall argocd-image-updater argocd -n argocd ; helm uninstall argo-rollouts -n argo-rollouts
kubectl delete crd <the Argo CRDs>           (Helm keeps CRDs on purpose)
kubectl delete namespace argocd argo-rollouts
```

> 🔐 Passwords live in `~/codekerdos/labs/secrets/` (700/600), tokens only in variables or Kubernetes Secrets, never in Git, chats
> or AI tools. Revoke the fine-grained token when the labs are done.

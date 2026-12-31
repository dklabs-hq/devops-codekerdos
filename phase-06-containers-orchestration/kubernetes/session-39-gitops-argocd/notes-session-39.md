# Session Notes — Session 39: GitOps with Argo CD

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 39 of 42 (11 of 14 in the Kubernetes track) | [0612](0612-argocd-gitops-fundamentals.md) · [0613](0613-app-of-apps-applicationsets.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

**GitOps** puts the desired state of the cluster in **Git** and lets **Argo CD**, inside the cluster, pull it and keep the cluster
equal to it (auto-sync, **prune**, **self-heal**), ordered by **sync waves** and **hooks**; an **AppProject** fences each team in, one
**root** Application bootstraps everything, and an **ApplicationSet** turns every environment folder into an Application.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 38 recap; push vs pull deployments; the four GitOps principles |
| 0:10–0:22 | 0612 Steps 0–2: Argo CD from its Helm chart, the CLI, a new admin password (and the UI through port-forward) |
| 0:22–0:45 | 0612 Steps 3–5: the first Application, the GitOps loop (Git change, self-heal, prune), sync waves and hooks |
| 0:45–0:55 | 0612 Fix-it: a sync stuck on a PreSync hook |
| 0:55–1:00 | 0612 `verify.sh` and cleanup (Argo CD stays) |
| 1:00–1:30 | 0613 Steps 0–3: Project, ApplicationSet, root; prod by hand; promotion through a pull request |
| 1:30–1:45 | 0613 Fix-it: a renamed folder deletes production |
| 1:45–2:00 | 0613 `verify.sh`; stretch steps as homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **GitOps** | Declarative, versioned in Git, **pulled** by the cluster, continuously reconciled | No pipeline or laptop needs cluster credentials |
| **Application** | Repo + revision + path (+ Helm values) → cluster + namespace | Applied once with `kubectl`; later from Git |
| **Sync status / health** | Matches Git? / Actually works? | `Synced` + `Degraded` is possible |
| **Auto-sync · prune · self-heal** | Apply Git changes · delete what left Git · undo manual changes | `syncPolicy.automated: {prune: true, selfHeal: true}` |
| **Refresh** | Look at Git now instead of at the next poll (~3 min) | `argocd app get <app> --refresh`; webhooks in production |
| **Sync waves** | Lower waves applied, and healthy, first | `argocd.argoproj.io/sync-wave: "-1"` |
| **Hooks** | `PreSync`, `PostSync`, `SyncFail` resources (usually Jobs) | A hook that never finishes blocks the sync |
| **AppProject** | Allowed repos, destinations, resource kinds; roles | `clusterResourceWhitelist: []` = no cluster objects |
| **App of apps** | A root Application whose folder holds Argo CD objects | The last `kubectl apply` |
| **ApplicationSet** | Generator + template → Applications | `git directories`, `goTemplate`, `templatePatch` |
| **preserveResourcesOnDeletion** | Generated apps lose the cascade finalizer | A disappearing folder no longer deletes workloads |

![Argo CD GitOps loop](images/0612-argocd-gitops.svg)

![App of apps and ApplicationSet](images/0613-app-of-apps.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `helm upgrade --install argocd argo/argo-cd --version 10.21.2 -n argocd -f platform/argocd-values.yaml` | Install or update Argo CD |
| `export ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"` | The CLI reaches Argo CD through a port-forward (no public address) |
| `argocd admin initial-password -n argocd` · `argocd account update-password` | First password · replace it |
| `argocd app list` · `argocd app get <app> [--refresh] [--show-operation]` | Overview · details (and the running operation) |
| `argocd app diff <app>` · `argocd app sync <app>` · `argocd app wait <app> --health` | What would change · apply · wait |
| `argocd app terminate-op <app>` | Stop a stuck sync |
| `argocd app delete <app> --yes --wait` | Delete it (and, with the finalizer, what it deployed) |
| `argocd proj get <project>` | A Project's rules |
| `argocd appset generate <file>` | Show the Applications an ApplicationSet would create (dry run) |
| `kubectl annotate applicationset <name> -n argocd argocd.argoproj.io/application-set-refresh=true` | Re-read Git now |
| `kubectl get events -n argocd --field-selector involvedObject.name=<app>` | What Argo CD did, and when (self-heal shows here) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Applying the Application before pushing | `ComparisonError … no such file` | Argo CD reads GitHub, not your laptop: push first |
| Fixing the cluster with `kubectl` while self-heal is on | Your change disappears in seconds | Change Git |
| `argocd app rollback` with auto-sync | Refused (and would be undone anyway) | `git revert` |
| A PreSync hook that needs a normal resource | The hook waits forever | Make that resource a hook in an earlier wave |
| Expecting instant syncs | Up to ~3 minutes of waiting | `--refresh`, or a webhook |
| Renaming an environment folder | The ApplicationSet deletes the old app and its workloads | `preserveResourcesOnDeletion: true`; rename with care |
| `CreateNamespace=true` in a fenced project | `resource :Namespace is not permitted` | The platform team creates namespaces |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Argo CD manages itself and every platform add-on from Git; one bootstrap Application per cluster; SSO instead of local users.
- GitHub webhooks for instant syncs; sync windows and manual syncs for production; notifications to the team channel.
- Pipelines build images and **commit** the new tag (or let Image Updater do it, lab 0614); they never run `kubectl` against prod.
- ApplicationSets for many clusters and preview environments, always with deletion protection on anything that matters.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: An ApplicationSet From a Prompt

```text
Write an Argo CD ApplicationSet that creates one Application per folder under gitops/envs/ in my repository, deploying the Helm chart in charts/ob-shop with that folder's values.yaml into a namespace named shop-<folder>. Only dev should sync automatically.
```

**Prove it:** save the answer to a file and run `argocd appset generate <file>`: it prints the Applications it **would** create, without
creating them. Typical AI errors: `{{path.basename}}` (the old template syntax) mixed with `goTemplate: true`, which needs
`{{.path.basename}}`; `valueFiles` paths relative to the repository root instead of to the chart; `automated` sync for every
environment because "only dev" needs `templatePatch`; `CreateNamespace=true` that your Project refuses; and no word about what happens
when a folder is renamed. Never paste kubeconfigs, the admin password or tokens into the prompt.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is GitOps, and how is pull-based deployment different from a pipeline running `kubectl apply`?
2. An Application is `Synced` but `Degraded`. What does that tell you?
3. What do `prune` and `selfHeal` do? When would you leave them off?
4. How do sync waves and hooks work? Give a real use for a PreSync hook, and a way it can go wrong.
5. Why use an AppProject? What would you restrict for a product team?
6. What is the app-of-apps pattern? How does an ApplicationSet differ from it?
7. How do you promote a change from dev to prod with Argo CD?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Argo CD core concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/) · [Automated sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) · [Sync waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/) · [ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/) · [OpenGitOps](https://opengitops.dev/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 40 — **Argo CD operations and progressive delivery**: access control, automatic image updates, and canaries
that judge themselves.

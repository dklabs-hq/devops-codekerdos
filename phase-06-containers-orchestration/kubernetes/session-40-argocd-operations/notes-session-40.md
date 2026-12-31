# Session Notes — Session 40: Argo CD Operations and Progressive Delivery

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 40 of 42 (12 of 14 in the Kubernetes track) | [0614](0614-argocd-rbac-image-updater.md) · [0615](0615-argo-rollouts-canary-analysis.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Argo CD needs its own **access control** (local accounts or **SSO**, `policy.csv` roles, **project role tokens** for pipelines);
**Image Updater** turns new registry tags into **pull requests**, so even automatic updates go through Git; and **Argo Rollouts**
releases a new version to a few pods first, asks **Prometheus** whether it's healthy, and **aborts** on bad numbers by itself.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:08 | Quiz 39 recap; who may change prod through Argo CD?; push-button releases vs progressive delivery |
| 0:08–0:25 | 0614 Steps 0–2: account `ravi`, `policy.csv`, `rbac can`, a project role token for CI |
| 0:25–0:45 | 0614 Step 3: Image Updater, a fine-grained token, the `ImageUpdater` resource, release 3.1.0 → pull request → dev |
| 0:45–0:55 | 0614 Fix-it: a tag filter that matches nothing |
| 0:55–1:00 | 0614 `verify.sh` |
| 1:00–1:30 | 0615 Steps 0–4: Rollouts and the plugin; the API as a Rollout with Prometheus; a good release; a bad release that aborts itself |
| 1:30–1:42 | 0615 Fix-it: a query that returns nothing |
| 1:42–1:50 | 0615 `verify.sh` |
| 1:50–2:00 | 0615 Cleanup: remove Argo CD, Rollouts and Image Updater in the right order |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Local account** | `accounts.<name>: login` in `argocd-cm` | For labs and break-glass; SSO for people |
| **policy.csv** | `p, subject, resource, action, project/object, effect` · `g, user, role` | `policy.default: ""` = no access by default |
| **rbac can** | `argocd admin settings rbac can <who> <action> <resource> <object>` | Test rules offline before relying on them |
| **Project role** | A role inside an AppProject, with JWT tokens that expire | `argocd proj role create-token … --expires-in 1h` |
| **Image Updater** | Watches a registry; writes newer tags back to Git (or the Application) | `ImageUpdater` resource: `imageName` constraint, `allowTags`, Helm targets |
| **Write-back** | `git:secret:<name>` + `pullRequest: github: {}` | Reviewed, traceable automatic updates |
| **Fine-grained token** | One repository, minimal permissions, short expiry | Still needed for robots outside GitHub (better: a GitHub App) |
| **Rollout** | A Deployment with release steps | `setWeight`, `pause`, `analysis` |
| **AnalysisTemplate / Run** | A query and a threshold / one execution | `Failed` or `Error` → abort |
| **failureLimit / consecutiveErrorLimit** | Bad measurements allowed / unevaluable measurements in a row allowed | Empty query result = error, not success |
| **Abort vs revert** | Rollouts fixes the cluster; you fix Git | Argo CD shows `Synced` + `Degraded` in between |

![Access control and image updates](images/0614-rbac-image-updater.svg)

![Argo Rollouts canary with analysis](images/0615-rollouts-canary.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `argocd account list` · `argocd account update-password --account <name>` | Accounts · set a user's password (as admin) |
| `argocd admin settings rbac can <who> <action> <resource> <object> -n argocd` | Test an RBAC rule |
| `argocd --config <file> login …` | A second identity without losing your own login |
| `argocd proj role create-token <proj> <role> --expires-in 1h --token-only` · `delete-token` | Short-lived pipeline token · revoke it |
| `argocd app sync <app> --auth-token "$TOKEN"` | Act with a token instead of your login |
| `kubectl get imageupdater -n argocd` · `kubectl logs deployment/argocd-image-updater-controller -n argocd` | Image Updater status · what it found |
| `kubectl argo rollouts get rollout <name> -n <ns> [--watch]` | A Rollout's steps, weights, images, analysis |
| `kubectl get analysisruns -n <ns>` | Every analysis and its phase |
| `argocd app actions run <app> resume\|retry\|abort --kind Rollout --resource-name <name>` | Drive a Rollout through Argo CD |
| `kubectl get --raw "/api/v1/namespaces/<ns>/services/prometheus:9090/proxy/api/v1/query?query=…"` | Ask Prometheus through the API server |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `policy.default: role:admin` "to make it work" | Everyone can do everything | No default; explicit roles per project |
| Long-lived tokens for pipelines | A leaked token works forever | `--expires-in`, store as an environment secret, rotate |
| Image Updater with `method: argocd` for everything | Changes that Git doesn't know about | `git` write-back, pull requests where review matters |
| `allowTags` written for Git tags | "No newer version" forever, silently | Filter **image** tags; check `Found N tags` in the log |
| An analysis query nobody tested | Every release aborts (or worse, nothing is measured) | Run the query in Prometheus first |
| Leaving Git on the bad version after an abort | Desired state lies; the next sync is confusing | `git revert` (roll forward) |
| `helm uninstall` before deleting Applications | Objects with finalizers hang forever | Delete Applications first, then controllers, then CRDs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- SSO with group-based roles; `admin` disabled; RBAC changes reviewed like code (they are code: values files in Git).
- Image Updater as a GitHub App; automatic updates for dev and staging, people promote to prod.
- Canaries on real traffic through a traffic router (Gateway API plugin, service mesh), with several metrics and notifications on
  abort; Phase 8 builds the metrics (RED, latency percentiles) that real analyses use.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: A Canary Analysis From a Prompt

```text
Write an Argo Rollouts AnalysisTemplate that checks the success rate of my canary with Prometheus and aborts if it drops below 95 %. My canary pods are behind the Service api-canary in namespace ob-0615.
```

**Prove it:** before applying anything, run the AI's query with `promq` (lab 0615's helper). Typical AI errors: metrics that don't
exist in your Prometheus (`http_requests_total`, `istio_requests_total`), a label named after the **Service** (the Fix-it's bug),
`successCondition: result >= 0.95` (the result is a **list**: `result[0]`), no `count` (a step analysis that never finishes), no
thought about what an empty result does. A query that returns `[]` is not proof of health. Share only metric names and labels with an
AI tool, never Prometheus URLs with credentials, tokens or kubeconfigs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you give a developer access to deploy to dev but not to prod in Argo CD?
2. How should a CI pipeline authenticate to Argo CD, if at all?
3. What does Argo CD Image Updater do, and why write back to Git instead of changing the Application?
4. When is a fine-grained personal access token still the right choice, and what would you prefer?
5. How does a canary with Argo Rollouts differ from a Deployment's rolling update?
6. What happens when an analysis fails? What do you do in Git afterwards, and why?
7. Your analysis aborts every release although the canary looks fine. Where do you look?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Argo CD RBAC](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/) · [Projects and roles](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/) · [Argo CD Image Updater](https://argocd-image-updater.readthedocs.io/en/stable/)
- [Argo Rollouts: canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/) · [Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/) · [Prometheus provider](https://argo-rollouts.readthedocs.io/en/stable/analysis/prometheus/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 41 — **AI Insight: AIOps**, anomaly detection in Kubernetes logs.

# Session Notes — Session 35: Helm Basics

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 35 of 40 (7 of 12 in the Kubernetes track) | [0607](0607-helm-package-deploy.md) · [Helm & kops cheat sheet](cheatsheet-helm-kops.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A **chart** packages an app's manifests as templates with **values**; installing it creates a **release** whose every change is a
numbered **revision** you can roll back to; environment differences live in small **values files** in Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 34 recap; seven YAML files with repeated settings: the problem Helm solves |
| 0:10–0:20 | Step 1: inspect the Traefik release (status, values, manifest, history, where revisions live) |
| 0:20–0:50 | Step 2: write `ob-shop` 0.1.0: `Chart.yaml`, `values.yaml`, helpers, templates, the config checksum |
| 0:50–1:05 | Step 3: `lint`, `template`, server dry run, `install` |
| 1:05–1:20 | Step 4: production values file; a settings change rolls the pods by itself |
| 1:20–1:35 | Step 5: a failed upgrade, `rollback`, `--rollback-on-failure` |
| 1:35–1:45 | Step 6: bump to 0.2.0, `package`, deploy from the `.tgz` |
| 1:45–2:00 | Fix-it: values that are silently ignored; `verify.sh`; uninstall and delete the namespace |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Chart** | `Chart.yaml` + `values.yaml` + `templates/` (+ `files/`) | `version` (chart) ≠ `appVersion` (app) |
| **Values** | Defaults in `values.yaml`, overridden by `-f file` and `--set k=v` | Later overrides win |
| **Release** | One installation, named, in a namespace | Names prefix objects: several releases per namespace |
| **Revision** | Each install/upgrade/rollback | Stored as Secrets `sh.helm.release.v1.<name>.vN` |
| **Template actions** | `.Values`, `.Release`, `.Chart`, `include`, `if`, `default`, `quote`, `toYaml`, `nindent` | `{{-` trims whitespace before |
| **`_helpers.tpl`** | Reusable snippets (`define`) | Labels and selectors in one place |
| **Config checksum** | `checksum/config: {{ include … \| sha256sum }}` in the pod template | Config change → new pods automatically |
| **`--rollback-on-failure`** | Roll back if the upgrade doesn't become healthy | Called `--atomic` before Helm 4 |
| **OCI registry** | Charts stored like images | `helm push` / `oci://ghcr.io/…` |

![Helm](images/0607-helm.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `helm list -A` · `helm status <r>` · `helm history <r>` | Releases · one release · its revisions |
| `helm get values <r> [--all]` · `helm get manifest <r>` | Your values · the YAML Helm applied |
| `helm show values <chart>` · `helm show chart <chart>` | A chart's knobs · its metadata |
| `helm lint <dir> -f values.yaml` · `helm template <r> <dir> -f …` | Check · render locally |
| `helm upgrade --install <r> <chart> -n <ns> -f values.yaml --wait` | Install or upgrade |
| `helm rollback <r> <revision>` | Back to a revision (as a new revision) |
| `helm package <dir>` · `helm push <tgz> oci://…` | Make a `.tgz` · publish it |
| `helm uninstall <r> -n <ns>` | Remove the release and its objects |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Keys the chart doesn't use (`replicaCount`) | Silently ignored | `helm show values` first; give charts a `values.schema.json` |
| Wrong indentation around `nindent` | `error converting YAML to JSON` | `helm template --debug`, count spaces |
| Version in the selector labels | Upgrades fail: selectors are immutable | Selector = name + instance only |
| Secrets in values files | Passwords in Git | Reference Secrets created separately (lab 0613) |
| `helm install` again for an existing release | `cannot re-use a name` | `helm upgrade --install` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- GitOps (Argo CD, Flux) deploys charts from Git; helmfile manages many releases.
- Charts are linted and rendered in CI (`helm lint`, `helm template | kubeconform`), published to OCI registries and signed.
- `helm diff` (plugin) shows the change before every upgrade.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Templating a Manifest

```text
Turn this Kubernetes Deployment into a Helm template: make the image repository, tag (defaulting to .Chart.AppVersion), replicas and resources configurable, use a labels helper named "ob-shop.labels", and give me the matching values.yaml.
```

(Paste `k8s/0605/api.yaml`'s Deployment.)

**Prove it:** save the files into a scratch chart, then `helm lint` and `helm template … | kubectl apply --dry-run=server -f -`.
Typical AI errors: `{{ .Values.image }}` where the values file says `image.repository`, a missing `-` that leaves blank lines or bad
indentation, `toYaml` without `nindent`, or the version label inside the selector.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What problems does Helm solve? What's a chart, a release and a revision?
2. How do you manage dev, staging and production with one chart?
3. How do you make pods restart when a ConfigMap rendered by the chart changes?
4. An upgrade failed. How do you get back, and how can you make that automatic?
5. Where does Helm store release history?
6. What goes in `Chart.yaml`'s `version` vs `appVersion`?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Using Helm](https://helm.sh/docs/intro/using_helm/) · [Chart template guide](https://helm.sh/docs/chart_template_guide/) · [Chart best practices](https://helm.sh/docs/chart_best_practices/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 36 — **Storage and scheduling**: PVCs, a PostgreSQL StatefulSet, affinity, taints and the HPA.

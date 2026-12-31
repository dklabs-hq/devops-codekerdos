# Quiz — Session 35: Helm Basics

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What's the difference between a Helm **chart** and a **release**?

- **A.** A chart is the package (templates + default values); a release is one installation of it, with a name, in a namespace
- **B.** A chart is for production, a release for testing
- **C.** They're two names for the same thing
- **D.** A release is a newer version of a chart

### Q2 · Apply

You want to see the exact YAML your chart would produce with `values-prod.yaml`, **without** touching the cluster. Which command?

- **A.** `helm install --dry-run=server shop charts/ob-shop`
- **B.** `helm get manifest shop`
- **C.** `helm template shop charts/ob-shop -f charts/values-prod.yaml`
- **D.** `helm status shop`

### Q3 · Analyse

Ravi's values file sets `replicaCount: 4`. `helm upgrade` succeeds, but the Deployment still has 2 replicas. `helm show values` lists
`api.replicas`. Why?

- **A.** Helm caches old values for an hour
- **B.** `helm upgrade` never changes replicas
- **C.** The HPA overrode it
- **D.** No template reads `replicaCount`; Helm ignores unknown keys silently. The chart's key is `api.replicas`

### Q4 · Recall

Where does Helm keep each revision of a release?

- **A.** In `~/.helm` on your laptop
- **B.** In Secrets named `sh.helm.release.v1.<release>.v<N>` in the release's namespace
- **C.** In the chart's `.tgz`
- **D.** In etcd's `helm` table

### Q5 · Apply

You want an upgrade to roll back by itself if the new pods never become healthy. Which Helm 4 flag?

- **A.** `--rollback-on-failure`
- **B.** `--force-replace`
- **C.** `--reuse-values`
- **D.** `--no-hooks`

### Q6 · Recall

In `Chart.yaml`, what's the difference between `version` and `appVersion`?

- **A.** `version` is required by Kubernetes, `appVersion` by Helm
- **B.** They must always be equal
- **C.** `version` is the chart's own version (bump it when the chart changes); `appVersion` is the app version it deploys by default
- **D.** `appVersion` selects the Kubernetes version

### Q7 · Analyse

What does the `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}` annotation in the pod
template achieve?

- **A.** It encrypts the ConfigMap
- **B.** When a setting in the ConfigMap changes, the hash changes, so the pod template changes and the pods roll out automatically
- **C.** It verifies the image's signature
- **D.** It stops anyone from editing the ConfigMap

### Q8 · Recall

What does the `-` in `{{- include "ob-shop.labels" . | nindent 4 }}` do?

- **A.** Negates the value
- **B.** Comments out the line
- **C.** Makes the include optional
- **D.** Removes the whitespace (including the newline) **before** the action

### Q9 · Apply

Production needs 3 API replicas, 20 % off and the route enabled; everything else stays as the chart's defaults. What's the Helm way?

- **A.** A small `values-prod.yaml` with only those keys, used with `-f values-prod.yaml`
- **B.** A copy of the chart for production
- **C.** Editing `values.yaml` before each production deploy
- **D.** `kubectl edit` after installing

### Q10 · Recall

What does `helm rollback shop 3` do when the release is at revision 5?

- **A.** Deletes revisions 4 and 5
- **B.** Changes the history so revision 3 is the latest
- **C.** Creates revision 6 with revision 3's configuration
- **D.** Only updates the release's notes

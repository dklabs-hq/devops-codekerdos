# Cheat Sheet — Helm and kops

> Phase 6 · Kubernetes track. Helm 4 and kops 1.37 as used in labs 0601, 0606, 0607, 0611 and 0613.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⎈ Helm: Releases

| Command | What it does |
|---|---|
| `helm list -A` | All releases |
| `helm upgrade --install <r> <chart> -n <ns> [--create-namespace] -f values.yaml` | Install or upgrade |
| `… --wait --timeout 5m` | Wait until resources are ready |
| `… --rollback-on-failure` | Roll back automatically if not healthy (was `--atomic`) |
| `… --set key=value` · `--set-string key=1.0` | One-off overrides (prefer files) |
| `helm status <r> -n <ns>` · `helm history <r> -n <ns>` | State · revisions |
| `helm get values <r> [--all]` · `helm get manifest <r> [--revision N]` | Values used · rendered YAML |
| `helm rollback <r> <N> -n <ns>` | Back to revision N (creates a new revision) |
| `helm uninstall <r> -n <ns>` | Remove the release and its objects |

## ⎈ Helm: Charts

| Command | What it does |
|---|---|
| `helm create <name>` | Starter chart |
| `helm lint <dir> [-f values.yaml]` | Check structure and templates |
| `helm template <r> <dir> -f values.yaml [--debug]` | Render locally |
| `helm install <r> <dir> --dry-run=server` | Render and validate against the cluster |
| `helm show values <chart>` · `helm show chart <chart>` | Defaults · metadata |
| `helm package <dir>` | `<name>-<version>.tgz` |
| `helm repo add <n> <url>` · `helm repo update` · `helm search repo <n>` | Chart repositories |
| `helm push <tgz> oci://ghcr.io/<owner>/charts` · `helm pull oci://… --version X` | OCI registries |

### Chart layout

```text
ob-shop/
├── Chart.yaml          # name, version (chart), appVersion (app)
├── values.yaml         # defaults
├── templates/
│   ├── _helpers.tpl    # define/include snippets (labels, selectors)
│   ├── *.yaml          # manifests with {{ }}
│   └── NOTES.txt       # printed after install
└── files/              # read with .Files.Get
```

### Template snippets

| Snippet | Meaning |
|---|---|
| `{{ .Values.api.replicas }}` · `.Release.Name` · `.Chart.AppVersion` | Values · release name · app version |
| `{{ .Values.image.tag \| default .Chart.AppVersion }}` | Fallback |
| `{{- include "ob-shop.labels" . \| nindent 4 }}` | Helper, newline, indent 4 (`{{-` trims before) |
| `{{- toYaml .Values.api.resources \| nindent 12 }}` | A values block as YAML |
| `{{ .Values.shopName \| quote }}` | Quote strings |
| `{{- if .Values.route.enabled }} … {{- end }}` | Optional objects |
| `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . \| sha256sum }}` | Roll pods when config changes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☁️ kops

| Command | What it does |
|---|---|
| `source ~/codekerdos/labs/k8s-env.sh` | Temporary AWS credentials, `KOPS_STATE_STORE`, `KOPS_CLUSTER_NAME` |
| `kops create cluster --cloud aws --zones ap-south-1a … --dns none --admin-access "$MYIP/32"` | Write a cluster spec (nothing built yet) |
| `kops update cluster --yes --admin=24h` | Build/apply in AWS and write a 24-hour admin kubeconfig |
| `kops export kubeconfig --admin=24h` | Fresh kubeconfig (`k8s-login.sh` does this) |
| `kops validate cluster --wait 15m` | Wait until healthy |
| `kops get cluster -o yaml` · `kops get ig` | The spec · instance groups |
| `kops edit cluster` · `kops edit ig nodes-ap-south-1a` | Change spec or groups (then update + rolling-update) |
| `kops set cluster spec.x=y` / `--unset` | Change one field (lists: `--unset` then `--set`) |
| `kops rolling-update cluster --yes` | Replace instances whose config changed |
| `kops upgrade cluster --kubernetes-version 1.37.4 --yes` | Write a new Kubernetes version |
| `kops reconcile cluster --yes` | Apply it: control plane first, then nodes |
| `kops delete cluster --yes` | Delete everything kops created |

### Where things live

| What | Where |
|---|---|
| Cluster spec and secrets | `s3://ob-kops-<account>-ap-south-1/ob-k8s.k8s.local/` (private, versioned, encrypted) |
| etcd backups | `…/backups/etcd/main/` and `…/events/` (hourly) |
| Your kubeconfig | `~/.kube/config`, `chmod 600`, **never shared** |
| API and SSH access | Your IP `/32` only (`k8s-myip.sh` updates it) |

> ⚠️ The cluster costs money every hour it runs. Pause it with `k8s-pause.sh` when you won't use it for a while, and delete it in
> 0613 Part H.

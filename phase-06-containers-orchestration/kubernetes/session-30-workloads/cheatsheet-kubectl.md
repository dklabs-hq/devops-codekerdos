# Cheat Sheet — kubectl

> Phase 6 · Kubernetes track. Every command here was used in labs 0601–0613. `-n <ns>` picks the namespace; `-A` means all
> namespaces.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔑 Context and Cluster

| Command | What it does |
|---|---|
| `kubectl config get-contexts` · `kubectl config current-context` | Which cluster you're talking to |
| `kubectl config set-context --current --namespace=ob-0602` | Default namespace for this context |
| `kubectl auth whoami` | Who the API thinks you are |
| `kubectl version` · `kubectl get --raw='/readyz?verbose'` | Client/server versions · API health |
| `kubectl get nodes -o wide` · `kubectl top nodes` | Nodes, IPs, versions · CPU/memory use |
| `kubectl api-resources [--api-group=apps]` | Resource names, short names, groups |
| `kubectl explain deployment.spec.strategy` | Field documentation, from the cluster |

## 📋 Look

| Command | What it does |
|---|---|
| `kubectl get pods -o wide` · `--show-labels` · `-L app` | Pods with nodes/IPs · all labels · one label as a column |
| `kubectl get pods -l app=api,tier!=db` | Filter by labels |
| `kubectl get all,cm,secret,pvc,ingress,httproute -n <ns>` | Most things in a namespace |
| `kubectl get pod <p> -o yaml` · `-o jsonpath='{.status.podIP}'` | Full object · one field |
| `kubectl get pods --watch` | Live updates (Ctrl+C to stop) |
| `kubectl describe pod <p>` | Details and **Events** (start here when stuck) |
| `kubectl get events -n <ns> --sort-by=.lastTimestamp` | What happened, in order |

## 🛠️ Create and Change

| Command | What it does |
|---|---|
| `kubectl apply -f file.yaml` · `-f dir/` | Create or update from files (declarative) |
| `kubectl diff -f file.yaml` | What `apply` would change |
| `kubectl apply --dry-run=server -f file.yaml` | Validate against the API without changing anything |
| `kubectl create deployment api --image=… --dry-run=client -o yaml` | Generate YAML to start from |
| `kubectl create configmap <c> --from-literal=K=V --from-file=f` | ConfigMap from values/files |
| `kubectl create secret generic <s> --from-literal=K=V` | Secret (never commit its YAML) |
| `kubectl label pod <p> k=v [--overwrite]` · `k-` | Add/change · remove a label |
| `kubectl patch deploy api -p '{"spec":{"replicas":3}}'` | Small targeted change |
| `kubectl delete -f file.yaml` · `kubectl delete pod <p>` | Delete |
| `kubectl delete namespace ob-06xx` | Delete a lab and everything in it |

## 🚀 Deployments

| Command | What it does |
|---|---|
| `kubectl scale deploy api --replicas=4` | Change replicas |
| `kubectl set image deploy/api api=ghcr.io/…:2.0.0` | New image → rollout |
| `kubectl rollout status deploy/api` | Wait for the rollout |
| `kubectl rollout history deploy/api` · `undo [--to-revision=N]` | Revisions · go back |
| `kubectl rollout restart deploy/api` | New pods, same spec |
| `kubectl rollout pause` / `resume deploy/api` | Batch several changes into one rollout |
| `kubectl get rs -l app=api` | ReplicaSets per revision |

## 🐞 Debug

| Command | What it does |
|---|---|
| `kubectl logs <p> [-c c] [--previous] [-f]` | Logs · of the crashed container · follow |
| `kubectl logs -l app=api --prefix --tail=20` | Logs from all matching pods |
| `kubectl exec -it <p> -- sh` · `kubectl exec <p> -- env` | Shell · one command |
| `kubectl run tmp --rm -it --image=busybox:1.37 --restart=Never -- sh` | Throwaway debug pod |
| `kubectl port-forward svc/api 8080:8080` | Local port → Service |
| `kubectl get --raw /api/v1/namespaces/NS/services/api:8080/proxy/healthz` | Call a Service through the API server |
| `kubectl get endpointslices -l kubernetes.io/service-name=api` | Which pods a Service sends to |
| `kubectl top pods [--containers]` | CPU/memory per pod |

## 🔒 Access, Scheduling, Admin

| Command | What it does |
|---|---|
| `kubectl auth can-i <verb> <res> -n <ns> --as <u> --as-group <g>` | Test permissions |
| `kubectl create token <sa> --duration=10m` | Short-lived ServiceAccount token |
| `kubectl certificate approve <csr>` | Sign a user's certificate request |
| `kubectl label node <n> k=v` · `kubectl taint node <n> k=v:NoSchedule[-]` | Label · taint (remove with `-`) |
| `kubectl cordon / drain / uncordon <n>` | Node maintenance (`drain --ignore-daemonsets --delete-emptydir-data`) |
| `kubectl get pdb,hpa,quota,limitrange -n <ns>` | Budgets, autoscalers, limits |

## 🩺 Pod Status → First Look

| You see | Look at |
|---|---|
| `Pending` | `describe` Events: resources, affinity, taints, PVC |
| `ImagePullBackOff` / `ErrImagePull` | Image name/tag, registry visibility |
| `CrashLoopBackOff` | `logs --previous`, command, env, required config |
| `CreateContainerConfigError` | Missing ConfigMap/Secret or key |
| `Running` but `0/1` | Readiness probe (`describe`), dependencies |
| `OOMKilled` (Last State) | Memory limit vs usage |
| No pods at all | ReplicaSet events (`FailedCreate`: quota, Pod Security) |

> 💡 Aliases used in the labs: `k` = `kubectl`. Shell completion: `source <(kubectl completion bash)`.

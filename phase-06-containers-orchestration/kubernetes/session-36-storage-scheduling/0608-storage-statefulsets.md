# 0608 — Storage: Volumes, PVCs and a StatefulSet Database

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 36 · Storage & scheduling (part 1) | ⭐ Core 70 min · 🚀 Stretch 10 min | 🟡 Credits: two small encrypted EBS `gp3` volumes (1 + 3 GiB) ≈ US$0.40 per month, deleted in the Cleanup | PersistentVolumeClaims, StorageClasses, the EBS CSI driver, StatefulSets, PostgreSQL 18 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A container's filesystem disappears with the container. That's fine for the API (it keeps nothing), but a **database** must keep its
data when its pod is replaced, rescheduled or upgraded.

| Idea | What it is | Today |
|---|---|---|
| **emptyDir** | A scratch folder that lives as long as the **pod** (shared by its containers) | Step 1 |
| **PersistentVolume (PV)** | A piece of real storage in the cluster: here, an **AWS EBS volume** | created for you |
| **PersistentVolumeClaim (PVC)** | A pod's **request** for storage: "1 GiB, read-write by one node" | `notes`, `data-db-0` |
| **StorageClass** | **How** to create volumes on demand: provisioner, disk type, encryption | `kops-csi-1-21` (gp3, encrypted) |
| **CSI driver** | The plug-in that talks to the storage system: creates, attaches, mounts, resizes volumes | the AWS EBS CSI driver |
| **StatefulSet** | Like a Deployment, for pods that need a **stable identity**: fixed names (`db-0`), their **own** PVC each, ordered start and stop | `db` (PostgreSQL) |
| **Headless Service** | DNS names for each StatefulSet pod: `db-0.db` | `db` |

```text
 PVC data-db-0 (2 GiB) ──► StorageClass kops-csi-1-21 ──► EBS CSI driver ──► AWS: encrypted gp3 volume vol-0…
      ▲                                                                       attached to the node running db-0
      │ volumeClaimTemplates (one PVC per pod, kept when the pod is replaced)
 StatefulSet db ──► pod db-0  (postgres:18.7-alpine, data in /var/lib/postgresql) ◄── api pods (DB_HOST=db)
```

> 💡 **Analogy:** a PVC is a **locker request** at the gym ("one medium locker"); the StorageClass is the rule for building a new
> locker when none is free; a StatefulSet is a member with a **named** locker: whatever day they come back, it's the same locker with
> the same things inside.

![Storage: a StatefulSet named db keeps one pod, db-0, with its own PersistentVolumeClaim data-db-0 from a volumeClaimTemplate; the default StorageClass kops-csi-1-21 makes the EBS CSI driver create an encrypted gp3 EBS volume and attach it to the node running db-0; PostgreSQL keeps its data under /var/lib/postgresql; a headless Service gives db-0 the DNS name db-0.db; the api Deployment connects with DB_HOST=db and the password from a Secret; when db-0 is deleted it comes back with the same name and the same volume](images/0608-storage.svg)

### Your scenario

> 🎫 **Ticket OB-6081 · from Meera:** "The product list must live in a real database, in the cluster, and survive anything short of
> deleting it on purpose: pod crashes, node replacements, upgrades."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain emptyDir, PersistentVolumes, PersistentVolumeClaims, StorageClasses and the CSI driver
- Provision an encrypted EBS volume dynamically with a PVC and prove data survives pod replacement
- Run PostgreSQL as a StatefulSet with a `volumeClaimTemplate`, a headless Service and a Secret
- Switch the shop API to the database and change data the API serves
- Expand a volume online, and back up and restore a database (🚀)
- Diagnose a database that refuses to start because of where its volume is mounted

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0604](../session-32-config-probes/0604-configmaps-secrets-probes.md) | Secrets, probes |
| [0603](../session-31-services-networking/0603-services-networking.md) | Headless Services |
| Cluster | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0608
cat > ~/codekerdos/labs/0608/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0608 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0608, writes env.sh.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0608"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
kubectl create namespace ob-0608 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0608 lab=0608 --overwrite >/dev/null
mkdir -p "$R/k8s/0608"
ok "namespace ob-0608"
cat > env.sh <<EOF
export NS=ob-0608 IMG=$IMG GHUSER=$GHUSER
api() { kubectl get --raw "/api/v1/namespaces/ob-0608/services/api:8080/proxy\$1"; echo; }
dbsql() { kubectl exec -n ob-0608 db-0 -c postgres -- psql -U shop -d shop "\$@"; }
cd $R
EOF
ok "env.sh (NS=ob-0608, api and dbsql helpers)"
echo "READY — run: source ~/codekerdos/labs/0608/env.sh"
START_SH
mv ~/codekerdos/labs/0608/start-lab.sh.tmp ~/codekerdos/labs/0608/start-lab.sh && chmod +x ~/codekerdos/labs/0608/start-lab.sh && ~/codekerdos/labs/0608/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0608`, then `READY`.

---

### ⭐ Step 1 — A Container's Files Don't Survive

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl run scratch -n "$NS" --image=busybox:1.37 --restart=Never -- sh -c 'echo "order 1001" > /tmp/orders.txt; sleep 3600'
kubectl wait pod/scratch -n "$NS" --for=condition=Ready --timeout=60s
kubectl exec scratch -n "$NS" -- cat /tmp/orders.txt
kubectl delete pod scratch -n "$NS" --now
kubectl run scratch -n "$NS" --image=busybox:1.37 --restart=Never -- sleep 3600
kubectl wait pod/scratch -n "$NS" --for=condition=Ready --timeout=60s
kubectl exec scratch -n "$NS" -- cat /tmp/orders.txt || echo "→ gone: a new pod starts from the clean image"
kubectl delete pod scratch -n "$NS" --now
```

✅ **Checkpoint:** `order 1001`, then `No such file or directory` and `→ gone`. (An `emptyDir` volume would survive a **container**
restart inside the same pod, but not the pod itself.)

---

### ⭐ Step 2 — A PVC: Storage That Outlives Pods

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl get storageclass
kubectl describe storageclass kops-csi-1-21 | grep -E 'Provisioner|Parameters|ReclaimPolicy|VolumeBindingMode|AllowVolumeExpansion'
cat > k8s/0608/notes-pvc.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: notes
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f k8s/0608/notes-pvc.yaml -n "$NS"
kubectl get pvc notes -n "$NS"
```

The PVC is **`Pending`**: the StorageClass says `WaitForFirstConsumer`, so the volume is only created once a pod needs it, in the same
Availability Zone as that pod's node. Give it a consumer:

```bash
source ~/codekerdos/labs/0608/env.sh
cat > k8s/0608/notes-pod.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: notes
spec:
  containers:
    - name: writer
      image: busybox:1.37
      command: ["sh", "-c", "date >> /data/visits.txt; sleep 3600"]
      volumeMounts:
        - name: notes
          mountPath: /data
  volumes:
    - name: notes
      persistentVolumeClaim:
        claimName: notes
EOF
kubectl apply -f k8s/0608/notes-pod.yaml -n "$NS"
kubectl wait pod/notes -n "$NS" --for=condition=Ready --timeout=120s
kubectl get pvc notes -n "$NS"
PV=$(kubectl get pvc notes -n "$NS" -o jsonpath='{.spec.volumeName}'); echo "$PV"
kubectl get pv "$PV"
VOL=$(kubectl get pv "$PV" -o jsonpath='{.spec.csi.volumeHandle}'); echo "$VOL"
aws ec2 describe-volumes --volume-ids "$VOL" --query 'Volumes[0].[VolumeId,Size,VolumeType,Encrypted,AvailabilityZone,State]' --output table
kubectl exec notes -n "$NS" -- cat /data/visits.txt
```

Now replace the pod: the data stays.

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl delete pod notes -n "$NS"
kubectl apply -f k8s/0608/notes-pod.yaml -n "$NS"
kubectl wait pod/notes -n "$NS" --for=condition=Ready --timeout=120s
kubectl exec notes -n "$NS" -- cat /data/visits.txt
```

| What you saw | Meaning |
|---|---|
| `kops-csi-1-21 (default)`, provisioner `ebs.csi.aws.com`, `type=gp3, encrypted=true` | kops's default class: encrypted gp3 EBS volumes, created on demand |
| `ReclaimPolicy: Delete` | Deleting the PVC deletes the EBS volume too. (`Retain` keeps it: safer for production databases) |
| PVC `Bound` to `pvc-…`, a PV of `1Gi`, `RWO` | Dynamic provisioning: the CSI driver created a PV and an EBS volume to match the claim |
| `ReadWriteOnce` | One **node** at a time can mount it read-write: an EBS volume attaches to one EC2 instance |
| Two `date` lines after the pod was replaced | Same PVC → same EBS volume → same files |

✅ **Checkpoint:** the PVC goes `Pending` → `Bound`; the AWS table shows a `1` GiB `gp3` volume, `True` (encrypted), `in-use`; after
replacing the pod, `visits.txt` has **two** lines.

---

### ⭐ Step 3 — PostgreSQL as a StatefulSet

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl create secret generic db-credentials -n "$NS" \
  --from-literal=POSTGRES_USER=shop --from-literal=POSTGRES_DB=shop --from-literal=POSTGRES_PASSWORD="$(openssl rand -base64 24)"
cat > k8s/0608/db.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - name: postgres
      port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: postgres
          image: postgres:18.7-alpine
          ports:
            - name: postgres
              containerPort: 5432
          envFrom:
            - secretRef:
                name: db-credentials
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "shop", "-d", "shop"]
            periodSeconds: 5
          resources:
            requests:
              cpu: 50m
              memory: 128Mi
            limits:
              memory: 256Mi
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 2Gi
EOF
kubectl apply -f k8s/0608/db.yaml -n "$NS"
kubectl rollout status statefulset/db -n "$NS" --timeout=180s
kubectl get statefulset,pods,pvc -n "$NS" -l app=db
kubectl get pvc -n "$NS"
kubectl logs db-0 -n "$NS" --tail=3
dbsql -c 'SELECT version();'
```

**🔍 Reading the StatefulSet**

| Field | Meaning |
|---|---|
| `serviceName: db` + the headless Service | Each pod gets a stable DNS name: `db-0.db.ob-0608.svc.cluster.local` |
| `volumeClaimTemplates` | One PVC **per pod**, named `<template>-<pod>`: `data-db-0`. It is **not** deleted when the pod is |
| Pod name `db-0` | Fixed: a replacement is again `db-0`, attached to `data-db-0`. (A Deployment's pods get random names and would share one PVC) |
| `mountPath: /var/lib/postgresql` | **PostgreSQL 18** images keep data in `/var/lib/postgresql/18/docker`, so the volume goes on the parent folder |
| `envFrom: secretRef` | `POSTGRES_USER`, `POSTGRES_DB` and `POSTGRES_PASSWORD` initialise the database on first start |
| `readinessProbe: exec pg_isready` | A command run inside the container: ready only when PostgreSQL accepts connections |

✅ **Checkpoint:** `statefulset.apps/db  1/1`, pod `db-0` `Running`, PVC `data-db-0` `Bound` `2Gi`; the log ends with `database system is
ready to accept connections`; `dbsql` prints `PostgreSQL 18.7 …`.

---

### ⭐ Step 4 — The Shop API on the Database

```bash
source ~/codekerdos/labs/0608/env.sh
cat > k8s/0608/api.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: $IMG:2.0.0
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: DB_HOST
              value: db
            - name: DB_NAME
              value: shop
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: POSTGRES_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: POSTGRES_PASSWORD
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
kubectl apply -f k8s/0608/api.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
api /api/info
api /api/products
dbsql -c 'SELECT id, name, price FROM products;'
dbsql -c "INSERT INTO products (name, price) VALUES ('Galaxy jam', 199);"
api /api/products
git add k8s/0608 && git commit -m "OB-6081: lab 0608: notes PVC, PostgreSQL StatefulSet, api on the database" && git push
```

✅ **Checkpoint:** `/api/info` says `"mode": "postgres"`; the API created and filled the `products` table on its first start (4 rows);
after the `INSERT`, `/api/products` lists **Galaxy jam** too. No Secret file in Git: only references.

---

### ⭐ Step 5 — Prove the Data Survives

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl get pod db-0 -n "$NS" -o jsonpath='{.metadata.uid}{"  "}{.spec.nodeName}{"\n"}'
kubectl delete pod db-0 -n "$NS"
kubectl get pods -n "$NS" -l app=db --watch
```

Ctrl+C when `db-0` is `1/1 Running` again, then:

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl get pod db-0 -n "$NS" -o jsonpath='{.metadata.uid}{"  "}{.spec.nodeName}{"\n"}'
dbsql -c "SELECT name FROM products WHERE name = 'Galaxy jam';"
api /api/products
kubectl scale statefulset db -n "$NS" --replicas=0
kubectl get pvc data-db-0 -n "$NS"
kubectl scale statefulset db -n "$NS" --replicas=1
kubectl rollout status statefulset/db -n "$NS"
dbsql -c 'SELECT count(*) FROM products;'
```

✅ **Checkpoint:** a **new** UID, but the **same** name `db-0`; Galaxy jam is still there; with 0 replicas the PVC `data-db-0` is still
`Bound` (the data waits for its pod); after scaling back, the count is `5`. While `db-0` was down, the API pods went **not ready**
(their `/readyz` checks the database) and came back by themselves.

---

### ⭐ Step 6 — Grow the Volume, Online

> 🎫 **Ticket OB-6082:** "Order history will fill the database. Give it 3 GiB, without stopping it."

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl exec db-0 -n "$NS" -c postgres -- df -h /var/lib/postgresql
kubectl patch pvc data-db-0 -n "$NS" -p '{"spec":{"resources":{"requests":{"storage":"3Gi"}}}}'
sleep 30
kubectl get pvc data-db-0 -n "$NS"
kubectl get events -n "$NS" --field-selector involvedObject.name=data-db-0 --sort-by=.lastTimestamp | tail -3
kubectl exec db-0 -n "$NS" -c postgres -- df -h /var/lib/postgresql
```

✅ **Checkpoint:** `df` shows about `2.0G` before and `2.9G` after; the PVC's `CAPACITY` is `3Gi`; events say `Resizing` and
`FileSystemResizeSuccessful`. The pod was never restarted. (`allowVolumeExpansion: true` in the StorageClass allows it; volumes can
grow but never shrink, and AWS allows one change per volume every 6 hours.)

> ⚠️ The StatefulSet's `volumeClaimTemplates` still say `2Gi`: templates can't be edited in place. Only **new** pods' PVCs would
> follow a changed template; existing PVCs are resized one by one, as you just did.

---

### 🚀 Step 7 — Back Up and Restore  ·  *stretch*

A volume is not a backup: delete the table by mistake, and the volume faithfully keeps the mistake.

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl exec db-0 -n "$NS" -c postgres -- pg_dump -U shop -d shop --format=custom > ~/codekerdos/labs/0608/shop.dump
ls -l ~/codekerdos/labs/0608/shop.dump
dbsql -c 'DROP TABLE products;'
api /api/products
kubectl exec -i db-0 -n "$NS" -c postgres -- pg_restore -U shop -d shop < ~/codekerdos/labs/0608/shop.dump
api /api/products
```

✅ **Checkpoint:** after the `DROP`, `/api/products` answers `{"error": "database unavailable"}`; after `pg_restore`, all 5 products are
back. (Keep `shop.dump` out of Git: it's data, not code.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Reports Database Won't Start"  ·  ~15 min

> 🎫 **Incident OB-6083 · from Ravi:** "I set up a second PostgreSQL for reports, following a tutorial I've used for years. The pod
> starts, crashes, starts, crashes. The volume is there and bound."

Create the problem (Ravi's StatefulSet):

```bash
source ~/codekerdos/labs/0608/env.sh
sed -e 's/^  name: db$/  name: db-reports/' -e 's/app: db$/app: db-reports/' -e 's/serviceName: db$/serviceName: db-reports/' \
    -e 's|mountPath: /var/lib/postgresql$|mountPath: /var/lib/postgresql/data|' -e 's/storage: 2Gi/storage: 1Gi/' \
    k8s/0608/db.yaml > k8s/0608/db-reports.yaml
kubectl apply -f k8s/0608/db-reports.yaml -n "$NS"
sleep 45
kubectl get pods,pvc -n "$NS" -l app=db-reports
kubectl get pvc data-db-reports-0 -n "$NS"
```

Investigate:

```bash
source ~/codekerdos/labs/0608/env.sh
kubectl logs db-reports-0 -n "$NS" --previous --tail=20 || kubectl logs db-reports-0 -n "$NS" --tail=20
grep -n 'mountPath' k8s/0608/db-reports.yaml k8s/0608/db.yaml
kubectl get statefulset db-reports -n "$NS" -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

1. What does the container log say, word for word in its first line?
2. Why does PostgreSQL 18 refuse to start with the volume at `/var/lib/postgresql/data`?
3. Fix Ravi's StatefulSet and prove the reports database accepts connections.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Error: in 18+, these Docker images are configured to store database data in a format which is compatible with "pg_ctlcluster"`
   … and it lists `/var/lib/postgresql/data (unused mount/volume)`, then exits. Restart after restart → `CrashLoopBackOff`.
2. Ravi's tutorial was written for PostgreSQL 17 and older, whose images kept data **in** `/var/lib/postgresql/data`. From 18 on,
   data lives in `/var/lib/postgresql/18/docker` (a folder per major version, so `pg_upgrade` can work), and the image stops on purpose
   when it finds a volume mounted at the **old** path: otherwise the data would silently go to the container's own disk and be lost.
3. Mount the volume at `/var/lib/postgresql`. The `mountPath` is in the pod template, so it can be changed (unlike the
   `volumeClaimTemplates`):

```bash
source ~/codekerdos/labs/0608/env.sh
sed -i 's|mountPath: /var/lib/postgresql/data$|mountPath: /var/lib/postgresql|' k8s/0608/db-reports.yaml
kubectl apply -f k8s/0608/db-reports.yaml -n "$NS"
kubectl delete pod db-reports-0 -n "$NS"
kubectl rollout status statefulset/db-reports -n "$NS" --timeout=180s
kubectl exec db-reports-0 -n "$NS" -c postgres -- pg_isready -U shop -d shop
git add k8s/0608/db-reports.yaml && git commit -m "OB-6083: db-reports volume at /var/lib/postgresql (PostgreSQL 18)" && git push
```

   `pg_isready` prints `/var/run/postgresql:5432 - accepting connections`. (Deleting the pod makes the StatefulSet recreate it at once
   with the new template, instead of waiting for the crash back-off.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0608/incident.md <<'EOF'
Symptom: <what the pod and its log showed>
Cause:   <why PostgreSQL refused to start>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0608/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0608/incident.md <<'EOF'
Symptom: db-reports-0 kept restarting (CrashLoopBackOff); its log said "Error: in 18+, these Docker images are configured to store database data ..." and listed "/var/lib/postgresql/data (unused mount/volume)"
Cause:   the StatefulSet mounted its volume at /var/lib/postgresql/data (the PostgreSQL 17-and-older path); postgres:18 keeps data in /var/lib/postgresql/18/docker and exits on purpose when a volume is mounted at the old path
Fix:     changed mountPath to /var/lib/postgresql in db-reports.yaml, applied it and recreated db-reports-0; pg_isready says "accepting connections"; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0608/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Many teams keep databases **outside** the cluster, managed (Amazon RDS, as in lab 0309): backups, failover and upgrades handled for
  them. Running databases in Kubernetes is done with an **operator** (CloudNativePG, Zalando, Crunchy) that handles replicas, failover,
  backups to S3 and upgrades.
- Production StorageClasses use `reclaimPolicy: Retain` for databases, and **VolumeSnapshots** (the CSI snapshot controller) plus
  logical backups (`pg_dump`) copied off the cluster.
- Volumes are spread across zones with the pods that use them (topology-aware scheduling); an EBS volume can't follow a pod to
  another zone.
- `persistentVolumeClaimRetentionPolicy` on StatefulSets decides whether PVCs are kept or deleted when the set is scaled down or
  deleted.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0608
cat > ~/codekerdos/labs/0608/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0608 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0608/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0608; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
command -v gh >/dev/null 2>&1 || { echo "❌ GitHub CLI (gh) not found: lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null) || GHUSER=""
[ -n "$GHUSER" ] || { echo "❌ gh isn't signed in: run  gh auth login --hostname github.com --git-protocol https --web  and then run verify.sh again"; exit 1; }
g()   { gh api "$@" 2>/dev/null; }                                          # g <endpoint> [--jq …]   (GET only)
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$1/contents/$2${3:+?ref=$3}" 2>/dev/null; }   # raw <owner/repo> <path> [ref]
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
export AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || echo ap-south-1)}" AWS_PAGER=""
aws sts get-caller-identity >/dev/null 2>&1 || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()   { aws "$@" 2>/dev/null; }                                             # a <aws args…>   (read-only calls)
pj()  { python3 -c 'import json,sys; d=json.load(sys.stdin); print(eval(sys.argv[1]))' "$1" 2>/dev/null; }   # pj '<python expr on d>' < json
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
NS=ob-0608
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
proxy() { k get --raw "/api/v1/namespaces/$NS/services/api:8080/proxy$1"; }
c_pvc()     { [ "$(k get pvc notes -n $NS -o jsonpath='{.status.phase} {.spec.storageClassName}')" = "Bound kops-csi-1-21" ] \
              && V=$(k get pv "$(k get pvc notes -n $NS -o jsonpath='{.spec.volumeName}')" -o jsonpath='{.spec.csi.volumeHandle}') \
              && [ "$(a ec2 describe-volumes --volume-ids "$V" --query 'Volumes[0].Encrypted' --output text)" = True ]; }
c_persist() { [ "$(k exec notes -n $NS -- wc -l /data/visits.txt | awk '{print $1}')" -ge 2 ]; }
c_sts()     { [ "$(k get sts db -n $NS -o jsonpath='{.status.readyReplicas} {.spec.serviceName} {.spec.template.spec.containers[0].image}')" = "1 db postgres:18.7-alpine" ] \
              && [ "$(k get svc db -n $NS -o jsonpath='{.spec.clusterIP}')" = None ]; }
c_dbpvc()   { [ "$(k get pvc data-db-0 -n $NS -o jsonpath='{.status.phase} {.status.capacity.storage}')" = "Bound 3Gi" ]; }
c_api()     { proxy /api/info | grep -q '"mode": "postgres"' && proxy /api/products | grep -q 'Galaxy jam'; }
c_secret()  { k get deploy api -n $NS -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="DB_PASSWORD")].valueFrom.secretKeyRef.name}' | grep -qx db-credentials \
              && ! raw k8s/0608/db.yaml | grep -q 'POSTGRES_PASSWORD:'; }
c_survive() { [ "$(k get pod db-0 -n $NS -o jsonpath='{.status.containerStatuses[0].ready}')" = true ] \
              && k get events -n $NS --field-selector involvedObject.name=db-0,reason=Killing -o name | grep -q . ; }
c_git()     { raw k8s/0608/db.yaml | grep -q 'volumeClaimTemplates' && raw k8s/0608/api.yaml | grep -q 'DB_HOST'; }
c_reports() { [ "$(k get sts db-reports -n $NS -o jsonpath='{.status.readyReplicas} {.spec.template.spec.containers[0].volumeMounts[0].mountPath}')" = "1 /var/lib/postgresql" ] \
              && raw k8s/0608/db-reports.yaml | grep -q 'mountPath: /var/lib/postgresql$'; }
c_incident(){ incident "$DIR/incident.md"; }
c_backup()  { [ -s "$LABS/0608/shop.dump" ] && head -c 5 "$LABS/0608/shop.dump" | grep -q PGDMP; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "PVC notes: Bound, kops-csi-1-21, encrypted EBS"  "Step 2" c_pvc
check 5  core    "Data survived pod replacement (2+ lines)"        "Step 2" c_persist
check 15 core    "StatefulSet db: 1 ready, postgres 18.7, headless" "Step 3" c_sts
check 10 core    "PVC data-db-0 expanded to 3Gi"                   "Step 6" c_dbpvc
check 15 core    "API in postgres mode, serves Galaxy jam"         "Step 4" c_api
check 5  core    "DB password via secretKeyRef, not in Git"        "Steps 3–4" c_secret
check 5  core    "db-0 was replaced and is ready"                  "Step 5" c_survive
check 5  core    "Manifests in Git"                                "Step 4: git push" c_git
check 15 core    "db-reports fixed: ready, mount /var/lib/postgresql" "Fix-it" c_reports
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "pg_dump backup taken (custom format)"            "Step 7" c_backup
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0608/verify.sh.tmp ~/codekerdos/labs/0608/verify.sh && chmod +x ~/codekerdos/labs/0608/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0608/verify.sh"
```

</details>

> ⚠️ `c_survive` reads the event left when `db-0` was deleted; events are kept for about an hour, so run `verify.sh` in the same session.

```bash
~/codekerdos/labs/0608/verify.sh
```

| Check | Points |
|---|---|
| PVC, dynamic provisioning, persistence | 15 |
| The StatefulSet, its volume and its expansion | 25 |
| The API on the database, Secrets kept out of Git | 20 |
| Data survived, manifests in Git | 10 |
| Fix-it: `db-reports` | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0608/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0608`
3. The output of `kubectl get pvc -n ob-0608`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| PVC `Pending` with a pod already using it | The CSI driver can't create the volume | `kubectl describe pvc notes -n ob-0608`: the event says why; `kubectl get pods -n kube-system -l app=ebs-csi-controller` |
| Pod `ContainerCreating` for minutes, event `FailedAttachVolume` / `Multi-Attach error` | The EBS volume is still attached to the old node (it detaches after the old pod is gone) | Wait a minute or two; it retries |
| `psql: error: connection … failed: FATAL: password authentication failed` | The Secret changed **after** the database was first initialised (the password is only set on the first start) | Use the original password, or delete the StatefulSet **and** its PVC to start over (data lost) |
| `/api/products`: `{"error": "database unavailable"}` | The database is down, or the table is missing | `kubectl get pods -n ob-0608`; `dbsql -c '\dt'` |
| `error: unable to upgrade connection: container not found ("postgres")` | The pod is restarting | Wait for `1/1 Running` |
| PVC stays at `2Gi` after the patch | Resize in progress (`FileSystemResizePending`), or within 6 hours of an earlier change | Wait; `kubectl describe pvc data-db-0 -n ob-0608` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Deleting the namespace deletes the PVCs, and with `ReclaimPolicy: Delete` the EBS volumes too:

```bash
source ~/codekerdos/labs/0608/env.sh
VOLS=$(kubectl get pv -o jsonpath='{range .items[?(@.spec.claimRef.namespace=="ob-0608")]}{.spec.csi.volumeHandle}{" "}{end}'); echo "$VOLS"
kubectl delete namespace ob-0608
sleep 60
[ -n "$VOLS" ] && aws ec2 describe-volumes --volume-ids $VOLS --query 'Volumes[].[VolumeId,State]' --output text 2>&1 | head -5
```

✅ The last command says `InvalidVolume.NotFound`: the volumes are gone. Delete `~/codekerdos/labs/0608/shop.dump` once you've
submitted.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Container files are temporary; **PVCs** request lasting storage, a **StorageClass** creates it on demand through a **CSI driver**.
- On kops/AWS the default class makes **encrypted gp3 EBS** volumes, `ReadWriteOnce`, created when the first pod needs them.
- A **StatefulSet** gives pods stable names and **their own PVC** each (`volumeClaimTemplates`), reachable through a headless Service.
- Deleting a pod or scaling to 0 keeps the PVC and its data; volumes can grow online.
- A volume is not a backup: take logical backups (and snapshots) and store them elsewhere.
- PostgreSQL 18 images keep data under `/var/lib/postgresql`: old tutorials' `/var/lib/postgresql/data` mount makes them refuse to start.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- VolumeSnapshots and the CSI snapshot controller
- `ReadWriteMany` storage (EFS) and local volumes
- Database operators (CloudNativePG) and replication
- `persistentVolumeClaimRetentionPolicy`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) · [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) · [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) · [Run a replicated stateful application](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [AWS EBS CSI driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) · [The postgres image (PGDATA in 18+)](https://hub.docker.com/_/postgres)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0609 — Scheduling and Autoscaling](0609-scheduling-autoscaling.md)

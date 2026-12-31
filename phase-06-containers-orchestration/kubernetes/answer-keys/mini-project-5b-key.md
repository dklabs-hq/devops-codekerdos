# Answer Key — Mini Project 5B: Orbit Bazaar's Shop on Kubernetes, Packaged With Helm

> 🔒 Trainer and grader use only. The lab itself contains every command and answer (Parts A–H, the Fix-it, the stretch); this key
> is about **running** it live and **grading** it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before class (30 minutes)

- Run the whole project yourself once on your own kops cluster, so you've seen the chart render, the HPA rush and a drain with the
  database on the drained node.
- Check that every learner's cluster is **up and validated** (`kops validate cluster`) and was upgraded to 1.37.4 in lab 0611. Paused
  clusters need about 10 minutes to resume (`k8s-resume.sh`): ask learners to resume them **before** class.
- Check that `charts/ob-shop` 0.2.0 is pushed in each `ob-shop-k8s` (lab 0607) and that `ob-shop-api:3.0.0` is public on GHCR (lab
  0605). Start-lab refuses to continue without the chart.
- Check that Traefik still runs with 2 replicas and the NLB answers from the learner's IP (lab 0611). If their IP changed:
  `k8s-myip.sh` and the `loadBalancerSourceRanges` value from lab 0606.
- Remind learners that the **cluster is deleted at the end of the session** (Part H), after `verify.sh` has run and the screenshots are
  taken.

## Running it live (≈ 180 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| 0 · Start | 5 min | Start-lab green for everyone; `env.sh` sourced in every terminal |
| A · Namespace + Secret | 10 min | The password is generated and stored **only** in the cluster. Ask: "where else does it exist?" (nowhere) |
| B · Chart 1.0.0 | 35 min | Walk through each new template on the projector before learners paste: helpers, db StatefulSet (uid 70, `fsGroup`), no `replicas:` under the HPA, the four policies |
| C · Launch | 15 min | `--rollback-on-failure`; open one learner's storefront for the class; point at `"mode": "postgres"` |
| D · Data | 10 min | Delete `shop-db-0` together; ask what would happen with a Deployment and `emptyDir` |
| E · Scale + drain | 20 min | The rush comes **through Traefik** (the policies); during the drain, read `drain-probe.log` together |
| F · Fix-it | 20 min | Let learners find the diff themselves. Then ask: "why did Kubernetes report no error?" and "why not `helm rollback`?" |
| G · Report | 10 min | Own words; the production-gaps section must be concrete |
| Verify + screenshots | 10 min | Before Part H: `verify.sh` needs the cluster |
| H · Delete the cluster | 15 min | Together on the projector; check EC2, EBS volumes, load balancers and the S3 bucket are gone |
| Buffer | 30 min | Part B typos and slow PVCs always eat time |

- **Parking lot:** while the chart installs or the HPA reacts, discuss what a managed database (RDS) would change in the chart (`db`
  disabled, `DB_HOST` from values, the Secret from a secrets manager), or let fast learners do the Killercoda stretch.
- **If a learner's cluster is broken** (validate fails, nodes NotReady) and can't be fixed in 15 minutes: they do the Killercoda stretch
  path as their main run (Parts A–D and F on a playground) and finish E at home after `kops rolling-update`. Grade what `verify.sh`
  can check; mark E manually from their logs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Grading

`verify.sh` gives the 100 core points; the pass mark is 70. The stretch line (`values-killercoda.yaml` in Git) is extra. Spot-check in
the learner's repository (`ob-shop-k8s`):

| Look for | Good sign | Red flag |
|---|---|---|
| `charts/ob-shop/Chart.yaml` | `version: 1.0.0`, `appVersion: "3.0.0"` | Still 0.2.0 (Part B not pushed) |
| `charts/values-shop.yaml` | `db.existingSecret: db-credentials`, route hostname, HPA bounds | `password:` anywhere, or the Secret's base64 |
| `templates/api.yaml` | `replicas` only under `{{- if not .Values.api.autoscaling.enabled }}`; DB env via `secretKeyRef` | A fixed `replicas: 2` alongside the HPA |
| `templates/networkpolicies.yaml` | `db-from-api` selects `component: api` again (Fix-it fixed **in the chart**) | Still `component: web` (they used `helm rollback` only) |
| `incident.md` | Symptom (503, api `0/1`), cause (the one-line diff), fix (template + upgrade + commit) | "NetworkPolicy issue, fixed" |
| `mp5b-report.md` | Architecture in their words, why a StatefulSet, why the Secret is outside the chart, what they'd change | Copied lab text, placeholders |
| `drain-probe.log` result in the report | ≥ 80 of 90 OK, with a sentence on any failures (database on the drained node) | Missing, or drained the control plane |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common problems in class

| Symptom | Cause | Fix |
|---|---|---|
| Start-lab: `charts/ob-shop not in ob-shop-k8s` | Lab 0607's chart was never pushed | `cd ~/codekerdos/labs/ob-shop-k8s && git status`, commit and push `charts/` |
| Part B dry run: `violates PodSecurity "restricted"` | A pasted template lost its `include "ob-shop.podSecurity"` or `containerSecurity` line | Compare with the lab's block (indentation of `nindent`) |
| `shop-db-0` `Pending` for minutes | PVC waiting for its node (`WaitForFirstConsumer`), or no free memory on t3.small nodes | `kubectl describe pvc data-shop-db-0 -n shop`; delete leftover lab namespaces (`kubectl get ns -l lab`) |
| `shop-db-0` `CrashLoopBackOff` (`initdb: could not change permissions`) | `fsGroup: 70` missing | Lab Troubleshooting: fix, delete the pod **and** PVC, upgrade |
| `shop-db-0` exits with "(unused mount/volume)" | Volume mounted at `/var/lib/postgresql/data` (old tutorials) | Mount at `/var/lib/postgresql` (lab 0608 Fix-it) |
| `/api/products` 503 right after launch | The API started before the database | Wait; readiness turns green by itself |
| `$LB` empty, `shop` prints nothing | New terminal without `source env.sh`, or IP changed | `source` again; `k8s-myip.sh`; Traefik's source ranges |
| HPA stays at 2 | Rush pods failing (wrong service name) or metrics-server not ready | `kubectl logs deployment/rush -n traefik`; `kubectl top pods -n shop` |
| Drain hangs on `Cannot evict pod` | A leftover PDB from lab 0611 with `minAvailable` = replicas, or a single-replica pod with a PDB | `kubectl get pdb -A`; delete the leftover namespace |
| Part H: `kops delete cluster` leaves a load balancer | Traefik's NLB was created by Kubernetes, not kops | Part H uninstalls Traefik **first**; if it's still there, delete it in the EC2 console (Load Balancers) |
| Bucket delete fails: `BucketNotEmpty` | Versioned bucket: old versions remain | Part H's Python step deletes every version; rerun it |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## After class: the credits check

Ask every learner, the same day, for a screenshot of **EC2 → Instances** (none running in ap-south-1), **EC2 → Volumes** (none
`available`), **EC2 → Load Balancers** (none) and **Billing → Free tier / Credits**. A forgotten cluster costs about $4.50 a day.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the wrap-up

1. Which parts of this setup would you keep for a real launch, and which would you replace first? (Expected: replace the single
   PostgreSQL pod with RDS Multi-AZ, add TLS, three control-plane nodes, GitOps.)
2. The Fix-it outage produced no Kubernetes error. What would have caught it **before** launch? (A post-deploy smoke test in the
   pipeline, `helm test`, policy tests in CI.)
3. What did the drain test prove, and what didn't it prove? (Voluntary disruption only; not a zone or node crash.)
4. How would the AIOps detector from Session 39 have shortened the Fix-it? (New message `database error`, error rate anomaly, and the
   Helm upgrade just before.)

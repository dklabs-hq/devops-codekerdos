# Assignment Level 3D — Rebuild the Host, Survive a Mystery Game Day

| Level | Session | Covers | Effort | Cost | Tools |
|---|---|---|---|---|---|
| 3 · Advanced | 16 · Observability & Game Day | Lab 0028 (Session 15) · Lab 0029 (Session 16) | 2–3 hours, take-home | 🟡 Low-cost · about US$0.10–0.30 (one t3.medium for 2–3 hours) | AWS CLI, EC2, SSM, S3, Docker, Compose, Prometheus, Grafana |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Two promises every production team should be able to keep:

1. **"We can lose the server."** A new, identical host — application *and* monitoring — comes from scripts in under 20 minutes, with no manual steps.
2. **"We can find what is wrong."** When faults appear that nobody announced, the on-call engineer finds them from signals, fixes them, and writes it up so the next person is faster.

| Part | What you prove | Points |
|---|---|---|
| **A** — Rebuild from scripts | The host is cattle, not a pet | 45 auto |
| **B** — Mystery game day | You diagnose faults you did not choose | 15 auto |
| **C** — Incident report and runbook | You can explain it to a manager and to the next on-call engineer | 40 manual |

### Your Scenario

Two days before the ***Orbit Bazaar*** (a fictional company) Diwali sale, AWS retires the instance's
underlying hardware. You rebuild — and while you are at it, the chaos team sneaks four faults onto the new host.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

You need everything from Labs 0028 and 0029 **before** the teardown: the role, instance profile, security
group, bucket (with `bootstrap/bootstrap.tar.gz`, `bootstrap/ops-kit.tar.gz`, `releases/1.3.0.tar.gz`),
the parameter, the signed ECR images, and the lab folders. This assignment assesses Sessions 15–16, so it builds on
its two labs. Missed Lab 0028? The Lab 0029 **Start here** block builds the host and uploads the release for you;
then do Lab 0029 Step 6 so the ops kit is in S3 too.

```bash
export WORK=~/codekerdos/labs/assignment-3d
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export BUCKET="ob-releases-$ACCOUNT-$AWS_REGION"
mkdir -p "$WORK" && cd "$WORK"
cp ~/codekerdos/labs/0028/user-data.sh "$WORK/" 2>/dev/null || cp ~/codekerdos/labs/0029/catchup/user-data.sh "$WORK/"
aws s3 ls "s3://$BUCKET/" --recursive | awk '{print $4}'
```

✅ **Checkpoint:** `bootstrap/bootstrap.tar.gz`, `bootstrap/ops-kit.tar.gz`, `releases/1.3.0.tar.gz` (and `1.3.1`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — Rebuild From Scripts

> 🎫 **Ticket DKR-810 · from the platform lead:** "Three scripts, no clicking, no SSM shell typing:
> destroy, provision, bootstrap. Time the whole rebuild."

### Write three scripts in `~/codekerdos/labs/assignment-3d`

| Script | Must do |
|---|---|
| `destroy-host.sh` | Terminate every instance tagged `Name=ob-docker-host` and wait until terminated. Leave role, SG, bucket, parameter and ECR alone |
| `provision-host.sh` | Create the role, instance profile and security group **only if they do not exist**; launch the instance exactly as in Lab 0028 Step 5 (IMDSv2, hop limit 1, encrypted gp3, tags, `user-data.sh`); wait until SSM reports `Online`; write the ID to `$WORK/instance-id.txt` |
| `bootstrap-app.sh <version>` | Through **Run Command only** (`aws ssm send-command`): wait for cloud-init, fetch both bootstrap archives, install `cosign.pub` and the scripts, write both secrets from Parameter Store (mode 600, owner `ubuntu`), run `deploy.sh <version>` as `ubuntu`, create the Grafana password and start the monitoring stack. Exit non-zero if any step fails |

### Run the rebuild — timed

```bash
cd "$WORK"
date +%s > rebuild-start.txt
./destroy-host.sh && ./provision-host.sh && ./bootstrap-app.sh 1.3.0
echo $(( $(date +%s) - $(cat rebuild-start.txt) )) | tee rebuild-seconds.txt
```

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- "Only if it does not exist": `aws iam get-role --role-name … >/dev/null 2>&1 || aws iam create-role …`.
  The same pattern works for the instance profile and (with `describe-security-groups --filters Name=group-name,Values=…`) the SG.
- Run Command runs as **root** with a minimal `PATH`. Run app steps as the `ubuntu` user with a login
  shell so `/snap/bin/aws` is found: `sudo -iu ubuntu bash -lc '…'`.
- `aws ssm wait command-executed` gives up after about 100 seconds; `deploy.sh` can take longer while it
  pulls images. Poll `get-command-invocation --query Status` in a loop until it is not `Pending`/`InProgress`.
- Reuse the `remote()` function from the Lab 0028 `verify.sh`, and print `StandardErrorContent` when a step fails.
- `cloud-init status --wait` inside the first Run Command makes sure Docker is installed before you deploy.

</details>

---

## Part B — The Mystery Game Day

> 🎫 **Ticket DKR-811 · from the chaos team:** "We will break the new host twice. We won't tell you how."

Ask a classmate or your trainer to run this on **your** host (through Session Manager), or — if you work
alone — run it yourself and **do not read the answer key**:

```bash
sudo /opt/orbit-bazaar/bin/gameday.sh mystery 2      # round 1: two random faults, 20 s apart
```

Find both faults with the alerts, the dashboard, `ob-status.sh` and the toolbox; fix them **properly** (not
with `gameday.sh stop`); confirm everything is green. Then round 2:

```bash
sudo /opt/orbit-bazaar/bin/gameday.sh mystery 2      # round 2 — the same fault can appear again
```

Record each fault you find in `incident-report.md` with a line `Fault: <cpu|leak|redis|logs>` — four lines
in total, one per fault, in the order you found them.

---

## Part C — `incident-report.md` and `runbook.md`

**`incident-report.md`** — one blameless post-incident report covering both rounds:

1. **Summary** — what happened and the customer impact, in three sentences a manager understands
2. **Timeline** — injection time (from your partner), first signal, diagnosis, fix, all-clear (with times)
3. **Per fault** — `Fault:` line, first signal, evidence (command + the line that proved it), cause, fix
4. **What went well / what was hard** — honest
5. **Action items** — at least three, each with an owner role and a measurable outcome (for example "alert X fires within 2 minutes")

**`runbook.md`** — for the next on-call engineer: for each of the six alerts, *what it means*, *first three
commands*, *safe fix*, *when to escalate*.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# Assignment Level 3D — automatic checks (60 points). Saves $WORK/assignment-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3d}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
IID=$(cat "$WORK/instance-id.txt" 2>/dev/null)
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-58s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-58s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
remote() {
  local id; id=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text) || return 1
  aws ssm wait command-executed --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" 2>/dev/null
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text
}
I() { aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$IID" --query "Reservations[0].Instances[0].$1" --output text; }
a_scripts(){ for s in destroy-host.sh provision-host.sh bootstrap-app.sh; do [ -x "$WORK/$s" ] && bash -n "$WORK/$s" || return 1; done; }
a_new()    { [ -s "$WORK/rebuild-start.txt" ] && [ "$(date -d "$(I LaunchTime)" +%s)" -ge "$(cat "$WORK/rebuild-start.txt")" ] && \
             [ "$(I State.Name)" = running ] && [ "$(I MetadataOptions.HttpTokens)" = required ] && [ "$(I MetadataOptions.HttpPutResponseHopLimit)" = 1 ] && \
             [ "$(aws ec2 describe-security-groups --region "$AWS_REGION" --group-ids "$(I 'SecurityGroups[0].GroupId')" --query 'length(SecurityGroups[0].IpPermissions)' --output text)" = 0 ]; }
a_time()   { t=$(cat "$WORK/rebuild-seconds.txt" 2>/dev/null); [ -n "$t" ] && [ "$t" -gt 0 ] && [ "$t" -le 1200 ]; }
a_app()    { r=$(remote "readlink /opt/orbit-bazaar/current; docker ps --filter label=com.docker.compose.project=orbit-bazaar-prod --format '{{.Status}}' | grep -c '(healthy)'")
             echo "$r" | grep -q 'releases/1.3' && [ "$(echo "$r" | tail -1)" -ge 6 ]; }
a_mon()    { [ "$(remote "curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c 'import sys,json; print(sum(t[\"health\"]==\"up\" for t in json.load(sys.stdin)[\"data\"][\"activeTargets\"]))'")" -ge 3 ]; }
FOUND=$(remote "awk '{print \$2}' /var/lib/ob-gameday/answers 2>/dev/null" 2>/dev/null | python3 -c '
import sys, re, collections
key = collections.Counter(l.strip() for l in sys.stdin if l.strip())
try: rep = collections.Counter(m.lower() for m in re.findall(r"(?im)^\W*Fault:\s*(cpu|leak|redis|logs)\b", open(sys.argv[1]).read()))
except OSError: rep = collections.Counter()
print(sum(key.values()), sum((key & rep).values()))' "$WORK/incident-report.md")
b_some()   { set -- $FOUND; [ "${2:-0}" -ge 2 ]; }
b_all()    { set -- $FOUND; [ "${1:-0}" -ge 4 ] && [ "${2:-0}" -ge "${1:-99}" ]; }

line "Assignment Level 3D · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · instance: ${IID:-none}"
line "────────────────────────────────────────────────────────────────────────────"
line "Part A — rebuild from scripts"
check 5  "Three scripts present and valid bash"                    "DKR-810" a_scripts
check 10 "A NEW instance: IMDSv2, hop limit 1, no inbound rules"   "provision-host.sh after rebuild-start.txt" a_new
check 10 "Rebuild finished in 20 minutes or less"                  "rebuild-seconds.txt" a_time
check 10 "Application: current → 1.3.x and six services healthy"   "bootstrap-app.sh" a_app
check 10 "Monitoring: all three Prometheus targets up"             "bootstrap-app.sh" a_mon
line "Part B — mystery game day   (faults injected / correctly named: ${FOUND:-unknown})"
check 7  "At least two mystery faults named correctly"             "Fault: lines in incident-report.md" b_some
check 8  "Four or more faults injected, all named correctly"       "run two rounds of mystery 2" b_all
line "────────────────────────────────────────────────────────────────────────────"
line "Automatic score: $SCORE/$MAX   (trainer marks the remaining 40)"
for f in incident-report.md runbook.md; do [ -s "$WORK/$f" ] && line "📄 $f found" || line "📄 $f MISSING"; done
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$WORK/assignment-result.txt"; echo "Saved to $WORK/assignment-result.txt"
VERIFY_SH
mv "$WORK/verify.sh.tmp" "$WORK/verify.sh" && chmod +x "$WORK/verify.sh"
echo "✔ verify.sh created. Run it with: $WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks when |
|---|---|---|
| **Part A — automatic checks** | 45 | All Part A lines ✅ |
| **Part B — automatic checks** | 15 | All four faults named correctly |
| **Scripts — quality** | 10 | Idempotent provisioning, clear output, fails loudly, no secrets or account IDs hard-coded |
| **incident-report.md** | 20 | Summary a manager understands (4); real timeline with times (4); evidence for each fault (6); three measurable action items (6) |
| **runbook.md** | 10 | All six alerts covered with meaning, commands, safe fix and escalation |

**Grade bands:** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

`assignment-result.txt`, the three scripts, `rebuild-seconds.txt`, `incident-report.md`, `runbook.md`, and
two screenshots: Grafana during round 1, Prometheus `/alerts` with a firing alert. Never submit passwords,
`cosign.key` or the Grafana password file.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `provision-host.sh` fails on the second run: `EntityAlreadyExists` | Create calls without an existence check | Check first (hint 1) |
| `InvalidParameterValue … iamInstanceProfile` right after creating it | IAM propagation delay | Retry `run-instances` a few times with `sleep 10` |
| Run Command: `aws: not found` | Root's `PATH` lacks `/snap/bin` | `sudo -iu ubuntu bash -lc '…'` or call `/snap/bin/aws` |
| Run Command: `docker: permission denied` as ubuntu | The `docker` group came from user data in the same boot — fine for new logins | `sudo -iu ubuntu` starts a new login; if it persists, wait for cloud-init to finish first |
| `deploy.sh` succeeded but `a_app` fails | Health checks still starting | Wait a minute and re-run `verify.sh` |
| `verify.sh` shows `faults injected / named: 0 0` | `gameday.sh mystery` not run on **this** instance | The answer key lives on the host; it is lost when the host is replaced — run Part B after Part A |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

After marking, run the **full teardown** from Lab 0029 (`~/codekerdos/labs/0029/teardown.sh`). It deletes the
instance, role, security group, bucket, parameter and ECR repositories.

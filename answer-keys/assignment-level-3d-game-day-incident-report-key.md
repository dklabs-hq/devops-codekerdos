# Answer Key — Assignment Level 3D: Rebuild the Host, Survive a Mystery Game Day

> 🔒 Trainer and grader use only. Automatic part: 60 points (45 Part A + 15 Part B). This key covers the
> **40 manual points** (scripts quality 10 · incident report 20 · runbook 10).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model scripts (syntax-checked; typical rebuild time 9–14 minutes)

**`destroy-host.sh`**

```bash
#!/usr/bin/env bash
# destroy-host.sh — terminate every ob-docker-host instance; leave role, SG, bucket, parameter and ECR alone.
set -euo pipefail
R="${AWS_REGION:-ap-south-1}"
IDS=$(aws ec2 describe-instances --region "$R" --filters Name=tag:Name,Values=ob-docker-host \
  Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text)
if [ -z "$IDS" ]; then echo "no ob-docker-host instances"; exit 0; fi
aws ec2 terminate-instances --region "$R" --instance-ids $IDS >/dev/null
echo "terminating: $IDS"; aws ec2 wait instance-terminated --region "$R" --instance-ids $IDS && echo "terminated"
```

**`provision-host.sh`** — idempotent: second run changes nothing but launches a new instance

```bash
#!/usr/bin/env bash
# provision-host.sh — create what is missing (role, profile, SG), launch the host, wait for SSM Online.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3d}"; R="${AWS_REGION:-ap-south-1}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text); BUCKET="ob-releases-$ACCOUNT-$R"
log() { printf '%s  %s\n' "$(date +%T)" "$*"; }

if ! aws iam get-role --role-name ob-docker-host-role >/dev/null 2>&1; then
  aws iam create-role --role-name ob-docker-host-role --tags Key=Application,Value=orbit-bazaar --assume-role-policy-document \
    '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' >/dev/null
  log "role created"
fi
for p in AmazonSSMManagedInstanceCore AmazonEC2ContainerRegistryReadOnly; do
  aws iam attach-role-policy --role-name ob-docker-host-role --policy-arn "arn:aws:iam::aws:policy/$p"
done
aws iam put-role-policy --role-name ob-docker-host-role --policy-name ob-release-read --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[
 {\"Effect\":\"Allow\",\"Action\":\"s3:GetObject\",\"Resource\":[\"arn:aws:s3:::$BUCKET/releases/*\",\"arn:aws:s3:::$BUCKET/bootstrap/*\"]},
 {\"Effect\":\"Allow\",\"Action\":[\"ssm:GetParameter\",\"ssm:GetParameters\"],\"Resource\":\"arn:aws:ssm:$R:$ACCOUNT:parameter/orbit-bazaar/prod/*\"}]}"
if ! aws iam get-instance-profile --instance-profile-name ob-docker-host-profile >/dev/null 2>&1; then
  aws iam create-instance-profile --instance-profile-name ob-docker-host-profile >/dev/null
  aws iam add-role-to-instance-profile --instance-profile-name ob-docker-host-profile --role-name ob-docker-host-role
  log "instance profile created"
fi
VPC=$(aws ec2 describe-vpcs --region "$R" --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNET=$(aws ec2 describe-subnets --region "$R" --filters Name=vpc-id,Values="$VPC" Name=default-for-az,Values=true --query 'Subnets[0].SubnetId' --output text)
SG=$(aws ec2 describe-security-groups --region "$R" --filters Name=group-name,Values=ob-docker-host-sg Name=vpc-id,Values="$VPC" --query 'SecurityGroups[0].GroupId' --output text)
if [ "$SG" = None ]; then
  SG=$(aws ec2 create-security-group --region "$R" --group-name ob-docker-host-sg --vpc-id "$VPC" \
    --description "Orbit Bazaar Docker host - no inbound, admin via SSM" --query GroupId --output text)
  log "security group $SG created (no inbound rules)"
fi
AMI=$(aws ssm get-parameter --region "$R" --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query Parameter.Value --output text)
IID=""
for attempt in 1 2 3 4 5 6; do   # a new instance profile needs a few seconds before EC2 accepts it
  IID=$(aws ec2 run-instances --region "$R" --image-id "$AMI" --instance-type t3.medium --subnet-id "$SUBNET" --security-group-ids "$SG" \
    --iam-instance-profile Name=ob-docker-host-profile --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1,HttpEndpoint=enabled \
    --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
    --user-data "file://$WORK/user-data.sh" \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-docker-host},{Key=Application,Value=orbit-bazaar},{Key=Environment,Value=prod-training}]' \
    --query 'Instances[0].InstanceId' --output text 2>/dev/null) && break
  log "run-instances not accepted yet (attempt $attempt) — retrying"; sleep 10
done
[ -n "$IID" ] || { echo "could not launch the instance" >&2; exit 1; }
echo "$IID" > "$WORK/instance-id.txt"; log "launched $IID"
aws ec2 wait instance-status-ok --region "$R" --instance-ids "$IID"
for _ in $(seq 40); do
  [ "$(aws ssm describe-instance-information --region "$R" --filters Key=InstanceIds,Values="$IID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ] && break
  sleep 10
done
log "$IID is Online in Systems Manager"
```

**`bootstrap-app.sh`** — Run Command only, polls instead of `aws ssm wait` (which gives up after ~100 s)

```bash
#!/usr/bin/env bash
# bootstrap-app.sh <version> — through Run Command only: kit, secrets, deploy, monitoring.
set -euo pipefail
V="${1:?usage: bootstrap-app.sh <version>}"
WORK="${WORK:-$HOME/codekerdos/labs/assignment-3d}"; R="${AWS_REGION:-ap-south-1}"; IID=$(cat "$WORK/instance-id.txt")
remote() {  # run as root, poll up to 15 min, fail loudly
  local id st
  id=$(aws ssm send-command --region "$R" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text)
  for _ in $(seq 90); do
    st=$(aws ssm get-command-invocation --region "$R" --command-id "$id" --instance-id "$IID" --query Status --output text 2>/dev/null || echo Pending)
    case "$st" in
      Success) aws ssm get-command-invocation --region "$R" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text; return 0 ;;
      Failed|Cancelled|TimedOut) aws ssm get-command-invocation --region "$R" --command-id "$id" --instance-id "$IID" --query StandardErrorContent --output text >&2; return 1 ;;
    esac
    sleep 10
  done
  echo "timed out waiting for Run Command" >&2; return 1
}
echo "== wait for user data";  remote "cloud-init status --wait"
echo "== kit + secrets + deploy $V"
remote "cat > /tmp/ob-bootstrap.sh <<'X'
set -euo pipefail
export AWS_REGION=$R
B=ob-releases-\$(aws sts get-caller-identity --query Account --output text)-\$AWS_REGION
rm -f /opt/orbit-bazaar/cosign.pub
aws s3 cp --only-show-errors s3://\$B/bootstrap/bootstrap.tar.gz - | tar -xz -C /opt/orbit-bazaar
aws s3 cp --only-show-errors s3://\$B/bootstrap/ops-kit.tar.gz - | tar -xz -C /opt/orbit-bazaar
mv -f /opt/orbit-bazaar/deploy.sh /opt/orbit-bazaar/bin/deploy.sh
chmod 755 /opt/orbit-bazaar/bin/*.sh && chmod 444 /opt/orbit-bazaar/cosign.pub
P=\$(aws ssm get-parameter --name /orbit-bazaar/prod/db_password --with-decryption --query Parameter.Value --output text)
( umask 077; printf '%s\n' \"\$P\" > /opt/orbit-bazaar/secrets/db_password
  printf 'postgresql://catalog:%s@postgres:5432/catalog\n' \"\$P\" > /opt/orbit-bazaar/secrets/db_url )
/opt/orbit-bazaar/bin/deploy.sh $V
cd /opt/orbit-bazaar/monitoring && ( umask 027; [ -s grafana-admin.password ] || openssl rand -hex 12 > grafana-admin.password )
docker compose up -d
X
sudo -iu ubuntu bash /tmp/ob-bootstrap.sh" | tail -12
echo "== check"
remote "docker ps --format '{{.Names}}: {{.Status}}' | sort"
```

**Where the time goes** (for checking `rebuild-seconds.txt`): terminate 1–2 min, launch +
`instance-status-ok` 3–4 min, user data (Docker, AWS CLI snap, Cosign) 2–4 min, image pulls + healthy
start 2–4 min. Under 8 minutes usually means a step was skipped; over 20 means serial waits that could
overlap (e.g. waiting for status OK and then again for SSM).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## What each mystery fault looks like (to check the `Fault:` lines and the evidence)

| Fault | First signal a good learner reports | Evidence that proves it | Proper fix |
|---|---|---|---|
| `cpu` | `ContainerCPUThrottled` after ~1 min; throttling panel near 100% for catalog-api; `docker stats` ≈ 50% (the 0.5 CPU limit) | `docker top <catalog-api>` shows extra `python -c "while True: pass"` processes | Restart catalog-api (kills the injected processes); in real life roll back the release that added the loop |
| `leak` | `ContainerOOMKill`; memory panel saw-tooth for notifier-worker | `docker events --filter event=oom`; `sudo dmesg \| grep -i oom` names a killed `node`; container stays **Up**, `OOMKilled=false` | Find the loop on the host (`ps -ef \| grep "docker exec"`) and stop it; restart notifier-worker |
| `redis` | `AppContainerMissing`; stat panel **5**; notifier-worker **unhealthy**; orders return `eventPublished:false` | `docker ps -a` → redis `Exited (0)`; `restart: unless-stopped` does not restart a container that was **stopped** | `docker compose … up -d` from `/opt/orbit-bazaar/current` or `deploy.sh <current version>` |
| `logs` | `DiskWillFillWithin1h`; disk panel falling; `ob-status.sh` lists an **unknown container** `ob-chatty` | `docker inspect ob-chatty --format '{{json .HostConfig.LogConfig}}'` → `max-size=4g`; log file of hundreds of MB | `docker rm -f ob-chatty` (the log goes with it); explain that per-container `--log-opt` overrides `daemon.json` |

The answer key file on the host (`/var/lib/ob-gameday/answers`) is what `verify.sh` compares against.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model incident report (structure and level of detail)

**Summary:** "Between 14:02 and 14:31 the production host had four injected faults. Customers would have
seen slow catalog pages for about 6 minutes (CPU throttling) and order notifications delayed for about
4 minutes (Redis stopped). No data was lost; all services were healthy again at 14:31."

**Timeline (excerpt):** 14:02 round 1 injected → 14:03 `ContainerCPUThrottled` pending → 14:04 firing →
14:05 `ob-status.sh` shows catalog-api at 50% CPU → 14:06 `docker top` reveals two busy loops → 14:07
restart catalog-api → 14:09 alert resolved …

**Per fault:** `Fault: cpu` · first signal · evidence (command + the line) · cause · fix — then the same for
each of the four.

**Action items (measurable):**
1. Platform: page on `ContainerOOMKill` within 2 minutes (today it is only on the dashboard).
2. Orders team: notifier-worker logs "redis unavailable" at ERROR level within 10 s of losing Redis.
3. Platform: a CI check that rejects any deploy file with per-container `--log-opt max-size` above 50m.

## Model runbook entry (one of six — all six follow this shape)

**`ContainerMemoryNearLimit`** — *Meaning:* a container uses > 85% of its memory limit for 30 s; the OOM
killer is next. *First three commands:* `sudo ob-status.sh` · `docker stats --no-stream <name>` ·
`docker top <name>`. *Safe fix:* if a known leak, restart the one container (`docker compose … restart
<service>`); if load is real, raise the limit in `compose.prod.yaml` through a release. *Escalate:* if it
recurs within an hour, or the container is postgres — page the service owner; never raise the database
limit live.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| Scripts — quality | 10 | Idempotent provisioning, clear progress output, fails loudly (`set -e`, checked Run Command status), no hard-coded account IDs or secrets | Works but re-run fails, or silent failures (4–6) | Hard-coded secrets or does not run (0–2) |
| Report: summary | 4 | Impact in customer terms, duration, data loss stated | Technical-only summary (2) | Missing (0) |
| Report: timeline | 4 | Real times for injection, signal, diagnosis, fix, all-clear | Partial times (2) | Missing (0) |
| Report: evidence per fault | 6 | For each fault: command + output line that proved it | Evidence for 2–3 faults (3) | None (0) |
| Report: action items | 6 | ≥3, each with owner role and a measurable outcome | Vague actions (3) | Missing (0) |
| Runbook | 10 | All six alerts: meaning, first three commands, safe fix, escalation | 3–5 alerts complete (4–7) | <3 (0–3) |

**Common mistakes:** fixing faults with `gameday.sh stop` (not a fix — deduct under evidence); "Fault:"
lines guessed from the dashboard alone without proof; runbook commands that need the trainer's machine.

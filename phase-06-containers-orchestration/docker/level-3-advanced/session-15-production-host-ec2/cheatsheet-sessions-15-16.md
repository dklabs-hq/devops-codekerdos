# Cheat Sheet — Sessions 15–16: Production Operations

> One page for revision and on-the-job reference. Covers Lab 0028, Lab 0029 and Assignment Level 3D.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Host access and deploys (AWS)

| Command / setting | Use it to |
|---|---|
| `aws ssm start-session --target $IID` | shell, no SSH |
| `aws ssm send-command --document-name AWS-RunShellScript --instance-ids $IID --parameters commands='…'` | remote command |
| `aws ssm get-parameter --name P --with-decryption --query Parameter.Value --output text` | secret |
| `--metadata-options HttpTokens=required,HttpPutResponseHopLimit=1` | IMDSv2 locked to the host |
| `sudo /opt/orbit-bazaar/bin/deploy.sh VERSION` | verify + deploy / rollback |

## First five minutes

| Command / setting | Use it to |
|---|---|
| `docker ps --format 'table {{.Names}}\t{{.Status}}'` | up / unhealthy |
| `docker stats --no-stream` | CPU, memory |
| `docker events --since 30m --until "$(date +%s)" --filter type=container` | die, oom, health |
| `docker logs --since 10m --timestamps C` | app's story |
| `docker inspect --format '{{.State.OOMKilled}} {{.RestartCount}}' C` | state |
| `docker top C  ·  df -h  ·  free -m  ·  dmesg \| grep -i oom` | processes and host |

## Monitoring and housekeeping

| Command / setting | Use it to |
|---|---|
| `cAdvisor :8080 · node-exporter :9100 · Prometheus :9090 · Grafana :3000 (localhost only)` | stack |
| `curl -s localhost:9090/api/v1/alerts` | firing alerts |
| `{"log-driver":"json-file","log-opts":{"max-size":"10m","max-file":"3"},"live-restore":true}` | daemon.json |
| `docker system df` | disk use |
| `docker image prune -a --filter until=168h` | safe image cleanup |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- No SSH, no keys on servers: roles + SSM.
- Deploy signed digests from a versioned bundle; keep the previous release.
- Evidence before restarts.
- Alert on symptoms, with a runbook; monitoring ports stay on localhost.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| CPU high, slow responses | `docker stats`, throttling panel, `docker top` | Busy process or CPU limit reached |
| Memory saw-tooth, container Up | `docker events --filter event=oom`, `dmesg` | Child process OOM-killed |
| Service missing after a stop | `docker ps -a`, restart policy | Manually stopped; `unless-stopped` respects it |
| Disk falling fast | `docker system df`, container LogConfig | Log override or image build-up |
| Instance not in SSM | Role, outbound 443, agent status | Missing SSM policy or no egress |

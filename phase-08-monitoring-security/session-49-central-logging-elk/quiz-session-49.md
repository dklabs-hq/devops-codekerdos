# Quiz — Session 49: Central Logging with ELK

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Why does Filebeat run as a **DaemonSet** with hostPath mounts?

- **A.** Container logs are files on each node (`/var/log/containers`), so one reader per node must mount them
- **B.** DaemonSets are cheaper than Deployments
- **C.** ECK refuses Deployments
- **D.** To get a public IP per node

### Q2 · Apply

Why is the `logging` namespace labelled `privileged` while `shop` stays `restricted`?

- **A.** Elasticsearch needs internet access
- **B.** Kibana needs a public load balancer
- **C.** Privileged namespaces are faster
- **D.** Filebeat runs as root with hostPath volumes, which `restricted` (and `baseline`) forbid; isolating it keeps every other namespace strict

### Q3 · Recall

What does lab 0807's ILM policy do?

- **A.** Compresses logs into S3
- **B.** Deletes individual old documents every hour
- **C.** Rolls the data stream's backing index over daily (or at 2 GB) and deletes indices 3 days after rollover
- **D.** Copies logs to a second cluster

### Q4 · Analyse

After Ravi's change, Kibana shows nothing new, Filebeat logs `cluster_block_exception … flood-stage watermark`, the cluster is
**green** and the disk is 5 % used. What happened?

- **A.** Filebeat lost its password
- **B.** The watermarks were set to 1 % used, so a 5 %-full disk exceeded the flood stage and every index got a read-only block
- **C.** Elasticsearch ran out of heap
- **D.** The data stream was deleted

### Q5 · Recall

How does `es.sh` keep the `elastic` password out of `ps` and your shell history?

- **A.** It writes it into `~/.bashrc`
- **B.** It uses `-u elastic:$PW` on the command line
- **C.** It disables authentication
- **D.** It passes it to `curl` on standard input with `--config -`

### Q6 · Apply

The API's log line arrives as one JSON string in `message`. Which Filebeat processor turns it into searchable fields, safely?

- **A.** `decode_json_fields` with `fields: ["message"]`, `target: shop`, inside an `if:` for namespace `shop` and container `api`
- **B.** `drop_event` on namespace `shop`
- **C.** `add_host_metadata`
- **D.** A KQL query in Kibana

### Q7 · Recall

What does a Kibana **data view** define?

- **A.** A user's permissions
- **B.** A dashboard's layout
- **C.** Which indices Kibana searches (`filebeat-*`) and which field is the time
- **D.** An ingest pipeline

### Q8 · Analyse

An AI suggests `shop.duration_ms > 100 | fields shop.request_id`. Why does it fail in Kibana, and how do you prove the right field?

- **A.** KQL is case-insensitive
- **B.** KQL has no pipes, and `shop.duration_ms` doesn't exist; `_field_caps?fields=shop.*` shows the real field is `shop.ms`
- **C.** Kibana needs Lucene
- **D.** The time range is wrong

### Q9 · Apply

A customer reports a failed checkout at 14:03 and gives you the `X-Request-ID` from the error page. What do you search?

- **A.** Every log line between 14:00 and 14:10
- **B.** Prometheus for `request_id`
- **C.** `shop.request_id : "<that id>"`: one document with the pod, path, status and duration
- **D.** The node's syslog

### Q10 · Analyse

After `fields: ["msg"]` was deployed, logs kept arriving but without `shop.*` fields, and nothing reported an error. Why silent?

- **A.** A processor whose source field doesn't exist does nothing; `add_error_key` reports only JSON that can't be parsed
- **B.** Filebeat was down
- **C.** Elasticsearch dropped the fields
- **D.** Kibana hides new fields

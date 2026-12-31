# Quiz — Session 46: Observability and the Platform

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Why does lab 0801's budget use `IncludeCredit=false`?

- **A.** Budgets can't be created on accounts with credits otherwise
- **B.** So the budget measures gross usage: with credits applied, the cost you pay stays near US$0 while the credits run out
- **C.** It makes the budget alert faster
- **D.** Credits are only counted in us-east-1

### Q2 · Apply

The scheduler reports `0/3 nodes are available: 2 Insufficient memory` for a new pod, but `kubectl top nodes` shows the workers
at 40 % memory. What's the explanation?

- **A.** `kubectl top` is always wrong
- **B.** The control plane is full
- **C.** Scheduling uses the pods' memory **requests** against allocatable memory, not current use: the requests don't fit
- **D.** The pod needs a GPU

### Q3 · Recall

Which kind of metric needs `rate()` before you can graph it meaningfully?

- **A.** A counter, such as `http_requests_total`
- **B.** A gauge, such as `node_memory_MemAvailable_bytes`
- **C.** An info metric, such as `shop_build_info`
- **D.** Any metric with a `namespace` label

### Q4 · Analyse

Ravi enabled Traefik's ServiceMonitor. It exists, the metrics Service exists, but Prometheus has no Traefik target and no error
anywhere. What's the most likely cause?

- **A.** Traefik doesn't expose metrics
- **B.** Prometheus needs a restart for every new ServiceMonitor
- **C.** The NetworkPolicy in `shop` blocks it
- **D.** The ServiceMonitor lacks the label `release: kps` that the Prometheus resource's `serviceMonitorSelector` requires

### Q5 · Recall

How do you reach Grafana, Prometheus and Alertmanager in Phase 8?

- **A.** Through `kubectl port-forward` on localhost (`obs-ui.sh`), never through a public load balancer
- **B.** Through Traefik on the shop's load balancer
- **C.** Through NodePorts open to your IP
- **D.** Through the kops API load balancer

### Q6 · Apply

`up{job="kube-scheduler"}` was `0` forever on kops, and the `KubeSchedulerDown` alert always fired. What did lab 0802 do?

- **A.** Silenced the alert for a year
- **B.** Turned off the scrapes that can't work on kops (`kubeScheduler.enabled: false` and its default rules), so nothing is always red
- **C.** Opened the scheduler's port to the internet
- **D.** Moved the scheduler to a worker node

### Q7 · Recall

Where does the Grafana admin password come from in lab 0802?

- **A.** The chart's default
- **B.** `values.yaml`, committed to Git
- **C.** A Kubernetes Secret created with `kubectl` (random), referenced by `admin.existingSecret`
- **D.** An environment variable on your laptop

### Q8 · Analyse

Which pair is right for the four golden signals vs RED?

- **A.** RED adds saturation to the golden signals
- **B.** They're unrelated
- **C.** Golden signals are for nodes only
- **D.** Golden signals are latency, traffic, errors, saturation; RED (rate, errors, duration) covers the first three for a service, USE covers resources' saturation

### Q9 · Apply

`histogram_quantile(0.95, sum by (le) (rate(apiserver_request_duration_seconds_bucket[5m])))` returns `0.12`. What does it say?

- **A.** 95 % of API server requests in the last 5 minutes took up to about 120 ms
- **B.** 12 % of requests failed
- **C.** The API server answered 0.12 requests per second
- **D.** 95 requests took 0.12 s

### Q10 · Analyse

The nightly auto-pause scales the Auto Scaling groups to 0. What still costs money while the cluster is paused?

- **A.** Nothing at all
- **B.** The EBS volumes (etcd, Prometheus, databases), the state bucket and public IPs or load balancers that still exist: a few cents an hour
- **C.** The EC2 instances, at half price
- **D.** The Scheduler, per minute

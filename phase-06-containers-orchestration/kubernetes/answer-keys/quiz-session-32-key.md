# Quiz Answer Key — Session 32: ConfigMaps, Secrets, Probes and Resources

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DACBDBACDA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0604 Step 1: env vars are read at start. A describes mounted files; B and C are false. |
| 2 | **A** | Apply | 0604 Step 1: a rolling restart. B and D cause downtime; C edits the ConfigMap again but doesn't restart. |
| 3 | **C** | Analyse | 0604 Step 4 (`api-dbtest`). A is liveness; B and D are false. |
| 4 | **B** | Recall | 0604 Step 3. A is only true with encryption at rest **in etcd**, and even then `kubectl get` returns base64. |
| 5 | **D** | Apply | The 0604 Fix-it. A, B and C don't change the 404. |
| 6 | **B** | Recall | 0604 Step 5 (`memhog`). A happens to CPU. |
| 7 | **A** | Analyse | Requests lower than limits → Burstable (0604 Step 5's table). |
| 8 | **C** | Recall | 0604 Step 2. |
| 9 | **D** | Apply | 0604 Step 6. A, B and C don't adapt per pod (C isn't how Kubernetes passes it). |
| 10 | **A** | Recall | 0604 Step 5's units table. |

**If many learners miss the same question:** rerun the `api-dbtest` demo (Q3) and the Fix-it's describe output (Q5) on the shared
screen.

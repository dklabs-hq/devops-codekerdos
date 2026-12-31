# Quiz Answer Key — Session 31: Services and Cluster Networking

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCADBCDABC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0603 Overview. |
| 2 | **C** | Apply | `<service>.<namespace>` (0603 Step 1's `resolv.conf`). A resolves in the caller's own namespace; B and D are wrong names. |
| 3 | **A** | Recall | 0603 Step 1's table. B is `port`, C `nodePort`, D the load balancer's listener. |
| 4 | **D** | Analyse | The 0603 Fix-it. A would break the name lookup (different error); B wouldn't empty the endpoints; C is unrelated. |
| 5 | **B** | Apply | 0603 Step 4. A makes it internal (not reachable from your laptop at all); C doesn't apply to the load balancer's listener; D isn't a load balancer. |
| 6 | **C** | Recall | 0603 Step 3. A is false (they work from outside if allowed); B and D are false. |
| 7 | **D** | Analyse | 0603 Step 6. A is a normal Service's answer. |
| 8 | **A** | Recall | 0603 Step 4's table. B only creates the API's load balancer; C and D are false. |
| 9 | **B** | Apply | 0603 Steps 1 and the Fix-it. |
| 10 | **C** | Recall | 0603 Step 1's table. A, B and D are false. |

**If many learners miss the same question:** compare `kubectl describe svc api` and `kubectl get pods --show-labels` side by side
(Q4), and run `nslookup` for `api` and `api-headless` (Q7).

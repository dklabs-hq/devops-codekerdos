# Quiz Answer Key — Session 29: Cluster Setup with kops

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CBDABDACBD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | etcd is the cluster's database (0601 Overview). The scheduler places pods, the kubelet runs them, the CNI is the network. |
| 2 | **B** | Recall | 0601 Step 3: `create` only writes the spec; Step 4's `update --yes` builds. A and D happen in Step 4; C is Step 1 and `--admin`. |
| 3 | **D** | Apply | The 0601 Fix-it: the security group allows one IP. A doesn't change network access; B is drastic and useless; C opens the API to the world. |
| 4 | **A** | Recall | 0601 Step 2's table. B, C and D are false. |
| 5 | **B** | Analyse | 0601 Step 7: the admin certificate lasts 24 hours. A, C and D give different errors (C is an `i/o timeout`). |
| 6 | **D** | Apply | 0601 Step 3's table: `standard` never charges for surplus credits. A, B and C are false. |
| 7 | **A** | Recall | The kubelet runs on every node. B and C run on the control plane; etcd-manager manages etcd. |
| 8 | **C** | Analyse | 0601 Step 6's "What to notice": instance groups are Auto Scaling groups (0611 Step 7 does it). A, B and D are false. |
| 9 | **B** | Apply | 0601 Step 0's `k8s-env.sh`. A uses long-lived keys (forbidden); C and D are false. |
| 10 | **D** | Recall | Version skew: kubectl ±1 minor (0601 Step 1, 0611). A, B and C are wrong. |

**If many learners miss the same question:** show `aws ec2 describe-security-groups` for the API load balancer next to `curl
checkip.amazonaws.com` (Q3), and `openssl x509 -enddate` on the kubeconfig certificate (Q5).

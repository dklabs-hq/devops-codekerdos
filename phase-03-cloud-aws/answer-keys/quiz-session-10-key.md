# Quiz Answer Key — Session 10: EC2 and Security Groups

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCADBADCBA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | cloud-init runs user data once per instance, as root, at first boot. Not every boot (A), not cron (C), not on SSH (D). |
| 2 | **C** | Analyse | No shebang → cloud-init treats it as unknown text (lab 0303 Fix-it). Status checks green rules out A; SG problems give timeouts, and the user data never ran at all (B, D). |
| 3 | **A** | Recall | IMDSv2 = token required. B is `Encrypted=true`; C and D are wrong. |
| 4 | **D** | Apply | Auto-assigned public IPs are released on stop. ID (B) and disk (C) stay, so A is wrong too. |
| 5 | **B** | Recall | Allow-only and stateful. A and C describe network ACLs; SGs can reference other SGs (D). |
| 6 | **A** | Analyse | Dropped packets → timeout; a host saying "no listener" → refused. B, C and D misread the codes. |
| 7 | **D** | Apply | SG-as-source follows membership, not IPs (lab 0304 Step 4, lab 0308). A opens it to everyone, B to every server in the VPC, C breaks when IPs change. |
| 8 | **C** | Recall | The agent connects outbound over HTTPS; IAM decides who may start sessions. A, B and D are wrong. |
| 9 | **B** | Analyse | Rung 3: the rule's source is wrong (Ticket 3). nginx (A), reboot (C) and keys (D) don't touch the firewall. |
| 10 | **A** | Apply | The default SG is used (lab 0308 Fix-it). The launch succeeds (B); the default SG doesn't open ports to the internet (C, D). |

**If many learners miss the same question:** re-teach at the start of Session 11 with `curl` to a closed SG port vs a stopped
nginx (Q6), and `describe-instances … SecurityGroups` for Q10.

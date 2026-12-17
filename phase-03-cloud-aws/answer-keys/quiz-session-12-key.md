# Quiz Answer Key — Session 12: VPC

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CABDCABDAC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 256 minus 5 reserved (network, router, DNS, future use, broadcast). 254 (B) is classic networking; A and D are wrong. |
| 2 | **A** | Recall | The route to an IGW decides. Names (B), AZ (C) and CIDR (D) don't. |
| 3 | **B** | Apply | Unassociated subnets use the main table (lab 0307 Fix-it). It's usable (A); nothing is automatic (C, D). |
| 4 | **D** | Analyse | `MapPublicIpOnLaunch` only affects new launches. Reboot (A), waiting (B) and resizing (C) don't add a public IP. |
| 5 | **C** | Recall | Gateway endpoints for S3/DynamoDB are free and private. NAT (A) costs money and uses the internet; B and D are public-side. |
| 6 | **A** | Apply | SG-to-SG on the database port. B and D expose it; C trusts every server in the VPC. |
| 7 | **B** | Analyse | Both paths time out for one server only → its firewall (lab 0308 Fix-it). A, C and D would affect both servers. |
| 8 | **D** | Recall | A, B and C describe security groups. |
| 9 | **A** | Apply | Lab 0308 Step 6. The port is right (B); ACLs work on any subnet (C); both layers must allow traffic (D). |
| 10 | **C** | Analyse | Routing needs unique ranges. A, B and D are false (AWS allows overlapping VPCs; you just can't connect them). |

**If many learners miss the same question:** re-teach at the start of Session 13 with the console's VPC **Resource map** and one
`describe-route-tables --filters Name=association.subnet-id,…` demo (Q2–Q3).

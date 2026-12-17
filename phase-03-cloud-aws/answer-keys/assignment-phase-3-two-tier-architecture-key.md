# Answer Key — Assignment Phase 3: Design a Two-Tier AWS Architecture

> 🔒 Trainer and grader use only. 100 points: 70 from `check.sh` (copy the score from `assignment-result.txt`), 30 marked by hand.
> Pass mark 60. There is no single right design: grade the **reasoning** against K1–K10. The reference below scores 70/70 + 5.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 hand-graded points

| Area | Points | Full marks | Half marks | Zero |
|---|---|---|---|---|
| Justification | 15 | Every major choice names the requirement it serves (Multi-AZ → K3, SG chain → K5, PITR → K6…) and one alternative | Choices listed, some reasons | A list of services |
| Trade-offs and realism | 10 | Discusses NAT cost vs private web tier, Multi-AZ cost, a concrete Diwali scaling plan (ASG min/max, RDS class for the peak week) | Mentions cost or scaling, not both | Ignores the budget or the peak |
| Clarity | 5 | Someone could write Terraform from it: names, CIDRs, ports, sizes, retention days all present | Mostly | Vague ("a database in a private subnet") |

**Common mistakes to comment on:** a NAT gateway per AZ without counting ~US$82/month for two; RDS single-AZ (fails K3); port 22 "from
my IP" (K5 says no SSH from the internet: Session Manager); RPO stated as "daily backups" (fails K6: PITR gives minutes); forgetting
public IPv4 charges; 7-year archive kept in RDS instead of S3 Glacier.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference solution

Paste this into a terminal to create the reference files in `~/codekerdos/labs/assignment-p3` (it **replaces** files there: use a
trainer account or a copy), then run the learner's `check.sh` to confirm 70/70.

````bash
mkdir -p ~/codekerdos/labs/assignment-p3 && cd ~/codekerdos/labs/assignment-p3
cat > network-plan.csv <<'EOF'
name,cidr,az,type
vpc,10.50.0.0/16,-,vpc
public-a,10.50.1.0/24,ap-south-1a,public
public-b,10.50.2.0/24,ap-south-1b,public
private-a,10.50.11.0/24,ap-south-1a,private
private-b,10.50.12.0/24,ap-south-1b,private
EOF
cat > security-groups.csv <<'EOF'
sg,port,source
alb-sg,443,0.0.0.0/0
alb-sg,80,0.0.0.0/0
web-sg,8080,alb-sg
db-sg,5432,web-sg
EOF
cat > cost-estimate.csv <<'EOF'
item,monthly_usd
2 x t3.small web servers (on-demand; 730 h),32.70
Application Load Balancer (730 h + ~1 LCU),23.29
RDS PostgreSQL db.t4g.micro Multi-AZ (730 h),30.66
RDS storage 20 GB gp3 Multi-AZ,5.28
Public IPv4 addresses (2 ALB + 2 web),14.60
S3 Standard 25 GB (images and exports),0.63
S3 Glacier Deep Archive (order archive),0.10
Secrets Manager (1 secret),0.40
Route 53 hosted zone,0.50
total,108.16
EOF
cat > architecture.md <<'EOF'
# Kirana Express on AWS — Two-Tier Architecture

Author: Reference solution · Date: 2026-12-20 · Region: ap-south-1

## 1. Requirements and assumptions
Two tiers (web + PostgreSQL) in ap-south-1, surviving one AZ, 2,000 orders/day with 10x Diwali peaks, a database never reachable from
the internet, RPO 1 h / RTO 4 h, 7-year archive, email alerts, budget 150 USD/month, no root use or long-lived keys.
Assumptions: steady state 5 requests/second, peak 50; the app is stateless (sessions in the database); payments go to an external gateway.

## 2. Architecture diagram
```mermaid
flowchart LR
  U[Customers] -->|HTTPS 443| ALB[Application Load Balancer - public-a + public-b]
  ALB -->|8080| W1[web-1 t3.small - public-a]
  ALB -->|8080| W2[web-2 t3.small - public-b]
  W1 -->|5432| DB[(RDS PostgreSQL Multi-AZ - private-a primary, private-b standby)]
  W2 -->|5432| DB
  W1 --> S3[(S3 images, exports, Glacier archive)]
  W2 --> S3
  CW[CloudWatch alarms] --> SNS[SNS email to on-call]
```

## 3. Network
VPC 10.50.0.0/16 (private range, no overlap with Orbit Bazaar's 10.30.0.0/16). Two public /24 subnets (1a, 1b) with a route
0.0.0.0/0 to the internet gateway hold the ALB and the web servers; two private /24 subnets (1a, 1b) with only the local route hold RDS.
An S3 gateway endpoint (free) serves S3 traffic. No NAT gateway: the web servers sit in public subnets with public IPs for outbound
updates, but their security group accepts traffic from the ALB only, which saves about 82 USD/month for two NAT gateways (K9).

## 4. Security groups and access
alb-sg: 443 and 80 (redirect to 443) from 0.0.0.0/0. web-sg: 8080 from alb-sg only. db-sg: 5432 from web-sg only (K5). No port 22
anywhere: engineers use Systems Manager Session Manager, controlled by IAM and logged. Certificates from ACM on the ALB.

## 5. IAM
Engineers sign in through IAM Identity Center groups (admins, developers, read-only) with MFA; root has MFA and no keys (K10). Web
servers use an instance role: AmazonSSMManagedInstanceCore, CloudWatchAgentServerPolicy, secretsmanager:GetSecretValue on the one
database secret, s3:GetObject/PutObject on the images and exports prefixes. CI/CD deploys with an OIDC role, no stored keys.

## 6. Data tier
RDS PostgreSQL db.t4g.micro, Multi-AZ (synchronous standby in private-b, automatic failover for K3), 20 GB gp3 encrypted with KMS,
deletion protection on. Automated backups kept 7 days with point-in-time restore (RPO of about 5 minutes, K6). Password managed by
Secrets Manager and read by the app's role at runtime. For Diwali week the class is raised to db.t4g.medium in the maintenance window.
Order exports older than 90 days go monthly to S3 and then Glacier Deep Archive for 7 years.

## 7. Monitoring and alerting
Alarm: ALB HTTPCode_Target_5XX_Count >= 10 in 5 minutes, to SNS kirana-alerts (email to on-call)
Alarm: Auto Scaling group average CPUUtilization > 70% for 10 minutes, to kirana-alerts
Alarm: RDS FreeStorageSpace < 4 GB, to kirana-alerts
Alarm: RDS CPUUtilization > 80% for 15 minutes, to kirana-alerts
Logs: the CloudWatch agent ships app and nginx logs to log groups with 30-day retention; one dashboard for the team.

## 8. Backup and disaster recovery
RPO: 1 hour target (achieved: about 5 minutes with RDS point-in-time restore)
RTO: 4 hours target (achieved: about 30 minutes in drills)
Strategy: backup and restore within the Region, with Multi-AZ for AZ failures. RDS snapshots copied daily to ap-south-2 (Hyderabad) by an
AWS Backup plan; S3 versioning plus lifecycle on the images bucket. Web servers are rebuilt from the launch template (no state on them).
Restore runbook: PITR to a new instance with the db-sg and subnet group, switch the app's DB endpoint, verify the health check.
Drills every quarter, timed, runbook updated.

## 9. Cost estimate
Total: 108.16 USD/month steady state (cost-estimate.csv), below the 150 USD budget (K9). Main items: RDS Multi-AZ, the ALB, the two
web servers, public IPv4. Savings: a 1-year Compute Savings Plan on the web servers (about 30% less) after three months of metrics;
Reserved Instance for RDS; Diwali peaks paid on demand by the Auto Scaling group (max 6 servers for one week, about 15 USD extra).
Calculator: https://calculator.aws/#/estimate?id=reference-kirana-express

## 10. Security checklist
- [x] Database in private subnets, not publicly accessible, SG from web-sg only
- [x] No SSH: Session Manager only, logged
- [x] Root user with MFA and no access keys; people through Identity Center with MFA
- [x] Servers use roles; no long-lived keys anywhere
- [x] Encryption at rest (RDS, EBS, S3) and in transit (HTTPS on the ALB, SSL to RDS)
- [x] Database password in Secrets Manager, rotated
- [x] CloudTrail multi-Region trail to a locked S3 bucket
- [x] Budgets and cost anomaly detection with email alerts

## 11. Trade-offs and next steps
Chosen not to: NAT gateways (cost), a private web tier (would need NAT), multi-Region active/active (far beyond budget and RTO needs),
WAF (add when traffic grows). Next with more budget: web servers in private subnets with NAT, AWS WAF on the ALB, CloudFront for images,
a read replica for reporting, Terraform modules and a CI/CD pipeline (Phases 5 and 7).
EOF
ls
````

> The calculator link is a placeholder: a real learner link looks like `https://calculator.aws/#/estimate?id=<40 hex characters>`.
> Prices are approximate `ap-south-1` on-demand rates; accept any estimate within about 20 % that's built from the calculator.

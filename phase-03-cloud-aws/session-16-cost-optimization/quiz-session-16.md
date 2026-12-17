# Quiz — Session 16: Cost Optimization

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which of these keeps costing money even when nothing uses it?

- **A.** An unattached EBS volume
- **B.** A terminated instance
- **C.** An IAM role
- **D.** A security group

### Q2 · Apply

A dev server runs only during office hours (about 50 of the week's 168 hours) but is never switched off. What's the simplest big
saving?

- **A.** A 3-year Reserved Instance
- **B.** Moving it to another Region
- **C.** Stopping it outside office hours (scheduled), about 70 % less compute
- **D.** Doubling its size

### Q3 · Recall

Which pricing model fits a nightly batch job that can be interrupted and restarted?

- **A.** On-Demand only
- **B.** Spot instances
- **C.** A dedicated host
- **D.** A 3-year all-upfront Reserved Instance

### Q4 · Analyse

The team wants to buy a 1-year Savings Plan for its web servers, which run at 4 % CPU. What should happen first?

- **A.** Buy it today: discounts are always good
- **B.** Switch to Spot
- **C.** Add more servers
- **D.** Right-size the servers using their metrics; then commit to the smaller, steady baseline

### Q5 · Recall

Why activate `Project` as a **cost allocation tag**?

- **A.** So Cost Explorer can split and filter costs by project
- **B.** It's required to create resources
- **C.** It encrypts the resources
- **D.** It gives a discount

### Q6 · Apply

Instances in private subnets download several hundred GB a month from S3 through a NAT gateway. How do you cut that cost?

- **A.** Use a bigger NAT gateway
- **B.** Add an S3 gateway VPC endpoint to the private route tables (free), so S3 traffic skips the NAT gateway
- **C.** Make the bucket public
- **D.** Move the instances to the default VPC

### Q7 · Analyse

`delete-vpc` fails with `DependencyViolation`. No instances are left in the VPC. What do you look for first?

- **A.** IAM roles
- **B.** Budgets
- **C.** Network interfaces still in the VPC (`describe-network-interfaces --filters Name=vpc-id,…`), then SGs, subnets and the IGW
- **D.** S3 buckets

### Q8 · Recall

Why does `waste-finder.sh` only **report** and never delete?

- **A.** The AWS CLI can't delete resources
- **B.** Deleting is slower
- **C.** Deleting needs root
- **D.** A bug or a wrong guess in an automatic delete can destroy production; a human decides what goes

### Q9 · Apply

Logs from the last three years are in CloudWatch Logs, never read, and growing. What's the fix?

- **A.** Set a retention period on the log groups (for example 30 days), exporting to S3 first only if an audit needs them
- **B.** Delete the AWS account
- **C.** Turn off the CloudWatch agent everywhere
- **D.** Buy a Savings Plan

### Q10 · Analyse

What's the difference between a **budget** and **Cost Anomaly Detection**?

- **A.** They're the same
- **B.** Budgets alert when spend passes amounts **you** set; anomaly detection learns normal spend and alerts on **unusual** jumps
- **C.** Anomaly detection stops resources automatically
- **D.** Budgets only work on the Paid plan

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

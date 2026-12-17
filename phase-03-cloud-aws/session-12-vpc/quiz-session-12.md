# Quiz — Session 12: VPC

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

How many IP addresses can you use for instances in a `/24` subnet in AWS?

- **A.** 256
- **B.** 254
- **C.** 251
- **D.** 128

### Q2 · Recall

What makes a subnet **public**?

- **A.** Its route table has a route `0.0.0.0/0` to an internet gateway
- **B.** Its name contains "public"
- **C.** It's in Availability Zone `a`
- **D.** Its CIDR starts with 10

### Q3 · Apply

You create subnet `ob-public-c` but never associate a route table with it. Which route table does it use?

- **A.** None: the subnet can't be used
- **B.** The VPC's **main** route table
- **C.** The public route table, automatically
- **D.** The route table of the newest subnet

### Q4 · Analyse

An instance in a newly created subnet is `running` but has `PublicIpAddress: None`. The subnet now has `MapPublicIpOnLaunch=true`.
How do you get the instance reachable from the internet (besides the route)?

- **A.** Reboot it
- **B.** Wait 10 minutes
- **C.** Change the instance type
- **D.** Replace it (launch a new one): the setting only applies at launch

### Q5 · Recall

Which component gives instances in **private** subnets free, private access to S3 without any internet path?

- **A.** A NAT gateway
- **B.** An internet gateway
- **C.** A gateway VPC endpoint for S3
- **D.** An Elastic IP

### Q6 · Apply

In a two-tier design, which rule belongs on the database's security group?

- **A.** tcp 5432 from the web tier's security group
- **B.** tcp 5432 from `0.0.0.0/0`
- **C.** All traffic from the VPC CIDR
- **D.** tcp 22 from `0.0.0.0/0`

### Q7 · Analyse

A second web server can't reach the database (timeout) and the internet can't reach it either; the first web server works. Both run
the same image in the same subnet. What do you check first?

- **A.** The database engine version
- **B.** The second server's security groups: it may have the VPC's default SG instead of the web SG
- **C.** The AMI
- **D.** The Region

### Q8 · Recall

How is a network ACL different from a security group?

- **A.** ACLs are stateful and allow-only
- **B.** ACLs attach to instances
- **C.** ACLs can reference security groups
- **D.** ACLs are stateless, attach to subnets, and have numbered allow and deny rules

### Q9 · Apply

You add a custom network ACL to a private subnet with only one **inbound** rule: allow tcp 5432 from `10.30.0.0/16`. Connections from
the web tier now time out. Why?

- **A.** ACLs are stateless: the database's replies to ephemeral ports (1024–65535) need an **outbound** rule
- **B.** 5432 is the wrong port
- **C.** ACLs only work in public subnets
- **D.** The security group overrides the ACL

### Q10 · Analyse

Why is it a problem if two VPCs you want to connect both use `10.0.0.0/16`?

- **A.** It costs more
- **B.** AWS forbids the second VPC
- **C.** Overlapping ranges can't be routed between: peering or VPN between them won't work
- **D.** DNS stops working

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

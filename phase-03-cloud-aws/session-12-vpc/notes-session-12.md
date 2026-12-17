# Session Notes — Session 12: VPC

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 12 of 18 (4 of 10 in Phase 3) | [0307](0307-vpc-from-scratch.md) · [0308](0308-two-tier-network.md) · [VPC & CIDR cheat sheet](cheatsheet-vpc-cidr.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A VPC is your private network: you plan its addresses, slice it into subnets in two AZs, and a subnet is **public** only if its
route table sends `0.0.0.0/0` to an internet gateway; the classic two-tier design puts web servers in public subnets and the database
in private ones, reachable only through a chain of security groups.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | CIDR in ten minutes (the [cheat sheet](cheatsheet-vpc-cidr.md)) |
| 0:10–1:05 | Lab [0307](0307-vpc-from-scratch.md): VPC, four subnets, IGW, route tables, a test server, the AZ-c Fix-it |
| 1:05–1:55 | Lab [0308](0308-two-tier-network.md): chained SGs, a private "database", testing every path, ACLs, the default-SG Fix-it |
| 1:55–2:00 | Cleanup (servers only: **keep `ob-vpc`** until lab 0314); the [quiz](quiz-session-12.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **VPC** | Private network in one Region with a CIDR range | `ob-vpc` = `10.30.0.0/16` |
| **CIDR** | `/16` = 65,536 addresses, `/24` = 256 | AWS keeps **5** per subnet → 251 usable in a `/24` |
| **Subnet** | A slice of the VPC in **one** AZ | Two AZs for every tier |
| **Internet gateway** | The VPC's door to the internet | Attach it, then route to it |
| **Route table** | Where packets go; one per subnet | Most specific route wins; `local` = inside the VPC |
| **Public subnet** | Route `0.0.0.0/0 → igw` (+ public IPs) | Names don't make subnets public; routes do |
| **Main route table** | Used by subnets without an explicit association | New VPC's main table: only `local` |
| **`MapPublicIpOnLaunch`** | Subnets hand out public IPs | Applies only at launch |
| **Gateway endpoint** | Free private path to S3/DynamoDB | NAT gateways cost money; endpoints for S3 don't |
| **Two tiers** | Web public, data private, SG chain web → db | Test allowed **and** blocked paths |
| **Network ACL** | Stateless subnet firewall | Replies need `1024–65535` rules |

![The ob-vpc network](images/0307-vpc-layout.svg)

![Two tiers](images/0308-two-tier.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws ec2 create-vpc --cidr-block 10.30.0.0/16` · `modify-vpc-attribute --enable-dns-hostnames` | The VPC |
| `aws ec2 create-subnet --cidr-block … --availability-zone ap-south-1a` | A subnet |
| `aws ec2 modify-subnet-attribute --map-public-ip-on-launch` | Public IPs at launch |
| `aws ec2 create-internet-gateway` · `attach-internet-gateway` | The door |
| `aws ec2 create-route-table` · `create-route --destination-cidr-block 0.0.0.0/0 --gateway-id igw-…` | The sign to the door |
| `aws ec2 associate-route-table` · `describe-route-tables --filters Name=association.subnet-id,Values=…` | Which table a subnet uses |
| `aws ec2 create-vpc-endpoint --vpc-endpoint-type Gateway --service-name com.amazonaws.<region>.s3` | Free S3 access for private subnets |
| `aws ec2 describe-network-acls` · `create-network-acl-entry` · `replace-network-acl-association` | ACLs |
| `python3 -c "import ipaddress …"` | CIDR maths you can trust |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Overlapping CIDRs with other VPCs or the office | Can never connect them (peering, VPN) | A company-wide IP plan |
| A "public" subnet without a route to the IGW | Instances unreachable; it's private in all but name | Associate the public route table |
| Forgetting `MapPublicIpOnLaunch` | Instances get no public IP | Set it on public subnets; relaunch existing instances |
| Database in a public subnet "for now" | One SG mistake from the internet | Private subnets, no public IP, SG from the web tier |
| NAT gateway left running in a lab | ~US$45 a month each | Gateway endpoints for S3; delete what you don't need |
| Custom ACL without ephemeral return rules | Mysterious timeouts | Remember ACLs are stateless |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- VPCs come from Terraform modules (Phase 7): three AZs, public/private-app/private-data subnets, NAT gateways per AZ, flow logs on.
- Web servers often live in private subnets behind a public load balancer; only the load balancer is in the public subnets.
- Many VPCs are connected through **Transit Gateway**, offices through Site-to-Site VPN or Direct Connect.
- VPC Flow Logs feed security monitoring and turn "it times out" into `REJECT` records with addresses and ports.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **plan** a network, then let **Python** check the maths.

**Try it:**

```text
Plan a VPC for a shop in ap-south-1 with 3 Availability Zones and three tiers (public, app, data). Use 10.40.0.0/16. Give me
every subnet CIDR in a table, leaving room to add a fourth AZ later.
```

**Prove it:** paste the AI's subnets into this check (edit the list):

```bash
python3 -c "
import ipaddress as i, itertools
vpc = i.ip_network('10.40.0.0/16')
subnets = [i.ip_network(s) for s in ['10.40.1.0/24', '10.40.2.0/24', '10.40.3.0/24']]   # ← the AI's list
print('all inside the VPC:', all(s.subnet_of(vpc) for s in subnets))
print('overlaps:', [(str(a), str(b)) for a, b in itertools.combinations(subnets, 2) if a.overlaps(b)] or 'none')
"
```

**What to look for:** AI plans are usually sensible, but overlaps, subnets outside the VPC range, or "251 usable" mistakes for other
sizes do happen. It also tends to add NAT gateways everywhere: fine for production, a surprise on a learner's bill.

**Takeaway:** use AI for the shape of the design; use code for the arithmetic.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What makes a subnet public or private?
2. How many usable IP addresses does a `/24` subnet have in AWS, and why?
3. Walk me through building a VPC with public and private subnets in two AZs.
4. How do instances in a private subnet reach the internet for updates? And S3 without the internet?
5. Design a two-tier architecture. How does the database stay unreachable from the internet?
6. Security groups vs network ACLs?
7. A new instance in a "public" subnet is unreachable. What do you check, in order?
8. Why should you avoid overlapping CIDR ranges?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) · [Subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) · [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 13 — RDS: a private, encrypted PostgreSQL database with a password nobody knows, then undoing a
`DELETE` disaster with point-in-time restore.

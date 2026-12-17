# 🧰 VPC & CIDR Cheat Sheet — Sessions 12–13

> One page for the terminal next to you. Used in labs 0307–0310 and the Phase 3 assignment.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔢 CIDR Sizes

| CIDR | Addresses | Usable in an AWS subnet | Typical use |
|---|---|---|---|
| `/16` | 65,536 | — | A whole VPC (the largest AWS allows) |
| `/20` | 4,096 | 4,091 | A big subnet (container clusters) |
| `/22` | 1,024 | 1,019 | A large app tier |
| `/24` | 256 | **251** | A normal subnet |
| `/26` | 64 | 59 | A small subnet |
| `/28` | 16 | 11 | The smallest AWS subnet |

**Rule of thumb:** each `/` step halves the size; `2^(32 − prefix)` addresses. AWS keeps **5** per subnet: `.0` network, `.1` VPC
router, `.2` DNS, `.3` reserved, last = broadcast.

**Private ranges (RFC 1918):** `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16`. Never overlap networks you'll connect.

## 🧮 Check It With Python

```bash
python3 -c "import ipaddress as i; n=i.ip_network('10.30.1.0/24'); print(n.num_addresses, n[0], n[-1])"
python3 -c "import ipaddress as i; print([str(s) for s in i.ip_network('10.30.0.0/22').subnets(new_prefix=24)])"
python3 -c "import ipaddress as i; print(i.ip_network('10.30.11.0/24').subnet_of(i.ip_network('10.30.0.0/16')))"
python3 -c "import ipaddress as i; print(i.ip_network('10.30.1.0/24').overlaps(i.ip_network('10.30.1.128/25')))"
```

## 🗺️ Orbit Bazaar's Plan (`ob-vpc`)

| Subnet | CIDR | AZ | Route table | Holds |
|---|---|---|---|---|
| `ob-public-a` | `10.30.1.0/24` | `ap-south-1a` | `ob-public-rt` (`0.0.0.0/0 → igw`) | Web servers, load balancers |
| `ob-public-b` | `10.30.2.0/24` | `ap-south-1b` | `ob-public-rt` | |
| `ob-private-a` | `10.30.11.0/24` | `ap-south-1a` | `ob-private-rt` (`local` only) | Databases (RDS subnet group) |
| `ob-private-b` | `10.30.12.0/24` | `ap-south-1b` | `ob-private-rt` | |

## 🧱 The Building Blocks

| Piece | Free? | One line |
|---|---|---|
| VPC, subnets, route tables, IGW, security groups, ACLs | ✅ | The network itself |
| Gateway endpoint (S3, DynamoDB) | ✅ | Private subnets → S3 without the internet |
| Public IPv4 address | 💰 per hour | On instances, NAT gateways, load balancers, Elastic IPs |
| NAT gateway | 💰💰 ~US$0.06/h + data | Outbound internet for private subnets |
| Interface endpoint (PrivateLink) | 💰 per hour per AZ | Private access to other AWS services |

## 🔥 Firewalls

| | Security group | Network ACL |
|---|---|---|
| Attached to | Network interfaces (instances, RDS, Lambda in VPC) | Subnets |
| Rules | Allow only | Allow + deny, numbered, first match wins |
| State | Stateful | Stateless (replies need `1024–65535`) |
| Source | CIDR **or another SG** | CIDR only |

## ⌨️ Commands

| Command | Does |
|---|---|
| `aws ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc` | Find the VPC |
| `aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[].[CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]'` | Subnets at a glance |
| `aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$SUBNET` | Which table a subnet uses (empty → main) |
| `aws ec2 describe-network-interfaces --filters Name=vpc-id,Values=$VPC` | Everything still inside a VPC |
| `aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG` | Rules of one SG |

## 🧹 Delete Order

Instances / RDS / endpoints / **network interfaces** → security groups (the referencing one first) → subnets → route tables →
detach + delete the IGW → the VPC. `DependencyViolation` = something on the left is still there.

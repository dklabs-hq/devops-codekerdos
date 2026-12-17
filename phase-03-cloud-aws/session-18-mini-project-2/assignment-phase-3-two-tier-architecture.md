# Assignment Phase 3 — Design a Two-Tier AWS Architecture

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | Sessions 9–18 · Labs 0301–0317 | 5–6 hours, take-home | 🟢 Free (a design: nothing is built; the AWS Pricing Calculator is free) | Markdown, Mermaid, CSV, Python 3, the [AWS Pricing Calculator](https://calculator.aws/) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Cloud Engineer interviews almost always include "design an architecture for…". This assignment is that, for a real-sounding client,
written the way architects write it at work: requirements in, a design document, a network plan, a security group matrix and a cost
estimate out, every choice justified. You don't build it (that would cost money); you design it so precisely that someone could.

| Deliverable | What you prove | Points |
|---|---|---|
| `architecture.md` | You can turn requirements into a two-tier design and justify it: network, security, data, monitoring, DR, cost | Auto + trainer |
| `network-plan.csv` | Correct CIDR planning across two AZs | Auto |
| `security-groups.csv` | Least-privilege firewall rules, SG-to-SG chaining | Auto |
| `cost-estimate.csv` | A monthly estimate inside the budget | Auto |

### The client

> 🎫 **Ticket OB-3901 · from Orbit Bazaar's consulting arm:** "Our first external client, **Kirana Express**, a grocery delivery
> start-up in Pune, wants to move its ordering app to AWS. Design it. They'll build it with Terraform next quarter, from your document."

**Kirana Express requirements**

| # | Requirement |
|---|---|
| K1 | Web app (a Python app on Linux) + PostgreSQL database. **Two tiers**: web and data |
| K2 | Customers and data are in India: everything in **`ap-south-1`** |
| K3 | Must survive the loss of **one Availability Zone** |
| K4 | About 2,000 orders a day, **10× peaks** during Diwali week |
| K5 | The database must **never** be reachable from the internet. No SSH from the internet to anything |
| K6 | Database **RPO ≤ 1 hour**, **RTO ≤ 4 hours**; order data kept for 7 years (archive) |
| K7 | Product images (~20 GB) served to customers; old order exports archived cheaply |
| K8 | The on-call engineer gets an **email** when the site errors, a server is overloaded, or the database runs low on storage |
| K9 | Budget: **≤ US$150 a month** for the steady state (peaks may cost more) |
| K10 | Nobody uses the root user or long-lived access keys; servers get AWS access through roles |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**Everything here is new work; no lab folder is needed.** The block creates `~/codekerdos/labs/assignment-p3` with templates. It's
safe to run again: it never overwrites files you've started.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p3
cat > ~/codekerdos/labs/assignment-p3/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 3 — Start here. Creates the templates (only those that don't exist yet).
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p3"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
new() { if [ -e "$1" ]; then ok "$1 exists: kept"; return 1; fi; }
if new architecture.md; then cat > architecture.md <<'EOF'
# Kirana Express on AWS — Two-Tier Architecture

Author: <your name> · Date: <yyyy-mm-dd> · Region: ap-south-1

## 1. Requirements and assumptions
<K1–K10 in your own words, plus every assumption you make (for example peak requests per second)>

## 2. Architecture diagram
<a ```mermaid diagram, or an image file in this folder linked as ![diagram](diagram.png)>

## 3. Network
<VPC CIDR, subnets per AZ and tier (network-plan.csv), route tables, internet access, endpoints; why>

## 4. Security groups and access
<the SG chain (security-groups.csv), how engineers reach servers without SSH from the internet, why>

## 5. IAM
<roles for servers and people, what each may do, no root, no long-lived keys>

## 6. Data tier
<RDS engine, class, Multi-AZ or not, storage, backups (retention in days), encryption, secrets, how K6 is met>

## 7. Monitoring and alerting
<at least three CloudWatch alarms, one per line starting with "Alarm:", their thresholds and who gets the email>

## 8. Backup and disaster recovery
<RPO and RTO in hours, the strategy, what is backed up how, the restore steps, how often you drill>

## 9. Cost estimate
<monthly total, the main items (cost-estimate.csv), how you'd lower it, link to your AWS Pricing Calculator estimate>

## 10. Security checklist
<at least six "- [x]" items you've designed in>

## 11. Trade-offs and next steps
<what you chose not to do and why; what you'd add with more budget>
EOF
ok "architecture.md (template)"; fi
if new network-plan.csv; then printf 'name,cidr,az,type\n' > network-plan.csv; ok "network-plan.csv (header only)"; fi
if new security-groups.csv; then printf 'sg,port,source\n' > security-groups.csv; ok "security-groups.csv (header only)"; fi
if new cost-estimate.csv; then printf 'item,monthly_usd\n' > cost-estimate.csv; ok "cost-estimate.csv (header only)"; fi
echo "READY — your workspace is $W"
START_SH
mv ~/codekerdos/labs/assignment-p3/start-lab.sh.tmp ~/codekerdos/labs/assignment-p3/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p3/start-lab.sh && ~/codekerdos/labs/assignment-p3/start-lab.sh
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Specification

### `architecture.md`

Fill in all **11** sections of the template (`## 1.` … `## 11.`), replacing every `<…>`. Explain **why** for every choice: "RDS
Multi-AZ, because K3 says one AZ may fail" beats "RDS Multi-AZ".

| Section | Must contain |
|---|---|
| 2 · Diagram | A ` ```mermaid ` block (GitHub renders it) **or** a linked image file in the folder |
| 6 · Data tier | The words **Multi-AZ**, a backup retention in **days**, encryption, how the app gets its password |
| 7 · Monitoring | At least **three** lines starting with `Alarm:` |
| 8 · DR | `RPO:` and `RTO:` lines with numbers of hours, meeting K6 |
| 9 · Cost | The monthly total, matching `cost-estimate.csv` |
| 10 · Checklist | At least **six** `- [x]` items |

### `network-plan.csv`

```text
name,cidr,az,type
vpc,10.50.0.0/16,-,vpc
public-a,10.50.1.0/24,ap-south-1a,public
…
```

- One `vpc` row with a **private** range (`10.x`, `172.16–31.x` or `192.168.x`).
- At least **two public** and **two private** subnets, each type in **at least two AZs** of `ap-south-1`.
- Every subnet **inside** the VPC, **no overlaps**.

### `security-groups.csv`

```text
sg,port,source
alb-sg,443,0.0.0.0/0
web-sg,8080,alb-sg
…
```

- `source` is a CIDR **or another SG's name** from the same file.
- The entry point (load balancer or web servers) accepts **80 or 443** from `0.0.0.0/0`.
- The database port (**5432**) is allowed **only** from an SG, never from a CIDR.
- **No** port 22 from `0.0.0.0/0` (better: no port 22 at all).

### `cost-estimate.csv`

```text
item,monthly_usd
2 x t3.small web servers (on-demand),30.37
…
total,…
```

- One row per item, then a `total` row equal to the sum (±1 %), and **≤ 150** (K9).
- Use the [AWS Pricing Calculator](https://calculator.aws/) for `ap-south-1`; put your estimate's share link in section 9.

<details>
<summary>💡 <b>Click to view</b> — hints, if you're stuck for more than 15 minutes</summary>

- Lab 0307's plan and the [VPC & CIDR cheat sheet](../session-12-vpc/cheatsheet-vpc-cidr.md) show the subnet layout; check your CIDRs
  with the cheat sheet's Python lines.
- K3 + K4: two web servers in two AZs behind an **Application Load Balancer**, in an Auto Scaling group (min 2, max 6 for Diwali). The
  ALB lives in the public subnets; the web servers can live in private subnets if you add a way out (NAT gateway: count its cost!) or
  in public subnets with no public SSH.
- K5: lab 0308's SG chain; Session Manager (lab 0304) instead of SSH.
- K6: RDS automated backups + PITR give an RPO of minutes; Multi-AZ covers an AZ failure; 7-year archives go to S3 Glacier (lab 0305).
- K8: CloudWatch alarms + SNS (lab 0311): ALB 5xx, CPU, RDS `FreeStorageSpace`.
- K9: the biggest items are usually the ALB, RDS Multi-AZ and NAT gateways. Public IPv4 addresses cost money too.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p3
cat > ~/codekerdos/labs/assignment-p3/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 3 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p3/assignment-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=assignment-p3; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
A="$DIR/architecture.md"; N="$DIR/network-plan.csv"; G="$DIR/security-groups.csv"; C="$DIR/cost-estimate.csv"
section() { awk -v n="## $1." 'index($0, n) == 1 { on = 1; next } /^## [0-9]+\./ { on = 0 } on' "$A"; }
c_sections() { filled "$A" && [ "$(grep -cE '^## ([1-9]|1[01])\. ' "$A")" -eq 11 ]; }
c_diagram()  { section 2 | grep -q '^```mermaid' || { f=$(section 2 | grep -oE '\]\([^)]+\.(png|svg|jpg)\)' | head -1 | tr -d '()]'); [ -n "$f" ] && [ -s "$DIR/$f" ]; }; }
c_cidrs()    { python3 - "$N" <<'PY'
import csv, ipaddress as i, itertools, sys
rows = list(csv.DictReader(open(sys.argv[1])))
vpc = [i.ip_network(r["cidr"]) for r in rows if r["type"] == "vpc"]
assert len(vpc) == 1 and vpc[0].is_private
subs = [i.ip_network(r["cidr"]) for r in rows if r["type"] in ("public", "private")]
assert subs and all(s.subnet_of(vpc[0]) for s in subs)
assert not any(a.overlaps(b) for a, b in itertools.combinations(subs, 2))
PY
}
c_azs()      { python3 - "$N" <<'PY'
import csv, sys
rows = list(csv.DictReader(open(sys.argv[1])))
for t in ("public", "private"):
    r = [x for x in rows if x["type"] == t]
    assert len(r) >= 2 and len({x["az"] for x in r}) >= 2 and all(x["az"].startswith("ap-south-1") for x in r)
PY
}
c_sgs()      { python3 - "$G" <<'PY'
import csv, sys
rows = list(csv.DictReader(open(sys.argv[1])))
names = {r["sg"] for r in rows}
db = [r for r in rows if r["port"].strip() == "5432"]
assert db and all(r["source"].strip() in names for r in db)
assert not any(r["port"].strip() == "22" and r["source"].strip() == "0.0.0.0/0" for r in rows)
assert any(r["port"].strip() in ("80", "443") and r["source"].strip() == "0.0.0.0/0" for r in rows)
PY
}
c_data()     { section 6 | grep -qi 'multi-az' && section 6 | grep -qiE '[0-9]+ *days?' && section 8 | grep -qE '^RPO: *[0-9.]+ *(h|hour)' && section 8 | grep -qE '^RTO: *[0-9.]+ *(h|hour)'; }
c_alarms()   { [ "$(section 7 | grep -c '^Alarm:')" -ge 3 ]; }
c_cost()     { python3 - "$C" <<'PY'
import csv, sys
rows = list(csv.DictReader(open(sys.argv[1])))
items = [float(r["monthly_usd"]) for r in rows if r["item"].strip().lower() != "total"]
total = [float(r["monthly_usd"]) for r in rows if r["item"].strip().lower() == "total"]
assert len(items) >= 3 and len(total) == 1 and abs(sum(items) - total[0]) <= 0.01 * total[0] and total[0] <= 150
PY
}
c_checklist(){ [ "$(section 10 | grep -c '^- \[x\]')" -ge 6 ]; }
c_calc()     { section 9 | grep -qE 'https://calculator\.aws/#/estimate\?id='; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 3 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "architecture.md: 11 sections, no <blanks>"        "Fill in every section of the template" c_sections
check 5  core    "A diagram (mermaid block or linked image)"        "Section 2" c_diagram
check 10 core    "network-plan.csv: private VPC, no overlaps"       "Subnets inside the VPC, none overlapping" c_cidrs
check 10 core    "2+ public and 2+ private subnets, 2+ AZs each"    "K3: survive one AZ" c_azs
check 15 core    "security-groups.csv: DB only from an SG, no 22"   "K5: SG chain; entry point on 80/443" c_sgs
check 10 core    "Data and DR: Multi-AZ, retention, RPO/RTO hours"  "Sections 6 and 8" c_data
check 5  core    "Three or more alarms"                             "Section 7: lines starting with Alarm:" c_alarms
check 5  core    "cost-estimate.csv: total matches, ≤ 150"           "K9" c_cost
check 5  core    "Security checklist: 6+ items"                     "Section 10: - [x] lines" c_checklist
check 5  stretch "AWS Pricing Calculator link in section 9"         "Share your calculator estimate" c_calc
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p3/check.sh.tmp ~/codekerdos/labs/assignment-p3/check.sh && chmod +x ~/codekerdos/labs/assignment-p3/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p3/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p3/check.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks | 70 | Every `check.sh` core line is ✅ |
| Justification | 15 | Every major choice tied to a requirement (K1–K10), alternatives considered |
| Trade-offs and realism | 10 | Honest about cost vs resilience (NAT, Multi-AZ, ALB); a sensible Diwali plan |
| Clarity | 5 | A teammate could build it in Terraform from this document alone |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. `architecture.md` (plus the diagram image if you used one), `network-plan.csv`, `security-groups.csv`, `cost-estimate.csv`
2. `assignment-result.txt`

Submit before **Phase 4** starts. In interviews, this document is your answer to "design an architecture on AWS": put a cleaned-up
copy in your portfolio (no account IDs).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `check.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| ❌ on sections although you wrote them | Headings must be exactly `## 1. Requirements…`; a `<…>` is still left | `grep -n '<' architecture.md` |
| ❌ on CIDRs | A typo (`10.50.1.0/24 ` with a space), a `/24` outside the `/16`, or an overlap | Check with the cheat sheet's Python lines |
| ❌ on security groups with a correct design | `source` names must match `sg` names exactly | `cut -d, -f1 security-groups.csv \| sort -u` |
| ❌ on RPO/RTO | Lines must start with `RPO:` / `RTO:` and say hours, e.g. `RPO: 1 hour` | Edit section 8 |
| ❌ on cost | The `total` row isn't the sum, or a number has a `$` sign | Plain numbers only |
| The mermaid diagram doesn't render | A syntax error | Paste it into [mermaid.live](https://mermaid.live) |

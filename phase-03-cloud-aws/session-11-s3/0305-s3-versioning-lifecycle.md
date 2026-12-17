# 0305 — S3: Buckets, Versioning, Lifecycle and Encryption

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 11 · S3 | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Free in practice: a few KB of storage and a few hundred requests (fractions of a cent of credits) | Amazon S3, `aws s3` and `aws s3api`, versioning, lifecycle rules, SSE-S3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

**Amazon S3** stores files ("objects") in **buckets**: unlimited space, 99.999999999% durability, paid per
GB per month. Every company keeps something in S3: images, backups, logs, data, static websites. Today Orbit
Bazaar's product images, price lists and logs move there, and you make the bucket **private**,
**encrypted**, **recoverable** (versioning) and **cheaper over time** (lifecycle rules).

| S3 word | Meaning | Orbit Bazaar example |
|---|---|---|
| **Bucket** | A container with a **globally unique** name, in one Region | `ob-assets-<account-id>` in Mumbai |
| **Object** / **key** | A file and its full name; "folders" are just key **prefixes** | `images/shoe-42.svg`, `prices/prices.csv` |
| **Versioning** | Every overwrite or delete keeps the old version | Undo a bad price upload |
| **Delete marker** | What a delete creates in a versioned bucket: the object *looks* gone, old versions stay | Undo an accidental delete |
| **Storage class** | Price/speed tier: Standard, Standard-IA, Glacier Instant Retrieval, … | Logs move to cheaper classes as they age |
| **Lifecycle rule** | Automatic transitions and deletions by age | Logs: cheaper at 30 days, cheapest at 90, gone at 365 |
| **Block Public Access** | Four switches that stop anything in the bucket becoming public | All four **on** |
| **SSE-S3** | Server-side encryption with keys AWS manages, on by default | Every object encrypted at rest |

> 💡 **Analogy:** a bucket is a **warehouse**, keys are **shelf labels** (`images/…` is a label, not a room),
> versioning is a **copy machine** that keeps every old edition in the back, and lifecycle rules are the
> **cleaning crew** who move old boxes to cheaper storage and throw out what nobody needs.

![S3 bucket ob-assets: images, prices and logs prefixes; versioning keeps v1, v2, v3 of prices.csv and a delete marker; lifecycle moves logs to Standard-IA at 30 days, Glacier Instant Retrieval at 90 and deletes them at 365; Block Public Access and SSE-S3 encryption on](images/0305-s3-versioning-lifecycle.svg)

### Your scenario

> 🎫 **Ticket OB-3051 · from the platform lead:** "Product images, price lists and web logs go to S3. Nothing
> public, everything encrypted, every mistake recoverable, and logs must get cheaper as they age and disappear
> after a year."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a bucket in a Region, and check its Block Public Access, encryption and ownership settings
- Upload, list, sync and inspect objects with `aws s3` and `aws s3api`
- Turn on versioning; recover an overwritten object and a deleted one
- Write lifecycle rules: storage class transitions, expiry, old versions, unfinished uploads
- Explain storage classes and when each one is cheaper

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0301](../session-09-cloud-iam/0301-secure-aws-account.md) done | `aws sts get-caller-identity` shows `:user/ob-admin` |
| [0302](../session-09-cloud-iam/0302-iam-least-privilege.md) done | You know bucket ARNs vs object ARNs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0305
cat > ~/codekerdos/labs/0305/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0305 — Start here. Writes env.sh and the files Orbit Bazaar moves to S3:
# product images, three versions of the price list, ten days of web logs. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0305"; mkdir -p "$W/images" "$W/logs" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
export BUCKET=ob-assets-$ACCOUNT
EOF
ok "env.sh: BUCKET=ob-assets-$ACCOUNT"
for p in shoe-42:#1d63ed mug-7:#ea580c lamp-3:#15803d bag-9:#7c3aed cap-1:#dc2626; do
  n=${p%%:*}; c=${p##*:}
  printf '<svg xmlns="http://www.w3.org/2000/svg" width="200" height="120"><rect width="200" height="120" rx="12" fill="%s"/><text x="100" y="68" font-family="sans-serif" font-size="22" fill="#fff" text-anchor="middle">%s</text></svg>\n' "$c" "$n" > "images/$n.svg"
done
printf 'sku,name,price_inr\nOB-1001,Shoe 42,2499\nOB-1002,Mug 7,399\nOB-1003,Lamp 3,1299\n' > prices-v1.csv
printf 'sku,name,price_inr\nOB-1001,Shoe 42,2199\nOB-1002,Mug 7,399\nOB-1003,Lamp 3,1299\n' > prices-v2.csv
printf 'sku,name,price_inr\nOB-1001,Shoe 42,2199\nOB-1002,Mug 7,399\nOB-1003,Lamp 3,1299\nOB-1004,Bag 9,1899\n' > prices-v3.csv
for d in 01 02 03 04 05 06 07 08 09 10; do
  printf '203.0.113.%s - - [%s/Dec/2026:10:00:00 +0530] "GET / HTTP/1.1" 200 512 0.01%s\n' "$d" "$d" "$d" > "logs/access-2026-12-$d.log"
done
ok "images/ (5 product images), prices-v1/v2/v3.csv, logs/ (10 daily logs)"
echo "READY — run: source ~/codekerdos/labs/0305/env.sh"
START_SH
mv ~/codekerdos/labs/0305/start-lab.sh.tmp ~/codekerdos/labs/0305/start-lab.sh && chmod +x ~/codekerdos/labs/0305/start-lab.sh && ~/codekerdos/labs/0305/start-lab.sh
```

</details>

✅ **Checkpoint:** `BUCKET=ob-assets-<your account ID>`, the three file lines, `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0305/env.sh`.

---

### ⭐ Step 1 — A Bucket in Mumbai, Private by Default

```bash
source ~/codekerdos/labs/0305/env.sh && cd ~/codekerdos/labs/0305
aws s3api create-bucket --bucket "$BUCKET" --create-bucket-configuration LocationConstraint="$AWS_REGION" --query Location --output text
aws s3api put-bucket-tagging --bucket "$BUCKET" --tagging 'TagSet=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0305}]'
aws s3api get-bucket-location --bucket "$BUCKET" --output text
aws s3api get-public-access-block --bucket "$BUCKET" --query PublicAccessBlockConfiguration
aws s3api get-bucket-encryption --bucket "$BUCKET" --query 'ServerSideEncryptionConfiguration.Rules[0].ApplyServerSideEncryptionByDefault'
aws s3api get-bucket-ownership-controls --bucket "$BUCKET" --query 'OwnershipControls.Rules[0].ObjectOwnership' --output text
```

**🔍 What new buckets get by default**

| Setting | Value | Meaning |
|---|---|---|
| `LocationConstraint` | `ap-south-1` | The bucket lives in Mumbai (required for every Region except `us-east-1`) |
| Block Public Access | four × `true` | No ACL or policy can make anything public until you change this on purpose |
| Encryption | `AES256` (SSE-S3) | Every object is encrypted at rest with keys AWS manages |
| Object ownership | `BucketOwnerEnforced` | ACLs are switched off; access is controlled by IAM and bucket policies only |

> Bucket names are **global**: if `ob-assets-<account-id>` were taken in *any* account, the create would fail with
> `BucketAlreadyExists`. Adding your account ID makes it unique.

✅ **Checkpoint:** `ap-south-1`, four `true` values, `"SSEAlgorithm": "AES256"`, `BucketOwnerEnforced`.

---

### ⭐ Step 2 — Upload, List and Inspect

```bash
aws s3 sync images "s3://$BUCKET/images/"
aws s3 sync logs "s3://$BUCKET/logs/"
aws s3 cp prices-v1.csv "s3://$BUCKET/prices/prices.csv"
aws s3 ls "s3://$BUCKET/"
aws s3 ls "s3://$BUCKET/" --recursive --human-readable --summarize | tail -3
aws s3api head-object --bucket "$BUCKET" --key images/shoe-42.svg --query '[ContentType,ContentLength,ServerSideEncryption,ETag]' --output text
aws s3 cp "s3://$BUCKET/prices/prices.csv" -
```

**🔍 `aws s3` vs `aws s3api`**

| Command | Use it for |
|---|---|
| `aws s3 cp / sync / ls / rm` | High-level file work, like `cp` and `rsync`: recursion, many files, multipart uploads |
| `aws s3api <operation>` | One API call with every option: settings, versions, metadata |
| `aws s3 sync <dir> s3://…/` | Uploads only new or changed files (run it twice: the second time uploads nothing) |
| `PRE images/` in `ls` | A **prefix**, shown like a folder |
| `cp s3://… -` | Download to standard output |
| `ContentType image/svg+xml` | Guessed from the file extension; browsers rely on it (lab 0306) |

✅ **Checkpoint:** `PRE images/ logs/ prices/`; `Total Objects: 16`; `image/svg+xml … AES256`; the CSV prints three products.

---

### ⭐ Step 3 — Versioning: Every Mistake Recoverable

```bash
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled
aws s3api get-bucket-versioning --bucket "$BUCKET" --output text
aws s3 cp prices-v2.csv "s3://$BUCKET/prices/prices.csv"
aws s3 cp prices-v3.csv "s3://$BUCKET/prices/prices.csv"
aws s3api list-object-versions --bucket "$BUCKET" --prefix prices/ \
  --query 'Versions[].[VersionId,IsLatest,Size,LastModified]' --output table
```

> Versions uploaded **before** versioning was enabled have the version ID `null`.

Now delete an image and bring it back:

```bash
aws s3 rm "s3://$BUCKET/images/cap-1.svg"
aws s3 ls "s3://$BUCKET/images/"
aws s3api list-object-versions --bucket "$BUCKET" --prefix images/cap-1.svg \
  --query '{Versions: Versions[].[VersionId,IsLatest], Markers: DeleteMarkers[].[VersionId,IsLatest]}'
MARKER=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix images/cap-1.svg --query 'DeleteMarkers[0].VersionId' --output text)
aws s3api delete-object --bucket "$BUCKET" --key images/cap-1.svg --version-id "$MARKER"
aws s3 ls "s3://$BUCKET/images/" | grep cap-1
```

**🔍 What a delete does in a versioned bucket**

| Action | Result |
|---|---|
| `aws s3 rm key` | Adds a **delete marker** as the latest version: the object disappears from `ls`, the data stays |
| `delete-object --version-id <marker>` | Deletes the **marker**: the previous version is current again |
| `delete-object --version-id <version>` | Deletes **that version** for good (that's how you really delete) |
| Overwrite | The old content becomes a **noncurrent version**: still stored, still billed |

✅ **Checkpoint:** `Enabled`; three versions of `prices.csv` (the `null` one and two IDs, the newest `True`);
`cap-1.svg` vanishes, shows a delete marker, and is back in the last `ls`.

---

### ⭐ Step 4 — Lifecycle: Cheaper as It Ages, Gone When Useless

> 🎫 **Ticket OB-3052 · from finance:** "Logs are read in the first week and almost never after. Keep them a
> year for audit, as cheaply as possible. And don't pay forever for old versions."

```bash
cat > lifecycle.json <<'EOF'
{
  "Rules": [
    {
      "ID": "logs-age-out",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER_IR" }
      ],
      "Expiration": { "Days": 365 }
    },
    {
      "ID": "old-versions-and-junk",
      "Status": "Enabled",
      "Filter": {},
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30, "NewerNoncurrentVersions": 3 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
EOF
python3 -m json.tool lifecycle.json > /dev/null && echo "JSON OK"
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET" --query 'Rules[].[ID,Status]' --output text
```

**🔍 Storage classes, cheapest last** (Mumbai prices differ slightly; the order doesn't)

| Class | For | Catch |
|---|---|---|
| **Standard** | Data read often | Highest storage price, no retrieval fee |
| **Standard-IA** (infrequent access) | Read rarely, needed fast | Retrieval fee; minimum 30 days and 128 KB billed per object |
| **Glacier Instant Retrieval** | Read a few times a year, needed in milliseconds | Higher retrieval fee; minimum 90 days |
| Glacier Flexible / Deep Archive | Archives, hours to restore | Not instant |
| Intelligent-Tiering | Unknown access patterns | Small monitoring fee per object |

| Rule part | Meaning |
|---|---|
| `Filter: {"Prefix": "logs/"}` | Only keys starting with `logs/`; `{}` = the whole bucket |
| `Transitions` | Change storage class at 30 and 90 days old |
| `Expiration: 365` | Delete current objects after a year (in a versioned bucket: add a delete marker) |
| `NoncurrentVersionExpiration` | Delete old versions 30 days after they're replaced, but always keep the 3 newest |
| `AbortIncompleteMultipartUpload` | Clean up failed large uploads, which are billed but invisible in `ls` |

> Lifecycle runs once a day, in the background. Objects smaller than 128 KB aren't moved to other classes by
> default (it would cost more than it saves), so our tiny demo logs stay in Standard: the rules are what matters.

✅ **Checkpoint:** `JSON OK`, then `logs-age-out Enabled` and `old-versions-and-junk Enabled`.

---

### ⭐ Step 5 — Prove It's Private

```bash
curl -s -o /dev/null -w 'anonymous GET: %{http_code}\n' "https://$BUCKET.s3.$AWS_REGION.amazonaws.com/prices/prices.csv"
aws s3api get-object --bucket "$BUCKET" --key prices/prices.csv /dev/stdout --query ServerSideEncryption --output text | tail -1
aws s3api get-bucket-policy --bucket "$BUCKET" 2>&1 | tail -1
```

**🔍 Reading it:** the anonymous request gets **`403`**: no policy allows strangers, and Block Public Access would
stop one anyway. Your signed CLI request works, and S3 says the object is stored with `AES256`.
`NoSuchBucketPolicy` means nothing is granted to anyone outside your account's IAM. (Lab 0306 opens one bucket to the
public, on purpose.)

✅ **Checkpoint:** `anonymous GET: 403`, `AES256`, `NoSuchBucketPolicy`.

---

### 🚀 Step 6 — `sync --delete`, Safely  ·  *stretch*

`aws s3 sync --delete` makes the bucket match your folder **exactly**: files missing locally get deleted remotely.
Powerful, and a classic way to wipe a bucket by syncing the wrong folder. Always dry-run first:

```bash
source ~/codekerdos/labs/0305/env.sh && cd ~/codekerdos/labs/0305
mkdir -p /tmp/empty-0305
aws s3 sync /tmp/empty-0305 "s3://$BUCKET/images/" --delete --dryrun | tee sync-dryrun.txt
aws s3 sync logs "s3://$BUCKET/logs/" --exclude '*' --include 'access-2026-12-0[1-3].log' --dryrun
```

✅ **Checkpoint:** `sync-dryrun.txt` lists five `(dryrun) delete:` lines (nothing was deleted); the second command
shows nothing to upload (the files are already there and unchanged).

---

## 🧪 Fix-it: "Every Price on the Site Is Gone"  ·  ~10 min

> 🎫 **Incident OB-3053:** "After last night's deploy the shop shows no products. The deploy script
> uploaded a new `prices/prices.csv`. Get yesterday's prices back. Now."

Replay the bad deploy:

```bash
source ~/codekerdos/labs/0305/env.sh && cd ~/codekerdos/labs/0305
printf 'sku,name,price_inr\n' > prices-broken.csv
aws s3 cp prices-broken.csv "s3://$BUCKET/prices/prices.csv"
aws s3 cp "s3://$BUCKET/prices/prices.csv" -
```

1. Which S3 feature makes this a two-minute fix instead of a disaster?
2. Find the last **good** version: list the versions of `prices/prices.csv` with their sizes.
3. Make it the current version again **without** deleting the broken one (keep the evidence), and prove the file
   matches `prices-v3.csv`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. **Versioning** (Step 3): the overwrite only made the good file a noncurrent version.
2. and 3. Paste into your terminal:

```bash
source ~/codekerdos/labs/0305/env.sh && cd ~/codekerdos/labs/0305
aws s3api list-object-versions --bucket "$BUCKET" --prefix prices/prices.csv \
  --query 'Versions[].[VersionId,IsLatest,Size,LastModified]' --output table
GOOD=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix prices/prices.csv \
  --query 'Versions[?IsLatest==`false`] | [0].VersionId' --output text)
echo "restoring version $GOOD"
aws s3api copy-object --bucket "$BUCKET" --key prices/prices.csv \
  --copy-source "$BUCKET/prices/prices.csv?versionId=$GOOD" --query 'VersionId' --output text
aws s3 cp "s3://$BUCKET/prices/prices.csv" - | diff - prices-v3.csv && echo "✔ matches prices-v3.csv"
aws s3api list-object-versions --bucket "$BUCKET" --prefix prices/prices.csv --query 'length(Versions)'
```

The table shows the broken version (`19` bytes, `IsLatest True`) on top, and the good one (`97` bytes) just under it:
versions are listed newest first, so `[0]` of the non-latest ones is the version right before the bad deploy.
`copy-object` copies that version **onto itself as a new version**: current again, history kept. `diff` prints
nothing and `✔ matches prices-v3.csv`; there are now `5` versions.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0305/incident.md <<'EOF'
Symptom: <what the shop and the file looked like>
Cause:   <what the deploy did>
Fix:     <how you found and restored the good version, and the proof>
EOF
nano ~/codekerdos/labs/0305/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0305/incident.md <<'EOF'
Symptom: the shop showed no products; s3://<bucket>/prices/prices.csv contained only the header line (19 bytes)
Cause:   the deploy script overwrote prices/prices.csv with an empty price list; versioning kept the previous good version as noncurrent
Fix:     list-object-versions found the last good version (97 bytes, just before the bad one); copy-object with ?versionId= made it current again, keeping the broken one as evidence; diff with prices-v3.csv shows no difference
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0305/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Versioning is on for anything that matters, together with lifecycle rules for old versions, or the bill
  grows forever. **MFA Delete** or **Object Lock** protect backups from deletion, even by admins (ransomware).
- Buckets are encrypted with **SSE-KMS** customer keys when audits need key control, and access is logged
  (server access logs or CloudTrail data events).
- Block Public Access is switched on for the **whole account**; the rare public content goes through **CloudFront**.
- **Cross-Region replication** copies critical buckets to another Region for disaster recovery (lab 0313).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0305
cat > ~/codekerdos/labs/0305/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0305 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0305/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0305; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null) || ACCOUNT=""
[ -n "$ACCOUNT" ] || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()  { aws --region "$AWS_REGION" --output text "$@" 2>/dev/null; }     # a <service> <command> …  → text
aj() { aws --region "$AWS_REGION" --output json "$@" 2>/dev/null; }     # the same, as JSON
B="ob-assets-$ACCOUNT"
c_bucket()   { [ "$(a s3api get-bucket-location --bucket "$B")" = "$AWS_REGION" ] && a s3api get-bucket-tagging --bucket "$B" --query 'TagSet[?Key==`Project`].Value' | grep -q orbit-bazaar; }
c_bpa()      { [ "$(a s3api get-public-access-block --bucket "$B" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls,BlockPublicPolicy,RestrictPublicBuckets]' | tr '\t' ' ')" = "True True True True" ]; }
c_enc()      { a s3api get-bucket-encryption --bucket "$B" --query 'ServerSideEncryptionConfiguration.Rules[0].ApplyServerSideEncryptionByDefault.SSEAlgorithm' | grep -qE '^(AES256|aws:kms)'; }
c_vers()     { [ "$(a s3api get-bucket-versioning --bucket "$B" --query Status)" = Enabled ]; }
c_life()     { local L; L=$(aj s3api get-bucket-lifecycle-configuration --bucket "$B") || return 1
               printf '%s' "$L" | grep -q '"Prefix": "logs/"' && printf '%s' "$L" | grep -q '"STANDARD_IA"' && printf '%s' "$L" | grep -q '"Expiration"' \
               && printf '%s' "$L" | grep -q '"NoncurrentVersionExpiration"' && printf '%s' "$L" | grep -q '"AbortIncompleteMultipartUpload"'; }
c_objects()  { [ "$(a s3api list-objects-v2 --bucket "$B" --prefix images/ --query 'KeyCount')" -ge 5 ] && [ "$(a s3api list-objects-v2 --bucket "$B" --prefix logs/ --query 'KeyCount')" -ge 10 ]; }
c_prices()   { [ "$(aws s3 cp "s3://$B/prices/prices.csv" - 2>/dev/null | sha)" = "$(sha < "$DIR/prices-v3.csv")" ] \
               && [ "$(a s3api list-object-versions --bucket "$B" --prefix prices/prices.csv --query 'length(Versions)')" -ge 4 ]; }
c_private()  { [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "https://$B.s3.$AWS_REGION.amazonaws.com/prices/prices.csv")" = 403 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_dryrun()   { [ "$(grep -c '(dryrun) delete:' "$DIR/sync-dryrun.txt")" -ge 5 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Bucket in $AWS_REGION, tagged Project"             "Step 1" c_bucket
check 10 core    "Block Public Access: all four on"                  "Step 1: never switch these off on this bucket" c_bpa
check 10 core    "Default encryption configured"                     "Step 1: get-bucket-encryption" c_enc
check 10 core    "Versioning enabled"                                "Step 3" c_vers
check 15 core    "Lifecycle: logs transitions/expiry + old versions" "Step 4: both rules from lifecycle.json" c_life
check 10 core    "images/ (5+) and logs/ (10+) uploaded"             "Step 2: aws s3 sync" c_objects
check 15 core    "prices.csv restored to v3, history kept"           "Fix-it: copy-object from the good version" c_prices
check 5  core    "Anonymous requests get 403"                        "Step 5: no public policy on this bucket" c_private
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "sync-dryrun.txt shows the deletes it would do"     "Step 6" c_dryrun
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0305/verify.sh.tmp ~/codekerdos/labs/0305/verify.sh && chmod +x ~/codekerdos/labs/0305/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0305/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0305/verify.sh
```

| Check | Points |
|---|---|
| Bucket, Block Public Access, encryption, privacy | 35 |
| Versioning and lifecycle | 25 |
| Objects uploaded | 10 |
| Fix-it: prices restored, `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0305/verify-result.txt`
2. `lifecycle.json` and `incident.md` from `~/codekerdos/labs/0305`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `IllegalLocationConstraintException` | `LocationConstraint` doesn't match the Region you call | Both must be `ap-south-1`: `echo $AWS_REGION` |
| `BucketAlreadyOwnedByYou` | You created it already | Fine: carry on |
| `BucketAlreadyExists` | Someone else owns that name | Bucket names are global; use the `ob-assets-<account-id>` name from `env.sh` |
| `MalformedXML` on lifecycle | A rule is missing `Filter`, `Status` or `ID`, or JSON is wrong | Copy `lifecycle.json` again; `python3 -m json.tool lifecycle.json` |
| `cap-1.svg` doesn't come back | You deleted a real **version**, not the delete marker | Check `list-object-versions`; if the version is gone, upload `images/cap-1.svg` again |
| Fix-it restored the wrong version | You picked by position after extra uploads | Pick by **size** in the table (97 bytes) and pass that `VersionId` as `GOOD` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep the bucket**: lab 0306 (same session) uses it, and its Cleanup deletes both S3 buckets of Session 11. Doing
0305 on its own? Empty and delete the bucket now (a versioned bucket needs every version and delete marker removed):

```bash
source ~/codekerdos/labs/0305/env.sh
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions --bucket "$BUCKET" --query '{Objects: Versions[].{Key: Key, VersionId: VersionId}}' --output json)" --query 'length(Deleted)'
aws s3api list-object-versions --bucket "$BUCKET" --query 'length(DeleteMarkers || `[]`)'
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions --bucket "$BUCKET" --query '{Objects: DeleteMarkers[].{Key: Key, VersionId: VersionId}}' --output json)" --query 'length(Deleted)'
aws s3api delete-bucket --bucket "$BUCKET"
aws s3 ls | grep -c "$BUCKET"
```

The second line prints how many delete markers are left; run the third only if it isn't `0`. The last line prints `0`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Buckets are regional with **global** names; "folders" are key **prefixes**.
- New buckets: **Block Public Access** on, **SSE-S3** encryption on, **ACLs off**. Keep it that way.
- `aws s3` for file work (`cp`, `sync`, `ls`); `aws s3api` for settings and versions.
- **Versioning**: overwrites keep old versions; deletes add **delete markers**. Restore with `copy-object
  ?versionId=` or by deleting the marker.
- **Lifecycle**: transitions to cheaper classes, expiry, `NoncurrentVersionExpiration`,
  `AbortIncompleteMultipartUpload`.
- `sync --delete` deletes remotely: always `--dryrun` first.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **Object Lock**, MFA Delete and S3 Backup: write-once storage for backups and compliance
- Cross-Region and same-Region **replication** (DR: lab 0313 discusses it)
- **SSE-KMS** with customer managed keys, and S3 Bucket Keys
- S3 event notifications (an upload triggers a Lambda: the pattern behind lab 0315)
- S3 Storage Lens, Inventory and access logs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Using versioning in S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [Managing the lifecycle of objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [S3 storage classes](https://aws.amazon.com/s3/storage-classes/) · [Blocking public access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0306 — S3 Static Website, Bucket Policies and Presigned URLs](0306-s3-static-website.md)

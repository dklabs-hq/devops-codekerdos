# 0306 — S3 Static Website, Bucket Policies and Presigned URLs

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 11 · S3 | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Free in practice: a few KB and a few hundred requests | Amazon S3 static website hosting, bucket policies, Block Public Access, presigned URLs, `curl` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A website made only of files (HTML, CSS, JavaScript, images) doesn't need a server: S3 can serve it straight
from a bucket, for almost nothing, and it never goes down for patching. To do that, one bucket must become
**public on purpose**, through a **bucket policy**, while everything else stays private. And when a private file
must be shared for a few minutes (an invoice), S3 signs a **presigned URL** that expires.

| Piece | What it is | Today |
|---|---|---|
| **Static website hosting** | S3 answers HTTP requests for a bucket, with an index page and an error page | `ob-site-<account>`: the Diwali sale page |
| **Website endpoint** | `http://<bucket>.s3-website.<region>.amazonaws.com` (HTTP only) | The address you share |
| **Bucket policy** | A **resource-based** policy on the bucket: who may do what to it, including the anonymous public (`"Principal": "*"`) | `s3:GetObject` for everyone, on the site's objects only |
| **Block Public Access** | The safety switches from lab 0305; two must be relaxed for a public policy to work | Only on the site bucket |
| **Presigned URL** | A normal object URL plus a signature and an expiry: whoever has it may download that one object until it expires | A customer's invoice, valid for 5 minutes |

> 💡 **Analogy:** the site bucket is a **shop window**: anyone walking by can look, nobody can reach in and
> change the display. The assets bucket is the **stockroom**. A presigned URL is a **one-time pass** to the
> stockroom for one box, with a time stamped on it.

![Two buckets: ob-site is public through a bucket policy allowing s3:GetObject to everyone on ob-site/* and serves the website endpoint over HTTP with index.html and error.html; ob-assets stays private with Block Public Access on, and an invoice is shared through a presigned URL that expires after 5 minutes](images/0306-static-site-presign.svg)

### Your scenario

> 🎫 **Ticket OB-3061 · from marketing:** "We need a Diwali sale page live today, without waiting for a
> server. And support keeps emailing invoices as attachments: give customers a download link that stops
> working after a few minutes instead."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Host a static website on S3 with index and error documents
- Write a bucket policy that makes exactly one bucket's objects readable by the public, and nothing more
- Explain Block Public Access at bucket and account level, and when to relax it
- Tell the website endpoint from the REST endpoint, and check content types
- Share a private object with a presigned URL, and see it expire

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0305](0305-s3-versioning-lifecycle.md) done | You have the `ob-assets-<account>` bucket (Step 0 creates a plain one if it's gone) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0306
cat > ~/codekerdos/labs/0306/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0306 — Start here. Writes env.sh, the Diwali sale website files and a customer invoice,
# and makes sure the private assets bucket from 0305 exists. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0306"; mkdir -p "$W/site/css" "$W/site/images" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
export SITE=ob-site-$ACCOUNT
export BUCKET=ob-assets-$ACCOUNT
export SITE_URL=http://ob-site-$ACCOUNT.s3-website.$AWS_REGION.amazonaws.com
EOF
ok "env.sh: SITE=ob-site-$ACCOUNT, BUCKET=ob-assets-$ACCOUNT"
if ! aws s3api head-bucket --bucket "ob-assets-$ACCOUNT" 2>/dev/null; then
  aws s3api create-bucket --bucket "ob-assets-$ACCOUNT" --create-bucket-configuration LocationConstraint="$AWS_REGION" >/dev/null
  ok "created a plain private ob-assets-$ACCOUNT (0305's bucket was missing)"
else ok "ob-assets-$ACCOUNT exists (private)"; fi

cat > site/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Orbit Bazaar · Diwali Sale</title><link rel="stylesheet" href="css/style.css"></head>
<body><main>
<img src="images/diya.svg" alt="" width="96">
<h1>🪔 Orbit Bazaar Diwali Sale</h1>
<p>Up to <strong>40% off</strong> shoes, lamps and gifts. Served from S3: no server anywhere.</p>
<p><a href="/sale/terms.html">Sale terms</a></p>
</main></body></html>
EOF
cat > site/error.html <<'EOF'
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>Not found · Orbit Bazaar</title><link rel="stylesheet" href="/css/style.css"></head>
<body><main><h1>404 — this page went shopping</h1><p><a href="/">Back to the Diwali sale</a></p></main></body></html>
EOF
cat > site/css/style.css <<'EOF'
body { font-family: system-ui, sans-serif; background: #fff7ed; color: #431407; margin: 0; }
main { max-width: 40rem; margin: 4rem auto; padding: 2rem; background: #fff; border-radius: 1rem; text-align: center; }
h1 { color: #c2410c; }
EOF
printf '<svg xmlns="http://www.w3.org/2000/svg" width="96" height="96"><ellipse cx="48" cy="70" rx="40" ry="16" fill="#c2410c"/><path d="M48 12 C60 32 60 46 48 52 C36 46 36 32 48 12Z" fill="#f59e0b"/></svg>\n' > site/images/diya.svg
printf 'ORBIT BAZAAR — TAX INVOICE INV-1001\nCustomer: A. Sharma\nItem: Shoe 42 x1  INR 2199.00\nTotal: INR 2199.00\n' > INV-1001.txt
ok "site/ (index, error, css, image) and INV-1001.txt"
echo "READY — run: source ~/codekerdos/labs/0306/env.sh"
START_SH
mv ~/codekerdos/labs/0306/start-lab.sh.tmp ~/codekerdos/labs/0306/start-lab.sh && chmod +x ~/codekerdos/labs/0306/start-lab.sh && ~/codekerdos/labs/0306/start-lab.sh
```

</details>

✅ **Checkpoint:** `SITE=ob-site-…`, `ob-assets-… exists`, `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0306/env.sh`.

---

### ⭐ Step 1 — A Bucket That Serves a Website

```bash
source ~/codekerdos/labs/0306/env.sh && cd ~/codekerdos/labs/0306
aws s3api create-bucket --bucket "$SITE" --create-bucket-configuration LocationConstraint="$AWS_REGION" --query Location --output text
aws s3api put-bucket-tagging --bucket "$SITE" --tagging 'TagSet=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0306}]'
aws s3 sync site "s3://$SITE/" --cache-control max-age=300
aws s3 website "s3://$SITE/" --index-document index.html --error-document error.html
aws s3api get-bucket-website --bucket "$SITE"
curl -s -o /dev/null -w 'website before the policy: %{http_code}\n' "$SITE_URL"
```

**🔍 What you have so far:** website hosting is **on** (index and error documents set), but the bucket is still
private, so the website endpoint answers **`403 Forbidden`**. Hosting only decides **how** S3 answers;
**who** may read is still decided by policies.

✅ **Checkpoint:** `IndexDocument … index.html`, `ErrorDocument … error.html`, and `website before the policy: 403`.

---

### ⭐ Step 2 — Public on Purpose: Block Public Access and a Bucket Policy

```bash
aws s3control get-public-access-block --account-id "$ACCOUNT" --query 'PublicAccessBlockConfiguration' 2>&1 | head -6
aws s3api put-public-access-block --bucket "$SITE" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false
cat > site-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsiteFiles",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$SITE/*"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$SITE" --policy file://site-policy.json
aws s3api get-bucket-policy-status --bucket "$SITE" --query PolicyStatus.IsPublic
curl -s "$SITE_URL" | grep '<h1>'
```

**🔍 The four Block Public Access switches**

| Switch | Blocks | Site bucket |
|---|---|---|
| `BlockPublicAcls` | New public ACLs | `true`: ACLs stay off |
| `IgnorePublicAcls` | Existing public ACLs | `true` |
| `BlockPublicPolicy` | **New** bucket policies that grant public access | `false`: we need one |
| `RestrictPublicBuckets` | Public access through an **existing** public policy | `false` |

| Policy field | Meaning |
|---|---|
| `"Principal": "*"` | Anyone, including anonymous visitors: that's what makes it public |
| `"Action": "s3:GetObject"` | Read objects. **Not** list, upload or delete |
| `"Resource": "arn:aws:s3:::<site>/*"` | Every **object** in the site bucket (`/*`), not the bucket itself |

> 🔐 The first command shows the **account-level** switches. If it prints four `true` values, account settings override
> the bucket: see Troubleshooting. If it says `NoSuchPublicAccessBlockConfiguration`, nothing is set at account level.

✅ **Checkpoint:** `true` (the policy is public), then `<h1>🪔 Orbit Bazaar Diwali Sale</h1>`. Open `$SITE_URL`
(`echo $SITE_URL`) in your browser.

---

### ⭐ Step 3 — Website Endpoint vs REST Endpoint

```bash
curl -s -o /dev/null -w 'index:        %{http_code}\n' "$SITE_URL/"
curl -s -w '\nmissing page: %{http_code}\n' "$SITE_URL/no-such-page.html" | tail -2
curl -sI "$SITE_URL/css/style.css" | grep -iE '^(content-type|cache-control)'
curl -s -o /dev/null -w 'REST object:  %{http_code}\n' "https://$SITE.s3.$AWS_REGION.amazonaws.com/index.html"
curl -s "https://$SITE.s3.$AWS_REGION.amazonaws.com/" | grep -o '<Code>[A-Za-z]*</Code>'
curl -s -o /dev/null -w 'HTTPS website: %{http_code}\n' --max-time 5 "https://$SITE.s3-website.$AWS_REGION.amazonaws.com/" || echo "HTTPS website: no answer"
```

**🔍 Two ways into the same bucket**

| | Website endpoint `…s3-website.<region>…` | REST endpoint `…s3.<region>…` |
|---|---|---|
| `/` | `index.html` | A bucket **listing** request: `AccessDenied` (we didn't allow `s3:ListBucket`, good) |
| Missing page | Your `error.html`, status `404` | XML error |
| Protocol | **HTTP only** | HTTPS |
| Use | Browsers | Programs and the CLI |

`Content-Type: text/css` came from the file extension at upload; a wrong content type makes browsers ignore a
stylesheet or download a page instead of showing it. For HTTPS and your own domain, companies put **CloudFront**
in front (skipped in this course).

✅ **Checkpoint:** `index: 200`; your error page text, then `missing page: 404`; `content-type: text/css` and
`cache-control: max-age=300`; `REST object: 200`; `<Code>AccessDenied</Code>`; the HTTPS website line fails or times out.

---

### ⭐ Step 4 — A Presigned URL for a Private Invoice

> 🎫 **Ticket OB-3062 · from support:** "Customers need their invoice, but invoices must never be public."

```bash
source ~/codekerdos/labs/0306/env.sh && cd ~/codekerdos/labs/0306
aws s3 cp INV-1001.txt "s3://$BUCKET/invoices/INV-1001.txt"
curl -s -o /dev/null -w 'plain URL:   %{http_code}\n' "https://$BUCKET.s3.$AWS_REGION.amazonaws.com/invoices/INV-1001.txt"
URL=$(aws s3 presign "s3://$BUCKET/invoices/INV-1001.txt" --expires-in 300)
echo "$URL" | tr '?&' '\n\n' | cut -c1-60
curl -s "$URL" | head -1
FRESH=$(curl -s -o /dev/null -w '%{http_code}' "$URL")
SHORT=$(aws s3 presign "s3://$BUCKET/invoices/INV-1001.txt" --expires-in 5)
sleep 8
EXPIRED=$(curl -s -o /dev/null -w '%{http_code}' "$SHORT")
curl -s "$SHORT" | grep -o '<Message>[^<]*</Message>'
printf 'fresh: %s\nexpired: %s\n' "$FRESH" "$EXPIRED" | tee presign-check.txt
unset URL SHORT
```

**🔍 Inside a presigned URL**

| Part | Meaning |
|---|---|
| `X-Amz-Credential` | **Who** signed it: your identity (your permissions are what the link uses) |
| `X-Amz-Expires=300` | Valid for 300 seconds after `X-Amz-Date` |
| `X-Amz-Security-Token` | Present because your CLI uses temporary credentials (`aws login`) |
| `X-Amz-Signature` | Proves nobody changed the URL; edit one character and it fails |

> 🔐 Treat a live presigned URL like a password until it expires: don't paste it into chats or tickets. A URL also
> can't outlive the credentials that signed it: with `aws login` that's at most your session.

✅ **Checkpoint:** `plain URL: 403`; the URL's parts; `ORBIT BAZAAR — TAX INVOICE INV-1001`;
`Request has expired`; `presign-check.txt` says `fresh: 200` and `expired: 403`.

---

### 🚀 Step 5 — Redirect an Old Page  ·  *stretch*

> 🎫 **Ticket OB-3063 · from marketing:** "Last year's `/old-sale.html` is in thousands of emails. Send those
> visitors to the new page."

```bash
source ~/codekerdos/labs/0306/env.sh && cd ~/codekerdos/labs/0306
cat > website.json <<'EOF'
{
  "IndexDocument": { "Suffix": "index.html" },
  "ErrorDocument": { "Key": "error.html" },
  "RoutingRules": [
    { "Condition": { "KeyPrefixEquals": "old-sale.html" },
      "Redirect": { "ReplaceKeyWith": "index.html", "HttpRedirectCode": "301" } }
  ]
}
EOF
aws s3api put-bucket-website --bucket "$SITE" --website-configuration file://website.json
sleep 5; curl -sI "$SITE_URL/old-sale.html" | grep -iE '^(HTTP|location)'
```

✅ **Checkpoint:** `HTTP/1.1 301 Moved Permanently` and a `Location:` ending in `/index.html`.

---

## 🧪 Fix-it: "The Sale Page Says 403 Forbidden"  ·  ~10 min

> 🎫 **Incident OB-3064:** "Security asked us to 'tighten' the website bucket policy. A teammate rewrote it.
> Since then the Diwali page shows **403 Forbidden** to every customer. The files are all still there."

Replay the teammate's change:

```bash
source ~/codekerdos/labs/0306/env.sh && cd ~/codekerdos/labs/0306
cat > site-policy-teammate.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "PublicReadTightened", "Effect": "Allow", "Principal": "*",
      "Action": "s3:GetObject", "Resource": "arn:aws:s3:::$SITE" }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$SITE" --policy file://site-policy-teammate.json
curl -s -o /dev/null -w '%{http_code}\n' "$SITE_URL"
aws s3 ls "s3://$SITE/" --recursive | wc -l
```

1. The files are there and the policy still says `Allow`, `*`, `s3:GetObject`. Why does every request get 403?
2. Compare the teammate's `Resource` with yours (`diff site-policy.json site-policy-teammate.json`). Which one
   matches an object like `index.html`?
3. Put the working policy back, and prove the page and the 404 page work again. What would a genuinely *tighter*
   policy look like?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `s3:GetObject` acts on **objects**, but the teammate's `Resource` is the **bucket** ARN (`arn:aws:s3:::<site>`,
   no `/*`). No object matches, so nothing is allowed: the default deny returns 403. (The same mistake as
   lab 0302, the other way round.)
2. `arn:aws:s3:::<site>/*` matches every object; `arn:aws:s3:::<site>` matches only the bucket.
3. ```bash
   source ~/codekerdos/labs/0306/env.sh && cd ~/codekerdos/labs/0306
   aws s3api put-bucket-policy --bucket "$SITE" --policy file://site-policy.json
   aws s3api get-bucket-policy --bucket "$SITE" --query Policy --output text | grep -o '"Resource":"[^"]*"'
   curl -s -o /dev/null -w 'index: %{http_code}\n' "$SITE_URL"
   curl -s -o /dev/null -w 'missing: %{http_code}\n' "$SITE_URL/nope.html"
   ```
   `"Resource":"arn:aws:s3:::ob-site-<account>/*"`, `index: 200`, `missing: 404`. The original policy was already
   tight: read-only, objects only, one bucket. "Tighter" would mean a narrower prefix (for example only
   `site/*` if the bucket held other things), or allowing only CloudFront instead of `*`, never dropping the `/*`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0306/incident.md <<'EOF'
Symptom: <what customers saw, and what was still fine>
Cause:   <the exact difference in the policy, and why it matters>
Fix:     <what you ran, and the proof>
EOF
nano ~/codekerdos/labs/0306/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0306/incident.md <<'EOF'
Symptom: every request to the Diwali sale website got 403 Forbidden, although all files were still in the bucket and the policy still allowed s3:GetObject to *
Cause:   the "tightened" policy used Resource arn:aws:s3:::<site> (the bucket) instead of arn:aws:s3:::<site>/* (its objects); GetObject acts on objects, so nothing matched and the default deny applied
Fix:     put-bucket-policy with site-policy.json again (Resource <site>/*); the website answers 200 and the missing page 404 with error.html
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0306/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Real static sites are served through **CloudFront** (HTTPS, your own domain, caching worldwide) with the
  bucket kept **private** and readable only by CloudFront (Origin Access Control). The public bucket policy you
  wrote today is the simplest version of the idea.
- Account-wide Block Public Access stays **on**; public websites live in a separate account or go through
  CloudFront, and tools (AWS Config, Security Hub) alert on any public bucket.
- Presigned URLs are created by the **application**, per request, with a short expiry: download links, and also
  uploads straight from the browser to S3 (presigned PUT).
- Frontends deploy with `aws s3 sync --delete` from a CI pipeline (Phase 5), followed by a CloudFront cache
  invalidation.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0306
cat > ~/codekerdos/labs/0306/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0306 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0306/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0306; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
S="ob-site-$ACCOUNT"; U="http://$S.s3-website.$AWS_REGION.amazonaws.com"
c_bucket()   { [ "$(a s3api get-bucket-location --bucket "$S")" = "$AWS_REGION" ] && a s3api get-bucket-tagging --bucket "$S" --query 'TagSet[?Key==`Project`].Value' | grep -q orbit-bazaar; }
c_website()  { [ "$(a s3api get-bucket-website --bucket "$S" --query '[IndexDocument.Suffix,ErrorDocument.Key]' | tr '\t' ' ')" = "index.html error.html" ]; }
c_policy()   { local P; P=$(a s3api get-bucket-policy --bucket "$S" --query Policy | tr -d ' \n')
               printf '%s' "$P" | grep -q "\"Resource\":\"arn:aws:s3:::$S/\*\"" && printf '%s' "$P" | grep -q '"Principal":"\*"' \
               && ! printf '%s' "$P" | grep -qE 's3:(Put|Delete|List)|"s3:\*"|"Action":"\*"'; }
c_acls()     { [ "$(a s3api get-public-access-block --bucket "$S" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls]' | tr '\t' ' ')" = "True True" ]; }
c_site()     { curl -fsS --max-time 5 "$U/" | grep -q 'Diwali'; }
c_404()      { [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "$U/verify-missing-page.html")" = 404 ] && curl -s --max-time 5 "$U/verify-missing-page.html" | grep -q 'went shopping'; }
c_ctype()    { curl -sI --max-time 5 "$U/css/style.css" | grep -qi '^content-type: text/css'; }
c_presign()  { grep -qx 'fresh: 200' "$DIR/presign-check.txt" && grep -qx 'expired: 403' "$DIR/presign-check.txt"; }
c_incident() { incident "$DIR/incident.md"; }
c_redirect() { curl -sI --max-time 5 "$U/old-sale.html" | grep -qE '^HTTP/1\.[01] 301' && curl -sI --max-time 5 "$U/old-sale.html" | grep -qi '^location:.*index\.html'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Site bucket in $AWS_REGION, tagged Project"        "Step 1" c_bucket
check 10 core    "Website hosting: index.html and error.html"        "Step 1: aws s3 website" c_website
check 15 core    "Policy: public GetObject on <site>/* only"         "Step 2 and the Fix-it: Resource ends in /*, no other actions" c_policy
check 10 core    "ACLs still blocked on the site bucket"             "Step 2: BlockPublicAcls and IgnorePublicAcls stay true" c_acls
check 15 core    "The website endpoint serves the sale page"         "Steps 1–2 and the Fix-it" c_site
check 10 core    "Missing pages: 404 with your error page"           "Step 1: --error-document error.html" c_404
check 5  core    "CSS served as text/css"                            "Step 1: upload with aws s3 sync (it sets content types)" c_ctype
check 10 core    "presign-check.txt: fresh 200, expired 403"         "Step 4" c_presign
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "/old-sale.html redirects (301) to index.html"      "Step 5" c_redirect
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0306/verify.sh.tmp ~/codekerdos/labs/0306/verify.sh && chmod +x ~/codekerdos/labs/0306/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0306/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0306/verify.sh
```

| Check | Points |
|---|---|
| Bucket, website configuration, ACLs blocked | 30 |
| Bucket policy | 15 |
| Site, 404 page, content type | 30 |
| Presigned URL | 10 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0306/verify-result.txt`
2. `site-policy.json`, `presign-check.txt` and `incident.md` from `~/codekerdos/labs/0306`
3. A browser screenshot of the sale page (the address bar shows the `s3-website` endpoint)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `put-bucket-policy`: `AccessDenied … public policies are blocked` | `BlockPublicPolicy` is still `true` on the bucket **or the account** | Step 2's `put-public-access-block` first; if the **account** shows four `true` values: `aws s3control put-public-access-block --account-id "$ACCOUNT" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false` |
| Website still `403` after the policy | `RestrictPublicBuckets` is `true` (bucket or account), or the policy's `Resource` lacks `/*` | Check both with the `get-…` commands |
| `404` for the home page | Website hosting isn't on, or `index.html` isn't in the bucket's root | `aws s3api get-bucket-website`; `aws s3 ls "s3://$SITE/"` |
| Browser downloads the page instead of showing it | Wrong `Content-Type` (files uploaded another way) | Upload again with `aws s3 sync` or `aws s3 cp` |
| Browser shows an old version | Cached for `max-age=300` | Wait 5 minutes or force-reload |
| `expired` shows `200` | The sleep was shorter than the expiry | Run the Step 4 block again as it is |
| `Could not resolve host … s3-website…` | Typo in the endpoint | `echo $SITE_URL` (from `env.sh`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. This removes both Session 11 buckets: the website and the versioned assets bucket
from lab 0305.

```bash
source ~/codekerdos/labs/0306/env.sh
aws s3 rb "s3://$SITE" --force
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions --bucket "$BUCKET" --query '{Objects: Versions[].{Key: Key, VersionId: VersionId}}' --output json)" --query 'length(Deleted)'
aws s3api list-object-versions --bucket "$BUCKET" --query 'length(DeleteMarkers || `[]`)'
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions --bucket "$BUCKET" --query '{Objects: DeleteMarkers[].{Key: Key, VersionId: VersionId}}' --output json)" --query 'length(Deleted)'
aws s3api delete-bucket --bucket "$BUCKET"
aws s3 ls | grep -cE "ob-(site|assets)-$ACCOUNT"
```

`rb --force` empties and removes the (unversioned) site bucket. For the versioned assets bucket, run the fourth line only if
the third doesn't print `0`. The last line prints `0`. If you changed the **account-level** Block Public Access in
Troubleshooting, switch it back on:
`aws s3control put-public-access-block --account-id "$ACCOUNT" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Static website hosting = index + error documents; the **website endpoint** is HTTP only (HTTPS: CloudFront).
- Hosting decides **how** S3 answers; **policies** decide **who** may read.
- A public site needs: `BlockPublicPolicy` and `RestrictPublicBuckets` off **for that bucket**, and a bucket
  policy with `"Principal": "*"`, `s3:GetObject`, `Resource: arn:aws:s3:::<bucket>/*`. Nothing else.
- Bucket ARN vs object ARN (`/*`) decides whether a statement matches anything.
- **Presigned URLs**: time-limited access to one private object, signed with your credentials.
- Content types come from file extensions; wrong ones break pages.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **CloudFront** with Origin Access Control, HTTPS certificates (ACM) and a custom domain in **Route 53**
- CORS on buckets (MP2 does CORS on API Gateway instead)
- Presigned **uploads** (PUT) and POST policies
- S3 access points and VPC endpoints for private access (lab 0307 adds a gateway endpoint)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Hosting a static website using Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Website endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html)
- [Bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
- [Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 12 — [0307 — Build a VPC From Scratch](../session-12-vpc/0307-vpc-from-scratch.md)

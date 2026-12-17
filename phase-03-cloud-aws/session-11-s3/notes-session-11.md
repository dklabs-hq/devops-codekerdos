# Session Notes — Session 11: S3

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 11 of 18 (3 of 10 in Phase 3) | [0305](0305-s3-versioning-lifecycle.md) · [0306](0306-s3-static-website.md) · [AWS cheat sheet](../session-09-cloud-iam/cheatsheet-aws.md) | 11 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

S3 stores objects in buckets that start private and encrypted; versioning makes every overwrite and delete recoverable, lifecycle
rules make storage cheaper with age, a bucket policy can make exactly one bucket a public website, and presigned URLs share a
private object for a few minutes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Buckets, keys, prefixes; `aws s3` vs `aws s3api` |
| 0:05–1:00 | Lab [0305](0305-s3-versioning-lifecycle.md): private bucket, uploads, versioning, delete markers, lifecycle, restoring the price list |
| 1:00–1:50 | Lab [0306](0306-s3-static-website.md): website hosting, Block Public Access, the bucket policy, presigned URLs, the 403 Fix-it |
| 1:50–2:00 | Cleanup of both buckets; the [quiz](quiz-session-11.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Bucket / key / prefix** | Container (global name, one Region) / object name / "folder" part of a key | `images/shoe-42.svg`: no real folders |
| **New-bucket defaults** | Block Public Access ×4, SSE-S3 encryption, ACLs off | Keep them for everything except a deliberate website |
| **Versioning** | Overwrites keep old versions; deletes add a **delete marker** | Restore: `copy-object ?versionId=` or delete the marker |
| **Lifecycle** | Transitions (Standard → IA → Glacier IR) and expiry by age | Also expire noncurrent versions and unfinished uploads |
| **Storage classes** | Standard, Standard-IA, Glacier Instant/Flexible/Deep Archive, Intelligent-Tiering | Cheaper storage = retrieval fees + minimum durations |
| **Website hosting** | Index + error documents; endpoint `http://<b>.s3-website.<region>.amazonaws.com` | HTTP only (HTTPS: CloudFront) |
| **Bucket policy** | Resource-based policy on the bucket; `"Principal": "*"` = public | Public website: `s3:GetObject` on `arn:aws:s3:::b/*` only |
| **Presigned URL** | A signed link to one object with an expiry | Treat it as a password until it expires |

![S3 versioning and lifecycle](images/0305-s3-versioning-lifecycle.svg)

![Static website and presigned URL](images/0306-static-site-presign.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws s3api create-bucket --bucket b --create-bucket-configuration LocationConstraint=ap-south-1` | A bucket in Mumbai |
| `aws s3 cp` · `sync` · `ls --recursive --summarize` · `rm` | File-style work |
| `aws s3 sync <dir> s3://b/ --delete --dryrun` | Mirror a folder, **show** what would be deleted |
| `aws s3api head-object` | Metadata: content type, size, encryption |
| `aws s3api put-bucket-versioning --versioning-configuration Status=Enabled` | Versioning |
| `aws s3api list-object-versions --prefix k` | Versions and delete markers |
| `aws s3api copy-object --copy-source "b/k?versionId=…"` | Make an old version current again |
| `aws s3api put-bucket-lifecycle-configuration --lifecycle-configuration file://…` | Lifecycle rules |
| `aws s3 website s3://b/ --index-document index.html --error-document error.html` | Website hosting |
| `aws s3api put-public-access-block` · `put-bucket-policy` | Relax BPA for one bucket · public read |
| `aws s3 presign s3://b/k --expires-in 300` | A 5-minute download link |
| `aws s3 rb s3://b --force` | Empty and delete an unversioned bucket |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Versioning without lifecycle for old versions | Storage grows forever | `NoncurrentVersionExpiration` |
| `sync --delete` from the wrong folder | Wipes the bucket (versioning saves you, if on) | `--dryrun` first, always |
| Policy `Resource` without `/*` | `403` for every object | `arn:aws:s3:::b/*` for object actions |
| Turning off Block Public Access account-wide | Every bucket can become public by mistake | Only on the website bucket, only the two policy switches |
| Uploading pages with the wrong content type | Browsers download instead of show | `aws s3 cp`/`sync` set it from the extension |
| Sharing a presigned URL in a ticket | Anyone with it reads the file until expiry | Short expiry; send it only to the person |
| `aws s3 rm` on a versioned bucket to "delete" | Only delete markers; data still billed | Delete versions (or a lifecycle rule) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Websites go through **CloudFront** with the bucket private (Origin Access Control); Block Public Access stays on account-wide.
- Backups use **Object Lock** or MFA Delete, plus cross-Region replication (lab 0313).
- Buckets holding sensitive data use SSE-KMS customer keys, access logging, and bucket policies that deny non-HTTPS requests.
- Applications create presigned URLs per request, for downloads and direct browser uploads.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **write** a bucket policy, then **test** it with real requests.

**Try it:**

```text
Write an S3 bucket policy for a public static website in bucket "ob-site-demo". Visitors must be able to read every page,
and nothing else: no listing, no uploads, no deletes.
```

**Prove it:** compare with your `site-policy.json`: `Principal "*"`, `Action s3:GetObject`, `Resource arn:aws:s3:::<bucket>/*`. Then
test like Step 3 of lab 0306: the site answers `200`, the REST endpoint's `/` answers `AccessDenied` (no listing).

**What to look for:** AI answers sometimes use `"Action": "s3:*"`, add `s3:ListBucket`, or drop the `/*` (the Fix-it's bug). Some
suggest ACLs (`public-read`), which are disabled on new buckets.

**Takeaway:** a policy is right when the requests that should work work, and the ones that shouldn't, don't.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you make an S3 bucket secure by default? What are the four Block Public Access settings?
2. How does versioning work? How do you restore a deleted object?
3. Describe a lifecycle policy for log files kept one year.
4. Compare S3 storage classes. When is Standard-IA more expensive than Standard?
5. How do you host a static website on S3? Why is the website endpoint HTTP only, and how do you add HTTPS?
6. What's the difference between a bucket policy and an IAM policy?
7. What is a presigned URL and when would you use one?
8. Your S3 website returns 403 for every page. What do you check?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Using versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [Object lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Static website hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html) · [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 12 — VPC: build Orbit Bazaar's own network with public and private subnets, then a two-tier layout
where only the web tier can reach the database.

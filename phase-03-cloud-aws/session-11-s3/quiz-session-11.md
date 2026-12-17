# Quiz — Session 11: S3

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What do new S3 buckets get by default?

- **A.** Public read access and no encryption
- **B.** Versioning on and a 30-day lifecycle rule
- **C.** Block Public Access on (all four settings), SSE-S3 encryption, ACLs disabled
- **D.** A static website endpoint

### Q2 · Apply

In a **versioned** bucket you run `aws s3 rm s3://b/images/cap-1.svg`. What happens?

- **A.** S3 adds a delete marker; the object disappears from listings but its versions are kept
- **B.** Every version is deleted permanently
- **C.** The command fails: versioned objects can't be deleted
- **D.** The object moves to Glacier

### Q3 · Analyse

A deploy overwrote `prices/prices.csv` with an empty file. Versioning is on. What's the best fix?

- **A.** Upload the file from someone's laptop, if anyone has it
- **B.** Turn versioning off and on again
- **C.** Restore last night's database
- **D.** Find the last good version with `list-object-versions` and `copy-object` it onto the same key with `?versionId=`

### Q4 · Recall

What does this lifecycle rule part do: `"NoncurrentVersionExpiration": {"NoncurrentDays": 30, "NewerNoncurrentVersions": 3}`?

- **A.** Deletes current objects after 30 days
- **B.** Deletes old versions 30 days after they're replaced, always keeping the 3 newest old versions
- **C.** Moves objects to Glacier after 3 days
- **D.** Keeps 30 versions of every object

### Q5 · Apply

Which storage class fits logs that are almost never read after 90 days but must be available in milliseconds when an auditor asks?

- **A.** S3 Glacier Instant Retrieval
- **B.** S3 Standard
- **C.** S3 Glacier Deep Archive
- **D.** EBS gp3

### Q6 · Analyse

Your S3 website returns **403 Forbidden** for every page, although the files are there. The policy is `Allow`, `"Principal": "*"`,
`s3:GetObject`, `"Resource": "arn:aws:s3:::ob-site-123"`. What's wrong?

- **A.** The policy needs `s3:*`
- **B.** Websites can't use bucket policies
- **C.** The Resource is the bucket ARN; `s3:GetObject` needs the objects: `arn:aws:s3:::ob-site-123/*`
- **D.** The index document must be called `home.html`

### Q7 · Recall

Which Block Public Access settings must be turned off **on the website bucket** for a public bucket policy to work?

- **A.** All four
- **B.** `BlockPublicPolicy` and `RestrictPublicBuckets`
- **C.** `BlockPublicAcls` and `IgnorePublicAcls`
- **D.** None

### Q8 · Recall

What does `aws s3 presign s3://ob-assets/invoices/INV-1001.txt --expires-in 300` produce?

- **A.** A public copy of the file
- **B.** A new bucket policy
- **C.** An access key for the customer
- **D.** A URL anyone can use to download that one object for 300 seconds, signed with your credentials

### Q9 · Apply

You want the S3-hosted site on **HTTPS** with your own domain. What do you add?

- **A.** CloudFront in front of the bucket (with a certificate), keeping the bucket private
- **B.** Nothing: the website endpoint already supports HTTPS
- **C.** A second bucket in another Region
- **D.** An EC2 instance running nginx

### Q10 · Analyse

A colleague wants to run `aws s3 sync ./build s3://ob-site/ --delete` from a new laptop. What should they do first?

- **A.** Nothing, `sync` never deletes
- **B.** Run it with `--dryrun` and read the `delete:` lines before running it for real
- **C.** Turn off Block Public Access
- **D.** Delete the bucket first

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

# Quiz Answer Key — Session 11: S3

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBACBDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | Since 2023, new buckets are private, SSE-S3 encrypted, ACLs off. Versioning (B) and websites (D) are opt-in; A is the opposite. |
| 2 | **A** | Apply | A plain delete in a versioned bucket adds a delete marker (lab 0305 Step 3). Permanent deletes need a version ID (B); C and D are wrong. |
| 3 | **D** | Analyse | The good version is still in S3 (Fix-it). A is luck, B does nothing useful, C is a different system. |
| 4 | **B** | Recall | Noncurrent = replaced versions; `NewerNoncurrentVersions` keeps the newest N. A is `Expiration`; C and D are wrong. |
| 5 | **A** | Apply | Glacier IR: cheap storage, millisecond retrieval, 90-day minimum. Standard costs more (B); Deep Archive takes hours (C); EBS isn't object storage (D). |
| 6 | **C** | Analyse | Bucket ARN vs object ARN (lab 0306 Fix-it). A is too broad, B is false, D is irrelevant. |
| 7 | **B** | Recall | Those two control public policies; the ACL switches stay on. |
| 8 | **D** | Recall | A presigned URL is a time-limited signed request for one object. It copies nothing (A), changes no policy (B), creates no keys (C). |
| 9 | **A** | Apply | CloudFront adds HTTPS and custom domains; the website endpoint is HTTP only (B). C and D don't solve it sensibly. |
| 10 | **B** | Analyse | `--delete` removes remote files missing locally; dry-run first (lab 0305 Step 6). A is false; C and D are harmful. |

**If many learners miss the same question:** re-teach at the start of Session 12 by replaying the 0306 Fix-it (Q6) and the
delete-marker demo (Q2) live, in two minutes each.

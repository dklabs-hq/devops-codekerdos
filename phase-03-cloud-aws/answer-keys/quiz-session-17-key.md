# Quiz Answer Key — Session 17: Serverless and AI Insight

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACDABCADB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Requests + GB-seconds; idle costs nothing. A describes EC2; C and D are wrong. |
| 2 | **A** | Recall | `file.function`. B, C and D misread it. |
| 3 | **C** | Analyse | The 0315 Fix-it. Timeout (A), API (B) and memory (D) don't fix an import error. |
| 4 | **D** | Apply | Lambda's resource policy must allow API Gateway (0315 Step 4). Lambda outside a VPC needs no IP, NAT or SG (A–C). |
| 5 | **A** | Recall | Polly = text to speech. Transcribe (D) is the reverse; B and C are vision and NLP. |
| 6 | **B** | Apply | Moderation labels flag unsafe content (0316 Step 2). A, C and D don't analyse images for safety. |
| 7 | **C** | Analyse | Strict output format + validation (0316 Step 4, MP2). A stores garbage; B makes it worse; D hides problems. |
| 8 | **A** | Recall | Region availability (the 0316 Fix-it). B, C and D are false. |
| 9 | **D** | Apply | Comprehend's trial is Paid-plan only; the others draw on credits on both plans. |
| 10 | **B** | Analyse | Purpose-built strengths. A is silly; C ignores real advantages; D is Rekognition's job. |

**If many learners miss the same question:** at the start of Session 18, run `classify.sh` live with and without the validation
step (Q7), then begin Mini Project 2.

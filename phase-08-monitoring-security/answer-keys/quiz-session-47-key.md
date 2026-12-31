# Quiz Answer Key — Session 47: Metrics for the App

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBACCADBDC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0803 Step 1's table and the cardinality note. A, B and C are false. |
| 2 | **B** | Apply | The 0803 Fix-it. The NetworkPolicy (A), PDB (C) and Grafana (D) have nothing to do with the sample limit. |
| 3 | **A** | Recall | 0803 Step 3: the reason for the Service label. B, C and D are other objects. |
| 4 | **C** | Analyse | 0803 Step 3's NetworkPolicy. A and D don't affect scraping; with B missing there'd be no target at all. |
| 5 | **C** | Recall | 0804 Step 3: 30 × 24 × 60 × 0.005. A is 99.9 %; B is 99 % over 30 days; D is nothing. |
| 6 | **A** | Apply | 0804 Step 2's table. B, C and D are false. |
| 7 | **D** | Recall | 0804 Step 4. A is Step 1's throw-away; B and C aren't reproducible. |
| 8 | **B** | Analyse | The 0804 Fix-it. The metric exists (A); there's no cache issue (C); the shop is fine (D). |
| 9 | **D** | Apply | 0804 Step 5: 0.03 ÷ 0.005 = 6, and the note after it. A and B miscalculate; C isn't how severity works. |
| 10 | **C** | Analyse | 0803 Step 5's introduction. A, B and D are false. |

**If many learners miss the same question:** recompute Q5 and Q9 in Python together (`python3 -c 'print(30*24*60*0.005, 0.03/0.005)'`),
then show `scrape_samples_scraped` live (Q2).

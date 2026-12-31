# Quiz Answer Key — Session 38: Cluster Administration and Production

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDCADBACDB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0611 Overview's skew table. |
| 2 | **D** | Apply | 0611 Step 4. A doesn't exist; B alone doesn't change the version or roll nodes; C is for kubeadm clusters. |
| 3 | **C** | Analyse | The 0611 Fix-it. |
| 4 | **A** | Recall | 0611 Step 3's table. B, C and D are other actions. |
| 5 | **D** | Apply | 0611 Step 3's table. |
| 6 | **B** | Recall | 0611 Step 2. |
| 7 | **A** | Analyse | 0611 Step 4 and Key Takeaways. |
| 8 | **C** | Recall | 0611 Step 5's table. |
| 9 | **D** | Apply | 0611 Step 5 (`sneaky` was refused). |
| 10 | **B** | Recall | 0611 Overview's skew table. |

**If many learners miss the same question:** show `kubectl get pdb -n ob-0611 reports` before and after the fix (Q3).

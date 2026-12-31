# Quiz Answer Key — Session 44: Ansible

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACDBADCBAC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | 0707's concepts table (control node, module). B describes agent-based tools; C is Terraform; D is image baking. |
| 2 | **C** | Apply | 0707 Step 3. A, B and D are false: failures and skips are counted separately, and handlers only run on change. |
| 3 | **D** | Analyse | The 0707 Fix-it. A hides a broken config; B isn't how configuration management works; C is unrelated. |
| 4 | **B** | Recall | 0707 Step 3's table. |
| 5 | **A** | Apply | 0707 Step 4. B only parses; C checks style; D lists hosts. |
| 6 | **D** | Recall | 0707 Step 2's table. |
| 7 | **C** | Analyse | The 0708 Fix-it and the precedence row. A, B and D are false. |
| 8 | **B** | Apply | 0708 Step 3. A and C leak it; D puts it in Git in plain text. |
| 9 | **A** | Recall | 0707 Step 0 (`pin-hostkeys.sh`). B and C allow a man-in-the-middle; D is false. |
| 10 | **C** | Analyse | 0708 Step 5 (stretch): a failed batch stops the play. A is `serial: 100%`; Ansible has no automatic rollback (B). |

**If many learners miss the same question:** repeat the Fix-it's contrast on the projector: the ad-hoc `debug` (no roles loaded) shows
the Diwali banner while the page shows `Welcome!`; delete `roles/nginx/vars/main.yml` and run the play again (Q7).

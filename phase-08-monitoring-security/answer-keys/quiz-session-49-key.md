# Quiz Answer Key — Session 49: Central Logging with ELK

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ADCBDACBCA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | 0807 Step 4's table. B, C and D are false. |
| 2 | **D** | Apply | 0807 Step 0 and Step 4. A, B and C are unrelated to Pod Security. |
| 3 | **C** | Recall | 0807 Step 5. A, B and D aren't what ILM was set to do. |
| 4 | **B** | Analyse | The 0807 Fix-it. A gives `401`; C would show restarts; D wasn't touched. |
| 5 | **D** | Recall | 0807 Step 0's script. A and B leak it; C is false. |
| 6 | **A** | Apply | 0808 Step 1. B drops the lines; C adds host fields; D doesn't change what's indexed. |
| 7 | **C** | Recall | 0808 Step 2. A, B and D are other objects. |
| 8 | **B** | Analyse | 0808 Step 2's KQL table: `field : value`, no pipes; field names come from the index. A, C and D don't explain the error or the zero hits. |
| 9 | **C** | Apply | 0808 Step 3. A is a haystack; B has no request IDs (bounded labels); D doesn't hold container logs. |
| 10 | **A** | Analyse | The 0808 Fix-it. B and C contradict the observations; D isn't how Kibana works. |

**If many learners miss the same question:** run Q4's investigation commands live (`_cat/allocation`, `_settings/index.blocks*`),
then show Q10 with `kubectl get beat filebeat -n logging -o yaml | grep -A3 decode_json_fields`.

# Quiz Answer Key — Session 52: Supply Chain and Secrets

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ABDCDABDBC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | 0813 Overview. B is key-based signing with the key in a secret; C: the GitHub token isn't a signature; D: a digest identifies content, it doesn't prove who built it. |
| 2 | **B** | Recall | 0813 Overview's note and Step 1. A, C and D are false (Kyverno resolves tags to digests itself). |
| 3 | **D** | Apply | 0813 Step 2: identity **and** issuer pinned. A accepts any GitHub workflow; B fails (keyless verification needs both options); C names the wrong issuer and any repository. |
| 4 | **C** | Apply | 0813 Step 4. A, B and D are false. |
| 5 | **D** | Analyse | 0813 Fix-it, answer 3. A trusts every workflow on GitHub; B and C remove the control. |
| 6 | **A** | Recall | 0813 Step 4's table. B describes Audit; C and D are false. |
| 7 | **B** | Recall | 0814 Overview and Troubleshooting. A: the PVC survives the pause; C: the root token has no TTL; D is false. |
| 8 | **D** | Analyse | 0814 Fix-it, answer 1. A: wildcards are allowed; B: TTL doesn't cause 403; C: the lab uses a namespaced SecretStore, and the syntax is the same. |
| 9 | **B** | Apply | 0814 Step 2. A: any service account in `shop`; C: any namespace and the `root` policy; D: the wrong account and a month-long token. |
| 10 | **C** | Analyse | 0814 Step 4's table. A, B and D are false. |

**If many learners miss the same question:** run Step 2's two `cosign verify` calls side by side (`.*` vs the pinned identity)
for Q3/Q5, and `vault.sh kv get -output-curl-string secret/shop/db` to show the hidden `data/` segment for Q8.

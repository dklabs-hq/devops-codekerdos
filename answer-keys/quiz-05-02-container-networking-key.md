# Quiz Answer Key — Lab 05-02: Container Networking — DNS, Tiers and Exposure

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDABDACCAD`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Name resolution is a user-defined network feature. |
| 2 | **D** | Apply | Internal networks have no outbound route; the API bridges tiers. |
| 3 | **A** | Analyse | Each container has its own network namespace and loopback. |
| 4 | **B** | Recall | The IP prefix limits where the host listens. |
| 5 | **D** | Analyse | Docker programs NAT/forwarding rules that bypass UFW's INPUT rules. |
| 6 | **A** | Recall | EXPOSE is metadata. |
| 7 | **C** | Apply | Aliases are per network. |
| 8 | **C** | Apply | A throwaway debug container keeps production images minimal. |
| 9 | **A** | Analyse | IPs change; DNS names are stable. |
| 10 | **D** | Recall | Only the entry point should be reachable from outside. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.

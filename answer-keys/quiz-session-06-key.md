# Quiz Answer Key — Session 6: Networking — Bridge, Host, None and Multi-Tier

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACBDACBDAC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | Only user-defined networks get Docker's embedded DNS. Host mode (B) isn't required; `ping` supports names (C); `-p` is for host access (D). |
| 2 | **C** | Apply | Same network → DNS by name, direct port access. `localhost` is the container itself (A); publishing is for the host (B). |
| 3 | **B** | Recall | Aliases may be shared; DNS returns every matching IP. |
| 4 | **D** | Analyse | Connecting the database to the API's network makes the name resolvable immediately. Restarting (A) changes nothing; publishing (B) is for the host; host mode (C) removes isolation. |
| 5 | **A** | Recall | `--internal` networks have no gateway to the outside. It doesn't restrict who joins (B), encrypt (C) or publish (D). |
| 6 | **C** | Apply | Without an address, Docker listens on `0.0.0.0`, and its iptables rules sit before `ufw`'s. Speed (A) and Nginx (B) are unrelated. |
| 7 | **B** | Recall | Docker warns that published ports are discarded; the app's own port **is** the host port. |
| 8 | **D** | Apply | No network = nothing to leak through. Servers (A, B) need networking; agents (C) need host mode. |
| 9 | **A** | Analyse | Nginx resolves `proxy_pass` names at start-up and refuses to start if one fails. Port clashes (C) give a different error. |
| 10 | **C** | Analyse | Test from the attacker's side. A diagram (A) and a password (B) don't prove network isolation. |

**If many learners miss the same question:** re-teach that point at the start of Session 7 with a
2-minute live demo, not by reading the answer.

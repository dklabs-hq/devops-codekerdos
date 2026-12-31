# Quiz Answer Key — Session 23: Jenkins Fundamentals

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDACBADCAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | An executor is a build slot on a node (0501 Overview, 0503 Step 1). A describes `sh`; C is the service user; D is the workspace. |
| 2 | **D** | Apply | The 0501 Fix-it: the branch specifier points at a branch that doesn't exist. A, B and C don't produce this error (a private repo gives an authentication error). |
| 3 | **A** | Recall | 0501 Steps 1 and 3: no 8080 rule, Jenkins on 127.0.0.1, access only through SSH. B, C and D are false. |
| 4 | **C** | Analyse | The 0502 Fix-it. A is false (a failing `sh` stops the pipeline); B is nonsense; D contradicts the stage order. |
| 5 | **B** | Recall | 0502 Step 3 and 0504: let the tool read the variable; single quotes keep Groovy from interpolating the secret. A interpolates it into the command line; C writes it to disk; D prints the stored token. |
| 6 | **A** | Apply | 0503 Steps 2–3. B may land on the controller (or hang with 0 executors); C isn't possible; D is a privilege disaster unrelated to scheduling. |
| 7 | **D** | Analyse | The 0503 Fix-it. A is false (the console runs any code); B and C don't grant access to admin pages. |
| 8 | **C** | Recall | 0503 Overview and Step 2 (`agent-1-ssh`). A is Global; B and D are false. |
| 9 | **A** | Apply | 0502 Step 1 / 0503: one exact command. B is the 0509 Fix-it; C allows `systemctl stop sshd` and more; D gives every sudoer passwordless root. |
| 10 | **B** | Analyse | 0502 Step 5's 🔍 box. A and D are false; C is backwards (webhooks are faster). |

**If many learners miss the same question:** open the Script Console as an admin on the shared screen (Q7), run
`println "whoami".execute().text`, and show that it prints `jenkins`: code there runs on the controller.

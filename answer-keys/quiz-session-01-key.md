# Quiz Answer Key — Session 1: Install Docker & First Commands

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCBDACBDAC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | An image is the read-only package; a container is a running copy with a thin writable layer. A has it backwards, C ignores the difference, and one image can start many containers (D). |
| 2 | **C** | Recall | Containers share the host kernel; namespaces and cgroups are the "walls". VMs bring their own kernel (A). Docker Engine runs without Desktop (B). Containers start in about a second (D). |
| 3 | **B** | Apply | Group membership is read at login; a new terminal (or `newgrp docker`) is needed. The engine is installed (the socket exists). `docker` doesn't always need `sudo` (C). The package creates the group (D). |
| 4 | **D** | Analyse | The message means nothing answers on the socket, so check the **engine** service first. The client version (A) works even when the engine is down. B fails the same way. Reinstalling the client (C) fixes nothing. |
| 5 | **A** | Recall | No tag means `latest`, which moves to new releases without warning. Untagged images pull fine (B). Images never contain an ISO (C). Tags don't change speed (D). |
| 6 | **C** | Apply | `ubuntu:24.04` runs `bash` by default; with no terminal (`-it`) it ends immediately, and the container stops with it. A container lives as long as its main program. |
| 7 | **B** | Apply | HOST:CONTAINER. A has the sides swapped. Nginx listens only on 80 inside (C). Limits use `--memory` and `--cpus` (D). |
| 8 | **D** | Analyse | `stop` and `start` keep the writable layer, but `rm` deletes it. Nothing is ever saved into the image (A), and names don't carry files (B). Nginx serves its default page, not an error (C). |
| 9 | **A** | Apply | The **host** port is taken; each container still listens on 80 inside its own network. B changes the wrong side (Nginx doesn't listen on 81). Restarting (C) doesn't free the port. There's no `--force` (D). |
| 10 | **C** | Analyse | The `docker` group can mount the host's `/` into a container, which is full control. A, B and D are false. On servers only admins get access; Session 11 covers rootless Docker. |

**If many learners miss the same question:** re-teach that point at the start of Session 2 with a
2-minute live demo, not by reading the answer.

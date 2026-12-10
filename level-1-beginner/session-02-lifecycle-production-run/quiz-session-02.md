# Quiz — Session 2: Container Lifecycle & the Production `docker run`

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is the state of a container right after `docker create`?

- **A.** `running`
- **B.** `created`: files and settings exist, but no process runs
- **C.** `paused`
- **D.** It doesn't exist until `docker start`

### Q2 · Apply

A container stopped with exit code **137** and `OOMKilled=true`. What happened?

- **A.** The app called `exit(137)` because of a bug
- **B.** Someone ran `docker stop` and the app handled SIGTERM
- **C.** The kernel killed it for using more memory than its limit
- **D.** The image wasn't found

### Q3 · Apply

`docker run --name test nginx:1.30-alpine ngnix` returns **127**. What does it mean?

- **A.** Docker rejected an option before creating the container
- **B.** The command `ngnix` doesn't exist in the image
- **C.** The container ran out of memory
- **D.** The container was stopped with SIGTERM

### Q4 · Analyse

`docker stop worker` always takes exactly 10 seconds and the container exits with **137**. What is the
most likely cause?

- **A.** The worker runs as process 1 and doesn't handle SIGTERM, so Docker kills it after the timeout
- **B.** The memory limit is too low
- **C.** The image is too large to stop quickly
- **D.** The restart policy delays the stop

### Q5 · Recall

You stop a container with `--restart unless-stopped` by hand, then the server reboots. What happens?

- **A.** It starts again, like `always`
- **B.** It is deleted
- **C.** It stays stopped: the policy remembers your manual stop
- **D.** It starts in `paused` state

### Q6 · Apply

A container with `--cpus 0.5` runs an endless loop. What do you expect?

- **A.** It's killed with 137 after a few seconds
- **B.** It uses about 50% of one CPU and keeps running
- **C.** It uses 100% of every CPU
- **D.** Docker refuses to start it

### Q7 · Analyse

`ob-shop` was created without a restart policy or limits. You must fix it **without recreating it**.
Which command?

- **A.** `docker restart --policy unless-stopped ob-shop`
- **B.** `docker run --restart unless-stopped ob-shop`
- **C.** `docker commit ob-shop` with the new settings
- **D.** `docker update --restart unless-stopped --memory 128m --memory-swap 128m --cpus 0.5 ob-shop`

### Q8 · Analyse

A canary runs with `-p 8081:80` and `--health-cmd "wget -q --spider http://127.0.0.1:8081/ || exit 1"`.
The page loads in the browser, but Docker reports `unhealthy`. Why?

- **A.** The health check runs inside the container, where Nginx listens on 80, not 8081
- **B.** Health checks can't use `wget`
- **C.** The browser cache hides the real problem
- **D.** Health checks only work with `--restart always`

### Q9 · Recall

A container becomes `unhealthy`. What does plain Docker (without Compose or an orchestrator) do?

- **A.** Restarts it immediately
- **B.** Removes it and creates a new one
- **C.** Marks it unhealthy and keeps it running; something else must act
- **D.** Stops sending it network traffic

### Q10 · Apply

Which pair of flags stops container logs from filling the disk?

- **A.** `--read-only --tmpfs /var/log`
- **B.** `--log-opt max-size=10m --log-opt max-file=3`
- **C.** `--memory 128m --memory-swap 128m`
- **D.** `--log-driver none --restart always`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

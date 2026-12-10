# Quiz — Lab 01-01: Docker Engine on WSL2 & Your First Production Containers

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which component actually creates the container's namespaces and cgroups and then exits?

- **A.** `runc`
- **B.** `dockerd`
- **C.** `containerd`
- **D.** The `docker` CLI

### Q2 · Recall

What limits how much memory and CPU a container can use?

- **A.** Namespaces
- **B.** The image
- **C.** cgroups
- **D.** seccomp

### Q3 · Apply

You copied `index.html` into a running container, then ran `docker rm -f` and started a new container from the same image. Where is your file?

- **A.** In the image, because the container used it
- **B.** In the new container's writable layer
- **C.** Gone — it lived in the removed container's writable layer
- **D.** In `/var/lib/docker/volumes`

### Q4 · Apply

A container started with `--memory 64m --memory-swap 64m` tries to allocate 200 MiB. What do you expect?

- **A.** The kernel kills it: exit 137, `OOMKilled=true`
- **B.** It uses swap and slows down
- **C.** Docker raises the limit automatically
- **D.** It exits with code 1

### Q5 · Recall

Which restart policy brings a container back after a crash and a reboot, but **not** after you stopped it with `docker stop`?

- **A.** `always`
- **B.** `on-failure:3`
- **C.** `no`
- **D.** `unless-stopped`

### Q6 · Analyse

`docker ps` shows `Up 5 minutes (unhealthy)`. What is true?

- **A.** Docker will restart it after three failures
- **B.** The main process is running; Docker only reports the failed health check
- **C.** The container is stopped
- **D.** The image is corrupted

### Q7 · Apply

An Nginx container started with `--read-only` exits immediately with `Read-only file system`. The best fix is:

- **A.** Remove `--read-only`
- **B.** Run it with `--privileged`
- **C.** Use `nginx:latest`
- **D.** Add `--tmpfs` for the folders Nginx must write to (cache, run, tmp)

### Q8 · Analyse

Your Alpine health check `wget -q --spider http://localhost/` always fails, but `curl http://localhost:8080` from the host works. Most likely cause?

- **A.** `localhost` resolves to IPv6 `::1` and Nginx listens only on IPv4
- **B.** Port 8080 is wrong inside the container
- **C.** wget is not allowed in containers
- **D.** The health interval is too short

### Q9 · Recall

Which `docker run` options rotate a container's json-file logs at 10 MB, keeping three files?

- **A.** `--log-driver none`
- **B.** `--log-opt max-size=10m --log-opt max-file=3`
- **C.** `--logs 30m`
- **D.** `--tmpfs /var/log:size=10m`

### Q10 · Analyse

A developer asks to be added to the `docker` group on a production server to read logs. The safest answer is:

- **A.** Yes — it is only for logs
- **B.** Yes, but only during office hours
- **C.** Only if they use `docker logs`
- **D.** No — the docker group is root-equivalent; give log access another way (central logging, a read-only tool, audited sudo)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-01-01-docker-engine-first-containers.md) first if you are unsure.

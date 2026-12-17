# Quiz — Session 1: Install Docker & First Commands

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which statement about images and containers is correct?

- **A.** A container is a read-only template; an image is a running copy of it
- **B.** An image is a read-only package; a container is a running copy of an image
- **C.** An image and a container are the same thing with two names
- **D.** Each image can start only one container

### Q2 · Recall

How is a container different from a virtual machine?

- **A.** A container includes its own Linux kernel
- **B.** A container needs Docker Desktop to run
- **C.** A container shares the host's kernel and is an ordinary process with limits
- **D.** A container always takes longer to start than a VM

### Q3 · Apply

You ran `sudo usermod -aG docker "$USER"`, and in the same terminal `docker ps` still says
`permission denied while trying to connect to the Docker daemon socket`. What is the most likely cause?

- **A.** Docker Engine isn't installed
- **B.** The group change applies only to new login sessions; open a new terminal
- **C.** `docker ps` always needs `sudo`
- **D.** The `docker` group must be created by hand first

### Q4 · Analyse

`docker ps` prints `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker
daemon running?`. Which check tells you the most, first?

- **A.** `docker version --format '{{.Client.Version}}'`
- **B.** `docker image ls`
- **C.** Reinstall the `docker-ce-cli` package
- **D.** `systemctl status docker`

### Q5 · Recall

Why should you write `ubuntu:24.04` instead of `ubuntu`?

- **A.** Without a tag Docker uses `latest`, which changes when a new version comes out
- **B.** Images without a tag can't be pulled
- **C.** `ubuntu` downloads the full ISO installer
- **D.** Tags make the image download faster

### Q6 · Apply

You run `docker run -d --name test ubuntu:24.04` and the container shows `Exited (0)` a second later.
Why?

- **A.** Ubuntu images can't run in the background
- **B.** `-d` deletes the container after starting it
- **C.** Its main program (`bash`, with no terminal attached) finished at once, so the container stopped
- **D.** The image is broken and needs to be pulled again

### Q7 · Apply

You started Nginx with `-p 8080:80`. What does that mean?

- **A.** Container port 8080 is published to host port 80
- **B.** Host port 8080 forwards to port 80 inside the container
- **C.** Nginx listens on both 8080 and 80 inside the container
- **D.** The container may use 8080 MB of memory and 80% CPU

### Q8 · Analyse

You copied a new `index.html` into `ob-welcome`, then ran `docker stop ob-welcome`, `docker start
ob-welcome`, `docker rm -f ob-welcome`, and created a new `ob-welcome` from the same image. Which page
does the new container serve?

- **A.** Your new page, because `docker start` saved it into the image
- **B.** Your new page, because the name is the same
- **C.** An error page, because the file was removed
- **D.** The default **Welcome to nginx!** page; your file lived in the removed container's writable layer

### Q9 · Apply

A second web container fails with `Bind for 0.0.0.0:8080 failed: port is already allocated`. What is
the right fix if both must run?

- **A.** Give the second container another **host** port, e.g. `-p 8081:80`
- **B.** Give the second container another **container** port, e.g. `-p 8080:81`
- **C.** Restart Docker Engine
- **D.** Add `--force` to `docker run`

### Q10 · Analyse

A colleague wants to add every developer to the `docker` group on a shared production server "so
nobody needs sudo". What is the main problem?

- **A.** The `docker` group slows containers down
- **B.** Group members can't see each other's containers
- **C.** Membership is equivalent to root: any member can start a container that changes the whole host
- **D.** Docker allows at most five group members

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

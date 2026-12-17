# Quiz — Session 6: Networking — Bridge, Host, None and Multi-Tier

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Two containers are on the **default** `bridge` network. `ping` by IP works, by name fails. Why?

- **A.** The default bridge has no built-in DNS for container names
- **B.** Names only work with `--network host`
- **C.** `ping` doesn't support names
- **D.** The containers need `-p`

### Q2 · Apply

`ob-api` and `ob-web` are on the user-defined network `ob-shop-net`. How does `ob-web` reach the API on
port 3000?

- **A.** `http://localhost:3000`
- **B.** Only after publishing `-p 3000:3000` on `ob-api`
- **C.** `http://ob-api:3000`
- **D.** Through the host's public IP

### Q3 · Recall

Two containers share `--network-alias catalog`. What does `nslookup catalog` return?

- **A.** An error: aliases must be unique
- **B.** Both containers' IP addresses
- **C.** Only the first container's IP
- **D.** The host's IP

### Q4 · Analyse

The API logs `could not resolve ob-db`. `ob-api` is on `ob-shop-net`; `ob-db` was started without
`--network`. What's the fix that doesn't restart the API?

- **A.** `docker restart ob-api`
- **B.** Publish `-p 5432:5432` on `ob-db`
- **C.** Switch both to `--network host`
- **D.** `docker network connect ob-shop-net ob-db`

### Q5 · Recall

What does `docker network create --internal ob-back` do?

- **A.** Creates a network whose containers have no route to the outside world
- **B.** Creates a network only root can join
- **C.** Encrypts traffic between containers
- **D.** Publishes all ports on `127.0.0.1`

### Q6 · Apply

On a cloud server with a public IP, why prefer `-p 127.0.0.1:8080:80` over `-p 8080:80`?

- **A.** It's faster
- **B.** It's required for Nginx
- **C.** `8080:80` listens on all interfaces, including the public one, and Docker's rules bypass `ufw`
- **D.** It disables the health check

### Q7 · Recall

What happens to `-p 9999:80` when the container uses `--network host`?

- **A.** It maps 9999 to 80 as usual
- **B.** It's discarded: the app listens directly on the host's ports
- **C.** It's applied to the loopback only
- **D.** Docker refuses to start the container

### Q8 · Apply

Which workload fits `--network none` best?

- **A.** A public web server
- **B.** A database replica
- **C.** A monitoring agent reading host network stats
- **D.** A job that checksums payment files and must never send them anywhere

### Q9 · Analyse

After an API redeploy, the Nginx proxy keeps restarting and logs `host not found in upstream "ob-api"`.
What's the most likely cause?

- **A.** The new `ob-api` isn't on the network Nginx uses to reach it
- **B.** Nginx's image is outdated
- **C.** Port 8080 is already in use
- **D.** The API has no health check

### Q10 · Analyse

A compromised container on the front network should not reach the cache. How do you **prove** the layout
works?

- **A.** Draw the network diagram
- **B.** Check that the cache has a password
- **C.** From a container on the front network, try to resolve and connect to the cache, and expect failure
- **D.** Restart Docker Engine

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

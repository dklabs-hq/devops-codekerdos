# Quiz — Lab 05-02: Container Networking — DNS, Tiers and Exposure

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

On which networks does Docker's embedded DNS resolve container names?

- **A.** Only the default bridge
- **B.** User-defined networks
- **C.** Host network only
- **D.** None — use IPs

### Q2 · Apply

Postgres must not reach the internet but the API must reach Postgres. Design:

- **A.** Both on the default bridge
- **B.** Postgres with `--network host`
- **C.** Publish 5432
- **D.** Postgres on an `--internal` network; the API on that network and on the app network

### Q3 · Analyse

Inside the storefront container, `curl localhost:8000` fails though the catalog API runs. Why?

- **A.** `localhost` is the storefront container itself; use the service name `catalog-api`
- **B.** DNS is broken
- **C.** The port is wrong
- **D.** Containers cannot use curl

### Q4 · Recall

What does `-p 127.0.0.1:8080:8080` do?

- **A.** Publishes on all interfaces
- **B.** Publishes only on the host's loopback interface
- **C.** Blocks the port
- **D.** Publishes inside the container only

### Q5 · Analyse

UFW denies port 8080, yet a container published with `-p 8080:80` is reachable from the internet. Why?

- **A.** UFW is off
- **B.** The container uses IPv6
- **C.** Docker ignores ports
- **D.** Docker's own firewall rules handle published ports before UFW's rules apply

### Q6 · Recall

What does `EXPOSE 8080` in a Dockerfile do?

- **A.** Documents the port in image metadata only
- **B.** Publishes 8080
- **C.** Opens the firewall
- **D.** Creates a network

### Q7 · Apply

Give the catalog API the extra DNS name `catalog-api` on `ob-app-net`:

- **A.** `docker rename`
- **B.** Edit `/etc/hosts`
- **C.** `docker network connect --alias catalog-api ob-app-net ob-catalog-api`
- **D.** `--hostname` on the network

### Q8 · Apply

Best tool to debug DNS and connectivity inside a network without changing the app image:

- **A.** Install tools in the app image
- **B.** Use `docker logs`
- **C.** Run a temporary `nicolaka/netshoot` container on the same network
- **D.** Restart Docker

### Q9 · Analyse

An app uses a container IP in its config and breaks after restarts. The fix:

- **A.** Use service/container names on a user-defined network
- **B.** Assign static IPs everywhere
- **C.** Use host networking
- **D.** Never restart

### Q10 · Recall

Which container in the lab is the only one that publishes a port?

- **A.** Postgres
- **B.** Redis
- **C.** The notifier worker
- **D.** The storefront (front door)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-05-02-container-networking.md) first if you are unsure.

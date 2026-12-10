# Session Notes — Lab 05-02: Container Networking — DNS, Tiers and Exposure

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 3 · Data, Networking & Compose | 5 · Storage & Networking | L10 | [Lab 05-02](lab-05-02-container-networking.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Put services on **user-defined networks** so they find each other by name, make the data tier **internal**, and publish only the front door — and only where you mean to (`127.0.0.1:` by default).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Default bridge** | `docker0`; containers get IPs but no name resolution | Avoid it for real apps |
| **User-defined bridge** | `docker network create`; built-in DNS at 127.0.0.11 | Containers resolve each other by name |
| **Network alias** | Extra DNS name on a network (`--network-alias`) | Stable service names |
| **Internal network** | `--internal`: no route to the outside world | Databases and queues |
| **Multi-homed container** | Attached to two networks (e.g. API on app + data) | The only bridge between tiers |
| **Publishing** | `-p 127.0.0.1:8080:80` maps host → container | `-p 8080:80` listens on all interfaces |
| **Docker and the firewall** | Published ports are added to iptables/nftables ahead of UFW rules | UFW alone does not protect published ports |
| **EXPOSE** | Documentation in the image only | Does not publish anything |

![Storefront on the app network, APIs on app + data, Postgres and Redis on the internal data network](images/lab-05-02-networks.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker network create --label app=orbit-bazaar ob-app-net` | User-defined bridge |
| `docker network create --internal ob-data-net` | Internal network (no outside access) |
| `docker run -d --network ob-data-net --name ob-postgres …` | Start a container on a network |
| `docker network connect --alias catalog-api ob-app-net ob-catalog-api` | Attach a second network with an alias |
| `docker network inspect ob-data-net --format '{{.Internal}}'` | Confirm it is internal |
| `docker run -d -p 127.0.0.1:8080:8080 …` | Publish on localhost only |
| `docker port ob-storefront` | Show published ports |
| `docker run --rm --network ob-app-net nicolaka/netshoot dig catalog-api` | Debug DNS from inside a network |
| `ss -tlnp \| grep 8080` | What the host is listening on |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Using the default bridge and hard-coding container IPs.
- Publishing database ports (`-p 5432:5432`) "for debugging" and forgetting them.
- `-p 8080:80` on a cloud VM and trusting UFW to block it.
- Using `localhost` inside a container to reach another container.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- One network per tier; data networks internal; only the reverse proxy publishes ports.
- On cloud hosts, security groups are the outer wall; bind to 127.0.0.1 behind a proxy.
- Use names, never IPs; IPs change on every restart.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Why can't containers on the default bridge reach each other by name?</b></summary>

Embedded DNS works only on user-defined networks; the default bridge offers IPs only (legacy `--link` aside).

</details>

<details>
<summary><b>2. How do you stop a database container from reaching the internet?</b></summary>

Attach it only to an `--internal` network; the API joins both that and the app network.

</details>

<details>
<summary><b>3. `-p 8080:80` vs `-p 127.0.0.1:8080:80`?</b></summary>

The first listens on every host interface, including public ones; the second only on loopback, for use behind a local proxy or SSH tunnel.

</details>

<details>
<summary><b>4. UFW denies 8080 but the port is reachable from the internet. Why?</b></summary>

Docker inserts its own NAT/forward rules that are evaluated before UFW's; use 127.0.0.1 bindings, the DOCKER-USER chain, or a cloud firewall.

</details>

<details>
<summary><b>5. What does `EXPOSE` do?</b></summary>

Only documents the port in the image metadata (and is used by `-P`); it publishes nothing.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Networking overview](https://docs.docker.com/engine/network/)
- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-05-02-container-networking.md) · revise with the [Chapter 05 cheat sheet](cheatsheet-05-storage-networking.md)

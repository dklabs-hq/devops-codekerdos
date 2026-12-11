# Session Notes — Session 6: Networking — Bridge, Host, None and Multi-Tier

| Level | Session | Labs | Read time |
|---|---|---|---|
| 2 · Intermediate | 6 of 19 | [0016](0016-bridge-networks-dns.md) · [0017](0017-host-none-networks.md) · [0018](0018-multi-tier-network.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Apps run on **user-defined bridge** networks where containers find each other by name; tiers are split
across networks, data stores sit on **internal** networks, only the entry point publishes a port (on
`127.0.0.1`), and `host`/`none` are deliberate exceptions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 5 quiz; "services talk by copied IPs" |
| 0:10–0:40 | Lab [0016](0016-bridge-networks-dns.md): default vs user-defined bridge, DNS, aliases, connect/disconnect |
| 0:40–1:00 | Lab [0017](0017-host-none-networks.md): host and none networks |
| 1:00–1:45 | Lab [0018](0018-multi-tier-network.md): three tiers, internal network, reverse proxy, isolation tests |
| 1:45–2:00 | Recap and [quiz](quiz-session-06.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Default `bridge`** | Built-in network every container joins without `--network` | IPs only, **no DNS by name** |
| **User-defined bridge** | `docker network create …` | DNS by name via `127.0.0.11`; isolated from other networks |
| **Network alias** | Extra DNS name, can be shared | DNS returns all IPs: simple load sharing |
| **`network connect`** | Add a network to a running container | A proxy can sit on two networks |
| **`--internal`** | Network with no route to the outside | Back-end tiers can't reach (or leak to) the internet |
| **`-p 127.0.0.1:8080:80`** | Publish on loopback only | `-p 8080:80` = all interfaces, bypasses `ufw` |
| **`host` network** | Container uses the host's network directly | No isolation; `-p` ignored; port clashes |
| **`none` network** | Loopback only | Jobs that must not talk to anything |
| **Reverse proxy** | One entry point that forwards to internal services | Nginx resolves upstreams at start-up |

![Three tiers on two networks](images/0018-multi-tier.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker network ls` / `inspect <net>` | List / show a network and its containers |
| `docker network create [--internal] <net>` | Create a (private) user-defined bridge |
| `docker run --network <net> --network-alias <alias> …` | Join a network, with an extra name |
| `docker network connect / disconnect <net> <c>` | Change a running container's networks |
| `docker exec <c> nslookup <name>` | Check DNS from inside |
| `docker run --network host …` / `--network none …` | Special modes |
| `docker port <c>` | What a container publishes, and on which address |
| `docker inspect <c> --format '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}'` | A container's networks |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Apps on the default bridge | No DNS; IPs change on restart | User-defined network |
| Hard-coded container IPs | Breaks on every restart | Use names |
| Publishing every container's port | Internal services exposed | Publish only the entry point |
| `-p 8080:80` on a public server | Exposed on all interfaces, past `ufw` | `-p 127.0.0.1:8080:80` behind a load balancer |
| `--network host` "to make it work" | No isolation, port clashes | Fix the bridge setup |
| Recreating a container without its network | Proxy can't resolve it; whole site down | Keep layouts in Compose |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- One network per app (Compose does this automatically); tiers split by trust; data stores internal.
- Entry point bound to `127.0.0.1` or a private interface behind a load balancer.
- `host` networking only for host-level agents, with a written reason.
- Isolation is **tested** (from the attacker's side), not assumed.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** use AI to explain a network layout, then check its claims against `docker network inspect`.

**Try it:** with lab 0018 running:

```bash
for n in ob-front ob-back; do docker network inspect $n --format '{{.Name}} internal={{.Internal}} {{range .Containers}}{{.Name}} {{end}}'; done
```

```text
Here is my Docker network layout. Which containers can reach which, and can any of them reach the internet?
<paste the two lines>
```

**Prove it:** test **every** claim the AI makes from the container it's about (`docker exec ob-outsider wget …`).

**What to look for:** AI often assumes containers on different networks can still talk "through the host", or
forgets that an `--internal` network has no internet route.

**Takeaway:** a diagram or an AI explanation is a hypothesis; a test from the attacker's side is proof.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Why can't containers on the default bridge reach each other by name?
2. How does Docker's container DNS work on a user-defined network?
3. Design a network layout for web → API → database. What's internal, what's published, and where?
4. What's the difference between `-p 8080:80` and `-p 127.0.0.1:8080:80`? Why does it matter with `ufw`?
5. When would you use `--network host`? `--network none`?
6. After a redeploy, Nginx won't start: `host not found in upstream`. What happened?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Networking overview](https://docs.docker.com/engine/network/) · [Bridge](https://docs.docker.com/engine/network/drivers/bridge/) · [Host](https://docs.docker.com/engine/network/drivers/host/) · [None](https://docs.docker.com/engine/network/drivers/none/)
- [Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 7 — Docker Compose: the whole stack in one file, with health checks, secrets and
environments.

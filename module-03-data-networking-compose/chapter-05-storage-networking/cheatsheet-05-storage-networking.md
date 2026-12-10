# Cheat Sheet — Chapter 05: Storage & Networking

> One page for revision and on-the-job reference. Covers Lab 05-01, Lab 05-02 and Assignment 05.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Volumes and mounts

| Command / setting | Use it to |
|---|---|
| `docker volume create --label backup=daily NAME` | named, labelled volume |
| `-v NAME:/path` | named volume |
| `-v "$PWD/src":/app:ro  (or --mount type=bind,src=…,dst=…,readonly)` | bind mount |
| `--tmpfs /tmp:size=64m` | memory-only |
| `docker volume ls --filter dangling=true` | orphans |
| `docker volume inspect NAME --format '{{.Mountpoint}}'` | host location |
| `docker system df -v` | space per volume |

## Backups

| Command / setting | Use it to |
|---|---|
| `docker exec DB pg_dump -U u -d db -Fc > db.dump` | logical backup |
| `docker exec -i DB pg_restore -U u -d db --clean --if-exists < db.dump` | logical restore |
| `docker run --rm -v VOL:/d:ro -v $PWD:/b alpine tar czf /b/vol.tgz -C /d .` | physical backup (DB stopped) |
| `docker run --rm -v NEW:/d -v $PWD:/b:ro alpine tar xzf /b/vol.tgz -C /d` | physical restore |

## Networks

| Command / setting | Use it to |
|---|---|
| `docker network create NAME` | user-defined bridge with DNS |
| `docker network create --internal NAME` | no outside access |
| `docker network connect --alias ALIAS NET CONTAINER` | attach + DNS name |
| `docker network inspect NET --format '{{range .Containers}}{{.Name}} {{end}}'` | who is on it |
| `-p 127.0.0.1:8080:80` | publish on localhost only |
| `docker port C` | published ports |
| `docker run --rm -it --network NET nicolaka/netshoot` | debug shell on a network |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- State lives in named volumes; containers are replaceable.
- A backup counts only after a successful restore test.
- Names, not IPs; data tier on an internal network.
- Only the front door publishes, and on 127.0.0.1 unless it must be public.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| Data gone after `docker rm` | `docker volume ls --filter dangling=true` | No named volume used |
| Seed data missing | Was the volume new? | Init scripts run only on empty data |
| `could not translate host name` | Are both containers on the same user-defined network? | Different networks or default bridge |
| Container cannot reach the internet | `docker network inspect … .Internal` | Attached only to an internal network |
| Port reachable from outside unexpectedly | `ss -tlnp`, `docker port` | Published without 127.0.0.1 |

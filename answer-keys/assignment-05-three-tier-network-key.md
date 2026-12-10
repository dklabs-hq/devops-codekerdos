# Answer Key — Assignment 05: Three-Tier Network with a Timed Restore

> 🔒 Trainer and grader use only. Automatic part: 60 points (42 Part A + 18 Part B). This key covers the
> **40 manual points** (network design 25 · restore log 15).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model solution — Part A

```bash
cd ~/labs/assignment-05
openssl rand -hex 16 > secrets/db_password
printf 'postgresql://payouts:%s@ob-pay-db:5432/payouts\n' "$(cat secrets/db_password)" > secrets/db_url
chmod 600 secrets/*
echo '<h1>Orbit Bazaar payouts</h1>' > web/html/index.html

docker network create --label app=orbit-bazaar pay-app-net
docker network create --label app=orbit-bazaar --internal pay-data-net
docker network create --label app=orbit-bazaar pay-admin-net

docker run -d --name ob-pay-db --network pay-data-net \
  -e POSTGRES_USER=payouts -e POSTGRES_DB=payouts -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  -v "$PWD/secrets/db_password:/run/secrets/db_password:ro" -v pay-db-data:/var/lib/postgresql/data \
  --label app=orbit-bazaar --label owner=finance postgres:17-alpine
docker network connect pay-admin-net ob-pay-db

docker run -d --name ob-pay-catalog --network pay-data-net --network-alias catalog-api \
  -e DATABASE_URL_FILE=/run/secrets/db_url -v "$PWD/secrets/db_url:/run/secrets/db_url:ro" \
  --label app=orbit-bazaar --label owner=catalog orbitbazaar/catalog-api:1.0.0
docker network connect --alias catalog-api pay-app-net ob-pay-catalog

docker run -d --name ob-pay-api --network pay-app-net --network-alias payouts-api \
  --label app=orbit-bazaar --label owner=finance orbitbazaar/seller-payouts:1.0.0

docker run -d --name ob-pay-web --network pay-app-net -p 127.0.0.1:8095:80 \
  -v "$PWD/web/nginx.conf:/etc/nginx/conf.d/default.conf:ro" -v "$PWD/web/html:/usr/share/nginx/html:ro" \
  --label app=orbit-bazaar --label owner=finance nginx:1.28-alpine

docker run -d --name ob-pay-adminer --network pay-admin-net -p 127.0.0.1:8096:8080 \
  --label app=orbit-bazaar --label owner=data adminer:4.8.1
```

**`web/nginx.conf`**

```nginx
server {
    listen 80;
    resolver 127.0.0.11 valid=10s;
    root /usr/share/nginx/html;
    location / { index index.html; }
    location /api/payouts/ {
        set $payouts http://payouts-api:8090;
        rewrite ^/api/payouts/(.*)$ /$1 break;
        proxy_pass $payouts;
    }
    location /api/catalog/ {
        set $catalog http://catalog-api:8000;
        rewrite ^/api/catalog/(.*)$ /$1 break;
        proxy_pass $catalog;
    }
}
```

### Model reachability matrix (`nc -z -w 2` from each container's namespace)

Run with `docker run --rm --network container:<name> nicolaka/netshoot:v0.13 nc -z -w 2 <target> <port>`.

| From ↓ / To → | web :80 | payouts-api :8090 | catalog-api :8000 | ob-pay-db :5432 | adminer :8080 |
|---|---|---|---|---|---|
| **ob-pay-web** | — | ✅ | ✅ | ❌ (no shared network) | ❌ |
| **ob-pay-api** | ✅ | — | ✅ | ❌ | ❌ |
| **ob-pay-catalog** | ✅ | ✅ | — | ✅ (pay-data-net) | ❌ |
| **ob-pay-db** | ❌ | ❌ | ✅ | — | ✅ (pay-admin-net) |
| **ob-pay-adminer** | ❌ | ❌ | ❌ | ✅ | — |

**Expected "surprises" a strong learner explains:** the catalog sits on both app and data networks, so it
is the one bridge between tiers (it can reach both sides — by design); the API ↔ web reach is
bidirectional (networks are not one-way); the database can open connections to the catalog/adminer
(networks don't filter direction — a firewall/`DOCKER-USER` rule would); `pay-data-net` being `--internal`
means the database has no route to the internet.

## Model solution — Part B (restore)

Best clean path (≈ 6–10 minutes):

```bash
docker stop ob-pay-catalog ob-pay-db && docker rm ob-pay-db
docker volume rm pay-db-data && docker volume create pay-db-data
docker run --rm -v pay-db-data:/data -v "$PWD/backups:/backup:ro" alpine:3.21 \
  sh -c 'cd /data && tar xzf /backup/pay-db-data-<STAMP>.tgz'
# start ob-pay-db again with the same command as Part A, reconnect pay-admin-net, start ob-pay-catalog
curl -s http://localhost:8095/api/catalog/products
docker exec ob-pay-db psql -U payouts -d payouts -c '\dt'      # no ransom_note
```

Alternative: `pg_restore --clean --if-exists` from the `pg_dump -Fc` file **plus** an explicit
`DROP TABLE ransom_note;` — because `--clean` only drops objects that are **in the dump**. The "left
behind" item is the **`ransom_note` table**. Restoring into a fresh database or volume avoids it.

**Model improvements:** automate backups (cron/systemd timer) with retention; test restores monthly; keep
backups off the host (S3 with versioning/Object Lock); document a runbook; alert on unexpected schema
changes; least-privilege DB users so the app cannot `DROP`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| Diagram | 7 | All 5 containers, 3 networks, aliases, published ports (loopback) clearly shown | Missing networks/aliases (3–5) | Missing (0) |
| Reachability matrix | 12 | Complete 5×5 from **real** `nc` output (pasted or summarised with evidence) | Incomplete or not from real tests (5–8) | Missing (0–2) |
| Matrix vs brief + surprises | 6 | Confirms the brief and explains at least one surprise (dual-homed catalog, bidirectional reach) | States "matches" without discussion (3) | Missing (0) |
| Restore log: honesty & timeline | 5 | Real timestamps from corruption to verified recovery; total time stated | Times missing for some steps (2–3) | Missing (0) |
| Restore log: backup choice | 4 | Justifies dump vs volume archive (completeness, speed, consistency) | Choice not justified (2) | Missing (0) |
| Restore log: left-behind + improvements | 6 | Finds and explains `ransom_note`; ≥2 concrete improvements | One of the two (3) | Neither (0) |

**Common mistakes:** publishing on `0.0.0.0`; adminer on the app network; restoring with `pg_restore`
and declaring success without checking for `ransom_note`; volume archive taken while the DB was running.

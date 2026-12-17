# 0315 — Lambda and API Gateway: Orbit Bazaar's First Serverless API

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 17 · Serverless & AI Insight | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Free: Lambda's always-free 1 million requests a month; API Gateway requests cost fractions of a cent | AWS Lambda (Python 3.13), Amazon API Gateway (HTTP API), IAM, CloudWatch Logs, `curl` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Everything so far ran on servers you launched, patched and paid for by the hour, busy or idle. **Serverless** flips that:
you upload a **function**, AWS runs it only when a request arrives, and you pay per request and per millisecond. **AWS
Lambda** runs the code; **API Gateway** gives it an HTTPS address. No servers, no SSH, no patching, and it scales from zero
to thousands of requests without you doing anything. Mini Project 2 is built from exactly these two pieces.

| Piece | What it is | Today |
|---|---|---|
| **Lambda function** | Your code + a runtime + memory + timeout; runs per event | `ob-stock`: Python 3.13, 128 MB, 5 s |
| **Handler** | `file.function` Lambda calls for each event | `lambda_function.lambda_handler` |
| **Execution role** | The function's IAM role (0302), assumed by `lambda.amazonaws.com` | `ob-stock-role`: write its own logs, nothing else |
| **Event** | The JSON input: for HTTP calls, method, path, query, headers, body | `{"rawPath": "/stock", "queryStringParameters": {"sku": "OB-1001"}}` |
| **HTTP API** | API Gateway's simple, cheap API type: routes → integrations → a stage with a URL | `ob-api`: `GET /stock` |
| **Resource-based policy** | On the function: who may invoke it | API Gateway, from `ob-api` only |

> 💡 **Analogy:** a server is a **restaurant** you rent all month, open or empty. Lambda is a **food truck that appears the
> moment someone orders** and disappears after serving them. API Gateway is the **order window** with the street address on it.

![Serverless request: a client calls GET /stock?sku=OB-1001 on the HTTP API ob-api; the route sends it through an AWS_PROXY integration to the Lambda function ob-stock, which may be invoked by API Gateway thanks to its resource policy; the function runs with the ob-stock-role role, writes logs to /aws/lambda/ob-stock and returns JSON](images/0315-serverless-request.svg)

### Your scenario

> 🎫 **Ticket OB-3151 · from the mobile team:** "Our app needs a stock check: `GET /stock?sku=OB-1001` returns JSON with the
> stock level and whether it's low. It's called in bursts during sales and almost never at night. We don't want another
> server for this."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a Lambda function with an execution role, environment variables, memory and timeout
- Invoke it from the CLI and read its logs in CloudWatch
- Build an HTTP API (route, integration, stage) and let API Gateway invoke the function
- Return proper status codes (200, 400, 404) and test them with `curl`
- Diagnose a `500 Internal Server Error` caused by a broken handler

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0302](../session-09-cloud-iam/0302-iam-least-privilege.md) | Roles and trust policies |
| `zip` | `zip -v \| head -1`; if missing: `sudo apt install -y zip` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0315
cat > ~/codekerdos/labs/0315/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0315 — Start here. Writes env.sh, the stock function's code and the Lambda trust policy. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0315"; mkdir -p "$W/src" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
command -v zip >/dev/null || { echo "  ✖ zip missing → sudo apt install -y zip"; exit 1; }
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
EOF
cat > src/lambda_function.py <<'PY'
"""Orbit Bazaar stock API.  GET /stock?sku=OB-1001  →  {"sku", "name", "stock", "low", "version"}"""
import json
import os

STOCK = {"OB-1001": ("Shoe 42", 12), "OB-1002": ("Mug 7", 3), "OB-1003": ("Lamp 3", 0), "OB-1004": ("Bag 9", 25)}
VERSION = "v1"


def reply(code, body):
    return {"statusCode": code, "headers": {"Content-Type": "application/json"}, "body": json.dumps(body)}


def lambda_handler(event, context):
    query = event.get("queryStringParameters") or {}
    print(json.dumps({"path": event.get("rawPath"), "query": query}))      # one log line per request
    sku = query.get("sku", "").strip().upper()
    if not sku:
        return reply(400, {"error": "add ?sku=<sku>, for example ?sku=OB-1001"})
    if sku not in STOCK:
        return reply(404, {"error": f"unknown sku {sku}"})
    name, qty = STOCK[sku]
    low = qty <= int(os.environ.get("LOW_STOCK", "5"))
    return reply(200, {"sku": sku, "name": name, "stock": qty, "low": low, "version": VERSION})
PY
cat > trust-lambda.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
EOF
ok "env.sh, src/lambda_function.py, trust-lambda.json"
echo "READY — run: source ~/codekerdos/labs/0315/env.sh"
START_SH
mv ~/codekerdos/labs/0315/start-lab.sh.tmp ~/codekerdos/labs/0315/start-lab.sh && chmod +x ~/codekerdos/labs/0315/start-lab.sh && ~/codekerdos/labs/0315/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
cat src/lambda_function.py
```

✅ **Checkpoint:** `READY`, and you can point at the handler, the 400 and 404 replies, and where `LOW_STOCK` is read.

---

### ⭐ Step 1 — The Execution Role

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
aws iam create-role --role-name ob-stock-role --assume-role-policy-document file://trust-lambda.json \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0315 --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-stock-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10
```

`AWSLambdaBasicExecutionRole` only allows writing logs to CloudWatch (`logs:CreateLogGroup`, `CreateLogStream`,
`PutLogEvents`). The function needs nothing else: least privilege.

✅ **Checkpoint:** a role ARN ending in `role/ob-stock-role`.

---

### ⭐ Step 2 — The Function

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
(cd src && zip -q ../stock.zip lambda_function.py) && unzip -l stock.zip | tail -2
aws lambda create-function --function-name ob-stock --runtime python3.13 --architectures arm64 \
  --handler lambda_function.lambda_handler --zip-file fileb://stock.zip \
  --role "arn:aws:iam::$ACCOUNT:role/ob-stock-role" --memory-size 128 --timeout 5 \
  --environment 'Variables={LOW_STOCK=5}' --tags Project=orbit-bazaar,Lab=0315 \
  --query '[FunctionName,Runtime,Handler,State]' --output text
aws lambda wait function-active-v2 --function-name ob-stock
aws logs create-log-group --log-group-name /aws/lambda/ob-stock 2>/dev/null || true
aws logs put-retention-policy --log-group-name /aws/lambda/ob-stock --retention-in-days 7
```

**🔍 The settings**

| Option | Meaning |
|---|---|
| `--runtime python3.13 --architectures arm64` | AWS provides Python; Graviton (ARM) is about 20 % cheaper per millisecond |
| `--handler lambda_function.lambda_handler` | **File** `lambda_function.py`, **function** `lambda_handler` |
| `--zip-file fileb://stock.zip` | The code package (`fileb://` = binary file) |
| `--memory-size 128 --timeout 5` | Memory also sets CPU power; the run is killed after 5 seconds |
| `--environment Variables={LOW_STOCK=5}` | Configuration outside the code (never secrets in plain env vars: use Secrets Manager, as in 0309) |
| Log group + 7-day retention | Lambda logs to `/aws/lambda/<name>`; set retention yourself (0314's lesson) |

✅ **Checkpoint:** `ob-stock python3.13 lambda_function.lambda_handler Pending`, then the wait returns.

---

### ⭐ Step 3 — Invoke It and Read the Logs

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
aws lambda invoke --function-name ob-stock --cli-binary-format raw-in-base64-out \
  --payload '{"rawPath": "/stock", "queryStringParameters": {"sku": "ob-1002"}}' invoke-result.json \
  --query '[StatusCode,ExecutedVersion]' --output text
cat invoke-result.json; echo
sleep 10
aws logs tail /aws/lambda/ob-stock --since 5m --format short
```

**🔍 Reading the logs**

| Line | Meaning |
|---|---|
| `INIT_START Runtime Version: python:3.13…` | A **cold start**: Lambda created a new environment (the next calls reuse it for a while) |
| `START RequestId: …` | One invocation begins |
| `{"path": "/stock", "query": {"sku": "ob-1002"}}` | Your `print()` |
| `REPORT … Duration: 1.5 ms Billed Duration: 2 ms Memory Size: 128 MB Max Memory Used: 40 MB Init Duration: …` | What you pay for: billed milliseconds × memory |

✅ **Checkpoint:** `200 $LATEST`; `invoke-result.json` holds `"statusCode": 200` and a body with `"sku": "OB-1002"`, `"stock": 3`,
`"low": true`; the log shows `START`, your line, `END` and `REPORT`.

---

### ⭐ Step 4 — An HTTPS Address: the HTTP API

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
FN_ARN=$(aws lambda get-function --function-name ob-stock --query Configuration.FunctionArn --output text)
API=$(aws apigatewayv2 create-api --name ob-api --protocol-type HTTP --tags Project=orbit-bazaar,Lab=0315 --query ApiId --output text)
INTEG=$(aws apigatewayv2 create-integration --api-id "$API" --integration-type AWS_PROXY \
  --integration-uri "$FN_ARN" --payload-format-version 2.0 --query IntegrationId --output text)
aws apigatewayv2 create-route --api-id "$API" --route-key 'GET /stock' --target "integrations/$INTEG" --query RouteKey --output text
aws apigatewayv2 create-stage --api-id "$API" --stage-name '$default' --auto-deploy --query StageName --output text
aws lambda add-permission --function-name ob-stock --statement-id apigw-ob-api --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT:$API/*" --query Statement --output text | cut -c1-80
URL=$(aws apigatewayv2 get-api --api-id "$API" --query ApiEndpoint --output text)
echo "export API=$API URL=$URL" >> env.sh && echo "$URL"
curl -s "$URL/stock?sku=OB-1001"; echo
```

**🔍 Four pieces of an HTTP API**

| Piece | Meaning |
|---|---|
| **Integration** `AWS_PROXY`, payload `2.0` | Pass the whole request to Lambda as an event, and its `statusCode`/`headers`/`body` back as the response |
| **Route** `GET /stock` | Which method + path go to which integration; anything else gets API Gateway's own `404` |
| **Stage** `$default` with auto-deploy | The live version at the base URL, updated whenever routes change |
| **`lambda add-permission`** | The function's **resource-based policy**: API Gateway may invoke it, but only from `ob-api` (`--source-arn`) |

✅ **Checkpoint:** `GET /stock`, `$default`, a URL like `https://abc123.execute-api.ap-south-1.amazonaws.com`, and
`{"sku": "OB-1001", "name": "Shoe 42", "stock": 12, "low": false, "version": "v1"}`.

---

### ⭐ Step 5 — Test Every Answer

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
{
  echo "ok:      $(curl -s -o /dev/null -w '%{http_code}' "$URL/stock?sku=OB-1003")"
  echo "no sku:  $(curl -s -o /dev/null -w '%{http_code}' "$URL/stock")"
  echo "unknown: $(curl -s -o /dev/null -w '%{http_code}' "$URL/stock?sku=OB-9999")"
  echo "no route: $(curl -s -o /dev/null -w '%{http_code}' -X POST "$URL/stock")"
} | tee api-tests.txt
curl -s "$URL/stock"; echo
curl -s -X POST "$URL/stock"; echo
```

✅ **Checkpoint:** `ok: 200`, `no sku: 400`, `unknown: 404`, `no route: 404`. The first two error bodies differ: the `400` comes
from **your code** (`add ?sku=…`), the `POST` `404` from **API Gateway** (`{"message":"Not Found"}`) because no route matches.

---

### 🚀 Step 6 — Protect It: Throttling  ·  *stretch*

> 🎫 **Ticket OB-3152 · from finance:** "A buggy app once called an API a million times. Cap it."

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
aws apigatewayv2 update-stage --api-id "$API" --stage-name '$default' \
  --default-route-settings ThrottlingBurstLimit=5,ThrottlingRateLimit=2 --query DefaultRouteSettings --output text
sleep 10
seq 40 | xargs -P 20 -I{} curl -s -o /dev/null -w '%{http_code}\n' "$URL/stock?sku=OB-1001" | sort | uniq -c | tee throttle.txt
```

✅ **Checkpoint:** `throttle.txt` shows some `200` and some **`429`** (Too Many Requests): the burst limit (5) and rate (2 per
second) protect the function and your bill. Real clients retry 429s with back-off.

---

## 🧪 Fix-it: "The Stock API Returns 500 Since v2"  ·  ~10 min

> 🎫 **Incident OB-3153:** "A teammate shipped v2 of the stock code. He renamed the file to `app.py` ('cleaner'). Since the
> deploy every call returns `{"message":"Internal Server Error"}`."

Replay the deploy:

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
sed 's/^VERSION = "v1"/VERSION = "v2"/' src/lambda_function.py > src/app.py
rm -f stock-v2.zip && (cd src && zip -q ../stock-v2.zip app.py) && unzip -l stock-v2.zip | tail -2
aws lambda update-function-code --function-name ob-stock --zip-file fileb://stock-v2.zip --query LastUpdateStatus --output text
aws lambda wait function-updated-v2 --function-name ob-stock
curl -s -w '  ← %{http_code}\n' "$URL/stock?sku=OB-1001"
```

1. `500` with API Gateway's generic message: is the problem in API Gateway or in the function? Where do you look first?
2. Read the function's log (`aws logs tail /aws/lambda/ob-stock --since 5m --format short | grep -iE 'error|unable'`). What does
   Lambda say, and how does it relate to the **handler** setting?
3. Fix it without changing the code, and prove `v2` answers.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. API Gateway returns `500 Internal Server Error` when the **integration** fails, so look at the function's **logs**: the
   route and permission worked yesterday and didn't change.
2. `Runtime.ImportModuleError: Unable to import module 'lambda_function': No module named 'lambda_function'`. The handler is
   still `lambda_function.lambda_handler`, which means "file `lambda_function.py`", but the new zip only has `app.py`.
3. Point the handler at the new file:

```bash
source ~/codekerdos/labs/0315/env.sh && cd ~/codekerdos/labs/0315
aws logs tail /aws/lambda/ob-stock --since 10m --format short | grep -m1 -iE 'ImportModuleError|Unable to import'
aws lambda update-function-configuration --function-name ob-stock --handler app.lambda_handler --query Handler --output text
aws lambda wait function-updated-v2 --function-name ob-stock
curl -s -w '  ← %{http_code}\n' "$URL/stock?sku=OB-1002"
```

`app.lambda_handler`, then `{"sku": "OB-1002", … "low": true, "version": "v2"}  ← 200`. (Renaming the file back would work too;
what matters is that the handler and the package agree.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0315/incident.md <<'EOF'
Symptom: <what clients got, and since when>
Cause:   <what the log said, and why>
Fix:     <the command, and the proof>
EOF
nano ~/codekerdos/labs/0315/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0315/incident.md <<'EOF'
Symptom: after the v2 deploy every GET /stock returned 500 {"message":"Internal Server Error"} from API Gateway
Cause:   the function log showed Runtime.ImportModuleError: No module named 'lambda_function'; v2 renamed the file to app.py but the handler was still lambda_function.lambda_handler
Fix:     aws lambda update-function-configuration --handler app.lambda_handler; GET /stock?sku=OB-1002 returns 200 with "version": "v2"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0315/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Functions are deployed by a pipeline (Phase 5) with **versions and aliases** (`prod` → version 7), so a bad release is
  rolled back by moving the alias, and canary releases send 10 % of traffic to the new version first.
- Code, handler and configuration are defined together in one template (AWS SAM, Terraform), so they can't drift apart.
- APIs get authentication (JWT authorizers, IAM, API keys with usage plans), throttling, and a custom domain.
- Alarms on Lambda `Errors`, `Throttles` and `Duration` near the timeout, and on API Gateway `5xx`: Mini Project 2 adds one.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0315
cat > ~/codekerdos/labs/0315/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0315 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0315/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0315; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null) || ACCOUNT=""
[ -n "$ACCOUNT" ] || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()  { aws --region "$AWS_REGION" --output text "$@" 2>/dev/null; }     # a <service> <command> …  → text
aj() { aws --region "$AWS_REGION" --output json "$@" 2>/dev/null; }     # the same, as JSON
F() { a lambda get-function-configuration --function-name ob-stock --query "$1"; }
API=$(a apigatewayv2 get-apis --query "Items[?Name=='ob-api'].ApiId | [0]")
URL=$(a apigatewayv2 get-api --api-id "$API" --query ApiEndpoint)
code() { curl -s -o /dev/null -w '%{http_code}' --max-time 10 "$1"; }
c_role()     { a iam get-role --role-name ob-stock-role --query 'Role.AssumeRolePolicyDocument.Statement[0].Principal.Service' | grep -qx lambda.amazonaws.com \
               && [ "$(a iam list-attached-role-policies --role-name ob-stock-role --query 'AttachedPolicies[].PolicyName' | tr '\t' ' ')" = AWSLambdaBasicExecutionRole ] \
               && [ "$(a iam list-role-policies --role-name ob-stock-role --query 'length(PolicyNames)')" -eq 0 ]; }
c_function() { [ "$(F "join(' ', [Runtime, to_string(MemorySize), Environment.Variables.LOW_STOCK])")" = "python3.13 128 5" ] && [ "$(F Timeout)" -le 10 ]; }
c_invoke()   { grep -q '"statusCode": 200' "$DIR/invoke-result.json"; }
c_logs()     { [ "$(a logs describe-log-groups --log-group-name-prefix /aws/lambda/ob-stock --query 'logGroups[0].retentionInDays')" = 7 ] \
               && [ "$(a logs describe-log-streams --log-group-name /aws/lambda/ob-stock --query 'length(logStreams)')" -ge 1 ]; }
c_api()      { a apigatewayv2 get-routes --api-id "$API" --query 'Items[].RouteKey' | grep -qx 'GET /stock' \
               && [ "$(a apigatewayv2 get-integrations --api-id "$API" --query "Items[0].join(' ', [IntegrationType, PayloadFormatVersion])")" = "AWS_PROXY 2.0" ]; }
c_v2()       { local b; b=$(curl -fsS --max-time 10 "$URL/stock?sku=OB-1002") && printf '%s' "$b" | grep -q '"low": true' && printf '%s' "$b" | grep -q '"version": "v2"'; }
c_errors()   { [ "$(code "$URL/stock")" = 400 ] && [ "$(code "$URL/stock?sku=OB-9999")" = 404 ]; }
c_tests()    { [ "$(grep -cE '^(ok: +200|no sku: +400|unknown: +404|no route: +404)$' "$DIR/api-tests.txt")" -eq 4 ]; }
c_perm()     { a lambda get-policy --function-name ob-stock --query Policy | grep -q "execute-api:$AWS_REGION:$ACCOUNT:$API/"; }
c_incident() { incident "$DIR/incident.md"; }
c_throttle() { grep -qE '^ *[0-9]+ 429$' "$DIR/throttle.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-stock-role: Lambda trust, logs-only policy"    "Step 1" c_role
check 10 core    "ob-stock: python3.13, 128 MB, LOW_STOCK=5"         "Step 2" c_function
check 10 core    "invoke-result.json: statusCode 200"               "Step 3" c_invoke
check 10 core    "Log group: 7-day retention, has streams"          "Steps 2–3" c_logs
check 10 core    "ob-api: route GET /stock, AWS_PROXY 2.0"           "Step 4" c_api
check 15 core    "GET /stock?sku=OB-1002 → v2, low stock"            "Fix-it: --handler app.lambda_handler" c_v2
check 10 core    "No sku → 400, unknown sku → 404"                   "Step 5: the function's error replies" c_errors
check 5  core    "api-tests.txt: four status codes"                 "Step 5" c_tests
check 5  core    "Only ob-api may invoke the function"              "Step 4: add-permission --source-arn" c_perm
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "throttle.txt shows 429 responses"                 "Step 6" c_throttle
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0315/verify.sh.tmp ~/codekerdos/labs/0315/verify.sh && chmod +x ~/codekerdos/labs/0315/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0315/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0315/verify.sh
```

| Check | Points |
|---|---|
| Role, function, invoke, logs | 40 |
| API, permission, responses | 30 |
| `api-tests.txt` and the Fix-it result | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0315/verify-result.txt`
2. `src/app.py`, `api-tests.txt` and `incident.md` from `~/codekerdos/labs/0315`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `InvalidParameterValueException: The role defined for the function cannot be assumed by Lambda` | The role is seconds old | Wait 10 seconds and run `create-function` again |
| `ResourceConflictException: Function already exist` | You ran Step 2 twice | Fine; `update-function-code` updates it |
| `Invalid base64` on `invoke` | AWS CLI v2 expects base64 payloads by default | Keep `--cli-binary-format raw-in-base64-out` |
| `{"message":"Internal Server Error"}` right after Step 4 | `add-permission` missing or with the wrong API ID | `aws lambda get-policy --function-name ob-stock` |
| `{"message":"Not Found"}` for `GET /stock` | Route key typo or no `$default` stage | `aws apigatewayv2 get-routes --api-id $API`; `get-stages` |
| `$URL` empty | New terminal | `source ~/codekerdos/labs/0315/env.sh` |
| `ResourceConflictException … update is in progress` | Code and config updated too quickly | `aws lambda wait function-updated-v2 --function-name ob-stock`, then retry |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. (Idle Lambda functions and APIs cost nothing, but clean accounts are easier to audit.)

```bash
source ~/codekerdos/labs/0315/env.sh
aws apigatewayv2 delete-api --api-id "$API"
aws lambda delete-function --function-name ob-stock
aws logs delete-log-group --log-group-name /aws/lambda/ob-stock
aws iam detach-role-policy --role-name ob-stock-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name ob-stock-role
aws lambda list-functions --query "length(Functions[?FunctionName=='ob-stock'])"
```

The last line prints `0`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Lambda** runs a handler per event; you choose runtime, memory (= CPU), timeout and an **execution role**. Pay per request
  and per millisecond; idle costs nothing.
- The **handler** is `file.function`: package and handler must agree, or you get `Runtime.ImportModuleError`.
- **HTTP API** = integration (`AWS_PROXY`, payload 2.0) + routes + a stage. The function's **resource policy** (`add-permission`)
  lets API Gateway invoke it.
- Return real status codes from your code (`400`, `404`); API Gateway's own `404`/`500`/`429` mean route, integration or
  throttling problems.
- Logs go to `/aws/lambda/<name>`: `START`, your output, `REPORT` (billed duration). Set retention.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Versions, aliases and canary deployments
- Lambda layers, container images and dependencies (`pip install -t`)
- Event sources other than HTTP: S3 uploads, SQS queues, EventBridge schedules
- Authorizers (JWT, Lambda, IAM) and custom domain names for APIs
- AWS SAM / Terraform for serverless deployments (Phase 7)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [What is AWS Lambda?](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [Python handler](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)
- [Working with HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [Lambda proxy integrations for HTTP APIs (payload 2.0)](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html)
- [Throttling HTTP API requests](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0316 — AI Insight: AWS AI Services (Comprehend, Rekognition, Polly, Bedrock)](0316-aws-ai-services.md)

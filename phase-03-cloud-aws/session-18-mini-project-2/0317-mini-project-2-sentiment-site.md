# 0317 — Mini Project 2: Review Sentiment for Orbit Bazaar (S3 Website + API Gateway + Lambda + AI)

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 18 · Mini Project 2 & Assignment | 🏗️ **Built live in class** ~75 min · 🏠 rebuilt at home 90–120 min | 🟢 Fractions of a cent of credits (S3, Lambda and API Gateway requests, a few thousand Bedrock tokens) | Amazon S3 static website, Amazon API Gateway (HTTP API, CORS, throttling), AWS Lambda (Python 3.13), Amazon Bedrock (Nova Micro) or Amazon Comprehend, IAM, CloudWatch, SNS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

This is Phase 3's mini project: **host a static website on S3 and add a sentiment analysis API, built with Lambda and API
Gateway, that calls an AWS AI service.** A customer types a review, the page calls your API, Lambda asks the AI for the
sentiment, and the verdict appears, with no server anywhere. It pulls together Sessions 9–17: IAM least privilege, S3
websites and bucket policies, Lambda, API Gateway, CORS, CloudWatch, SNS and AI services.

> 🏗️ **How this project works:** we build it **together, live**, in class. Type along; your hands need the practice. At home you
> **rebuild it from a blank folder**, without looking, and add one extension. That second build is where the learning sticks.

### Which AI engine?

The syllabus names **Amazon Comprehend**, and the function supports it. But Comprehend's free trial needs the **Paid** plan, and
your account is on the **Free** plan (lab 0316). So the function has a switch:

| `ENGINE=` | Service | Works on |
|---|---|---|
| **`bedrock`** (default) | Amazon Bedrock, model Amazon Nova Micro in `us-east-1` | Free and Paid plans |
| `comprehend` | Amazon Comprehend `DetectSentiment` in your Region | Paid plan (your trainer demonstrates it) |

Same API, same website, one environment variable. Being able to swap the engine behind an API is exactly how real teams avoid
being locked to one AI service.

### What you deliver

| # | Requirement |
|---|---|
| R1 | A static website on S3 (`ob-reviews-<account>`): a form that posts a review to your API and shows the verdict |
| R2 | A Lambda function `ob-sentiment` (Python 3.13): accepts `POST {"text": "…"}`, **validates** 1–1000 characters (`400` otherwise), returns `{"sentiment", "engine", …}`; `ENGINE=bedrock` or `comprehend`; any engine failure → `503`, logged |
| R3 | A **least-privilege** execution role: logs, `bedrock:InvokeModel` on **one** model, `comprehend:DetectSentiment`. Nothing else |
| R4 | An HTTP API `ob-reviews-api` with **one** route `POST /sentiment`, **CORS** allowing **only** the website's origin |
| R5 | Throttling on the API (burst 10, 5 requests per second) to protect your credits |
| R6 | Log retention 7 days, and an alarm `ob-reviews-5xx` on the API's 5xx errors that emails you through `ob-alerts` |
| R7 | Everything tagged `Project=orbit-bazaar`, `Lab=0317` |

![Mini Project 2: the browser loads index.html, app.js and config.js from the S3 website ob-reviews; app.js sends POST /sentiment to the HTTP API ob-reviews-api, which allows only the website's origin (CORS) and throttles at 5 requests per second; the Lambda function ob-sentiment validates the text and calls Bedrock (Nova Micro, us-east-1) or Comprehend depending on ENGINE; logs go to CloudWatch, and an alarm on API 5xx errors emails ob-alerts](images/0317-mp2-architecture.svg)

### Your scenario

> 🎫 **Ticket OB-3171 · from the head of customer experience:** "We get hundreds of reviews a day and read them a week late.
> Build a page where support pastes a review and instantly sees if the customer is happy, angry or in between. No servers to
> look after, nearly free, and it must not be abusable from other websites."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Design a serverless architecture from requirements and build it piece by piece from the CLI
- Write a Lambda function that validates input, calls an AI service, validates the AI's output, and fails safely
- Configure an HTTP API with CORS and throttling, and explain why the browser needs CORS
- Host the front end on S3 and wire it to the API
- Monitor it: logs, an alarm on errors, an email

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0306](../session-11-s3/0306-s3-static-website.md), [0315](../session-17-serverless-ai/0315-lambda-api-gateway.md), [0316](../session-17-serverless-ai/0316-aws-ai-services.md) done | S3 websites, Lambda + HTTP API, Bedrock with Nova Micro in `us-east-1` |
| Your email | For the `ob-alerts` subscription (already confirmed if you kept it from lab 0311) |
| A browser | To use the page and read its console (F12) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0317
cat > ~/codekerdos/labs/0317/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Mini Project 2 — Start here. Writes env.sh, the website files (the front end is given: the project is the cloud
# side), the Lambda trust policy, and makes sure the SNS topic ob-alerts exists. Safe to run again: it never touches
# your src/app.py.
set -euo pipefail
W="$HOME/codekerdos/labs/0317"; mkdir -p "$W/site" "$W/src" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
command -v zip >/dev/null || { echo "  ✖ zip missing → sudo apt install -y zip"; exit 1; }
TOPIC=$(aws sns create-topic --name ob-alerts --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0311 --query TopicArn --output text)
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT TOPIC=$TOPIC
export SITE=ob-reviews-$ACCOUNT
export SITE_URL=http://ob-reviews-$ACCOUNT.s3-website.$AWS_REGION.amazonaws.com
export BEDROCK_REGION=us-east-1 MODEL_ID=amazon.nova-micro-v1:0
EOF
ok "env.sh (SNS topic ob-alerts: $TOPIC)"
cat > site/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Orbit Bazaar · Review sentiment</title><link rel="stylesheet" href="style.css"></head>
<body><main>
<h1>🛒 Orbit Bazaar · How does this customer feel?</h1>
<form id="form">
  <label for="review">Paste a customer review</label>
  <textarea id="review" maxlength="1000" rows="5" required placeholder="The lamp looks great but the cable is far too short."></textarea>
  <button type="submit">Analyse</button>
</form>
<p id="result" aria-live="polite"></p>
<footer>Static site on Amazon S3 · API Gateway + Lambda · Amazon Bedrock or Comprehend</footer>
</main>
<script src="config.js"></script><script src="app.js"></script>
</body></html>
EOF
cat > site/app.js <<'EOF'
// Sends the review to the sentiment API (its URL is in config.js) and shows the verdict.
const form = document.getElementById("form"), out = document.getElementById("result");
const EMOJI = { POSITIVE: "😊", NEGATIVE: "😠", NEUTRAL: "😐", MIXED: "🤔" };
form.addEventListener("submit", async (event) => {
  event.preventDefault();
  const text = document.getElementById("review").value.trim();
  out.className = ""; out.textContent = "Analysing…";
  try {
    const res = await fetch(window.OB_API, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ text }) });
    const data = await res.json();
    if (!res.ok) throw new Error(data.error || data.message || `HTTP ${res.status}`);
    out.textContent = `${EMOJI[data.sentiment] || "❓"} ${data.sentiment}${data.reason ? " · " + data.reason : ""} (engine: ${data.engine})`;
    out.className = data.sentiment.toLowerCase();
  } catch (err) {
    out.textContent = `⚠️ ${err.message}. Open the browser console (F12) for details.`;
    out.className = "error";
  }
});
EOF
cat > site/style.css <<'EOF'
body { font-family: system-ui, sans-serif; background: #f1f5f9; color: #0f172a; margin: 0; }
main { max-width: 42rem; margin: 3rem auto; background: #fff; padding: 2rem; border-radius: 1rem; }
textarea { width: 100%; font: inherit; padding: .6rem; margin: .4rem 0 1rem; box-sizing: border-box; }
button { font: inherit; padding: .6rem 1.4rem; background: #1d63ed; color: #fff; border: 0; border-radius: .5rem; cursor: pointer; }
#result { font-size: 1.3rem; min-height: 2rem; }
.positive { color: #15803d; } .negative { color: #dc2626; } .mixed, .neutral { color: #7c3aed; } .error { color: #b45309; }
footer { margin-top: 2rem; color: #64748b; font-size: .85rem; }
EOF
printf 'window.OB_API = "REPLACE-IN-PART-C";\n' > site/config.js
cat > trust-lambda.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
EOF
cat > reviews-test.txt <<'EOF'
Loved the Shoe 42, super comfortable and delivered a day early!
The mug arrived broken and support never replied. Very disappointed.
EOF
ok "site/ (index.html, app.js, style.css, config.js placeholder), trust-lambda.json"
echo "READY — run: source ~/codekerdos/labs/0317/env.sh"
START_SH
mv ~/codekerdos/labs/0317/start-lab.sh.tmp ~/codekerdos/labs/0317/start-lab.sh && chmod +x ~/codekerdos/labs/0317/start-lab.sh && ~/codekerdos/labs/0317/start-lab.sh
```

</details>

✅ **Checkpoint:** `env.sh (SNS topic ob-alerts: arn:…)`, the site files line, `READY`. If `ob-alerts` was deleted earlier, confirm
the new subscription in Part D.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0317/env.sh`.

---

## Part A — The Function: Validate, Ask the AI, Fail Safely  ·  ~20 min

📝 Type `src/app.py` with `nano ~/codekerdos/labs/0317/src/app.py`, following along:

```python
"""Orbit Bazaar review sentiment API.   POST /sentiment  {"text": "..."}  ->  {"sentiment", "engine", ...}
ENGINE=bedrock (default: works on the Free plan) or ENGINE=comprehend (Paid plan)."""
import json
import os

import boto3

ENGINE = os.environ.get("ENGINE", "bedrock")
BEDROCK_REGION = os.environ.get("BEDROCK_REGION", "us-east-1")
MODEL_ID = os.environ.get("MODEL_ID", "amazon.nova-micro-v1:0")
LABELS = ("POSITIVE", "NEGATIVE", "NEUTRAL", "MIXED")
SYSTEM = ('You classify customer reviews for an online shop. Reply with ONLY one JSON object: '
          '{"sentiment": "POSITIVE" or "NEGATIVE" or "NEUTRAL" or "MIXED", "reason": "<at most 8 words>"}')

bedrock = boto3.client("bedrock-runtime", region_name=BEDROCK_REGION)
comprehend = boto3.client("comprehend")


def reply(code, body):
    return {"statusCode": code, "headers": {"Content-Type": "application/json"}, "body": json.dumps(body)}


def with_bedrock(text):
    out = bedrock.converse(modelId=MODEL_ID, system=[{"text": SYSTEM}],
                           messages=[{"role": "user", "content": [{"text": text}]}],
                           inferenceConfig={"maxTokens": 60, "temperature": 0})
    raw = out["output"]["message"]["content"][0]["text"]
    answer = json.loads(raw[raw.index("{"): raw.rindex("}") + 1])          # validate the model's answer
    if answer.get("sentiment") not in LABELS:
        raise ValueError(f"unexpected label from the model: {raw[:100]}")
    return {"sentiment": answer["sentiment"], "reason": str(answer.get("reason", ""))[:80]}


def with_comprehend(text):
    out = comprehend.detect_sentiment(Text=text, LanguageCode="en")
    return {"sentiment": out["Sentiment"],
            "scores": {name.upper(): round(score, 3) for name, score in out["SentimentScore"].items()}}


def lambda_handler(event, context):
    try:
        text = str(json.loads(event.get("body") or "{}").get("text", "")).strip()
    except (ValueError, AttributeError):
        return reply(400, {"error": 'send JSON like {"text": "your review"}'})
    if not 1 <= len(text) <= 1000:
        return reply(400, {"error": "text must be 1 to 1000 characters"})
    try:
        result = with_comprehend(text) if ENGINE == "comprehend" else with_bedrock(text)
    except Exception as error:                      # engine refused, throttled, or answered badly
        print(json.dumps({"level": "ERROR", "engine": ENGINE, "error": f"{type(error).__name__}: {error}"[:300]}))
        return reply(503, {"error": "sentiment engine unavailable, try again later", "engine": ENGINE})
    print(json.dumps({"level": "INFO", "engine": ENGINE, "chars": len(text), "sentiment": result["sentiment"]}))
    return reply(200, {**result, "engine": ENGINE})
```

<details>
<summary>✅ <b>Click to view</b> — catch-up: create <code>src/app.py</code> for you (paste into your terminal only if you fell behind)</summary>

```bash
mkdir -p ~/codekerdos/labs/0317/src
cat > ~/codekerdos/labs/0317/src/app.py <<'PY'
"""Orbit Bazaar review sentiment API.   POST /sentiment  {"text": "..."}  ->  {"sentiment", "engine", ...}
ENGINE=bedrock (default: works on the Free plan) or ENGINE=comprehend (Paid plan)."""
import json
import os

import boto3

ENGINE = os.environ.get("ENGINE", "bedrock")
BEDROCK_REGION = os.environ.get("BEDROCK_REGION", "us-east-1")
MODEL_ID = os.environ.get("MODEL_ID", "amazon.nova-micro-v1:0")
LABELS = ("POSITIVE", "NEGATIVE", "NEUTRAL", "MIXED")
SYSTEM = ('You classify customer reviews for an online shop. Reply with ONLY one JSON object: '
          '{"sentiment": "POSITIVE" or "NEGATIVE" or "NEUTRAL" or "MIXED", "reason": "<at most 8 words>"}')

bedrock = boto3.client("bedrock-runtime", region_name=BEDROCK_REGION)
comprehend = boto3.client("comprehend")


def reply(code, body):
    return {"statusCode": code, "headers": {"Content-Type": "application/json"}, "body": json.dumps(body)}


def with_bedrock(text):
    out = bedrock.converse(modelId=MODEL_ID, system=[{"text": SYSTEM}],
                           messages=[{"role": "user", "content": [{"text": text}]}],
                           inferenceConfig={"maxTokens": 60, "temperature": 0})
    raw = out["output"]["message"]["content"][0]["text"]
    answer = json.loads(raw[raw.index("{"): raw.rindex("}") + 1])          # validate the model's answer
    if answer.get("sentiment") not in LABELS:
        raise ValueError(f"unexpected label from the model: {raw[:100]}")
    return {"sentiment": answer["sentiment"], "reason": str(answer.get("reason", ""))[:80]}


def with_comprehend(text):
    out = comprehend.detect_sentiment(Text=text, LanguageCode="en")
    return {"sentiment": out["Sentiment"],
            "scores": {name.upper(): round(score, 3) for name, score in out["SentimentScore"].items()}}


def lambda_handler(event, context):
    try:
        text = str(json.loads(event.get("body") or "{}").get("text", "")).strip()
    except (ValueError, AttributeError):
        return reply(400, {"error": 'send JSON like {"text": "your review"}'})
    if not 1 <= len(text) <= 1000:
        return reply(400, {"error": "text must be 1 to 1000 characters"})
    try:
        result = with_comprehend(text) if ENGINE == "comprehend" else with_bedrock(text)
    except Exception as error:                      # engine refused, throttled, or answered badly
        print(json.dumps({"level": "ERROR", "engine": ENGINE, "error": f"{type(error).__name__}: {error}"[:300]}))
        return reply(503, {"error": "sentiment engine unavailable, try again later", "engine": ENGINE})
    print(json.dumps({"level": "INFO", "engine": ENGINE, "chars": len(text), "sentiment": result["sentiment"]}))
    return reply(200, {**result, "engine": ENGINE})
PY
python3 -m py_compile ~/codekerdos/labs/0317/src/app.py && echo "✔ src/app.py created and compiles"
```

</details>

Now the least-privilege role and the function:

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
python3 -m py_compile src/app.py && echo "syntax OK"
cat > sentiment-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "OneBedrockModel", "Effect": "Allow", "Action": "bedrock:InvokeModel",
      "Resource": "arn:aws:bedrock:$BEDROCK_REGION::foundation-model/$MODEL_ID" },
    { "Sid": "ComprehendSentiment", "Effect": "Allow", "Action": "comprehend:DetectSentiment", "Resource": "*" }
  ]
}
EOF
aws iam create-role --role-name ob-sentiment-role --assume-role-policy-document file://trust-lambda.json \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0317 --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-sentiment-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam put-role-policy --role-name ob-sentiment-role --policy-name ob-sentiment-ai --policy-document file://sentiment-policy.json
sleep 10
rm -f sentiment.zip && (cd src && zip -q ../sentiment.zip app.py)
aws lambda create-function --function-name ob-sentiment --runtime python3.13 --architectures arm64 \
  --handler app.lambda_handler --zip-file fileb://sentiment.zip --role "arn:aws:iam::$ACCOUNT:role/ob-sentiment-role" \
  --memory-size 256 --timeout 15 \
  --environment "Variables={ENGINE=bedrock,BEDROCK_REGION=$BEDROCK_REGION,MODEL_ID=$MODEL_ID}" \
  --tags Project=orbit-bazaar,Lab=0317 --query '[FunctionName,Handler,State]' --output text
aws lambda wait function-active-v2 --function-name ob-sentiment
aws logs create-log-group --log-group-name /aws/lambda/ob-sentiment 2>/dev/null || true
aws logs put-retention-policy --log-group-name /aws/lambda/ob-sentiment --retention-in-days 7
```

Test it directly, with the same event shape API Gateway will send:

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
inv() { aws lambda invoke --function-name ob-sentiment --cli-binary-format raw-in-base64-out \
  --payload "$(python3 -c 'import json, sys; print(json.dumps({"body": json.dumps({"text": sys.argv[1]})}))' "$1")" \
  /tmp/ob-invoke.json --query StatusCode --output text >/dev/null && cat /tmp/ob-invoke.json; }
inv "$(sed -n 1p reviews-test.txt)"; echo
inv "$(sed -n 2p reviews-test.txt)"; echo
inv ""; echo
aws logs tail /aws/lambda/ob-sentiment --since 5m --format short | grep -E '"level"' | tail -3
```

**🔍 Design choices worth explaining in an interview**

| Choice | Why |
|---|---|
| Clients created **outside** the handler | Reused across warm invocations: faster, fewer connections |
| Validate **input** (1–1000 chars) before calling AI | Protects cost and the model; a clear `400` for the caller |
| Validate **output** (JSON, allowed labels) | Never trust raw model text in your API |
| Any engine failure → `503` + one JSON log line | The caller gets a clean answer; the log has the real cause; no stack trace leaks out |
| `bedrock:InvokeModel` on **one model ARN** | The function can't run other (more expensive) models even if the code changed |
| Engine chosen by an **environment variable** | Swap AI providers without changing code or the website |

✅ **Checkpoint:** `syntax OK`; `ob-sentiment app.lambda_handler Pending`; the first invoke prints a body with `"sentiment":
"POSITIVE"` and `"engine": "bedrock"`, the second `NEGATIVE`, the empty one `400 … text must be 1 to 1000 characters`; the log has
two `INFO` lines.

---

## Part B — The API: One Route, CORS for One Website, Throttling  ·  ~15 min

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
cat > cors.json <<EOF
{ "AllowOrigins": ["$SITE_URL"], "AllowMethods": ["POST"], "AllowHeaders": ["content-type"], "MaxAge": 300 }
EOF
FN_ARN=$(aws lambda get-function --function-name ob-sentiment --query Configuration.FunctionArn --output text)
API=$(aws apigatewayv2 create-api --name ob-reviews-api --protocol-type HTTP --cors-configuration file://cors.json \
  --tags Project=orbit-bazaar,Lab=0317 --query ApiId --output text)
INTEG=$(aws apigatewayv2 create-integration --api-id "$API" --integration-type AWS_PROXY --integration-uri "$FN_ARN" \
  --payload-format-version 2.0 --timeout-in-millis 15000 --query IntegrationId --output text)
aws apigatewayv2 create-route --api-id "$API" --route-key 'POST /sentiment' --target "integrations/$INTEG" --query RouteKey --output text
aws apigatewayv2 create-stage --api-id "$API" --stage-name '$default' --auto-deploy \
  --default-route-settings ThrottlingBurstLimit=10,ThrottlingRateLimit=5 --query StageName --output text
aws lambda add-permission --function-name ob-sentiment --statement-id apigw-ob-reviews --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT:$API/*/*/sentiment" --query Statement --output text | cut -c1-60
URL=$(aws apigatewayv2 get-api --api-id "$API" --query ApiEndpoint --output text)
echo "export API=$API URL=$URL" >> env.sh && echo "$URL"
curl -s -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "The lamp looks great but the cable is far too short."}'; echo
curl -s -o /dev/null -w 'empty text: %{http_code}\n' -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": ""}'
curl -s -o /dev/null -w 'GET: %{http_code}\n' "$URL/sentiment"
curl -si -X OPTIONS "$URL/sentiment" -H "Origin: $SITE_URL" -H 'Access-Control-Request-Method: POST' -H 'Access-Control-Request-Headers: content-type' | grep -i '^access-control'
curl -si -X OPTIONS "$URL/sentiment" -H 'Origin: https://evil.example' -H 'Access-Control-Request-Method: POST' | grep -ci '^access-control-allow-origin'
```

**🔍 Why CORS exists**

| Fact | Meaning |
|---|---|
| The page lives at `http://ob-reviews-…s3-website…`, the API at `https://….execute-api…` | Two different **origins** (scheme + host + port) |
| Browsers block a page's JavaScript from reading another origin's response… | …unless that origin says "this page may" with `Access-Control-Allow-Origin` |
| A JSON `POST` triggers a **preflight**: an `OPTIONS` request first | API Gateway answers it from the CORS configuration (no Lambda call) |
| `AllowOrigins: ["<your site>"]`, not `*` | Other websites can't use your API (and your credits) from their visitors' browsers |
| CORS is **browser** protection only | `curl` ignores it: throttling (and authentication, in production) protect the API itself |

✅ **Checkpoint:** `POST /sentiment`, `$default`, your API URL; a `MIXED` (or similar) verdict with a reason; `empty text: 400`;
`GET: 404` (only `POST` exists); the preflight shows `access-control-allow-origin: http://ob-reviews-…` plus methods and headers; the
`evil.example` preflight prints `0`.

---

## Part C — The Website  ·  ~10 min

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
printf 'window.OB_API = "%s/sentiment";\n' "$URL" > site/config.js && cat site/config.js
aws s3api create-bucket --bucket "$SITE" --create-bucket-configuration LocationConstraint="$AWS_REGION" --query Location --output text
aws s3api put-bucket-tagging --bucket "$SITE" --tagging 'TagSet=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0317}]'
aws s3api put-public-access-block --bucket "$SITE" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false
aws s3api put-bucket-policy --bucket "$SITE" --policy "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"PublicReadWebsite\",\"Effect\":\"Allow\",\"Principal\":\"*\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::$SITE/*\"}]}"
aws s3 website "s3://$SITE/" --index-document index.html
aws s3 sync site "s3://$SITE/" --cache-control max-age=60
curl -s "$SITE_URL" | grep -o '<h1>.*</h1>'
curl -s "$SITE_URL/config.js"
echo "Open in your browser: $SITE_URL"
```

Open the page, paste each of these, click **Analyse**:

1. `Loved the Shoe 42, super comfortable and delivered a day early!`
2. `The mug arrived broken and support never replied. Very disappointed.`
3. `Order 4471 was delivered on Tuesday.`

✅ **Checkpoint:** the heading, `window.OB_API = "https://…/sentiment";`, and in the browser 😊 POSITIVE, 😠 NEGATIVE, 😐 NEUTRAL, each
with a short reason and `(engine: bedrock)`. 🎉 That's the whole system working end to end.

---

## Part D — Swap the Engine, and Hear About Errors  ·  ~15 min

> 🎫 **Ticket OB-3172 · from the CTO:** "Show me the Comprehend version too. And if the API starts failing, I want an email."

First the alarm, on the API's server errors:

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC" --query 'Subscriptions[].[Protocol,SubscriptionArn]' --output text
aws cloudwatch put-metric-alarm --alarm-name ob-reviews-5xx --alarm-description "Sentiment API returned server errors" \
  --namespace AWS/ApiGateway --metric-name 5xx --dimensions Name=ApiId,Value="$API" \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching --alarm-actions "$TOPIC" --ok-actions "$TOPIC"
aws cloudwatch describe-alarms --alarm-names ob-reviews-5xx --query 'MetricAlarms[0].[AlarmName,StateValue]' --output text
```

> No email subscription listed? `aws sns subscribe --topic-arn "$TOPIC" --protocol email --notification-endpoint you@example.com`
> and click the confirmation link.

Now switch the engine to Comprehend and send three reviews:

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
aws lambda update-function-configuration --function-name ob-sentiment \
  --environment "Variables={ENGINE=comprehend,BEDROCK_REGION=$BEDROCK_REGION,MODEL_ID=$MODEL_ID}" --query 'Environment.Variables.ENGINE' --output text
aws lambda wait function-updated-v2 --function-name ob-sentiment
curl -s -w '  ← %{http_code}\n' -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "Loved it, will buy again!"}'
curl -s -o /dev/null -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "Terrible, never again."}'
curl -s -o /dev/null -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "It arrived."}'
sleep 15
aws logs tail /aws/lambda/ob-sentiment --since 3m --format short | grep '"engine": "comprehend"' | tail -2
```

**🔍 Two possible results**

| Your account | You see | What happens next |
|---|---|---|
| **Free plan** | `{"error": "sentiment engine unavailable…", "engine": "comprehend"} ← 503`; the log's `ERROR` line holds Comprehend's refusal | The API's 5xx count rises → within ~5 minutes **`ALARM: ob-reviews-5xx`** arrives by email. Your monitoring just caught a real failure |
| Paid plan | `{"sentiment": "POSITIVE", "scores": {…}, "engine": "comprehend"} ← 200` | Same API, another engine, calibrated scores. Test the alarm with `aws cloudwatch set-alarm-state --alarm-name ob-reviews-5xx --state-value ALARM --state-reason test` |

Then switch back to Bedrock:

```bash
source ~/codekerdos/labs/0317/env.sh
aws lambda update-function-configuration --function-name ob-sentiment \
  --environment "Variables={ENGINE=bedrock,BEDROCK_REGION=$BEDROCK_REGION,MODEL_ID=$MODEL_ID}" --query 'Environment.Variables.ENGINE' --output text
aws lambda wait function-updated-v2 --function-name ob-sentiment
curl -s -w '  ← %{http_code}\n' -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "Loved it, will buy again!"}'
until [ "$(aws cloudwatch describe-alarms --alarm-names ob-reviews-5xx --query 'MetricAlarms[0].StateValue' --output text)" != INSUFFICIENT_DATA ]; do sleep 20; done
aws cloudwatch describe-alarms --alarm-names ob-reviews-5xx --query 'MetricAlarms[0].StateValue' --output text
```

✅ **Checkpoint:** `comprehend`, the 503 (Free plan) or 200 (Paid), the log lines, then `bedrock`, a `POSITIVE … (engine: bedrock) ← 200`,
and the alarm's state (`ALARM` on the Free plan, then back to `OK` after a quiet 5 minutes, with a second email).

---

## Part E — Fix-it: "The Page Says Failed to Fetch"  ·  ~10 min

> 🎫 **Incident OB-3173:** "Security asked for HTTPS everywhere, so a teammate changed the API's allowed origin to `https://…`. Now the
> page shows **⚠️ Failed to fetch** for every review, yet `curl` to the API still works fine."

Replay the change:

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
HTTPS_SITE=$(echo "$SITE_URL" | sed 's#^http://#https://#')
aws apigatewayv2 update-api --api-id "$API" --cors-configuration "{\"AllowOrigins\":[\"$HTTPS_SITE\"],\"AllowMethods\":[\"POST\"],\"AllowHeaders\":[\"content-type\"],\"MaxAge\":300}" \
  --query 'CorsConfiguration.AllowOrigins' --output text
curl -s -w '  ← curl: %{http_code}\n' -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "Nice!"}'
```

Now use the page in the browser (force-reload with Ctrl+F5) and open the console (**F12 → Console**).

1. Why does `curl` work while the browser fails? What does the console say?
2. Reproduce the browser's preflight with `curl` (`-X OPTIONS` with `Origin: $SITE_URL`, as in Part B). What's missing in the answer?
   Compare the allowed origin with the page's real origin (`echo $SITE_URL`).
3. Fix it, prove it with the preflight and the page. What would real "HTTPS everywhere" need?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. CORS is enforced **by browsers only**. The console says the request was *blocked by CORS policy: No
   'Access-Control-Allow-Origin' header is present* (on the preflight). `curl` doesn't do CORS, so it still gets `200`.
2. The preflight answer has **no** `access-control-allow-origin` header. The allowed origin is `https://ob-reviews-…`, but the page's
   origin is **`http://`**`ob-reviews-…` (the S3 website endpoint is HTTP only). An origin is scheme + host + port: `http` ≠ `https`,
   so it doesn't match.
3. Allow the page's real origin again:

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
aws apigatewayv2 update-api --api-id "$API" --cors-configuration file://cors.json --query 'CorsConfiguration.AllowOrigins' --output text
curl -si -X OPTIONS "$URL/sentiment" -H "Origin: $SITE_URL" -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type' | grep -i '^access-control-allow-origin'
```

`http://ob-reviews-…` and `access-control-allow-origin: http://ob-reviews-…`; the page works again after a reload. Real HTTPS needs
**CloudFront** in front of the bucket (HTTPS, custom domain), and **then** the allowed origin becomes that `https://` address:
change the origin and the front end together.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0317/incident.md <<'EOF'
Symptom: <what the page showed, what curl showed, and what the browser console said>
Cause:   <the origin mismatch, exactly>
Fix:     <the command, and the proof>
EOF
nano ~/codekerdos/labs/0317/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0317/incident.md <<'EOF'
Symptom: the website showed "Failed to fetch" for every review while curl POST /sentiment still returned 200; the browser console said the request was blocked by CORS policy, no Access-Control-Allow-Origin header
Cause:   the API's CORS AllowOrigins was changed to https://ob-reviews-<account>.s3-website..., but the S3 website endpoint is HTTP only, so the page's origin is http://...; scheme differs, the preflight got no allow-origin header and the browser blocked the response
Fix:     aws apigatewayv2 update-api --cors-configuration file://cors.json (AllowOrigins = the http:// site URL); the preflight returns access-control-allow-origin with the site URL and the page shows verdicts again
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0317/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏠 Homework — Rebuild It, Then Extend It

1. **Rebuild from a blank folder, without looking.** Run the Cleanup, rename your folder (`mv ~/codekerdos/labs/0317
   ~/codekerdos/labs/0317-class`), run Step 0 again, and rebuild Parts A–D from the requirements table. Peek at your class
   version only when stuck for more than 10 minutes, and note where you peeked. Then run `verify.sh`.
2. **Add one extension** (🚀, extra points):

| Extension | Requirement |
|---|---|
| **Batch analysis** | `POST /sentiment/batch` with `{"texts": [...]}` (1–10 reviews) returns `{"results": [{"sentiment", …}, …]}`; `400` for 0 or more than 10 |
| **History in S3** | Every successful analysis is saved as `history/<yyyy-mm-dd>/<request-id>.json` in a **private** bucket `ob-review-history-<account>`; the role may only `s3:PutObject` under `history/` |

<details>
<summary>✅ <b>Click to view</b> — answer: the batch extension (paste into your terminal, after your rebuild)</summary>

It adds a batch branch to the handler (same validation and engine), deploys, and adds the route.

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
grep -q 'def batch' src/app.py || cat >> src/app.py <<'PY'


def batch(event):
    """POST /sentiment/batch  {"texts": [...]} (1-10)  ->  {"results": [...]}"""
    try:
        texts = json.loads(event.get("body") or "{}").get("texts")
    except (ValueError, AttributeError):
        texts = None
    if not isinstance(texts, list) or not 1 <= len(texts) <= 10:
        return reply(400, {"error": "send 1 to 10 reviews as {\"texts\": [...]}"})
    results = []
    for text in texts:
        text = str(text).strip()
        if not 1 <= len(text) <= 1000:
            results.append({"error": "text must be 1 to 1000 characters"})
            continue
        try:
            results.append({**(with_comprehend(text) if ENGINE == "comprehend" else with_bedrock(text)), "engine": ENGINE})
        except Exception as error:
            print(json.dumps({"level": "ERROR", "engine": ENGINE, "error": f"{type(error).__name__}: {error}"[:300]}))
            results.append({"error": "sentiment engine unavailable"})
    return reply(200, {"results": results})


_single = lambda_handler


def lambda_handler(event, context):
    if event.get("rawPath", "").endswith("/batch"):
        return batch(event)
    return _single(event, context)
PY
python3 -m py_compile src/app.py && rm -f sentiment.zip && (cd src && zip -q ../sentiment.zip app.py)
aws lambda update-function-code --function-name ob-sentiment --zip-file fileb://sentiment.zip --query LastUpdateStatus --output text
aws lambda wait function-updated-v2 --function-name ob-sentiment
INTEG=$(aws apigatewayv2 get-integrations --api-id "$API" --query 'Items[0].IntegrationId' --output text)
aws apigatewayv2 create-route --api-id "$API" --route-key 'POST /sentiment/batch' --target "integrations/$INTEG" --query RouteKey --output text
aws lambda add-permission --function-name ob-sentiment --statement-id apigw-ob-reviews-batch --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT:$API/*/*/sentiment/batch" --query Statement --output text | cut -c1-40
sleep 5
curl -s -X POST "$URL/sentiment/batch" -H 'content-type: application/json' -d '{"texts": ["Love it!", "Broken on arrival.", "It came on Monday."]}'; echo
curl -s -o /dev/null -w 'empty batch: %{http_code}\n' -X POST "$URL/sentiment/batch" -H 'content-type: application/json' -d '{"texts": []}'
```

Three results (`POSITIVE`, `NEGATIVE`, `NEUTRAL`) and `empty batch: 400`.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the history extension (paste into your terminal, after your rebuild)</summary>

```bash
source ~/codekerdos/labs/0317/env.sh && cd ~/codekerdos/labs/0317
HIST=ob-review-history-$ACCOUNT
aws s3api create-bucket --bucket "$HIST" --create-bucket-configuration LocationConstraint="$AWS_REGION" --query Location --output text
aws s3api put-bucket-tagging --bucket "$HIST" --tagging 'TagSet=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0317}]'
aws iam put-role-policy --role-name ob-sentiment-role --policy-name ob-sentiment-history --policy-document \
  "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"s3:PutObject\",\"Resource\":\"arn:aws:s3:::$HIST/history/*\"}]}"
grep -q 'HISTORY_BUCKET' src/app.py || python3 - <<'PY'
import pathlib
p = pathlib.Path("src/app.py"); s = p.read_text()
s = s.replace('comprehend = boto3.client("comprehend")',
              'comprehend = boto3.client("comprehend")\ns3 = boto3.client("s3")\nHISTORY_BUCKET = os.environ.get("HISTORY_BUCKET", "")')
s = s.replace('    return reply(200, {**result, "engine": ENGINE})',
              '    if HISTORY_BUCKET:\n'
              '        import datetime\n'
              '        key = f"history/{datetime.date.today():%Y-%m-%d}/{context.aws_request_id}.json"\n'
              '        s3.put_object(Bucket=HISTORY_BUCKET, Key=key, ContentType="application/json",\n'
              '                      Body=json.dumps({"text": text, **result, "engine": ENGINE}))\n'
              '    return reply(200, {**result, "engine": ENGINE})')
p.write_text(s)
PY
python3 -m py_compile src/app.py && rm -f sentiment.zip && (cd src && zip -q ../sentiment.zip app.py)
aws lambda update-function-code --function-name ob-sentiment --zip-file fileb://sentiment.zip --query LastUpdateStatus --output text
aws lambda wait function-updated-v2 --function-name ob-sentiment
aws lambda update-function-configuration --function-name ob-sentiment \
  --environment "Variables={ENGINE=bedrock,BEDROCK_REGION=$BEDROCK_REGION,MODEL_ID=$MODEL_ID,HISTORY_BUCKET=$HIST}" --query 'Environment.Variables.HISTORY_BUCKET' --output text
aws lambda wait function-updated-v2 --function-name ob-sentiment
curl -s -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": "Fast delivery, happy customer."}'; echo
aws s3 ls "s3://$HIST/history/" --recursive | tail -2
```

A verdict, then a `history/<today>/<id>.json` object in the private history bucket. The bucket keeps Block Public Access on; only the
function can write, and only under `history/`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The front end is served by **CloudFront** (HTTPS, custom domain), the API gets a custom domain too, and CORS allows exactly that
  `https://` origin.
- The API is **authenticated** (Cognito or a JWT authorizer), throttled per client (usage plans), and protected by **AWS WAF**.
- Everything is defined in code (AWS SAM or Terraform, Phase 7) and deployed by a pipeline (Phase 5) with a test that posts known reviews
  and checks the verdicts before going live.
- AI costs are watched per request (token counts in logs, a CloudWatch metric), with a budget alarm, and the engine is chosen by
  measured accuracy on a labelled sample of real reviews.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0317
cat > ~/codekerdos/labs/0317/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0317 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0317/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0317; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
S="ob-reviews-$ACCOUNT"; SU="http://$S.s3-website.$AWS_REGION.amazonaws.com"
API=$(a apigatewayv2 get-apis --query "Items[?Name=='ob-reviews-api'].ApiId | [0]")
URL=$(a apigatewayv2 get-api --api-id "$API" --query ApiEndpoint)
F() { a lambda get-function-configuration --function-name ob-sentiment --query "$1"; }
post() { curl -s --max-time 30 -X POST "$URL/sentiment" -H 'content-type: application/json' -d "$1"; }
pre()  { curl -si --max-time 10 -X OPTIONS "$URL/sentiment" -H "Origin: $1" -H 'Access-Control-Request-Method: POST' -H 'Access-Control-Request-Headers: content-type'; }
c_site()     { [ "$(a s3api get-bucket-website --bucket "$S" --query IndexDocument.Suffix)" = index.html ] \
               && a s3api get-bucket-policy --bucket "$S" --query Policy | tr -d ' ' | grep -q "\"Resource\":\"arn:aws:s3:::$S/\*\""; }
c_wired()    { curl -fsS --max-time 10 "$SU/" | grep -q 'id="review"' && curl -fsS --max-time 10 "$SU/config.js" | grep -q "$URL/sentiment"; }
c_fn()       { [ "$(F "join(' ', [Runtime, Handler, Environment.Variables.ENGINE])")" = "python3.13 app.lambda_handler bedrock" ] && [ "$(F Timeout)" -ge 10 ]; }
c_role()     { local p; p=$(aj iam get-role-policy --role-name ob-sentiment-role --policy-name ob-sentiment-ai --query PolicyDocument | tr -d ' \n')
               printf '%s' "$p" | grep -q '"Action":"bedrock:InvokeModel","Resource":"arn:aws:bedrock:[a-z0-9-]*::foundation-model/' \
               && ! printf '%s' "$p" | grep -qE '"Action":"(\*|bedrock:\*|s3:\*)"' \
               && a iam list-attached-role-policies --role-name ob-sentiment-role --query 'AttachedPolicies[].PolicyName' | grep -qx AWSLambdaBasicExecutionRole; }
c_verdicts() { post '{"text": "Absolutely love it, fantastic quality and super fast delivery!"}' | grep -q '"sentiment": "POSITIVE"' \
               && post '{"text": "Terrible. It arrived broken and nobody answers my emails."}' | grep -q '"sentiment": "NEGATIVE"'; }
c_validate() { [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 10 -X POST "$URL/sentiment" -H 'content-type: application/json' -d '{"text": ""}')" = 400 ] \
               && [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 10 -X POST "$URL/sentiment" -H 'content-type: application/json' -d "{\"text\": \"$(printf 'x%.0s' $(seq 1 1001))\"}")" = 400 ]; }
c_cors()     { pre "$SU" | grep -qi "^access-control-allow-origin: $SU" && ! pre https://evil.example | grep -qi '^access-control-allow-origin'; }
c_throttle() { [ "$(a apigatewayv2 get-stage --api-id "$API" --stage-name '$default' --query "DefaultRouteSettings.join(' ', [to_string(ThrottlingBurstLimit), to_string(ThrottlingRateLimit)])")" = "10 5.0" ]; }
c_alarm()    { [ "$(a cloudwatch describe-alarms --alarm-names ob-reviews-5xx --query "MetricAlarms[0].join(' ', [Namespace, MetricName, Dimensions[0].Value])")" = "AWS/ApiGateway 5xx $API" ] \
               && a cloudwatch describe-alarms --alarm-names ob-reviews-5xx --query 'MetricAlarms[0].AlarmActions[0]' | grep -q ':ob-alerts$' \
               && [ "$(a logs describe-log-groups --log-group-name-prefix /aws/lambda/ob-sentiment --query 'logGroups[0].retentionInDays')" = 7 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_ext()      { curl -s --max-time 30 -X POST "$URL/sentiment/batch" -H 'content-type: application/json' -d '{"texts": ["Love it!", "Broken."]}' | grep -q '"results"' \
               || [ "$(a s3api list-objects-v2 --bucket "ob-review-history-$ACCOUNT" --prefix history/ --query 'KeyCount')" -ge 1 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "R1: S3 website with a public-read policy"          "Part C" c_site
check 10 core    "R1: the page loads and points at your API"         "Part C: config.js holds <API URL>/sentiment" c_wired
check 10 core    "R2: ob-sentiment, python3.13, ENGINE=bedrock"       "Part A (and switch back in Part D)" c_fn
check 10 core    "R3: least-privilege role (one model, no wildcards)" "Part A: sentiment-policy.json" c_role
check 15 core    "R2: positive → POSITIVE, negative → NEGATIVE"       "Parts A–B" c_verdicts
check 10 core    "R2: empty and 1001-character texts → 400"           "Part A: input validation" c_validate
check 10 core    "R4: CORS allows your site only"                    "Part B and the Fix-it: cors.json" c_cors
check 5  core    "R5: throttling burst 10, rate 5"                   "Part B: create-stage --default-route-settings" c_throttle
check 5  core    "R6: 5xx alarm → ob-alerts, 7-day log retention"    "Parts A and D" c_alarm
check 15 core    "incident.md has Symptom, Cause and Fix"            "Part E: fill in all three lines" c_incident
check 10 stretch "Extension: batch route or S3 history works"        "Homework, step 2" c_ext
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0317/verify.sh.tmp ~/codekerdos/labs/0317/verify.sh && chmod +x ~/codekerdos/labs/0317/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0317/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0317/verify.sh
```

| Check | Points |
|---|---|
| Website and wiring (R1) | 20 |
| Function, role, behaviour (R2, R3) | 45 |
| API protection and monitoring (R4–R6) | 20 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the extension is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0317/verify-result.txt` (from your **homework rebuild**)
2. `src/app.py`, `sentiment-policy.json`, `cors.json` and `incident.md` from `~/codekerdos/labs/0317`
3. Two screenshots: the page showing a verdict (address bar visible), and the **ALARM: ob-reviews-5xx** email (hide your address)
4. Three lines in your submission: where you peeked during the rebuild, which extension you built, and one thing you'd change before
   real customers use it

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| Every verdict is `503` with `engine: bedrock` | Bedrock refused: Region, model access or daily quota | `aws logs tail /aws/lambda/ob-sentiment --since 10m` shows the real error; lab 0316's Troubleshooting |
| `AccessDeniedException … bedrock:InvokeModel` in the log | The policy's model ARN doesn't match `BEDROCK_REGION` / `MODEL_ID` | Recreate `sentiment-policy.json` after `source env.sh`; `put-role-policy` again |
| `Task timed out after 3.00 seconds` | Default timeout (you skipped `--timeout 15`) | `aws lambda update-function-configuration --function-name ob-sentiment --timeout 15` |
| Page: *Failed to fetch* | CORS origin mismatch (Part E) or a wrong URL in `config.js` | Preflight with `curl -X OPTIONS`; `curl $SITE_URL/config.js` |
| Page: `HTTP 404` / `Not Found` | `config.js` lacks `/sentiment`, or the route isn't `POST /sentiment` | `cat site/config.js`; `aws apigatewayv2 get-routes --api-id $API` |
| Page still shows the old `config.js` | Browser cache (`max-age=60`) | Wait a minute, Ctrl+F5 |
| `429 Too Many Requests` | Throttling (by design) | Slow down; it's protecting your credits |
| No alarm email | `ob-alerts` has no confirmed subscription | Part D's `sns subscribe` note |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh` (and before your homework rebuild, which starts from nothing):

```bash
source ~/codekerdos/labs/0317/env.sh
aws apigatewayv2 delete-api --api-id "$API"
aws lambda delete-function --function-name ob-sentiment
aws logs delete-log-group --log-group-name /aws/lambda/ob-sentiment
aws cloudwatch delete-alarms --alarm-names ob-reviews-5xx
aws s3 rb "s3://$SITE" --force
aws s3 rb "s3://ob-review-history-$ACCOUNT" --force 2>/dev/null
aws iam delete-role-policy --role-name ob-sentiment-role --policy-name ob-sentiment-ai
aws iam delete-role-policy --role-name ob-sentiment-role --policy-name ob-sentiment-history 2>/dev/null
aws iam detach-role-policy --role-name ob-sentiment-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name ob-sentiment-role
aws lambda list-functions --query "length(Functions[?FunctionName=='ob-sentiment'])"
```

The last line prints `0`. The SNS topic `ob-alerts` and your budgets stay. At the very end of Phase 3, run lab 0314's
`waste-finder.sh` once more: it should print `CLEAN`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A serverless web app = **S3 website** (front end) + **HTTP API** (front door) + **Lambda** (logic) + a managed service (AI) +
  **CloudWatch/SNS** (eyes and ears). No servers, pennies of cost.
- Validate input before the expensive call; validate AI output before returning it; fail with a clean `503` and a log line.
- Least privilege for functions: one model ARN, one action, no wildcards.
- **CORS** is browser-enforced: allow exactly your site's origin (scheme + host + port). `curl` working proves nothing about CORS.
- Throttling and alarms protect the API and your credits; an environment variable can swap the AI engine.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Configuring CORS for an HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) · [Comprehend DetectSentiment](https://docs.aws.amazon.com/comprehend/latest/APIReference/API_DetectSentiment.html)
- [Lambda best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [HTTP API metrics](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-metrics.html)
- [Cross-Origin Resource Sharing (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** the 📝 [Phase 3 assignment: design a two-tier AWS architecture](assignment-phase-3-two-tier-architecture.md), then Phase 4 — Git & Source Control.

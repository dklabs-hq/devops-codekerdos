# 0316 — AI Insight: AWS AI Services (Comprehend, Rekognition, Polly, Bedrock)

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 17 · Serverless & AI Insight | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟡 Credits: a few images, a few hundred characters of speech and a few thousand tokens ≈ US$0.01 | Amazon Comprehend, Amazon Rekognition, Amazon Polly, Amazon Bedrock (Amazon Nova Micro), AWS CLI, Bash, Python |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

AWS offers AI in two shapes. **AI services** are ready-made models behind one API call each: send text, get sentiment;
send a photo, get labels; send text, get speech. **Amazon Bedrock** gives you **foundation models** (large language
models): you describe the task in a prompt, and the same model can classify, summarise, write or answer. Today you try
four of them on Orbit Bazaar's real problems, compare them, and learn the habit that matters most with AI: **check the
output before you trust it**.

| Service | Input → output | Orbit Bazaar use | Pricing model |
|---|---|---|---|
| **Comprehend** | Text → sentiment, key phrases, entities, language, PII | Is this review happy or angry? | Per 100 characters |
| **Rekognition** | Image/video → labels, text, faces, unsafe content | Tag product photos sellers upload; block unsafe images | Per image |
| **Polly** | Text → natural speech (MP3) | "Your order has shipped" voice updates in Indian English | Per character |
| **Bedrock** | Prompt → generated text (many models) | Classify reviews, write product descriptions, a support helper | Per token (input + output) |
| Transcribe, Translate, Textract | Speech → text, text → text, documents → data | Call centre, multilingual shop, invoices | Per minute / character / page |

> 💡 **Analogy:** AI services are **specialist tools** (a thermometer, a camera, a loudspeaker): one job, very good at it,
> predictable. A foundation model is a **smart intern**: give clear instructions and it does almost anything, but you
> check its work, because sometimes it's confidently wrong.

![AWS AI services for Orbit Bazaar: reviews go to Comprehend or to Bedrock (Nova Micro, called in us-east-1) for sentiment; a product photo goes to Rekognition for labels; an order update goes to Polly and comes back as an MP3; every answer is checked before it's used](images/0316-ai-services.svg)

### 💳 Your Free plan and these services

| Service | On the Free plan |
|---|---|
| Rekognition, Polly, Bedrock | ✅ Paid from your credits (fractions of a cent today) |
| **Comprehend** | Its free trial is for **Paid** plan accounts. On the Free plan your call may be **refused**: that's an expected result today, and you'll record it. Mini Project 2 therefore uses **Bedrock** by default, with a Comprehend switch for Paid accounts |
| Bedrock models | Each model is available in **some** Regions only. **Amazon Nova Micro** runs in `us-east-1`, so you call Bedrock there (the Fix-it shows why) |

### Your scenario

> 🎫 **Ticket OB-3161 · from the product manager:** "Everyone says 'add AI'. Try AWS's AI on **our** data: review sentiment,
> photo tags, spoken order updates, and a generative model. Tell me what works, what it costs, and what you'd use."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Call Comprehend, Rekognition, Polly and Bedrock from the CLI and read their answers
- Write a prompt that makes a foundation model return **machine-readable JSON**, and validate it
- Compare a purpose-built AI service with a foundation model for the same task
- Explain model Region availability, data residency and per-token pricing
- Diagnose a Bedrock call that fails because of the Region

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0301](../session-09-cloud-iam/0301-secure-aws-account.md) | Signed in as `ob-admin` (AdministratorAccess covers every service here) |
| One **photo of an object** you own (a shoe, mug, lamp, bag…), JPEG or PNG, under 5 MB | No people's faces, no ID cards, no screens with personal data |
| [AI guidelines](../../ai-guidelines.md) | Never send personal or customer data to any AI service you haven't been told to use |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0316
cat > ~/codekerdos/labs/0316/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0316 — Start here. Writes env.sh, six customer reviews, and the comparison sheet. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0316"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
export BEDROCK_REGION=us-east-1 MODEL=amazon.nova-micro-v1:0
EOF
cat > reviews.txt <<'EOF'
Loved the Shoe 42, super comfortable and delivered a day early!
The mug arrived broken and support never replied. Very disappointed.
The lamp looks great but the cable is far too short.
Order 4471 was delivered on Tuesday.
Worst shopping experience ever, I want a refund right now.
Bahut accha product, quality ekdum mast hai!
EOF
cat > ai-compare.md <<'EOF'
# AWS AI services — what I found

Comprehend (sentiment):        <what happened, and what it would cost>
Rekognition (product photo):   <top labels, and whether they're right>
Polly (order update):          <voice, engine, how it sounds>
Bedrock (Nova Micro):          <how well it classified the six reviews, and what you had to do to get clean JSON>
For review sentiment I'd use:  <Comprehend or Bedrock, and why>
EOF
ok "env.sh, reviews.txt (6 reviews), ai-compare.md"
echo "READY — run: source ~/codekerdos/labs/0316/env.sh"
START_SH
mv ~/codekerdos/labs/0316/start-lab.sh.tmp ~/codekerdos/labs/0316/start-lab.sh && chmod +x ~/codekerdos/labs/0316/start-lab.sh && ~/codekerdos/labs/0316/start-lab.sh
```

</details>

✅ **Checkpoint:** `env.sh, reviews.txt (6 reviews), ai-compare.md` and `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0316/env.sh`.

---

### ⭐ Step 1 — Comprehend: Sentiment From a Purpose-Built Model

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
aws comprehend detect-sentiment --language-code en --text "$(sed -n 1p reviews.txt)" \
  > comprehend-result.json 2> comprehend-error.txt && echo "Comprehend answered" || echo "Comprehend refused the call"
cat comprehend-result.json comprehend-error.txt
aws comprehend detect-dominant-language --text "$(sed -n 6p reviews.txt)" --query 'Languages[0]' 2>&1 | tail -3
```

**🔍 Two possible results, both fine today**

| You see | Meaning |
|---|---|
| `"Sentiment": "POSITIVE"` with `SentimentScore` (Positive 0.99…) | Comprehend works on your account (Paid plan, or the service is open to Free plan accounts) |
| An error naming your plan, a subscription, or access | Comprehend isn't available on your Free plan. Nothing is wrong with your command; Mini Project 2 has a switch for this |

Comprehend is **deterministic** for the same text, needs no prompt, returns calibrated scores for all four classes
(`POSITIVE`, `NEGATIVE`, `NEUTRAL`, `MIXED`), and costs per 100 characters.

✅ **Checkpoint:** either a sentiment with scores, or an error message saved in `comprehend-error.txt`. Write which one in the
first line of `ai-compare.md`.

---

### ⭐ Step 2 — Rekognition: What's in the Product Photo?

Copy your photo into the lab folder as `product.jpg` (WSL: Windows files are under `/mnt/c/Users/<you>/…`):

```bash
cp /mnt/c/Users/<you>/Pictures/<your-photo>.jpg ~/codekerdos/labs/0316/product.jpg
```

> 🍎 **Mac:** `cp ~/Pictures/<your-photo>.jpg ~/codekerdos/labs/0316/product.jpg` (convert HEIC to JPEG first in Preview).

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
ls -l product.jpg && file product.jpg
aws rekognition detect-labels --image-bytes fileb://product.jpg --max-labels 8 --min-confidence 70 > rekognition-labels.json
python3 -c "import json; [print(f\"{l['Name']:20} {l['Confidence']:.1f}%\") for l in json.load(open('rekognition-labels.json'))['Labels']]"
aws rekognition detect-moderation-labels --image-bytes fileb://product.jpg --query 'length(ModerationLabels)'
```

**🔍 Reading it:** each label has a **confidence** (how sure the model is), and often parents (`Shoe` → `Footwear` →
`Clothing`) and bounding boxes. `detect-moderation-labels` returning `0` means nothing unsafe was found: a marketplace runs
this on every seller upload before a human ever sees it.

✅ **Checkpoint:** a `JPEG image data` line, up to 8 labels with confidences (the object you photographed near the top), and `0`.

---

### ⭐ Step 3 — Polly: An Order Update You Can Hear

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
aws polly describe-voices --language-code en-IN --query 'Voices[].[Id,Gender,join(`,`, SupportedEngines)]' --output text
aws polly synthesize-speech --engine neural --voice-id Kajal --language-code en-IN --output-format mp3 \
  --text "Namaste! Your Orbit Bazaar order 4471 has shipped and will reach you on Thursday." order-update.mp3 \
  --query 'RequestCharacters' --output text \
  || aws polly synthesize-speech --engine standard --voice-id Aditi --language-code en-IN --output-format mp3 \
       --text "Namaste! Your Orbit Bazaar order 4471 has shipped and will reach you on Thursday." order-update.mp3 \
       --query 'RequestCharacters' --output text
ls -l order-update.mp3 && file order-update.mp3
cp order-update.mp3 /mnt/c/Users/<you>/Downloads/ 2>/dev/null || echo "Mac/Linux: open order-update.mp3 from the lab folder"
```

**🔍 What happened:** Polly turned 81 characters into speech with **Kajal**, a neural Indian-English voice (if your Region
didn't offer the neural engine, the second command used the standard voice **Aditi**). Neural voices sound more natural and
cost more per character than standard ones. Play the MP3 from your Downloads folder.

✅ **Checkpoint:** a list of `en-IN` voices, a character count, and `order-update.mp3` of a few tens of KB recognised as
`Audio file … MPEG` (or `MPEG ADTS, layer III`).

---

### ⭐ Step 4 — Bedrock: One Model, Any Task, Clean JSON

First, one call to see the raw answer:

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
aws bedrock-runtime converse --region "$BEDROCK_REGION" --model-id "$MODEL" \
  --messages '[{"role":"user","content":[{"text":"In one sentence: what is Amazon Bedrock?"}]}]' \
  --inference-config '{"maxTokens":80,"temperature":0}' \
  --query '[output.message.content[0].text, usage.inputTokens, usage.outputTokens]' --output text
```

Now a script that classifies all six reviews and **checks** every answer. Create it:

<details>
<summary>👉 <b>Click to view</b> — create <code>classify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > ~/codekerdos/labs/0316/classify.sh.tmp <<'CLASSIFY_SH'
#!/usr/bin/env bash
# classify.sh <reviews-file> — asks a Bedrock model for the sentiment of each line and VALIDATES the answer.
# Output: one JSON object per review on stdout:  {"review": n, "sentiment": "...", "reason": "..."}
# Exit:   0 all answers valid · 1 at least one invalid answer · 2 usage
set -uo pipefail
FILE=${1:-}; [ -f "$FILE" ] || { echo "Usage: $(basename "$0") <reviews-file>" >&2; exit 2; }
REGION=${BEDROCK_REGION:-us-east-1}; MODEL=${MODEL:-amazon.nova-micro-v1:0}
SYSTEM='You classify customer reviews for an online shop. Reply with ONLY one JSON object, no other text:
{"sentiment": "POSITIVE" or "NEGATIVE" or "NEUTRAL" or "MIXED", "reason": "<at most 8 words>"}'
N=0; BAD=0
while IFS= read -r REVIEW || [ -n "$REVIEW" ]; do
  [ -n "$REVIEW" ] || continue
  N=$((N + 1))
  MSG=$(python3 -c 'import json, sys; print(json.dumps([{"role": "user", "content": [{"text": sys.argv[1]}]}]))' "$REVIEW")
  SYS=$(python3 -c 'import json, sys; print(json.dumps([{"text": sys.argv[1]}]))' "$SYSTEM")
  RAW=$(aws bedrock-runtime converse --region "$REGION" --model-id "$MODEL" --system "$SYS" --messages "$MSG" \
        --inference-config '{"maxTokens":60,"temperature":0}' --query 'output.message.content[0].text' --output text 2>&1)
  # Validate: extract the JSON object, check the sentiment is one of the four allowed values.
  if ! python3 -c '
import json, sys
raw, n = sys.argv[1], int(sys.argv[2])
obj = json.loads(raw[raw.index("{"):raw.rindex("}") + 1])
assert obj["sentiment"] in ("POSITIVE", "NEGATIVE", "NEUTRAL", "MIXED")
print(json.dumps({"review": n, "sentiment": obj["sentiment"], "reason": str(obj.get("reason", ""))[:80]}))
' "$RAW" "$N" 2>/dev/null; then
    BAD=$((BAD + 1)); echo "review $N: INVALID answer: $(printf '%s' "$RAW" | head -c 200)" >&2
  fi
done < "$FILE"
echo "classified $N reviews, $BAD invalid" >&2
[ "$BAD" -eq 0 ]
CLASSIFY_SH
mv ~/codekerdos/labs/0316/classify.sh.tmp ~/codekerdos/labs/0316/classify.sh && chmod +x ~/codekerdos/labs/0316/classify.sh
echo "✔ classify.sh created"
```

</details>

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
./classify.sh reviews.txt | tee sentiment-bedrock.jsonl; echo "exit: ${PIPESTATUS[0]}"
```

**🔍 Prompting for machines, not people**

| Technique | Why |
|---|---|
| A **system** prompt with the exact JSON shape and the four allowed values | The model's answer becomes data a program can use |
| `temperature: 0` | The most likely answer every time: repeatable results |
| `maxTokens: 60` | Short answers are cheaper and faster; you pay per **token** (≈ ¾ of a word) in and out |
| **Validate** every answer (`json.loads`, allowed values) | Models sometimes add text, code fences or a new label. Never pass raw model output to your app |
| `while IFS= read -r … done < file` | Phase 2's safe line-by-line loop |

✅ **Checkpoint:** the one-sentence answer with token counts (around 15 in, 30 out); then six JSON lines: review 1 `POSITIVE`,
2 `NEGATIVE`, 3 `MIXED`, 4 `NEUTRAL`, 5 `NEGATIVE`, 6 `POSITIVE` (the Hinglish one), `classified 6 reviews, 0 invalid`,
`exit: 0`. Fill in the rest of `ai-compare.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: a completed <code>ai-compare.md</code> (adjust the Rekognition and Comprehend lines to what <b>you</b> saw)</summary>

```bash
cd ~/codekerdos/labs/0316
LABELS=$(python3 -c "import json; print(', '.join(l['Name'] for l in json.load(open('rekognition-labels.json'))['Labels'][:3]))")
if grep -q '"Sentiment"' comprehend-result.json 2>/dev/null; then CMP="answered $(python3 -c "import json; print(json.load(open('comprehend-result.json'))['Sentiment'])") with scores for all four classes; billed per 100 characters"
else CMP="refused on my Free plan (error saved in comprehend-error.txt); on a Paid plan it would cost about USD 0.0001 per 100 characters"; fi
cat > ai-compare.md <<EOF
# AWS AI services — what I found

Comprehend (sentiment):        $CMP
Rekognition (product photo):   top labels $LABELS, confidences above 90%, no moderation labels; correct for my photo
Polly (order update):          Kajal, neural engine, en-IN; clear and natural, about 80 characters
Bedrock (Nova Micro):          6 of 6 reviews classified as expected, including the Hinglish one; needed a strict JSON system prompt, temperature 0 and validation
For review sentiment I'd use:  Comprehend when available (no prompt, deterministic, calibrated scores); Bedrock where Comprehend isn't, or when we also want a reason or other languages, always with validation
EOF
cat ai-compare.md
```

</details>

---

### 🚀 Step 5 — Chain Two Services: a Product Description From a Photo  ·  *stretch*

> 🎫 **Ticket OB-3162 · from marketing:** "Sellers upload a photo; we want a first draft of the description automatically."

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
LABELS=$(python3 -c "import json; print(', '.join(l['Name'] for l in json.load(open('rekognition-labels.json'))['Labels']))")
PROMPT="Write a two-sentence product description for an Indian online shop. The photo shows: $LABELS. Do not invent brand names or prices."
MSG=$(python3 -c 'import json, sys; print(json.dumps([{"role": "user", "content": [{"text": sys.argv[1]}]}]))' "$PROMPT")
aws bedrock-runtime converse --region "$BEDROCK_REGION" --model-id "$MODEL" --messages "$MSG" \
  --inference-config '{"maxTokens":120,"temperature":0.5}' --query 'output.message.content[0].text' --output text | tee description.txt
```

✅ **Checkpoint:** `description.txt` has two sentences that use your labels. A human still approves it before it goes live.

---

## 🧪 Fix-it: "Bedrock Doesn't Work in Mumbai"  ·  ~10 min

> 🎫 **Incident OB-3163:** "A teammate ran `classify.sh` with `BEDROCK_REGION=ap-south-1` ('everything we have is in Mumbai').
> Every review comes back INVALID."

Replay it, keeping the evidence:

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
BEDROCK_REGION=ap-south-1 ./classify.sh reviews.txt 2>&1 | tail -3 | tee bedrock-fixit.txt
aws bedrock-runtime converse --region ap-south-1 --model-id "$MODEL" \
  --messages '[{"role":"user","content":[{"text":"hello"}]}]' 2>&1 | tail -1 | tee -a bedrock-fixit.txt
```

1. Read the error. Is it a permission problem, a quota, or something about the model and the Region?
2. Which Regions can run `amazon.nova-micro-v1:0` directly? Ask Bedrock:
   `aws bedrock list-foundation-models --region us-east-1 --by-provider Amazon --query "modelSummaries[?modelId=='amazon.nova-micro-v1:0'].[modelId,inferenceTypesSupported]" --output text`,
   then the same with `--region ap-south-1`.
3. Fix the run, and decide: is it OK to send these reviews to a model in the US?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. A `ValidationException`: the model ID is **invalid here**, or *on-demand throughput isn't supported* for it in this Region
   (it would need a cross-Region **inference profile**, which the Free plan may not allow). It's not IAM (that would be
   `AccessDeniedException`) and not a quota (`ThrottlingException`).
2. In `us-east-1` the model lists `ON_DEMAND`: callable directly. In `ap-south-1` it isn't offered on demand (empty, or only
   through a profile). **Each Bedrock model is available in specific Regions**; check before you build.
3. Call Bedrock in a Region that runs the model on demand, which is what `env.sh` sets:

```bash
source ~/codekerdos/labs/0316/env.sh && cd ~/codekerdos/labs/0316
echo "BEDROCK_REGION=$BEDROCK_REGION"
./classify.sh reviews.txt 2>&1 | tail -2 | tee -a bedrock-fixit.txt
```

`BEDROCK_REGION=us-east-1`, then a JSON line and `classified 6 reviews, 0 invalid`. Data residency: public product reviews
with no names are fine to process in the US. Personal data (names, phone numbers, addresses) or data a law says must stay in
India would need a model available **in** an Indian Region, or no LLM at all: the AI guidelines rule.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0316/incident.md <<'EOF'
Symptom: <what classify.sh and Bedrock returned>
Cause:   <why the call failed in ap-south-1>
Fix:     <what you changed, the proof, and the data-residency decision>
EOF
nano ~/codekerdos/labs/0316/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0316/incident.md <<'EOF'
Symptom: classify.sh with BEDROCK_REGION=ap-south-1 marked every review INVALID; Bedrock returned a ValidationException for amazon.nova-micro-v1:0
Cause:   Nova Micro isn't offered on demand in ap-south-1 (only through a cross-Region inference profile); Bedrock models are available in specific Regions, and us-east-1 runs it on demand
Fix:     ran classify.sh with BEDROCK_REGION=us-east-1 (as env.sh sets): 6 reviews classified, 0 invalid; public reviews without personal data may be processed in the US, personal data may not
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0316/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- AI calls sit behind your own API (Lambda + API Gateway, as in Mini Project 2) so you can validate, log, cache, rate-limit
  and swap models without touching the apps.
- Every model output is **validated** (schema, allowed values) and risky outputs go to a human; Bedrock **Guardrails** filter
  harmful content and personal data.
- Teams pick the **smallest model that passes their tests** (cost and speed), measured on a labelled set of real examples,
  and watch token usage in CloudWatch.
- Data classification decides what may go to which service and Region; contracts and DPAs are checked before any customer
  data is sent.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0316
cat > ~/codekerdos/labs/0316/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0316 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0316/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0316; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
S="$DIR/sentiment-bedrock.jsonl"
sentiment() { python3 -c "import json,sys; d={json.loads(l)['review']: json.loads(l)['sentiment'] for l in open('$S') if l.strip()}; print(d.get($1, ''))" 2>/dev/null; }
c_comprehend(){ grep -q '"Sentiment"' "$DIR/comprehend-result.json" 2>/dev/null || grep -qiE 'error|exception|denied|subscri' "$DIR/comprehend-error.txt" 2>/dev/null; }
c_rekog()    { python3 -c "import json; assert len(json.load(open('$DIR/rekognition-labels.json'))['Labels']) >= 1"; }
c_polly()    { [ "$(wc -c < "$DIR/order-update.mp3" | tr -d ' ')" -gt 1000 ] && file "$DIR/order-update.mp3" | grep -qiE 'audio|mpeg'; }
c_bedrock()  { [ "$(python3 -c "import json; print(sum(1 for l in open('$S') if l.strip() and json.loads(l)['sentiment'] in ('POSITIVE','NEGATIVE','NEUTRAL','MIXED')))")" -eq 6 ] \
               && [ "$(sentiment 1)" = POSITIVE ] && [ "$(sentiment 2)" = NEGATIVE ] && [ "$(sentiment 5)" = NEGATIVE ]; }
c_script()   { [ -x "$DIR/classify.sh" ] && bash -n "$DIR/classify.sh" && grep -q 'json.loads' "$DIR/classify.sh"; }
c_compare()  { filled "$DIR/ai-compare.md" && [ "$(grep -cE '^[A-Za-z ()-]+:[[:space:]]+[^[:space:]]' "$DIR/ai-compare.md")" -ge 5 ]; }
c_fixit()    { grep -q 'ValidationException' "$DIR/bedrock-fixit.txt" && grep -q 'classified 6 reviews, 0 invalid' "$DIR/bedrock-fixit.txt"; }
c_incident() { incident "$DIR/incident.md"; }
c_desc()     { [ "$(wc -w < "$DIR/description.txt" | tr -d ' ')" -ge 10 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Comprehend: a result or the plan's error recorded" "Step 1" c_comprehend
check 15 core    "rekognition-labels.json has labels"               "Step 2: your own product.jpg" c_rekog
check 15 core    "order-update.mp3 is real audio"                   "Step 3" c_polly
check 20 core    "Bedrock: 6 valid sentiments, the clear ones right" "Step 4: classify.sh" c_bedrock
check 5  core    "classify.sh validates model output"               "Step 4" c_script
check 10 core    "ai-compare.md: five lines, no <blanks>"           "Step 4: the answer block" c_compare
check 10 core    "bedrock-fixit.txt: the error, then the fix"       "Fix-it" c_fixit
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "description.txt: a generated description"         "Step 5" c_desc
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0316/verify.sh.tmp ~/codekerdos/labs/0316/verify.sh && chmod +x ~/codekerdos/labs/0316/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0316/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0316/verify.sh
```

| Check | Points |
|---|---|
| Comprehend, Rekognition, Polly | 40 |
| Bedrock classification with validation | 25 |
| `ai-compare.md` | 10 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0316/verify-result.txt`
2. `sentiment-bedrock.jsonl`, `ai-compare.md`, `incident.md` and `order-update.mp3` from `~/codekerdos/labs/0316`
   (not your photo, unless you're happy to share it)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| Rekognition: `InvalidImageFormatException` | Not a JPEG/PNG (HEIC, WebP) or bigger than 5 MB | Convert to JPEG; resize |
| Polly: `EngineNotSupportedException` | The neural engine isn't offered for that voice or Region | The block falls back to the standard voice Aditi |
| Bedrock: `ThrottlingException … Too many tokens per day` | New accounts start with low daily Bedrock quotas | Wait (it resets daily) or try again later; keep `maxTokens` small |
| Bedrock: `AccessDeniedException … model` | Model access not granted, or a Marketplace model (e.g. Anthropic) needing its one-time form | Use `amazon.nova-micro-v1:0` (no form needed) |
| `classify.sh` says INVALID for one review | The model added text around the JSON or used another label | That's what validation is for; run it again (temperature 0 makes it rare) |
| `cp: cannot stat '/mnt/c/Users/<you>/…'` | Placeholder not replaced | Use your Windows user name and file name |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

These services keep nothing in your account: there's nothing to delete in AWS. Remove your photo from the lab folder if it's
personal:

```bash
rm -f ~/codekerdos/labs/0316/product.jpg
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **AI services** = one job, one API call, predictable (Comprehend text, Rekognition images, Polly speech, Transcribe, Translate,
  Textract). **Bedrock** = foundation models driven by prompts, flexible, priced per token.
- For machines, prompt for **strict JSON** with allowed values, `temperature 0`, small `maxTokens`, and **validate** every answer.
- Models live in **specific Regions**; check availability, and decide whether the data may leave your country.
- Free plan: Rekognition, Polly and Bedrock use credits; Comprehend's trial needs the Paid plan.
- AI drafts, checks decide: confidence scores, moderation, validation and a human for risky outputs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Bedrock **Knowledge Bases** (RAG over your documents), **Agents** and **Guardrails**
- Fine-tuning and Amazon **SageMaker** for training your own models
- Custom Comprehend classifiers and Rekognition Custom Labels
- Transcribe, Translate and Textract hands-on
- Cross-Region inference profiles and provisioned throughput

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Amazon Comprehend: sentiment](https://docs.aws.amazon.com/comprehend/latest/dg/how-sentiment.html)
- [Amazon Rekognition: detecting labels](https://docs.aws.amazon.com/rekognition/latest/dg/labels.html)
- [Amazon Polly voices](https://docs.aws.amazon.com/polly/latest/dg/available-voices.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) · [Model support by Region](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 18 — [0317 — Mini Project 2: Review Sentiment for Orbit Bazaar](../session-18-mini-project-2/0317-mini-project-2-sentiment-site.md)

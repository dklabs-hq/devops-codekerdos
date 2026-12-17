# 0030 — Run AI Models Locally with Docker Model Runner

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 17 · AI Models with Docker | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Free (runs on your laptop, no API key) | Docker Engine 29, `docker-model-plugin`, `ai/smollm2`, `curl`, `jq`, `alpine:3.24` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Every team now wants "an AI feature". The usual first step is a cloud API key, and with it come three
questions nobody likes: *Where does our data go? What will it cost? What happens when the API is down?*

**Docker Model Runner** (DMR) is Docker's own tool for running AI models **locally**, with the workflow you
already know:

| You know this from images | Docker Model Runner |
|---|---|
| `docker pull nginx:1.30-alpine` | `docker model pull ai/smollm2:360M-Q4_K_M` |
| `docker images` · `docker rmi` | `docker model list` · `docker model rm` |
| `docker run …` | `docker model run MODEL "prompt"` |
| Tags and registries (Docker Hub, ECR) | Models are **OCI artifacts** in the same registries |
| A container serves HTTP on a port | The runner serves an **OpenAI-compatible API** on port **12434** |

On Docker Engine, DMR runs inside a container of its own and uses **llama.cpp**, which works on a normal CPU:
no GPU needed. Apps call it with the same request shape as OpenAI's API, so switching between a local model
and a cloud one is a **base URL change**, not a rewrite.

![Docker Model Runner: models pulled from the ai namespace on Docker Hub into a runner container with llama.cpp, serving an OpenAI-compatible API on port 12434; the host uses localhost, containers use model-runner.docker.internal or the bridge gateway](images/0030-model-runner.svg)

> 🤖 **Small models are fast, cheap and wrong surprisingly often.** In this lab you'll measure that, not
> just read it. That habit (measure, then trust) is the point of the whole session.

### Your scenario

> 🎫 **Ticket OB-1701 · from the product manager:** "We want AI-written product descriptions. Legal says
> **no product or customer data may go to an external AI service** until the contract is signed. Can we run
> a model ourselves? I need: does it work on our laptops, how fast is it, which size should we use, and can
> our containers call it?"

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Docker Model Runner on Docker Engine in WSL and check that the runner is up
- Pull a **pinned** model, and read its size, quantization and disk usage
- Ask questions from the CLI and through the OpenAI-compatible REST API
- Compare two model sizes on speed and quality, and make an evidence-based choice
- Fix a container that can't reach the model ("localhost isn't the host")

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Sessions 1–7 done | Docker Engine from Docker's apt repository (lab [0001](../../level-1-beginner/session-01-install-first-commands/0001-install-docker-engine-wsl2.md)) |
| **Memory:** WSL has at least 6 GB | `free -h` → `total` under `Mem:` is 6 GB or more |
| **Disk:** 2 GB free | `df -h ~` |
| `jq` and `curl` | `jq --version && curl --version` (if missing: `sudo apt-get install -y jq curl`) |
| Internet for the first model pull | About 360 MB in total for both models |

> 💡 If `free -h` shows less than 6 GB, raise the WSL limit: in Windows, edit `%UserProfile%\.wslconfig`,
> set `memory=8GB` under `[wsl2]`, then run `wsl --shutdown` in PowerShell and reopen Ubuntu (lab 0000).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

```bash
mkdir -p ~/codekerdos/labs/0030 && cd ~/codekerdos/labs/0030
```

### ⭐ Step 1 — Install Docker Model Runner

DMR is a Docker CLI plugin in the same apt repository you used to install Docker Engine:

```bash
sudo apt-get update
sudo apt-get install -y docker-model-plugin
docker model version
docker model status
```

🔍 On Docker Engine, the first `docker model` command starts the **runner** for you: a container that holds
the inference engine (llama.cpp) and the API server. Find it:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}' | grep -i model
curl -s http://localhost:12434/engines/v1/models | jq
```

✅ **Checkpoint:** `docker model version` prints a version; `docker model status` says the runner is running;
`docker ps` shows a model-runner container; the `curl` returns JSON with `"object": "list"` (the list is empty
until you pull a model).

> If `docker model status` says the runner isn't running, start it with `docker model install-runner`.

---

### ⭐ Step 2 — Pull a Pinned Model and Read Its Label

```bash
docker model pull ai/smollm2:360M-Q4_K_M
docker model list
docker model df
docker model inspect ai/smollm2:360M-Q4_K_M | head -30
```

🔍 Read the tag like an engineer:

| Part | Means | Why you care |
|---|---|---|
| `ai/smollm2` | A small open model family, published by Docker in the `ai/` namespace | Small = runs on a laptop CPU |
| `360M` | 360 million **parameters** (the model's learned numbers) | More parameters: usually better answers, slower, more RAM |
| `Q4_K_M` | **Quantized** to about 4 bits per parameter | About 4× smaller and faster than full precision, a little less accurate |

The same rule as images applies: `ai/smollm2` alone means `latest`, which can change under you. **Pin the
tag** in anything you ship.

✅ **Checkpoint:** `docker model list` shows `ai/smollm2:360M-Q4_K_M` at roughly 250–260 MB.

---

### ⭐ Step 3 — The First Answer, from the CLI

```bash
time docker model run ai/smollm2:360M-Q4_K_M "In one sentence, what is a Docker container?" \
  | tee ~/codekerdos/labs/0030/first-answer.txt
docker model ps
time docker model run ai/smollm2:360M-Q4_K_M "In one sentence, what is a Docker image?"
```

🔍 The first run is slower: the runner **loads** the model into memory. `docker model ps` shows it loaded.
The second run reuses it. After a few idle minutes the runner unloads it to free RAM, so "first request
after a quiet period is slow" is normal; remember this when you set timeouts in lab 0031.

> 💡 `docker model run MODEL` **without** a prompt opens an interactive chat. Type `/bye` to leave.

✅ **Checkpoint:** `first-answer.txt` holds one sentence; the second `time` is clearly faster than the first.

---

### ⭐ Step 4 — The OpenAI-Compatible API

Apps don't use the CLI; they call the API. First, a raw request, so you see exactly what goes over the wire:

```bash
curl -s http://localhost:12434/engines/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "ai/smollm2:360M-Q4_K_M",
    "temperature": 0,
    "max_tokens": 80,
    "messages": [
      {"role": "system", "content": "You are a helpful assistant for an online shop."},
      {"role": "user", "content": "Write one sentence describing a steel water bottle."}
    ]
  }' | tee ~/codekerdos/labs/0030/api-response.json | jq -r '.choices[0].message.content'

jq '.usage' ~/codekerdos/labs/0030/api-response.json
```

🔍 What to notice:

| Field | Meaning |
|---|---|
| `/engines/v1/...` | OpenAI's paths behind a DMR prefix. An OpenAI SDK only needs `base_url = http://localhost:12434/engines/v1` |
| No API key | The runner is local. That also means **anyone who can reach port 12434 can use it**: keep it off public networks |
| `system` / `user` messages | The system message sets the rules; the user message is the request |
| `temperature: 0` | Least random. Use it when you test, so two runs can be compared |
| `usage` | Tokens in and out. Free here, but a cloud API bills exactly these numbers |

Now save a small helper that builds the JSON safely with `jq` (so a quote in a prompt can't break the request)
and prints the time and token count:

<details>
<summary>👉 <b>Click to view</b> — create <code>ask.sh</code></summary>

```bash
cat > ~/codekerdos/labs/0030/ask.sh.tmp <<'EOF'
#!/usr/bin/env bash
# ask.sh MODEL "PROMPT" — one question to Docker Model Runner's OpenAI-compatible API.
set -euo pipefail
MODEL=${1:?usage: ask.sh MODEL "PROMPT"}
PROMPT=${2:?usage: ask.sh MODEL "PROMPT"}
URL=${LLM_URL:-http://localhost:12434/engines/v1}

# jq builds the JSON safely: quotes or newlines in the prompt can't break it.
BODY=$(jq -n --arg m "$MODEL" --arg p "$PROMPT" '{
  model: $m, temperature: 0, max_tokens: 120,
  messages: [
    {role: "system", content: "Answer briefly and factually. If you are not sure, say so."},
    {role: "user", content: $p}
  ]}')

START=$(date +%s.%N)
RESP=$(curl -fsS --max-time 180 "$URL/chat/completions" -H 'Content-Type: application/json' -d "$BODY")
END=$(date +%s.%N)

echo "$RESP" | jq -r '.choices[0].message.content'
awk -v s="$START" -v e="$END" -v t="$(echo "$RESP" | jq '.usage.total_tokens')" -v m="$MODEL" \
  'BEGIN { printf "⏱  %.1f s · %s tokens · %s\n", e - s, t, m }' >&2
EOF
mv ~/codekerdos/labs/0030/ask.sh.tmp ~/codekerdos/labs/0030/ask.sh && chmod +x ~/codekerdos/labs/0030/ask.sh
echo "✔ ask.sh created. Run it with: ~/codekerdos/labs/0030/ask.sh"
```

</details>

```bash
~/codekerdos/labs/0030/ask.sh ai/smollm2:360M-Q4_K_M "What does the HEALTHCHECK instruction in a Dockerfile do?"
```

✅ **Checkpoint:** `api-response.json` has an answer in `.choices[0].message.content` and a `total_tokens`
number greater than 0; `ask.sh` prints an answer plus a `⏱` line.

---

### ⭐ Step 5 — Measure Before You Choose: 135M vs 360M

The product manager asked "which size?". Answer with numbers. Pull the smaller model:

```bash
docker model pull ai/smollm2:135M-Q4_K_M
docker model list
```

Ask **both** models the **same three questions**. Run each command twice and use the second time (the first
includes loading):

```bash
cd ~/codekerdos/labs/0030
for M in ai/smollm2:135M-Q4_K_M ai/smollm2:360M-Q4_K_M; do
  echo "=================== $M"
  ./ask.sh "$M" "Write two sentences describing a stainless steel water bottle for an online shop."
  ./ask.sh "$M" "What is the capital of Australia?"
  ./ask.sh "$M" "Which Docker command shows the logs of a container named web?"
done 2>&1 | tee compare-raw.txt
```

Fill in the comparison. Judge each answer yourself: correct, partly correct or wrong.

```bash
cat > ~/codekerdos/labs/0030/model-compare.md <<'EOF'
| Model | Size on disk | Avg time (s) | Description usable? | Capital correct? | Docker answer correct? |
|---|---|---|---|---|---|
| ai/smollm2:135M-Q4_K_M | <MB> | <s> | <yes/partly/no> | <yes/no> | <yes/no> |
| ai/smollm2:360M-Q4_K_M | <MB> | <s> | <yes/partly/no> | <yes/no> | <yes/no> |

Decision: <which model for product descriptions, and why, in one or two sentences>
Risk: <one thing the model got wrong or could get wrong, and how the app should handle it>
EOF
code ~/codekerdos/labs/0030/model-compare.md
```

🔍 There's no "right" answer to copy here; the grade is for **evidence**. Typical findings: 135M is faster and
smaller but writes vaguer text and misses facts more often; 360M is slower but more usable. Neither should be
trusted for facts without a check. Lab 0031 builds that check into the app.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>model-compare.md</code> filled in from your own runs (paste the whole block into your terminal, after the loop above)</summary>

```bash
cd ~/codekerdos/labs/0030
avg()  { awk -v m="$1" '/⏱/ && index($0, m) { s += $2; n++ } END { if (n) printf "%.1f", s / n; else print "n/a" }' compare-raw.txt; }
size() { docker model list 2>/dev/null | grep "$1" | grep -oE '[0-9.]+ ?[MG]i?B' | tail -1; }
S135=$(size 135M); S360=$(size 360M)
cat > model-compare.md <<EOF
| Model | Size on disk | Avg time (s) | Description usable? | Capital correct? | Docker answer correct? |
|---|---|---|---|---|---|
| ai/smollm2:135M-Q4_K_M | ${S135:-about 100 MB} | $(avg 135M-Q4_K_M) | partly | no | no |
| ai/smollm2:360M-Q4_K_M | ${S360:-about 256 MB} | $(avg 360M-Q4_K_M) | yes | yes | partly |

Decision: ai/smollm2:360M-Q4_K_M for product descriptions: it is still fast enough on a laptop CPU and writes usable shop text, while 135M is faster but vaguer and gets simple facts wrong.
Risk: both models state wrong facts with confidence (a wrong capital, a made-up Docker command), so the app must only use the model for wording, never for facts like prices or specs, and fall back to a fixed text when the answer is empty or too long.
EOF
cat model-compare.md
```

Sizes and times come from **your** `docker model list` and `compare-raw.txt`. The yes/partly/no columns
are the usual result: read your `compare-raw.txt` and change any cell where your model answered differently
(Canberra is the capital; `docker logs web` is the Docker answer).

</details>

✅ **Checkpoint:** `model-compare.md` has both rows filled in and a `Decision:` line in your own words.

---

### 🚀 Step 6 — Catch a Hallucination  ·  *stretch*

Ask the model something you can check, about a tool that's newer than most of its training data:

```bash
~/codekerdos/labs/0030/ask.sh ai/smollm2:360M-Q4_K_M "Which TCP port does Docker Model Runner use by default?"
```

You know the answer from Step 1 (12434). Record what happened:

```bash
cat > ~/codekerdos/labs/0030/fact-check.md <<'EOF'
Question: Which TCP port does Docker Model Runner use by default?
Model said: <paste the answer>
Truth (from Step 1): 12434
Verdict: <correct / wrong / refused to guess> — <what this means for using small models>
EOF
```

<details>
<summary>✅ <b>Click to view</b> — answer: <code>fact-check.md</code> filled in from the model's real answer (paste the whole block into your terminal)</summary>

```bash
cd ~/codekerdos/labs/0030
SAID=$(./ask.sh ai/smollm2:360M-Q4_K_M "Which TCP port does Docker Model Runner use by default?" 2>/dev/null | tr '\n' ' ' | cut -c1-300)
if grep -q 12434 <<<"$SAID"; then V="correct — it happened to be right this time, but a small model can't be trusted for facts it may not have seen; check them against the docs"
else V="wrong — the model answered confidently without knowing (a hallucination); small models must never be the source of facts, only of wording that a person or a check verifies"; fi
cat > fact-check.md <<EOF
Question: Which TCP port does Docker Model Runner use by default?
Model said: ${SAID:-no answer}
Truth (from Step 1): 12434
Verdict: $V
EOF
cat fact-check.md
```

</details>

Then tidy up memory and disk, and look at what the runner logged:

```bash
docker model logs 2>&1 | tail -20
docker model unload ai/smollm2:135M-Q4_K_M 2>/dev/null; docker model ps
docker model rm ai/smollm2:135M-Q4_K_M
docker model df
```

✅ **Checkpoint:** `fact-check.md` has a `Verdict:`; `docker model list` no longer shows the 135M model.
**Keep the 360M model:** lab 0031 uses it.

---

## 🧪 Fix-it: "The Container Can't Find the Model"  ·  ~8 min

> 🎫 **Incident OB-1702:** "Ticket OB-1701 says the model works. I put the same URL in my container and it
> fails. Your AI is broken."

Reproduce what the developer ran:

```bash
docker run --rm alpine:3.24 wget -T 5 -qO- http://localhost:12434/engines/v1/models
```

```text
wget: can't connect to remote host (127.0.0.1): Connection refused
```

1. Inside a container, what does `localhost` mean? Where is the runner's port 12434 actually listening?
2. Make the **same** container image list the models without changing the URL path, and save the output:
   `… | tee ~/codekerdos/labs/0030/from-container.txt`
3. Which of your fixes would also work unchanged on a teammate's laptop with Docker Desktop?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. Inside a container `localhost` is the **container itself** (its own network namespace), and nothing
   listens on 12434 there. The runner's port 12434 listens on the **host**.
2. Give the container a name for the host gateway and use it, with the same URL path:
   ```bash
   docker run --rm --add-host model-runner.docker.internal:host-gateway alpine:3.24 \
     wget -T 5 -qO- http://model-runner.docker.internal:12434/engines/v1/models \
     | tee ~/codekerdos/labs/0030/from-container.txt
   grep -c smollm2 ~/codekerdos/labs/0030/from-container.txt
   ```
   The JSON lists `ai/smollm2:360M-Q4_K_M`, and `grep -c` prints a number above `0`. (The default bridge
   gateway works too: `GW=$(docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}')`,
   then `http://$GW:12434/...`.)
3. The `model-runner.docker.internal` name: Docker Desktop provides it out of the box, so the same URL works
   unchanged on a teammate's laptop. The gateway IP differs from machine to machine.

</details>

```bash
cat > ~/codekerdos/labs/0030/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0030/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0030/incident.md <<'EOF'
Symptom: wget http://localhost:12434/engines/v1/models from an alpine container failed with "can't connect to remote host (127.0.0.1): Connection refused", although the same URL works on the host
Cause:   inside a container localhost is the container itself; Docker Model Runner listens on port 12434 of the host, not in the container
Fix:     ran the container with --add-host model-runner.docker.internal:host-gateway and the URL http://model-runner.docker.internal:12434/engines/v1/models; from-container.txt lists ai/smollm2:360M-Q4_K_M
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0030/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Pin models** like images (tag, or better, digest) and keep approved models in your own registry; a model
  is an OCI artifact, so `docker model push` works with private registries.
- **The API has no authentication.** Keep port 12434 on localhost or a private network; never publish it to
  the internet. Check what's listening with `sudo ss -ltnp | grep 12434`.
- **Size the host for the model**: RAM first (the model must fit in memory), then CPU or GPU. A GPU server
  makes large models fast; small models like SmolLM2 are fine on CPU for short tasks.
- **Evaluate before you ship**: a fixed set of test prompts, run at `temperature 0` on every model change,
  just like a test suite.
- **Treat model output as untrusted input**: it can be wrong, invent facts, or follow instructions hidden in
  the data it reads (prompt injection). Lab 0031 adds the guardrails.
- **Local or cloud is a decision, not a religion**: local means privacy and fixed cost; cloud means bigger
  models and no hardware. The OpenAI-compatible API lets you switch with a base URL.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0030
cat > ~/codekerdos/labs/0030/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0030 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0030/verify-result.txt for submission.
set -u
LAB=0030; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-52s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-52s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -ge 3 ]; }
API=http://localhost:12434/engines/v1
c_plugin()   { docker model version; }
c_runner()   { curl -fsS --max-time 5 "$API/models" | jq -e '.object == "list"'; }
c_pinned()   { { docker model list; curl -fsS --max-time 5 "$API/models"; } 2>/dev/null | grep -q '360M-Q4_K_M'; }
c_first()    { [ "$(wc -c < "$DIR/first-answer.txt")" -ge 20 ]; }
c_api()      { jq -e '(.choices[0].message.content | length) > 0' "$DIR/api-response.json"; }
c_usage()    { jq -e '.usage.total_tokens > 0' "$DIR/api-response.json"; }
c_compare()  { grep -q '135M' "$DIR/model-compare.md" && grep -q '360M' "$DIR/model-compare.md" \
               && ! grep -q '<s>' "$DIR/model-compare.md" \
               && grep -qE '^Decision:[[:space:]]*[^<[:space:]]' "$DIR/model-compare.md"; }
c_container(){ grep -q 'smollm2' "$DIR/from-container.txt"; }
c_fact()     { grep -qE '^Verdict:[[:space:]]*[^<[:space:]]' "$DIR/fact-check.md"; }
c_rm135()    { L=$(docker model list) && ! grep -q '135M' <<<"$L"; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "Docker Model Runner plugin installed"            "Step 1: sudo apt-get install -y docker-model-plugin" c_plugin
check 10 core    "Runner API answers on localhost:12434"           "Step 1: docker model status / install-runner" c_runner
check 10 core    "Pinned model ai/smollm2:360M-Q4_K_M pulled"      "Step 2: docker model pull ai/smollm2:360M-Q4_K_M" c_pinned
check 10 core    "first-answer.txt saved"                          "Step 3: … | tee ~/codekerdos/labs/0030/first-answer.txt" c_first
check 10 core    "API response has an answer"                      "Step 4: save the curl output to api-response.json" c_api
check 5  core    "API response shows token usage"                  "Step 4: jq '.usage' api-response.json" c_usage
check 15 core    "model-compare.md filled in, with a Decision"     "Step 5: replace every <…> placeholder" c_compare
check 15 core    "A container listed the models"                   "Fix-it: --add-host model-runner.docker.internal:host-gateway" c_container
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 5  stretch "fact-check.md has a Verdict"                     "Step 6" c_fact
check 5  stretch "135M model removed (360M kept)"                  "Step 6: docker model rm ai/smollm2:135M-Q4_K_M" c_rm135
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0030/verify.sh.tmp ~/codekerdos/labs/0030/verify.sh && chmod +x ~/codekerdos/labs/0030/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0030/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0030/verify.sh
```

| Check | Points |
|---|---|
| Plugin, runner and pinned model | 30 |
| CLI answer, API answer and token usage | 25 |
| Model comparison with a decision | 15 |
| Container access and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `E: Unable to locate package docker-model-plugin` | Docker's apt repository isn't set up, or the package list is old | Check lab 0001's repository step, then `sudo apt-get update`; `apt-cache policy docker-model-plugin` |
| `docker: 'model' is not a docker command` | Plugin not installed | `sudo apt-get install -y docker-model-plugin`, then open a new terminal |
| `curl: (7) Failed to connect to localhost port 12434` | Runner not running | `docker model status`; `docker model install-runner`; `docker model logs` |
| Pull stops or is very slow | Network, or the disk is full | `df -h ~`; run the pull again (it resumes) |
| Answers take minutes, WSL freezes | Not enough memory | Raise WSL memory (Prerequisites), close other apps, use the 135M model, `docker model unload` |
| `Connection refused` from a container | `localhost` is the container | Fix-it: `--add-host model-runner.docker.internal:host-gateway` |
| A container times out on `172.17.0.1:12434` | A host firewall drops the traffic | Use the `host-gateway` name; check `sudo ufw status` |
| Messages about GPU or CUDA in `docker model logs` | No GPU in WSL, which is fine | DMR falls back to CPU; ignore them |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker model unload ai/smollm2:360M-Q4_K_M 2>/dev/null || true   # frees RAM; the model stays on disk
docker model rm ai/smollm2:135M-Q4_K_M 2>/dev/null || true
```

Keep `ai/smollm2:360M-Q4_K_M` and `~/codekerdos/labs/0030` for lab 0031. To remove DMR completely at the end of the
course: `docker model uninstall-runner`, then `sudo apt-get remove docker-model-plugin`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Docker Model Runner runs AI models locally with a Docker workflow: `pull`, `list`, `run`, `rm`.
- Models are OCI artifacts; **pin the tag**, read the size (parameters) and quantization (`Q4_K_M`).
- The runner speaks the **OpenAI API** on port 12434: change the base URL, not the code.
- First request after a quiet period is slow (model load); measure before you set timeouts.
- Inside a container, `localhost` is the container: reach the runner through `host-gateway`.
- Small models are useful **and** unreliable. Measure, compare, and never trust them for facts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Docker Model Runner overview](https://docs.docker.com/ai/model-runner/) · [DMR REST API](https://docs.docker.com/ai/model-runner/api-reference/)
- [`docker model` CLI reference](https://docs.docker.com/reference/cli/docker/model/)
- [`ai/smollm2` on Docker Hub](https://hub.docker.com/r/ai/smollm2)
- [OpenAI Chat Completions API (the request format)](https://platform.openai.com/docs/api-reference/chat)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Lab 0031 — An AI Feature in a Compose App](0031-ai-feature-compose.md)

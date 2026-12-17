# Session Notes — Session 17: AI Models with Docker

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 17 · AI Models with Docker | [Lab 0030](0030-docker-model-runner.md) · [Lab 0031](0031-ai-feature-compose.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Run AI models locally with **Docker Model Runner** using the Docker workflow you know, then ship an AI
feature in Compose the production way: the model is an **unreliable dependency**, so validate, time out,
check the output, fall back, and keep prompts out of logs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why local models? Privacy, cost, the OpenAI-compatible API |
| 0:10–0:55 | Lab [0030](0030-docker-model-runner.md): install DMR, pull a pinned model, CLI and API, 135M vs 360M, Fix-it |
| 0:55–1:50 | Lab [0031](0031-ai-feature-compose.md): Compose `models:`, guardrails, outage drill, AI log triage, Fix-it |
| 1:50–2:00 | Recap and [quiz](quiz-session-17.md) |

> 💡 **Before class:** do lab 0030 Steps 1–2 at home (install and the first model pull, about 260 MB), so class
> time isn't spent waiting for downloads. Check that WSL has at least 6 GB of memory (`free -h`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Docker Model Runner (DMR)** | Docker's tool to pull, run and serve AI models | `docker model pull / list / run / rm` |
| **Model as OCI artifact** | Models live in registries like images (`ai/` on Docker Hub) | Pin the tag: `ai/smollm2:360M-Q4_K_M` |
| **Parameters** | The model's learned numbers: `135M`, `360M` | More: usually better, slower, more RAM |
| **Quantization** | Fewer bits per parameter: `Q4_K_M` ≈ 4 bits | Smaller and faster, slightly less accurate |
| **llama.cpp** | DMR's default inference engine | Runs on CPU; no GPU needed |
| **OpenAI-compatible API** | `:12434/engines/v1/chat/completions` | Switch local ↔ cloud by base URL |
| **Tokens** | Units of text in and out (`usage`) | Cloud APIs bill tokens |
| **Temperature** | Randomness of the answer | `0` for tests and comparisons |
| **Hallucination** | Fluent, confident, wrong | Small models do it often: verify facts |
| **Compose `models:`** | Declare a model; a service's `models:` grants access | Injects `LLM_URL`, `LLM_MODEL` |
| **Guardrails** | Input validation, timeout, output check, fallback, safe logs | "The model can fail. The shop can't." |
| **Prompt injection** | Instructions hidden in data the model reads | A prompt asks; only code enforces |
| **Health vs readiness** | App alive vs app + model reachable | Don't restart an app for its dependency |

![Docker Model Runner: models from Docker Hub, the runner container on port 12434, host and container access](images/0030-model-runner.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `sudo apt-get install -y docker-model-plugin` | Install DMR on Docker Engine |
| `docker model status` · `docker model version` | Is the runner up? |
| `docker model pull ai/smollm2:360M-Q4_K_M` | Pull a pinned model |
| `docker model list` · `docker model df` | Models and disk use |
| `docker model run MODEL "prompt"` | One answer (no prompt = interactive, `/bye` to exit) |
| `docker model ps` · `docker model unload MODEL` | Loaded models · free the RAM |
| `docker model logs` · `docker model rm MODEL` | Runner logs · delete a model |
| `curl localhost:12434/engines/v1/models` | List models through the API |
| `curl localhost:12434/engines/v1/chat/completions -d '{…}'` | Chat completion (OpenAI format) |
| `docker run --add-host model-runner.docker.internal:host-gateway …` | Let a container reach the runner |
| `docker compose exec SERVICE env \| grep ^LLM_` | See what Compose injected |
| `curl --get --data-urlencode "product=…" URL` | Safe query strings from the shell |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Calling `localhost:12434` from inside a container: that's the container, not the host.
- Using `ai/smollm2` (= `latest`) in a shipped app instead of a pinned tag.
- A health check that calls the model: a model outage then restarts a healthy app in a loop.
- Timeouts guessed instead of measured, so every answer silently becomes a fallback.
- Trusting the system prompt to stop prompt injection, or trusting the model's facts without checks.
- Logging prompts and answers, or pasting unredacted logs into an AI tool.
- Publishing port 12434: the runner API has no authentication.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Approved, pinned models in your own registry; an evaluation prompt set re-run on every model change.
- Every AI call: timeout, fallback, output validation; alert on the **fallback rate** and latency.
- Readiness probes check the model; liveness probes check only the app (the same split in Kubernetes).
- Redact before prompting; keep prompts and answers out of logs or in an access-controlled, short-retention store.
- Generate content asynchronously and cache it where you can; never let a model trigger actions without
  hard checks and human approval.
- Local or cloud is a trade-off: privacy and fixed cost versus bigger models and no hardware.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use an AI assistant as a security reviewer for AI code, and grade the review.

**Try it:** paste lab 0031's `server.js` (it has no secrets) and ask: *"Review this Node.js API that calls an
LLM. List security and reliability problems by severity."*

**Prove it:** compare its list with the five guardrails in the lab. Did it find real gaps (for example: no rate
limit, the output check is easy to get around with words instead of symbols, a 20 s wait per request)? Did it
"find" problems that the code already handles? Test one of its claims with `curl`.

**What to look for:** generic advice ("use HTTPS", "add authentication") with no line numbers, and suggestions
that would break the fallback design, such as throwing an error when the model is slow.

**Takeaway:** an AI review is a checklist generator. You decide which items are real, and you prove it.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Why would a company run a model locally instead of calling a cloud AI API?</b></summary>

Data privacy (nothing leaves the machine or network), predictable cost (no per-token bill), no dependency on an
external service or API key, and offline development. The trade-off: smaller models, and you own the hardware
and operations. An OpenAI-compatible API keeps the switch cheap either way.

</details>

<details>
<summary><b>2. What do `360M` and `Q4_K_M` in `ai/smollm2:360M-Q4_K_M` mean, and why pin the tag?</b></summary>

360 million parameters, quantized to about 4 bits each: smaller and faster, slightly less accurate. Pin it
because `latest` can change to a different size or version and silently change quality, speed and memory use,
exactly like an unpinned image tag.

</details>

<details>
<summary><b>3. Your container calls `http://localhost:12434` and gets "connection refused". Why, and how do you fix it?</b></summary>

`localhost` inside a container is the container's own network namespace; the runner listens on the host. Use
`--add-host model-runner.docker.internal:host-gateway` (or `extra_hosts` in Compose) and call that name, or
use Compose `models:`, which injects the right URL.

</details>

<details>
<summary><b>4. How do you make an AI-backed endpoint reliable?</b></summary>

Treat the model as an unreliable dependency: validate input, set a timeout from measured latency, validate the
output, return a non-AI fallback, log metadata (not content), split health from readiness, and alert on the
fallback rate and latency. Cache or pre-generate where possible.

</details>

<details>
<summary><b>5. What is prompt injection, and why isn't a better system prompt enough?</b></summary>

Instructions hidden in data the model processes (a product name, a web page, a log line) that try to override
its rules. Models can't reliably separate data from instructions, so the defence is in code: limit what goes
in, check what comes out, and never let model output perform actions without hard checks.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Docker Model Runner](https://docs.docker.com/ai/model-runner/) · [DMR REST API](https://docs.docker.com/ai/model-runner/api-reference/)
- [AI models in Compose](https://docs.docker.com/ai/compose/models-and-compose/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-17.md) · then the [capstone](../session-18-capstone/capstone-pulse-clinics.md)

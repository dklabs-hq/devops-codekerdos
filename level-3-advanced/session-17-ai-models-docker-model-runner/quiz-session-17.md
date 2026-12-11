# Quiz — Session 17: AI Models with Docker

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · no AI tools · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

On Docker Engine, which TCP port does Docker Model Runner's API listen on by default?

- **A.** 11434
- **B.** 8080
- **C.** 12434
- **D.** 2375

### Q2 · Apply

A container runs `wget http://localhost:12434/engines/v1/models` and gets `Connection refused`. On the host,
the same URL works. What is the best fix?

- **A.** Run the container with `--add-host model-runner.docker.internal:host-gateway` and call `http://model-runner.docker.internal:12434/...`
- **B.** Add `-p 12434:12434` to the container
- **C.** Restart the model runner with `docker model install-runner`
- **D.** Pull the model again inside the container

### Q3 · Analyse

A team's Compose health check for `copy-api` calls the model's `/chat/completions`. During a 10-minute model
runner upgrade, what happens?

- **A.** Nothing: health checks ignore dependencies
- **B.** The model runner is restarted by Compose
- **C.** Requests are queued until the model is back
- **D.** `copy-api` turns unhealthy, and if something restarts unhealthy containers, a working app is restarted over and over for a problem it can't fix

### Q4 · Recall

In `ai/smollm2:360M-Q4_K_M`, what does `Q4_K_M` describe?

- **A.** The fourth version of the model
- **B.** Quantization: about 4 bits per parameter, making the model smaller and faster but slightly less accurate
- **C.** The minimum RAM: 4 GB
- **D.** The context window size

### Q5 · Apply

Which Compose snippet declares a model **and** gives the `api` service access to it, with `LLM_URL` and
`LLM_MODEL` injected?

- **A.** `services: { api: { environment: { LLM_MODEL: ai/smollm2 } } }`
- **B.** `services: { api: { depends_on: [llm] } }` with an `llm` service using image `ai/smollm2`
- **C.** A top-level `models: { llm: { model: ai/smollm2:360M-Q4_K_M } }` and `models: [llm]` under the `api` service
- **D.** `services: { api: { image: ai/smollm2:360M-Q4_K_M } }`

### Q6 · Analyse

After a "performance tuning" change, every `/describe` response has `source: "fallback"`. The logs show
`"reason":"timeout","ms":301`; `/health` is `200`, `/ready` is `200`. What is the most likely cause?

- **A.** The model runner is down
- **B.** The model-call timeout was set below the model's real response time
- **C.** Input validation rejects every product
- **D.** The output check blocks every answer

### Q7 · Recall

Which guardrail stops a model's answer that says "Now 50% off!" from reaching the product page?

- **A.** Input validation
- **B.** The timeout
- **C.** Log redaction
- **D.** The output check

### Q8 · Apply

You must choose between the 135M and the 360M model for product descriptions. Which method gives a fair,
evidence-based comparison?

- **A.** The same prompts for both, `temperature 0`, ignore the first (loading) run, and record time and your own correctness verdict
- **B.** Ask each model which one is better
- **C.** Pick the bigger one: more parameters are always better
- **D.** One prompt each, at a high temperature, so you see their creativity

### Q9 · Analyse

`ai-logs.sh` redacts IPs and tokens, prints grep counts, and only then asks the model for a summary. Why this
order?

- **A.** It makes the model answer faster
- **B.** The model can't read IP addresses
- **C.** Redaction must happen before any data leaves the script, and the grep evidence lets a human check every claim the model makes
- **D.** Grep needs the model's summary to know what to search for

### Q10 · Recall

Why must port 12434 never be published to the internet?

- **A.** It conflicts with Docker's own API port
- **B.** The runner's API has no authentication, so anyone who reaches it can use your models and resources
- **C.** Models only work on localhost
- **D.** Docker Hub would block the model pulls

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 17 notes](notes-session-17.md) · [Capstone](../session-18-capstone/capstone-pulse-clinics.md)

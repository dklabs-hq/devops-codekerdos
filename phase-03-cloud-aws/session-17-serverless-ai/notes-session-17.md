# Session Notes — Session 17: Serverless and AI Insight

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 17 of 18 (9 of 10 in Phase 3) | [0315](0315-lambda-api-gateway.md) · [0316](0316-aws-ai-services.md) · [AWS cheat sheet](../session-09-cloud-iam/cheatsheet-aws.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Lambda runs your code per request and API Gateway gives it an HTTPS address, with no servers and no idle cost; AWS's AI services
(Comprehend, Rekognition, Polly) do one job per API call, Bedrock's foundation models do anything you can prompt, and in every case
your code **validates** what comes back.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Servers vs serverless, on one slide |
| 0:05–0:55 | Lab [0315](0315-lambda-api-gateway.md): role, function, logs, HTTP API, status codes, the handler Fix-it |
| 0:55–1:50 | Lab [0316](0316-aws-ai-services.md) (the **AI Insight** session): Comprehend, Rekognition, Polly, Bedrock with validated JSON, the Region Fix-it |
| 1:50–2:00 | Wrap-up: next session builds Mini Project 2 from exactly these pieces; the [quiz](quiz-session-17.md) is homework |

> 📷 Bring a photo of an object (no faces, no ID cards) for lab 0316.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Serverless

| Concept | What it means | Remember |
|---|---|---|
| **Lambda function** | Code + runtime + memory + timeout, run per event | Pay per request and millisecond; idle = free |
| **Handler** | `file.function` | Package and handler must agree |
| **Execution role** | The function's IAM role | Logs only, unless it needs more |
| **Cold start** | A new execution environment (`INIT_START` in logs) | Clients created outside the handler are reused |
| **HTTP API** | Routes → integrations → a stage | `AWS_PROXY`, payload 2.0 |
| **Resource-based policy** | Who may invoke the function | `add-permission … --source-arn <this API>` |
| **Status codes** | Your code: 200/400/404; API Gateway: 404 (no route), 500 (integration), 429 (throttled) | Know who answered |

![Serverless request](images/0315-serverless-request.svg)

### AI on AWS

| Service | Does | Price | Notes |
|---|---|---|---|
| **Comprehend** | Sentiment, entities, key phrases, language, PII | Per 100 characters | Free trial on the **Paid** plan only |
| **Rekognition** | Labels, text, moderation, faces in images/video | Per image | Confidence scores |
| **Polly** | Speech from text | Per character | Neural voices (Kajal) vs standard (Aditi) |
| **Bedrock** | Foundation models via one API (Converse) | Per token in + out | Models live in specific Regions; Nova Micro in `us-east-1` |
| Transcribe, Translate, Textract | Speech → text, translation, documents → data | Per minute / character / page | |

| Prompting for programs | Why |
|---|---|
| System prompt with the exact JSON shape and allowed values | Answers become data |
| `temperature 0`, small `maxTokens` | Repeatable, cheap |
| Validate (parse, allowed values), then use | Models sometimes add text or invent labels |

![AWS AI services](images/0316-ai-services.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws lambda create-function --runtime python3.13 --handler file.func --zip-file fileb://…` | A function |
| `aws lambda invoke --cli-binary-format raw-in-base64-out --payload '…' out.json` | Call it directly |
| `aws lambda update-function-code` · `update-function-configuration --handler …` | Deploy · change settings |
| `aws lambda wait function-updated-v2` | Wait before the next change |
| `aws logs tail /aws/lambda/<fn> --since 5m` | Its logs |
| `aws apigatewayv2 create-api` · `create-integration` · `create-route` · `create-stage --auto-deploy` | An HTTP API |
| `aws lambda add-permission --principal apigateway.amazonaws.com --source-arn …` | Let the API invoke the function |
| `aws comprehend detect-sentiment --language-code en --text "…"` | Sentiment |
| `aws rekognition detect-labels --image-bytes fileb://product.jpg` | Image labels |
| `aws polly synthesize-speech --engine neural --voice-id Kajal --output-format mp3 --text "…" out.mp3` | Speech |
| `aws bedrock-runtime converse --region us-east-1 --model-id amazon.nova-micro-v1:0 --messages …` | A foundation model |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Renaming the code file but not the handler | `Runtime.ImportModuleError` → API 500 | Change both together (or define them in one template) |
| Forgetting `add-permission` | API Gateway 500: it can't invoke the function | `--source-arn` scoped to your API |
| Secrets in environment variables | Visible to anyone who can read the configuration | Secrets Manager |
| No log retention on `/aws/lambda/…` | Logs kept forever | 7 days for labs |
| Trusting raw model output | Broken JSON or invented labels reach users | Parse and check allowed values |
| Calling a model in a Region that doesn't offer it | `ValidationException` | Check model availability by Region |
| Sending personal data to an AI service without a decision | Privacy and legal risk | Classify the data first; follow the AI guidelines |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Functions are deployed by pipelines with versions, aliases and canaries; code, handler, role and API live in one template.
- APIs have authentication, throttling, custom domains and alarms on errors and latency.
- AI features sit behind your own API so you can validate, log, cache, swap models and control cost; Bedrock Guardrails filter content.
- Teams evaluate models on labelled real examples and pick the smallest one that passes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (the whole of lab 0316)

This session's AI Insight is a lab of its own: **[0316](0316-aws-ai-services.md)**. The habits to keep:

1. **Pick the right shape of AI:** a purpose-built service (Comprehend, Rekognition, Polly) when it does exactly your job; a
   foundation model (Bedrock) when you need flexibility.
2. **Prompt for machines:** exact JSON, allowed values, `temperature 0`.
3. **Validate every answer**, and keep a human in the loop for risky ones.
4. **Know where the data goes:** model Regions, data residency, the [AI guidelines](../../ai-guidelines.md).
5. **Measure cost per call:** characters, images, tokens.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is serverless? When would you choose Lambda over EC2, and when not?
2. What's a Lambda cold start, and how do you reduce its impact?
3. How does API Gateway invoke a Lambda function, and how is that permission granted?
4. An API returns 500 after a deploy. How do you troubleshoot it?
5. Comprehend vs a Bedrock model for sentiment analysis: trade-offs?
6. How do you get reliable, machine-readable output from an LLM?
7. What would you check before sending customer data to an AI service?
8. How is Bedrock priced, and how do you keep costs predictable?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) · [AWS AI services](https://aws.amazon.com/ai/services/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 18 — **Mini Project 2**, built live: an S3 website with a sentiment API (API Gateway + Lambda + Bedrock or
Comprehend), plus the Phase 3 assignment.

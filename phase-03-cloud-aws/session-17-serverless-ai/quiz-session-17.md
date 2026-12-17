# Quiz — Session 17: Serverless and AI Insight

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

How is AWS Lambda billed?

- **A.** Per hour, whether it runs or not
- **B.** Per request and per millisecond of run time (scaled by memory); nothing when idle
- **C.** A fixed monthly fee
- **D.** Per GB of code uploaded

### Q2 · Recall

A function's handler is `lambda_function.lambda_handler`. What does that mean?

- **A.** The function `lambda_handler` in the file `lambda_function.py`
- **B.** The file `lambda_handler.py`
- **C.** The role named `lambda_function`
- **D.** The API route `/lambda_handler`

### Q3 · Analyse

After a deploy, every API call returns `{"message":"Internal Server Error"}`. The function's log says `Runtime.ImportModuleError:
No module named 'lambda_function'`. The new zip contains `app.py`. What's the fix?

- **A.** Increase the timeout
- **B.** Recreate the API
- **C.** Set the handler to `app.lambda_handler` (or rename the file back)
- **D.** Add more memory

### Q4 · Apply

API Gateway can't invoke your function (500 errors), although route and integration exist. What's missing?

- **A.** A public IP for the function
- **B.** A NAT gateway
- **C.** A security group rule
- **D.** A resource-based permission: `lambda add-permission` for `apigateway.amazonaws.com` with your API as the source ARN

### Q5 · Recall

Which service turns text into natural speech?

- **A.** Amazon Polly
- **B.** Amazon Rekognition
- **C.** Amazon Comprehend
- **D.** Amazon Transcribe

### Q6 · Apply

A marketplace must block unsafe images in seller uploads before a human sees them. Which call fits?

- **A.** `comprehend detect-sentiment`
- **B.** `rekognition detect-moderation-labels`
- **C.** `polly synthesize-speech`
- **D.** `bedrock-runtime converse` with no image

### Q7 · Analyse

You use a Bedrock model to classify reviews and feed the answer straight into your database. Sometimes the model replies
`Sure! The sentiment is positive.` What should your code do?

- **A.** Store the text as it is
- **B.** Use a higher temperature
- **C.** Ask for strict JSON with allowed values, then parse and validate every answer; reject or retry invalid ones
- **D.** Switch off logging

### Q8 · Recall

Why does lab 0316 call Bedrock in `us-east-1` instead of Mumbai?

- **A.** Bedrock models are available in specific Regions; Nova Micro runs on demand in `us-east-1`, not in `ap-south-1`
- **B.** Bedrock is free in the US
- **C.** The CLI can only call `us-east-1`
- **D.** Mumbai is slower

### Q9 · Apply

You're on the Free plan. Which of these services is likely to **refuse** your calls?

- **A.** Amazon Polly
- **B.** Amazon Rekognition
- **C.** Amazon Bedrock with Nova Micro
- **D.** Amazon Comprehend, whose free trial is for Paid plan accounts

### Q10 · Analyse

Comprehend and a Bedrock model can both return sentiment. When is Comprehend the better choice?

- **A.** When you need a long explanation in poetry
- **B.** When it's available: no prompt, deterministic results, calibrated scores for all four classes, simple per-character pricing
- **C.** Never
- **D.** Only for images

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.

# Quiz Answer Key — Session 50: Tracing and Loki

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBBCADDB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0809 Overview: version, trace ID, parent span ID, flags. A is application data; B would break the parent–child link; D: spans go to the backend, never in headers. |
| 2 | **A** | Apply | 0809 Step 1's checkpoint. B confuses the request ID with the trace ID; C describes a new root client span; D only shows tracing is on. |
| 3 | **D** | Recall | 0809 Step 4's table: the SDK adds `/v1/traces`. A is false; B swaps the ports (4317 is gRPC); C is unrelated to sending spans. |
| 4 | **B** | Analyse | 0809 Fix-it, answer 1. A: the probe is still there; C: Kyverno comes in lab 0813 and doesn't touch readiness; D: Traefik doesn't cache. |
| 5 | **B** | Apply | 0809 Fix-it, answer 2: the constant duration equals the statement timeout. A would vary with load and not end in a cancel; C and D are false. |
| 6 | **C** | Recall | 0809 Step 5's note and Step 7. A, B and D are false. |
| 7 | **A** | Recall | 0810 Step 2: bounded labels. B and C are unique per request (structured metadata); D is unbounded. |
| 8 | **D** | Analyse | 0810 Fix-it, answer 1. A, B and C don't match the 429 `Maximum active stream limit exceeded` in Alloy's log. |
| 9 | **D** | Apply | 0810 Step 3, queries 2–3 combined. A isn't valid LogQL; B is PromQL on a metric, not logs; C filters on a label that doesn't exist (`status` comes from the JSON). |
| 10 | **B** | Analyse | 0810 Step 5 and the Overview table. A: Loki scans, it doesn't index every field; C: retention is configurable (we chose 3 days); D: Prometheus isn't a log store. |

**If many learners miss the same question:** open one trace with `tempoq.sh trace` and read `traceparent` against the span IDs
(Q1, Q2); run `lokiq.sh labels` before and after Ravi's change to show what a label per request does (Q7, Q8).

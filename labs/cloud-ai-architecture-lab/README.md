# Cloud AI Architecture Lab

**Design brief · Experiment 01**

When is it cheaper to keep a GPU running than to pay per token?

I want to answer that for a small support assistant. It searches a fictional product manual, cites a page and hands off questions it can't answer. Traffic spikes during office hours and drops close to zero overnight.

## Two ways to serve the same model

| Component | Managed API | Self-hosted |
| --- | --- | --- |
| Retrieval | Same index and top five passages | Same index and top five passages |
| Generation | Metered model endpoint | GPU worker on Kubernetes |
| Cost drivers | Input and output tokens, retries | GPU hours including idle time, storage, network |

I'll replay the same questions under steady and bursty traffic. If model versions or quantization differ, I'll report that alongside the results. A cheaper response only counts if it meets the same latency target and cites a passage that supports the answer.

## What the proof of concept should produce

- A high-level diagram showing the API, retrieval service, model boundary and fallback path.
- A deployment design covering replica counts, queue limits, scaling and cold starts.
- A cost sheet with dated regional prices, p95 latency and cost per 1,000 accepted answers. The break-even point should be visible as traffic changes.

All examples will use synthetic requests and fictional infrastructure. No customer workloads, pricing agreements or internal diagrams.

[More on designing a cloud AI proof of concept](https://www.3twan.com/blog/cloud-ai-proof-of-concept/)

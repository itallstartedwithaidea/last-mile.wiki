# Architecture Overview

## Cloudflare-Native Design

Last Mile 360 is built entirely on Cloudflare's developer platform. There are **zero origin servers** — no EC2 instances, no Heroku dynos, no Kubernetes clusters. Every component runs at Cloudflare's edge, across 300+ data centers worldwide.

For a security product, this is a deliberate architectural decision: the attack surface of a traditional origin server (SSH, OS patches, open ports, container escapes) is eliminated entirely. The runtime is V8 isolates — the same sandboxing technology that protects Chrome tabs from each other.

### Why Zero Origin Servers Matters

Traditional security scanners run on infrastructure that is itself a liability:
- Origin servers need patching, hardening, and monitoring
- Container orchestration adds complexity and potential escape vectors
- Network perimeters require constant vigilance

Last Mile eliminates this entire class of risk. Workers execute in V8 isolates with no filesystem, no network socket access, and no shared memory between requests. The infrastructure *is* the security model.

## The PANOPTES Orchestrator

PANOPTES (Parallel Agent Network for Observing, Processing, and Tracking Engineering Systems) is the central orchestration layer. It coordinates the five specialized agents, manages scan lifecycles, and aggregates results.

```
                    ┌─────────────────────────────────────┐
                    │           PANOPTES                   │
                    │     (Durable Object Orchestrator)    │
                    └──────────┬──────────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
    │   Queues    │  │   Queues    │  │   Queues    │
    │  (Fan-Out)  │  │  (Fan-Out)  │  │  (Fan-Out)  │
    └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
           │                │                │
     ┌─────┴─────┐   ┌─────┴─────┐   ┌─────┴─────┐
     │ Security  │   │ Database  │   │  Infra    │
     │  Agent    │   │  Agent    │   │  Agent    │
     │ (Worker)  │   │ (Worker)  │   │ (Worker)  │
     └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
           │                │                │
           └────────────────┼────────────────┘
                            │
                    ┌───────┴───────┐
                    │   Results     │
                    │  Aggregator   │
                    │  (D1 + KV)    │
                    └───────┬───────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ Observe  │  │ Quality  │  │    AI     │
        │  Agent   │  │  Agent   │  │ Gateway   │
        │ (Worker) │  │ (Worker) │  │ (Logging) │
        └──────────┘  └──────────┘  └──────────┘
```

### Orchestration Flow

1. **Intake**: Code is uploaded via presigned R2 URLs (AES-256-GCM encrypted)
2. **Fan-Out**: PANOPTES dispatches analysis tasks to agents via Cloudflare Queues
3. **Parallel Analysis**: Each agent runs in its own Worker, analyzing its domain independently
4. **Fan-In**: Results flow back through Queues to the aggregator
5. **Scoring**: The aggregator computes weighted scores, maps CWEs, and generates the report
6. **Cleanup**: Source code is auto-deleted from R2 after analysis

## How Agents Communicate via Queues

Cloudflare Queues provide guaranteed-delivery, at-least-once message passing between Workers. This replaces what would traditionally be Redis pub/sub, RabbitMQ, or SQS.

Each agent subscribes to its own queue:
- `scan-security` — Security Agent tasks
- `scan-database` — Database Agent tasks
- `scan-infrastructure` — Infrastructure Agent tasks
- `scan-observability` — Observability Agent tasks
- `scan-quality` — Quality Agent tasks
- `results` — Aggregated findings

Queues handle backpressure automatically. If an agent is overwhelmed, messages wait in the queue rather than dropping. Failed messages retry with exponential backoff.

## Storage Architecture

| Service | Role | Replaces |
|---------|------|----------|
| **D1** | Scan results, user history, rule metadata | PostgreSQL / MySQL |
| **KV** | Session data, config cache, hot lookups | Redis |
| **R2** | Uploaded source code (temporary), report archives | S3 |
| **Vectorize** | Semantic code search, pattern similarity | Pinecone / pgvector |

## Edge-First Benefits

- **Latency**: Analysis starts at the nearest edge node, <50ms cold start
- **Scale**: Automatic scaling — no capacity planning, no auto-scaling groups
- **Cost**: Pay-per-request, not pay-per-hour — $0 when idle
- **Security**: No servers to patch, no containers to escape, no SSH keys to rotate

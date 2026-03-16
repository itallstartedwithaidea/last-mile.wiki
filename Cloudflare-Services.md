# Cloudflare Services

Every component of Last Mile 360 runs on Cloudflare's developer platform. This page documents every service used, what it does, and what traditional infrastructure it replaces.

## Compute

### Workers
- **What it does**: Runs all application logic — agent execution, API endpoints, orchestration
- **Replaces**: EC2, Heroku dynos, Lambda, Cloud Run
- **Why**: V8 isolate sandboxing, <1ms cold start, automatic global distribution, no servers to manage
- **Usage in Last Mile**: Each agent is a separate Worker; PANOPTES orchestrator is a Worker; API endpoints are Workers

### Durable Objects
- **What it does**: Stateful coordination with strong consistency guarantees
- **Replaces**: Redis for coordination, database-backed job queues, WebSocket servers
- **Why**: Single-threaded execution model prevents race conditions; built-in WebSocket support; colocated storage
- **Usage in Last Mile**: PANOPTES scan lifecycle management, real-time scan progress tracking

### Cron Triggers
- **What it does**: Scheduled execution of Workers on a cron schedule
- **Replaces**: Cron jobs, CloudWatch Events, scheduled Lambda
- **Why**: No always-on server needed; triggers are free; reliable scheduling
- **Usage in Last Mile**: Orphaned R2 object cleanup (hourly), stale scan cleanup, usage metrics aggregation

---

## Storage

### D1
- **What it does**: SQLite-at-the-edge database with automatic replication
- **Replaces**: PostgreSQL, MySQL, PlanetScale, Supabase database
- **Why**: Zero configuration, automatic replication, SQL-compatible, no connection pooling needed
- **Usage in Last Mile**: Scan results, finding history, rule metadata, user accounts, score trends

### R2
- **What it does**: S3-compatible object storage with zero egress fees
- **Replaces**: AWS S3, Google Cloud Storage, Azure Blob Storage
- **Why**: Zero egress fees (critical for a tool that uploads/downloads code), S3 API compatibility
- **Usage in Last Mile**: Temporary source code storage (encrypted, auto-deleted), report archives, rule definition bundles

### KV (Workers KV)
- **What it does**: Global key-value store with eventual consistency
- **Replaces**: Redis, Memcached, DynamoDB (for simple lookups)
- **Why**: Globally distributed reads (<10ms), simple API, good for configuration and caching
- **Usage in Last Mile**: Session data, configuration cache, hot rule lookups, rate limiting counters

### Vectorize
- **What it does**: Vector database for similarity search
- **Replaces**: Pinecone, pgvector, Weaviate, Qdrant
- **Why**: Native Cloudflare integration, no separate vector database to manage, embedding generation via Workers AI
- **Usage in Last Mile**: Semantic code pattern search, finding similarity detection (deduplication), historical pattern matching

---

## Messaging

### Queues
- **What it does**: Guaranteed-delivery message queue between Workers
- **Replaces**: SQS, RabbitMQ, Redis pub/sub, Kafka (for simple use cases)
- **Why**: Native Worker integration, at-least-once delivery, automatic retry with backoff, no infrastructure to manage
- **Usage in Last Mile**: Agent task fan-out, results aggregation fan-in, async processing pipeline

---

## AI

### Workers AI
- **What it does**: Run AI models at the edge within Cloudflare's network
- **Replaces**: Self-hosted inference (Claw family), SageMaker, Replicate
- **Why**: Data never leaves Cloudflare's network (data residency), no GPU management, pay-per-inference
- **Usage in Last Mile**: Tier 2 inference (pattern classification, severity triage, embedding generation)

### AI Gateway
- **What it does**: Proxy and manage all LLM API traffic
- **Replaces**: Custom proxy servers, LiteLLM, LangFuse
- **Why**: Unified logging, DLP, rate limiting, cost tracking, fallback chain — all in one managed service
- **Usage in Last Mile**: Routes all Claude/OpenAI/Gemini/Workers AI traffic; provides the 4-tier fallback chain

---

## Security

### Zero Trust
- **What it does**: Identity-aware access control without VPN
- **Replaces**: VPN, IP allowlisting, bastion hosts
- **Why**: No network-level trust; every request is authenticated and authorized at the application layer
- **Usage in Last Mile**: Admin dashboard access, internal API protection, developer access to staging environments

### WAF (Web Application Firewall)
- **What it does**: Filters malicious HTTP traffic at the edge
- **Replaces**: AWS WAF, Cloudflare (self-managed rules), ModSecurity
- **Why**: Automatic protection against OWASP Top 10, managed rules updated by Cloudflare's threat intelligence
- **Usage in Last Mile**: Protects API endpoints from abuse, rate limiting on scan submissions

### Secrets Store
- **What it does**: Encrypted storage for sensitive configuration
- **Replaces**: AWS Secrets Manager, HashiCorp Vault, `.env` files
- **Why**: Native Worker binding, encrypted at rest, scoped to specific Workers (least privilege)
- **Usage in Last Mile**: API keys (Anthropic, OpenAI), encryption keys for R2 objects, internal service tokens

---

## Frontend

### Pages
- **What it does**: Static site hosting with edge rendering and Functions
- **Replaces**: Vercel, Netlify, GitHub Pages, S3 + CloudFront
- **Why**: Native Cloudflare integration, edge rendering via Functions, automatic preview deployments
- **Usage in Last Mile**: Documentation site, dashboard frontend, report viewer

---

## Future

### Browser Rendering
- **What it does**: Run headless Chromium in Workers for browser automation
- **Replaces**: Puppeteer on EC2, Playwright in containers, Browserless
- **Why**: No browser infrastructure to manage; runs at the edge
- **Planned usage**: Phase 6 — runtime security testing (OWASP ZAP-style dynamic analysis in the browser)

---

## Replacement Matrix

| Traditional | Cloudflare | Cost Model Change |
|-------------|------------|------------------|
| EC2 / Heroku | Workers | Per-hour → Per-request |
| PostgreSQL / MySQL | D1 | Always-on → Per-query |
| Redis | KV | Instance-based → Per-read |
| S3 | R2 | Egress fees → Zero egress |
| SQS / RabbitMQ | Queues | Per-message (both) |
| Pinecone | Vectorize | Per-vector → Per-vector |
| GPU servers | Workers AI | Per-hour → Per-inference |
| VPN | Zero Trust | Per-user → Per-user |
| Secrets Manager | Secrets Store | Per-secret → Included |
| Vercel / Netlify | Pages | Per-site → Included |
| Custom LLM proxy | AI Gateway | Self-managed → Managed |
| Cron server | Cron Triggers | Always-on → Free |

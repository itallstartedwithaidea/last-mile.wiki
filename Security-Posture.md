# Security Posture

How Last Mile 360 secures itself. A security scanner that isn't secure is an oxymoron.

## CLI Security

### No `eval()`
The CLI contains zero instances of `eval()`, `new Function()`, or `setTimeout(string)`. Dynamic code execution is banned by the project's own rules — and the scanner catches itself if anyone introduces it.

### Integrity Checks
- CLI binary distributed via npm with `package-lock.json` pinned
- SHA-256 checksums published for each release
- Dependencies audited via `npm audit` in CI

### Minimal Dependencies
The CLI has a deliberately small dependency tree. Each dependency is evaluated for:
- Maintenance status (active maintainer, recent commits)
- Security history (past CVEs)
- Transitive dependency count (fewer = better)
- Alternative availability (can we implement it ourselves in <100 lines?)

### No Network by Default
In local mode (`last-mile scan . --no-ai`), the CLI makes **zero network requests**. All SAST rules and dependency checks run entirely offline. Network access is only required for AI-powered analysis (Tier 1–3 inference).

---

## Code Upload Security

When scanning via the cloud API (not local CLI), source code is uploaded temporarily.

### Encryption
- **In transit**: TLS 1.3 (Cloudflare's edge terminates TLS)
- **At rest**: AES-256-GCM encryption in R2 with per-scan encryption keys
- **Key management**: Encryption keys stored in Cloudflare Secrets Store, rotated automatically

### Presigned URLs
- Source code uploads use R2 presigned URLs with:
  - 15-minute expiration
  - Single-use (consumed on first PUT)
  - Scoped to specific object key (no bucket-wide access)
  - Content-type restricted to `application/zip`

### Auto-Delete
- Source code is deleted from R2 **immediately** after scan completion
- Deletion is guaranteed by a Cron Trigger that sweeps orphaned objects every hour
- Maximum retention: 1 hour (even if scan fails mid-process)
- Scan results (findings, score) are retained; source code is not

### What is NOT uploaded
- `.git/` directory
- `node_modules/`
- Binary files
- Files matching `.last-mileignore` patterns

---

## Worker Security

### Secrets Store
All sensitive configuration uses Cloudflare's Secrets Store:
- API keys (Anthropic, OpenAI) are encrypted at rest
- Secrets are bound to specific Workers — no cross-worker access
- Secrets are never logged, never included in error responses

### Least Privilege
Each Worker has only the bindings it needs:

| Worker | Bindings |
|--------|----------|
| Security Agent | Queues (receive), KV (read config) |
| Database Agent | Queues (receive), KV (read config) |
| Infra Agent | Queues (receive), KV (read config) |
| Observability Agent | Queues (receive), KV (read config) |
| Quality Agent | Queues (receive), KV (read config) |
| PANOPTES Orchestrator | Queues (send/receive), D1 (write), R2 (read/delete), KV (read/write) |
| AI Gateway Proxy | Secrets (API keys), Queues (receive) |

No Worker has access to bindings it doesn't need. The Security Agent cannot read from R2. The Orchestrator cannot access API keys.

### V8 Sandbox
Cloudflare Workers run in V8 isolates, which provide:
- No filesystem access
- No raw network sockets
- No shared memory between requests
- No process spawning
- Automatic memory limits (128MB default)
- CPU time limits (50ms for free, 30s for paid)

This is the same isolation model that protects Chrome tabs from each other.

---

## LLM Security

### Structured Prompts
All LLM prompts follow a strict template:
- System prompt defines the role and constraints
- User prompt contains only the analysis context (abstracted code patterns, not raw source)
- Output schema enforces JSON structure — the LLM cannot emit arbitrary text

### Data Loss Prevention (DLP)
Via Cloudflare AI Gateway:
- Outbound prompts are scanned for PII patterns before reaching Tier 3 providers
- Source code is abstracted to pattern descriptions for external LLM calls
- Workers AI (Tier 2) keeps data within Cloudflare's network — no external transmission

### No Training on Customer Data
- Anthropic: Claude API explicitly does not train on API inputs ([Anthropic Commercial Terms](https://www.anthropic.com/legal/commercial-terms))
- OpenAI: API usage with data retention disabled ([OpenAI API Data Usage](https://openai.com/policies))
- Cloudflare Workers AI: Data processed at the edge, not stored or used for training
- All agreements are zero-data-retention for API tier usage

### Prompt Injection Defense
- Input sanitization removes known prompt injection patterns
- Output validation rejects responses that don't match the expected JSON schema
- Agent prompts are read-only — user code cannot modify the system prompt
- Findings are validated against rule definitions before being included in reports

---

## Self-Dogfooding

Last Mile scans itself. The project includes a CI workflow that runs `last-mile scan .` on every push.

### Self-Scan Workflow

```yaml
name: Self-Scan
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  self-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npx @last-mile/cli scan . --fail-under 90 --markdown --output .last-mile/self-report.md
      - uses: actions/upload-artifact@v4
        with:
          name: self-scan-report
          path: .last-mile/self-report.md
```

### Current Self-Scan Results
The Last Mile codebase maintains a score of **95+/100**. Any PR that drops the score below 90 is blocked by CI.

### Why This Matters
If a security scanner can't pass its own checks, why would you trust it with your code? Self-dogfooding ensures:
- Every rule is tested against real code (our own)
- False positives are caught immediately (we feel the pain)
- New rules are validated before release
- The development team lives the workflow they're selling

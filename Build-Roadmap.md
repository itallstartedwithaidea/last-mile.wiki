# Build Roadmap

## Phase 1: Core Scanner ✅

**Status**: Complete

The foundation — a CLI tool that scans a codebase and produces a scored report.

### What was built:
- Stack detection (language, framework, database, deploy target, package manager)
- Secret scanning (15 regex patterns for API keys, tokens, credentials)
- SAST rule engine (10 universal rules, 4 framework-specific rules)
- Dependency auditing (lock file analysis, pinning checks)
- Scoring system (weighted categories, severity deductions, grade calculation)
- Markdown report generation
- Terminal output with color-coded severity

### Key decisions made:
- Semgrep-inspired pattern matching (not AST-based — pragmatic over perfect)
- CWE mappings from day one (not bolted on later)
- Zero external runtime dependencies for the rule engine
- Report format compatible with GitHub PR comments

---

## Phase 2: Agent Expansion ✅

**Status**: Complete

Expanded from security-only to five specialized agents.

### What was built:
- **Database Agent** — 9 rules for migrations, RLS, schema validation
- **Infrastructure Agent** — 11 rules for Docker, CI/CD, env, health checks
- **Observability Agent** — 8 rules for logging, monitoring, alerting
- **Quality Agent** — 10 rules for tests, linting, complexity, formatting
- Agent interface contract (standardized across all agents)
- Parallel agent execution
- Cross-agent finding correlation

### Key decisions made:
- Each agent is independently deployable (separate Worker in cloud mode)
- Agents don't share state — findings are aggregated only at scoring time
- Agent isolation follows the OpenFang pattern (sandbox per agent)

---

## Phase 3: Configuration ✅

**Status**: Complete

User-configurable scanning via `.last-mile.yml`.

### What was built:
- Full YAML configuration schema
- Rule disabling (global and per-file)
- Severity overrides
- File ignoring (glob patterns)
- Secret allow-listing (for test keys)
- Agent selection (run only specific agents)
- Scoring weight overrides
- `.last-mileignore` file support
- Inline disable comments (`// last-mile-disable-next-line`)

### Key decisions made:
- Convention over configuration — zero config required, everything has defaults
- Config file is optional, not mandatory
- Inline disables require specifying the rule ID (no blanket disables)

---

## Phase 4: Auto-Fix Engine ✅

**Status**: Complete

Generating fix suggestions and patches for findings.

### What was built:
- Fix text for every rule (human-readable remediation advice)
- Unified diff patch generation for fixable findings
- Template generators (Dockerfile, CI/CD, health endpoint, `.gitignore`)
- Framework-aware template selection
- `last-mile fix` command
- Patch export (`--output patches.diff`)

### Key decisions made:
- Human-in-the-loop: patches are never auto-applied
- Fix quality over fix quantity — only generate patches we're confident in
- Template generation for scaffolding (new files), diff patches for modifications

---

## Phase 5: Advanced Analysis ✅

**Status**: Complete

AI-powered contextual analysis and deeper scanning.

### What was built:
- Three-tier inference strategy (Claude → Workers AI → OpenAI/Gemini)
- AI Gateway integration (logging, DLP, rate limiting, cost tracking)
- Contextual severity assessment (is this finding actually exploitable?)
- Cross-file analysis (does this vulnerability have a mitigating control elsewhere?)
- Fallback chain (graceful degradation when LLMs are unavailable)
- Rule-only mode (`--no-ai` flag for offline scanning)

### Key decisions made:
- No self-hosted models — API-based inference only
- Tier 2 (Workers AI) for data-sensitive customers
- LLM analysis supplements SAST rules, doesn't replace them
- Scanner works fully offline without AI (SAST rules + dependency checks)

---

## Phase 6: Scale 🔧

**Status**: In Progress

Production hardening, enterprise features, and community growth.

### What's planned:
- [ ] Public API for CI/CD integrations
- [ ] GitHub App for PR-level scanning
- [ ] Dashboard for historical score tracking
- [ ] Team management and shared configurations
- [ ] Enterprise SSO (via Cloudflare Zero Trust)
- [ ] SOC 2 Type II compliance documentation
- [ ] Browser-based security testing (via Cloudflare Browser Rendering)
- [ ] Custom rule marketplace
- [ ] Multi-language support (Python, Go, Rust — beyond JS/TS)
- [ ] Published accuracy metrics (precision/recall per rule)

### Tracking

All Phase 6 work is tracked via [GitHub Issues](https://github.com/itallstartedwithaidea/last-mile/issues) with the `phase-6` label.

---

## Timeline

| Phase | Target | Actual | Status |
|-------|--------|--------|--------|
| Phase 1 | Q1 2026 | Q1 2026 | ✅ Complete |
| Phase 2 | Q1 2026 | Q1 2026 | ✅ Complete |
| Phase 3 | Q1 2026 | Q1 2026 | ✅ Complete |
| Phase 4 | Q1 2026 | Q1 2026 | ✅ Complete |
| Phase 5 | Q1 2026 | Q1 2026 | ✅ Complete |
| Phase 6 | Q2–Q3 2026 | — | 🔧 In Progress |

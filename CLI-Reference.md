# CLI Reference

## Installation

```bash
npm install -g @last-mile/cli
```

Or run without installing:

```bash
npx @last-mile/cli scan .
```

---

## Commands

### `scan <path>`

Run a full production-readiness scan on a codebase.

```bash
last-mile scan .
last-mile scan ./my-project
last-mile scan /absolute/path/to/project
```

**What it does**:
1. Detects stack (language, framework, database, deploy target)
2. Runs all enabled agents (Security, Database, Infrastructure, Observability, Quality)
3. Collects findings with severity, CWE mappings, and fix suggestions
4. Computes weighted score (0–100)
5. Generates report

**Output**: Terminal report by default, with summary table and findings grouped by severity.

### `score <path>`

Display only the score gauge — no individual findings.

```bash
last-mile score .
```

**Output**:
```
Last Mile 360 — Score: 72/100 (Grade: C)

  Security       ████████░░  72/100  (35%)
  Database       ██████████  100/100 (20%)
  Infrastructure █████████░  98/100  (20%)
  Observability  ██████████  100/100 (12.5%)
  Quality        ██████████  100/100 (12.5%)
```

Useful for CI checks where you only care about the pass/fail threshold.

### `fix <path>`

Show auto-fix patches for all fixable findings.

```bash
last-mile fix .
```

**Output**: Unified diff patches for each fixable finding. Patches are displayed but **never auto-applied** — the developer reviews and applies them manually.

```diff
--- a/functions/api/indexnow.js
+++ b/functions/api/indexnow.js
@@ -10,1 +10,1 @@
-  headers.set('Access-Control-Allow-Origin', '*');
+  headers.set('Access-Control-Allow-Origin', 'https://googleadsagent.ai');
```

---

## Flags

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--json` | `-j` | Output results as JSON | `false` |
| `--markdown` | `-m` | Output results as Markdown | `false` |
| `--verbose` | `-v` | Show detailed rule execution and timing | `false` |
| `--no-color` | | Disable ANSI color output | `false` |
| `--config <path>` | `-c` | Path to `.last-mile.yml` config file | Auto-detect |
| `--agents <list>` | `-a` | Comma-separated list of agents to run | All agents |
| `--fail-under <n>` | | Exit with code 1 if score is below `n` | `0` |
| `--output <path>` | `-o` | Write report to file | stdout |
| `--quiet` | `-q` | Suppress all output except the score | `false` |
| `--no-ai` | | Disable AI-powered analysis (SAST only) | `false` |

### Flag Examples

```bash
# JSON output for CI parsing
last-mile scan . --json

# Markdown report saved to file
last-mile scan . --markdown --output report.md

# Verbose mode for debugging rule execution
last-mile scan . --verbose

# CI gate: fail if score below 80
last-mile scan . --fail-under 80

# Security agent only, no AI, JSON output
last-mile scan . --agents security --no-ai --json

# Pipe-friendly: no color, quiet
last-mile scan . --no-color --quiet
```

---

## Output Formats

### Terminal (default)

Human-readable colored output with tables, severity badges, and score gauge.

```
Last Mile 360 — Production Readiness Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Score: 72/100 (Grade: C)

🔴 Critical: 0  🟠 High: 66  🟡 Medium: 52  🔵 Low: 108  ⚪ Info: 1

─── 🟠 High Findings (66) ───

  sast/cors-wildcard — CORS wildcard (*) allows any origin
    → functions/api/indexnow.js:10
    → Fix: Restrict Access-Control-Allow-Origin to specific origins
    ...
```

### Markdown (`--markdown`)

GitHub-flavored Markdown suitable for PR comments, wiki pages, or README badges.

```markdown
# Last Mile 360 — Production Readiness Report

| Field | Value |
|-------|-------|
| **Score** | 72 / 100 |
| **Grade** | C |

## Summary
| Severity | Count |
|----------|-------|
| 🔴 Critical | 0 |
| 🟠 High | 66 |
...
```

### JSON (`--json`)

Machine-readable JSON for CI/CD integration, dashboards, and API consumption.

```json
{
  "score": 72,
  "grade": "C",
  "categories": {
    "security": { "score": 72, "weight": 35, "findings": 227 },
    "database": { "score": 100, "weight": 20, "findings": 0 }
  },
  "findings": [
    {
      "ruleId": "sast/cors-wildcard",
      "severity": "high",
      "file": "functions/api/indexnow.js",
      "line": 10,
      "message": "CORS wildcard (*) allows any origin",
      "cwe": "CWE-942",
      "fix": "Restrict to specific trusted origins"
    }
  ]
}
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Scan completed successfully, score meets threshold |
| `1` | Scan completed, but score is below `--fail-under` threshold |
| `2` | Scan failed due to an error (invalid path, config error, etc.) |
| `3` | Scan partially failed (some agents errored, results may be incomplete) |

### CI/CD Integration

```yaml
# GitHub Actions example
- name: Last Mile 360 Scan
  run: npx @last-mile/cli scan . --fail-under 80 --json --output .last-mile/report.json
  
- name: Post Results
  if: always()
  run: npx @last-mile/cli scan . --markdown --output .last-mile/report.md
```

```yaml
# GitLab CI example
last-mile:
  script:
    - npx @last-mile/cli scan . --fail-under 80 --no-color
  artifacts:
    paths:
      - .last-mile/report.md
```

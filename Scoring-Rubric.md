# Scoring Rubric

## How Scoring Works

Last Mile produces a single score from 0 to 100, broken down across five categories. The score starts at 100 for each category and deducts points based on findings.

## Category Weights

| Category | Weight | Rationale |
|----------|--------|-----------|
| **Security** | 35% | Vulnerabilities have the highest blast radius — data breaches, credential exposure, injection attacks |
| **Database** | 20% | Data integrity failures (missing RLS, no migrations, raw SQL) are hard to recover from |
| **Infrastructure** | 20% | Deployment gaps (no CI, no health checks, root containers) cause outages |
| **Observability** | 12.5% | Missing logging/monitoring means you can't detect or respond to incidents |
| **Quality** | 12.5% | Code quality issues (no tests, high complexity) slow development but don't cause immediate failures |

### Why These Weights?

The weights reflect **blast radius**, not frequency. Security findings are weighted highest because a single exposed API key can compromise an entire system. Quality findings are weighted lowest because a missing linter config, while suboptimal, won't cause a production incident.

## Severity Deductions

Each finding deducts a fixed number of points from its category score:

| Severity | Deduction | Example |
|----------|-----------|---------|
| 🔴 **Critical** | -15 points | Exposed AWS secret key, SQL injection, RCE vector |
| 🟠 **High** | -8 points | CORS wildcard, XSS via innerHTML, running as root |
| 🟡 **Medium** | -4 points | HTTP URLs (not HTTPS), missing error tracking |
| 🔵 **Low** | -2 points | Console.log in production, missing `.nvmrc` |
| ⚪ **Info** | -0.5 points | Missing `.npmrc` best practices |

Category scores floor at 0 — they never go negative.

## CWE Mapping Basis

Every rule that maps to a known vulnerability pattern includes a [CWE (Common Weakness Enumeration)](https://cwe.mitre.org/) identifier:

| CWE | Description | Rules |
|-----|-------------|-------|
| CWE-79 | Cross-Site Scripting (XSS) | `sast/xss-innerhtml`, `sast/xss-document-write` |
| CWE-89 | SQL Injection | `db/raw-sql`, `sast/sql-injection` |
| CWE-95 | Eval Injection | `sast/eval-usage` |
| CWE-250 | Execution with Unnecessary Privileges | `infra/docker-root` |
| CWE-284 | Improper Access Control | `db/no-rls` |
| CWE-319 | Cleartext Transmission | `sast/insecure-http-url` |
| CWE-321 | Hard-coded Cryptographic Key | `secret/private-key` |
| CWE-390 | Detection of Error Condition Without Action | `obs/silent-catch` |
| CWE-400 | Uncontrolled Resource Consumption | `db/no-connection-pool` |
| CWE-532 | Information Exposure Through Log Files | `sast/console-log-production` |
| CWE-778 | Insufficient Logging | `obs/no-logging` |
| CWE-798 | Hard-coded Credentials | `secret/*` (all 15 patterns) |
| CWE-829 | Inclusion of Untrusted Functionality | `infra/no-lockfile` |
| CWE-942 | Overly Permissive CORS Policy | `sast/cors-wildcard` |
| CWE-1121 | Excessive McCabe Complexity | `qual/high-complexity` |
| CWE-1188 | Insecure Default Initialization | `db/no-migration`, `infra/no-env-example` |

## Grade Definitions

| Grade | Score Range | Meaning |
|-------|------------|---------|
| **A+** | 97–100 | Exemplary. Production-ready with best practices across all dimensions. |
| **A** | 93–96 | Excellent. Minor improvements possible but fundamentally sound. |
| **A-** | 90–92 | Very good. A few low-severity findings worth addressing. |
| **B+** | 87–89 | Good. Some medium-severity findings need attention before production. |
| **B** | 83–86 | Above average. Multiple findings across categories. |
| **B-** | 80–82 | Acceptable. Address high-severity findings before shipping. |
| **C+** | 77–79 | Below average. Significant gaps in one or more categories. |
| **C** | 73–76 | Mediocre. Multiple high-severity findings require remediation. |
| **C-** | 70–72 | Poor. Not recommended for production without substantial work. |
| **D+** | 67–69 | Very poor. Critical findings likely present. |
| **D** | 63–66 | Failing. Major security or infrastructure gaps. |
| **D-** | 60–62 | Severely deficient. Immediate remediation required. |
| **F** | 0–59 | Failing. Do not deploy. Fundamental issues across multiple categories. |

## Score Calculation Example

Given a scan with:
- 2 High security findings (-8 each = -16)
- 3 Medium security findings (-4 each = -12)
- 1 Low infra finding (-2)

```
Security:       100 - 16 - 12 = 72/100  × 35% = 25.2
Database:       100/100                  × 20% = 20.0
Infrastructure: 100 - 2 = 98/100        × 20% = 19.6
Observability:  100/100                  × 12.5% = 12.5
Quality:        100/100                  × 12.5% = 12.5

Total: 25.2 + 20.0 + 19.6 + 12.5 + 12.5 = 89.8 → Grade: B+
```

## Validation Roadmap

| Phase | Validation Method | Status |
|-------|------------------|--------|
| 1 | Manual review of 10 open-source projects | ✅ Complete |
| 2 | Community feedback on false positive rate | 🔧 In Progress |
| 3 | Comparison with Snyk/SonarQube findings | Planned |
| 4 | Enterprise pilot with real-world codebases | Planned |
| 5 | Published accuracy metrics (precision/recall per rule) | Planned |

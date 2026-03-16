# Norton 360 Trust Model

## Why Norton 360?

Norton 360 protects consumer devices by covering multiple attack surfaces simultaneously — antivirus, firewall, VPN, password manager, dark web monitoring. No single tool does everything; the "360" means full-circle coverage.

Last Mile 360 applies the same philosophy to codebases. Most security tools are point solutions: Snyk does dependencies, SonarQube does SAST, Dependabot does updates. Developers juggle 5+ tools and still miss entire categories (database security, infrastructure hardening, observability gaps).

The Norton analogy works for developers because:
1. Developers already understand "antivirus for code" intuitively
2. The multi-layer trust model maps cleanly to code quality dimensions
3. "360" communicates comprehensiveness without requiring explanation
4. It frames security as protection, not punishment

## The 10-Point Trust Model

| # | Norton 360 Principle | Last Mile Equivalent | Implementation |
|---|---------------------|---------------------|----------------|
| 1 | **Antivirus** — Detect known threats | **SAST Rules** — Detect known vulnerability patterns | 14 Semgrep-compatible rules with CWE mappings |
| 2 | **Firewall** — Block unauthorized access | **Dependency Audit** — Block vulnerable dependencies | Lock file analysis, CVE database cross-reference |
| 3 | **VPN** — Encrypt data in transit | **Secret Detection** — Find exposed credentials | 15 regex patterns for API keys, tokens, passwords |
| 4 | **Password Manager** — Secure credentials | **Config Validation** — Secure configuration | `.env` analysis, hardcoded credential detection |
| 5 | **Dark Web Monitoring** — Find leaked data | **Infrastructure Scan** — Find exposed services | Docker, CI/CD, health endpoint analysis |
| 6 | **Backup** — Recover from loss | **Database Rules** — Protect data integrity | Migration safety, RLS enforcement, schema validation |
| 7 | **Parental Controls** — Limit risky behavior | **Quality Gates** — Limit risky code patterns | Complexity checks, test coverage, linting |
| 8 | **SafeCam** — Protect privacy | **Observability Audit** — Ensure visibility | Logging, monitoring, alerting verification |
| 9 | **Cloud Backup** — Redundant protection | **Auto-Fix Engine** — Automated remediation | Patch generation, template scaffolding |
| 10 | **Secure Browser** — Safe environment | **AI Gateway** — Safe AI inference | DLP, structured prompts, no training on customer data |

## The Trust Equation

Last Mile computes a single trust score using a weighted formula:

```
Trust Score = Σ (Category Score × Category Weight) - Σ (Severity Deductions)
```

Where:
- **Category Scores** are 0–100 per dimension (Security, Database, Infrastructure, Observability, Quality)
- **Category Weights** reflect relative importance (Security 35%, Database 20%, Infrastructure 20%, Observability 12.5%, Quality 12.5%)
- **Severity Deductions** are fixed penalties per finding (Critical -15, High -8, Medium -4, Low -2, Info -0.5)

The score bottoms out at 0 (no negative scores) and caps at 100. A clean codebase with zero findings scores 100/100 (Grade: A+).

This mirrors how Norton presents a single "protection status" while tracking multiple dimensions underneath. Users see one number; experts can drill into the breakdown.

### Why Weighted Scoring?

Not all categories are equally important:
- A SQL injection (Security) is more dangerous than a missing `console.log` cleanup (Quality)
- A missing migration rollback (Database) has more blast radius than a missing linter config (Quality)
- Weights are opinionated but configurable — teams can override via `.last-mile.yml`

# Semgrep Rules

Last Mile 360 includes 14 built-in SAST (Static Application Security Testing) rules that run without any LLM. These rules use pattern matching inspired by Semgrep's approach — AST-aware where possible, regex-based where pragmatic.

## Universal Vibe-Code Patterns (10 rules)

These rules apply to all JavaScript/TypeScript projects regardless of framework.

### 1. `sast/xss-innerhtml`
- **Severity**: High
- **CWE**: CWE-79 (Cross-Site Scripting)
- **Pattern**: Direct `innerHTML` assignment from untrusted sources
- **Fix**: Use `textContent` instead, or sanitize with DOMPurify

### 2. `sast/xss-document-write`
- **Severity**: High
- **CWE**: CWE-79
- **Pattern**: `document.write()` with dynamic content
- **Fix**: Use DOM manipulation methods (`createElement`, `appendChild`)

### 3. `sast/eval-usage`
- **Severity**: Critical
- **CWE**: CWE-95 (Eval Injection)
- **Pattern**: `eval()`, `new Function()`, `setTimeout(string)`
- **Fix**: Refactor to avoid dynamic code execution

### 4. `sast/sql-injection`
- **Severity**: Critical
- **CWE**: CWE-89 (SQL Injection)
- **Pattern**: String concatenation in SQL queries
- **Fix**: Use parameterized queries or an ORM

### 5. `sast/cors-wildcard`
- **Severity**: High
- **CWE**: CWE-942 (Overly Permissive CORS)
- **Pattern**: `Access-Control-Allow-Origin: *`
- **Fix**: Restrict to specific trusted origins

### 6. `sast/insecure-http-url`
- **Severity**: Medium
- **CWE**: CWE-319 (Cleartext Transmission)
- **Pattern**: `http://` URLs in source code (excluding localhost)
- **Fix**: Replace with `https://`

### 7. `sast/console-log-production`
- **Severity**: Low
- **CWE**: CWE-532 (Information Exposure Through Log Files)
- **Pattern**: `console.log()` in non-test files
- **Fix**: Use a structured logger (winston, pino) or remove

### 8. `sast/hardcoded-ip`
- **Severity**: Low
- **CWE**: CWE-1188 (Insecure Default Initialization)
- **Pattern**: IPv4 addresses hardcoded in source (excluding 127.0.0.1, 0.0.0.0)
- **Fix**: Move to configuration or environment variables

### 9. `sast/no-error-handling`
- **Severity**: Medium
- **CWE**: CWE-390 (Detection of Error Without Action)
- **Pattern**: Empty `catch` blocks, `catch(e) {}`
- **Fix**: Log the error, rethrow, or handle explicitly

### 10. `sast/prototype-pollution`
- **Severity**: High
- **CWE**: CWE-1321 (Improperly Controlled Modification of Object Prototype)
- **Pattern**: Direct `__proto__` assignment, unvalidated recursive merge
- **Fix**: Use `Object.create(null)`, validate merge inputs, use `Map` instead

---

## Framework-Specific Rules (4 rules)

### 11. `sast/nextjs-dangerouslySetInnerHTML`
- **Severity**: High
- **CWE**: CWE-79
- **Framework**: Next.js / React
- **Pattern**: `dangerouslySetInnerHTML` with unsanitized content
- **Fix**: Sanitize with DOMPurify or use a markdown renderer

### 12. `sast/express-no-helmet`
- **Severity**: Medium
- **CWE**: CWE-693 (Protection Mechanism Failure)
- **Framework**: Express.js
- **Pattern**: Express app without `helmet()` middleware
- **Fix**: `npm install helmet` and add `app.use(helmet())`

### 13. `sast/supabase-no-rls`
- **Severity**: High
- **CWE**: CWE-284 (Improper Access Control)
- **Framework**: Supabase
- **Pattern**: Table creation without `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`
- **Fix**: Enable RLS and add appropriate policies

### 14. `sast/express-body-limit`
- **Severity**: Medium
- **CWE**: CWE-400 (Uncontrolled Resource Consumption)
- **Framework**: Express.js
- **Pattern**: `express.json()` without `limit` option
- **Fix**: Add `express.json({ limit: '10mb' })` or appropriate limit

---

## How to Write a New Rule

Rules follow a standard structure:

```javascript
export const myNewRule = {
  id: 'sast/my-rule-id',
  severity: 'high',
  cwe: 'CWE-XXX',
  description: 'Human-readable description of what this detects',
  languages: ['javascript', 'typescript'],
  
  check(file) {
    const findings = [];
    const lines = file.content.split('\n');
    
    for (let i = 0; i < lines.length; i++) {
      if (lines[i].match(/your-pattern-here/)) {
        findings.push({
          ruleId: this.id,
          severity: this.severity,
          file: file.path,
          line: i + 1,
          message: this.description,
          cwe: this.cwe,
          fix: 'How to fix this finding'
        });
      }
    }
    
    return findings;
  }
};
```

### Rule Guidelines

1. **Be specific**: Match only real vulnerabilities, not stylistic preferences
2. **Include CWE**: Map to a CWE identifier when a known weakness applies
3. **Provide fix text**: Every finding should include actionable remediation
4. **Exclude tests**: Don't flag patterns in test files unless the rule is specifically about test quality
5. **Handle edge cases**: Consider multiline patterns, template literals, and comments

---

## How to Test Rules

Each rule should have pass/fail test fixtures:

```
rules/
  sast/
    my-rule-id/
      rule.js          # The rule implementation
      fixtures/
        pass/
          safe-code.js     # Should produce zero findings
          also-safe.ts     # Another safe variant
        fail/
          vulnerable.js    # Should produce finding at specific line
          also-bad.ts      # Another vulnerable variant
```

### Running Tests

```bash
# Test all rules
last-mile test-rules

# Test a specific rule
last-mile test-rules --rule sast/my-rule-id

# Test with verbose output (shows matched lines)
last-mile test-rules --verbose
```

### Test Fixture Format

Pass fixtures should contain code that is similar to vulnerable patterns but is actually safe:

```javascript
// pass/safe-innerHTML.js
const el = document.getElementById('app');
el.textContent = userInput;  // textContent is safe, not innerHTML
```

Fail fixtures should contain the exact vulnerable pattern with a comment marking the expected line:

```javascript
// fail/vulnerable-innerHTML.js
const el = document.getElementById('app');
el.innerHTML = userInput;  // FINDING: line 3
```

---

## Contributing Rules

1. **Open an issue** describing the pattern you want to detect and why
2. **Include real-world examples** of the vulnerability in open-source code
3. **Write the rule** following the structure above
4. **Add test fixtures** (minimum 2 pass, 2 fail)
5. **Map to CWE** if applicable
6. **Submit a PR** with the rule, fixtures, and updated docs

### What Makes a Good Rule

- Detects a pattern that causes real security, reliability, or data integrity issues
- Low false positive rate (<5% on real-world codebases)
- Actionable fix suggestion
- Clear CWE mapping (if security-related)
- Not duplicating an existing rule's coverage

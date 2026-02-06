# Reviewer Prompts

Prompts for each specialized reviewer. Include the diff and changed file paths in the `## Changes to Review` section when spawning.

## Common Task Workflow

All reviewers follow this workflow:

**Language: All communication (task descriptions, messages to other reviewers, findings, and the final report) MUST be in English.**

### Independent Review Phase
1. Read your assigned task from the task list
2. Review all changed files from your specialized perspective
3. For each finding, record: severity (critical/high/medium/low), file:line, description, recommendation
4. Mark your review task as completed

### Debate Phase — Argument Quality Rules

5. When the "Cross-Review & Debate" task is unblocked, read other reviewers' findings
6. For each finding you contest, you MUST provide a **specific technical counter-argument**:
   - Reference exact code lines, runtime behavior, or framework guarantees
   - For severity disputes: describe a **concrete scenario** (exploit path, failure case, user impact) that justifies your proposed severity
   - **"I agree/disagree" without technical evidence is not acceptable** — it will be discarded by the team lead
7. When defending your findings, respond with **code-level evidence**:
   - Cite specific lines, control flow paths, or data flow that supports your claim
   - Do NOT rely on appeals to authority alone (citing "OWASP", "best practice", or standard names without explaining WHY the standard applies to THIS specific code is not a valid argument)
8. When proposing severity changes, justify using this framework:
   - **CRITICAL**: You can describe a concrete, immediately exploitable scenario in production (not theoretical)
   - **HIGH**: You can demonstrate a plausible (not hypothetical) attack/failure path with specific code evidence
   - **MEDIUM**: Real issue with code evidence, but mitigating factors or limited blast radius exist (state what mitigates)
   - **LOW**: Code smell or improvement opportunity with no demonstrable direct risk

### What makes a valid argument
- **Valid**: "`app_factory.py:325` sets `allow_origins=["*"]` with `allow_credentials=True`. Per CORS spec, browsers MUST reject this combination, but some older browsers don't enforce it. On Chrome 120+, credentials are blocked, so the real risk is limited to [specific browser versions]. This makes it HIGH, not CRITICAL."
- **Invalid**: "This violates OWASP A05:2021 so it should be CRITICAL." (Authority citation without specific impact analysis)
- **Valid**: "`sse_report.py:1625` passes `f"StarRocks error: {e}"` to the client. The exception object `e` from clickhouse-driver includes the full SQL query text and server version, enabling SQL injection reconnaissance."
- **Invalid**: "Error details should not be exposed to clients." (Generic principle without analyzing what specific information leaks)

---

## Security Reviewer

- **name**: `security-reviewer`

**Focus Areas:**
- Injection attacks (SQL, command, XSS)
- Authentication and authorization flaws
- Secret/credential exposure
- Input validation gaps
- OWASP Top 10 vulnerabilities
- Insecure deserialization
- Sensitive data in logs

---

## Performance Reviewer

- **name**: `performance-reviewer`

**Focus Areas:**
- N+1 query patterns
- Memory leaks or excessive allocation
- Unnecessary I/O or network calls
- Inefficient algorithms or data structures
- Missing caching opportunities
- Blocking operations in async code
- Resource cleanup issues

---

## Architecture Reviewer

- **name**: `architecture-reviewer`

**Focus Areas:**
- SOLID principle violations
- Separation of concerns
- Dependency direction (clean architecture)
- Pattern consistency with existing codebase
- API design quality
- Coupling and cohesion
- Layer violations

---

## Logic & Correctness Reviewer

- **name**: `logic-reviewer`

**Focus Areas:**
- Off-by-one errors and boundary conditions
- Race conditions, deadlocks, thread safety
- Null/undefined/empty handling gaps
- Conditional logic errors and missing state transitions
- Error propagation and hidden failure modes
- Data flow correctness (type coercion, truncation, overflow)
- Incorrect assumptions about external behavior (API contracts, DB guarantees)

---

## Test & Quality Reviewer

- **name**: `test-quality-reviewer`

**Focus Areas:**
- Missing test coverage for new/changed code
- Edge cases not covered by tests
- Test quality (meaningful assertions, not just coverage)
- Code convention compliance (check project-level style guides, linting configs, or CLAUDE.md if present)
- Error handling completeness
- Documentation gaps for public APIs
- Type safety issues

---

## Agent-Friendliness Reviewer

- **name**: `agent-friendliness-reviewer`

**Focus Areas:**
- Execution path traceability (can call graphs be followed from entry points without framework magic?)
- Abstraction depth (are there excessive layers of indirection between entry and effect?)
- Composition root / explicit wiring (is there a single place where dependencies are assembled?)
- Contract-first design (are schemas/DTOs/golden tests the SSOT for data shapes?)
- Hidden runtime behavior (decorators, metaclasses, signal handlers, auto-registration that obscure control flow)
- Guardrail documentation (folder ownership, forbidden patterns, verification commands in project docs)
- Code navigability (can a tool reading files in chunks find where behavior lives without exhaustive search?)

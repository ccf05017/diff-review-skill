# Code Review Report

## Review Metadata
- **Target**: [PR #N / branch comparison]
- **Date**: [YYYY-MM-DD]
- **Files Changed**: [count]
- **Active Reviewers**: [list of enabled reviewers]

## Team Lead Summary
[Team lead's 3-5 sentence synthesis: what was reviewed, overall assessment,
key risk areas, and whether the changes are ready to merge.
This is the lead's judgment, not a mechanical aggregation.]

## Findings

### Critical
| # | Category | File:Line | Finding | Evidence & Rationale | Recommendation |
|---|----------|-----------|---------|----------------------|----------------|

### High
| # | Category | File:Line | Finding | Evidence & Rationale | Recommendation |
|---|----------|-----------|---------|----------------------|----------------|

### Medium
| # | Category | File:Line | Finding | Evidence & Rationale | Recommendation |
|---|----------|-----------|---------|----------------------|----------------|

### Low
| # | Category | File:Line | Finding | Evidence & Rationale | Recommendation |
|---|----------|-----------|---------|----------------------|----------------|

## Debate Log

[Only include findings where severity changed or the finding was contested.
For each, use this structure:]

### [Finding #N]: [Topic — e.g. "CORS severity: HIGH or CRITICAL?"]
- **Thesis**: [The original claim with its concrete technical argument — what code does what, why it's a problem, what the impact is]
- **Antithesis**: [The counter-argument with specific code-level evidence — exact lines, runtime behavior, framework guarantees, or concrete scenario that refutes/supports]
- **Synthesis**: [Final conclusion + the decisive technical reason that tipped the verdict. Not "consensus" — explain WHY this conclusion is sound]

[Guidelines for the team lead writing this section:
- Strip reviewer names. Arguments stand on their own merit.
- Every severity change MUST have a concrete technical justification, not just vote counts.
- "Multiple reviewers agreed" is not a valid argument. State the technical reason they agreed on.
- For severity escalations: the Thesis must include a specific exploit/failure scenario.
- For severity downgrades: the Antithesis must cite specific code that mitigates the concern.
- For dismissals: the Antithesis must point to exact code lines or behavior that disproves the claim.]

## Recommended Actions
[Prioritized list. Each item includes:
- What to do
- Why (the rationale linking finding to action)
- Risk if not addressed]

## Dismissed Findings

| Finding | Original Argument | Counter-Evidence | Conclusion |
|---------|-------------------|------------------|------------|
| [ID: short description] | [The technical claim that was made — what code, what risk] | [The specific code/behavior that disproves it — exact lines, guards, guarantees] | [Why dismissal is correct] |

[Do not include reviewer names. Focus on why the finding was wrong, not who said so.]

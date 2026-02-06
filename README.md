# diff-review

Multi-agent code review with structured debate for Claude Code.

6 specialized AI reviewers independently analyze your PR or branch diff, then cross-review and debate each other's findings. A team lead synthesizes the debate into a final report with evidence-based severity ratings.

> **Token usage warning**: This skill uses Claude Code's **swarm (multi-agent)** feature. Each run spawns up to 7 agents (6 reviewers + 1 team lead). Expect **6-7x the token cost** of a single-agent review. Fewer reviewers = fewer tokens — skip reviewers you don't need.

> **For humans reading this on GitHub**: You don't need to read all these files yourself. Copy the `diff-review/` directory into your project's `.claude/skills/` folder and let your code agent handle the rest — it will read `SKILL.md` and run the review for you.

## How It Works

```
┌─────────────┐
│  Team Lead   │ ← orchestrates, facilitates debate, writes final report
└──────┬──────┘
       │ spawns
       ├─── Security Reviewer        (injection, auth, secrets, OWASP Top 10)
       ├─── Performance Reviewer     (N+1, memory leaks, blocking I/O)
       ├─── Architecture Reviewer    (SOLID, coupling, API design)
       ├─── Logic & Correctness      (race conditions, off-by-one, null handling)
       ├─── Test & Quality           (coverage gaps, edge cases, conventions)
       └─── Agent-Friendliness       (traceability, abstraction depth, navigability)
```

**Phase 1 — Independent Review**: Each reviewer analyzes the diff from their specialty. No communication between reviewers.

**Phase 2 — Cross-Review & Debate**: Reviewers read each other's findings and challenge them with code-level evidence. Bare "agree/disagree" is discarded. Appeals to authority (e.g., "OWASP says so") without specific code impact analysis are rejected.

**Phase 3 — Synthesis**: Team lead produces a final report. Severity reflects argument strength, not vote counts. Debate log uses Thesis/Antithesis/Synthesis structure.

## Installation

Copy the skill directory into your project:

```bash
# From your project root
mkdir -p .claude/skills
cp -r path/to/diff-review .claude/skills/diff-review
```

Directory structure:
```
.claude/skills/diff-review/
├── SKILL.md                          # Skill definition (agent reads this)
├── assets/
│   └── report-template.md            # Output report format
└── references/
    ├── reviewer-prompts.md           # Reviewer focus areas & debate rules
    ├── preset-format.md              # Custom preset file format
    └── presets/                      # Your saved presets go here
```

### Requirements

- **Claude Code** with swarm/team support
- **Git** — must run inside a git repository
- **GitHub CLI (`gh`)** — only for PR reviews (`#123`). [Install](https://cli.github.com/)
- **GitLab CLI (`glab`)** — only for MR reviews (`!456`). [Install](https://gitlab.com/gitlab-org/cli)

## Usage

```bash
/diff-review                    # Interactive — configure each reviewer, diff main...HEAD
/diff-review #183               # Interactive — review GitHub PR #183
/diff-review !456               # Interactive — review GitLab MR !456
/diff-review default #183       # Preset — all 6 reviewers, sonnet, no plan approval
/diff-review intense #183       # Preset — all 6 reviewers, opus, plan approval on
/diff-review my-preset #183     # Custom preset from references/presets/my-preset.md
```

### Modes

| Mode | Reviewers | Model | Plan Approval | Best For |
|------|-----------|-------|---------------|----------|
| `default` | All 6 | Sonnet | Off | Routine reviews, fast feedback |
| `intense` | All 6 | Opus | On | Critical changes, security-sensitive code |
| Interactive | You choose | You choose | You choose | Custom configuration per review |
| Custom preset | Preset-defined | Preset-defined | Preset-defined | Repeatable team configurations |

### Interactive Mode

When no preset is specified, you configure each reviewer individually:

- **Sonnet** — fast and cost-efficient, no plan approval
- **Opus** — more thorough, no plan approval
- **Opus + Plan** — most thorough, review plan requires lead approval before execution
- **Skip** — don't run this reviewer

After the review, you can save your configuration as a reusable preset.

### Custom Presets

Create a markdown file in `references/presets/` with a table:

```markdown
| Reviewer | Enabled | Model | Plan Approval |
|----------|---------|-------|---------------|
| security-reviewer | yes | opus | on |
| performance-reviewer | yes | sonnet | off |
| architecture-reviewer | no | - | - |
| logic-reviewer | yes | sonnet | off |
| test-quality-reviewer | yes | opus | on |
| agent-friendliness-reviewer | no | - | - |
```

Save as `references/presets/my-team.md`, then run `/diff-review my-team #183`.

## Output

Reports are saved to `.claude/docs/review-results/` with auto-incrementing filenames:
- PR reviews: `183-1.md`, `183-2.md`, ...
- Branch diffs: `main-feature-1.md`, ...

### Sample Report (abbreviated)

```markdown
# Code Review Report

## Review Metadata
- **Target**: PR #183
- **Date**: 2026-02-06
- **Files Changed**: 29
- **Active Reviewers**: security (sonnet), performance (sonnet),
  architecture (opus), logic (sonnet), test-quality (sonnet),
  agent-friendliness (opus)

## Team Lead Summary

PR #183 refactors the gateway service from global mutable singletons
to structured dependency injection. **2 HIGH-severity issues** require
attention before merge. **No CRITICAL issues found** — the initially-proposed
race condition was unanimously dismissed with concrete technical evidence.

## Findings

### High
| # | Category | File:Line | Finding | Recommendation |
|---|----------|-----------|---------|----------------|
| 1 | Security | sse_report.py:1619 | StarRocks error details leaked to client | Replace with generic message |
| 2 | Test | sse_report.py:1619 | No tests for SSE error path | Add integration tests |

## Debate Log

### Finding #1: StarRocks error leakage — MEDIUM or HIGH?
- **Thesis**: Exception message is generic, endpoint requires Bearer auth → MEDIUM
- **Antithesis**: `OperationalError.__str__()` includes internal hostnames
  and pool config. The availability handler already returns generic errors —
  this SSE path deviates from the project's own standard.
- **Synthesis**: **HIGH.** OperationalError concretely exposes infrastructure
  details. The project's own availability handler proves the correct pattern exists.

## Dismissed Findings
| Finding | Original Argument | Counter-Evidence | Conclusion |
|---------|-------------------|------------------|------------|
| Vote type race condition (CRITICAL) | body.vote could mutate between check and map call | Python enums are immutable singletons. No await point between lines 1300-1303. | Impossible in CPython. Downgraded to LOW code smell. |
```

## Design Decisions

### Why Explore agents?
Reviewers are spawned as `Explore` type agents, which **cannot** edit or write files. This provides a structural safety guardrail — reviewers can only read code and communicate, never modify it. This also allows `bypassPermissions` mode without security risk, eliminating repeated permission prompts during execution.

### Why debate?
Single-agent reviews tend to over-report (everything looks like a nail). Multi-agent debate forces reviewers to defend findings with code-level evidence. In practice, this catches false positives (e.g., a "CRITICAL race condition" that's actually impossible due to Python's execution model) and correctly escalates issues with concrete technical justification.

### Why Thesis/Antithesis/Synthesis?
The debate log strips reviewer names and focuses on arguments. "3 reviewers agreed" is not a valid justification — the specific technical reason they agreed on is. This prevents vote-counting from inflating or deflating severity.

## Cost Optimization

- **Skip reviewers you don't need**: A 3-reviewer run costs ~half of a 6-reviewer run
- **Use Sonnet for routine reviews**: `default` preset uses Sonnet for all reviewers
- **Reserve Opus for critical changes**: `intense` preset or per-reviewer Opus selection
- **Save presets**: Avoid re-configuring every time with custom presets
- **Small changes don't need this**: For simple fixes, use a single-agent review instead

## License

MIT

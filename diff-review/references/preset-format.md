# Preset File Format

Custom presets are stored as markdown files in `references/presets/`.

## File Structure

A preset file must contain a markdown table with the following columns:

| Reviewer | Enabled | Model | Plan Approval |
|----------|---------|-------|---------------|
| security-reviewer | yes | sonnet | off |
| performance-reviewer | yes | sonnet | off |
| architecture-reviewer | no | - | - |
| logic-reviewer | yes | sonnet | off |
| test-quality-reviewer | yes | opus | on |
| agent-friendliness-reviewer | yes | sonnet | off |

## Column Definitions

- **Reviewer**: One of `security-reviewer`, `performance-reviewer`, `architecture-reviewer`, `logic-reviewer`, `test-quality-reviewer`, `agent-friendliness-reviewer`
- **Enabled**: `yes` or `no` - whether to spawn this reviewer
- **Model**: `sonnet` or `opus` - which model to use (ignored if disabled)
- **Plan Approval**: `on` or `off` - whether to use `mode:"plan"` requiring lead approval before implementation (ignored if disabled)

## Usage

```
/diff-review <preset-name> [target]
```

The preset name matches the filename without `.md` extension.

# skill-tester v1.0.0

Automated 3-agent pipeline for verifying any Claude Code skill's functional completeness, usability, and quality. Produces structured test reports and triggers diagnosis → repair → verification workflows on failure.

## Pipeline

```
Agent 1: Skill Discovery → locate skill, parse SKILL.md, validate structure
    ↓
Agent 2: Skill Execution → trigger skill, design test cases, score quality 0-100
    ↓
Agent 3: Skill Repair → diagnose root cause, auto-fix, update known_skill_issues.json
```

## 6 Verification Modules

| Module | What it checks |
|--------|---------------|
| Existence & Structure | SKILL.md format, required files, registration status |
| Triggerability | Keyword matching, conflict detection, input edge cases |
| Functional Completeness | Actual execution vs claimed features, output comparison |
| Quality Assessment | Clarity (20), Accuracy (25), Conciseness (20), Error Handling (15), Usability (20) |
| Dependency Check | Required tools/packages/skills availability, auto-install missing |
| Self-Evolution | known_issues.json, learning mechanism, checklist updates |

## Usage

```bash
# Test a single skill
claude --print -p "test skill <skill-name>" --model deepseek-v4-pro

# Batch test (future)
python orchestrator.py --batch skills/

# Self-test
claude --print -p "test skill skill-tester" --model deepseek-v4-pro
```

## Output

- `test_output/<skill_name>_test_report.json` — structured machine-readable report
- `test_output/<skill_name>_test_report.md` — human-readable report
- Updated `known_skill_issues.json` — accumulated issue patterns for cross-skill analysis

## Dependencies

- Claude Code (orchestrates agents)
- Standard CLI tools: grep, find, jq, git
- Optional: Python 3.14+ (for orchestrator.py)

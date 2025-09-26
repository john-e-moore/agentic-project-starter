
# Agent Workflow
<!--
This defines the inner loop every task must follow and the artifacts exchanged.
Keep changes small; advance only when objective gates pass and human approves.
-->

## Loop States
1. **OBSERVE** → Load context: `spec.md`, `tasks/<TASK>/prompt.md`, git diff, failing tests/logs.
2. **PLAN** → Write `/tasks/<TASK>/plan.md` with ≤5 atomic steps mapped to files; define acceptance in `/tasks/<TASK>/accept.md`.
3. **ACT** → Apply minimal diffs; record commands & diffs in `/tasks/<TASK>/act.log`.
4. **VERIFY** → Run tests/lint/build/static-analysis & targeted examples; write structured results to `/tasks/<TASK>/verify.json`.
5. **REPORT** → Summarize evidence and next step in `/tasks/<TASK>/report.md`.
6. **GATE** → Pause for human approval. On feedback, update plan and loop.

## Gate Rules
<!-- Adjust to your stack; the agent must enforce these before moving past GATE. -->
**Must pass:**
- Unit/integration tests relevant to the change
- Build succeeds (no errors)
- Lint + type checks with **no new** violations

**Recommended:**
- Static/security analysis (e.g., bandit/semgrep/dep audit)
- Example-based checks (golden outputs, CLI smoke)

**Stop & seek approval if:**
- Acceptance criteria in `accept.md` fail
- Diff exceeds `MAX_DIFF_LINES` (default: 300)
- New dependency added or privileged setting changed

## Command Surface (examples)
<!-- Replace with your actual commands. -->
- **Python:** `uv run pytest -q`, `ruff check`, `mypy .`
- **Node:** `pnpm test`, `eslint .`, `tsc -p tsconfig.json`, `pnpm build`
- **General:** `git status`, `git diff --compact-summary`, `git apply`, `make <target>`

## Verify Output Schema (`verify.json`)
<!-- Agents should write this exact structure so they can reason over results. -->
```json
{
  "tests": {"passed": 0, "failed": 0, "new": []},
  "lint": {"errors": 0, "warnings": 0},
  "types": {"errors": 0},
  "build": {"ok": true, "time_s": 0},
  "examples": [{"name": "smoke:help", "ok": true}],
  "artifacts": ["path/to/report", "path/to/log"],
  "notes": "short diagnostic summary"
}
```

## Artifact Layout
```
agent/
  code.md
  workflow.md
  initial-prompt.md
  spec.md
  work-plan.md
  tasks/
    <TASK>/
      prompt.md
      plan.md
      accept.md
      act.log
      verify.json
      report.md
```

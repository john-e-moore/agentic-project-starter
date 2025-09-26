
# Agentic Project Starter

This repository is a ready-to-clone scaffold for building software with an **agentic development loop**. It bakes in small, inspectable steps and machine-checkable gates so your AI agent never “just codes.”

## The Loop (high-level)

**Observe → Plan → Act → Verify → Report → Gate**

- **Observe:** Load task context (spec, prompt, diffs, failing tests/logs)
- **Plan:** Propose ≤5 atomic steps with acceptance criteria
- **Act:** Apply minimal diffs mapped to the plan
- **Verify:** Run tests/lint/build/static analysis and targeted examples
- **Report:** Summarize changes, evidence, and residual risk
- **Gate:** Pause for human approval; on feedback, refine and loop

See the visual in [`docs/agent-loop.svg`](docs/agent-loop.svg).

## Folder Structure

```
.
├─ README.md
├─ .gitignore
├─ docs/
│  └─ agent-loop.svg
└─ agent/
   ├─ code.md
   ├─ workflow.md
   ├─ initial-prompt.md
   ├─ spec.md
   ├─ work-plan.md
   └─ tasks/
      └─ TASK-EXAMPLE/
         ├─ prompt.md
         ├─ plan.md
         ├─ accept.md
         ├─ act.log
         ├─ verify.json
         └─ report.md
```

## What goes where

- **`agent/code.md`** — Style and quality constraints your agent must obey.
- **`agent/workflow.md`** — The six-state loop, gate rules, and command surface.
- **`agent/initial-prompt.md`** — Project purpose, constraints, repos, env.
- **`agent/spec.md`** — Source-of-truth system spec; keep updated on merge.
- **`agent/work-plan.md`** — High-level milestones/phases.
- **`agent/tasks/<TASK>/`** — Per-task artifacts: prompt/plan/accept/verify/report and logs.

## Quickstart

1. **Create a repo from this scaffold**  
   ```bash
   unzip agentic-project-starter.zip
   cd agentic-project-starter
   git init && git add . && git commit -m "init: agentic starter"
   gh repo create <your-user>/<your-repo> --source=. --public --push
   ```

2. **Seed project settings**  
   - Edit `agent/code.md` for your language/tooling (linters, type-checkers, test runner).
   - Edit `agent/workflow.md` command surface to match your stack.
   - Fill in `agent/initial-prompt.md`, `agent/spec.md`, and `agent/work-plan.md`.

3. **Add a task**  
   Copy `agent/tasks/TASK-EXAMPLE` to `agent/tasks/TASK-123` and fill `prompt.md` → run your agent through the loop.

## Notes

- Keep diffs small. If a change is large, require a mid-plan checkpoint.
- CI should mirror the VERIFY suite in `workflow.md` exactly.
- After merge, ensure `spec.md` reflects reality or open a doc PR.

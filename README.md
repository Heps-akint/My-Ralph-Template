# My Personal Ralph Template

A Codex-first template for running "Ralph loops": short, repeatable agent sessions that work through a PRD one task at a time with fresh context on every iteration. This repo provides the scaffolding (PRD, plan, progress memory, prompts, and scripts) so you can run planning and build loops manually or via the Codex CLI.

This setup is based on the original Ralph loop approach by Geoffrey Huntley, and mirrors the core file layout and loop mechanics from the original Ralph repository (`ghuntley-how-to-ralph-wiggum`). See references below.

## Why this exists

Ralph loops rely on fresh context per task. Instead of one long chat that degrades with context length, each iteration is a clean session that:

- Reads the PRD, specs, plan, and progress memory.
- Chooses exactly one task.
- Implements, validates, and records results.
- Exits, letting the next iteration start fresh.

This repo adapts that workflow to Codex (CLI or web) while keeping the operational rules simple and repeatable.

## How the loop works

There are two modes, both driven by prompt files:

- Planning mode (`ralph/PROMPT_plan.md`)
  - Reads PRD/specs/code.
  - Writes or refreshes `IMPLEMENTATION_PLAN.md`.
  - No code changes.
- Build mode (`ralph/PROMPT_build.md`)
  - Picks the top unchecked task in `IMPLEMENTATION_PLAN.md`.
  - Implements only that task.
  - Runs required validation from `AGENTS.md`.
  - Updates plan/PRD/progress and commits.

The outer loop is just a shell script that starts a new Codex session per iteration.

## Repository layout

```
AGENTS.md                    # Operational contract (build/run/validate rules)
PRD.md                       # Product requirements (the "what")
IMPLEMENTATION_PLAN.md       # Disposable task plan (the "how-next")
progress.md                  # Append-only cross-session memory
Ralph Workflow Diagrams.md   # Diagram placeholder for the workflow
ralph/
  PROMPT_plan.md             # Planning prompt
  PROMPT_build.md            # Build prompt
  SESSION_BOOTSTRAP.md       # Manual session bootstrap
scripts/
  ralph_once_codex.sh        # Run one Codex iteration (plan or build)
  ralph_loop_codex.sh        # Run multiple iterations in a loop
specs/
  00_overview.md             # Specs conventions and links
```

## Getting started

1) Fill in commands in `AGENTS.md` (install, dev run, tests, typecheck, lint).
2) Define PRD items in `PRD.md` with clear acceptance criteria.
3) Create specs in `specs/` (one topic per file, one sentence without "and").
4) Generate a plan (planning mode), then build one task per iteration.

## Running the loop (Codex CLI)

Single iteration:

```bash
./scripts/ralph_once_codex.sh plan
./scripts/ralph_once_codex.sh build
```

Multi-iteration loop:

```bash
./scripts/ralph_loop_codex.sh plan 3
./scripts/ralph_loop_codex.sh build 10
```

Notes:
- The scripts detect supported `codex exec` flags at runtime (for example `--full-auto` or `--json`) and only use what your CLI supports.
- Each iteration is expected to end with a commit when the task is complete.

## Manual mode (fresh Codex chat each loop)

Use `ralph/SESSION_BOOTSTRAP.md` as the first instruction in a new Codex session. It directs the agent to read the right files and then follow the correct prompt (plan or build).

## Diagram

`Ralph Workflow Diagrams.md` is the place to add or maintain the workflow diagram for this project.

## Safety and backpressure

Backpressure is enforced through whatever commands you define in `AGENTS.md`. Keep tasks small, run validation, and only mark PRD items complete when acceptance criteria are met.

## References

- Geoffrey Huntley, Ralph loop: https://ghuntley.com/ralph/
- Original Ralph repository (referenced layout): `ghuntley-how-to-ralph-wiggum`

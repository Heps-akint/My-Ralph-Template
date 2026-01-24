# Plan Loop

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Codex as "Codex (fresh session)"
    participant Repo as "Repo files"
    participant Git as "Git"

    Note over You,Codex: PLAN loop (plan-only)

    You->>Codex: Start new session and paste SESSION_BOOTSTRAP then say plan
    Codex->>Repo: Read AGENTS.md
    Codex->>Repo: Read PRD.md
    Codex->>Repo: Read specs folder
    Codex->>Repo: Read IMPLEMENTATION_PLAN.md
    Codex->>Repo: Read progress.md

    Codex->>Codex: Compare PRD and specs against codebase and find gaps
    Codex->>Repo: Update IMPLEMENTATION_PLAN.md with small tasks, one PRD per task, validation listed
    Codex->>Repo: Append to progress.md with what changed and why

    Codex->>Git: git add docs
    Codex->>Git: git commit with message chore(plan): update implementation plan
    Codex-->>You: Done, plan refreshed
```

# Build Loop

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Codex as "Codex (fresh session)"
    participant Repo as "Repo files"
    participant Validate as "Validation commands"
    participant Git as "Git"

    Note over You,Codex: BUILD loop (exactly one task)

    You->>Codex: Start new session and paste SESSION_BOOTSTRAP
    Codex->>Repo: Read AGENTS.md
    Codex->>Repo: Read PRD.md
    Codex->>Repo: Read specs folder
    Codex->>Repo: Read IMPLEMENTATION_PLAN.md
    Codex->>Repo: Read progress.md

    Codex->>Codex: Select top unchecked task in IMPLEMENTATION_PLAN
    Codex->>Repo: Inspect codebase to confirm current state

    alt Task feasible in one session
        Codex->>Repo: Implement minimal changes for that one task
        Codex->>Validate: Run required validation commands
        alt Validation passes
            Codex->>Repo: Mark task done in IMPLEMENTATION_PLAN.md
            alt PRD item fully satisfied
                Codex->>Repo: Tick PRD checkbox in PRD.md
            else PRD item not fully satisfied
                Codex->>Repo: Leave PRD checkbox unticked
            end
            Codex->>Repo: Append to progress.md with changes, commands, results, next step
            Codex->>Git: git add -A
            Codex->>Git: git commit referencing PRD ID
            Codex-->>You: Report success
        else Validation fails
            Codex->>Repo: Apply smallest fixes that unblock
            Codex->>Validate: Re-run validation
            alt Still failing
                Codex->>Repo: Do not tick PRD and do not mark task done
                Codex->>Repo: Append to progress.md with exact error and next steps
                Codex-->>You: Report blocked
            else Now passing
                Codex-->>You: Continue as success path
            end
        end
    else Task not feasible
        Codex->>Repo: Split into smaller tasks in IMPLEMENTATION_PLAN.md
        Codex->>Repo: Append to progress.md explaining the split
        Codex->>Git: Commit plan updates if changed
        Codex-->>You: Report decomposed task
    end

    Note over You: End BUILD loop. Next loop starts in a brand new Codex session.
```
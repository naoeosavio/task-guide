# TASK NNN — {Short, specific title}

> Status: IN PROGRESS
> Language: {language of the user}, ASD-STE100 rules (see `SKILL.md`)
> Created: {YYYY-MM-DD}
> Completed: {YYYY-MM-DD — write when Status becomes DONE}
> Depends on: {task-NNN} <!-- optional, remove if none -->

## Current State

<!-- 2-4 lines, rewritten every session. The first thing a new session
     reads. Example: "Phases 1-3 done and tested. Phase 4 (effects) in
     progress — the reset handler is still missing. Gate not run yet." -->

## Objective

<!-- 2-4 sentences: what this task delivers, which files/folders change,
     and the contract/invariant that must hold when it's done. -->

## Diagram

<!-- Optional — only if this involves a state machine, a multi-step flow,
     or a new subsystem with several dependencies. Mermaid works well for
     flows/states. Remove this section if it doesn't apply. -->

```mermaid
stateDiagram-v2
    [*] --> Example
```

Invariant: {one sentence, if there is one}.

## Decisions Log

<!-- Choices made on purpose, with the reasoning. Not the discussion — the
     conclusion plus the reason. -->

- {decision}: {reasoning}

## Checklist

### Phase 1 — {specific name, e.g. "Types in src/orchestrator/"}

- [ ] {concrete item — names the exact file/type/function touched}
- [ ] test: {what it verifies, where}
- [ ] gate: `{the project's real command}`

### Phase 2 — {name}

- [ ] ...

<!-- If a bug shows up after a phase is already checked off, do NOT edit
     the old phase. Add:
### Phase N — Fix for {what broke}
with its own root cause note and its own gate (see bugfix-template.md for
the section format). -->

## Discoveries

<!-- Things learned by running the code, not foreseen in the plan. Specific
     enough that someone unfamiliar with the session understands what
     happened. -->

- {discovery} — test: `{test file} › {test name}`

## Files Touched

| File | Change |
|---|---|
| `path/to/file.ts` | {what changed, briefly} |

## Subtasks

<!-- Only present if the task was split — see "Splitting into subtasks" in
     SKILL.md. Remove this section if the task wasn't split. -->

| Subtask | File | Status |
|---|---|---|
| {name} | `tasks/task-NNN-S-{name}.md` | IN PROGRESS |

## Final Verification

- [ ] `{lint/typecheck}`
- [ ] `{test suite}`
- [ ] `{build}`
- [ ] Full project gate (e.g. `{ci command}`)

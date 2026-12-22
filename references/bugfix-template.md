# TASK NNN — {Short, specific bug title}

> Status: IN PROGRESS
> Language: {language of the user}, ASD-STE100 rules (see `SKILL.md`)
> Created: {YYYY-MM-DD}
> Completed: {YYYY-MM-DD — write when Status becomes DONE}
> Depends on: {task-NNN} <!-- optional, remove if none -->

## Current State

<!-- 2-4 lines, rewritten every session. The first thing a new session
     reads. Example: "Root cause confirmed. Phase 1 fix applied and
     tested. Phase 2 (hardening) pending." -->

## Symptom

<!-- The observed behavior, with concrete evidence: log, stack trace, steps
     to reproduce. Don't describe the cause here yet — just what was
     observed.

     Before filling in Root Cause below: if it's not clear this behavior is
     actually wrong (vs. expected/by design), ask the user first. Don't
     proceed on the assumption that "unexpected to me" means "a bug". -->

## Root Cause

<!-- The actual cause, identified through investigation (not a guess). If
     the investigation is still in progress, say so explicitly rather than
     filling this in with a guess — "Root cause: not yet confirmed,
     hypotheses below" is better than a wrong root cause. -->

## Diagram

<!-- Optional — useful when the bug involves a state machine or a flow
     where the path to the broken state isn't obvious. Remove this section
     if it doesn't apply. -->

```mermaid
stateDiagram-v2
    [*] --> Example
```

## Decisions Log

<!-- Choices made on purpose about HOW to fix it (e.g. "roll back vs.
     proceed with the partial value"), with the reasoning — including
     trade-offs that were considered and rejected. -->

- {decision}: {reasoning}

## Checklist

### Phase 1 — Fix

- [ ] {concrete change that fixes the root cause — names the file/function}
- [ ] test: {reproduces the bug before the fix, passes after}
- [ ] gate: `{the project's real command}`

### Phase 2 — Hardening (optional)

<!-- Guards/validations that prevent the SAME class of bug from coming
     back, beyond the point fix. Remove this section if it doesn't apply. -->

- [ ] {item}

<!-- If the Phase 1 fix turns out to be incomplete later (another session,
     production), do NOT edit the old phase. Add:
### Phase N — Fix for {what still broke}
with its own root cause note and its own gate. -->

## Discoveries

<!-- Beyond the main root cause: any side effect, wrong assumption, or
     related code that also needed attention. -->

- {discovery} — test: `{test file} › {test name}`

## Files Touched

| File | Change |
|---|---|
| `path/to/file.ts` | {what changed, briefly} |

## Final Verification

- [ ] `{lint/typecheck}`
- [ ] `{test suite}` — including the Phase 1 regression test
- [ ] `{build}`
- [ ] Manual reproduction of the original symptom confirming it no longer occurs
- [ ] Full project gate (e.g. `{ci command}`)

# SUBTASK NNN-S — {Title}

> Status: IN PROGRESS
> Language: {language of the user}, ASD-STE100 rules (see `SKILL.md`)
> Parent task: `tasks/task-NNN-{name}.md`
> Created: {YYYY-MM-DD}
> Completed: {YYYY-MM-DD — write when Status becomes DONE}

<!-- A subtask does not create a new task or a subtask. If you find more
     work, record it in Discoveries, add a line in the parent task, and tell
     the user. See SKILL.md. -->

## Inherited Context

<!-- REQUIRED: this section exists so a brand-new session, which has NEVER
     read the parent task, has what it needs to execute this subtask on its
     own. Don't write "see parent task" — copy what's relevant here: the
     overall project objective, architectural decisions that constrain this
     subtask, conventions in use, and any invariant this subtask must
     preserve. -->

- Overall objective: {1-2 sentences}
- Parent decisions that apply here: {list}
- Conventions in use: {e.g. project style guide, test conventions}

## Current State

<!-- 2-4 lines, rewritten every session. -->

## Objective of this subtask

<!-- What specifically this subtask delivers — a narrow, verifiable scope,
     independent of the other subtasks. -->

## Decisions Log

- {decision}: {reasoning}

## Checklist

### Phase 1 — {name}

- [ ] {concrete item}
- [ ] test: {what it verifies}
- [ ] gate: `{the project's real command}`

## Discoveries

- {discovery} — test: `{test file} › {test name}`

## Files Touched

| File | Change |
|---|---|
| `path/to/file.ts` | {what changed} |

## Final Verification

- [ ] `{lint/typecheck}`
- [ ] `{test suite}`
- [ ] `{build}`

<!-- On completion, go back to the parent task file and update this
     subtask's row in the Subtasks table to DONE. -->

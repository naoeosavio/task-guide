---
name: task-guide
description: >
  Creates and maintains numbered task files in tasks/ (task-NNN-{name}.md)
  that track a multi-step engineering task — feature, refactor, or bug fix —
  phase by phase, live, so any session can resume it and the history stays
  on record. Write every task file in the user's language with the
  ASD-STE100 rules. YOU MUST consult this skill, unprompted, BEFORE writing
  code for work that is not small: several phases, several areas of the
  code, several sessions, or a design decision worth remembering. Use it
  whenever the user asks to implement, build, add, or fix something,
  requests a refactor, or describes work that will take several steps — even
  if they never say "task" or "checklist." Also use it whenever the user
  references an existing task file, asks what's left, or resumes prior work
  — read that file via this skill before answering. For small work, keep an
  internal checklist and create no file unless a problem appears. Also use
  it to compare alternatives or benchmark another approach.
---

# Task Guide

A task file (`tasks/task-NNN-{name}.md`) is the persistent memory of a multi-step engineering
task — written **before** work starts, updated **live** as work happens. It
is what lets a brand-new session (or a different engineer) pick up exactly
where the last one left off, without re-deriving decisions, re-discovering
bugs, or re-reading the whole codebase. Treat it as a deliverable of the
work, not paperwork on the side.

Read the matching template before creating a new task file, and
`references/subtask-template.md` before splitting one into subtasks:

| Situation                                    | Template                          |
|-----------------------------------------------|------------------------------------|
| Building something new / changing behavior    | `references/feature-template.md`  |
| Diagnosing and fixing a bug                   | `references/bugfix-template.md`   |
| Comparing alternatives by measurement         | `references/experiment-template.md` |

A task can start as a feature and grow a bugfix section inside it later (see
"When a shipped phase turns out to have a bug" below) — that doesn't require
switching files or templates.

## When to create one

Do not create a task file for small work. Small work has all of these traits:

- It changes one area of the code.
- It needs no design decision.
- You can finish it in one sitting.

For small work, keep an internal checklist (a todo list in the session).
Create no file.

Create a task file when the work is not small. The work is not small when it
has one or more of these traits:

- It needs several phases or changes several areas of the code.
- It needs more than one sitting or more than one context window.
- It needs a design decision that the team must remember.
- The user asks for a task.

### Escalate small work

Small work can become a task. Create the task file when you find something
that makes the work harder than a small change. Examples: a bug, a failure, a
vulnerability, a blocker, or a scope that grows. Copy the internal checklist
into the new file. Record the finding in Discoveries.

## Before starting

- **Ask when it's unclear.** If the scope is ambiguous, or — especially for
  a bug report — it isn't clear whether the observed behavior is actually
  wrong versus expected/by design, ask the user before writing the task
  file. Diagnosing and "fixing" something that turns out to be intended
  behavior wastes effort and can introduce a real regression. A quick
  clarifying question before you create the task file is cheap; a Root Cause
  section built on a wrong assumption is not.
- **Search first.** Read the `tasks/` folder. If a task already covers this
  work, read it and continue it. Do not start a second file for the same
  work. If the project has an older task file outside `tasks/`, read it for
  context. Do not move or renumber it unless the user asks.
- **Use `tasks/` and the numbered names.** See "Location and numbering"
  below. This rule replaces any other location for task files.
- **One task, one file.** Don't append unrelated work to an open task file.
  If new work makes an existing task's plan obsolete, mark it superseded
  (see "Status and relationships") and open a new file — don't delete or
  silently rewrite it.

## Location and numbering

Create every task file in the `tasks/` folder at the project root. Create the
folder if it does not exist.

Number the files in sequence: `task-000-{name}.md`, `task-001-{name}.md`, and
so on. The sequence is the history of the project. It shows what the team did
and when.

- Use three digits. Start at `000`.
- Find the highest number in `tasks/`. Add 1.
- Never reuse a number. Never renumber a file.
- Write `{name}` in kebab-case. Name the feature, not the session. Do not
  start `{name}` with a digit.
- Write the dates in the header. Write `Created` when you create the file.
  Write `Completed` when the status becomes `DONE`.
- Keep every task file, also when the status is `DONE` or `SUPERSEDED`. Do
  not delete a file.

Number the subtasks of task `NNN` as `task-NNN-1-{name}.md`,
`task-NNN-2-{name}.md`, and so on. Keep them in `tasks/`, beside the parent.
Example: the parent is `task-007-ledger-reservations.md` and the first
subtask is `task-007-1-lock-api.md`.

## Structure the file

Use the matching template (see table above) as the
skeleton. Every task file has:

1. **Status** — `IN PROGRESS` / `DONE` / `BLOCKED` / `SUPERSEDED`, with the
   `Created` and `Completed` dates
2. **Current State** — 2-4 lines, rewritten every session: where it stands,
   what's left. This is the only section a resuming session is guaranteed
   to read first — keep it accurate and short, and update it live, not just
   at the end. If the conversation ended right now, this section should
   already be true.
3. **Objective** — what this delivers, in 2-4 sentences naming the actual
   files/folders that change and the contract or invariant that must hold
   when done. `bugfix-template.md` adds **Symptom** and **Root Cause**
   right after it.
4. **Diagram** — a diagram (e.g. Mermaid) when the change involves a state
   machine, a multi-step flow, or a new subsystem's dependencies. State the
   invariant next to it in one sentence if there is one. Skip it otherwise —
   a diagram nobody needed is noise, not documentation.
5. **Decisions Log** — see "Two logs" below.
6. **Checklist**, organized into **Phases** — see "Phases" below.
7. **Discoveries** — see "Two logs" below.
8. **Files Touched** — table: file → what changed. Update as you go, not
   reconstructed at the end.
9. **Subtasks** — present only if the task was split (see "Splitting into
   subtasks").

## Two logs, kept separate

- **Decisions Log** — a choice made on purpose, usually with a trade-off:
  picking option B over option A, deferring a nice-to-have, choosing a data
  structure, deviating from the original plan. Write the decision **and the
  reasoning**, not just the outcome.
  *Example: "The orchestrator does not retry. The child already recovers by
  itself. A retry from the supervisor would duplicate side effects."*
- **Discoveries** — something learned by running the code that wasn't known
  going in: a bug's real root cause, a library quirk, a race condition, a
  wrong assumption, a file that turned out to depend on another. Written as
  it's found, specific enough that someone unfamiliar with the session
  understands what happened and why the fix works. Each discovery of a
  defect names its test (see "Every defect gets a test").

Don't merge the two. A decision is chosen; a discovery is found.

## Writing style — ASD-STE100

Write every task file in the language of the user. Follow the ASD-STE100
rules in that language. Read `references/ste.md` before you write the first
line.

- A checklist item is an instruction. Use the imperative, one action in each
  item, 20 words maximum. Example: "Add the guard to `handler.ts`."
- Current State, Objective, Decisions Log, and Discoveries are descriptions.
  Use the active voice, 25 words maximum in each sentence, and 6 sentences
  maximum in each paragraph.
- Write a decision as the choice, then the reason, in two short sentences.
- Write a discovery as what happened, then why it happened.
- Use the same term for the same thing in the whole file. Do not rename a
  concept between phases.
- Write the headings and labels of the template in the language of the user.
  Keep the same order and meaning. Keep the status values (`IN PROGRESS`,
  `DONE`, `BLOCKED`, `SUPERSEDED`) and the file-name pattern unchanged, so
  every session reads them the same way.

## Every defect gets a test

Each time you find a bug, a failure, a vulnerability, or a similar defect,
write a test for it. The test keeps the code consistent. It fails when the
defect comes back.

1. Write the test first. Make sure the test fails because of the defect.
2. Fix the defect. Make sure the test passes.
3. Log the discovery. Write the name of the test in the entry:
   `- {discovery} — test: {test file} › {test name}`.

This rule applies to each defect, also to a defect that you find by chance.

- A discovery is not closed until its test passes.
- If you do not fix the defect in this task, still write the test. Mark it
  as a known failure with the mechanism of the test framework. Write the task
  number in the mark.
- If you cannot write the test, write the reason in the entry and tell the
  user.

## The code is the source of truth

A comment can be wrong. A task file can become old. Only the code shows what
the program does.

- Read the code before you trust a comment, a document, or a task file.
- If a comment and the code disagree, the code is correct. Fix the comment.
  Write the case in Discoveries.
- Do not copy a claim from a comment into a task file before you check the
  claim in the code.
- When you resume a task, compare Current State with the code and with the
  test results. If they disagree, trust the code. Update Current State.

## Phases

A phase is a unit of work that is **independently verifiable** — implement,
test, gate, done. Break the work into `### Phase N — Name` the moment more
than one coherent chunk exists; don't write one giant checklist. Items
should be specific enough to name the exact file, type, or function being
touched — "improve performance" isn't checkable, "cache `find_route()` per
input key" is.

Each phase runs this inner loop:

1. **Reuse before you write.** Before adding a new function, type, or
   utility, search the codebase for one that already does it — a helper, a
   base class, an existing state/error-handling convention. Extend or call
   it; don't fork logic that already exists. Prefer the language's own
   idioms and standard library over hand-rolled equivalents (pattern
   matching over nested ifs, existing iterator/collection methods over
   manual loops, the project's own error/result convention over a new one).
   If a `style-guide` skill (or equivalent project convention) is
   available, follow it for every line of new code — naming, formatting,
   structure.
2. **Implement** the phase's items.
3. **Test.** Every phase that changes behavior gets a test verifying that
   behavior, added in that same phase — not deferred to a final "add tests"
   phase. Follow the project's existing test framework, naming, and file
   location convention. A phase isn't `[x]` until its tests exist and pass. A defect that you find
   gets its own test (see "Every defect gets a test").
4. **Gate.** Run the project's real verification commands before checking
   the phase off — typecheck/lint, the test suite, and a build if the
   project has one. Find the actual commands from the project itself
   (`package.json` scripts, `Cargo.toml`, `Makefile`, CI config) rather than
   assuming a toolchain. Note the exit status; if pre-existing warnings are
   unrelated to this task, say so explicitly so they aren't mistaken for
   regressions the task introduced.
5. **Log.** Check off the items, and record anything that belongs in the
   Decisions Log or Discoveries before moving to the next phase.

### When a shipped phase turns out to have a bug

Don't edit the old phase's checklist to pretend it was right the first time.
Add a **new phase** — `Phase N — Fix for <what broke>` — with its own short
root-cause note, its own regression test, and its own gate. The task file is a record of what
actually happened, including the parts that needed a second pass; that
record is what makes the next debugging session faster.

### Final verification

After the last phase, run the project's full gate (lint + test + build,
whatever the project calls it) once more end-to-end, flip Status to `DONE`,
write the `Completed` date, and write one closing line in **Current State** summarizing the outcome —
what passed, what pre-existing issues were excluded, and any manual
verification performed.

## Experiments

Use `references/experiment-template.md` when the user asks to implement and
compare two or more alternatives by measurement. The template has the full
rules.

- The user decides the estimate, the metrics, and the list of alternatives.
  If the user does not decide, the agent decides and records the choice.
- Save all the alternatives first. Then measure them all together.
- An alternative does not stay in the main tree. Save it in its own ref.
- The number of alternative phases alone is not a reason to split the task.

When the user asks for more alternatives, continue the same task file:

1. Set Status to `IN PROGRESS`.
2. Move the `Completed` date to the Decisions Log.
3. Add the prompt, the rows, and the phases.
4. Run the full final round again.

## Status and relationships

- `IN PROGRESS` — default while phases remain unchecked.
- `DONE` — all phases checked, final gate green.
- `BLOCKED` — note inline what it's blocked on.
- `SUPERSEDED` — a later task made this plan obsolete. Keep the file, mark
  the heading `~~SUPERSEDED~~` with a one-line blockquote on what replaced
  it and why, and leave the original content intact below — it's context
  for why the current design looks the way it does. Never delete a
  superseded task file or a discovery because it turned out wrong or
  embarrassing; that's exactly the information worth keeping.

If a task depends on or continues another, say so at the top: `Depends on
task-003` / `Continues task-005`.

## Splitting into subtasks

Split when any of these is true:
- The checklist would run past roughly 6-8 phases.
- The work touches more files than one session can reasonably hold in
  context (rule of thumb: more than ~10-15 files).
- Two parts of the task are logically independent — fixing an unrelated
  bug while rewriting a core module, for instance — and don't need shared
  working context to execute.

**How:**

- Keep the parent task file holding only what every subtask needs:
  the overall objective, decisions that apply project-wide, and a table of
  subtasks with their status. Move phase-by-phase checklists out of it.
- Create `tasks/task-NNN-S-{name}.md` per subtask (S is 1, 2, 3, …), using
  `references/subtask-template.md`. Each one must be **self-contained
  enough to hand to a brand-new session that has not read the parent**:
  restate the relevant constraints and decisions from the parent in its own
  short "Inherited Context" section, then proceed with its own Current
  State / Objective / Checklist / Decisions Log / Discoveries / Files
  Touched — exactly like a top-level task file.
- The parent file links every subtask file and rolls up their status. When
  all subtasks are `DONE`, the parent can be marked `DONE` too.

**A subtask does not create work.** A subtask does not create a new task. A
subtask does not create a subtask of its own. Only the parent task can add a
subtask. If a subtask finds more work, record the finding in the Discoveries
of the subtask. Add a line for it in the parent task. Tell the user.

This is what makes "execute this subtask in a new session" actually work:
the subtask file, on its own, has everything that session needs.

## What NOT to do

- Don't write the whole checklist as `[x]` after the fact. If filling a task
  file retroactively for work already done, say so — don't present it as
  tracked live when it wasn't.
- Don't delete a phase, decision, or discovery because it turned out wrong.
- Don't invent phases to pad the file — a one-phase task is fine.
- Don't skip tests because lint/typecheck passes — that verifies syntax and
  types, not behavior.
- Don't create a task file for small work. Use the internal checklist.
- Don't create a task or a subtask from inside a subtask.
- Don't close a defect without a test.
- Don't trust a comment over the code.
- Don't reconstruct status from the conversation when asked "what's left" —
  read the task file back; that's the entire reason it exists.
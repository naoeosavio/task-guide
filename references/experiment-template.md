# TASK NNN — Experiment: {short, specific title}

> Status: IN PROGRESS
> Mode: {performance | design | exploratory}
> Language: {language of the user}, ASD-STE100 rules (see `SKILL.md`)
> Created: {YYYY-MM-DD}
> Completed: {YYYY-MM-DD — write when Status becomes DONE}
> Depends on: {task-NNN} <!-- the model task, when the request copies one -->

<!--
This template compares complete alternatives for one contract.
Use it when the request says, in any words: implement several
ways, test each one, measure, save each attempt, then compare.

Two ways to open it:
- Open: create a new task file from this template.
- Expand: reopen the existing experiment task, and append a
  new round. Never mix numbers from two rounds in one table
  without a round/session label on every row.

This file is self-contained. It fixes the procedure, not the
metrics. Each task declares its own bench type, parameters,
and metrics in Criteria, before the first number exists.
-->

## Current State

<!-- 2-4 lines, rewritten every session. Name the round, the
     forms saved, and whether the final round is measured. -->

## Request

<!-- The user request, verbatim. Name the model task when the
     request copies one, and the open/expand decision. -->

- Open or expand: {open a new experiment | expand this task}
- Model task: {task-NNN, or none}
- Who sets the alternatives list: {user | agent — record it}

## Estimate

<!-- Write this before any implementation. One or two lines.
     The estimate never blocks an explicit user order. When
     the estimate says the bench cannot see the effect, label
     the mode exploratory and say so in Criteria. -->

- Isolated operation cost: {value, microbench when the effect
  is microseconds}
- Bench spread: {max − min of repeated base runs}
- Runs needed per form: ~16 × (σ ÷ effect)² (Lehr rule, σ is
  the standard deviation of one run, not the spread)
- Consequence: {confirmatory | exploratory}

## Criteria

<!-- Fixed before the first measured number. The user decides.
     When the user does not decide, the agent decides and
     writes the choice and the reason here. -->

- Decided by: {user | agent}
- Primary metric: {one metric only}
- Minimum gain to adopt: {value} (a tie keeps the base)
- Guardrail metrics: {metrics declared for this bench, with
  regression limits; the template prescribes none}
- Tie-breaker: {secondary criterion when the primary ties}
- Scenarios: {list; each scenario must exercise a path where
  the forms differ}
- Workload fixed: {sizes, counts, schedules; frozen for the
  whole experiment}
- Banco: {path and format; time, RSS, and throughput in
  bit/s when the request asks for them}

Note: a derived metric is not independent evidence. If the
primary metric is time, throughput computed from time and
size adds no second proof.

## Alternatives

<!-- The list is closed for this round. A form added later
     opens a new round with a complete final measurement.
     One row per form: base first, then each alternative. -->

| Form | Level | Ref | Gates | What it does not reproduce |
|---|---|---|---|---|
| Base | complete | `{base commit}` | `{cmd}` exit `{status}` | — |
| {form A} | {complete \| prototype} | `{ref}` | {exit} | {limit} |

## Protocol

### Round 0 — Base and freeze

- [ ] Record the base commit. Confirm a clean tree.
- [ ] Write Estimate and Criteria above.
- [ ] Run the base gates. Record exit statuses.
- [ ] Create the banco. Record the base rows.

### Per alternative — implement, test, save (no macro measure)

- [ ] Start from the base commit, clean tree.
- [ ] Implement the form at the declared level.
- [ ] Feature tests: same contract tests pass on base and here.
- [ ] Implementation tests: one per invariant or risk of this
  form. Count the expensive operation; do not trust the code.
- [ ] Run the affected gates. Record exit statuses. A red gate
  ends this form as invalid.
- [ ] Update this task file before saving anything.
- [ ] Save the attempt (see Save the attempt below).
- [ ] Confirm the return to the base commit.

### Final round — measure all together, once

- [ ] Freeze every form. No code changes during the round.
- [ ] One session for all forms. Randomized or interleaved
  order. Include the base twice: the difference between the
  two base copies measures the noise of this round.
- [ ] Discard warmup runs. Repeat each form at least 3 times.
  Record medians and spreads, with the session label.
- [ ] Assert equal work counts across forms.

### Decision

- [ ] Apply the Criteria to the final-round medians only.
- [ ] Write the decision in Decision below.

## Save the attempt

Default: one branch and one git worktree per alternative.
Alternatives sit side by side, so the final round needs no
checkout dance, and no attempt can contaminate the next tree.

When the user explicitly asks for git stash instead, the
user order wins. Then, per attempt:

1. Commit the task file and the banco first. The record must
   survive the stash.
2. `git stash push -u -m "task-NNN-alt-{name}" -- {paths}`
   with explicit paths. Keep the task file out of the stash
   paths.
3. Capture the hash at once and tag it:
   `git tag task-NNN-alt-{name} <hash>`.
4. Write hash and tag in Alternatives. Never cite the index
   `stash@{n}` in this file. The index changes with each
   new stash and points to other content later.

## Results

<!-- One table per round. Label every row with its session.
     Numbers from different sessions are not comparable and
     never share one table without the session column. -->

| Round/session | Form | {primary metric} | {guardrail metrics} | Notes |
|---|---|---|---|---|
| {round 1, date} | Base | {} | {} | {} |
| {round 1, date} | Base (2nd copy) | {} | {} | noise of the round |
| {round 1, date} | {form A} | {} | {} | {} |

## Decision

- Chosen: {form, or the base} — {reason with the numbers}
- Rejected: {form} — {reason}. Reopen if: {quantitative
  condition that would change the decision}
- Indistinguishable is a result: when the primary metric
  sits inside the noise, write that, keep the base, and
  name the reopen condition.

## Discoveries

- {discovery} — test: `{test file} › {test name}`

## Files Touched

| File | Change |
|---|---|
| `path/to/file` | {what changed, briefly} |

## Final Verification

- [ ] Every form: tests and gates recorded in Alternatives.
- [ ] Final round measured in one session, base twice.
- [ ] Decision applied: chosen form applied once by its ref,
  then the full gate re-run; or base kept, nothing applied.
- [ ] Tree state named: {commit or branch} in Current State.

# TASK NNN — {Short title of the experiment}

> Status: IN PROGRESS
> Language: {language of the user}, ASD-STE100 rules (see `SKILL.md`)
> Created: {YYYY-MM-DD}
> Completed: {YYYY-MM-DD — write when Status becomes DONE}
> Reference task: {task-NNN} <!-- optional, remove if none -->

<!-- Use this template to compare alternatives by measurement.
     Flow: estimate -> criterion and bench on the base -> for each
     alternative: implement, test, save -> measure all together ->
     compare -> decide.

     The user decides the estimate, the metrics, the list of
     alternatives, and the number of rounds. If the user does not decide,
     the agent decides. The agent writes "agent" beside its choice. -->

## Current State

<!-- 2-4 lines, rewritten every session. Example: "A1 and A2 are saved.
     A3 is in progress. The final round did not run yet." -->

## Objective

<!-- 2-4 sentences: the question of the experiment, the files that
     change, and the contract that every alternative must keep. -->

## Request

<!-- Copy each prompt of the user exactly, with the date. Add a line when
     the user asks for more alternatives. -->

- {YYYY-MM-DD}: "{prompt}"

## Estimate

<!-- Always write this section. It does not block the request of the
     user. If the bench cannot see the effect, tell the user one time,
     before Phase 1.

     Rule of thumb (Lehr: 80% power, 5% significance):
     runs per alternative = 16 x (standard deviation / effect)^2
     Use the same unit for the two values. -->

- Expected effect: {value}
- Standard deviation between runs of the base: {value, from Phase 0}
- Decided by: {user | agent}

## Criterion

<!-- Write this table before the first result of an alternative. Each
     task has its own metrics.

     A metric that you calculate from another metric is not a second
     proof. Example: bit/s comes from the time and the size.

     If the criterion changes after a result, write the change and the
     reason in the Decisions Log. Then apply the new criterion to all the
     alternatives. -->

- Decided by: {user | agent}
- If there is a tie, keep the base.

| Metric | Unit | Better | Role | Limit |
|---|---|---|---|---|
| {metric} | {unit} | {lower/higher} | primary | gain of at least {x} |
| {metric} | {unit} | {lower/higher} | secondary | loss of at most {y} |

## Alternatives

<!-- The list is open. Do not delete a row.
     Status: PLANNED, SAVED, or FAILED.
     "Does not reproduce": the part of the idea that the alternative does
     not implement. Say if the bench cannot show a difference because of
     this. -->

| ID | Alternative | Ref | Gates | Does not reproduce | Status |
|---|---|---|---|---|---|
| B | Base | `{hash}` | | — | SAVED |
| A1 | {name} | `exp/task-NNN-a1` `{hash}` | | | PLANNED |

## Decisions Log

- {decision}: {reasoning}

## Checklist

### Phase 0 — Base and bench

- [ ] Make sure that `git status` is clean. If it is not, ask the user.
- [ ] Write the Estimate and the Criterion.
- [ ] Write the contract tests on the base.
- [ ] Write one bench. Give it the folder of a worktree as input.
- [ ] Commit the tests, the bench, and this file.
- [ ] Write the hash of this commit in row B.
- [ ] Run the bench on the base many times. Write the standard deviation.

### Phase 1 — Alternative A1: {name}

<!-- Make one phase for each alternative. Each alternative starts from
     the commit of row B, not from another alternative.

     Default: one branch and one worktree for each alternative.
       git worktree add ../{repo}-a1 -b exp/task-NNN-a1 {base hash}

     If the user asks for `git stash`, work in the main worktree:
       1. If the task file or the bench changed, commit only those files.
       2. git stash push -u -m "task-NNN a1"
       3. git tag task-NNN-a1 'stash@{0}'
       4. Write the hash in the table. Do not write `stash@{n}`.
       5. Make sure that `git status` is clean.
     To measure it, apply the stash on a worktree of the base:
       git worktree add ../{repo}-a1 {base hash}
       git -C ../{repo}-a1 stash apply task-NNN-a1
     A checkout of the tag does not contain the new files.
     With a stash, the first and last checklist items do not apply.

     If an alternative does not pass, write FAILED and the reason. Save
     it. Do not measure it. -->

- [ ] Create the branch and the worktree from the base commit.
- [ ] Implement the alternative.
- [ ] test: the contract tests and the tests of the alternative pass.
- [ ] gate: `{the project's real command}`
- [ ] Run the bench one time to make sure that it works.
- [ ] Commit in the branch. Write the hash in the table.

### Phase F — Final round

- [ ] Create a worktree for the base and for each SAVED alternative.
- [ ] Build each worktree.
- [ ] Run all the rounds.
- [ ] Write the results in Final Round.

## Final Round

<!-- Each round runs the base two times (B1 and B2) and each alternative,
     in random order. Do not use the numbers from the phases.

     Run the full round again if one of these changes: the list, the code
     of an alternative, the bench, or the machine. Do not copy numbers
     from an old round. Keep the old table and mark it as old.

     If you measure memory, use a new process for each run.
     The difference between B1 and B2 shows the noise. A difference that
     is not larger than the noise is a tie.
     A difference in a scenario that does not use the changed code is a
     sign of noise.
     If the bench has scenarios, make one table for each scenario. -->

- Date: {YYYY-MM-DD}
- Environment: {machine, runtime versions}
- Command: `{command}`
- Rounds: {number} (decided by {user | agent})

| ID | {primary}, median (range) | {secondary}, median (range) | vs base |
|---|---|---|---|
| B1 | | | — |
| B2 | | | noise |
| A1 | | | |

## Decision

<!-- An alternative replaces the base only if all these are true:
     - It passes the gates.
     - Its gain in the primary metric reaches the limit.
     - Its gain is larger than the noise.
     - No secondary metric goes past its limit.
     The user can choose for another reason, for example the design of
     the API. Write that reason.

     Do not merge or apply an alternative without an order of the user,
     unless the request includes that step. After you apply it, run the
     gates and the final round again. -->

- Chosen: {base | ID}
- Reason: {reason}

| Rejected | Reason | Reopen if |
|---|---|---|
| {ID} | {reason} | {measurable condition} |

## Discoveries

<!-- If you fix a defect in a saved alternative, save it again. Then run
     the full final round again. With a stash, use a new tag with the
     suffix `-v2`. Keep the old tag. -->

- {discovery} — test: `{test file} › {test name}`

## Files Touched

| ID | File | Change |
|---|---|---|
| A1 | `path/to/file.ts` | {what changed} |

## Subtasks

<!-- Only present if the task was split. If one session cannot hold the
     work, use one subtask for each alternative. The parent keeps the
     criterion, the table of alternatives, and the final round. -->

| Subtask | File | Status |
|---|---|---|
| {name} | `tasks/task-NNN-S-{name}.md` | IN PROGRESS |

## Final Verification

- [ ] Each ref in Alternatives resolves: `git rev-parse {ref}`
- [ ] A commit or a tag holds the changes of each worktree.
- [ ] Remove the worktrees: `git worktree remove --force {folder}`
- [ ] Keep the branches and the tags.
- [ ] Full project gate on the main worktree: `{ci command}`
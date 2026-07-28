---
name: tactician-execute
description: Executes an approved Tactician v2 plan with deterministic resume state, targeted phase gates, and one final repository verification sequence. Never commits or archives.
metadata:
  argument-hint: <AA-ticket-short-slug> [phased|pauseless]
---

# Tactician: Execute v2

Execute the approved plan exactly, persist every task and gate transition, and finish only when acceptance evidence and repository-required final gates pass.

## Compatibility and ticket safety

Validate the ticket with:

```regex
^AA-[0-9]+-[a-z0-9]+(?:-[a-z0-9]+)*$
```

Reject unsafe path input. Require canonical `.tactician/` and the existing ticket directory to be real non-symlink directories, with the ticket directory's canonical parent exactly `.tactician/`. Require `plan.md` to be a regular non-symlink file directly inside that directory, then read it in full. If `**Tactician Version:** 2` is missing or different, halt:

```text
This executor accepts Tactician v2 plans only. Run /tactician:plan <ticket> and explicitly replace the legacy plan with v2.
```

Never infer or migrate legacy state.

## Common validation

For every invocation:

1. Plan ticket matches the request; plan and index contain the same status.
2. Status is `planned`, `in_progress`, or `blocked` only for routing below.
3. Approval revision is positive and fingerprint is present.
4. Recompute the fingerprint with the plan's exact canonicalization algorithm; it matches.
5. No unresolved `TACTICIAN` annotations or blocking questions remain.
6. Current branch matches the approved branch.
7. Checklist state is valid: IDs are unique/ordered, at most one item is `[~]`, and no completed phase contains an earlier unchecked item.
8. Resume target is the earliest incomplete Task, Gate, Approval, or Final Gate. Completed implementation with pending final gates resumes finalization.

### New execution

For status `planned`, also validate the full schema, acceptance mappings, one Gate/Approval per phase, protected approvals, repository verification contract, base commit, files in scope, and cited evidence. Recompute current worktree state and compare it with the fingerprinted approval digest/paths; inspect and classify every difference as expected, non-material, or material. On material drift, atomically set plan/index to `plan_draft`, clear the fingerprint, record the drift, and halt for replanning.

Choose mode from the optional invocation argument. If omitted, default to `phased`; `pauseless` must be explicit.

Before editing source, persist mode, current HEAD as `Start Commit`, `Validated Approval Revision`, and baseline/last-checkpoint paths and digests. Only after all initialization fields are durable, atomically set plan/index to `in_progress`. If a crash leaves status `planned`, initialization may be safely recomputed; `in_progress` with missing fields is blocked for reconciliation.

Compute every worktree digest exactly as the planner's approval digest: SHA-256 raw unstaged and staged binary diffs; hash bytewise-sorted untracked entries encoded as `<decimal-byte-length>:<path-bytes>\0<lowercase-content-sha256>\n`; then hash UTF-8 manifest bytes exactly `head=<full-sha>\nunstaged=<hash>\nstaged=<hash>\nuntracked=<hash>\n`. Store lowercase hexadecimal plus sorted human-readable paths. Never copy untracked contents into the plan.

### Resume

For status `in_progress`, first compare current HEAD, worktree paths, and digest with the last checkpoint:

- Exact match: continue without repeating full schema/evidence analysis.
- Difference: inspect only changed paths and reconcile them with completed and `[~]` tasks.
- Expected execution change: record and continue.
- Unrelated behavior-neutral change: record and continue.
- Material unexpected drift: set plan/index to `blocked`, record the reason, and halt for planning.
- Branch, fingerprint, or structural inconsistency: run full pre-flight; do not guess.

### Blocked routing

- Verification failure: on `retry <gate>` or confirmation that the external issue is resolved, retain failure history, clear the active blocker, atomically set plan/index to `in_progress`, and resume at that Gate.
- Drift, ambiguity, protected-boundary, or plan failure: return to `/tactician:plan`; do not resume execution directly.
- Manual verification pending: when the evidence can be performed, clear the blocker, atomically set plan/index to `in_progress`, and resume the Acceptance gate.

Pauseless mode removes only continuation pauses. It never bypasses verification, blockers, or repository ask-first boundaries.

## Decision boundary

The executor may decide only local, reversible details within approved scope that clearly follow an existing repository pattern.

Halt for any unapproved change involving behavior, acceptance, scope, architecture, dependencies, API contracts, persistence, DI/Koin, navigation, consent/privacy, repository ask-first areas, or non-mechanical files outside scope.

A protected change is executable only when its `Protected Changes` row contains exact scoped approval evidence. Generic `approved` is insufficient. Otherwise set plan/index to `blocked` and return to planning. Never use “conservative” as permission for a material decision.

## Task loop

For the earliest incomplete Task:

1. Mark it `[~]` and update `Current Item`.
2. Make only the approved change and required tests, following repository instructions.
3. Run a task-level check only when explicitly planned or when the task creates a coherent build/test boundary. Do not compile after every task by default.
4. On success, mark it `[x]`, clear `Current Item`, and update last-checkpoint paths/digest.
5. If interrupted or blocked, leave `[~]` and record the exact resume state.

Return one compact line per completed task; do not print banners, full plans, or successful logs.

## Phase gate

After a phase's Tasks are `[x]`:

1. Mark its Gate `[~]`.
2. Run exactly the approved targeted commands and observable checks; do not substitute remembered commands.
3. Follow approved output capture. Report concise success; on failure, show the primary error plus bounded tail or log path.
4. Record results under `Gate Results`.
5. Mark the Gate `[x]` and update the checkpoint only when every check passes.

For an implementation-caused failure, attempt one focused in-scope correction and rerun. If it still fails or the cause is external/unclear, keep the Gate `[~]`, set plan/index to `blocked`, record command/result/diagnosis/log, and halt. Mandatory gates have no skip path.

### Continuation approval

- `phased`: leave Approval `[ ]` and wait for exact `continue`. Then mark it `[x]`, record approval evidence, update the checkpoint, and proceed. A material change request returns to planning.
- `pauseless`: mark Approval `[x]`, record `not required — pauseless mode` under `Approval Results`, update the checkpoint, and continue.

A resumed phased run waiting on Approval continues waiting.

## Final verification

After all phase Tasks, Gates, and Approvals are `[x]`, process Final Gates in order:

1. **Build:** exact Build contract command
2. **Tests:** exact Tests contract command
3. **Quality:** complete Quality command, including repository-required lint or analysis
4. **Acceptance:** individual automated/manual evidence for every criterion

Mark each `[~]` before running, record bounded evidence, then mark `[x]` and update the checkpoint only on success. A failed final gate becomes `blocked` and cannot be waived into `done`.

If required manual evidence is unavailable, set `blocked` with `manual verification pending`; do not claim completion.

## Completion

Only when every Task, Gate, Approval, and Final Gate is `[x]` and every acceptance row has evidence:

1. Set plan/index status to `done`.
2. Clear current item and blocker.
3. Return:

```text
Execution complete: <ticket>
Tasks: <M>/<M>; phase gates: <N>/<N>; final gates: 4/4
Acceptance criteria: <A>/<A> verified
No commits were made.
After merge/shipping: /tactician:archive <ticket>
```

Do not stage, commit, expand scope, skip required checks, or archive files. Keep command output in temporary logs and return bounded summaries.

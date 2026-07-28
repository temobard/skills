---
name: tactician-plan
description: Produces and explicitly approves a lean Tactician v2 implementation plan with traceable acceptance criteria, persisted gates, and repository-derived verification.
metadata:
  argument-hint: <AA-ticket-short-slug> [task-description]
---

# Tactician: Plan v2

Turn reviewed evidence into the approved implementation contract. Never modify implementation source during this phase.

## Compatibility and ticket safety

Validate tickets with:

```regex
^AA-[0-9]+-[a-z0-9]+(?:-[a-z0-9]+)*$
```

Reject unsafe path input. Require canonical `.tactician/` to be a real non-symlink workspace directory; create the ticket directory only under it when needed, then require a real non-symlink ticket directory whose canonical parent is exactly `.tactician/`. Any existing `research.md` or `plan.md` must be a regular non-symlink file directly inside that directory.

A v2 plan declares `**Tactician Version:** 2`. For a v1 or unversioned plan, offer only:

```text
This is not a Tactician v2 plan. Type `replace with v2` to create a new v2 plan from current evidence, or cancel.
```

Never infer or migrate missing v2 state.

## Pre-flight

1. Read repository instructions, current branch/commit, relevant worktree changes, and available ticket context.
2. Load `research.md` when present:
   - Require v2. If `blocked`, halt.
   - Resolve every blocking question before approval.
   - Check branch, base commit, evidence paths, and relevant drift. Material drift requires refreshed research.
   - With no blockers, set research status to `research_reviewed`; invoking this skill is the review transition.
3. Without research, require `plan without research: <reason>` and record the reason.
4. Handle an existing v2 plan by status:
   - `plan_draft`: resume review and keep the index at `plan_draft`.
   - `planned`: an explicit revision request resets it to `plan_draft`, clears its fingerprint, and requires approval again.
   - `in_progress`: require explicit confirmation to stop execution and replan; preserve execution history, reset to `plan_draft`, and clear the fingerprint.
   - `blocked`: verification-only blockers return to `/tactician:execute`; drift, ambiguity, protected-boundary, or plan blockers may transition to `plan_draft` on an explicit replanning request. Preserve blocker history and clear the fingerprint.
   - `done`, `abandoned`, or `archived`: refuse overwrite; use a new ticket.
5. Once `plan.md` exists, it is status-authoritative. Set the index to `plan_draft` when creating, resuming, or revising a draft. Reconcile any artifact/index disagreement before continuing.

## Clarify only blockers

Infer task description, acceptance criteria, scope, and constraints from the invocation, ticket, reviewed research, and repository instructions. Present the inferred contract concisely. Ask one batched question only for unresolved decisions that prevent a precise plan.

Do not approve while product, architecture, dependency, privacy, navigation, DI, public API, protected-boundary, or acceptance decisions remain unresolved.

## Discover verification

Follow repository instructions to discover the current build, test, and quality sources of truth. When CI is authoritative, record each exact command with its step/job name. Discover coverage only when repository policy or an acceptance criterion requires it.

Distinguish:

- **Targeted feedback:** affected-module, named-test, or observable checks at meaningful phase boundaries
- **Mandatory final gates:** exact repository/CI build, test, and quality commands

Do not guess task names. If a targeted command cannot be verified, omit it. Include required flags, output capture, and bounded failure reporting. A phase gate must not repeat a mandatory final-gate command unless the plan records why the duplicate is necessary.

## Generate the complete draft

Write `.tactician/<ticket>/plan.md` with tasks and gates included in the initial review:

```markdown
# Plan: <title>

**Tactician Version:** 2
**Status:** plan_draft
**Approval Fingerprint:** pending

<!-- TACTICIAN APPROVAL PAYLOAD START -->
**Ticket:** <ticket>
**Date:** <YYYY-MM-DD>
**Branch:** <branch>
**Base Commit:** <short-sha>
**Approval Worktree Digest:** <lowercase-sha256>
**Approval Worktree Paths:** <sorted paths or `none`>
**Research Basis:** `research.md` at <sha> | bypassed: <reason>
**Approval Revision:** 0

## Research Basis and Drift

- Evidence used: <research sections or direct reads>
- Changes since research: <none or concise assessment>
- Remaining non-blocking questions: <items or none>

## Approach

<Concise strategy, architecture fit, and key trade-offs. Reference research instead of restating it.>

## Decisions

| Decision | Rationale | Evidence |
|----------|-----------|----------|
| <choice> | <why> | `research.md#section` or `path:line` |

## Files in Scope

| File | Change | Reason |
|------|--------|--------|
| `path/File.kt` | Modify | <specific delta> |

## Protected Changes

| ID | Area | Exact planned change | Approval evidence |
|----|------|----------------------|-------------------|
| PC1 | Koin / navigation / privacy / dependency / public API | <change or `None`> | <exact scoped approval or `Not required`> |

## Acceptance and Verification

| ID | Acceptance criterion | Tasks | Evidence required |
|----|----------------------|-------|-------------------|
| AC1 | <objective result> | 1.2, 2.1 | <named automated test or manual check> |

## Out of Scope

- <explicit boundary>

## Risks and Stop Conditions

- Risk: <risk and mitigation>
- Stop when: <condition requiring user decision or replanning>

## Repository Verification Contract

| Gate | Source | Command | Expected |
|------|--------|---------|----------|
| Build | <CI step/job> | `<exact command and required flags>` | Exit 0 |
| Tests | <CI step/job> | `<exact command and required flags>` | Exit 0 |
| Quality | <CI step/job> | `<exact command and required flags>` | Exit 0 |

Output handling: <repository-required log capture and bounded failure output>.

## Todo List

### Phase 1: <name>

<Outcome of the phase.>

- [ ] Task 1.1: <specific actionable change>
- [ ] Task 1.2: Add or update `<TestClass>` for <named cases>
- [ ] Gate 1: Run <targeted commands or observable checks>
- [ ] Approval 1: Required in phased mode after Gate 1 passes

**Gate 1 commands:**
- `<verified targeted command or non-command check>`

**Expected:** <objective result>

### Phase 2: <name>

- [ ] Task 2.1: <specific actionable change>
- [ ] Gate 2: Run <targeted commands or observable checks>
- [ ] Approval 2: Required in phased mode after Gate 2 passes

**Gate 2 commands:**
- `<verified targeted command or non-command check>`

**Expected:** <objective result>

## Final Verification

- [ ] Final Gate — Build: run the Build command from the verification contract
- [ ] Final Gate — Tests: run the Tests command from the verification contract
- [ ] Final Gate — Quality: run the Quality command from the verification contract
- [ ] Final Gate — Acceptance: record evidence for every acceptance criterion
<!-- TACTICIAN APPROVAL PAYLOAD END -->

## Execution Record

**Mode:** not_selected
**Current Item:** none
**Validated Approval Revision:** none
**Start Commit:** not_recorded
**Baseline Worktree Digest:** not_recorded
**Baseline Worktree Paths:** not_recorded
**Last Checkpoint Worktree Digest:** not_recorded
**Last Checkpoint Worktree Paths:** not_recorded
**Blocker:** none

### Gate Results

| Gate | Result | Evidence |
|------|--------|----------|

### Approval Results

| Approval | Result | Evidence |
|----------|--------|----------|

### Acceptance Evidence

| ID | Result | Evidence |
|----|--------|----------|
```

## Plan quality rules

- Keep prose short and reference research instead of repeating it.
- Every business-logic change requires unit-test tasks naming the test class and cases; follow repository conventions.
- Wiring, manifest, resource, and layout-only changes need tests only when behavior warrants them.
- Every criterion maps to tasks and evidence; every phase has one meaningful gate.
- Add task-level checks only at coherent build/test boundaries.
- Include only minimal API shapes or pseudocode needed to remove ambiguity.

## Annotation and approval

After writing the draft, return its path and a short summary; do not print the plan.

Recognize annotations whenever they exist or the user asks to review/update the plan; `address notes` remains an optional alias, not a required command:

```markdown
<!-- TACTICIAN: change ... -->
<!-- TACTICIAN QUESTION: ... -->
<!-- TACTICIAN SUGGESTION: ... -->
```

Apply clear binding notes in one batch, answer questions, evaluate suggestions, ask about ambiguity instead of guessing, remove resolved annotations, and return only a concise delta. Keep status `plan_draft` until explicit approval.

For each protected change requiring repository ask-first approval, obtain and record a separate scoped response such as:

```text
approve PC1: <exact change>
```

Generic plan approval does not satisfy protected approval.

Only the exact word `approved` finalizes the plan. On approval:

1. Confirm no annotations, blockers, or missing protected approvals remain.
2. Validate v2 schema, unique ordered IDs, phase gates, acceptance mappings, and verification contract.
3. Increment `Approval Revision` and capture approval-time worktree state inside the payload. Compute its digest from this exact byte manifest:
   - `head`: full HEAD SHA.
   - `unstaged`: lowercase SHA-256 of raw `git diff --binary HEAD` bytes.
   - `staged`: lowercase SHA-256 of raw `git diff --cached --binary HEAD` bytes.
   - `untracked`: lowercase SHA-256 of a byte stream built from bytewise-sorted `git ls-files --others --exclude-standard -z` paths; for each path append `<decimal-byte-length>:<path-bytes>\0<lowercase-content-sha256>\n`.
   - Build UTF-8 bytes exactly as `head=<value>\nunstaged=<value>\nstaged=<value>\nuntracked=<value>\n`; SHA-256 those bytes and store lowercase hexadecimal. Record sorted human-readable paths separately.
4. Compute `Approval Fingerprint`:
   - Require exactly one START and END marker; extract content strictly between them, excluding marker lines.
   - Decode/encode UTF-8 and normalize CRLF or CR to LF.
   - Remove trailing spaces and tabs from every line.
   - Only under `## Todo List` and `## Final Verification`, normalize checklist lines matching `^(\s*-\s*)\[(?: |~|x|X)\](\s+(?:Task [0-9]+\.[0-9]+:|Gate [0-9]+:|Approval [0-9]+:|Final Gate\b))` to `$1[ ]$2` in multiline mode. Hash every other checkbox verbatim.
   - Remove trailing newlines, append exactly one LF, hash those UTF-8 bytes with SHA-256, and store lowercase hexadecimal.
5. Set status/index to `planned`.

Checkbox and `Execution Record` updates do not change the fingerprint. Any other payload change resets status/index to `plan_draft`, clears the fingerprint, and requires approval again.

## Completion

```text
Plan approved: .tactician/<ticket>/plan.md
Version: 2; approval revision: <N>
Phases: <N>; tasks: <M>
Next: /tactician:execute <ticket>
```

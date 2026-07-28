---
name: tactician-research
description: Researches a codebase area before planning and writes a bounded, evidence-based Tactician v2 research artifact.
metadata:
  argument-hint: <AA-ticket-short-slug> [area-or-description]
---

# Tactician: Research v2

Research the current behavior, affected contracts, risks, and tests before planning. Be thorough where decisions depend on evidence, but do not recursively read unrelated code.

## Use when

- Starting a non-trivial feature, bug fix, chore, or refactor
- The affected code or behavior is not already documented in a reviewed v2 research artifact

Do not use for trivial work whose relevant code and constraints are already fully understood.

## Artifact contract

Every research artifact uses the template below and declares `**Tactician Version:** 2`. Research writes `research_draft`, `research_reviewed`, or `blocked`; later lifecycle owners may transition it to `abandoned` or `archived`. V1 or unversioned research is not valid v2 input. Never infer missing metadata.

## Pre-flight

1. Parse and validate the ticket using:
   ```regex
   ^AA-[0-9]+-[a-z0-9]+(?:-[a-z0-9]+)*$
   ```
   Reject path separators, `..`, absolute paths, whitespace, and option-like values.
2. Require canonical `.tactician/` to be a real non-symlink directory inside the workspace. Create the ticket directory only under that parent, then require it to be a real non-symlink directory whose canonical parent is exactly canonical `.tactician/` before writing.
3. Read repository instructions and available ticket context first. Use repository-provided ticket tooling when available.
4. Record the current branch, short commit SHA, and whether the worktree has relevant changes.
5. If `plan.md` exists, first require it to be a regular non-symlink file directly inside the validated ticket directory, then inspect it before refreshing research:
   - `plan_draft`: research may be refreshed; keep the index at `plan_draft`.
   - `planned` or `blocked`: require an explicit replanning transition in `/tactician:plan` before refresh.
   - `in_progress`, `done`, `abandoned`, or `archived`: refuse refresh for this ticket.
6. Before reading or replacing `research.md`, require it (when present) to be a regular non-symlink file directly inside the validated ticket directory.
7. If `research.md` exists:
   - Valid v2 `research_draft`: refresh directly when the invocation clearly requests the same scope; ask only when scope or intent differs materially.
   - `research_reviewed`: refresh only when relevant drift or new evidence exists; otherwise report that no refresh is needed.
   - V1 or unversioned: require explicit confirmation to replace it with v2; never append or consume it silently.

## Clarify only missing information

Infer scope and constraints from the invocation, ticket, repository instructions, and existing artifacts. Present a concise summary of what is understood. Ask one batched question only for unresolved blockers. Do not mechanically ask a fixed questionnaire.

## Research boundary

### Read completely

- Files likely to change
- Tests defining their behavior
- Critical entry points and the end-to-end affected path
- Direct dependencies that control relevant behavior
- Repository architecture or policy documents governing the area

### Inspect selectively

- Callers needed to assess compatibility
- Shared abstractions and adjacent implementations used as patterns
- Transitive dependencies only when they affect a planned decision

Use structural search or dependency tools to map breadth before opening distant files. Do not follow every caller and callee recursively.

Research is sufficient when all of these are known:

1. Current behavior and data flow
2. Affected contracts, files, and likely blast radius
3. Existing conventions and protected repository boundaries
4. Tests that preserve current behavior and tests likely to change
5. Material risks and edge cases
6. Blocking decisions still requiring input

If a critical file cannot be read or the scope is too broad to answer these, set status to `blocked`. Non-critical omissions may remain with explicit limitations and reduced confidence.

## Write `research.md`

Create or replace `.tactician/<ticket>/research.md` with this structure:

```markdown
# Research: <title>

**Tactician Version:** 2
**Ticket:** <ticket>
**Date:** <YYYY-MM-DD>
**Status:** research_draft
**Branch:** <branch>
**Base Commit:** <short-sha>
**Worktree:** clean | relevant changes present

## Objective

<What must be understood and why.>

## Current Behavior

<Concise explanation of the affected flow and observable behavior.>

## Critical Flow

1. <Trigger and entry point>
2. <State or data transformation>
3. <Dependency interaction>
4. <Result and side effects>

## Key Evidence

| Path / Symbol | Evidence | Why It Matters |
|---------------|----------|----------------|
| `path/File.kt` | <observed behavior> | <decision or risk supported> |

## Constraints and Conventions

- <Repository rule or established pattern>

## Test Landscape

- Existing coverage: <tests and behavior>
- Missing risk coverage: <behavior requiring tests>

## Risks and Gotchas

- <Concrete risk with evidence>

## Coverage

### Read Completely
- `path/File.kt`

### Inspected Selectively
- `path/File.kt` — <what was inspected>

### Not Inspected
- <area and reason, or `None known`>

### Blocking Gaps
- <gap, or `None`>

## Open Questions

### Blocking
- <question, or `None`>

### Non-blocking
- <question or deferred consideration, or `None`>

## Confidence

High | Medium | Low — <reason>
```

Keep the artifact decision-focused. Do not duplicate entire source files, enumerate irrelevant methods, or include speculative findings without evidence.

If blocking gaps prevent planning, set `**Status:** blocked` instead of `research_draft`.

## Update index

Ensure `.tactician/index.md` exists, then add or update exactly one row:

```markdown
| Ticket | Title | Status | Updated |
|--------|-------|--------|---------|
| <ticket> | <title> | research_draft | <YYYY-MM-DD> |
```

Use `blocked` when research is blocked. If no plan exists, the index must match the research status. If a `plan_draft` exists, keep the index at `plan_draft`; the plan is authoritative once created. Reconcile any other disagreement before reporting completion.

## Completion

Return only:

For `research_draft`:

```text
Research written: .tactician/<ticket>/research.md
Status: research_draft
Coverage: <N fully read>, <M selectively inspected>
Blocking questions: <N>
Next: review the artifact, then run /tactician:plan <ticket>; planning must resolve blockers before approval
```

For `blocked`:

```text
Research blocked: .tactician/<ticket>/research.md
Blocking gaps/questions: <N>
Next: resolve the listed blockers; do not plan yet.
```

Do not claim research is complete when blocking gaps remain.

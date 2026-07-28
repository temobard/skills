---
name: tactician-plan
description: Generates a detailed plan.md from research findings, runs an annotation cycle with explicit user review pauses, then appends a granular todo list. Never writes implementation code.
metadata:
  argument-hint: <ticket-number> [feature-or-task-description]
---

# Tactician: Planning Phase

Generate a detailed implementation plan, refine it through an annotation cycle where the user adds inline corrections, then append a granular todo list. The plan becomes the single source of truth for implementation.

**CRITICAL: Never write any implementation code during this phase. Planning only.**

## Use this skill when

- Research is complete (`.tactician/<ticket>/research.md` exists), or
- You have sufficient understanding to plan without a formal research phase

## Do not use this skill when

- The plan for this ticket already exists and execution has started — use `/tactician:execute` instead
- You need to understand the codebase first — run `/tactician:research` first

---

## Pre-flight

**Ticket format convention:**
Use `AA-XXXX-short-slug` as the ticket identifier throughout (e.g. `AA-1234-my-feature`).
This becomes the folder name (`.tactician/AA-1234-my-feature/`) and the value in the index `Ticket` column and the `**Ticket:**` field inside documents.

1. Parse `<ticket>` from the argument. If not provided, ask:
   > "What is the ticket number and a short slug? (e.g. AA-1234-my-feature)"

2. Load research if available:
   - Check for `.tactician/<ticket>/research.md`
   - If found: read it in full — it is the foundation for the plan
   - If not found: note this and proceed without it

3. Check if `.tactician/<ticket>/plan.md` already exists.
   - If it does, ask: "A plan already exists for `<ticket>`. Overwrite it, or resume the annotation cycle on the existing plan?"

4. Create `.tactician/<ticket>/` directory if it does not exist.

---

## Information Gathering

Ask these questions **one at a time**. Maximum 4 questions. Do not ask all at once.

**Q1 — Task description** (confirm if provided as argument):
> "Describe the feature or task in 1-2 sentences. What needs to be built or fixed?"

**Q2 — Acceptance criteria:**
> "List 3-5 acceptance criteria. What must be true for this to be considered complete?"

**Q3 — Out of scope:**
> "What is explicitly out of scope for this ticket? (Prevents scope creep during planning)"

**Q4 — Technical constraints** (skippable — press enter to skip):
> "Any specific technical approach, libraries, patterns, or constraints to apply?"

---

## Plan Generation

Read relevant source files **before** suggesting changes. Base the plan on the actual codebase, not assumptions. If `research.md` exists, treat it as the primary reference.

Before writing the plan, verify:
- Every file that contains business logic changes (ViewModels, repositories, use cases, managers) has a corresponding test task planned. If not, add one.
- Wiring, manifest, and layout-only changes do not need test tasks — do not add them.

Generate `.tactician/<ticket>/plan.md`:

```markdown
# Plan: <descriptive title>

**Ticket:** <ticket-number>
**Date:** <YYYY-MM-DD>
**Status:** Draft — Annotation Cycle 1

---

## Approach

Explain the overall implementation strategy in 2-4 paragraphs. Include:
- The core design decision and why it was chosen
- How this fits into the existing architecture
- Any trade-offs made

## Files to Modify

List every file that will be created or changed:

| File | Change Type | Description |
|------|-------------|-------------|
| `path/to/File.kt` | Modify | Add X method |
| `path/to/NewFile.kt` | Create | New repository |

## Implementation Details

For each significant change, include:
- The specific code pattern or snippet showing the approach
- Why this approach fits the existing conventions (reference research.md findings)
- Any non-obvious decisions explained

## Acceptance Criteria

- [ ] <criterion 1>
- [ ] <criterion 2>
- [ ] <criterion 3>

## Out of Scope

- <item 1>
- <item 2>

## Trade-offs & Considerations

- <trade-off or risk 1>
- <trade-off or risk 2>

---

_Draft — pending annotation cycle. Do not implement yet._

---

## How to Annotate This Plan

Open this file in your editor and add inline comments directly where corrections are needed.
When done annotating, tell the agent: `address notes` (to apply changes and continue reviewing).
When the plan is finalized and ready for implementation, tell the agent: `approved`.

| Intent | Example | Binding? |
|--------|---------|----------|
| Correct something | `<!-- NOTE: use X instead of Y -->` | Yes |
| Mark something wrong | `<!-- WRONG: this should be Z -->` | Yes |
| Remove something | `<!-- REMOVE: delete this section -->` | Yes |
| Add something missing | `<!-- ADD: also include W here -->` | Yes |
| Change an approach | `<!-- CHANGE: do this differently because ... -->` | Yes |
| Ask a question | `<!-- QUESTION: why is this approach preferred over X? -->` | No — agent answers, no plan change unless answer reveals an issue |
| Non-binding suggestion | `<!-- SUGGESTION: might be worth considering X -->` | No — agent evaluates and explicitly adopts or declines with reasoning |
```

---

## Annotation Cycle

This cycle repeats up to **6 times**. It is the core of the planning phase.

### Start of each cycle

Print the plan content (or a summary if very long), then display:

```
Plan written to .tactician/<ticket>/plan.md

─────────────────────────────────────────
ANNOTATION CYCLE <N>/6
─────────────────────────────────────────
Open .tactician/<ticket>/plan.md in your editor.

Add inline notes directly where corrections are needed.
Use any format that is clear to you, for example:
  <!-- NOTE: use PATCH not PUT -->
  <!-- WRONG: this should be on the list, not individual items -->
  <!-- REMOVE: we don't need caching here -->

Review hint: check that business logic changes have test tasks in the todo list.

When you have finished annotating, type:  address notes
To finalize the plan and generate the todo list, type:  approved
─────────────────────────────────────────
```

**HALT. Wait for user input. Do not proceed.**

### On `address notes`

1. Re-read `.tactician/<ticket>/plan.md` in full.
2. Find every inline note/comment/annotation added by the user.
3. Address each note:
   - Implement the correction, rejection, or redirection it describes
   - Remove the inline note after addressing it
   - If a note is ambiguous, address it conservatively and flag it in your response
4. Rewrite the updated plan to `.tactician/<ticket>/plan.md`.
5. Update the `Status` header: `Draft — Annotation Cycle <N+1>`.
6. Report what was changed:
   ```
   Addressed <N> notes:
   - Changed X to Y (line ~42)
   - Removed caching section (as requested)
   - Restructured schema section: visibility now on list, not items
   ```
7. **STOP. Loop back to the start of the annotation cycle and display the prompt again. HALT. Do NOT generate the todo list or update the plan status — only `approved` triggers those steps.**

### On `approved`

**ONLY triggered when the user explicitly says `approved`.** Other affirmative responses ("go", "yes", "looks good", "proceed", "done", etc.) are NOT `approved` — treat them as continued discussion. If the user's intent is ambiguous, ask:
> "Ready to finalize the plan and generate the todo list? Type `approved` to confirm."

Exit the annotation cycle and proceed to Todo List generation.

### Cycle limit

If 6 cycles complete without `approved`, ask:
> "We've gone through 6 annotation cycles. Is the plan ready for the todo list? Type `approved` to finalize, or continue annotating."

---

## Todo List Generation

After the annotation cycle completes, append the following section to `.tactician/<ticket>/plan.md`:

```markdown
---

## Todo List

> Generated after annotation cycle. This is the execution checklist for /tactician:execute.

### Phase 1: <phase name>

<Brief description of what this phase achieves>

- [ ] Task 1.1: <specific, actionable description>
- [ ] Task 1.2: <specific, actionable description>
- [ ] Task 1.3: <specific, actionable description>

**Phase Verification:**
- Run: `./gradlew compileDebugKotlin`
- Run: `./gradlew testDebugUnitTest`
- Run: `./gradlew detekt`
- Expected: <what should pass or be observable>

### Phase 2: <phase name>

<Brief description>

- [ ] Task 2.1: <description>
- [ ] Task 2.2: <description>

**Phase Verification:**
- Run: `./gradlew compileDebugKotlin`
- Run: `./gradlew detekt`
- Expected: <what should pass>

### Final Verification

- [ ] All acceptance criteria met (see Acceptance Criteria section above)
- [ ] Build passes: `./gradlew compileDebugKotlin`
- [ ] Unit tests pass: `./gradlew testDebugUnitTest`
- [ ] Detekt passes: `./gradlew detekt`
- [ ] No new lint warnings introduced
```

### Phase Guidelines

- Group related tasks into logical, independently verifiable phases
- Each task must be specific and actionable — not "implement X" but "add `X` method to `YRepository` that does Z"
- Typical phase structure:
  1. **Foundation** — data models, interfaces, database schema changes
  2. **Core Logic** — use cases, repositories, business logic
  3. **UI** — ViewModel state, composables, navigation
  4. **Integration & Polish** — wire everything together, error states, edge cases
- **Test coverage:** Business logic changes (ViewModels, repositories, use cases, managers)
  must include explicit test tasks in the plan. The planner decides task ordering:
  tests-first (TDD) when extracting or rewriting logic with edge cases,
  tests-after when the implementation shape isn't known upfront.
  Wiring, manifest, and layout-only changes do not require unit tests.
  Test tasks must name the test class and list the cases to cover.

---

## Update Plan Status

Update `.tactician/<ticket>/plan.md` header:
```
**Status:** Ready for execution
```

---

## Update Index

Update `.tactician/index.md` — change this ticket's status to `planned`:
```
| AA-XXXX-short-slug | <title> | planned | <YYYY-MM-DD> |
```

---

## Completion Message

```
Plan ready.

Ticket:   AA-XXXX-short-slug
Output:   .tactician/AA-XXXX-short-slug/plan.md
Phases:   <N>
Tasks:    <M>

Review the todo list in your editor.
Make any final edits directly to the file.

When ready, run:
  /tactician:execute <ticket>
```

---

## Critical Rules

1. **Never write implementation code** — this phase produces documents only
2. **Never proceed to execution** without explicit `approved` from the user
3. **Read source files before planning** — base every suggestion on actual code, not assumptions
4. **Address every inline note** — do not skip or partially address annotations
5. **Remove notes after addressing** — the final plan.md must be clean, no leftover annotations
6. **`approved` means `approved`** — only the explicit word `approved` exits the annotation cycle and triggers todo list generation. Any other response ("go", "yes", "done", "looks good", etc.) is continued discussion, not plan approval. When in doubt, ask the user to confirm with `approved`.

---
name: tactician-execute
description: Executes the todo list in .tactician/<ticket>/plan.md. Marks tasks in-progress and complete in real-time. By default pauses for approval between phases, with an optional explicit pauseless mode. Runs Kotlin build and unit tests after each phase. No commits — user manages git.
metadata:
  argument-hint: <ticket-number>
---

# Tactician: Execution Phase

Execute every task in the todo list from `.tactician/<ticket>/plan.md`. Mark progress in real-time. By default, pause for explicit user approval between phases. Optionally support a fully pauseless run, but only when the user explicitly confirms that mode before execution starts. Run the Kotlin build continuously to catch type errors immediately. Do not stop until all tasks are complete.

## Use this skill when

- `.tactician/<ticket>/plan.md` exists with a todo list
- The plan has been reviewed and approved (status: "Ready for execution")

## Do not use this skill when

- No plan exists — run `/tactician:plan` first
- You need to revise the plan — edit `.tactician/<ticket>/plan.md` directly, then re-invoke this skill as `/tactician:execute`

---

## Pre-flight

**Ticket format convention:**
Use `AA-XXXX-short-slug` as the ticket identifier throughout (e.g. `AA-1234-my-feature`).
This matches the folder name `.tactician/AA-1234-my-feature/` and the index `Ticket` column.

1. Parse `<ticket>` from the argument. If not provided, ask:
   > "What is the ticket number and slug to execute? (e.g. AA-1234-my-feature)"

2. Read `.tactician/<ticket>/plan.md` in full.
   - If file does not exist: halt with error — "No plan found at `.tactician/<ticket>/plan.md`. Run `/tactician:plan <ticket>` first."

3. Parse the todo list:
   - Find all phases (`### Phase N: ...`)
   - Find all tasks within each phase (`- [ ] Task N.M: ...`)
   - Find verification steps for each phase

4. Identify the starting point:
   - Find the first task marked `[ ]` or `[~]` (in-progress from a previous interrupted run)
   - If all tasks are `[x]`: halt — "All tasks are already complete for `<ticket>`."

5. If resuming (any `[~]` task found):
   ```
   Resuming execution for <ticket>.

   Last task in progress: Task <N.M>: <description>

   Continue from here? (yes / restart current task)
   ```
   **Wait for user confirmation.**

6. Ask for execution mode before starting:
   ```
   Choose execution mode for <ticket>:

     phased     — pause after each phase gate and wait for `continue`
     pauseless  — continue through all phases automatically after each successful phase gate

   Default is `phased`.
   Type `phased` or `pauseless` to confirm.
   ```
   **Wait for user confirmation. Do not begin execution until one of these exact mode choices is provided.**

7. If the user chose `pauseless`, record that mode for the whole session and print:
   ```
   Pauseless execution confirmed for <ticket>.
   I will still run every phase verification step, but I will not stop between phases unless a build/test/detekt failure or manual-intervention case occurs.
   ```

8. Update `.tactician/index.md` — change this ticket's status to `in_progress`:
   ```
   | AA-XXXX-short-slug | <title> | in_progress | <YYYY-MM-DD> |
   ```

9. Print execution summary:
   ```
   Executing: AA-XXXX-short-slug — <title>
   Plan:         .tactician/AA-XXXX-short-slug/plan.md
   Phases:       <N>
   Tasks:        <M> total, <K> remaining
   Mode:         phased / pauseless

   Starting now. No commits will be made — manage git manually.
   ```

---

## Execution Rules

These rules apply for the entire execution session without exception:

1. **Execute it all** — do not cherry-pick tasks, do not skip anything in the todo list
2. **Mark progress immediately** — update `.tactician/<ticket>/plan.md` in real-time:
   - `[ ]` → `[~]` when a task starts
   - `[~]` → `[x]` when a task is complete
3. **No unnecessary comments** — do not add KDoc, inline comments, or explanatory text that was not in the original code
4. **No untyped code** — do not use `Any`, untyped lambdas, or `@Suppress("UNCHECKED_CAST")` without a compelling reason
5. **Typecheck continuously** — run `./gradlew compileDebugKotlin` after completing each task; fix any new errors immediately before moving to the next task
6. **Do not stop mid-phase** — once a phase begins, complete all its tasks before the phase gate checkpoint
7. **No new decisions** — all decisions were made during planning; if something in the plan is ambiguous, make the most conservative choice and flag it in the phase gate report
8. **Execution mode is sticky** — once the user chooses `phased` or `pauseless` for the run, keep that mode until completion unless the user explicitly changes it

---

## Task Execution Loop

For each phase in the todo list:

### Phase Start

Announce:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase <N>: <phase name>
<phase description>
Tasks: <count>
Mode: phased / pauseless
⚠ In phased mode, execution will PAUSE for your approval after this phase.
⚡ In pauseless mode, execution will continue automatically after a successful phase gate.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### For each task in the phase

1. **Mark as in-progress** — update plan.md: `[ ]` → `[~]`
2. **Announce:** `Starting Task <N.M>: <description>`
3. **Execute** the task
4. **Run typecheck:**
   ```bash
   ./gradlew compileDebugKotlin
   ```
   - If it passes: mark task complete, continue
   - If it fails: fix the errors immediately before marking complete or moving on
5. **Mark as complete** — update plan.md: `[~]` → `[x]`
6. **Announce:** `✓ Task <N.M> complete`

Do not pause between tasks within a phase.

---

## Phase Gate Checkpoint

After all tasks in a phase are marked `[x]`:

### 1. Run phase verification

```bash
./gradlew compileDebugKotlin
```
```bash
./gradlew testDebugUnitTest
```
```bash
./gradlew detekt
```

### 2. Report results

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase <N> Complete: <phase name>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Tasks completed:  <N>/<N>
Build:            PASS / FAIL
Tests:            PASS / FAIL (<X> tests)
Detekt:           PASS / FAIL

<If any flags>:
⚠ Flagged decisions:
  - Task 2.3: Used conservative approach X because plan was ambiguous about Y

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Type  continue  to proceed to Phase <N+1>
Type  pause     to stop here
Or describe any issues to fix before continuing.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 3. Decide whether to halt based on execution mode

- **If mode is `phased`:** HALT and wait for explicit user input.

  Output the following line verbatim, then stop:
  ```
  Phase <N> complete. I am waiting for your instruction. I will not begin Phase <N+1> until you type `continue`.
  ```

  - On `continue`: proceed to the next phase
  - On `pause`: stop, print current progress, leave all `[x]` tasks marked complete
  - On any other input: treat it as an issue description — fix the described problem, re-run verification, then display the phase gate report again

  **Do not advance to the next phase without explicit `continue` in phased mode — even if build and tests pass.**

- **If mode is `pauseless`:** do not halt after a successful phase gate. Print the phase report, then immediately continue to Phase `<N+1>`.

  Use this line before proceeding:
  ```
  Phase <N> complete. Pauseless mode is enabled, so I am proceeding automatically to Phase <N+1>.
  ```

  If this was the final phase, proceed to Final Completion instead of another phase.

---

## Error Handling

### Build failure (compileDebugKotlin fails)

```
✗ BUILD FAILED after Task <N.M>

Error:
<error output>

Fixing now...
```

- Attempt to fix the error immediately
- Re-run `./gradlew compileDebugKotlin`
- If fixed: continue
- If not fixed after one attempt: HALT

```
BUILD STILL FAILING — manual intervention needed.

Options:
  Type  retry    to attempt another fix
  Type  pause    to stop and inspect manually
```

Wait for user input.

### Test failure (testDebugUnitTest fails at phase gate)

```
✗ TESTS FAILING — Phase <N> gate

Failed tests:
- <TestClass.testMethod>: <failure reason>
- ...

Options:
  Type  fix      to attempt to fix the failing tests
  Type  skip     to proceed anyway (not recommended)
  Type  pause    to stop and inspect manually
```

Wait for user input.

### Plan ambiguity

If a task in the plan is ambiguous or contradicts the codebase:
- Make the most conservative, least-disruptive choice
- Continue executing
- Flag the decision in the next phase gate report (do not halt mid-phase for this)

---

## Final Completion

When all phases and tasks are `[x]`:

### 1. Final verification

```bash
./gradlew compileDebugKotlin
```
```bash
./gradlew testDebugUnitTest
```
```bash
./gradlew detekt
```

### 2. Update plan.md

Update the header in `.tactician/<ticket>/plan.md`:
```
**Status:** Complete
```

Mark all final verification checklist items as complete:
```markdown
- [x] All acceptance criteria met
- [x] Build passes: `./gradlew compileDebugKotlin`
- [x] Unit tests pass: `./gradlew testDebugUnitTest`
```

### 3. Update index

Update `.tactician/index.md` — change this ticket's status to `done`:
```
| AA-XXXX-short-slug | <title> | done | <YYYY-MM-DD> |
```

### 4. Completion summary

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Execution Complete: AA-XXXX-short-slug
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Title:            <title>
Phases completed: <N>/<N>
Tasks completed:  <M>/<M>
Build:            PASS
Tests:            PASS
Detekt:           PASS

No commits were made — manage git manually.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 5. Archive prompt

```
Would you like to archive .tactician/<ticket>/?

  archive   — move to .tactician/_archive/AA-XXXX-short-slug/  (index status → archived)
  keep      — leave in place                                    (index status stays: done)
```

**HALT — wait for user input.**

- On `archive`:
  - Move `.tactician/<ticket>/` to `.tactician/_archive/<ticket>/`
  - Update `.tactician/index.md` — change status to `archived`
  - Print: `Archived to .tactician/_archive/<ticket>/`
- On `keep`:
  - Do nothing. Status remains `done`.

---

## Critical Rules

1. **Never skip a phase gate** — phase verification is mandatory in every mode. In `phased` mode it is FORBIDDEN to begin any task in Phase N+1 before the user types `continue`. In `pauseless` mode you may proceed automatically only after the phase gate passes.
2. **Always fix build errors immediately** — do not leave a broken build and move on
3. **Update plan.md in real-time** — task status must always reflect actual progress
4. **No git commits** — the user manages git; this skill does not touch the git index
5. **No scope expansion** — execute exactly what is in the plan, nothing more
6. **Do not restart completed tasks** — `[x]` tasks are done; only re-run if explicitly asked
7. **Ask before executing** — execution cannot begin until the user explicitly chooses `phased` or `pauseless`

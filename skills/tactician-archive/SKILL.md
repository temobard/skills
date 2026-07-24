---
name: tactician-archive
description: Archives a done or abandoned tactician ticket. Moves the folder to .tactician/_archive/, updates the index, and prints a confirmation. Run this after a ticket is merged or no longer needed.
metadata:
  argument-hint: <ticket-number>
---

# Tactician: Archive

Move a completed or abandoned ticket out of the active `.tactician/` workspace and into `.tactician/_archive/`. This keeps the index clean without losing the research and plan artifacts.

## Use this skill when

- A ticket's status is `done` and has been merged / shipped
- A ticket is being abandoned and you want to clear it from the active list
- You want to archive multiple tickets at once

## Do not use this skill when

- The ticket is still `in_progress` or `planned` — finish or explicitly abandon it first
- You just want to check status — read `.tactician/index.md` directly

---

## Pre-flight

1. Parse `<ticket>` from the argument. If not provided, list all tickets from `.tactician/index.md` that are `done` and ask:
   > "Which ticket(s) would you like to archive? (e.g. AA-1234-my-feature)"
   Multiple tickets may be provided as a space-separated list.

2. For each ticket:
   - Confirm `.tactician/<ticket>/` exists. If not, report: "No folder found for `<ticket>` — skipping."
   - Read the current status from `.tactician/index.md`.
   - If status is `in_progress` or `planned`, warn:
     > "`<ticket>` is still `<status>`. Archive anyway? (yes / no)"
     **Wait for confirmation before archiving.**

---

## Archive Steps

For each confirmed ticket:

### 1. Create the archive directory if needed

```
.tactician/_archive/
```

### 2. Move the ticket folder

```bash
mv .tactician/<ticket>/ .tactician/_archive/<ticket>/
```

### 3. Update index

In `.tactician/index.md`, change the ticket's status to `archived` and update the date:

```
| <ticket> | <title> | archived | <YYYY-MM-DD> |
```

---

## Completion Message

After all tickets are processed:

```
Archived <N> ticket(s):

  ✓ <ticket>  →  .tactician/_archive/<ticket>/

Index updated: .tactician/index.md
```

If any tickets were skipped (folder not found or user declined):

```
Skipped:
  - <ticket>: <reason>
```

---

## Error Handling

- If `mv` fails (permissions, already exists in archive): report the error, do not update the index for that ticket, continue with remaining tickets.
- If `.tactician/index.md` has no row for the ticket: move the folder anyway, note that the index had no entry for it.

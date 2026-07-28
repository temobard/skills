---
name: tactician-archive
description: Safely archives done or explicitly abandoned Tactician v2 tickets after validating lifecycle state, index consistency, paths, and destination collisions.
metadata:
  argument-hint: <AA-ticket-short-slug> [additional-tickets]
---

# Tactician: Archive v2

Archive ticket artifacts without deleting history. This skill alone owns folder movement and the `archived` transition. Normally archive completed work only after merge or shipping.

## Initialize safely

Accept only identifiers matching:

```regex
^AA-[0-9]+-[a-z0-9]+(?:-[a-z0-9]+)*$
```

Reject path separators, `..`, absolute paths, whitespace, shell metacharacters, and option-like values.

Before processing tickets:

1. Resolve `.tactician/` canonically; require a real non-symlink directory inside the workspace.
2. Create `.tactician/_archive/` once if absent, then resolve it canonically; require a real non-symlink directory whose parent is exactly `.tactician/`.
3. Require exactly one index row per requested ticket.

When no ticket is provided, list only `done` tickets and ask which to archive.

## Prevalidate each ticket

Set source to `.tactician/<ticket>` and destination to `.tactician/_archive/<ticket>`.

### Already archived case first

If source is absent and destination exists, report `already archived` only when all are true:

- Destination is a real non-symlink directory whose parent is exactly `_archive`
- It contains the applicable v2 artifact (`plan.md`, otherwise `research.md`) as a regular non-symlink file directly inside the destination
- Artifact status is `archived` and it contains a valid Archive Record
- The unique index row says `archived`

Any other source/destination combination requires reconciliation.

### Active source

Require:

1. Source is a real non-symlink directory whose parent is exactly `.tactician/`.
2. Destination does not exist; never merge, replace, or create nested `<ticket>/<ticket>` paths.
3. `plan.md`, otherwise `research.md`, is a regular non-symlink file directly inside source and declares `**Tactician Version:** 2`.
4. Artifact and index statuses match and are recognized.

Unknown, malformed, orphaned, or mismatched state is blocked rather than guessed.

## Authorization and transitions

### Done

Direct archive requires artifact/index status `done` and confirmation that the ticket merged/shipped. An invocation that explicitly states this is already authorization; otherwise request it once.

### Active or blocked

Statuses `research_draft`, `research_reviewed`, `plan_draft`, `planned`, `in_progress`, and `blocked` require exactly:

```text
abandon <ticket>: <reason>
```

The non-empty reason authorizes both abandonment and archival. Record:

```markdown
## Abandonment Record

- Date: <YYYY-MM-DD>
- Previous status: <status>
- Reason: <reason>
```

Set artifact/index to `abandoned`, then archive. Generic confirmation is insufficient.

### Abandoned

Require a non-empty Abandonment Record and matching `abandoned` index status. An explicit archive request authorizes movement.

## Batch preview

Prevalidate all tickets and show one compact table. Ask once only for ready tickets not already authorized by an explicit merged/shipped request, abandonment command, or abandoned-ticket archive request. Exclude blocked tickets.

```text
Ticket                  State       Action
AA-1234-first-ticket    done        archive
AA-1235-old-idea        abandoned   archive
AA-1236-active-work     blocked     reconcile
```

## Collision-safe transaction

Use `.tactician/_archive/.tactician-archive.lock/` as an atomic lock and persistent transaction journal.

If the lock already exists, do not start another archive or remove it automatically. Validate its journal as data, show the recorded ticket/phase/source/destination, and require exact `recover archive`. Recovery must either finish a provably consistent moved transaction or restore it from the journal backups; remove the stale lock only after every record is reconciled.

For a confirmed batch:

1. Atomically create the lock directory.
2. For each ticket, create `.tactician-archive.lock/<ticket>/` and persist before moving:
   - Ticket, source, destination, artifact path, previous status, original index row, and phase `prepared`
   - Source directory device/inode identity
   - Complete artifact backup plus its SHA-256
3. Under the lock, recheck canonical source, destination absence, state, and authorization. Move with validated variables and quoted operands:
   ```bash
   mv -- "$source" "$destination"
   ```
   Set journal phase to `moved`.
4. Immediately postvalidate source identity and layout:
   - Success only when source is absent and the exact destination has the recorded device/inode.
   - If `<destination>/<ticket>` has that identity, an external destination collision occurred. Move only that verified nested source directory back when the original source path is free; never move or delete the external destination.
   - Any other layout is blocked for explicit recovery.
5. Append an Archive Record, set artifact status to `archived`, update the existing index row, advance the journal after each step, and confirm folder/artifact/index agreement.
6. On failure, use the persisted backup to restore the complete artifact and exact original index row. Move back only the directory whose device/inode matches the recorded source. Report whether rollback fully succeeded.
7. Continue independent tickets only while lock and archive state remain valid. After every journal record is `complete` or fully rolled back, remove the lock in finally-style cleanup; report cleanup failure.

The lock prevents cooperating races; persistent journaling makes crash recovery possible; identity-based postvalidation prevents moving an unrelated collision directory.

## Completion

```text
Archived:
- <ticket> → .tactician/_archive/<ticket>

Already archived:
- <ticket>

Skipped or blocked:
- <ticket>: <reason>
```

Never delete artifacts, create duplicate archive folders, or remove historical index rows.

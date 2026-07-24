# Changelog

All notable changes to this skills repository.

---

## Unreleased — Repository created, tactician v1 added

**Files:** `skills/tactician-research`, `skills/tactician-plan`, `skills/tactician-execute`, `skills/tactician-archive`

Extracted the existing Tactician skill suite (v1) out of the wetter-com project into this
standalone, general-purpose skills repository. History below is carried over from the
suite's prior changelog to preserve context on how it evolved before extraction.

---

## 2026-02-27 — Add tactician-archive skill

**File:** `tactician-archive/SKILL.md` (new file)
**Reason:** No dedicated command existed for archiving done tickets. The only archiving
mechanism was a prompt offered at the end of `/tactician:execute`, which didn't help for
tickets already marked `done` or tickets being abandoned mid-flight.

### What it does

- Invoked as `/tactician:archive <ticket>`
- Accepts space-separated list of tickets for batch archiving
- Warns and asks for confirmation if a ticket is still `in_progress` or `planned`
- Moves `.tactician/<ticket>/` to `.tactician/_archive/<ticket>/`
- Updates `index.md` status to `archived`
- Reports skipped tickets with reasons

---

## 2026-02-26 — Add test coverage guidance to tactician-plan

**File:** `tactician-plan/SKILL.md`
**Reason:** Test coverage for business logic was not enforced during planning. The only
guidance was a single TDD-only bullet that treated testing as optional and said nothing
about scope, ordering, or specificity.

### Changes

**A. Planner self-check (before plan generation template)**

Added a verification step requiring the planner to confirm that business logic changes
have test tasks before writing the plan. Wiring/manifest changes are explicitly excluded.

**B. Annotation cycle review hint**

Added a line to the annotation cycle prompt reminding the reviewer to check for missing
test tasks.

**C. Phase Guidelines — replaced TDD bullet**

Replaced the narrow "TDD: if tests should be written..." bullet with broader test coverage
guidance covering business logic (ViewModels, repositories, use cases, managers), task
ordering (tests-first vs. tests-after), and a requirement that test tasks name the test
class and list the cases to cover.

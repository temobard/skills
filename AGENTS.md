# Conventions for this repository

## Structure

- One skill per folder under `skills/`, named after the skill (kebab-case).
- Each skill folder contains a single `SKILL.md`. Supporting files (scripts, references) live alongside it inside the same folder if a skill needs them.
- No category subfolders (e.g. `engineering/`, `deprecated/`) — flat `skills/<name>/` only.

## Content

- Write skill instructions host-neutral. Don't assume a specific CLI, tool-calling convention, or file layout unless the skill's purpose requires it (e.g. a skill specifically about a host's own mechanics).
- Frontmatter: `name` and `description` at minimum, matching the folder name.
- Prefer concrete, testable instructions over vague guidance — a skill should produce the same outcome regardless of which agent invokes it.

## Versioning

- The `skills/` tree holds only the current, active version of each skill.
- If a skill needs a breaking rewrite, don't run two active versions side-by-side under different names unless there's an explicit reason both need to stay invocable at once. Default: replace the active version, keep the old one as a reference snapshot (not auto-discovered), and record the change in `CHANGELOG.md`.

## Changelog

- Record what changed, when, and why in `CHANGELOG.md` — not per-skill changelogs.

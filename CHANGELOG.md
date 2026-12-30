# Changelog

## 0.1.0 - 2026-12-30

First release.

- PreToolUse hook that denies `Write`, `Edit`, `MultiEdit`, `NotebookEdit` and `Bash` calls whose
  new text contains hidden or invisible characters, with `VEILCHECK_ALLOW` to permit chosen kinds.
- `/veilcheck:scan` to list hidden characters already in a repository.
- `/veilcheck:pinlag` and `/veilcheck:fixpick` skills.
- Bundles termveil 0.1.0.

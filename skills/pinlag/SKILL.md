---
name: pinlag
description: Check this repository's GitHub Actions workflows for AI coding agent actions (such as claude-code-action or run-gemini-cli) pinned to a version covered by a published security advisory, including full commit SHA pins that Dependabot does not check. Use when the user asks whether their workflows or agent actions are vulnerable, outdated or safely pinned.
argument-hint: "[path ...]"
allowed-tools: Bash(pinlag:*), Bash(uvx:*), Bash(pipx:*)
---

Use [pinlag](https://github.com/AhmadBinTahir/pinlag). It works offline from bundled advisory data.

1. Find a way to run it, in this order, and use the first that works:
   - `pinlag --version` (already installed)
   - `uvx --from git+https://github.com/AhmadBinTahir/pinlag pinlag --version`
   - `pipx run --spec git+https://github.com/AhmadBinTahir/pinlag pinlag --version`

   The last two download pinlag from GitHub. Ask the user before running either. If none is
   available, tell the user to install it with
   `python -m pip install git+https://github.com/AhmadBinTahir/pinlag` (Python 3.10 or later).

2. Scan the paths the user gave, or the repository if they gave none:

   ```bash
   pinlag $ARGUMENTS --format json
   ```

   With no path, pinlag reads `.github/workflows` and every `action.yml` below the current
   directory. Exit status 1 means a finding matched the default `--fail-on affected,invalid`;
   2 means bad input or nothing to scan.

3. Report each finding with its file, line, action, version and status. Statuses: `affected`
   (in an advisory's affected range), `disputed`, `unknown` (never treat as safe), `mismatch`
   (the `# v1.2.3` comment does not match the pinned SHA), `invalid` (could not be parsed).
   For `affected`, say which advisory and the first fixed version, and offer to update the pin to
   that release's full commit SHA with a version comment.

Add `--online` only if the user agrees: it refreshes advisories from api.github.com.

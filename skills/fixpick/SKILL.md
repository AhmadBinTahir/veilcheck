---
name: fixpick
description: Choose which version to upgrade a vulnerable PyPI or npm dependency to. Checks whether the minimum fixed version is itself covered by another advisory, whether an advisory changed its fix after publication, and which release clears every known advisory. Use when the user asks to fix vulnerable dependencies, respond to npm audit, pip-audit or Dependabot alerts, or pick a safe version for requirements.txt, package-lock.json, pnpm-lock.yaml, yarn.lock, poetry.lock or uv.lock.
argument-hint: "[path ... | -p name==version | -p name@version]"
allowed-tools: Bash(fixpick:*), Bash(uvx:*), Bash(pipx:*)
---

Use [fixpick](https://github.com/AhmadBinTahir/fixpick). It sends package names and versions to
api.osv.dev, pypi.org, registry.npmjs.org and api.github.com.

1. Find a way to run it, in this order, and use the first that works:
   - `fixpick --version` (already installed)
   - `uvx --from git+https://github.com/AhmadBinTahir/fixpick fixpick --version`
   - `pipx run --spec git+https://github.com/AhmadBinTahir/fixpick fixpick --version`

   The last two download fixpick from GitHub. Ask the user before running either. If none is
   available, tell the user to install it with
   `python -m pip install git+https://github.com/AhmadBinTahir/fixpick` (Python 3.11 or later).

2. Run it on what the user named, or on the lockfiles in the current directory:

   ```bash
   fixpick $ARGUMENTS --format json
   ```

   Single packages: `-p requests==2.19.0` (PyPI) or `-p lodash@4.17.15` (npm). Exit status 1
   means findings, 2 means bad input or a failed request. The history check makes two
   api.github.com requests per advisory; if it reports a rate limit, suggest setting `GITHUB_TOKEN`
   or add `--no-history`.

3. For each finding, recommend `recommended` (clear of every known advisory) over `minimum_fix`
   when they differ, and say why: name the advisories in `minimum_fix_advisories`. If
   `recommended_same_major` differs from `recommended`, offer it as the smaller change. If a
   revision lists the version in use in `first_fix_now_affected`, say plainly that the earlier
   upgrade did not fix the problem. List `unfixed` advisories separately: upgrading cannot clear
   them.

4. Only change version pins if the user asks. Then update the lockfile with the project's own
   package manager rather than editing it by hand, and run the tests.

Git hooks for local safety
==========================

This repository includes a local Git hook in `.githooks/pre-push` that blocks `git push` by default to help you avoid accidentally uploading work to the remote (for example while fixing issues locally).

How it works
-----------
- The hook exits non-zero, which prevents the push.
- To allow a single push, set the environment variable `ALLOW_GIT_PUSH=1` when running `git push`.

Examples (PowerShell)
---------------------
# Allow a single push in PowerShell:
$env:ALLOW_GIT_PUSH = '1'; git push origin main; Remove-Item Env:\ALLOW_GIT_PUSH

Examples (Git Bash / Linux / macOS)
----------------------------------
# Allow a single push:
ALLOW_GIT_PUSH=1 git push origin main

To remove or edit the hook
--------------------------
- To stop blocking pushes permanently, run:
  git config core.hooksPath ""  # resets to default .git/hooks
- Or edit `.githooks/pre-push` if you want a more permissive rule.

Notes
-----
- This hook only runs locally on your machine and is not committed into the remote's hooks. If you clone the repo elsewhere you'll need to copy/enable the hook again or set core.hooksPath.
- If your environment or CI performs pushes, make sure to run them with `ALLOW_GIT_PUSH=1` or configure those systems appropriately.

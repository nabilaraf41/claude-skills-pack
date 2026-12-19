---
name: ci-failure-explainer
description: Reads a failed CI log (GitHub Actions, GitLab CI and similar), finds the first real error, explains it in plain words and proposes the smallest fix. Use when the user pastes a CI log, says "the build is red" or "the action failed", or shares a link to a failed run.
---

# CI failure explainer

## Steps

1. Get the log. With the GitHub CLI: `gh run list --limit 5`, then `gh run view <id> --log-failed`. Otherwise use what the user pasted.
2. Find the **first** real error, not the last line. Later errors are often caused by the first one. Skip warnings and the generic "Process completed with exit code 1".
3. Sort it into one kind:
   - the code is broken (test fails, compile error, lint error): it would fail on the user's machine too
   - the environment differs (missing secret, wrong runtime version, a tool not installed, path or case-sensitivity on Linux)
   - flaky or external (network timeout, rate limit, service down): rerun first
4. Say whether it fails locally too, and give the exact command to check (`npm test`, `pytest -x tests/test_x.py`).
5. Propose the smallest fix: a code change, a workflow change (show the YAML lines), or a rerun.

## Rules

- Quote the 3 to 10 log lines that prove the cause, no more.
- Secrets never show in logs (they appear as `***`). An empty or missing secret usually shows up as an auth error.
- Pull requests from forks don't get the repo's secrets; say so when that fits.
- Don't suggest `continue-on-error` or skipping tests to make it green.

## Examples

**Input** (from `gh run view --log-failed`)

```
test  Run pytest
test  ImportError while importing test module '/home/runner/work/app/tests/test_api.py'.
test  E   ModuleNotFoundError: No module named 'requests'
test  ##[error]Process completed with exit code 2.
```

**Output**

The tests can't start because the `requests` package isn't installed on the runner. It works on your machine because you installed it there by hand, so it never made it into `requirements.txt`.

Fix: add `requests` to `requirements.txt` (pin the version you have: `pip show requests`), and check the workflow installs it before testing:

```yaml
- run: pip install -r requirements.txt
- run: pytest
```

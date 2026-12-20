---
name: ci-workflow-writer
description: Writes a GitHub Actions workflow that installs, lints and tests the project on every push and pull request, using the project's own commands. Use when the user asks to "add CI", "set up GitHub Actions", "run tests on every PR", or wants a test badge.
---

# CI workflow writer

## Steps

1. Find how the project is built and tested today: `package.json` scripts, `pyproject.toml` / `requirements.txt`, `Makefile`, `Cargo.toml`, `go.mod`, and any test folder. Use those exact commands; don't invent new ones.
2. Find the runtime version: `.nvmrc`, `engines`, `requires-python`, `rust-toolchain`. Default to the current LTS / stable if nothing says.
3. Write `.github/workflows/test.yml`:
   - `on: [push, pull_request]`
   - `actions/checkout@v4`, then the official setup action (`actions/setup-node@v4`, `actions/setup-python@v5`, ...) with dependency caching turned on
   - install, then lint (only if the project already has a linter), then test
4. Add the badge line for the README: `![tests](https://github.com/<owner>/<repo>/actions/workflows/test.yml/badge.svg)`.
5. Tell the user to push and check the Actions tab; if it fails, read the log before changing anything.

## Rules

- Keep it to one job unless the project really needs a matrix (a library supporting several versions).
- `permissions: contents: read` at the top; nothing more unless a step needs it.
- No secrets in the workflow file. Tests that need a key should be skipped when it's missing.

## Examples

**Input:** a Python project with `requirements.txt`, tests run locally with `python -m pytest`, `requires-python = ">=3.10"`.

**Output**

```yaml
name: tests
on: [push, pull_request]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt
      - run: python -m pytest
```

---
name: pre-commit-setup
description: Sets up pre-commit hooks that match the project's own tools (formatter, linter, secret check, trailing whitespace) so problems are caught before each commit. Use when the user asks for pre-commit hooks, "check my code before I commit", or keeps pushing lint failures to CI.
---

# pre-commit setup

## Steps

1. See which tools the project already uses: ruff/black/flake8 in `pyproject.toml`, eslint/prettier in `package.json`, `rustfmt`, `gofmt`. Hooks should run the same tools with the same settings, not new ones.
2. Write `.pre-commit-config.yaml` with:
   - basic hooks from `pre-commit/pre-commit-hooks`: `trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-added-large-files`
   - the project's formatter and linter
   - a secret check (for example `gitleaks` or `secret-sweeper`)
3. Pin every `rev` to a real released tag. Get the newest with `pre-commit autoupdate` after writing the file.
4. Give the commands: `pip install pre-commit`, `pre-commit install`, then `pre-commit run --all-files` once.
5. The first full run often changes many files (whitespace, formatting). Suggest committing that as one separate "apply pre-commit" commit.

## Rules

- Keep hooks fast: slow test suites belong in CI, not before every commit.
- Don't add a formatter the team hasn't chosen; ask first.
- Mention `git commit --no-verify` only as an emergency exit, never as the fix.

## Examples

**Input:** a Python repo already using ruff (configured in `pyproject.toml`).

**Output**

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

Then run `pre-commit autoupdate` to move the `rev`s to the newest tags, `pre-commit install`, and `pre-commit run --all-files`.

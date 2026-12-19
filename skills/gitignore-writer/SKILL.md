---
name: gitignore-writer
description: Writes or fixes a .gitignore from the files actually in the project, and finds files that are already committed but should not be. Use when the user asks for a .gitignore, says build files or secrets keep showing up in git status, or starts a new repo.
---

# .gitignore writer

## Steps

1. Look at what is there: `git status --short`, `git ls-files`, and the top-level folders. Note the languages and tools (package.json, pyproject.toml, Cargo.toml, .venv, node_modules, dist, .idea, .vscode).
2. Read the existing `.gitignore` if there is one. Keep its lines and order; only add and comment.
3. Add groups with a comment header each, only for things this project has:
   - secrets: `.env`, `.env.*` but keep `!.env.example`, `*.pem`, `*.key`
   - dependencies: `node_modules/`, `.venv/`, `venv/`
   - build output: `dist/`, `build/`, `*.egg-info/`, `target/`
   - caches: `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.next/`
   - OS and editor files: `.DS_Store`, `Thumbs.db`, and editor folders only if the user agrees (some teams commit `.vscode/settings.json`)
4. Check for files that are already tracked but now ignored: `git ls-files -ci --exclude-standard`. List them and give the command to stop tracking them without deleting them: `git rm --cached <file>`.
5. If a tracked file is a secret (`.env`, a key), say clearly that ignoring it now does not remove it from history, and that the key must be revoked and replaced.

## Rules

- Never ignore lock files (`package-lock.json`, `poetry.lock`, `Cargo.lock` for apps): they belong in git.
- Never run `git rm --cached` yourself without asking.
- Don't paste a giant generic template; a short file that fits the project is easier to trust.

## Examples

**Input:** a Python project with `app.py`, `requirements.txt`, `.venv/`, `.env`, `__pycache__/`, and `.env` shows up in `git ls-files`.

**Output**

```gitignore
# secrets
.env
.env.*
!.env.example

# dependencies
.venv/

# caches
__pycache__/
```

`.env` is already committed. Run `git rm --cached .env` to stop tracking it (the file stays on your disk), then commit. The keys inside it are still in your git history, so revoke them and make new ones.

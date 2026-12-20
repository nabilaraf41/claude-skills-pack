---
name: contributing-guide-writer
description: Writes a short CONTRIBUTING.md from how the project really works - setup commands, how to run tests, branch and commit style, and how a pull request gets reviewed. Use when the user asks for a contributing guide, wants their first outside contributors, or gets PRs that miss the basics.
---

# Contributing guide writer

## Steps

1. Collect the real facts, don't guess them:
   - setup: the install commands from the README, `package.json`, `Makefile` or `pyproject.toml`
   - tests and lint: the exact commands CI runs (`.github/workflows/`)
   - commit style: look at `git log --oneline -20` (Conventional Commits or plain sentences?)
   - labels: `gh label list` (is there a `good first issue`?)
2. Write `CONTRIBUTING.md` in this order, each part short:
   - a one-line welcome and where to start (issues labelled `good first issue`)
   - setup in 3 to 5 commands
   - how to run the tests and lint
   - how to make a change: branch, commit style, open a PR, link the issue
   - what happens next: who reviews, roughly how fast
3. If there is no code of conduct, mention that adding the Contributor Covenant is common, and ask before adding it.

## Rules

- Under about 80 lines. A long guide is a guide nobody reads.
- Every command in it must be one the project really uses; run them if you can.
- Don't promise review times the maintainer hasn't agreed to.

## Examples

**Input:** a small Node project; CI runs `npm ci` then `npm test`; commits look like "fix: ..." and "feat: ..."; there is a `good first issue` label.

**Output**

```markdown
# Contributing

Thanks for helping! Issues labelled **good first issue** are a good place to start.

## Setup

    git clone https://github.com/<owner>/<repo>
    cd <repo>
    npm ci

## Tests

    npm test

## Making a change

1. Comment on the issue so nobody else picks it up.
2. Create a branch: `git checkout -b fix/short-name`.
3. Commit with Conventional Commits: `fix: ...`, `feat: ...`, `docs: ...`.
4. Open a pull request and write `Closes #<issue>` in it.

A maintainer reviews every pull request. Small PRs get merged fastest.
```

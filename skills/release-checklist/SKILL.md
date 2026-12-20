---
name: release-checklist
description: Walks through cutting a release - check the main branch is green, bump the version everywhere it lives, write the notes, tag, push and publish a GitHub release - and stops before anything that can't be undone. Use when the user says "release v1.2", "publish a new version", "make a GitHub release" or "tag this".
---

# Release checklist

## Steps

1. Check the starting point: on the default branch, `git status` clean, `git pull` done, and CI green on the latest commit (`gh run list --branch main --limit 1`).
2. Pick the version with the user: patch for fixes, minor for new features, major for breaking changes. Read the last tag with `git describe --tags --abbrev=0`.
3. Find every place the version lives (`pyproject.toml`, `package.json`, `__version__`, `plugin.json`, `Cargo.toml`, the README install line) and update them all in one commit: `Release vX.Y.Z`.
4. Write the release notes from `git log <last-tag>..HEAD --oneline`: what users get, what breaks, what to do. Update `CHANGELOG.md` if the project has one.
5. Show the user the commit, the tag name and the notes, and **ask before** the steps below.
6. Tag and publish: `git tag vX.Y.Z`, `git push && git push origin vX.Y.Z`, `gh release create vX.Y.Z -t vX.Y.Z -F notes.md`.
7. If the project publishes to a registry (PyPI, npm), say the command, but leave running it to the user unless they asked.

## Rules

- Never move or delete a tag that was already pushed; make a new patch release instead.
- Tags start with `v` if earlier tags do; copy the existing style.
- Don't release from a red CI.

## Examples

**Input:** "Release the new --json flag." Last tag `v0.1.0`; since then: `add --json output`, `fix crash on empty file`, `ci: cache pip`.

**Output**

New feature, so this is a minor release: **v0.2.0**.

Version found in `pyproject.toml` and `plugin.json`; I'll bump both in a `Release v0.2.0` commit.

Notes:

```
## v0.2.0
- New `--json` flag prints results as JSON for other tools.
- Fixed a crash on empty files.
```

Ready to tag `v0.2.0`, push, and create the GitHub release with these notes. Go ahead?

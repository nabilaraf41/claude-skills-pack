---
name: branch-cleanup
description: Finds local and remote git branches that are already merged or long abandoned, shows them with their last commit date, and deletes only the ones the user approves. Use when the user says "clean up my branches", "too many branches", or "delete merged branches".
---

# Branch cleanup

## Steps

1. Update first: `git fetch --prune` (removes local references to branches already deleted on the remote).
2. Find the default branch: `git symbolic-ref refs/remotes/origin/HEAD` (usually `main`).
3. List merged branches: `git branch --merged main` (local) and `git branch -r --merged origin/main` (remote). Leave out `main`, `master`, `develop`, release branches and the current branch.
4. List stale unmerged branches with dates: `git for-each-ref --sort=committerdate refs/heads --format='%(committerdate:short) %(refname:short)'`.
5. Show two lists: **merged** (safe to delete) and **not merged, old** (work may be lost). For each, show the last commit date and message.
6. Delete only what the user picks:
   - local merged: `git branch -d <name>`
   - remote: `git push origin --delete <name>`
   - local not merged: `git branch -D <name>`, only after the user confirms that work isn't needed

## Rules

- Always ask before deleting. Remote deletions affect everyone.
- Prefer `-d` (refuses if unmerged) over `-D`.
- Squash-merged branches don't show as merged; check whether their PR was merged on GitHub (`gh pr list --state merged --head <name>`).

## Examples

**Input:** "Clean up my branches."

**Output**

Merged into `main`, safe to delete:

| Branch | Last commit |
|---|---|
| fix/empty-file | 2026-11-30 fix crash on empty file |
| feat/json | 2026-12-02 add --json output |

Not merged, older than 2 months:

| Branch | Last commit |
|---|---|
| try-new-parser | 2026-09-14 wip parser |

Delete the two merged ones locally and on GitHub (`git branch -d` and `git push origin --delete`)? I'll leave `try-new-parser` unless you say it can go.

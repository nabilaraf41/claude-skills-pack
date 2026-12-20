---
name: large-file-finder
description: Finds the biggest files in a git repo, including ones deleted long ago that still make every clone slow, and explains the options (ignore, Git LFS, or rewrite history). Use when the user says the repo or clone is huge or slow, GitHub warns about a file over 50 MB, or a push is rejected for size.
---

# Large file finder

## Steps

1. Check the total: `git count-objects -vH` (look at `size-pack`).
2. List the biggest files in the whole history, deleted ones included:

   ```
   git rev-list --objects --all |
     git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' |
     awk '$1=="blob"' | sort -k3 -n -r | head -20
   ```

3. For each big file say: still in the current tree, or only in history? Find out with `git ls-files <path>`.
4. Suggest the right fix:
   - build output, videos, datasets, zips: add to `.gitignore` and `git rm --cached` them
   - big files the project really needs versioned: Git LFS (`git lfs track "*.psd"`), from now on
   - huge files only in history, slowing every clone: a history rewrite with `git filter-repo --path <file> --invert-paths`
5. Explain the cost of a rewrite before offering it: every commit hash changes, collaborators must re-clone, and open PRs break.

## Rules

- Never rewrite history or force-push without a clear yes.
- GitHub blocks files over 100 MB and warns over 50 MB; mention it when a file is near that.
- Sizes from `cat-file` are in bytes; show them as KB or MB.

## Examples

**Input:** "My clone takes forever." The list shows `demo.mp4` at 180 MB (deleted last year) and `dist/app.zip` at 40 MB (still tracked).

**Output**

Two files make most of the size:

| File | Size | Where |
|---|---|---|
| `demo.mp4` | 180 MB | only in old history |
| `dist/app.zip` | 40 MB | still tracked |

1. `dist/app.zip` is build output: add `dist/` to `.gitignore`, run `git rm --cached dist/app.zip`, commit. That stops it growing, but the old copies stay in history.
2. `demo.mp4` is deleted but every clone still downloads it. Only a history rewrite removes it: `git filter-repo --path demo.mp4 --invert-paths`, then a force-push, and everyone re-clones. Want to do that, or live with it?

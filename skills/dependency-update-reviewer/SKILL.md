---
name: dependency-update-reviewer
description: Reviews a dependency update (a Dependabot or Renovate pull request, or a version bump) - reads the release notes between the two versions, finds breaking changes that touch this code, and says merge, fix first, or wait. Use when the user asks "is this Dependabot PR safe", "should I update X", or has several update PRs open.
---

# Dependency update reviewer

## Steps

1. Get the package, the old version and the new version from the PR title or the lock file diff.
2. Classify the jump: patch (1.2.3 → 1.2.4), minor (→ 1.3.0) or major (→ 2.0.0). For `0.x` packages treat a minor jump as major.
3. Read the release notes or CHANGELOG for every version in between, not just the newest. Note: breaking changes, removed or renamed functions, new minimum runtime versions, security fixes.
4. Search this codebase for each changed thing (`grep -rn "oldFunctionName"`). Only changes the code actually uses matter.
5. Check CI on the PR. Green CI plus no used breaking change means it's likely safe.
6. Give a verdict: **merge**, **fix first** (list the exact code changes), or **wait** (for example, a new major that a framework you use doesn't support yet).

## Rules

- A security fix raises priority; say which advisory if the notes name one.
- Never trust the version number alone: some packages break things in minor releases.
- Don't merge or close PRs yourself; recommend.

## Examples

**Input:** Dependabot PR "Bump express from 4.21.2 to 5.1.0". CI is green.

**Output**

This is a major update. Express 5 removes some old APIs, so green CI only proves the code your tests cover still works.

What to check in this repo:
- `app.del(` was removed (use `app.delete(`): `grep -rn "app.del(" .`
- `req.param(name)` was removed (use `req.params`, `req.body` or `req.query`)
- path patterns changed: `*` wildcards now need a name, like `/*splat`
- Node 18 or newer is required

Verdict: **fix first** if any grep finds a hit, otherwise merge and click through the main pages once.

---
name: repo-about-writer
description: Writes a GitHub repo's About box - a one-line description, the website link and 5 to 10 topics - from what the project really does, so people find it in search. Use when the user asks for a repo description, topics or tags, or says nobody finds the repo.
---

# Repo About writer

## Steps

1. Read the README's first lines and the main code files to see what the project does and who it's for.
2. Look at the current About: `gh repo view --json description,homepageUrl,repositoryTopics`.
3. Write the description: one line, under about 100 characters, saying what it does for whom. Start with the outcome, not the tech ("Find API keys in your code and git history"), and skip "A tool that".
4. Pick 5 to 10 topics people actually search: the language, the problem ("secrets", "security"), the platform ("github-actions", "claude-code"), the format ("cli", "pre-commit-hook"). Topics are lowercase with hyphens.
5. Suggest the homepage: a GitHub Pages site, docs, or the package page (PyPI, npm), if any.
6. Show the command and ask before running it:
   `gh repo edit <owner>/<repo> -d "<description>" --add-topic a,b,c`

## Rules

- The description must match what the code does today, not plans.
- No emoji walls and no hype words ("blazing", "revolutionary").
- Keep the README's first sentence and the description saying the same thing.

## Examples

**Input:** a Python CLI that scans tracked files and git history for API keys and prints masked results. Current description is empty.

**Output**

- **Description:** Find API keys, tokens and private keys in your code and git history
- **Topics:** `security`, `secrets`, `secret-scanning`, `git`, `cli`, `python`, `pre-commit-hook`, `devsecops`

```
gh repo edit owner/secret-sweeper -d "Find API keys, tokens and private keys in your code and git history" --add-topic security,secrets,secret-scanning,git,cli,python,pre-commit-hook,devsecops
```

Run it?

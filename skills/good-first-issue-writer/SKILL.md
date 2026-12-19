---
name: good-first-issue-writer
description: Turns a small bug, idea or TODO into a GitHub issue a newcomer can finish alone - context, exact files, steps, how to test, and what done looks like. Use when the user wants good first issues, wants to invite contributors, or has a TODO list to turn into issues.
---

# Good first issue writer

## Steps

1. Read the code the task touches, so the issue can name real files, functions and line ranges.
2. Check it is really small: one area of code, no design decisions left open, about 1 to 3 hours for someone new to the repo. If not, say so and offer to split it.
3. Write the issue:
   - **Title:** the change, starting with a verb ("Add a rule for Hugging Face tokens")
   - **Why:** one or two sentences of context
   - **Where:** the files and functions to change, with links or paths
   - **Steps:** a short numbered list
   - **How to test:** the exact command, and what a passing result looks like
   - **Done when:** a short checklist
4. Suggest labels (`good first issue`, plus the area) and offer to create it: `gh issue create -t "<title>" -F body.md -l "good first issue"`.

## Rules

- No hidden knowledge: anything a newcomer must know goes in the issue.
- Don't write the whole solution; give the starting point and the shape of the answer.
- Ask before creating issues on GitHub.

## Examples

**Input:** "Make a first issue: the CLI should have a --json flag." The repo is a small Python CLI in `scanner.py` with tests in `test_scanner.py`.

**Output**

**Title:** Add a `--json` flag to print results as JSON

**Why:** Other tools and CI scripts can't easily read the plain-text output.

**Where:** `main()` in `scanner.py` parses the flags and prints the results; `test_scanner.py` has the tests.

**Steps**
1. Add a `--json` flag next to the existing flags in `main()`.
2. When it is set, print the results with `json.dumps` as a list of objects (file, line, rule) instead of text lines.
3. Add a test that runs it with `--json` and checks the output parses with `json.loads`.

**How to test:** `python -m unittest` passes, and `python scanner.py --json` prints valid JSON.

**Done when**
- [ ] `--json` works and plain output is unchanged without it
- [ ] one new test
- [ ] the README mentions the flag

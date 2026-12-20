---
name: issue-template-writer
description: Writes GitHub issue forms (bug report and feature request YAML in .github/ISSUE_TEMPLATE) that ask for exactly what the maintainer needs, like version, steps and logs. Use when the user asks for issue templates, keeps getting bug reports with no details, or wants to steer questions to Discussions.
---

# Issue template writer

## Steps

1. Ask or work out what the maintainer needs to reproduce a bug in this project: version, OS, runtime version, the command or page, the full error.
2. Write `.github/ISSUE_TEMPLATE/bug_report.yml` as an issue **form** (`body:` with `textarea`, `input`, `dropdown`), with `required: true` only on fields that are truly needed.
3. Write `.github/ISSUE_TEMPLATE/feature_request.yml`: the problem first, then the idea, then alternatives.
4. Write `.github/ISSUE_TEMPLATE/config.yml` with `blank_issues_enabled: false` and, if the repo uses them, `contact_links` to Discussions or a security policy.
5. Validate the YAML (for example `python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" <file>`), and tell the user to check the "New issue" page after pushing.

## Rules

- Short forms get filled in. Five fields at most for a bug.
- Put `render: shell` on log fields so output stays readable.
- Security problems should not go in public issues: link to `SECURITY.md` instead.

## Examples

**Input:** a Python CLI tool; bug reports usually miss the version and the full error.

**Output** (`.github/ISSUE_TEMPLATE/bug_report.yml`)

```yaml
name: Bug report
description: Something doesn't work as expected
labels: [bug]
body:
  - type: input
    id: version
    attributes:
      label: Version
      description: Output of `mytool --version`
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: What did you run?
      description: The exact command, and what you expected to happen
    validations:
      required: true
  - type: textarea
    id: error
    attributes:
      label: Full output or error
      render: shell
  - type: input
    id: os
    attributes:
      label: OS and Python version
      placeholder: Windows 11, Python 3.12
```

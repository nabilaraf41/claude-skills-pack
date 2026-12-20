---
name: security-policy-writer
description: Writes a short SECURITY.md telling people how to report a vulnerability privately, which versions get fixes, and what happens after a report, and turns on GitHub private vulnerability reporting. Use when the user asks for a security policy, GitHub shows "no security policy", or someone reported a security bug in a public issue.
---

# Security policy writer

## Steps

1. Find out how reports should arrive. The best default on GitHub is **private vulnerability reporting** (Settings > Security > Private vulnerability reporting > Enable), which gives reporters a private form. Ask if the maintainer prefers an email address instead.
2. Find which versions are supported: usually the latest release only for small projects. Read the tags (`git tag --sort=-v:refname | head`).
3. Write `SECURITY.md`:
   - **Supported versions:** a small table
   - **Reporting:** where to report (the "Report a vulnerability" button on the Security tab, or the email), and "please don't open a public issue"
   - **What to include:** affected version, steps to reproduce, impact
   - **What happens next:** when they'll hear back and how fixes are announced, only promises the maintainer agrees to
4. If someone already posted a vulnerability in a public issue, suggest thanking them and moving it to a private advisory (Security > Advisories > New draft advisory), then closing the public one with a short note.

## Rules

- Short: under 40 lines.
- Don't promise bounties, response times or CVEs the maintainer hasn't agreed to.
- Never put a personal phone number in the file.

## Examples

**Input:** a small open-source CLI, only the latest release is maintained, the owner wants GitHub's private reporting.

**Output**

```markdown
# Security policy

## Supported versions

| Version | Supported |
|---|---|
| latest release | yes |
| older | no, please update |

## Reporting a vulnerability

Please don't open a public issue. Use the **Report a vulnerability** button on the
[Security tab](../../security/advisories/new) instead; only the maintainer can see it.

Include the version, the steps to reproduce it, and what an attacker could do.

You'll get a reply within a week. Fixes are released as a new version and noted in the release notes.
```

Then turn on Settings > Security > Private vulnerability reporting, so the button appears.

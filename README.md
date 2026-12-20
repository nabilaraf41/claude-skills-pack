# claude-skills-pack

Fifteen skills for Claude that take care of the boring parts of keeping a repo healthy. Each one is a single `SKILL.md` you can read in two minutes.

| Skill | What it does |
|---|---|
| [gitignore-writer](skills/gitignore-writer/SKILL.md) | Writes a `.gitignore` from the files you actually have, and finds files that are committed but shouldn't be |
| [env-example-writer](skills/env-example-writer/SKILL.md) | Lists every environment variable your code reads in a `.env.example`, with comments and no real values |
| [ci-failure-explainer](skills/ci-failure-explainer/SKILL.md) | Finds the first real error in a failed CI log, explains it and proposes the smallest fix |
| [leaked-key-responder](skills/leaked-key-responder/SKILL.md) | What to do, in order, when a key was pushed: revoke first, replace, check for misuse, then clean up |
| [good-first-issue-writer](skills/good-first-issue-writer/SKILL.md) | Turns a small task into an issue a newcomer can finish alone |
| [ci-workflow-writer](skills/ci-workflow-writer/SKILL.md) | Writes a GitHub Actions workflow that runs your project's own install, lint and test commands |
| [dependency-update-reviewer](skills/dependency-update-reviewer/SKILL.md) | Reads the release notes of a Dependabot update, checks which breaking changes your code uses, and says merge, fix first or wait |
| [pre-commit-setup](skills/pre-commit-setup/SKILL.md) | Sets up pre-commit hooks that run the tools you already use |
| [contributing-guide-writer](skills/contributing-guide-writer/SKILL.md) | Writes a short CONTRIBUTING.md from your real setup and test commands |
| [issue-template-writer](skills/issue-template-writer/SKILL.md) | Writes bug report and feature request forms that ask for what you need |
| [release-checklist](skills/release-checklist/SKILL.md) | Bumps the version everywhere, writes notes, tags and publishes, and asks before anything final |
| [branch-cleanup](skills/branch-cleanup/SKILL.md) | Finds merged and abandoned branches and deletes only the ones you pick |
| [large-file-finder](skills/large-file-finder/SKILL.md) | Finds the files that make your repo huge, even deleted ones, and explains the fixes |
| [repo-about-writer](skills/repo-about-writer/SKILL.md) | Writes the About description and topics so people find your repo |
| [security-policy-writer](skills/security-policy-writer/SKILL.md) | Writes a SECURITY.md and turns on private vulnerability reporting |

## Install

In Claude Code:

```
/plugin marketplace add nabilaraf41/claude-skills-pack
/plugin install repo-care-skills@claude-skills-pack
```

Then just ask, for example "why did my GitHub Action fail?" or "write a .env.example for this project". Claude picks the skill from its description.

Not using Claude Code? Copy a skill folder into `~/.claude/skills/` or upload it as a skill in the Claude app.

## How they're written

- One job per skill, with concrete steps and a worked example.
- Safe by default: they ask before deleting, rewriting history or creating issues, and never print a secret.
- Checked with the [open-skills](https://github.com/pkray2012/open-skills) validator.

## Related

- [secret-sweeper](https://github.com/nabilaraf41/secret-sweeper) finds keys before they get pushed.
- [env-check](https://github.com/nabilaraf41/env-check) checks your `.env` against the code.

## Contributing

Ideas and fixes are welcome. Open an issue first for a new skill, so it stays one clear job.

## License

MIT

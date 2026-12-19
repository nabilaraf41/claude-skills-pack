# claude-skills-pack

Five skills for Claude that take care of the boring parts of keeping a repo healthy. Each one is a single `SKILL.md` you can read in two minutes.

| Skill | What it does |
|---|---|
| [gitignore-writer](skills/gitignore-writer/SKILL.md) | Writes a `.gitignore` from the files you actually have, and finds files that are committed but shouldn't be |
| [env-example-writer](skills/env-example-writer/SKILL.md) | Lists every environment variable your code reads in a `.env.example`, with comments and no real values |
| [ci-failure-explainer](skills/ci-failure-explainer/SKILL.md) | Finds the first real error in a failed CI log, explains it and proposes the smallest fix |
| [leaked-key-responder](skills/leaked-key-responder/SKILL.md) | What to do, in order, when a key was pushed: revoke first, replace, check for misuse, then clean up |
| [good-first-issue-writer](skills/good-first-issue-writer/SKILL.md) | Turns a small task into an issue a newcomer can finish alone |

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

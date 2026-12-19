---
name: leaked-key-responder
description: Walks through what to do when an API key, token or password was committed or pushed - revoke it first, replace it, check for misuse, then clean up the code and optionally history. Use when the user says they leaked or committed a key, GitHub or a scanner flagged a secret, or they got an email about an exposed credential.
---

# Leaked key responder

Speed matters more than tidiness: bots scan public repos for keys within minutes.

## Steps

1. Find out which service the key is for (from its prefix or the variable name) and whether the repo is public or was ever public. Never ask the user to paste the full key.
2. **Revoke or rotate it first**, at the service, before touching the code. Give the user the exact place:
   - GitHub token: Settings > Developer settings > Personal access tokens > delete
   - AWS: IAM > Users > Security credentials > deactivate, then delete the access key
   - OpenAI / Anthropic / Google: the API keys page of that console > delete or restrict the key
   - Stripe: Developers > API keys > roll key
   - unknown service: its dashboard's API or security page
3. Make the new key and put it outside the code: a `.env` file in `.gitignore`, or the CI's secret store (GitHub: Settings > Secrets and variables > Actions).
4. Check for misuse: the service's usage, billing or audit log since the leak.
5. Change the code to read the key from the environment, and commit that.
6. Only now, and only if the user wants, offer to clean history (`git filter-repo` or BFG). Explain the cost: it rewrites every commit hash, everyone must re-clone, and forks and caches keep the old copy anyway. With the key revoked this is optional.

## Rules

- Never print, repeat or search the web for the full key.
- Don't rewrite history or force-push without a clear yes.
- Deleting the line or the file is not a fix: the old commit still has it.

## Examples

**Input:** "I pushed my OpenAI key in config.py to a public repo an hour ago, I already deleted it in a new commit."

**Output**

Deleting it in a new commit doesn't help: the old commit is still public, and keys like this get picked up by bots fast. In this order:

1. Go to the OpenAI API keys page now and delete that key.
2. Create a new key and put it in `.env` as `OPENAI_API_KEY=...`, with `.env` in `.gitignore`.
3. Check the usage page for anything you didn't do since the push.
4. In `config.py`, read it with `os.environ["OPENAI_API_KEY"]`.

Once the old key is deleted it is useless, so cleaning it out of history is optional. Want me to do that, or leave history as it is?

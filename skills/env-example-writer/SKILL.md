---
name: env-example-writer
description: Writes a .env.example that lists every environment variable the code reads, with a comment for each and no real values. Use when the user asks for a .env.example or .env.template, wants to document config, or a new contributor can't get the project running.
---

# .env.example writer

## Steps

1. Find every variable the code reads. Search for `os.environ`, `os.getenv`, `process.env.`, `import.meta.env.`, `env::var`, `System.getenv`, `ENV[`, and `${VAR}` in docker-compose and CI files.
2. For each one, note where it is used and whether the code has a default (`os.getenv("PORT", "3000")`).
3. If there is a `.env`, read only the **names** in it, never copy its values. Names that the code never reads go in a short "unused?" list.
4. Write `.env.example`, grouped by purpose (app, database, third-party APIs), each line `NAME=` with a placeholder and a comment:
   - say what it is and where to get it ("from the Stripe dashboard, test mode")
   - mark it required or optional, and give the default if the code has one
5. Make sure `.env` is in `.gitignore` and `.env.example` is not.

## Rules

- Never put a real value in the file, even one that looks harmless. Use `changeme`, `your-key-here` or an empty value.
- Keep the code's exact variable names and casing.
- Safe, non-secret defaults (a port, a log level) may be filled in.

## Examples

**Input:** `server.js` has `process.env.PORT || 3000`, `process.env.DATABASE_URL`, `process.env.JWT_SECRET`, and `routes/pay.js` has `process.env.STRIPE_KEY`.

**Output**

```bash
# app
PORT=3000                 # optional, default 3000
JWT_SECRET=changeme       # required: any long random string, e.g. `openssl rand -hex 32`

# database
DATABASE_URL=             # required: postgres://user:password@localhost:5432/app

# payments
STRIPE_KEY=               # required for checkout: test key from the Stripe dashboard (starts with sk_test_)
```

# Commit

Safe git commit and push with comprehensive secret and PII leak prevention.

## What It Does

Before every commit, this skill:
1. Reviews `.gitignore` for missing credential patterns
2. Scans staged diffs for secret values from `.env`
3. Detects PII (emails, phone numbers, addresses)
4. Optionally updates `README.md` to reflect code changes
5. Commits and pushes with a clear message

## Installation

```bash
cp -r .claude/ /path/to/your/project/.claude/
```

## Usage

```
/commit
```

Claude will run through all safety checks before committing. If any check fails, it stops and warns you.

## Secret Patterns Detected

- Environment variable values that look like tokens/keys/passwords
- Common prefixes: `ghp_`, `sk-`, `AIza`, `xoxb-`, `AAAA` (Telegram)
- Hardcoded API keys, bot tokens, app passwords

## Customization

The SKILL.md includes an optional Step 7 that checks a remote deployment instance via SSH. Remove or modify this step if you don't have a deployed instance.

## Tags

`git`, `security`, `commit`

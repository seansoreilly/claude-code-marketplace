# Skill Generator

A meta-skill that helps Claude Code create new custom skills with structured templates and validation.

## What It Does

- Guides Claude through a research → scaffold → implement → validate workflow
- Provides Python and Node.js script templates with consistent patterns
- Enforces conventions: JSON output, argparse CLI, dry-run support, credential management
- Includes a validation checklist to catch common mistakes

## Installation

```bash
cp -r .claude/ /path/to/your/project/.claude/
```

## Configuration

No configuration needed. This skill is a prompt template — it teaches Claude how to create new skills following best practices.

## Customization

Edit the SKILL.md to adjust:
- **Credential paths** — change `/home/ubuntu/.claude-agent/` to your preferred location
- **Script paths** — change `/home/ubuntu/agent/.claude/skills/` to match your project layout
- **Auth constraints** — the default assumes headless (no OAuth browser flows). Remove the "Headless Constraints" section if running interactively.

## Tags

`meta`, `productivity`, `skills`

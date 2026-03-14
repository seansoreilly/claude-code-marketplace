# Claude Code Marketplace

A curated collection of plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — skills, commands, and hooks that extend your AI coding assistant.

## What's Inside

| Type | Description | Install Location |
|------|-------------|-----------------|
| **Skills** | Multi-step workflows with scripts and documentation | `.claude/skills/<name>/` |
| **Commands** | Slash commands (prompt templates) | `.claude/commands/<name>.md` |
| **Hooks** | Shell commands triggered by Claude Code events | `.claude/settings.json` |

## Plugins

### Skills

| Plugin | Description | Tags |
|--------|-------------|------|
| [skill-generator](skills/skill-generator/) | Create new custom skills with structured templates and validation | `meta`, `productivity` |
| [commit](skills/commit/) | Safe git commit & push with secret/PII leak prevention | `git`, `security` |
| [review-claude-code](skills/review-claude-code/) | Analyze SDK updates and identify refactoring opportunities | `maintenance`, `sdk` |

### Commands

| Plugin | Description | Tags |
|--------|-------------|------|
| [orchestrate](commands/orchestrate/) | Break tasks into subtasks and execute with parallel agents | `productivity`, `agents` |

## Installation

### Manual (single plugin)

Copy the plugin directory into your project:

```bash
# Install a skill
cp -r skills/commit/.claude/skills/commit .claude/skills/

# Install a command
cp -r commands/orchestrate/.claude/commands/orchestrate.md .claude/commands/
```

### Using git sparse checkout (multiple plugins)

```bash
# Add the marketplace as a remote
git remote add marketplace https://github.com/seansoreilly/claude-code-marketplace.git

# Fetch without checkout
git fetch marketplace --depth=1

# Checkout specific plugins
git checkout marketplace/main -- skills/commit
git checkout marketplace/main -- commands/orchestrate
```

## Creating a Plugin

See the [skill-generator](skills/skill-generator/) plugin for a structured template and validation checklist for creating new skills.

### Plugin Structure

Each plugin lives in its own directory under its type:

```
skills/<name>/
├── README.md              # What it does, how to install, configuration
└── .claude/
    └── skills/
        └── <name>/
            ├── SKILL.md   # Claude Code skill definition
            └── scripts/   # Supporting scripts (optional)

commands/<name>/
├── README.md              # What it does, how to install
└── .claude/
    └── commands/
        └── <name>.md      # Claude Code command definition

hooks/<name>/
├── README.md              # What it does, how to install, configuration
└── settings.json          # Hook configuration to merge into .claude/settings.json
```

### Contributing

1. Fork this repo
2. Create your plugin following the structure above
3. Add a README.md with: description, installation steps, configuration, and examples
4. Submit a PR

## License

MIT

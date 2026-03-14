# Claude Code Marketplace

A curated collection of plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — skills, commands, and hooks that extend your AI coding assistant.

## What's Inside

| Type | Description | Install Location |
|------|-------------|-----------------|
| **Skills** | Multi-step workflows with scripts and documentation | `.claude/skills/<name>/` |
| **Commands** | Slash commands (prompt templates) | `.claude/commands/<name>.md` |
| **Hooks** | Shell commands triggered by Claude Code events | `.claude/settings.json` |

## Plugins

### Commands

| Plugin | Description | Tags |
|--------|-------------|------|
| [orchestrate](commands/orchestrate/) | Break tasks into subtasks and execute with parallel agents | `productivity`, `agents` |

## Installation

### Manual (single plugin)

Copy the plugin into your project:

```bash
# Install a command
cp -r commands/orchestrate/.claude/commands/orchestrate.md .claude/commands/

# Install a skill
cp -r skills/<name>/.claude/skills/<name> .claude/skills/
```

### Using git sparse checkout (multiple plugins)

```bash
# Add the marketplace as a remote
git remote add marketplace https://github.com/seansoreilly/claude-code-marketplace.git

# Fetch without checkout
git fetch marketplace --depth=1

# Checkout specific plugins
git checkout marketplace/main -- commands/orchestrate
```

## Creating a Plugin

Use Claude Code's built-in [skill-creator](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills) for creating new skills with testing and benchmarking.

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

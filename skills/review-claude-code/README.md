# Review Claude Code

Analyze Claude Code SDK updates and identify opportunities to replace custom code with native features.

## What It Does

1. Compares your current `@anthropic-ai/claude-agent-sdk` version against the latest release
2. Fetches release notes and diffs type definitions to find new features
3. Inventories your custom implementations (session management, prompt building, etc.)
4. Classifies each as: `safe-replace`, `partial-replace`, `keep-custom`, or `investigate-further`
5. Generates a structured markdown report with migration recommendations

## Installation

```bash
cp -r .claude/ /path/to/your/project/.claude/
```

## Usage

```
/review-claude-code
```

## Requirements

- Project must use `@anthropic-ai/claude-agent-sdk` as a dependency
- `npm` available for version checks and package downloads
- WebSearch tool available for fetching release notes

## Output

A structured report with:
- Version gap summary
- New features and API changes
- Refactoring opportunities with risk classification
- Recommended migration order

The skill is **read-only by default** — it only updates the SDK if you explicitly approve.

## Tags

`maintenance`, `sdk`, `refactoring`

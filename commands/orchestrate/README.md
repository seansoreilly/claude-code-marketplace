# Orchestrate

Break tasks into subtasks and execute them using multiple Claude Code agents in parallel.

## What It Does

1. **Plans** — Analyzes your task and breaks it into 2-6 focused subtasks, choosing the right model tier and agent type for each
2. **Executes** — Launches independent subtasks in parallel with background agents, posts status updates every 60 seconds
3. **Synthesizes** — Combines all results into a cohesive response

## Installation

```bash
cp -r .claude/ /path/to/your/project/.claude/
```

## Usage

```
/orchestrate <your task description>
```

## Model Tiers

The command picks the cheapest model that can handle each subtask:

| Tier | Use For | Cost |
|------|---------|------|
| **haiku** | Lookups, formatting, summarization | Cheapest |
| **sonnet** | General coding, research | Default |
| **opus** | Complex reasoning, architecture | Most expensive |

## Agent Types

| Type | Use For |
|------|---------|
| `Explore` | Codebase research, finding files |
| `Plan` | Architecture decisions, design strategies |
| `general-purpose` | Coding, writing, analysis |

## Features

- **Dependency-aware** — dependent subtasks wait for their prerequisites
- **Worktree isolation** — code-writing agents work in isolated git worktrees to prevent conflicts
- **Background execution** — independent agents run concurrently
- **Status updates** — progress reports every 60 seconds

## Tags

`productivity`, `agents`, `orchestration`

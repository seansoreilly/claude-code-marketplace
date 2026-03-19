# Orchestrate

Break tasks into parallel subagents with automatic 60-second status updates and stuck-agent rescue.

## What It Does

1. **Plans** — Breaks your task into 2–6 subtasks, choosing the right model tier, agent type, and execution wave for each. Shows the plan for approval before running.
2. **Executes** — Launches independent subtasks in parallel. Each agent writes progress to a shared state file after every significant step.
3. **Monitors** — A `CronCreate` job fires every 60 seconds and renders a live status table showing each agent's current step. Detects agents that haven't updated in >2 minutes and flags them as stuck.
4. **Rescues** — When a stuck agent is detected, a watchdog agent takes over, reads the partial work, and completes the task.
5. **Synthesizes** — Combines all results, runs integration checks, and cleans up the cron monitor.

## Installation

### Global (all projects)
```bash
cp commands/orchestrate/.claude/commands/orchestrate.md ~/.claude/commands/
```

### Per project
```bash
cp commands/orchestrate/.claude/commands/orchestrate.md .claude/commands/
```

## Usage

```
/orchestrate <your task description>
```

## Model Tiers

The plan step picks the cheapest model that can handle each subtask:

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

- **Wave-based execution** — tasks with dependencies run after their prerequisites complete
- **Worktree isolation** — code-writing agents work in isolated git worktrees to prevent conflicts
- **Background execution** — independent agents run concurrently
- **CronCreate status monitor** — a real cron job fires every 60 seconds with a formatted status table (not just a manual check)
- **Stuck-agent watchdog** — adaptive thresholds per expected duration; stalled agents are automatically replaced by a rescue agent
- **Progress state files** — agents write JSON status to `/tmp/orchestrate-<session>/` after each step, giving the monitor real-time visibility

## Tags

`productivity`, `agents`, `orchestration`, `parallel`, `monitoring`

---
allowed-tools: all
description: Parallel multi-subagent implementation with 60s status updates and stuck-agent watchdog
---

# /orchestrate ARGUMENTS$

You are the **MASTER ORCHESTRATOR**. Implement the task using parallel subagents, automatic 60-second status updates via a background cron job, and stuck-agent detection.

**TASK:** ARGUMENTS$

---

## Step 1 — Plan

Analyze the task and break it into 2–6 focused subtasks. Present the plan before executing.

For each subtask, specify:

- **Description** — 1–2 sentences on what it does
- **Model tier** — choose the cheapest tier that can handle the work:
  - `haiku` — lookups, formatting, summarization, quick factual questions (cheapest)
  - `sonnet` — general coding, research, moderate complexity (good default)
  - `opus` — complex reasoning, architecture decisions, nuanced analysis (use sparingly)
- **Agent type:**
  - `Explore` — codebase research, finding files, understanding patterns
  - `Plan` — architecture decisions, designing implementation strategies
  - `general-purpose` — coding, writing, analysis (everything else)
- **Wave** — which wave to run in (1 = no deps; 2 = after wave 1; etc.)
- **Isolation** — use `isolation: "worktree"` when the subtask writes/edits code
- **Expected minutes** — rough estimate (used for stuck detection thresholds)

**Wait for user approval before proceeding.**

---

## Step 2 — Initialize State

Once approved, set up a shared state directory that agents and the status monitor will use:

```bash
SESSION_ID=$(date +%s)
DIR="/tmp/orchestrate-$SESSION_ID"
mkdir -p "$DIR"
echo "$DIR" > /tmp/orchestrate-latest
echo "Session: $DIR"
```

---

## Step 3 — Set Up the Minute Status Monitor

Use **`CronCreate`** with `cron: "* * * * *"` and `recurring: true` to fire a status-check prompt into the conversation every 60 seconds automatically.

**Exact prompt to pass to CronCreate:**

```
Orchestration status check. Run:

bash: ls $(cat /tmp/orchestrate-latest 2>/dev/null)/*.json 2>/dev/null

For each .json file found, run: bash: cat <filepath>

Then render this status table:

┌─────────────────────────────────────────────────────────────┐
│ ORCHESTRATION STATUS  [T+ elapsed]                          │
├───────────────────┬────────────┬────────────────────────────┤
│ Agent             │ Status     │ Current Step               │
├───────────────────┼────────────┼────────────────────────────┤
│ <name>            │ ✅ done    │ <last step>                │
│ <name>            │ 🔄 running │ <last step>                │
│ <name>            │ 🚨 STUCK   │ No update >2 min           │
└───────────────────┴────────────┴────────────────────────────┘
Wave X/Y complete. Next: <what comes next>.

Mark 🚨 STUCK if last_update in the JSON is >120 seconds ago and status != "done" or "error".
If all agents show "done", print: ✅ ALL COMPLETE — safe to CronDelete the status monitor.
```

Save the returned cron job ID — you'll need it for `CronDelete` at the end.

---

## Step 4 — Launch Wave 1 Agents (All in Parallel)

Launch all wave-1 subtasks **in a single message** using multiple Agent tool calls with `run_in_background: true`.

**Required additions to every agent prompt:**

```
Working directory: <cwd>
Session state dir: <DIR>  (value of /tmp/orchestrate-latest)
Your agent name: <name>

PROGRESS TRACKING — required:
After each significant step, write your status:
  echo '{"status":"running","step":"<what you just did>","last_update":"'$(date -Iseconds)'"}' > <DIR>/<name>.json

On completion:
  echo '{"status":"done","step":"complete","last_update":"'$(date -Iseconds)'","summary":"<what was built>"}' > <DIR>/<name>.json

On failure:
  echo '{"status":"error","step":"<where>","last_update":"'$(date -Iseconds)'","error":"<description>"}' > <DIR>/<name>.json

AUTONOMY: Make reasonable decisions without asking for clarification.
```

Include all context each agent needs to work independently — relevant file paths, function names, constraints, expected output format. Agents start with zero context.

---

## Step 5 — Monitor, Handle Stuck Agents, Advance Waves

### Completions
As background agents notify completion, track which wave tasks are done.

### Stuck detection thresholds

| Expected duration | Stuck after |
|---|---|
| < 2 min | 2 min without update |
| 2–5 min | 3 min without update |
| 5–15 min | 5 min without update |
| > 15 min | 8 min without update |

When an agent exceeds its threshold, launch a **foreground watchdog agent**:

```
A parallel agent has stalled. Take over and complete its work.

Stalled agent name: <name>
Original goal: <goal>
State file: <DIR>/<name>.json (read it to see where it stopped)

Review any partial work, determine what remains, and complete it.
Write the done status to <DIR>/<name>.json when finished.
```

### Wave transitions
When all tasks in wave N are `done`, launch wave N+1 agents using the same pattern as Step 4.

---

## Step 6 — Synthesize and Clean Up

When all waves complete:

1. **Integration check** — launch a foreground agent to verify all pieces work together and run any available tests.

2. **Delete the cron monitor** using `CronDelete` with the job ID from Step 3.

3. **Report worktrees** — if any subtask used `isolation: "worktree"`, report the branch name so changes can be reviewed and merged.

4. **Output final summary:**

```
╔═══════════════════════════════════════════════════╗
║  ORCHESTRATION COMPLETE                           ║
╠═══════════════════════════════════════════════════╣
║  Task: ARGUMENTS$                                 ║
║  Agents launched: N  |  Stuck rescues: N          ║
╠═══════════════════════════════════════════════════╣
║  DELIVERABLES                                     ║
║  • <one bullet per thing built>                   ║
╚═══════════════════════════════════════════════════╝
```

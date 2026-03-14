---
name: Review Claude Code Updates
description: Review latest Claude Code/SDK updates and identify refactoring opportunities to replace custom code with native features
user_invocable: true
tags: [maintenance, refactoring, sdk]
---

# /review-claude-code — SDK & CLI Update Review

When the user invokes `/review-claude-code`, perform ALL of the following steps in order. The goal is to compare the current Claude Code SDK version against the latest release and identify opportunities to replace custom code with native SDK features.

## Step 1: Gather Version Info

Collect current and latest version information:

```bash
# Current SDK version pinned in this project
node -e "console.log(require('./package.json').dependencies['@anthropic-ai/claude-agent-sdk'])"

# Latest SDK version on npm
npm view @anthropic-ai/claude-agent-sdk version

# All available versions (to understand release cadence)
npm view @anthropic-ai/claude-agent-sdk versions --json

# Current CLI version
claude --version 2>/dev/null || echo "CLI not available"
```

Report the version gap (e.g., "0.2.69 → 0.2.75 = 6 versions behind").

## Step 2: Fetch Release Notes & SDK Changes

Use a multi-source strategy to understand what changed:

1. **WebSearch** for "Claude Code changelog" and "Claude Code SDK release notes" to find official announcements.
2. **Read installed SDK types** to understand current capabilities:
   ```bash
   find node_modules/@anthropic-ai/claude-agent-sdk -name '*.d.ts' -type f
   ```
   Read the main type definition file (typically `sdk.d.ts` or `index.d.ts`).

3. **If a version gap exists**, diff the type definitions against the latest:
   ```bash
   # Save current types
   cp node_modules/@anthropic-ai/claude-agent-sdk/sdk.d.ts /tmp/sdk-current.d.ts 2>/dev/null || true

   # Download latest package
   npm pack @anthropic-ai/claude-agent-sdk@latest --pack-destination /tmp/ 2>/dev/null

   # Extract and diff
   cd /tmp && tar xzf anthropic-ai-claude-agent-sdk-*.tgz 2>/dev/null
   diff -u /tmp/sdk-current.d.ts /tmp/package/sdk.d.ts 2>/dev/null || echo "Could not diff types"
   ```

4. **Check the npm page or GitHub** for a CHANGELOG if available:
   ```bash
   npm view @anthropic-ai/claude-agent-sdk repository.url 2>/dev/null
   ```

Summarize all new features, API changes, and deprecations found.

## Step 3: Inventory Custom Implementations

Read each source file and catalog what custom code the project maintains. For each item, note the file, approximate line range, and what it does. Look for:

- Session wrapping & resumption
- Conversation summaries
- Memory/persistence stores
- Prompt building logic
- Skill/tool discovery
- Permission configuration
- OAuth/auth token refresh
- Timeout management
- Cost tracking

## Step 4: Compare & Identify Overlaps

For each custom feature from Step 3, check whether the SDK (current or latest) now provides a native equivalent. Classify each as:

- **`safe-replace`** — Native feature is a drop-in replacement. Minimal risk.
- **`partial-replace`** — Some custom logic can be removed, but some must stay.
- **`keep-custom`** — No native equivalent exists.
- **`investigate-further`** — Unclear; needs runtime testing.

## Step 5: Generate Report

Output a structured markdown report with:

### Version Summary
Current vs latest SDK version, versions behind, CLI version.

### What's New in Claude Code
Bullet list of new features, API changes, and deprecations.

### Refactoring Opportunities
For each `safe-replace` or `partial-replace` item: feature name, current implementation, native replacement, classification, migration notes, risk level.

### No-Action Items
For each `keep-custom` item, briefly explain why.

### Risk Summary
Overall assessment: how many items can be safely replaced, estimated effort, recommended migration order.

## Step 6: Optional SDK Update

After presenting the report, ask the user if they want to update the SDK. If they approve:

1. `npm install @anthropic-ai/claude-agent-sdk@latest`
2. `npm run build` — verify TypeScript compilation
3. `npm test` — verify all tests pass
4. Report results

**Do NOT update the SDK unless the user explicitly approves.** This skill is read-only by default.

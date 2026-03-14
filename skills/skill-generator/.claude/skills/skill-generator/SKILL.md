---
name: Skill Generator
description: Create new skills from conversation, with structured templates and validation
tags: [meta, skills, productivity]
---

# Skill Generator

Create new custom skills when asked by the user. Before building a custom skill, always check if an existing MCP server, community skill, or one-off bash command would be simpler.

## When to Create a Skill

Create a skill when:
- The task is **recurring** (not a one-off)
- It involves an **external service or API** with structured inputs/outputs
- It requires a **multi-step workflow** that benefits from documentation
- No existing MCP server or community skill covers it

Do NOT create a skill for:
- One-off tasks (just use Bash)
- Tasks already covered by existing MCP servers or skills
- Pure file operations (use built-in Read/Write/Edit tools)

## Step-by-Step Creation Process

### 1. Research

Before building anything:
- Search for `"<service> MCP server"` — if one exists, add it to `.mcp.json` instead
- Search for `"<service> claude skill"` on GitHub — if compatible, install it
- Check existing skills in `.claude/skills/` for overlap

### 2. Scaffold Directory

```bash
mkdir -p .claude/skills/<name>/scripts/
```

### 3. Write SKILL.md

Use this template:

```markdown
---
name: <Human-Readable Name>
description: <One-line description>
tags: [<tag1>, <tag2>]
---

# <Name>

<One paragraph overview of what the skill does and how it authenticates.>

## <Action 1>

\`\`\`bash
python3 .claude/skills/<name>/scripts/<action>.py --arg1 'value' --arg2 'value'
\`\`\`

**Arguments:**
- `--arg1` (required): Description
- `--arg2` (optional, default: X): Description

**Output:** JSON with `success` (boolean), `<result_field>`, or `error`

## Notes

- <Important constraints, rate limits, regional settings>
- <Auth method and credential location>
```

### 4. Write Scripts

**Python** (preferred for API integrations):
```python
#!/usr/bin/env python3
"""<Brief description>."""
import argparse
import json
import os
import sys

def main():
    parser = argparse.ArgumentParser(description="<Description>")
    parser.add_argument("--arg1", required=True, help="<Help text>")
    parser.add_argument("--dry-run", action="store_true", help="Validate without executing")
    args = parser.parse_args()

    # Load credentials from env var or file
    api_key = os.environ.get("<SERVICE>_API_KEY")
    if not api_key:
        print(json.dumps({"success": False, "error": "<SERVICE>_API_KEY not set"}))
        sys.exit(1)

    if args.dry_run:
        print(json.dumps({"success": True, "dry_run": True}))
        return

    try:
        # API call here
        result = {"success": True, "data": "..."}
        print(json.dumps(result))
    except Exception as e:
        print(json.dumps({"success": False, "error": str(e)}))
        sys.exit(1)

if __name__ == "__main__":
    main()
```

**Node.js** (for file processing or JS ecosystem tools):
```javascript
#!/usr/bin/env node
import { parseArgs } from "node:util";
// ... similar pattern with JSON output
```

**Conventions:**
- Use `argparse` (Python) or `parseArgs` (Node.js) for CLI arguments
- Always output JSON to stdout for machine parsing
- Exit code 0 for success, non-zero for failure
- Load credentials from environment variables or config files — never hardcode
- Keep scripts self-contained (minimal dependencies)
- **All scripts with side effects MUST support `--dry-run`** — validates inputs without calling external APIs

### 5. Validate

Run through this checklist before considering the skill complete:

- [ ] SKILL.md has valid YAML frontmatter (`name`, `description`, `tags`)
- [ ] All scripts run without errors (`python3 <script> --help`)
- [ ] Scripts produce valid JSON output
- [ ] Credentials loaded from env vars or config — not hardcoded
- [ ] No secrets committed to skill files
- [ ] SKILL.md examples match actual script arguments
- [ ] Scripts with side effects support `--dry-run`
- [ ] Tested with a real API call (or dry-run if destructive)

### 6. Test

Run each documented command with real (or test) inputs. Verify:
- JSON output parses correctly
- Error cases return `{"success": false, "error": "..."}`
- Credential loading works from the documented source

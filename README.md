# delegate-skill

Claude Code skill: `/delegate on|off|status`. When on, the main session scopes and reviews, and subagents do the work.

- `SKILL.md`: the command
- `RULES.md`: the delegation rules

## Install

1. Link this folder to `~/.claude/skills/delegate`. On Windows:
   `New-Item -ItemType Junction -Path "$HOME\.claude\skills\delegate" -Target <this folder>`
2. Add this SessionStart hook to `~/.claude/settings.json`. Keep your other settings and hooks. If you already have a `SessionStart` list, add the inner object to it.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "f=\"$HOME/.claude/delegate-mode\"; if [ \"$(tr -d \"[:space:]\" 2>/dev/null < \"$f\")\" = on ]; then cat \"$HOME/.claude/skills/delegate/RULES.md\"; fi; exit 0",
            "shell": "bash",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

On Windows, `"shell": "bash"` needs Git Bash.

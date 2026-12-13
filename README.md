# delegate-skill

Claude Code skill: `/delegate on|off|status`. When on, the main session scopes and reviews, and subagents do the work.

- `SKILL.md`: the command
- `RULES.md`: the delegation rules

## Install

1. Link this folder to `~/.claude/skills/delegate`. On Windows:
   `New-Item -ItemType Junction -Path "$HOME\.claude\skills\delegate" -Target <this folder>`
2. Add a SessionStart hook to `~/.claude/settings.json` with `"shell": "bash"` and this command:

```sh
f="$HOME/.claude/delegate-mode"; if [ "$(tr -d "[:space:]" < "$f" 2>/dev/null)" = on ]; then cat "$HOME/.claude/skills/delegate/RULES.md"; fi; exit 0
```
